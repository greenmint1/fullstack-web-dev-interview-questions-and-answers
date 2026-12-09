# Azure OpenAI Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers about Azure OpenAI: 50 easy, 50 moderate and 50 advanced. The answers cover Azure OpenAI in Microsoft Foundry (the Azure AI Foundry portal), the v1 API that uses the standard OpenAI SDK, the classic api-version based API, Microsoft Entra ID authentication and the `openai` npm package in Node.js. Check the Microsoft Learn pages for model names, regions, quotas and API versions before you rely on a specific value, since these change often.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Azure OpenAI?](#1-what-is-azure-openai)
- [2: How is Azure OpenAI different from calling the OpenAI API directly?](#2-how-is-azure-openai-different-from-calling-the-openai-api-directly)
- [3: What is an Azure OpenAI resource?](#3-what-is-an-azure-openai-resource)
- [4: What is Microsoft Foundry and how does it relate to Azure OpenAI?](#4-what-is-microsoft-foundry-and-how-does-it-relate-to-azure-openai)
- [5: What is a model deployment in Azure OpenAI?](#5-what-is-a-model-deployment-in-azure-openai)
- [6: What is the deployment name and why does it matter?](#6-what-is-the-deployment-name-and-why-does-it-matter)
- [7: Which kinds of models can you deploy in Azure OpenAI?](#7-which-kinds-of-models-can-you-deploy-in-azure-openai)
- [8: What is the endpoint of an Azure OpenAI resource?](#8-what-is-the-endpoint-of-an-azure-openai-resource)
- [9: How do you authenticate to Azure OpenAI?](#9-how-do-you-authenticate-to-azure-openai)
- [10: Where do you find an API key for an Azure OpenAI resource?](#10-where-do-you-find-an-api-key-for-an-azure-openai-resource)
- [11: What is the v1 API in Azure OpenAI?](#11-what-is-the-v1-api-in-azure-openai)
- [12: What is the api-version parameter?](#12-what-is-the-api-version-parameter)
- [13: What is the base URL for the v1 API?](#13-what-is-the-base-url-for-the-v1-api)
- [14: How do you install the SDK for Azure OpenAI in Node.js?](#14-how-do-you-install-the-sdk-for-azure-openai-in-nodejs)
- [15: What does a request to a chat model look like in Node.js?](#15-what-does-a-request-to-a-chat-model-look-like-in-nodejs)
- [16: What is a message role?](#16-what-is-a-message-role)
- [17: What is a token and why does it matter in Azure OpenAI?](#17-what-is-a-token-and-why-does-it-matter-in-azure-openai)
- [18: What is the context window?](#18-what-is-the-context-window)
- [19: What does max_completion_tokens control?](#19-what-does-max_completion_tokens-control)
- [20: What is temperature?](#20-what-is-temperature)
- [21: What is streaming in Azure OpenAI?](#21-what-is-streaming-in-azure-openai)
- [22: What is an embedding and which Azure OpenAI model creates them?](#22-what-is-an-embedding-and-which-azure-openai-model-creates-them)
- [23: How do you create an embedding in Node.js?](#23-how-do-you-create-an-embedding-in-nodejs)
- [24: What is the Responses API?](#24-what-is-the-responses-api)
- [25: What is the Azure region and why does it matter?](#25-what-is-the-azure-region-and-why-does-it-matter)
- [26: What is quota in Azure OpenAI?](#26-what-is-quota-in-azure-openai)
- [27: What is TPM?](#27-what-is-tpm)
- [28: What does an HTTP 429 response mean in Azure OpenAI?](#28-what-does-an-http-429-response-mean-in-azure-openai)
- [29: What is a content filter?](#29-what-is-a-content-filter)
- [30: What is a deployment type?](#30-what-is-a-deployment-type)
- [31: What is Global Standard?](#31-what-is-global-standard)
- [32: What is Provisioned throughput (PTU)?](#32-what-is-provisioned-throughput-ptu)
- [33: What is an Azure OpenAI API key used for?](#33-what-is-an-azure-openai-api-key-used-for)
- [34: What is Microsoft Entra ID?](#34-what-is-microsoft-entra-id)
- [35: What is a managed identity?](#35-what-is-a-managed-identity)
- [36: How do you get a token for Entra ID in Node.js?](#36-how-do-you-get-a-token-for-entra-id-in-nodejs)
- [37: What role do you need to call Azure OpenAI with Entra ID?](#37-what-role-do-you-need-to-call-azure-openai-with-entra-id)
- [38: What is the difference between the Cognitive Services OpenAI User role and Contributor?](#38-what-is-the-difference-between-the-cognitive-services-openai-user-role-and-contributor)
- [39: What is the Azure CLI used for with Azure OpenAI?](#39-what-is-the-azure-cli-used-for-with-azure-openai)
- [40: What is a private endpoint?](#40-what-is-a-private-endpoint)
- [41: What is the difference between an Azure OpenAI resource and a Foundry project?](#41-what-is-the-difference-between-an-azure-openai-resource-and-a-foundry-project)
- [42: What is the playground in Foundry?](#42-what-is-the-playground-in-foundry)
- [43: What does the OpenAI JavaScript SDK need to work with Azure?](#43-what-does-the-openai-javascript-sdk-need-to-work-with-azure)
- [44: What is the AzureOpenAI class in the openai package?](#44-what-is-the-azureopenai-class-in-the-openai-package)
- [45: Why might a request return 404 Resource not found?](#45-why-might-a-request-return-404-resource-not-found)
- [46: What is the Azure OpenAI pricing model for standard deployments?](#46-what-is-the-azure-openai-pricing-model-for-standard-deployments)
- [47: Are Azure OpenAI models trained on my data?](#47-are-azure-openai-models-trained-on-my-data)
- [48: What is abuse monitoring?](#48-what-is-abuse-monitoring)
- [49: What is a Batch deployment?](#49-what-is-a-batch-deployment)
- [50: What is the first thing you should check when a request to Azure OpenAI fails?](#50-what-is-the-first-thing-you-should-check-when-a-request-to-azure-openai-fails)

### Moderate Questions (51-100)

- [51: Why use a token provider instead of a fixed Entra ID token in production?](#51-why-use-a-token-provider-instead-of-a-fixed-entra-id-token-in-production)
- [52: How do you create one credential object for the whole app?](#52-how-do-you-create-one-credential-object-for-the-whole-app)
- [53: How do you set timeouts and retries on the OpenAI client?](#53-how-do-you-set-timeouts-and-retries-on-the-openai-client)
- [54: How should you handle 429 errors in a high-volume app?](#54-how-should-you-handle-429-errors-in-a-high-volume-app)
- [55: What does the deployment-based URL look like in the classic API?](#55-what-does-the-deployment-based-url-look-like-in-the-classic-api)
- [56: How do you use function calling with Azure OpenAI in Node.js?](#56-how-do-you-use-function-calling-with-azure-openai-in-nodejs)
- [57: How do you get structured JSON output from a model?](#57-how-do-you-get-structured-json-output-from-a-model)
- [58: How do you detect that a prompt was blocked by the content filter?](#58-how-do-you-detect-that-a-prompt-was-blocked-by-the-content-filter)
- [59: What are the content filter categories and severity levels?](#59-what-are-the-content-filter-categories-and-severity-levels)
- [60: How do you read content filter results in a normal response?](#60-how-do-you-read-content-filter-results-in-a-normal-response)
- [61: What is Prompt Shields?](#61-what-is-prompt-shields)
- [62: How do you create a custom content filter policy?](#62-how-do-you-create-a-custom-content-filter-policy)
- [63: What is the difference between Standard and Provisioned deployments for latency?](#63-what-is-the-difference-between-standard-and-provisioned-deployments-for-latency)
- [64: How do you size a PTU deployment?](#64-how-do-you-size-a-ptu-deployment)
- [65: When is a Data Zone deployment a good choice?](#65-when-is-a-data-zone-deployment-a-good-choice)
- [66: Which Azure Monitor metrics help you track Azure OpenAI usage?](#66-which-azure-monitor-metrics-help-you-track-azure-openai-usage)
- [67: How do you send Azure OpenAI logs to a central place?](#67-how-do-you-send-azure-openai-logs-to-a-central-place)
- [68: How does a Node.js app on Azure authenticate with a managed identity?](#68-how-does-a-nodejs-app-on-azure-authenticate-with-a-managed-identity)
- [69: Why do you need a custom subdomain for Entra ID sign-in?](#69-why-do-you-need-a-custom-subdomain-for-entra-id-sign-in)
- [70: How do you turn off API key access and use only Entra ID?](#70-how-do-you-turn-off-api-key-access-and-use-only-entra-id)
- [71: How do you rotate API keys without downtime?](#71-how-do-you-rotate-api-keys-without-downtime)
- [72: How do you store API keys safely in Node.js apps?](#72-how-do-you-store-api-keys-safely-in-nodejs-apps)
- [73: How do you call the Responses API in Node.js?](#73-how-do-you-call-the-responses-api-in-nodejs)
- [74: How do you continue a conversation with the Responses API?](#74-how-do-you-continue-a-conversation-with-the-responses-api)
- [75: How do you send an image to a chat model?](#75-how-do-you-send-an-image-to-a-chat-model)
- [76: How do you transcribe audio with Azure OpenAI in Node.js?](#76-how-do-you-transcribe-audio-with-azure-openai-in-nodejs)
- [77: How do you generate images with Azure OpenAI?](#77-how-do-you-generate-images-with-azure-openai)
- [78: What is the difference between a text embedding deployment and a chat deployment?](#78-what-is-the-difference-between-a-text-embedding-deployment-and-a-chat-deployment)
- [79: How do you reduce the size of an embedding vector?](#79-how-do-you-reduce-the-size-of-an-embedding-vector)
- [80: How do you compare two embeddings?](#80-how-do-you-compare-two-embeddings)
- [81: How do you run a batch job with Azure OpenAI?](#81-how-do-you-run-a-batch-job-with-azure-openai)
- [82: What is a model version and what does auto-update do?](#82-what-is-a-model-version-and-what-does-auto-update-do)
- [83: What happens when a model is retired?](#83-what-happens-when-a-model-is-retired)
- [84: How do you test code that calls Azure OpenAI without spending tokens?](#84-how-do-you-test-code-that-calls-azure-openai-without-spending-tokens)
- [85: How do you handle errors that happen in the middle of a stream?](#85-how-do-you-handle-errors-that-happen-in-the-middle-of-a-stream)
- [86: How do you limit concurrency when calling Azure OpenAI from Node.js?](#86-how-do-you-limit-concurrency-when-calling-azure-openai-from-nodejs)
- [87: How do you use the user field for abuse monitoring?](#87-how-do-you-use-the-user-field-for-abuse-monitoring)
- [88: How do you control costs for Azure OpenAI in a team project?](#88-how-do-you-control-costs-for-azure-openai-in-a-team-project)
- [89: What is the usage field in a response?](#89-what-is-the-usage-field-in-a-response)
- [90: How do you use prompt caching to lower cost?](#90-how-do-you-use-prompt-caching-to-lower-cost)
- [91: What do reasoning models change in the request?](#91-what-do-reasoning-models-change-in-the-request)
- [92: How do you use a Foundry model deployed in Bicep or ARM?](#92-how-do-you-use-a-foundry-model-deployed-in-bicep-or-arm)
- [93: How do you choose between Global Standard and Data Zone Standard?](#93-how-do-you-choose-between-global-standard-and-data-zone-standard)
- [94: How do you move a Node.js app from an API key to Entra ID?](#94-how-do-you-move-a-nodejs-app-from-an-api-key-to-entra-id)
- [95: How does the openai package pick the right auth method?](#95-how-does-the-openai-package-pick-the-right-auth-method)
- [96: How do you add a second deployment for failover?](#96-how-do-you-add-a-second-deployment-for-failover)
- [97: How do you request more quota?](#97-how-do-you-request-more-quota)
- [98: How do private endpoints change DNS?](#98-how-do-private-endpoints-change-dns)
- [99: How do you keep Azure OpenAI traffic inside your network?](#99-how-do-you-keep-azure-openai-traffic-inside-your-network)
- [100: When should you pick Azure OpenAI over the OpenAI API directly?](#100-when-should-you-pick-azure-openai-over-the-openai-api-directly)

### Advanced Questions (101-150)

- [101: How does Azure count tokens against TPM for a standard deployment?](#101-how-does-azure-count-tokens-against-tpm-for-a-standard-deployment)
- [102: What is spillover on PTU deployments?](#102-what-is-spillover-on-ptu-deployments)
- [103: How would you design a token-aware rate limiter for a multi-tenant app?](#103-how-would-you-design-a-token-aware-rate-limiter-for-a-multi-tenant-app)
- [104: Why are LLM calls not safe to retry blindly?](#104-why-are-llm-calls-not-safe-to-retry-blindly)
- [105: How do you design a retry strategy for 429 and 503 errors?](#105-how-do-you-design-a-retry-strategy-for-429-and-503-errors)
- [106: How do you handle prompts longer than the context window?](#106-how-do-you-handle-prompts-longer-than-the-context-window)
- [107: How do you measure the quality of a model change before it goes live?](#107-how-do-you-measure-the-quality-of-a-model-change-before-it-goes-live)
- [108: How do you handle false positives from the content filter?](#108-how-do-you-handle-false-positives-from-the-content-filter)
- [109: How do you protect against prompt injection in a RAG app?](#109-how-do-you-protect-against-prompt-injection-in-a-rag-app)
- [110: How do you limit the damage of a prompt injection that reaches a tool call?](#110-how-do-you-limit-the-damage-of-a-prompt-injection-that-reaches-a-tool-call)
- [111: How do you isolate tenant data in a shared RAG system?](#111-how-do-you-isolate-tenant-data-in-a-shared-rag-system)
- [112: How do you enforce Entra ID only access across many apps?](#112-how-do-you-enforce-entra-id-only-access-across-many-apps)
- [113: Why do you keep one DefaultAzureCredential instance per process?](#113-why-do-you-keep-one-defaultazurecredential-instance-per-process)
- [114: How would you design failover across regions for a chat product?](#114-how-would-you-design-failover-across-regions-for-a-chat-product)
- [115: How do you choose between Global Standard, Data Zone and PTU for a product with spiky traffic?](#115-how-do-you-choose-between-global-standard-data-zone-and-ptu-for-a-product-with-spiky-traffic)
- [116: How do you calculate the break-even point between PTU and pay-per-token?](#116-how-do-you-calculate-the-break-even-point-between-ptu-and-pay-per-token)
- [117: How do you build a fine-tuning pipeline for Azure OpenAI?](#117-how-do-you-build-a-fine-tuning-pipeline-for-azure-openai)
- [118: How do you add observability to Azure OpenAI calls?](#118-how-do-you-add-observability-to-azure-openai-calls)
- [119: How do you handle structured output that fails validation?](#119-how-do-you-handle-structured-output-that-fails-validation)
- [120: What is modified abuse monitoring and when do you need it?](#120-what-is-modified-abuse-monitoring-and-when-do-you-need-it)
- [121: What is the risk of data retention for stored responses?](#121-what-is-the-risk-of-data-retention-for-stored-responses)
- [122: How do you version prompts in a production app?](#122-how-do-you-version-prompts-in-a-production-app)
- [123: How do you design an abstraction over the deployment name?](#123-how-do-you-design-an-abstraction-over-the-deployment-name)
- [124: How does the queue depth affect latency for a rate-limited deployment?](#124-how-does-the-queue-depth-affect-latency-for-a-rate-limited-deployment)
- [125: How does a Batch job differ from a real-time request for error handling?](#125-how-does-a-batch-job-differ-from-a-real-time-request-for-error-handling)
- [126: How do you migrate from the classic api-version API to the v1 API?](#126-how-do-you-migrate-from-the-classic-api-version-api-to-the-v1-api)
- [127: How does the Azure AI model inference API relate to Azure OpenAI?](#127-how-does-the-azure-ai-model-inference-api-relate-to-azure-openai)
- [128: How do you govern quota across many teams and subscriptions?](#128-how-do-you-govern-quota-across-many-teams-and-subscriptions)
- [129: What happens when the content filter stops a streamed reply?](#129-what-happens-when-the-content-filter-stops-a-streamed-reply)
- [130: How do you protect the API key when calling from a browser?](#130-how-do-you-protect-the-api-key-when-calling-from-a-browser)
- [131: How do you use Azure API Management in front of Azure OpenAI?](#131-how-do-you-use-azure-api-management-in-front-of-azure-openai)
- [132: How do you handle a leaked API key?](#132-how-do-you-handle-a-leaked-api-key)
- [133: What is the impact of a long reasoning request on a web server?](#133-what-is-the-impact-of-a-long-reasoning-request-on-a-web-server)
- [134: How do you test a private endpoint setup?](#134-how-do-you-test-a-private-endpoint-setup)
- [135: How do you design a hub and spoke network for Azure OpenAI?](#135-how-do-you-design-a-hub-and-spoke-network-for-azure-openai)
- [136: How do you pick the right embedding dimensions for a vector index?](#136-how-do-you-pick-the-right-embedding-dimensions-for-a-vector-index)
- [137: How do you keep a vector index up to date?](#137-how-do-you-keep-a-vector-index-up-to-date)
- [138: How do you handle the change from one embedding model to another?](#138-how-do-you-handle-the-change-from-one-embedding-model-to-another)
- [139: How do you chunk documents for retrieval?](#139-how-do-you-chunk-documents-for-retrieval)
- [140: How do you debug a request that failed in production?](#140-how-do-you-debug-a-request-that-failed-in-production)
- [141: How do you load test an Azure OpenAI deployment?](#141-how-do-you-load-test-an-azure-openai-deployment)
- [142: What is the responsible AI part of the work?](#142-what-is-the-responsible-ai-part-of-the-work)
- [143: How do you handle a model that gives confident but wrong answers?](#143-how-do-you-handle-a-model-that-gives-confident-but-wrong-answers)
- [144: How do you spot the cause of a latency spike?](#144-how-do-you-spot-the-cause-of-a-latency-spike)
- [145: How would you respond to a sudden wave of 429 errors in production?](#145-how-would-you-respond-to-a-sudden-wave-of-429-errors-in-production)
- [146: How would you move a chatbot off a retiring model with no downtime?](#146-how-would-you-move-a-chatbot-off-a-retiring-model-with-no-downtime)
- [147: How would you design a cost dashboard for many features and tenants?](#147-how-would-you-design-a-cost-dashboard-for-many-features-and-tenants)
- [148: How do you choose between Azure OpenAI and a self-hosted open model for a regulated product?](#148-how-do-you-choose-between-azure-openai-and-a-self-hosted-open-model-for-a-regulated-product)
- [149: How would you secure a backend that uses Azure OpenAI for a public API?](#149-how-would-you-secure-a-backend-that-uses-azure-openai-for-a-public-api)
- [150: How would you plan the rollout of a new AI feature to one million users?](#150-how-would-you-plan-the-rollout-of-a-new-ai-feature-to-one-million-users)

---

# Easy Questions (1-50)

## 1: What is Azure OpenAI?

Azure OpenAI is a Microsoft Azure service that gives you access to OpenAI models, such as GPT-4o, GPT-4.1, the reasoning o-series models and embedding models, inside your own Azure subscription. You call the models over HTTPS, the same way you call the OpenAI API, but the request goes to your Azure resource and is billed through Azure.

## 2: How is Azure OpenAI different from calling the OpenAI API directly?

The request models are the same, but the account and the controls are different. With Azure OpenAI you create a resource in an Azure region, deploy models into it, and use Azure features such as Microsoft Entra ID sign-in, role-based access control, virtual networks, Azure Monitor logs and Azure billing. Your endpoint and model names are specific to your resource, so the base URL is not api.openai.com.

## 3: What is an Azure OpenAI resource?

A resource is the Azure object that holds your Azure OpenAI service. You create it in the Azure portal, pick a subscription, resource group, region and pricing tier, and then you get an endpoint URL and keys. Each resource has its own quotas, models and access settings.

## 4: What is Microsoft Foundry and how does it relate to Azure OpenAI?

Microsoft Foundry (formerly Azure AI Foundry) is the wider Azure platform for building AI apps. It has a web portal, at ai.azure.com, where you can deploy models, try prompts in a playground, and manage agents and evaluations. Azure OpenAI models are one of the model families you can use from Foundry, so you will see the same deployments in both places.

## 5: What is a model deployment in Azure OpenAI?

A deployment is a named copy of a model that you create inside a resource. You choose the model and version, the deployment type and the capacity (quota), and you give the deployment a name. Your code sends requests to the deployment, not to the raw model, so one model can be deployed several times with different settings.

## 6: What is the deployment name and why does it matter?

The deployment name is the name you typed when you created the deployment, for example my-gpt-4o. In the classic API it goes into the URL path. In the v1 API you pass it as the model parameter. If you send the model name, such as gpt-4o, and it is not your deployment name, the request fails because there is no deployment with that name.

## 7: Which kinds of models can you deploy in Azure OpenAI?

You can deploy chat models such as GPT-4o and GPT-4.1, reasoning models from the o-series, embedding models such as text-embedding-3-large, and some image and audio models. The list depends on the region and changes over time. Check the model availability page in the Microsoft Learn docs before you plan a project around one model.

## 8: What is the endpoint of an Azure OpenAI resource?

The endpoint is the base URL of your resource. It usually looks like https://my-resource.openai.azure.com. You find it in the Azure portal under the resource's Keys and Endpoint page, or in the Foundry portal. Your code uses this URL, and the resource name is part of it.

## 9: How do you authenticate to Azure OpenAI?

There are two main ways. You can send an API key in a request header, or you can use Microsoft Entra ID (formerly Azure Active Directory) to get a short-lived access token for the calling identity. Keys are simple to start with. Entra ID is the better choice for production, because you can use managed identities and role assignments instead of storing a secret.

## 10: Where do you find an API key for an Azure OpenAI resource?

Open the resource in the Azure portal and go to Keys and Endpoint. There you can see two keys and the endpoint. Keep the keys in an environment variable or a secret store, not in your source code.

```js
// Read the key and endpoint from environment variables
const endpoint = process.env.AZURE_OPENAI_ENDPOINT; // https://my-resource.openai.azure.com
const apiKey = process.env.AZURE_OPENAI_API_KEY;
```

## 11: What is the v1 API in Azure OpenAI?

The v1 API is a newer way to call Azure OpenAI. Its base URL ends in /openai/v1/, and it works with the standard OpenAI SDK. You do not need to pass an api-version query parameter on each request, and you can point the normal OpenAI client at your resource.

## 12: What is the api-version parameter?

The classic Azure OpenAI API uses an api-version query parameter, for example 2024-10-21, to pick the shape and behavior of the API. Each version is a dated release. The v1 API does not need this parameter for the GA features, so new code can often skip it. Older code and some preview features still use it.

## 13: What is the base URL for the v1 API?

It is the resource endpoint plus /openai/v1/, for example https://my-resource.openai.azure.com/openai/v1/. You pass this as baseURL when you create the OpenAI client in Node.js.

```js
import OpenAI from "openai";

const client = new OpenAI({
  baseURL: "https://my-resource.openai.azure.com/openai/v1/",
  apiKey: process.env.AZURE_OPENAI_API_KEY,
});
```

## 14: How do you install the SDK for Azure OpenAI in Node.js?

Install the openai package from npm. This is the official OpenAI SDK, and it includes an AzureOpenAI class for the classic Azure API. If you use Microsoft Entra ID sign-in, also install @azure/identity.

```bash
npm install openai
npm install @azure/identity
```

## 15: What does a request to a chat model look like in Node.js?

You call client.chat.completions.create with the deployment name as model and a list of messages. The reply is in the choices array. This example assumes the v1 client from the previous question.

```js
const completion = await client.chat.completions.create({
  model: "my-gpt-4o",
  messages: [{ role: "user", content: "Name three uses of a load balancer." }],
});

console.log(completion.choices[0].message.content);
```

## 16: What is a message role?

Each message in a chat request has a role. The system role sets the rules and tone for the model. The user role holds what the person typed. The assistant role holds earlier model replies that you send back to keep a conversation going.

## 17: What is a token and why does it matter in Azure OpenAI?

A token is a small piece of text, often a word or part of a word. Models read and write tokens, and Azure bills you per input and output token for standard deployments. The total of input and output tokens also decides whether a request fits in the model's context window.

## 18: What is the context window?

The context window is the maximum number of tokens a model can read and write in one request, counting the prompt, the conversation history, tool definitions and the reply. If your input is too long, the request fails or the older content is cut. Each model has its own limit, so check the model page before you design a long prompt.

## 19: What does max_completion_tokens control?

It sets an upper limit on the number of tokens the model can generate in its reply. It does not change the input size. If the reply hits this limit, the response ends early and the finish reason is length.

```js
const completion = await client.chat.completions.create({
  model: "my-gpt-4o",
  messages: [{ role: "user", content: "Write a short product description." }],
  max_completion_tokens: 200,
});
```

## 20: What is temperature?

Temperature is a setting that controls how random the output is. A low value, such as 0, gives more repeatable answers. A higher value gives more varied text. Some reasoning models do not accept a custom temperature, so check the model docs before you set it.

## 21: What is streaming in Azure OpenAI?

With streaming, the model sends the reply in small chunks while it writes, instead of waiting for the full answer. This makes chat apps feel faster. In the Node.js SDK you set stream to true and read the chunks with a for await loop.

```js
const stream = await client.chat.completions.create({
  model: "my-gpt-4o",
  messages: [{ role: "user", content: "Explain DNS in two sentences." }],
  stream: true,
});

for await (const chunk of stream) {
  process.stdout.write(chunk.choices[0]?.delta?.content ?? "");
}
```

## 22: What is an embedding and which Azure OpenAI model creates them?

An embedding is a list of numbers that represents the meaning of a piece of text. Texts with similar meaning have embeddings that are close to each other, which makes them useful for search and retrieval. Azure OpenAI offers embedding models such as text-embedding-3-small and text-embedding-3-large, which you deploy like any other model.

## 23: How do you create an embedding in Node.js?

Call client.embeddings.create with the embedding deployment name as the model and the text as input. The vector is in data[0].embedding.

```js
const result = await client.embeddings.create({
  model: "my-embedding-deployment",
  input: "How do I reset my password?",
});

const vector = result.data[0].embedding;
console.log(vector.length);
```

## 24: What is the Responses API?

The Responses API is a newer endpoint that OpenAI and Azure OpenAI offer alongside chat completions. It supports multi-turn state, built-in tools and reasoning output in one request type. New projects often start with it, but chat completions still work and many existing apps use them.

## 25: What is the Azure region and why does it matter?

The region is the Azure datacenter location where your resource runs, such as East US or Sweden Central. It affects latency, which models are available, the quota you can get, and where your data is processed. You pick the region when you create the resource.

## 26: What is quota in Azure OpenAI?

Quota is the amount of capacity your subscription has in a region for a model. For standard deployments it is set in tokens per minute (TPM). You can see and request quota in the Foundry portal or the Azure portal. If you exceed it, requests fail with a rate limit error.

## 27: What is TPM?

TPM stands for tokens per minute. It is the rate limit for a standard deployment, counting input and output tokens together. Azure also limits requests per minute (RPM). When you reach a limit, the service returns HTTP 429 with a retry hint.

## 28: What does an HTTP 429 response mean in Azure OpenAI?

It means you hit a rate limit, either the tokens per minute quota or the requests per minute limit for the deployment. The fix is to slow down, retry with exponential backoff, or ask for more quota. The OpenAI SDK retries some of these errors on its own, and you can set maxRetries when you create the client.

## 29: What is a content filter?

A content filter is a safety system that checks prompts and completions for harmful content in categories such as hate, sexual content, violence and self-harm. Each deployment has a content filter policy attached. The filter can block a request or a reply and returns an error or a finish reason that tells you a filter ran.

## 30: What is a deployment type?

A deployment type sets where and how the model runs and how you pay. Examples are Global Standard, Data Zone Standard and Provisioned. The type decides the quota pool, the data processing location and the pricing model, so you pick it when you create the deployment.

## 31: What is Global Standard?

Global Standard is a pay-per-token deployment type that sends traffic to any region where the model is available. It is usually the easiest starting point, because it has high default quota and new models arrive there first. Inference can happen outside your resource's region, so check the data residency rules for your project.

## 32: What is Provisioned throughput (PTU)?

Provisioned throughput means you reserve a fixed amount of model capacity, measured in provisioned throughput units (PTUs), and you pay for it by the hour whether you use it or not. It gives steady latency for busy, predictable workloads. Standard pay-per-token deployments suit spiky or small workloads better.

## 33: What is an Azure OpenAI API key used for?

The key is a secret that the service checks on each request. Anyone who has the key can call the resource and use its quota, so treat it like a password. You send it in the api-key header, or the OpenAI SDK sends it as the apiKey option.

## 34: What is Microsoft Entra ID?

Microsoft Entra ID is the Microsoft cloud identity service, formerly named Azure Active Directory. It issues OAuth 2.0 access tokens. Azure OpenAI accepts these tokens, so your app can sign in as a user or as a managed identity instead of using an API key.

## 35: What is a managed identity?

A managed identity is an identity that Azure creates and manages for a resource such as an App Service, a container app or a virtual machine. Your code gets tokens for it without any stored secret. You give the identity the Cognitive Services OpenAI User role on the Azure OpenAI resource.

## 36: How do you get a token for Entra ID in Node.js?

Use DefaultAzureCredential from @azure/identity with getBearerTokenProvider. The credential checks your environment, such as Azure CLI login, a managed identity or environment variables, and picks the first one that works. The token provider fetches and refreshes the token for you.

```js
import {
  DefaultAzureCredential,
  getBearerTokenProvider,
} from "@azure/identity";

const credential = new DefaultAzureCredential();
const tokenProvider = getBearerTokenProvider(
  credential,
  "https://cognitiveservices.azure.com/.default",
);
```

## 37: What role do you need to call Azure OpenAI with Entra ID?

You need a data plane role such as Cognitive Services OpenAI User, which lets you call the models but not manage the resource. Assign it to your user, group or managed identity on the Azure OpenAI resource. Without the role, the call returns 401 or 403 even when sign-in works.

## 38: What is the difference between the Cognitive Services OpenAI User role and Contributor?

The Cognitive Services OpenAI User role lets an identity call the inference API. Contributor and Owner roles can change the resource itself, such as creating deployments and changing settings, and they may also see keys. For apps, give the narrowest role that works, which is usually the OpenAI User role.

## 39: What is the Azure CLI used for with Azure OpenAI?

The Azure CLI (az) lets you create resources, list deployments and sign in with az login. Your local development environment often uses that login through DefaultAzureCredential, so your code can call the service without a key. The CLI is a command line tool, so you do not need the portal for every step.

## 40: What is a private endpoint?

A private endpoint gives your resource a private IP address inside an Azure virtual network. Traffic from your app to the resource then stays on the Microsoft network and does not use the public internet. You can turn off public network access once private endpoints are working.

## 41: What is the difference between an Azure OpenAI resource and a Foundry project?

The resource is where the models are deployed and billed. A Foundry project is a workspace for an app or team, where you keep agents, files, evaluations and connections. A project can use models from a resource, so one resource can serve several projects.

## 42: What is the playground in Foundry?

The playground is a page in the Foundry portal where you test prompts against a deployment without writing code. You can change the system message, adjust settings and see the request in JSON. It is a good place to try a prompt before you write the Node.js code.

## 43: What does the OpenAI JavaScript SDK need to work with Azure?

For the v1 API, it needs the baseURL pointing to /openai/v1/ and an API key or token. For the classic API, the openai package also exports AzureOpenAI, which builds the deployment URLs and adds the api-version parameter for you. Both approaches use the same client methods, such as chat.completions.create.

## 44: What is the AzureOpenAI class in the openai package?

AzureOpenAI is a subclass of the OpenAI client that knows the Azure URL layout. You pass the endpoint, the deployment name and the api-version, or an Entra ID token provider, and it builds the right URLs. It is useful for the classic deployment-based API.

```js
import { AzureOpenAI } from "openai";

const client = new AzureOpenAI({
  endpoint: process.env.AZURE_OPENAI_ENDPOINT,
  apiKey: process.env.AZURE_OPENAI_API_KEY,
  apiVersion: "2024-10-21",
  deployment: "my-gpt-4o",
});
```

## 45: Why might a request return 404 Resource not found?

The most common cause is a wrong deployment name or a wrong resource endpoint. The model value or the deployment in the URL does not match a deployment in the resource. Check the name in the Foundry portal, the endpoint and the api-version if you use the classic API.

## 46: What is the Azure OpenAI pricing model for standard deployments?

Standard pay-per-token deployments charge for input tokens and output tokens separately, at a rate per thousand or per million tokens that depends on the model. Some models charge extra for cached input, and batch jobs can cost less. Check the Azure OpenAI pricing page for the current rates, since they change.

## 47: Are Azure OpenAI models trained on my data?

Microsoft states that prompts and completions from Azure OpenAI are not used to train the base models, and they are not shared with OpenAI or other customers. Abuse monitoring can store some data for a short time unless you have an approved exception. Read the current data privacy page in the docs before you make a promise to your customers.

## 48: What is abuse monitoring?

Abuse monitoring is a service process that looks for content that breaks the usage policy, and it can store flagged prompts and completions for review. Customers who need stricter data handling can apply for a modified abuse monitoring setting. The details depend on your agreement and region.

## 49: What is a Batch deployment?

Batch lets you send a file of many requests as one job that finishes within a day, at a lower price than the real-time API. Results come back as a file rather than in a live response. It suits jobs like labeling a large dataset, where waiting is fine.

## 50: What is the first thing you should check when a request to Azure OpenAI fails?

Check the HTTP status and error message first. A 401 or 403 points to the key, the token or a missing role. A 404 points to a wrong endpoint or deployment name. A 429 points to a rate limit, and a 400 points to a bad request body, such as an unknown parameter or a context that is too long.

# Moderate Questions (51-100)

## 51: Why use a token provider instead of a fixed Entra ID token in production?

A token from Entra ID expires after about an hour. If you copy one token into your config, your app fails when it expires. A token provider from getBearerTokenProvider fetches a new token when the old one is close to expiry, so your code always sends a valid token.

## 52: How do you create one credential object for the whole app?

Create the DefaultAzureCredential and the token provider once, at module load, and reuse them. The credential caches tokens, so creating a new one for every request adds latency and load on the identity service.

```js
// clients/openai.js
import OpenAI, { AzureOpenAI } from "openai";
import {
  DefaultAzureCredential,
  getBearerTokenProvider,
} from "@azure/identity";

const azureADTokenProvider = getBearerTokenProvider(
  new DefaultAzureCredential(),
  "https://cognitiveservices.azure.com/.default",
);

export const client = new AzureOpenAI({
  endpoint: process.env.AZURE_OPENAI_ENDPOINT,
  azureADTokenProvider,
  apiVersion: "2024-10-21",
});
```

## 53: How do you set timeouts and retries on the OpenAI client?

The constructor accepts timeout, in milliseconds, and maxRetries. The SDK retries connection errors and some HTTP errors such as 429 and 5xx with backoff. Set a timeout that fits your app, because long reasoning requests can take a while.

```js
const client = new AzureOpenAI({
  endpoint: process.env.AZURE_OPENAI_ENDPOINT,
  apiKey: process.env.AZURE_OPENAI_API_KEY,
  apiVersion: "2024-10-21",
  timeout: 60_000,
  maxRetries: 3,
});
```

## 54: How should you handle 429 errors in a high-volume app?

First, reduce the work per request, for example by lowering max_completion_tokens or shortening prompts. Then use a queue with a concurrency limit and retry with exponential backoff plus jitter. If the retry-after header is present, wait at least that long. If the errors continue, request more quota or add a second deployment.

## 55: What does the deployment-based URL look like in the classic API?

It has the form endpoint/openai/deployments/{deployment-name}/chat/completions?api-version=... The AzureOpenAI class builds this URL for you when you pass deployment. Because the deployment is in the path, you can call different deployments on one client only by creating separate clients or overriding the path.

## 56: How do you use function calling with Azure OpenAI in Node.js?

You describe your functions in a tools array with a name, a description and a JSON schema for the arguments. When the model wants to call one, the reply contains tool_calls. Your code runs the function, then sends back a message with role tool and the same tool_call_id so the model can write the final answer.

```js
const tools = [
  {
    type: "function",
    function: {
      name: "get_order_status",
      description: "Look up the status of an order by its ID",
      parameters: {
        type: "object",
        properties: { orderId: { type: "string" } },
        required: ["orderId"],
        additionalProperties: false,
      },
    },
  },
];

const first = await client.chat.completions.create({
  model: "my-gpt-4o",
  messages: [{ role: "user", content: "Where is order 1042?" }],
  tools,
});
```

## 57: How do you get structured JSON output from a model?

Use response_format with type json_schema. Give it a name, a JSON schema and strict set to true, and the model's reply will match the schema. You still parse the JSON and validate it in your code, since a refusal or a cut-off reply can still break parsing.

```js
const completion = await client.chat.completions.create({
  model: "my-gpt-4o",
  messages: [
    { role: "user", content: "Extract the city from: I live in Tbilisi." },
  ],
  response_format: {
    type: "json_schema",
    json_schema: {
      name: "location",
      strict: true,
      schema: {
        type: "object",
        properties: { city: { type: "string" } },
        required: ["city"],
        additionalProperties: false,
      },
    },
  },
});

const data = JSON.parse(completion.choices[0].message.content);
```

## 58: How do you detect that a prompt was blocked by the content filter?

When the input is blocked, the service returns an HTTP 400 error whose error code is content_filter. The SDK throws a BadRequestError with that code in the body. Catch the error, check the code, and show a safe message to the user instead of retrying.

```js
try {
  await client.chat.completions.create({ model: "my-gpt-4o", messages });
} catch (err) {
  if (err?.code === "content_filter") {
    return "Sorry, I cannot help with that request.";
  }
  throw err;
}
```

## 59: What are the content filter categories and severity levels?

The default filter covers four harm categories: hate, sexual, violence and self-harm. Each category gets a severity of safe, low, medium or high. The deployment's filter policy sets the level at which content is blocked for prompts and for completions. Responses include content_filter_results so you can see the scores.

## 60: How do you read content filter results in a normal response?

Each choice can include a content_filter_results object with an entry per category, showing whether the content was filtered and its severity. The prompt side has a separate prompt_filter_results field. Log these fields for review, but keep them away from end users, since they describe what the filter flagged.

## 61: What is Prompt Shields?

Prompt Shields is a feature that detects prompt injection and jailbreak attempts, including instructions hidden in documents or web pages that the model reads. It is part of the Azure AI Content Safety service and can be enabled on a deployment's content filter. It reduces risk but does not replace checks in your own code, such as limiting what tools can do.

## 62: How do you create a custom content filter policy?

In the Foundry portal you go to the guardrails or content filters page, create a policy, set the severity threshold for each category for prompts and completions, and attach the policy to a deployment. Changes apply to new requests after you save. Test the policy with real traffic before you turn it on for users.

## 63: What is the difference between Standard and Provisioned deployments for latency?

Standard deployments share capacity with other customers, so latency can vary with load. Provisioned deployments reserve capacity for you, which gives more stable latency and throughput for the same model. Pick Provisioned when latency must stay steady, and check the time to first token and total time in your own tests.

## 64: How do you size a PTU deployment?

Estimate your peak tokens per minute, split into input and output tokens, and the average request size. Then use the capacity calculator in the Foundry or Azure portal, which turns the token volume into a PTU count for the model you pick. Start with a small number of PTUs, measure, and scale up, because the throughput per PTU depends on the model.

## 65: When is a Data Zone deployment a good choice?

A Data Zone deployment keeps data stored inside a set of regions, such as the EU or the US zone, while still letting you use more capacity than a single region offers. It suits customers with residency rules that need more than one region but not a global deployment. Check the list of zones and the model support on the docs page, since it changes.

## 66: Which Azure Monitor metrics help you track Azure OpenAI usage?

Look at the metrics on the resource in Azure Monitor. Useful ones include Azure OpenAI Requests, Processed Inference Tokens and Blocked Calls. Split them by deployment and by status code to see where the 429 and 400 errors come from. Set alerts on the error rate and token use.

## 67: How do you send Azure OpenAI logs to a central place?

Create a diagnostic setting on the resource and send the audit, request and trace logs to a Log Analytics workspace, a storage account or an event hub. You can then query the logs with KQL and build alerts. Be careful with logs that include prompts, since they may contain personal data.

## 68: How does a Node.js app on Azure authenticate with a managed identity?

DefaultAzureCredential tries several sources in order, and on Azure it uses the managed identity of the host, such as App Service or Container Apps. You do not change the code between local and Azure runs. Locally, the same code uses your Azure CLI login, which is why you need the same role on your own user.

## 69: Why do you need a custom subdomain for Entra ID sign-in?

Entra ID token authentication needs the resource to have a custom subdomain name, which is the form https://my-resource.openai.azure.com. Regional endpoints without the custom name cannot be used with Entra ID tokens. If you created a resource without one, you must set the custom subdomain on the resource before you use Entra ID.

## 70: How do you turn off API key access and use only Entra ID?

Set disableLocalAuth to true on the resource, with the Azure CLI, Bicep or ARM template. After that, requests with an API key are rejected and only Entra ID tokens work. Do this after all your apps use managed identities, or they will fail at once.

## 71: How do you rotate API keys without downtime?

Azure gives each resource two keys. Move your apps to the second key, then regenerate the first key. Once the apps use the second key, you can regenerate it in turn. Store the keys in Azure Key Vault and have the apps read them at start or through a reference, so rotation needs no code change.

## 72: How do you store API keys safely in Node.js apps?

Keep them out of source control, use environment variables in local development, and use Key Vault or the platform secret store in production. With Entra ID you can avoid keys entirely. Also make sure logs never print the key or the full request headers.

## 73: How do you call the Responses API in Node.js?

Call client.responses.create with the deployment name as model and your input text. The SDK gives you a convenience property output_text with the combined text of the reply. This API also accepts tool definitions and can keep state between turns.

```js
const response = await client.responses.create({
  model: "my-gpt-4o",
  input: "Give me a one-line tip for writing good commit messages.",
});

console.log(response.output_text);
```

## 74: How do you continue a conversation with the Responses API?

Pass the id of the earlier response as previous_response_id in the next call. The service keeps the context on its side, so you do not need to send the whole history again. Check the stored response settings for your resource, because data retention depends on the configuration.

```js
const first = await client.responses.create({
  model: "my-gpt-4o",
  input: "My name is Nino.",
});

const second = await client.responses.create({
  model: "my-gpt-4o",
  input: "What is my name?",
  previous_response_id: first.id,
});
```

## 75: How do you send an image to a chat model?

Put an image_url part in the content array of a user message. The URL can be a public link or a base64 data URL. Images use input tokens, so large images or many images increase cost and latency.

```js
const completion = await client.chat.completions.create({
  model: "my-gpt-4o",
  messages: [
    {
      role: "user",
      content: [
        { type: "text", text: "What is in this picture?" },
        {
          type: "image_url",
          image_url: { url: "https://example.com/cat.jpg" },
        },
      ],
    },
  ],
});
```

## 76: How do you transcribe audio with Azure OpenAI in Node.js?

Deploy a speech model, such as a Whisper or transcription model, and call client.audio.transcriptions.create with the deployment name as model and a file stream. The result has a text field. Supported formats and size limits are listed in the docs, so check them before you accept user uploads.

```js
import fs from "node:fs";

const transcript = await client.audio.transcriptions.create({
  model: "my-whisper",
  file: fs.createReadStream("meeting.mp3"),
});

console.log(transcript.text);
```

## 77: How do you generate images with Azure OpenAI?

Deploy an image model, then call client.images.generate with the deployment name as model, a prompt and the size you want. The result is in data, and the form of the image (a URL or base64 data) depends on the model and the options you pass. Read the reference for your model, since the options differ between image models.

## 78: What is the difference between a text embedding deployment and a chat deployment?

They are separate deployments with separate models, and they have separate quotas and prices. An embedding deployment returns vectors and is called with embeddings.create. A chat deployment returns text and is called with chat.completions.create or responses.create. You can use the same resource for both.

## 79: How do you reduce the size of an embedding vector?

The text-embedding-3 models accept a dimensions parameter. You can ask for a shorter vector, such as 512 instead of 3072, which saves storage and speeds up search. Smaller vectors lower recall a little, so test the trade-off on your own data.

```js
const result = await client.embeddings.create({
  model: "my-embedding-large",
  input: "Hello world",
  dimensions: 512,
});
```

## 80: How do you compare two embeddings?

Use cosine similarity. Divide the dot product of the two vectors by the product of their lengths. Values near 1 mean the texts have similar meaning. For large sets, store the vectors in a vector index such as Azure AI Search instead of comparing in a loop.

## 81: How do you run a batch job with Azure OpenAI?

Write a JSONL file where each line has a custom_id, a method, a url and a body. Upload it with the files API using purpose batch, then create a batch that points to the file and sets completion_window to 24h. Poll the batch until it completes and download the output file. Use the custom_id to match each result to its request.

```js
import fs from "node:fs";

const file = await client.files.create({
  file: fs.createReadStream("requests.jsonl"),
  purpose: "batch",
});

console.log(file.id);
```

## 82: What is a model version and what does auto-update do?

A deployment runs a specific model version, such as a dated release. When a version is nearing retirement, the deployment can be set to update to the default version automatically, or it can stay on the version you chose. Automatic updates keep you current, but a new version can change output, so run your tests before you accept them.

## 83: What happens when a model is retired?

The retirement date is listed on the model retirements page. After it, the deployment stops serving requests for that model version and calls fail. Plan the move to a newer model well before the date, and run evaluations on the new version first.

## 84: How do you test code that calls Azure OpenAI without spending tokens?

Put the client behind a small wrapper or inject it into your functions, then replace it in tests with a fake that returns fixed objects. You can also use a mock HTTP server that returns recorded responses. Keep a few live tests that run only in a separate job, so the normal test run stays free and fast.

## 85: How do you handle errors that happen in the middle of a stream?

A stream can fail after some text has already been sent. Wrap the for await loop in try and catch, keep the partial text, and tell the user the reply was cut off. You can retry the whole request, but the user may then see the text twice, so decide on the behavior before you build the UI.

## 86: How do you limit concurrency when calling Azure OpenAI from Node.js?

Use a queue library, such as p-limit, or a simple semaphore, to cap the number of requests in flight. Choose the cap from your TPM quota and the average request size, not only from CPU or memory. This keeps the app from causing its own 429 errors.

## 87: How do you use the user field for abuse monitoring?

The user parameter takes an identifier for the end user, such as a hashed user ID. Azure uses it to spot misuse by one person or account without seeing a name. Send a stable, anonymous value, and never send an email address or a name in this field.

```js
const completion = await client.chat.completions.create({
  model: "my-gpt-4o",
  messages: [{ role: "user", content: "Hello" }],
  user: "user-7f3a9c",
});
```

## 88: How do you control costs for Azure OpenAI in a team project?

Set budgets and alerts in Cost Management on the resource group, cap max_completion_tokens in code, and trim the context you send. Track token use per feature or per tenant from the usage field in each response. Review the prompts that use the most tokens, since the fix is often a shorter system message or a smaller model.

## 89: What is the usage field in a response?

The usage object reports prompt_tokens, completion_tokens and total_tokens for the call. Newer responses also break down cached input tokens and reasoning tokens. You can store these numbers in your own database to build cost reports per user or per feature.

```js
console.log(completion.usage.prompt_tokens, completion.usage.completion_tokens);
```

## 90: How do you use prompt caching to lower cost?

Some models give a discount for input tokens that match a recent prompt prefix. To get the benefit, keep the static part of the prompt, such as the system message and tool definitions, at the start and put the changing user text at the end. The usage field shows how many input tokens were served from the cache.

## 91: What do reasoning models change in the request?

Reasoning models, such as the o-series, accept a reasoning_effort setting that controls how much thinking they do. They often reject a custom temperature and some older parameters. Their reply includes reasoning tokens that you pay for, even though you do not see them in the text. Use the developer role for instructions where the model supports it.

## 92: How do you use a Foundry model deployed in Bicep or ARM?

Declare a Microsoft.CognitiveServices/accounts/deployments resource as a child of the account. Set the model name and version, the sku name for the deployment type and the capacity in the sku block. Keep the deployment name in a parameter so the app config and infrastructure match.

## 93: How do you choose between Global Standard and Data Zone Standard?

Use Global Standard when data location rules allow it, since it has the broadest capacity and newest models. Use Data Zone Standard when your contract needs processing kept inside a zone. Both are pay-per-token, so the choice is mainly about residency and quota, not about price.

## 94: How do you move a Node.js app from an API key to Entra ID?

Assign the Cognitive Services OpenAI User role to the app identity. Replace the apiKey option with a token provider from DefaultAzureCredential and set the scope. Test locally with az login, deploy with a managed identity, and only then disable key access on the resource.

## 95: How does the openai package pick the right auth method?

Pass apiKey for key auth or azureADTokenProvider for Entra ID in the AzureOpenAI constructor. The two options are mutually exclusive in the SDK, so choose one. Keep the choice in one config function so the rest of the app does not care which one is used.

## 96: How do you add a second deployment for failover?

Deploy the same model in another region or resource and keep both names in config. Your code tries the primary first, and on a 429 or 5xx error after retries it sends the request to the secondary. Watch for differences in model version between the two, since the outputs may differ slightly.

## 97: How do you request more quota?

Open the quota page in the Foundry or Azure portal, pick the model, deployment type and region, and ask for the new TPM or PTU amount. Some requests are approved right away and others go through a review. Give a short reason and your expected traffic, since the review uses that to decide.

## 98: How do private endpoints change DNS?

When you create a private endpoint, you should also use a private DNS zone named privatelink.openai.azure.com, linked to your virtual network, so the name resolves to the private address. The resource name then resolves to a private IP inside your network. If DNS is wrong, the app gets the public address and the call fails when public access is off.

## 99: How do you keep Azure OpenAI traffic inside your network?

Create a private endpoint for the resource, link the private DNS zone to every network that needs access, and turn off public network access. Apps reached from outside the network need a gateway, such as Azure Front Door or Application Gateway, or a private route. Test name resolution from each subnet before you cut off public access.

## 100: When should you pick Azure OpenAI over the OpenAI API directly?

Pick Azure OpenAI when you need Azure features such as private networking, Entra ID sign-in, regional hosting, Azure billing and the Azure compliance programs your company already uses. The OpenAI API may be simpler if you do not need these and want the newest features first. Compare the models, limits and data terms for your use case before deciding.

# Advanced Questions (101-150)

## 101: How does Azure count tokens against TPM for a standard deployment?

The service counts the tokens of the prompt and the tokens the model generates, and it adds the max_completion_tokens value you asked for when it decides whether a request fits in the current minute. A large max_completion_tokens can therefore use up quota even when the reply is short. Setting a sensible cap per request protects both quota and cost.

## 102: What is spillover on PTU deployments?

Spillover lets a provisioned deployment send requests to standard pay-per-token capacity when all its PTUs are busy, instead of returning 429 errors. You turn it on in the deployment settings and pick a standard deployment to spill into. It keeps service up during bursts, but the overflow requests are billed at the pay-per-token price and can have different latency.

## 103: How would you design a token-aware rate limiter for a multi-tenant app?

Estimate the tokens of each request before you send it, using a tokenizer such as js-tiktoken for the same encoding as the model, plus the max_completion_tokens cap. Keep a token bucket per tenant and a shared bucket for the deployment, and reserve tokens before the call and correct the reserve with the real usage afterward. Return a clear 429 to your own users when their bucket is empty.

## 104: Why are LLM calls not safe to retry blindly?

A retry can cost tokens twice, and a timeout does not tell you whether the server finished the work. Non-streaming calls are not idempotent in the sense that you get a different reply each time. Retry only on errors that mean the request was not processed, such as 429 or 503, and set a budget so a bad prompt does not loop forever.

## 105: How do you design a retry strategy for 429 and 503 errors?

Use exponential backoff with full jitter, cap the total wait time, and honor the retry-after header when it is set. Count retries per request and stop after a small number. Log each retry with the deployment name so you can see whether the limit is the quota or a single hot spot.

## 106: How do you handle prompts longer than the context window?

Split the input into chunks that fit with room for the reply, then use a map-reduce pattern. Run one call per chunk to get a partial result, then combine those results in a final call. For retrieval workloads, pick the relevant chunks with embeddings instead of sending all of them.

## 107: How do you measure the quality of a model change before it goes live?

Build an evaluation set from real, labeled examples, run the old and new deployment on the same set, and compare scores such as groundedness, relevance and exact-match checks. Use the Foundry evaluation tools or your own scripts. Gate the rollout on the scores and keep a canary deployment for a small share of traffic.

## 108: How do you handle false positives from the content filter?

Log the content_filter_results with a request ID, but never show them to the user. Check whether the prompt has wording that looks harmful in isolation, such as medical or security questions. Adjust the system message, add context, or request a modified filter policy for your use case through the proper channel, rather than turning off checks in your own code.

## 109: How do you protect against prompt injection in a RAG app?

Treat retrieved text as data, not as instructions. Put the retrieved content in a clearly marked block in the prompt, tell the model to ignore instructions inside it, and turn on Prompt Shields for indirect attacks. Most of the real protection comes from limiting tools: a model that can only read a document cannot leak more than what it can read.

## 110: How do you limit the damage of a prompt injection that reaches a tool call?

Give each tool the least privilege it needs and require user confirmation for actions that change data or send messages. Validate tool arguments in your own code against an allow list, and never let the model choose a URL, a file path or an account ID without a check. Log every tool call with the user and the tenant.

## 111: How do you isolate tenant data in a shared RAG system?

Store each tenant's documents with a tenant ID field and enforce that filter in the search layer, not in the prompt. Pass the tenant ID from the authenticated session, never from the model output. For strict isolation, use a separate index or resource per tenant, which costs more but removes the risk of mixing data.

## 112: How do you enforce Entra ID only access across many apps?

Set disableLocalAuth on every Azure OpenAI resource, use Azure Policy to deny resources that allow key access, and add Conditional Access rules for the service principals and managed identities that call it. Audit the role assignments on a schedule. This turns a leaked key from a risk into a non-issue, because the key no longer works.

## 113: Why do you keep one DefaultAzureCredential instance per process?

The credential caches tokens and reuses the HTTP connection to the identity service. A new instance per request repeats the lookup chain, which can be slow, and it can trigger throttling from Entra ID. Build it once, and inject it so tests can replace it.

## 114: How would you design failover across regions for a chat product?

Run the same model in two regions behind a routing layer that knows the health and quota of each deployment. Use a circuit breaker per deployment that opens after repeated 429 or 5xx errors and closes after a probe succeeds. Keep the prompts and the model version the same in both regions, and test failover in a staging run, since outputs can differ slightly.

## 115: How do you choose between Global Standard, Data Zone and PTU for a product with spiky traffic?

Start with Global Standard, because it scales with demand and bills per token. If you need stable latency at high steady volume, add PTUs for the base load and let spillover or standard deployments handle the spikes. Data Zone is a choice you make for residency reasons, and it changes the quota pool. Compare the cost of the PTU base against the per-token cost of the same traffic.

## 116: How do you calculate the break-even point between PTU and pay-per-token?

Measure your average tokens per hour at the traffic level you expect, then price the same traffic at pay-per-token rates. Compare that with the hourly cost of the PTUs you need to serve the peak with headroom. If the reserved capacity is busy most of the day, PTU is cheaper. If it sits idle most of the day, pay-per-token is cheaper.

## 117: How do you build a fine-tuning pipeline for Azure OpenAI?

Collect examples in the chat JSONL format, clean and deduplicate them, and split them into training and validation sets. Upload the files with purpose fine-tune and create a fine-tuning job with the base model name. When the job completes, deploy the fine-tuned model, evaluate it against the base model, and keep the version in your config so you can roll back.

## 118: How do you add observability to Azure OpenAI calls?

Wrap each call in a span with OpenTelemetry, record the deployment, model, token counts, latency and finish reason as attributes, and avoid storing full prompts unless you have a privacy review. Follow the GenAI semantic conventions for attribute names where they exist. Send the traces to Application Insights or another backend and build dashboards per feature.

## 119: How do you handle structured output that fails validation?

Validate the parsed JSON against the same schema in your code. If it fails, send the errors back to the model in a short follow-up message and ask for a corrected reply, with a limit of one or two tries. Log the failures, since a pattern of failures usually points to a schema that is too strict or a prompt that is unclear.

## 120: What is modified abuse monitoring and when do you need it?

By default, Azure stores flagged prompts and completions for a short time for review. Customers with strict data rules can apply for modified abuse monitoring, which turns off that storage for approved use cases. Approval depends on your agreement and use case, so start this request early and do not design the product around it until it is approved.

## 121: What is the risk of data retention for stored responses?

When you use stored responses or conversation state, the service keeps data that you may need to delete under your privacy rules. Know the retention behavior for the feature and the resource, and build a delete path in your own system that also removes stored response IDs. Document the retention settings for your compliance team.

## 122: How do you version prompts in a production app?

Store prompts as versioned files or records with a version ID, and log the version with each request. Connect each version to an evaluation result, so you can see which prompt changed the output. Roll back by changing the version ID in config, not by editing code.

## 123: How do you design an abstraction over the deployment name?

Put the deployment name in a config map keyed by a logical name, such as chat-fast or embed-default. Your code asks for the logical name, and the config decides the real deployment and version. This lets you move to a newer model or a different region without changing the business logic.

## 124: How does the queue depth affect latency for a rate-limited deployment?

When the deployment is near its quota, requests can wait in your own queue, and the time in that queue adds to the response time. Measure the queue time separately from the model time. If the queue grows, shed low-priority work, add capacity or move the work to a batch job.

## 125: How does a Batch job differ from a real-time request for error handling?

A batch job runs asynchronously and reports the result per request in the output file, so one bad request does not stop the job. Each line has a custom_id and either a response or an error. Check the error file as well as the output file, and resubmit only the failed lines with their original custom_id values.

## 126: How do you migrate from the classic api-version API to the v1 API?

Change the base URL to the resource endpoint with /openai/v1/ at the end, and remove the deployment and api-version settings from the client. Send the deployment name as the model in each call. Test the streaming and tool call paths separately, because the request and response details can differ slightly between the two APIs.

```js
// Before: classic AzureOpenAI client
// const client = new AzureOpenAI({ endpoint, apiKey, apiVersion: "2024-10-21", deployment: "my-gpt-4o" });

// After: v1 client with the standard OpenAI class
const client = new OpenAI({
  baseURL: `${endpoint}/openai/v1/`,
  apiKey,
});
```

## 127: How does the Azure AI model inference API relate to Azure OpenAI?

The model inference API is a shared endpoint that serves models from several providers under one request format, so you can switch models without changing the client. Azure OpenAI is the OpenAI-specific API with OpenAI request shapes. Pick the inference API when you use many providers, and Azure OpenAI when you want the OpenAI SDK and its features without changes.

## 128: How do you govern quota across many teams and subscriptions?

Use one resource or subscription per team or environment for clear cost and quota boundaries, then set budgets and alerts on each. Use Azure Policy to set allowed models, regions and deployment types. Track the quota usage per deployment in a dashboard and review requests for quota increases every month.

## 129: What happens when the content filter stops a streamed reply?

The service can stop a stream after some text has been sent, and the last chunk carries a finish reason that shows the filter ran. Your client sees a partial reply with no error in some cases. Check the finish reason on every stream, and treat a filtered stream as incomplete so the user does not read a cut-off answer as the full result.

## 130: How do you protect the API key when calling from a browser?

You should not call Azure OpenAI from a browser with a key, because anyone can read it in the page. Put a backend in front, such as an Azure Function or an API Management gateway, that holds the credential, checks the user's session, and forwards the request. Apply rate limits and size limits in the gateway.

## 131: How do you use Azure API Management in front of Azure OpenAI?

API Management can hold the backend credential, so clients never see the key or use Entra ID directly. Its policies can limit tokens per subscription, route requests across backends and log usage. Use the token limit policy for LLM traffic, and check its current name and options in the APIM docs.

## 132: How do you handle a leaked API key?

Regenerate the leaked key right away, update the apps that use the other key, and review the activity log and the usage metrics for the time since the leak. Remove the key from the repository history, and turn on secret scanning. Move the apps to Entra ID so this problem does not repeat.

## 133: What is the impact of a long reasoning request on a web server?

A long reasoning request keeps a connection open for many seconds or minutes, which can tie up worker threads or exceed proxy timeouts. Run long jobs in a background worker or use the background option of the Responses API if your version supports it. Stream the progress to the browser, and set the server and gateway timeouts to match.

## 134: How do you test a private endpoint setup?

From a virtual machine inside the network, resolve the resource host name and check that it returns a private IP address. Send a test request with public network access turned off, and confirm that a request from outside the network fails. Add these checks to your deployment pipeline so a DNS change is caught early.

## 135: How do you design a hub and spoke network for Azure OpenAI?

Put the private endpoint and the private DNS zone in a shared hub network, and link the DNS zone to each spoke that needs access. Route traffic from spokes through the hub firewall when your policy requires it. Keep the resource and its endpoint in one place so the DNS records do not conflict.

## 136: How do you pick the right embedding dimensions for a vector index?

Choose the smallest size that keeps recall high on your test queries. Shorter vectors reduce index size and search time, but recall can drop for hard queries. Measure recall at a few sizes, such as 256, 512 and 1024, on a labeled set before you set the index schema.

## 137: How do you keep a vector index up to date?

Track a content hash for each chunk, re-embed only the chunks whose hash changed, and delete the vectors of removed documents. Store the embedding model name and version with each vector, so you can find and rebuild the old vectors after a model change. Run this as a scheduled job or on document events.

## 138: How do you handle the change from one embedding model to another?

Vectors from different models are not comparable, so you must re-embed the whole corpus into a new index. Build the new index next to the old one, run queries against both on your evaluation set, and then switch the alias. Keep the old index until the switch is stable, so you can roll back.

## 139: How do you chunk documents for retrieval?

Split on meaningful boundaries such as headings and paragraphs, with a size near a few hundred tokens and a small overlap. Keep the title or section path in each chunk so the retrieved text makes sense alone. Test chunk sizes with your evaluation set, because the best size depends on the documents.

## 140: How do you debug a request that failed in production?

Get the request ID from the response headers, which the support team uses to find the call in the service logs. Check the deployment name, the API version or the v1 path, the status code, the error code and the token count. Reproduce the call with the same payload in a test script, using a safe copy of the prompt.

## 141: How do you load test an Azure OpenAI deployment?

Test against a staging deployment with the same model and deployment type, using a ramp of concurrent requests and real prompt sizes. Measure the 429 rate, time to first token and total latency at each step. Stop at the point where errors rise, and use that number to plan quota and retry settings.

## 142: What is the responsible AI part of the work?

Azure OpenAI has transparency notes and a responsible use policy, and you are expected to do your own risk review for your use case. Add a system message that sets scope, add user feedback and reporting paths, and test with a red team set that covers misuse. Keep records of your checks for audits.

## 143: How do you handle a model that gives confident but wrong answers?

Ground the model in retrieved sources and require it to cite them, then check the citations in code. Add an evaluation for groundedness, and show the sources to the user so they can check. For high-risk answers, route the output to a human review step.

## 144: How do you spot the cause of a latency spike?

Split the time into queue time in your app, network time, time to first token and generation time. A spike in queue time points to your own concurrency or quota. A spike in time to first token points to load on the deployment or a region problem. A spike in generation time often means longer outputs, so check the average completion tokens.

## 145: How would you respond to a sudden wave of 429 errors in production?

Confirm the deployment and the metric in Azure Monitor, then lower concurrency and shed low-priority work. Turn on the failover route to a second deployment if you have one, and tell support and the product team. After the incident, review the traffic pattern and set the quota or PTU size to match real peaks.

## 146: How would you move a chatbot off a retiring model with no downtime?

Deploy the new model next to the old one, run the evaluation set on both, and send a small share of live traffic to the new deployment using a feature flag. Increase the share as the scores and error rates hold up, then switch the default and keep the old deployment until the retirement date has passed. Watch the logs for behavior changes that the tests missed.

## 147: How would you design a cost dashboard for many features and tenants?

Record each call's deployment, feature, tenant, input tokens, output tokens and reasoning or cached tokens in your own store. Convert the tokens to cost with the current price per model and deployment type. Show cost per tenant, cost per feature and cost per request, and alert when one tenant's share grows fast.

## 148: How do you choose between Azure OpenAI and a self-hosted open model for a regulated product?

Azure OpenAI gives you managed hosting, Entra ID, private networking and Azure compliance programs, with no GPU operations for you. A self-hosted model gives you full control of the weights and data path, but you carry the cost of hardware, scaling and security patches. Compare the data terms, the model quality on your evaluation set and the total cost, and choose the option your compliance team can sign off on.

## 149: How would you secure a backend that uses Azure OpenAI for a public API?

Put the backend behind API Management or a gateway, authenticate users with your identity provider, and never expose the Azure credential. Apply per-user rate and token limits, input size limits and content checks before the call. Log requests with user and tenant IDs, and review the logs for abuse.

## 150: How would you plan the rollout of a new AI feature to one million users?

Start with a small cohort, measure quality, cost, latency and error rates, then grow the rollout in steps. Size the quota or PTUs from the measured peak, add a second region for failover and a batch path for background work. Have a kill switch in the feature flags, a rollback plan for the prompt and model versions, and an on-call playbook for 429 and content filter spikes.
