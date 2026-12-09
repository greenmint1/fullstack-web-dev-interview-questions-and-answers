# AWS API Gateway Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The answers cover the three API types in API Gateway (REST APIs, HTTP APIs and WebSocket APIs) and the current limits and features, including response streaming for REST APIs. Code examples are JavaScript on Node.js with AWS SDK v3 and Lambda handlers in ES module style.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Amazon API Gateway?](#1-what-is-amazon-api-gateway)
- [2: What types of APIs does API Gateway offer?](#2-what-types-of-apis-does-api-gateway-offer)
- [3: When would you pick an HTTP API over a REST API?](#3-when-would-you-pick-an-http-api-over-a-rest-api)
- [4: What is a resource in API Gateway?](#4-what-is-a-resource-in-api-gateway)
- [5: What is a stage?](#5-what-is-a-stage)
- [6: What is an integration?](#6-what-is-an-integration)
- [7: What is the difference between a proxy integration and a non-proxy integration?](#7-what-is-the-difference-between-a-proxy-integration-and-a-non-proxy-integration)
- [8: What does a Lambda proxy event look like?](#8-what-does-a-lambda-proxy-event-look-like)
- [9: What must a Lambda function return when it is used behind API Gateway?](#9-what-must-a-lambda-function-return-when-it-is-used-behind-api-gateway)
- [10: What is the default maximum request timeout for a REST API integration?](#10-what-is-the-default-maximum-request-timeout-for-a-rest-api-integration)
- [11: What is the maximum payload size for a REST or HTTP API request or response?](#11-what-is-the-maximum-payload-size-for-a-rest-or-http-api-request-or-response)
- [12: What is a method request and a method response?](#12-what-is-a-method-request-and-a-method-response)
- [13: What is a deployment in a REST API?](#13-what-is-a-deployment-in-a-rest-api)
- [14: What is an API key and what is it used for?](#14-what-is-an-api-key-and-what-is-it-used-for)
- [15: What is a usage plan?](#15-what-is-a-usage-plan)
- [16: What is throttling in API Gateway?](#16-what-is-throttling-in-api-gateway)
- [17: What authentication options does API Gateway support?](#17-what-authentication-options-does-api-gateway-support)
- [18: What is a Lambda authorizer?](#18-what-is-a-lambda-authorizer)
- [19: What is a JWT authorizer in an HTTP API?](#19-what-is-a-jwt-authorizer-in-an-http-api)
- [20: What is CORS and how does API Gateway handle it?](#20-what-is-cors-and-how-does-api-gateway-handle-it)
- [21: What is a custom domain name?](#21-what-is-a-custom-domain-name)
- [22: What is the default endpoint URL format?](#22-what-is-the-default-endpoint-url-format)
- [23: What is the difference between an edge-optimized and a regional endpoint?](#23-what-is-the-difference-between-an-edge-optimized-and-a-regional-endpoint)
- [24: What is a mapping template?](#24-what-is-a-mapping-template)
- [25: What is request validation in a REST API?](#25-what-is-request-validation-in-a-rest-api)
- [26: What is a path parameter?](#26-what-is-a-path-parameter)
- [27: How do you read query string parameters in a Lambda function behind API Gateway?](#27-how-do-you-read-query-string-parameters-in-a-lambda-function-behind-api-gateway)
- [28: What is the difference between event format 1.0 and 2.0 for HTTP APIs?](#28-what-is-the-difference-between-event-format-10-and-20-for-http-apis)
- [29: What is an HTTP API route?](#29-what-is-an-http-api-route)
- [30: What is the difference between the default stage and named stages in an HTTP API?](#30-what-is-the-difference-between-the-default-stage-and-named-stages-in-an-http-api)
- [31: How do you write a simple Lambda handler that returns JSON with an error status code?](#31-how-do-you-write-a-simple-lambda-handler-that-returns-json-with-an-error-status-code)
- [32: What status code does API Gateway return when Lambda throws an unhandled error?](#32-what-status-code-does-api-gateway-return-when-lambda-throws-an-unhandled-error)
- [33: What is the difference between a 502 and a 504 error from API Gateway?](#33-what-is-the-difference-between-a-502-and-a-504-error-from-api-gateway)
- [34: How do you enable access logs for an API?](#34-how-do-you-enable-access-logs-for-an-api)
- [35: What is the request ID and why does it matter?](#35-what-is-the-request-id-and-why-does-it-matter)
- [36: How do you call an API Gateway endpoint from Node.js?](#36-how-do-you-call-an-api-gateway-endpoint-from-nodejs)
- [37: How do you call a private API from Lambda in the same VPC?](#37-how-do-you-call-a-private-api-from-lambda-in-the-same-vpc)
- [38: What is a WebSocket API?](#38-what-is-a-websocket-api)
- [39: What are the special routes in a WebSocket API?](#39-what-are-the-special-routes-in-a-websocket-api)
- [40: How does a WebSocket client send a message to a custom route?](#40-how-does-a-websocket-client-send-a-message-to-a-custom-route)
- [41: How do you send a message back to a WebSocket client from Node.js?](#41-how-do-you-send-a-message-back-to-a-websocket-client-from-nodejs)
- [42: What is a connection ID?](#42-what-is-a-connection-id)
- [43: How long can a WebSocket connection stay open?](#43-how-long-can-a-websocket-connection-stay-open)
- [44: What is the maximum message size for a WebSocket API?](#44-what-is-the-maximum-message-size-for-a-websocket-api)
- [45: What is the difference between a REST API and a WebSocket API for notifications?](#45-what-is-the-difference-between-a-rest-api-and-a-websocket-api-for-notifications)
- [46: What does the Service Quotas page tell you about API Gateway?](#46-what-does-the-service-quotas-page-tell-you-about-api-gateway)
- [47: What is the default account-level throttle for API Gateway?](#47-what-is-the-default-account-level-throttle-for-api-gateway)
- [48: How is API Gateway billed?](#48-how-is-api-gateway-billed)
- [49: How do you test an API Gateway endpoint quickly without writing code?](#49-how-do-you-test-an-api-gateway-endpoint-quickly-without-writing-code)
- [50: What is the main difference between API Gateway and an Application Load Balancer?](#50-what-is-the-main-difference-between-api-gateway-and-an-application-load-balancer)

### Moderate Questions (51-100)

- [51: How do you pass a Cognito user pool token to a REST API?](#51-how-do-you-pass-a-cognito-user-pool-token-to-a-rest-api)
- [52: How do you read the authenticated user inside a Lambda behind a JWT authorizer in an HTTP API?](#52-how-do-you-read-the-authenticated-user-inside-a-lambda-behind-a-jwt-authorizer-in-an-http-api)
- [53: What is the difference between a token-based and a request-based Lambda authorizer?](#53-what-is-the-difference-between-a-token-based-and-a-request-based-lambda-authorizer)
- [54: How do you write a token-based Lambda authorizer for a REST API?](#54-how-do-you-write-a-token-based-lambda-authorizer-for-a-rest-api)
- [55: How do you pass data from an authorizer to the backend function?](#55-how-do-you-pass-data-from-an-authorizer-to-the-backend-function)
- [56: What is a resource policy in API Gateway?](#56-what-is-a-resource-policy-in-api-gateway)
- [57: How do you restrict a REST API so only one VPC endpoint can call it?](#57-how-do-you-restrict-a-rest-api-so-only-one-vpc-endpoint-can-call-it)
- [58: What is the difference between a REST API stage variable and an environment variable in Lambda?](#58-what-is-the-difference-between-a-rest-api-stage-variable-and-an-environment-variable-in-lambda)
- [59: How do you point one REST API stage at a different Lambda alias?](#59-how-do-you-point-one-rest-api-stage-at-a-different-lambda-alias)
- [60: What is a canary release in a REST API?](#60-what-is-a-canary-release-in-a-rest-api)
- [61: How does API Gateway caching work in a REST API?](#61-how-does-api-gateway-caching-work-in-a-rest-api)
- [62: What is the difference between caching in API Gateway and caching in CloudFront?](#62-what-is-the-difference-between-caching-in-api-gateway-and-caching-in-cloudfront)
- [63: How do you invalidate the API Gateway cache?](#63-how-do-you-invalidate-the-api-gateway-cache)
- [64: How do you pass a request body through unchanged in a Lambda proxy integration?](#64-how-do-you-pass-a-request-body-through-unchanged-in-a-lambda-proxy-integration)
- [65: How do you upload a file through API Gateway to Lambda?](#65-how-do-you-upload-a-file-through-api-gateway-to-lambda)
- [66: What is the difference between a 400 response from API Gateway and one from Lambda?](#66-what-is-the-difference-between-a-400-response-from-api-gateway-and-one-from-lambda)
- [67: What is a gateway response?](#67-what-is-a-gateway-response)
- [68: Why do browser errors sometimes hide the real API error?](#68-why-do-browser-errors-sometimes-hide-the-real-api-error)
- [69: How do you add CORS headers to a Lambda proxy response?](#69-how-do-you-add-cors-headers-to-a-lambda-proxy-response)
- [70: What is the difference between REST API and HTTP API pricing and features for CORS?](#70-what-is-the-difference-between-rest-api-and-http-api-pricing-and-features-for-cors)
- [71: How do you set up a Lambda function to receive events from API Gateway with the AWS SDK?](#71-how-do-you-set-up-a-lambda-function-to-receive-events-from-api-gateway-with-the-aws-sdk)
- [72: Why should you create SDK clients outside the Lambda handler?](#72-why-should-you-create-sdk-clients-outside-the-lambda-handler)
- [73: How do you invoke a Lambda function directly from API Gateway without a Lambda proxy?](#73-how-do-you-invoke-a-lambda-function-directly-from-api-gateway-without-a-lambda-proxy)
- [74: How do you connect an HTTP API to an internal load balancer?](#74-how-do-you-connect-an-http-api-to-an-internal-load-balancer)
- [75: What is a VPC link?](#75-what-is-a-vpc-link)
- [76: How do you use an HTTP API with a Lambda and a DynamoDB table so the function only has the rights it needs?](#76-how-do-you-use-an-http-api-with-a-lambda-and-a-dynamodb-table-so-the-function-only-has-the-rights-it-needs)
- [77: How do you direct an HTTP API route to an AWS service without Lambda?](#77-how-do-you-direct-an-http-api-route-to-an-aws-service-without-lambda)
- [78: What is the difference between a stage and an alias in Lambda?](#78-what-is-the-difference-between-a-stage-and-an-alias-in-lambda)
- [79: How do you handle a request that must reply quickly but the work takes longer?](#79-how-do-you-handle-a-request-that-must-reply-quickly-but-the-work-takes-longer)
- [80: What is the difference between REST and HTTP API for the integration timeout?](#80-what-is-the-difference-between-rest-and-http-api-for-the-integration-timeout)
- [81: How do you find out which API Gateway request caused a 5XX error in production?](#81-how-do-you-find-out-which-api-gateway-request-caused-a-5xx-error-in-production)
- [82: How do you turn on X-Ray tracing for an API?](#82-how-do-you-turn-on-x-ray-tracing-for-an-api)
- [83: How do you limit the number of requests from one client IP?](#83-how-do-you-limit-the-number-of-requests-from-one-client-ip)
- [84: How do you use AWS WAF with API Gateway?](#84-how-do-you-use-aws-waf-with-api-gateway)
- [85: What is mutual TLS in API Gateway?](#85-what-is-mutual-tls-in-api-gateway)
- [86: How do you validate a JSON body in an HTTP API?](#86-how-do-you-validate-a-json-body-in-an-http-api)
- [87: How do you return a 404 when a resource does not exist from a Lambda behind API Gateway?](#87-how-do-you-return-a-404-when-a-resource-does-not-exist-from-a-lambda-behind-api-gateway)
- [88: What is the difference between using a Lambda function URL and API Gateway?](#88-what-is-the-difference-between-using-a-lambda-function-url-and-api-gateway)
- [89: How do you deploy an HTTP API with infrastructure as code?](#89-how-do-you-deploy-an-http-api-with-infrastructure-as-code)
- [90: What is an OpenAPI definition and how does API Gateway use it?](#90-what-is-an-openapi-definition-and-how-does-api-gateway-use-it)
- [91: How do you rotate or change an API key without downtime?](#91-how-do-you-rotate-or-change-an-api-key-without-downtime)
- [92: How do you retry failed calls to API Gateway from a client?](#92-how-do-you-retry-failed-calls-to-api-gateway-from-a-client)
- [93: How do you debug a 403 Forbidden response from an IAM-protected REST API?](#93-how-do-you-debug-a-403-forbidden-response-from-an-iam-protected-rest-api)
- [94: What is SigV4 signing and when do you need it?](#94-what-is-sigv4-signing-and-when-do-you-need-it)
- [95: How do you sign a request to an IAM-protected API from Node.js?](#95-how-do-you-sign-a-request-to-an-iam-protected-api-from-nodejs)
- [96: What is the difference between a stage throttle and a method throttle?](#96-what-is-the-difference-between-a-stage-throttle-and-a-method-throttle)
- [97: How do you handle large lists in a REST API response?](#97-how-do-you-handle-large-lists-in-a-rest-api-response)
- [98: How do you use the Lambda proxy event to read a header in a case-insensitive way?](#98-how-do-you-use-the-lambda-proxy-event-to-read-a-header-in-a-case-insensitive-way)
- [99: How do you read the client IP address in a Lambda behind API Gateway?](#99-how-do-you-read-the-client-ip-address-in-a-lambda-behind-api-gateway)
- [100: What are the main steps to move an API from dev to prod safely?](#100-what-are-the-main-steps-to-move-an-api-from-dev-to-prod-safely)

### Advanced Questions (101-150)

- [101: How does API Gateway response streaming work for REST APIs?](#101-how-does-api-gateway-response-streaming-work-for-rest-apis)
- [102: How does a Lambda function stream its response to API Gateway?](#102-how-does-a-lambda-function-stream-its-response-to-api-gateway)
- [103: What are the limits for response streaming on REST APIs?](#103-what-are-the-limits-for-response-streaming-on-rest-apis)
- [104: Why does response streaming not help with HTTP APIs?](#104-why-does-response-streaming-not-help-with-http-apis)
- [105: How do you stream server-sent events or LLM output through API Gateway?](#105-how-do-you-stream-server-sent-events-or-llm-output-through-api-gateway)
- [106: What are the idle timeouts for response streaming?](#106-what-are-the-idle-timeouts-for-response-streaming)
- [107: How does the integration timeout interact with the Lambda timeout?](#107-how-does-the-integration-timeout-interact-with-the-lambda-timeout)
- [108: How do you run a long task behind a REST API without holding the connection?](#108-how-do-you-run-a-long-task-behind-a-rest-api-without-holding-the-connection)
- [109: How does a WebSocket API scale with many connections?](#109-how-does-a-websocket-api-scale-with-many-connections)
- [110: What error do you get when a WebSocket client has disconnected and you try to send a message?](#110-what-error-do-you-get-when-a-websocket-client-has-disconnected-and-you-try-to-send-a-message)
- [111: How do you authorize a WebSocket connection?](#111-how-do-you-authorize-a-websocket-connection)
- [112: Why are WebSocket tokens in the query string a risk?](#112-why-are-websocket-tokens-in-the-query-string-a-risk)
- [113: How do you design the DynamoDB table that stores WebSocket connections?](#113-how-do-you-design-the-dynamodb-table-that-stores-websocket-connections)
- [114: How do you broadcast a message to all users in a chat room with WebSocket and DynamoDB?](#114-how-do-you-broadcast-a-message-to-all-users-in-a-chat-room-with-websocket-and-dynamodb)
- [115: How does an HTTP API handle a Lambda error on a JWT-protected route?](#115-how-does-an-http-api-handle-a-lambda-error-on-a-jwt-protected-route)
- [116: What is the difference between the Lambda authorizer result cache and the API Gateway response cache?](#116-what-is-the-difference-between-the-lambda-authorizer-result-cache-and-the-api-gateway-response-cache)
- [117: How do you handle a race condition where two clients change the same item through an API?](#117-how-do-you-handle-a-race-condition-where-two-clients-change-the-same-item-through-an-api)
- [118: How do you make a POST route safe to retry?](#118-how-do-you-make-a-post-route-safe-to-retry)
- [119: How does API Gateway handle the Lambda cold start, and how does that affect API latency?](#119-how-does-api-gateway-handle-the-lambda-cold-start-and-how-does-that-affect-api-latency)
- [120: How do you prevent API Gateway throttling from breaking a downstream database?](#120-how-do-you-prevent-api-gateway-throttling-from-breaking-a-downstream-database)
- [121: What is the difference between API Gateway throttling and Lambda concurrency limits?](#121-what-is-the-difference-between-api-gateway-throttling-and-lambda-concurrency-limits)
- [122: How do you monitor API Gateway in production?](#122-how-do-you-monitor-api-gateway-in-production)
- [123: What does the difference between Latency and IntegrationLatency tell you?](#123-what-does-the-difference-between-latency-and-integrationlatency-tell-you)
- [124: How do you do blue-green deployment with API Gateway?](#124-how-do-you-do-blue-green-deployment-with-api-gateway)
- [125: How do you move a REST API from an edge-optimized endpoint to a regional endpoint?](#125-how-do-you-move-a-rest-api-from-an-edge-optimized-endpoint-to-a-regional-endpoint)
- [126: How do you secure a public REST API against common attacks?](#126-how-do-you-secure-a-public-rest-api-against-common-attacks)
- [127: How do you protect API Gateway from data exfiltration through the API?](#127-how-do-you-protect-api-gateway-from-data-exfiltration-through-the-api)
- [128: What is the difference between an IAM role for the API and the role for the Lambda integration?](#128-what-is-the-difference-between-an-iam-role-for-the-api-and-the-role-for-the-lambda-integration)
- [129: How does API Gateway authorize the call to Lambda in a proxy integration?](#129-how-does-api-gateway-authorize-the-call-to-lambda-in-a-proxy-integration)
- [130: How do you version an API in API Gateway?](#130-how-do-you-version-an-api-in-api-gateway)
- [131: How do you migrate a REST API to an HTTP API with minimal disruption?](#131-how-do-you-migrate-a-rest-api-to-an-http-api-with-minimal-disruption)
- [132: What is a common cause of a Lambda authorizer returning a 500 error?](#132-what-is-a-common-cause-of-a-lambda-authorizer-returning-a-500-error)
- [133: How do you make Lambda authorizer decisions safe to cache?](#133-how-do-you-make-lambda-authorizer-decisions-safe-to-cache)
- [134: What is the difference between an API Gateway custom domain with a regional endpoint and an edge endpoint for certificate management?](#134-what-is-the-difference-between-an-api-gateway-custom-domain-with-a-regional-endpoint-and-an-edge-endpoint-for-certificate-management)
- [135: How does API Gateway handle binary content?](#135-how-does-api-gateway-handle-binary-content)
- [136: What is the right way to test an API Gateway integration in CI?](#136-what-is-the-right-way-to-test-an-api-gateway-integration-in-ci)
- [137: What is the purpose of the context variable in a mapping template?](#137-what-is-the-purpose-of-the-context-variable-in-a-mapping-template)
- [138: How do you avoid a Lambda function timing out when an API Gateway request is slow?](#138-how-do-you-avoid-a-lambda-function-timing-out-when-an-api-gateway-request-is-slow)
- [139: How do you handle partial failures when a Lambda call to API Gateway fans out to several services?](#139-how-do-you-handle-partial-failures-when-a-lambda-call-to-api-gateway-fans-out-to-several-services)
- [140: What is the risk of putting business logic in mapping templates?](#140-what-is-the-risk-of-putting-business-logic-in-mapping-templates)
- [141: How do you move an API Gateway configuration between accounts?](#141-how-do-you-move-an-api-gateway-configuration-between-accounts)
- [142: How do you find the cost drivers of an API Gateway setup?](#142-how-do-you-find-the-cost-drivers-of-an-api-gateway-setup)
- [143: How would you design an API for uploading and processing large video files?](#143-how-would-you-design-an-api-for-uploading-and-processing-large-video-files)
- [144: How would you design real-time updates for a dashboard with thousands of viewers?](#144-how-would-you-design-real-time-updates-for-a-dashboard-with-thousands-of-viewers)
- [145: How would you choose between Lambda with API Gateway and a container service for a busy API?](#145-how-would-you-choose-between-lambda-with-api-gateway-and-a-container-service-for-a-busy-api)
- [146: How do you test the throttling behavior of an API before a launch?](#146-how-do-you-test-the-throttling-behavior-of-an-api-before-a-launch)
- [147: What is the difference between a usage plan and a resource policy for limiting access?](#147-what-is-the-difference-between-a-usage-plan-and-a-resource-policy-for-limiting-access)
- [148: How do you handle a sudden change in the API contract without breaking clients?](#148-how-do-you-handle-a-sudden-change-in-the-api-contract-without-breaking-clients)
- [149: How do you debug an API Gateway timeout that only happens for some users?](#149-how-do-you-debug-an-api-gateway-timeout-that-only-happens-for-some-users)
- [150: What trade-offs would you explain to a team choosing between REST, HTTP and WebSocket APIs?](#150-what-trade-offs-would-you-explain-to-a-team-choosing-between-rest-http-and-websocket-apis)

---

# Easy Questions (1-50)

## 1: What is Amazon API Gateway?

Amazon API Gateway is a managed service that lets you create, publish, secure and monitor APIs at any scale. It sits in front of your backends, such as Lambda functions, HTTP endpoints, or other AWS services, and handles the HTTP work for you: routing, authentication, throttling, and request and response mapping.

## 2: What types of APIs does API Gateway offer?

There are three types. REST APIs are the original type with the most features. HTTP APIs are newer, cheaper and faster, with fewer features. WebSocket APIs keep a two-way connection open between client and server so both sides can send messages at any time.

## 3: When would you pick an HTTP API over a REST API?

Pick an HTTP API when you need a simple proxy to Lambda or an HTTP backend, you want lower cost and lower latency, and you do not need features like usage plans, API keys, request validation or response caching. Most new serverless APIs start with HTTP APIs for this reason. If you need one of the REST-only features, use a REST API.

## 4: What is a resource in API Gateway?

A resource is a path segment in your API, such as `/orders` or `/orders/{orderId}`. Resources form a tree. Each resource has one or more methods, such as GET, POST or DELETE, and each method is connected to an integration that does the work.

## 5: What is a stage?

A stage is a named snapshot of your API, such as `dev`, `test` or `prod`. Each stage has its own URL, its own settings for logging and throttling, and its own variables. You deploy your API to a stage, and changes do not reach that stage until you deploy again.

## 6: What is an integration?

An integration is the backend that handles a request. Common integration types are Lambda functions, HTTP endpoints, AWS service actions (for example, putting an item into DynamoDB or sending a message to SQS), and VPC links to private resources. The integration decides what happens after API Gateway accepts the request.

## 7: What is the difference between a proxy integration and a non-proxy integration?

With a proxy integration, API Gateway passes the full request to the backend as-is and returns the backend's response to the client. With a non-proxy (custom) integration, you write mapping templates that change the request before it reaches the backend and the response before it goes back to the client. Lambda proxy integration is the most common choice because the function gets the whole request in one event object.

## 8: What does a Lambda proxy event look like?

For a REST API, the event contains fields such as `httpMethod`, `path`, `headers`, `queryStringParameters`, `pathParameters`, `body` and `requestContext`. The body is a string, so you parse it yourself when it is JSON.

```javascript
export const handler = async (event) => {
  const body = event.body ? JSON.parse(event.body) : {};
  const id = event.pathParameters?.orderId;

  return {
    statusCode: 200,
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ id, received: body }),
  };
};
```

## 9: What must a Lambda function return when it is used behind API Gateway?

For a proxy integration, the function must return an object with a `statusCode` and usually a string `body`. Optional fields are `headers`, `multiValueHeaders` and `isBase64Encoded`. If the function returns something else, or throws an error, API Gateway returns a 502 Bad Gateway error to the client.

## 10: What is the default maximum request timeout for a REST API integration?

The integration timeout for a REST API is 29 seconds by default. If the backend does not respond in that time, API Gateway returns a 504 Gateway Timeout to the client. For regional and private REST APIs you can ask AWS to raise the limit through Service Quotas, but edge-optimized REST APIs stay at 29 seconds.

## 11: What is the maximum payload size for a REST or HTTP API request or response?

The payload limit for REST APIs and HTTP APIs is 10 MB for requests and responses. This is a fixed quota. If your data is bigger, upload it to Amazon S3 and send a presigned URL, or use a streaming response on a REST API.

## 12: What is a method request and a method response?

The method request is what the client sends to API Gateway. The method response is what API Gateway returns to the client. In a REST API, you can define method request validation rules and declare the status codes and models for method responses. The integration request and integration response sit between them and deal with the backend.

## 13: What is a deployment in a REST API?

A deployment is a snapshot of your API configuration. You create a deployment and attach it to a stage. Until you create a new deployment, the stage keeps running the old configuration, even if you changed resources and methods in the console or in code.

## 14: What is an API key and what is it used for?

An API key is a string that a client sends in the `x-api-key` header. API Gateway uses it to identify the caller so you can apply usage plans. API keys are not a strong security mechanism on their own, because anyone who gets the key can use it. Use them for tracking and quotas, and combine them with IAM, Cognito or a Lambda authorizer for real authentication.

## 15: What is a usage plan?

A usage plan sets quotas and throttling limits for one or more API keys. You can set a request rate (requests per second), a burst limit and a total quota per day, week or month. Usage plans only apply to REST APIs. HTTP APIs do not support them.

## 16: What is throttling in API Gateway?

Throttling limits how many requests an API accepts per second. API Gateway has an account-level limit per Region, and you can set lower limits per stage, per method, or per usage plan key. When a client goes over the limit, API Gateway returns a 429 Too Many Requests error.

## 17: What authentication options does API Gateway support?

For REST APIs you can use IAM authorization (SigV4 signed requests), Amazon Cognito user pools, Lambda authorizers (custom code), and API keys for tracking. HTTP APIs support IAM, JWT authorizers (for Cognito, or any OpenID Connect provider) and Lambda authorizers. WebSocket APIs support IAM and Lambda authorizers on the connect route.

## 18: What is a Lambda authorizer?

A Lambda authorizer is a Lambda function that API Gateway calls before the request reaches the backend. It reads the token or request headers and returns an IAM policy (for REST APIs, or a simple response in HTTP APIs) that allows or denies the call. You can cache the result for a set time so the function is not called on every request.

## 19: What is a JWT authorizer in an HTTP API?

A JWT authorizer checks the JSON Web Token in the `Authorization` header against an issuer and an audience you configure. API Gateway validates the signature and claims for you, so you do not need a Lambda function for this. It works well with Amazon Cognito user pools and other OpenID Connect providers.

## 20: What is CORS and how does API Gateway handle it?

CORS (Cross-Origin Resource Sharing) is a browser rule that controls which websites can call your API. In an HTTP API, you turn on CORS in the console or with the API configuration, and API Gateway adds the right headers and answers preflight `OPTIONS` requests itself. In a REST API, you must add the `OPTIONS` method and the headers yourself, or use the console's enable CORS option, which creates them for you.

## 21: What is a custom domain name?

A custom domain name lets clients call your API at a friendly address such as `api.example.com` instead of the default `execute-api` URL. You create the domain name, attach a certificate from AWS Certificate Manager, map the domain to an API and stage with a base path mapping, and then create a DNS record that points to the API Gateway domain.

## 22: What is the default endpoint URL format?

The default URL looks like `https://{api-id}.execute-api.{region}.amazonaws.com/{stage}/{resource}`. For a REST API, the stage name is part of the path. For an HTTP API, the default stage `$default` leaves the stage out of the URL.

## 23: What is the difference between an edge-optimized and a regional endpoint?

An edge-optimized endpoint sends requests through the nearest CloudFront edge location, which helps clients far from your Region. A regional endpoint serves requests directly in the Region where the API lives, and it is usually the better choice when the clients are in the same Region or when you put your own CloudFront distribution in front. A private endpoint is only reachable from inside a VPC through an interface VPC endpoint.

## 24: What is a mapping template?

A mapping template is a Velocity Template Language (VTL) script that transforms a request or response in a non-proxy integration. You use it to reshape JSON, pick out fields or add values from the request context. Mapping templates are only used in REST APIs with custom integrations. Most modern code uses Lambda proxy integration and avoids them.

## 25: What is request validation in a REST API?

Request validation lets API Gateway check the request before it reaches the backend. You can require path parameters, query strings and headers, and you can attach a JSON Schema model to the body. If the request does not match, API Gateway returns a 400 Bad Request, and the backend is never called. This saves Lambda invocations and cost.

## 26: What is a path parameter?

A path parameter is a variable part of the URL, written in braces such as `/users/{userId}`. Lambda receives its value in `event.pathParameters`. In a REST API you can mark it as required so API Gateway rejects calls without it.

## 27: How do you read query string parameters in a Lambda function behind API Gateway?

For a REST API or HTTP API with a proxy integration, the values are in `event.queryStringParameters`. Each key holds the last value sent for that key. For repeated keys, use `event.multiValueQueryStringParameters` in REST APIs. In HTTP APIs, the event format version 2.0 uses `event.queryStringParameters` and a combined value.

```javascript
export const handler = async (event) => {
  const page = Number(event.queryStringParameters?.page ?? 1);
  return {
    statusCode: 200,
    body: JSON.stringify({ page }),
  };
};
```

## 28: What is the difference between event format 1.0 and 2.0 for HTTP APIs?

Payload format version 1.0 has the same shape as the REST API event. Version 2.0 is smaller and has a simpler structure. For example, it puts header and cookie data in different fields and uses `requestContext.http.method` instead of `httpMethod`. You choose the version on each integration, and your Lambda code must read the matching shape.

## 29: What is an HTTP API route?

An HTTP API route is a combination of method and path, such as `GET /items/{id}`, or the catch-all route `$default`. Each route points to one integration. HTTP APIs use routes instead of the resource and method tree used by REST APIs.

## 30: What is the difference between the default stage and named stages in an HTTP API?

HTTP APIs can have a `$default` stage, which has no name in the URL, and named stages such as `dev` or `prod`. The `$default` stage is handy for one environment. Named stages give you separate URLs and separate settings for each environment, and they are the normal choice for production work.

## 31: How do you write a simple Lambda handler that returns JSON with an error status code?

Return the status code and a JSON body from the handler. Do not throw for expected errors, because a thrown error turns into a 502 response from API Gateway.

```javascript
export const handler = async (event) => {
  const id = event.pathParameters?.id;
  if (!id) {
    return {
      statusCode: 400,
      body: JSON.stringify({ message: "id is required" }),
    };
  }
  return {
    statusCode: 200,
    body: JSON.stringify({ id }),
  };
};
```

## 32: What status code does API Gateway return when Lambda throws an unhandled error?

API Gateway returns a 502 Bad Gateway with a generic message when the Lambda function fails, returns an invalid response shape, or throws. Your own code should catch expected errors and return a proper status code. The logs in CloudWatch show the real error.

## 33: What is the difference between a 502 and a 504 error from API Gateway?

A 502 means API Gateway got a bad or failed response from the backend. A 504 means the backend did not answer before the integration timeout. For example, a Lambda that runs for 40 seconds behind a REST API with a 29-second timeout causes a 504, even if the function finishes later.

## 34: How do you enable access logs for an API?

You create a log group in CloudWatch Logs and turn on access logging on the stage, choosing a format that includes fields such as the request ID, IP address, status code and latency. Access logs are separate from execution logs. Execution logs show what API Gateway did internally, and you turn them on per stage with a log level such as INFO or ERROR.

## 35: What is the request ID and why does it matter?

Each request gets a request ID, which API Gateway returns in the `x-amzn-RequestId` response header and includes in its logs. When a client reports a problem, the request ID lets you find the matching log lines quickly.

## 36: How do you call an API Gateway endpoint from Node.js?

You can use the built-in `fetch` in Node.js 18 and later. Send the method, the headers and a JSON body.

```javascript
const response = await fetch(
  "https://abc123.execute-api.us-east-1.amazonaws.com/prod/orders",
  {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ item: "book", qty: 2 }),
  },
);

const data = await response.json();
console.log(response.status, data);
```

## 37: How do you call a private API from Lambda in the same VPC?

Create an interface VPC endpoint for API Gateway, use a private REST API, and attach a resource policy that allows your VPC endpoint. The Lambda function calls the private DNS name of the API. Without the VPC endpoint, the call has no route to a private API.

## 38: What is a WebSocket API?

A WebSocket API keeps a persistent, two-way connection between the client and the server. The server can push messages to a client without the client asking first. API Gateway manages the connections and gives your backend a connection ID that you use to send messages back to a specific client.

## 39: What are the special routes in a WebSocket API?

A WebSocket API has three predefined routes: `$connect` runs when a client connects, `$disconnect` runs when the connection closes, and `$default` handles messages that do not match another route. You also define custom routes, such as `sendMessage`, and API Gateway picks the route by reading a field in the message body, set by the route selection expression.

## 40: How does a WebSocket client send a message to a custom route?

The client sends a JSON message with the field named in the route selection expression, which is often `action`. For example, `{"action":"sendMessage","text":"hi"}` matches the `sendMessage` route. API Gateway then invokes the integration for that route.

## 41: How do you send a message back to a WebSocket client from Node.js?

Use the `@aws-sdk/client-apigatewaymanagementapi` package from AWS SDK v3. You create a client with the callback endpoint of the WebSocket API stage and call `PostToConnectionCommand` with the connection ID and the data.

```javascript
import {
  ApiGatewayManagementApiClient,
  PostToConnectionCommand,
} from "@aws-sdk/client-apigatewaymanagementapi";

const client = new ApiGatewayManagementApiClient({
  endpoint: process.env.WS_ENDPOINT,
});

export async function sendToClient(connectionId, payload) {
  await client.send(
    new PostToConnectionCommand({
      ConnectionId: connectionId,
      Data: Buffer.from(JSON.stringify(payload)),
    }),
  );
}
```

## 42: What is a connection ID?

A connection ID is a unique string that API Gateway assigns to each WebSocket connection. Your backend stores it, often in DynamoDB, and uses it later to send messages to that client or to close the connection.

## 43: How long can a WebSocket connection stay open?

A WebSocket connection can last up to two hours. It also closes after 10 minutes with no messages sent or received. Clients should reconnect when they get a close event, and the server should handle that case.

## 44: What is the maximum message size for a WebSocket API?

WebSocket messages are much smaller than HTTP payloads. The maximum message size is 128 KB, and each frame is limited to 32 KB. Large data should go to Amazon S3 with a presigned URL, and the message should carry only the link.

## 45: What is the difference between a REST API and a WebSocket API for notifications?

A REST API only answers when the client sends a request, so the client must poll to learn about new data. A WebSocket API lets the server push a message as soon as something changes. For real-time chat or live dashboards, WebSocket is the better fit. For normal CRUD endpoints, REST or HTTP APIs are simpler.

## 46: What does the Service Quotas page tell you about API Gateway?

Service Quotas lists the default limits for API Gateway in your account and Region, such as the account throttle rate, the number of APIs, the number of stages per API, and the integration timeout for some API types. Some limits can be raised with a support request, and some are fixed.

## 47: What is the default account-level throttle for API Gateway?

The default throttle for a Region is 10,000 requests per second with a burst of 5,000 requests, shared by all APIs in the account and Region. This number can be raised through a quota request. Stage and method throttles can set lower limits for a specific part of the API.

## 48: How is API Gateway billed?

API Gateway bills by the number of requests and by the data transferred out. REST APIs cost more per million requests than HTTP APIs. WebSocket APIs bill for messages and for connection minutes. Caching on REST APIs and custom domain names have their own charges. Check the current pricing page for exact numbers in your Region.

## 49: How do you test an API Gateway endpoint quickly without writing code?

You can use the built-in test feature in the console for REST APIs, which lets you send a request to a method and see the response, logs and latency. You can also use `curl` from a terminal, or a tool like Postman. For HTTP APIs, `curl` is the usual choice.

```bash
curl -i -X GET "https://abc123.execute-api.us-east-1.amazonaws.com/prod/orders/42"
```

## 50: What is the main difference between API Gateway and an Application Load Balancer?

Both route HTTP traffic to backends. API Gateway is built for APIs and gives you authentication, API keys, usage plans, request validation, WebSocket support and per-request billing. An Application Load Balancer is cheaper at high traffic, works well with containers and EC2, and supports long-lived connections, but it has fewer API management features.

# Moderate Questions (51-100)

## 51: How do you pass a Cognito user pool token to a REST API?

Create a Cognito user pool authorizer on the REST API and point it at the user pool. The client sends the ID token or access token in the `Authorization` header. API Gateway checks the signature and expiry, and the claims are then available in the event at `requestContext.authorizer.claims`.

## 52: How do you read the authenticated user inside a Lambda behind a JWT authorizer in an HTTP API?

The verified claims are in `event.requestContext.authorizer.jwt.claims` for payload format 2.0. The function can read the `sub` or `email` claim directly, and it does not need to verify the token again.

```javascript
export const handler = async (event) => {
  const claims = event.requestContext.authorizer.jwt.claims;
  return {
    statusCode: 200,
    body: JSON.stringify({ userId: claims.sub }),
  };
};
```

## 53: What is the difference between a token-based and a request-based Lambda authorizer?

A token-based authorizer reads one value, usually the `Authorization` header, and its result can be cached by that token. A request-based authorizer receives headers, query strings, path parameters and the stage variables, and it is a better fit when the decision depends on several inputs. Caching uses the identity sources you list, so a bad cache key can allow the wrong user through.

## 54: How do you write a token-based Lambda authorizer for a REST API?

The function receives `event.authorizationToken` and `event.methodArn`. It returns an IAM policy document. The principal ID should identify the user, and the policy allows or denies `execute-api:Invoke`. Use a wildcard on the method ARN to cache the allow result for more than one route.

```javascript
export const handler = async (event) => {
  const token = event.authorizationToken;
  const allowed = token === "Bearer good-token";

  return {
    principalId: "user-123",
    policyDocument: {
      Version: "2012-10-17",
      Statement: [
        {
          Action: "execute-api:Invoke",
          Effect: allowed ? "Allow" : "Deny",
          Resource: event.methodArn,
        },
      ],
    },
  };
};
```

## 55: How do you pass data from an authorizer to the backend function?

The authorizer returns a `context` object with simple key and value pairs, such as `userId` or `role`. API Gateway makes those values available in `event.requestContext.authorizer`. The values must be strings, numbers or booleans. Objects and arrays are not allowed in the REST API context.

## 56: What is a resource policy in API Gateway?

A resource policy is a JSON document attached to a REST API that controls who can invoke it. You can allow or deny by IP address range, by AWS account, by VPC or VPC endpoint, or by IAM principal. It is a good way to block public access to a private or internal API without writing code.

## 57: How do you restrict a REST API so only one VPC endpoint can call it?

Create a private REST API and attach a resource policy that allows `execute-api:Invoke` only when the `aws:SourceVpce` condition matches your VPC endpoint ID. Also deny calls from everywhere else. Without this rule, a private API can still be reached by any caller in the VPC that has the endpoint's DNS name and IAM permission.

## 58: What is the difference between a REST API stage variable and an environment variable in Lambda?

Stage variables belong to the API Gateway stage. They can change values in the integration URI or in mapping templates, so one API can call different Lambda aliases or backends per stage. Lambda environment variables belong to the function itself. Use stage variables to choose which backend to call and environment variables for settings the function needs.

## 59: How do you point one REST API stage at a different Lambda alias?

Use a stage variable in the integration URI, such as `${stageVariables.lambdaAlias}`. Set the variable to `prod` on the production stage and `dev` on the development stage. Make sure the API has permission to invoke each alias, which you add with the Lambda `add-permission` call or with the console.

## 60: What is a canary release in a REST API?

A canary release sends a percentage of traffic on a stage to a new deployment while the rest stays on the current one. You can compare metrics and logs for the canary, then promote it to the stage or roll it back. Canary settings are available only for REST APIs.

## 61: How does API Gateway caching work in a REST API?

You can turn on a cache for a stage with a size from 0.5 GB up to 237 GB. API Gateway stores responses by method and cache key (usually the path and selected query strings or headers). Repeat calls within the time-to-live get the cached response, and the backend is not called. Cache keys must include anything that changes the response, or users may see each other's data.

## 62: What is the difference between caching in API Gateway and caching in CloudFront?

API Gateway caching lives inside the API Gateway stage and only serves REST APIs. CloudFront is a CDN with many edge locations, and it caches across Regions and can handle static files and any origin. CloudFront is usually cheaper and faster for public content. API Gateway caching is simpler when your API already sits at the edge of the design.

## 63: How do you invalidate the API Gateway cache?

Call `FlushStageCache` or `FlushStageAuthorizersCache` from the API Gateway API, use the console's flush button, or send a request with the `Cache-Control: max-age=0` header when the caller is allowed to. Clients can only clear the cache if the stage allows it, which you control with the cache settings.

## 64: How do you pass a request body through unchanged in a Lambda proxy integration?

Leave the body as a string in the Lambda event. For JSON, parse it with `JSON.parse`. For binary data, you must enable binary media types on the REST API, and then the body arrives as base64 with `isBase64Encoded` set to true. Decode it with `Buffer.from(event.body, 'base64')`.

## 65: How do you upload a file through API Gateway to Lambda?

Keep the file small. Lambda uses a buffered response and the API Gateway payload limit is 10 MB, so large files do not fit. A better pattern is to have Lambda return a presigned S3 PUT URL, and have the client upload to S3 directly. The API only handles a small JSON request.

```javascript
import { S3Client, PutObjectCommand } from "@aws-sdk/client-s3";
import { getSignedUrl } from "@aws-sdk/s3-request-presigner";

const s3 = new S3Client({});

export const handler = async (event) => {
  const key = `uploads/${Date.now()}.bin`;
  const url = await getSignedUrl(
    s3,
    new PutObjectCommand({ Bucket: process.env.BUCKET, Key: key }),
    { expiresIn: 300 },
  );
  return {
    statusCode: 200,
    body: JSON.stringify({ url, key }),
  };
};
```

## 66: What is the difference between a 400 response from API Gateway and one from Lambda?

A 400 from API Gateway usually comes from request validation or a missing parameter and means the backend was never called. A 400 from Lambda is the status your function returns on purpose after it checks the input. To tell them apart, check the response body and the logs. Gateway errors have a message such as `{"message":"Missing required parameter"}` and no Lambda log lines.

## 67: What is a gateway response?

A gateway response is what API Gateway returns when it fails before or after the backend, for example for a missing authentication token, an unauthorized caller, a throttled request or a validation failure. You can customize these responses per REST API, such as adding CORS headers to the default 4XX or 5XX responses so browsers can read the error.

## 68: Why do browser errors sometimes hide the real API error?

When API Gateway returns an error without CORS headers, the browser blocks the response, and the page only sees a CORS error. The actual 401, 403 or 500 status is hidden in the network tab. Add CORS headers to gateway responses, and make sure Lambda returns CORS headers in its own responses too.

## 69: How do you add CORS headers to a Lambda proxy response?

Add `Access-Control-Allow-Origin` and the other headers to every response, including errors. In an HTTP API, you can turn on CORS in the API settings, and the headers are added for you.

```javascript
const corsHeaders = {
  "Access-Control-Allow-Origin": "https://app.example.com",
  "Access-Control-Allow-Headers": "Content-Type,Authorization",
};

export const handler = async () => ({
  statusCode: 200,
  headers: { ...corsHeaders, "Content-Type": "application/json" },
  body: JSON.stringify({ ok: true }),
});
```

## 70: What is the difference between REST API and HTTP API pricing and features for CORS?

REST APIs need you to configure CORS per resource, usually with an `OPTIONS` method and a mock integration. HTTP APIs can turn it on for the whole API in one setting, and API Gateway answers the preflight request itself. HTTP APIs are simpler here, but they do not let you change the rule per route with the same detail as REST API method responses.

## 71: How do you set up a Lambda function to receive events from API Gateway with the AWS SDK?

Create the function with a role that has the `AWSLambdaBasicExecutionRole` policy. Add a permission that lets API Gateway call the function, which the console does for you. In the function, import the AWS SDK v3 clients you need and reuse them outside the handler, so warm invocations skip the setup.

## 72: Why should you create SDK clients outside the Lambda handler?

Code outside the handler runs once per execution environment and is reused on warm invocations. Creating the client once saves time and connections. The handler then only does the work for one request.

```javascript
import { DynamoDBClient } from "@aws-sdk/client-dynamodb";
import { DynamoDBDocumentClient, GetCommand } from "@aws-sdk/lib-dynamodb";

const db = DynamoDBDocumentClient.from(new DynamoDBClient({}));

export const handler = async (event) => {
  const { Item } = await db.send(
    new GetCommand({
      TableName: process.env.TABLE_NAME,
      Key: { id: event.pathParameters.id },
    }),
  );
  return { statusCode: Item ? 200 : 404, body: JSON.stringify(Item ?? {}) };
};
```

## 73: How do you invoke a Lambda function directly from API Gateway without a Lambda proxy?

Use a custom integration with the `Invoke` action and a mapping template that builds the payload. This is less common now. You need the right IAM role on the API so it can call `lambda:InvokeFunction`, and a template that converts the request body into the event shape your function expects.

## 74: How do you connect an HTTP API to an internal load balancer?

Create a VPC link that connects the HTTP API to subnets and security groups in your VPC. Then create an integration of type HTTP_PROXY or HTTP with the VPC link ID, and point it at the listener ARN of the load balancer. The load balancer can then forward the traffic to containers or EC2 instances.

## 75: What is a VPC link?

A VPC link lets API Gateway reach resources inside a VPC without them being public. For REST APIs, it connects to a Network Load Balancer. For HTTP APIs, it can connect to a Network Load Balancer or an Application Load Balancer, and it can also target Cloud Map services. The VPC link uses an elastic network interface in your subnets.

## 76: How do you use an HTTP API with a Lambda and a DynamoDB table so the function only has the rights it needs?

Give the function an IAM role that allows only the actions it uses, such as `dynamodb:GetItem` and `dynamodb:PutItem`, and only on the table ARN. The API itself does not need DynamoDB rights when it uses a Lambda proxy integration. Least privilege here means the role limits what the function can do, not the API.

## 77: How do you direct an HTTP API route to an AWS service without Lambda?

Create an AWS service integration with the service action, such as `SQS-SendMessage` or `DynamoDB-GetItem`, and an IAM role that allows the action. For example, a `POST /messages` route can send the body straight to an SQS queue. This removes a Lambda invocation and its cost, but you must map the request to the service format.

## 78: What is the difference between a stage and an alias in Lambda?

A stage is part of API Gateway and controls the public URL and settings. A Lambda alias is a named pointer to a Lambda version, such as `live` or `prod`. You can use one stage with a Lambda alias through a stage variable, which lets you change the code version behind a stage without changing the API configuration.

## 79: How do you handle a request that must reply quickly but the work takes longer?

Accept the request, put the work on an SQS queue or EventBridge event, and return 202 Accepted with a job ID. A second Lambda processes the queue, and the client checks the job status with another route or receives a WebSocket message. This keeps the API response well under the 29-second limit.

```javascript
import { SQSClient, SendMessageCommand } from "@aws-sdk/client-sqs";
import { randomUUID } from "node:crypto";

const sqs = new SQSClient({});

export const handler = async (event) => {
  const jobId = randomUUID();
  await sqs.send(
    new SendMessageCommand({
      QueueUrl: process.env.QUEUE_URL,
      MessageBody: JSON.stringify({ jobId, payload: JSON.parse(event.body) }),
    }),
  );
  return { statusCode: 202, body: JSON.stringify({ jobId }) };
};
```

## 80: What is the difference between REST and HTTP API for the integration timeout?

A REST API integration timeout can be set between 50 milliseconds and 29 seconds, and regional or private APIs can request more through Service Quotas. An HTTP API integration timeout can be set up to 30 seconds. Neither gives you more than about half a minute for a normal request, so long jobs should run asynchronously or stream.

## 81: How do you find out which API Gateway request caused a 5XX error in production?

Start with the access log, which has the request ID, status and response time. Then search the Lambda logs in CloudWatch for the same request ID, which is passed in the request context. Use the X-Ray tracing view if you have it turned on, because it shows the time spent in each service.

## 82: How do you turn on X-Ray tracing for an API?

On a REST API, enable tracing for the stage. On an HTTP API, it is set per stage in the console or with the API configuration. Add the X-Ray permission to the API's role or the function role, and then the trace links the API call to the Lambda call and to any downstream service.

## 83: How do you limit the number of requests from one client IP?

For a REST API, use a usage plan with an API key, which needs the client to send the key. For IP-based limits, use AWS WAF with a rate-based rule attached to the API stage. WAF works with REST APIs and HTTP APIs in supported Regions and can block or count requests from a single address over a time window.

## 84: How do you use AWS WAF with API Gateway?

Create a web ACL in WAF with managed rule groups, rate limits or custom rules, and associate it with a REST API stage. For HTTP APIs, WAF is not attached directly, so you put a CloudFront distribution or an Application Load Balancer in front when you need WAF rules. Check the current WAF docs for the list of supported resources.

## 85: What is mutual TLS in API Gateway?

Mutual TLS (mTLS) means the server checks the client's certificate as well as the client checking the server's certificate. You set up a custom domain name with a truststore in Amazon S3 that holds the trusted certificate authorities. API Gateway rejects clients whose certificates do not chain to a trusted authority.

## 86: How do you validate a JSON body in an HTTP API?

HTTP APIs do not have built-in JSON Schema request validation the way REST APIs do. Validate in the Lambda function with a library such as Zod, Ajv or Joi, and return 400 with a clear message when the input fails. You can also use a WAF rule to block obviously malformed bodies, but that does not replace validation in code.

## 87: How do you return a 404 when a resource does not exist from a Lambda behind API Gateway?

Return the 404 status from the function after the lookup returns nothing. API Gateway passes the status code through in a proxy integration, so the client gets the 404 with your body.

## 88: What is the difference between using a Lambda function URL and API Gateway?

A Lambda function URL gives a function its own HTTPS endpoint with no API Gateway in between. It is simpler and cheaper for a single function. API Gateway adds routing, authorizers, usage plans, throttling, caching, custom domains and request validation. Use a function URL for a small internal or webhook endpoint, and API Gateway when you need the extra features or many routes.

## 89: How do you deploy an HTTP API with infrastructure as code?

Use AWS CloudFormation, AWS SAM, AWS CDK or Terraform. In SAM, you declare an `AWS::Serverless::HttpApi` resource with route definitions that point at Lambda functions, and SAM creates the stage, the integrations and the permissions. Keep the API definition in source control, so changes go through review.

## 90: What is an OpenAPI definition and how does API Gateway use it?

An OpenAPI file describes paths, methods, parameters, schemas and security. API Gateway can import an OpenAPI 3.0 or Swagger 2.0 file to create or update an API, and it can export an API as OpenAPI. The OpenAPI file can include API Gateway extensions for integrations and authorizers.

## 91: How do you rotate or change an API key without downtime?

Create a new key, add it to the usage plan, give it to the client, wait until the client has switched, and then disable or delete the old key. Keys are not versioned, so you need the overlap period to avoid breaking clients.

## 92: How do you retry failed calls to API Gateway from a client?

Retry only the errors that are safe to retry, such as 429, 500, 502, 503 and 504, and use exponential backoff with jitter. Do not retry a POST automatically unless the backend is idempotent, meaning the same request twice has the same result. Use an idempotency key in the request for payment or order calls.

```javascript
export async function callWithRetry(url, options, attempts = 4) {
  for (let i = 0; i < attempts; i++) {
    const res = await fetch(url, options);
    if (![429, 500, 502, 503, 504].includes(res.status)) return res;
    const delay = 2 ** i * 200 + Math.random() * 100;
    await new Promise((r) => setTimeout(r, delay));
  }
  throw new Error("Too many retries");
}
```

## 93: How do you debug a 403 Forbidden response from an IAM-protected REST API?

The request was signed with a credential that the resource policy or IAM policy does not allow. Check the caller's identity, the policy on the user or role, the resource policy on the API, and the clock on the client, since SigV4 fails when the time is too far off. The message in the response often says which principal was denied.

## 94: What is SigV4 signing and when do you need it?

SigV4 is the AWS signing method that adds a signature to the request headers. You need it for REST APIs with IAM authorization. The AWS SDK and the `@smithy/signature-v4` package can sign requests from Node.js. Browsers usually use Cognito identity pools to get temporary credentials, and the SDK signs the request with them.

## 95: How do you sign a request to an IAM-protected API from Node.js?

Use `@smithy/signature-v4` with the default credential provider from `@aws-sdk/credential-provider-node`, and `@smithy/protocol-http` to build the request. Sign the request, then send it with `fetch`, using the headers that the signer added.

```javascript
import { SignatureV4 } from "@smithy/signature-v4";
import { HttpRequest } from "@smithy/protocol-http";
import { Sha256 } from "@aws-crypto/sha256-js";
import { defaultProvider } from "@aws-sdk/credential-provider-node";

const signer = new SignatureV4({
  credentials: defaultProvider(),
  region: "us-east-1",
  service: "execute-api",
  sha256: Sha256,
});

const url = new URL(
  "https://abc123.execute-api.us-east-1.amazonaws.com/prod/orders",
);
const req = new HttpRequest({
  method: "GET",
  protocol: "https:",
  hostname: url.hostname,
  path: url.pathname,
  headers: { host: url.hostname },
});

const signed = await signer.sign(req);
const res = await fetch(url, { method: "GET", headers: signed.headers });
console.log(res.status);
```

## 96: What is the difference between a stage throttle and a method throttle?

A stage throttle sets a default rate and burst limit for every method on that stage. A method throttle overrides the stage default for one method path. Method throttles are useful when one expensive route needs a lower limit than the rest of the API. Usage plans add a third layer that applies per API key, and the caller is limited by whichever check trips first.

## 97: How do you handle large lists in a REST API response?

Paginate. Return a page of items with a `nextToken` or cursor, and let the client request the next page. Keep each page small enough to stay well under the 10 MB limit and fast to build. Pagination also keeps Lambda memory use and latency steady.

## 98: How do you use the Lambda proxy event to read a header in a case-insensitive way?

HTTP header names can come in any case. In REST API proxy events, headers come as the client sent them, so the same header can have different casing. Lower-case the keys before you read them, or use a small helper that does the lookup.

```javascript
export function getHeader(event, name) {
  const headers = event.headers ?? {};
  const key = Object.keys(headers).find(
    (k) => k.toLowerCase() === name.toLowerCase(),
  );
  return key ? headers[key] : undefined;
}
```

## 99: How do you read the client IP address in a Lambda behind API Gateway?

For a REST API, use `event.requestContext.identity.sourceIp`. For an HTTP API with payload format 2.0, use `event.requestContext.http.sourceIp`. Do not trust the `X-Forwarded-For` header on its own, because the client can set it.

## 100: What are the main steps to move an API from dev to prod safely?

Deploy the same code and API definition to both stages. Use stage variables for the backend alias or table name, keep separate Lambda aliases, and check the changes with a canary release or a smaller traffic test. Keep the API definition in source control and deploy with the same pipeline each time, so the only difference is the stage settings.

# Advanced Questions (101-150)

## 101: How does API Gateway response streaming work for REST APIs?

With response streaming, API Gateway sends the response body to the client as the backend produces it, instead of waiting for the full response. You turn it on by setting the response transfer mode of the integration to STREAM. The backend must be an integration that supports streaming, such as a Lambda function written with the streaming handler. Clients get the first bytes early, which helps with large or slow responses.

## 102: How does a Lambda function stream its response to API Gateway?

The function is wrapped with `awslambda.streamifyResponse`, and it writes to a response stream with `responseStream.write`. The handler sets the HTTP status code and headers with `HttpResponseStream.from` before it writes the body, and it calls `end` when done.

```javascript
import { Writable } from "node:stream";

export const handler = awslambda.streamifyResponse(
  async (event, responseStream, context) => {
    const httpResponseMetadata = {
      statusCode: 200,
      headers: { "Content-Type": "text/plain" },
    };
    responseStream = awslambda.HttpResponseStream.from(
      responseStream,
      httpResponseMetadata,
    );
    for (const line of ["first", "second", "third"]) {
      responseStream.write(`${line}\n`);
    }
    responseStream.end();
  },
);
```

## 103: What are the limits for response streaming on REST APIs?

Response streaming on REST APIs can use a request timeout of up to 15 minutes, which is much longer than the 29 seconds for a normal REST integration. Streamed data can be larger than the 10 MB buffered limit, but API Gateway sends data beyond the first 10 MB at a limited rate of about 2 MB per second. Lambda's own streaming limit is 200 MB per response. Check the current API Gateway quotas page before you design around these numbers.

## 104: Why does response streaming not help with HTTP APIs?

Response streaming is a REST API feature. HTTP APIs keep the 10 MB response limit and the roughly 30-second integration timeout. If you need long responses through an HTTP API, you have to change the design, for example by running the work asynchronously and returning a result from S3, or by using a WebSocket API to push updates.

## 105: How do you stream server-sent events or LLM output through API Gateway?

Use a REST API with response streaming and a Lambda that writes chunks as they come from the model. Set the `Content-Type` to `text/event-stream` for server-sent events, or to a plain text type for simple chunked output. The client reads the body with a stream reader. Keep the connection timeout and idle timeout in mind, since the idle limit is shorter than the total limit.

## 106: What are the idle timeouts for response streaming?

For regional and private endpoints, the idle timeout is 5 minutes, which is the time without new data before the connection closes. For edge-optimized endpoints, the idle timeout is 30 seconds. A long model call with no output for a long time can hit this limit even though the total timeout is much longer. Send a small keep-alive chunk to avoid it.

## 107: How does the integration timeout interact with the Lambda timeout?

The Lambda function has its own timeout, set up to 15 minutes. The API Gateway integration timeout is separate, and it is the limit on how long API Gateway waits. If the Lambda timeout is higher than the integration timeout, API Gateway returns a 504 first, and Lambda keeps running in the background and still bills for that time. Set the Lambda timeout a little lower than the integration timeout so the error is clear.

## 108: How do you run a long task behind a REST API without holding the connection?

Use the asynchronous pattern. The API accepts the request, writes a job to SQS or Step Functions, and returns 202 Accepted with a job ID and a status URL. The client polls the status route or uses a WebSocket notification. This avoids both the integration timeout and idle connections, and it allows retries because the job is stored.

## 109: How does a WebSocket API scale with many connections?

API Gateway manages the connections, and you do not manage the servers. Your backend must store connection IDs in a fast store such as DynamoDB, with a TTL, so stale connections can be removed. Each message sent to a client is a call to the management API, so fan-out to many clients costs many calls. Batch or group messages where you can, and handle `GoneException` errors by removing the connection ID.

## 110: What error do you get when a WebSocket client has disconnected and you try to send a message?

The management API returns a `GoneException` with status code 410. The connection no longer exists, so you should delete that connection ID from your store. Ignoring the error leaves stale IDs in the table and makes later broadcasts slower and more costly.

```javascript
import {
  GoneException,
  PostToConnectionCommand,
} from "@aws-sdk/client-apigatewaymanagementapi";

export async function safeSend(client, connectionId, data) {
  try {
    await client.send(
      new PostToConnectionCommand({
        ConnectionId: connectionId,
        Data: Buffer.from(JSON.stringify(data)),
      }),
    );
    return true;
  } catch (err) {
    if (err instanceof GoneException) {
      await removeConnection(connectionId);
      return false;
    }
    throw err;
  }
}
```

The `removeConnection` function is your own code that deletes the item from DynamoDB.

## 111: How do you authorize a WebSocket connection?

Authorization happens on the `$connect` route, because the connection is only opened once. Use an IAM authorizer or a Lambda authorizer that reads a token from the query string or the headers. Messages sent after the connection is open are not checked again by the authorizer, so the backend must also check that a user can take each action.

## 112: Why are WebSocket tokens in the query string a risk?

Query strings often end up in access logs, proxy logs and browser history. A token in the URL can leak in those places. Where possible, use a short-lived ticket that the client gets from a normal HTTP request, and send only that ticket in the WebSocket URL. The ticket should expire quickly and work only once.

## 113: How do you design the DynamoDB table that stores WebSocket connections?

Use the connection ID as the partition key. Store the user ID, the connection time and a TTL attribute. Add a global secondary index on the user ID or room ID so you can find all connections for one user or room. Set the TTL to a little longer than the maximum connection life, which is two hours.

## 114: How do you broadcast a message to all users in a chat room with WebSocket and DynamoDB?

Query the room index for all connection IDs, then send the message to each one with `PostToConnectionCommand`. Run the sends in parallel with a limit, such as 50 at a time, so you do not exceed the management API rate limits. Remove IDs that return `GoneException`, and log failures without stopping the whole broadcast.

## 115: How does an HTTP API handle a Lambda error on a JWT-protected route?

The JWT authorizer runs first. If the token is missing or invalid, API Gateway returns 401 Unauthorized or 403 Forbidden without calling Lambda. If the token is valid and Lambda throws, API Gateway returns a 500 or 502 response, depending on the failure. The two checks are separate, so an authorizer failure never shows a Lambda log line.

## 116: What is the difference between the Lambda authorizer result cache and the API Gateway response cache?

The authorizer cache stores the allow or deny decision from a Lambda authorizer for a token or identity, for a set time up to 1 hour. It saves calls to the authorizer function. The response cache stores the backend response for a REST API stage. They are separate features and are configured separately. A bad authorizer cache key can let one user reuse another user's allow decision.

## 117: How do you handle a race condition where two clients change the same item through an API?

Use optimistic locking. Store a version number on the item and make the update conditional, so it only succeeds when the version matches what the client read. DynamoDB supports this with a condition expression. If the condition fails, return 409 Conflict and let the client read the item again and retry.

```javascript
import { DynamoDBClient } from "@aws-sdk/client-dynamodb";
import { DynamoDBDocumentClient, UpdateCommand } from "@aws-sdk/lib-dynamodb";

const db = DynamoDBDocumentClient.from(new DynamoDBClient({}));

export async function updateOrder(id, version, status) {
  await db.send(
    new UpdateCommand({
      TableName: process.env.TABLE_NAME,
      Key: { id },
      UpdateExpression: "SET #s = :s, #v = :next",
      ConditionExpression: "#v = :current",
      ExpressionAttributeNames: { "#s": "status", "#v": "version" },
      ExpressionAttributeValues: {
        ":s": status,
        ":current": version,
        ":next": version + 1,
      },
    }),
  );
}
```

## 118: How do you make a POST route safe to retry?

Accept an `Idempotency-Key` header from the client and store the result of the first call under that key in DynamoDB with a conditional write. If the same key arrives again, return the saved result instead of doing the work twice. Set a TTL on the key record so old keys are removed. The AWS Lambda Powertools idempotency utility does this pattern for you.

## 119: How does API Gateway handle the Lambda cold start, and how does that affect API latency?

When no warm environment is ready, Lambda must start one, which adds latency to the first request. API Gateway does not hide this delay. Options include provisioned concurrency on the function, keeping the package small, reusing SDK clients outside the handler, and using the Node.js runtime with fewer dependencies. Provisioned concurrency costs money even when idle, so measure first.

## 120: How do you prevent API Gateway throttling from breaking a downstream database?

Set a stage or method throttle below the database limit, or put an SQS queue between the API and the database so that bursts are smoothed. Use usage plans for paying customers so that heavy users are limited. Watch the throttle metrics and the database metrics together, since the throttle is per API, not per backend.

## 121: What is the difference between API Gateway throttling and Lambda concurrency limits?

API Gateway throttling limits the request rate that reaches the API, and it returns 429 to the client. Lambda concurrency limits how many function executions can run at the same time in your account or on one function. When the Lambda limit is hit, the call is throttled inside Lambda, and API Gateway returns a 500 or 502 depending on the integration. Set both limits to match what the backend can handle.

## 122: How do you monitor API Gateway in production?

Watch the CloudWatch metrics `Count`, `4XXError`, `5XXError`, `Latency` and `IntegrationLatency`. A rise in `Latency` with flat `IntegrationLatency` points at API Gateway or the network. A rise in both points at the backend. Create alarms on the error rates and the p99 latency, and check the access logs for the request IDs of failed calls.

## 123: What does the difference between Latency and IntegrationLatency tell you?

`Latency` is the total time from when API Gateway gets the request to when it sends the last byte of the response. `IntegrationLatency` is the time spent waiting for the backend. The difference is the time API Gateway itself spends on the request and response. Use the two together to find where the time goes.

## 124: How do you do blue-green deployment with API Gateway?

Create a new stage or deployment that points to the new Lambda version or alias. Use canary traffic on a REST API to send a small share to the new version, and watch the errors and latency. When the new version is healthy, move the stage variable or the deployment to the new version. Roll back by pointing the stage back to the old version, which is fast because nothing is rebuilt.

## 125: How do you move a REST API from an edge-optimized endpoint to a regional endpoint?

Create a new API with a regional endpoint type, or change the endpoint type on the existing API if the console allows it. Update the custom domain name to use a certificate in the same Region as the API, and move the DNS record. If you use CloudFront in front, point the distribution origin at the regional domain. Test in a staging domain first, because the certificate and DNS changes can cause downtime.

## 126: How do you secure a public REST API against common attacks?

Use AWS WAF with managed rule groups for common threats such as SQL injection and bad inputs, rate-based rules for abusive IP addresses, and request validation in the REST API. Require authentication with Cognito or a Lambda authorizer, add usage plans for quotas, and turn on access logs. Keep the Lambda role small, and validate all input inside the function too.

## 127: How do you protect API Gateway from data exfiltration through the API?

Limit the size of responses and the number of records per response. Use resource policies or VPC endpoint rules so only trusted networks call the API. Log every access with the caller identity. Use alerts on unusual volume from one user. Pagination limits and per-user quotas also reduce the amount of data one stolen key can take.

## 128: What is the difference between an IAM role for the API and the role for the Lambda integration?

With a Lambda proxy integration, the API does not need a role to call Lambda, but API Gateway needs a resource-based permission on the function, which the console adds for you. With an AWS service integration or a non-proxy Lambda integration, API Gateway assumes an IAM execution role to call the service. Keep the two roles separate, and give each the least rights it needs.

## 129: How does API Gateway authorize the call to Lambda in a proxy integration?

Lambda has a resource policy that allows the API Gateway principal to invoke the function, and it can be limited by the source ARN of the API and the stage. Without this permission, the call fails and the client gets a 500 error. Use the `add-permission` command or the infrastructure template to scope it to one API.

## 130: How do you version an API in API Gateway?

You can use separate stages, such as `v1` and `v2`, with their own deployments, or use path versioning such as `/v1/orders` and `/v2/orders` as separate resources. Another option is a custom domain with base path mapping, where `api.example.com/v1` points to one API and `api.example.com/v2` to another. Pick one method and document it, because mixing methods makes the routing hard to follow.

## 131: How do you migrate a REST API to an HTTP API with minimal disruption?

Create the HTTP API with the same routes and integrations, test it with the same requests, and compare logs and responses. Move traffic by changing the custom domain mapping or the DNS record in small steps. Keep the REST API running during the change so you can switch back. Check the features you use, because REST-only features such as usage plans, API keys and request validation have no direct HTTP API equivalent.

## 132: What is a common cause of a Lambda authorizer returning a 500 error?

The most common cause is a function that throws or returns a policy document in the wrong shape. The authorizer must return a valid IAM policy with `principalId` and `policyDocument`, or API Gateway treats the result as a failure. Test the function with sample events and check the CloudWatch logs for the authorizer function.

## 133: How do you make Lambda authorizer decisions safe to cache?

Use a cache key that includes the full token or identity source, and keep the policy scoped to the methods the caller needs. Avoid wildcards for resources that depend on the user's role. Set a short cache time for sensitive APIs. Test that a token for one user never returns an allow for another user.

## 134: What is the difference between an API Gateway custom domain with a regional endpoint and an edge endpoint for certificate management?

A regional custom domain needs an ACM certificate in the same Region as the API. An edge-optimized custom domain needs the certificate in us-east-1, because CloudFront reads certificates from that Region. Mixing these up is a common cause of a failed domain setup.

## 135: How does API Gateway handle binary content?

For REST APIs, you list the binary media types, such as `image/png` or `application/pdf`, in the API settings. Matching requests and responses are passed as base64 with the right flags. Without this setup, binary data is corrupted or rejected. HTTP APIs pass binary bodies to Lambda as base64 and set `isBase64Encoded` in the event, so the function must check that flag before it reads the body.

## 136: What is the right way to test an API Gateway integration in CI?

Test the Lambda code with unit tests that call the handler with sample events. For the API, deploy to a test stage and run an end-to-end suite with real HTTP calls. Use a tool such as AWS SAM local or a test environment with a separate account. Keep the test data separate, and clean it up at the end of each run.

## 137: What is the purpose of the context variable in a mapping template?

In a REST API mapping template, `$context` gives access to request details such as the request ID, the caller identity, the stage and the authorizer values. It is available in both request and response templates. It is useful when the template needs to add a request ID or a user ID to the backend payload.

## 138: How do you avoid a Lambda function timing out when an API Gateway request is slow?

Set the Lambda timeout lower than the integration timeout, add timeouts to the outgoing calls the function makes, such as HTTP or database calls, and use `AbortSignal.timeout` for fetch calls. Keep connections warm by reusing clients. A function that waits forever will cost money and cause 504s for the client.

```javascript
export const handler = async () => {
  const res = await fetch("https://api.example.com/data", {
    signal: AbortSignal.timeout(5000),
  });
  const data = await res.json();
  return { statusCode: 200, body: JSON.stringify(data) };
};
```

## 139: How do you handle partial failures when a Lambda call to API Gateway fans out to several services?

Call the services in parallel with `Promise.allSettled`, so one failure does not hide the results of the others. Return a body that marks each part as ok or failed, and log each failure with the request ID. Set timeouts on each call so the slowest service does not block the rest.

## 140: What is the risk of putting business logic in mapping templates?

Mapping templates are hard to test, hard to read and hard to review. VTL errors often appear only at runtime, and the logic can drift from the code that the team tests. Put the logic in Lambda, where you can unit test it, and keep the templates small or remove them altogether.

## 141: How do you move an API Gateway configuration between accounts?

Define the API as code with CloudFormation, SAM, CDK or Terraform, and deploy the same template to each account. Export the OpenAPI definition if you need a copy, but keep the infrastructure template as the source of truth. Copy the Lambda code with its deployment pipeline, and recreate secrets and custom domains with account-specific values.

## 142: How do you find the cost drivers of an API Gateway setup?

Look at the bill by usage type. REST API requests and data transfer are usually the largest lines, then WebSocket messages and connection minutes. Lambda invocations, duration and CloudWatch logs often cost as much as the API. Turning on caching, moving to HTTP APIs where possible, and reducing log volume can lower the total.

## 143: How would you design an API for uploading and processing large video files?

Use a presigned S3 multipart upload. The API returns an upload ID and presigned URLs for each part, the client uploads the parts directly to S3, and then calls a complete route. S3 event notifications start a Lambda or Step Functions workflow for processing. The API only handles small JSON calls, so the 10 MB limit and the 29-second timeout never affect the file transfer.

## 144: How would you design real-time updates for a dashboard with thousands of viewers?

Use a WebSocket API for the live updates, with a DynamoDB table for subscriptions. Publish changes once to an SNS topic or EventBridge, and have a Lambda fan out the updates to the connected clients in batches. Send the full state on connect, then only the changes. Monitor the number of management API calls, since each message is a separate call.

## 145: How would you choose between Lambda with API Gateway and a container service for a busy API?

Lambda with API Gateway is simple and scales to zero, and it works well for spiky traffic and short requests. A container service behind an Application Load Balancer or App Runner is often cheaper when traffic is steady and the requests are long or need a persistent connection. The request time limits, cold starts and cost per request decide the choice, so measure with a real load test.

## 146: How do you test the throttling behavior of an API before a launch?

Run a load test with a tool such as k6 or Artillery against a staging stage, and increase the rate until the API returns 429. Check that the throttle matches your settings, and that the backend stays healthy at that rate. Check the Lambda concurrency and the database limits at the same time. Record the results so you know the real capacity.

## 147: What is the difference between a usage plan and a resource policy for limiting access?

A usage plan limits how much one API key can call an API, by rate and quota, and it is a way to bill or track customers. A resource policy decides who is allowed to reach the API at all, based on account, IP address, VPC or principal. Use the resource policy for access control and the usage plan for quotas. Neither replaces proper authentication.

## 148: How do you handle a sudden change in the API contract without breaking clients?

Add new fields and new routes instead of changing existing ones. Keep the old version running on its own stage or path until clients have moved. Use a deprecation header or a note in the docs, and track who still calls the old version with access logs or usage plan keys. Remove the old version only after the traffic falls to zero.

## 149: How do you debug an API Gateway timeout that only happens for some users?

Look at the access logs for the slow requests and group them by path, user agent, Region and caller. Check whether the slow calls use a specific edge location, a large payload or a particular query. Compare `Latency` and `IntegrationLatency` for those requests, then check the backend trace in X-Ray. Often the cause is a slow database query for one data set, not the network.

## 150: What trade-offs would you explain to a team choosing between REST, HTTP and WebSocket APIs?

REST APIs have the most features, including usage plans, API keys, caching, request validation, canary releases, private endpoints and response streaming, but they cost more and have a 29-second default timeout. HTTP APIs are cheaper and faster, with JWT authorizers and simple CORS, but they lack many REST features and have a 30-second integration timeout. WebSocket APIs are for two-way real-time messages with small payloads, and they need connection management. Choose by the features the product needs, then design around the limits of the type you pick.
