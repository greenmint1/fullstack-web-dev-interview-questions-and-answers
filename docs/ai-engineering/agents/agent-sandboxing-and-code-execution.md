# Agent Sandboxing and Code Execution Interview Questions and Answers

_Last updated: December 9, 2026_

150 interview questions about running code and tools for AI agents safely, split into three levels: 50 easy, 50 moderate and 50 advanced. The answers are not tied to one version. They describe current ideas and tools such as Docker, gVisor, Firecracker microVMs, WebAssembly, Pyodide, isolated-vm, the E2B and Vercel Sandbox SDKs, and the code execution tools that model providers offer. Where code is shown, it is JavaScript or Node.js, and the API names should be checked against the SDK version you install.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: Why does an AI agent need a sandbox?](#1-why-does-an-ai-agent-need-a-sandbox)
- [2: What is code execution in the context of an agent?](#2-what-is-code-execution-in-the-context-of-an-agent)
- [3: What does it mean to sandbox a process?](#3-what-does-it-mean-to-sandbox-a-process)
- [4: What is the difference between a sandbox and a container?](#4-what-is-the-difference-between-a-sandbox-and-a-container)
- [5: What is a microVM?](#5-what-is-a-microvm)
- [6: What is gVisor?](#6-what-is-gvisor)
- [7: What is WebAssembly and why is it used for sandboxing?](#7-what-is-webassembly-and-why-is-it-used-for-sandboxing)
- [8: What is Pyodide?](#8-what-is-pyodide)
- [9: What is isolated-vm?](#9-what-is-isolated-vm)
- [10: Is the Node.js vm module a security boundary?](#10-is-the-nodejs-vm-module-a-security-boundary)
- [11: What is a code execution tool in a model API?](#11-what-is-a-code-execution-tool-in-a-model-api)
- [12: What is E2B?](#12-what-is-e2b)
- [13: How do you create a sandbox with the E2B JavaScript SDK?](#13-how-do-you-create-a-sandbox-with-the-e2b-javascript-sdk)
- [14: What is Docker and how is it used for agent sandboxes?](#14-what-is-docker-and-how-is-it-used-for-agent-sandboxes)
- [15: How do you turn off network access for a Docker container?](#15-how-do-you-turn-off-network-access-for-a-docker-container)
- [16: What are resource limits and why do they matter?](#16-what-are-resource-limits-and-why-do-they-matter)
- [17: How do you set memory and CPU limits in Docker?](#17-how-do-you-set-memory-and-cpu-limits-in-docker)
- [18: What is a timeout and why should every sandbox have one?](#18-what-is-a-timeout-and-why-should-every-sandbox-have-one)
- [19: How do you add a timeout to a child process in Node.js?](#19-how-do-you-add-a-timeout-to-a-child-process-in-nodejs)
- [20: What is network egress?](#20-what-is-network-egress)
- [21: Why should a sandbox usually have no internet access?](#21-why-should-a-sandbox-usually-have-no-internet-access)
- [22: What is an allow list for network access?](#22-what-is-an-allow-list-for-network-access)
- [23: What is a secret and why should it stay out of a sandbox?](#23-what-is-a-secret-and-why-should-it-stay-out-of-a-sandbox)
- [24: How can you give a sandbox access to a service without passing the secret into it?](#24-how-can-you-give-a-sandbox-access-to-a-service-without-passing-the-secret-into-it)
- [25: Why is passing secrets as environment variables risky?](#25-why-is-passing-secrets-as-environment-variables-risky)
- [26: What is the file system of a sandbox and why does it matter?](#26-what-is-the-file-system-of-a-sandbox-and-why-does-it-matter)
- [27: What is a read-only file system in a container?](#27-what-is-a-read-only-file-system-in-a-container)
- [28: What is a mounted volume and what risk does it bring?](#28-what-is-a-mounted-volume-and-what-risk-does-it-bring)
- [29: What is persistence in a sandbox?](#29-what-is-persistence-in-a-sandbox)
- [30: What is the difference between an ephemeral and a persistent sandbox?](#30-what-is-the-difference-between-an-ephemeral-and-a-persistent-sandbox)
- [31: What is a sandbox session?](#31-what-is-a-sandbox-session)
- [32: Why should sandboxes be cleaned up after use?](#32-why-should-sandboxes-be-cleaned-up-after-use)
- [33: What is a sandbox image or template?](#33-what-is-a-sandbox-image-or-template)
- [34: What is an escape from a sandbox?](#34-what-is-an-escape-from-a-sandbox)
- [35: Why do containers running as root cause problems?](#35-why-do-containers-running-as-root-cause-problems)
- [36: What is prompt injection in the context of code execution?](#36-what-is-prompt-injection-in-the-context-of-code-execution)
- [37: Why does a sandbox help against prompt injection?](#37-why-does-a-sandbox-help-against-prompt-injection)
- [38: What is the principle of least privilege for agents?](#38-what-is-the-principle-of-least-privilege-for-agents)
- [39: What is a human-in-the-loop approval for code execution?](#39-what-is-a-human-in-the-loop-approval-for-code-execution)
- [40: How can you log what an agent runs in a sandbox?](#40-how-can-you-log-what-an-agent-runs-in-a-sandbox)
- [41: What is stdout and stderr and why should an agent get both?](#41-what-is-stdout-and-stderr-and-why-should-an-agent-get-both)
- [42: Why should output from a sandbox be limited in size?](#42-why-should-output-from-a-sandbox-be-limited-in-size)
- [43: What is a process in a sandbox that never exits?](#43-what-is-a-process-in-a-sandbox-that-never-exits)
- [44: What is a file upload into a sandbox?](#44-what-is-a-file-upload-into-a-sandbox)
- [45: What is a file download from a sandbox?](#45-what-is-a-file-download-from-a-sandbox)
- [46: Why is it a problem when generated code installs packages?](#46-why-is-it-a-problem-when-generated-code-installs-packages)
- [47: What is a sandbox policy?](#47-what-is-a-sandbox-policy)
- [48: What is the default behavior of the Node.js child_process module?](#48-what-is-the-default-behavior-of-the-nodejs-child_process-module)
- [49: What is a sandbox provider?](#49-what-is-a-sandbox-provider)
- [50: What should you check before choosing a sandbox for an agent?](#50-what-should-you-check-before-choosing-a-sandbox-for-an-agent)

### Moderate Questions (51-100)

- [51: How would you design a tool that lets an agent run Node.js code in a fresh sandbox?](#51-how-would-you-design-a-tool-that-lets-an-agent-run-nodejs-code-in-a-fresh-sandbox)
- [52: How do you return a result from a sandbox to the model in a safe way?](#52-how-do-you-return-a-result-from-a-sandbox-to-the-model-in-a-safe-way)
- [53: What is the difference between a shell tool and a code tool for agents?](#53-what-is-the-difference-between-a-shell-tool-and-a-code-tool-for-agents)
- [54: How do you handle a long-running command in a sandbox?](#54-how-do-you-handle-a-long-running-command-in-a-sandbox)
- [55: How does E2B's code interpreter differ from the base command API?](#55-how-does-e2bs-code-interpreter-differ-from-the-base-command-api)
- [56: How do you upload a file into an E2B sandbox?](#56-how-do-you-upload-a-file-into-an-e2b-sandbox)
- [57: What is a warm pool of sandboxes?](#57-what-is-a-warm-pool-of-sandboxes)
- [58: What should a sandbox pool do after a task ends?](#58-what-should-a-sandbox-pool-do-after-a-task-ends)
- [59: How do you protect a sandbox from a fork bomb?](#59-how-do-you-protect-a-sandbox-from-a-fork-bomb)
- [60: What is a memory limit and what happens when it is hit?](#60-what-is-a-memory-limit-and-what-happens-when-it-is-hit)
- [61: How do you stop a runaway Node.js child process in a clean way?](#61-how-do-you-stop-a-runaway-nodejs-child-process-in-a-clean-way)
- [62: What is a seccomp profile?](#62-what-is-a-seccomp-profile)
- [63: What are Linux capabilities and why drop them?](#63-what-are-linux-capabilities-and-why-drop-them)
- [64: What is no-new-privileges?](#64-what-is-no-new-privileges)
- [65: How do you limit disk usage in a sandbox?](#65-how-do-you-limit-disk-usage-in-a-sandbox)
- [66: How do you limit the number of open files?](#66-how-do-you-limit-the-number-of-open-files)
- [67: What is a Node.js permission model?](#67-what-is-a-nodejs-permission-model)
- [68: What does the isolated-vm package give you that vm does not?](#68-what-does-the-isolated-vm-package-give-you-that-vm-does-not)
- [69: What are the main risks of isolated-vm?](#69-what-are-the-main-risks-of-isolated-vm)
- [70: Why is WebAssembly a useful layer for running model-generated code?](#70-why-is-webassembly-a-useful-layer-for-running-model-generated-code)
- [71: How do you give a WebAssembly module access to only one file?](#71-how-do-you-give-a-webassembly-module-access-to-only-one-file)
- [72: What is the difference between Pyodide and a native Python sandbox?](#72-what-is-the-difference-between-pyodide-and-a-native-python-sandbox)
- [73: How do you run Pyodide in Node.js?](#73-how-do-you-run-pyodide-in-nodejs)
- [74: What does a worker thread give you for code execution?](#74-what-does-a-worker-thread-give-you-for-code-execution)
- [75: Why should generated code be run with a timeout even inside a microVM?](#75-why-should-generated-code-be-run-with-a-timeout-even-inside-a-microvm)
- [76: What does the model's code execution tool usually return?](#76-what-does-the-models-code-execution-tool-usually-return)
- [77: How do you control what a provider's hosted code tool can access?](#77-how-do-you-control-what-a-providers-hosted-code-tool-can-access)
- [78: Why should you validate code output before using it in a decision?](#78-why-should-you-validate-code-output-before-using-it-in-a-decision)
- [79: How do you test a sandbox policy?](#79-how-do-you-test-a-sandbox-policy)
- [80: What is a canary check for sandbox egress?](#80-what-is-a-canary-check-for-sandbox-egress)
- [81: How do you handle a sandbox that cannot start?](#81-how-do-you-handle-a-sandbox-that-cannot-start)
- [82: How do you pass environment variables safely into a sandbox?](#82-how-do-you-pass-environment-variables-safely-into-a-sandbox)
- [83: What is the risk of letting the agent write its own sandbox configuration?](#83-what-is-the-risk-of-letting-the-agent-write-its-own-sandbox-configuration)
- [84: What is a sandbox snapshot?](#84-what-is-a-sandbox-snapshot)
- [85: How do you keep a sandbox's dependencies up to date?](#85-how-do-you-keep-a-sandboxs-dependencies-up-to-date)
- [86: What is the cost of a sandbox and how do you reduce it?](#86-what-is-the-cost-of-a-sandbox-and-how-do-you-reduce-it)
- [87: What is cold start time and why does it matter for agents?](#87-what-is-cold-start-time-and-why-does-it-matter-for-agents)
- [88: How do you choose between a container and a microVM for agent code?](#88-how-do-you-choose-between-a-container-and-a-microvm-for-agent-code)
- [89: Why should different users get different sandboxes?](#89-why-should-different-users-get-different-sandboxes)
- [90: What is multi-tenancy in sandboxing?](#90-what-is-multi-tenancy-in-sandboxing)
- [91: How do you enforce quotas per user for sandboxes?](#91-how-do-you-enforce-quotas-per-user-for-sandboxes)
- [92: What is a sandbox's network namespace?](#92-what-is-a-sandboxs-network-namespace)
- [93: How do you stop a sandbox from reaching cloud metadata endpoints?](#93-how-do-you-stop-a-sandbox-from-reaching-cloud-metadata-endpoints)
- [94: What is DNS exfiltration?](#94-what-is-dns-exfiltration)
- [95: What does it mean that the Node.js vm module is not a security boundary for the agent?](#95-what-does-it-mean-that-the-nodejs-vm-module-is-not-a-security-boundary-for-the-agent)
- [96: How do you choose a timeout for an agent-run command?](#96-how-do-you-choose-a-timeout-for-an-agent-run-command)
- [97: What is a sandbox event log and what should it contain?](#97-what-is-a-sandbox-event-log-and-what-should-it-contain)
- [98: How do you audit a file that the agent produced?](#98-how-do-you-audit-a-file-that-the-agent-produced)
- [99: Why is rendering HTML from a sandbox risky?](#99-why-is-rendering-html-from-a-sandbox-risky)
- [100: What is a good way to explain sandboxing to a product team?](#100-what-is-a-good-way-to-explain-sandboxing-to-a-product-team)

### Advanced Questions (101-150)

- [101: How does Firecracker reduce the attack surface compared with a traditional VM?](#101-how-does-firecracker-reduce-the-attack-surface-compared-with-a-traditional-vm)
- [102: What is the jailer in Firecracker and why does it matter?](#102-what-is-the-jailer-in-firecracker-and-why-does-it-matter)
- [103: How does gVisor's Sentry differ from a normal Linux kernel?](#103-how-does-gvisors-sentry-differ-from-a-normal-linux-kernel)
- [104: What is the trade-off between gVisor and a microVM for agent workloads?](#104-what-is-the-trade-off-between-gvisor-and-a-microvm-for-agent-workloads)
- [105: What is a container escape through a privileged container?](#105-what-is-a-container-escape-through-a-privileged-container)
- [106: How can a Docker socket mount lead to a host takeover?](#106-how-can-a-docker-socket-mount-lead-to-a-host-takeover)
- [107: What are the main classes of sandbox escape?](#107-what-are-the-main-classes-of-sandbox-escape)
- [108: What is a side channel attack against a sandbox?](#108-what-is-a-side-channel-attack-against-a-sandbox)
- [109: What is a VM snapshot clone problem?](#109-what-is-a-vm-snapshot-clone-problem)
- [110: How do you prevent DNS rebinding from getting past an egress allow list?](#110-how-do-you-prevent-dns-rebinding-from-getting-past-an-egress-allow-list)
- [111: How does an egress proxy help with secrets and allow lists?](#111-how-does-an-egress-proxy-help-with-secrets-and-allow-lists)
- [112: What does SNI filtering add to egress control?](#112-what-does-sni-filtering-add-to-egress-control)
- [113: How would you design a secret broker for agent tool calls?](#113-how-would-you-design-a-secret-broker-for-agent-tool-calls)
- [114: What is a capability token and how does it apply to agents?](#114-what-is-a-capability-token-and-how-does-it-apply-to-agents)
- [115: What is the lethal trifecta in agent security?](#115-what-is-the-lethal-trifecta-in-agent-security)
- [116: How does a dual-model design help against prompt injection?](#116-how-does-a-dual-model-design-help-against-prompt-injection)
- [117: What is spotlighting in prompt injection defense?](#117-what-is-spotlighting-in-prompt-injection-defense)
- [118: How do you design a policy engine for tool calls from an agent?](#118-how-do-you-design-a-policy-engine-for-tool-calls-from-an-agent)
- [119: What is the risk of tool output being used as a new instruction?](#119-what-is-the-risk-of-tool-output-being-used-as-a-new-instruction)
- [120: How do you handle a model that writes a command with a dangerous flag?](#120-how-do-you-handle-a-model-that-writes-a-command-with-a-dangerous-flag)
- [121: How do you secure a Node.js tool that wraps child_process?](#121-how-do-you-secure-a-nodejs-tool-that-wraps-child_process)
- [122: What is a denial of wallet attack on sandboxes?](#122-what-is-a-denial-of-wallet-attack-on-sandboxes)
- [123: How do you make sandbox runs safe to retry?](#123-how-do-you-make-sandbox-runs-safe-to-retry)
- [124: How do you roll back side effects made by a sandboxed run?](#124-how-do-you-roll-back-side-effects-made-by-a-sandboxed-run)
- [125: How would you fuzz or red team a sandbox?](#125-how-would-you-fuzz-or-red-team-a-sandbox)
- [126: How would you monitor a sandbox fleet in production?](#126-how-would-you-monitor-a-sandbox-fleet-in-production)
- [127: How can eBPF help in sandbox monitoring?](#127-how-can-ebpf-help-in-sandbox-monitoring)
- [128: What is Landlock and how does it fit in?](#128-what-is-landlock-and-how-does-it-fit-in)
- [129: How do you handle GPU workloads in a sandbox?](#129-how-do-you-handle-gpu-workloads-in-a-sandbox)
- [130: What are the operational trade-offs of running your own sandbox infrastructure?](#130-what-are-the-operational-trade-offs-of-running-your-own-sandbox-infrastructure)
- [131: How do you pick a snapshot or image update strategy?](#131-how-do-you-pick-a-snapshot-or-image-update-strategy)
- [132: What is the risk of a shared cache between sandboxes?](#132-what-is-the-risk-of-a-shared-cache-between-sandboxes)
- [133: How do you handle package installs for agents at scale?](#133-how-do-you-handle-package-installs-for-agents-at-scale)
- [134: How should an agent deal with a failed sandbox boot in a retry loop?](#134-how-should-an-agent-deal-with-a-failed-sandbox-boot-in-a-retry-loop)
- [135: What is the difference between a timeout and a deadline in sandbox design?](#135-what-is-the-difference-between-a-timeout-and-a-deadline-in-sandbox-design)
- [136: How do you design a sandbox API so the agent cannot misuse it?](#136-how-do-you-design-a-sandbox-api-so-the-agent-cannot-misuse-it)
- [137: How do you protect against path traversal in a file tool?](#137-how-do-you-protect-against-path-traversal-in-a-file-tool)
- [138: Why is the check in the example not enough by itself?](#138-why-is-the-check-in-the-example-not-enough-by-itself)
- [139: What is a good way to handle output that is too large for the model?](#139-what-is-a-good-way-to-handle-output-that-is-too-large-for-the-model)
- [140: How would you explain the risk of an agent that can both read a file and make web requests?](#140-how-would-you-explain-the-risk-of-an-agent-that-can-both-read-a-file-and-make-web-requests)
- [141: How do you test that a sandbox cleans up after itself?](#141-how-do-you-test-that-a-sandbox-cleans-up-after-itself)
- [142: What is a zombie process and why does it matter in a sandbox?](#142-what-is-a-zombie-process-and-why-does-it-matter-in-a-sandbox)
- [143: How do you handle a sandbox that is compromised mid-task?](#143-how-do-you-handle-a-sandbox-that-is-compromised-mid-task)
- [144: What does a secure default for Node.js sandbox code look like?](#144-what-does-a-secure-default-for-nodejs-sandbox-code-look-like)
- [145: How do you measure the effect of sandboxing on agent quality?](#145-how-do-you-measure-the-effect-of-sandboxing-on-agent-quality)
- [146: What is a false positive in a sandbox policy and how do you handle it?](#146-what-is-a-false-positive-in-a-sandbox-policy-and-how-do-you-handle-it)
- [147: How do you choose the right limit for memory in a sandbox?](#147-how-do-you-choose-the-right-limit-for-memory-in-a-sandbox)
- [148: What are the design differences between a sandbox per request and a sandbox per user session?](#148-what-are-the-design-differences-between-a-sandbox-per-request-and-a-sandbox-per-user-session)
- [149: How do you reason about the security of a code execution tool that a model provider hosts?](#149-how-do-you-reason-about-the-security-of-a-code-execution-tool-that-a-model-provider-hosts)
- [150: If you had to design a sandbox for a new agent product in a week, what would you build first?](#150-if-you-had-to-design-a-sandbox-for-a-new-agent-product-in-a-week-what-would-you-build-first)

---

# Easy Questions (1-50)

## 1: Why does an AI agent need a sandbox?

An agent can write and run code, call shell commands, and read or change files. The model does not know which of those actions are safe, and its output can be shaped by untrusted input. A sandbox gives the agent a separate place to run, so a bad command or bad code does not reach the host machine, the company network or the user's real data.

## 2: What is code execution in the context of an agent?

Code execution means the agent writes code, such as a Python script or a Node.js snippet, and a runtime runs it so the agent can get a result. The agent then reads the output and decides what to do next. This is useful for math, data analysis, charts and tests, but the code runs on some machine, so the place where it runs must be controlled.

## 3: What does it mean to sandbox a process?

Sandboxing a process means limiting what it can see and do. The limits can cover the file system, network access, CPU and memory use, the processes it can start, and the system calls it can make. The process still runs, but it is kept inside a box that the host controls.

## 4: What is the difference between a sandbox and a container?

A container is a packaging and isolation method that uses Linux namespaces and cgroups. It shares the host kernel. A sandbox is a goal, and it can be built with containers, with a stronger runtime such as gVisor or Firecracker, or with a language runtime like WebAssembly. Containers are often used as a sandbox, but a plain container is not enough for fully untrusted code on its own.

## 5: What is a microVM?

A microVM is a small virtual machine with its own guest kernel and very little device emulation. Firecracker is a well known example. Each sandbox gets its own kernel, so a kernel bug inside the guest does not directly give access to the host. Startup is fast enough for short-lived agent tasks.

## 6: What is gVisor?

gVisor is a user-space kernel written in Go. It intercepts the system calls that a container makes and handles most of them itself, so the container talks to gVisor and not directly to the host kernel. It is often used with Docker or Kubernetes through the runsc runtime. It adds some overhead, but it reduces the kernel attack surface.

## 7: What is WebAssembly and why is it used for sandboxing?

WebAssembly is a binary format that runs in a memory-safe virtual machine. Code can only touch memory inside its own linear memory and can only use the imports that the host gives it. This makes it a good option for running small pieces of untrusted logic. WASI is a standard system interface for WebAssembly that adds controlled file and clock access.

## 8: What is Pyodide?

Pyodide is CPython compiled to WebAssembly, with a set of popular scientific packages. It runs in the browser or in Node.js. Because it runs inside a WebAssembly sandbox, it does not have normal access to the host file system or network. It is useful for light Python execution, but it is slower than native Python and it has package limits.

## 9: What is isolated-vm?

isolated-vm is a Node.js package that creates separate V8 isolates. Each isolate has its own heap and global objects, and the host can set memory and time limits for it. It is a common choice for running user-supplied JavaScript inside a Node.js server. It still runs in the same process, so it is only one layer of a defense.

## 10: Is the Node.js vm module a security boundary?

No. The Node.js vm module is a way to run code in a separate context, but it does not isolate the code from the host. Code run with vm can reach host objects through prototype chains and other paths. The Node.js documentation says it should not be used as a security mechanism. For untrusted code, use a real isolation layer such as a separate process, a container or a microVM.

## 11: What is a code execution tool in a model API?

Some model providers offer a built-in tool that runs code in a hosted sandbox. The model writes the code, the provider runs it in its own environment, and the result is sent back to the model. The developer does not run the code on their own machine. The exact name, pricing and limits depend on the provider, so the documentation of that provider should be checked.

## 12: What is E2B?

E2B is a service that gives agents cloud sandboxes. Each sandbox is an isolated environment that the SDK creates, runs commands in, and then closes. It is often used for code interpreter features and for running agent-written code. The base SDK can run shell commands, and a separate code interpreter package can run code snippets.

## 13: How do you create a sandbox with the E2B JavaScript SDK?

Install the `e2b` package, then call `Sandbox.create()`. Run a shell command with `sandbox.commands.run()`, and always close the sandbox when the work is done. The example below uses a timeout so that a stuck sandbox does not keep running.

```javascript
import { Sandbox } from "e2b";

const sandbox = await Sandbox.create({ timeoutMs: 5 * 60 * 1000 });

try {
  const result = await sandbox.commands.run('echo "hello from the sandbox"');
  console.log(result.stdout);
} finally {
  await sandbox.kill();
}
```

## 14: What is Docker and how is it used for agent sandboxes?

Docker packages an application and its dependencies into an image and runs it as a container. For agents, a container can be started for each task, given no network, a read-only file system and limited resources, and then removed. Docker is widely used and easy to script, but it is a shared-kernel setup, so it needs extra hardening for untrusted code.

## 15: How do you turn off network access for a Docker container?

Use the `--network none` flag. The container gets only a loopback interface and cannot reach the internet or other containers. This is the simplest way to stop data from leaving a sandbox that runs generated code.

```bash
docker run --rm --network none node:22-alpine node -e "console.log('no network')"
```

## 16: What are resource limits and why do they matter?

Resource limits cap how much CPU, memory, disk and process count a sandbox can use. Without them, a loop or a fork bomb written by the agent can take down the host or slow other tasks. Common limits are a wall clock timeout, a memory cap, a CPU quota and a maximum number of processes.

## 17: How do you set memory and CPU limits in Docker?

Use the `--memory` and `--cpus` flags, and add `--pids-limit` to cap the number of processes. The container is stopped by the kernel if it goes over the memory limit.

```bash
docker run --rm --memory 256m --cpus 0.5 --pids-limit 64 node:22-alpine node -e "console.log('limited')"
```

## 18: What is a timeout and why should every sandbox have one?

A timeout stops a run after a fixed amount of time. Agents can produce code that waits forever, retries in a loop or waits for input that never comes. A timeout keeps those runs from using resources and from blocking the agent. Set it both for each command and for the whole sandbox lifetime.

## 19: How do you add a timeout to a child process in Node.js?

Use `spawn` or `execFile` with the `timeout` option, or send a kill signal after a timer. The timeout option stops the child process when the time is up. Also set a limit on the output size, so the agent does not get an endless stream of text back.

```javascript
import { execFile } from "node:child_process";

execFile(
  "node",
  ["script.js"],
  { timeout: 10_000, maxBuffer: 1024 * 1024 },
  (error, stdout, stderr) => {
    if (error) {
      console.error(
        "run failed or timed out",
        error.killed ? "killed" : error.code,
      );
      return;
    }
    console.log(stdout);
  },
);
```

## 20: What is network egress?

Network egress is traffic that leaves a system and goes out to other hosts. For an agent sandbox, egress covers calls to the internet, internal services or cloud metadata endpoints. Controlling egress is important because code that can make outbound requests can send stolen data or download more code.

## 21: Why should a sandbox usually have no internet access?

Generated code does not need the internet most of the time. If it has internet access, it can exfiltrate secrets, download malware, attack other systems or spam external services. Many teams start with no network and add only specific hosts that the task needs, such as a package registry.

## 22: What is an allow list for network access?

An allow list is a set of hosts or addresses that the sandbox may reach. Everything else is blocked. For example, a sandbox may be allowed to reach a package registry but not any other site. Allow lists are safer than block lists, because a block list has to name every bad destination, and new ones appear all the time.

## 23: What is a secret and why should it stay out of a sandbox?

A secret is a value that grants access, such as an API key, a database password or a token. If the sandbox has a secret, the code inside it can read it and send it out, or print it into the agent's context. Keep secrets outside the sandbox, and let a trusted host make the calls that need them.

## 24: How can you give a sandbox access to a service without passing the secret into it?

Run the call from the host side. The sandbox sends a request to a small proxy or tool that runs outside the sandbox. The proxy adds the secret to the request and returns only the response. The secret never appears in the sandbox's environment, files or logs.

## 25: Why is passing secrets as environment variables risky?

Environment variables are visible to every process in the sandbox. They can be printed with `env`, read from `process.env`, written to logs or copied into a file. If the agent is tricked by prompt injection, it may print them as part of its answer. Prefer short-lived, scoped tokens, and use them only for the step that needs them.

## 26: What is the file system of a sandbox and why does it matter?

The file system is the set of files and directories the sandbox can read and write. A sandbox should only see the files it needs for the task, such as a copy of the project. If it can see the host home directory, SSH keys or the source code of the agent itself, a single bad command can read or change them.

## 27: What is a read-only file system in a container?

A read-only file system blocks writes to the container's root file system. Writes can still go to a specific volume or a temporary file system mounted with `--tmpfs`. This limits what malicious code can change in the base image.

```bash
docker run --rm --read-only --tmpfs /tmp:rw,size=64m node:22-alpine node -e "require('fs').writeFileSync('/tmp/a.txt', 'ok')"
```

## 28: What is a mounted volume and what risk does it bring?

A volume or bind mount makes a host directory visible inside the sandbox. It is useful to pass in input files or collect output. The risk is that the sandbox can read or change anything inside that directory. Mount only the directory needed for the task, and use read-only mode when the sandbox does not need to write.

## 29: What is persistence in a sandbox?

Persistence means that files, installed packages or state survive after a command or session ends. Some sandboxes are fresh each time, and others keep their disk between runs. Persistent state is convenient for multi-step tasks, but it can also keep malware or bad data, so it should be limited and reviewed.

## 30: What is the difference between an ephemeral and a persistent sandbox?

An ephemeral sandbox is created for one task and deleted when the task ends. A persistent sandbox keeps its disk and sometimes its processes for later use. Ephemeral sandboxes are safer and easier to reason about. Persistent sandboxes save setup time, for example when installing large dependencies.

## 31: What is a sandbox session?

A session is the period from when a sandbox is created until it is stopped or deleted. Within a session, the agent may run several commands and see the results of earlier ones. Sessions should have a clear owner, a timeout and a cleanup step, so that no sandbox runs forever after the agent stops.

## 32: Why should sandboxes be cleaned up after use?

Idle sandboxes use memory, disk and money. They can also keep secrets, files and processes that should not be kept. A clean-up step, such as a `finally` block or a scheduled sweep, stops and deletes sandboxes that are no longer needed.

## 33: What is a sandbox image or template?

A sandbox image or template is the starting state that a new sandbox is built from. It includes the operating system, the language runtime and common packages. Keeping a small, known image makes sandboxes start faster and makes it easier to audit what is installed.

## 34: What is an escape from a sandbox?

A sandbox escape is when code inside the sandbox gets access to things outside its limits, such as the host kernel, other sandboxes, host files or the network. Escapes can happen through kernel bugs, bad configuration, mounted secrets or a weak runtime. Defense in depth reduces the damage of any single escape.

## 35: Why do containers running as root cause problems?

A process running as root inside a container has more power than a normal user. If there is a container escape or a misconfigured mount, root can do more damage. Run the sandbox as a non-root user, and drop Linux capabilities that the workload does not need.

```bash
docker run --rm --user 1000:1000 --cap-drop ALL --security-opt no-new-privileges node:22-alpine id
```

## 36: What is prompt injection in the context of code execution?

Prompt injection is when text in the input, such as a web page, a file or an email, contains instructions that try to change what the agent does. With code execution, the injected text might ask the agent to run a command that reads secrets or uploads files. The sandbox does not stop the agent from being fooled, but it limits what a fooled agent can do.

## 37: Why does a sandbox help against prompt injection?

Prompt injection can make an agent run any command it is allowed to run. A sandbox with no secrets, no network and a small file system means that even a successful injection has little to steal or send. The sandbox is a limit on the blast radius, not a guarantee that injection will be detected.

## 38: What is the principle of least privilege for agents?

Least privilege means giving an agent only the permissions it needs for the task at hand. For sandboxing, this means specific files instead of the whole disk, specific hosts instead of the whole internet, and specific tools instead of a general shell. Permissions can be widened later if a real need appears.

## 39: What is a human-in-the-loop approval for code execution?

A human approval step pauses an agent before a risky action, such as deleting files, calling a production API or installing a new package. The person reviews the command or the code and approves or rejects it. This is useful for actions that a sandbox cannot make safe, like writing to a real system.

## 40: How can you log what an agent runs in a sandbox?

Record every command, its arguments, its exit code, its duration and the first part of its output. Store the logs outside the sandbox, so that a malicious command cannot delete them. Logs help with debugging, auditing and finding attacks.

## 41: What is stdout and stderr and why should an agent get both?

Stdout is the normal output of a program, and stderr is its error output. The exit code tells the agent whether the command succeeded. An agent needs all three to understand a failure, so the tool that runs commands should return them separately and report the exit code.

## 42: Why should output from a sandbox be limited in size?

Output from code can be very large or can contain repeated text. Sending all of it back to the model fills the context window, costs money and can hide the useful part. Truncate the output, keep the start and the end, and store the full log outside the model's context.

## 43: What is a process in a sandbox that never exits?

A background process, such as a server that the code started, may keep running after the command returns. It can use CPU and memory and can hold open ports. The sandbox should track processes it starts and stop them when the task ends, or the platform should stop them with the sandbox.

## 44: What is a file upload into a sandbox?

A file upload copies a file from the host or from the user into the sandbox. The agent can then run code against it. Treat uploaded files as untrusted, check their size and type, and do not run them as programs unless that is the purpose of the task.

## 45: What is a file download from a sandbox?

A file download copies a file from the sandbox back to the host. The file could be a chart, a report or a compiled program. Check the file type and size before giving it to a user, because the file was produced by code that may be compromised.

## 46: Why is it a problem when generated code installs packages?

Installing packages runs code from the package registry, sometimes with install scripts. A model can also invent package names that an attacker has registered. Use a locked, allowed list of packages, or a private registry, and keep installs inside the sandbox with network rules that allow only the registry.

## 47: What is a sandbox policy?

A sandbox policy is a set of rules that describes what a sandbox may do. It can cover the image, the network hosts, the file paths, the resource limits, the time limit and the secret handling. Writing the policy as data makes it easy to review, test and change without changing the agent code.

## 48: What is the default behavior of the Node.js child_process module?

The child_process module runs a program with the same user, the same environment variables and the same file access as the Node.js process. It does not add any isolation. Any command started with it has the full power of the host user, so it should not be used directly on untrusted input without another layer around it.

## 49: What is a sandbox provider?

A sandbox provider is a company or open source project that gives you sandboxes as a service or as a tool you can run yourself. Examples include E2B, Vercel Sandbox, Daytona and Modal. Providers differ in isolation method, startup time, supported languages, network controls and pricing.

## 50: What should you check before choosing a sandbox for an agent?

Check the isolation type, such as a container, gVisor or a microVM. Check the network control options, the file system model, the secret handling, the resource limits, the startup time, the session length, the logs and the cost. Also check whether you can run it in your own cloud if your data cannot leave your network.

# Moderate Questions (51-100)

## 51: How would you design a tool that lets an agent run Node.js code in a fresh sandbox?

Create one sandbox per task from a known image, copy in only the input files, run the code with a timeout, collect stdout, stderr, the exit code and any output files, and then delete the sandbox in a `finally` block. The tool should return a small, structured result to the model, not raw logs. Keep the sandbox creation and the cleanup in the host code, so the model cannot skip them.

## 52: How do you return a result from a sandbox to the model in a safe way?

Return the exit code, a truncated stdout and stderr, and a list of produced file names with sizes, not the full file contents. Strip or redact anything that looks like a secret before it goes into the context. Mark the output as data from an untrusted source, so the model does not treat it as instructions.

## 53: What is the difference between a shell tool and a code tool for agents?

A shell tool lets the agent run any command string, such as `ls` or `curl`. A code tool lets the agent write a program in a fixed language and runs it through an interpreter. A code tool is narrower and easier to control, while a shell tool is more flexible and has more ways to cause harm. Many teams offer the code tool by default and add the shell only inside the sandbox.

## 54: How do you handle a long-running command in a sandbox?

Start it in the background, store its process ID or handle, and let the agent poll for status or read the output in chunks. Set an overall timeout, and provide a way to stop the process. Do not let the agent block the whole conversation while it waits.

## 55: How does E2B's code interpreter differ from the base command API?

The base API runs shell commands with `commands.run()`. The code interpreter package, `@e2b/code-interpreter`, adds `runCode()` for running snippets in a language such as Python or JavaScript, and it keeps state between calls in the same sandbox. The state is useful for multi-step analysis, but it also means one step can affect later steps.

```javascript
import { Sandbox } from "@e2b/code-interpreter";

const sandbox = await Sandbox.create();
try {
  await sandbox.runCode("x = 21");
  const execution = await sandbox.runCode("x * 2");
  console.log(execution.text);
} finally {
  await sandbox.kill();
}
```

## 56: How do you upload a file into an E2B sandbox?

Use the files API on the sandbox object. The API writes the content to a path inside the sandbox, and the path is then used by the code that runs next. Check the SDK reference for the exact method name in the version you install, because the file API has changed between releases.

## 57: What is a warm pool of sandboxes?

A warm pool keeps a few sandboxes already started and ready. When the agent needs one, the tool takes it from the pool, and the pool starts another one in the background. This reduces wait time for the user. The pool must reset or discard sandboxes after use, so that state from one task does not reach the next.

## 58: What should a sandbox pool do after a task ends?

It should destroy the sandbox instead of reusing it, unless it can prove the state has been reset. Reusing a sandbox can leak files, environment variables, processes or cached credentials from one user to another. If reuse is required, reset from a clean snapshot and check the reset result.

## 59: How do you protect a sandbox from a fork bomb?

Set a process limit, such as `--pids-limit` in Docker or the equivalent limit in the platform. Also set memory and CPU limits, and a wall clock timeout. Without a process limit, a fork bomb can use all the process slots of the host user or the node, so that other workloads fail.

## 60: What is a memory limit and what happens when it is hit?

A memory limit caps the amount of RAM a sandbox can use. When the process goes over the limit, the kernel usually kills it, and the exit code shows an out of memory signal. The agent should get a clear error like "out of memory" rather than a hang, so it can decide whether to try again with a smaller task.

## 61: How do you stop a runaway Node.js child process in a clean way?

Send `SIGTERM` first, wait a short time, and then send `SIGKILL` if the process is still alive. This gives the program a chance to flush files and close handles. Use the `killSignal` option with `execFile`, or keep the child process object and call `kill` on it.

```javascript
import { spawn } from "node:child_process";

const child = spawn("node", ["task.js"], { stdio: ["ignore", "pipe", "pipe"] });
const timer = setTimeout(() => {
  child.kill("SIGTERM");
  setTimeout(() => child.kill("SIGKILL"), 2000).unref();
}, 10_000);

child.on("exit", (code, signal) => {
  clearTimeout(timer);
  console.log({ code, signal });
});
```

## 62: What is a seccomp profile?

A seccomp profile is a list of the Linux system calls that a process may make. Docker applies a default seccomp profile that blocks many dangerous calls. For a sandbox, a stricter profile can block more calls that the workload never needs. Tighter profiles reduce kernel attack surface, but they can break programs that need unusual calls, so test the profile with the real workload.

## 63: What are Linux capabilities and why drop them?

Capabilities split root power into smaller parts, such as binding low ports or changing file owners. A container gets a default set of them. Dropping all capabilities with `--cap-drop ALL` and adding back only what is needed reduces what a compromised process can do.

## 64: What is no-new-privileges?

The `no-new-privileges` setting stops a process from gaining more privileges later, for example through a setuid binary. In Docker, it is set with `--security-opt no-new-privileges`. It is a simple setting that blocks a common escalation path inside a container.

## 65: How do you limit disk usage in a sandbox?

Use a size-limited temporary file system for writable paths, or set a quota on the volume. Also cap the size of uploaded and downloaded files in the host code. Without a limit, generated code can fill the disk, which can crash the host or other sandboxes.

## 66: How do you limit the number of open files?

Set the file descriptor limit with `ulimit -n` in the shell, or with the platform setting for the container. A program that opens files in a loop can exhaust the limit and make the sandbox unusable. This is a small limit that is easy to forget.

## 67: What is a Node.js permission model?

Node.js has a permission model that can block file system, child process, worker and some other operations unless they are allowed by flags. It can reduce what a Node.js process can do. It is not a full sandbox, because it runs in the same host process and depends on the runtime, but it is a useful extra layer for trusted scripts. Check the Node.js docs for the flags in the version you use, since the feature has changed between releases.

## 68: What does the isolated-vm package give you that vm does not?

isolated-vm creates separate V8 isolates with their own heap. The host can set a memory limit for each isolate, and a timeout for each script run. The isolate does not share global objects with the host in the same way that the vm module does. It is a better option than vm for running untrusted JavaScript, but it still shares the host process and should be treated as one layer.

```javascript
import ivm from "isolated-vm";

const isolate = new ivm.Isolate({ memoryLimit: 64 });
const context = await isolate.createContext();
const script = await isolate.compileScript("1 + 2");
const result = await script.run(context, { timeout: 1000 });
console.log(result);
isolate.dispose();
```

## 69: What are the main risks of isolated-vm?

Its isolation depends on the V8 engine and on the package being kept up to date. A bug in V8 or in the bridge code can lead to escape. Passing host objects into the isolate by reference is risky, so pass only plain values or use a narrow API that the host controls. Keep the process that runs it separate from anything that holds secrets.

## 70: Why is WebAssembly a useful layer for running model-generated code?

WebAssembly has linear memory, typed code and no direct access to the host unless the host gives an import. A WebAssembly module can only call the functions that the host provides. This makes it a good layer for running small, well defined tasks, such as parsing or calculations, without giving them the network or the file system.

## 71: How do you give a WebAssembly module access to only one file?

Use WASI and pass a preopened directory that contains only that file. The module can see that directory and nothing else. In Node.js, the `node:wasi` module can set up preopened directories. Keep the directory narrow, and make it read-only when the module only needs to read.

## 72: What is the difference between Pyodide and a native Python sandbox?

Pyodide runs CPython compiled to WebAssembly inside a JavaScript runtime. It has no direct system calls, so it is isolated by the WebAssembly model. A native Python sandbox runs the real interpreter on the host kernel, so it needs a container, gVisor or a microVM for isolation. Pyodide is slower and has fewer packages, but it is easier to run inside a browser or a Node.js process.

## 73: How do you run Pyodide in Node.js?

Install the `pyodide` package and call `loadPyodide()`. Then run Python code with `runPython`. Pyodide runs in the same process as the Node.js code, so the sandbox boundary is the WebAssembly model, not the process. Add a time limit by running the code in a worker thread that can be stopped.

```javascript
import { loadPyodide } from "pyodide";

const pyodide = await loadPyodide();
const value = pyodide.runPython("sum(range(10))");
console.log(value);
```

## 74: What does a worker thread give you for code execution?

A worker thread runs JavaScript in a separate thread with its own V8 isolate. The host can stop the worker with `worker.terminate()`, which gives a hard stop for a runaway script. Workers do not give security isolation by themselves, because they share the process memory and the process permissions. They are useful for stopping work and for limiting blast radius.

## 75: Why should generated code be run with a timeout even inside a microVM?

A microVM protects the host from the guest, but the guest can still loop forever, waste money or fill its own disk. A timeout protects the cost and the agent's wait time. A timeout is a control for the workload, and the microVM is a control for the host.

## 76: What does the model's code execution tool usually return?

It returns the text output, the errors, and sometimes images or files produced by the run. The result is often a structured object that includes the code, the output and the status. Read the provider's documentation for the exact fields, because they differ between providers and versions.

## 77: How do you control what a provider's hosted code tool can access?

Hosted code tools usually run in the provider's sandbox, with its own network and file rules. The developer can often choose which tools are on, and some offer a way to limit the packages or domains. The developer cannot see inside the provider's sandbox in the same way as their own, so the checks must be made on the inputs and the outputs.

## 78: Why should you validate code output before using it in a decision?

Output from code can be wrong, incomplete or shaped by malicious input. For example, a script might print a number that was computed from a bad file. Check the output against the expected range or format, and compare it to a second source when the result is important.

## 79: How do you test a sandbox policy?

Write tests that try the things the policy should block, such as reading a file outside the allowed path, opening a socket to a blocked host, writing to a read-only path and exceeding the memory limit. Run the tests in CI against the real sandbox image. A policy that is never tested tends to drift.

## 80: What is a canary check for sandbox egress?

A canary check runs a small request from inside the sandbox to a host that must be blocked, and expects it to fail. If the request succeeds, the policy is broken. Running this check on each start of a sandbox can catch bad configuration early.

## 81: How do you handle a sandbox that cannot start?

Return a clear error to the agent, with a reason such as image not found, quota exceeded or timeout during boot. Retry only for errors that may pass on a new try, and use a backoff. Log the failure so the team can fix the image or the quota.

## 82: How do you pass environment variables safely into a sandbox?

Pass only the variables the task needs, and make them short-lived. Avoid passing the full host environment, because it often holds secrets. Set variables per command when the platform allows it, instead of setting them for the whole sandbox.

## 83: What is the risk of letting the agent write its own sandbox configuration?

If the agent can change its own limits, network rules or mounts, a successful prompt injection can remove the limits. Keep the policy in host code or in a file the sandbox cannot write, and load it when the sandbox is created. The agent should ask for changes through a reviewed path.

## 84: What is a sandbox snapshot?

A snapshot is a saved copy of a sandbox's disk and sometimes its memory at a point in time. A new sandbox can start from it, which saves setup time. Snapshots are useful for installed dependencies, but they can also keep secrets or bad state, so they should be built from a clean base and reviewed.

## 85: How do you keep a sandbox's dependencies up to date?

Rebuild the base image on a schedule, pin the versions of the packages, and scan the image for known vulnerabilities. Use a lock file for the packages inside the sandbox, and do not let the agent install new major versions without a check. Old images are a common source of known exploits.

## 86: What is the cost of a sandbox and how do you reduce it?

Cost comes from CPU time, memory, disk, network traffic and the time a sandbox stays alive. Reduce it by using short timeouts, closing sandboxes right after use, using a smaller image, and sharing setup work through snapshots. Watch the cost per task, not only the total bill.

## 87: What is cold start time and why does it matter for agents?

Cold start is the time from the request for a sandbox to the moment it is ready to run code. Agents often wait for this time while a user watches, so a slow start makes the product feel slow. Reduce it with a smaller image, a warm pool or a snapshot.

## 88: How do you choose between a container and a microVM for agent code?

Use a container with strong hardening when the code is trusted or mostly trusted and startup speed matters. Use gVisor or a microVM when the code is untrusted, the threat model includes kernel exploits, or the tenants must be kept apart. The choice depends on the threat model, the startup cost and the operating budget.

## 89: Why should different users get different sandboxes?

If two users share a sandbox, one user's files, processes or cached data can be read by the other user. A separate sandbox per user or per session keeps the data apart. Shared sandboxes can be used only for public, non-sensitive work.

## 90: What is multi-tenancy in sandboxing?

Multi-tenancy means many users or customers run code on the same infrastructure. The sandbox must keep each tenant's code, data and resources apart, and must stop one tenant from using all the CPU or memory. Good multi-tenant sandboxing uses per-tenant isolation, quotas and separate networks.

## 91: How do you enforce quotas per user for sandboxes?

Track the number of running sandboxes, the total CPU and memory, and the number of runs per time window for each user. Reject new requests when a quota is reached, and return a clear message. Store the counts outside the sandbox, so a sandbox cannot change its own count.

## 92: What is a sandbox's network namespace?

A network namespace gives a process its own network stack, with its own interfaces, routes and firewall rules. A container gets its own namespace by default. Putting a sandbox in its own namespace, with a firewall that allows only the approved hosts, is a common egress control.

## 93: How do you stop a sandbox from reaching cloud metadata endpoints?

Block the metadata address, such as 169.254.169.254, in the egress rules, and avoid giving the sandbox any cloud role. Cloud metadata can return temporary credentials to anything that reaches it. Use the platform's option for blocking metadata access, or add a firewall rule in the sandbox network.

## 94: What is DNS exfiltration?

DNS exfiltration is a way to leak data by making DNS lookups for names that contain the data, such as `secret-data.attacker.example`. The lookups travel through the resolver, even if direct network access is blocked. To stop it, restrict DNS to a trusted resolver and watch for unusual query patterns.

## 95: What does it mean that the Node.js vm module is not a security boundary for the agent?

The vm module can be bypassed with prototype access, and code inside the context can reach host objects. An agent that runs untrusted code in vm can escape to the host process. For security, use a real separation, such as a worker in another process, a container or a microVM.

## 96: How do you choose a timeout for an agent-run command?

Base the timeout on the typical runtime of the task, plus a margin. Give the agent a clear message when the limit is hit, so it can split the task or ask for more time. A timeout that is too short wastes the work done so far, and one that is too long leaves resources in use.

## 97: What is a sandbox event log and what should it contain?

An event log records each sandbox action, such as create, run, upload, download, network attempt and destroy, with a time, an ID and a result. It should not record secret values. The log helps with incident response and cost checks, and it can show how an attack happened.

## 98: How do you audit a file that the agent produced?

Check the file type with a content check, not just the extension. Scan it for malware and secrets, and make sure its size is within limits. Do not open or render active content, such as HTML with scripts, in the host without a sandboxed viewer.

## 99: Why is rendering HTML from a sandbox risky?

HTML can contain scripts that run in the browser of the user who opens it. If the agent produced the HTML, a prompt injection might have added a script that steals session data. Render the output in a sandboxed iframe with restricted permissions, or serve it from a separate origin without cookies.

## 100: What is a good way to explain sandboxing to a product team?

Explain that agent code is treated like input from an unknown user. The sandbox limits where the code can run, what it can read, where it can send data and how long it can use resources. Mention the trade-off, because stronger isolation costs startup time and money, and the team chooses the level that matches the data.

# Advanced Questions (101-150)

## 101: How does Firecracker reduce the attack surface compared with a traditional VM?

Firecracker is a virtual machine monitor built on KVM. It emulates only a few devices, such as virtio network and block devices, a serial console and a keyboard controller used to stop the guest. A smaller device model means less code in the hypervisor that a guest can reach. It is written in Rust, which removes a class of memory bugs from the monitor.

## 102: What is the jailer in Firecracker and why does it matter?

The jailer is a helper that starts the Firecracker process in a restricted environment. It sets up a chroot, a new PID and network namespace, cgroup limits and a dropped user ID before the VMM runs. If the VMM is compromised, the attacker still has to escape the jailer's limits before reaching the host.

## 103: How does gVisor's Sentry differ from a normal Linux kernel?

The Sentry is a user-space kernel that implements most Linux system calls in Go. The container's calls go to the Sentry, which decides what to do and calls only a small set of host system calls. The Gofer handles file access through a separate process. This narrows the host kernel surface, but the Sentry must implement the calls correctly, so bugs in gVisor are a new risk to track.

## 104: What is the trade-off between gVisor and a microVM for agent workloads?

gVisor starts quickly and uses less memory, and it works inside existing container tooling. It has some compatibility gaps and extra system call overhead, which can slow I/O-heavy work. A microVM gives a full guest kernel, so compatibility is better and kernel bugs in the guest stay in the guest. It costs more memory and startup time. The choice depends on the workload's syscall profile and the threat model.

## 105: What is a container escape through a privileged container?

A privileged container gets almost all Linux capabilities and access to host devices. From there, an attacker can mount the host disk, load kernel modules or write to host paths. Agent sandboxes must never run in privileged mode, because a single bad command can then control the host.

## 106: How can a Docker socket mount lead to a host takeover?

If the Docker socket is mounted inside a sandbox, the code can ask the Docker daemon to start a new container that mounts the host root file system. This gives host root without any kernel exploit. The Docker socket is a root key, so it must never be visible to untrusted code.

## 107: What are the main classes of sandbox escape?

The main classes are kernel exploits through allowed system calls, runtime bugs such as in the VMM or the gVisor Sentry, misconfiguration such as privileged mode or mounted sockets, shared resources that leak data, and host-side bugs in the bridge code that passes data or calls in and out. Each class needs different controls, so a threat model should list them.

## 108: What is a side channel attack against a sandbox?

A side channel leaks information through timing, cache behavior, power or other physical effects rather than through direct reads. Two sandboxes that share a CPU core can use cache timing to learn about each other's data. Mitigations include dedicated cores, disabling simultaneous multithreading, and not running mutually distrusting tenants on the same hardware.

## 109: What is a VM snapshot clone problem?

When a VM is snapshotted and restored many times, each clone has the same random number generator state and the same memory contents. If the guest seeds its random generator before a snapshot, clones can produce the same keys or nonces. The fix is to reseed the generator after restore and to avoid generating keys before the snapshot point.

## 110: How do you prevent DNS rebinding from getting past an egress allow list?

DNS rebinding changes a host name's IP address between the check and the connection, so an allowed name can point to an internal address. The egress proxy should resolve the name once, check the resulting IP against the policy, and connect to that exact address. It should also block private ranges, such as 10.0.0.0/8 and 169.254.0.0/16, unless they are explicitly needed.

## 111: How does an egress proxy help with secrets and allow lists?

A proxy sits between the sandbox and the internet. It checks each request against the allow list, can add credentials on the way out, and logs the request. The sandbox never sees the secret, and the proxy decides which hosts are reachable. TLS inspection can enforce path and method rules, but it needs a trusted root certificate in the sandbox, which adds its own risk.

## 112: What does SNI filtering add to egress control?

Server Name Indication is sent in clear text at the start of a TLS connection, and it shows the host name the client wants. A filter can use it to allow or block a host without decrypting the traffic. It is weaker than full TLS inspection, because the client can lie about the name, and it does not cover traffic that has no SNI, such as direct IP connections.

## 113: How would you design a secret broker for agent tool calls?

The broker runs outside the sandbox and holds the secrets. The agent asks for an action, such as calling an API with a named scope. The broker checks the policy, adds the credential, makes the call, and returns a narrow result. Credentials are short-lived, scoped to one action or one user, and logged. The sandbox receives a capability, not the secret.

## 114: What is a capability token and how does it apply to agents?

A capability token is a value that grants one specific permission for a limited time, such as read this bucket prefix for five minutes. Tools can check the token instead of a long-lived key. For agents, tokens reduce the damage of a leak, because a stolen token has a small scope and a short life.

## 115: What is the lethal trifecta in agent security?

The term describes an agent that has three things at once: access to private data, exposure to untrusted content, and a way to send data out. When all three are present, prompt injection can lead to data theft. Breaking any one of the three lowers the risk. A sandbox with no network and no secrets removes the third item, while the rest of the design must limit the first two.

## 116: How does a dual-model design help against prompt injection?

One model reads untrusted content and produces structured data, with no tool access. A second model with tool access works only on that structured data and never sees the raw untrusted text. This separates the instructions from the data. It is not perfect, because the structured data can still carry injected meaning, but it limits what the injection can trigger.

## 117: What is spotlighting in prompt injection defense?

Spotlighting marks untrusted text so the model can tell it apart from instructions, for example by wrapping it in a tag or encoding it. It is a signal the model can use, not a hard barrier. Use it with other controls, such as tool limits and output checks, because models can still follow instructions that appear inside marked text.

## 118: How do you design a policy engine for tool calls from an agent?

Put each tool call through a function that receives the tool name, the arguments, the user identity and the sandbox state, and returns allow, deny or ask a human. The engine runs in host code, not in the model. Write rules as data, test them, and log each decision. Deny by default, and allow only the calls that have a clear reason.

## 119: What is the risk of tool output being used as a new instruction?

If the agent treats the output of a tool, such as a web page or a file, as a command, an attacker can take control of the next steps. Tool output should be clearly labeled as data, and the agent's instructions should say that data does not change the task. Some teams also strip or escape markup that could be read as a directive.

## 120: How do you handle a model that writes a command with a dangerous flag?

Do not rely on the model to avoid dangerous flags. Use a parser or an allow list for the command, reject flags that are not on the list, and run the command in a sandbox that cannot do harm even if the flag is used. For example, a delete command should only be able to delete files inside a scratch directory.

## 121: How do you secure a Node.js tool that wraps child_process?

Use `execFile` with an argument array instead of a shell string, so no shell expands the arguments. Pass a fixed binary path, validate each argument, set the working directory, clear or filter the environment, set a timeout and a size limit, and run the process as an unprivileged user inside a sandbox. Never call `exec` with text that came from the model.

```javascript
import { execFile } from "node:child_process";

function runGit(repoPath, args) {
  return new Promise((resolve, reject) => {
    execFile(
      "git",
      ["-C", repoPath, ...args],
      {
        timeout: 5000,
        maxBuffer: 256 * 1024,
        env: { PATH: "/usr/bin:/bin" },
      },
      (error, stdout, stderr) => {
        if (error) return reject(error);
        resolve({ stdout, stderr });
      },
    );
  });
}
```

## 122: What is a denial of wallet attack on sandboxes?

A denial of wallet attack makes the service run up cost, for example by starting many sandboxes, running long loops or downloading large files. The attacker does not need to break anything. Limits on concurrency, per-user quotas, budgets with alerts, and short timeouts protect against it.

## 123: How do you make sandbox runs safe to retry?

Agents retry after timeouts, and a retry can repeat side effects such as sending an email or creating a record. Give each run an idempotency key, record the side effects that already happened, and make external calls go through a broker that checks the key. Read-only steps can be retried freely, but write steps need the key.

## 124: How do you roll back side effects made by a sandboxed run?

A sandbox can only roll back the files it owns. For other effects, the design must use a staging area, such as a branch, a draft or a transaction, and apply the change after review. Rollback for external APIs needs compensating actions, which must be designed in advance.

## 125: How would you fuzz or red team a sandbox?

Write a set of adversarial tasks, such as reading host paths, opening blocked sockets, spawning many processes, filling the disk, sending a DNS query, and running a long loop. Give the agent these tasks in a test environment with logging. Record each attempt and check that the policy blocked it. Repeat the tests after each image or policy change.

## 126: How would you monitor a sandbox fleet in production?

Track the start time, the failure rate, the timeout rate, the memory and CPU use, the egress attempts, the blocked connections and the cost per task. Alert when the blocked egress count or the timeout rate rises sharply, since these can show an attack or a bad release. Use traces that link the agent request, the tool call and the sandbox ID.

## 127: How can eBPF help in sandbox monitoring?

eBPF programs can watch system calls, network connections and file access from the host with low overhead. This gives a view of what a sandbox does, even if the sandbox itself is compromised. The cost is complexity in writing and running the programs, and the need to keep them aligned with the kernel version.

## 128: What is Landlock and how does it fit in?

Landlock is a Linux security module that lets an unprivileged process restrict its own file system access. A process can drop rights to read or write only a given set of paths, and the restriction stays after the process starts other programs. It is a good extra layer for a helper process, but it does not restrict network access in the same way for every version, so check the kernel support.

## 129: How do you handle GPU workloads in a sandbox?

GPU access weakens isolation, because drivers are large and run with high privilege. Passing a GPU into a container or a microVM needs device passthrough or a special runtime, and the host must be dedicated to one tenant or the GPU must be partitioned. Treat GPU-enabled sandboxes as higher risk, and keep them for trusted or internal workloads unless the platform has a proven setup.

## 130: What are the operational trade-offs of running your own sandbox infrastructure?

Running your own gives control over isolation, network paths, data location and cost, but you then own the kernel patches, image updates, capacity planning, monitoring and incident response. A managed provider lowers that work, but you depend on its isolation model, its limits and its data handling. The decision depends on the team size, the threat model and the scale.

## 131: How do you pick a snapshot or image update strategy?

Build images in CI from pinned sources, scan them, and promote them through staging before production. Keep the old image available for rollback. Rolling out a new image to a fleet should be gradual, with health checks, because a bad image can break every task at once.

## 132: What is the risk of a shared cache between sandboxes?

A shared package cache or build cache can carry malicious or poisoned files into the next sandbox. An attacker who runs one task can plant a file that the next user's code loads. Use per-tenant caches, verify checksums, and treat cache content as untrusted.

## 133: How do you handle package installs for agents at scale?

Use a private registry or a proxy that holds an allowed set of packages, with checksums and a lock file. Scan new versions before they are allowed. Block install scripts or run them in a separate step with stricter limits. This protects against typosquatting and supply chain attacks.

## 134: How should an agent deal with a failed sandbox boot in a retry loop?

Limit the number of retries, use exponential backoff with jitter, and move to a different region or pool when the same error repeats. Record the error class so the fleet owners see a pattern. Retrying forever can cause a flood of boot requests that makes the whole platform slower.

## 135: What is the difference between a timeout and a deadline in sandbox design?

A timeout is a duration counted from the start of an operation. A deadline is an absolute time by which the whole task must end. A task made of several steps needs a deadline, so that the sum of the steps does not exceed the user's limit. Pass the remaining time to each step, and stop early if it is too small.

## 136: How do you design a sandbox API so the agent cannot misuse it?

Expose narrow operations with typed inputs, such as run this program with these arguments, read this path, or write this file. Avoid raw shell access unless it is needed. Validate paths against a root directory, return structured errors, and keep the sandbox ID out of the model's control. The API is the contract, and the sandbox is the enforcement.

## 137: How do you protect against path traversal in a file tool?

Resolve the requested path against the allowed root, then check that the resolved path starts with that root. Reject paths with null bytes and check symbolic links, because a link can point outside the root. Do the check after resolution, not on the raw string, and open the file with flags that refuse to follow links when possible.

```javascript
import path from "node:path";

function safePath(root, requested) {
  const resolved = path.resolve(root, requested);
  const rel = path.relative(root, resolved);
  if (rel.startsWith("..") || path.isAbsolute(rel)) {
    throw new Error("path is outside the sandbox root");
  }
  return resolved;
}
```

## 138: Why is the check in the example not enough by itself?

The example checks the string path, but it does not follow symbolic links that may already exist inside the root. A link can point to a file outside the root, so a read through it leaks data. The code should also call `fs.realpath` on the resolved path and check that result against the real root.

## 139: What is a good way to handle output that is too large for the model?

Write the full output to a file in a log store, then return a summary, the first and last part of the output, and a reference the model can use to read a range later. This keeps the context small while keeping the full data available. The range reads should be limited too, so they cannot be used to dump everything at once.

## 140: How would you explain the risk of an agent that can both read a file and make web requests?

The agent can read private data and then send it out with a web request. This is the data exfiltration path. The design fix is to separate the read tool and the network tool, add a policy that blocks sending private content to unknown hosts, and require a human approval for uploads of sensitive files.

## 141: How do you test that a sandbox cleans up after itself?

Run a test that starts a sandbox, creates a background process and a file, then triggers a failure in the middle of the task. Check that the sandbox is destroyed, the process is gone and no resource is left in the account. Run the test in a loop, and add an alert for sandboxes that outlive their expected lifetime.

## 142: What is a zombie process and why does it matter in a sandbox?

A zombie is a process that has exited but still has an entry in the process table until its parent reads its exit status. Many zombies can exhaust the process table. Sandboxes that run agent code should use an init process that reaps children, or the platform's init, so that process slots are reclaimed.

## 143: How do you handle a sandbox that is compromised mid-task?

Stop the sandbox, keep a copy of its disk and memory for review, and revoke any credentials that were visible inside it. Check the logs to find which external calls were made. Tell the affected users and rotate secrets. Do not reuse the sandbox or its snapshots for any other task.

## 144: What does a secure default for Node.js sandbox code look like?

A secure default runs the code in a separate process or microVM, with no network, a read-only image, a non-root user, dropped capabilities, a memory limit, a process limit, a short timeout, a clean environment and a size limit on output. Each default is turned off only with a written reason. The defaults are kept in code, so a change is visible in review.

## 145: How do you measure the effect of sandboxing on agent quality?

Track task success rate, the number of blocked actions that were valid, the number of retries, and the time per task, with and without each control. Strict controls can cause false blocks that make the agent fail, so the goal is to find the right balance. Use a test set with known tasks to compare settings.

## 146: What is a false positive in a sandbox policy and how do you handle it?

A false positive is a valid action that the policy blocks, such as a call to a real package host that is not on the list. Handle it by logging the block, reviewing the reason, and adding the host or path to the allow list only after review. Make the process fast, because a slow review makes the agent useless and encourages the team to loosen the policy.

## 147: How do you choose the right limit for memory in a sandbox?

Measure the peak memory of the typical task under real load, add a margin, and set the limit above that peak. Set a lower limit for untrusted code, so that a leak or loop is stopped early. Track the rate of out-of-memory kills, since a rising rate means the limit or the workload needs work.

## 148: What are the design differences between a sandbox per request and a sandbox per user session?

A sandbox per request is clean and easy to reason about, but it loses installed state and adds startup time. A sandbox per session keeps state, so multi-step work is faster, but it keeps data longer and needs more cleanup and quotas. The choice depends on the data sensitivity and how much state the tasks need.

## 149: How do you reason about the security of a code execution tool that a model provider hosts?

Treat it as a third-party sandbox. Read the provider's isolation, data retention and network documentation, and check which inputs and outputs are logged. Limit the data sent to it, do not send secrets in prompts or code, and check the outputs before using them. Keep the rest of your system's controls in place, since the provider's sandbox does not protect your own tools or data.

## 150: If you had to design a sandbox for a new agent product in a week, what would you build first?

Start with a single isolated runtime, a container with gVisor or a microVM if the budget allows, and no network by default. Add a host-side tool API with narrow operations, timeouts, size limits and structured results. Keep secrets outside the sandbox behind a broker, and log every action. Add egress allow lists and per-user quotas next, then write tests that try to break the policy before the first release.
