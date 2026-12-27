# Ollama Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers: 50 easy, 50 moderate and 50 advanced. The answers target the Ollama server 0.40 release line (the newest I could confirm in late 2026) and the current README of the `ollama` npm package. Where a feature depends on a specific version or setting, the answer says so.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Ollama?](#1-what-is-ollama)
- [2: How do you install Ollama and check that it works?](#2-how-do-you-install-ollama-and-check-that-it-works)
- [3: How do you run a model with the Ollama CLI?](#3-how-do-you-run-a-model-with-the-ollama-cli)
- [4: What is the difference between ollama pull and ollama run?](#4-what-is-the-difference-between-ollama-pull-and-ollama-run)
- [5: How do you list the models stored on your machine?](#5-how-do-you-list-the-models-stored-on-your-machine)
- [6: How do you remove a model from disk?](#6-how-do-you-remove-a-model-from-disk)
- [7: What port does the Ollama server listen on, and how do you change it?](#7-what-port-does-the-ollama-server-listen-on-and-how-do-you-change-it)
- [8: What does ollama serve do?](#8-what-does-ollama-serve-do)
- [9: What does ollama ps show?](#9-what-does-ollama-ps-show)
- [10: What is a Modelfile?](#10-what-is-a-modelfile)
- [11: What does the FROM instruction do in a Modelfile?](#11-what-does-the-from-instruction-do-in-a-modelfile)
- [12: How do you call the REST API to generate a reply with curl?](#12-how-do-you-call-the-rest-api-to-generate-a-reply-with-curl)
- [13: How do you call the chat endpoint with curl?](#13-how-do-you-call-the-chat-endpoint-with-curl)
- [14: What is streaming in Ollama, and what is the default?](#14-what-is-streaming-in-ollama-and-what-is-the-default)
- [15: How do you turn off streaming with the REST API?](#15-how-do-you-turn-off-streaming-with-the-rest-api)
- [16: How do you call Ollama from Node.js using the ollama package?](#16-how-do-you-call-ollama-from-nodejs-using-the-ollama-package)
- [17: How do you stream a chat response in the ollama npm package?](#17-how-do-you-stream-a-chat-response-in-the-ollama-npm-package)
- [18: What is a GGUF file?](#18-what-is-a-gguf-file)
- [19: What does quantization mean in model tags such as Q4_K_M?](#19-what-does-quantization-mean-in-model-tags-such-as-q4_k_m)
- [20: What are the message roles in a chat request?](#20-what-are-the-message-roles-in-a-chat-request)
- [21: What does the system message do?](#21-what-does-the-system-message-do)
- [22: How do you set the temperature for a request?](#22-how-do-you-set-the-temperature-for-a-request)
- [23: What is keep_alive?](#23-what-is-keep_alive)
- [24: How do you create embeddings with Ollama?](#24-how-do-you-create-embeddings-with-ollama)
- [25: What is nomic-embed-text used for?](#25-what-is-nomic-embed-text-used-for)
- [26: Which hardware does Ollama use to run models?](#26-which-hardware-does-ollama-use-to-run-models)
- [27: Where does Ollama store models, and how do you change the location?](#27-where-does-ollama-store-models-and-how-do-you-change-the-location)
- [28: Does the REST API keep conversation history for you?](#28-does-the-rest-api-keep-conversation-history-for-you)
- [29: What does the done field mean in a streamed response?](#29-what-does-the-done-field-mean-in-a-streamed-response)
- [30: What does the response field hold in a /api/generate reply?](#30-what-does-the-response-field-hold-in-a-apigenerate-reply)
- [31: How do you name a model with a specific size or tag?](#31-how-do-you-name-a-model-with-a-specific-size-or-tag)
- [32: How do you see the details of a model?](#32-how-do-you-see-the-details-of-a-model)
- [33: How do you copy a model under a new name?](#33-how-do-you-copy-a-model-under-a-new-name)
- [34: How do you unload a model that is running right now?](#34-how-do-you-unload-a-model-that-is-running-right-now)
- [35: What is the default host for the ollama JavaScript client?](#35-what-is-the-default-host-for-the-ollama-javascript-client)
- [36: How do you point the JavaScript client at a different server?](#36-how-do-you-point-the-javascript-client-at-a-different-server)
- [37: What does the format option do?](#37-what-does-the-format-option-do)
- [38: What does the think option do?](#38-what-does-the-think-option-do)
- [39: Can Ollama models take images as input?](#39-can-ollama-models-take-images-as-input)
- [40: How do you send an image to a model from Node.js?](#40-how-do-you-send-an-image-to-a-model-from-nodejs)
- [41: What does OLLAMA_HOST do on the server side?](#41-what-does-ollama_host-do-on-the-server-side)
- [42: Does Ollama need an internet connection to run a model?](#42-does-ollama-need-an-internet-connection-to-run-a-model)
- [43: What is the difference between the generate and chat endpoints?](#43-what-is-the-difference-between-the-generate-and-chat-endpoints)
- [44: How do you limit how many tokens the model writes?](#44-how-do-you-limit-how-many-tokens-the-model-writes)
- [45: How do you add stop sequences?](#45-how-do-you-add-stop-sequences)
- [46: How do you make output repeatable?](#46-how-do-you-make-output-repeatable)
- [47: What do top_p and top_k do?](#47-what-do-top_p-and-top_k-do)
- [48: How do you check which version of Ollama is installed?](#48-how-do-you-check-which-version-of-ollama-is-installed)
- [49: How do you run Ollama in Docker?](#49-how-do-you-run-ollama-in-docker)
- [50: How do you give a Docker container access to an NVIDIA GPU?](#50-how-do-you-give-a-docker-container-access-to-an-nvidia-gpu)

### Moderate Questions (51-100)

- [51: How do you change the context window size?](#51-how-do-you-change-the-context-window-size)
- [52: How do you build a custom model from a Modelfile?](#52-how-do-you-build-a-custom-model-from-a-modelfile)
- [53: Which instructions can a Modelfile contain?](#53-which-instructions-can-a-modelfile-contain)
- [54: How do you put a system prompt into a model?](#54-how-do-you-put-a-system-prompt-into-a-model)
- [55: How do you add example turns to a Modelfile?](#55-how-do-you-add-example-turns-to-a-modelfile)
- [56: How does tool calling work in the Ollama API?](#56-how-does-tool-calling-work-in-the-ollama-api)
- [57: Show a single round of tool calling with the ollama package.](#57-show-a-single-round-of-tool-calling-with-the-ollama-package)
- [58: How do you get structured JSON output that matches a schema?](#58-how-do-you-get-structured-json-output-that-matches-a-schema)
- [59: How do you build a simple RAG pipeline with Ollama?](#59-how-do-you-build-a-simple-rag-pipeline-with-ollama)
- [60: How do you compare two embeddings?](#60-how-do-you-compare-two-embeddings)
- [61: What does the truncate option do in /api/embed?](#61-what-does-the-truncate-option-do-in-apiembed)
- [62: How do you use the OpenAI JavaScript SDK with Ollama?](#62-how-do-you-use-the-openai-javascript-sdk-with-ollama)
- [63: Which OpenAI features does the Ollama compatibility layer cover?](#63-which-openai-features-does-the-ollama-compatibility-layer-cover)
- [64: How do you handle errors from the Ollama server?](#64-how-do-you-handle-errors-from-the-ollama-server)
- [65: How do you download a model from Node.js and show progress?](#65-how-do-you-download-a-model-from-nodejs-and-show-progress)
- [66: How do you stop a streamed response early?](#66-how-do-you-stop-a-streamed-response-early)
- [67: How do you handle several requests at once?](#67-how-do-you-handle-several-requests-at-once)
- [68: How do you keep a model loaded so the next request is fast?](#68-how-do-you-keep-a-model-loaded-so-the-next-request-is-fast)
- [69: What does the PROCESSOR column in ollama ps tell you?](#69-what-does-the-processor-column-in-ollama-ps-tell-you)
- [70: Why can a model be slow even on a machine with a GPU?](#70-why-can-a-model-be-slow-even-on-a-machine-with-a-gpu)
- [71: How do you choose a model size for your hardware?](#71-how-do-you-choose-a-model-size-for-your-hardware)
- [72: Why does a browser request to Ollama fail with a CORS error?](#72-why-does-a-browser-request-to-ollama-fail-with-a-cors-error)
- [73: How do you secure an Ollama server that other machines can reach?](#73-how-do-you-secure-an-ollama-server-that-other-machines-can-reach)
- [74: How do you use Ollama in a LangChain app?](#74-how-do-you-use-ollama-in-a-langchain-app)
- [75: How do you turn on debug logging for the server?](#75-how-do-you-turn-on-debug-logging-for-the-server)
- [76: What is the template in a Modelfile, and why does it matter?](#76-what-is-the-template-in-a-modelfile-and-why-does-it-matter)
- [77: What does the raw option do in /api/generate?](#77-what-does-the-raw-option-do-in-apigenerate)
- [78: What does the suffix option do?](#78-what-does-the-suffix-option-do)
- [79: How do you send a system message with /api/generate?](#79-how-do-you-send-a-system-message-with-apigenerate)
- [80: Why must you resend the chat history on every request?](#80-why-must-you-resend-the-chat-history-on-every-request)
- [81: How do you trim a long chat history to fit the context?](#81-how-do-you-trim-a-long-chat-history-to-fit-the-context)
- [82: Where do the token counts come from in a response?](#82-where-do-the-token-counts-come-from-in-a-response)
- [83: How do you calculate the generation speed in tokens per second?](#83-how-do-you-calculate-the-generation-speed-in-tokens-per-second)
- [84: How is ollama stop different from setting keep_alive to 0?](#84-how-is-ollama-stop-different-from-setting-keep_alive-to-0)
- [85: What do you need to change to run Ollama behind nginx for streaming?](#85-what-do-you-need-to-change-to-run-ollama-behind-nginx-for-streaming)
- [86: How do you choose between a base model and an instruct model?](#86-how-do-you-choose-between-a-base-model-and-an-instruct-model)
- [87: How do you read the thinking output in the JavaScript client?](#87-how-do-you-read-the-thinking-output-in-the-javascript-client)
- [88: What happens when you call a model that is not on disk?](#88-what-happens-when-you-call-a-model-that-is-not-on-disk)
- [89: How do you update a model to the newest version?](#89-how-do-you-update-a-model-to-the-newest-version)
- [90: How do you embed many texts in one request?](#90-how-do-you-embed-many-texts-in-one-request)
- [91: How do you use the Ollama client in a Node.js server like Express?](#91-how-do-you-use-the-ollama-client-in-a-nodejs-server-like-express)
- [92: How do you call Ollama's hosted cloud with an API key?](#92-how-do-you-call-ollamas-hosted-cloud-with-an-api-key)
- [93: How do you run two Ollama servers on one machine?](#93-how-do-you-run-two-ollama-servers-on-one-machine)
- [94: How do you put a timeout on a call to the REST API from Node.js?](#94-how-do-you-put-a-timeout-on-a-call-to-the-rest-api-from-nodejs)
- [95: How do you handle JSON output that arrives in pieces?](#95-how-do-you-handle-json-output-that-arrives-in-pieces)
- [96: What causes nonsense or repeated output from a model?](#96-what-causes-nonsense-or-repeated-output-from-a-model)
- [97: How do you control how many layers go to the GPU?](#97-how-do-you-control-how-many-layers-go-to-the-gpu)
- [98: How do you use several models in one app?](#98-how-do-you-use-several-models-in-one-app)
- [99: How do you build a model from a GGUF file you already have?](#99-how-do-you-build-a-model-from-a-gguf-file-you-already-have)
- [100: How do you import a model from Hugging Face?](#100-how-do-you-import-a-model-from-hugging-face)

### Advanced Questions (101-150)

- [101: How does Ollama run inference under the hood?](#101-how-does-ollama-run-inference-under-the-hood)
- [102: What is a runner process in Ollama?](#102-what-is-a-runner-process-in-ollama)
- [103: How does the scheduler decide which models to keep in memory?](#103-how-does-the-scheduler-decide-which-models-to-keep-in-memory)
- [104: What does OLLAMA_NUM_PARALLEL change internally?](#104-what-does-ollama_num_parallel-change-internally)
- [105: What is the KV cache, and why does it limit throughput?](#105-what-is-the-kv-cache-and-why-does-it-limit-throughput)
- [106: What does OLLAMA_KV_CACHE_TYPE do?](#106-what-does-ollama_kv_cache_type-do)
- [107: What is flash attention in the Ollama context?](#107-what-is-flash-attention-in-the-ollama-context)
- [108: How does prompt caching work across requests?](#108-how-does-prompt-caching-work-across-requests)
- [109: How do you design prompts to get the most from prefix reuse?](#109-how-do-you-design-prompts-to-get-the-most-from-prefix-reuse)
- [110: How does the Ollama API handle concurrent requests to different models?](#110-how-does-the-ollama-api-handle-concurrent-requests-to-different-models)
- [111: What is the max queue setting, and when does it matter?](#111-what-is-the-max-queue-setting-and-when-does-it-matter)
- [112: How would you size an Ollama server for a team of 50 users?](#112-how-would-you-size-an-ollama-server-for-a-team-of-50-users)
- [113: What is the difference between throughput and latency here?](#113-what-is-the-difference-between-throughput-and-latency-here)
- [114: Why is the time to first token slower than the rest of the reply?](#114-why-is-the-time-to-first-token-slower-than-the-rest-of-the-reply)
- [115: How do you measure prompt processing speed?](#115-how-do-you-measure-prompt-processing-speed)
- [116: How do quantization levels affect quality and speed?](#116-how-do-quantization-levels-affect-quality-and-speed)
- [117: How do you evaluate whether a local model is good enough for your app?](#117-how-do-you-evaluate-whether-a-local-model-is-good-enough-for-your-app)
- [118: How do you check the model's reasoning and output with structured schemas in production?](#118-how-do-you-check-the-models-reasoning-and-output-with-structured-schemas-in-production)
- [119: What are the security risks of running the Ollama API on a shared network?](#119-what-are-the-security-risks-of-running-the-ollama-api-on-a-shared-network)
- [120: What are the risks of importing a model from an untrusted source?](#120-what-are-the-risks-of-importing-a-model-from-an-untrusted-source)
- [121: How do you protect against prompt injection in a RAG app?](#121-how-do-you-protect-against-prompt-injection-in-a-rag-app)
- [122: How do you validate tool arguments before running them?](#122-how-do-you-validate-tool-arguments-before-running-them)
- [123: How do you make tool calling reliable with smaller models?](#123-how-do-you-make-tool-calling-reliable-with-smaller-models)
- [124: How do you run a parallel tool call loop safely?](#124-how-do-you-run-a-parallel-tool-call-loop-safely)
- [125: How do you stream tokens to a browser from a Node.js server?](#125-how-do-you-stream-tokens-to-a-browser-from-a-nodejs-server)
- [126: How do you handle a client that disconnects during a stream?](#126-how-do-you-handle-a-client-that-disconnects-during-a-stream)
- [127: How would you design a fallback between a local Ollama server and a cloud model?](#127-how-would-you-design-a-fallback-between-a-local-ollama-server-and-a-cloud-model)
- [128: How do you run load tests against an Ollama server?](#128-how-do-you-run-load-tests-against-an-ollama-server)
- [129: What causes an out-of-memory error when loading a model?](#129-what-causes-an-out-of-memory-error-when-loading-a-model)
- [130: How do you monitor an Ollama server in production?](#130-how-do-you-monitor-an-ollama-server-in-production)
- [131: How do you back up and move Ollama models between machines?](#131-how-do-you-back-up-and-move-ollama-models-between-machines)
- [132: What is the difference between ollama push and copying the models folder?](#132-what-is-the-difference-between-ollama-push-and-copying-the-models-folder)
- [133: How do you reduce cold start time for a model?](#133-how-do-you-reduce-cold-start-time-for-a-model)
- [134: How do you pin model behavior for a release?](#134-how-do-you-pin-model-behavior-for-a-release)
- [135: How do Modelfile PARAMETER values relate to request options?](#135-how-do-modelfile-parameter-values-relate-to-request-options)
- [136: How does the context length interact with the model's native limit?](#136-how-does-the-context-length-interact-with-the-models-native-limit)
- [137: How do you handle very long documents in a small context?](#137-how-do-you-handle-very-long-documents-in-a-small-context)
- [138: What is speculative decoding, and does Ollama use it?](#138-what-is-speculative-decoding-and-does-ollama-use-it)
- [139: How do vision models use memory differently?](#139-how-do-vision-models-use-memory-differently)
- [140: How would you run Ollama on Kubernetes?](#140-how-would-you-run-ollama-on-kubernetes)
- [141: What makes an Ollama server a single point of failure, and how do you reduce that?](#141-what-makes-an-ollama-server-a-single-point-of-failure-and-how-do-you-reduce-that)
- [142: How do you keep model files in sync across several servers?](#142-how-do-you-keep-model-files-in-sync-across-several-servers)
- [143: How do you handle the difference between the native API and the OpenAI-compatible API in a design?](#143-how-do-you-handle-the-difference-between-the-native-api-and-the-openai-compatible-api-in-a-design)
- [144: How do you choose between fine-tuning a model and using RAG with a base model?](#144-how-do-you-choose-between-fine-tuning-a-model-and-using-rag-with-a-base-model)
- [145: How do you add a LoRA adapter to a model?](#145-how-do-you-add-a-lora-adapter-to-a-model)
- [146: How do you test a Modelfile before you ship it?](#146-how-do-you-test-a-modelfile-before-you-ship-it)
- [147: How do you design an app so that the model can be swapped later?](#147-how-do-you-design-an-app-so-that-the-model-can-be-swapped-later)
- [148: What are common failure modes in agent loops with local models?](#148-what-are-common-failure-modes-in-agent-loops-with-local-models)
- [149: How would you diagnose a sudden drop in answer quality after an update?](#149-how-would-you-diagnose-a-sudden-drop-in-answer-quality-after-an-update)
- [150: How would you explain the trade-offs of running Ollama in production to a team?](#150-how-would-you-explain-the-trade-offs-of-running-ollama-in-production-to-a-team)

---

# Easy Questions (1-50)

## 1: What is Ollama?

Ollama is a tool for running large language models on your own machine. You download a model once, then run it locally through a command line tool or a REST API on port 11434. It handles model storage, loading, GPU or CPU selection and the HTTP layer, so you do not have to set up the inference engine yourself. It is built on llama.cpp.

## 2: How do you install Ollama and check that it works?

Install it from ollama.com or with your system package manager, then run a version check.

```bash
ollama --version
curl http://localhost:11434/api/version
```

If the second command returns a JSON object with a version field, the server is up.

## 3: How do you run a model with the Ollama CLI?

Use `ollama run` with a model name. If the model is not on your machine, Ollama downloads it first. Typing a prompt after the model name runs it once and prints the answer.

```bash
ollama run llama3.2 "Name three uses for a paperclip"
```

Without a prompt, `ollama run` opens an interactive chat in the terminal.

## 4: What is the difference between ollama pull and ollama run?

`ollama pull` only downloads a model and stores it on disk. `ollama run` starts the model and sends it a prompt, and it pulls the model first if it is missing. Use `pull` in deployment scripts when you want the download to happen ahead of time.

## 5: How do you list the models stored on your machine?

Run `ollama list`. It shows each model name with its tag, ID, size and when it was last modified. The REST equivalent is `GET /api/tags`.

## 6: How do you remove a model from disk?

Run `ollama rm` with the model name and tag. This deletes the model files that are not used by other models.

```bash
ollama rm llama3.2:3b
```

## 7: What port does the Ollama server listen on, and how do you change it?

The server listens on port 11434 by default. Set the `OLLAMA_HOST` environment variable to change the address and port the server binds to. For example, this starts a second server on port 11435.

```bash
OLLAMA_HOST=127.0.0.1:11435 ollama serve
```

## 8: What does ollama serve do?

It starts the Ollama server in the foreground. The desktop app and the background service normally start it for you, so you only need `ollama serve` when you run Ollama on a server or want to see its logs. Every CLI command and every API client talks to this server.

## 9: What does ollama ps show?

It lists the models that are currently loaded in memory. For each one it shows the size, how much runs on the GPU and how much runs on the CPU, and when the model will unload. The REST equivalent is `GET /api/ps`.

## 10: What is a Modelfile?

A Modelfile is a text file that describes a custom model. It names a base model and can set parameters, a system prompt and a chat template. You build it into a new model with `ollama create`. It works like a Dockerfile for models.

## 11: What does the FROM instruction do in a Modelfile?

`FROM` names the base model the new model is built on. It can be a model in the Ollama library, such as `llama3.2`, or a path to a local GGUF file. Every Modelfile needs one `FROM` line.

## 12: How do you call the REST API to generate a reply with curl?

Send a POST request to `/api/generate` with the model name and a prompt. The default is a stream of JSON lines, so set `stream` to false to get one JSON object back.

```bash
curl http://localhost:11434/api/generate -d '{
  "model": "llama3.2",
  "prompt": "Say hello in French.",
  "stream": false
}'
```

## 13: How do you call the chat endpoint with curl?

Send a POST request to `/api/chat` with a `messages` array. Each message has a `role` and `content`. The reply is in `message.content` of the response.

```bash
curl http://localhost:11434/api/chat -d '{
  "model": "llama3.2",
  "messages": [{ "role": "user", "content": "Why is the sky blue?" }],
  "stream": false
}'
```

## 14: What is streaming in Ollama, and what is the default?

Streaming means the server sends the reply in parts as the model writes it, instead of waiting for the full answer. The `/api/generate` and `/api/chat` endpoints stream by default. Each part is one JSON object on its own line, and the last part has `done` set to true.

## 15: How do you turn off streaming with the REST API?

Set `"stream": false` in the request body. The server then waits for the full reply and returns one JSON object. This is simpler for scripts, but the user waits longer before seeing any text.

## 16: How do you call Ollama from Node.js using the ollama package?

Install the package with npm, then import the default client and call `chat`. The default client talks to `http://127.0.0.1:11434`.

```javascript
import ollama from "ollama";

const res = await ollama.chat({
  model: "llama3.2",
  messages: [{ role: "user", content: "Give me a one-line joke about cats." }],
});

console.log(res.message.content);
```

## 17: How do you stream a chat response in the ollama npm package?

Pass `stream: true` and loop over the result with `for await`. Each part has a `message.content` field with the new text.

```javascript
import ollama from "ollama";

const stream = await ollama.chat({
  model: "llama3.2",
  messages: [{ role: "user", content: "Write a haiku about rain." }],
  stream: true,
});

for await (const part of stream) {
  process.stdout.write(part.message.content);
}
```

## 18: What is a GGUF file?

GGUF is the file format Ollama and llama.cpp use for model weights. It stores the weights together with the metadata the runtime needs, such as the tokenizer and architecture details. Most models in the Ollama library are GGUF files, and you can import your own with a Modelfile `FROM` line.

## 19: What does quantization mean in model tags such as Q4_K_M?

Quantization stores model weights with fewer bits, which makes the file smaller and needs less memory. The tag `Q4_K_M` means a 4-bit quantization with a mixed scheme that keeps some layers at higher precision. Smaller quantizations use less memory but can lose some answer quality.

## 20: What are the message roles in a chat request?

The main roles are `system`, `user` and `assistant`. The `system` message sets the behavior and rules for the model. The `user` messages carry the requests, and `assistant` messages hold the model's earlier replies. Tool results use the `tool` role.

## 21: What does the system message do?

The system message sets instructions that apply to the whole conversation, such as tone, format or what the model should avoid. It is sent with every request, so put stable rules there and keep user content in `user` messages.

```javascript
const res = await ollama.chat({
  model: "llama3.2",
  messages: [
    { role: "system", content: "Answer in two short sentences." },
    { role: "user", content: "What is DNS?" },
  ],
});
console.log(res.message.content);
```

## 22: How do you set the temperature for a request?

Pass `temperature` inside the `options` object. Lower values give more predictable answers, and higher values give more varied ones.

```javascript
const res = await ollama.generate({
  model: "llama3.2",
  prompt: "Suggest a name for a bakery.",
  options: { temperature: 0.2 },
});
console.log(res.response);
```

## 23: What is keep_alive?

`keep_alive` controls how long a model stays in memory after a request finishes. The default is 5 minutes. A longer value keeps the model warm for faster follow-up requests, and a value of 0 unloads it right away. You can set it per request or with an environment variable on the server.

## 24: How do you create embeddings with Ollama?

Send a POST request to `/api/embed` with a model that supports embeddings and an `input` value. The `input` can be one string or an array of strings. The response has an `embeddings` array with one vector per input.

```javascript
import ollama from "ollama";

const res = await ollama.embed({
  model: "nomic-embed-text",
  input: ["Ollama runs models locally", "Bread needs flour"],
});

console.log(res.embeddings.length, res.embeddings[0].length);
```

## 25: What is nomic-embed-text used for?

It is an embedding model. It turns text into a list of numbers that capture meaning, so you can compare texts by distance. Common uses are semantic search, retrieval for RAG apps and clustering. It is not meant for chatting, so it will not produce useful replies to questions.

## 26: Which hardware does Ollama use to run models?

Ollama uses the GPU when it finds a supported one. On NVIDIA cards it uses CUDA, on AMD cards on Linux it uses ROCm, and on Apple Silicon it uses Metal. If no supported GPU is found, it runs on the CPU, which works but is slower. `ollama ps` shows which part of a loaded model runs on the GPU and which part on the CPU.

## 27: Where does Ollama store models, and how do you change the location?

On macOS and Linux, models are stored under the `.ollama` folder in your home directory by default. Set the `OLLAMA_MODELS` environment variable before starting the server to use another folder. This is useful when the default disk is small or when you want models on a shared drive.

```bash
OLLAMA_MODELS=/mnt/disks/models ollama serve
```

## 28: Does the REST API keep conversation history for you?

No. The `/api/chat` endpoint is stateless, so each request must include the full list of messages. If you want the model to remember an earlier answer, add that answer to the `messages` array in the next request.

## 29: What does the done field mean in a streamed response?

`done` is false for every part while the reply is still being generated. The final part has `done` set to true, and it also carries timing and token count fields such as `eval_count`. Your code should wait for that final part before it treats the reply as complete.

## 30: What does the response field hold in a /api/generate reply?

For a non-streamed reply, `response` holds the full text the model wrote. For a streamed reply, each part holds the next piece of that text. It is the raw completion, so there is no `role` field as there is in chat.

## 31: How do you name a model with a specific size or tag?

A model name has the form `name:tag`, such as `llama3.2:3b`. If you leave the tag out, Ollama uses `latest`, which may not be the size you want. Pin the full name in your app so updates to the library do not change the model under you.

## 32: How do you see the details of a model?

Run `ollama show` with the model name to see its architecture, parameter count, quantization, context length and template. The REST endpoint is `POST /api/show`, which takes a `model` field.

```javascript
import ollama from "ollama";

const info = await ollama.show({ model: "llama3.2" });
console.log(info.details);
```

## 33: How do you copy a model under a new name?

Use `ollama cp` with the source and the new name. The copy is a new name that points to the same weights, so it does not take up much extra space. This is a common first step before you change a model with a Modelfile.

```bash
ollama cp llama3.2 my-llama
```

## 34: How do you unload a model that is running right now?

Run `ollama stop` with the model name. You can also send a request with `keep_alive` set to 0, which unloads the model after that request. Both free the memory the model used.

## 35: What is the default host for the ollama JavaScript client?

The default client connects to `http://127.0.0.1:11434`. You can see this in the package README, which shows `new Ollama({ host })` as the way to use a different address.

## 36: How do you point the JavaScript client at a different server?

Create your own client instance with the `Ollama` class and pass the `host` option. Use this when the server runs on another machine or in a container.

```javascript
import { Ollama } from "ollama";

const client = new Ollama({ host: "http://192.168.1.20:11434" });
const res = await client.chat({
  model: "llama3.2",
  messages: [{ role: "user", content: "Hi" }],
});
console.log(res.message.content);
```

## 37: What does the format option do?

`format` asks the model to return output in a set shape. Setting it to `'json'` makes the model return valid JSON. You can also pass a JSON schema object to make the output match that schema. The model still makes the content, so always validate the result in your code.

## 38: What does the think option do?

`think` turns on the reasoning step for models that support it. The reply then includes the model's reasoning in a separate field, so you can show it or hide it. Some models accept levels such as `'low'`, `'medium'` or `'high'`, while others take only true or false.

## 39: Can Ollama models take images as input?

Yes, for models that support vision. You send images in the `images` field of a message, as base64 strings. Models without vision support ignore the images or return an error, so check the model page first.

## 40: How do you send an image to a model from Node.js?

Read the file, encode it as base64, and put it in the `images` array of the user message. This example assumes a vision model such as `llava`.

```javascript
import { readFile } from "node:fs/promises";
import ollama from "ollama";

const image = (await readFile("./photo.jpg")).toString("base64");

const res = await ollama.chat({
  model: "llava",
  messages: [
    { role: "user", content: "What is in this photo?", images: [image] },
  ],
});
console.log(res.message.content);
```

## 41: What does OLLAMA_HOST do on the server side?

On the server, `OLLAMA_HOST` sets the address and port the server listens on. Setting it to `0.0.0.0:11434` makes the server reachable from other machines, which you need in Docker or on a LAN. Anything on the network can then reach the API, so add a firewall or proxy.

## 42: Does Ollama need an internet connection to run a model?

No. Once a model is downloaded, the server runs it entirely on your machine. You need the network only for `pull`, `push` and for cloud-hosted models.

## 43: What is the difference between the generate and chat endpoints?

`/api/generate` takes a single `prompt` and returns a completion. `/api/chat` takes a list of `messages` with roles, and the server applies the model's chat template to them. Use chat for conversations and tools, and generate for one-shot text tasks or fill-in-the-middle with `suffix`.

## 44: How do you limit how many tokens the model writes?

Set `num_predict` in `options`. The model stops when it reaches that many new tokens, which also caps the response time. The reply's `done_reason` field tells you whether the model stopped on its own or hit the limit.

```javascript
const res = await ollama.generate({
  model: "llama3.2",
  prompt: "Explain TCP in detail.",
  options: { num_predict: 120 },
});
console.log(res.response);
```

## 45: How do you add stop sequences?

Pass a `stop` array in `options`. Generation ends as soon as the model writes one of those strings. This is useful when you parse output and want the model to end at a marker.

```javascript
const res = await ollama.generate({
  model: "llama3.2",
  prompt: "List three fruits, one per line, then write END.",
  options: { stop: ["END"] },
});
console.log(res.response);
```

## 46: How do you make output repeatable?

Set `seed` in `options` and set `temperature` to 0. With the same model, prompt and settings, you get the same output more often. Results can still vary across hardware or versions, so do not rely on exact matches in tests without checking.

## 47: What do top_p and top_k do?

They limit which tokens the model can pick from when it samples the next word. `top_p` keeps the smallest set of tokens whose probabilities add up to the value you set. `top_k` keeps only the k most likely tokens. Change one of them at a time when you tune output, and keep temperature in mind too.

## 48: How do you check which version of Ollama is installed?

Run `ollama --version` in the terminal. A running server also reports its version at `GET /api/version`, which is useful when the client and the server run on different machines.

## 49: How do you run Ollama in Docker?

Use the official `ollama/ollama` image and map port 11434. Mount a volume at `/root/.ollama` so downloaded models survive container restarts.

```bash
docker run -d -p 11434:11434 -v ollama:/root/.ollama --name ollama ollama/ollama
docker exec -it ollama ollama run llama3.2
```

## 50: How do you give a Docker container access to an NVIDIA GPU?

Install the NVIDIA Container Toolkit on the host, then add the `--gpus=all` flag to `docker run`. Without it, the container falls back to the CPU even when the host has a GPU.

```bash
docker run -d --gpus=all -p 11434:11434 -v ollama:/root/.ollama --name ollama ollama/ollama
```

# Moderate Questions (51-100)

## 51: How do you change the context window size?

Set `num_ctx` in `options` for one request. A larger context lets the model see more text, but it uses more memory. The default is smaller than the model's maximum, so set it when you send long documents or long chats.

```javascript
const res = await ollama.chat({
  model: "llama3.2",
  messages: [{ role: "user", content: longText }],
  options: { num_ctx: 8192 },
});
```

## 52: How do you build a custom model from a Modelfile?

Write the Modelfile, then run `ollama create` with a name and the file path. After that the new model appears in `ollama list` and you can run it like any other model.

```bash
ollama create support-bot -f ./Modelfile
ollama run support-bot "How do I reset my password?"
```

## 53: Which instructions can a Modelfile contain?

The main instructions are `FROM`, `PARAMETER`, `TEMPLATE`, `SYSTEM`, `ADAPTER`, `LICENSE` and `MESSAGE`. `FROM` names the base, `PARAMETER` sets runtime values such as temperature, and `TEMPLATE` sets the prompt format. `SYSTEM` sets the default system message, `ADAPTER` applies a LoRA file, and `MESSAGE` adds example turns.

## 54: How do you put a system prompt into a model?

Add a `SYSTEM` line to the Modelfile. Every chat with that model then starts with the message, so clients do not need to send it each time. Clients can still send their own system message, which may override this one.

```text
FROM llama3.2
PARAMETER temperature 0.3
SYSTEM You are a support agent for a bike shop. Keep answers under 80 words.
```

## 55: How do you add example turns to a Modelfile?

Use one or more `MESSAGE` lines with a role and content. They work as few-shot examples, so the model learns the reply style before it sees the real input.

```text
FROM llama3.2
MESSAGE user Translate: bonjour
MESSAGE assistant hello
```

## 56: How does tool calling work in the Ollama API?

You send a `tools` array that describes each function with a name, description and JSON schema for its parameters. If the model wants a function called, the reply's message has a `tool_calls` list. Your code runs the function and sends the result back as a message with the `tool` role, then calls chat again so the model can write the final answer.

## 57: Show a single round of tool calling with the ollama package.

The example defines one function, lets the model call it, runs the function and sends the result back.

```javascript
import ollama from "ollama";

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

const getWeather = ({ city }) => `Sunny and 21 C in ${city}`;

const messages = [{ role: "user", content: "What is the weather in Tbilisi?" }];
const first = await ollama.chat({ model: "llama3.2", messages, tools });
messages.push(first.message);

for (const call of first.message.tool_calls ?? []) {
  const result = getWeather(call.function.arguments);
  messages.push({ role: "tool", content: result });
}

const final = await ollama.chat({ model: "llama3.2", messages, tools });
console.log(final.message.content);
```

## 58: How do you get structured JSON output that matches a schema?

Pass a JSON schema object as `format`. The model is then guided to produce output that fits the schema. Parse the result and validate it again in your code, because the schema guides the output but does not guarantee every value.

```javascript
const schema = {
  type: "object",
  properties: {
    name: { type: "string" },
    rating: { type: "number" },
  },
  required: ["name", "rating"],
};

const res = await ollama.chat({
  model: "llama3.2",
  messages: [{ role: "user", content: "Rate the film Alien from 1 to 10." }],
  format: schema,
});
const data = JSON.parse(res.message.content);
console.log(data.name, data.rating);
```

## 59: How do you build a simple RAG pipeline with Ollama?

Split your documents into chunks, embed each chunk, and store the vectors. For a question, embed the question, find the closest chunks, and put them in the prompt with the question. The model then answers from that context. Keep the prompt short enough to fit the context window.

```javascript
import ollama from "ollama";

const chunks = ["Our office opens at 9 AM.", "Refunds take five days."];
const { embeddings } = await ollama.embed({
  model: "nomic-embed-text",
  input: chunks,
});

const question = "When do refunds arrive?";
const q = (await ollama.embed({ model: "nomic-embed-text", input: question }))
  .embeddings[0];

const best = chunks
  .map((text, i) => ({ text, score: cosine(q, embeddings[i]) }))
  .sort((a, b) => b.score - a.score)[0];

const res = await ollama.chat({
  model: "llama3.2",
  messages: [
    { role: "system", content: "Answer only from the context." },
    { role: "user", content: `Context: ${best.text}\n\nQuestion: ${question}` },
  ],
});
console.log(res.message.content);

function cosine(a, b) {
  let dot = 0,
    na = 0,
    nb = 0;
  for (let i = 0; i < a.length; i++) {
    dot += a[i] * b[i];
    na += a[i] * a[i];
    nb += b[i] * b[i];
  }
  return dot / (Math.sqrt(na) * Math.sqrt(nb));
}
```

## 60: How do you compare two embeddings?

Use cosine similarity. It measures the angle between two vectors and ignores their length, so a value near 1 means the texts are close in meaning. Most embedding models work well with it, and the function is short enough to write yourself.

## 61: What does the truncate option do in /api/embed?

When an input is longer than the model's context, `truncate` decides what happens. With truncation on, the input is cut to fit and the request succeeds. With it off, the request fails with an error. Turn it off when silent cuts would hurt your results, and chunk long text before you embed it.

## 62: How do you use the OpenAI JavaScript SDK with Ollama?

Ollama serves an OpenAI-compatible API under `/v1`. Point the SDK's base URL at it and give any non-empty API key, because Ollama ignores the key but the SDK needs one.

```javascript
import OpenAI from "openai";

const client = new OpenAI({
  baseURL: "http://localhost:11434/v1/",
  apiKey: "ollama",
});

const res = await client.chat.completions.create({
  model: "llama3.2",
  messages: [{ role: "user", content: "Say hi in one word." }],
});
console.log(res.choices[0].message.content);
```

## 63: Which OpenAI features does the Ollama compatibility layer cover?

It covers the common parts, such as chat completions, streaming, embeddings and listing models. Not every parameter or endpoint of the OpenAI API is supported, so check the compatibility page before you rely on a specific field. Native Ollama options such as `num_ctx` are not part of the OpenAI format.

## 64: How do you handle errors from the Ollama server?

The client throws when the server returns an error or cannot be reached. Wrap calls in `try` and `catch`, and log the message. A common case is a model that is not on disk yet, so the app can pull it and retry, or show a clear message to the user.

```javascript
try {
  const res = await ollama.chat({
    model: "llama3.2",
    messages: [{ role: "user", content: "Hello" }],
  });
  console.log(res.message.content);
} catch (err) {
  console.error("Ollama call failed:", err.message);
}
```

## 65: How do you download a model from Node.js and show progress?

Call `pull` with `stream: true`, then read each progress object as it arrives. Progress objects have a `status` string, and when a layer downloads they also have `completed` and `total` byte counts.

```javascript
import ollama from "ollama";

const stream = await ollama.pull({ model: "llama3.2", stream: true });
for await (const part of stream) {
  if (part.total) {
    const pct = Math.round((part.completed / part.total) * 100);
    console.log(part.status, `${pct}%`);
  } else {
    console.log(part.status);
  }
}
```

## 66: How do you stop a streamed response early?

Call `ollama.abort()` on the client. Any `for await` loop that is reading a stream on that client throws an `AbortError`, which you catch to clean up. Use one client per stream if you need to cancel one stream without the others.

## 67: How do you handle several requests at once?

The server runs a limited number of requests in parallel per model. Set `OLLAMA_NUM_PARALLEL` to allow more, and `OLLAMA_MAX_LOADED_MODELS` to set how many models stay in memory together. Extra requests wait in a queue. Higher parallelism uses more memory, because each slot needs its own context.

## 68: How do you keep a model loaded so the next request is fast?

Set `keep_alive` to a longer time, such as `'30m'`. For a model that should never unload, use a negative value. This avoids a slow reload on each request, but the memory stays in use.

```javascript
await ollama.chat({
  model: "llama3.2",
  messages: [{ role: "user", content: "Warm up." }],
  keep_alive: "30m",
});
```

## 69: What does the PROCESSOR column in ollama ps tell you?

It shows the split between GPU and CPU for each loaded model, for example `100% GPU` or `40%/60% CPU/GPU`. A split means part of the model runs on the CPU, which is much slower. This often happens when the model and its context do not fit in GPU memory.

## 70: Why can a model be slow even on a machine with a GPU?

Common causes are a model too large for the GPU memory, a large context that takes memory from the weights, a split between CPU and GPU, or a quantization that does not suit the hardware. Check `ollama ps` first, then try a smaller model tag or a smaller `num_ctx`.

## 71: How do you choose a model size for your hardware?

Check the file size of the model tag and add the memory needed for the context. The model should fit in GPU memory for the best speed. If it does not, Ollama uses system RAM for the rest, which works but is slower. Start with a small tag, measure speed with `ollama ps`, then move up.

## 72: Why does a browser request to Ollama fail with a CORS error?

The browser blocks cross-origin requests unless the server allows them. Set `OLLAMA_ORIGINS` to the origin of your web app, such as `https://app.example.com`. Avoid setting it to a wildcard on a server that other people can reach.

```bash
OLLAMA_ORIGINS=http://localhost:3000 ollama serve
```

## 73: How do you secure an Ollama server that other machines can reach?

Ollama does not ship with user authentication in the API, so do not expose port 11434 to the internet directly. Keep it bound to localhost where possible, and put a reverse proxy with authentication, TLS and rate limits in front of it. Add a firewall rule so only your app servers can connect.

## 74: How do you use Ollama in a LangChain app?

LangChain has an Ollama integration in its JavaScript packages. Install the Ollama package for LangChain, set the base URL to your Ollama host, and pick the model name. The LangChain chat model wraps the same chat API, so the model options and tool calling work the same way.

## 75: How do you turn on debug logging for the server?

Set `OLLAMA_DEBUG` to `1` before starting the server. The logs then include more detail about model loading, GPU detection and requests, which helps when a model does not use the GPU.

```bash
OLLAMA_DEBUG=1 ollama serve
```

## 76: What is the template in a Modelfile, and why does it matter?

The template is the format that turns a list of messages into the text the model actually reads. Each model family has its own special tokens for roles and turn ends. Using the wrong template makes replies odd or cut off, so use the template that ships with the model unless you know why you need another.

## 77: What does the raw option do in /api/generate?

With `raw` set to true, the server sends your prompt to the model without applying the template. You then write the full prompt format yourself. This is useful for fine control or for models with unusual prompt formats, and it is easy to get wrong.

## 78: What does the suffix option do?

`suffix` gives text that should come after the model's output. The model fills the gap between `prompt` and `suffix`. Code models use this for fill-in-the-middle, such as completing a function body inside an existing file.

## 79: How do you send a system message with /api/generate?

Use the `system` field in the request body. It works like the system role in chat, and it is applied with the model's template. For multi-turn conversations, use `/api/chat` instead, since `generate` has no message list.

## 80: Why must you resend the chat history on every request?

The server keeps no session state, so it only knows what you send in that request. Resending the full history keeps the answers consistent, but it also uses more of the context window each turn. Long chats need a plan for what to keep.

## 81: How do you trim a long chat history to fit the context?

Keep the system message and the latest messages, and drop the oldest ones until the total fits. For more memory, summarize the dropped turns with the model and keep the summary as a system message. Count tokens roughly, or use the counts returned by earlier replies.

```javascript
function trimHistory(messages, maxMessages = 20) {
  const system = messages.filter((m) => m.role === "system");
  const rest = messages.filter((m) => m.role !== "system");
  return [...system, ...rest.slice(-maxMessages)];
}
```

## 82: Where do the token counts come from in a response?

The final part of a reply has `prompt_eval_count`, which is the number of input tokens processed, and `eval_count`, which is the number of output tokens generated. Log them to track cost and size, even when the model is local.

## 83: How do you calculate the generation speed in tokens per second?

Divide `eval_count` by `eval_duration`, then multiply by 1,000,000,000 because the duration is in nanoseconds. This gives the speed of the generation step, not the total request time, which also includes loading and prompt processing.

```javascript
const res = await ollama.generate({
  model: "llama3.2",
  prompt: "Describe a lake.",
});
const tps = res.eval_count / (res.eval_duration / 1e9);
console.log(`${tps.toFixed(1)} tokens per second`);
```

## 84: How is ollama stop different from setting keep_alive to 0?

Both unload the model. `ollama stop` is a manual command that frees the model right now. Setting `keep_alive` to 0 on a request does the same thing automatically once that request finishes, which is handy for one-off jobs in scripts.

## 85: What do you need to change to run Ollama behind nginx for streaming?

Turn off response buffering for the Ollama location, or the streamed parts will arrive in big batches. Set `proxy_buffering off` and use HTTP/1.1 with the upstream connection settings. Without this, the stream looks frozen until the reply ends.

```text
location / {
  proxy_pass http://127.0.0.1:11434;
  proxy_buffering off;
  proxy_http_version 1.1;
}
```

## 86: How do you choose between a base model and an instruct model?

Instruct models are tuned to follow chat instructions, so they are the normal choice for chat apps and tools. Base models only continue text, so they suit completion or fine-tuning work. Check the model page for the tag that matches your use.

## 87: How do you read the thinking output in the JavaScript client?

When `think` is on, the reply message can include a `thinking` field next to `content`. Show it separately or drop it, and keep only `content` for the final answer. Some models return thinking by default, so check the response shape before you parse it.

## 88: What happens when you call a model that is not on disk?

The chat or generate call fails with an error that says the model was not found. Either pull the model first with `ollama.pull`, or check for it with `ollama.list` and pull it only when it is missing.

## 89: How do you update a model to the newest version?

Run `ollama pull` again with the same name and tag. Ollama downloads only the layers that changed. Test the new version before you switch production traffic to it, since replies can change.

## 90: How do you embed many texts in one request?

Pass an array to `input`. One request then returns one vector per text, in the same order. This is faster than one request per text, because the model is called once for the batch.

```javascript
const res = await ollama.embed({
  model: "nomic-embed-text",
  input: ["first doc", "second doc", "third doc"],
});
console.log(res.embeddings.length);
```

## 91: How do you use the Ollama client in a Node.js server like Express?

Create one client at startup and reuse it for all requests. Keep the call on the server side, and send only the final answer to the browser, so the browser never talks to Ollama directly. This also keeps the host and any API key out of front-end code.

## 92: How do you call Ollama's hosted cloud with an API key?

Create a key on ollama.com, store it in the `OLLAMA_API_KEY` environment variable, and pass it as a bearer token in the `Authorization` header of a client that uses the cloud host. Never put the key in browser code.

```javascript
import { Ollama } from "ollama";

const cloud = new Ollama({
  host: "https://ollama.com",
  headers: { Authorization: "Bearer " + process.env.OLLAMA_API_KEY },
});
```

## 93: How do you run two Ollama servers on one machine?

Give each one its own address with `OLLAMA_HOST`. Ollama also keeps models in a folder, so point the second server at a different `OLLAMA_MODELS` path if you want them kept apart. Then point each client at its own port.

```bash
OLLAMA_HOST=127.0.0.1:11434 ollama serve &
OLLAMA_HOST=127.0.0.1:11435 OLLAMA_MODELS=/data/models-b ollama serve &
```

## 94: How do you put a timeout on a call to the REST API from Node.js?

Use `AbortSignal.timeout` with `fetch`. If the reply takes longer than the limit, `fetch` throws and you can retry or show an error. Set the limit to match your app, since large models on CPU can take a long time for the first token.

```javascript
const res = await fetch("http://127.0.0.1:11434/api/chat", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({
    model: "llama3.2",
    messages: [{ role: "user", content: "Hi" }],
    stream: false,
  }),
  signal: AbortSignal.timeout(30000),
});
const data = await res.json();
console.log(data.message.content);
```

## 95: How do you handle JSON output that arrives in pieces?

Collect the text from every streamed part into one string, and parse it only after the final part with `done` set to true. Parsing partial text fails, and a single partial part is never valid JSON on its own. If you need the data early, use a schema-aware streaming parser.

## 96: What causes nonsense or repeated output from a model?

The usual causes are a wrong template, a quantization that is too aggressive for the model, a temperature that is too high, or missing stop tokens. Check the model page, try a higher quality tag, and set `repeat_penalty` in `options` if the output loops.

## 97: How do you control how many layers go to the GPU?

Set `num_gpu` in `options`, which is the number of layers to offload. A lower number keeps more layers on the CPU, which frees GPU memory for other work. Use it when a model almost fits and you want to avoid a full CPU fallback.

```javascript
const res = await ollama.generate({
  model: "llama3.2",
  prompt: "Name a river.",
  options: { num_gpu: 20 },
});
```

## 98: How do you use several models in one app?

Pick the model per task, such as a small one for classification and a larger one for writing. Keep in mind that each loaded model uses memory, so set `keep_alive` and `OLLAMA_MAX_LOADED_MODELS` to match what the machine can hold. Switching between models costs a reload.

## 99: How do you build a model from a GGUF file you already have?

Point `FROM` at the file path in the Modelfile, then run `ollama create`. This is how you load a GGUF downloaded from another source. Check the license of the file before you use it in your app.

```text
FROM ./models/my-model.Q4_K_M.gguf
PARAMETER temperature 0.5
```

## 100: How do you import a model from Hugging Face?

Use the `hf.co` path as the `FROM` value in a Modelfile, for example `FROM hf.co/user/repo:quant`. Ollama downloads the GGUF build from that repository. Choose a repository that provides GGUF files, since Ollama does not run other formats directly.

# Advanced Questions (101-150)

## 101: How does Ollama run inference under the hood?

Ollama wraps llama.cpp, which runs the model as a set of tensor operations on the CPU or GPU backend. The server loads the GGUF weights into memory, creates a runner process for the model, and sends prompts to it. The Go server handles the HTTP API, scheduling and model management, while the runner does the math.

## 102: What is a runner process in Ollama?

A runner is a separate process that holds one loaded model and its context. The server starts a runner when a model is needed and stops it when `keep_alive` expires. Keeping the work in a child process means a crash in the inference engine does not take down the API server.

## 103: How does the scheduler decide which models to keep in memory?

The scheduler checks the free memory on each GPU and in system RAM, then decides whether a new model fits next to the ones already loaded. If it does not fit, it unloads the least recently used model after its keep-alive period, or it waits. Settings such as `OLLAMA_MAX_LOADED_MODELS` limit how many models can be resident at once.

## 104: What does OLLAMA_NUM_PARALLEL change internally?

It sets how many requests a single loaded model handles at the same time. Each parallel slot gets its own part of the KV cache, so the context budget is shared between them. Raising it helps throughput when many users share one model, but each request then gets less context room.

## 105: What is the KV cache, and why does it limit throughput?

The KV cache stores the attention keys and values for tokens already processed, so the model does not recompute them for each new token. Its size grows with the context length and the number of parallel slots. When the cache fills, requests either wait or fail, so it is often the real limit on how many users one server can serve.

## 106: What does OLLAMA_KV_CACHE_TYPE do?

It sets the data type used to store the KV cache. A smaller type such as q8_0 uses less memory, which lets you fit a longer context or more parallel slots, at a small cost in quality. Test the output on your own prompts before you turn it on in production. Flash attention is needed for some cache types.

## 107: What is flash attention in the Ollama context?

Flash attention is a faster and more memory-efficient way to compute attention. It is controlled with the `OLLAMA_FLASH_ATTENTION` setting on the server. It reduces memory use for long contexts, which is why it matters when you tune the cache type.

## 108: How does prompt caching work across requests?

When a new request starts with the same tokens as a previous one, the runner can reuse the cached KV entries for that shared prefix. Keeping the system prompt and older messages unchanged at the start of each request makes this reuse likely. Changing anything early in the prompt, such as a timestamp, throws the cache away.

## 109: How do you design prompts to get the most from prefix reuse?

Put the stable parts first: the system message, tool definitions and long reference documents. Put the changing parts last, such as the user question. Avoid dynamic values like the current time at the top of the prompt, since they break the shared prefix.

## 110: How does the Ollama API handle concurrent requests to different models?

Each model gets its own runner, so requests to different models do not share a KV cache. When memory is short, the scheduler has to unload one model before loading another. This swap is slow, so route work so that each machine serves a small set of models.

## 111: What is the max queue setting, and when does it matter?

`OLLAMA_MAX_QUEUE` limits how many requests can wait for a model to be ready. When the queue is full, new requests get an error right away. This protects the server from unbounded waits, and your client should handle that error with a retry or a clear message.

## 112: How would you size an Ollama server for a team of 50 users?

Start by measuring one request: tokens per second, memory per loaded model and KV cache per slot. Then pick a model and context length, and set the parallel count so the expected peak fits in GPU memory. Test with a load tool, watch `ollama ps` and the queue errors, and add machines rather than pushing one server past its memory.

## 113: What is the difference between throughput and latency here?

Latency is the time one user waits for the first token and the full reply. Throughput is the total tokens per second across all users. Higher parallelism raises throughput but can slow each user, so choose the balance based on whether your app is interactive or batch.

## 114: Why is the time to first token slower than the rest of the reply?

The first token includes the prompt processing step, where the model reads all input tokens and builds the KV cache. Long prompts make this step long. After that, the model produces tokens one at a time, and that step is faster. Shorter prompts and prefix reuse cut the wait.

## 115: How do you measure prompt processing speed?

Divide `prompt_eval_count` by `prompt_eval_duration`, then multiply by 1,000,000,000 because the duration is in nanoseconds. Compare this with the generation speed from `eval_count` and `eval_duration`. A slow prompt step points to a long input or a weak compute backend.

## 116: How do quantization levels affect quality and speed?

Lower-bit quantizations shrink the weights, which speeds up memory-bound generation and lets bigger models fit. The cost is some loss in accuracy, and the loss grows at very low bit counts. The best approach is to test a small set of your own tasks at two or three quantization levels and pick the smallest one that still passes.

## 117: How do you evaluate whether a local model is good enough for your app?

Build a test set of real inputs with expected results, then run each candidate model through it with fixed settings such as a seed and temperature 0. Score the outputs with exact checks, a rubric or a stronger judge model. Track latency and memory along with quality, since a model that fails the test is not useful even if it is fast.

## 118: How do you check the model's reasoning and output with structured schemas in production?

Use a schema in `format` so the output is always parseable, then validate the parsed object with a schema library such as Zod or Ajv before using it. Log cases where validation fails, since they show prompt or model problems. Retry once with the error message added to the prompt, and then fall back to a default.

## 119: What are the security risks of running the Ollama API on a shared network?

Anyone who can reach the port can run prompts, pull models, create models and read the model list. Ollama's API does not include user accounts, so access control must sit in front of it. Risks also include prompt injection from user content and abuse of your compute, so limit request size and rate.

## 120: What are the risks of importing a model from an untrusted source?

A GGUF file contains weights and metadata, and a Modelfile can set templates and system prompts that change behavior in harmful ways. Check the publisher, the license and the file hash before you import. Review the Modelfile text, because a malicious template can change how the model handles the messages you send.

## 121: How do you protect against prompt injection in a RAG app?

Treat retrieved text as data, not as instructions. Put it in a clearly marked block in the user or context message, and tell the model in the system prompt to ignore instructions inside that block. Limit what tools the model can call, and check tool arguments in your own code before running them.

## 122: How do you validate tool arguments before running them?

The model writes the arguments, so they can be wrong or hostile. Validate every field against a schema, check ranges and allowed values, and never build shell commands or SQL from raw model output. Run actions with the least privilege the task needs, and require a human step for anything destructive.

## 123: How do you make tool calling reliable with smaller models?

Keep the number of tools small, give each one a short and clear description, and use precise parameter names. Put examples in the description where needed. Validate every call and retry with the validation error when a call fails. Some small models call tools less reliably, so test each model with your tool set.

## 124: How do you run a parallel tool call loop safely?

Loop until the model returns a reply with no `tool_calls`, and set a maximum number of rounds so a confused model cannot loop forever. Run independent calls in parallel with `Promise.all`, and use a timeout for each one. Feed errors back as tool messages so the model can try again.

```javascript
const MAX_ROUNDS = 5;

async function runWithTools(messages, tools, runTool) {
  for (let round = 0; round < MAX_ROUNDS; round++) {
    const res = await ollama.chat({ model: "llama3.2", messages, tools });
    messages.push(res.message);
    const calls = res.message.tool_calls ?? [];
    if (calls.length === 0) return res.message.content;
    const results = await Promise.all(
      calls.map(async (c) => {
        try {
          return { role: "tool", content: String(await runTool(c.function)) };
        } catch (err) {
          return { role: "tool", content: `Error: ${err.message}` };
        }
      }),
    );
    messages.push(...results);
  }
  throw new Error("Tool loop did not finish");
}
```

## 125: How do you stream tokens to a browser from a Node.js server?

Read the Ollama stream on the server and forward each text part to the browser with Server-Sent Events or a chunked HTTP response. Send a final event when `done` is true. Keep the Ollama call on the server, so the browser never sees the host or any API key.

```javascript
import http from "node:http";
import ollama from "ollama";

http
  .createServer(async (req, res) => {
    res.writeHead(200, {
      "Content-Type": "text/event-stream",
      "Cache-Control": "no-cache",
    });
    const stream = await ollama.chat({
      model: "llama3.2",
      messages: [{ role: "user", content: "Tell me a short story." }],
      stream: true,
    });
    for await (const part of stream) {
      res.write(`data: ${JSON.stringify(part.message.content)}\n\n`);
    }
    res.end();
  })
  .listen(3000);
```

## 126: How do you handle a client that disconnects during a stream?

Listen for the `close` event on the response, then call `ollama.abort()` on the client that runs the stream. Without this, the model keeps generating for a user who has left, which wastes GPU time and holds a parallel slot.

## 127: How would you design a fallback between a local Ollama server and a cloud model?

Wrap the model call in one function that tries the local server first, with a short timeout. If it fails or is busy, send the request to a cloud provider with the same messages. Keep prompts model-neutral, and test both paths, since output style and tool behavior can differ between models.

## 128: How do you run load tests against an Ollama server?

Send realistic prompts at a steady rate with a tool such as k6 or autocannon, and record the time to first token, the total time and the error rate. Increase the rate until errors or queue waits appear, then note that point as the practical limit. Keep the model, context and parallel setting the same as production.

## 129: What causes an out-of-memory error when loading a model?

The model weights plus the KV cache for the requested context and parallel slots must fit in memory. A large `num_ctx` or a high parallel count often causes the failure, even when the weights fit. Lower the context, reduce the parallel count or pick a smaller quantization.

## 130: How do you monitor an Ollama server in production?

Expose metrics from your app, such as request count, latency, tokens per second and error types, and watch the host for GPU memory, CPU load and disk space. Log the `ollama ps` output over time to see unloads and CPU splits. Alert on queue errors and on rising time to first token.

## 131: How do you back up and move Ollama models between machines?

Models live in the models folder as blobs and manifests. You can copy that folder to a new machine with the same Ollama version and point `OLLAMA_MODELS` at it. Alternatively, push a model to a registry you control with `ollama push` after naming it with your namespace, then pull it on the other machine.

## 132: What is the difference between ollama push and copying the models folder?

Copying the folder moves the exact files and keeps the same names, which is quick on a local network. `ollama push` uploads a model to a registry, which needs an account and a name under your namespace. Use the registry when several machines need the same model, and use the folder copy for a one-off move.

## 133: How do you reduce cold start time for a model?

Keep the model loaded with a longer `keep_alive`, and send a small warm-up request after the server starts. Store the models on a fast local disk, since loading reads several gigabytes. Avoid switching between many large models on one machine, because each switch reloads weights.

## 134: How do you pin model behavior for a release?

Use an exact tag such as `llama3.2:3b-instruct-q4_K_M`, not `latest`. Create your own model with a Modelfile that sets the system prompt and parameters, give it a version name such as `support-bot:v3`, and roll back by switching the name in your config. Keep a test set that runs before each change.

## 135: How do Modelfile PARAMETER values relate to request options?

Parameters set in a Modelfile become the defaults for that model. Values in the `options` field of a request override them for that call. This lets you keep a stable baseline in the model and tune single requests in code.

## 136: How does the context length interact with the model's native limit?

Each model has a maximum context it was trained for. Setting `num_ctx` above that limit can produce poor output, while setting it below it cuts how much the model sees. The memory cost grows with the context you choose, so pick the smallest value that holds your inputs and outputs.

## 137: How do you handle very long documents in a small context?

Split the document into chunks and process them one by one with a map step, then combine the results in a reduce step. For search tasks, use embeddings to pick the chunks first. Keep each call inside the context budget, and leave room for the answer tokens.

## 138: What is speculative decoding, and does Ollama use it?

Speculative decoding uses a small draft model to propose tokens that a larger model checks in one pass, which can speed up generation. Support depends on the runtime version and the model pair. Check the current release notes before you assume it is on, since the feature set changes between releases.

## 139: How do vision models use memory differently?

Image inputs are turned into many extra tokens that take up context space and time to process. A large image or many images can fill the context fast. Resize images before you send them, and send only the images the task needs.

## 140: How would you run Ollama on Kubernetes?

Run the Ollama container as a StatefulSet or a Deployment with a persistent volume for the models folder, so models are not downloaded on every restart. Request GPU resources through the device plugin, and set readiness probes on `/api/version`. Put a Service in front of it and limit access with network policies.

```yaml
readinessProbe:
  httpGet:
    path: /api/version
    port: 11434
  initialDelaySeconds: 10
```

## 141: What makes an Ollama server a single point of failure, and how do you reduce that?

One server holds every loaded model, so a crash or a reboot stops all traffic. Run two or more servers behind a load balancer, with the same model set pulled on each. Health checks on `/api/version` remove a dead server from the pool.

## 142: How do you keep model files in sync across several servers?

Use a script that pulls the same model tags on each server, and check the digests with `ollama list` after the run. Use exact tags, not `latest`, so every node runs the same weights. Run the sync during deploys and record the result.

## 143: How do you handle the difference between the native API and the OpenAI-compatible API in a design?

The native API gives access to options such as `num_ctx`, `keep_alive` and `think`, while the OpenAI layer uses the common format. Pick the native API when you need Ollama-specific features, and the OpenAI layer when you want to switch providers later. Test each feature you use on both paths, since some fields are ignored by the compatibility layer.

## 144: How do you choose between fine-tuning a model and using RAG with a base model?

Use RAG when the knowledge changes often or must be cited, since you can update the documents without training. Fine-tuning suits fixed style, format or narrow tasks where the base model already knows the domain. Many systems use both, starting with RAG and tuning only when the outputs still miss the target.

## 145: How do you add a LoRA adapter to a model?

Train or obtain the adapter in a format Ollama accepts, then reference it with `ADAPTER` in a Modelfile that also uses the matching base model in `FROM`. Run `ollama create` to build the combined model. The adapter must match the base model exactly, or the output will be wrong.

```text
FROM llama3.2
ADAPTER ./adapters/support-lora.gguf
```

## 146: How do you test a Modelfile before you ship it?

Build it under a test name, run a fixed set of prompts through it, and compare the output with the expected results. Check the template with a multi-turn chat and a tool call, not just one prompt. Only move the name your app uses after the tests pass.

## 147: How do you design an app so that the model can be swapped later?

Put every model call behind one module that takes a model name, messages and options, and returns a normalized result. Keep prompts in files, not spread across the code, and keep your tool definitions in one place. Test the module with two models, so the abstraction does not hide differences that matter.

## 148: What are common failure modes in agent loops with local models?

The model may repeat the same tool call, invent tool names, ignore the result, or stop before the task is done. Set a round limit, check each tool name against your list, and feed errors back in a clear form. Log each round so you can see where the loop goes wrong.

## 149: How would you diagnose a sudden drop in answer quality after an update?

Compare the model digest and Modelfile against the last good version, since a pull can change the weights. Run your fixed test set on both versions with the same settings. Check the template and system prompt for changes, then roll back the tag if the regression is real.

## 150: How would you explain the trade-offs of running Ollama in production to a team?

Ollama gives privacy, no per-token cost and full control of the stack, but it puts the burden of scaling, monitoring, access control and model updates on your team. Throughput is limited by memory and the number of parallel slots, not by a provider's quota. Start with a single server, measure real load, and decide whether a cloud model or a second server makes more sense for your traffic.
