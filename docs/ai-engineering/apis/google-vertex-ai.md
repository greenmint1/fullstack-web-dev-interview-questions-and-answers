# Google Vertex AI Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions and answers about Google Vertex AI: 50 easy, 50 moderate and 50 advanced. The code uses the Google Gen AI SDK (`@google/genai`) for Node.js with `vertexai: true`, and the answers reflect the Vertex AI platform as documented in December 2026. Model IDs, regions and quotas change often, so check the official docs before you rely on an exact value.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Google Vertex AI?](#1-what-is-google-vertex-ai)
- [2: How is Vertex AI different from the Gemini Developer API?](#2-how-is-vertex-ai-different-from-the-gemini-developer-api)
- [3: What do you install to call Gemini on Vertex AI from Node.js?](#3-what-do-you-install-to-call-gemini-on-vertex-ai-from-nodejs)
- [4: How do you create a Gen AI SDK client for Vertex AI?](#4-how-do-you-create-a-gen-ai-sdk-client-for-vertex-ai)
- [5: What does the location option control?](#5-what-does-the-location-option-control)
- [6: How do you generate text with the Gen AI SDK on Vertex AI?](#6-how-do-you-generate-text-with-the-gen-ai-sdk-on-vertex-ai)
- [7: What is a Google Cloud project ID and why does Vertex AI need it?](#7-what-is-a-google-cloud-project-id-and-why-does-vertex-ai-need-it)
- [8: What are Application Default Credentials (ADC)?](#8-what-are-application-default-credentials-adc)
- [9: How do you set up ADC on a developer laptop?](#9-how-do-you-set-up-adc-on-a-developer-laptop)
- [10: What is a service account?](#10-what-is-a-service-account)
- [11: Which IAM role lets a service account call Gemini models on Vertex AI?](#11-which-iam-role-lets-a-service-account-call-gemini-models-on-vertex-ai)
- [12: What is Model Garden?](#12-what-is-model-garden)
- [13: What is Vertex AI Studio?](#13-what-is-vertex-ai-studio)
- [14: How do you stream a response from Gemini on Vertex AI?](#14-how-do-you-stream-a-response-from-gemini-on-vertex-ai)
- [15: What is a system instruction?](#15-what-is-a-system-instruction)
- [16: What is a token and why does it matter on Vertex AI?](#16-what-is-a-token-and-why-does-it-matter-on-vertex-ai)
- [17: What is a context window?](#17-what-is-a-context-window)
- [18: How do you send an image stored in Cloud Storage to Gemini?](#18-how-do-you-send-an-image-stored-in-cloud-storage-to-gemini)
- [19: How do you send a small image inline instead of from Cloud Storage?](#19-how-do-you-send-a-small-image-inline-instead-of-from-cloud-storage)
- [20: How can you configure the SDK with environment variables?](#20-how-can-you-configure-the-sdk-with-environment-variables)
- [21: How do you read token usage from a response?](#21-how-do-you-read-token-usage-from-a-response)
- [22: What do temperature and topP control?](#22-what-do-temperature-and-topp-control)
- [23: What is function calling in Gemini on Vertex AI?](#23-what-is-function-calling-in-gemini-on-vertex-ai)
- [24: What is a region, and how do you choose one?](#24-what-is-a-region-and-how-do-you-choose-one)
- [25: What is an embedding?](#25-what-is-an-embedding)
- [26: What is the Vertex AI Gen AI SDK's role in the Google Cloud client library family?](#26-what-is-the-vertex-ai-gen-ai-sdks-role-in-the-google-cloud-client-library-family)
- [27: What is the difference between a project and an organization in Google Cloud?](#27-what-is-the-difference-between-a-project-and-an-organization-in-google-cloud)
- [28: How do you enable the Vertex AI API for a project?](#28-how-do-you-enable-the-vertex-ai-api-for-a-project)
- [29: What is a billing account and why do you need one for Vertex AI?](#29-what-is-a-billing-account-and-why-do-you-need-one-for-vertex-ai)
- [30: What is the Gemini Developer API key used for in the Gen AI SDK?](#30-what-is-the-gemini-developer-api-key-used-for-in-the-gen-ai-sdk)
- [31: What does a 403 PERMISSION_DENIED error usually mean on Vertex AI?](#31-what-does-a-403-permission_denied-error-usually-mean-on-vertex-ai)
- [32: What does a 404 NOT_FOUND error on a model usually mean?](#32-what-does-a-404-not_found-error-on-a-model-usually-mean)
- [33: What is the default output format of a Gemini response?](#33-what-is-the-default-output-format-of-a-gemini-response)
- [34: How do you ask Gemini for JSON output?](#34-how-do-you-ask-gemini-for-json-output)
- [35: What is a multi-turn chat in the Gen AI SDK?](#35-what-is-a-multi-turn-chat-in-the-gen-ai-sdk)
- [36: What is Cloud Storage and why does Vertex AI use it?](#36-what-is-cloud-storage-and-why-does-vertex-ai-use-it)
- [37: What is BigQuery's role with Vertex AI?](#37-what-is-bigquerys-role-with-vertex-ai)
- [38: What is the difference between a model ID and a model version?](#38-what-is-the-difference-between-a-model-id-and-a-model-version)
- [39: What does the Gen AI SDK return when the model blocks a response?](#39-what-does-the-gen-ai-sdk-return-when-the-model-blocks-a-response)
- [40: What is the cost difference between Gemini Flash and Pro models?](#40-what-is-the-cost-difference-between-gemini-flash-and-pro-models)
- [41: What is an access token and how does the SDK use it?](#41-what-is-an-access-token-and-how-does-the-sdk-use-it)
- [42: How do you run the Gen AI SDK in a Cloud Run service?](#42-how-do-you-run-the-gen-ai-sdk-in-a-cloud-run-service)
- [43: What is the purpose of the location setting in Cloud Run deploys?](#43-what-is-the-purpose-of-the-location-setting-in-cloud-run-deploys)
- [44: What is a generative AI "grounding" feature in one sentence?](#44-what-is-a-generative-ai-grounding-feature-in-one-sentence)
- [45: What is a Google Cloud service agent?](#45-what-is-a-google-cloud-service-agent)
- [46: What is Google Cloud CLI used for in a Vertex AI workflow?](#46-what-is-google-cloud-cli-used-for-in-a-vertex-ai-workflow)
- [47: What does "pay as you go" mean for Gemini on Vertex AI?](#47-what-does-pay-as-you-go-mean-for-gemini-on-vertex-ai)
- [48: Why should you set maxOutputTokens?](#48-why-should-you-set-maxoutputtokens)
- [49: What is the purpose of the candidateCount setting?](#49-what-is-the-purpose-of-the-candidatecount-setting)
- [50: What is a common first step when a Vertex AI call fails in Node.js?](#50-what-is-a-common-first-step-when-a-vertex-ai-call-fails-in-nodejs)

### Moderate Questions (51-100)

- [51: How do you generate embeddings with the Gen AI SDK on Vertex AI?](#51-how-do-you-generate-embeddings-with-the-gen-ai-sdk-on-vertex-ai)
- [52: What is taskType in embeddings and why does it matter?](#52-what-is-tasktype-in-embeddings-and-why-does-it-matter)
- [53: How do you control the size of an embedding vector?](#53-how-do-you-control-the-size-of-an-embedding-vector)
- [54: How does Google Search grounding work with Gemini on Vertex AI?](#54-how-does-google-search-grounding-work-with-gemini-on-vertex-ai)
- [55: What is grounding with your own data on Vertex AI?](#55-what-is-grounding-with-your-own-data-on-vertex-ai)
- [56: How do you set up context caching with the Gen AI SDK?](#56-how-do-you-set-up-context-caching-with-the-gen-ai-sdk)
- [57: What is the difference between implicit and explicit caching?](#57-what-is-the-difference-between-implicit-and-explicit-caching)
- [58: When does context caching save money?](#58-when-does-context-caching-save-money)
- [59: How do you update or delete a context cache?](#59-how-do-you-update-or-delete-a-context-cache)
- [60: How do you run a batch prediction job with the Gen AI SDK?](#60-how-do-you-run-a-batch-prediction-job-with-the-gen-ai-sdk)
- [61: What are the main limits of a Vertex AI batch job?](#61-what-are-the-main-limits-of-a-vertex-ai-batch-job)
- [62: How does batch inference differ from online requests?](#62-how-does-batch-inference-differ-from-online-requests)
- [63: What batch limitations should you know about?](#63-what-batch-limitations-should-you-know-about)
- [64: How do you handle a 429 RESOURCE_EXHAUSTED error?](#64-how-do-you-handle-a-429-resource_exhausted-error)
- [65: What are quotas in Vertex AI?](#65-what-are-quotas-in-vertex-ai)
- [66: How do you check and request a higher quota?](#66-how-do-you-check-and-request-a-higher-quota)
- [67: What is Provisioned Throughput?](#67-what-is-provisioned-throughput)
- [68: When should you choose Provisioned Throughput over pay-as-you-go?](#68-when-should-you-choose-provisioned-throughput-over-pay-as-you-go)
- [69: How do you configure safety settings for a Gemini request?](#69-how-do-you-configure-safety-settings-for-a-gemini-request)
- [70: What are the harm categories in Gemini safety settings?](#70-what-are-the-harm-categories-in-gemini-safety-settings)
- [71: How do you detect that a response was blocked by safety filters?](#71-how-do-you-detect-that-a-response-was-blocked-by-safety-filters)
- [72: What is the global endpoint on Vertex AI?](#72-what-is-the-global-endpoint-on-vertex-ai)
- [73: How do you choose between the global endpoint and a regional endpoint?](#73-how-do-you-choose-between-the-global-endpoint-and-a-regional-endpoint)
- [74: How do you call Claude on Vertex AI from Node.js?](#74-how-do-you-call-claude-on-vertex-ai-from-nodejs)
- [75: How are open models such as Llama served on Vertex AI?](#75-how-are-open-models-such-as-llama-served-on-vertex-ai)
- [76: What is Vertex AI RAG Engine?](#76-what-is-vertex-ai-rag-engine)
- [77: What is Vector Search on Vertex AI?](#77-what-is-vector-search-on-vertex-ai)
- [78: What is Vertex AI Agent Engine?](#78-what-is-vertex-ai-agent-engine)
- [79: How do you pass a function result back to the model?](#79-how-do-you-pass-a-function-result-back-to-the-model)
- [80: How do you validate the arguments the model passes to a function?](#80-how-do-you-validate-the-arguments-the-model-passes-to-a-function)
- [81: How do you monitor Vertex AI usage and cost?](#81-how-do-you-monitor-vertex-ai-usage-and-cost)
- [82: How do you log Vertex AI requests and responses?](#82-how-do-you-log-vertex-ai-requests-and-responses)
- [83: How do you use Workload Identity Federation with Vertex AI?](#83-how-do-you-use-workload-identity-federation-with-vertex-ai)
- [84: How do you set a timeout on Gen AI SDK requests?](#84-how-do-you-set-a-timeout-on-gen-ai-sdk-requests)
- [85: Why would you choose Gemini Pro over Flash for a feature?](#85-why-would-you-choose-gemini-pro-over-flash-for-a-feature)
- [86: What is the thinking budget setting in Gemini models?](#86-what-is-the-thinking-budget-setting-in-gemini-models)
- [87: How do you count tokens before you send a request?](#87-how-do-you-count-tokens-before-you-send-a-request)
- [88: What is Model Armor?](#88-what-is-model-armor)
- [89: How do you keep personal data out of prompts?](#89-how-do-you-keep-personal-data-out-of-prompts)
- [90: How do you mock the Gen AI SDK in unit tests?](#90-how-do-you-mock-the-gen-ai-sdk-in-unit-tests)
- [91: How do you test prompts before you ship them?](#91-how-do-you-test-prompts-before-you-ship-them)
- [92: How do you stream Gemini output to a browser?](#92-how-do-you-stream-gemini-output-to-a-browser)
- [93: How do you handle a request that is too large for the model?](#93-how-do-you-handle-a-request-that-is-too-large-for-the-model)
- [94: What is the difference between a 400 and a 429 error?](#94-what-is-the-difference-between-a-400-and-a-429-error)
- [95: How do you pin a model version in production?](#95-how-do-you-pin-a-model-version-in-production)
- [96: What does Google do with the data you send to Vertex AI?](#96-what-does-google-do-with-the-data-you-send-to-vertex-ai)
- [97: How do you connect a Node.js app to Vertex AI privately?](#97-how-do-you-connect-a-nodejs-app-to-vertex-ai-privately)
- [98: How do you store batch outputs safely?](#98-how-do-you-store-batch-outputs-safely)
- [99: How do you migrate from the older Vertex AI generative modules to the Gen AI SDK?](#99-how-do-you-migrate-from-the-older-vertex-ai-generative-modules-to-the-gen-ai-sdk)
- [100: How do you pick between a notebook prototype and a production Vertex AI setup?](#100-how-do-you-pick-between-a-notebook-prototype-and-a-production-vertex-ai-setup)

### Advanced Questions (101-150)

- [101: How would you design a Gemini feature that fails over between regions?](#101-how-would-you-design-a-gemini-feature-that-fails-over-between-regions)
- [102: How would you reduce cost for a RAG app that sends the same long system prompt on every call?](#102-how-would-you-reduce-cost-for-a-rag-app-that-sends-the-same-long-system-prompt-on-every-call)
- [103: How does the Vertex AI cost model break down?](#103-how-does-the-vertex-ai-cost-model-break-down)
- [104: How do you size a Provisioned Throughput purchase?](#104-how-do-you-size-a-provisioned-throughput-purchase)
- [105: How would you design a batch pipeline that survives partial failures?](#105-how-would-you-design-a-batch-pipeline-that-survives-partial-failures)
- [106: How do you cancel a streaming response when the user leaves the page?](#106-how-do-you-cancel-a-streaming-response-when-the-user-leaves-the-page)
- [107: What does VPC Service Controls protect against in Vertex AI?](#107-what-does-vpc-service-controls-protect-against-in-vertex-ai)
- [108: How do customer-managed encryption keys (CMEK) apply to Vertex AI?](#108-how-do-customer-managed-encryption-keys-cmek-apply-to-vertex-ai)
- [109: How do you enforce data residency with Vertex AI?](#109-how-do-you-enforce-data-residency-with-vertex-ai)
- [110: How would you replace long-lived service account keys in a multi-cloud app?](#110-how-would-you-replace-long-lived-service-account-keys-in-a-multi-cloud-app)
- [111: How do you split IAM for batch and online workloads?](#111-how-do-you-split-iam-for-batch-and-online-workloads)
- [112: How do you defend a Gemini agent against prompt injection?](#112-how-do-you-defend-a-gemini-agent-against-prompt-injection)
- [113: How would you design an evaluation pipeline for a Vertex AI feature?](#113-how-would-you-design-an-evaluation-pipeline-for-a-vertex-ai-feature)
- [114: How do you choose between Vector Search and a database extension such as pgvector?](#114-how-do-you-choose-between-vector-search-and-a-database-extension-such-as-pgvector)
- [115: What are the trade-offs between RAG Engine and a self-built retrieval pipeline?](#115-what-are-the-trade-offs-between-rag-engine-and-a-self-built-retrieval-pipeline)
- [116: How do you reduce time to first token for a Gemini feature?](#116-how-do-you-reduce-time-to-first-token-for-a-gemini-feature)
- [117: How do you plan quota across several projects and teams?](#117-how-do-you-plan-quota-across-several-projects-and-teams)
- [118: What fallback strategy would you use when a model returns repeated 429 errors?](#118-what-fallback-strategy-would-you-use-when-a-model-returns-repeated-429-errors)
- [119: How should you handle a model retirement announced by Google?](#119-how-should-you-handle-a-model-retirement-announced-by-google)
- [120: How do you present grounding citations correctly in a UI?](#120-how-do-you-present-grounding-citations-correctly-in-a-ui)
- [121: How do you validate structured output from Gemini before you use it?](#121-how-do-you-validate-structured-output-from-gemini-before-you-use-it)
- [122: How would you limit the damage from a function-calling mistake?](#122-how-would-you-limit-the-damage-from-a-function-calling-mistake)
- [123: How do you decide between a long context window and RAG?](#123-how-do-you-decide-between-a-long-context-window-and-rag)
- [124: How would you add tracing to a Vertex AI call path?](#124-how-would-you-add-tracing-to-a-vertex-ai-call-path)
- [125: How do you write reliable tests for code that calls Vertex AI?](#125-how-do-you-write-reliable-tests-for-code-that-calls-vertex-ai)
- [126: How are context caches scoped in Vertex AI?](#126-how-are-context-caches-scoped-in-vertex-ai)
- [127: How do you keep a cache in sync when the source document changes?](#127-how-do-you-keep-a-cache-in-sync-when-the-source-document-changes)
- [128: How do you find the break-even point between batch and online calls?](#128-how-do-you-find-the-break-even-point-between-batch-and-online-calls)
- [129: What should you check before running Claude on Vertex AI in production?](#129-what-should-you-check-before-running-claude-on-vertex-ai-in-production)
- [130: What changes when you move an app from the Gemini Developer API to Vertex AI?](#130-what-changes-when-you-move-an-app-from-the-gemini-developer-api-to-vertex-ai)
- [131: How do you handle a model that is retired while your app is live?](#131-how-do-you-handle-a-model-that-is-retired-while-your-app-is-live)
- [132: How would you handle requests that overflow Provisioned Throughput?](#132-how-would-you-handle-requests-that-overflow-provisioned-throughput)
- [133: What security checks apply to a Cloud Storage bucket used as batch input?](#133-what-security-checks-apply-to-a-cloud-storage-bucket-used-as-batch-input)
- [134: How do data locality and egress affect a multi-region design?](#134-how-do-data-locality-and-egress-affect-a-multi-region-design)
- [135: How would you wrap the Gen AI SDK in a reusable Node.js service?](#135-how-would-you-wrap-the-gen-ai-sdk-in-a-reusable-nodejs-service)
- [136: How do you enforce a per-request token budget?](#136-how-do-you-enforce-a-per-request-token-budget)
- [137: When would you use grounding instead of a custom retrieval tool?](#137-when-would-you-use-grounding-instead-of-a-custom-retrieval-tool)
- [138: How do you manage session state in an agent deployed to Agent Engine?](#138-how-do-you-manage-session-state-in-an-agent-deployed-to-agent-engine)
- [139: Should you run an agent on Agent Engine or on Cloud Run?](#139-should-you-run-an-agent-on-agent-engine-or-on-cloud-run)
- [140: How do you enforce rate limits per tenant in front of Vertex AI?](#140-how-do-you-enforce-rate-limits-per-tenant-in-front-of-vertex-ai)
- [141: How do you measure the quality of retrieval in a RAG system?](#141-how-do-you-measure-the-quality-of-retrieval-in-a-rag-system)
- [142: What can go wrong with cache prefix matching?](#142-what-can-go-wrong-with-cache-prefix-matching)
- [143: How do you audit who called Vertex AI and when?](#143-how-do-you-audit-who-called-vertex-ai-and-when)
- [144: How do you handle personal data that the model writes into batch outputs?](#144-how-do-you-handle-personal-data-that-the-model-writes-into-batch-outputs)
- [145: How do you test a regional failover plan before an outage?](#145-how-do-you-test-a-regional-failover-plan-before-an-outage)
- [146: How do you detect quality drift when a model changes under a stable alias?](#146-how-do-you-detect-quality-drift-when-a-model-changes-under-a-stable-alias)
- [147: How do you control concurrency for a mixed batch and online workload?](#147-how-do-you-control-concurrency-for-a-mixed-batch-and-online-workload)
- [148: When would you call the REST API directly instead of using the Gen AI SDK?](#148-when-would-you-call-the-rest-api-directly-instead-of-using-the-gen-ai-sdk)
- [149: A production Vertex AI feature suddenly responds slowly. How do you diagnose it?](#149-a-production-vertex-ai-feature-suddenly-responds-slowly-how-do-you-diagnose-it)
- [150: How would you design a customer support assistant on Vertex AI?](#150-how-would-you-design-a-customer-support-assistant-on-vertex-ai)

---

# Easy Questions (1-50)

## 1: What is Google Vertex AI?

Vertex AI is Google Cloud's managed AI platform. It gives you access to Gemini models and other publisher models through a Google Cloud project, and it adds enterprise features such as IAM, regional endpoints, audit logs and private networking. You pay for what you use, and you manage access with the same tools you use for other Google Cloud services.

## 2: How is Vertex AI different from the Gemini Developer API?

Both serve Gemini models, but they are separate products. The Gemini Developer API uses an API key and is aimed at quick prototyping and individual developers. Vertex AI uses Google Cloud credentials (ADC or service accounts), runs inside a project and region, and supports enterprise controls like VPC Service Controls, customer-managed encryption keys and Model Garden.

## 3: What do you install to call Gemini on Vertex AI from Node.js?

Install the Google Gen AI SDK with npm. It is the package that supports Vertex AI for the current Gemini API surface.

```bash
npm install @google/genai
```

## 4: How do you create a Gen AI SDK client for Vertex AI?

Pass `vertexai: true`, the project ID and the location to the `GoogleGenAI` constructor. Without `vertexai: true`, the client talks to the Gemini Developer API instead.

```javascript
import { GoogleGenAI } from "@google/genai";

const ai = new GoogleGenAI({
  vertexai: true,
  project: process.env.GOOGLE_CLOUD_PROJECT,
  location: process.env.GOOGLE_CLOUD_LOCATION,
});
```

## 5: What does the location option control?

The location is the Google Cloud region, such as `us-central1` or `europe-west4`, or the special value `global`. It decides where your requests are processed and which models and features are available. Some models and features exist only in certain regions, so a model that works in one location can return a not found error in another.

## 6: How do you generate text with the Gen AI SDK on Vertex AI?

Call `ai.models.generateContent` with a model ID and the contents. The text of the answer is on `response.text`.

```javascript
const response = await ai.models.generateContent({
  model: process.env.GEMINI_MODEL, // a Gemini model ID from your project
  contents: "Explain what a region is in Google Cloud in two sentences.",
});

console.log(response.text);
```

## 7: What is a Google Cloud project ID and why does Vertex AI need it?

The project ID is the unique name of the Google Cloud project that owns the resources. Vertex AI uses it for billing, quota, IAM checks and audit logs. Every request is counted against the quota of the project it targets.

## 8: What are Application Default Credentials (ADC)?

ADC is the way Google client libraries find credentials without you passing them in code. The SDK checks the `GOOGLE_APPLICATION_CREDENTIALS` variable, then the credentials from `gcloud`, then the attached service account on Google Cloud runtimes such as Cloud Run or GKE. This means the same code works on a laptop and in production.

## 9: How do you set up ADC on a developer laptop?

Log in with the gcloud CLI. This stores a user credential that the SDK picks up automatically.

```bash
gcloud auth application-default login
gcloud config set project my-project-id
```

## 10: What is a service account?

A service account is an identity for an application or workload instead of a human user. You give it IAM roles, and the application runs as that identity. In production you attach a service account to the compute resource, so you do not need to store a key file.

## 11: Which IAM role lets a service account call Gemini models on Vertex AI?

The `Vertex AI User` role (`roles/aiplatform.user`) gives permission to run predictions and use the models. Grant the smallest role that works, and keep admin roles for people who manage the project.

## 12: What is Model Garden?

Model Garden is the catalog of models in Vertex AI. It includes Google's own Gemini models and open or partner models from other publishers, such as Anthropic's Claude and Meta's Llama. Each model has a model card that shows the enablement status, the supported regions and the pricing.

## 13: What is Vertex AI Studio?

Vertex AI Studio is a console where you test prompts, compare models and tune settings such as temperature before you write code. It is useful for prototyping, and you can copy the code it generates into your app.

## 14: How do you stream a response from Gemini on Vertex AI?

Use `generateContentStream`. It returns an async iterable, so you can print or forward each chunk as it arrives. This reduces the time to first visible text.

```javascript
const stream = await ai.models.generateContentStream({
  model: process.env.GEMINI_MODEL,
  contents: "Write a short poem about the sea.",
});

for await (const chunk of stream) {
  process.stdout.write(chunk.text ?? "");
}
```

## 15: What is a system instruction?

A system instruction is text that sets the role, rules and tone for the model. It is sent with each request and is kept separate from the user message. You pass it in the `config` object.

```javascript
const response = await ai.models.generateContent({
  model: process.env.GEMINI_MODEL,
  contents: "How do I reset my password?",
  config: {
    systemInstruction:
      "You are a support agent for an online store. Answer in short steps.",
  },
});
```

## 16: What is a token and why does it matter on Vertex AI?

A token is a small piece of text, roughly three or four characters of English. Models read and write tokens, and pricing, context limits and quotas are all measured in tokens. Long prompts and long answers cost more and use more of the quota.

## 17: What is a context window?

The context window is the maximum number of tokens a model can take in one request, including the prompt, the history and the output. Gemini models have very large context windows, but larger prompts still cost more and respond more slowly.

## 18: How do you send an image stored in Cloud Storage to Gemini?

Use a `fileData` part with a `gs://` URI and a MIME type. This avoids sending the bytes in your request.

```javascript
const response = await ai.models.generateContent({
  model: process.env.GEMINI_MODEL,
  contents: [
    { text: "Describe the image in one sentence." },
    {
      fileData: {
        fileUri: "gs://my-bucket/photos/cat.jpg",
        mimeType: "image/jpeg",
      },
    },
  ],
});
```

## 19: How do you send a small image inline instead of from Cloud Storage?

Read the file, encode it as base64 and send it as an `inlineData` part. Inline data is simple, but the whole file is sent on every request, so use it only for small images.

```javascript
import { readFile } from "node:fs/promises";

const bytes = await readFile("./receipt.png");
const response = await ai.models.generateContent({
  model: process.env.GEMINI_MODEL,
  contents: [
    { text: "Extract the total amount from this receipt." },
    { inlineData: { data: bytes.toString("base64"), mimeType: "image/png" } },
  ],
});
```

## 20: How can you configure the SDK with environment variables?

The SDK reads the Vertex flag and the Google Cloud settings from the environment. Setting `GOOGLE_GENAI_USE_VERTEXAI=true`, `GOOGLE_CLOUD_PROJECT` and `GOOGLE_CLOUD_LOCATION` lets you create the client with no arguments. This keeps secrets and environment details out of the code.

## 21: How do you read token usage from a response?

The response includes a `usageMetadata` object with the counts of prompt, candidate and total tokens. Log these values to track cost per feature or per user.

```javascript
const { promptTokenCount, candidatesTokenCount, totalTokenCount } =
  response.usageMetadata;
console.log({ promptTokenCount, candidatesTokenCount, totalTokenCount });
```

## 22: What do temperature and topP control?

Temperature controls how random the output is. Lower values give more predictable answers, and higher values give more varied ones. `topP` limits sampling to the most likely tokens whose probabilities add up to that value. Change one of them at a time when you tune a feature.

```javascript
config: { temperature: 0.2, topP: 0.9, maxOutputTokens: 512 }
```

## 23: What is function calling in Gemini on Vertex AI?

Function calling lets the model ask your application to run a function. You describe the functions with a schema, the model returns a function call with arguments, and your code runs the function and sends back the result. The model never runs the code itself.

## 24: What is a region, and how do you choose one?

A region is a geographic location where Google runs the infrastructure, such as `us-central1`. Pick a region close to your users to reduce latency, and pick one that meets your data residency rules. Check that the model you need is available in that region.

## 25: What is an embedding?

An embedding is a list of numbers that represents the meaning of a piece of text. Texts with similar meaning have vectors that are close to each other. Embeddings are the basis of semantic search and retrieval-augmented generation (RAG).

## 26: What is the Vertex AI Gen AI SDK's role in the Google Cloud client library family?

The Gen AI SDK is a single client for Gemini and related Google models. It replaces the generative modules of the older Vertex AI SDK, and it lets the same code target either Vertex AI or the Gemini Developer API by changing the constructor options.

## 27: What is the difference between a project and an organization in Google Cloud?

An organization is the root node of a company's Google Cloud resources, and it holds folders and projects. A project is where resources live and where billing, quota and APIs are enabled. Org policies set rules for all projects under an organization.

## 28: How do you enable the Vertex AI API for a project?

Enable the API in the Google Cloud console or with the gcloud CLI. It must be enabled before any request works, and it is enabled per project.

```bash
gcloud services enable aiplatform.googleapis.com --project my-project-id
```

## 29: What is a billing account and why do you need one for Vertex AI?

A billing account pays for the usage of one or more projects. Vertex AI models are paid services, so a project must be linked to an active billing account before you can use paid models in production.

## 30: What is the Gemini Developer API key used for in the Gen AI SDK?

On the Gemini Developer API, you pass an `apiKey` to the constructor. Vertex AI usually uses ADC instead, but Vertex also offers express mode with API keys for quick tests. Keep API keys out of client-side code and source control.

## 31: What does a 403 PERMISSION_DENIED error usually mean on Vertex AI?

The caller is authenticated but lacks the IAM permission for the action, or the API is not enabled on the project. Check the identity the code runs as, the roles on the project and whether `aiplatform.googleapis.com` is enabled.

## 32: What does a 404 NOT_FOUND error on a model usually mean?

The model ID is wrong, the model is not enabled in the project, or it is not offered in the location you used. Try the model in another region or check the model card in Model Garden.

## 33: What is the default output format of a Gemini response?

By default, the response is plain text in `response.text`. You can ask for JSON by setting the response MIME type, and you can also set a schema so the output has a known shape.

## 34: How do you ask Gemini for JSON output?

Set `responseMimeType` to `application/json` in the config. Then parse `response.text` as JSON. Use a schema when you need strict fields.

```javascript
const response = await ai.models.generateContent({
  model: process.env.GEMINI_MODEL,
  contents: 'List three colors as JSON with a "colors" array.',
  config: { responseMimeType: "application/json" },
});

const data = JSON.parse(response.text);
```

## 35: What is a multi-turn chat in the Gen AI SDK?

A multi-turn chat keeps the earlier messages and sends them with each new request, so the model remembers the conversation. The SDK offers a chat helper, and you can also manage the history yourself by sending the full list of contents.

## 36: What is Cloud Storage and why does Vertex AI use it?

Cloud Storage is Google Cloud's object storage. Vertex AI reads images, documents and batch inputs from buckets, and it writes batch outputs to buckets. Use the `gs://` URI format to refer to objects.

## 37: What is BigQuery's role with Vertex AI?

BigQuery can hold the data that you send to models or receive outputs from them. Vertex AI batch jobs can read input from BigQuery tables and write results back, and BigQuery ML can call Gemini models directly with SQL.

## 38: What is the difference between a model ID and a model version?

A model ID names a model family or a specific release, for example a Gemini Flash model. A version or a stable suffix pins a release so the behavior does not change under you. Pinned versions help with regression testing, but they may be retired on a fixed schedule.

## 39: What does the Gen AI SDK return when the model blocks a response?

The response may have no text, and the candidate has a `finishReason` such as SAFETY. Check the `promptFeedback` for a `blockReason` when the prompt itself was blocked. Handle these cases in code instead of assuming the text is always present.

## 40: What is the cost difference between Gemini Flash and Pro models?

Pro models are larger and more capable, and they cost more per token. Flash models are faster and cheaper, and they are good for high-volume tasks like classification and summarization. Test both on your own data before you pick one.

## 41: What is an access token and how does the SDK use it?

An access token is a short-lived credential that Google Cloud APIs accept. The SDK gets one from ADC, adds it to each request in the Authorization header and refreshes it when it expires. You do not handle it yourself.

## 42: How do you run the Gen AI SDK in a Cloud Run service?

Deploy the service with a service account that has the Vertex AI User role. The SDK then uses the attached identity through ADC, so you only need to set the project, the location and the Vertex flag as environment variables.

## 43: What is the purpose of the location setting in Cloud Run deploys?

The location setting in your code controls where the model runs. It does not have to match the region of the Cloud Run service, but matching them can reduce latency. Pick the Vertex location based on the model and data rules.

## 44: What is a generative AI "grounding" feature in one sentence?

Grounding connects the model answer to outside sources, such as Google Search or your own data, so the answer can cite where the facts came from. It reduces made-up facts when the source material is current or private.

## 45: What is a Google Cloud service agent?

A service agent is a Google-managed service account that runs on behalf of a Google service in your project. Vertex AI may create service agents when you enable features, and you should grant them roles only as the docs describe.

## 46: What is Google Cloud CLI used for in a Vertex AI workflow?

The gcloud CLI enables APIs, logs in with ADC, checks quotas and manages service accounts and IAM bindings. Many Vertex AI operations are also available in the console, but the CLI is easier to script in CI.

## 47: What does "pay as you go" mean for Gemini on Vertex AI?

You pay for the tokens and features you use, without a fixed commitment. This is the default billing model. It suits variable traffic, while provisioned throughput suits steady, high-volume traffic.

## 48: Why should you set maxOutputTokens?

Setting a maximum output size limits cost and response time, and it stops a runaway answer. It does not make the model shorter by itself, so you should also ask for a short answer in the prompt.

## 49: What is the purpose of the candidateCount setting?

The `candidateCount` option asks the model for several candidate answers. Most Gemini models return one candidate, so check the model docs before you rely on more than one. Extra candidates cost more tokens.

## 50: What is a common first step when a Vertex AI call fails in Node.js?

Log the error's status and message, then check the project ID, location, the model ID and whether ADC is set up. Most first-time failures come from the wrong region, a missing role or an API that is not enabled.

# Moderate Questions (51-100)

## 51: How do you generate embeddings with the Gen AI SDK on Vertex AI?

Call `ai.models.embedContent` with an embedding model ID and an array of inputs. Each result holds a vector in `embeddings[i].values`. Batch several inputs in one call to reduce request overhead.

```javascript
const result = await ai.models.embedContent({
  model: process.env.EMBEDDING_MODEL, // an embedding model ID from your project
  contents: ["How do I reset my password?", "Refund policy for annual plans"],
});

const vectors = result.embeddings.map((e) => e.values);
```

## 52: What is taskType in embeddings and why does it matter?

The `taskType` setting tells the model what the embedding will be used for, such as retrieval of documents for a query or a classification task. Use the same task type on both sides of a search, and match the task to your use case, because the vectors are tuned for it.

## 53: How do you control the size of an embedding vector?

Some embedding models accept an output dimensionality setting that shortens the vector. Smaller vectors use less storage and make search faster, but they can lose some accuracy. Check the model docs for the supported sizes.

```javascript
const result = await ai.models.embedContent({
  model: process.env.EMBEDDING_MODEL,
  contents: "Shipping times for Europe",
  config: { outputDimensionality: 768 },
});
```

## 54: How does Google Search grounding work with Gemini on Vertex AI?

Add a `googleSearch` tool to the request. The model searches the web, writes the answer and returns `groundingMetadata` with the sources and the text spans they support. Show the citations in the UI, and check the Google terms for how you can display search results.

```javascript
const response = await ai.models.generateContent({
  model: process.env.GEMINI_MODEL,
  contents: "What changed in the latest Node.js LTS release?",
  config: { tools: [{ googleSearch: {} }] },
});

const sources = response.candidates[0].groundingMetadata?.groundingChunks ?? [];
```

## 55: What is grounding with your own data on Vertex AI?

It connects the model to your documents through a Vertex AI retrieval source, such as a Vertex AI Search data store. The model retrieves relevant passages at query time and uses them in the answer. The answer is more current and more specific than what the model learned in training.

## 56: How do you set up context caching with the Gen AI SDK?

Create a cache with the content you reuse, such as a long document or a system prompt, and set a time to live (TTL). Then send requests that point to the cache name. This avoids paying full input cost for the same prefix on every call.

```javascript
const cache = await ai.caches.create({
  model: process.env.GEMINI_MODEL,
  config: {
    contents: [{ role: "user", parts: [{ text: longProductManual }] }],
    systemInstruction: "Answer questions about the manual only.",
    ttl: "3600s",
  },
});

const response = await ai.models.generateContent({
  model: process.env.GEMINI_MODEL,
  contents: "How do I replace the filter?",
  config: { cachedContent: cache.name },
});
```

## 57: What is the difference between implicit and explicit caching?

Implicit caching happens automatically on supported models. When requests share a long prefix, Google may reuse the cached tokens and give you a discount without any code change. Explicit caching is the cache you create yourself, with a TTL and a name you control, so you can guarantee reuse.

## 58: When does context caching save money?

Caching pays off when a large context is reused many times within the cache lifetime, such as a big document used in many questions. A cache has a storage cost per hour, so a cache that is used once or twice can cost more than it saves. Measure the hit rate before you rely on it.

## 59: How do you update or delete a context cache?

Use the cache methods to update the TTL or delete the cache when you no longer need it. Delete caches you created on purpose, because they keep billing until they expire.

```javascript
await ai.caches.delete({ name: cache.name });
```

## 60: How do you run a batch prediction job with the Gen AI SDK?

Create a batch job with a Cloud Storage input and a Cloud Storage output location. The job runs asynchronously, so you poll its state or wait for the output to appear. Batch jobs are good for large offline work such as classifying a whole dataset.

```javascript
const job = await ai.batches.create({
  model: process.env.GEMINI_MODEL,
  src: "gs://my-bucket/inputs/requests.jsonl",
  config: { dest: "gs://my-bucket/outputs/" },
});

console.log(job.name, job.state);
```

## 61: What are the main limits of a Vertex AI batch job?

The documented limits include a 1 GB size for each Cloud Storage input file and up to 200,000 requests in one job. The service targets a 24-hour turnaround, and jobs that are still incomplete after that are cancelled. Check the current docs for your model, because limits change.

## 62: How does batch inference differ from online requests?

Batch inference is asynchronous and usually costs less per token. Online requests return right away and count against your live quota. Use batch for work that can wait, and online calls for user-facing features.

## 63: What batch limitations should you know about?

Batch inference does not support Provisioned Throughput, RAG, or explicit caching. The global endpoint works for base models but not for tuned models, and it does not satisfy data residency needs. Plan the job around these limits before you start it.

## 64: How do you handle a 429 RESOURCE_EXHAUSTED error?

Retry with exponential backoff and jitter, and cap the number of attempts. Keep the request count under your quota with a queue or a rate limiter. Do not retry in a tight loop, because that makes the quota problem worse.

```javascript
async function withRetry(fn, attempts = 5) {
  for (let i = 0; i < attempts; i++) {
    try {
      return await fn();
    } catch (err) {
      if (i === attempts - 1 || err.status !== 429) throw err;
      const delay = 2 ** i * 500 + Math.random() * 250;
      await new Promise((r) => setTimeout(r, delay));
    }
  }
}
```

## 65: What are quotas in Vertex AI?

Quotas limit how many requests and tokens a project can use for a given model in a given region. The main ones are requests per minute and tokens per minute. Each project, region and model pair has its own quota, so check the quota page for the exact pair you call.

## 66: How do you check and request a higher quota?

Open the Quotas page in the Google Cloud console and filter by the Vertex AI service, the model and the region. Select the quota and request an increase with a reason. Increases are not instant, so request them before a launch.

## 67: What is Provisioned Throughput?

Provisioned Throughput is reserved model capacity that you pay for at a fixed rate, measured in throughput units. It gives steady latency and predictable cost for high, constant traffic. Requests that exceed the reserved capacity can fall back to pay-as-you-go, depending on your setup.

## 68: When should you choose Provisioned Throughput over pay-as-you-go?

Choose it when your traffic is high and steady, so you use the reserved capacity most of the time. If traffic is spiky or small, pay-as-you-go is cheaper. Compare the monthly fixed cost with your actual token spend before you commit.

## 69: How do you configure safety settings for a Gemini request?

Pass a `safetySettings` list in the config. Each entry names a harm category and a block threshold. Choose thresholds based on your product and your users, and test them with real traffic.

```javascript
config: {
  safetySettings: [
    {
      category: 'HARM_CATEGORY_DANGEROUS_CONTENT',
      threshold: 'BLOCK_MEDIUM_AND_ABOVE',
    },
  ],
}
```

## 70: What are the harm categories in Gemini safety settings?

The main categories are harassment, hate speech, sexually explicit content and dangerous content. Each one has its own threshold, so you can allow more in one category and less in another. The exact names are in the Vertex AI safety docs.

## 71: How do you detect that a response was blocked by safety filters?

Check `promptFeedback.blockReason` for a blocked prompt, and check `finishReason` on the candidate for a blocked answer. A blocked response may have no text, so handle that case and show a fallback message to the user.

## 72: What is the global endpoint on Vertex AI?

Setting `location: 'global'` lets Vertex AI route requests to any region that has capacity. This can raise availability for supported models. The trade-off is that you cannot control which region processes the request, so it does not meet data residency needs.

## 73: How do you choose between the global endpoint and a regional endpoint?

Use the global endpoint for supported models when availability matters more than where the data is processed. Use a regional endpoint when you have residency, compliance or latency requirements. Some features, such as caching or tuned models, may only work on a regional endpoint.

## 74: How do you call Claude on Vertex AI from Node.js?

Claude on Vertex AI is served through Model Garden. Anthropic's Vertex SDK, `@anthropic-ai/vertex-sdk`, creates a client with a project ID and a region, and it uses ADC. You must enable the Claude model for the project first, and check the model card for regional availability.

```javascript
import { AnthropicVertex } from "@anthropic-ai/vertex-sdk";

const client = new AnthropicVertex({
  projectId: process.env.GOOGLE_CLOUD_PROJECT,
  region: process.env.GOOGLE_CLOUD_LOCATION,
});
```

## 75: How are open models such as Llama served on Vertex AI?

Open models from Model Garden are deployed as managed endpoints or served as managed APIs, depending on the model. Some offer an OpenAI-compatible chat interface. Check the model card for the endpoint type, the pricing model and the regions.

## 76: What is Vertex AI RAG Engine?

RAG Engine is a managed retrieval layer. You create a corpus, import files from Cloud Storage or other sources, and the service chunks, embeds and indexes them. At query time, the model gets the relevant passages through a retrieval tool.

## 77: What is Vector Search on Vertex AI?

Vector Search, formerly known as Matching Engine, is a managed approximate nearest neighbor index. You build an index from your embeddings, deploy it to an endpoint and query it for the closest vectors. It is built for large-scale similarity search.

## 78: What is Vertex AI Agent Engine?

Agent Engine is a managed runtime for AI agents. You deploy an agent built with the Agent Development Kit (ADK) or a similar framework, and Google runs the hosting, scaling and session handling. It removes the need to run your own agent servers.

## 79: How do you pass a function result back to the model?

After the model returns a function call, run the function and send a `functionResponse` part with the same name and the result. The model then uses that result to write its final answer.

## 80: How do you validate the arguments the model passes to a function?

Never trust the arguments blindly. Validate them with a schema library such as Zod or Ajv before you run the function, and reject calls that are out of range or not allowed for the user. The model can make mistakes, so treat its output as input from an untrusted source.

## 81: How do you monitor Vertex AI usage and cost?

Use Cloud Monitoring for request counts, latency and errors, and set alerts for quota use. Export billing data to BigQuery for cost analysis by project, model and label. Add labels to your jobs so you can split costs by feature.

## 82: How do you log Vertex AI requests and responses?

Model Garden and Vertex AI offer request and response logging that you can enable in the project. Cloud Logging stores the logs, and you can also log token counts and latency in your own app. Redact personal data before you write logs.

## 83: How do you use Workload Identity Federation with Vertex AI?

Workload Identity Federation lets an external identity, such as a GitHub Actions job or an AWS role, exchange its token for short-lived Google credentials. The SDK then uses those credentials through ADC. This avoids long-lived service account key files.

## 84: How do you set a timeout on Gen AI SDK requests?

Use the `httpOptions` setting in the constructor or the request config to set a timeout. Set it to a value that matches your product's response budget, and handle the timeout error in your code.

## 85: Why would you choose Gemini Pro over Flash for a feature?

Pro models give better answers on hard reasoning, long documents and complex code. Flash models are faster and cheaper, and they work well for most extraction and chat tasks. Run an evaluation on your real data and pick the cheapest model that meets your quality target.

## 86: What is the thinking budget setting in Gemini models?

On models that support thinking, you can set a thinking budget that limits how many tokens the model spends on reasoning before it answers. A higher budget can improve hard tasks, but it adds latency and cost. Set it per feature.

## 87: How do you count tokens before you send a request?

Call `ai.models.countTokens` with the same contents you plan to send. Use the count to enforce a budget, trim long inputs or choose a cheaper model before you pay for the call.

```javascript
const { totalTokens } = await ai.models.countTokens({
  model: process.env.GEMINI_MODEL,
  contents: longText,
});

if (totalTokens > 100000) {
  throw new Error("Input is too long for this feature");
}
```

## 88: What is Model Armor?

Model Armor is a Google Cloud service that screens prompts and responses for risks such as prompt injection, harmful content and sensitive data. You apply it with a template in front of your model calls. It adds a layer on top of the built-in safety settings.

## 89: How do you keep personal data out of prompts?

Detect and redact personal data before you send the text. Sensitive Data Protection (formerly Cloud DLP) can find and mask names, emails and card numbers. Keep only the fields the model needs.

## 90: How do you mock the Gen AI SDK in unit tests?

Put the call behind a small wrapper function, then stub the wrapper in your tests. Return fixed responses that match the shape of `response.text` and `usageMetadata`. Keep a few live tests in a separate suite that runs on demand.

```javascript
export async function summarize(client, text) {
  const res = await client.models.generateContent({
    model: process.env.GEMINI_MODEL,
    contents: `Summarize: ${text}`,
  });
  return res.text;
}
```

## 91: How do you test prompts before you ship them?

Build a dataset of real inputs with expected outputs or scoring rules. Run the prompt against the dataset on every change, and compare the scores with the last version. Vertex AI also offers evaluation tools for this.

## 92: How do you stream Gemini output to a browser?

Open a server-sent events (SSE) or chunked HTTP response from your Node.js server, then write each chunk from `generateContentStream` as it arrives. The browser reads the stream and updates the page. Close the upstream stream when the client disconnects.

## 93: How do you handle a request that is too large for the model?

Check the token count first, then truncate, summarize or split the input into smaller parts. For documents, use retrieval so only the relevant passages are sent. Return a clear error to the user when the input is still too large.

## 94: What is the difference between a 400 and a 429 error?

A 400 INVALID_ARGUMENT error means the request is malformed, such as a bad field or an unsupported MIME type. Fix the request and do not retry. A 429 RESOURCE_EXHAUSTED error means you hit a quota, and the request may work later, so retry with backoff.

## 95: How do you pin a model version in production?

Use the full versioned model ID rather than a general alias. This stops your output from changing when Google updates the alias. Track the retirement date in the deprecation docs, and plan the move to a newer model before it expires.

## 96: What does Google do with the data you send to Vertex AI?

Under the Google Cloud terms, customer prompts and responses are not used to train Google's models without permission. Check the current data governance terms for your contract and region before you send sensitive data.

## 97: How do you connect a Node.js app to Vertex AI privately?

Use Private Service Connect to reach Google APIs through a private IP in your VPC network. Pair it with a private DNS zone so the SDK hostnames resolve to that address. This keeps traffic off the public internet.

## 98: How do you store batch outputs safely?

Write outputs to a dedicated bucket with uniform bucket-level access, a narrow IAM policy and a lifecycle rule that deletes old files. Encrypt the bucket with a customer-managed key if your rules require it.

## 99: How do you migrate from the older Vertex AI generative modules to the Gen AI SDK?

The older modules, such as `vertexai.generative_models`, were deprecated on June 24, 2025, and their removal was scheduled for June 24, 2026. Replace those imports with `@google/genai` and move each call to `ai.models.generateContent`. Update the response reads, since `response.text` and `usageMetadata` are the new shapes.

```javascript
// Before (older module, removed on schedule in 2026)
// const model = vertexAI.getGenerativeModel({ model: 'gemini-2.0-flash' });

// After
const response = await ai.models.generateContent({
  model: process.env.GEMINI_MODEL,
  contents: "Hello",
});
```

## 100: How do you pick between a notebook prototype and a production Vertex AI setup?

A notebook is fine for trying prompts, but production needs a service account, pinned model versions, quota planning, retries, logging and alerts. Move the working prompt into a tested service, and put the config in environment variables so you can deploy the same code to each environment.

# Advanced Questions (101-150)

## 101: How would you design a Gemini feature that fails over between regions?

Keep the region as configuration, and create one client per region. On a 429 or a 5xx error, retry in the same region first, then send the request to a second region that serves the same model. Record which region answered, because results and latency can differ, and make sure the data rules allow the fallback region.

## 102: How would you reduce cost for a RAG app that sends the same long system prompt on every call?

Put the stable part first in the prompt so the prefix is the same across calls, which helps implicit caching. For a large, reused context, create an explicit cache with a TTL that matches the traffic pattern. Measure the cache hit rate and the storage cost, and drop the cache when the hit rate is low.

## 103: How does the Vertex AI cost model break down?

The bill has input tokens, output tokens, cache storage and cache reads, batch discounts, grounding fees, and any fixed Provisioned Throughput charges. Output tokens usually cost more than input tokens. Build a cost model per feature with these terms, and tag your requests so you can see the split.

## 104: How do you size a Provisioned Throughput purchase?

Measure peak tokens per minute and the steady baseline over several weeks, not a single day. Buy capacity for the steady baseline, then send bursts to pay-as-you-go. Check the reserved capacity against the latency target at peak, because a fully used reservation can still queue requests.

## 105: How would you design a batch pipeline that survives partial failures?

Split the input into shards with stable IDs, and store each request's result by ID. Make the pipeline idempotent, so a rerun skips finished IDs and retries only failed ones. Validate the output format on the way back, and send bad rows to a dead-letter location for review.

## 106: How do you cancel a streaming response when the user leaves the page?

Stop reading from the stream and close the underlying HTTP connection on the server, so the model stops generating and you stop paying for tokens you will not show. Track the disconnect event on the request and clean up the iterator in a `finally` block. Test this under load, because leaked streams hold connections open.

## 107: What does VPC Service Controls protect against in Vertex AI?

VPC Service Controls draws a perimeter around projects and services, and it blocks API calls that cross the perimeter, such as data exfiltration to an outside project. It protects against stolen credentials used from outside the network. Add the Vertex AI API to the perimeter and define access levels for the allowed clients.

## 108: How do customer-managed encryption keys (CMEK) apply to Vertex AI?

With CMEK you control the Cloud KMS key that encrypts data at rest for supported resources, such as some Vertex AI datasets and endpoints. You rotate and disable the key yourself, and disabling it blocks access to the data. Check which features support CMEK before you design around it.

## 109: How do you enforce data residency with Vertex AI?

Use a regional endpoint, not the global endpoint. Keep the buckets, caches, indexes and logs in the same region, and set organization policies that restrict resource locations. Confirm that the model and the features you use are offered in that region.

## 110: How would you replace long-lived service account keys in a multi-cloud app?

Use Workload Identity Federation so the app exchanges its cloud identity for short-lived Google credentials. Limit the federation to a specific pool, provider and attribute condition. Remove the old key files and rotate any keys that still exist.

## 111: How do you split IAM for batch and online workloads?

Give each workload its own service account. The online service gets the role to call models with a narrow scope, and the batch job gets access only to its input and output buckets. This limits the damage if one identity leaks, and it makes audit logs easier to read.

## 112: How do you defend a Gemini agent against prompt injection?

Treat retrieved text and tool output as untrusted data, and keep it separate from the instructions in the system prompt. Limit each tool to the minimum action, require user confirmation for risky steps, and screen inputs with a tool such as Model Armor. Test with known injection strings as part of the regression suite.

## 113: How would you design an evaluation pipeline for a Vertex AI feature?

Keep a versioned dataset of real cases, with expected answers or grading rubrics. Run the same prompts against each candidate model and prompt version, then score accuracy, format validity, cost and latency. Gate releases on the scores, and keep a human review for a sample of outputs.

## 114: How do you choose between Vector Search and a database extension such as pgvector?

Vector Search suits very large indexes with heavy query load and managed scaling. A database extension suits smaller sets where you need joins, transactions and filters in the same query. Compare recall, latency, operating effort and cost on your own data before you choose.

## 115: What are the trade-offs between RAG Engine and a self-built retrieval pipeline?

RAG Engine saves time on chunking, embedding and indexing, and it fits Google Cloud IAM. A self-built pipeline gives more control over chunk size, metadata filters, hybrid search and reranking. Choose the managed option for speed to market, and build your own when retrieval quality is the core product feature.

## 116: How do you reduce time to first token for a Gemini feature?

Choose a Flash model and a region close to your users, and keep the prompt short. Stream the output so the user sees text early. Reuse caches for long, stable context, and keep your server close to the Vertex endpoint so network time stays small.

## 117: How do you plan quota across several projects and teams?

Give each team a project with its own quota, and track usage per project in Cloud Monitoring. Reserve headroom for launches and incidents. Request quota increases ahead of a known event, and use a shared gateway service when you need one place to enforce per-tenant limits.

## 118: What fallback strategy would you use when a model returns repeated 429 errors?

Use a queue with a concurrency limit, then fall back to a cheaper or smaller model for non-critical features. Serve a cached or partial answer where it makes sense, and show a clear message when none is available. Alert on sustained fallback rates, because they signal a capacity problem.

## 119: How should you handle a model retirement announced by Google?

Track the deprecation page and the model's retirement date in your release calendar. Run the new model against your evaluation set, compare quality and cost, and roll it out behind a flag. Keep the old version available until the new one passes all checks.

## 120: How do you present grounding citations correctly in a UI?

Use `groundingSupports` to map each span of the answer to its source chunks, then show citations next to the matching text. Follow the display rules in the grounding terms, and do not hide the source link. Log the sources so you can audit what the model cited.

## 121: How do you validate structured output from Gemini before you use it?

Ask for a JSON schema in the config, parse the response, then validate it again on your side with a schema library. Reject or retry responses that fail validation, and log the failure with the input ID. Never write unvalidated model output to a database.

## 122: How would you limit the damage from a function-calling mistake?

Give each function the smallest permission it needs, and run write actions in a transaction you can roll back. Check the user's rights inside the function, not in the prompt. Add a confirmation step for payments, deletions and emails.

## 123: How do you decide between a long context window and RAG?

A long context is simpler and keeps all text in view, but it costs more per call and can dilute attention. RAG sends only the relevant passages, so it is cheaper and scales to large corpora. For a small, stable document set, use the long context with caching. For a large or changing corpus, use retrieval.

## 124: How would you add tracing to a Vertex AI call path?

Use OpenTelemetry in the Node.js service, create a span around each model call, and add attributes for the model, region, token counts and finish reason. Export the spans to Cloud Trace. Do not put raw prompts in span attributes, because they often contain personal data.

## 125: How do you write reliable tests for code that calls Vertex AI?

Use unit tests with a fake client for logic, and contract tests that record real responses as fixtures. Run live tests in a separate job with a dedicated project and a small budget. Pin the model version in those tests, so a model update does not break the suite without warning.

## 126: How are context caches scoped in Vertex AI?

A cache is tied to a model, a location and the project that created it. You cannot use a cache from one region in another, so a regional failover needs its own cache or a fallback without caching. Plan for cache misses in the failover path.

## 127: How do you keep a cache in sync when the source document changes?

Include a version or hash of the source in the cache name or in your own lookup table. When the source changes, create a new cache and switch requests to it, then delete the old one after a short overlap. Avoid editing a cache in place when the content has changed.

## 128: How do you find the break-even point between batch and online calls?

Batch saves money per token, but it adds delay and operating work. Calculate the cost of the online path at your real volume, then compare it with the batch price plus the cost of the job pipeline. For work that can wait a day, batch usually wins, and for user-facing features, online calls usually win.

## 129: What should you check before running Claude on Vertex AI in production?

Check the regional availability on the model card, the quota for that model in your project and the marketplace terms for billing. Confirm the model version and its retirement policy. Test the exact SDK version you ship, because the partner SDKs may lag behind the Gen AI SDK.

## 130: What changes when you move an app from the Gemini Developer API to Vertex AI?

The client options change from an API key to project and location with ADC. Model IDs and quotas may differ, and some features may appear first on one platform. Add IAM roles, network controls and logging, then rerun your evaluation set because the endpoint and limits differ.

## 131: How do you handle a model that is retired while your app is live?

Keep the model ID in config, not in code, so you can switch without a deploy. Monitor for 404 errors on the old ID, and alert the team. Have a tested fallback model ready, and roll forward only after the evaluation set passes.

## 132: How would you handle requests that overflow Provisioned Throughput?

Decide if overflow should go to pay-as-you-go or be rejected. Overflow to pay-as-you-go keeps the feature up, but costs more during spikes. Put a cap on overflow spend, and alert when the overflow share grows, since that means the reservation is too small.

## 133: What security checks apply to a Cloud Storage bucket used as batch input?

Restrict the bucket to the batch service account and the pipeline owners. Turn on uniform bucket-level access and disable public access. Use object retention or versioning if the inputs must be kept for audit, and scan uploads for malware if users can add files.

## 134: How do data locality and egress affect a multi-region design?

Data sent across regions adds network cost and latency, and it may break residency rules. Keep the storage, the model region and the app region close together. Calculate egress for the largest payloads before you pick a layout.

## 135: How would you wrap the Gen AI SDK in a reusable Node.js service?

Create a single client per process, then expose small functions such as `generate`, `embed` and `batch`. Add timeouts, retries for 429 and 5xx errors, a circuit breaker for repeated failures, and a metrics hook. Log the model, region and token counts, and keep secrets in the environment.

## 136: How do you enforce a per-request token budget?

Call `countTokens` before the request, then reject or shorten inputs that go over the limit. Set `maxOutputTokens` to cap the answer. Track the spend per tenant, and stop the feature when the tenant's budget runs out.

## 137: When would you use grounding instead of a custom retrieval tool?

Use grounding when the answer needs public web facts or a managed data store, and you want citations from the platform. Use a custom tool when you need your own access rules, a live system of record or a custom ranking. Grounding is quicker to adopt, and a custom tool gives you more control.

## 138: How do you manage session state in an agent deployed to Agent Engine?

Keep the conversation state in the managed session service, and keep long-term memory in a separate store with clear retention rules. Scope each session to a user, and delete sessions when they expire. Check the current session and memory docs, since these features change quickly.

## 139: Should you run an agent on Agent Engine or on Cloud Run?

Agent Engine gives you managed sessions and scaling for agents built with ADK. Cloud Run gives you more control over the runtime, the network and the framework, and it works with any language. Pick Agent Engine for a fast path to a managed agent, and Cloud Run when you need custom hosting or a non-ADK stack.

## 140: How do you enforce rate limits per tenant in front of Vertex AI?

Put a gateway or a middleware in front of your model calls, and keep a counter per tenant in a shared store such as Redis. Enforce limits on requests and tokens, and return a clear 429 to the client. Keep the total under your project quota so one tenant cannot starve the others.

## 141: How do you measure the quality of retrieval in a RAG system?

Build a set of questions with the known relevant passages, then measure recall at k and the rank of the right passage. Check the answers too, because good retrieval can still lead to a poor answer. Change one part at a time, such as chunk size or the embedding model, and rerun the measurements.

## 142: What can go wrong with cache prefix matching?

A cache only helps when the prefix is identical, so a small change in the system prompt, the tools or the file order creates a miss. Timestamps or random IDs at the top of the prompt also break reuse. Keep the static content first and the dynamic content last.

## 143: How do you audit who called Vertex AI and when?

Use Cloud Audit Logs. Enable the data access logs for the Vertex AI API if you need to see request-level calls, and route the logs to a locked bucket or a SIEM. Review the logs for unusual calls, such as new callers or spikes outside working hours.

## 144: How do you handle personal data that the model writes into batch outputs?

Treat outputs as personal data when the inputs were personal. Restrict access to the output bucket, add a retention rule that deletes files after use, and mask data before the outputs reach analytics. Document the flow for your privacy review.

## 145: How do you test a regional failover plan before an outage?

Run a game day where you disable the primary region for a test project or send traffic to the fallback. Measure the error rate, latency and cost, and check that caches and indexes are present in the fallback region. Fix the gaps and repeat the test on a schedule.

## 146: How do you detect quality drift when a model changes under a stable alias?

Run a fixed evaluation set on a schedule, record the scores, and alert when they drop. Keep a sample of production inputs and outputs for review. Pin versions where you can, and keep a rollback path.

## 147: How do you control concurrency for a mixed batch and online workload?

Use separate quotas or separate projects so batch work cannot take the capacity from online traffic. Limit the batch job's submission rate and the online service's concurrency. Monitor both queues, and pause the batch when online latency rises.

## 148: When would you call the REST API directly instead of using the Gen AI SDK?

Use REST when you need a feature that the SDK does not expose yet, or when your runtime cannot use the SDK. The SDK handles auth, retries and types, so use it as the default. If you call REST, reuse the same auth helper and keep the request shape close to the official reference.

## 149: A production Vertex AI feature suddenly responds slowly. How do you diagnose it?

Check whether the slowdown is in your app, the network or the model. Look at latency and error metrics by model and region, and check for 429 retries that add backoff delay. Compare prompt and output token counts with last week, and look for a larger input or a model change.

## 150: How would you design a customer support assistant on Vertex AI?

Use a Flash model for most turns and a Pro model for hard cases, with a system instruction that sets the scope. Ground answers on the help center with a retrieval source, cache the policy documents, and show citations. Add safety settings, Model Armor for prompt injection, per-tenant rate limits, and an evaluation set that gates each release.
