# Kubernetes Resource Tuning Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The answers target Kubernetes 1.35, which is the release where in-place pod resize became stable. Where a feature is still beta or alpha in that release, or changed in 1.36, the answer says so. Feature gates and add-on versions differ between clusters, so check your own cluster before you rely on a feature.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is a resource request in Kubernetes?](#1-what-is-a-resource-request-in-kubernetes)
- [2: What is a resource limit in Kubernetes?](#2-what-is-a-resource-limit-in-kubernetes)
- [3: How do you set requests and limits on a container?](#3-how-do-you-set-requests-and-limits-on-a-container)
- [4: What units does Kubernetes use for CPU?](#4-what-units-does-kubernetes-use-for-cpu)
- [5: What units does Kubernetes use for memory?](#5-what-units-does-kubernetes-use-for-memory)
- [6: How does the scheduler use requests?](#6-how-does-the-scheduler-use-requests)
- [7: What happens when a container goes over its CPU limit?](#7-what-happens-when-a-container-goes-over-its-cpu-limit)
- [8: What happens when a container goes over its memory limit?](#8-what-happens-when-a-container-goes-over-its-memory-limit)
- [9: How do you find out if a container was OOMKilled?](#9-how-do-you-find-out-if-a-container-was-oomkilled)
- [10: What is a QoS class in Kubernetes?](#10-what-is-a-qos-class-in-kubernetes)
- [11: What are the three QoS classes?](#11-what-are-the-three-qos-classes)
- [12: How do you check the QoS class of a pod?](#12-how-do-you-check-the-qos-class-of-a-pod)
- [13: What is the metrics server?](#13-what-is-the-metrics-server)
- [14: How do you see live CPU and memory use for pods?](#14-how-do-you-see-live-cpu-and-memory-use-for-pods)
- [15: What is allocatable capacity on a node?](#15-what-is-allocatable-capacity-on-a-node)
- [16: What are kube-reserved and system-reserved?](#16-what-are-kube-reserved-and-system-reserved)
- [17: What is a LimitRange?](#17-what-is-a-limitrange)
- [18: What is a ResourceQuota?](#18-what-is-a-resourcequota)
- [19: What is the Horizontal Pod Autoscaler?](#19-what-is-the-horizontal-pod-autoscaler)
- [20: What does the HPA use as the basis for CPU utilization?](#20-what-does-the-hpa-use-as-the-basis-for-cpu-utilization)
- [21: What is the Vertical Pod Autoscaler?](#21-what-is-the-vertical-pod-autoscaler)
- [22: What are the VPA update modes?](#22-what-are-the-vpa-update-modes)
- [23: What is the Cluster Autoscaler?](#23-what-is-the-cluster-autoscaler)
- [24: What is a node pool?](#24-what-is-a-node-pool)
- [25: What is bin packing?](#25-what-is-bin-packing)
- [26: What is a liveness probe?](#26-what-is-a-liveness-probe)
- [27: What is a readiness probe?](#27-what-is-a-readiness-probe)
- [28: What is a startup probe?](#28-what-is-a-startup-probe)
- [29: What is a PodDisruptionBudget?](#29-what-is-a-poddisruptionbudget)
- [30: What is ephemeral storage in Kubernetes?](#30-what-is-ephemeral-storage-in-kubernetes)
- [31: What is a PriorityClass?](#31-what-is-a-priorityclass)
- [32: What does kubectl describe node show?](#32-what-does-kubectl-describe-node-show)
- [33: What is a DaemonSet?](#33-what-is-a-daemonset)
- [34: What is a cgroup?](#34-what-is-a-cgroup)
- [35: What is CPU throttling?](#35-what-is-cpu-throttling)
- [36: What is a pod that stays in Pending because of resources?](#36-what-is-a-pod-that-stays-in-pending-because-of-resources)
- [37: What is CrashLoopBackOff?](#37-what-is-crashloopbackoff)
- [38: What is a node selector?](#38-what-is-a-node-selector)
- [39: What are taints and tolerations?](#39-what-are-taints-and-tolerations)
- [40: What is a Deployment's replica count?](#40-what-is-a-deployments-replica-count)
- [41: Why does a pod with no requests set get placed anywhere?](#41-why-does-a-pod-with-no-requests-set-get-placed-anywhere)
- [42: What is a vCPU?](#42-what-is-a-vcpu)
- [43: How do you check the capacity of all nodes at once?](#43-how-do-you-check-the-capacity-of-all-nodes-at-once)
- [44: What is memory pressure on a node?](#44-what-is-memory-pressure-on-a-node)
- [45: What is a Node.js heap limit in a container?](#45-what-is-a-nodejs-heap-limit-in-a-container)
- [46: How do you set the Node.js heap limit?](#46-how-do-you-set-the-nodejs-heap-limit)
- [47: Why do JVM apps in containers need special handling?](#47-why-do-jvm-apps-in-containers-need-special-handling)
- [48: What is the JVM flag to size the heap as a share of the container limit?](#48-what-is-the-jvm-flag-to-size-the-heap-as-a-share-of-the-container-limit)
- [49: What is spot capacity in a cluster?](#49-what-is-spot-capacity-in-a-cluster)
- [50: Why does right-sizing matter for cost?](#50-why-does-right-sizing-matter-for-cost)

### Moderate Questions (51-100)

- [51: How does the HPA calculate the desired replica count?](#51-how-does-the-hpa-calculate-the-desired-replica-count)
- [52: Why does the HPA not scale when a pod has no CPU request?](#52-why-does-the-hpa-not-scale-when-a-pod-has-no-cpu-request)
- [53: What are HPA scaling behaviors?](#53-what-are-hpa-scaling-behaviors)
- [54: What is the default scale-down stabilization window of the HPA?](#54-what-is-the-default-scale-down-stabilization-window-of-the-hpa)
- [55: How do you autoscale on a metric other than CPU or memory?](#55-how-do-you-autoscale-on-a-metric-other-than-cpu-or-memory)
- [56: What is KEDA?](#56-what-is-keda)
- [57: How do you write a KEDA ScaledObject for a queue?](#57-how-do-you-write-a-keda-scaledobject-for-a-queue)
- [58: What does the cooldown period do in KEDA?](#58-what-does-the-cooldown-period-do-in-keda)
- [59: What is the Vertical Pod Autoscaler recommender?](#59-what-is-the-vertical-pod-autoscaler-recommender)
- [60: Why is it a bad idea to combine the HPA and the VPA on CPU or memory?](#60-why-is-it-a-bad-idea-to-combine-the-hpa-and-the-vpa-on-cpu-or-memory)
- [61: What does the Cluster Autoscaler's scale-down-utilization-threshold do?](#61-what-does-the-cluster-autoscalers-scale-down-utilization-threshold-do)
- [62: Why does the Cluster Autoscaler not remove a node that has few pods on it?](#62-why-does-the-cluster-autoscaler-not-remove-a-node-that-has-few-pods-on-it)
- [63: What is Karpenter?](#63-what-is-karpenter)
- [64: What is a Karpenter NodePool?](#64-what-is-a-karpenter-nodepool)
- [65: What is consolidation in Karpenter?](#65-what-is-consolidation-in-karpenter)
- [66: What is the difference between the Cluster Autoscaler and Karpenter?](#66-what-is-the-difference-between-the-cluster-autoscaler-and-karpenter)
- [67: How do pending pods trigger node creation?](#67-how-do-pending-pods-trigger-node-creation)
- [68: What are topology spread constraints?](#68-what-are-topology-spread-constraints)
- [69: What is pod anti-affinity used for?](#69-what-is-pod-anti-affinity-used-for)
- [70: What is overprovisioning with pause pods?](#70-what-is-overprovisioning-with-pause-pods)
- [71: Why do pods sometimes take minutes to start on a new node?](#71-why-do-pods-sometimes-take-minutes-to-start-on-a-new-node)
- [72: What is the effective request of a pod with init containers?](#72-what-is-the-effective-request-of-a-pod-with-init-containers)
- [73: What is a restartable init container?](#73-what-is-a-restartable-init-container)
- [74: How do you find the real memory use of a container?](#74-how-do-you-find-the-real-memory-use-of-a-container)
- [75: What is the difference between working set and RSS?](#75-what-is-the-difference-between-working-set-and-rss)
- [76: How do you query CPU requests versus usage in Prometheus?](#76-how-do-you-query-cpu-requests-versus-usage-in-prometheus)
- [77: Should you set CPU limits at all?](#77-should-you-set-cpu-limits-at-all)
- [78: Why can CPU limits cause latency even at low average usage?](#78-why-can-cpu-limits-cause-latency-even-at-low-average-usage)
- [79: What is the CFS period in Kubernetes?](#79-what-is-the-cfs-period-in-kubernetes)
- [80: What is memory overcommit on a node?](#80-what-is-memory-overcommit-on-a-node)
- [81: How does the kubelet choose which pod to evict under memory pressure?](#81-how-does-the-kubelet-choose-which-pod-to-evict-under-memory-pressure)
- [82: What are soft and hard eviction thresholds?](#82-what-are-soft-and-hard-eviction-thresholds)
- [83: What is the OOM score adjustment?](#83-what-is-the-oom-score-adjustment)
- [84: How do you change requests on a running pod in place?](#84-how-do-you-change-requests-on-a-running-pod-in-place)
- [85: What is the resizePolicy field?](#85-what-is-the-resizepolicy-field)
- [86: How do you check whether a resize is pending?](#86-how-do-you-check-whether-a-resize-is-pending)
- [87: Why would an in-place CPU increase fail?](#87-why-would-an-in-place-cpu-increase-fail)
- [88: What is the restart behavior of a memory limit decrease?](#88-what-is-the-restart-behavior-of-a-memory-limit-decrease)
- [89: What is the Pod Level Resources feature?](#89-what-is-the-pod-level-resources-feature)
- [90: What is a PodOverhead?](#90-what-is-a-podoverhead)
- [91: How do you set a default request for an entire namespace?](#91-how-do-you-set-a-default-request-for-an-entire-namespace)
- [92: What is a LimitRange max limit-to-request ratio?](#92-what-is-a-limitrange-max-limit-to-request-ratio)
- [93: How do you cap GPU usage in a namespace?](#93-how-do-you-cap-gpu-usage-in-a-namespace)
- [94: What is the CPU Manager static policy?](#94-what-is-the-cpu-manager-static-policy)
- [95: What are the Node.js signs of CPU throttling?](#95-what-are-the-nodejs-signs-of-cpu-throttling)
- [96: How should Node.js workers match a CPU limit?](#96-how-should-nodejs-workers-match-a-cpu-limit)
- [97: What is graceful shutdown in Kubernetes?](#97-what-is-graceful-shutdown-in-kubernetes)
- [98: What is the default terminationGracePeriodSeconds?](#98-what-is-the-default-terminationgraceperiodseconds)
- [99: How do you find pods that request far more than they use?](#99-how-do-you-find-pods-that-request-far-more-than-they-use)
- [100: What is the biggest risk of over-tight memory requests?](#100-what-is-the-biggest-risk-of-over-tight-memory-requests)

### Advanced Questions (101-150)

- [101: How does the CFS quota apply to a multi-threaded container?](#101-how-does-the-cfs-quota-apply-to-a-multi-threaded-container)
- [102: How do requests and limits map to cgroup v2 files?](#102-how-do-requests-and-limits-map-to-cgroup-v2-files)
- [103: Why does a CPU request not guarantee CPU on a busy node?](#103-why-does-a-cpu-request-not-guarantee-cpu-on-a-busy-node)
- [104: What happens when a container approaches its memory limit?](#104-what-happens-when-a-container-approaches-its-memory-limit)
- [105: Why does a container with a lot of page cache not get OOMKilled right away?](#105-why-does-a-container-with-a-lot-of-page-cache-not-get-oomkilled-right-away)
- [106: How does swap interact with Kubernetes memory limits?](#106-how-does-swap-interact-with-kubernetes-memory-limits)
- [107: What scoring strategies does the scheduler offer for resources?](#107-what-scoring-strategies-does-the-scheduler-offer-for-resources)
- [108: What are the scheduler's filter and score phases?](#108-what-are-the-schedulers-filter-and-score-phases)
- [109: Why does the scheduler score by requests and not by usage?](#109-why-does-the-scheduler-score-by-requests-and-not-by-usage)
- [110: What does the descheduler do?](#110-what-does-the-descheduler-do)
- [111: What are the Cluster Autoscaler expanders?](#111-what-are-the-cluster-autoscaler-expanders)
- [112: What limits how fast the Cluster Autoscaler scales up?](#112-what-limits-how-fast-the-cluster-autoscaler-scales-up)
- [113: How does Karpenter choose which nodes to consolidate?](#113-how-does-karpenter-choose-which-nodes-to-consolidate)
- [114: What are Karpenter disruption budgets?](#114-what-are-karpenter-disruption-budgets)
- [115: How does Karpenter handle spot interruptions?](#115-how-does-karpenter-handle-spot-interruptions)
- [116: What is drift in Karpenter?](#116-what-is-drift-in-karpenter)
- [117: How do you measure pod startup latency?](#117-how-do-you-measure-pod-startup-latency)
- [118: What do the allocatedResources and resources status fields mean?](#118-what-do-the-allocatedresources-and-resources-status-fields-mean)
- [119: How does in-place resize interact with the scheduler?](#119-how-does-in-place-resize-interact-with-the-scheduler)
- [120: Why does an in-place memory decrease sometimes need a restart?](#120-why-does-an-in-place-memory-decrease-sometimes-need-a-restart)
- [121: How does the VPA recommender build its numbers?](#121-how-does-the-vpa-recommender-build-its-numbers)
- [122: How does the VPA handle OOM kills?](#122-how-does-the-vpa-handle-oom-kills)
- [123: What does the VPA admission controller do?](#123-what-does-the-vpa-admission-controller-do)
- [124: How does the HPA combine several metrics?](#124-how-does-the-hpa-combine-several-metrics)
- [125: How does the HPA treat pods that have no metrics or are not ready?](#125-how-does-the-hpa-treat-pods-that-have-no-metrics-or-are-not-ready)
- [126: Why is memory a poor HPA target for many apps?](#126-why-is-memory-a-poor-hpa-target-for-many-apps)
- [127: How do KEDA and a manual HPA conflict?](#127-how-do-keda-and-a-manual-hpa-conflict)
- [128: What does Node.js memory look like beyond the heap?](#128-what-does-nodejs-memory-look-like-beyond-the-heap)
- [129: How does a Node.js app read its cgroup memory limit?](#129-how-does-a-nodejs-app-read-its-cgroup-memory-limit)
- [130: How do you size Node.js worker count from the CPU limit?](#130-how-do-you-size-nodejs-worker-count-from-the-cpu-limit)
- [131: How does the libuv thread pool relate to CPU limits?](#131-how-does-the-libuv-thread-pool-relate-to-cpu-limits)
- [132: How do JVM ergonomics pick a garbage collector in a container?](#132-how-do-jvm-ergonomics-pick-a-garbage-collector-in-a-container)
- [133: What is the JVM ActiveProcessorCount flag?](#133-what-is-the-jvm-activeprocessorcount-flag)
- [134: How does the Topology Manager affect pod placement on a node?](#134-how-does-the-topology-manager-affect-pod-placement-on-a-node)
- [135: What are hugepages in a pod spec?](#135-what-are-hugepages-in-a-pod-spec)
- [136: What is the difference between a container and a pod sandbox overhead?](#136-what-is-the-difference-between-a-container-and-a-pod-sandbox-overhead)
- [137: How does the kubelet decide to garbage-collect images?](#137-how-does-the-kubelet-decide-to-garbage-collect-images)
- [138: What happens to a pod that writes too much to ephemeral storage?](#138-what-happens-to-a-pod-that-writes-too-much-to-ephemeral-storage)
- [139: Why can a liveness probe cause a restart storm under load?](#139-why-can-a-liveness-probe-cause-a-restart-storm-under-load)
- [140: How do PodDisruptionBudgets and preemption interact?](#140-how-do-poddisruptionbudgets-and-preemption-interact)
- [141: What is the difference between requests-based and usage-based cost allocation?](#141-what-is-the-difference-between-requests-based-and-usage-based-cost-allocation)
- [142: How do you find idle requested capacity across a cluster?](#142-how-do-you-find-idle-requested-capacity-across-a-cluster)
- [143: How do you plan a reserved or committed use discount?](#143-how-do-you-plan-a-reserved-or-committed-use-discount)
- [144: A service's p99 latency rose after someone removed its CPU limit. What do you check?](#144-a-services-p99-latency-rose-after-someone-removed-its-cpu-limit-what-do-you-check)
- [145: A batch job is OOMKilled only during the night. How do you find the cause?](#145-a-batch-job-is-oomkilled-only-during-the-night-how-do-you-find-the-cause)
- [146: The HPA shows a CPU target of 80 percent but does not scale. What do you check?](#146-the-hpa-shows-a-cpu-target-of-80-percent-but-does-not-scale-what-do-you-check)
- [147: The cluster reports 40 percent CPU usage but new pods stay pending. What is going on?](#147-the-cluster-reports-40-percent-cpu-usage-but-new-pods-stay-pending-what-is-going-on)
- [148: How do you protect one team from a noisy neighbor on a shared cluster?](#148-how-do-you-protect-one-team-from-a-noisy-neighbor-on-a-shared-cluster)
- [149: How would you tune a JVM service and a Node.js service running in the same cluster?](#149-how-would-you-tune-a-jvm-service-and-a-nodejs-service-running-in-the-same-cluster)
- [150: How do you choose between fixed node pools, the Cluster Autoscaler and Karpenter?](#150-how-do-you-choose-between-fixed-node-pools-the-cluster-autoscaler-and-karpenter)

---

# Easy Questions (1-50)

## 1: What is a resource request in Kubernetes?

A request is the amount of CPU or memory that the scheduler reserves for a container. The scheduler only places a pod on a node that has enough unreserved capacity to cover the sum of its containers' requests. A request is a guarantee for scheduling, but it does not cap what the container can use.

## 2: What is a resource limit in Kubernetes?

A limit is the maximum amount of CPU or memory a container can use. The kubelet enforces it through Linux cgroups on the node. CPU above the limit is throttled, and memory above the limit gets the container killed.

## 3: How do you set requests and limits on a container?

You set them under `resources` in the container spec. The example below asks for half a CPU core and 256 MiB of memory, and caps the container at one core and 512 MiB.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: api
spec:
  containers:
    - name: api
      image: registry.example.com/api:1.4.2
      resources:
        requests:
          cpu: 500m
          memory: 256Mi
        limits:
          cpu: "1"
          memory: 512Mi
```

## 4: What units does Kubernetes use for CPU?

CPU is measured in cores, and `1` means one core. The suffix `m` means millicores, so `250m` is a quarter of a core. Fractions such as `0.5` also work, but most teams write millicores to keep the values consistent.

## 5: What units does Kubernetes use for memory?

Memory is measured in bytes with a suffix. The binary suffixes `Ki`, `Mi` and `Gi` mean 1024-based units, so `512Mi` is 512 mebibytes. The decimal suffixes `k`, `M` and `G` are powers of 1000, so `512M` is slightly smaller than `512Mi`. Use the binary suffixes to avoid surprises.

## 6: How does the scheduler use requests?

The scheduler adds up the requests of the pods already on a node and compares that total with the node's allocatable capacity. Limits play no part in the placement decision. A node with large limits but small requests can still look empty to the scheduler, which is a common source of overcommit.

## 7: What happens when a container goes over its CPU limit?

The container is throttled, not killed. The kernel's CFS quota stops the container from using more CPU time in each scheduling period, so the process slows down and its latency goes up. You see this as throttling in container CPU metrics, not as a restart.

## 8: What happens when a container goes over its memory limit?

The kernel's out-of-memory killer ends a process inside the container. The kubelet then reports the container as terminated with reason `OOMKilled` and exit code 137, and it restarts the container according to the pod's restart policy.

## 9: How do you find out if a container was OOMKilled?

Run `kubectl describe pod` and look at the `Last State` section of the container, or read the reason from the status directly. The restart count also goes up each time the kill happens.

```bash
kubectl get pod api-7d9f8c6b5-x2k4p -o jsonpath='{.status.containerStatuses[0].lastState.terminated.reason}'
```

## 10: What is a QoS class in Kubernetes?

The Quality of Service class is a label that Kubernetes derives from the requests and limits of a pod. The kubelet uses it to decide which pods to evict first when a node runs low on memory. Pods do not set the class directly.

## 11: What are the three QoS classes?

The three classes are Guaranteed, Burstable and BestEffort. Guaranteed pods have requests equal to limits for every container. Burstable pods have at least one request or limit, but do not meet the Guaranteed rule. BestEffort pods have no requests or limits at all.

## 12: How do you check the QoS class of a pod?

Read the `qosClass` field from the pod status. The field is set by the API server when the pod is created.

```bash
kubectl get pod api-7d9f8c6b5-x2k4p -o jsonpath='{.status.qosClass}'
```

## 13: What is the metrics server?

The metrics server is an add-on that collects CPU and memory usage from the kubelets and exposes it through the metrics API. The `kubectl top` command and the Horizontal Pod Autoscaler both need it for resource metrics. Most managed clusters install it by default, but a self-managed cluster may need to add it.

## 14: How do you see live CPU and memory use for pods?

Use `kubectl top`. It shows usage from the metrics server, not requests or limits, so compare the output with your resource settings when you tune them.

```bash
kubectl top pods -n shop --containers
kubectl top nodes
```

## 15: What is allocatable capacity on a node?

Allocatable is the part of a node's capacity that pods can use. It equals the total capacity minus the amounts reserved for the operating system, the kubelet and the container runtime, and minus the eviction threshold. The scheduler uses allocatable, not raw capacity, when it places pods.

## 16: What are kube-reserved and system-reserved?

These are kubelet settings that set aside CPU and memory for Kubernetes system components and for operating system daemons. Without them, a busy node can starve the kubelet and the container runtime. You set them in the kubelet configuration file or through your cloud provider's node settings.

## 17: What is a LimitRange?

A LimitRange is a namespace object that sets default requests and limits for containers that do not declare their own. It can also set minimum and maximum values, so a team cannot request a 64 GiB container by mistake. It only applies at pod creation time and does not change running pods.

```yaml
apiVersion: v1
kind: LimitRange
metadata:
  name: defaults
  namespace: shop
spec:
  limits:
    - type: Container
      default:
        cpu: 500m
        memory: 512Mi
      defaultRequest:
        cpu: 100m
        memory: 128Mi
      max:
        cpu: "2"
        memory: 4Gi
```

## 18: What is a ResourceQuota?

A ResourceQuota caps the total resources that all objects in a namespace can use together. You can cap the sum of requests, the sum of limits, the number of pods, and other object counts. When a quota includes CPU or memory, every new pod must declare requests or limits, unless a LimitRange supplies defaults.

## 19: What is the Horizontal Pod Autoscaler?

The Horizontal Pod Autoscaler, or HPA, changes the replica count of a Deployment, StatefulSet or other scalable object. It compares the observed metric with a target and adjusts the replicas to match. It is built into Kubernetes and uses the `autoscaling/v2` API.

## 20: What does the HPA use as the basis for CPU utilization?

For a CPU target of `Utilization`, the HPA divides the pod's actual CPU usage by its CPU request. A target of 70 percent therefore means the pods should use 70 percent of what they requested. If a container has no request, the HPA cannot compute utilization for it.

## 21: What is the Vertical Pod Autoscaler?

The Vertical Pod Autoscaler, or VPA, recommends or sets the requests and limits of containers based on their observed usage. It is not part of core Kubernetes. You install it from the Kubernetes autoscaler project, and it runs as a set of controllers in the cluster.

## 22: What are the VPA update modes?

The VPA has modes such as `Off`, `Initial`, `Recreate` and `Auto`. `Off` only publishes recommendations and changes nothing. `Initial` sets resources when a pod is created but never changes running pods. `Recreate` evicts pods so that they restart with new values. `Auto` currently applies the recreate behavior, and newer VPA releases add an in-place mode, so check the modes that your VPA version supports.

## 23: What is the Cluster Autoscaler?

The Cluster Autoscaler adds nodes when pods are pending because no node has room, and removes nodes that stay underused for a while. It works with node groups or node pools that your cloud provider defines. It reacts to pending pods, so it does not see the actual CPU or memory use of running pods.

## 24: What is a node pool?

A node pool is a group of nodes that share the same machine type, labels, taints and scaling settings. Teams use separate pools for general workloads, memory-heavy jobs, GPU work and spot instances. Each pool can scale on its own.

## 25: What is bin packing?

Bin packing is the goal of placing pods on as few nodes as possible without overloading any of them. Tight packing reduces cost, but it leaves less room for spikes. The scheduler's scoring rules and your request sizes control how well the cluster packs.

## 26: What is a liveness probe?

A liveness probe checks whether a container is still working. If it fails enough times in a row, the kubelet restarts the container. Use it to recover from a deadlock, not to check dependencies, because a slow database would then cause restart loops across all replicas.

## 27: What is a readiness probe?

A readiness probe checks whether a container can take traffic. When it fails, the pod is removed from the Service endpoints, but the container is not restarted. Readiness is the right place to check that the app has loaded its config and can reach its critical dependencies.

## 28: What is a startup probe?

A startup probe runs first and holds off the liveness and readiness probes until it succeeds. It suits slow-starting apps, such as JVM services that load large caches at boot. Without it, a liveness probe with a short timeout can kill the app before it finishes starting.

## 29: What is a PodDisruptionBudget?

A PodDisruptionBudget, or PDB, limits how many pods of an app can be down at the same time during voluntary disruptions. Node drains and cluster upgrades respect it. It does not protect against crashes or node failures.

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

## 30: What is ephemeral storage in Kubernetes?

Ephemeral storage is the local disk that a container uses for its writable layer, logs and emptyDir volumes. You can set requests and limits for it, just like CPU and memory. A pod that writes more than its ephemeral storage limit is evicted.

## 31: What is a PriorityClass?

A PriorityClass gives a pod an integer priority. When the scheduler cannot place a high-priority pod, it can preempt lower-priority pods to make room. Use it to keep critical services running ahead of batch jobs when the cluster is full.

## 32: What does kubectl describe node show?

It shows the node's capacity, allocatable values, and the sum of requests and limits for the pods on it, under `Allocated resources`. It also lists the conditions, such as `MemoryPressure` and `DiskPressure`. This is the first place to look when pods are stuck in Pending.

```bash
kubectl describe node ip-10-0-12-44.ec2.internal
```

## 33: What is a DaemonSet?

A DaemonSet runs one pod on every node, or on every node that matches its selector. It suits agents such as log shippers and node monitors. Because each pod runs on each node, its resource requests add up across the cluster, so keep them small.

## 34: What is a cgroup?

A cgroup is a Linux kernel feature that groups processes and limits the resources they can use. Kubernetes uses cgroups to enforce CPU and memory limits. Most current nodes use cgroup v2, which has a unified hierarchy and different file names from v1.

## 35: What is CPU throttling?

CPU throttling happens when a container uses its full CFS quota before the period ends, so the kernel pauses it until the next period starts. The app then runs in short bursts with gaps, which adds latency even when the average CPU use looks low. The `container_cpu_cfs_throttled_periods_total` metric shows it.

## 36: What is a pod that stays in Pending because of resources?

It is a pod that the scheduler cannot place because no node has enough free allocatable CPU or memory for its requests. The event on the pod says something like `0/3 nodes are available: 3 Insufficient cpu`. Lower the requests, add nodes, or let the Cluster Autoscaler add capacity.

## 37: What is CrashLoopBackOff?

It is the status that appears when a container keeps exiting and the kubelet waits longer before each restart. An OOMKilled container, a failed liveness probe or an app that exits on startup can all cause it. Look at the last state and the logs of the previous container to find the cause.

```bash
kubectl logs api-7d9f8c6b5-x2k4p --previous
```

## 38: What is a node selector?

A node selector is a set of labels in the pod spec that a node must have before the scheduler places the pod there. It is the simplest way to pin a workload to a node pool, such as a pool with GPUs or a pool of spot instances.

```yaml
spec:
  nodeSelector:
    node.kubernetes.io/instance-type: m7i.xlarge
```

## 39: What are taints and tolerations?

A taint on a node repels pods that do not tolerate it. A toleration on a pod lets it run on a tainted node. Teams use taints to reserve a node pool for a specific workload, such as a pool of spot nodes that should only run batch jobs.

## 40: What is a Deployment's replica count?

It is the number of identical pods that the Deployment keeps running. Tuning the replica count and the per-pod resources together controls the total capacity. A high replica count with large requests can use up a whole node pool quickly.

## 41: Why does a pod with no requests set get placed anywhere?

The scheduler treats a container with no request as needing zero CPU and memory, so it can fit on any node. If a LimitRange sets a default request, that default is used instead. Pods with no requests and no limits are also the first to be evicted under node pressure.

## 42: What is a vCPU?

A vCPU is a virtual CPU that a cloud provider exposes to a virtual machine. On many instance types, one vCPU is one hyperthread, not a full physical core. Kubernetes sees vCPUs as cores in the node's capacity, so a `4` in the node capacity means four vCPUs.

## 43: How do you check the capacity of all nodes at once?

Use a custom column output with `kubectl get nodes`, or ask for the node's `status.capacity` and `status.allocatable` fields. This gives a quick view of how much room each node has before you change any settings.

```bash
kubectl get nodes -o custom-columns=NAME:.metadata.name,CPU:.status.allocatable.cpu,MEM:.status.allocatable.memory
```

## 44: What is memory pressure on a node?

Memory pressure means that the node's available memory has dropped below an eviction threshold. The kubelet then sets the `MemoryPressure` condition and starts evicting pods. Pods are chosen by QoS class, then by how far their memory use is above their requests.

## 45: What is a Node.js heap limit in a container?

The Node.js heap limit is the maximum size of the V8 heap, which holds most JavaScript objects. It is separate from the container memory limit. A Node.js process can use more memory than its heap limit, through buffers and native code, so a container limit that matches the heap limit will still get OOMKilled.

## 46: How do you set the Node.js heap limit?

Pass the `--max-old-space-size` flag, with a value in megabytes, to the node command. Leave headroom below the container limit for non-heap memory. Setting it explicitly avoids relying on how a given Node.js version detects container limits.

```yaml
containers:
  - name: api
    image: registry.example.com/api:1.4.2
    command: ["node", "--max-old-space-size=768", "server.js"]
    resources:
      limits:
        memory: 1Gi
```

## 47: Why do JVM apps in containers need special handling?

Older JVMs sized their heap from the node's memory instead of the container's limit, so they could use far more memory than the container allowed. Modern JVMs, from Java 10 and later and from later updates of Java 8, read cgroup limits. The default heap is then a percentage of the limit, usually 25 percent.

## 48: What is the JVM flag to size the heap as a share of the container limit?

Use `-XX:MaxRAMPercentage`. It sets the maximum heap as a percentage of the memory the container can use. For example, `-XX:MaxRAMPercentage=75.0` leaves room for metaspace, thread stacks and native memory.

## 49: What is spot capacity in a cluster?

Spot capacity is cloud compute that the provider can reclaim with short notice, at a lower price than on-demand. In Kubernetes, teams place fault-tolerant workloads on a spot node pool and tolerate the taint that keeps other pods away. Pods on spot nodes must handle sudden termination.

## 50: Why does right-sizing matter for cost?

Cloud bills follow the nodes you run, and nodes follow the requests you set. Requests that are much larger than real usage leave nodes mostly empty while you still pay for them. Right-sizing means setting requests close to observed usage, with a margin for spikes, so the cluster can pack pods tighter.

# Moderate Questions (51-100)

## 51: How does the HPA calculate the desired replica count?

The HPA computes the ratio of the current metric value to the target value, multiplies the current replica count by that ratio, and rounds up. For example, 6 replicas at 90 percent CPU with a 60 percent target give 9 replicas. The HPA skips changes when the ratio is within a tolerance band, which is 10 percent by default.

## 52: Why does the HPA not scale when a pod has no CPU request?

For `Utilization` targets, the HPA needs a request to turn absolute CPU usage into a percentage. Pods without a request are excluded from the calculation, and the HPA reports a missing-request condition. Set requests on every container in the scaled workload, and check the HPA status for `FailedGetResourceMetric` events.

## 53: What are HPA scaling behaviors?

The `behavior` field in `autoscaling/v2` lets you set separate rules for scaling up and scaling down. You can set a stabilization window, a policy that limits how many pods can be added or removed in a period, and the policy selection rule. This stops flapping and lets you scale down slowly while scaling up quickly.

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
  maxReplicas: 30
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 65
  behavior:
    scaleDown:
      stabilizationWindowSeconds: 300
      policies:
        - type: Percent
          value: 10
          periodSeconds: 60
```

## 54: What is the default scale-down stabilization window of the HPA?

The default is 300 seconds. The HPA uses the highest recommendation from the last five minutes before it scales down, so a short dip in load does not remove pods that are needed a minute later. The scale-up window defaults to 0 seconds.

## 55: How do you autoscale on a metric other than CPU or memory?

Use a `Pods`, `Object` or `External` metric type. These need a metrics adapter, such as the Prometheus Adapter, or a provider that serves the custom metrics API or the external metrics API. The metric must be registered with the adapter before the HPA can read it.

## 56: What is KEDA?

KEDA is the Kubernetes Event-driven Autoscaling project. It adds a `ScaledObject` resource that scales a workload from event sources such as queue length, Kafka lag or a cron schedule. KEDA creates and manages an HPA under the hood, and it can scale a workload to zero when there is no work.

## 57: How do you write a KEDA ScaledObject for a queue?

Point the `scaleTargetRef` at the Deployment, set the replica bounds, and add a trigger for the queue. The example below scales the worker from 0 to 50 replicas, based on the length of a RabbitMQ queue.

```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: email-worker
spec:
  scaleTargetRef:
    name: email-worker
  minReplicaCount: 0
  maxReplicaCount: 50
  cooldownPeriod: 300
  triggers:
    - type: rabbitmq
      metadata:
        protocol: amqp
        queueName: emails
        mode: QueueLength
        value: "20"
      authenticationRef:
        name: rabbitmq-auth
```

## 58: What does the cooldown period do in KEDA?

The cooldown period is the time KEDA waits after the last active trigger before it scales a workload down to zero. The default is 300 seconds. Scaling between zero and one replica is the only part controlled by KEDA. Scaling above one replica is left to the HPA that KEDA creates.

## 59: What is the Vertical Pod Autoscaler recommender?

The recommender watches resource usage history and computes target, lower bound and upper bound values for each container. It stores the output in the VPA object's status. You can read these values with `kubectl describe vpa` to compare them with your current requests before you enable any update mode.

## 60: Why is it a bad idea to combine the HPA and the VPA on CPU or memory?

Both controllers react to the same signal. The VPA changes requests, which changes the utilization the HPA computes, and the HPA changes replica counts, which changes the per-pod usage the VPA sees. The two can fight each other and cause constant churn. A common pattern is to let the HPA use custom metrics, such as requests per second, while the VPA manages requests.

## 61: What does the Cluster Autoscaler's scale-down-utilization-threshold do?

It sets the utilization level below which a node counts as underused. The default is 0.5, which means a node with less than half of its requested capacity in use is a candidate for removal. The node must stay below the threshold for the unneeded time, which defaults to 10 minutes, before it is removed.

## 62: Why does the Cluster Autoscaler not remove a node that has few pods on it?

A node stays when one of its pods cannot move. Common blockers are pods with local storage, pods that have a restrictive PodDisruptionBudget, pods without a controller, and pods with the safe-to-evict annotation set to false. Check the `cluster-autoscaler.kubernetes.io/scale-down-disabled` annotation and the autoscaler's status configmap for the reason.

## 63: What is Karpenter?

Karpenter is a node provisioner that launches nodes directly from the cloud provider's API when pods are pending. It does not need fixed node groups. You describe the allowed instance types and limits in a NodePool, and Karpenter picks the cheapest instance that fits the pending pods. On AWS, it also uses an EC2NodeClass for the node details.

## 64: What is a Karpenter NodePool?

A NodePool defines the constraints for the nodes Karpenter can create. It lists the requirements, such as instance families, capacity type and architecture. It also sets limits on total CPU and memory, and the disruption rules that control when nodes are replaced or removed.

```yaml
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: general
spec:
  template:
    spec:
      requirements:
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["spot", "on-demand"]
        - key: karpenter.k8s.aws/instance-category
          operator: In
          values: ["c", "m"]
      nodeClassRef:
        group: karpenter.k8s.aws
        kind: EC2NodeClass
        name: default
  limits:
    cpu: "400"
  disruption:
    consolidationPolicy: WhenEmptyOrUnderutilized
    consolidateAfter: 1m
```

## 65: What is consolidation in Karpenter?

Consolidation looks for nodes that can be emptied, or that can be replaced by a cheaper node, and then moves their pods and removes the old nodes. It is how Karpenter keeps the fleet tight after load drops. The disruption budget on the NodePool limits how many nodes can be consolidated at once.

## 66: What is the difference between the Cluster Autoscaler and Karpenter?

The Cluster Autoscaler scales fixed node groups that you define up front. Karpenter provisions individual nodes that match the pending pods' needs, and it picks instance types on its own. Karpenter usually packs the cluster tighter and starts nodes faster, but it has more moving parts to manage.

## 67: How do pending pods trigger node creation?

A pod that the scheduler cannot place gets the `Unschedulable` condition. The Cluster Autoscaler or Karpenter sees the pod, simulates how it would fit on a new node, and then requests that node from the cloud provider. The pod stays pending until the node joins and the scheduler binds it.

## 68: What are topology spread constraints?

Topology spread constraints tell the scheduler how evenly pods should spread across zones or nodes. You set a `maxSkew` and a `topologyKey`. They help with availability, but they can also stop the scheduler from packing pods, so set them with the cost trade-off in mind.

```yaml
spec:
  topologySpreadConstraints:
    - maxSkew: 1
      topologyKey: topology.kubernetes.io/zone
      whenUnsatisfiable: ScheduleAnyway
      labelSelector:
        matchLabels:
          app: api
```

## 69: What is pod anti-affinity used for?

Pod anti-affinity tells the scheduler to avoid placing pods with certain labels on the same node or zone. It spreads replicas for availability. A required rule that is too strict can leave pods pending, so most teams use the preferred form.

## 70: What is overprovisioning with pause pods?

Overprovisioning runs low-priority placeholder pods that hold spare capacity. When a real pod needs room, the scheduler preempts a placeholder right away, so the real pod starts without waiting for a new node. The placeholders use a PriorityClass with a value below zero or below your normal workloads.

## 71: Why do pods sometimes take minutes to start on a new node?

The node must boot, join the cluster, pull the image, and run the init containers and probes. Large images, slow startup probes and cold node boots all add time. Pre-pulled images, smaller images and overprovisioning shorten the wait.

## 72: What is the effective request of a pod with init containers?

The scheduler uses the larger of two values for each resource. One is the largest single init container request. The other is the sum of all regular container requests. Pod overhead is added to that value. An init container that asks for a lot of memory can make the whole pod expensive to place.

## 73: What is a restartable init container?

A restartable init container is an init container with `restartPolicy: Always`. It starts before the main containers and keeps running alongside them, which is how Kubernetes models sidecars. Its requests count toward the pod total during the whole life of the pod, so size it with that in mind.

## 74: How do you find the real memory use of a container?

Use `container_memory_working_set_bytes` from cAdvisor. The kubelet uses this value for eviction and `kubectl top` shows it too. It includes some file cache, so it can be higher than the resident set size that a process reports.

## 75: What is the difference between working set and RSS?

Resident set size, or RSS, counts the physical memory that a process holds. The working set is the cgroup usage minus inactive file cache. It is roughly RSS plus active file cache, and it is the number the kubelet uses for eviction decisions.

## 76: How do you query CPU requests versus usage in Prometheus?

Compare `kube_pod_container_resource_requests` with the usage rate from cAdvisor. The query below shows the ratio of CPU usage to CPU requests for each container over the last hour. A value far below 1 means the request is too big.

```promql
sum by (namespace, pod, container) (
  rate(container_cpu_usage_seconds_total{container!=""}[1h])
)
/
sum by (namespace, pod, container) (
  kube_pod_container_resource_requests{resource="cpu", container!=""}
)
```

## 77: Should you set CPU limits at all?

It depends on the workload. Without a CPU limit, a container can use idle CPU on the node, which helps latency. The cost is noisy neighbors when many pods burst at once. Some teams set CPU requests only, and keep memory limits, because memory cannot be shared safely without a cap.

## 78: Why can CPU limits cause latency even at low average usage?

A limit is enforced per scheduling period, which is 100 ms by default. A multi-threaded app can use the whole quota in a few milliseconds, then wait for the rest of the period. The average CPU use looks low, but requests stall during the pause. Check the throttling metric before you blame the app.

## 79: What is the CFS period in Kubernetes?

CFS, the Completely Fair Scheduler, enforces a quota of CPU time within a fixed period. Kubernetes uses a period of 100 ms. A limit of 500m gives the container 50 ms of CPU time in each 100 ms period, spread across all of its threads.

## 80: What is memory overcommit on a node?

Overcommit means the sum of memory limits on a node is higher than its allocatable memory. Requests always fit, but limits do not. Overcommit saves money because pods rarely hit their limits together, but a busy period can cause evictions or OOM kills across many pods at once.

## 81: How does the kubelet choose which pod to evict under memory pressure?

It first looks at pods whose usage is above their requests, then ranks them by priority, and then by how much they use above requests. BestEffort pods are evicted first, and Guaranteed pods last. Pods are evicted one at a time, and the kubelet checks the signal again before it evicts more.

## 82: What are soft and hard eviction thresholds?

A hard threshold causes immediate eviction when a signal drops below the value, such as `memory.available` under 100 MiB. A soft threshold waits for a grace period before it evicts. Soft thresholds let pods handle the pressure before the node has to act.

## 83: What is the OOM score adjustment?

It is a Linux value that changes how likely the kernel is to pick a process when memory runs out. Kubernetes sets the value by QoS class, so BestEffort containers have the highest score and Guaranteed containers the lowest. The kernel uses this when the node itself runs out of memory, not when a container hits its own limit.

## 84: How do you change requests on a running pod in place?

The resize subresource lets you patch the CPU and memory of a running container without a restart, if its resize policy allows it. It arrived as beta in 1.33, and in-place resize is stable in 1.35. The `kubectl patch` command below sends the change to the resize subresource.

```bash
kubectl patch pod api-7d9f8c6b5-x2k4p --subresource resize --patch \
  '{"spec":{"containers":[{"name":"api","resources":{"requests":{"cpu":"750m"},"limits":{"cpu":"1500m"}}}}]}'
```

## 85: What is the resizePolicy field?

The `resizePolicy` field is per container and per resource. Each entry sets `restartPolicy` to `NotRequired` or `RestartContainer`. `NotRequired` tries to apply the change in place, and `RestartContainer` restarts that container when the value changes. Use `RestartContainer` for memory on runtimes that cannot shrink memory safely.

```yaml
containers:
  - name: api
    image: registry.example.com/api:1.4.2
    resizePolicy:
      - resourceName: cpu
        restartPolicy: NotRequired
      - resourceName: memory
        restartPolicy: RestartContainer
    resources:
      requests:
        cpu: 500m
        memory: 512Mi
      limits:
        cpu: "1"
        memory: 1Gi
```

## 86: How do you check whether a resize is pending?

Look at the pod's conditions for `PodResizePending` and `PodResizeInProgress`. A `PodResizePending` reason of `Deferred` means the kubelet may apply the change later, and `Infeasible` means the node cannot fit it.

```bash
kubectl get pod api-7d9f8c6b5-x2k4p -o jsonpath='{.status.conditions}'
```

## 87: Why would an in-place CPU increase fail?

The node may not have enough free allocatable CPU for the new request. The kubelet checks the request against the node's capacity before it applies the change. The pod then stays with its old values and reports the pending condition.

## 88: What is the restart behavior of a memory limit decrease?

Lowering a memory limit is harder than raising it, because the kernel may need to reclaim memory from the running process. Under the `NotRequired` policy, the kubelet tries to apply the change, but it can keep the request pending if the current usage is too high. Plan memory decreases with a rollout or a restart.

## 89: What is the Pod Level Resources feature?

Pod Level Resources let you set one CPU and memory budget for the whole pod, instead of one per container. The pod budget is the upper limit for the sum of the containers. It was beta in 1.34 and on by default. In-place resize for pod-level resources was added as alpha in 1.35 and moved to beta in 1.36.

## 90: What is a PodOverhead?

PodOverhead is the extra CPU and memory that a runtime class uses for its own sandbox, such as a micro-VM or a sandboxed container runtime. The overhead is set in the RuntimeClass and added to the pod's requests and limits. Without it, the scheduler underestimates the real cost of the pod.

## 91: How do you set a default request for an entire namespace?

Create a LimitRange with a `defaultRequest` for containers and a `default` for limits. Every container that does not set its own values gets these defaults. Teams use this to avoid pods without requests, which the scheduler and eviction logic handle poorly.

## 92: What is a LimitRange max limit-to-request ratio?

The `maxLimitRequestRatio` field caps how far a limit can be above its request. A ratio of 2 means a limit can be at most twice the request. It stops a pod from asking for a small request and a huge limit, which would overcommit the node without the scheduler noticing.

```yaml
spec:
  limits:
    - type: Container
      maxLimitRequestRatio:
        cpu: "4"
        memory: "1"
```

## 93: How do you cap GPU usage in a namespace?

Add the GPU resource name to a ResourceQuota, such as `requests.nvidia.com/gpu`. The quota blocks new pods that would go over the cap. GPU resources are extended resources, so they must be set in requests and limits with the same value.

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: gpu-budget
  namespace: ml
spec:
  hard:
    requests.nvidia.com/gpu: "8"
```

## 94: What is the CPU Manager static policy?

The static policy gives Guaranteed pods that request whole CPU cores exclusive access to those cores. It avoids cache sharing and scheduling noise for latency-sensitive work. The kubelet must be set to this policy, and only pods with integer CPU requests get the exclusive cores.

## 95: What are the Node.js signs of CPU throttling?

The event loop lag grows, and request latency rises even when the average CPU use looks fine. Node.js runs JavaScript on one main thread, so a throttled container stalls the whole process. Measure event loop delay with `perf_hooks` and compare it with the throttling metric.

```javascript
const { monitorEventLoopDelay } = require("node:perf_hooks");

const histogram = monitorEventLoopDelay({ resolution: 20 });
histogram.enable();

setInterval(() => {
  console.log("p99 event loop delay ms", histogram.percentile(99) / 1e6);
  histogram.reset();
}, 10000).unref();
```

## 96: How should Node.js workers match a CPU limit?

Node.js runs one main thread per process, so a 2 CPU limit gives you two useful processes, not one process with two threads. Run one Node.js process per core, using the cluster module or several pods, and set the request to match. Worker threads can help with CPU-heavy tasks, but they still count toward the same limit.

## 97: What is graceful shutdown in Kubernetes?

When a pod is deleted, Kubernetes sends SIGTERM to the container, waits for `terminationGracePeriodSeconds`, and then sends SIGKILL. The app should stop accepting new requests, finish in-flight work and exit. A preStop hook can delay the SIGTERM while the endpoint is removed from the Service.

## 98: What is the default terminationGracePeriodSeconds?

The default is 30 seconds. Long-running jobs or apps with slow drains need a larger value. Set it to a number longer than the app's normal shutdown time, or the kubelet kills the container before it finishes its work.

## 99: How do you find pods that request far more than they use?

Use a recommender such as the VPA in `Off` mode, or a tool such as Goldilocks, which reads VPA recommendations for each namespace. Compare the recommended values with the current requests, and look at the trend over a week, not one hour. Tune requests in small steps and watch latency and error rates after each change.

## 100: What is the biggest risk of over-tight memory requests?

Tight requests let the scheduler pack too many pods onto a node. When usage rises, the node hits memory pressure, and the kubelet evicts pods, including ones that are healthy. The fix is to keep requests near the steady-state usage and set the memory limit a bit higher for bursts.

# Advanced Questions (101-150)

## 101: How does the CFS quota apply to a multi-threaded container?

The quota is shared by all threads in the cgroup, not by each thread. A container with a 1 CPU limit and 8 busy threads uses up its 100 ms quota in about 12.5 ms of wall time, then all threads sleep until the next period. This is why a multi-threaded service can be throttled hard while its average CPU looks moderate.

## 102: How do requests and limits map to cgroup v2 files?

The CPU request becomes `cpu.weight`, which only matters when the node is contended. The CPU limit becomes `cpu.max`, written as a quota and a period, such as `50000 100000` for 500m. The memory limit becomes `memory.max`, and the memory request is used for scheduling and eviction ranking, not as a hard cgroup setting.

## 103: Why does a CPU request not guarantee CPU on a busy node?

A request is a relative weight, so a container with a 500m request gets its fair share of contended CPU, not a reserved slice. Unused CPU is shared out by weight. Only the static CPU Manager policy gives exclusive cores, and only to Guaranteed pods with whole-core requests.

## 104: What happens when a container approaches its memory limit?

The kernel first reclaims page cache inside the cgroup, because clean file pages can be dropped cheaply. The process is only killed when it cannot free enough memory. A container can sit near its limit for a long time with no kill, which is why a high working set alone does not prove a leak.

## 105: Why does a container with a lot of page cache not get OOMKilled right away?

Page cache counts toward `memory.current`, but the kernel reclaims it when the cgroup nears `memory.max`. The working set metric subtracts inactive file cache for the same reason. If your app reads large files, watch the anonymous memory and the working set, not raw cgroup usage.

## 106: How does swap interact with Kubernetes memory limits?

By default the kubelet does not allow swap for containers. The `NodeSwap` feature lets nodes use swap on Linux with cgroup v2, and its default `LimitedSwap` behavior gives each container swap in proportion to its memory request. Swap can hide memory pressure, so latency-sensitive services usually run without it.

## 107: What scoring strategies does the scheduler offer for resources?

The NodeResourcesFit plugin has `LeastAllocated`, which is the default and spreads load, `MostAllocated`, which packs pods onto busy nodes, and `RequestedToCapacityRatio`, which lets you shape the curve yourself. Choose the strategy in a scheduler profile, and match it to whether your cluster should pack tightly or spread for headroom.

```yaml
apiVersion: kubescheduler.config.k8s.io/v1
kind: KubeSchedulerConfiguration
profiles:
  - schedulerName: packing-scheduler
    pluginConfig:
      - name: NodeResourcesFit
        args:
          scoringStrategy:
            type: MostAllocated
            resources:
              - name: cpu
                weight: 1
              - name: memory
                weight: 1
```

## 108: What are the scheduler's filter and score phases?

Filter plugins remove nodes that cannot run the pod, for example because the requests do not fit, the taints are not tolerated, or the topology rules fail. Score plugins rank the remaining nodes, and the scheduler picks the highest score. Resource requests appear in both phases, so a request mistake affects placement twice.

## 109: Why does the scheduler score by requests and not by usage?

Requests are declared up front, so the scheduler can make decisions without live metrics. Live usage changes quickly and is not always available. The gap between requests and usage is the main reason clusters look full on paper while the nodes are mostly idle.

## 110: What does the descheduler do?

The descheduler evicts running pods that no longer fit the placement rules, such as pods on overloaded nodes, pods that break topology spread, or pods that could be packed onto fewer nodes. The default scheduler never moves running pods on its own, so the descheduler helps after nodes are added or labels change. Its evictions still respect PodDisruptionBudgets.

## 111: What are the Cluster Autoscaler expanders?

An expander decides which node group to scale up when several groups could take the pending pods. The built-in options include `random`, `most-pods`, `least-waste`, `price` and `priority`. `least-waste` is a common choice for cost, because it picks the group that leaves the least unused CPU and memory.

## 112: What limits how fast the Cluster Autoscaler scales up?

Scale-up is bounded by the node group's maximum size, the cloud quota, and the time it takes a node to become ready. Pending pods can wait through several scan intervals, and nodes that fail to join are marked as unhealthy and retried later. Long provisioning times make overprovisioning and pre-pulled images worth the extra cost.

## 113: How does Karpenter choose which nodes to consolidate?

Karpenter first looks for empty nodes and deletes them. Then it looks for a single node whose pods can move elsewhere, and then for a set of nodes that can be replaced by one cheaper node. It checks PodDisruptionBudgets and the NodePool disruption budget before each action, so the process is slow on purpose.

## 114: What are Karpenter disruption budgets?

A disruption budget limits how many nodes Karpenter can disrupt at once, for a given reason such as consolidation, drift or expiration. You can set it as a count or a percentage, and it can apply only during certain time windows. Use it to keep a fleet stable during business hours.

```yaml
spec:
  disruption:
    consolidationPolicy: WhenEmptyOrUnderutilized
    consolidateAfter: 5m
    budgets:
      - nodes: "10%"
      - nodes: "0"
        schedule: "0 9 * * mon-fri"
        duration: 8h
        reasons:
          - Underutilized
```

## 115: How does Karpenter handle spot interruptions?

On AWS, Karpenter reads interruption notices from an SQS queue that receives events from EventBridge. When a spot instance gets a notice, Karpenter cordons and drains the node and starts a replacement. Pods get the usual termination grace period, so the app still needs graceful shutdown.

## 116: What is drift in Karpenter?

Drift happens when a node no longer matches its NodePool or EC2NodeClass, for example after a change to the AMI, the subnet or the requirements. Karpenter replaces drifted nodes through the same disruption budget that governs consolidation. Drift is how a config change rolls out to existing nodes.

## 117: How do you measure pod startup latency?

Measure the time from pod creation to the Ready condition, and split it into scheduling, image pull, container start and probe success. Scheduling and node provisioning are visible in events, and image pulls in the kubelet logs. Splitting the latency tells you whether to fix the scheduler, the registry or the probes.

## 118: What do the allocatedResources and resources status fields mean?

The `status.containerStatuses[].allocatedResources` field shows what the kubelet has accepted for the container. The `status.containerStatuses[].resources` field shows what the kubelet has applied to the running cgroup. During a resize, the two can differ, and a gap that stays open means the change is still pending or failed.

## 119: How does in-place resize interact with the scheduler?

The scheduler accounts for a pod's allocated resources, not its desired ones, when it places other pods. If a resize would increase a pod's request past what the node can hold, the kubelet defers or rejects it. The scheduler does not move the pod, so a resize can only use the room that is already on that node.

## 120: Why does an in-place memory decrease sometimes need a restart?

The kernel cannot force a process to give back anonymous memory it still needs. A limit lower than the current working set can keep the kernel reclaiming, and the app may slow down or fail. Many runtimes also size their heaps at startup, so they do not notice a smaller limit, and a restart is the reliable way to apply it.

## 121: How does the VPA recommender build its numbers?

It keeps histograms of CPU and memory usage per container, with samples weighted to decay over time, so recent usage counts more. The target, lower bound and upper bound come from percentiles of those histograms, with a safety margin added. This makes the recommendation stable but slow to react to a sudden change in load.

## 122: How does the VPA handle OOM kills?

The VPA watches for OOM events and bumps the memory recommendation above the value that was exceeded. The bump is a ratio with a minimum step, so repeated kills raise the value quickly. This stops a memory leak from looking like a steady state, but it also hides the leak, so alert on the bumps.

## 123: What does the VPA admission controller do?

The admission controller is a mutating webhook. When a new pod matches a VPA, it rewrites the pod's requests and limits to the current recommendation before the pod is stored. This is how the VPA applies its values to new pods, even in `Initial` mode.

## 124: How does the HPA combine several metrics?

The HPA computes a desired replica count for each metric and uses the largest one. A single busy metric can therefore drive scale-out even when others are quiet. Scale-down only happens when every metric agrees the load has dropped.

## 125: How does the HPA treat pods that have no metrics or are not ready?

When it scales up, the HPA treats unready pods and pods with missing metrics as using 0 percent of their target. When it scales down, it treats them as using 100 percent. This keeps the HPA from acting on incomplete data in the direction that adds risk.

## 126: Why is memory a poor HPA target for many apps?

Memory often rises with cache and heap growth, and it does not drop when a pod is removed. A Node.js or JVM process can keep its heap after load falls, so the HPA keeps adding pods. Scale on a load signal, such as requests per second or queue depth, and use memory only as a guard.

## 127: How do KEDA and a manual HPA conflict?

Only one controller should own the replica count of a workload. If an HPA already targets a Deployment, KEDA refuses to create a second HPA for it, and the two would fight over the replicas. Move the scaling rules into the ScaledObject, and delete the old HPA.

## 128: What does Node.js memory look like beyond the heap?

Node.js uses memory for the V8 heap, for code and metadata outside the heap, for buffers in the `ArrayBuffer` store, and for native libraries. `process.memoryUsage()` reports `rss`, `heapTotal`, `heapUsed` and `external`. A leak test should watch `rss` and `external` as well as `heapUsed`.

## 129: How does a Node.js app read its cgroup memory limit?

On cgroup v2, the limit is in `/sys/fs/cgroup/memory.max`, and the value `max` means no limit. Reading it at startup lets an app size its heap or caches from the real limit. This is a useful check, but the flag still needs to come from the deployment, not from guessing.

```javascript
const fs = require("node:fs");
const v8 = require("node:v8");

function containerMemoryLimit() {
  try {
    const raw = fs.readFileSync("/sys/fs/cgroup/memory.max", "utf8").trim();
    return raw === "max" ? null : Number(raw);
  } catch {
    return null;
  }
}

const limit = containerMemoryLimit();
const heapLimit = v8.getHeapStatistics().heap_size_limit;
console.log({
  containerLimitMiB: limit && limit / 2 ** 20,
  heapLimitMiB: heapLimit / 2 ** 20,
});
```

## 130: How do you size Node.js worker count from the CPU limit?

`os.availableParallelism()` reports the CPUs the process may run on, and it may not reflect a CFS quota. A pod with a 2 CPU limit on a 64 core node can still see 64 CPUs. Pass the worker count in as an environment variable that the deployment sets from the limit, and keep the default for local runs.

## 131: How does the libuv thread pool relate to CPU limits?

Node.js uses the libuv thread pool for file system calls, DNS lookups, some crypto and zlib work. The default size is 4 threads, set by `UV_THREADPOOL_SIZE`. Raising it past the CPU limit adds context switches and throttling, so size it against the real CPU budget.

## 132: How do JVM ergonomics pick a garbage collector in a container?

The JVM treats the machine as server class only when it has at least 2 CPUs and about 2 GB of memory, as seen through cgroup limits. Below that, it picks the Serial collector. A small container can therefore get a different GC than a large node, so set `-XX:+UseG1GC` or `-XX:+UseSerialGC` explicitly when you test small pods.

## 133: What is the JVM ActiveProcessorCount flag?

`-XX:ActiveProcessorCount` overrides how many CPUs the JVM thinks it has. The JVM uses this number to size its garbage collector threads, its JIT compiler threads and its common fork-join pool. Set it when the cgroup CPU limit does not match the work the process should do.

## 134: How does the Topology Manager affect pod placement on a node?

The Topology Manager aligns CPU, memory and device allocations to the same NUMA node. Its policies are `none`, `best-effort`, `restricted` and `single-numa-node`. Strict policies can reject pods that would otherwise run, so they are used for latency-sensitive workloads on dedicated pools.

## 135: What are hugepages in a pod spec?

Hugepages are large memory pages, such as 2Mi or 1Gi, that the node reserves at boot. A pod asks for them with a `hugepages-2Mi` resource. For hugepages, the request and limit must be equal, and the node must have pre-allocated them.

```yaml
resources:
  requests:
    hugepages-2Mi: 512Mi
    memory: 256Mi
  limits:
    hugepages-2Mi: 512Mi
    memory: 256Mi
```

## 136: What is the difference between a container and a pod sandbox overhead?

A pod sandbox is the set of namespaces and the runtime process that wraps the containers. Sandboxed runtimes, such as Kata Containers, run each pod in a micro-VM, which uses memory and CPU outside the containers. PodOverhead records that cost so the scheduler sees the full footprint.

## 137: How does the kubelet decide to garbage-collect images?

The kubelet starts image garbage collection when disk usage passes the high threshold, which defaults to 85 percent, and removes unused images until usage drops to the low threshold, which defaults to 80 percent. This keeps the node disk from filling with old images. Image garbage collection does not remove images that a running pod uses.

## 138: What happens to a pod that writes too much to ephemeral storage?

The kubelet measures the writable layer, logs and emptyDir volumes. When a pod goes over its ephemeral storage limit, the kubelet evicts it and sets a reason such as `Evicted` with a message about ephemeral storage. Node-level disk pressure can also evict pods that are within their own limits.

## 139: Why can a liveness probe cause a restart storm under load?

A liveness probe that calls a dependency or that has a short timeout fails when the pod is slow, not broken. The kubelet then restarts the container, which adds a cold start and more load on the remaining pods. Keep liveness checks local, use a readiness probe for dependencies, and set timeouts above normal tail latency.

## 140: How do PodDisruptionBudgets and preemption interact?

The scheduler tries to pick victims whose removal does not break a PodDisruptionBudget, but it can still preempt if no other choice works. PDBs are a best effort for preemption, not a hard guarantee. For critical pods, use a higher PriorityClass and a PDB together.

## 141: What is the difference between requests-based and usage-based cost allocation?

Requests-based allocation charges each team for the CPU and memory it asked for, which matches what the scheduler reserved. Usage-based allocation charges for what was consumed, which rewards right-sizing but is harder to predict. Many teams use requests for the bill and usage for reports that drive tuning.

## 142: How do you find idle requested capacity across a cluster?

Compare the sum of requests with the sum of usage per namespace and workload, then multiply the gap by the cost per unit from the node pricing. OpenCost and similar tools can do this per label. Look at the gap over several weeks, because short-term dips hide peak needs.

## 143: How do you plan a reserved or committed use discount?

Commit only to the baseline that the cluster needs all the time, after right-sizing. Use the Cluster Autoscaler or Karpenter for the rest, with spot capacity for fault-tolerant work. Buying commitments before right-sizing locks in waste.

## 144: A service's p99 latency rose after someone removed its CPU limit. What do you check?

First check whether the rise is from contention, by looking at node CPU saturation and the latency of pods on the same nodes. Compare the pod's CPU usage with the node's free capacity, and check whether the app now uses more threads than it did. Restore a limit or raise the request if noisy neighbors are the cause, and document the choice.

## 145: A batch job is OOMKilled only during the night. How do you find the cause?

Check the job's memory usage history for the same window, and see whether another job or a larger data set runs at night. Look at the node's memory pressure events, because the kernel might kill the process when the node is short. Raise the request for the job, and set the limit with some headroom above the observed peak.

## 146: The HPA shows a CPU target of 80 percent but does not scale. What do you check?

Check whether every container in the pods has a CPU request, because the HPA needs one for utilization. Check the metrics server and the `ScalingActive` condition on the HPA. Look at the `maxReplicas` value and the scaling behavior, since a stabilization window or a max-replicas cap can hold the count steady.

## 147: The cluster reports 40 percent CPU usage but new pods stay pending. What is going on?

Requests are probably high, even though usage is low. The scheduler works from the sum of requests, so the nodes look full while they are mostly idle. Right-size the requests, or set up a LimitRange and a quota that match real usage, and check the taints and node selectors for pods that cannot use the free nodes.

## 148: How do you protect one team from a noisy neighbor on a shared cluster?

Give each team a namespace with a ResourceQuota, a LimitRange for defaults, and its own priority and pool when needed. Set CPU limits where a burst would hurt others, and keep memory limits in place for everyone. Use a dedicated node pool for the noisy workload, so its bursts cannot reach other pods.

## 149: How would you tune a JVM service and a Node.js service running in the same cluster?

Give the JVM service a memory limit with `MaxRAMPercentage` and a CPU request near its steady use, and check its GC pauses under throttling. Give the Node.js service a heap flag below its memory limit, and one process per core. Use the HPA on request rate for both, and keep resize policies conservative for memory on the JVM.

## 150: How do you choose between fixed node pools, the Cluster Autoscaler and Karpenter?

Fixed pools suit workloads with stable shapes, such as GPU or licensed software, because they are easy to reason about. The Cluster Autoscaler suits teams that want fixed groups with automatic scaling. Karpenter suits mixed workloads that need tight packing and fast provisioning, but it needs strict disruption budgets and good PodDisruptionBudgets. Many clusters use a small fixed pool for system pods, and Karpenter or the Cluster Autoscaler for the rest.
