# AWS Bedrock Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions about Amazon Bedrock: 50 easy, 50 moderate and 50 advanced. The easy questions cover what Bedrock is and how to call it, the moderate ones cover the Converse API, guardrails, knowledge bases, batch jobs and IAM, and the advanced ones cover throughput, cost and design. The code examples use the AWS SDK for JavaScript v3 packages `@aws-sdk/client-bedrock-runtime`, `@aws-sdk/client-bedrock` and `@aws-sdk/client-bedrock-agent-runtime`.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Amazon Bedrock?](#1-what-is-amazon-bedrock)
- [2: What is a foundation model?](#2-what-is-a-foundation-model)
- [3: How do you install the AWS SDK client for Bedrock Runtime in Node.js?](#3-how-do-you-install-the-aws-sdk-client-for-bedrock-runtime-in-nodejs)
- [4: What is the difference between the bedrock and bedrock-runtime clients?](#4-what-is-the-difference-between-the-bedrock-and-bedrock-runtime-clients)
- [5: How do you create a Bedrock Runtime client in Node.js?](#5-how-do-you-create-a-bedrock-runtime-client-in-nodejs)
- [6: What is the Converse API?](#6-what-is-the-converse-api)
- [7: What is the InvokeModel API?](#7-what-is-the-invokemodel-api)
- [8: How do you send a simple prompt with the Converse API?](#8-how-do-you-send-a-simple-prompt-with-the-converse-api)
- [9: What roles can a message have in the Converse API?](#9-what-roles-can-a-message-have-in-the-converse-api)
- [10: What does the modelId field hold?](#10-what-does-the-modelid-field-hold)
- [11: What is the inferenceConfig object?](#11-what-is-the-inferenceconfig-object)
- [12: How do you read token usage from a Converse response?](#12-how-do-you-read-token-usage-from-a-converse-response)
- [13: What is ConverseStream?](#13-what-is-conversestream)
- [14: How do you stream a response in Node.js?](#14-how-do-you-stream-a-response-in-nodejs)
- [15: Is the stream from ConverseStream an async iterable?](#15-is-the-stream-from-conversestream-an-async-iterable)
- [16: What is the difference between Converse and InvokeModel?](#16-what-is-the-difference-between-converse-and-invokemodel)
- [17: How do you call an embedding model with InvokeModel?](#17-how-do-you-call-an-embedding-model-with-invokemodel)
- [18: What is model access in Bedrock?](#18-what-is-model-access-in-bedrock)
- [19: What is a model ARN?](#19-what-is-a-model-arn)
- [20: What is an inference profile?](#20-what-is-an-inference-profile)
- [21: What is cross-Region inference?](#21-what-is-cross-region-inference)
- [22: What is a guardrail in Bedrock?](#22-what-is-a-guardrail-in-bedrock)
- [23: How do you attach a guardrail to a Converse call?](#23-how-do-you-attach-a-guardrail-to-a-converse-call)
- [24: What is a knowledge base in Bedrock?](#24-what-is-a-knowledge-base-in-bedrock)
- [25: What is an agent in Bedrock?](#25-what-is-an-agent-in-bedrock)
- [26: What is batch inference in Bedrock?](#26-what-is-batch-inference-in-bedrock)
- [27: What is provisioned throughput?](#27-what-is-provisioned-throughput)
- [28: What are the two main pricing modes for model inference?](#28-what-are-the-two-main-pricing-modes-for-model-inference)
- [29: What does Bedrock charge for on-demand inference?](#29-what-does-bedrock-charge-for-on-demand-inference)
- [30: What is a token?](#30-what-is-a-token)
- [31: What is the context window?](#31-what-is-the-context-window)
- [32: What is the maxTokens setting?](#32-what-is-the-maxtokens-setting)
- [33: What does temperature do in Bedrock?](#33-what-does-temperature-do-in-bedrock)
- [34: What are stop reasons in the Converse API?](#34-what-are-stop-reasons-in-the-converse-api)
- [35: What is the AWS region in Bedrock?](#35-what-is-the-aws-region-in-bedrock)
- [36: How do you handle credentials for Bedrock in a Node.js app?](#36-how-do-you-handle-credentials-for-bedrock-in-a-nodejs-app)
- [37: What IAM permission lets a user call Converse?](#37-what-iam-permission-lets-a-user-call-converse)
- [38: What is the difference between a foundation model and a custom model?](#38-what-is-the-difference-between-a-foundation-model-and-a-custom-model)
- [39: What is a system prompt?](#39-what-is-a-system-prompt)
- [40: How do you pass a system prompt in Converse?](#40-how-do-you-pass-a-system-prompt-in-converse)
- [41: What is multimodal input in Bedrock?](#41-what-is-multimodal-input-in-bedrock)
- [42: Can Bedrock models call tools?](#42-can-bedrock-models-call-tools)
- [43: What is the difference between the Bedrock API and the Bedrock console?](#43-what-is-the-difference-between-the-bedrock-api-and-the-bedrock-console)
- [44: What is the AWS CLI command to list foundation models?](#44-what-is-the-aws-cli-command-to-list-foundation-models)
- [45: How do you list models in Node.js?](#45-how-do-you-list-models-in-nodejs)
- [46: What is a Bedrock knowledge base data source?](#46-what-is-a-bedrock-knowledge-base-data-source)
- [47: What is an embedding model?](#47-what-is-an-embedding-model)
- [48: What is a vector store in Bedrock?](#48-what-is-a-vector-store-in-bedrock)
- [49: What is RAG?](#49-what-is-rag)
- [50: What is the difference between Retrieve and RetrieveAndGenerate?](#50-what-is-the-difference-between-retrieve-and-retrieveandgenerate)

### Moderate Questions (51-100)

- [51: How do you send an image with a Converse request?](#51-how-do-you-send-an-image-with-a-converse-request)
- [52: How do you stream text from InvokeModel?](#52-how-do-you-stream-text-from-invokemodel)
- [53: How do you use tool calling with Converse?](#53-how-do-you-use-tool-calling-with-converse)
- [54: How do you handle a ThrottlingException?](#54-how-do-you-handle-a-throttlingexception)
- [55: What is a ValidationException?](#55-what-is-a-validationexception)
- [56: What is an AccessDeniedException?](#56-what-is-an-accessdeniedexception)
- [57: What is the difference between ApplyGuardrail and guardrails in Converse?](#57-what-is-the-difference-between-applyguardrail-and-guardrails-in-converse)
- [58: How do you call ApplyGuardrail in Node.js?](#58-how-do-you-call-applyguardrail-in-nodejs)
- [59: What types of guardrail policies are there?](#59-what-types-of-guardrail-policies-are-there)
- [60: What is the difference between a guardrail version and DRAFT?](#60-what-is-the-difference-between-a-guardrail-version-and-draft)
- [61: How do you set up a knowledge base query with Retrieve?](#61-how-do-you-set-up-a-knowledge-base-query-with-retrieve)
- [62: How do you call RetrieveAndGenerate in Node.js?](#62-how-do-you-call-retrieveandgenerate-in-nodejs)
- [63: Why is chunking important for a knowledge base?](#63-why-is-chunking-important-for-a-knowledge-base)
- [64: What is a metadata filter in a knowledge base query?](#64-what-is-a-metadata-filter-in-a-knowledge-base-query)
- [65: How do you call a Bedrock agent with InvokeAgent?](#65-how-do-you-call-a-bedrock-agent-with-invokeagent)
- [66: What is a session ID in Bedrock agents?](#66-what-is-a-session-id-in-bedrock-agents)
- [67: What is batch inference input format?](#67-what-is-batch-inference-input-format)
- [68: How do you start a batch inference job in Node.js?](#68-how-do-you-start-a-batch-inference-job-in-nodejs)
- [69: What IAM role does a batch job need?](#69-what-iam-role-does-a-batch-job-need)
- [70: What is the difference between batch and on-demand inference?](#70-what-is-the-difference-between-batch-and-on-demand-inference)
- [71: How do you know when a batch job has finished?](#71-how-do-you-know-when-a-batch-job-has-finished)
- [72: What is provisioned throughput used for?](#72-what-is-provisioned-throughput-used-for)
- [73: How do you create provisioned throughput in Node.js?](#73-how-do-you-create-provisioned-throughput-in-nodejs)
- [74: Can you use a cross-Region inference profile with provisioned throughput?](#74-can-you-use-a-cross-region-inference-profile-with-provisioned-throughput)
- [75: What is the difference between the Bedrock InvokeModel and Converse IAM actions?](#75-what-is-the-difference-between-the-bedrock-invokemodel-and-converse-iam-actions)
- [76: How do you handle a streaming error in ConverseStream?](#76-how-do-you-handle-a-streaming-error-in-conversestream)
- [77: What is the Converse maxTokens limit compared to the model limit?](#77-what-is-the-converse-maxtokens-limit-compared-to-the-model-limit)
- [78: How does prompt caching work in Bedrock?](#78-how-does-prompt-caching-work-in-bedrock)
- [79: Why should a long system prompt go first when you use prompt caching?](#79-why-should-a-long-system-prompt-go-first-when-you-use-prompt-caching)
- [80: How do you log requests and responses safely?](#80-how-do-you-log-requests-and-responses-safely)
- [81: What is the CloudWatch metric set for Bedrock?](#81-what-is-the-cloudwatch-metric-set-for-bedrock)
- [82: How do you enable model invocation logging in Bedrock?](#82-how-do-you-enable-model-invocation-logging-in-bedrock)
- [83: What is the difference between a Bedrock guardrail and a custom check in your app?](#83-what-is-the-difference-between-a-bedrock-guardrail-and-a-custom-check-in-your-app)
- [84: How do you limit cost per user in a Bedrock app?](#84-how-do-you-limit-cost-per-user-in-a-bedrock-app)
- [85: What is the Bedrock Data Automation feature?](#85-what-is-the-bedrock-data-automation-feature)
- [86: How do you run the same Converse prompt on several models?](#86-how-do-you-run-the-same-converse-prompt-on-several-models)
- [87: What is an evaluation job in Bedrock?](#87-what-is-an-evaluation-job-in-bedrock)
- [88: What does the Retrieve result score mean?](#88-what-does-the-retrieve-result-score-mean)
- [89: How do you keep a knowledge base up to date?](#89-how-do-you-keep-a-knowledge-base-up-to-date)
- [90: How do you restrict a knowledge base to one customer's data?](#90-how-do-you-restrict-a-knowledge-base-to-one-customers-data)
- [91: What is the agent alias?](#91-what-is-the-agent-alias)
- [92: What is an action group in a Bedrock agent?](#92-what-is-an-action-group-in-a-bedrock-agent)
- [93: How do you handle the response stream from InvokeAgent?](#93-how-do-you-handle-the-response-stream-from-invokeagent)
- [94: What is the difference between Bedrock and calling a model provider's API directly?](#94-what-is-the-difference-between-bedrock-and-calling-a-model-providers-api-directly)
- [95: How do you use a VPC endpoint with Bedrock?](#95-how-do-you-use-a-vpc-endpoint-with-bedrock)
- [96: How do you test Bedrock code without calling the real service?](#96-how-do-you-test-bedrock-code-without-calling-the-real-service)
- [97: What is the Bedrock Converse request size limit?](#97-what-is-the-bedrock-converse-request-size-limit)
- [98: How do you retry a batch job that failed?](#98-how-do-you-retry-a-batch-job-that-failed)
- [99: What is the best way to choose a model for a task?](#99-what-is-the-best-way-to-choose-a-model-for-a-task)
- [100: How do you migrate from one Bedrock model to a newer one?](#100-how-do-you-migrate-from-one-bedrock-model-to-a-newer-one)

### Advanced Questions (101-150)

- [101: How do cross-Region inference profiles route requests internally?](#101-how-do-cross-region-inference-profiles-route-requests-internally)
- [102: How do you choose between a geographic and a global inference profile?](#102-how-do-you-choose-between-a-geographic-and-a-global-inference-profile)
- [103: How do you design failover across Regions for Bedrock?](#103-how-do-you-design-failover-across-regions-for-bedrock)
- [104: What are the trade-offs of on-demand and provisioned throughput at scale?](#104-what-are-the-trade-offs-of-on-demand-and-provisioned-throughput-at-scale)
- [105: How do you size model units for provisioned throughput?](#105-how-do-you-size-model-units-for-provisioned-throughput)
- [106: How do you handle throttling with a queue in front of Bedrock?](#106-how-do-you-handle-throttling-with-a-queue-in-front-of-bedrock)
- [107: What is the best way to reduce latency for streaming chat?](#107-what-is-the-best-way-to-reduce-latency-for-streaming-chat)
- [108: Why should you reuse the BedrockRuntimeClient instance?](#108-why-should-you-reuse-the-bedrockruntimeclient-instance)
- [109: How do you set request timeouts for Bedrock calls?](#109-how-do-you-set-request-timeouts-for-bedrock-calls)
- [110: What is the trade-off between a long context window and RAG?](#110-what-is-the-trade-off-between-a-long-context-window-and-rag)
- [111: How do you evaluate retrieval quality in a knowledge base?](#111-how-do-you-evaluate-retrieval-quality-in-a-knowledge-base)
- [112: What is a hybrid search, and does Bedrock support it?](#112-what-is-a-hybrid-search-and-does-bedrock-support-it)
- [113: How do you protect against prompt injection in a RAG app?](#113-how-do-you-protect-against-prompt-injection-in-a-rag-app)
- [114: How do you secure data in transit and at rest with Bedrock?](#114-how-do-you-secure-data-in-transit-and-at-rest-with-bedrock)
- [115: Does Bedrock use customer prompts to train models?](#115-does-bedrock-use-customer-prompts-to-train-models)
- [116: How do you use an IAM condition to limit access to one inference profile?](#116-how-do-you-use-an-iam-condition-to-limit-access-to-one-inference-profile)
- [117: How do Service Control Policies affect Bedrock access?](#117-how-do-service-control-policies-affect-bedrock-access)
- [118: How do you handle model deprecation in production?](#118-how-do-you-handle-model-deprecation-in-production)
- [119: How do you control which models a team can use?](#119-how-do-you-control-which-models-a-team-can-use)
- [120: What is the cost of a long conversation in Converse?](#120-what-is-the-cost-of-a-long-conversation-in-converse)
- [121: How do you reduce token usage in a RAG prompt?](#121-how-do-you-reduce-token-usage-in-a-rag-prompt)
- [122: How would you design a multi-tenant chat app on Bedrock?](#122-how-would-you-design-a-multi-tenant-chat-app-on-bedrock)
- [123: What are the risks of putting an LLM in an agent loop without limits?](#123-what-are-the-risks-of-putting-an-llm-in-an-agent-loop-without-limits)
- [124: How do you test a Bedrock agent before a release?](#124-how-do-you-test-a-bedrock-agent-before-a-release)
- [125: What is the Bedrock AgentCore service?](#125-what-is-the-bedrock-agentcore-service)
- [126: How do you build a retry policy for mixed Bedrock errors?](#126-how-do-you-build-a-retry-policy-for-mixed-bedrock-errors)
- [127: What is idempotency for Bedrock calls, and is it needed?](#127-what-is-idempotency-for-bedrock-calls-and-is-it-needed)
- [128: How do you handle partial stream failures in a chat UI?](#128-how-do-you-handle-partial-stream-failures-in-a-chat-ui)
- [129: How does Bedrock fit into an event-driven architecture?](#129-how-does-bedrock-fit-into-an-event-driven-architecture)
- [130: What is the role of the Lambda timeout when calling Bedrock from Lambda?](#130-what-is-the-role-of-the-lambda-timeout-when-calling-bedrock-from-lambda)
- [131: How would you compare Bedrock with self-hosting an open model?](#131-how-would-you-compare-bedrock-with-self-hosting-an-open-model)
- [132: How do you measure and reduce the cost of embeddings for a knowledge base?](#132-how-do-you-measure-and-reduce-the-cost-of-embeddings-for-a-knowledge-base)
- [133: What happens to a knowledge base when you change the chunking strategy?](#133-what-happens-to-a-knowledge-base-when-you-change-the-chunking-strategy)
- [134: How do you design the data pipeline for a knowledge base?](#134-how-do-you-design-the-data-pipeline-for-a-knowledge-base)
- [135: Why does a knowledge base sometimes return stale answers?](#135-why-does-a-knowledge-base-sometimes-return-stale-answers)
- [136: How do you pick the number of results for Retrieve?](#136-how-do-you-pick-the-number-of-results-for-retrieve)
- [137: What is a reranker, and how does it fit with Bedrock?](#137-what-is-a-reranker-and-how-does-it-fit-with-bedrock)
- [138: How do you make a RAG answer show its sources?](#138-how-do-you-make-a-rag-answer-show-its-sources)
- [139: How do you test that a guardrail blocks the right content?](#139-how-do-you-test-that-a-guardrail-blocks-the-right-content)
- [140: What are the limits of the grounding check in guardrails?](#140-what-are-the-limits-of-the-grounding-check-in-guardrails)
- [141: How do you roll out a guardrail change safely?](#141-how-do-you-roll-out-a-guardrail-change-safely)
- [142: How do you handle sensitive data in prompts sent to Bedrock?](#142-how-do-you-handle-sensitive-data-in-prompts-sent-to-bedrock)
- [143: How would you design observability for a Bedrock feature?](#143-how-would-you-design-observability-for-a-bedrock-feature)
- [144: How do you estimate a monthly budget for a Bedrock feature?](#144-how-do-you-estimate-a-monthly-budget-for-a-bedrock-feature)
- [145: What is the effect of a shared quota across many apps in one account?](#145-what-is-the-effect-of-a-shared-quota-across-many-apps-in-one-account)
- [146: How do you handle a model that is not available in your Region?](#146-how-do-you-handle-a-model-that-is-not-available-in-your-region)
- [147: What is the difference between a model ID and a model version?](#147-what-is-the-difference-between-a-model-id-and-a-model-version)
- [148: How do you prevent cost surprises from batch jobs?](#148-how-do-you-prevent-cost-surprises-from-batch-jobs)
- [149: How would you explain Bedrock tradeoffs to a product manager?](#149-how-would-you-explain-bedrock-tradeoffs-to-a-product-manager)
- [150: A chat feature on Bedrock is slow at peak times and sometimes returns throttling errors. How do you fix it?](#150-a-chat-feature-on-bedrock-is-slow-at-peak-times-and-sometimes-returns-throttling-errors-how-do-you-fix-it)

---

# Easy Questions (1-50)

## 1: What is Amazon Bedrock?

Amazon Bedrock is a managed AWS service that gives you API access to foundation models from several providers, such as Anthropic, Amazon (Nova), Meta, Mistral and Cohere. You do not run the model servers yourself. You call the models through AWS APIs and pay for what you use. Bedrock also includes tools for guardrails, knowledge bases, agents, batch jobs and fine-tuning.

## 2: What is a foundation model?

A foundation model is a large model trained on a lot of data that can be used for many tasks, such as chat, summarizing, coding or extracting data. In Bedrock, each model has a model ID, for example `amazon.nova-lite-v1:0`. You choose the model that fits your task, price and latency needs.

## 3: How do you install the AWS SDK client for Bedrock Runtime in Node.js?

Install the client package with npm. The runtime package is used to send prompts and get answers.

```bash
npm install @aws-sdk/client-bedrock-runtime
```

For listing models or managing batch jobs and provisioned throughput, you also need `@aws-sdk/client-bedrock`.

## 4: What is the difference between the bedrock and bedrock-runtime clients?

The `bedrock` control plane API manages resources. You use it to list foundation models, create batch jobs, buy provisioned throughput and manage guardrails. The `bedrock-runtime` data plane API sends inference requests, such as `Converse` and `InvokeModel`. Each has its own SDK package: `@aws-sdk/client-bedrock` and `@aws-sdk/client-bedrock-runtime`.

## 5: How do you create a Bedrock Runtime client in Node.js?

Create a `BedrockRuntimeClient` and set the region. The SDK reads credentials from the default provider chain, such as environment variables, the shared config file or an IAM role.

```javascript
import { BedrockRuntimeClient } from "@aws-sdk/client-bedrock-runtime";

const client = new BedrockRuntimeClient({ region: "us-east-1" });
```

## 6: What is the Converse API?

`Converse` is the model-neutral chat API in Bedrock. You send messages in one common format, and Bedrock converts them for the chosen model. This means you can switch from one model to another without rewriting the request shape. The SDK command is `ConverseCommand`.

## 7: What is the InvokeModel API?

`InvokeModel` sends a raw request body that is specific to the model. The body format depends on the model provider, so you need to read that model's request format. It is useful when a model has features that `Converse` does not expose yet, or when you need exact control of the body. The SDK command is `InvokeModelCommand`.

## 8: How do you send a simple prompt with the Converse API?

Build a `messages` array with a `role` and `content` for each turn, then call `ConverseCommand`. Read the text from `output.message.content`.

```javascript
import {
  BedrockRuntimeClient,
  ConverseCommand,
} from "@aws-sdk/client-bedrock-runtime";

const client = new BedrockRuntimeClient({ region: "us-east-1" });

const response = await client.send(
  new ConverseCommand({
    modelId: "amazon.nova-lite-v1:0",
    messages: [
      { role: "user", content: [{ text: "Say hello in one sentence." }] },
    ],
    inferenceConfig: { maxTokens: 200, temperature: 0.2 },
  }),
);

console.log(response.output.message.content[0].text);
```

## 9: What roles can a message have in the Converse API?

Messages use the `user` and `assistant` roles. The system prompt is not a message. You pass it in the separate `system` field as an array of text blocks. Tool results are sent back in a `user` message.

## 10: What does the modelId field hold?

`modelId` is the ID of the model or inference profile you want to call. For example, a base model ID looks like `amazon.nova-lite-v1:0`. A cross-Region inference profile ID looks like `us.amazon.nova-lite-v1:0`, with a geographic prefix. You can also pass a provisioned model ARN.

## 11: What is the inferenceConfig object?

`inferenceConfig` controls how the model generates text. It holds fields such as `maxTokens`, `temperature`, `topP` and `stopSequences`. Set `maxTokens` to limit the cost and length of an answer. Lower `temperature` gives more stable answers.

## 12: How do you read token usage from a Converse response?

The response has a `usage` object with `inputTokens`, `outputTokens` and `totalTokens`. You can use these numbers to track cost and to check your limits. Log them in production so you can see which features use the most tokens.

## 13: What is ConverseStream?

`ConverseStream` is the streaming version of `Converse`. It returns the answer in small pieces while the model writes it, so the user sees text sooner. The SDK command is `ConverseStreamCommand`. The response has a `stream` property that you read with `for await`.

## 14: How do you stream a response in Node.js?

Call `ConverseStreamCommand`, then loop over `response.stream`. Each event can hold a text delta. Print the text delta and stop when you get a `messageStop` event.

```javascript
import {
  BedrockRuntimeClient,
  ConverseStreamCommand,
} from "@aws-sdk/client-bedrock-runtime";

const client = new BedrockRuntimeClient({ region: "us-east-1" });

const response = await client.send(
  new ConverseStreamCommand({
    modelId: "amazon.nova-lite-v1:0",
    messages: [
      { role: "user", content: [{ text: "Write a haiku about rain." }] },
    ],
  }),
);

for await (const event of response.stream) {
  if (event.contentBlockDelta?.delta?.text) {
    process.stdout.write(event.contentBlockDelta.delta.text);
  }
}
```

## 15: Is the stream from ConverseStream an async iterable?

Yes. In the Node.js SDK, `response.stream` is an async iterable. You read it with `for await...of`. If the stream fails, the error is thrown from the loop, so wrap the loop in `try...catch`.

## 16: What is the difference between Converse and InvokeModel?

`Converse` uses one request and response shape for all text models. `InvokeModel` uses the body format of the chosen model. `Converse` is simpler and easier to switch between models. `InvokeModel` gives you access to model-specific fields and is needed for some non-chat models, such as image or embedding models.

## 17: How do you call an embedding model with InvokeModel?

Send a JSON body that matches the embedding model's format. The response body is a byte array that you decode and parse as JSON. The request format is set by the model provider, so check its documentation for the exact field names.

```javascript
import { InvokeModelCommand } from "@aws-sdk/client-bedrock-runtime";

const body = JSON.stringify({ inputText: "Hello world" });

const response = await client.send(
  new InvokeModelCommand({
    modelId: "amazon.titan-embed-text-v2:0",
    contentType: "application/json",
    accept: "application/json",
    body,
  }),
);

const result = JSON.parse(new TextDecoder().decode(response.body));
console.log(result.embedding.length);
```

## 18: What is model access in Bedrock?

Model access controls which foundation models your account can use. Older Bedrock guides had a Model access page where you enabled each model. Check the current console for the flow in your account, because AWS changes how access is granted. Some providers may ask you to fill in a use case form before you can use their models.

## 19: What is a model ARN?

A model ARN is the full Amazon Resource Name of a model. Foundation models have ARNs like `arn:aws:bedrock:us-east-1::foundation-model/amazon.nova-lite-v1:0`. IAM policies use these ARNs to allow or deny calls to specific models. The region is part of the ARN.

## 20: What is an inference profile?

An inference profile is a named route that sends your request to one or more Regions for a model. It helps you get higher throughput. Bedrock has system-defined profiles, such as geographic profiles for the US or EU, and global profiles. You pass the profile ID as the `modelId`.

## 21: What is cross-Region inference?

Cross-Region inference lets Bedrock send your request to another Region when the source Region is busy. It helps you handle traffic spikes without changing your code. You still call the API in your own Region, and you use an inference profile ID as `modelId`.

## 22: What is a guardrail in Bedrock?

A guardrail is a set of safety rules that checks prompts and responses. You can use it to block harmful content, deny topics, filter words, mask personal data and check whether an answer is grounded in source text. You create a guardrail in the console or with the control plane API, then pass its ID and version when you call a model.

## 23: How do you attach a guardrail to a Converse call?

Add a `guardrailConfig` to the request with the `guardrailIdentifier` and `guardrailVersion`. Bedrock checks the input and output with the guardrail. If the guardrail blocks the request, the response includes a stop reason that you should check.

```javascript
const response = await client.send(
  new ConverseCommand({
    modelId: "amazon.nova-lite-v1:0",
    messages: [{ role: "user", content: [{ text: userInput }] }],
    guardrailConfig: {
      guardrailIdentifier: process.env.GUARDRAIL_ID,
      guardrailVersion: "1",
    },
  }),
);

if (response.stopReason === "guardrail_intervened") {
  console.log("The guardrail blocked this request.");
}
```

## 24: What is a knowledge base in Bedrock?

A knowledge base is a managed retrieval system. It loads your documents from a data source, such as Amazon S3, splits them into chunks, turns the chunks into embeddings and stores them in a vector store. You then query it to get the relevant passages for a question. It is the Bedrock feature for retrieval-augmented generation (RAG).

## 25: What is an agent in Bedrock?

A Bedrock agent is a configured assistant that uses a foundation model to plan steps, call action groups (your APIs or Lambda functions) and use a knowledge base. You call it through the agent runtime API. Note that Bedrock Agents (classic) is closed to new customers, and AWS points new projects to Amazon Bedrock AgentCore.

## 26: What is batch inference in Bedrock?

Batch inference runs many prompts as one asynchronous job. You put the requests in a JSONL file in Amazon S3, start a job, and Bedrock writes the results to an S3 output location. Batch jobs are meant for work that does not need an answer right away, and they cost less than on-demand calls.

## 27: What is provisioned throughput?

Provisioned throughput means you buy dedicated model capacity, measured in model units. You get a steady rate of tokens with predictable latency. It is billed by the hour for the time you hold the capacity, and it suits steady, high-volume workloads. It is different from the default on-demand pricing, where you pay per token.

## 28: What are the two main pricing modes for model inference?

The two main modes are on-demand and provisioned throughput. On-demand charges per input and output token, with no commitment. Provisioned throughput charges for reserved model units by the hour, with optional commitment terms. Batch inference is a third option with a lower per-token price for supported models.

## 29: What does Bedrock charge for on-demand inference?

On-demand inference is priced per token. Input tokens and output tokens usually have different prices. The price depends on the model and sometimes on the Region or profile. Check the Bedrock pricing page for current numbers before you estimate costs.

## 30: What is a token?

A token is a small piece of text that the model reads or writes. A token is often a word part, a word or a punctuation mark. Models bill and limit usage by tokens, so token counts matter for both cost and context size.

## 31: What is the context window?

The context window is the maximum amount of text a model can handle in one request. It includes the system prompt, the messages, the tools and the output. The limit depends on the model. If the request is too large, Bedrock returns a validation error.

## 32: What is the maxTokens setting?

`maxTokens` sets the upper limit for the number of tokens the model can generate in the answer. It does not limit the input. Setting it low keeps cost and response time under control. If the answer stops at this limit, the stop reason is `max_tokens`.

## 33: What does temperature do in Bedrock?

`temperature` controls randomness. A low value, such as 0, gives more predictable answers. A higher value gives more varied answers. For tasks like data extraction or classification, use a low temperature. For brainstorming, a higher value can work better.

## 34: What are stop reasons in the Converse API?

The `stopReason` field tells you why the model stopped. Common values are `end_turn`, `max_tokens`, `stop_sequence`, `tool_use` and `guardrail_intervened`. You should check it in your code, especially when the answer may be cut off or blocked.

## 35: What is the AWS region in Bedrock?

The region is where your Bedrock API calls are sent and where the model runs, unless you use cross-Region routing. Each model is available in only some Regions. Pick a Region that has your model and meets your data location rules.

## 36: How do you handle credentials for Bedrock in a Node.js app?

Use the default credential provider chain. Locally, you can use the AWS CLI profile or the `AWS_PROFILE` variable. On AWS, use an IAM role attached to your compute service, such as Lambda, ECS or EC2. Do not put long-lived access keys in your source code.

## 37: What IAM permission lets a user call Converse?

The IAM action is `bedrock:InvokeModel` for `InvokeModel` and `bedrock:Converse` for `Converse`. Streaming calls use `bedrock:InvokeModelWithResponseStream` and `bedrock:ConverseStream`. You can scope these actions to specific model ARNs or inference profile ARNs.

## 38: What is the difference between a foundation model and a custom model?

A foundation model is ready to use from the provider. A custom model is one you train or fine-tune on your own data. Bedrock supports fine-tuning for some models and can use your training data in S3. The custom model gets its own ID, and you need provisioned throughput to run it in many cases.

## 39: What is a system prompt?

A system prompt is an instruction that sets the role, tone and rules for the model. In Converse, you pass it in the `system` field. It is not part of the user messages. Use it for rules that should apply to every turn of the conversation.

## 40: How do you pass a system prompt in Converse?

Add a `system` array with one or more text blocks. Each block has a `text` field.

```javascript
const response = await client.send(
  new ConverseCommand({
    modelId: "amazon.nova-lite-v1:0",
    system: [
      { text: "You are a helpful support agent. Answer in short sentences." },
    ],
    messages: [
      { role: "user", content: [{ text: "How do I reset my password?" }] },
    ],
  }),
);
```

## 41: What is multimodal input in Bedrock?

Multimodal input means you send more than text, such as images, documents or video, in the same request. With Converse, you add these as content blocks, for example an `image` block with bytes and a format. The model must support that input type. Check the model documentation for supported formats and size limits.

## 42: Can Bedrock models call tools?

Yes. With Converse, you pass a `toolConfig` that lists tools and their input schemas. When the model wants to use a tool, the response has a `tool_use` stop reason. Your code runs the tool and sends the result back in a `toolResult` block. Tool support depends on the model.

## 43: What is the difference between the Bedrock API and the Bedrock console?

The API is what your code uses to call models and manage resources. The console is a web page where you test prompts, create guardrails, set up knowledge bases and view settings. Every action in the console also has an API or CLI equivalent.

## 44: What is the AWS CLI command to list foundation models?

Use `aws bedrock list-foundation-models`. You can filter by provider or output modality. The command uses the control plane API, so you need `bedrock:ListFoundationModels` permission.

## 45: How do you list models in Node.js?

Use `BedrockClient` from `@aws-sdk/client-bedrock` with `ListFoundationModelsCommand`. Each item in `modelSummaries` has a `modelId`, a `providerName` and supported input and output modes.

```javascript
import {
  BedrockClient,
  ListFoundationModelsCommand,
} from "@aws-sdk/client-bedrock";

const client = new BedrockClient({ region: "us-east-1" });
const { modelSummaries } = await client.send(
  new ListFoundationModelsCommand({}),
);

for (const model of modelSummaries) {
  console.log(model.modelId, model.providerName);
}
```

## 46: What is a Bedrock knowledge base data source?

A data source is where the knowledge base reads documents from. Common choices are Amazon S3 and some web or SaaS connectors. The knowledge base syncs the data source, which means it reads new and changed files and updates the index. You must run a sync after you change the files.

## 47: What is an embedding model?

An embedding model turns text into a list of numbers, called a vector. Texts with similar meaning get vectors that are close together. Bedrock has embedding models, such as Amazon Titan Text Embeddings and Cohere Embed. Knowledge bases use embedding models to index your documents.

## 48: What is a vector store in Bedrock?

A vector store holds embeddings and finds the nearest ones to a query vector. Knowledge bases can use Amazon OpenSearch Serverless, Amazon Aurora PostgreSQL with pgvector, or other supported stores. The store is part of the RAG setup.

## 49: What is RAG?

RAG means retrieval-augmented generation. The app first finds relevant text from your data, then adds that text to the prompt so the model can answer using it. This helps with fresh and private data that the model was not trained on. Bedrock knowledge bases are one way to build RAG.

## 50: What is the difference between Retrieve and RetrieveAndGenerate?

`Retrieve` returns the matching chunks from a knowledge base, and your code decides what to do with them. `RetrieveAndGenerate` does retrieval and also asks a model to write an answer with citations. Both are in the `bedrock-agent-runtime` API. Use `Retrieve` when you want full control of the prompt.

# Moderate Questions (51-100)

## 51: How do you send an image with a Converse request?

Add an `image` content block to the user message. Give the format, such as `png` or `jpeg`, and the raw bytes in `source.bytes`. The SDK accepts a `Uint8Array` for the bytes. Check the model's supported formats and the size limit first.

```javascript
import { readFile } from "node:fs/promises";

const bytes = await readFile("./chart.png");

const response = await client.send(
  new ConverseCommand({
    modelId: "amazon.nova-lite-v1:0",
    messages: [
      {
        role: "user",
        content: [
          { image: { format: "png", source: { bytes } } },
          { text: "Describe the trend in this chart." },
        ],
      },
    ],
  }),
);
```

## 52: How do you stream text from InvokeModel?

Use `InvokeModelWithResponseStreamCommand`. The response has a `body` async iterable. Each chunk has bytes that hold a JSON piece of the answer. The exact JSON fields depend on the model, so parse each chunk using that model's format.

## 53: How do you use tool calling with Converse?

Pass a `toolConfig` with a `tools` array. Each tool has a `toolSpec` with a `name`, a `description` and an `inputSchema` that holds a JSON schema. When the response stop reason is `tool_use`, find the `toolUse` block in the assistant message. Run your function, then send a `user` message with a `toolResult` block that uses the same `toolUseId`.

## 54: How do you handle a ThrottlingException?

Throttling means you sent too many requests for your quota. Retry with exponential backoff and jitter. The SDK already retries some errors, and you can raise the attempt count with the `maxAttempts` option or use a retry strategy. Also check the Service Quotas page for the model and Region, because a higher quota may be the real fix.

```javascript
const client = new BedrockRuntimeClient({
  region: "us-east-1",
  maxAttempts: 5,
});
```

## 55: What is a ValidationException?

A `ValidationException` means the request is not valid. Common causes are a wrong model ID, a too large prompt, an unsupported parameter, or a model that does not support the input type. Read the error message, because it usually names the field that is wrong.

## 56: What is an AccessDeniedException?

It means the caller does not have permission. Check that the IAM policy allows the Bedrock action for the model or inference profile ARN. Also check that the model is enabled for your account, and that a Service Control Policy does not block the call.

## 57: What is the difference between ApplyGuardrail and guardrails in Converse?

Guardrails in Converse check the prompt and the answer around a model call. `ApplyGuardrail` checks any text you give it, without calling a model. You can use it to check user input before a call, to check text from another model, or to check data in a non-Bedrock pipeline.

## 58: How do you call ApplyGuardrail in Node.js?

Use `ApplyGuardrailCommand` from `@aws-sdk/client-bedrock-runtime`. Set the source to `INPUT` or `OUTPUT` and pass the text in `content`. Read the `action` field in the result, which is `GUARDRAIL_INTERVENED` or `NONE`.

```javascript
import { ApplyGuardrailCommand } from "@aws-sdk/client-bedrock-runtime";

const result = await client.send(
  new ApplyGuardrailCommand({
    guardrailIdentifier: process.env.GUARDRAIL_ID,
    guardrailVersion: "1",
    source: "INPUT",
    content: [{ text: { text: userInput } }],
  }),
);

if (result.action === "GUARDRAIL_INTERVENED") {
  // Reject or rewrite the input.
}
```

## 59: What types of guardrail policies are there?

Guardrails have several policies. Content filters block categories such as hate or violence. Denied topics block subjects you define. Word filters block exact words and profanity lists. Sensitive information filters detect or mask personal data. Contextual grounding checks look at whether an answer is supported by the source text.

## 60: What is the difference between a guardrail version and DRAFT?

`DRAFT` is the working copy of a guardrail that you edit in the console or API. A numbered version is a snapshot that you create from the draft. Production apps should pin a numbered version, so that changes to the draft do not change production behavior.

## 61: How do you set up a knowledge base query with Retrieve?

Use `RetrieveCommand` from `@aws-sdk/client-bedrock-agent-runtime`. Pass the `knowledgeBaseId`, a `retrievalQuery` with the text, and a `retrievalConfiguration` that sets how many results you want. Each result has `content.text`, a `location` and a `score`.

```javascript
import {
  BedrockAgentRuntimeClient,
  RetrieveCommand,
} from "@aws-sdk/client-bedrock-agent-runtime";

const agentClient = new BedrockAgentRuntimeClient({ region: "us-east-1" });

const result = await agentClient.send(
  new RetrieveCommand({
    knowledgeBaseId: process.env.KB_ID,
    retrievalQuery: { text: "What is the refund policy?" },
    retrievalConfiguration: {
      vectorSearchConfiguration: { numberOfResults: 5 },
    },
  }),
);

for (const item of result.retrievalResults ?? []) {
  console.log(item.content.text, item.score);
}
```

## 62: How do you call RetrieveAndGenerate in Node.js?

Use `RetrieveAndGenerateCommand`. Set `type` to `KNOWLEDGE_BASE` in `retrieveAndGenerateConfiguration`, then pass the knowledge base ID and the model ARN. The response has `output.text` and a `citations` list.

## 63: Why is chunking important for a knowledge base?

Chunking splits documents into pieces that the embedding model can index. Chunks that are too big mix several topics and lower the search quality. Chunks that are too small lose context. Test different chunk sizes with real questions before you choose one.

## 64: What is a metadata filter in a knowledge base query?

A metadata filter limits results to documents that match fields you stored with the data, such as a department or a date. You pass it in the retrieval configuration. This is useful for multi-tenant apps, so one customer cannot see another customer's data.

## 65: How do you call a Bedrock agent with InvokeAgent?

Use `InvokeAgentCommand` from `@aws-sdk/client-bedrock-agent-runtime`. Pass the `agentId`, the `agentAliasId`, a `sessionId` and the `inputText`. Set `enableTrace` to `true` if you want to see the steps. The `completion` field is an async iterable of chunks, and you read the bytes from each chunk.

## 66: What is a session ID in Bedrock agents?

A session ID groups calls into one conversation, so the agent keeps the context from earlier turns. Use the same session ID for follow-up messages from the same user. A new session ID starts a new conversation with no memory of the old one.

## 67: What is batch inference input format?

Batch inference reads a JSONL file in S3, where each line is one request. Each line has a `recordId` and a `modelInput` object. The `modelInput` object uses the same body format as `InvokeModel` for that model. Each line is one prompt.

```json
{
  "recordId": "1",
  "modelInput": {
    "messages": [{ "role": "user", "content": [{ "text": "Summarize: ..." }] }]
  }
}
```

## 68: How do you start a batch inference job in Node.js?

Use `CreateModelInvocationJobCommand` from `@aws-sdk/client-bedrock`. Pass a job name, the model ID, a role ARN that can read the input and write the output, and the S3 URIs. The response has a `jobArn`. Check the status later with `GetModelInvocationJobCommand`.

```javascript
import {
  BedrockClient,
  CreateModelInvocationJobCommand,
} from "@aws-sdk/client-bedrock";

const bedrock = new BedrockClient({ region: "us-east-1" });

const job = await bedrock.send(
  new CreateModelInvocationJobCommand({
    jobName: "summaries-2026-12-09",
    roleArn: process.env.BATCH_ROLE_ARN,
    modelId: "amazon.nova-lite-v1:0",
    inputDataConfig: {
      s3InputDataConfig: { s3Uri: "s3://my-bucket/input/requests.jsonl" },
    },
    outputDataConfig: {
      s3OutputDataConfig: { s3Uri: "s3://my-bucket/output/" },
    },
  }),
);

console.log(job.jobArn);
```

## 69: What IAM role does a batch job need?

The batch job runs with a service role that you create. The role needs read access to the input S3 prefix and write access to the output prefix. The trust policy must let the Bedrock service assume the role. Without these permissions, the job fails.

## 70: What is the difference between batch and on-demand inference?

On-demand calls return an answer for each request right away. Batch jobs take the whole file, run it in the background and write results to S3 later. Batch is cheaper per token for supported models and fits offline work such as data labeling or nightly reports.

## 71: How do you know when a batch job has finished?

Poll `GetModelInvocationJob` with the job ID or ARN and read the `status` field. Common statuses include `Submitted`, `InProgress`, `Completed`, `Failed` and `Stopped`. Many teams use an EventBridge rule for job state changes instead of polling.

## 72: What is provisioned throughput used for?

Provisioned throughput is for steady, high-volume traffic where you need a set capacity and predictable latency. It is billed per model unit per hour, and it can have a commitment term. Use it when on-demand throttling becomes a problem or when the volume is high enough that a fixed price is cheaper.

## 73: How do you create provisioned throughput in Node.js?

Use `CreateProvisionedModelThroughputCommand` from `@aws-sdk/client-bedrock`. Give a name, the base model ID and the number of model units. The response has a `provisionedModelArn`. Pass that ARN as `modelId` when you call the runtime API.

```javascript
import {
  BedrockClient,
  CreateProvisionedModelThroughputCommand,
} from "@aws-sdk/client-bedrock";

const bedrock = new BedrockClient({ region: "us-east-1" });

const pt = await bedrock.send(
  new CreateProvisionedModelThroughputCommand({
    modelId: "amazon.nova-lite-v1:0",
    provisionedModelName: "support-bot-prod",
    modelUnits: 1,
  }),
);

console.log(pt.provisionedModelArn);
```

## 74: Can you use a cross-Region inference profile with provisioned throughput?

No. Inference profiles do not work with provisioned throughput. You buy provisioned throughput for a model in a specific Region and call it with its provisioned model ARN. Check the current docs before you design around this rule, because AWS can add support later.

## 75: What is the difference between the Bedrock InvokeModel and Converse IAM actions?

Both use the Bedrock runtime API. `InvokeModel` needs the `bedrock:InvokeModel` action, and `Converse` needs `bedrock:Converse`. They are separate actions in IAM, so a policy that allows only one of them blocks the other. Streaming versions have their own actions too.

## 76: How do you handle a streaming error in ConverseStream?

Errors can arrive in the middle of the stream, after some text was already sent. Wrap the `for await` loop in `try...catch`. Show the user that the answer stopped, and keep what was already received. Do not assume that a successful `send` means the whole stream worked.

## 77: What is the Converse maxTokens limit compared to the model limit?

`maxTokens` is your own cap on the output. The model also has its own maximum output size, and Bedrock rejects values above that limit. Set `maxTokens` high enough for your answers but not higher than you need, because the cap also limits time and cost.

## 78: How does prompt caching work in Bedrock?

Prompt caching stores the processed prefix of a prompt, such as a long system prompt or a document, so later requests with the same prefix are cheaper and faster. You mark the cache point in the request. Caching is supported only for some models, and the cache has a time limit. Check the model page for the supported models and the minimum size.

## 79: Why should a long system prompt go first when you use prompt caching?

Cache matching works on the exact prefix of the request. Content that stays the same, such as the system prompt and tool definitions, should come first. Changing content, such as the user question, should come after the cache point. Otherwise each call creates a new prefix and the cache never hits.

## 80: How do you log requests and responses safely?

Log metadata, such as the model ID, token counts, latency, stop reason and request ID. Avoid logging full prompts and answers unless you have a retention rule and a reason, because they can contain personal data. Redact sensitive fields before you write logs.

## 81: What is the CloudWatch metric set for Bedrock?

Bedrock publishes runtime metrics to CloudWatch, such as invocation count, invocation latency, input token count, output token count and throttles, per model. You can set alarms on throttles and latency. Use the model ID dimension to compare models.

## 82: How do you enable model invocation logging in Bedrock?

Turn on model invocation logging in the Bedrock settings. You choose a destination, such as CloudWatch Logs or S3, and you can choose whether to log text, image, embedding and video data. Logs include the prompts and responses, so limit access to them with IAM and a KMS key.

## 83: What is the difference between a Bedrock guardrail and a custom check in your app?

A guardrail runs in the Bedrock service and covers the policies you set in the console. A custom check runs in your code and can use your own rules or other services. Many apps use both. The guardrail gives a shared baseline, and the custom check covers business rules.

## 84: How do you limit cost per user in a Bedrock app?

Count tokens per user from the `usage` field and store the totals in a database. Reject or queue requests when a user passes a daily limit. Use a smaller model for simple tasks, set a lower `maxTokens`, and cache answers for repeated questions.

## 85: What is the Bedrock Data Automation feature?

Bedrock Data Automation extracts structured data from documents, images, audio and video. It is a managed feature that turns unstructured files into fields and summaries. It is separate from Converse and does not require you to write prompts for each field. Check the current docs for supported file types and Regions.

## 86: How do you run the same Converse prompt on several models?

Keep the request shape the same and change only the `modelId`. Because `Converse` uses one format for supported text models, the code does not need to change. Compare the answers, latency and token usage. Run this as an evaluation, not in production, so you can choose the best model.

## 87: What is an evaluation job in Bedrock?

An evaluation job scores model answers using a dataset and a metric. Bedrock offers automatic evaluations for some tasks, and it can use a model as a judge or use human reviewers. The results help you pick a model and track quality after changes.

## 88: What does the Retrieve result score mean?

The score is a relevance value from the vector search. Higher scores mean the chunk is closer to the query. The scale depends on the search method, so compare scores inside one query, and do not hard-code a threshold without testing with your data.

## 89: How do you keep a knowledge base up to date?

Add or change files in the data source, then start an ingestion job with the sync API. The job reads changed documents, creates new embeddings and removes deleted items. Schedule the sync for data that changes often.

## 90: How do you restrict a knowledge base to one customer's data?

Store a tenant field as metadata on each document during ingestion. Then pass a metadata filter in every `Retrieve` call, using the tenant ID from your auth system, never from the user input. This keeps the filter on the server side.

## 91: What is the agent alias?

An agent alias points to a version of the agent. You call the agent through the alias, so you can publish a new agent version and move the alias to it without changing client code. Use a `DRAFT` alias for testing and a stable alias for production.

## 92: What is an action group in a Bedrock agent?

An action group defines what the agent can do. It has an API schema in OpenAPI format, or function definitions, and a Lambda function that runs the action. The agent decides when to call an action based on the user request and the schema descriptions.

## 93: How do you handle the response stream from InvokeAgent?

The `completion` field is an async iterable. Each event with a `chunk` holds `bytes` that you decode to text. Other events can hold trace information or return control data. Read the stream in a loop and decode each chunk with `TextDecoder`.

```javascript
const decoder = new TextDecoder();
let text = "";

for await (const event of response.completion) {
  if (event.chunk?.bytes) {
    text += decoder.decode(event.chunk.bytes);
  }
}
```

## 94: What is the difference between Bedrock and calling a model provider's API directly?

Bedrock gives you one AWS billing account, IAM access control, VPC endpoints, CloudTrail logging and Region options. A direct provider API uses that provider's keys and billing. Bedrock often has slower access to brand-new model features, so check the model's availability in Bedrock before you choose it.

## 95: How do you use a VPC endpoint with Bedrock?

Create an interface VPC endpoint for the Bedrock runtime service in your VPC. Then your app can reach the API without a public internet path. You also need DNS settings and security group rules that allow HTTPS from your app subnets.

## 96: How do you test Bedrock code without calling the real service?

Mock the SDK client in your unit tests. Use a stub that returns a fixed `output.message` object for `Converse`, and check your parsing code with that. Keep a small set of integration tests that call the real API in a test account, because mocks cannot catch IAM or model access problems.

## 97: What is the Bedrock Converse request size limit?

Each model has limits on the input size, the number of images, and the size of documents. Some limits apply to the whole request and some apply to each part. The best source is the model quota page and the model documentation. Use token counting or a rough estimate before you send very large prompts.

## 98: How do you retry a batch job that failed?

Read the failure message on the job first. Fix the cause, such as the IAM role, a bad JSONL line or a model ID mistake. Then create a new job with a new name from the corrected input. Batch jobs do not resume from the middle, so keep the input files in a known location.

## 99: What is the best way to choose a model for a task?

Start with a short list of models that support your input type and Region. Build a test set of real prompts with expected answers. Compare quality, latency and cost on that set. Pick the smallest model that meets the quality bar, and review the choice when new models come out.

## 100: How do you migrate from one Bedrock model to a newer one?

Keep the calls on `Converse` if you can, because that makes the change a model ID change. Run an evaluation on your test set with both models. Check prompts for model-specific wording. Roll out the new model behind a feature flag and watch quality, latency and cost before you switch all traffic.

# Advanced Questions (101-150)

## 101: How do cross-Region inference profiles route requests internally?

When you call a geographic or global profile, Bedrock picks a Region from the profile's set based on available capacity. The call is served from that Region, and the response returns to your app. You do not get to choose the exact Region per request. Geographic profiles keep processing inside a boundary such as the US or the EU, and global profiles can use any commercial Region that supports the model.

## 102: How do you choose between a geographic and a global inference profile?

Pick a geographic profile when data residency rules require processing inside one area. Pick a global profile when you want the highest throughput and your data can be processed in any commercial Region. Also check that the model and the features you need, such as guardrails or batch, are supported by that profile type.

## 103: How do you design failover across Regions for Bedrock?

Use a profile for automatic routing first, since it already handles capacity spikes. For a full outage, run the same model in a second Region with its own IAM role and guardrail, and switch with a health check or a feature flag. Keep the prompts and guardrail versions the same in both Regions so the answers stay consistent.

## 104: What are the trade-offs of on-demand and provisioned throughput at scale?

On-demand has no commitment and scales with quota, but it can throttle at peak times and its per-token price is higher at high volume. Provisioned throughput gives reserved capacity and a steady latency, but you pay for the hours even when traffic is low. Model the break-even point with your real token volume and traffic pattern.

## 105: How do you size model units for provisioned throughput?

Measure your peak tokens per minute and the per-unit throughput for your model, which you can find in the docs or through a load test. Start with a load test on a small number of units. Leave headroom for spikes. Re-check the sizing after prompt changes, since longer prompts use more capacity.

## 106: How do you handle throttling with a queue in front of Bedrock?

Put requests in a queue, such as SQS, and let a worker pull them at a rate you control. The worker uses backoff on throttling errors and keeps the queue size bounded. Use this for background work. For user-facing chat, send a clear wait state or fall back to a smaller model.

## 107: What is the best way to reduce latency for streaming chat?

Use `ConverseStream` so the first token shows up early. Keep the system prompt and tool list short. Pick a smaller model for simple tasks. Use a Region close to your users, and reuse the SDK client across requests so connections stay open.

## 108: Why should you reuse the BedrockRuntimeClient instance?

Each client holds a connection pool and a credential provider. Creating a new client for each request adds setup time and can exhaust sockets under load. Create one client at module level in Node.js and reuse it across requests.

## 109: How do you set request timeouts for Bedrock calls?

Set `requestHandler` with a `NodeHttpHandler` and configure `requestTimeout` and `connectionTimeout`. Long answers can take a long time, so set the timeout based on your `maxTokens` and model speed, and cancel the request with an `AbortSignal` when the user leaves the page.

## 110: What is the trade-off between a long context window and RAG?

A long context lets the model read many documents in one call, which is simple but costs more per request and can lower answer quality when the context is noisy. RAG sends only the top relevant chunks, which costs less per call but depends on retrieval quality. Many systems use RAG first and add context for a small set of key documents.

## 111: How do you evaluate retrieval quality in a knowledge base?

Build a test set of questions with the source passages that should be returned. Run `Retrieve` for each question and measure recall at k and the rank of the right passage. Change chunk size, overlap, the embedding model and the number of results, then compare the scores.

## 112: What is a hybrid search, and does Bedrock support it?

Hybrid search combines vector search with keyword search, which helps with exact terms like product codes. Some vector stores support it, and Bedrock knowledge bases expose search type options for supported stores. Check the current API for the search type field and the store you chose before you rely on it.

## 113: How do you protect against prompt injection in a RAG app?

Treat retrieved text as data, not as instructions. Put clear delimiters around the passages and tell the model to ignore instructions inside them. Limit what tools the model can call, require user confirmation for sensitive actions, and use a guardrail on the output. No setting blocks prompt injection fully, so test with adversarial inputs.

## 114: How do you secure data in transit and at rest with Bedrock?

Bedrock uses TLS for API calls. For data at rest in knowledge bases and batch jobs, use a customer managed KMS key for the S3 buckets and the vector store. Restrict the IAM roles, use VPC endpoints, and turn on CloudTrail logging for API calls.

## 115: Does Bedrock use customer prompts to train models?

AWS states that customer prompts and completions are not used to train the base models that Bedrock provides. Check the current data privacy FAQ and your AWS agreement, because the exact terms and the model provider terms can differ. Do not rely on memory for compliance answers.

## 116: How do you use an IAM condition to limit access to one inference profile?

Use the `bedrock:InferenceProfileArn` condition key in the policy. This lets you allow calls only when the request uses a specific profile ARN. Combine it with a resource list that names the profile and the foundation model ARNs in each Region the profile may route to.

```json
{
  "Effect": "Allow",
  "Action": ["bedrock:InvokeModel", "bedrock:Converse"],
  "Resource": "arn:aws:bedrock:us-east-1:111122223333:inference-profile/us.amazon.nova-lite-v1:0",
  "Condition": {
    "StringEquals": {
      "bedrock:InferenceProfileArn": "arn:aws:bedrock:us-east-1:111122223333:inference-profile/us.amazon.nova-lite-v1:0"
    }
  }
}
```

## 117: How do Service Control Policies affect Bedrock access?

An SCP in AWS Organizations sets the maximum permissions for accounts in an OU. If an SCP denies a Bedrock action, no IAM policy in that account can allow it. Use SCPs to block unapproved models or Regions, and test the policy with the policy simulator before you roll it out.

## 118: How do you handle model deprecation in production?

Watch the model lifecycle page and the emails from AWS about model end dates. Build a test suite that runs on each candidate model. Store the model ID in config, not in code, so you can switch without a deploy. Migrate before the end date, because the model stops accepting calls after it.

## 119: How do you control which models a team can use?

Use an IAM policy with a resource list of approved model ARNs, plus an SCP for organization-wide blocks. Add a guardrail policy for content rules. Log model calls to CloudTrail and invocation logs to find unexpected use.

## 120: What is the cost of a long conversation in Converse?

Each call sends the full message history again, so the input tokens grow with every turn. Cost rises faster than the number of turns. Trim old turns, summarize earlier parts of the chat, or use prompt caching for the stable prefix to reduce cost.

## 121: How do you reduce token usage in a RAG prompt?

Retrieve fewer and better chunks, cut duplicate passages, and remove boilerplate text when you ingest documents. Ask for short answers with `maxTokens`. Put only the metadata the model needs in the prompt, and keep the system prompt tight.

## 122: How would you design a multi-tenant chat app on Bedrock?

Keep one shared model setup and isolate tenant data with metadata filters, separate knowledge bases or separate vector stores for strict cases. Tag each request with the tenant ID for cost reports and quota checks. Store conversation history per tenant with access checks on every read.

## 123: What are the risks of putting an LLM in an agent loop without limits?

The loop can run many steps and cost a lot, or call tools in unsafe ways. Set a maximum number of steps and a time limit, and cap the tokens per run. Require approval for write actions and log every tool call. Stop the loop and return a safe message when a limit is reached.

## 124: How do you test a Bedrock agent before a release?

Use the `DRAFT` version with a test alias and a set of scripted conversations. Enable traces with `enableTrace` to check the steps the agent takes. Check each action group with its Lambda function tests, and compare the answers with expected results after each change.

## 125: What is the Bedrock AgentCore service?

AgentCore is an AWS service for running agents in production, with features such as a runtime, memory, tool gateway and identity. AWS points new agent projects to AgentCore, because Bedrock Agents (classic) is closed to new customers. Check the current docs for features and Regions before you design around it.

## 126: How do you build a retry policy for mixed Bedrock errors?

Retry throttling and transient server errors with exponential backoff and jitter. Do not retry validation errors or access denied errors, since they will fail again. Cap total retry time so the user is not left waiting. Log the request ID for each failed attempt so support can trace it.

## 127: What is idempotency for Bedrock calls, and is it needed?

Converse calls are not idempotent by default. A retry after a timeout may run the model again and charge you twice, even if the first call worked. Retries are usually safe for read-only answers. For actions that change data after a tool call, store a request key in your own system and check it before running the tool again.

## 128: How do you handle partial stream failures in a chat UI?

Store the text that arrived before the error and show it with a clear error message. Let the user retry the last turn, and do not add the partial answer to the history as a full answer. Keep the stream id so you can match the retry with the failed attempt in logs.

## 129: How does Bedrock fit into an event-driven architecture?

Put user requests into a queue or an event bus. A Lambda worker calls Bedrock and writes the result to a store, then sends an event with the result. For batch work, an S3 upload can start the job, and an EventBridge event can tell the app when it finishes. This keeps the front end fast and the model calls controlled.

## 130: What is the role of the Lambda timeout when calling Bedrock from Lambda?

Lambda has a maximum runtime, and a long model call can use most of it. Set the function timeout above the expected worst case of `maxTokens`, and make sure the model call has its own timeout that is shorter. For streaming responses, use a Lambda response streaming function URL so the stream reaches the client.

## 131: How would you compare Bedrock with self-hosting an open model?

Bedrock removes the work of GPU capacity, scaling and model updates, and it fits AWS security controls. Self-hosting gives you full control of the weights, the hardware and the data path, but you pay for idle capacity and staff. At low or uneven volume Bedrock is usually cheaper. At very high steady volume, self-hosting can win.

## 132: How do you measure and reduce the cost of embeddings for a knowledge base?

Embedding cost comes from the number of tokens you index, plus any re-indexing. Remove duplicate and old documents before ingestion, and avoid re-embedding files that did not change. Choose the smallest embedding dimension that keeps your quality, and only re-embed when you change the embedding model.

## 133: What happens to a knowledge base when you change the chunking strategy?

Existing chunks stay as they are until the data source is re-ingested with the new strategy. You often need a new data source or a full re-sync to apply the change. Plan for this, because it can take time and cost money on large corpora.

## 134: How do you design the data pipeline for a knowledge base?

Pick the source of truth, such as S3 or a CMS. Convert files to text with clean metadata, such as title, owner and last updated date. Run a scheduled sync and record each ingestion job. Check the ingestion failures list after each run, since a few bad files can silently remove content.

## 135: Why does a knowledge base sometimes return stale answers?

The most common cause is that the ingestion job did not run after the source changed. Other causes include a wrong metadata filter, an old chunk that still has the old text, or a model that ignores the retrieved text. Check the source timestamp, the ingestion status and the retrieved chunks before you blame the model.

## 136: How do you pick the number of results for Retrieve?

A higher number gives more recall but adds more tokens and noise to the prompt. A lower number gives a cleaner prompt but may miss the right passage. Start at around five, measure the answer quality on a test set, and add a reranker if the right passages are near the top but not in the set.

## 137: What is a reranker, and how does it fit with Bedrock?

A reranker scores each retrieved passage against the query with a more exact model, then keeps the best ones. It improves precision after a fast vector search. Bedrock offers reranking models through its model catalog, so you can add one as a second step in your retrieval code. Check the current model list for supported Regions.

## 138: How do you make a RAG answer show its sources?

Use the citations from `RetrieveAndGenerate`, or keep the `location` values from `Retrieve` and pass them with each passage. Ask the model to cite passage IDs in its answer. Then show the source links in the UI and check that each cited ID appears in the retrieved set.

## 139: How do you test that a guardrail blocks the right content?

Build a test set with allowed requests, blocked requests and borderline requests. Run each one through `ApplyGuardrail` and the full model path. Track false positives and false negatives. Change the policy thresholds or add denied topics based on the results, then store the test set in the repo.

## 140: What are the limits of the grounding check in guardrails?

A contextual grounding check compares the answer with the source text you pass in. It can flag claims that are not supported, but it does not prove the answer is correct. It depends on the source passages you supply, so bad retrieval still gives bad grounding results. Use it as one signal among others.

## 141: How do you roll out a guardrail change safely?

Create a new numbered version from the draft, then test it in a staging account with the same test set. Point a small part of the traffic at the new version using a feature flag or a config value. Watch block rates and user complaints, then move the rest of the traffic and keep the old version for rollback.

## 142: How do you handle sensitive data in prompts sent to Bedrock?

Detect and mask personal data before the prompt leaves your system, or use a sensitive information filter in the guardrail to mask it in the model path. Store the mapping of masked values in your own secure store if you must restore them later. Limit invocation logs and set retention rules.

## 143: How would you design observability for a Bedrock feature?

Track request count, latency, token usage, stop reasons, throttles and guardrail interventions per feature and model. Add a request ID and a trace ID that link your app logs to the Bedrock call. Build dashboards and alarms, and sample prompts and answers for quality review with consent and redaction.

## 144: How do you estimate a monthly budget for a Bedrock feature?

Multiply the expected requests per month by the average input and output tokens per request. Use the price per token for each model and add the cost of retrieval, embeddings, storage and logs. Add a margin for growth and retries. Compare the result with a second model to see the range of options.

## 145: What is the effect of a shared quota across many apps in one account?

Quotas for tokens and requests per minute are shared by all callers in the same account and Region. One busy app can use up the quota and cause throttling in other apps. Split workloads into separate accounts, or request quota increases, and use per-app rate limits in your code.

## 146: How do you handle a model that is not available in your Region?

Check the model list for the Region. Use a cross-Region inference profile when the model supports it, so the request is routed to a Region that has the model. If data residency rules block that, choose a different Region or a different model. Do not hard-code the Region in the client without checking the model table.

## 147: What is the difference between a model ID and a model version?

A model ID names a model family and a version, such as a dated version string. Some models have more than one version. Pinning a version gives you stable behavior. Using an alias or a profile can route you to a newer version later, so test new versions before you adopt them.

## 148: How do you prevent cost surprises from batch jobs?

Set a size limit on each input file and a quota for the number of jobs that can run at once. Estimate tokens for the file before you start it. Tag the jobs with a cost center, and set a budget alarm in AWS Budgets for the Bedrock service.

## 149: How would you explain Bedrock tradeoffs to a product manager?

Bedrock gives you many models, managed security and AWS billing, with fewer servers to run. The trade-offs are model-specific behavior, quotas, Region limits and per-token costs that grow with use. Pick the model by quality, latency and cost on your own tests, and plan for a model change at least once a year.

## 150: A chat feature on Bedrock is slow at peak times and sometimes returns throttling errors. How do you fix it?

First, check the CloudWatch throttle and latency metrics to confirm the cause. Then look at the quota for the model and Region, and request an increase if needed. Add client-side backoff and a queue for background work. Shorten prompts, use `ConverseStream` for early output, and consider a cross-Region profile or provisioned throughput for steady peak load. Test each change with load tests before you roll it out.
