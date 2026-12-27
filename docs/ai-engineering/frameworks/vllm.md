# vLLM Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions and answers about vLLM: 50 easy, 50 moderate and 50 advanced. The answers target the 0.x releases of vLLM (the V1 engine is the default), and the server examples use the `vllm serve` command and the OpenAI-compatible API. Engine code is in Python, and client code is in Node.js with the `openai` npm package.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is vLLM?](#1-what-is-vllm)
- [2: What problem does vLLM solve?](#2-what-problem-does-vllm-solve)
- [3: Which company or group created vLLM?](#3-which-company-or-group-created-vllm)
- [4: How do you install vLLM?](#4-how-do-you-install-vllm)
- [5: How do you start an OpenAI-compatible server with vLLM?](#5-how-do-you-start-an-openai-compatible-server-with-vllm)
- [6: Which API does the vLLM server expose?](#6-which-api-does-the-vllm-server-expose)
- [7: How do you call a vLLM server from Node.js?](#7-how-do-you-call-a-vllm-server-from-nodejs)
- [8: How do you run vLLM offline in Python without a server?](#8-how-do-you-run-vllm-offline-in-python-without-a-server)
- [9: What is the difference between LLM.generate and LLM.chat?](#9-what-is-the-difference-between-llmgenerate-and-llmchat)
- [10: What is a token in vLLM?](#10-what-is-a-token-in-vllm)
- [11: What does max_tokens control?](#11-what-does-max_tokens-control)
- [12: What does temperature control in SamplingParams?](#12-what-does-temperature-control-in-samplingparams)
- [13: What does top_p do?](#13-what-does-top_p-do)
- [14: What is the context window and how is it set in vLLM?](#14-what-is-the-context-window-and-how-is-it-set-in-vllm)
- [15: What is PagedAttention?](#15-what-is-pagedattention)
- [16: Why does the KV cache use so much GPU memory?](#16-why-does-the-kv-cache-use-so-much-gpu-memory)
- [17: What is a KV cache block?](#17-what-is-a-kv-cache-block)
- [18: What is continuous batching?](#18-what-is-continuous-batching)
- [19: What does the --gpu-memory-utilization flag do?](#19-what-does-the---gpu-memory-utilization-flag-do)
- [20: What is the difference between prefill and decode?](#20-what-is-the-difference-between-prefill-and-decode)
- [21: What does time to first token (TTFT) measure?](#21-what-does-time-to-first-token-ttft-measure)
- [22: What is inter-token latency?](#22-what-is-inter-token-latency)
- [23: What is throughput in LLM serving?](#23-what-is-throughput-in-llm-serving)
- [24: Which GPUs does vLLM support?](#24-which-gpus-does-vllm-support)
- [25: What is the default port and host of vllm serve?](#25-what-is-the-default-port-and-host-of-vllm-serve)
- [26: How does vLLM know which model to load?](#26-how-does-vllm-know-which-model-to-load)
- [27: How do you give a model a shorter name for API clients?](#27-how-do-you-give-a-model-a-shorter-name-for-api-clients)
- [28: How do you list the models a running server has?](#28-how-do-you-list-the-models-a-running-server-has)
- [29: What does the --dtype flag do?](#29-what-does-the---dtype-flag-do)
- [30: How do you check that a vLLM server is healthy?](#30-how-do-you-check-that-a-vllm-server-is-healthy)
- [31: Where does vLLM expose Prometheus metrics?](#31-where-does-vllm-expose-prometheus-metrics)
- [32: What is the chat template?](#32-what-is-the-chat-template)
- [33: What is a system message in the chat API?](#33-what-is-a-system-message-in-the-chat-api)
- [34: How do you stream a response from vLLM in Node.js?](#34-how-do-you-stream-a-response-from-vllm-in-nodejs)
- [35: How do you set the temperature and max tokens on an API request?](#35-how-do-you-set-the-temperature-and-max-tokens-on-an-api-request)
- [36: What is the stop parameter?](#36-what-is-the-stop-parameter)
- [37: What does the logprobs option return?](#37-what-does-the-logprobs-option-return)
- [38: What is the n parameter in a completion request?](#38-what-is-the-n-parameter-in-a-completion-request)
- [39: What is the difference between a base model and an instruct model?](#39-what-is-the-difference-between-a-base-model-and-an-instruct-model)
- [40: What is quantization in one sentence?](#40-what-is-quantization-in-one-sentence)
- [41: How do you load a quantized model in vLLM?](#41-how-do-you-load-a-quantized-model-in-vllm)
- [42: What is tensor parallelism?](#42-what-is-tensor-parallelism)
- [43: How do you use two GPUs for one model?](#43-how-do-you-use-two-gpus-for-one-model)
- [44: What does the CUDA_VISIBLE_DEVICES variable do with vLLM?](#44-what-does-the-cuda_visible_devices-variable-do-with-vllm)
- [45: What is a LoRA adapter?](#45-what-is-a-lora-adapter)
- [46: How do you start a server with a LoRA adapter?](#46-how-do-you-start-a-server-with-a-lora-adapter)
- [47: What is speculative decoding?](#47-what-is-speculative-decoding)
- [48: What is prefix caching?](#48-what-is-prefix-caching)
- [49: What is the default for prefix caching in V1?](#49-what-is-the-default-for-prefix-caching-in-v1)
- [50: What is structured output in vLLM?](#50-what-is-structured-output-in-vllm)

### Moderate Questions (51-100)

- [51: What does --max-num-seqs control?](#51-what-does---max-num-seqs-control)
- [52: What does --max-num-batched-tokens control?](#52-what-does---max-num-batched-tokens-control)
- [53: What is chunked prefill?](#53-what-is-chunked-prefill)
- [54: How do you tune a server for low latency versus high throughput?](#54-how-do-you-tune-a-server-for-low-latency-versus-high-throughput)
- [55: How do you pick the right value for --max-model-len?](#55-how-do-you-pick-the-right-value-for---max-model-len)
- [56: What happens when a request is too long for the context window?](#56-what-happens-when-a-request-is-too-long-for-the-context-window)
- [57: How do you run a model across several machines?](#57-how-do-you-run-a-model-across-several-machines)
- [58: What is data parallelism in vLLM?](#58-what-is-data-parallelism-in-vllm)
- [59: What is expert parallelism?](#59-what-is-expert-parallelism)
- [60: When would you choose tensor parallelism over data parallelism?](#60-when-would-you-choose-tensor-parallelism-over-data-parallelism)
- [61: How do you choose a quantization method for production?](#61-how-do-you-choose-a-quantization-method-for-production)
- [62: What is the KV cache dtype option?](#62-what-is-the-kv-cache-dtype-option)
- [63: How does speculative decoding get configured?](#63-how-does-speculative-decoding-get-configured)
- [64: When does speculative decoding help and when does it hurt?](#64-when-does-speculative-decoding-help-and-when-does-it-hurt)
- [65: What does --enable-prefix-caching change for a deployment?](#65-what-does---enable-prefix-caching-change-for-a-deployment)
- [66: How do you disable prefix caching?](#66-how-do-you-disable-prefix-caching)
- [67: How do you serve several LoRA adapters efficiently?](#67-how-do-you-serve-several-lora-adapters-efficiently)
- [68: What does --max-lora-rank do?](#68-what-does---max-lora-rank-do)
- [69: How do you get structured JSON from a vLLM server?](#69-how-do-you-get-structured-json-from-a-vllm-server)
- [70: What is the difference between JSON mode and a JSON schema?](#70-what-is-the-difference-between-json-mode-and-a-json-schema)
- [71: How do you choose a structured output backend?](#71-how-do-you-choose-a-structured-output-backend)
- [72: How does tool calling work with vLLM?](#72-how-does-tool-calling-work-with-vllm)
- [73: What two server flags does tool calling need?](#73-what-two-server-flags-does-tool-calling-need)
- [74: How do you define a tool in a Node.js client request?](#74-how-do-you-define-a-tool-in-a-nodejs-client-request)
- [75: How do you send a tool result back to the model?](#75-how-do-you-send-a-tool-result-back-to-the-model)
- [76: What is the reasoning parser flag for?](#76-what-is-the-reasoning-parser-flag-for)
- [77: What is the difference between the completions API and the chat API?](#77-what-is-the-difference-between-the-completions-api-and-the-chat-api)
- [78: How do you embed text with vLLM?](#78-how-do-you-embed-text-with-vllm)
- [79: How do you protect a vLLM server with an API key?](#79-how-do-you-protect-a-vllm-server-with-an-api-key)
- [80: Why should you not expose a vLLM server directly to the internet?](#80-why-should-you-not-expose-a-vllm-server-directly-to-the-internet)
- [81: How do you run vLLM in Docker?](#81-how-do-you-run-vllm-in-docker)
- [82: Why does --ipc=host matter in Docker?](#82-why-does---ipchost-matter-in-docker)
- [83: How do you deploy vLLM on Kubernetes?](#83-how-do-you-deploy-vllm-on-kubernetes)
- [84: Why do vLLM pods take a long time to become ready?](#84-why-do-vllm-pods-take-a-long-time-to-become-ready)
- [85: How do you request a GPU for a vLLM pod?](#85-how-do-you-request-a-gpu-for-a-vllm-pod)
- [86: What metrics should you watch in production?](#86-what-metrics-should-you-watch-in-production)
- [87: What does the vllm:num_requests_waiting metric tell you?](#87-what-does-the-vllmnum_requests_waiting-metric-tell-you)
- [88: How do you find the KV cache usage of a running server?](#88-how-do-you-find-the-kv-cache-usage-of-a-running-server)
- [89: What is request preemption in vLLM?](#89-what-is-request-preemption-in-vllm)
- [90: How do you benchmark a vLLM server?](#90-how-do-you-benchmark-a-vllm-server)
- [91: Why do benchmark results vary between runs?](#91-why-do-benchmark-results-vary-between-runs)
- [92: What is CUDA graph capture and why does vLLM use it?](#92-what-is-cuda-graph-capture-and-why-does-vllm-use-it)
- [93: What does --enforce-eager do?](#93-what-does---enforce-eager-do)
- [94: What does --cpu-offload-gb do?](#94-what-does---cpu-offload-gb-do)
- [95: What does --swap-space control?](#95-what-does---swap-space-control)
- [96: What is the difference between a sampling parameter and a server flag?](#96-what-is-the-difference-between-a-sampling-parameter-and-a-server-flag)
- [97: How do you pass extra options that the OpenAI client does not know about?](#97-how-do-you-pass-extra-options-that-the-openai-client-does-not-know-about)
- [98: How do you handle the HTTP 429 or 503 errors from a busy server?](#98-how-do-you-handle-the-http-429-or-503-errors-from-a-busy-server)
- [99: What is the difference between vllm serve and the Python API for a team?](#99-what-is-the-difference-between-vllm-serve-and-the-python-api-for-a-team)
- [100: What is the typical flow when you move a model from a laptop to a production GPU server?](#100-what-is-the-typical-flow-when-you-move-a-model-from-a-laptop-to-a-production-gpu-server)

### Advanced Questions (101-150)

- [101: How does the PagedAttention kernel read a sequence's cache?](#101-how-does-the-pagedattention-kernel-read-a-sequences-cache)
- [102: Why does block size matter in vLLM?](#102-why-does-block-size-matter-in-vllm)
- [103: How does vLLM share a KV cache block between two requests?](#103-how-does-vllm-share-a-kv-cache-block-between-two-requests)
- [104: How does the V1 scheduler differ from the older V0 design?](#104-how-does-the-v1-scheduler-differ-from-the-older-v0-design)
- [105: What does it mean that the V1 engine uses an asynchronous loop?](#105-what-does-it-mean-that-the-v1-engine-uses-an-asynchronous-loop)
- [106: How does vLLM decide which requests to admit to a batch?](#106-how-does-vllm-decide-which-requests-to-admit-to-a-batch)
- [107: What is the difference between recomputation and swapping when you preempt?](#107-what-is-the-difference-between-recomputation-and-swapping-when-you-preempt)
- [108: How does tensor parallel attention split the work?](#108-how-does-tensor-parallel-attention-split-the-work)
- [109: Why does the tensor parallel size need to divide the number of KV heads?](#109-why-does-the-tensor-parallel-size-need-to-divide-the-number-of-kv-heads)
- [110: What communication does tensor parallelism need each layer?](#110-what-communication-does-tensor-parallelism-need-each-layer)
- [111: How does pipeline parallelism affect latency?](#111-how-does-pipeline-parallelism-affect-latency)
- [112: How does expert parallelism route tokens to experts?](#112-how-does-expert-parallelism-route-tokens-to-experts)
- [113: What is the difference between data parallel and tensor parallel for MoE models?](#113-what-is-the-difference-between-data-parallel-and-tensor-parallel-for-moe-models)
- [114: How do you size GPU memory for a deployment?](#114-how-do-you-size-gpu-memory-for-a-deployment)
- [115: How do you compute the KV cache size per token?](#115-how-do-you-compute-the-kv-cache-size-per-token)
- [116: How does FP8 quantization work in vLLM?](#116-how-does-fp8-quantization-work-in-vllm)
- [117: What is the difference between weight-only and weight-and-activation quantization?](#117-what-is-the-difference-between-weight-only-and-weight-and-activation-quantization)
- [118: Why can a quantized model be slower in some cases?](#118-why-can-a-quantized-model-be-slower-in-some-cases)
- [119: How does LoRA batching work across different adapters?](#119-how-does-lora-batching-work-across-different-adapters)
- [120: What is the cost of LoRA rank in serving?](#120-what-is-the-cost-of-lora-rank-in-serving)
- [121: How does speculative decoding verify draft tokens?](#121-how-does-speculative-decoding-verify-draft-tokens)
- [122: What is the acceptance rate in speculative decoding and why does it matter?](#122-what-is-the-acceptance-rate-in-speculative-decoding-and-why-does-it-matter)
- [123: How do you tune the number of speculative tokens?](#123-how-do-you-tune-the-number-of-speculative-tokens)
- [124: How does vLLM handle a request that is cancelled by the client?](#124-how-does-vllm-handle-a-request-that-is-cancelled-by-the-client)
- [125: What are the security risks of serving a model with trust_remote_code?](#125-what-are-the-security-risks-of-serving-a-model-with-trust_remote_code)
- [126: How do you run vLLM behind a load balancer across several replicas?](#126-how-do-you-run-vllm-behind-a-load-balancer-across-several-replicas)
- [127: Why is round robin a poor load balancing choice for LLMs?](#127-why-is-round-robin-a-poor-load-balancing-choice-for-llms)
- [128: How do you keep prefix cache hits high across replicas?](#128-how-do-you-keep-prefix-cache-hits-high-across-replicas)
- [129: How do you roll out a new model version without downtime?](#129-how-do-you-roll-out-a-new-model-version-without-downtime)
- [130: How do you handle a request that needs more memory than the cache has?](#130-how-do-you-handle-a-request-that-needs-more-memory-than-the-cache-has)
- [131: What is the impact of the --max-num-batched-tokens setting on chunked prefill?](#131-what-is-the-impact-of-the---max-num-batched-tokens-setting-on-chunked-prefill)
- [132: What is a GPU graph memory pool and why does it matter for capacity?](#132-what-is-a-gpu-graph-memory-pool-and-why-does-it-matter-for-capacity)
- [133: How do you tune vLLM for a model with a very long context?](#133-how-do-you-tune-vllm-for-a-model-with-a-very-long-context)
- [134: What is attention backend selection in vLLM?](#134-what-is-attention-backend-selection-in-vllm)
- [135: How do you profile a slow vLLM deployment?](#135-how-do-you-profile-a-slow-vllm-deployment)
- [136: Why might GPU utilization look low even when the server is busy?](#136-why-might-gpu-utilization-look-low-even-when-the-server-is-busy)
- [137: How does vLLM handle multimodal inputs?](#137-how-does-vllm-handle-multimodal-inputs)
- [138: How does vLLM support the OpenAI tool and structured output features in one request?](#138-how-does-vllm-support-the-openai-tool-and-structured-output-features-in-one-request)
- [139: How do you make a multi-tenant vLLM server fair between users?](#139-how-do-you-make-a-multi-tenant-vllm-server-fair-between-users)
- [140: How do you update the vLLM version safely?](#140-how-do-you-update-the-vllm-version-safely)
- [141: Why should you pin the vLLM version and CUDA stack together?](#141-why-should-you-pin-the-vllm-version-and-cuda-stack-together)
- [142: How do you test structured output or tool calling in CI?](#142-how-do-you-test-structured-output-or-tool-calling-in-ci)
- [143: What is the difference between greedy decoding and beam search in vLLM?](#143-what-is-the-difference-between-greedy-decoding-and-beam-search-in-vllm)
- [144: How do you get reproducible outputs from vLLM?](#144-how-do-you-get-reproducible-outputs-from-vllm)
- [145: Why can the same prompt give slightly different outputs on a busy server?](#145-why-can-the-same-prompt-give-slightly-different-outputs-on-a-busy-server)
- [146: What is disaggregated prefill and why would you use it?](#146-what-is-disaggregated-prefill-and-why-would-you-use-it)
- [147: How do you design a vLLM serving platform for many teams and models?](#147-how-do-you-design-a-vllm-serving-platform-for-many-teams-and-models)
- [148: How would you debug an out-of-memory error at startup?](#148-how-would-you-debug-an-out-of-memory-error-at-startup)
- [149: How would you debug a sudden rise in time to first token?](#149-how-would-you-debug-a-sudden-rise-in-time-to-first-token)
- [150: How would you decide between vLLM and another serving engine for a new product?](#150-how-would-you-decide-between-vllm-and-another-serving-engine-for-a-new-product)

---

# Easy Questions (1-50)

## 1: What is vLLM?

vLLM is an open-source inference and serving engine for large language models. It is built to serve many requests at once with high throughput and low memory waste. It is written mainly in Python, with performance-critical parts in C++ and CUDA.

## 2: What problem does vLLM solve?

Serving a language model is slow and memory hungry, because each request needs a growing cache of attention keys and values. Naive servers waste GPU memory and wait for one batch to finish before starting the next. vLLM uses better memory management and scheduling so the same GPU can serve more users with less waiting.

## 3: Which company or group created vLLM?

vLLM started as a research project at UC Berkeley's Sky Computing Lab. It is now maintained as a community project under the vLLM project on GitHub, with many contributors from companies and universities.

## 4: How do you install vLLM?

Install it from PyPI with pip, or with uv for a faster setup. A GPU build needs a compatible CUDA driver.

```shell
pip install vllm
# or
uv pip install vllm
```

## 5: How do you start an OpenAI-compatible server with vLLM?

Run the `vllm serve` command with a model name from Hugging Face. The server listens on port 8000 by default.

```shell
vllm serve meta-llama/Llama-3.1-8B-Instruct --port 8000
```

## 6: Which API does the vLLM server expose?

The server exposes an OpenAI-compatible HTTP API. The main routes are `/v1/chat/completions`, `/v1/completions`, `/v1/embeddings` and `/v1/models`. Because the API matches OpenAI's, most OpenAI client libraries work with only a change to the base URL.

## 7: How do you call a vLLM server from Node.js?

Install the `openai` npm package and point its `baseURL` at the vLLM server. The API key can be any string unless you started the server with `--api-key`.

```javascript
import OpenAI from "openai";

const client = new OpenAI({
  baseURL: "http://localhost:8000/v1",
  apiKey: "EMPTY",
});

const response = await client.chat.completions.create({
  model: "meta-llama/Llama-3.1-8B-Instruct",
  messages: [{ role: "user", content: "Say hello in one sentence." }],
});

console.log(response.choices[0].message.content);
```

## 8: How do you run vLLM offline in Python without a server?

Create an `LLM` object and call `generate` with a list of prompts and a `SamplingParams` object. This is useful for batch jobs, such as scoring a dataset.

```python
from vllm import LLM, SamplingParams

llm = LLM(model="facebook/opt-125m")
params = SamplingParams(temperature=0.8, max_tokens=64)

outputs = llm.generate(["The capital of France is"], params)
for output in outputs:
    print(output.outputs[0].text)
```

## 9: What is the difference between LLM.generate and LLM.chat?

`generate` takes raw prompt strings and sends them to the model as is. `chat` takes a list of messages with roles such as system and user, and applies the model's chat template before generating. Use `chat` for instruction-tuned models.

## 10: What is a token in vLLM?

A token is the unit of text the model reads and writes. It is a piece of a word, a whole short word, or a punctuation mark, depending on the tokenizer. vLLM counts speed and memory use in tokens, so limits like `max_tokens` and `--max-model-len` are token counts.

## 11: What does max_tokens control?

`max_tokens` is the maximum number of new tokens the model may generate for one request. It does not include the prompt. Generation can stop earlier if the model emits an end-of-sequence token.

## 12: What does temperature control in SamplingParams?

Temperature controls randomness in token choice. A value of 0 picks the most likely token every time, which makes output almost deterministic. Higher values, such as 0.8 or 1.0, make the output more varied.

## 13: What does top_p do?

`top_p` (nucleus sampling) keeps the smallest set of tokens whose probabilities add up to at least `top_p`, then samples from that set. A value of 0.9 cuts off the unlikely tail of the distribution.

## 14: What is the context window and how is it set in vLLM?

The context window is the maximum number of tokens the model can see at once, which includes the prompt and the generated output. vLLM reads the default from the model config. You can lower it with `--max-model-len` to save memory.

```shell
vllm serve Qwen/Qwen2.5-7B-Instruct --max-model-len 8192
```

## 15: What is PagedAttention?

PagedAttention is the memory technique at the heart of vLLM. It stores the attention key and value cache in fixed-size blocks, the way an operating system pages memory. Blocks do not need to be next to each other in GPU memory, so memory waste drops a lot.

## 16: Why does the KV cache use so much GPU memory?

The model keeps a key and a value vector for every token of every running request, in every layer. This grows with the number of tokens and the number of concurrent requests. For long contexts and many users, the KV cache is often larger than the model weights.

## 17: What is a KV cache block?

A block is a fixed group of token slots in the KV cache, for example 16 tokens. PagedAttention allocates blocks on demand as a sequence grows. A block can be freed as soon as no running request uses it.

## 18: What is continuous batching?

Continuous batching lets new requests join a running batch at each decoding step, instead of waiting for the whole batch to finish. A request that ends early frees its slot right away. This keeps the GPU busy and improves throughput.

## 19: What does the --gpu-memory-utilization flag do?

It sets the fraction of GPU memory vLLM may use, with a default of 0.9. Memory left after loading the weights and reserving space for activations goes to the KV cache. Raising it gives more cache and more concurrent requests, but leaves less headroom for other programs on the same GPU.

```shell
vllm serve meta-llama/Llama-3.1-8B-Instruct --gpu-memory-utilization 0.85
```

## 20: What is the difference between prefill and decode?

Prefill processes the whole prompt in one pass and builds its KV cache. Decode then produces output one token at a time, each step reading the cache. Prefill is compute heavy, and decode is memory bandwidth heavy.

## 21: What does time to first token (TTFT) measure?

TTFT is the time from sending a request to receiving the first output token. It mostly depends on the prefill work and on how long the request waits in the queue. Users notice it most in chat apps.

## 22: What is inter-token latency?

Inter-token latency is the average time between two output tokens after the first one. It decides how fast the answer appears to stream. vLLM reports it in its metrics.

## 23: What is throughput in LLM serving?

Throughput is the total number of tokens the server produces per second across all users. It is different from the speed of one request. A server can have high throughput and still feel slow to a single user if it runs many requests at once.

## 24: Which GPUs does vLLM support?

vLLM mainly targets NVIDIA GPUs with CUDA. It also supports AMD GPUs with ROCm, and has backends for CPUs and other accelerators such as Intel XPU and some TPU setups. Check the install guide for the hardware you have, because support changes between releases.

## 25: What is the default port and host of vllm serve?

The default host is `0.0.0.0` and the default port is `8000`. Use `--host` and `--port` to change them. Bind to `127.0.0.1` in development if you do not want other machines to reach the server.

```shell
vllm serve Qwen/Qwen2.5-7B-Instruct --host 127.0.0.1 --port 9000
```

## 26: How does vLLM know which model to load?

You pass a model ID such as a Hugging Face repository name, or a local directory path. vLLM reads the config, tokenizer and weight files from that location. For gated models, you need a Hugging Face token with access.

## 27: How do you give a model a shorter name for API clients?

Use `--served-model-name`. Clients then send that name in the `model` field instead of the full repository path.

```shell
vllm serve meta-llama/Llama-3.1-8B-Instruct --served-model-name llama
```

## 28: How do you list the models a running server has?

Send a GET request to `/v1/models`. It returns the name of the base model and any LoRA adapters loaded with the server.

```javascript
const models = await client.models.list();
for await (const model of models) {
  console.log(model.id);
}
```

## 29: What does the --dtype flag do?

It sets the data type used for the model weights and activations, for example `auto`, `float16`, `bfloat16` or `float32`. The default `auto` uses the type stored in the model config. Lower precision uses less memory and runs faster on modern GPUs.

## 30: How do you check that a vLLM server is healthy?

Send a GET request to `/health`. It returns HTTP 200 when the engine is ready. Kubernetes readiness and liveness probes use this route.

```shell
curl -s http://localhost:8000/health
```

## 31: Where does vLLM expose Prometheus metrics?

The server exposes metrics at `/metrics` in the Prometheus text format. The metrics include request counts, queue size, token counts, and latency histograms such as time to first token.

## 32: What is the chat template?

A chat template is a Jinja template stored with the model's tokenizer. It turns a list of messages into the exact text format the model was trained on, including special tokens. vLLM applies it automatically for the chat API, and you can override it with `--chat-template`.

## 33: What is a system message in the chat API?

The system message sets general instructions for the model, such as its role or the answer style. It comes first in the `messages` array. Models use it differently, so check how your model's chat template handles it.

```javascript
const response = await client.chat.completions.create({
  model: "llama",
  messages: [
    { role: "system", content: "You answer in one short paragraph." },
    { role: "user", content: "What is a KV cache?" },
  ],
});
```

## 34: How do you stream a response from vLLM in Node.js?

Set `stream: true` and read the response as an async iterable. Each chunk holds a small piece of the answer in `delta.content`.

```javascript
const stream = await client.chat.completions.create({
  model: "llama",
  messages: [{ role: "user", content: "Write a haiku about GPUs." }],
  stream: true,
});

for await (const chunk of stream) {
  process.stdout.write(chunk.choices[0]?.delta?.content ?? "");
}
```

## 35: How do you set the temperature and max tokens on an API request?

Send `temperature` and `max_tokens` in the request body. The server uses them for that request only. Missing values fall back to the server defaults.

```javascript
const response = await client.chat.completions.create({
  model: "llama",
  messages: [{ role: "user", content: "Give me three names for a cat." }],
  temperature: 0.7,
  max_tokens: 100,
});
```

## 36: What is the stop parameter?

`stop` is a string or list of strings that ends generation when the model produces one of them. The stop string itself is not included in the output. Use it to end a response at a marker you control.

## 37: What does the logprobs option return?

Setting `logprobs` asks the server to return the log probability of each generated token, and optionally the top alternatives. You can use it for confidence scores or for ranking answers. It costs extra memory and time, so turn it on only when you need it.

## 38: What is the n parameter in a completion request?

`n` asks the model for several independent completions for the same prompt in one request. vLLM shares the prompt's KV cache across them, so it is cheaper than sending the same request several times.

## 39: What is the difference between a base model and an instruct model?

A base model only predicts the next token of text, so it continues the prompt. An instruct model is further trained to follow instructions and answer in a chat format. For chat apps, use the instruct version with the chat API.

## 40: What is quantization in one sentence?

Quantization stores model weights (and sometimes the cache) with fewer bits, such as 8-bit or 4-bit numbers instead of 16-bit. This cuts memory use and often speeds up inference, at some cost in accuracy.

## 41: How do you load a quantized model in vLLM?

Point `vllm serve` at a model that is already quantized, such as an AWQ or GPTQ checkpoint. You can also ask vLLM to quantize some models on load, for example with FP8 on supported GPUs.

```shell
vllm serve TheBloke/Llama-2-7B-AWQ --quantization awq
```

## 42: What is tensor parallelism?

Tensor parallelism splits each layer's weight matrices across several GPUs. Every GPU computes part of each layer, and they combine results between steps. It lets a model that does not fit on one GPU run across several.

## 43: How do you use two GPUs for one model?

Set `--tensor-parallel-size` (or `-tp`) to the number of GPUs. The GPUs must be on one machine and connected well, such as with NVLink.

```shell
vllm serve meta-llama/Llama-3.1-70B-Instruct --tensor-parallel-size 4
```

## 44: What does the CUDA_VISIBLE_DEVICES variable do with vLLM?

It limits which GPUs the process can see. For example, `CUDA_VISIBLE_DEVICES=0,1` makes only the first two GPUs available. Set it before you start the server to control where vLLM runs.

```shell
CUDA_VISIBLE_DEVICES=0,1 vllm serve Qwen/Qwen2.5-14B-Instruct -tp 2
```

## 45: What is a LoRA adapter?

A LoRA adapter is a small set of extra weights trained on top of a base model. It changes the model's behavior for a task without copying the whole model. vLLM can serve one base model with many adapters at the same time.

## 46: How do you start a server with a LoRA adapter?

Pass `--enable-lora` and name the adapter with `--lora-modules`. Clients then choose the adapter by putting its name in the `model` field.

```shell
vllm serve meta-llama/Llama-3.1-8B-Instruct \
  --enable-lora \
  --lora-modules sql-helper=/models/adapters/sql-helper
```

## 47: What is speculative decoding?

Speculative decoding uses a cheap method to guess several future tokens, then the main model checks them in one pass. If the guesses are right, the server gets several tokens for the cost of one step. The output distribution stays the same as normal decoding.

## 48: What is prefix caching?

Prefix caching reuses the KV cache for a prompt prefix that repeats across requests, such as a long system prompt. The server skips the prefill work for the shared part. It helps most when many requests start with the same long text.

## 49: What is the default for prefix caching in V1?

In the V1 engine, prefix caching is on by default for most models. You can turn it off with `--no-enable-prefix-caching`. Check the release notes for your version, because defaults change over time.

## 50: What is structured output in vLLM?

Structured output forces the model to produce text that follows a schema, such as valid JSON. vLLM does this with guided decoding, which limits the tokens the model may choose at each step. You request it with the `response_format` field in the chat API.

# Moderate Questions (51-100)

## 51: What does --max-num-seqs control?

It sets the maximum number of sequences the scheduler runs in one step. A higher value allows more concurrent requests and better throughput, but each running sequence needs KV cache memory. If the cache runs out, requests wait in the queue.

## 52: What does --max-num-batched-tokens control?

It caps how many tokens the scheduler processes in one forward pass, counting prefill and decode tokens together. A lower value makes each step smaller, which lowers latency for running requests. A higher value favors throughput and faster prefill.

## 53: What is chunked prefill?

Chunked prefill splits a long prompt into smaller pieces and mixes them with decode steps of other requests. This stops one long prompt from stalling everyone else. In V1 it is on by default.

## 54: How do you tune a server for low latency versus high throughput?

For low latency, use smaller batch limits and a smaller `--max-num-batched-tokens`, so each step finishes quickly. For high throughput, raise `--max-num-seqs` and `--max-num-batched-tokens`, and use more memory for the cache. Measure both with a load test, because the best values depend on your model, GPU and traffic.

## 55: How do you pick the right value for --max-model-len?

Set it to the longest input and output your application needs, not the model's maximum. A smaller value leaves more memory for the KV cache, so more requests fit at once. If a request is longer than this value, the server rejects it.

## 56: What happens when a request is too long for the context window?

The server returns an error (HTTP 400) saying the prompt plus `max_tokens` is longer than the maximum model length. The client should trim the input or lower `max_tokens`. Check the length with the tokenizer before sending.

## 57: How do you run a model across several machines?

Use pipeline parallelism with `--pipeline-parallel-size`, which splits the layers into stages placed on different nodes. Multi-node setups also need a Ray cluster or the right distributed backend. Tensor parallelism inside each node is usually faster, so combine the two when a model is very large.

```shell
vllm serve <model> --tensor-parallel-size 8 --pipeline-parallel-size 2
```

## 58: What is data parallelism in vLLM?

Data parallelism runs several full copies of the model, each on its own set of GPUs. Incoming requests are spread across the copies. It raises total throughput when the model fits on the GPUs you give each copy.

```shell
vllm serve <model> --data-parallel-size 2 --tensor-parallel-size 2
```

## 59: What is expert parallelism?

Expert parallelism is used with Mixture-of-Experts models, where each token uses only a few expert sub-networks. The experts are spread across GPUs, and the flag `--enable-expert-parallel` turns this on. It lets very large MoE models fit and run fast.

## 60: When would you choose tensor parallelism over data parallelism?

Choose tensor parallelism when the model does not fit on one GPU, or when you need lower latency for one request. Choose data parallelism when the model fits on one set of GPUs and you need more total throughput. Many production setups combine the two.

## 61: How do you choose a quantization method for production?

FP8 is a good default on recent NVIDIA GPUs (Hopper and newer), because it keeps accuracy close to 16-bit and speeds up the model. AWQ and GPTQ 4-bit cut memory the most, at a larger accuracy cost. Always test quality on your own evaluation set before you ship a quantized model.

## 62: What is the KV cache dtype option?

`--kv-cache-dtype` sets the number format for the KV cache, for example `auto`, `fp8` or `fp8_e4m3`. Storing the cache in FP8 roughly halves its size compared with 16-bit, so more tokens fit. It can affect accuracy, so test it.

## 63: How does speculative decoding get configured?

Pass a JSON string to `--speculative-config`. You name the method, such as `ngram` (no extra model) or a draft model, and set how many tokens to guess per step. The right setting depends on how predictable your output is.

```shell
vllm serve meta-llama/Llama-3.1-8B-Instruct \
  --speculative-config '{"method": "ngram", "num_speculative_tokens": 5, "prompt_lookup_max": 4}'
```

## 64: When does speculative decoding help and when does it hurt?

It helps when the output is predictable and the batch is small, such as one user with a long answer that repeats parts of the prompt. It can hurt when the server is already busy with large batches, because the extra guessing work takes compute. Benchmark with real traffic before turning it on.

## 65: What does --enable-prefix-caching change for a deployment?

It turns on reuse of the KV cache for repeated prompt prefixes. Use it with chat apps that send the same system prompt or few-shot examples every time. Check your metrics for the cache hit rate after you enable it.

## 66: How do you disable prefix caching?

Use `--no-enable-prefix-caching`. You might do this to get consistent timing in a benchmark, or when prompts never repeat and the hashing has no benefit.

## 67: How do you serve several LoRA adapters efficiently?

Load them all at startup with `--lora-modules`, or register them at runtime, and set `--max-loras` to the number that can be active in one batch. Each request picks its adapter by name. Requests for different adapters can share one batch, so the base model is loaded only once.

## 68: What does --max-lora-rank do?

It sets the largest LoRA rank the server accepts. A higher value lets you load adapters trained with larger ranks, but reserves more memory for them. Set it to the highest rank among your adapters.

## 69: How do you get structured JSON from a vLLM server?

Send a `response_format` with type `json_schema` in the chat request. The server then limits the output so it matches the schema. Your code can parse the result with `JSON.parse` without guessing.

```javascript
const response = await client.chat.completions.create({
  model: "llama",
  messages: [
    { role: "user", content: "Extract the name and age from: Ana is 31." },
  ],
  response_format: {
    type: "json_schema",
    json_schema: {
      name: "person",
      schema: {
        type: "object",
        properties: {
          name: { type: "string" },
          age: { type: "integer" },
        },
        required: ["name", "age"],
      },
    },
  },
});

const person = JSON.parse(response.choices[0].message.content);
```

## 70: What is the difference between JSON mode and a JSON schema?

JSON mode only makes sure the output is valid JSON, with no fixed fields. A JSON schema also fixes the field names, types and required fields. Use a schema when your code depends on a specific shape.

## 71: How do you choose a structured output backend?

vLLM picks a guided decoding backend (such as xgrammar) by default. You can change it through the structured output settings in the server config. Check the docs for your version, because the option names have changed between releases.

## 72: How does tool calling work with vLLM?

You send a list of tools (functions with JSON schemas) with the request. When the model decides to call one, the response contains a tool call with the name and arguments as JSON. Your code runs the function and sends the result back in a message with the role `tool`.

## 73: What two server flags does tool calling need?

You need `--enable-auto-tool-choice` so the model can decide to call tools, and `--tool-call-parser` so vLLM can read the model's tool call format. The parser name depends on the model family, such as `hermes` or `llama3_json`.

```shell
vllm serve NousResearch/Hermes-3-Llama-3.1-8B \
  --enable-auto-tool-choice \
  --tool-call-parser hermes
```

## 74: How do you define a tool in a Node.js client request?

Pass a `tools` array. Each entry has `type: 'function'` and a `function` object with a name, a description and a JSON schema for the parameters.

```javascript
const tools = [
  {
    type: "function",
    function: {
      name: "get_weather",
      description: "Get the current weather for a city",
      parameters: {
        type: "object",
        properties: { city: { type: "string" } },
        required: ["city"],
      },
    },
  },
];

const response = await client.chat.completions.create({
  model: "llama",
  messages: [{ role: "user", content: "What is the weather in Tbilisi?" }],
  tools,
  tool_choice: "auto",
});

const calls = response.choices[0].message.tool_calls ?? [];
for (const call of calls) {
  console.log(call.function.name, call.function.arguments);
}
```

## 75: How do you send a tool result back to the model?

Add the assistant message that contains the tool call, then add a message with role `tool`, the matching `tool_call_id`, and the result as a string. Call the model again so it can write the final answer.

## 76: What is the reasoning parser flag for?

`--reasoning-parser` tells vLLM how to split a model's thinking text from its final answer, for models that output reasoning in tags. The separated reasoning is then returned in its own field. Use the parser name that matches your model family.

## 77: What is the difference between the completions API and the chat API?

The completions API takes one prompt string and returns text, with no roles or templates. The chat API takes messages, applies the chat template, and supports tools and roles. Most apps should use the chat API.

## 78: How do you embed text with vLLM?

Serve an embedding model and call `/v1/embeddings` with the input text. The response has a vector per input. Use a model that is trained for embeddings, not a chat model.

```javascript
const result = await client.embeddings.create({
  model: "BAAI/bge-small-en-v1.5",
  input: ["vLLM serves models fast."],
});

console.log(result.data[0].embedding.length);
```

## 79: How do you protect a vLLM server with an API key?

Start the server with `--api-key` and a secret string. Clients must then send it as a bearer token in the `Authorization` header. The OpenAI client sends it when you set `apiKey` to that secret.

```shell
vllm serve Qwen/Qwen2.5-7B-Instruct --api-key "$VLLM_SECRET"
```

## 80: Why should you not expose a vLLM server directly to the internet?

vLLM focuses on serving models, not on user accounts, rate limits or billing. Put it behind a gateway or reverse proxy that handles TLS, authentication, rate limits and logging. Keep it on a private network where you can.

## 81: How do you run vLLM in Docker?

Use the official `vllm/vllm-openai` image. Pass the GPUs with `--gpus all`, mount your Hugging Face cache so models are not downloaded again, and set `--ipc=host` so the worker processes can share memory.

```shell
docker run --gpus all --ipc=host -p 8000:8000 \
  -v ~/.cache/huggingface:/root/.cache/huggingface \
  -e HF_TOKEN="$HF_TOKEN" \
  vllm/vllm-openai:latest \
  --model meta-llama/Llama-3.1-8B-Instruct
```

## 82: Why does --ipc=host matter in Docker?

vLLM uses shared memory between worker processes. Docker's default shared memory size is small (64 MB), which can make multi-GPU runs crash. `--ipc=host` lets the container use the host's shared memory. On Kubernetes you get the same result with a memory-backed `emptyDir` mounted at `/dev/shm`.

## 83: How do you deploy vLLM on Kubernetes?

Create a Deployment that requests GPUs with `nvidia.com/gpu`, mounts a memory-backed volume at `/dev/shm`, and sets a readiness probe on `/health`. Expose it with a Service. Model weights are large, so use a persistent volume or a cache so pods do not download them on each start.

## 84: Why do vLLM pods take a long time to become ready?

Loading weights from disk or the network, and compiling kernels, can take minutes. The engine may also capture CUDA graphs at startup. Use a readiness probe with a long initial delay or a generous failure threshold, so Kubernetes does not kill the pod during startup.

## 85: How do you request a GPU for a vLLM pod?

Set `resources.limits` with `nvidia.com/gpu` to the number of GPUs. For tensor parallelism, request the same number of GPUs and pass the same count to `--tensor-parallel-size`.

## 86: What metrics should you watch in production?

Watch the request queue length, the number of running and waiting requests, KV cache usage, time to first token, inter-token latency, and tokens per second. Rising queue length with high cache usage usually means you need more GPUs or smaller limits.

## 87: What does the vllm:num_requests_waiting metric tell you?

It counts requests waiting in the queue for a slot. A value that stays above zero means the server is at capacity. Use it to decide when to add replicas or to scale a Kubernetes deployment.

## 88: How do you find the KV cache usage of a running server?

Read the KV cache usage gauge from `/metrics`. A value close to 100 percent means new requests will wait for space, and preemption may start. Pair it with the waiting-requests metric to see whether memory is the bottleneck.

## 89: What is request preemption in vLLM?

When the KV cache is full, the scheduler can pause a running request, free its blocks, and redo its prefill later. This is preemption. Frequent preemption lowers throughput, so you may need more memory or fewer concurrent requests.

## 90: How do you benchmark a vLLM server?

Use the benchmark scripts in the vLLM repository, or a load tool such as `vllm bench serve`. Set the request rate, input length and output length to match real traffic, then compare TTFT, inter-token latency and throughput. Run each test long enough to reach steady state.

## 91: Why do benchmark results vary between runs?

Results depend on the request mix, the prompt length, the output length, warm-up, and whether the prefix cache is already full. GPU clocks and other processes on the machine also affect timing. Use a fixed dataset and repeat each test.

## 92: What is CUDA graph capture and why does vLLM use it?

CUDA graphs record a sequence of GPU kernel launches once and replay them later. This removes launch overhead for decode steps, which run many small kernels. vLLM captures graphs at startup for common batch sizes.

## 93: What does --enforce-eager do?

It turns off CUDA graph capture and runs the model in eager mode. Startup is faster and debugging is easier, but decode is usually slower. Use it when you hit a graph capture bug or when you need quick restarts for development.

## 94: What does --cpu-offload-gb do?

It moves part of the model weights to CPU memory, so a model that does not fit on the GPU can still run. Every step then moves data over PCIe, which is much slower. Use it only when you have no other option.

## 95: What does --swap-space control?

It sets the CPU memory, in GB, used to hold KV cache blocks that are swapped out during preemption. Swapping keeps the work instead of recomputing it, but moving data costs time. The flag is not needed on every setup.

## 96: What is the difference between a sampling parameter and a server flag?

A sampling parameter, such as `temperature`, is set per request in the API body or in `SamplingParams`. A server flag, such as `--max-model-len`, is set once when the server starts and applies to all requests. Changing a server flag means restarting the server.

## 97: How do you pass extra options that the OpenAI client does not know about?

Use the `extra_body` option in the client call. The server reads those fields, which lets you set vLLM-only features such as `top_k` or `min_tokens`.

```javascript
const response = await client.chat.completions.create({
  model: "llama",
  messages: [{ role: "user", content: "Name a color." }],
  extra_body: { top_k: 40 },
});
```

## 98: How do you handle the HTTP 429 or 503 errors from a busy server?

Retry with exponential backoff and a small random delay. The OpenAI client retries some errors by default, and you can set `maxRetries` in its constructor. Better still, add a queue or a gateway that limits concurrent requests per user.

## 99: What is the difference between vllm serve and the Python API for a team?

`vllm serve` runs one shared server that many services call over HTTP, so you pay the model load cost once. The Python `LLM` class loads the model inside your own process, which suits batch jobs and research. Most teams use the server for apps and the Python class for offline work.

## 100: What is the typical flow when you move a model from a laptop to a production GPU server?

Test the model locally with a small size and short contexts. On the GPU server, pin the vLLM version, pick the quantization and parallel size, set memory and batch limits, and run a load test. Then deploy in a container with health checks and metrics, behind a gateway that handles auth and limits.

# Advanced Questions (101-150)

## 101: How does the PagedAttention kernel read a sequence's cache?

Each sequence has a block table that maps its logical token positions to physical block numbers. The attention kernel walks that table, loads the key and value blocks it needs, and computes attention over them. Because the table is an indirection, blocks can sit anywhere in GPU memory.

## 102: Why does block size matter in vLLM?

A larger block size means fewer blocks to track and better kernel efficiency, but more waste at the end of each sequence. A smaller block size wastes less memory but adds bookkeeping. Block size also decides how well prefix caching can share prefixes, because only full blocks are shared.

## 103: How does vLLM share a KV cache block between two requests?

Each full block is hashed from its tokens and the hash of the block before it. When a new request has the same prefix, its blocks match by hash and point to the same physical blocks. A reference count keeps shared blocks alive until no request uses them.

## 104: How does the V1 scheduler differ from the older V0 design?

V1 separates the scheduler from the workers more cleanly and runs the scheduling loop with less overhead. It treats prefill and decode uniformly, so chunked prefill and prefix caching are part of the normal path. It also overlaps CPU work with GPU work to keep the GPU busy.

## 105: What does it mean that the V1 engine uses an asynchronous loop?

The engine process prepares the next batch on the CPU while the GPU runs the current step. Tokenization, detokenization and API handling run in separate processes from the core engine loop. This hides much of the CPU overhead that limited throughput in older designs.

## 106: How does vLLM decide which requests to admit to a batch?

The scheduler looks at the waiting queue and admits requests in order while there is room under `--max-num-seqs`, `--max-num-batched-tokens` and free KV cache blocks. A request is admitted only if all its blocks for the prompt fit. Running requests are kept first, so decoding is not starved.

## 107: What is the difference between recomputation and swapping when you preempt?

Recomputation frees the blocks and runs the prefill again later, which costs GPU compute. Swapping copies the blocks to CPU memory and back, which costs PCIe bandwidth. The choice depends on the model size, prompt length and the speed of the link.

## 108: How does tensor parallel attention split the work?

Attention heads are divided among the GPUs, so each GPU computes its own heads with its own slice of the KV cache. The output projection then combines the results with an all-reduce. This is why the number of KV heads limits how far you can scale tensor parallelism for some models.

## 109: Why does the tensor parallel size need to divide the number of KV heads?

Each GPU needs a whole number of KV heads. If the KV head count is 8, tensor parallel sizes like 1, 2, 4 and 8 work well. Some models with fewer KV heads need the cache replicated across GPUs, which uses more memory.

## 110: What communication does tensor parallelism need each layer?

Each transformer layer needs two all-reduce operations, one after attention and one after the MLP. The bandwidth of the interconnect (NVLink, PCIe or InfiniBand) decides how much this costs. This is why tensor parallel is usually kept inside a single node.

## 111: How does pipeline parallelism affect latency?

Pipeline parallelism splits layers into stages on different GPUs or nodes. A single request still passes through every stage in order, so per-request latency does not drop and can rise. The benefit is that the model fits across more memory, and throughput improves when many requests are in flight.

## 112: How does expert parallelism route tokens to experts?

A gating network picks the top experts for each token. Tokens are then sent to the GPUs that hold those experts with an all-to-all exchange, processed there, and sent back. Load imbalance is a real problem, because popular experts get more tokens than others.

## 113: What is the difference between data parallel and tensor parallel for MoE models?

Data parallel copies the whole model and spreads requests. Expert parallel shards the experts. For MoE, vLLM can combine attention data parallelism with expert parallelism, so attention is not duplicated across all GPUs. The right layout depends on the model's expert count and the interconnect.

## 114: How do you size GPU memory for a deployment?

Start with the weight size: parameters times bytes per parameter, divided across the tensor parallel GPUs. Add activation memory and CUDA graph memory, then give the rest of the GPU budget to the KV cache. Compute the KV cache per token from the layer count, KV heads and head size, then multiply by the number of tokens you need to hold.

## 115: How do you compute the KV cache size per token?

For each token you store a key and a value per layer, per KV head, per head dimension. The formula is 2 times layers times KV heads times head size times bytes per element. Multiply the result by the number of concurrent tokens to get the cache size.

```python
def kv_bytes_per_token(layers, kv_heads, head_dim, bytes_per_elem=2):
    # keys and values, so the factor of 2
    return 2 * layers * kv_heads * head_dim * bytes_per_elem

# Example: 32 layers, 8 KV heads, head size 128, 16-bit cache
print(kv_bytes_per_token(32, 8, 128))  # 131072 bytes, about 128 KB per token
```

## 116: How does FP8 quantization work in vLLM?

FP8 stores weights and, optionally, activations and the KV cache as 8-bit floating point numbers with per-tensor or per-channel scales. On supported GPUs the matrix multiplies run in FP8 hardware. vLLM can quantize a 16-bit checkpoint to FP8 on load, which avoids a separate conversion step.

## 117: What is the difference between weight-only and weight-and-activation quantization?

Weight-only methods such as AWQ and GPTQ store weights in 4 or 8 bits and dequantize them in the kernel, so activations stay 16-bit. Weight-and-activation methods, such as FP8 or W8A8, quantize activations too, which lets the GPU use low-precision math. The second kind speeds up compute-bound batches more.

## 118: Why can a quantized model be slower in some cases?

Dequantizing weights costs extra work in the kernel. At very small batch sizes the decode step is memory bound, so 4-bit weights help. At large batch sizes the kernel may become compute bound, and the dequantize work can slow it down. Benchmark your batch sizes before you pick a format.

## 119: How does LoRA batching work across different adapters?

vLLM keeps the base weights in one copy and applies each request's adapter with extra matrix multiplies. Kernels handle a batch that mixes several adapters, so requests for different adapters share the base computation. The adapter weights sit in their own memory pool, and the server swaps them in and out as needed.

## 120: What is the cost of LoRA rank in serving?

A larger rank means bigger adapter matrices, so more memory per loaded adapter and more compute per token for that adapter. Keeping ranks small (such as 8 or 16) keeps the memory pool small and speeds up batches. Use the smallest rank that gives the quality you need.

## 121: How does speculative decoding verify draft tokens?

The draft method proposes k tokens. The target model runs one forward pass over all k positions and computes its own probabilities. Each draft token is accepted or rejected with a rule that keeps the target model's output distribution, and the first rejected token is replaced with a sample from the target. The output is the same in distribution as normal decoding.

## 122: What is the acceptance rate in speculative decoding and why does it matter?

The acceptance rate is the fraction of draft tokens the target model accepts. It sets the speed-up: a high rate gives several tokens per step, and a low rate adds extra work for little gain. Watch the acceptance metric and tune the number of speculative tokens to match.

## 123: How do you tune the number of speculative tokens?

Start with a small number such as 3 to 5. Measure throughput and latency on your real traffic, then raise or lower it. More tokens help when the acceptance rate is high, and hurt when the batch is large or the guesses are often wrong.

## 124: How does vLLM handle a request that is cancelled by the client?

When the HTTP connection closes, the server aborts the request in the engine. The sequence's blocks are freed, so the cache space goes back to other requests. Clients should still set timeouts, because aborted work is only freed when the server notices the disconnect.

## 125: What are the security risks of serving a model with trust_remote_code?

`--trust-remote-code` lets the model repository run arbitrary Python code from its config or modeling files. Only enable it for repositories you have reviewed, and pin a specific revision. Otherwise a compromised model repo can run code on your server.

## 126: How do you run vLLM behind a load balancer across several replicas?

Run each replica as its own server with the same model and flags, and put a load balancer in front. Route requests by least outstanding work or by queue length, not round robin, because requests vary a lot in length. Health checks on `/health` remove unhealthy replicas.

## 127: Why is round robin a poor load balancing choice for LLMs?

Requests differ widely in prompt and output length, so one replica can get several long jobs while others sit idle. Round robin ignores this. Least-connections or queue-aware routing gives better tail latency.

## 128: How do you keep prefix cache hits high across replicas?

Route requests with the same prefix (for example, the same system prompt or the same user) to the same replica. This is called prefix-aware or sticky routing. Without it, each replica builds its own cache and the hit rate drops as you add replicas.

## 129: How do you roll out a new model version without downtime?

Start new replicas with the new version, wait for their readiness probes, shift traffic gradually, and then drain and stop the old replicas. Keep the old version around until the new one passes your quality and latency checks. Use a rolling update with `maxUnavailable` set to 0 if you have spare GPUs.

## 130: How do you handle a request that needs more memory than the cache has?

The server rejects it when it cannot fit even on an empty cache, and it queues it when the cache is only temporarily full. Set `--max-model-len` so the largest allowed request fits in the cache. Your gateway should also cap `max_tokens`.

## 131: What is the impact of the --max-num-batched-tokens setting on chunked prefill?

Chunked prefill uses this value as the chunk budget. A small budget spreads a long prompt across many steps and keeps decode latency steady for others. A large budget finishes prefill faster but makes each step slower for running requests.

## 132: What is a GPU graph memory pool and why does it matter for capacity?

Captured CUDA graphs keep their own memory allocations, which reduces what is left for the KV cache. The more batch sizes you capture, the more memory this takes. Startup logs show how much memory went to graphs, and you can reduce it with fewer captured sizes or with `--enforce-eager` when latency is not the main concern.

## 133: How do you tune vLLM for a model with a very long context?

Set `--max-model-len` to what you need, enable chunked prefill, and use a KV cache dtype such as FP8 to save memory. Consider a smaller number of concurrent sequences, because each long request uses many blocks. Check the attention backend the version supports for long sequences.

## 134: What is attention backend selection in vLLM?

vLLM picks an attention kernel based on the GPU, the data types, the model's attention type and the block size. Options include FlashAttention-style kernels and other backends. You can override the choice with an environment variable such as `VLLM_ATTENTION_BACKEND`, but check the docs for the names your version supports.

## 135: How do you profile a slow vLLM deployment?

Start with the metrics: check queue time, TTFT and inter-token latency separately. If queue time is high, the server is at capacity. If TTFT is high with a short queue, look at prefill cost and prompt lengths. For kernel-level issues, use the PyTorch profiler or Nsight Systems on a short benchmark run.

## 136: Why might GPU utilization look low even when the server is busy?

Decode steps with small batches are memory bound, so the compute units wait on memory. CPU work for scheduling and detokenization can also leave the GPU idle. Larger batches, CUDA graphs and async scheduling help, and `nvidia-smi` utilization alone is not a good signal.

## 137: How does vLLM handle multimodal inputs?

Multimodal models take images or audio along with text. vLLM runs the vision or audio encoder, turns its output into embeddings, and merges them into the token sequence. Image inputs count toward the context length, so high-resolution images can use a lot of the cache.

## 138: How does vLLM support the OpenAI tool and structured output features in one request?

vLLM checks the request and applies the chat template with the tool definitions. For structured output it limits sampling with a grammar. When both are set, the grammar must allow the model's tool call format, or the request can fail. Test the combination for your model before you rely on it.

## 139: How do you make a multi-tenant vLLM server fair between users?

The engine itself does first-come scheduling, so one heavy user can fill the queue. Enforce per-user rate limits and token budgets at the gateway. You can also use separate replicas or LoRA adapters per tenant when isolation matters.

## 140: How do you update the vLLM version safely?

Read the release notes for changed defaults, removed flags and changed API fields. Pin the version in your image and requirements file, run the same load test and quality evals on the new version, and then roll it out gradually. Keep the old image so you can roll back fast.

## 141: Why should you pin the vLLM version and CUDA stack together?

vLLM ships compiled kernels built against specific PyTorch and CUDA versions. A mismatch can fail at import time or, worse, run slowly. Pin the image or the wheel set as one unit, and rebuild it when the driver changes.

## 142: How do you test structured output or tool calling in CI?

Run the server with the same model and flags as production, then send a fixed set of prompts and check that the output parses and matches the schema. Count tool calls and check that the arguments are valid. Failing tests should block deploys, because a bad parser flag can break tool use without an error.

## 143: What is the difference between greedy decoding and beam search in vLLM?

Greedy decoding picks the most likely token at each step, which is fast and deterministic. Beam search keeps several candidate sequences and picks the best overall, which costs more compute and memory. Many production APIs skip beam search because sampling with a low temperature usually works well.

## 144: How do you get reproducible outputs from vLLM?

Use temperature 0 (greedy) and a fixed seed in `SamplingParams` or the request. Batch composition can still change floating point results slightly, so outputs may differ across server loads. Treat exact reproducibility as a best effort, not a guarantee.

## 145: Why can the same prompt give slightly different outputs on a busy server?

Batching changes which operations run together, and floating point math is not perfectly associative. Small numeric differences can flip a close token choice. This is normal in LLM serving and matters most for evaluation runs.

## 146: What is disaggregated prefill and why would you use it?

Disaggregated prefill runs prompt processing and token generation on separate GPU pools, and moves the KV cache between them. It stops long prefills from slowing down decode steps. It is useful at large scale, but it adds network and operational complexity, so check the current support in your version first.

## 147: How do you design a vLLM serving platform for many teams and models?

Use a gateway for auth, quotas and routing by model name. Run one or more vLLM deployments per model, each sized by a load test, and autoscale on queue length. Keep model artifacts in a shared store, pin versions in config, and track cost per team with token metrics.

## 148: How would you debug an out-of-memory error at startup?

Read the startup log to see how much memory went to weights, activations and graphs. Lower `--max-model-len`, lower `--gpu-memory-utilization` if other processes share the GPU, or raise tensor parallelism to split the weights. Quantize the model if the weights alone do not fit.

## 149: How would you debug a sudden rise in time to first token?

Check whether the waiting queue grew first. Then look at prompt length changes, prefix cache hit rate (a drop means prompts stopped sharing a prefix), and preemption counts. Often a new client sends much longer prompts or a cache flush happened after a restart.

## 150: How would you decide between vLLM and another serving engine for a new product?

Look at your model size and hardware, your need for OpenAI API compatibility, your throughput and latency targets, and your team's skills. vLLM is strong for high-throughput GPU serving with a rich feature set. For edge or CPU-only deployments, a different engine may fit better. Run a short bake-off on your own traffic before you commit.
