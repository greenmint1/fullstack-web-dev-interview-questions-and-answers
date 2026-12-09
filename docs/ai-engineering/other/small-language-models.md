# Small Language Models (SLMs) Interview Questions and Answers

_Last updated: December 9, 2026_

150 interview questions about small language models, with answers, split into three levels: 50 easy, 50 moderate and 50 advanced.

The questions cover what makes a model "small", the model families you can run today (Phi-4-mini, Gemma 3n, Llama 3.2 1B and 3B, Qwen3 small sizes, SmolLM3 and Ministral 3B), running them with the Ollama JavaScript client, Transformers.js and WebLLM, routing between a small model and a larger one, and fine-tuning small models. Model names and versions change quickly, so check the model card for the exact release you use.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is a small language model (SLM)?](#1-what-is-a-small-language-model-slm)
- [2: How are SLMs different from LLMs?](#2-how-are-slms-different-from-llms)
- [3: What does the parameter count tell you about a model?](#3-what-does-the-parameter-count-tell-you-about-a-model)
- [4: Which model families are commonly used as SLMs?](#4-which-model-families-are-commonly-used-as-slms)
- [5: How much memory do the weights of a model need?](#5-how-much-memory-do-the-weights-of-a-model-need)
- [6: What is quantization, and why do SLMs use it?](#6-what-is-quantization-and-why-do-slms-use-it)
- [7: Why would a team pick an SLM over a hosted frontier model?](#7-why-would-a-team-pick-an-slm-over-a-hosted-frontier-model)
- [8: What kinds of tasks suit an SLM?](#8-what-kinds-of-tasks-suit-an-slm)
- [9: What kinds of tasks do SLMs handle poorly?](#9-what-kinds-of-tasks-do-slms-handle-poorly)
- [10: What is an instruction-tuned model?](#10-what-is-an-instruction-tuned-model)
- [11: What is a chat template?](#11-what-is-a-chat-template)
- [12: What is a context window?](#12-what-is-a-context-window)
- [13: What is a token, and how does it relate to words?](#13-what-is-a-token-and-how-does-it-relate-to-words)
- [14: What does temperature control?](#14-what-does-temperature-control)
- [15: What does the max tokens limit do?](#15-what-does-the-max-tokens-limit-do)
- [16: How do you send a chat request to a local model with the Ollama JavaScript client?](#16-how-do-you-send-a-chat-request-to-a-local-model-with-the-ollama-javascript-client)
- [17: How do you stream a reply from an SLM in Node.js?](#17-how-do-you-stream-a-reply-from-an-slm-in-nodejs)
- [18: What is Ollama?](#18-what-is-ollama)
- [19: What is Transformers.js?](#19-what-is-transformersjs)
- [20: What is WebLLM?](#20-what-is-webllm)
- [21: How do you run a small model in the browser with Transformers.js?](#21-how-do-you-run-a-small-model-in-the-browser-with-transformersjs)
- [22: How do you run a small model in the browser with WebLLM?](#22-how-do-you-run-a-small-model-in-the-browser-with-webllm)
- [23: What is a model card?](#23-what-is-a-model-card)
- [24: What licenses do SLMs usually ship under?](#24-what-licenses-do-slms-usually-ship-under)
- [25: Why should you not trust a single benchmark number?](#25-why-should-you-not-trust-a-single-benchmark-number)
- [26: What is latency, and how do you measure it for a local model?](#26-what-is-latency-and-how-do-you-measure-it-for-a-local-model)
- [27: What is time to first token?](#27-what-is-time-to-first-token)
- [28: What is a KV cache?](#28-what-is-a-kv-cache)
- [29: What is the num_ctx option in Ollama?](#29-what-is-the-num_ctx-option-in-ollama)
- [30: How do you download a model and list installed models with the Ollama JavaScript client?](#30-how-do-you-download-a-model-and-list-installed-models-with-the-ollama-javascript-client)
- [31: How do you get JSON output from an SLM with Ollama?](#31-how-do-you-get-json-output-from-an-slm-with-ollama)
- [32: What does a system prompt do?](#32-what-does-a-system-prompt-do)
- [33: What is few-shot prompting?](#33-what-is-few-shot-prompting)
- [34: What is zero-shot prompting?](#34-what-is-zero-shot-prompting)
- [35: What hardware can run SLMs?](#35-what-hardware-can-run-slms)
- [36: What is a GGUF file?](#36-what-is-a-gguf-file)
- [37: What is ONNX, and why does Transformers.js use it?](#37-what-is-onnx-and-why-does-transformersjs-use-it)
- [38: What does the dtype option do in Transformers.js?](#38-what-does-the-dtype-option-do-in-transformersjs)
- [39: What is reasoning mode in a small model?](#39-what-is-reasoning-mode-in-a-small-model)
- [40: What is the difference between a model file and a runtime?](#40-what-is-the-difference-between-a-model-file-and-a-runtime)
- [41: How do you run a model from the Ollama command line?](#41-how-do-you-run-a-model-from-the-ollama-command-line)
- [42: Why does the knowledge cutoff matter for SLMs?](#42-why-does-the-knowledge-cutoff-matter-for-slms)
- [43: What is hallucination?](#43-what-is-hallucination)
- [44: How do you reduce made-up answers from a small model?](#44-how-do-you-reduce-made-up-answers-from-a-small-model)
- [45: What is a stop sequence?](#45-what-is-a-stop-sequence)
- [46: Why would you pick a 1B model over a 3B model?](#46-why-would-you-pick-a-1b-model-over-a-3b-model)
- [47: Is an embedding model an SLM?](#47-is-an-embedding-model-an-slm)
- [48: What is the difference between a chat model and a completion model?](#48-what-is-the-difference-between-a-chat-model-and-a-completion-model)
- [49: Why run an SLM locally during development?](#49-why-run-an-slm-locally-during-development)
- [50: What should you check before you pick an SLM for a product?](#50-what-should-you-check-before-you-pick-an-slm-for-a-product)

### Moderate Questions (51-100)

- [51: How do you route requests between an SLM and a larger model?](#51-how-do-you-route-requests-between-an-slm-and-a-larger-model)
- [52: How do you decide that an SLM answer is not good enough?](#52-how-do-you-decide-that-an-slm-answer-is-not-good-enough)
- [53: What is a cascade, and what does it cost you?](#53-what-is-a-cascade-and-what-does-it-cost-you)
- [54: How do you measure how well a router works?](#54-how-do-you-measure-how-well-a-router-works)
- [55: How do you call tools with a small model in Ollama?](#55-how-do-you-call-tools-with-a-small-model-in-ollama)
- [56: Why do small models make more tool-call mistakes, and how do you reduce them?](#56-why-do-small-models-make-more-tool-call-mistakes-and-how-do-you-reduce-them)
- [57: How should prompts for an SLM differ from prompts for a large model?](#57-how-should-prompts-for-an-slm-differ-from-prompts-for-a-large-model)
- [58: How do you use an SLM in a retrieval-augmented generation (RAG) pipeline?](#58-how-do-you-use-an-slm-in-a-retrieval-augmented-generation-rag-pipeline)
- [59: How do you pick chunk sizes when the context window is small?](#59-how-do-you-pick-chunk-sizes-when-the-context-window-is-small)
- [60: How do you run Transformers.js in a Web Worker?](#60-how-do-you-run-transformersjs-in-a-web-worker)
- [61: How do you choose between WebGPU and WebAssembly in Transformers.js?](#61-how-do-you-choose-between-webgpu-and-webassembly-in-transformersjs)
- [62: How do you show download progress for a model in the browser?](#62-how-do-you-show-download-progress-for-a-model-in-the-browser)
- [63: How do you handle a model that fails to load?](#63-how-do-you-handle-a-model-that-fails-to-load)
- [64: How does WebLLM keep model weights between visits?](#64-how-does-webllm-keep-model-weights-between-visits)
- [65: How do you keep an Ollama model loaded between requests?](#65-how-do-you-keep-an-ollama-model-loaded-between-requests)
- [66: How do you control how many requests Ollama handles at once?](#66-how-do-you-control-how-many-requests-ollama-handles-at-once)
- [67: How do you summarize a long document with an SLM?](#67-how-do-you-summarize-a-long-document-with-an-slm)
- [68: How do you extract entities reliably from an SLM?](#68-how-do-you-extract-entities-reliably-from-an-slm)
- [69: How do you build a small evaluation harness for an SLM?](#69-how-do-you-build-a-small-evaluation-harness-for-an-slm)
- [70: How do you measure latency for an SLM call in Node.js?](#70-how-do-you-measure-latency-for-an-slm-call-in-nodejs)
- [71: How do you keep an SLM answer in a fixed format?](#71-how-do-you-keep-an-slm-answer-in-a-fixed-format)
- [72: Can an SLM act as a guardrail or content filter?](#72-can-an-slm-act-as-a-guardrail-or-content-filter)
- [73: How do SLMs handle languages other than English?](#73-how-do-slms-handle-languages-other-than-english)
- [74: How do you protect a server from overload when running SLMs?](#74-how-do-you-protect-a-server-from-overload-when-running-slms)
- [75: How do you apply a timeout to an SLM call in Node.js?](#75-how-do-you-apply-a-timeout-to-an-slm-call-in-nodejs)
- [76: When should you fine-tune a small model instead of changing the prompt?](#76-when-should-you-fine-tune-a-small-model-instead-of-changing-the-prompt)
- [77: How does fine-tuning help with retrieval, and when is RAG a better choice?](#77-how-does-fine-tuning-help-with-retrieval-and-when-is-rag-a-better-choice)
- [78: What is LoRA?](#78-what-is-lora)
- [79: What does a fine-tuning dataset look like for a chat model?](#79-what-does-a-fine-tuning-dataset-look-like-for-a-chat-model)
- [80: How do you split data for fine-tuning and evaluation?](#80-how-do-you-split-data-for-fine-tuning-and-evaluation)
- [81: What is catastrophic forgetting, and how does it affect SLMs?](#81-what-is-catastrophic-forgetting-and-how-does-it-affect-slms)
- [82: How do you package a custom model for Ollama?](#82-how-do-you-package-a-custom-model-for-ollama)
- [83: What is knowledge distillation?](#83-what-is-knowledge-distillation)
- [84: How do you pick a quantization level for an SLM?](#84-how-do-you-pick-a-quantization-level-for-an-slm)
- [85: How does the Ollama model tag affect what you get?](#85-how-does-the-ollama-model-tag-affect-what-you-get)
- [86: How do you manage chat history with a small context window?](#86-how-do-you-manage-chat-history-with-a-small-context-window)
- [87: How do you handle a conversation that grows too long for the model?](#87-how-do-you-handle-a-conversation-that-grows-too-long-for-the-model)
- [88: How do you protect an SLM app from prompt injection?](#88-how-do-you-protect-an-slm-app-from-prompt-injection)
- [89: Why do SLMs need stronger output validation than large models?](#89-why-do-slms-need-stronger-output-validation-than-large-models)
- [90: How do you use an SLM for autocomplete in an editor or form?](#90-how-do-you-use-an-slm-for-autocomplete-in-an-editor-or-form)
- [91: How do you run an SLM on a phone?](#91-how-do-you-run-an-slm-on-a-phone)
- [92: How do you run an SLM in a Docker container for a Node.js service?](#92-how-do-you-run-an-slm-in-a-docker-container-for-a-nodejs-service)
- [93: What logging should you keep for an SLM in production?](#93-what-logging-should-you-keep-for-an-slm-in-production)
- [94: How do you roll out a new SLM version safely?](#94-how-do-you-roll-out-a-new-slm-version-safely)
- [95: How do you estimate the cost of running an SLM on your own servers?](#95-how-do-you-estimate-the-cost-of-running-an-slm-on-your-own-servers)
- [96: What is the difference between temperature and top_p?](#96-what-is-the-difference-between-temperature-and-top_p)
- [97: Are results reproducible with temperature set to 0?](#97-are-results-reproducible-with-temperature-set-to-0)
- [98: How do you test an SLM for bias or unsafe output?](#98-how-do-you-test-an-slm-for-bias-or-unsafe-output)
- [99: What is a good first project to learn SLMs?](#99-what-is-a-good-first-project-to-learn-slms)
- [100: What mistakes do teams make most often with SLMs?](#100-what-mistakes-do-teams-make-most-often-with-slms)

### Advanced Questions (101-150)

- [101: How do you estimate the KV cache memory for a model?](#101-how-do-you-estimate-the-kv-cache-memory-for-a-model)
- [102: What is grouped-query attention, and why does it matter for SLMs?](#102-what-is-grouped-query-attention-and-why-does-it-matter-for-slms)
- [103: Why do SMALL models often tie input and output embeddings?](#103-why-do-small-models-often-tie-input-and-output-embeddings)
- [104: How does vocabulary size affect a small model?](#104-how-does-vocabulary-size-affect-a-small-model)
- [105: What is the difference between a dense SLM and a mixture-of-experts model at small sizes?](#105-what-is-the-difference-between-a-dense-slm-and-a-mixture-of-experts-model-at-small-sizes)
- [106: Why would a team train a small model longer than the compute-optimal recipe suggests?](#106-why-would-a-team-train-a-small-model-longer-than-the-compute-optimal-recipe-suggests)
- [107: What does a training data pipeline for an SLM include?](#107-what-does-a-training-data-pipeline-for-an-slm-include)
- [108: What is knowledge distillation with logits, and how does it differ from training on text outputs?](#108-what-is-knowledge-distillation-with-logits-and-how-does-it-differ-from-training-on-text-outputs)
- [109: How do you distill reasoning into a small model?](#109-how-do-you-distill-reasoning-into-a-small-model)
- [110: What is pruning, and how does it apply to SLMs?](#110-what-is-pruning-and-how-does-it-apply-to-slms)
- [111: Why is quantization more damaging for SLMs than for large models?](#111-why-is-quantization-more-damaging-for-slms-than-for-large-models)
- [112: What is calibration in post-training quantization?](#112-what-is-calibration-in-post-training-quantization)
- [113: How does speculative decoding use an SLM?](#113-how-does-speculative-decoding-use-an-slm)
- [114: How do you decide the routing threshold between an SLM and an LLM?](#114-how-do-you-decide-the-routing-threshold-between-an-slm-and-an-llm)
- [115: What is router calibration, and why does it matter?](#115-what-is-router-calibration-and-why-does-it-matter)
- [116: How do you compute the cost of a cascade with escalation?](#116-how-do-you-compute-the-cost-of-a-cascade-with-escalation)
- [117: How do you check an SLM file for tampering or corruption?](#117-how-do-you-check-an-slm-file-for-tampering-or-corruption)
- [118: How do browsers limit SLM memory and what can you do about it?](#118-how-do-browsers-limit-slm-memory-and-what-can-you-do-about-it)
- [119: What causes slow startup for an SLM in the browser?](#119-what-causes-slow-startup-for-an-slm-in-the-browser)
- [120: How do you export an SLM to ONNX for Transformers.js?](#120-how-do-you-export-an-slm-to-onnx-for-transformersjs)
- [121: How do you verify that an exported ONNX model behaves like the original?](#121-how-do-you-verify-that-an-exported-onnx-model-behaves-like-the-original)
- [122: What is data contamination, and how does it affect SLM benchmarks?](#122-what-is-data-contamination-and-how-does-it-affect-slm-benchmarks)
- [123: How do you run a fine-tuning experiment with a clean comparison?](#123-how-do-you-run-a-fine-tuning-experiment-with-a-clean-comparison)
- [124: What does direct preference optimization (DPO) do for an SLM?](#124-what-does-direct-preference-optimization-dpo-do-for-an-slm)
- [125: How do you monitor an SLM in production for drift?](#125-how-do-you-monitor-an-slm-in-production-for-drift)
- [126: How do you handle a model update that changes outputs for users?](#126-how-do-you-handle-a-model-update-that-changes-outputs-for-users)
- [127: What is a prefix cache, and how does it help an SLM app?](#127-what-is-a-prefix-cache-and-how-does-it-help-an-slm-app)
- [128: How do you run an SLM on a server with no GPU?](#128-how-do-you-run-an-slm-on-a-server-with-no-gpu)
- [129: What is the memory bandwidth limit for token generation?](#129-what-is-the-memory-bandwidth-limit-for-token-generation)
- [130: How do you compare two SLMs fairly?](#130-how-do-you-compare-two-slms-fairly)
- [131: How do you measure confidence in an SLM answer?](#131-how-do-you-measure-confidence-in-an-slm-answer)
- [132: What are the security risks of running a model on a user's device?](#132-what-are-the-security-risks-of-running-a-model-on-a-users-device)
- [133: How do you design an SLM feature that works offline?](#133-how-do-you-design-an-slm-feature-that-works-offline)
- [134: How do you pick a context length for an SLM app?](#134-how-do-you-pick-a-context-length-for-an-slm-app)
- [135: What is prefill, and how does it differ from decoding?](#135-what-is-prefill-and-how-does-it-differ-from-decoding)
- [136: How do you deal with tokenizer differences when switching SLM families?](#136-how-do-you-deal-with-tokenizer-differences-when-switching-slm-families)
- [137: How do you reduce the risk of a small model giving unsafe advice in a health or finance product?](#137-how-do-you-reduce-the-risk-of-a-small-model-giving-unsafe-advice-in-a-health-or-finance-product)
- [138: What is a model registry, and why would an SLM team need one?](#138-what-is-a-model-registry-and-why-would-an-slm-team-need-one)
- [139: How do you test a Modelfile or model configuration change?](#139-how-do-you-test-a-modelfile-or-model-configuration-change)
- [140: How would you design a routing system that uses an SLM, a larger hosted model and a fallback?](#140-how-would-you-design-a-routing-system-that-uses-an-slm-a-larger-hosted-model-and-a-fallback)
- [141: How do you handle an SLM that gives a different answer for the same input on each call?](#141-how-do-you-handle-an-slm-that-gives-a-different-answer-for-the-same-input-on-each-call)
- [142: How do you scale an SLM service to many users?](#142-how-do-you-scale-an-slm-service-to-many-users)
- [143: What is a model server, and when do you need one instead of an in-process runtime?](#143-what-is-a-model-server-and-when-do-you-need-one-instead-of-an-in-process-runtime)
- [144: How do you write a unit test for code that calls an SLM?](#144-how-do-you-write-a-unit-test-for-code-that-calls-an-slm)
- [145: How do you handle partial or truncated output from a small model?](#145-how-do-you-handle-partial-or-truncated-output-from-a-small-model)
- [146: How do you choose between an SLM and rule-based code for a task?](#146-how-do-you-choose-between-an-slm-and-rule-based-code-for-a-task)
- [147: How would you build a privacy-first note summarizer that runs in the browser?](#147-how-would-you-build-a-privacy-first-note-summarizer-that-runs-in-the-browser)
- [148: What trade-offs come with moving an SLM from the server into the browser?](#148-what-trade-offs-come-with-moving-an-slm-from-the-server-into-the-browser)
- [149: How would you explain to a manager when an SLM is the wrong choice?](#149-how-would-you-explain-to-a-manager-when-an-slm-is-the-wrong-choice)
- [150: What is the most important thing to get right when shipping an SLM?](#150-what-is-the-most-important-thing-to-get-right-when-shipping-an-slm)

---

# Easy Questions (1-50)

## 1: What is a small language model (SLM)?

An SLM is a language model with far fewer parameters than the large frontier models. The range is loose, but people usually mean a model from a few hundred million up to about 10 billion parameters. What makes an SLM useful is that it fits on a laptop, a phone or one modest GPU, so it runs faster and costs less to operate.

## 2: How are SLMs different from LLMs?

The main differences are size, cost, speed and where the model runs. LLMs have many more parameters and usually more general knowledge and reasoning depth, but they need data center GPUs or a paid API. SLMs respond faster, cost less per request and can run on the user's device, though they usually do worse on hard, open-ended tasks.

## 3: What does the parameter count tell you about a model?

The parameter count is the number of learned weights in the network. A "3B" model has about three billion of them. It gives a rough idea of memory use and capacity. Two models of the same size can still behave very differently because the training data, architecture and fine-tuning differ.

## 4: Which model families are commonly used as SLMs?

Common choices include Microsoft's Phi-4-mini (3.8B), Google's Gemma 3 and Gemma 3n, Meta's Llama 3.2 in 1B and 3B sizes, Alibaba's Qwen3 in small sizes such as 0.6B, 1.7B and 4B, Hugging Face's SmolLM3 (3B), and Mistral's Ministral 3 in a 3B size. Vendors release new generations often, so check their current lineup before you recommend one.

## 5: How much memory do the weights of a model need?

Multiply the parameter count by the bytes per weight. At 16-bit precision that is 2 bytes per parameter, so a 3B model needs about 6 GB for the weights. At 4-bit quantization it is about half a byte per parameter, so the same model needs roughly 2 GB. The KV cache and runtime overhead add more on top.

## 6: What is quantization, and why do SLMs use it?

Quantization stores weights with fewer bits, such as 8-bit or 4-bit integers, instead of 16-bit floats. The model file gets smaller, loads faster and needs less memory. Quality drops a little. Small models often lose more quality than large ones at the same bit width, so test before you ship.

## 7: Why would a team pick an SLM over a hosted frontier model?

Common reasons are lower cost at high request volume, lower latency, data that must stay on the device or inside the company network, and offline use. An SLM also works well for narrow jobs such as classification, extraction or a fixed set of replies. The trade-off is weaker reasoning and less world knowledge.

## 8: What kinds of tasks suit an SLM?

Narrow, well-defined tasks suit SLMs. Examples are intent classification, entity extraction, short summaries, rewriting text in a set style, autocomplete, and answering questions about a passage you pass in. Open-ended research, multi-step planning and long creative writing usually need a larger model.

## 9: What kinds of tasks do SLMs handle poorly?

SLMs tend to struggle with multi-step math, long chains of reasoning, obscure facts and following many constraints at once. They also lose track of details in very long inputs. Test on your own data before you assume a task works.

## 10: What is an instruction-tuned model?

A base model only predicts the next token, so it continues text instead of answering questions. An instruction-tuned model, often labeled "Instruct", is trained on chat-style examples so it follows requests. Most SLMs you put in an app are the Instruct variant.

## 11: What is a chat template?

A chat template wraps system, user and assistant messages into the exact token sequence the model was trained on. Libraries such as Ollama and Transformers.js apply the template when you pass a messages array. A wrong template is a common reason a small model gives odd answers.

## 12: What is a context window?

The context window is the maximum number of tokens a model can handle in one request, counting the prompt and the reply. Many SLMs offer 4K to 32K tokens. The advertised limit is not always the limit you get in practice, and long inputs make responses slower and use more memory.

## 13: What is a token, and how does it relate to words?

A token is a piece of text that the tokenizer maps to an ID. It can be a whole word, part of a word or a punctuation mark. In English one token is roughly three-quarters of a word on average. Each model has its own tokenizer, so the same text can produce different token counts.

## 14: What does temperature control?

Temperature controls how random the sampling is. A low value such as 0 or 0.2 gives more predictable output, which suits extraction and classification. A higher value gives more varied text. Very low temperatures can make a small model repeat itself, so test the value you pick.

## 15: What does the max tokens limit do?

It caps how many tokens the model may generate in the reply. Use it to control latency and cost, and to stop runaway output. The Ollama client calls this `num_predict` inside the `options` object, and Transformers.js calls it `max_new_tokens`.

## 16: How do you send a chat request to a local model with the Ollama JavaScript client?

Install the `ollama` package, download the model once with `ollama pull`, and call `ollama.chat` with a model name and a messages array. The reply text is in `response.message.content`. By default the client talks to the Ollama server at `http://127.0.0.1:11434`.

```javascript
import ollama from "ollama";

const response = await ollama.chat({
  model: "llama3.2:3b",
  messages: [
    { role: "system", content: "Answer in one short sentence." },
    { role: "user", content: "What is a small language model?" },
  ],
});

console.log(response.message.content);
```

## 17: How do you stream a reply from an SLM in Node.js?

Set `stream: true` and loop over the response with `for await`. Each chunk carries a piece of `message.content`. Streaming shows the first words sooner, which helps even with small models when the reply is long.

```javascript
import ollama from "ollama";

const stream = await ollama.chat({
  model: "llama3.2:3b",
  messages: [
    { role: "user", content: "Give me three tips for writing unit tests." },
  ],
  stream: true,
});

for await (const part of stream) {
  process.stdout.write(part.message.content);
}
```

## 18: What is Ollama?

Ollama is a tool that downloads, stores and serves open-weight models on your own machine through a local HTTP API. It works with quantized model files and gives you a simple `ollama run` command. Apps talk to it over the REST API or with a client library such as the `ollama` npm package.

## 19: What is Transformers.js?

Transformers.js is a JavaScript library from Hugging Face that runs models from the Hub in the browser or in Node.js. It runs ONNX model files and can use WebAssembly on the CPU or WebGPU when the environment supports it. The npm package name is `@huggingface/transformers`.

## 20: What is WebLLM?

WebLLM is a project from the MLC AI team that runs compiled language models inside the browser with WebGPU. It exposes an API shaped like the OpenAI chat completions API. The model weights are downloaded to the browser on first use, so the first load can be large.

## 21: How do you run a small model in the browser with Transformers.js?

Import `pipeline` from `@huggingface/transformers`, choose a text-generation model that has ONNX files, and call the generator with a messages array. The first call downloads and caches the model. The `dtype` option picks the quantization level.

```javascript
import { pipeline } from "@huggingface/transformers";

const generator = await pipeline(
  "text-generation",
  "onnx-community/Qwen3-0.6B-ONNX",
  { dtype: "q4" },
);

const messages = [
  { role: "user", content: "Name three uses for a small model." },
];
const output = await generator(messages, { max_new_tokens: 128 });

console.log(output[0].generated_text.at(-1).content);
```

## 22: How do you run a small model in the browser with WebLLM?

Import `CreateMLCEngine` from `@mlc-ai/web-llm` and pass a model ID from the prebuilt model list. An `initProgressCallback` lets you show the download progress. After that, call `engine.chat.completions.create` with a messages array.

```javascript
import * as webllm from "@mlc-ai/web-llm";

const engine = await webllm.CreateMLCEngine(
  "Llama-3.2-1B-Instruct-q4f16_1-MLC",
  {
    initProgressCallback: (report) => console.log(report.text),
  },
);

const reply = await engine.chat.completions.create({
  messages: [{ role: "user", content: "What is a small language model?" }],
});

console.log(reply.choices[0].message.content);
```

## 23: What is a model card?

A model card is the documentation page that comes with a model on Hugging Face or a vendor site. It lists the architecture, parameter count, a summary of the training data, the license, intended use, known limitations and benchmark results. Read it before you adopt a model, because the license and intended use matter as much as quality.

## 24: What licenses do SLMs usually ship under?

Licenses vary. Phi-4-mini uses the MIT license, and several Qwen and Ministral models use Apache 2.0. Llama and Gemma have their own community or terms-of-use licenses with conditions attached. Check the exact license for each model and version before you ship a product.

## 25: Why should you not trust a single benchmark number?

A benchmark is a fixed test set that scores a model on a task, such as multiple-choice questions or coding problems. Vendors choose benchmarks that favor their models, and some models are trained on data that is close to the test set. Build a small test set from your own inputs and score the model on that.

## 26: What is latency, and how do you measure it for a local model?

Latency is the time from sending a request to getting a reply. For streamed replies, measure the time to first token and the tokens per second separately. Small models usually win on time to first token because each token needs less work.

## 27: What is time to first token?

Time to first token (TTFT) is the delay between sending the prompt and receiving the first generated token. It depends mostly on prompt length and hardware. Users notice TTFT more than total time when the reply streams.

## 28: What is a KV cache?

The KV cache stores the attention keys and values of tokens the model has already processed, so it does not recompute them for every new token. It grows with the context length and uses memory on top of the weights. With a long context, the cache can use more memory than the weights on a small device.

## 29: What is the num_ctx option in Ollama?

`num_ctx` sets the context window size for a request, in tokens. If you leave it at the default, a long prompt can be truncated without an error. Set it inside the `options` object when you call `ollama.chat`, and make it large enough for your prompt and reply.

## 30: How do you download a model and list installed models with the Ollama JavaScript client?

Call `ollama.pull` with the model name. With `stream: true` it reports progress while the download runs. Call `ollama.list()` to see which models are already on the machine.

```javascript
import ollama from "ollama";

const progress = await ollama.pull({ model: "gemma3:4b", stream: true });

for await (const part of progress) {
  if (part.total && part.completed) {
    console.log(
      part.status,
      Math.round((part.completed / part.total) * 100) + "%",
    );
  }
}

const { models } = await ollama.list();
console.log(models.map((m) => m.name));
```

## 31: How do you get JSON output from an SLM with Ollama?

Pass a JSON schema to the `format` option. The runtime constrains the output so it matches the schema, which helps because small models often drift from a requested format. Parse the reply with `JSON.parse`, and still check the fields in your own code.

```javascript
import ollama from "ollama";

const response = await ollama.chat({
  model: "llama3.2:3b",
  messages: [
    {
      role: "user",
      content: 'Extract the sentiment of: "The bread was stale."',
    },
  ],
  format: {
    type: "object",
    properties: {
      sentiment: { type: "string", enum: ["positive", "neutral", "negative"] },
    },
    required: ["sentiment"],
  },
});

const result = JSON.parse(response.message.content);
console.log(result.sentiment);
```

## 32: What does a system prompt do?

The system prompt sets the role, rules and style for the whole conversation. Small models follow short, direct system prompts better than long lists of rules. Put the most important instruction first and keep it concrete.

## 33: What is few-shot prompting?

Few-shot prompting puts a few example inputs and outputs in the prompt before the real input. It often helps a small model match a format or a label set more reliably than a plain instruction does. Keep the examples short so they do not use up the context window.

## 34: What is zero-shot prompting?

Zero-shot prompting asks for the task with an instruction and no examples. It works for common tasks and costs fewer tokens. Small models often need a few-shot example when the output format is unusual.

## 35: What hardware can run SLMs?

A recent laptop with 16 GB of RAM can run 1B to 4B models on the CPU, and Apple silicon or a dedicated GPU speeds them up. Phones with enough memory can run the smallest models through native apps or through WebGPU in the browser. The limits are mostly memory size and memory bandwidth.

## 36: What is a GGUF file?

GGUF is a single-file model format used by llama.cpp and the tools built on it. It stores the weights, tokenizer data and metadata together, and it supports many quantization levels. Many SLMs on Hugging Face are published as GGUF files.

## 37: What is ONNX, and why does Transformers.js use it?

ONNX (Open Neural Network Exchange) is an open format for model graphs. ONNX Runtime can run those graphs on the CPU, in WebAssembly and on WebGPU. Transformers.js loads ONNX builds of models, so pick a model repo that ships ONNX files.

## 38: What does the dtype option do in Transformers.js?

The `dtype` option sets the precision of the weights when the model loads, for example `fp32`, `fp16` or `q4`. Smaller dtypes download faster and use less memory, but they can lower quality. Check which dtypes the model repo provides.

## 39: What is reasoning mode in a small model?

Some SLMs, such as SmolLM3 and Qwen3, can write a longer chain of reasoning before the final answer, and some let you turn that mode on or off. Reasoning helps with math and logic, but it produces many more output tokens and takes more time. Turn it off for simple extraction or casual chat.

## 40: What is the difference between a model file and a runtime?

The model file holds the weights and config. The runtime is the software that loads those weights and does the math, such as Ollama, llama.cpp, ONNX Runtime or the WebLLM engine. You can only move a model between runtimes when the file format is one that both support.

## 41: How do you run a model from the Ollama command line?

Run `ollama run <model>` to open an interactive chat, or `ollama pull <model>` to download the model first. The tag after the colon picks the size and variant, such as `llama3.2:1b`. The command line is a quick way to try a model before you write code.

## 42: Why does the knowledge cutoff matter for SLMs?

The knowledge cutoff is the date after which the training data has no information. Small models store less general knowledge than large ones, so they are weaker at factual questions. Pair them with retrieval, or send those questions to a larger model, when answers must be current.

## 43: What is hallucination?

Hallucination means the model states something false with confidence, such as a made-up function name or a fake citation. Small models hallucinate more often on facts they never learned. Ask the model to answer from the text you provide, and allow it to say that the answer is missing.

## 44: How do you reduce made-up answers from a small model?

Put the source text in the prompt and tell the model to answer only from that text. Allow an explicit "not found" reply. Lower the temperature, keep the question narrow and, where possible, ask the model to quote the sentence it used. Then check the quote in your code.

## 45: What is a stop sequence?

A stop sequence is a string that ends generation when the model produces it. Use it to stop the model from writing the next user turn or running past the end of a JSON block. In the Ollama client, the option is called `stop` inside `options`.

## 46: Why would you pick a 1B model over a 3B model?

The 1B model loads faster, uses less memory and responds sooner, which matters on phones and in the browser. The 3B model usually gives better answers. Pick the smallest size that passes your own test set.

## 47: Is an embedding model an SLM?

An embedding model turns text into a vector for search, clustering or classification. Small embedding models, such as all-MiniLM-L6-v2, are fast and cheap. They are not chat models, so they cannot generate an answer on their own.

## 48: What is the difference between a chat model and a completion model?

A chat model takes a list of role-tagged messages and is tuned to reply turn by turn. A completion model takes a plain prompt and continues the text. Most app work uses the chat interface, while the completion style suits tasks like filling in a template.

## 49: Why run an SLM locally during development?

A local model has no API bill, no rate limits and no network delay, so you can test prompts against hundreds of examples quickly. Keep the prompt in one shared module so the same code works with a hosted model later. Only the client setup needs to change.

## 50: What should you check before you pick an SLM for a product?

List the task and the typical input length. Measure quality on 50 to 100 real examples, check the license, and measure latency and memory on the device you target. Confirm that the output format holds up under test. Then compare against one larger model to see the gap, and repeat the check when new versions ship.

# Moderate Questions (51-100)

## 51: How do you route requests between an SLM and a larger model?

Ask the SLM to classify each request first, using a short prompt and a fixed label set. Simple requests stay on the small model, and anything marked complex goes to the larger model. The classifier call is cheap, so the saving on the easy majority of traffic usually pays for it.

```javascript
import ollama from "ollama";

const SMALL_MODEL = "llama3.2:3b";

export async function pickRoute(userText) {
  const response = await ollama.chat({
    model: SMALL_MODEL,
    messages: [
      {
        role: "system",
        content:
          'Label the user request as "simple" or "complex". Simple means one fact, one rewrite or one short extraction.',
      },
      { role: "user", content: userText },
    ],
    format: {
      type: "object",
      properties: { label: { type: "string", enum: ["simple", "complex"] } },
      required: ["label"],
    },
    options: { temperature: 0 },
  });

  const { label } = JSON.parse(response.message.content);
  return label === "simple" ? "small" : "large";
}
```

## 52: How do you decide that an SLM answer is not good enough?

Use checks that do not need a model when you can. Validate the output format against a schema, check that required fields exist, and check that quoted text really appears in the source. For free-form answers, a second check with a rubric or a labeled example set can catch the rest.

## 53: What is a cascade, and what does it cost you?

A cascade tries the small model first and escalates to a larger model only when a check fails. Traffic that passes stays cheap and fast. The cost is latency on the escalated requests, because you pay for the small attempt and then the large call. Measure the escalation rate before you count the savings.

## 54: How do you measure how well a router works?

Label a set of real requests with the correct route, then compare the router output with those labels. A confusion matrix shows the two kinds of error separately. Sending a hard request to the small model is usually worse than sending an easy one to the large model, so weigh the errors by their cost.

## 55: How do you call tools with a small model in Ollama?

Pass a `tools` array with a JSON schema for each function. When the model wants to use a tool, the reply contains `message.tool_calls`. Run the function in your code, add the result as a message with the `tool` role, and call `ollama.chat` again to get the final answer.

```javascript
import ollama from "ollama";

const tools = [
  {
    type: "function",
    function: {
      name: "get_order_status",
      description: "Return the status of an order by its ID.",
      parameters: {
        type: "object",
        properties: { orderId: { type: "string" } },
        required: ["orderId"],
      },
    },
  },
];

const messages = [{ role: "user", content: "Where is order 4411?" }];
const first = await ollama.chat({ model: "llama3.2:3b", messages, tools });

for (const call of first.message.tool_calls ?? []) {
  const result = {
    orderId: call.function.arguments.orderId,
    status: "shipped",
  };
  messages.push(first.message);
  messages.push({ role: "tool", content: JSON.stringify(result) });
}

const final = await ollama.chat({ model: "llama3.2:3b", messages, tools });
console.log(final.message.content);
```

## 56: Why do small models make more tool-call mistakes, and how do you reduce them?

Small models are weaker at choosing among many tools and at filling arguments with the right types. Reduce the number of tools offered in each call, keep descriptions short and specific, and pass only the tools the current step needs. Validate the arguments in your code before running anything, and retry once with the error message if they fail.

## 57: How should prompts for an SLM differ from prompts for a large model?

Keep each prompt focused on one task. Use short, direct sentences, mark the input with clear delimiters, and state the output format exactly. Few-shot examples often help more than extra explanation. Long lists of rules tend to be ignored, so move the most important rule to the top.

## 58: How do you use an SLM in a retrieval-augmented generation (RAG) pipeline?

Retrieve the top few passages with an embedding index, then put only those passages in the prompt. Ask the model to answer from the passages and to say when they do not contain the answer. Small models get distracted by long, loosely related context, so a smaller and more precise set of passages usually works better.

## 59: How do you pick chunk sizes when the context window is small?

Budget the window first. Subtract the system prompt, the question and the expected reply length, then divide what remains by the number of passages you want. Chunks of a few hundred tokens with a small overlap are a common starting point, and you should test the retrieval quality on your own documents.

## 60: How do you run Transformers.js in a Web Worker?

Load the model inside a worker so the main thread stays responsive while the model runs. The worker loads the pipeline once and answers messages from the page. The main thread only posts the messages and renders the replies.

```javascript
// worker.js
import { pipeline } from "@huggingface/transformers";

let generator;

self.onmessage = async (event) => {
  if (!generator) {
    generator = await pipeline(
      "text-generation",
      "onnx-community/Qwen3-0.6B-ONNX",
      {
        dtype: "q4",
      },
    );
  }

  const output = await generator(event.data.messages, { max_new_tokens: 128 });
  self.postMessage({ reply: output[0].generated_text.at(-1).content });
};
```

```javascript
// main.js
const worker = new Worker(new URL("./worker.js", import.meta.url), {
  type: "module",
});

worker.onmessage = (event) => console.log(event.data.reply);
worker.postMessage({
  messages: [{ role: "user", content: "Say hello in French." }],
});
```

## 61: How do you choose between WebGPU and WebAssembly in Transformers.js?

Pass `device: 'webgpu'` when the browser supports WebGPU, and fall back to the default CPU path otherwise. WebGPU is usually much faster for larger SLMs, but some devices have driver problems or limited memory. Check `navigator.gpu` before you request it, and handle a failed load by retrying on the CPU.

```javascript
import { pipeline } from "@huggingface/transformers";

const device = "gpu" in navigator ? "webgpu" : "wasm";

const generator = await pipeline(
  "text-generation",
  "onnx-community/Qwen3-0.6B-ONNX",
  {
    device,
    dtype: "q4",
  },
);
```

## 62: How do you show download progress for a model in the browser?

Transformers.js pipelines accept a `progress_callback` option that receives events while files download. Use those events to update a progress bar. The first load is the slow one, and the browser cache makes later loads quick.

```javascript
import { pipeline } from "@huggingface/transformers";

const generator = await pipeline(
  "text-generation",
  "onnx-community/Qwen3-0.6B-ONNX",
  {
    dtype: "q4",
    progress_callback: (info) => {
      if (info.status === "progress") {
        console.log(info.file, Math.round(info.progress) + "%");
      }
    },
  },
);
```

## 63: How do you handle a model that fails to load?

Wrap the load in `try` and `catch`. On failure, show a clear message, log the error with the model name, and fall back to a smaller model or to a hosted API if the product allows it. Do not let the whole page or server fail because one model is missing.

## 64: How does WebLLM keep model weights between visits?

WebLLM stores the downloaded weight files in browser storage, so a later visit can reuse them without a full download. The first visit still downloads everything. Warn users about the size before the download starts, and let them clear the stored model if they run short of disk space.

## 65: How do you keep an Ollama model loaded between requests?

Ollama unloads a model after an idle period. The `keep_alive` option in a request controls how long the model stays in memory. A longer value avoids a slow reload on the next request but holds memory the whole time. Pick a value that matches your traffic pattern.

```javascript
import ollama from "ollama";

await ollama.chat({
  model: "llama3.2:3b",
  messages: [{ role: "user", content: "Warm up." }],
  keep_alive: "10m",
});
```

## 66: How do you control how many requests Ollama handles at once?

Ollama reads environment variables on the server. `OLLAMA_NUM_PARALLEL` sets how many requests a loaded model serves at the same time, and `OLLAMA_MAX_QUEUE` limits how many requests can wait. Higher parallelism uses more memory for the context, so set it based on your hardware and load tests.

## 67: How do you summarize a long document with an SLM?

Split the document into chunks that fit the context window, summarize each chunk, and then summarize the combined summaries. This map-reduce pattern works with small context windows. Keep the chunk summaries short and list the key facts so the final pass has less to lose.

## 68: How do you extract entities reliably from an SLM?

Give a fixed JSON schema, a short definition of each field, and one or two examples. Set the temperature to 0 and validate the output after parsing. Deduplicate the entities in code, because small models often repeat the same name with small differences.

## 69: How do you build a small evaluation harness for an SLM?

Store test cases as JSON with an input and an expected answer or a check function. Loop over the cases, call the model, and count how many pass. Keep the harness in your repo so you can rerun it when you change the model, the prompt or the quantization.

```javascript
import ollama from "ollama";
import { readFile } from "node:fs/promises";

const cases = JSON.parse(await readFile("./cases.json", "utf8"));
let passed = 0;

for (const testCase of cases) {
  const response = await ollama.chat({
    model: "llama3.2:3b",
    messages: [{ role: "user", content: testCase.input }],
    options: { temperature: 0 },
  });

  const reply = response.message.content.trim().toLowerCase();
  if (reply.includes(testCase.expected.toLowerCase())) {
    passed += 1;
  }
}

console.log(`${passed} of ${cases.length} cases passed`);
```

## 70: How do you measure latency for an SLM call in Node.js?

Use `performance.now()` from `node:perf_hooks` or the global `performance` object. Time the full call for total latency, and time the first chunk when you stream. Run each measurement several times and look at the median and the 95th percentile, not a single run.

```javascript
import ollama from "ollama";

const start = performance.now();
let firstTokenAt = null;

const stream = await ollama.chat({
  model: "llama3.2:3b",
  messages: [{ role: "user", content: "List two uses of a small model." }],
  stream: true,
});

for await (const part of stream) {
  if (firstTokenAt === null && part.message.content) {
    firstTokenAt = performance.now();
  }
}

console.log("time to first token", Math.round(firstTokenAt - start), "ms");
console.log("total", Math.round(performance.now() - start), "ms");
```

## 71: How do you keep an SLM answer in a fixed format?

State the format in the system prompt, give one example, and use a structured output option when the runtime supports one. Keep the output short, and parse it in code with a fallback. Changing the format in a later prompt update is a common source of breakage, so test the format after every change.

## 72: Can an SLM act as a guardrail or content filter?

Yes, a small classifier can screen input or output before the main model sees it. It is fast and runs on your own servers, so it suits high traffic. It will miss some cases and can flag harmless text, so combine it with rules and log the decisions for review.

## 73: How do SLMs handle languages other than English?

Many SLMs are strong in English and weaker in other languages, and the gap is often bigger for smaller sizes. Tokenizers also split non-English text into more tokens, which uses more of the context window. Test each language you support on your own examples before you launch.

## 74: How do you protect a server from overload when running SLMs?

Put a queue in front of the model, set a concurrency limit, and reject or delay requests when the queue is full. Set a timeout for each request so a slow call does not hold a slot forever. Log queue length and latency so you can see when to add capacity.

## 75: How do you apply a timeout to an SLM call in Node.js?

Race the model call against a timer with `Promise.race`. When the timer wins, return a fallback answer or an error. The model request may keep running in the background, so check whether your client supports cancelling it when a timeout hits.

```javascript
import ollama from "ollama";

function withTimeout(promise, ms) {
  let timer;
  const timeout = new Promise((_, reject) => {
    timer = setTimeout(() => reject(new Error("Model timed out")), ms);
  });
  return Promise.race([promise, timeout]).finally(() => clearTimeout(timer));
}

const response = await withTimeout(
  ollama.chat({
    model: "llama3.2:3b",
    messages: [{ role: "user", content: "Say hi." }],
  }),
  10000,
);

console.log(response.message.content);
```

## 76: When should you fine-tune a small model instead of changing the prompt?

Change the prompt first, because it is free and fast to test. Fine-tune when the model keeps missing a behavior that prompts and examples cannot fix, such as a strict house style, a fixed label set with many classes, or a narrow domain vocabulary. Fine-tuning also helps when you want a short prompt, since the behavior moves into the weights.

## 77: How does fine-tuning help with retrieval, and when is RAG a better choice?

Fine-tuning teaches style, format and task behavior, but it does not give the model reliable access to facts that change. Use RAG when answers depend on documents that change, need citations, or must be updated without retraining. Many teams combine both, with fine-tuning for the format and RAG for the facts.

## 78: What is LoRA?

LoRA (low-rank adaptation) trains small adapter matrices added to the frozen base weights, instead of updating all the weights. It needs far less memory and produces a small adapter file that you load on top of the base model. QLoRA does the same on a quantized base model, which lets you fine-tune an SLM on a single consumer GPU.

## 79: What does a fine-tuning dataset look like for a chat model?

Most chat fine-tuning uses JSON Lines, where each line holds one example with a messages array. The examples should match what the model sees in production, including the system prompt. Quality matters more than size, and a few hundred clean examples can change behavior on a narrow task.

```javascript
import { writeFile } from "node:fs/promises";

const examples = [
  {
    messages: [
      {
        role: "system",
        content: "Reply with a category: billing, shipping or other.",
      },
      { role: "user", content: "I was charged twice this month." },
      { role: "assistant", content: "billing" },
    ],
  },
  {
    messages: [
      {
        role: "system",
        content: "Reply with a category: billing, shipping or other.",
      },
      { role: "user", content: "My parcel is stuck in customs." },
      { role: "assistant", content: "shipping" },
    ],
  },
];

const lines = examples.map((example) => JSON.stringify(example)).join("\n");
await writeFile("./train.jsonl", lines + "\n", "utf8");
```

## 80: How do you split data for fine-tuning and evaluation?

Keep a validation set and a test set that the training run never sees. Split by source or by user when examples come from the same conversation, otherwise near-copies leak into both sides and the scores look better than they are. Hold the test set back until the final comparison.

## 81: What is catastrophic forgetting, and how does it affect SLMs?

Catastrophic forgetting happens when fine-tuning on a narrow task makes the model worse at things it did before. Small models have less spare capacity, so they forget more. Mix in some general examples, use a small learning rate, train for fewer steps, and compare against the base model on a general test set.

## 82: How do you package a custom model for Ollama?

Write a Modelfile that names the base model with `FROM`, sets defaults with `PARAMETER`, and holds the system prompt in `SYSTEM`. If you trained a LoRA adapter, point `ADAPTER` at it. Run `ollama create` to build the model, then call it by name from your code like any other model.

```
FROM llama3.2:3b
PARAMETER temperature 0.2
SYSTEM """You are a support assistant for a shipping company. Answer in two sentences."""
```

```bash
ollama create support-bot -f ./Modelfile
```

```javascript
import ollama from "ollama";

const response = await ollama.chat({
  model: "support-bot",
  messages: [{ role: "user", content: "Where is my parcel?" }],
});

console.log(response.message.content);
```

## 83: What is knowledge distillation?

Distillation trains a small student model to copy the outputs of a larger teacher model. The student learns from the teacher's answers, and sometimes from its probability distributions. It is one of the main ways to get a good SLM for a narrow task. The sibling topic on distillation covers the method in more depth.

## 84: How do you pick a quantization level for an SLM?

Start with a common 4-bit or 5-bit format, such as the Q4_K_M or Q5_K_M variants in GGUF, and compare it with the 8-bit version on your test set. Pick the smallest level that keeps your metrics within an agreed margin. Re-test after each model update, because small models can change more under quantization.

## 85: How does the Ollama model tag affect what you get?

A tag such as `llama3.2:1b` or `qwen3:4b` selects a size, and sometimes a quantization level and variant. Two tags with the same name can point to different builds over time, so pin the full tag in production. Record the digest when you can, so you know which weights ran.

## 86: How do you manage chat history with a small context window?

Keep the system prompt, the latest user turn and the most recent few exchanges. When the history grows, drop the oldest turns or replace them with a short summary generated by the same model. Count tokens before the call, so you do not hit the limit mid-request.

## 87: How do you handle a conversation that grows too long for the model?

Trim, summarize or move facts into a separate memory store that you query each turn. Store user facts such as name and preferences as structured data, and insert only the relevant ones into the prompt. A sliding window alone loses early facts, so pair it with a summary.

## 88: How do you protect an SLM app from prompt injection?

Treat all user text and retrieved text as data, not instructions. Keep the system prompt separate, mark the input clearly, and never let the model call a sensitive tool based only on its own output. Small models resist injection less well than large ones, so the checks belong in code, not in the prompt.

## 89: Why do SLMs need stronger output validation than large models?

Small models break formats more often and can follow the wrong instruction when the input contains text that looks like one. Validate the output with a schema, length limits and allowed values before you use it. Reject and retry or escalate when the check fails.

## 90: How do you use an SLM for autocomplete in an editor or form?

Keep the prompt short, use only the text near the cursor, and set a small `num_predict` so replies finish quickly. Stream the tokens and cancel the request when the user types again. The latency budget is strict, so measure time to first token on the target machine.

## 91: How do you run an SLM on a phone?

Use a runtime built for mobile, such as a native app with a bundled model or a WebGPU build in the browser, and pick a small quantized model. Watch memory, battery use and heat, since sustained inference throttles many phones. Give the user a way to turn the feature off, and fall back to a hosted model when the device is too weak.

## 92: How do you run an SLM in a Docker container for a Node.js service?

Run the official Ollama image as its own service, mount a volume so model files survive restarts, and point your Node.js app at it with the `OLLAMA_HOST` setting or the client's `host` option. Pull the model during the image or deploy step, so the first request does not download it.

## 93: What logging should you keep for an SLM in production?

Log the model name and version, prompt template version, input length, output length, latency, the validation result and whether the request escalated. Store user text according to your privacy policy, and redact personal data before it reaches logs. These fields let you tell a model problem from a data problem.

## 94: How do you roll out a new SLM version safely?

Run it side by side with the current model on a small share of traffic, compare the metrics you care about, and expand the rollout if they hold. Keep the old version ready so you can switch back quickly. Do not change the model and the prompt in the same release, or you cannot tell which change caused a regression.

## 95: How do you estimate the cost of running an SLM on your own servers?

Measure the throughput in tokens per second on the target hardware, then divide the hourly server cost by the tokens it can produce at your expected load. Add a margin for idle time and peak traffic. Compare that per-token number with the price of a hosted API for the same task.

## 96: What is the difference between temperature and top_p?

Temperature scales the randomness of the whole distribution, while top_p keeps only the smallest set of tokens whose probabilities add up to the chosen value. Both control variety. Most teams change one at a time, and they keep temperature low for extraction tasks.

## 97: Are results reproducible with temperature set to 0?

Not always. Floating-point differences, batching and different hardware can change the output, even with a fixed seed. Use a seed when the runtime supports one for testing, and build your checks to accept small wording differences where the meaning is the same.

## 98: How do you test an SLM for bias or unsafe output?

Build a set of test prompts that cover the groups and topics your product touches, and check the replies against a rubric. Include adversarial prompts and check the refusals too. Repeat the test after every fine-tune, because training changes behavior in ways you did not plan.

## 99: What is a good first project to learn SLMs?

Build a small tool that classifies or extracts fields from text you care about, such as support tickets or receipts. Run it with Ollama in Node.js, add a schema check, write 50 test cases, and measure latency. The project covers prompts, validation and evaluation, which are the core skills.

## 100: What mistakes do teams make most often with SLMs?

Common mistakes are choosing a model by its benchmark score alone, skipping an eval set, leaving the prompt unvalidated, and ignoring latency on the target device. Teams also forget to pin model versions, so a later pull changes behavior without a code change. Fix these early, and the rest of the work gets much easier.

# Advanced Questions (101-150)

## 101: How do you estimate the KV cache memory for a model?

For each token, the cache stores a key and a value vector in every layer for each KV head. The total is 2 times the layers, times the KV heads, times the head dimension, times the context length, times the bytes per element. Grouped-query attention reduces the KV heads, which is why many SLMs fit longer contexts than their size suggests.

```javascript
export function kvCacheBytes({
  layers,
  kvHeads,
  headDim,
  contextLength,
  bytesPerValue = 2,
}) {
  // 2 accounts for keys and values
  return 2 * layers * kvHeads * headDim * contextLength * bytesPerValue;
}

// Example: 28 layers, 8 KV heads, head size 128, 8192 tokens, fp16 cache
const bytes = kvCacheBytes({
  layers: 28,
  kvHeads: 8,
  headDim: 128,
  contextLength: 8192,
});
console.log(Math.round(bytes / 1024 ** 2), "MB");
```

## 102: What is grouped-query attention, and why does it matter for SLMs?

Grouped-query attention lets several query heads share one key and value head. The model keeps most of the quality of full multi-head attention while cutting the KV cache size and the memory bandwidth needed per token. For a small device, that often matters more than a few extra parameters.

## 103: Why do SMALL models often tie input and output embeddings?

Tying the embedding matrix and the output projection saves parameters. In a small model the vocabulary embedding can be a large share of the total, so tying it frees up budget for more layers. The trade-off is that the same matrix must serve both reading and predicting tokens, which can limit capacity.

## 104: How does vocabulary size affect a small model?

A large vocabulary gives shorter token sequences, which helps speed and context use, especially for multilingual text. But the embedding table grows with the vocabulary, and in a 1B model that table can take a large share of the weights. Designers trade these costs against the languages and domains they target.

## 105: What is the difference between a dense SLM and a mixture-of-experts model at small sizes?

A dense model uses all its weights for every token. A mixture-of-experts model stores many experts but routes each token to a few of them, so the active parameters are fewer than the total. MoE gives more capacity per compute, but every expert still has to fit in memory, so the memory footprint can be the real limit on a laptop.

## 106: Why would a team train a small model longer than the compute-optimal recipe suggests?

Compute-optimal scaling tells you the best model for a fixed training budget, but it ignores inference cost. A small model that runs on millions of devices pays its training cost once and then saves on every request. Teams often train SLMs on many more tokens than the optimal ratio for that size, which is sometimes called over-training.

## 107: What does a training data pipeline for an SLM include?

Typical steps are source selection, language filtering, deduplication at document and near-duplicate level, quality scoring, removal of personal and unsafe content, and mixing ratios by domain. Data quality often matters more for small models, because they have less capacity to absorb noise. Keep a held-out set that never overlaps with training sources.

## 108: What is knowledge distillation with logits, and how does it differ from training on text outputs?

Training on text outputs only gives the student the hard label, the single token the teacher picked. Logit distillation matches the teacher's full probability distribution over the vocabulary, which carries more information about close alternatives. It usually improves the student more for the same data, at the cost of storing or streaming teacher logits.

## 109: How do you distill reasoning into a small model?

Generate reasoning traces and final answers from a strong teacher on a task set, filter out wrong or messy traces, and fine-tune the student on the cleaned data. Verify answers automatically where you can, for example with unit tests for code or exact checks for math. Distilled traces can teach format and method, but a small model will not fully match the teacher on hard problems.

## 110: What is pruning, and how does it apply to SLMs?

Pruning removes weights, neurons, heads or whole layers that contribute little. Structured pruning removes whole blocks, which speeds up inference on normal hardware. Unstructured pruning zeroes individual weights, which often needs sparse kernels to help. Pruning a small model usually needs some retraining to recover quality.

## 111: Why is quantization more damaging for SLMs than for large models?

Large models have redundancy, so rounding errors average out across many weights. Small models carry more information per weight, so the same rounding error shows up as a bigger drop in quality. Outlier channels and sensitive layers can dominate the loss, which is why calibration data and mixed-precision choices matter.

## 112: What is calibration in post-training quantization?

Calibration runs a sample of representative inputs through the model to record activation ranges. The quantizer uses those ranges to choose scales that reduce error for typical inputs. Poor calibration data, such as text unlike what users send, can give good benchmark results and bad production results.

## 113: How does speculative decoding use an SLM?

A small draft model proposes several tokens quickly, and the large target model checks them in one forward pass. Accepted tokens are kept, and the first rejected token is replaced by the target's own choice, so the output distribution matches the target. It speeds up generation when the draft agrees often, which depends on the task and the draft's quality.

## 114: How do you decide the routing threshold between an SLM and an LLM?

Score each request with a router, then plot quality and cost against the threshold on a labeled set. Pick the threshold where the quality loss on the routed traffic stays within your target and the cost falls enough to matter. Recalibrate when traffic changes, since a threshold tuned on last month's mix can drift.

```javascript
export function chooseModel(routerScore, threshold = 0.7) {
  // routerScore is the probability the small model is good enough, from a calibrated classifier
  return routerScore >= threshold ? "small" : "large";
}
```

## 115: What is router calibration, and why does it matter?

A calibrated router gives scores that match real error rates. If it says 0.8, roughly 80 percent of those requests should succeed on the small model. Without calibration, the threshold has no clear meaning, and you cannot predict the quality or cost of a new traffic mix. Check it with a reliability plot on held-out data.

## 116: How do you compute the cost of a cascade with escalation?

The expected cost per request is the small model cost plus the escalation rate times the large model cost, plus the cost of any failed validations. Add the extra latency for escalated requests to the budget. A cascade only pays off when the small model handles most of the traffic and the escalation rate stays low.

## 117: How do you check an SLM file for tampering or corruption?

Compare the SHA-256 hash of the downloaded file with the hash published by the model source or your own build step. Node.js can compute it with `node:crypto`. Store the expected hash next to the model version, and refuse to load a file that does not match.

```javascript
import { createHash } from "node:crypto";
import { createReadStream } from "node:fs";

export function sha256File(path) {
  return new Promise((resolve, reject) => {
    const hash = createHash("sha256");
    createReadStream(path)
      .on("data", (chunk) => hash.update(chunk))
      .on("end", () => resolve(hash.digest("hex")))
      .on("error", reject);
  });
}
```

## 118: How do browsers limit SLM memory and what can you do about it?

Browsers cap WebGPU buffer sizes and total GPU memory, and some devices reject a model that looks too large. Large single-buffer allocations can fail even when total memory seems enough. Use smaller quantized weights, load in shards when the library supports it, and handle allocation errors by falling back to a smaller model or the CPU path.

## 119: What causes slow startup for an SLM in the browser?

Startup time comes from downloading weight files, reading them into memory, compiling shaders for WebGPU and warming up the runtime. The first run is the slowest. Cache the files, keep the worker alive between requests, and run one short warm-up call during idle time.

## 120: How do you export an SLM to ONNX for Transformers.js?

Use an export tool such as the Optimum exporter from Hugging Face to convert the model graph, then apply quantization and graph optimizations. Test the exported model against the original on the same prompts, because export bugs can change the output without an error. Publish the files in a repo that the library can load by ID.

## 121: How do you verify that an exported ONNX model behaves like the original?

Run both versions on a fixed set of prompts, compare the logits or the top tokens, and measure the difference against a tolerance you set in advance. Check generated text on real examples too, since small numeric differences can still change the output for long replies. Keep the comparison script in the repo for future exports.

## 122: What is data contamination, and how does it affect SLM benchmarks?

Contamination happens when test questions or answers leak into the training data, so the benchmark score measures memorization. Small models trained on large web crawls can show inflated scores on public tests. Use private test sets, check for overlap with n-gram matching, and rely on your own tasks for decisions.

## 123: How do you run a fine-tuning experiment with a clean comparison?

Fix the base model, the evaluation set, the prompt and the random seed. Change one factor at a time, such as the learning rate or the amount of data, and record the results. Compare against the base model with the same prompt, so you know whether the fine-tune helped at all.

## 124: What does direct preference optimization (DPO) do for an SLM?

DPO trains the model on pairs of preferred and rejected answers, pushing up the probability of the preferred one relative to a frozen reference model. It is simpler than reinforcement learning with a reward model. For SLMs it can improve style and refusals, but it can also make the model overly cautious if the pairs are poor.

## 125: How do you monitor an SLM in production for drift?

Track input length, language mix, topic mix, validation failure rate, escalation rate and user feedback over time. Sample real traffic each week and score it against the rubric. A rising failure rate with no code change usually points to input drift, so check the data before you blame the model.

## 126: How do you handle a model update that changes outputs for users?

Treat a new model version like a schema change. Run the eval set against both versions, look at the diff on failing cases, and check the top regressions by hand. Ship behind a flag, watch the metrics for a few days, and keep the old version available for a quick rollback.

## 127: What is a prefix cache, and how does it help an SLM app?

A prefix cache stores the computed attention state for a shared prompt prefix, such as a long system prompt or a fixed document. Later requests that start with the same prefix skip that work. It cuts time to first token for apps that send the same context often. Keep the shared part at the start of the prompt for it to work.

## 128: How do you run an SLM on a server with no GPU?

Use a quantized GGUF model with a CPU-optimized runtime such as llama.cpp or Ollama, and set the thread count to match the physical cores. Keep the context length modest and batch requests when latency allows. Measure tokens per second under real load, since CPU throughput drops quickly with concurrency.

## 129: What is the memory bandwidth limit for token generation?

Each generated token reads most of the weights from memory, so generation speed is often capped by bandwidth, not by compute. A device with twice the bandwidth can roughly double the tokens per second for the same model. This is why small quantized models run well on machines with fast unified memory.

## 130: How do you compare two SLMs fairly?

Use the same prompt template, the same eval set, the same quantization level and the same decoding settings. Report quality with confidence intervals, not one score, and include latency and memory on the target device. A model that is slightly worse but twice as fast can be the better choice.

## 131: How do you measure confidence in an SLM answer?

Token log probabilities give a rough signal, since low probability on the chosen tokens often means the model is unsure. Ask for a self-rating and check it against labeled data, because self-ratings are often overconfident. Calibrate any threshold on a held-out set before you use it to route or reject answers.

## 132: What are the security risks of running a model on a user's device?

The model file and its prompts can be copied, so do not ship secrets in the prompt or the weights. Users can also tamper with the local code that checks the output. Keep sensitive checks on the server, and treat on-device output as untrusted when it drives an action.

## 133: How do you design an SLM feature that works offline?

Ship the model or let the user download it once, cache the files and store the app state locally. Define a fallback for features that need the network, such as retrieval from a server. Test with the network turned off and with a slow connection, since partial downloads are a common failure.

## 134: How do you pick a context length for an SLM app?

Start from the longest real input you expect, add the system prompt and the reply budget, and round up with a margin. A larger context uses more memory for the KV cache and slows the prefill step, so do not set it higher than you need. Measure memory at the chosen length on the target device.

## 135: What is prefill, and how does it differ from decoding?

Prefill processes all the prompt tokens in one pass, so it is compute-heavy and runs in parallel. Decoding generates one token at a time and reads the weights for each token, so it is limited by memory bandwidth. Long prompts make time to first token slow, and long replies make the decode phase long.

## 136: How do you deal with tokenizer differences when switching SLM families?

Each family has its own tokenizer and chat template, so a prompt tuned for one model can fail on another. Recount tokens with the new tokenizer, recheck the template, and retest the whole eval set. Never copy a cached token count or a stored prompt prefix across model families.

## 137: How do you reduce the risk of a small model giving unsafe advice in a health or finance product?

Limit the model to narrow tasks such as summarizing a fixed document, add a rule-based check for risky phrases, and escalate sensitive cases to a human or a larger reviewed system. Add clear disclaimers in the product, log the outputs for audit, and get domain experts to review the eval set.

## 138: What is a model registry, and why would an SLM team need one?

A model registry records each model file with its version, hash, base model, training data reference, eval results and approval status. It lets you answer which weights ran for a given request and roll back to a known version. Even a simple JSON file in the repo gives most of the benefit.

## 139: How do you test a Modelfile or model configuration change?

Build the model in a test environment with `ollama create`, run the eval harness against it, and compare the results with the current production model. Keep the Modelfile under version control and review changes like code. A change to the system prompt or a default parameter counts as a model change.

## 140: How would you design a routing system that uses an SLM, a larger hosted model and a fallback?

Put the SLM first as a cheap classifier and fast responder. Route simple requests to it, send complex ones to the hosted model, and use the hosted model or a cached answer as the fallback when the SLM or the network fails. Track the escalation rate, the cost per request and the quality score on each path, and tune the threshold from those numbers.

```javascript
import ollama from "ollama";

export async function answer(userText, callHostedModel) {
  try {
    const route = await classify(userText);
    if (route === "simple") {
      const local = await ollama.chat({
        model: "llama3.2:3b",
        messages: [{ role: "user", content: userText }],
      });
      return { source: "small", text: local.message.content };
    }
  } catch (error) {
    console.warn("Small model failed, using hosted model", error.message);
  }

  const hosted = await callHostedModel(userText);
  return { source: "large", text: hosted };
}

async function classify(userText) {
  const response = await ollama.chat({
    model: "llama3.2:3b",
    messages: [
      { role: "system", content: "Reply with one word: simple or complex." },
      { role: "user", content: userText },
    ],
    options: { temperature: 0, num_predict: 3 },
  });
  return response.message.content.trim().toLowerCase().startsWith("simple")
    ? "simple"
    : "complex";
}
```

## 141: How do you handle an SLM that gives a different answer for the same input on each call?

Set the temperature to 0 for tasks that need one answer, and use a fixed seed where the runtime supports it. For creative tasks, accept variation and test the range of outputs instead of one sample. If the variation breaks a downstream step, validate the output and retry with a stricter prompt.

## 142: How do you scale an SLM service to many users?

Run several model replicas behind a load balancer, keep each replica warm, and set per-replica concurrency limits. Route requests to replicas that already hold the model in memory to avoid reloads. Watch queue time and tail latency, since those rise before the average does.

## 143: What is a model server, and when do you need one instead of an in-process runtime?

A model server runs the model in its own process and exposes an API, such as Ollama or vLLM. You need one when several apps or services share a model, when you need to scale it separately, or when you want to isolate memory and crashes from the web app. An in-process runtime is simpler for a single app or a desktop tool.

## 144: How do you write a unit test for code that calls an SLM?

Put the model call behind a small interface, and stub that interface in tests with fixed replies. Test the parsing, validation and routing logic against those stubs. Keep the real model in a separate eval suite, since model output is not stable enough for exact-match unit tests.

```javascript
import { test } from "node:test";
import assert from "node:assert/strict";
import { parseSentiment } from "./sentiment.js";

test("parses a valid sentiment reply", () => {
  const result = parseSentiment('{"sentiment":"negative"}');
  assert.equal(result, "negative");
});

test("rejects a reply outside the label set", () => {
  assert.throws(() => parseSentiment('{"sentiment":"angry"}'));
});
```

## 145: How do you handle partial or truncated output from a small model?

Check the finish reason or the done flag, and treat a reply that stopped at the token limit as incomplete. Retry with a higher limit or ask for a shorter answer. For JSON, check that the braces balance before parsing, and fail clearly when the output is cut off.

## 146: How do you choose between an SLM and rule-based code for a task?

If the task has a fixed pattern, such as a date format or a known keyword list, plain code is faster, cheaper and easier to test. Use an SLM when the input varies too much for rules, such as free-form customer messages. Many good systems use rules for the easy cases and the model for the rest.

## 147: How would you build a privacy-first note summarizer that runs in the browser?

Load a small instruction model with Transformers.js in a Web Worker, keep the notes in IndexedDB, and never send them to a server. Chunk long notes to fit the context window, summarize each chunk, then combine the results. Show download progress on first use, and let the user delete the cached model.

## 148: What trade-offs come with moving an SLM from the server into the browser?

The browser path removes server cost and keeps data on the device, but the first download can be large and some devices are too weak or lack WebGPU. Model updates reach users on their own schedule, and you cannot easily see what runs on each device. Plan a server fallback and collect anonymous quality signals with consent.

## 149: How would you explain to a manager when an SLM is the wrong choice?

When the task needs broad world knowledge, long multi-step reasoning, or very high accuracy on open-ended questions, an SLM will cost you quality, and the saving will not justify it. Show the eval numbers on your own data, the failure cases and the cost of errors. Offer a route that uses the SLM where it works and a larger model where it does not.

## 150: What is the most important thing to get right when shipping an SLM?

Measure on your own data before you commit. Pick the smallest model that passes your eval set on the target device, validate every output in code, pin the version, and monitor the live traffic. Most SLM failures come from skipping one of these steps, not from the model itself.
