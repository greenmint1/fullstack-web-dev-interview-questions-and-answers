# Solutions Architect Interview Questions and Answers

_Last updated: December 3, 2026_

This file has 600 interview questions and answers for a Solutions Architect role on a JavaScript and Node.js stack: 200 easy, 200 moderate and 200 advanced. It covers React 19, Next.js 16, Redux Toolkit 2, Tailwind CSS v4, Node.js 24 LTS, NestJS 11, AWS, SQL with Prisma ORM 7, MongoDB with Mongoose, GraphQL, Redis, Apache Kafka 4, event-driven architecture, RabbitMQ 4, Stripe, BullMQ 5, Docker, GitHub Actions, Kubernetes, Terraform, AI engineering, Claude Code, the Claude API and OWASP. Code examples use JavaScript and Node.js.

## Table of Contents

- [Easy Questions (1-200)](#easy-questions-1-200)
- [Moderate Questions (201-400)](#moderate-questions-201-400)
- [Advanced Questions (401-600)](#advanced-questions-401-600)

### Easy Questions (1-200)

- [1: What does a Solutions Architect do?](#1-what-does-a-solutions-architect-do)
- [2: What is the difference between a Solutions Architect, a Software Architect and an Enterprise Architect?](#2-what-is-the-difference-between-a-solutions-architect-a-software-architect-and-an-enterprise-architect)
- [3: What are functional and non-functional requirements?](#3-what-are-functional-and-non-functional-requirements)
- [4: What is an Architecture Decision Record (ADR)?](#4-what-is-an-architecture-decision-record-adr)
- [5: What is the difference between a monolith and microservices?](#5-what-is-the-difference-between-a-monolith-and-microservices)
- [6: What is a modular monolith?](#6-what-is-a-modular-monolith)
- [7: What is horizontal scaling versus vertical scaling?](#7-what-is-horizontal-scaling-versus-vertical-scaling)
- [8: What do availability numbers like 99.9% and 99.99% mean?](#8-what-do-availability-numbers-like-999-and-9999-mean)
- [9: What are SLA, SLO and SLI?](#9-what-are-sla-slo-and-sli)
- [10: What is the CAP theorem?](#10-what-is-the-cap-theorem)
- [11: What is React?](#11-what-is-react)
- [12: What is JSX?](#12-what-is-jsx)
- [13: What is the difference between props and state?](#13-what-is-the-difference-between-props-and-state)
- [14: How does useState work?](#14-how-does-usestate-work)
- [15: What is useEffect used for?](#15-what-is-useeffect-used-for)
- [16: Why do lists in React need a key?](#16-why-do-lists-in-react-need-a-key)
- [17: What are React Server Components?](#17-what-are-react-server-components)
- [18: What is the Context API?](#18-what-is-the-context-api)
- [19: What is a custom hook?](#19-what-is-a-custom-hook)
- [20: What is the React Compiler?](#20-what-is-the-react-compiler)
- [21: What is Next.js?](#21-what-is-nextjs)
- [22: What is the difference between the App Router and the Pages Router?](#22-what-is-the-difference-between-the-app-router-and-the-pages-router)
- [23: What are SSR, SSG and ISR?](#23-what-are-ssr-ssg-and-isr)
- [24: What are layout.js and page.js in the App Router?](#24-what-are-layoutjs-and-pagejs-in-the-app-router)
- [25: What is a Server Action or Server Function in Next.js?](#25-what-is-a-server-action-or-server-function-in-nextjs)
- [26: What is proxy.ts in Next.js 16?](#26-what-is-proxyts-in-nextjs-16)
- [27: How do you add metadata like the page title in the App Router?](#27-how-do-you-add-metadata-like-the-page-title-in-the-app-router)
- [28: What does next/image do?](#28-what-does-nextimage-do)
- [29: What is Redux Toolkit?](#29-what-is-redux-toolkit)
- [30: What is a slice in Redux Toolkit?](#30-what-is-a-slice-in-redux-toolkit)
- [31: How do you create a store with Redux Toolkit?](#31-how-do-you-create-a-store-with-redux-toolkit)
- [32: How do React components read from and write to a Redux store?](#32-how-do-react-components-read-from-and-write-to-a-redux-store)
- [33: What is RTK Query?](#33-what-is-rtk-query)
- [34: When do you not need Redux?](#34-when-do-you-not-need-redux)
- [35: What is Tailwind CSS?](#35-what-is-tailwind-css)
- [36: What changed in Tailwind CSS v4?](#36-what-changed-in-tailwind-css-v4)
- [37: How do you add custom colors in Tailwind v4?](#37-how-do-you-add-custom-colors-in-tailwind-v4)
- [38: How does responsive design work in Tailwind?](#38-how-does-responsive-design-work-in-tailwind)
- [39: How do you do dark mode in Tailwind?](#39-how-do-you-do-dark-mode-in-tailwind)
- [40: What are state variants like hover and focus in Tailwind?](#40-what-are-state-variants-like-hover-and-focus-in-tailwind)
- [41: What is Node.js?](#41-what-is-nodejs)
- [42: What is the event loop?](#42-what-is-the-event-loop)
- [43: What is the difference between CommonJS and ES modules in Node?](#43-what-is-the-difference-between-commonjs-and-es-modules-in-node)
- [44: What are streams in Node.js?](#44-what-are-streams-in-nodejs)
- [45: How do you read environment variables in Node?](#45-how-do-you-read-environment-variables-in-node)
- [46: What is npm and what is package-lock.json?](#46-what-is-npm-and-what-is-package-lockjson)
- [47: What is the built-in Node.js test runner?](#47-what-is-the-built-in-nodejs-test-runner)
- [48: How do you handle errors in async Node code?](#48-how-do-you-handle-errors-in-async-node-code)
- [49: What is the difference between process.nextTick, setImmediate and setTimeout?](#49-what-is-the-difference-between-processnexttick-setimmediate-and-settimeout)
- [50: Can Node.js run TypeScript directly?](#50-can-nodejs-run-typescript-directly)
- [51: What is NestJS?](#51-what-is-nestjs)
- [52: What is a module in NestJS?](#52-what-is-a-module-in-nestjs)
- [53: What is a controller in NestJS?](#53-what-is-a-controller-in-nestjs)
- [54: What is a provider and how does dependency injection work in NestJS?](#54-what-is-a-provider-and-how-does-dependency-injection-work-in-nestjs)
- [55: What are pipes in NestJS?](#55-what-are-pipes-in-nestjs)
- [56: What are guards in NestJS?](#56-what-are-guards-in-nestjs)
- [57: What are interceptors in NestJS?](#57-what-are-interceptors-in-nestjs)
- [58: What are exception filters in NestJS?](#58-what-are-exception-filters-in-nestjs)
- [59: What is AWS and what are regions and availability zones?](#59-what-is-aws-and-what-are-regions-and-availability-zones)
- [60: What is EC2?](#60-what-is-ec2)
- [61: What is S3?](#61-what-is-s3)
- [62: What is AWS Lambda?](#62-what-is-aws-lambda)
- [63: What is IAM?](#63-what-is-iam)
- [64: What is a VPC?](#64-what-is-a-vpc)
- [65: What is RDS?](#65-what-is-rds)
- [66: What is DynamoDB?](#66-what-is-dynamodb)
- [67: What is CloudFront?](#67-what-is-cloudfront)
- [68: What are SQS and SNS?](#68-what-are-sqs-and-sns)
- [69: What is an Application Load Balancer?](#69-what-is-an-application-load-balancer)
- [70: What is the AWS shared responsibility model?](#70-what-is-the-aws-shared-responsibility-model)
- [71: What is a relational database?](#71-what-is-a-relational-database)
- [72: What does ACID mean?](#72-what-does-acid-mean)
- [73: What is the difference between INNER JOIN and LEFT JOIN?](#73-what-is-the-difference-between-inner-join-and-left-join)
- [74: What is an index in a database?](#74-what-is-an-index-in-a-database)
- [75: What is database normalization?](#75-what-is-database-normalization)
- [76: What is Prisma ORM?](#76-what-is-prisma-orm)
- [77: What does a Prisma schema look like?](#77-what-does-a-prisma-schema-look-like)
- [78: How do you run basic queries with Prisma Client?](#78-how-do-you-run-basic-queries-with-prisma-client)
- [79: What is the difference between prisma migrate dev and prisma migrate deploy?](#79-what-is-the-difference-between-prisma-migrate-dev-and-prisma-migrate-deploy)
- [80: What is a database transaction and how do you use one in Prisma?](#80-what-is-a-database-transaction-and-how-do-you-use-one-in-prisma)
- [81: What is MongoDB?](#81-what-is-mongodb)
- [82: What is Mongoose?](#82-what-is-mongoose)
- [83: What is the difference between embedding and referencing in MongoDB?](#83-what-is-the-difference-between-embedding-and-referencing-in-mongodb)
- [84: What does populate do in Mongoose?](#84-what-does-populate-do-in-mongoose)
- [85: What is the aggregation pipeline in MongoDB?](#85-what-is-the-aggregation-pipeline-in-mongodb)
- [86: What is a replica set in MongoDB?](#86-what-is-a-replica-set-in-mongodb)
- [87: What is the difference between lean() and normal queries in Mongoose?](#87-what-is-the-difference-between-lean-and-normal-queries-in-mongoose)
- [88: When would you choose MongoDB over a SQL database?](#88-when-would-you-choose-mongodb-over-a-sql-database)
- [89: What is GraphQL?](#89-what-is-graphql)
- [90: What is a GraphQL schema?](#90-what-is-a-graphql-schema)
- [91: What is a resolver in GraphQL?](#91-what-is-a-resolver-in-graphql)
- [92: What is the difference between a query and a mutation in GraphQL?](#92-what-is-the-difference-between-a-query-and-a-mutation-in-graphql)
- [93: What are GraphQL subscriptions?](#93-what-are-graphql-subscriptions)
- [94: What is the N+1 problem in GraphQL?](#94-what-is-the-n1-problem-in-graphql)
- [95: When is REST a better choice than GraphQL?](#95-when-is-rest-a-better-choice-than-graphql)
- [96: What is Apollo Server?](#96-what-is-apollo-server)
- [97: What is Redis?](#97-what-is-redis)
- [98: How do you use Redis as a cache in Node.js?](#98-how-do-you-use-redis-as-a-cache-in-nodejs)
- [99: What is a TTL in Redis?](#99-what-is-a-ttl-in-redis)
- [100: What persistence options does Redis have?](#100-what-persistence-options-does-redis-have)
- [101: What is a sorted set in Redis and what is it used for?](#101-what-is-a-sorted-set-in-redis-and-what-is-it-used-for)
- [102: What is Redis pub/sub?](#102-what-is-redis-pubsub)
- [103: What is the difference between Redis and Memcached?](#103-what-is-the-difference-between-redis-and-memcached)
- [104: What is Redis Cluster?](#104-what-is-redis-cluster)
- [105: What is Apache Kafka?](#105-what-is-apache-kafka)
- [106: What are topics and partitions in Kafka?](#106-what-are-topics-and-partitions-in-kafka)
- [107: What is a consumer group in Kafka?](#107-what-is-a-consumer-group-in-kafka)
- [108: What is an offset in Kafka?](#108-what-is-an-offset-in-kafka)
- [109: What is the role of the message key in Kafka?](#109-what-is-the-role-of-the-message-key-in-kafka)
- [110: What is KRaft in Kafka?](#110-what-is-kraft-in-kafka)
- [111: How do you produce and consume messages in Node.js with Kafka?](#111-how-do-you-produce-and-consume-messages-in-nodejs-with-kafka)
- [112: What is the replication factor in Kafka?](#112-what-is-the-replication-factor-in-kafka)
- [113: What is event-driven architecture?](#113-what-is-event-driven-architecture)
- [114: What is the difference between an event, a command and a query?](#114-what-is-the-difference-between-an-event-a-command-and-a-query)
- [115: What is eventual consistency?](#115-what-is-eventual-consistency)
- [116: What is pub/sub?](#116-what-is-pubsub)
- [117: What is the difference between a message queue and an event stream?](#117-what-is-the-difference-between-a-message-queue-and-an-event-stream)
- [118: What is a dead letter queue?](#118-what-is-a-dead-letter-queue)
- [119: What is RabbitMQ?](#119-what-is-rabbitmq)
- [120: What are the exchange types in RabbitMQ?](#120-what-are-the-exchange-types-in-rabbitmq)
- [121: What is an acknowledgement in RabbitMQ?](#121-what-is-an-acknowledgement-in-rabbitmq)
- [122: What is prefetch in RabbitMQ?](#122-what-is-prefetch-in-rabbitmq)
- [123: How do you publish and consume with RabbitMQ in Node.js?](#123-how-do-you-publish-and-consume-with-rabbitmq-in-nodejs)
- [124: What is a quorum queue in RabbitMQ?](#124-what-is-a-quorum-queue-in-rabbitmq)
- [125: When would you pick RabbitMQ over Kafka?](#125-when-would-you-pick-rabbitmq-over-kafka)
- [126: What is Stripe?](#126-what-is-stripe)
- [127: What is a PaymentIntent in Stripe?](#127-what-is-a-paymentintent-in-stripe)
- [128: What is Stripe Checkout?](#128-what-is-stripe-checkout)
- [129: What are Stripe webhooks?](#129-what-are-stripe-webhooks)
- [130: What are test mode and the Stripe CLI used for?](#130-what-are-test-mode-and-the-stripe-cli-used-for)
- [131: What is a Customer object in Stripe?](#131-what-is-a-customer-object-in-stripe)
- [132: What are Products and Prices in Stripe?](#132-what-are-products-and-prices-in-stripe)
- [133: What is BullMQ?](#133-what-is-bullmq)
- [134: How do you create a queue and a worker in BullMQ?](#134-how-do-you-create-a-queue-and-a-worker-in-bullmq)
- [135: How do retries work in BullMQ?](#135-how-do-retries-work-in-bullmq)
- [136: How do you schedule delayed or repeating jobs in BullMQ?](#136-how-do-you-schedule-delayed-or-repeating-jobs-in-bullmq)
- [137: Why does BullMQ need Redis?](#137-why-does-bullmq-need-redis)
- [138: What are the main job states in BullMQ?](#138-what-are-the-main-job-states-in-bullmq)
- [139: What is Docker?](#139-what-is-docker)
- [140: What is the difference between an image and a container?](#140-what-is-the-difference-between-an-image-and-a-container)
- [141: What does a basic Dockerfile for a Node.js app look like?](#141-what-does-a-basic-dockerfile-for-a-nodejs-app-look-like)
- [142: What is Docker Compose?](#142-what-is-docker-compose)
- [143: What is a Docker volume?](#143-what-is-a-docker-volume)
- [144: What is .dockerignore for?](#144-what-is-dockerignore-for)
- [145: What is a multi-stage build?](#145-what-is-a-multi-stage-build)
- [146: What is a container registry?](#146-what-is-a-container-registry)
- [147: What is GitHub Actions?](#147-what-is-github-actions)
- [148: What does a simple CI workflow for Node.js look like?](#148-what-does-a-simple-ci-workflow-for-nodejs-look-like)
- [149: What is a runner in GitHub Actions?](#149-what-is-a-runner-in-github-actions)
- [150: How do you use secrets in GitHub Actions?](#150-how-do-you-use-secrets-in-github-actions)
- [151: What is a matrix build in GitHub Actions?](#151-what-is-a-matrix-build-in-github-actions)
- [152: What are GitHub Actions environments?](#152-what-are-github-actions-environments)
- [153: What is Kubernetes?](#153-what-is-kubernetes)
- [154: What is a Pod?](#154-what-is-a-pod)
- [155: What is a Deployment in Kubernetes?](#155-what-is-a-deployment-in-kubernetes)
- [156: What is a Service in Kubernetes?](#156-what-is-a-service-in-kubernetes)
- [157: What is the difference between a ConfigMap and a Secret?](#157-what-is-the-difference-between-a-configmap-and-a-secret)
- [158: What are liveness, readiness and startup probes?](#158-what-are-liveness-readiness-and-startup-probes)
- [159: What is a namespace in Kubernetes?](#159-what-is-a-namespace-in-kubernetes)
- [160: What is kubectl?](#160-what-is-kubectl)
- [161: What is Terraform?](#161-what-is-terraform)
- [162: What is the basic Terraform workflow?](#162-what-is-the-basic-terraform-workflow)
- [163: What is a provider in Terraform?](#163-what-is-a-provider-in-terraform)
- [164: What is Terraform state?](#164-what-is-terraform-state)
- [165: What are variables and outputs in Terraform?](#165-what-are-variables-and-outputs-in-terraform)
- [166: What is a Terraform module?](#166-what-is-a-terraform-module)
- [167: What is the difference between resource and data blocks in Terraform?](#167-what-is-the-difference-between-resource-and-data-blocks-in-terraform)
- [168: What is AI engineering?](#168-what-is-ai-engineering)
- [169: What is a large language model (LLM)?](#169-what-is-a-large-language-model-llm)
- [170: What is a token?](#170-what-is-a-token)
- [171: What is a context window?](#171-what-is-a-context-window)
- [172: What is a system prompt?](#172-what-is-a-system-prompt)
- [173: What is RAG (retrieval-augmented generation)?](#173-what-is-rag-retrieval-augmented-generation)
- [174: What is an embedding?](#174-what-is-an-embedding)
- [175: What is a vector database?](#175-what-is-a-vector-database)
- [176: What is hallucination in LLMs and how do you reduce it?](#176-what-is-hallucination-in-llms-and-how-do-you-reduce-it)
- [177: What is Claude Code?](#177-what-is-claude-code)
- [178: What is CLAUDE.md?](#178-what-is-claudemd)
- [179: What are slash commands in Claude Code?](#179-what-are-slash-commands-in-claude-code)
- [180: What are permission modes in Claude Code?](#180-what-are-permission-modes-in-claude-code)
- [181: What is MCP (Model Context Protocol)?](#181-what-is-mcp-model-context-protocol)
- [182: How can you run Claude Code without the interactive UI?](#182-how-can-you-run-claude-code-without-the-interactive-ui)
- [183: What is the Claude API?](#183-what-is-the-claude-api)
- [184: How do you send a basic request with the Anthropic TypeScript SDK?](#184-how-do-you-send-a-basic-request-with-the-anthropic-typescript-sdk)
- [185: What are the current Claude model families?](#185-what-are-the-current-claude-model-families)
- [186: What is the messages array in the Claude API?](#186-what-is-the-messages-array-in-the-claude-api)
- [187: What is max_tokens and what is stop_reason?](#187-what-is-max_tokens-and-what-is-stop_reason)
- [188: What is streaming in the Claude API?](#188-what-is-streaming-in-the-claude-api)
- [189: What is tool use (function calling) in the Claude API?](#189-what-is-tool-use-function-calling-in-the-claude-api)
- [190: How is the Claude API priced?](#190-how-is-the-claude-api-priced)
- [191: What is OWASP?](#191-what-is-owasp)
- [192: What is in the OWASP Top 10:2025?](#192-what-is-in-the-owasp-top-102025)
- [193: What is broken access control?](#193-what-is-broken-access-control)
- [194: What is SQL injection and how do you prevent it?](#194-what-is-sql-injection-and-how-do-you-prevent-it)
- [195: What is cross-site scripting (XSS)?](#195-what-is-cross-site-scripting-xss)
- [196: What is CSRF?](#196-what-is-csrf)
- [197: How should passwords be stored?](#197-how-should-passwords-be-stored)
- [198: What is the principle of least privilege?](#198-what-is-the-principle-of-least-privilege)
- [199: What are security headers and which ones matter most?](#199-what-are-security-headers-and-which-ones-matter-most)
- [200: What is the OWASP Top 10 for LLM Applications?](#200-what-is-the-owasp-top-10-for-llm-applications)

### Moderate Questions (201-400)

- [201: How do you start designing a new system when you get a vague request?](#201-how-do-you-start-designing-a-new-system-when-you-get-a-vague-request)
- [202: How do you estimate capacity for a new system?](#202-how-do-you-estimate-capacity-for-a-new-system)
- [203: What is the difference between synchronous and asynchronous communication between services?](#203-what-is-the-difference-between-synchronous-and-asynchronous-communication-between-services)
- [204: What is a Backend for Frontend (BFF)?](#204-what-is-a-backend-for-frontend-bff)
- [205: What is an API gateway and what does it do?](#205-what-is-an-api-gateway-and-what-does-it-do)
- [206: How do you choose between building and buying a component?](#206-how-do-you-choose-between-building-and-buying-a-component)
- [207: What is idempotency and why does it matter?](#207-what-is-idempotency-and-why-does-it-matter)
- [208: What is the difference between authentication and authorization?](#208-what-is-the-difference-between-authentication-and-authorization)
- [209: What are common ways to handle sessions in a web app?](#209-what-are-common-ways-to-handle-sessions-in-a-web-app)
- [210: What is OAuth 2.0 and OpenID Connect?](#210-what-is-oauth-20-and-openid-connect)
- [211: How do you design a REST API that is easy to change later?](#211-how-do-you-design-a-rest-api-that-is-easy-to-change-later)
- [212: What are the trade-offs of using serverless functions?](#212-what-are-the-trade-offs-of-using-serverless-functions)
- [213: How do you avoid unnecessary re-renders in React?](#213-how-do-you-avoid-unnecessary-re-renders-in-react)
- [214: What is useActionState in React 19?](#214-what-is-useactionstate-in-react-19)
- [215: What is useOptimistic used for?](#215-what-is-useoptimistic-used-for)
- [216: What is the use API in React 19?](#216-what-is-the-use-api-in-react-19)
- [217: What are error boundaries?](#217-what-are-error-boundaries)
- [218: How do you share state between sibling components?](#218-how-do-you-share-state-between-sibling-components)
- [219: What is Suspense and how does streaming work with it?](#219-what-is-suspense-and-how-does-streaming-work-with-it)
- [220: How do you handle forms in React for larger apps?](#220-how-do-you-handle-forms-in-react-for-larger-apps)
- [221: What is the Activity component in React?](#221-what-is-the-activity-component-in-react)
- [222: What is useEffectEvent?](#222-what-is-useeffectevent)
- [223: How does caching work in Next.js 16 with Cache Components?](#223-how-does-caching-work-in-nextjs-16-with-cache-components)
- [224: How do you revalidate cached data in Next.js?](#224-how-do-you-revalidate-cached-data-in-nextjs)
- [225: What changed about params, searchParams, cookies and headers in recent Next.js versions?](#225-what-changed-about-params-searchparams-cookies-and-headers-in-recent-nextjs-versions)
- [226: How do you fetch data in a Server Component?](#226-how-do-you-fetch-data-in-a-server-component)
- [227: When do you still need Route Handlers in Next.js?](#227-when-do-you-still-need-route-handlers-in-nextjs)
- [228: What is Turbopack?](#228-what-is-turbopack)
- [229: How do you deploy Next.js outside of Vercel?](#229-how-do-you-deploy-nextjs-outside-of-vercel)
- [230: How do you protect routes in a Next.js app?](#230-how-do-you-protect-routes-in-a-nextjs-app)
- [231: What is after() in Next.js?](#231-what-is-after-in-nextjs)
- [232: How do you handle environment variables in Next.js?](#232-how-do-you-handle-environment-variables-in-nextjs)
- [233: How does createAsyncThunk work?](#233-how-does-createasyncthunk-work)
- [234: How does cache invalidation with tags work in RTK Query?](#234-how-does-cache-invalidation-with-tags-work-in-rtk-query)
- [235: What is createEntityAdapter?](#235-what-is-createentityadapter)
- [236: What is the listener middleware in Redux Toolkit?](#236-what-is-the-listener-middleware-in-redux-toolkit)
- [237: How do you write memoized selectors in Redux Toolkit?](#237-how-do-you-write-memoized-selectors-in-redux-toolkit)
- [238: How do you use Redux Toolkit with Next.js App Router?](#238-how-do-you-use-redux-toolkit-with-nextjs-app-router)
- [239: How do you lazy load reducers in Redux Toolkit 2?](#239-how-do-you-lazy-load-reducers-in-redux-toolkit-2)
- [240: How do you install Tailwind v4 with Vite or Next.js?](#240-how-do-you-install-tailwind-v4-with-vite-or-nextjs)
- [241: How do you add custom utilities and variants in Tailwind v4?](#241-how-do-you-add-custom-utilities-and-variants-in-tailwind-v4)
- [242: How do you avoid long, repeated class lists in Tailwind?](#242-how-do-you-avoid-long-repeated-class-lists-in-tailwind)
- [243: Why should you not build Tailwind class names from string pieces?](#243-why-should-you-not-build-tailwind-class-names-from-string-pieces)
- [244: How do container queries work in Tailwind v4?](#244-how-do-container-queries-work-in-tailwind-v4)
- [245: How do you build a design system with Tailwind?](#245-how-do-you-build-a-design-system-with-tailwind)
- [246: How do you avoid blocking the event loop in Node.js?](#246-how-do-you-avoid-blocking-the-event-loop-in-nodejs)
- [247: When would you use worker threads versus the cluster module?](#247-when-would-you-use-worker-threads-versus-the-cluster-module)
- [248: What is AsyncLocalStorage?](#248-what-is-asynclocalstorage)
- [249: How do you shut down a Node.js server gracefully?](#249-how-do-you-shut-down-a-nodejs-server-gracefully)
- [250: What is backpressure in Node.js streams?](#250-what-is-backpressure-in-nodejs-streams)
- [251: How do you find a memory leak in a Node.js app?](#251-how-do-you-find-a-memory-leak-in-a-nodejs-app)
- [252: What is the Node.js permission model?](#252-what-is-the-nodejs-permission-model)
- [253: How do you structure a Node.js backend project?](#253-how-do-you-structure-a-nodejs-backend-project)
- [254: How do you do structured logging in Node.js?](#254-how-do-you-do-structured-logging-in-nodejs)
- [255: How do you call other HTTP services from Node.js safely?](#255-how-do-you-call-other-http-services-from-nodejs-safely)
- [256: How do you configure a NestJS app per environment?](#256-how-do-you-configure-a-nestjs-app-per-environment)
- [257: What is the request lifecycle in NestJS?](#257-what-is-the-request-lifecycle-in-nestjs)
- [258: What are dynamic modules in NestJS?](#258-what-are-dynamic-modules-in-nestjs)
- [259: What are provider scopes in NestJS?](#259-what-are-provider-scopes-in-nestjs)
- [260: How do you test a NestJS service?](#260-how-do-you-test-a-nestjs-service)
- [261: How do you use Prisma with NestJS?](#261-how-do-you-use-prisma-with-nestjs)
- [262: What are NestJS microservices transporters?](#262-what-are-nestjs-microservices-transporters)
- [263: How do you add rate limiting in NestJS?](#263-how-do-you-add-rate-limiting-in-nestjs)
- [264: How do you build a GraphQL API with NestJS?](#264-how-do-you-build-a-graphql-api-with-nestjs)
- [265: When would you use ECS Fargate, EKS or Lambda on AWS?](#265-when-would-you-use-ecs-fargate-eks-or-lambda-on-aws)
- [266: How do you design a highly available web app on AWS?](#266-how-do-you-design-a-highly-available-web-app-on-aws)
- [267: What is the difference between security groups and network ACLs?](#267-what-is-the-difference-between-security-groups-and-network-acls)
- [268: What is a presigned URL in S3?](#268-what-is-a-presigned-url-in-s3)
- [269: What is EventBridge?](#269-what-is-eventbridge)
- [270: What are Step Functions?](#270-what-are-step-functions)
- [271: How do you store secrets on AWS?](#271-how-do-you-store-secrets-on-aws)
- [272: What is the difference between CloudWatch and CloudTrail?](#272-what-is-the-difference-between-cloudwatch-and-cloudtrail)
- [273: What is the difference between SQS standard and FIFO queues?](#273-what-is-the-difference-between-sqs-standard-and-fifo-queues)
- [274: What is a visibility timeout in SQS?](#274-what-is-a-visibility-timeout-in-sqs)
- [275: How do you connect Lambda to a relational database without running out of connections?](#275-how-do-you-connect-lambda-to-a-relational-database-without-running-out-of-connections)
- [276: How do you reduce Lambda cold starts?](#276-how-do-you-reduce-lambda-cold-starts)
- [277: How do you control AWS costs as an architect?](#277-how-do-you-control-aws-costs-as-an-architect)
- [278: How do you give a GitHub Actions workflow access to AWS without stored keys?](#278-how-do-you-give-a-github-actions-workflow-access-to-aws-without-stored-keys)
- [279: How do you read a SQL query plan?](#279-how-do-you-read-a-sql-query-plan)
- [280: What is a composite index and how does column order matter?](#280-what-is-a-composite-index-and-how-does-column-order-matter)
- [281: What are transaction isolation levels?](#281-what-are-transaction-isolation-levels)
- [282: What is the N+1 problem with ORMs and how do you fix it in Prisma?](#282-what-is-the-n1-problem-with-orms-and-how-do-you-fix-it-in-prisma)
- [283: How do you do pagination well in SQL?](#283-how-do-you-do-pagination-well-in-sql)
- [284: How do you run database migrations safely without downtime?](#284-how-do-you-run-database-migrations-safely-without-downtime)
- [285: What is connection pooling and why does it matter?](#285-what-is-connection-pooling-and-why-does-it-matter)
- [286: What is the difference between optimistic and pessimistic locking?](#286-what-is-the-difference-between-optimistic-and-pessimistic-locking)
- [287: How do you use raw SQL in Prisma safely?](#287-how-do-you-use-raw-sql-in-prisma-safely)
- [288: What is prisma.config.ts?](#288-what-is-prismaconfigts)
- [289: How do you design a MongoDB schema?](#289-how-do-you-design-a-mongodb-schema)
- [290: How do indexes work in MongoDB?](#290-how-do-indexes-work-in-mongodb)
- [291: How do you use transactions in Mongoose?](#291-how-do-you-use-transactions-in-mongoose)
- [292: What are Mongoose middleware hooks?](#292-what-are-mongoose-middleware-hooks)
- [293: What are change streams in MongoDB?](#293-what-are-change-streams-in-mongodb)
- [294: What is sharding in MongoDB?](#294-what-is-sharding-in-mongodb)
- [295: How does schema validation work in Mongoose versus MongoDB?](#295-how-does-schema-validation-work-in-mongoose-versus-mongodb)
- [296: What is the bucket pattern in MongoDB?](#296-what-is-the-bucket-pattern-in-mongodb)
- [297: How do you use DataLoader in GraphQL?](#297-how-do-you-use-dataloader-in-graphql)
- [298: How do you handle errors in GraphQL?](#298-how-do-you-handle-errors-in-graphql)
- [299: How do you do authorization in GraphQL?](#299-how-do-you-do-authorization-in-graphql)
- [300: How do you paginate in GraphQL?](#300-how-do-you-paginate-in-graphql)
- [301: What is GraphQL federation?](#301-what-is-graphql-federation)
- [302: What are persisted queries?](#302-what-are-persisted-queries)
- [303: How do you cache GraphQL responses?](#303-how-do-you-cache-graphql-responses)
- [304: How do you version a GraphQL API?](#304-how-do-you-version-a-graphql-api)
- [305: What are common caching strategies with Redis?](#305-what-are-common-caching-strategies-with-redis)
- [306: How do you invalidate cache entries correctly?](#306-how-do-you-invalidate-cache-entries-correctly)
- [307: What is a cache stampede and how do you prevent it?](#307-what-is-a-cache-stampede-and-how-do-you-prevent-it)
- [308: How do you build a rate limiter with Redis?](#308-how-do-you-build-a-rate-limiter-with-redis)
- [309: What are Redis Streams?](#309-what-are-redis-streams)
- [310: How do you store sessions in Redis?](#310-how-do-you-store-sessions-in-redis)
- [311: What eviction policies does Redis support?](#311-what-eviction-policies-does-redis-support)
- [312: How do you avoid big keys and hot keys in Redis?](#312-how-do-you-avoid-big-keys-and-hot-keys-in-redis)
- [313: How do you choose the number of partitions for a Kafka topic?](#313-how-do-you-choose-the-number-of-partitions-for-a-kafka-topic)
- [314: What are delivery semantics in Kafka?](#314-what-are-delivery-semantics-in-kafka)
- [315: What is an idempotent producer in Kafka?](#315-what-is-an-idempotent-producer-in-kafka)
- [316: What is consumer lag and why does it matter?](#316-what-is-consumer-lag-and-why-does-it-matter)
- [317: What is a rebalance in Kafka?](#317-what-is-a-rebalance-in-kafka)
- [318: What is log compaction in Kafka?](#318-what-is-log-compaction-in-kafka)
- [319: What is a schema registry and why use it with Kafka?](#319-what-is-a-schema-registry-and-why-use-it-with-kafka)
- [320: What is Kafka Connect?](#320-what-is-kafka-connect)
- [321: What is the transactional outbox pattern?](#321-what-is-the-transactional-outbox-pattern)
- [322: What is the saga pattern?](#322-what-is-the-saga-pattern)
- [323: What is the difference between choreography and orchestration?](#323-what-is-the-difference-between-choreography-and-orchestration)
- [324: What is CQRS?](#324-what-is-cqrs)
- [325: What is event sourcing?](#325-what-is-event-sourcing)
- [326: How do you make event consumers idempotent?](#326-how-do-you-make-event-consumers-idempotent)
- [327: What should an event message contain?](#327-what-should-an-event-message-contain)
- [328: How do you handle event ordering in an event-driven system?](#328-how-do-you-handle-event-ordering-in-an-event-driven-system)
- [329: How do you implement retries with delay in RabbitMQ?](#329-how-do-you-implement-retries-with-delay-in-rabbitmq)
- [330: What is a dead letter exchange in RabbitMQ?](#330-what-is-a-dead-letter-exchange-in-rabbitmq)
- [331: What are publisher confirms in RabbitMQ?](#331-what-are-publisher-confirms-in-rabbitmq)
- [332: What are RabbitMQ streams?](#332-what-are-rabbitmq-streams)
- [333: How do you scale consumers in RabbitMQ?](#333-how-do-you-scale-consumers-in-rabbitmq)
- [334: How do you keep message order in RabbitMQ?](#334-how-do-you-keep-message-order-in-rabbitmq)
- [335: What is the difference between a channel and a connection in RabbitMQ?](#335-what-is-the-difference-between-a-channel-and-a-connection-in-rabbitmq)
- [336: How do you verify Stripe webhooks in Node.js?](#336-how-do-you-verify-stripe-webhooks-in-nodejs)
- [337: Why and how do you use idempotency keys with Stripe?](#337-why-and-how-do-you-use-idempotency-keys-with-stripe)
- [338: How do subscriptions work in Stripe?](#338-how-do-subscriptions-work-in-stripe)
- [339: How do you handle webhook events that arrive twice or out of order?](#339-how-do-you-handle-webhook-events-that-arrive-twice-or-out-of-order)
- [340: What is SCA and 3D Secure in Stripe?](#340-what-is-sca-and-3d-secure-in-stripe)
- [341: What is Stripe Connect?](#341-what-is-stripe-connect)
- [342: How do you keep your database in sync with Stripe?](#342-how-do-you-keep-your-database-in-sync-with-stripe)
- [343: How do you test Stripe integrations?](#343-how-do-you-test-stripe-integrations)
- [344: How do you control concurrency and rate limits in BullMQ?](#344-how-do-you-control-concurrency-and-rate-limits-in-bullmq)
- [345: What is a FlowProducer in BullMQ?](#345-what-is-a-flowproducer-in-bullmq)
- [346: What are stalled jobs in BullMQ?](#346-what-are-stalled-jobs-in-bullmq)
- [347: How do you avoid duplicate jobs in BullMQ?](#347-how-do-you-avoid-duplicate-jobs-in-bullmq)
- [348: How do you monitor BullMQ queues?](#348-how-do-you-monitor-bullmq-queues)
- [349: How do you keep BullMQ from filling Redis memory?](#349-how-do-you-keep-bullmq-from-filling-redis-memory)
- [350: How do you use BullMQ with NestJS?](#350-how-do-you-use-bullmq-with-nestjs)
- [351: How do you make Docker images smaller and safer?](#351-how-do-you-make-docker-images-smaller-and-safer)
- [352: How do you pass secrets during a Docker build without leaking them?](#352-how-do-you-pass-secrets-during-a-docker-build-without-leaking-them)
- [353: How does Docker layer caching work?](#353-how-does-docker-layer-caching-work)
- [354: How do you build images for both AMD64 and ARM64?](#354-how-do-you-build-images-for-both-amd64-and-arm64)
- [355: What is the difference between CMD and ENTRYPOINT?](#355-what-is-the-difference-between-cmd-and-entrypoint)
- [356: How do containers on the same Docker network find each other?](#356-how-do-containers-on-the-same-docker-network-find-each-other)
- [357: How do you add health checks to a container?](#357-how-do-you-add-health-checks-to-a-container)
- [358: What is a reusable workflow in GitHub Actions?](#358-what-is-a-reusable-workflow-in-github-actions)
- [359: What is a composite action?](#359-what-is-a-composite-action)
- [360: How do you cache dependencies in GitHub Actions?](#360-how-do-you-cache-dependencies-in-github-actions)
- [361: How do you prevent two deploys from running at the same time?](#361-how-do-you-prevent-two-deploys-from-running-at-the-same-time)
- [362: How do you pass data between jobs in GitHub Actions?](#362-how-do-you-pass-data-between-jobs-in-github-actions)
- [363: What does the permissions key do in a workflow?](#363-what-does-the-permissions-key-do-in-a-workflow)
- [364: How do you deploy only when certain files change?](#364-how-do-you-deploy-only-when-certain-files-change)
- [365: How do resource requests and limits work in Kubernetes?](#365-how-do-resource-requests-and-limits-work-in-kubernetes)
- [366: What is a Horizontal Pod Autoscaler?](#366-what-is-a-horizontal-pod-autoscaler)
- [367: What is the difference between Ingress and the Gateway API?](#367-what-is-the-difference-between-ingress-and-the-gateway-api)
- [368: What is a StatefulSet?](#368-what-is-a-statefulset)
- [369: What is Helm?](#369-what-is-helm)
- [370: What is a PodDisruptionBudget?](#370-what-is-a-poddisruptionbudget)
- [371: How do rolling updates work in a Deployment?](#371-how-do-rolling-updates-work-in-a-deployment)
- [372: What is GitOps?](#372-what-is-gitops)
- [373: How do you set up a remote backend for Terraform on AWS?](#373-how-do-you-set-up-a-remote-backend-for-terraform-on-aws)
- [374: How do you manage several environments in Terraform?](#374-how-do-you-manage-several-environments-in-terraform)
- [375: How do you import existing resources into Terraform?](#375-how-do-you-import-existing-resources-into-terraform)
- [376: What are moved and removed blocks in Terraform?](#376-what-are-moved-and-removed-blocks-in-terraform)
- [377: How do you use count and for_each in Terraform?](#377-how-do-you-use-count-and-for_each-in-terraform)
- [378: How do you run Terraform in CI/CD?](#378-how-do-you-run-terraform-in-cicd)
- [379: How do you handle secrets in Terraform?](#379-how-do-you-handle-secrets-in-terraform)
- [380: How do you design a good prompt for a production feature?](#380-how-do-you-design-a-good-prompt-for-a-production-feature)
- [381: How do you evaluate an LLM feature?](#381-how-do-you-evaluate-an-llm-feature)
- [382: How do you chunk documents for RAG?](#382-how-do-you-chunk-documents-for-rag)
- [383: What is hybrid search?](#383-what-is-hybrid-search)
- [384: What is the difference between a workflow and an agent?](#384-what-is-the-difference-between-a-workflow-and-an-agent)
- [385: How do you control LLM costs in production?](#385-how-do-you-control-llm-costs-in-production)
- [386: What are Claude Code skills?](#386-what-are-claude-code-skills)
- [387: What are subagents in Claude Code?](#387-what-are-subagents-in-claude-code)
- [388: What are hooks in Claude Code?](#388-what-are-hooks-in-claude-code)
- [389: How do you share Claude Code settings with a team?](#389-how-do-you-share-claude-code-settings-with-a-team)
- [390: How do you use Claude Code in CI?](#390-how-do-you-use-claude-code-in-ci)
- [391: How does prompt caching work in the Claude API?](#391-how-does-prompt-caching-work-in-the-claude-api)
- [392: What is the Message Batches API?](#392-what-is-the-message-batches-api)
- [393: How do you get structured JSON output from Claude?](#393-how-do-you-get-structured-json-output-from-claude)
- [394: What are adaptive thinking and effort in the Claude API?](#394-what-are-adaptive-thinking-and-effort-in-the-claude-api)
- [395: How do you handle rate limits and errors from the Claude API?](#395-how-do-you-handle-rate-limits-and-errors-from-the-claude-api)
- [396: How do you prevent IDOR in an API?](#396-how-do-you-prevent-idor-in-an-api)
- [397: What is SSRF and how do you prevent it?](#397-what-is-ssrf-and-how-do-you-prevent-it)
- [398: What does the OWASP API Security Top 10 add on top of the web Top 10?](#398-what-does-the-owasp-api-security-top-10-add-on-top-of-the-web-top-10)
- [399: What is mass assignment and how do you prevent it?](#399-what-is-mass-assignment-and-how-do-you-prevent-it)
- [400: What is prompt injection?](#400-what-is-prompt-injection)

### Advanced Questions (401-600)

- [401: How would you design a multi-tenant SaaS platform?](#401-how-would-you-design-a-multi-tenant-saas-platform)
- [402: How would you design an e-commerce checkout that can handle a flash sale?](#402-how-would-you-design-an-e-commerce-checkout-that-can-handle-a-flash-sale)
- [403: How do you plan a migration from a monolith to services?](#403-how-do-you-plan-a-migration-from-a-monolith-to-services)
- [404: How do you decide service boundaries?](#404-how-do-you-decide-service-boundaries)
- [405: How do you design for disaster recovery?](#405-how-do-you-design-for-disaster-recovery)
- [406: When does an active-active multi-region setup make sense and what are the hard parts?](#406-when-does-an-active-active-multi-region-setup-make-sense-and-what-are-the-hard-parts)
- [407: How do you make a system resilient to a slow downstream dependency?](#407-how-do-you-make-a-system-resilient-to-a-slow-downstream-dependency)
- [408: What is backpressure at the system level and how do you apply it?](#408-what-is-backpressure-at-the-system-level-and-how-do-you-apply-it)
- [409: How do you design an audit log that can be trusted?](#409-how-do-you-design-an-audit-log-that-can-be-trusted)
- [410: How do you design a notification system for email, SMS and push?](#410-how-do-you-design-a-notification-system-for-email-sms-and-push)
- [411: How do you design a file upload pipeline for large files?](#411-how-do-you-design-a-file-upload-pipeline-for-large-files)
- [412: How do you design a search feature for a product catalog?](#412-how-do-you-design-a-search-feature-for-a-product-catalog)
- [413: How do you write and review a design document as an architect?](#413-how-do-you-write-and-review-a-design-document-as-an-architect)
- [414: How do you handle technical debt as an architect?](#414-how-do-you-handle-technical-debt-as-an-architect)
- [415: How do you choose a consistency model for a feature?](#415-how-do-you-choose-a-consistency-model-for-a-feature)
- [416: How does React's reconciliation work?](#416-how-does-reacts-reconciliation-work)
- [417: What are concurrent features in React?](#417-what-are-concurrent-features-in-react)
- [418: How does hydration work and what causes hydration errors?](#418-how-does-hydration-work-and-what-causes-hydration-errors)
- [419: How do you decide what should be a Server Component and what should be a Client Component?](#419-how-do-you-decide-what-should-be-a-server-component-and-what-should-be-a-client-component)
- [420: What security risks come with Server Components and Server Functions?](#420-what-security-risks-come-with-server-components-and-server-functions)
- [421: How do you design state management for a large React app?](#421-how-do-you-design-state-management-for-a-large-react-app)
- [422: How do you improve Core Web Vitals in a React app?](#422-how-do-you-improve-core-web-vitals-in-a-react-app)
- [423: How would you build a micro-frontend architecture, and when is it worth it?](#423-how-would-you-build-a-micro-frontend-architecture-and-when-is-it-worth-it)
- [424: How do you handle large lists in React?](#424-how-do-you-handle-large-lists-in-react)
- [425: How do you test a React and Next.js app at different levels?](#425-how-do-you-test-a-react-and-nextjs-app-at-different-levels)
- [426: How does Partial Prerendering work with Cache Components in Next.js 16?](#426-how-does-partial-prerendering-work-with-cache-components-in-nextjs-16)
- [427: What are the main caching layers in Next.js and how do they interact?](#427-what-are-the-main-caching-layers-in-nextjs-and-how-do-they-interact)
- [428: How do you run Next.js on several instances with consistent caching?](#428-how-do-you-run-nextjs-on-several-instances-with-consistent-caching)
- [429: How do you deal with version skew during Next.js deploys?](#429-how-do-you-deal-with-version-skew-during-nextjs-deploys)
- [430: How do you design authentication for a Next.js App Router app?](#430-how-do-you-design-authentication-for-a-nextjs-app-router-app)
- [431: How do you avoid data fetching waterfalls in the App Router?](#431-how-do-you-avoid-data-fetching-waterfalls-in-the-app-router)
- [432: When would you not choose Next.js?](#432-when-would-you-not-choose-nextjs)
- [433: How do you handle internationalization in Next.js App Router?](#433-how-do-you-handle-internationalization-in-nextjs-app-router)
- [434: How do you secure Server Actions against CSRF and abuse?](#434-how-do-you-secure-server-actions-against-csrf-and-abuse)
- [435: How do you observe and debug a Next.js app in production?](#435-how-do-you-observe-and-debug-a-nextjs-app-in-production)
- [436: How does Immer work inside Redux Toolkit reducers?](#436-how-does-immer-work-inside-redux-toolkit-reducers)
- [437: How does RTK Query handle cache lifetimes and request deduplication?](#437-how-does-rtk-query-handle-cache-lifetimes-and-request-deduplication)
- [438: How do you do optimistic updates in RTK Query?](#438-how-do-you-do-optimistic-updates-in-rtk-query)
- [439: How do you structure Redux Toolkit in a large codebase?](#439-how-do-you-structure-redux-toolkit-in-a-large-codebase)
- [440: How do you debug performance issues caused by Redux?](#440-how-do-you-debug-performance-issues-caused-by-redux)
- [441: How does the Tailwind v4 engine work and why is it faster?](#441-how-does-the-tailwind-v4-engine-work-and-why-is-it-faster)
- [442: How do you share a Tailwind design system across several apps in a monorepo?](#442-how-do-you-share-a-tailwind-design-system-across-several-apps-in-a-monorepo)
- [443: How do you support several themes or white-label brands with Tailwind?](#443-how-do-you-support-several-themes-or-white-label-brands-with-tailwind)
- [444: What are the trade-offs of Tailwind compared to CSS Modules or CSS-in-JS?](#444-what-are-the-trade-offs-of-tailwind-compared-to-css-modules-or-css-in-js)
- [445: How would you scale a Node.js API to handle 10x traffic?](#445-how-would-you-scale-a-nodejs-api-to-handle-10x-traffic)
- [446: How do you profile CPU usage in a production Node.js service?](#446-how-do-you-profile-cpu-usage-in-a-production-nodejs-service)
- [447: How does V8 garbage collection affect Node.js performance?](#447-how-does-v8-garbage-collection-affect-nodejs-performance)
- [448: How do you secure a Node.js app's dependency supply chain?](#448-how-do-you-secure-a-nodejs-apps-dependency-supply-chain)
- [449: How do you implement distributed tracing in Node.js services?](#449-how-do-you-implement-distributed-tracing-in-nodejs-services)
- [450: How do you handle CPU-heavy tasks like PDF generation in a Node.js system?](#450-how-do-you-handle-cpu-heavy-tasks-like-pdf-generation-in-a-nodejs-system)
- [451: How do you build a real-time feature like live chat at scale with Node.js?](#451-how-do-you-build-a-real-time-feature-like-live-chat-at-scale-with-nodejs)
- [452: How do you design a Node.js service to be twelve-factor compliant?](#452-how-do-you-design-a-nodejs-service-to-be-twelve-factor-compliant)
- [453: How do you protect a Node.js API from abuse and denial of service?](#453-how-do-you-protect-a-nodejs-api-from-abuse-and-denial-of-service)
- [454: How do you choose between Express, Fastify and NestJS for a new service?](#454-how-do-you-choose-between-express-fastify-and-nestjs-for-a-new-service)
- [455: How do you design a modular monolith with NestJS?](#455-how-do-you-design-a-modular-monolith-with-nestjs)
- [456: How does the CQRS module in NestJS work?](#456-how-does-the-cqrs-module-in-nestjs-work)
- [457: How do you handle circular dependencies in NestJS?](#457-how-do-you-handle-circular-dependencies-in-nestjs)
- [458: How do you build a Kafka consumer in NestJS that is safe in production?](#458-how-do-you-build-a-kafka-consumer-in-nestjs-that-is-safe-in-production)
- [459: How do you implement multi-tenancy in NestJS?](#459-how-do-you-implement-multi-tenancy-in-nestjs)
- [460: How do you version and document a NestJS API?](#460-how-do-you-version-and-document-a-nestjs-api)
- [461: How do you make NestJS start faster in serverless environments?](#461-how-do-you-make-nestjs-start-faster-in-serverless-environments)
- [462: How would you design a serverless API on AWS for unpredictable traffic?](#462-how-would-you-design-a-serverless-api-on-aws-for-unpredictable-traffic)
- [463: How do you design DynamoDB tables for an app with many access patterns?](#463-how-do-you-design-dynamodb-tables-for-an-app-with-many-access-patterns)
- [464: How do you avoid hot partitions in DynamoDB?](#464-how-do-you-avoid-hot-partitions-in-dynamodb)
- [465: How do you design networking for a multi-account AWS setup?](#465-how-do-you-design-networking-for-a-multi-account-aws-setup)
- [466: How do you reduce NAT gateway costs?](#466-how-do-you-reduce-nat-gateway-costs)
- [467: How do you choose between Aurora, RDS and DynamoDB?](#467-how-do-you-choose-between-aurora-rds-and-dynamodb)
- [468: How do you secure an AWS environment as a baseline?](#468-how-do-you-secure-an-aws-environment-as-a-baseline)
- [469: How do you design an event-driven pipeline on AWS with SNS, SQS and Lambda?](#469-how-do-you-design-an-event-driven-pipeline-on-aws-with-sns-sqs-and-lambda)
- [470: How do you handle partial failures when Lambda processes SQS batches?](#470-how-do-you-handle-partial-failures-when-lambda-processes-sqs-batches)
- [471: How do you deploy to ECS without downtime?](#471-how-do-you-deploy-to-ecs-without-downtime)
- [472: How do you design for compliance like GDPR on AWS?](#472-how-do-you-design-for-compliance-like-gdpr-on-aws)
- [473: When would you use Kinesis instead of SQS or Kafka on AWS?](#473-when-would-you-use-kinesis-instead-of-sqs-or-kafka-on-aws)
- [474: How do you implement blue-green or canary releases on AWS?](#474-how-do-you-implement-blue-green-or-canary-releases-on-aws)
- [475: How do you use AWS Bedrock in an architecture?](#475-how-do-you-use-aws-bedrock-in-an-architecture)
- [476: How do you scale a PostgreSQL database for a growing app?](#476-how-do-you-scale-a-postgresql-database-for-a-growing-app)
- [477: How does PostgreSQL MVCC work and what is VACUUM for?](#477-how-does-postgresql-mvcc-work-and-what-is-vacuum-for)
- [478: What is table partitioning in PostgreSQL and when do you use it?](#478-what-is-table-partitioning-in-postgresql-and-when-do-you-use-it)
- [479: How do you implement row-level security in PostgreSQL for multi-tenancy?](#479-how-do-you-implement-row-level-security-in-postgresql-for-multi-tenancy)
- [480: What are Prisma client extensions and how would you use them?](#480-what-are-prisma-client-extensions-and-how-would-you-use-them)
- [481: What are the trade-offs of using Prisma at scale?](#481-what-are-the-trade-offs-of-using-prisma-at-scale)
- [482: How do you handle schema migrations across many services that share a database?](#482-how-do-you-handle-schema-migrations-across-many-services-that-share-a-database)
- [483: How do you safely backfill data in a large table?](#483-how-do-you-safely-backfill-data-in-a-large-table)
- [484: How do you handle deadlocks in SQL databases?](#484-how-do-you-handle-deadlocks-in-sql-databases)
- [485: How do you choose between UUIDs and auto-increment ids?](#485-how-do-you-choose-between-uuids-and-auto-increment-ids)
- [486: How do you design a MongoDB schema for high write throughput?](#486-how-do-you-design-a-mongodb-schema-for-high-write-throughput)
- [487: What are read and write concerns in MongoDB?](#487-what-are-read-and-write-concerns-in-mongodb)
- [488: How do you run MongoDB transactions efficiently and what are their limits?](#488-how-do-you-run-mongodb-transactions-efficiently-and-what-are-their-limits)
- [489: How do you migrate a MongoDB schema over time?](#489-how-do-you-migrate-a-mongodb-schema-over-time)
- [490: How do you use MongoDB Atlas Vector Search in a RAG system?](#490-how-do-you-use-mongodb-atlas-vector-search-in-a-rag-system)
- [491: How do you debug a slow MongoDB query?](#491-how-do-you-debug-a-slow-mongodb-query)
- [492: When would you move from MongoDB to a relational database, or the other way around?](#492-when-would-you-move-from-mongodb-to-a-relational-database-or-the-other-way-around)
- [493: How do you protect a GraphQL API from expensive queries?](#493-how-do-you-protect-a-graphql-api-from-expensive-queries)
- [494: How does GraphQL federation plan queries, and what are the performance concerns?](#494-how-does-graphql-federation-plan-queries-and-what-are-the-performance-concerns)
- [495: How do you scale GraphQL subscriptions?](#495-how-do-you-scale-graphql-subscriptions)
- [496: How would you migrate a REST API to GraphQL without breaking clients?](#496-how-would-you-migrate-a-rest-api-to-graphql-without-breaking-clients)
- [497: What are the security risks specific to GraphQL?](#497-what-are-the-security-risks-specific-to-graphql)
- [498: How do you handle file uploads in a GraphQL architecture?](#498-how-do-you-handle-file-uploads-in-a-graphql-architecture)
- [499: How do you monitor a GraphQL API?](#499-how-do-you-monitor-a-graphql-api)
- [500: How do you design a Redis setup for high availability?](#500-how-do-you-design-a-redis-setup-for-high-availability)
- [501: How do you implement a distributed lock with Redis and what are its limits?](#501-how-do-you-implement-a-distributed-lock-with-redis-and-what-are-its-limits)
- [502: When would you use Lua scripts or functions in Redis?](#502-when-would-you-use-lua-scripts-or-functions-in-redis)
- [503: How do you size and tune Redis memory?](#503-how-do-you-size-and-tune-redis-memory)
- [504: How do you use Redis as a vector store or for semantic caching?](#504-how-do-you-use-redis-as-a-vector-store-or-for-semantic-caching)
- [505: What problems happen when you use Redis as a primary database?](#505-what-problems-happen-when-you-use-redis-as-a-primary-database)
- [506: How do you handle Redis failover in Node.js clients?](#506-how-do-you-handle-redis-failover-in-nodejs-clients)
- [507: How do you design a leaderboard for millions of players?](#507-how-do-you-design-a-leaderboard-for-millions-of-players)
- [508: How does Kafka guarantee durability and what settings control it?](#508-how-does-kafka-guarantee-durability-and-what-settings-control-it)
- [509: How do Kafka transactions and exactly-once processing work?](#509-how-do-kafka-transactions-and-exactly-once-processing-work)
- [510: How do you design Kafka topics for an event-driven platform?](#510-how-do-you-design-kafka-topics-for-an-event-driven-platform)
- [511: How do you handle poison messages in Kafka consumers?](#511-how-do-you-handle-poison-messages-in-kafka-consumers)
- [512: How do you replay events from Kafka safely?](#512-how-do-you-replay-events-from-kafka-safely)
- [513: What are share groups (Queues for Kafka)?](#513-what-are-share-groups-queues-for-kafka)
- [514: How do you do stream processing on Kafka?](#514-how-do-you-do-stream-processing-on-kafka)
- [515: How do you migrate or upgrade a Kafka cluster with no downtime?](#515-how-do-you-migrate-or-upgrade-a-kafka-cluster-with-no-downtime)
- [516: How do you size a Kafka cluster?](#516-how-do-you-size-a-kafka-cluster)
- [517: How do you implement the outbox pattern with PostgreSQL and Kafka in Node.js?](#517-how-do-you-implement-the-outbox-pattern-with-postgresql-and-kafka-in-nodejs)
- [518: How do you design a saga for order processing with compensation?](#518-how-do-you-design-a-saga-for-order-processing-with-compensation)
- [519: How do you evolve event schemas without breaking consumers?](#519-how-do-you-evolve-event-schemas-without-breaking-consumers)
- [520: How do you trace a request across asynchronous services?](#520-how-do-you-trace-a-request-across-asynchronous-services)
- [521: How do you test an event-driven system?](#521-how-do-you-test-an-event-driven-system)
- [522: How do you handle the "dual write" problem without an outbox?](#522-how-do-you-handle-the-dual-write-problem-without-an-outbox)
- [523: When is event-driven architecture the wrong choice?](#523-when-is-event-driven-architecture-the-wrong-choice)
- [524: How do you build read models (projections) from events?](#524-how-do-you-build-read-models-projections-from-events)
- [525: How does a RabbitMQ quorum queue handle failures and what are the trade-offs?](#525-how-does-a-rabbitmq-quorum-queue-handle-failures-and-what-are-the-trade-offs)
- [526: How do you design RabbitMQ topology for a microservices system?](#526-how-do-you-design-rabbitmq-topology-for-a-microservices-system)
- [527: How do you run RabbitMQ in production safely?](#527-how-do-you-run-rabbitmq-in-production-safely)
- [528: How do you handle very large message backlogs in RabbitMQ?](#528-how-do-you-handle-very-large-message-backlogs-in-rabbitmq)
- [529: How do you implement request/reply over RabbitMQ?](#529-how-do-you-implement-requestreply-over-rabbitmq)
- [530: How do you handle message priority in RabbitMQ?](#530-how-do-you-handle-message-priority-in-rabbitmq)
- [531: How would you design a billing system on top of Stripe for a SaaS product?](#531-how-would-you-design-a-billing-system-on-top-of-stripe-for-a-saas-product)
- [532: How do you design a webhook processing pipeline for Stripe that never loses events?](#532-how-do-you-design-a-webhook-processing-pipeline-for-stripe-that-never-loses-events)
- [533: How do you handle usage-based billing with Stripe?](#533-how-do-you-handle-usage-based-billing-with-stripe)
- [534: How do you handle refunds, disputes and failed payments in a Stripe integration?](#534-how-do-you-handle-refunds-disputes-and-failed-payments-in-a-stripe-integration)
- [535: How do you keep PCI DSS scope small with Stripe?](#535-how-do-you-keep-pci-dss-scope-small-with-stripe)
- [536: How do you build a marketplace payment flow with Stripe Connect?](#536-how-do-you-build-a-marketplace-payment-flow-with-stripe-connect)
- [537: How do you handle Stripe API version upgrades?](#537-how-do-you-handle-stripe-api-version-upgrades)
- [538: How do you design a reliable checkout flow that avoids double charges?](#538-how-do-you-design-a-reliable-checkout-flow-that-avoids-double-charges)
- [539: How does BullMQ guarantee that a job is processed by only one worker?](#539-how-does-bullmq-guarantee-that-a-job-is-processed-by-only-one-worker)
- [540: How do you scale BullMQ to high job volumes?](#540-how-do-you-scale-bullmq-to-high-job-volumes)
- [541: What are sandboxed processors in BullMQ and when do you use them?](#541-what-are-sandboxed-processors-in-bullmq-and-when-do-you-use-them)
- [542: How do you build a reliable scheduled job system with BullMQ across many instances?](#542-how-do-you-build-a-reliable-scheduled-job-system-with-bullmq-across-many-instances)
- [543: When would you choose BullMQ over SQS, RabbitMQ or Kafka?](#543-when-would-you-choose-bullmq-over-sqs-rabbitmq-or-kafka)
- [544: How do you handle long-running jobs in BullMQ?](#544-how-do-you-handle-long-running-jobs-in-bullmq)
- [545: How do container isolation and security work at the kernel level?](#545-how-do-container-isolation-and-security-work-at-the-kernel-level)
- [546: How do you harden containers for production?](#546-how-do-you-harden-containers-for-production)
- [547: How do you make Docker builds fast in CI for a monorepo?](#547-how-do-you-make-docker-builds-fast-in-ci-for-a-monorepo)
- [548: How do you handle signals and PID 1 issues in Node.js containers?](#548-how-do-you-handle-signals-and-pid-1-issues-in-nodejs-containers)
- [549: What is an SBOM and image provenance, and why do they matter?](#549-what-is-an-sbom-and-image-provenance-and-why-do-they-matter)
- [550: When would you not use containers?](#550-when-would-you-not-use-containers)
- [551: How do you secure GitHub Actions workflows against supply chain attacks?](#551-how-do-you-secure-github-actions-workflows-against-supply-chain-attacks)
- [552: How do you design a CI/CD pipeline for a monorepo with many services?](#552-how-do-you-design-a-cicd-pipeline-for-a-monorepo-with-many-services)
- [553: How do you implement progressive delivery from GitHub Actions?](#553-how-do-you-implement-progressive-delivery-from-github-actions)
- [554: How do you run self-hosted GitHub runners securely and at scale?](#554-how-do-you-run-self-hosted-github-runners-securely-and-at-scale)
- [555: How do you enforce standards across many repos' workflows?](#555-how-do-you-enforce-standards-across-many-repos-workflows)
- [556: How do you produce verifiable build artifacts in GitHub Actions?](#556-how-do-you-produce-verifiable-build-artifacts-in-github-actions)
- [557: How does the Kubernetes control plane work?](#557-how-does-the-kubernetes-control-plane-work)
- [558: How do you design a multi-tenant Kubernetes cluster?](#558-how-do-you-design-a-multi-tenant-kubernetes-cluster)
- [559: How do network policies work in Kubernetes?](#559-how-do-network-policies-work-in-kubernetes)
- [560: How do you autoscale nodes in Kubernetes, and what is Karpenter?](#560-how-do-you-autoscale-nodes-in-kubernetes-and-what-is-karpenter)
- [561: How do you debug a Pod stuck in CrashLoopBackOff?](#561-how-do-you-debug-a-pod-stuck-in-crashloopbackoff)
- [562: How do you manage secrets in Kubernetes securely?](#562-how-do-you-manage-secrets-in-kubernetes-securely)
- [563: What are native sidecar containers in Kubernetes?](#563-what-are-native-sidecar-containers-in-kubernetes)
- [564: When should you use a service mesh?](#564-when-should-you-use-a-service-mesh)
- [565: How do you structure Terraform for a large organization?](#565-how-do-you-structure-terraform-for-a-large-organization)
- [566: How do you handle drift in Terraform?](#566-how-do-you-handle-drift-in-terraform)
- [567: How do you test Terraform code?](#567-how-do-you-test-terraform-code)
- [568: How do you refactor Terraform safely?](#568-how-do-you-refactor-terraform-safely)
- [569: How do you manage provider and module versions in Terraform?](#569-how-do-you-manage-provider-and-module-versions-in-terraform)
- [570: Terraform, OpenTofu, Pulumi or CDK: how do you choose?](#570-terraform-opentofu-pulumi-or-cdk-how-do-you-choose)
- [571: How would you design a production RAG system for company documents?](#571-how-would-you-design-a-production-rag-system-for-company-documents)
- [572: How do you enforce document permissions in RAG?](#572-how-do-you-enforce-document-permissions-in-rag)
- [573: How do you design an AI agent that takes actions safely?](#573-how-do-you-design-an-ai-agent-that-takes-actions-safely)
- [574: How do you choose between fine-tuning, RAG and prompt engineering?](#574-how-do-you-choose-between-fine-tuning-rag-and-prompt-engineering)
- [575: How do you build an evaluation pipeline that runs in CI?](#575-how-do-you-build-an-evaluation-pipeline-that-runs-in-ci)
- [576: How do you monitor LLM features in production?](#576-how-do-you-monitor-llm-features-in-production)
- [577: How do you handle model upgrades in an AI product?](#577-how-do-you-handle-model-upgrades-in-an-ai-product)
- [578: How do you design an LLM gateway for a company?](#578-how-do-you-design-an-llm-gateway-for-a-company)
- [579: How do you set up Claude Code for a large team codebase?](#579-how-do-you-set-up-claude-code-for-a-large-team-codebase)
- [580: How do you keep Claude Code's token usage and cost under control?](#580-how-do-you-keep-claude-codes-token-usage-and-cost-under-control)
- [581: How do you use Claude Code safely on sensitive repositories?](#581-how-do-you-use-claude-code-safely-on-sensitive-repositories)
- [582: How do you use the Claude Agent SDK to build a custom agent?](#582-how-do-you-use-the-claude-agent-sdk-to-build-a-custom-agent)
- [583: How do you automate code review with Claude Code in a pipeline?](#583-how-do-you-automate-code-review-with-claude-code-in-a-pipeline)
- [584: How do plugins and marketplaces work in Claude Code?](#584-how-do-plugins-and-marketplaces-work-in-claude-code)
- [585: How do you design a tool-using agent loop with the Claude API?](#585-how-do-you-design-a-tool-using-agent-loop-with-the-claude-api)
- [586: How do you structure prompts to get the most from prompt caching?](#586-how-do-you-structure-prompts-to-get-the-most-from-prompt-caching)
- [587: How do you handle very long conversations or agent runs with the Claude API?](#587-how-do-you-handle-very-long-conversations-or-agent-runs-with-the-claude-api)
- [588: How do you connect Claude API apps to MCP servers?](#588-how-do-you-connect-claude-api-apps-to-mcp-servers)
- [589: How do you choose a Claude model and effort level for each feature?](#589-how-do-you-choose-a-claude-model-and-effort-level-for-each-feature)
- [590: How do you handle refusals and safety in a Claude-based product?](#590-how-do-you-handle-refusals-and-safety-in-a-claude-based-product)
- [591: How do you keep data private when using the Claude API?](#591-how-do-you-keep-data-private-when-using-the-claude-api)
- [592: How do you build authorization for a complex app (RBAC, ABAC, ReBAC)?](#592-how-do-you-build-authorization-for-a-complex-app-rbac-abac-rebac)
- [593: How do you design secure JWT-based authentication between services?](#593-how-do-you-design-secure-jwt-based-authentication-between-services)
- [594: What is A03 Software Supply Chain Failures in the OWASP Top 10:2025 and how do you defend against it?](#594-what-is-a03-software-supply-chain-failures-in-the-owasp-top-102025-and-how-do-you-defend-against-it)
- [595: What is A10 Mishandling of Exceptional Conditions in the OWASP Top 10:2025?](#595-what-is-a10-mishandling-of-exceptional-conditions-in-the-owasp-top-102025)
- [596: How do you threat model a new system?](#596-how-do-you-threat-model-a-new-system)
- [597: How do you protect an LLM application against excessive agency and improper output handling?](#597-how-do-you-protect-an-llm-application-against-excessive-agency-and-improper-output-handling)
- [598: How do you design secrets management across a whole platform?](#598-how-do-you-design-secrets-management-across-a-whole-platform)
- [599: How do you build security into the development lifecycle as an architect?](#599-how-do-you-build-security-into-the-development-lifecycle-as-an-architect)
- [600: You join a company as Solutions Architect and find a fragile system with frequent outages. What do you do in the first 90 days?](#600-you-join-a-company-as-solutions-architect-and-find-a-fragile-system-with-frequent-outages-what-do-you-do-in-the-first-90-days)

---

# Easy Questions (1-200)

## 1: What does a Solutions Architect do?

A Solutions Architect takes a business problem and turns it into a technical design that a team can build, run and pay for. They pick the main building blocks (frontend, backend, data stores, messaging, cloud services), define how they talk to each other, and write down why each choice was made.

They sit between product, engineering, security and operations. A big part of the job is trade-offs: cost against speed, simple against flexible, build against buy.

## 2: What is the difference between a Solutions Architect, a Software Architect and an Enterprise Architect?

A Software Architect focuses on the inside of one application: modules, patterns, code structure. A Solutions Architect designs a full solution for one business need, which can span several applications, cloud services and third parties. An Enterprise Architect looks at the whole company: which systems exist, how they fit together, and standards that every team should follow.

In smaller companies one person often does all three.

## 3: What are functional and non-functional requirements?

Functional requirements describe what the system does, for example "a user can pay for an order with a card". Non-functional requirements describe how well it does it: performance, availability, security, scalability, cost, maintainability and compliance.

Architects usually spend more time on non-functional requirements, because they drive most big decisions, like picking a database or deciding between a monolith and services.

## 4: What is an Architecture Decision Record (ADR)?

An ADR is a short document that records one architecture decision: the context, the options that were considered, the decision, and its consequences. It is usually stored in the repo as markdown, for example `docs/adr/0007-use-kafka-for-order-events.md`.

ADRs help new team members understand why things are the way they are, and they stop the team from reopening the same discussion every few months.

## 5: What is the difference between a monolith and microservices?

A monolith is one deployable application that holds all features. Microservices split the system into small services that are deployed separately, each owning its own data and talking over the network.

A monolith is simpler to build, test and deploy, and is usually the right start. Microservices help when many teams need to ship on their own schedule or when parts of the system have very different scaling needs, but they add network failures, distributed data and more operations work.

## 6: What is a modular monolith?

A modular monolith is one deployable app that is split inside into clear modules with strict boundaries, for example `orders`, `billing`, `catalog`. Modules talk through public interfaces, not by reaching into each other's tables.

It gives most of the code organization benefits of microservices without the network and deployment cost. If one module later needs to scale on its own, it can be pulled out into a service more easily.

## 7: What is horizontal scaling versus vertical scaling?

Vertical scaling means giving one machine more CPU, memory or disk. Horizontal scaling means adding more machines and spreading the load across them.

Vertical scaling is simple but has a ceiling and a single point of failure. Horizontal scaling needs stateless services, a load balancer and shared state stored somewhere else (a database, Redis), but it can grow much further.

## 8: What do availability numbers like 99.9% and 99.99% mean?

They describe how much downtime is allowed. 99.9% ("three nines") allows about 43 minutes of downtime per month. 99.99% allows about 4.3 minutes per month.

Each extra nine usually costs a lot more: multi-AZ or multi-region setups, automatic failover, and stricter release processes. An architect should agree on the target with the business before designing for it.

## 9: What are SLA, SLO and SLI?

An SLI (service level indicator) is a measured value, like the percentage of requests that succeed in under 300 ms. An SLO (service level objective) is the internal target for that value, like 99.9% over 30 days. An SLA (service level agreement) is a contract with customers that says what happens, often refunds, if the promise is broken.

SLOs are usually stricter than SLAs so the team has a safety margin.

## 10: What is the CAP theorem?

The CAP theorem says that when a network partition happens in a distributed data store, you have to choose between consistency (every read sees the latest write) and availability (every request gets a response). You cannot fully have both during a partition.

In practice, systems like PostgreSQL with a single primary lean toward consistency, while systems like DynamoDB or Cassandra with default settings lean toward availability with eventual consistency.

## 11: What is React?

React is a JavaScript library for building user interfaces out of components. A component is a function that takes props and returns JSX describing what should be on the screen. When state or props change, React re-renders the component and updates the DOM with the minimum changes needed.

React 19 is the current major version. It added Actions, `useActionState`, `useOptimistic`, the `use` API and stable Server Components support for frameworks.

## 12: What is JSX?

JSX is a syntax extension that lets you write HTML-like markup inside JavaScript. A build tool turns it into function calls that create React elements.

```jsx
function Greeting({ name }) {
  return <h1 className="title">Hello, {name}</h1>;
}
```

You use `className` instead of `class`, and you put JavaScript expressions inside curly braces.

## 13: What is the difference between props and state?

Props are inputs passed to a component by its parent. The component should treat them as read-only. State is data the component owns and can change over time, for example with `useState`.

When state changes, the component re-renders. When a parent passes new props, the child re-renders too.

## 14: How does useState work?

`useState` returns the current value and a setter. Calling the setter schedules a re-render with the new value.

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount((c) => c + 1)}>{count}</button>;
}
```

Use the updater form (`c => c + 1`) when the new value depends on the old one, so several updates in a row do not read a stale value.

## 15: What is useEffect used for?

`useEffect` runs code after React has updated the screen. It is for syncing with things outside React: subscriptions, timers, browser APIs, or a WebSocket. It can return a cleanup function that runs before the next effect and when the component unmounts.

You should not use it to compute values from props or state; do that during render. For data fetching, prefer a framework feature or a library like TanStack Query or RTK Query.

## 16: Why do lists in React need a key?

The `key` tells React which item is which between renders, so it can keep state and DOM nodes attached to the right item when the list is reordered, filtered or added to. Use a stable unique id from the data.

Using the array index as a key causes bugs when items move, because state sticks to the position instead of the item.

## 17: What are React Server Components?

Server Components run only on the server. They can read from a database or file system directly, and their code is never sent to the browser, which keeps the JavaScript bundle smaller. They cannot use state, effects or browser APIs.

Client Components are marked with `"use client"` at the top of the file and run in the browser as well. Frameworks like Next.js use Server Components by default in the App Router.

## 18: What is the Context API?

Context lets a parent provide a value that any component below it can read without passing props through every level. It is good for things like the current theme, locale or logged-in user.

Every component that reads the context re-renders when the value changes, so it is not a good fit for state that changes often. For that, use a state library such as Redux Toolkit or Zustand.

## 19: What is a custom hook?

A custom hook is a function whose name starts with `use` and that calls other hooks. It lets you share stateful logic between components without sharing markup.

```jsx
function useOnline() {
  const [online, setOnline] = useState(navigator.onLine);
  useEffect(() => {
    const on = () => setOnline(true);
    const off = () => setOnline(false);
    window.addEventListener("online", on);
    window.addEventListener("offline", off);
    return () => {
      window.removeEventListener("online", on);
      window.removeEventListener("offline", off);
    };
  }, []);
  return online;
}
```

## 20: What is the React Compiler?

The React Compiler is a build-time tool that adds memoization to components and hooks for you. It reached 1.0 in late 2025. With it, you rarely need to write `useMemo`, `useCallback` or `React.memo` by hand.

It only works correctly if your code follows the Rules of React, like not mutating props or state and calling hooks only at the top level.

## 21: What is Next.js?

Next.js is a React framework that adds routing, server rendering, static generation, data fetching, caching, image and font optimization, and a build system. Next.js 16 uses the App Router, where folders inside `app/` become routes and components are Server Components by default.

It can run on Vercel, in a Node.js server, in a Docker container, or as a static export.

## 22: What is the difference between the App Router and the Pages Router?

The Pages Router is the older system where each file in `pages/` is a route and data is loaded with functions like `getServerSideProps`. The App Router lives in `app/`, supports nested layouts, Server Components, streaming with Suspense, and Server Functions.

New projects should use the App Router. The Pages Router is still supported, so you will meet it in older codebases.

## 23: What are SSR, SSG and ISR?

SSR (server-side rendering) builds the HTML on every request. SSG (static site generation) builds the HTML once at build time. ISR (incremental static regeneration) serves static HTML but rebuilds it in the background after a set time or when you revalidate it.

Static and ISR pages are faster and cheaper to serve. SSR is needed when the page depends on the request, like cookies or the current user.

## 24: What are layout.js and page.js in the App Router?

`page.js` defines the UI of a route and makes the route public. `layout.js` wraps the pages below it and keeps its state when you move between child routes, which is good for navigation bars and sidebars.

Other special files include `loading.js` (a Suspense fallback), `error.js` (an error boundary), and `not-found.js`.

## 25: What is a Server Action or Server Function in Next.js?

A Server Function is an async function marked with `"use server"` that runs on the server but can be called from the client, often from a form. When used for mutations it is called a Server Action.

```jsx
// app/actions.js
"use server";
export async function createPost(formData) {
  const title = formData.get("title");
  await db.post.create({ data: { title } });
}
```

Each Server Function is a public HTTP endpoint, so you must check authentication and validate input inside it.

## 26: What is proxy.ts in Next.js 16?

In Next.js 16 the old `middleware.ts` file was renamed to `proxy.ts` (or `proxy.js`), and the exported function is named `proxy`. It runs before a request reaches a route and can redirect, rewrite or set headers, for example to send logged-out users to `/login`.

`middleware.ts` still works for now but is deprecated. Keep the proxy light: it should not be the only place where you check permissions.

## 27: How do you add metadata like the page title in the App Router?

You export a `metadata` object or a `generateMetadata` function from a `layout.js` or `page.js`.

```js
export const metadata = {
  title: "Pricing",
  description: "Plans and prices",
};
```

Next.js turns this into `<title>`, `<meta>` and Open Graph tags in the HTML head.

## 28: What does next/image do?

The `Image` component from `next/image` resizes images, serves modern formats like WebP or AVIF, lazy loads images below the fold, and reserves space to prevent layout shift. You give it a `width` and `height`, or use `fill` with a sized parent.

Remote images need their hosts listed in `images.remotePatterns` in `next.config.js`.

## 29: What is Redux Toolkit?

Redux Toolkit (RTK) is the official way to write Redux. It gives you `configureStore`, `createSlice`, `createAsyncThunk`, `createEntityAdapter` and RTK Query. It removes most of the boilerplate of classic Redux and uses Immer, so reducers can be written as if they mutate state.

Hand-written Redux with `createStore` and switch statements is legacy.

## 30: What is a slice in Redux Toolkit?

A slice is a piece of the store with its own reducers and generated action creators, created with `createSlice`.

```js
import { createSlice } from "@reduxjs/toolkit";

const cartSlice = createSlice({
  name: "cart",
  initialState: { items: [] },
  reducers: {
    added(state, action) {
      state.items.push(action.payload);
    },
  },
});

export const { added } = cartSlice.actions;
export default cartSlice.reducer;
```

## 31: How do you create a store with Redux Toolkit?

Use `configureStore` and pass the reducers. It sets up Redux DevTools and default middleware, including thunk and development checks for mutations and non-serializable values.

```js
import { configureStore } from "@reduxjs/toolkit";
import cart from "./cartSlice";

export const store = configureStore({ reducer: { cart } });
```

## 32: How do React components read from and write to a Redux store?

Wrap the app in `<Provider store={store}>` from `react-redux`. Then use `useSelector` to read data and `useDispatch` to send actions.

```jsx
const items = useSelector((state) => state.cart.items);
const dispatch = useDispatch();
dispatch(added({ id: 1, name: "Book" }));
```

## 33: What is RTK Query?

RTK Query is a data fetching and caching tool built into Redux Toolkit. You define endpoints with `createApi`, and it generates hooks like `useGetProductsQuery`. It handles loading states, caching, deduplication of requests and cache invalidation with tags.

It is a good fit when an app already uses Redux. Without Redux, TanStack Query does a similar job.

## 34: When do you not need Redux?

If most of your state is server data, a data fetching library and Server Components cover it. If local state is small, `useState` and context are enough.

Redux makes sense when a lot of client state is shared across many distant components, when you need predictable updates you can trace in DevTools, or when the team already knows it well.

## 35: What is Tailwind CSS?

Tailwind is a utility-first CSS framework. Instead of writing custom class names and CSS files, you compose small classes like `flex`, `p-4`, `text-sm` and `bg-blue-600` directly in markup. The build only outputs the classes you use.

```html
<button class="rounded-lg bg-blue-600 px-4 py-2 text-white hover:bg-blue-700">
  Save
</button>
```

## 36: What changed in Tailwind CSS v4?

Tailwind v4 moved configuration into CSS. You add `@import "tailwindcss";` and define design tokens with `@theme` instead of a `tailwind.config.js` file. It has a new, much faster engine, finds your source files on its own, uses modern CSS like cascade layers and `oklch` colors, and has container queries built in.

The JavaScript config still works with `@config`, but the CSS-first setup is the default.

## 37: How do you add custom colors in Tailwind v4?

Define CSS variables inside `@theme`. Tailwind creates matching utilities from the variable names.

```css
@import "tailwindcss";

@theme {
  --color-brand-500: oklch(0.62 0.19 255);
  --font-display: "Inter", sans-serif;
}
```

Now `bg-brand-500` and `font-display` work in your markup.

## 38: How does responsive design work in Tailwind?

Tailwind is mobile first. Classes without a prefix apply to all sizes, and prefixes like `sm:`, `md:`, `lg:` apply from that breakpoint up.

```html
<div class="grid grid-cols-1 gap-4 md:grid-cols-3"></div>
```

This is one column on phones and three columns from the `md` breakpoint.

## 39: How do you do dark mode in Tailwind?

Use the `dark:` prefix, for example `bg-white dark:bg-gray-900`. By default it follows the user's system setting through `prefers-color-scheme`.

To toggle it with a class instead, override the variant in CSS:

```css
@custom-variant dark (&:where(.dark, .dark *));
```

## 40: What are state variants like hover and focus in Tailwind?

They are prefixes that apply a class only in a certain state: `hover:`, `focus:`, `focus-visible:`, `active:`, `disabled:`, and many more. You can also style a child based on a parent with `group` and `group-hover:`, or based on a sibling with `peer` and `peer-checked:`.

## 41: What is Node.js?

Node.js is a JavaScript runtime built on the V8 engine. It runs JavaScript outside the browser and is mostly used for servers, CLIs and build tools. It uses an event loop and non-blocking I/O, so one process can handle many connections at once.

Node.js 24 is the Active LTS line at the end of 2026, Node 26 moved to LTS in late October 2026, and Node 22 is in maintenance.

## 42: What is the event loop?

The event loop is how Node runs async code on a single main thread. It takes callbacks from queues (timers, I/O, `setImmediate`, close events) and runs them one at a time. Between steps it drains the microtask queue, which holds resolved promise callbacks and `process.nextTick` callbacks.

Because it is one thread, a long synchronous task blocks every other request.

## 43: What is the difference between CommonJS and ES modules in Node?

CommonJS uses `require` and `module.exports` and loads modules synchronously. ES modules use `import` and `export`, support top-level `await`, and are the JavaScript standard.

Node treats `.mjs` files, and `.js` files in a package with `"type": "module"`, as ES modules. Current Node versions can also `require()` an ES module that has no top-level `await`, which makes mixing the two much easier.

## 44: What are streams in Node.js?

Streams handle data in chunks instead of loading it all into memory. There are readable, writable, duplex and transform streams. They are used for files, HTTP bodies, compression and sockets.

```js
import { createReadStream, createWriteStream } from "node:fs";
import { createGzip } from "node:zlib";
import { pipeline } from "node:stream/promises";

await pipeline(
  createReadStream("big.log"),
  createGzip(),
  createWriteStream("big.log.gz"),
);
```

`pipeline` handles errors and backpressure for you.

## 45: How do you read environment variables in Node?

Use `process.env.NAME`. Current Node versions can load a `.env` file without extra packages using `node --env-file=.env app.js`, or `process.loadEnvFile()` in code.

Never commit real secrets to git. In production, get them from a secret store like AWS Secrets Manager or from the platform's secret settings.

## 46: What is npm and what is package-lock.json?

npm is the default package manager for Node. `package.json` lists dependencies with version ranges. `package-lock.json` records the exact versions that were installed, so every machine and CI run gets the same tree.

Commit the lockfile and use `npm ci` in CI. It installs exactly what the lockfile says and fails if it does not match `package.json`.

## 47: What is the built-in Node.js test runner?

Node has a built-in test runner in `node:test` with `describe`, `it`, mocking and coverage, run with `node --test`.

```js
import { test } from "node:test";
import assert from "node:assert/strict";

test("adds numbers", () => {
  assert.equal(1 + 2, 3);
});
```

It removes the need for Jest or Vitest in simple projects.

## 48: How do you handle errors in async Node code?

Use `try/catch` around `await`. For promise chains, use `.catch()`. Unhandled promise rejections crash the process by default in current Node versions, which is the safer behavior.

In web frameworks, pass errors to a central error handler so you log them once and return a clean response to the client, without leaking stack traces.

## 49: What is the difference between process.nextTick, setImmediate and setTimeout?

`process.nextTick` callbacks run right after the current operation, before promise callbacks and before the event loop moves on. `setImmediate` runs in the check phase, after I/O callbacks. `setTimeout(fn, 0)` runs in the timers phase after at least the given delay.

Too many `nextTick` calls can starve I/O, so use them carefully.

## 50: Can Node.js run TypeScript directly?

Yes. Current Node versions can run `.ts` files by stripping the type annotations, without a build step. This only removes types; it does not type check, and some TypeScript-only syntax like `enum` needs extra flags or is not supported.

You still run `tsc --noEmit` in CI for type checking.

## 51: What is NestJS?

NestJS is a Node.js framework for building server-side apps with TypeScript. It uses modules, controllers, providers and dependency injection, similar to Angular. By default it runs on Express (Express 5 since Nest 11), and it can run on Fastify instead.

It is a good fit for larger teams because it gives every project the same structure.

## 52: What is a module in NestJS?

A module is a class decorated with `@Module()` that groups related controllers and providers. Each app has a root module, and features get their own modules like `UsersModule` or `OrdersModule`.

```ts
@Module({
  imports: [DatabaseModule],
  controllers: [UsersController],
  providers: [UsersService],
  exports: [UsersService],
})
export class UsersModule {}
```

Only exported providers can be used by modules that import this one.

## 53: What is a controller in NestJS?

A controller handles incoming HTTP requests and returns responses. Routes are defined with decorators.

```ts
@Controller("users")
export class UsersController {
  constructor(private readonly users: UsersService) {}

  @Get(":id")
  findOne(@Param("id", ParseIntPipe) id: number) {
    return this.users.findOne(id);
  }
}
```

Controllers should stay thin and call services for the real work.

## 54: What is a provider and how does dependency injection work in NestJS?

A provider is any class (or value or factory) that Nest can create and inject, usually a service marked with `@Injectable()`. When a class asks for a provider in its constructor, Nest's DI container creates it once (singleton scope by default) and passes it in.

This makes classes easy to test, because you can give them fake providers in tests.

## 55: What are pipes in NestJS?

Pipes transform or validate input before it reaches the route handler. Built-in pipes include `ParseIntPipe`, `ParseUUIDPipe` and `ValidationPipe`. `ValidationPipe` works with `class-validator` decorators on DTO classes.

```ts
app.useGlobalPipes(new ValidationPipe({ whitelist: true, transform: true }));
```

`whitelist: true` strips properties that are not in the DTO.

## 56: What are guards in NestJS?

Guards decide if a request is allowed to reach the handler. They implement `canActivate` and are used for authentication and authorization, for example checking a JWT or a user role.

```ts
@UseGuards(AuthGuard, RolesGuard)
@Delete(":id")
remove(@Param("id") id: string) {}
```

## 57: What are interceptors in NestJS?

Interceptors wrap the handler call. They can run code before and after it, change the result, map errors, add caching or measure timing. They use RxJS, so the response is an observable you can transform.

A common use is a logging interceptor that records how long each request took.

## 58: What are exception filters in NestJS?

Exception filters catch errors thrown by handlers and turn them into responses. Nest has a built-in filter that understands `HttpException` classes like `NotFoundException`. You can write your own filter with `@Catch()` to format errors in one place, for example to follow the RFC 9457 problem details format.

## 59: What is AWS and what are regions and availability zones?

AWS (Amazon Web Services) is Amazon's cloud platform. A region is a geographic area like `eu-central-1`. Each region has several availability zones (AZs), which are separate data centers with their own power and networking, connected by fast links.

Running across at least two AZs protects you from a single data center failure.

## 60: What is EC2?

EC2 (Elastic Compute Cloud) gives you virtual machines called instances. You choose the instance type (CPU, memory), the operating system image (AMI), storage and network.

You manage patching and scaling yourself, often with Auto Scaling groups. For many web apps, containers on ECS or Lambda functions mean less server work.

## 61: What is S3?

S3 (Simple Storage Service) is object storage. You store files as objects in buckets, each with a key. It is very durable and is used for user uploads, static websites, backups, logs and data lakes.

Buckets are private by default and Block Public Access is on. Use presigned URLs or CloudFront to share files instead of making buckets public.

## 62: What is AWS Lambda?

Lambda runs your code in response to events, without servers to manage. You pay per request and per millisecond of run time. Triggers include API Gateway, S3 uploads, SQS messages, EventBridge rules and DynamoDB streams.

```js
export const handler = async (event) => {
  return { statusCode: 200, body: JSON.stringify({ ok: true }) };
};
```

A function can run for at most 15 minutes.

## 63: What is IAM?

IAM (Identity and Access Management) controls who can do what in your AWS account. Users, groups and roles get permissions through JSON policies that allow or deny actions on resources.

Follow least privilege. Applications should use roles with short-term credentials, not long-lived access keys.

## 64: What is a VPC?

A VPC (Virtual Private Cloud) is your own private network in AWS. You split it into subnets across AZs. Public subnets have a route to an internet gateway. Private subnets do not, and reach the internet through a NAT gateway if needed.

Databases and internal services should live in private subnets.

## 65: What is RDS?

RDS (Relational Database Service) runs managed databases like PostgreSQL, MySQL, MariaDB, SQL Server and Oracle. AWS handles backups, patching, failover with Multi-AZ, and read replicas.

Aurora is AWS's own engine compatible with PostgreSQL and MySQL, with storage that grows on its own and faster failover.

## 66: What is DynamoDB?

DynamoDB is a fully managed NoSQL key-value and document database. Tables have a partition key and an optional sort key. It scales to very high traffic with steady single-digit millisecond latency.

You must design tables around your access patterns, because querying by fields that are not keys or indexes is slow and expensive.

## 67: What is CloudFront?

CloudFront is AWS's CDN. It caches content at edge locations close to users. It can serve static files from S3, sit in front of APIs and load balancers, terminate TLS, and run small functions at the edge.

It lowers latency and takes load off your origin servers.

## 68: What are SQS and SNS?

SQS (Simple Queue Service) is a message queue. Producers send messages and consumers pull and delete them. It has standard queues (very high throughput, at-least-once, best-effort order) and FIFO queues (ordered, exactly-once processing within a time window).

SNS (Simple Notification Service) is pub/sub. One message is pushed to many subscribers, such as SQS queues, Lambda functions, emails or HTTP endpoints.

## 69: What is an Application Load Balancer?

An ALB spreads HTTP and HTTPS traffic across targets like EC2 instances, ECS tasks, IP addresses or Lambda functions. It can route by path or host, terminate TLS, and run health checks so it only sends traffic to healthy targets.

For raw TCP or UDP, or for very high performance, use a Network Load Balancer.

## 70: What is the AWS shared responsibility model?

AWS is responsible for security "of" the cloud: hardware, data centers, the global network and the managed service software. You are responsible for security "in" the cloud: your data, IAM settings, network rules, encryption choices and your application code.

The more managed the service, the less you have to handle. With Lambda you do not patch an OS; with EC2 you do.

## 71: What is a relational database?

A relational database stores data in tables with rows and columns, and links tables with keys. You query it with SQL. It supports transactions with ACID guarantees and enforces rules with constraints like primary keys, foreign keys, unique and check constraints.

PostgreSQL and MySQL are the most common open source choices.

## 72: What does ACID mean?

ACID stands for Atomicity (all steps of a transaction happen or none do), Consistency (data stays valid according to rules), Isolation (concurrent transactions do not see each other's partial work) and Durability (committed data survives a crash).

These guarantees are why relational databases are used for money, orders and inventory.

## 73: What is the difference between INNER JOIN and LEFT JOIN?

`INNER JOIN` returns only rows that match in both tables. `LEFT JOIN` returns all rows from the left table, and fills the right side with `NULL` when there is no match.

```sql
SELECT u.email, o.id
FROM users u
LEFT JOIN orders o ON o.user_id = u.id;
```

This lists every user, including users with no orders.

## 74: What is an index in a database?

An index is a separate data structure, usually a B-tree, that lets the database find rows quickly without scanning the whole table. It speeds up reads that filter, join or sort on the indexed columns.

Indexes cost disk space and slow down writes, because each insert or update also updates the index. Add them based on real queries.

## 75: What is database normalization?

Normalization means organizing tables so each fact is stored once. For example, a customer's address lives in a `customers` table, not copied into every order row. It avoids update errors and duplicate data.

Sometimes you denormalize on purpose for read speed, like storing an order total on the order row.

## 76: What is Prisma ORM?

Prisma is a TypeScript ORM. You describe your data model in `schema.prisma`, run migrations with Prisma Migrate, and get a type-safe client generated from the schema. It supports PostgreSQL, MySQL, SQLite, SQL Server, CockroachDB and MongoDB.

Prisma 7 replaced the old Rust query engine with a TypeScript one, uses `prisma.config.ts` for settings, and needs a driver adapter for direct database connections.

## 77: What does a Prisma schema look like?

```prisma
generator client {
  provider = "prisma-client"
  output   = "../src/generated/prisma"
}

datasource db {
  provider = "postgresql"
}

model User {
  id     Int     @id @default(autoincrement())
  email  String  @unique
  orders Order[]
}

model Order {
  id     Int  @id @default(autoincrement())
  userId Int
  user   User @relation(fields: [userId], references: [id])
}
```

In Prisma 7 the connection URL lives in `prisma.config.ts`, not in the schema.

## 78: How do you run basic queries with Prisma Client?

```js
import { PrismaClient } from "./generated/prisma/client.js";
import { PrismaPg } from "@prisma/adapter-pg";

const prisma = new PrismaClient({
  adapter: new PrismaPg({ connectionString: process.env.DATABASE_URL }),
});

const user = await prisma.user.create({ data: { email: "a@b.com" } });
const withOrders = await prisma.user.findUnique({
  where: { email: "a@b.com" },
  include: { orders: true },
});
```

The return types match the schema, so wrong field names fail at compile time.

## 79: What is the difference between prisma migrate dev and prisma migrate deploy?

`prisma migrate dev` is for development. It creates new migration files from schema changes, applies them, and can reset the dev database. `prisma migrate deploy` is for staging and production. It only applies migrations that are already committed and never creates new ones or resets data.

Run `migrate deploy` as a step in your release pipeline.

## 80: What is a database transaction and how do you use one in Prisma?

A transaction groups several statements so they all succeed or all fail. In Prisma you can pass a function to `$transaction`:

```js
await prisma.$transaction(async (tx) => {
  await tx.account.update({
    where: { id: from },
    data: { balance: { decrement: 100 } },
  });
  await tx.account.update({
    where: { id: to },
    data: { balance: { increment: 100 } },
  });
});
```

If any step throws, Prisma rolls everything back.

## 81: What is MongoDB?

MongoDB is a document database. It stores records as BSON documents (similar to JSON) in collections. Documents in a collection do not need the same fields, and related data can be embedded in one document.

It supports indexes, aggregation pipelines, transactions, replica sets for high availability and sharding for scaling out.

## 82: What is Mongoose?

Mongoose is an ODM (object data modeling) library for MongoDB in Node.js. It adds schemas, validation, type casting, middleware hooks, virtuals and population of references on top of the MongoDB driver.

```js
import mongoose from "mongoose";

const userSchema = new mongoose.Schema({
  email: { type: String, required: true, unique: true },
  name: String,
});

export const User = mongoose.model("User", userSchema);
```

## 83: What is the difference between embedding and referencing in MongoDB?

Embedding stores related data inside the parent document, like order items inside an order. Referencing stores an id that points to a document in another collection, like `userId` on an order.

Embed when the data is read together and is bounded in size. Reference when the related data is large, grows without limit, or is shared by many parents.

## 84: What does populate do in Mongoose?

`populate` replaces a referenced id with the actual document by running an extra query.

```js
const order = await Order.findById(id).populate("user", "email name");
```

It is convenient, but each populate is a separate query. For heavy use, consider embedding the fields you need or using `$lookup` in an aggregation.

## 85: What is the aggregation pipeline in MongoDB?

The aggregation pipeline processes documents through stages like `$match`, `$group`, `$sort`, `$project` and `$lookup`. Each stage takes the output of the previous one.

```js
await Order.aggregate([
  { $match: { status: "paid" } },
  { $group: { _id: "$userId", total: { $sum: "$amount" } } },
  { $sort: { total: -1 } },
]);
```

Put `$match` early so indexes can be used and fewer documents flow through.

## 86: What is a replica set in MongoDB?

A replica set is a group of MongoDB servers that hold the same data. One is the primary and takes writes. The others are secondaries that copy from it. If the primary fails, the members elect a new primary.

Replica sets give high availability and are also needed for transactions and change streams.

## 87: What is the difference between lean() and normal queries in Mongoose?

By default Mongoose returns full documents with getters, setters, change tracking and methods like `save()`. `.lean()` returns plain JavaScript objects, which is faster and uses less memory.

Use `lean()` for read-only queries, like API responses, where you do not need to modify and save the document.

## 88: When would you choose MongoDB over a SQL database?

MongoDB fits when data is naturally document shaped, when the schema changes often, or when you mostly read and write whole objects by id. SQL fits when you have many relations, need complex joins and reports, or need strict constraints across tables.

Both can do transactions and both scale well, so team knowledge and access patterns matter more than hype.

## 89: What is GraphQL?

GraphQL is a query language for APIs. The server publishes a typed schema, and the client asks for exactly the fields it needs in one request. It has queries for reads, mutations for writes and subscriptions for real-time updates.

It helps avoid over-fetching and under-fetching, especially when many different clients use one API.

## 90: What is a GraphQL schema?

The schema defines the types and operations the API supports, written in SDL (schema definition language).

```graphql
type User {
  id: ID!
  email: String!
  orders: [Order!]!
}

type Query {
  user(id: ID!): User
}
```

`!` means the field cannot be null.

## 91: What is a resolver in GraphQL?

A resolver is a function that returns the data for one field. Resolvers receive the parent object, the arguments, a context object (shared per request, often holding the user and data loaders) and info about the query.

```js
const resolvers = {
  Query: {
    user: (_parent, { id }, ctx) => ctx.db.user.findUnique({ where: { id } }),
  },
};
```

## 92: What is the difference between a query and a mutation in GraphQL?

Queries read data and the server may run their top-level fields in parallel. Mutations change data and their top-level fields run one after another, in order.

Both go over the same endpoint, usually `POST /graphql`.

## 93: What are GraphQL subscriptions?

Subscriptions let the server push updates to the client when an event happens, like a new chat message. They usually run over WebSockets using the `graphql-ws` protocol, or over server-sent events.

For high scale, the subscription server needs a shared pub/sub backend such as Redis so events reach clients connected to any instance.

## 94: What is the N+1 problem in GraphQL?

When you fetch a list of 50 orders and each order resolves its `user` field with a separate database query, you run 1 query for the list plus 50 more. That is the N+1 problem.

The usual fix is DataLoader, which collects all the ids requested in one tick and loads them in a single batched query.

## 95: When is REST a better choice than GraphQL?

REST is simpler, works well with HTTP caching and CDNs, and is easy to understand for public APIs, file uploads and webhooks. GraphQL shines when clients need flexible data from many sources, like mobile and web apps with different screens.

Many systems use both: REST for public and simple endpoints, GraphQL as a backend for the frontend.

## 96: What is Apollo Server?

Apollo Server is a popular open source GraphQL server for Node.js. You give it type definitions and resolvers, and it handles parsing, validation and execution. It works standalone or with frameworks like Express, and NestJS has a GraphQL module that can use it.

Alternatives include GraphQL Yoga and Mercurius for Fastify.

## 97: What is Redis?

Redis is an in-memory data store. It is very fast because it keeps data in RAM. It supports strings, hashes, lists, sets, sorted sets, streams, bitmaps, geospatial data and more.

It is used for caching, sessions, rate limiting, leaderboards, pub/sub, queues (BullMQ is built on it) and distributed locks.

## 98: How do you use Redis as a cache in Node.js?

The common pattern is cache-aside: check Redis first, and on a miss, load from the database and store the result with a TTL.

```js
import { createClient } from "redis";
const redis = await createClient({ url: process.env.REDIS_URL }).connect();

async function getProduct(id) {
  const cached = await redis.get(`product:${id}`);
  if (cached) return JSON.parse(cached);
  const product = await db.product.findUnique({ where: { id } });
  await redis.set(`product:${id}`, JSON.stringify(product), { EX: 300 });
  return product;
}
```

## 99: What is a TTL in Redis?

A TTL (time to live) is how long a key exists before Redis deletes it. You set it with `EXPIRE` or with options like `EX` on `SET`. `TTL key` shows the remaining seconds.

TTLs keep a cache from growing forever and limit how long stale data is served.

## 100: What persistence options does Redis have?

Redis has RDB snapshots, which save the whole dataset to disk at intervals, and AOF (append-only file), which logs every write and can be replayed on restart. You can use both.

If Redis is only a cache, you can turn persistence off. If it holds queues or sessions, enable AOF so you lose less data after a crash.

## 101: What is a sorted set in Redis and what is it used for?

A sorted set stores unique members, each with a numeric score, kept in score order. You can add with `ZADD`, get a range by rank with `ZRANGE`, and get a member's rank with `ZRANK`.

It is the standard tool for leaderboards, priority queues and sliding window rate limiters.

## 102: What is Redis pub/sub?

Pub/sub lets clients `PUBLISH` messages to a channel and other clients `SUBSCRIBE` to receive them. Messages are not stored. If a subscriber is offline, it misses them.

It is fine for live notifications and cache invalidation signals. If you need durable messages, use Redis Streams, a queue or Kafka.

## 103: What is the difference between Redis and Memcached?

Both are in-memory caches. Memcached only stores simple strings and is multi-threaded. Redis has many data types, persistence, replication, pub/sub, Lua scripting, transactions and clustering.

Redis is the usual choice today. Note that Redis changed its license in 2024, and Valkey is a popular open source fork. AWS ElastiCache and MemoryDB support Valkey.

## 104: What is Redis Cluster?

Redis Cluster splits data across several primary nodes using 16,384 hash slots. Each key is mapped to a slot, and each primary owns a range of slots. Every primary can have replicas for failover.

Commands that touch several keys only work if all keys are in the same slot. You can force that with hash tags like `{user:42}:cart` and `{user:42}:profile`.

## 105: What is Apache Kafka?

Kafka is a distributed event streaming platform. Producers write records to topics, Kafka stores them durably on disk in an ordered log, and consumers read them at their own pace. Records stay for a configured retention time, even after they are read.

It is used for event-driven systems, log and metrics pipelines, change data capture and stream processing.

## 106: What are topics and partitions in Kafka?

A topic is a named stream of records, like `orders`. Each topic is split into partitions. A partition is an ordered, append-only log stored on brokers.

Partitions are how Kafka scales: different partitions can live on different brokers and be read by different consumers in parallel. Order is only guaranteed inside one partition.

## 107: What is a consumer group in Kafka?

A consumer group is a set of consumers that share the work of reading a topic. Each partition is assigned to exactly one consumer in the group. If you have 6 partitions and 3 consumers, each gets 2.

Different groups read the same topic independently. So a billing service and an email service can both receive every order event.

## 108: What is an offset in Kafka?

An offset is the position of a record within a partition. Consumers commit offsets to Kafka to remember how far they have read. After a restart, they continue from the last committed offset.

If you commit before processing, a crash can lose messages. If you commit after processing, a crash can cause duplicates, so handlers should be idempotent.

## 109: What is the role of the message key in Kafka?

The key decides which partition a record goes to. Records with the same key always go to the same partition (as long as the partition count does not change), so they keep their order.

Use a business id like `orderId` or `customerId` as the key when the order of events for that entity matters.

## 110: What is KRaft in Kafka?

KRaft is Kafka's built-in consensus system for storing cluster metadata. It replaced ZooKeeper. Since Kafka 4.0, ZooKeeper support is removed completely and every cluster runs in KRaft mode.

This makes Kafka simpler to run because there is one system to deploy and monitor instead of two.

## 111: How do you produce and consume messages in Node.js with Kafka?

KafkaJS is the classic Node client. It is no longer actively maintained, so new projects often use Confluent's `@confluentinc/kafka-javascript`, which offers a KafkaJS-compatible API.

```js
import { Kafka } from "kafkajs";

const kafka = new Kafka({ clientId: "orders", brokers: ["localhost:9092"] });
const producer = kafka.producer();
await producer.connect();
await producer.send({
  topic: "orders",
  messages: [{ key: "order-1", value: JSON.stringify({ total: 50 }) }],
});

const consumer = kafka.consumer({ groupId: "billing" });
await consumer.connect();
await consumer.subscribe({ topics: ["orders"] });
await consumer.run({
  eachMessage: async ({ message }) => console.log(message.value.toString()),
});
```

## 112: What is the replication factor in Kafka?

The replication factor is how many copies of each partition exist on different brokers. With a factor of 3, one broker holds the leader and two hold followers. If the leader's broker dies, a follower becomes leader.

Production clusters usually use 3, along with `min.insync.replicas=2` and producers using `acks=all`.

## 113: What is event-driven architecture?

In event-driven architecture, services communicate by publishing events, which are facts about something that happened, like `OrderPlaced`. Other services subscribe and react. The publisher does not know or wait for the consumers.

This lowers coupling and makes it easy to add new consumers, but the flow is harder to follow and data becomes eventually consistent.

## 114: What is the difference between an event, a command and a query?

A command asks a specific service to do something: `ChargeCard`. It can be rejected. An event says something already happened: `PaymentCaptured`. It cannot be rejected, only reacted to. A query asks for data and changes nothing.

Naming them clearly (imperative for commands, past tense for events) helps keep the design clean.

## 115: What is eventual consistency?

Eventual consistency means that after a change, different parts of the system may show different data for a short time, but they will all agree once the updates have spread. For example, an order may be placed, but the search index shows it a second later.

The UI and business rules have to be designed so that short delays are acceptable.

## 116: What is pub/sub?

Publish/subscribe is a messaging pattern where publishers send messages to a topic or exchange, and every subscriber of that topic gets a copy. Publishers and subscribers do not know about each other.

Kafka topics with several consumer groups, SNS, RabbitMQ fanout exchanges, Redis pub/sub and EventBridge all support it.

## 117: What is the difference between a message queue and an event stream?

In a message queue (like SQS or RabbitMQ classic queues), a message is delivered to one consumer and removed once acknowledged. In an event stream (like Kafka), records stay in a log for a retention period, and many consumer groups can read and replay them independently.

Queues fit task distribution. Streams fit event history, replay and many independent readers.

## 118: What is a dead letter queue?

A dead letter queue (DLQ) holds messages that could not be processed after a set number of attempts. Moving them aside stops a bad message from blocking the queue or being retried forever.

Someone should monitor the DLQ, find the cause, fix it, and then replay or discard the messages.

## 119: What is RabbitMQ?

RabbitMQ is an open source message broker. Producers publish messages to exchanges, exchanges route them to queues by rules called bindings, and consumers read from queues and acknowledge them.

It supports AMQP 0-9-1, AMQP 1.0, MQTT and STOMP. It is good at flexible routing, task queues and request/reply.

## 120: What are the exchange types in RabbitMQ?

- **Direct:** routes to queues whose binding key matches the routing key exactly.
- **Fanout:** copies to every bound queue, ignoring the key.
- **Topic:** matches routing keys with patterns, where `*` is one word and `#` is zero or more words, like `order.*.eu`.
- **Headers:** matches on message headers instead of the routing key.

## 121: What is an acknowledgement in RabbitMQ?

An ack tells RabbitMQ the consumer has finished with a message so it can be removed. If the consumer dies before acking, RabbitMQ delivers the message again to another consumer. A consumer can also `nack` or `reject` a message, with or without requeue.

Always use manual acks for important work, and ack only after the work is done.

## 122: What is prefetch in RabbitMQ?

Prefetch (`basic.qos`) limits how many unacknowledged messages a consumer can hold at once. With prefetch 10, RabbitMQ sends at most 10 messages before waiting for acks.

Without a limit, one consumer can grab thousands of messages while others sit idle, and it can run out of memory.

## 123: How do you publish and consume with RabbitMQ in Node.js?

```js
import amqp from "amqplib";

const conn = await amqp.connect(process.env.AMQP_URL);
const ch = await conn.createChannel();
await ch.assertQueue("emails", { durable: true });

ch.sendToQueue("emails", Buffer.from(JSON.stringify({ to: "a@b.com" })), {
  persistent: true,
});

await ch.prefetch(10);
await ch.consume("emails", async (msg) => {
  await sendEmail(JSON.parse(msg.content.toString()));
  ch.ack(msg);
});
```

## 124: What is a quorum queue in RabbitMQ?

A quorum queue is a replicated queue based on the Raft algorithm. Its data is copied to several nodes, and it keeps working as long as a majority of them are up. It is the recommended queue type for data that must not be lost.

Classic mirrored queues were removed in RabbitMQ 4.0, so quorum queues (or streams) are the way to get replication now.

## 125: When would you pick RabbitMQ over Kafka?

Pick RabbitMQ for job queues, complex routing, per-message acks, priorities, delayed retries and request/reply, where messages are consumed once and then deleted. Pick Kafka for very high throughput, long retention, replay and many independent consumers of the same events.

Many companies run both for different jobs.

## 126: What is Stripe?

Stripe is a payments platform with APIs for card payments, wallets, bank debits, subscriptions, invoices, marketplaces (Stripe Connect), tax and fraud checks. Sensitive card data is collected by Stripe's own UI components, so your servers never see raw card numbers.

That keeps your PCI DSS scope small.

## 127: What is a PaymentIntent in Stripe?

A PaymentIntent tracks one payment from creation to success. It holds the amount, currency and status, and it handles extra steps like 3D Secure authentication.

You create it on the server, send its `client_secret` to the browser, and confirm it there with Stripe Elements. You then mark the order as paid only when a webhook says it succeeded.

## 128: What is Stripe Checkout?

Stripe Checkout is a payment page hosted by Stripe (or embedded in your site). You create a Checkout Session on your server with line items and URLs, and redirect the customer to it. It handles cards, wallets, local payment methods, taxes, discounts and subscriptions.

It is the fastest and safest way to start taking payments.

```js
const session = await stripe.checkout.sessions.create({
  mode: "payment",
  line_items: [{ price: "price_123", quantity: 1 }],
  success_url: "https://example.com/success",
  cancel_url: "https://example.com/cart",
});
```

## 129: What are Stripe webhooks?

Webhooks are HTTP requests Stripe sends to your server when something happens, like `payment_intent.succeeded`, `invoice.paid` or `customer.subscription.deleted`. Your server must verify the signature, handle the event and return a 2xx quickly.

Webhooks are the source of truth for payment state, because a customer may close the browser before the redirect.

## 130: What are test mode and the Stripe CLI used for?

Test mode uses separate API keys and fake card numbers like `4242 4242 4242 4242`, so no real money moves. The Stripe CLI lets you log in, trigger test events and forward webhooks to your local server:

```bash
stripe listen --forward-to localhost:3000/api/webhooks/stripe
```

It prints a webhook signing secret to use locally.

## 131: What is a Customer object in Stripe?

A Customer stores a payer's details, saved payment methods, and links to their subscriptions and invoices. Store the Stripe customer id (`cus_...`) on your user record so you can reuse saved cards and manage billing later.

## 132: What are Products and Prices in Stripe?

A Product describes what you sell, like "Pro plan". A Price says how much and how often: amount, currency, and for subscriptions the interval, like 20 USD per month. One product can have several prices, like monthly and yearly.

Prices cannot change their amount after creation, so you create a new price and move customers to it.

## 133: What is BullMQ?

BullMQ is a Node.js library for job queues backed by Redis. You add jobs to a queue, and workers in the same or other processes pick them up and run them. It supports retries with backoff, delays, priorities, rate limits, scheduled and repeating jobs, and parent-child job flows.

It is the successor of the older Bull library.

## 134: How do you create a queue and a worker in BullMQ?

```js
import { Queue, Worker } from "bullmq";

const connection = { host: "localhost", port: 6379 };
const emailQueue = new Queue("emails", { connection });

await emailQueue.add("welcome", { userId: 42 });

new Worker(
  "emails",
  async (job) => {
    await sendWelcomeEmail(job.data.userId);
  },
  { connection, concurrency: 5 },
);
```

## 135: How do retries work in BullMQ?

You set `attempts` and `backoff` when adding a job. If the processor throws, BullMQ retries the job until it runs out of attempts, then marks it as failed.

```js
await queue.add("charge", data, {
  attempts: 5,
  backoff: { type: "exponential", delay: 1000 },
});
```

## 136: How do you schedule delayed or repeating jobs in BullMQ?

For a one-time delay, pass `delay` in milliseconds when adding the job. For repeating jobs, use a Job Scheduler:

```js
await queue.upsertJobScheduler(
  "daily-report",
  { pattern: "0 6 * * *" },
  {
    name: "report",
    data: {},
  },
);
```

`upsertJobScheduler` replaced the older "repeatable jobs" API and is safe to call on every app start.

## 137: Why does BullMQ need Redis?

BullMQ stores all job data and state (waiting, active, delayed, completed, failed) in Redis and uses Lua scripts to move jobs between states atomically. That gives fast, consistent behavior across many workers on many machines.

Redis must use `maxmemory-policy noeviction`, otherwise Redis may delete queue keys when memory is full.

## 138: What are the main job states in BullMQ?

A job can be `waiting` (ready to run), `delayed` (waiting for its time), `prioritized`, `active` (being processed), `completed`, `failed`, or `waiting-children` (a parent job waiting for its child jobs in a flow).

You can listen for state changes with `QueueEvents` or worker events like `completed` and `failed`.

## 139: What is Docker?

Docker packages an application and everything it needs (runtime, libraries, config) into an image. A container is a running instance of an image. Containers share the host kernel, so they are much lighter than virtual machines.

This gives the same environment on a laptop, in CI and in production.

## 140: What is the difference between an image and a container?

An image is a read-only template built from a Dockerfile, made of layers. A container is a running (or stopped) instance of an image with its own writable layer, process and network.

You can start many containers from one image.

## 141: What does a basic Dockerfile for a Node.js app look like?

```dockerfile
FROM node:24-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY . .
USER node
EXPOSE 3000
CMD ["node", "server.js"]
```

Copying `package*.json` first lets Docker reuse the dependency layer when only source code changes. `USER node` avoids running as root.

## 142: What is Docker Compose?

Docker Compose runs multi-container apps from a `compose.yaml` file. You define services, networks and volumes, and start everything with `docker compose up`.

```yaml
services:
  api:
    build: .
    ports: ["3000:3000"]
    depends_on: [db]
  db:
    image: postgres:17
    environment:
      POSTGRES_PASSWORD: example
```

It is mainly used for local development and tests.

## 143: What is a Docker volume?

A volume is storage managed by Docker that lives outside a container's writable layer. Data in a volume survives when the container is removed. It is used for database files and other data that must persist.

A bind mount instead maps a folder from the host, which is handy in development for live code reload.

## 144: What is .dockerignore for?

`.dockerignore` lists files that should not be sent to the Docker build context, like `node_modules`, `.git`, `.env` and logs. It makes builds faster, keeps images smaller, and stops secrets from ending up in images by accident.

## 145: What is a multi-stage build?

A multi-stage build uses several `FROM` stages in one Dockerfile. You build in a stage with all the dev tools, then copy only the output into a small final image.

```dockerfile
FROM node:24-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:24-alpine
WORKDIR /app
COPY --from=build /app/dist ./dist
COPY package*.json ./
RUN npm ci --omit=dev
CMD ["node", "dist/main.js"]
```

## 146: What is a container registry?

A registry stores and distributes images. Examples are Docker Hub, Amazon ECR, GitHub Container Registry (ghcr.io) and Google Artifact Registry. You `docker push` images after building and `docker pull` them where you deploy.

Tag images with the git commit SHA so you always know which code is running.

## 147: What is GitHub Actions?

GitHub Actions is GitHub's CI/CD system. Workflows are YAML files in `.github/workflows/` that run on events like push, pull request, a schedule or a manual trigger. Workflows contain jobs, jobs contain steps, and steps run shell commands or reusable actions.

## 148: What does a simple CI workflow for Node.js look like?

```yaml
name: CI
on:
  pull_request:
  push:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: actions/setup-node@v5
        with:
          node-version: 24
          cache: npm
      - run: npm ci
      - run: npm test
```

## 149: What is a runner in GitHub Actions?

A runner is the machine that runs a job. GitHub-hosted runners are fresh virtual machines (Ubuntu, Windows, macOS) that are thrown away after each job. Self-hosted runners are machines you manage, useful for special hardware, private networks or lower cost at scale.

## 150: How do you use secrets in GitHub Actions?

Store them in the repository, environment or organization settings, and read them with `${{ secrets.NAME }}`. GitHub masks them in logs.

```yaml
- run: npm run deploy
  env:
    API_TOKEN: ${{ secrets.API_TOKEN }}
```

For cloud access, prefer OIDC with short-lived credentials over storing long-lived keys as secrets.

## 151: What is a matrix build in GitHub Actions?

A matrix runs the same job several times with different values, for example on several Node versions or operating systems.

```yaml
strategy:
  matrix:
    node: [22, 24]
    os: [ubuntu-latest, windows-latest]
runs-on: ${{ matrix.os }}
```

This creates four jobs that run in parallel.

## 152: What are GitHub Actions environments?

An environment, like `staging` or `production`, groups secrets and protection rules. A job that targets an environment can require manual approval from certain people, wait for a timer, or only run from certain branches.

```yaml
jobs:
  deploy:
    environment: production
```

## 153: What is Kubernetes?

Kubernetes (K8s) is a platform that runs and manages containers across a cluster of machines. You describe the state you want in YAML (for example "3 copies of this API"), and Kubernetes keeps the cluster in that state by starting, stopping and moving containers.

It handles scheduling, self-healing, scaling, service discovery, rolling updates and config.

## 154: What is a Pod?

A Pod is the smallest unit Kubernetes runs. It holds one or more containers that share the same network IP and can share volumes. Usually a Pod runs one main container, sometimes with helper (sidecar) containers.

Pods are temporary. You almost never create them directly; you use a Deployment or another controller.

## 155: What is a Deployment in Kubernetes?

A Deployment manages a set of identical Pods through a ReplicaSet. It keeps the right number of replicas running and performs rolling updates when you change the image or config, and lets you roll back.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
spec:
  replicas: 3
  selector:
    matchLabels: { app: api }
  template:
    metadata:
      labels: { app: api }
    spec:
      containers:
        - name: api
          image: ghcr.io/acme/api:1.4.2
          ports: [{ containerPort: 3000 }]
```

## 156: What is a Service in Kubernetes?

A Service gives a stable name and IP to a group of Pods selected by labels, and load balances traffic across them. Types are `ClusterIP` (internal only, the default), `NodePort`, and `LoadBalancer` (creates a cloud load balancer).

Other Pods reach it by DNS, like `http://api.default.svc.cluster.local`.

## 157: What is the difference between a ConfigMap and a Secret?

Both pass configuration to Pods as environment variables or files. ConfigMaps hold non-sensitive data. Secrets hold sensitive data like passwords and tokens.

Secrets are only base64 encoded by default, not encrypted, so turn on encryption at rest and limit who can read them with RBAC. Many teams sync secrets from a vault with tools like External Secrets Operator.

## 158: What are liveness, readiness and startup probes?

A readiness probe tells Kubernetes when a Pod can receive traffic. A liveness probe tells it when a container is stuck and should be restarted. A startup probe gives slow-starting apps time before the other probes begin.

Keep liveness checks simple. If a liveness check calls the database and the database is down, Kubernetes restarts every Pod, which makes things worse.

## 159: What is a namespace in Kubernetes?

A namespace splits a cluster into virtual groups, for example per team or per environment. Names only need to be unique inside a namespace. You can attach resource quotas, network policies and RBAC rules to a namespace.

## 160: What is kubectl?

`kubectl` is the command line tool for Kubernetes. Common commands:

```bash
kubectl get pods -n shop
kubectl describe pod api-7d9f -n shop
kubectl logs -f deploy/api -n shop
kubectl apply -f deployment.yaml
kubectl rollout undo deploy/api -n shop
```

## 161: What is Terraform?

Terraform is an infrastructure as code tool. You describe cloud resources in HCL files, and Terraform works out what to create, change or delete to match. It supports AWS, Azure, GCP, Kubernetes, Cloudflare, GitHub and hundreds of other providers.

OpenTofu is an open source fork of Terraform with a compatible language.

## 162: What is the basic Terraform workflow?

- `terraform init` downloads providers and sets up the backend.
- `terraform plan` shows what will change.
- `terraform apply` makes the changes.
- `terraform destroy` removes everything managed by the config.

In teams, the plan is usually posted on the pull request and applied after review.

## 163: What is a provider in Terraform?

A provider is a plugin that knows how to talk to one platform's API, like `hashicorp/aws`. You declare it with a version constraint:

```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 6.0"
    }
  }
}

provider "aws" {
  region = "eu-central-1"
}
```

## 164: What is Terraform state?

State is a file that maps your config to the real resources Terraform created, with their ids and attributes. Terraform uses it to plan changes.

In teams, store state in a remote backend like S3 with locking, never in git, because it can contain secrets and must not be edited by two people at once.

## 165: What are variables and outputs in Terraform?

Variables are inputs to a configuration, like the environment name or instance size. Outputs expose values after apply, like a load balancer URL, for people or other configs.

```hcl
variable "env" {
  type = string
}

output "bucket_name" {
  value = aws_s3_bucket.uploads.bucket
}
```

## 166: What is a Terraform module?

A module is a folder of Terraform files that you can reuse with different inputs. For example, a `service` module can create an ECS service, its load balancer target group and its IAM role.

```hcl
module "api" {
  source = "./modules/service"
  name   = "api"
  cpu    = 512
}
```

Modules can come from local folders, git or the Terraform Registry.

## 167: What is the difference between resource and data blocks in Terraform?

A `resource` block creates and manages something. A `data` block only reads something that already exists, like the latest AMI or an existing VPC, and does not change it.

```hcl
data "aws_caller_identity" "me" {}
```

## 168: What is AI engineering?

AI engineering is building products on top of existing AI models, mostly large language models, rather than training models from scratch. The work includes prompt design, retrieval (RAG), tool use and agents, evaluation, cost and latency control, safety and monitoring.

It is closer to software engineering than to research.

## 169: What is a large language model (LLM)?

An LLM is a neural network trained on huge amounts of text to predict the next token. That simple goal gives it the ability to write, summarize, translate, answer questions, write code and follow instructions.

LLMs can make mistakes or invent facts, so apps must check outputs that matter.

## 170: What is a token?

A token is the unit of text a model reads and writes. It is often a word piece; in English one token is roughly 3 to 4 characters. Context window size, prices and rate limits are all measured in tokens.

Each model family has its own tokenizer, so the same text can be a different number of tokens on different models.

## 171: What is a context window?

The context window is the maximum number of tokens a model can take in one request, including the system prompt, chat history, documents, tool definitions and the answer. Current Claude models support up to 1 million tokens.

A bigger window does not mean you should fill it. More tokens cost more and can make answers slower.

## 172: What is a system prompt?

A system prompt is the instruction block that sets the model's role, rules and output style for the whole conversation, separate from the user's messages. For example: "You are a support assistant for Acme. Answer only about our products."

It is the main place to put stable instructions, and it works well with prompt caching.

## 173: What is RAG (retrieval-augmented generation)?

RAG means you search your own data for relevant text and put it in the prompt so the model answers from that text. A typical flow: split documents into chunks, create embeddings, store them in a vector database, and at question time retrieve the closest chunks and send them with the question.

It gives up-to-date, company-specific answers without retraining the model, and lets you cite sources.

## 174: What is an embedding?

An embedding is a list of numbers (a vector) that represents the meaning of a text. Texts with similar meaning have vectors that are close to each other. Embeddings are used for semantic search, RAG, clustering and recommendations.

Anthropic does not offer its own embedding model and recommends partners such as Voyage AI.

## 175: What is a vector database?

A vector database stores embeddings and finds the nearest vectors to a query quickly, using approximate nearest neighbor indexes like HNSW. Examples are pgvector for PostgreSQL, Pinecone, Qdrant, Weaviate, and vector search in MongoDB Atlas, OpenSearch and Redis.

If you already run PostgreSQL, pgvector is often enough.

## 176: What is hallucination in LLMs and how do you reduce it?

Hallucination is when a model states something false with confidence. You reduce it by giving the model the facts it needs (RAG), asking it to answer only from the given sources and say "I don't know" otherwise, asking for citations, using tools for exact data like prices, and checking outputs with tests or a second review step.

## 177: What is Claude Code?

Claude Code is Anthropic's agentic coding tool. It runs in the terminal, in IDEs like VS Code and JetBrains, in a desktop app and on the web. It can read the codebase, edit files, run commands and tests, use git, and connect to other tools through MCP.

You describe a task in plain words, and it plans and does the work, asking for permission before risky actions.

## 178: What is CLAUDE.md?

`CLAUDE.md` is a markdown file that Claude Code reads at the start of every session. It holds project instructions: build and test commands, code style, architecture notes and rules. It can live in the repo root, in subfolders, or in your home folder for personal settings.

Keep it short and specific, because it is loaded into every conversation and costs tokens every turn.

## 179: What are slash commands in Claude Code?

Slash commands are shortcuts typed in the prompt, like `/init` (create a starting `CLAUDE.md`), `/clear` (start fresh context), `/compact` (summarize the conversation), `/model` (switch models) and `/mcp` (manage MCP servers).

You can add your own commands as skills, and they become `/your-skill-name`.

## 180: What are permission modes in Claude Code?

Permission modes control how much Claude Code can do without asking. The default mode asks before edits and commands. `acceptEdits` lets it edit files without asking. Plan mode lets it read and plan but not change anything. Auto mode lets a classifier approve safe actions and block risky ones. `bypassPermissions` skips checks and should only be used in isolated sandboxes.

You can also allow or deny specific tools and commands in `settings.json`.

## 181: What is MCP (Model Context Protocol)?

MCP is an open protocol for connecting AI apps to external tools and data. An MCP server exposes tools, resources and prompts. A client like Claude Code, Claude Desktop or an app using the Claude API connects to it and lets the model use them.

```bash
claude mcp add --transport http github https://api.githubcopilot.com/mcp/
```

There are MCP servers for GitHub, databases, Sentry, Figma, browsers and many more.

## 182: How can you run Claude Code without the interactive UI?

Use print mode: `claude -p "your task"`. It runs the task, prints the result and exits, which is useful in scripts and CI. You can pick the output format, like `--output-format json`, and limit allowed tools.

For GitHub, there is an official Claude Code GitHub Action, and for custom apps there is the Claude Agent SDK.

## 183: What is the Claude API?

The Claude API is Anthropic's HTTP API for using Claude models in your own apps. The main endpoint is `POST /v1/messages`. You send a model name, a list of messages and `max_tokens`, and get back content blocks with the answer.

There are official SDKs for TypeScript, Python, Java, Go, Ruby, C# and PHP. Claude is also available on Amazon Bedrock, Google Cloud Vertex AI and Microsoft Foundry.

## 184: How do you send a basic request with the Anthropic TypeScript SDK?

```js
import Anthropic from "@anthropic-ai/sdk";

const client = new Anthropic(); // reads ANTHROPIC_API_KEY

const response = await client.messages.create({
  model: "claude-opus-5-5",
  max_tokens: 16000,
  messages: [{ role: "user", content: "Explain CAP theorem in two lines." }],
});

for (const block of response.content) {
  if (block.type === "text") console.log(block.text);
}
```

## 185: What are the current Claude model families?

At the end of 2026 the main models are Claude Opus 5.5 (`claude-opus-5-5`), a strong general model and a good default, Claude Sonnet 5.5 (`claude-sonnet-5-5`) for fast everyday work, and Claude Haiku 5.5 (`claude-haiku-5-5`), the cheapest and fastest. Claude Fable 5.2 (`claude-fable-5-2`) is the most capable widely released model for the hardest long tasks, at a higher price.

You can list available models and their limits with the Models API (`GET /v1/models`).

## 186: What is the messages array in the Claude API?

`messages` is the conversation history: a list of objects with `role` (`user` or `assistant`) and `content`. The API is stateless, so you send the full history on every request.

Content can be a string or a list of blocks like `text`, `image`, `document`, `tool_use` and `tool_result`.

## 187: What is max_tokens and what is stop_reason?

`max_tokens` is the most tokens the model may generate in its reply. If it hits that limit, the answer is cut off and `stop_reason` is `max_tokens`.

Other stop reasons include `end_turn` (finished normally), `tool_use` (wants to call a tool), `stop_sequence`, `pause_turn` (a long server tool turn paused) and `refusal` (declined for safety reasons). Always check `stop_reason` before using the output.

## 188: What is streaming in the Claude API?

Streaming sends the answer as server-sent events while it is generated, so users see text right away. For long outputs or large `max_tokens`, streaming also avoids HTTP timeouts.

```js
const stream = client.messages.stream({
  model: "claude-opus-5-5",
  max_tokens: 64000,
  messages: [{ role: "user", content: "Write a design doc outline." }],
});
stream.on("text", (text) => process.stdout.write(text));
const final = await stream.finalMessage();
```

## 189: What is tool use (function calling) in the Claude API?

You describe tools with a name, a description and a JSON schema. When Claude decides it needs one, it returns a `tool_use` block with arguments. Your code runs the tool and sends back a `tool_result` block, and Claude continues with that data.

This is how you connect Claude to your database, internal APIs or any action. The SDKs also have a tool runner helper that runs this loop for you.

## 190: How is the Claude API priced?

You pay per million input tokens and per million output tokens, with different prices per model. Output tokens cost more than input tokens. Prompt caching makes repeated input much cheaper to read, and the Message Batches API gives a 50% discount for work that can wait up to 24 hours.

Use `usage` in each response, or the token counting endpoint, to track and estimate cost.

## 191: What is OWASP?

OWASP (Open Worldwide Application Security Project) is a non-profit that publishes free security resources: the OWASP Top 10, the API Security Top 10, the Top 10 for LLM Applications, ASVS (a verification standard), cheat sheets, and tools like ZAP.

Its material is the common reference for web app security in interviews and audits.

## 192: What is in the OWASP Top 10:2025?

The 2025 list is:

1. A01 Broken Access Control
2. A02 Security Misconfiguration
3. A03 Software Supply Chain Failures
4. A04 Cryptographic Failures
5. A05 Injection
6. A06 Insecure Design
7. A07 Authentication Failures
8. A08 Software or Data Integrity Failures
9. A09 Security Logging and Alerting Failures
10. A10 Mishandling of Exceptional Conditions

Broken access control is still number one.

## 193: What is broken access control?

It happens when users can do or see things they should not, like reading another customer's invoice by changing an id in the URL (`/invoices/124`). This is also called IDOR (insecure direct object reference).

Fix it by checking on the server, for every request, that the current user is allowed to access that specific record. Never rely on hidden buttons in the UI.

## 194: What is SQL injection and how do you prevent it?

SQL injection happens when user input is glued into a SQL string, so an attacker can change the query. For example, `' OR 1=1 --` in a login form.

Prevent it with parameterized queries, which ORMs like Prisma use by default:

```js
await prisma.$queryRaw`SELECT * FROM users WHERE email = ${email}`;
```

Never use `$queryRawUnsafe` with user input.

## 195: What is cross-site scripting (XSS)?

XSS is when an attacker gets their JavaScript to run in another user's browser, for example by saving a comment that contains a `<script>` tag. It can steal sessions or act as the user.

React escapes values in JSX by default, which blocks most cases. Risk comes back with `dangerouslySetInnerHTML`, `javascript:` URLs and unsafe libraries. Add a Content Security Policy as a second layer.

## 196: What is CSRF?

Cross-site request forgery tricks a logged-in user's browser into sending a request to your site, like a hidden form that posts to `/transfer`. The browser attaches cookies, so the request looks real.

Defenses: `SameSite=Lax` or `Strict` cookies, CSRF tokens for cookie-based sessions, and checking the `Origin` header. APIs that use bearer tokens in headers are not affected the same way.

## 197: How should passwords be stored?

Never store plain passwords or fast hashes like MD5 or SHA-256. Use a slow, salted password hashing algorithm: Argon2id is the first choice, then scrypt or bcrypt.

```js
import argon2 from "argon2";
const hash = await argon2.hash(password);
const ok = await argon2.verify(hash, attempt);
```

Better still, use a trusted identity provider or passkeys so you do not store passwords at all.

## 198: What is the principle of least privilege?

Give every user, service and process only the permissions it needs to do its job, and nothing more. For example, a service that only reads from one S3 bucket should not have `s3:*` on all buckets.

If it is compromised, the damage is limited.

## 199: What are security headers and which ones matter most?

Security headers tell the browser to enable protections. Important ones:

- `Content-Security-Policy`: limits where scripts and other resources can load from.
- `Strict-Transport-Security`: forces HTTPS.
- `X-Content-Type-Options: nosniff`: stops MIME sniffing.
- `frame-ancestors` in CSP (or `X-Frame-Options`): stops clickjacking.
- `Referrer-Policy`: controls what URL data is sent to other sites.

In Express, the `helmet` package sets good defaults.

## 200: What is the OWASP Top 10 for LLM Applications?

It is OWASP's list of the main risks in apps built on LLMs. The 2025 version includes prompt injection, sensitive information disclosure, supply chain risks, data and model poisoning, improper output handling, excessive agency, system prompt leakage, vector and embedding weaknesses, misinformation and unbounded consumption.

Any architect adding AI features should design against this list.

# Moderate Questions (201-400)

## 201: How do you start designing a new system when you get a vague request?

First ask questions: who are the users, what are the main use cases, how many users and requests, what data is stored, what are the latency, availability and compliance needs, what is the budget and the deadline, and what does the team already know.

Then write the requirements down, sketch the main components and data flows, pick the riskiest parts and check them early with a small spike. Share a short design doc and get feedback before anyone writes a lot of code.

## 202: How do you estimate capacity for a new system?

Start from business numbers and turn them into technical ones. For example, 1 million daily users, 20 requests each, gives 20 million requests per day, about 230 per second on average. Assume a peak of 3 to 5 times that, so plan for about 1,000 requests per second.

Do the same for storage (records per day times size times retention) and bandwidth. These rough numbers tell you if one database is enough or if you need caching, partitioning or queues.

## 203: What is the difference between synchronous and asynchronous communication between services?

Synchronous calls (HTTP, gRPC) wait for an answer. They are simple and give immediate results, but the caller fails or slows down when the callee does, and long call chains add up latency.

Asynchronous messaging (queues, events) lets the sender move on right away. It handles spikes and failures better, but results are delayed and harder to trace. Use sync for reads that need an answer now, and async for work that can happen later, like emails, billing and reports.

## 204: What is a Backend for Frontend (BFF)?

A BFF is a backend layer built for one specific client, like the web app or the mobile app. It calls the internal services, combines and shapes the data for that client's screens, and handles client-specific auth.

It keeps clients simple and lets each one change without affecting the others. A Next.js server or a GraphQL gateway often plays this role.

## 205: What is an API gateway and what does it do?

An API gateway is a single entry point in front of backend services. It handles routing, authentication, rate limiting, request validation, TLS, CORS, logging and sometimes caching.

Examples are AWS API Gateway, Kong, and Envoy based gateways. Keep business logic out of it, or it becomes a bottleneck that every team must change.

## 206: How do you choose between building and buying a component?

Buy (or use a managed service) when the component is not what makes your business different, like auth, payments, email, search or monitoring. Build when it is your core value, when nothing on the market fits, or when vendor cost at your scale is higher than running it yourself.

Also count the hidden costs: on-call, upgrades, security patches and the risk of the vendor changing prices or shutting down.

## 207: What is idempotency and why does it matter?

An operation is idempotent if doing it several times has the same effect as doing it once. In distributed systems, retries and duplicate messages are normal, so handlers must be idempotent.

Common techniques: idempotency keys stored with the result, unique constraints in the database, upserts instead of inserts, and checking state before acting ("only ship if status is paid").

## 208: What is the difference between authentication and authorization?

Authentication answers "who are you?", for example by checking a password, passkey or SSO login. Authorization answers "what are you allowed to do?", for example "can this user edit this project?".

Authentication usually happens once per session. Authorization must happen on every request and for every resource.

## 209: What are common ways to handle sessions in a web app?

- Server sessions: a random session id in an `HttpOnly` cookie, with session data in Redis or a database. Easy to revoke.
- JWTs: signed tokens holding claims. The server can check them without a lookup, but revoking them before expiry is harder.

For browser apps, cookies with `HttpOnly`, `Secure` and `SameSite` are safer than putting tokens in `localStorage`, where any XSS can read them.

## 210: What is OAuth 2.0 and OpenID Connect?

OAuth 2.0 is a framework for giving an app limited access to an API on behalf of a user, using access tokens. OpenID Connect (OIDC) is a layer on top that adds login: an ID token that says who the user is.

For web and mobile apps, use the authorization code flow with PKCE. The implicit flow and password grant are considered legacy.

## 211: How do you design a REST API that is easy to change later?

Use resource-based URLs, standard HTTP methods and status codes, and consistent error bodies. Add fields instead of changing or removing them, and treat unknown fields as optional. Use cursor pagination for lists. Version the API (in the URL like `/v1` or in a header) only when you must break clients.

Publish an OpenAPI spec and generate clients and docs from it.

## 212: What are the trade-offs of using serverless functions?

Pros: no servers to manage, automatic scaling, pay per use, and easy event triggers. Cons: cold starts, time limits, harder local testing, vendor lock-in, connection limits to SQL databases, and cost that can pass containers at steady high load.

Serverless fits spiky or event-driven workloads. Long-running, steady services are often cheaper on containers.

## 213: How do you avoid unnecessary re-renders in React?

Keep state as close as possible to where it is used, split large components, and avoid creating new objects in props when not needed. Make sure context values do not change on every render. With the React Compiler, most memoization is added for you. Without it, use `React.memo`, `useMemo` and `useCallback` where the Profiler shows real cost.

Measure with the React DevTools Profiler before optimizing.

## 214: What is useActionState in React 19?

`useActionState` connects a form action to state. It gives you the last result, a wrapped action to pass to the form, and a pending flag.

```jsx
import { useActionState } from "react";

function Subscribe() {
  const [state, formAction, isPending] = useActionState(
    async (prev, formData) => {
      const res = await subscribe(formData.get("email"));
      return res.ok ? { message: "Done" } : { error: "Failed" };
    },
    {},
  );

  return (
    <form action={formAction}>
      <input name="email" type="email" />
      <button disabled={isPending}>Subscribe</button>
      {state.error && <p>{state.error}</p>}
    </form>
  );
}
```

## 215: What is useOptimistic used for?

`useOptimistic` shows the expected result of an action right away, before the server confirms it. If the action fails, React goes back to the real state.

It is used for things like likes, chat messages and to-do items, where waiting for the round trip feels slow.

## 216: What is the use API in React 19?

`use` reads the value of a promise or a context during render. With a promise, the component suspends until it resolves, and the nearest `Suspense` shows a fallback.

```jsx
function Comments({ commentsPromise }) {
  const comments = use(commentsPromise);
  return comments.map((c) => <p key={c.id}>{c.text}</p>);
}
```

Unlike hooks, `use` can be called inside conditions. The promise should come from a Server Component or a cache, not be created fresh on every render.

## 217: What are error boundaries?

An error boundary catches errors thrown while rendering its children and shows a fallback UI instead of crashing the whole page. In plain React they are still written as class components with `getDerivedStateFromError`, or with the `react-error-boundary` package. In Next.js, an `error.js` file creates one for a route.

They do not catch errors in event handlers or async code outside rendering.

## 218: How do you share state between sibling components?

Lift the state up to their closest common parent and pass it down as props. If many distant components need it, use context or a store like Redux Toolkit or Zustand. If the data comes from the server, a query cache (TanStack Query, RTK Query) is usually the best shared store.

## 219: What is Suspense and how does streaming work with it?

`Suspense` shows a fallback while something inside it is not ready, like lazy-loaded code or data. On the server, React can stream HTML: it sends the shell first with fallbacks, then streams each finished part as it becomes ready.

```jsx
<Suspense fallback={<Spinner />}>
  <Recommendations />
</Suspense>
```

Users see the page sooner, and slow parts do not block fast ones.

## 220: How do you handle forms in React for larger apps?

For simple forms, React 19 form actions with `useActionState` and server-side validation work well. For complex forms with many fields, dynamic arrays and client-side validation, React Hook Form with a schema library like Zod is the common choice.

Always validate on the server too, because client validation can be skipped.

## 221: What is the Activity component in React?

`<Activity>`, added in React 19.2, lets you hide part of the UI while keeping its state. With `mode="hidden"`, React hides the children and pauses their effects, but keeps their state and can prepare them in the background.

It is useful for tabs, or for pre-rendering a screen the user is likely to open next.

## 222: What is useEffectEvent?

`useEffectEvent` (React 19.2) creates a function that always sees the latest props and state, but is not a dependency of an effect. It solves the case where an effect should re-run when `roomId` changes, but not when `theme` changes, even though the effect's callback reads `theme`.

```jsx
const onConnected = useEffectEvent(() => showToast("Connected", theme));

useEffect(() => {
  const conn = connect(roomId);
  conn.on("connected", onConnected);
  return () => conn.disconnect();
}, [roomId]);
```

## 223: How does caching work in Next.js 16 with Cache Components?

With `cacheComponents: true` in `next.config`, nothing is cached by default. You opt in with the `"use cache"` directive on a page, component or function, and control its lifetime with `cacheLife` and tag it with `cacheTag`.

```js
import { cacheLife, cacheTag } from "next/cache";

export async function getProducts() {
  "use cache";
  cacheLife("hours");
  cacheTag("products");
  return db.product.findMany();
}
```

Dynamic parts that read cookies or headers are wrapped in `Suspense` and rendered per request.

## 224: How do you revalidate cached data in Next.js?

Use tags. After a change, call `revalidateTag("products", "max")` to mark tagged data as stale so it refreshes in the background. In Next.js 16, `revalidateTag` needs a cache life profile as the second argument. Inside a Server Action, `updateTag("products")` expires the data right away so the user sees their own change immediately.

`revalidatePath("/products")` refreshes everything for a path.

## 225: What changed about params, searchParams, cookies and headers in recent Next.js versions?

They are now async. You must `await` them:

```js
export default async function Page({ params, searchParams }) {
  const { slug } = await params;
  const { page } = await searchParams;
  const cookieStore = await cookies();
}
```

Synchronous access was allowed with a warning in Next.js 15 and is removed in Next.js 16.

## 226: How do you fetch data in a Server Component?

Make the component `async` and call your data layer directly, for example Prisma or `fetch`. There is no need for an API route in between.

```js
export default async function Page() {
  const orders = await getOrders();
  return <OrderList orders={orders} />;
}
```

Start independent requests in parallel with `Promise.all` to avoid waterfalls, and keep secrets on the server.

## 227: When do you still need Route Handlers in Next.js?

Use Route Handlers (`app/api/.../route.js`) for endpoints called by third parties or non-React clients: webhooks like Stripe, OAuth callbacks, mobile apps, public REST APIs, file downloads and streaming responses. For mutations from your own React UI, Server Actions are usually simpler.

## 228: What is Turbopack?

Turbopack is the Rust-based bundler built for Next.js. In Next.js 16 it is the default for both `next dev` and `next build`. It is much faster than webpack, especially for large apps and hot reload.

You can still use webpack with a flag if you depend on custom webpack config that has no Turbopack equivalent.

## 229: How do you deploy Next.js outside of Vercel?

Set `output: "standalone"` in `next.config` to get a minimal Node server with only the needed files, and run it in Docker on ECS, Kubernetes or a VM. Serve `public/` and `.next/static` from a CDN.

When running several instances, configure a shared cache handler (for example Redis) so ISR and cached data stay in sync between instances. Next.js also has a documented adapter API for hosting platforms.

## 230: How do you protect routes in a Next.js app?

Use `proxy.ts` for a quick check, like redirecting users without a session cookie. Then do the real check close to the data: in Server Components, Server Actions and Route Handlers, verify the session and the user's rights for that specific resource.

A data access layer that checks permissions in one place helps avoid gaps.

## 231: What is after() in Next.js?

`after()` schedules work to run after the response has been sent, like logging, analytics or cache warming. The user does not wait for it.

```js
import { after } from "next/server";

export async function POST(req) {
  const data = await req.json();
  after(() => logEvent("signup", data));
  return Response.json({ ok: true });
}
```

For work that must not be lost, use a real queue instead.

## 232: How do you handle environment variables in Next.js?

Variables in `.env` files are available on the server through `process.env`. Only variables starting with `NEXT_PUBLIC_` are added to the browser bundle, and they are baked in at build time.

Never put secrets in `NEXT_PUBLIC_` variables. If the same Docker image runs in several environments, read public config at runtime from the server instead of build time.

## 233: How does createAsyncThunk work?

`createAsyncThunk` creates a thunk that runs an async function and dispatches `pending`, `fulfilled` and `rejected` actions. You handle them in `extraReducers`.

```js
export const fetchUser = createAsyncThunk("user/fetch", async (id) => {
  const res = await fetch(`/api/users/${id}`);
  return res.json();
});

// in createSlice
extraReducers: (builder) => {
  builder
    .addCase(fetchUser.pending, (state) => { state.status = "loading"; })
    .addCase(fetchUser.fulfilled, (state, action) => {
      state.status = "idle";
      state.user = action.payload;
    });
},
```

In Redux Toolkit 2, `extraReducers` only accepts the builder callback; the old object syntax was removed.

## 234: How does cache invalidation with tags work in RTK Query?

Queries declare `providesTags`, and mutations declare `invalidatesTags`. When a mutation finishes, RTK Query refetches any active query that provides a matching tag.

```js
endpoints: (build) => ({
  getPosts: build.query({
    query: () => "posts",
    providesTags: ["Post"],
  }),
  addPost: build.mutation({
    query: (body) => ({ url: "posts", method: "POST", body }),
    invalidatesTags: ["Post"],
  }),
}),
```

You can use `{ type: "Post", id }` for finer control.

## 235: What is createEntityAdapter?

`createEntityAdapter` helps store collections in a normalized shape: `{ ids: [], entities: {} }`. It gives you ready reducers like `addOne`, `upsertMany`, `removeOne` and selectors like `selectAll` and `selectById`.

Normalized data makes updates fast and avoids duplicate copies of the same item.

## 236: What is the listener middleware in Redux Toolkit?

The listener middleware lets you run side effects when certain actions are dispatched or when state changes, for example saving to `localStorage` or starting a follow-up request. It is a lighter alternative to redux-saga or redux-observable.

```js
listener.startListening({
  actionCreator: loggedOut,
  effect: async (_action, api) => {
    api.dispatch(cartCleared());
  },
});
```

## 237: How do you write memoized selectors in Redux Toolkit?

Use `createSelector` (from Reselect, re-exported by RTK). It only recomputes when its inputs change, so components do not re-render because of new arrays or objects.

```js
const selectItems = (state) => state.cart.items;
export const selectTotal = createSelector([selectItems], (items) =>
  items.reduce((sum, i) => sum + i.price * i.qty, 0),
);
```

## 238: How do you use Redux Toolkit with Next.js App Router?

Create the store per request instead of a global singleton, so data from one user never leaks to another on the server. Make a `makeStore` function and a Client Component provider that creates the store once with `useRef` or `useState`.

Keep server data in Server Components where you can, and use Redux only for client state.

## 239: How do you lazy load reducers in Redux Toolkit 2?

Use `combineSlices`. It creates a root reducer that can have slices added later with `inject` or `slice.injectInto`.

```js
const rootReducer = combineSlices(authSlice).withLazyLoadedSlices();
// later, in a code-split chunk:
const injected = reportsSlice.injectInto(rootReducer);
```

This keeps rarely used features out of the main bundle.

## 240: How do you install Tailwind v4 with Vite or Next.js?

With Vite, use the `@tailwindcss/vite` plugin. With Next.js and other PostCSS setups, use `@tailwindcss/postcss`. Then add one line to your CSS:

```css
@import "tailwindcss";
```

There is no `content` array to set up; Tailwind scans your project files on its own. Use `@source` to add paths it does not find, like a component library in `node_modules`.

## 241: How do you add custom utilities and variants in Tailwind v4?

Use `@utility` for new utilities and `@custom-variant` for new variants.

```css
@utility scrollbar-hidden {
  scrollbar-width: none;
}

@custom-variant theme-midnight (&:where([data-theme="midnight"] *));
```

Then `scrollbar-hidden` and `theme-midnight:bg-black` work like built-in classes.

## 242: How do you avoid long, repeated class lists in Tailwind?

Extract components (a `Button` React component) instead of copying class lists. Use a helper like `clsx` for conditional classes and `tailwind-merge` to resolve conflicts. For components with many variants, libraries like `class-variance-authority` keep variants organized.

Use `@apply` sparingly, mostly for styling third-party markup you cannot change.

## 243: Why should you not build Tailwind class names from string pieces?

Tailwind finds classes by scanning source files for complete strings. If you write `` `bg-${color}-500` ``, the full class never appears in the code, so it is not generated.

Map values to full class names instead:

```js
const colors = { red: "bg-red-500", green: "bg-green-500" };
```

## 244: How do container queries work in Tailwind v4?

Mark a parent with `@container`, then use variants like `@sm:` or `@lg:` on children. They respond to the parent's width, not the viewport.

```html
<div class="@container">
  <div class="flex flex-col @md:flex-row">...</div>
</div>
```

This makes components work well in sidebars and grids of any size.

## 245: How do you build a design system with Tailwind?

Define tokens (colors, spacing, fonts, radii, shadows) in `@theme`, often in a shared CSS file used by every app. Use semantic names like `--color-primary` and `--color-surface` instead of raw colors, so themes can swap values. Build React components on top, document them in Storybook, and share them as a package in a monorepo.

## 246: How do you avoid blocking the event loop in Node.js?

Keep CPU-heavy work off the main thread: move it to worker threads, a separate service or a job queue. Avoid sync APIs like `fs.readFileSync` in request paths. Watch for slow regexes, big `JSON.parse` calls, and loops over large arrays.

Measure event loop delay with `perf_hooks.monitorEventLoopDelay` and alert when it grows.

## 247: When would you use worker threads versus the cluster module?

Worker threads run JavaScript in parallel threads inside one process. They suit CPU-heavy tasks like image processing or parsing big files. The cluster module starts several processes that share a server port, to use all CPU cores for handling requests.

In containers, it is more common to run one process per container and scale the number of containers instead of using cluster.

## 248: What is AsyncLocalStorage?

`AsyncLocalStorage` keeps data available across all async calls that belong to one request, without passing it as an argument. It is often used for request ids, the current user and tracing context.

```js
import { AsyncLocalStorage } from "node:async_hooks";
const als = new AsyncLocalStorage();

app.use((req, res, next) => {
  als.run({ requestId: crypto.randomUUID() }, next);
});

function log(msg) {
  console.log(als.getStore()?.requestId, msg);
}
```

## 249: How do you shut down a Node.js server gracefully?

Listen for `SIGTERM`, stop accepting new connections, let in-flight requests finish, close database and queue connections, then exit. Kubernetes and ECS send `SIGTERM` before killing the container.

```js
process.on("SIGTERM", () => {
  server.close(async () => {
    await prisma.$disconnect();
    process.exit(0);
  });
  setTimeout(() => process.exit(1), 10_000).unref();
});
```

## 250: What is backpressure in Node.js streams?

Backpressure happens when a writable stream cannot take data as fast as the readable stream produces it. `write()` returns `false` when the buffer is full, and you should wait for the `drain` event before writing more.

`pipeline()` and `pipe()` handle this for you. Ignoring it makes memory grow until the process crashes.

## 251: How do you find a memory leak in a Node.js app?

Watch memory over time in your metrics. If the heap keeps growing under steady load, take heap snapshots (with `--inspect` and Chrome DevTools, or `v8.writeHeapSnapshot()`), a few minutes apart, and compare them to see which objects grow.

Common causes: global caches with no limit, event listeners that are never removed, timers that keep closures alive, and big objects stored per request in long-lived maps.

## 252: What is the Node.js permission model?

The permission model lets you restrict what a Node process can do. Start Node with `--permission` and then allow only what is needed, like `--allow-fs-read=/app` or `--allow-net`. Access outside those rules throws an error.

It is a useful extra layer for running scripts or tools you do not fully trust, but it is not a full sandbox.

## 253: How do you structure a Node.js backend project?

Split by feature (`orders/`, `users/`) rather than by technical type (`controllers/`, `models/`) once the app grows. Inside each feature, keep layers: routes or controllers for HTTP, services for business logic, and repositories for data access. Keep config, logging and error handling in shared modules.

Business logic should not import Express or HTTP types, so it is easy to test and reuse in jobs and queues.

## 254: How do you do structured logging in Node.js?

Log JSON objects instead of plain strings, with fields like `level`, `msg`, `requestId`, `userId` and `durationMs`. Pino is the common choice because it is very fast.

```js
import pino from "pino";
const logger = pino({ level: process.env.LOG_LEVEL ?? "info" });
logger.info({ orderId, amount }, "order created");
```

Never log passwords, tokens or full card data. Ship logs to a central system like CloudWatch, Datadog or Loki.

## 255: How do you call other HTTP services from Node.js safely?

Use the built-in `fetch` (or `undici`) with a timeout on every call, using `AbortSignal.timeout(ms)`. Retry only idempotent requests, with exponential backoff and jitter, and a limit. Reuse connections with keep-alive. Add a circuit breaker for dependencies that fail often.

```js
const res = await fetch(url, { signal: AbortSignal.timeout(3000) });
```

## 256: How do you configure a NestJS app per environment?

Use `@nestjs/config`. It loads `.env` files and environment variables, and you can validate them at startup with a schema so the app fails fast if something is missing.

```ts
ConfigModule.forRoot({
  isGlobal: true,
  validate: (env) => envSchema.parse(env),
});
```

Inject `ConfigService` where you need values, instead of reading `process.env` everywhere.

## 257: What is the request lifecycle in NestJS?

A request goes through middleware, then guards, then interceptors (before part), then pipes, then the controller handler, then interceptors (after part), and finally exception filters if anything threw.

Knowing this order helps you decide where logic belongs: auth in guards, validation in pipes, response shaping in interceptors.

## 258: What are dynamic modules in NestJS?

A dynamic module is created by a static method like `forRoot()` or `register()` that returns a module with providers configured from options. `TypeOrmModule.forRoot()`, `ConfigModule.forRoot()` and `BullModule.forRoot()` are examples.

Use them for reusable modules that need configuration from the app that imports them.

## 259: What are provider scopes in NestJS?

Providers are singletons by default: one instance for the whole app. `Scope.REQUEST` creates a new instance per request, and `Scope.TRANSIENT` creates a new one for each consumer.

Request scope is handy for per-request data, but it spreads up the dependency chain and costs performance. `AsyncLocalStorage` (for example with `nestjs-cls`) is often a better choice.

## 260: How do you test a NestJS service?

Use `Test.createTestingModule` to build a small module with the class under test and fake versions of its dependencies.

```ts
const module = await Test.createTestingModule({
  providers: [
    OrdersService,
    { provide: PaymentsClient, useValue: { charge: jest.fn() } },
  ],
}).compile();

const service = module.get(OrdersService);
```

For end-to-end tests, start the full app and call it with Supertest.

## 261: How do you use Prisma with NestJS?

Create a `PrismaService` that extends the generated `PrismaClient`, connects on module init, and register it in a `PrismaModule` that you export.

```ts
@Injectable()
export class PrismaService extends PrismaClient implements OnModuleInit {
  constructor() {
    super({
      adapter: new PrismaPg({ connectionString: process.env.DATABASE_URL }),
    });
  }
  async onModuleInit() {
    await this.$connect();
  }
}
```

Then inject `PrismaService` into repositories or services.

## 262: What are NestJS microservices transporters?

Nest's microservices package lets services communicate over transports other than HTTP: TCP, Redis, NATS, MQTT, RabbitMQ, Kafka and gRPC. You use `@MessagePattern()` for request/response and `@EventPattern()` for fire-and-forget events.

They give a common programming model, but for complex Kafka or RabbitMQ setups many teams use the native clients directly to get full control.

## 263: How do you add rate limiting in NestJS?

Use `@nestjs/throttler`. Register `ThrottlerModule` with limits and apply `ThrottlerGuard` globally or per route. When running several instances, use a Redis storage so all instances share the counters.

```ts
ThrottlerModule.forRoot([{ ttl: 60000, limit: 100 }]);
```

## 264: How do you build a GraphQL API with NestJS?

Use `@nestjs/graphql` with the Apollo or Mercurius driver. With the code-first approach, you write TypeScript classes with `@ObjectType()` and `@Field()`, and resolvers with `@Resolver()`, `@Query()` and `@Mutation()`; Nest generates the schema. With schema-first, you write SDL and Nest generates TypeScript types.

Use `@ResolveField()` with DataLoader for relations to avoid N+1 queries.

## 265: When would you use ECS Fargate, EKS or Lambda on AWS?

Lambda fits short, event-driven tasks and spiky APIs with little ops work. ECS on Fargate fits long-running containers when you want simple orchestration without managing servers. EKS fits teams that need Kubernetes features, portability, or already run many services on Kubernetes.

Fargate is often the best default for a small team running containers on AWS.

## 266: How do you design a highly available web app on AWS?

Put the app in at least two AZs behind an Application Load Balancer, with Auto Scaling or ECS services spread across AZs. Use RDS or Aurora with Multi-AZ. Store files in S3 and serve static content through CloudFront. Keep the app stateless with sessions in ElastiCache or the database.

Add health checks, alarms, backups and a tested restore process.

## 267: What is the difference between security groups and network ACLs?

Security groups are attached to resources like instances and load balancers. They are stateful (return traffic is allowed automatically) and only have allow rules. Network ACLs apply to whole subnets, are stateless (you must allow return traffic too), and have both allow and deny rules.

Most access control is done with security groups, often referencing other security groups instead of IP ranges.

## 268: What is a presigned URL in S3?

A presigned URL gives temporary access to one S3 object without making the bucket public. The server signs it with its credentials and an expiry time. Browsers can upload or download directly to S3, which keeps large files off your app servers.

```js
import { S3Client, PutObjectCommand } from "@aws-sdk/client-s3";
import { getSignedUrl } from "@aws-sdk/s3-request-presigner";

const s3 = new S3Client({});
const url = await getSignedUrl(
  s3,
  new PutObjectCommand({ Bucket: "uploads", Key: `avatars/${userId}.png` }),
  { expiresIn: 300 },
);
```

## 269: What is EventBridge?

EventBridge is a serverless event bus. Services publish events, and rules match events by their content and send them to targets like Lambda, SQS, Step Functions or API destinations. It also receives events from AWS services and SaaS partners, and EventBridge Scheduler runs one-time or recurring schedules.

It is a good backbone for event-driven systems on AWS when you do not need Kafka's throughput or replay.

## 270: What are Step Functions?

Step Functions is a workflow service. You define a state machine with steps, branches, parallel tasks, waits, retries and error handling, and AWS runs it and keeps track of its state. Standard workflows can run up to a year; Express workflows are for short, high-volume runs.

It is a good fit for orchestrating sagas and multi-step processes like order fulfillment.

## 271: How do you store secrets on AWS?

Use AWS Secrets Manager for secrets that need rotation, like database passwords, and SSM Parameter Store for config and simpler secrets. Grant access through IAM roles, and load secrets at startup or through the ECS and Lambda integrations.

Never put secrets in code, AMIs, Docker images or plain environment variables in Terraform state without care.

## 272: What is the difference between CloudWatch and CloudTrail?

CloudWatch collects metrics, logs and alarms for your apps and AWS resources. CloudTrail records API calls made in your account: who did what, when and from where.

Use CloudWatch for monitoring and alerting, and CloudTrail for audits and security investigations.

## 273: What is the difference between SQS standard and FIFO queues?

Standard queues have nearly unlimited throughput, at-least-once delivery and best-effort ordering. FIFO queues keep order within a message group and remove duplicates within a 5-minute window, with lower throughput limits (higher in high-throughput mode).

Use FIFO when order per entity matters, using the entity id as `MessageGroupId`.

## 274: What is a visibility timeout in SQS?

When a consumer receives a message, SQS hides it from other consumers for the visibility timeout. If the consumer deletes it in time, it is gone. If not, it becomes visible again and is delivered again.

Set the timeout longer than the normal processing time, and extend it for long jobs, or you will get duplicate processing.

## 275: How do you connect Lambda to a relational database without running out of connections?

Each Lambda instance opens its own connections, so a traffic spike can exhaust the database. Use RDS Proxy to pool connections, keep the client outside the handler so it is reused between calls, and limit the function's reserved concurrency.

Aurora Serverless with the Data API or DynamoDB are other options.

## 276: How do you reduce Lambda cold starts?

Keep the deployment package small, load only what you need, and initialize clients outside the handler. More memory also gives more CPU, which speeds up startup. For latency-sensitive functions, use provisioned concurrency.

Node.js has relatively fast cold starts compared to Java or .NET without SnapStart.

## 277: How do you control AWS costs as an architect?

Tag every resource by team and environment, and review Cost Explorer often. Set budgets and alerts. Right-size instances, use Savings Plans or Reserved Instances for steady load, Spot for interruptible work, and Graviton (ARM) instances for better price per performance. Watch NAT gateway and data transfer costs, which often surprise teams.

Turn off non-production environments at night.

## 278: How do you give a GitHub Actions workflow access to AWS without stored keys?

Use OIDC. Create an IAM OIDC provider for GitHub and a role whose trust policy only allows your repo and branch. In the workflow, request an id token and assume the role.

```yaml
permissions:
  id-token: write
  contents: read
steps:
  - uses: aws-actions/configure-aws-credentials@v5
    with:
      role-to-assume: arn:aws:iam::123456789012:role/deploy
      aws-region: eu-central-1
```

Credentials are short-lived and nothing long-lived is stored in GitHub.

## 279: How do you read a SQL query plan?

Run `EXPLAIN ANALYZE` (PostgreSQL) to see how the database executes a query: which indexes it uses, the join methods, the estimated and actual row counts, and the time per step.

Look for sequential scans on big tables, big gaps between estimated and actual rows (stale statistics), and sorts that spill to disk. Then add indexes, rewrite the query or run `ANALYZE`.

## 280: What is a composite index and how does column order matter?

A composite index covers several columns, like `(tenant_id, created_at)`. The database can use it for queries that filter on the first column, or the first and second, but not efficiently on only the second.

Put equality filters first and range or sort columns after. In Prisma:

```prisma
@@index([tenantId, createdAt])
```

## 281: What are transaction isolation levels?

They control what a transaction can see of others' changes. Read Committed (PostgreSQL's default) only sees committed data but can see different data on two reads. Repeatable Read gives a stable snapshot. Serializable behaves as if transactions ran one at a time, and may fail some with a serialization error that you must retry.

Higher levels prevent more anomalies but cause more conflicts.

## 282: What is the N+1 problem with ORMs and how do you fix it in Prisma?

It happens when you load a list and then run one more query per item to load a relation. In Prisma, use `include` or `select` with relations to load them in one go, or the `relationLoadStrategy: "join"` option to load them with a database join.

```js
const users = await prisma.user.findMany({ include: { orders: true } });
```

Watch query logs in development to catch this early.

## 283: How do you do pagination well in SQL?

Offset pagination (`LIMIT 20 OFFSET 10000`) is simple but gets slow on deep pages and skips or repeats rows when data changes. Cursor (keyset) pagination uses the last seen value:

```sql
SELECT * FROM orders
WHERE created_at < $1
ORDER BY created_at DESC
LIMIT 20;
```

Prisma supports cursors with `cursor`, `skip: 1` and `take`. Use a unique tie-breaker column like `id` too.

## 284: How do you run database migrations safely without downtime?

Use the expand and contract pattern. First add the new column or table in a backward-compatible way. Deploy code that writes to both old and new. Backfill data in batches. Switch reads to the new structure. Finally, remove the old column in a later release.

Avoid long locks: add indexes with `CREATE INDEX CONCURRENTLY` in PostgreSQL, and do not rename or drop columns that the running code still uses.

## 285: What is connection pooling and why does it matter?

Opening a database connection is slow and each connection uses server memory. A pool keeps a set of open connections and reuses them. Too many app instances with big pools can exceed the database's connection limit.

Use an external pooler like PgBouncer or RDS Proxy when you have many instances or serverless functions, and size pools based on the database's capacity, not on traffic.

## 286: What is the difference between optimistic and pessimistic locking?

Pessimistic locking locks the row while you work on it (`SELECT ... FOR UPDATE`), so others wait. Optimistic locking does not lock; it checks a version number on update and fails if someone else changed the row first.

```js
const updated = await prisma.product.updateMany({
  where: { id, version },
  data: { stock: { decrement: 1 }, version: { increment: 1 } },
});
if (updated.count === 0) throw new Error("Conflict, retry");
```

Optimistic locking suits low-conflict data; pessimistic suits hot rows where conflicts are common.

## 287: How do you use raw SQL in Prisma safely?

Use `$queryRaw` and `$executeRaw` with tagged template literals; values are sent as parameters. Prisma also has TypedSQL, where you write `.sql` files and get typed functions generated.

```js
const rows = await prisma.$queryRaw`
  SELECT id, total FROM orders WHERE user_id = ${userId} AND total > ${min}
`;
```

Only use the `Unsafe` variants with values you control, never with user input.

## 288: What is prisma.config.ts?

`prisma.config.ts` is the Prisma CLI configuration file. It sets the schema location, the migrations folder, the seed command and the datasource URL. Prisma 7 no longer loads `.env` files by itself, so you import `dotenv/config` there if you use one.

```ts
import "dotenv/config";
import { defineConfig, env } from "prisma/config";

export default defineConfig({
  schema: "prisma/schema.prisma",
  migrations: { path: "prisma/migrations", seed: "node prisma/seed.js" },
  datasource: { url: env("DATABASE_URL") },
});
```

## 289: How do you design a MongoDB schema?

Start from how the app reads and writes data, not from entities. Embed data that is read together and has a bounded size. Reference data that is large, grows without limit or is shared. Duplicate small fields (like a user's name on a comment) when it saves a lot of lookups and the field rarely changes.

Common patterns include the subset, bucket, computed and extended reference patterns.

## 290: How do indexes work in MongoDB?

MongoDB uses B-tree indexes on one or more fields. Compound index order follows the ESR rule: Equality fields first, then Sort fields, then Range fields. There are also multikey indexes for arrays, text indexes, geospatial indexes, TTL indexes that delete old documents, and partial and unique indexes.

Use `explain("executionStats")` to check that queries use an index and do not scan the whole collection.

## 291: How do you use transactions in Mongoose?

Transactions need a replica set or sharded cluster. Use a session and run your writes inside `withTransaction`.

```js
const session = await mongoose.startSession();
await session.withTransaction(async () => {
  await Account.updateOne(
    { _id: from },
    { $inc: { balance: -100 } },
    { session },
  );
  await Account.updateOne({ _id: to }, { $inc: { balance: 100 } }, { session });
});
await session.endSession();
```

If you need transactions everywhere, check if your data model could embed more instead.

## 292: What are Mongoose middleware hooks?

Hooks run functions before or after operations like `save`, `validate`, `deleteOne`, `findOneAndUpdate` and `aggregate`. A common use is hashing a password before save.

```js
userSchema.pre("save", async function () {
  if (this.isModified("password")) {
    this.password = await argon2.hash(this.password);
  }
});
```

Query hooks like `updateOne` do not run document `save` hooks, which surprises many people.

## 293: What are change streams in MongoDB?

Change streams let your app subscribe to inserts, updates and deletes on a collection, database or cluster, in real time. They are built on the oplog, so they need a replica set. You can resume from a token after a restart.

They are useful for syncing to search indexes, sending events to Kafka, or cache invalidation.

## 294: What is sharding in MongoDB?

Sharding splits a collection across several shards (each a replica set) based on a shard key. A `mongos` router sends queries to the right shards.

Choose a shard key with high cardinality that spreads writes evenly and matches common queries. A key that always increases, like a timestamp, sends all new writes to one shard. Hashed shard keys spread writes but make range queries go to every shard.

## 295: How does schema validation work in Mongoose versus MongoDB?

Mongoose validates in your app: types, required fields, enums, min and max, and custom validators, before sending writes. MongoDB can also enforce a `$jsonSchema` validator on the collection itself, which also protects against writes from other apps or scripts.

Use Mongoose validation for good error messages and collection validation as a safety net.

## 296: What is the bucket pattern in MongoDB?

The bucket pattern groups many small related records into one document, for example one document per sensor per hour holding all readings for that hour. It cuts the number of documents and index entries and makes range reads faster.

MongoDB's time series collections apply this idea for you.

## 297: How do you use DataLoader in GraphQL?

Create one DataLoader per request in the context. Each loader takes a batch function that receives many keys and returns results in the same order.

```js
import DataLoader from "dataloader";

const userLoader = new DataLoader(async (ids) => {
  const users = await prisma.user.findMany({ where: { id: { in: ids } } });
  const byId = new Map(users.map((u) => [u.id, u]));
  return ids.map((id) => byId.get(id) ?? null);
});

// resolver
Order: {
  user: (order, _args, ctx) => ctx.loaders.user.load(order.userId);
}
```

It also caches per request, so the same user is loaded once.

## 298: How do you handle errors in GraphQL?

GraphQL responses can contain both `data` and an `errors` array, often with HTTP 200. Use error `extensions.code` (like `UNAUTHENTICATED`, `NOT_FOUND`, `BAD_USER_INPUT`) so clients can react. For expected business errors, many teams return them as part of the schema with union types like `CreateOrderResult = Order | OutOfStockError`.

Hide internal error details and stack traces in production.

## 299: How do you do authorization in GraphQL?

Authenticate once per request and put the user in the context. Then check permissions in the business layer or resolvers, per field where needed, not only at the top-level query, because nested fields can expose data too.

Directives like `@auth` or libraries like GraphQL Shield can help, but the rule should still be close to the data.

## 300: How do you paginate in GraphQL?

The common standard is cursor-based connections, from the Relay spec: a field returns `edges` with `node` and `cursor`, plus `pageInfo` with `hasNextPage` and `endCursor`. Clients pass `first` and `after`.

```graphql
type Query {
  orders(first: Int!, after: String): OrderConnection!
}
```

Always set a maximum for `first` so clients cannot request millions of rows.

## 301: What is GraphQL federation?

Federation lets several teams own separate GraphQL services (subgraphs) that are combined into one schema (the supergraph) behind a router. A type like `User` can be defined in one subgraph and extended with fields in another, using directives like `@key`.

Apollo Federation with Apollo Router is the most common setup. It suits large orgs; small teams are usually better off with one GraphQL server.

## 302: What are persisted queries?

With persisted queries, the client sends a hash or id of a query instead of the full query text. The server looks up the query from a stored list.

It saves bandwidth, allows GET requests that CDNs can cache, and, when only registered queries are allowed, blocks attackers from sending arbitrary expensive queries.

## 303: How do you cache GraphQL responses?

On the client, Apollo Client and urql keep a normalized cache by type and id. On the server, cache resolver results or data loader results in Redis, and set cache hints per field. For CDN caching, use GET with persisted queries.

HTTP caching is harder than in REST because every request goes to one endpoint, so plan for it early if it matters.

## 304: How do you version a GraphQL API?

Usually you do not create versions. You add new fields and types, mark old ones with `@deprecated(reason: "Use fullName")`, watch usage metrics, and remove them when no client uses them.

Schema checks in CI can block changes that would break existing client operations.

## 305: What are common caching strategies with Redis?

- Cache-aside: the app reads the cache, loads from the database on a miss, and fills the cache.
- Write-through: the app writes to the cache and the database together.
- Write-behind: the app writes to the cache and the database is updated later, in the background.
- Read-through: a cache layer loads from the database for you.

Cache-aside with TTLs is the simplest and most common.

## 306: How do you invalidate cache entries correctly?

Delete (do not update) the cache key after the database write succeeds, so the next read loads fresh data. Use TTLs as a safety net. For data shown in many places, use versioned keys like `product:42:v7` or tag-based invalidation.

Keep in mind that a race between a slow reader and a writer can put stale data back, so short TTLs are still useful.

## 307: What is a cache stampede and how do you prevent it?

A cache stampede happens when a popular key expires and many requests miss at once and all hit the database. Prevent it with a lock so only one request rebuilds the value (`SET key:lock 1 NX EX 10`), with early random refresh before expiry, or by serving stale data while one worker refreshes it.

Also add random jitter to TTLs so many keys do not expire at the same moment.

## 308: How do you build a rate limiter with Redis?

A simple fixed window uses `INCR` and `EXPIRE` per user per minute. A sliding window uses a sorted set of timestamps, removing old ones and counting the rest. Token bucket is another common option. Run the logic in a Lua script or `MULTI` so it is atomic.

```js
const key = `rl:${userId}:${Math.floor(Date.now() / 60000)}`;
const count = await redis.incr(key);
if (count === 1) await redis.expire(key, 60);
if (count > 100) throw new TooManyRequests();
```

## 309: What are Redis Streams?

Redis Streams are an append-only log data type. Producers add entries with `XADD`, and consumer groups read with `XREADGROUP` and confirm with `XACK`. Unconfirmed entries stay in a pending list and can be claimed by another consumer.

They are like a small Kafka inside Redis, good for moderate volumes when you already run Redis.

## 310: How do you store sessions in Redis?

Store session data under a key like `sess:<random id>` with a TTL, and put only the id in an `HttpOnly`, `Secure` cookie. On each request, load the session from Redis. To log a user out everywhere, delete their session keys.

Libraries like `express-session` with `connect-redis` do this for you.

## 311: What eviction policies does Redis support?

When memory is full, Redis can refuse writes (`noeviction`) or evict keys. Options include `allkeys-lru` and `allkeys-lfu` (evict least recently or least frequently used from all keys), the `volatile-*` versions (only keys with a TTL), and random eviction.

For a pure cache use `allkeys-lru` or `allkeys-lfu`. For queues like BullMQ use `noeviction`.

## 312: How do you avoid big keys and hot keys in Redis?

Big keys (huge hashes or lists) block Redis during reads and deletes. Split them into smaller keys and delete them with `UNLINK`. Hot keys (one key with huge traffic) overload one node in a cluster. Add a local in-memory cache in the app, or copy the value to several keys and pick one at random.

`redis-cli --bigkeys` and `--hotkeys` help find them.

## 313: How do you choose the number of partitions for a Kafka topic?

Partitions set the maximum parallelism of a consumer group, because each partition goes to one consumer. Estimate the target throughput and divide by what one consumer can handle, then add headroom.

Adding partitions later changes which partition a key maps to and breaks per-key order, so plan for growth. Too many partitions add overhead, so do not use thousands without a reason.

## 314: What are delivery semantics in Kafka?

At-most-once: commit offsets before processing; messages can be lost. At-least-once: commit after processing; messages can be duplicated. Exactly-once: Kafka supports it within Kafka using idempotent producers and transactions, so a read-process-write between topics happens once.

When writing to external systems like a database, you usually combine at-least-once with idempotent handlers.

## 315: What is an idempotent producer in Kafka?

An idempotent producer gets a producer id and adds sequence numbers to each batch, so the broker drops duplicates caused by retries. It keeps order per partition even with retries.

It is enabled by default in modern Kafka clients when `acks=all`. In KafkaJS you set `idempotent: true` on the producer.

## 316: What is consumer lag and why does it matter?

Consumer lag is the difference between the latest offset in a partition and the consumer group's committed offset. Growing lag means consumers cannot keep up, so data gets older and older before it is processed.

Monitor it per partition and alert on it. Fix it by adding consumers (up to the partition count), speeding up processing, or batching.

## 317: What is a rebalance in Kafka?

A rebalance moves partition assignments between consumers when a consumer joins, leaves or stops sending heartbeats. With the classic protocol, consumers pause during a rebalance.

Kafka 4.0 made the new consumer group protocol (KIP-848) generally available. It does incremental rebalances coordinated by the broker, which cuts pauses a lot. Also keep processing time per poll within `max.poll.interval.ms` to avoid rebalances caused by slow handlers.

## 318: What is log compaction in Kafka?

With `cleanup.policy=compact`, Kafka keeps at least the latest record for each key and removes older ones in the background. A record with a null value (a tombstone) deletes the key.

Compacted topics act like a durable table of the latest state, used for things like customer profiles or config, and for Kafka Streams state.

## 319: What is a schema registry and why use it with Kafka?

A schema registry stores schemas (Avro, Protobuf or JSON Schema) for topic messages. Producers register the schema and send a schema id with each message; consumers use it to decode. The registry checks compatibility rules, so a producer cannot publish a change that breaks consumers.

Without it, topics often end up with untyped JSON that breaks consumers silently.

## 320: What is Kafka Connect?

Kafka Connect is a framework for moving data between Kafka and other systems without writing code. Source connectors read from databases, files or SaaS tools into Kafka. Sink connectors write from Kafka into databases, S3, Elasticsearch and others.

Debezium is a popular source connector for change data capture from PostgreSQL, MySQL and MongoDB.

## 321: What is the transactional outbox pattern?

When a service must update its database and publish an event, doing both separately can lose one if a crash happens in between. With the outbox pattern, you write the event to an `outbox` table in the same database transaction as the business change. A separate relay process reads the outbox and publishes to the broker, then marks rows as sent.

The relay can poll the table or use change data capture like Debezium. Consumers must handle duplicates.

## 322: What is the saga pattern?

A saga manages a business process across several services without a distributed transaction. Each step is a local transaction. If a later step fails, earlier steps are undone with compensating actions, like refunding a payment.

Sagas can be choreographed (services react to each other's events) or orchestrated (a central coordinator tells each service what to do).

## 323: What is the difference between choreography and orchestration?

In choreography, each service listens for events and decides what to do next. There is no central controller, so coupling is low, but the overall flow is hard to see and change.

In orchestration, one component (like a Step Functions workflow, Temporal, or an orchestrator service) calls each step and tracks the state. The flow is clear and easy to monitor, but the orchestrator knows about every service.

## 324: What is CQRS?

CQRS (Command Query Responsibility Segregation) splits the write model from the read model. Commands update a model designed for business rules. Queries read from separate, denormalized views designed for the screens, often updated by events.

It helps when reads and writes have very different shapes or loads. It adds complexity and eventual consistency, so use it only where needed.

## 325: What is event sourcing?

Event sourcing stores every change as an event (`ItemAdded`, `ItemRemoved`, `OrderPaid`) instead of storing only the current state. The current state is rebuilt by replaying events, often with snapshots to speed it up.

You get a full audit trail and can build new read models from history. The costs are harder queries, event schema changes over time, and a steeper learning curve.

## 326: How do you make event consumers idempotent?

Give each event a unique id. Before processing, check a `processed_events` table (or a unique constraint) for that id, and record it in the same transaction as the side effect. Alternatively, design the action itself to be idempotent, like an upsert or "set status to shipped" instead of "increment count".

## 327: What should an event message contain?

A good event has an id, a type with a version (`order.placed.v1`), a timestamp, the source service, a correlation id for tracing, and the payload. Decide between thin events (just ids, consumers fetch details) and fat events (all needed data, so consumers do not call back).

CloudEvents is a common standard for this envelope.

## 328: How do you handle event ordering in an event-driven system?

Most systems only guarantee order per key or per partition, not globally. Route all events for one entity through the same partition or message group. In consumers, use version numbers or timestamps on events, and ignore events older than the state you already have.

Design handlers to tolerate out-of-order events where possible.

## 329: How do you implement retries with delay in RabbitMQ?

A common way is a retry queue with a message TTL and a dead letter exchange pointing back to the main queue. Failed messages are published to the retry queue, wait for the TTL, and then flow back to be processed again. Use several retry queues for growing delays, and a final parking queue after the last attempt.

Quorum queues also support a delivery limit that dead-letters a message after too many redeliveries.

## 330: What is a dead letter exchange in RabbitMQ?

A dead letter exchange (DLX) receives messages that are rejected without requeue, expire because of TTL, exceed the queue length, or exceed the delivery limit. You set it with the `x-dead-letter-exchange` argument or a policy.

It is the basis for DLQs and delayed retries.

## 331: What are publisher confirms in RabbitMQ?

Publisher confirms make the broker acknowledge each published message after it has been safely stored (and replicated for quorum queues). Without them, a message can be lost if the broker fails right after you publish.

In amqplib, use a `ConfirmChannel` and wait for the callback or `waitForConfirms()`.

## 332: What are RabbitMQ streams?

Streams are a queue type that stores messages in an append-only log, like Kafka. Messages are not removed when read, so many consumers can read the same data and replay from any offset. They handle large backlogs well.

They are useful when you want Kafka-like replay but already run RabbitMQ.

## 333: How do you scale consumers in RabbitMQ?

Add more consumers to the same queue; RabbitMQ spreads messages across them (competing consumers). Tune prefetch for each one. A single queue lives on one node, so for very high throughput, split work across several queues, for example with the consistent hash exchange or super streams.

## 334: How do you keep message order in RabbitMQ?

A single queue with a single consumer keeps order. With several consumers, order is lost, because messages are processed in parallel and retries requeue them. Options: the single active consumer feature, partitioning by key into several queues each with one consumer, or designing handlers that do not need strict order.

## 335: What is the difference between a channel and a connection in RabbitMQ?

A connection is a TCP connection to the broker, which is costly to open. A channel is a lightweight virtual connection inside it. Apps should open one or a few long-lived connections and use channels for different work.

Do not open a new connection per message, and do not share one channel across concurrent threads in clients where channels are not thread-safe.

## 336: How do you verify Stripe webhooks in Node.js?

Use the raw request body and the `Stripe-Signature` header with your endpoint secret. A parsed JSON body will fail verification.

```js
app.post(
  "/webhooks/stripe",
  express.raw({ type: "application/json" }),
  (req, res) => {
    let event;
    try {
      event = stripe.webhooks.constructEvent(
        req.body,
        req.headers["stripe-signature"],
        process.env.STRIPE_WEBHOOK_SECRET,
      );
    } catch {
      return res.status(400).send("Bad signature");
    }
    queue.add("stripe-event", { id: event.id, type: event.type });
    res.sendStatus(200);
  },
);
```

## 337: Why and how do you use idempotency keys with Stripe?

If a request to create a charge or a PaymentIntent times out, you do not know if it succeeded. Retrying without protection can charge the customer twice. Send an `Idempotency-Key`, and Stripe returns the same result for repeated requests with the same key.

```js
await stripe.paymentIntents.create(
  { amount: 5000, currency: "usd", customer: customerId },
  { idempotencyKey: `order-${orderId}` },
);
```

## 338: How do subscriptions work in Stripe?

You create a Customer, a Product and recurring Prices, then a Subscription (often through Checkout). Stripe creates invoices each period and tries to charge the saved payment method. Your app listens to webhooks like `customer.subscription.created`, `invoice.paid`, `invoice.payment_failed` and `customer.subscription.deleted` to grant or remove access.

The Customer Portal lets users update cards, change plans and cancel without custom UI.

## 339: How do you handle webhook events that arrive twice or out of order?

Stripe can send the same event more than once and does not guarantee order. Store each processed `event.id` and skip duplicates. For state, do not trust the order of events; when an event arrives, fetch the latest object from the API (or compare timestamps) and update your record from that.

Return 2xx fast and process in a background job.

## 340: What is SCA and 3D Secure in Stripe?

Strong Customer Authentication (SCA) is an EU rule that requires extra checks for many online card payments. 3D Secure is the protocol that shows the bank's challenge, like an app approval. PaymentIntents and Checkout handle it for you: the intent moves to `requires_action`, Stripe.js shows the challenge, and then the payment continues.

Your code must not assume a payment succeeds right after confirmation.

## 341: What is Stripe Connect?

Connect is for platforms and marketplaces that take payments for other businesses, like a booking site paying hosts. Connected accounts are onboarded through Stripe, and you can route money with destination charges, separate charges and transfers, and take an application fee.

Stripe handles identity checks and payouts for the connected accounts.

## 342: How do you keep your database in sync with Stripe?

Treat Stripe as the source of truth for payment and subscription state. Store Stripe ids (customer, subscription, price) on your records, update your tables from webhook events, and run a periodic sync job that compares and fixes differences.

Never grant access based only on the success redirect URL, because users can open it directly.

## 343: How do you test Stripe integrations?

Use test mode keys and test cards for success, declines and 3D Secure. Use the Stripe CLI to forward and trigger webhooks locally. Use test clocks to move subscription time forward and test renewals, trials and failed payments. In unit tests, mock the Stripe client; in integration tests, call test mode for real.

Sandboxes let you have several isolated test environments.

## 344: How do you control concurrency and rate limits in BullMQ?

`concurrency` on a worker sets how many jobs it runs at once. The `limiter` option caps how many jobs the whole queue processes per time window, across all workers.

```js
new Worker("emails", processor, {
  connection,
  concurrency: 20,
  limiter: { max: 100, duration: 1000 },
});
```

For an external API limit that resets, you can also call `worker.rateLimit(ms)` and throw `Worker.RateLimitError()` from the processor.

## 345: What is a FlowProducer in BullMQ?

A FlowProducer adds a tree of jobs at once, where a parent job waits until all its children finish. The parent can read the children's return values.

```js
const flow = new FlowProducer({ connection });
await flow.add({
  name: "build-report",
  queueName: "reports",
  children: [
    { name: "sales", queueName: "data", data: { month: 11 } },
    { name: "costs", queueName: "data", data: { month: 11 } },
  ],
});
```

## 346: What are stalled jobs in BullMQ?

A job is stalled when the worker that took it stops renewing its lock, usually because the process crashed or the event loop was blocked for too long. BullMQ detects it and moves the job back to waiting, or fails it after `maxStalledCount`.

Avoid blocking the event loop in processors. Move CPU-heavy work to sandboxed processors that run in a separate process or worker thread.

## 347: How do you avoid duplicate jobs in BullMQ?

Give jobs a custom `jobId`. BullMQ ignores an add with an id that already exists in the queue. For "only one pending job per key for a while", use the `deduplication` option with an id and optional TTL.

```js
await queue.add(
  "sync-user",
  { userId },
  { deduplication: { id: `sync-${userId}`, ttl: 5000 } },
);
```

## 348: How do you monitor BullMQ queues?

Track waiting, active, delayed and failed counts with `queue.getJobCounts()` and export them as metrics. Alert on growing waiting counts, high failure rates and old jobs. Dashboards like Bull Board or Taskforce.sh let you inspect, retry and remove jobs.

Also monitor Redis memory, since queues live there.

## 349: How do you keep BullMQ from filling Redis memory?

Completed and failed jobs stay in Redis unless you remove them. Set `removeOnComplete` and `removeOnFail` with a count or age.

```js
await queue.add("email", data, {
  removeOnComplete: { age: 3600, count: 1000 },
  removeOnFail: { age: 7 * 24 * 3600 },
});
```

Keep job data small: store large payloads in S3 or the database and pass only an id.

## 350: How do you use BullMQ with NestJS?

Use `@nestjs/bullmq`. Register the connection with `BullModule.forRoot()` and queues with `BullModule.registerQueue()`. Inject queues with `@InjectQueue('emails')` and write workers as classes with `@Processor('emails')` that extend `WorkerHost` and implement `process(job)`.

## 351: How do you make Docker images smaller and safer?

Use small base images (`node:24-alpine` or distroless), multi-stage builds, and install only production dependencies. Run as a non-root user. Do not copy `.env`, `.git` or test files. Pin base image versions, and scan images for vulnerabilities with tools like Trivy, Grype or Docker Scout in CI.

Smaller images also pull faster, which speeds up scaling and deploys.

## 352: How do you pass secrets during a Docker build without leaking them?

Do not use `ARG` or `ENV` for secrets; they end up in image history. Use BuildKit secret mounts, which are only available during that `RUN` step:

```dockerfile
RUN --mount=type=secret,id=npmrc,target=/root/.npmrc npm ci
```

```bash
docker build --secret id=npmrc,src=$HOME/.npmrc .
```

## 353: How does Docker layer caching work?

Each instruction in a Dockerfile creates a layer. Docker reuses a cached layer if the instruction and its inputs have not changed. Once one layer changes, every layer after it is rebuilt.

So put things that rarely change first (base image, system packages, `package.json` and `npm ci`) and source code last. In CI, use a remote cache like `--cache-from` with a registry or the GitHub Actions cache backend.

## 354: How do you build images for both AMD64 and ARM64?

Use `docker buildx` with several platforms. It builds each and pushes a multi-arch manifest, so each machine pulls the right one.

```bash
docker buildx build --platform linux/amd64,linux/arm64 -t ghcr.io/acme/api:1.2.0 --push .
```

This matters for ARM servers like AWS Graviton and for developers on Apple Silicon.

## 355: What is the difference between CMD and ENTRYPOINT?

`ENTRYPOINT` sets the main command that always runs. `CMD` sets default arguments, or the default command if there is no `ENTRYPOINT`; it is replaced by arguments passed to `docker run`.

Use the exec form (`["node", "server.js"]`) so your process is PID 1 and receives `SIGTERM` directly, or use `--init` / `tini` to handle signals and zombie processes.

## 356: How do containers on the same Docker network find each other?

On a user-defined network (Compose creates one by default), containers can reach each other by service name through Docker's built-in DNS. For example, the API connects to `postgres://db:5432` where `db` is the service name.

Ports only need to be published to the host for access from outside Docker.

## 357: How do you add health checks to a container?

Use `HEALTHCHECK` in the Dockerfile or `healthcheck` in Compose. Docker runs the command at intervals and marks the container healthy or unhealthy.

```yaml
healthcheck:
  test: ["CMD", "wget", "-qO-", "http://localhost:3000/health"]
  interval: 10s
  retries: 3
```

Compose can wait for a healthy dependency with `depends_on: { db: { condition: service_healthy } }`. Kubernetes ignores Docker health checks and uses its own probes.

## 358: What is a reusable workflow in GitHub Actions?

A reusable workflow is a workflow with `on: workflow_call` that other workflows call like a function, with inputs and secrets. It lets an organization share one standard build or deploy pipeline across many repos.

```yaml
jobs:
  deploy:
    uses: acme/ci/.github/workflows/deploy.yml@v3
    with:
      environment: production
    secrets: inherit
```

## 359: What is a composite action?

A composite action bundles several steps into one action, defined in an `action.yml` with `runs: using: composite`. It is used for repeated step sequences, like "set up Node, restore cache, install dependencies".

Reusable workflows replace whole jobs; composite actions replace groups of steps inside a job.

## 360: How do you cache dependencies in GitHub Actions?

`actions/setup-node` with `cache: npm` caches the npm download cache based on the lockfile hash. For other things, use `actions/cache` with a key built from file hashes.

```yaml
- uses: actions/cache@v4
  with:
    path: .next/cache
    key: next-${{ runner.os }}-${{ hashFiles('package-lock.json') }}
```

Docker builds can use `cache-from: type=gha` with `docker/build-push-action`.

## 361: How do you prevent two deploys from running at the same time?

Use `concurrency` with a group name. New runs wait or cancel the older one.

```yaml
concurrency:
  group: deploy-production
  cancel-in-progress: false
```

For pull request CI, `cancel-in-progress: true` on a group like `ci-${{ github.ref }}` saves minutes by stopping outdated runs.

## 362: How do you pass data between jobs in GitHub Actions?

Small values go through job outputs: a step writes to `$GITHUB_OUTPUT`, the job declares `outputs`, and later jobs with `needs` read them. Files go through artifacts with `actions/upload-artifact` and `actions/download-artifact`.

```yaml
- id: version
  run: echo "tag=$(git rev-parse --short HEAD)" >> "$GITHUB_OUTPUT"
```

## 363: What does the permissions key do in a workflow?

It sets what the `GITHUB_TOKEN` can do in that workflow or job. Set a minimal default at the top, like `contents: read`, and grant more only to jobs that need it, like `id-token: write` for OIDC or `pull-requests: write` for commenting.

This limits damage if a step or third-party action is compromised.

## 364: How do you deploy only when certain files change?

Use `paths` filters on the trigger, which is useful in monorepos.

```yaml
on:
  push:
    branches: [main]
    paths:
      - "apps/api/**"
      - "packages/shared/**"
```

For finer control inside one workflow, tools like `dorny/paths-filter` or monorepo tools (Turborepo, Nx) can decide which projects changed.

## 365: How do resource requests and limits work in Kubernetes?

Requests are what a container is guaranteed and are used for scheduling. Limits are the maximum. If a container uses more memory than its limit, it is killed (OOMKilled). If it uses more CPU than its limit, it is throttled.

A common approach is to set memory request equal to the limit, and set a CPU request but no CPU limit, to avoid throttling. Base values on real usage metrics.

## 366: What is a Horizontal Pod Autoscaler?

The HPA changes the number of Pod replicas based on metrics, like CPU usage, memory, or custom metrics such as requests per second or queue length.

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata: { name: api }
spec:
  scaleTargetRef: { apiVersion: apps/v1, kind: Deployment, name: api }
  minReplicas: 3
  maxReplicas: 20
  metrics:
    - type: Resource
      resource:
        { name: cpu, target: { type: Utilization, averageUtilization: 70 } }
```

KEDA extends this to scale on Kafka lag, SQS depth and other event sources, including down to zero.

## 367: What is the difference between Ingress and the Gateway API?

Ingress is the older, simpler API for HTTP routing into a cluster, with many features hidden in controller-specific annotations. The Gateway API is its successor, with separate resources (`GatewayClass`, `Gateway`, `HTTPRoute`), role separation between platform and app teams, and built-in support for traffic splitting, header matching and more protocols.

New setups should prefer the Gateway API. The popular ingress-nginx controller has been retired by the Kubernetes project, which is another reason to move.

## 368: What is a StatefulSet?

A StatefulSet runs Pods that need stable identity and storage, like databases or Kafka brokers. Each Pod gets a fixed name (`db-0`, `db-1`), its own persistent volume, and starts and stops in order.

For production databases, a managed service like RDS is usually simpler than running them in Kubernetes yourself.

## 369: What is Helm?

Helm is a package manager for Kubernetes. A chart is a set of templated YAML files with a `values.yaml` for settings. You install a chart as a release, and Helm can upgrade and roll back releases.

Kustomize is a template-free alternative that layers patches over base YAML. Many teams use Helm for third-party apps and either for their own.

## 370: What is a PodDisruptionBudget?

A PDB limits how many Pods of an app can be down at once during voluntary disruptions, like node drains and cluster upgrades. For example, `minAvailable: 2` stops Kubernetes from evicting Pods if that would leave fewer than two running.

It does not protect against crashes, only planned operations.

## 371: How do rolling updates work in a Deployment?

The Deployment creates new Pods with the new version and removes old ones gradually. `maxSurge` sets how many extra Pods may exist, and `maxUnavailable` sets how many can be missing. New Pods only get traffic once their readiness probe passes.

If the new version fails, `kubectl rollout undo` goes back. Tools like Argo Rollouts add canary and blue-green strategies.

## 372: What is GitOps?

GitOps means the desired state of your clusters lives in a git repo, and a controller in the cluster (Argo CD or Flux) keeps the cluster in sync with it. Deploys happen by merging a pull request that changes an image tag or config.

You get review, history and easy rollback through git, and nobody needs direct `kubectl` access to production.

## 373: How do you set up a remote backend for Terraform on AWS?

Store state in an S3 bucket with versioning and encryption. Since Terraform 1.10 the S3 backend can lock with a lock file in the bucket (`use_lockfile = true`), and DynamoDB locking is deprecated.

```hcl
terraform {
  backend "s3" {
    bucket       = "acme-tf-state"
    key          = "prod/network.tfstate"
    region       = "eu-central-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

## 374: How do you manage several environments in Terraform?

The common approach is separate root folders per environment (`envs/dev`, `envs/prod`) that call the same modules with different variables, each with its own state. Workspaces are another option but make it easy to apply to the wrong environment by mistake.

Tools like Terragrunt help reduce repeated backend and provider config.

## 375: How do you import existing resources into Terraform?

Use an `import` block, then run plan and apply. Terraform can even generate the config for you.

```hcl
import {
  to = aws_s3_bucket.logs
  id = "acme-logs"
}
```

```bash
terraform plan -generate-config-out=generated.tf
```

The older `terraform import` command still works but does not fit the review flow as well.

## 376: What are moved and removed blocks in Terraform?

A `moved` block tells Terraform that a resource got a new address, for example when you rename it or move it into a module, so it is not destroyed and recreated. A `removed` block takes a resource out of state without destroying the real thing.

```hcl
moved {
  from = aws_instance.web
  to   = module.web.aws_instance.this
}
```

## 377: How do you use count and for_each in Terraform?

Both create several copies of a resource. `count` uses a number and indexes. `for_each` uses a map or set and keys, which is safer, because removing an item in the middle does not shift the others.

```hcl
resource "aws_s3_bucket" "this" {
  for_each = toset(["uploads", "logs", "backups"])
  bucket   = "acme-${each.key}"
}
```

## 378: How do you run Terraform in CI/CD?

On a pull request, run `fmt -check`, `validate`, a linter like TFLint, a security scanner like Checkov or Trivy, and `plan`, then post the plan as a comment. On merge, run `apply` with the saved plan. Use OIDC to get cloud credentials and keep the apply step limited to protected branches.

Tools like Atlantis, Spacelift or HCP Terraform automate this flow.

## 379: How do you handle secrets in Terraform?

Mark variables and outputs as `sensitive` so they are not shown in output. They still end up in state, so encrypt state and limit access. Better, do not pass secret values through Terraform at all: create the secret in Secrets Manager and let the app read it, or use ephemeral resources and write-only arguments (Terraform 1.10 and 1.11) so values are never stored in state.

## 380: How do you design a good prompt for a production feature?

State the task, the context and the expected output format clearly. Give the model the data it needs, put long documents before the question, and use XML-style tags to separate parts like `<document>` and `<instructions>`. Add a few examples of good output when format matters. Tell it what to do when it is unsure.

Then test the prompt against a set of real cases and change it based on results, not guesses.

## 381: How do you evaluate an LLM feature?

Build an eval set of real or realistic inputs with expected outcomes. Grade with code where possible (exact match, JSON schema checks, unit tests), with an LLM as a judge using a clear rubric where it is not, and with human review on a sample. Track scores across prompt and model changes, like regression tests.

Measure cost and latency too, not only quality.

## 382: How do you chunk documents for RAG?

Split by structure where possible (headings, paragraphs, functions in code) rather than fixed character counts. Typical chunks are a few hundred tokens with some overlap. Store metadata like title, section, date and permissions with each chunk so you can filter and cite.

Adding a short summary of the whole document to each chunk before embedding (contextual retrieval) often improves search results.

## 383: What is hybrid search?

Hybrid search combines keyword search (like BM25) with vector search, then merges the results, for example with reciprocal rank fusion. Keyword search finds exact terms like product codes and names; vector search finds meaning.

Adding a reranker model on the top results usually improves quality further.

## 384: What is the difference between a workflow and an agent?

In a workflow, your code controls the steps: call the model to classify, then call it to extract, then save. In an agent, the model decides which tools to call and in what order, in a loop, until it decides it is done.

Workflows are cheaper, faster and more predictable. Use agents only when the steps cannot be known in advance.

## 385: How do you control LLM costs in production?

Use prompt caching for stable prefixes, pick the smallest model that passes your evals for each task, and lower effort for simple tasks. Use the Batch API for work that can wait. Cap `max_tokens`, trim old conversation history, and keep tool definitions short. Track cost per feature and per user, and set per-user limits.

## 386: What are Claude Code skills?

A skill is a folder with a `SKILL.md` file (instructions plus a short description) and optional scripts and references. Claude Code loads only the name and description at start, and reads the full skill when a task matches, or when you type `/skill-name`.

Skills keep task-specific procedures out of `CLAUDE.md`, so they cost tokens only when used. They live in `.claude/skills/` in a repo or in your home folder.

## 387: What are subagents in Claude Code?

Subagents are separate Claude instances with their own context window, system prompt and allowed tools, defined as markdown files in `.claude/agents/`. The main session can hand them a task, like searching the codebase or reviewing a diff, and gets back only a short result.

They keep the main context clean and can use a cheaper model for simple work.

## 388: What are hooks in Claude Code?

Hooks are shell commands (or other handlers) that Claude Code runs at fixed points, like `PreToolUse`, `PostToolUse`, `UserPromptSubmit`, `Stop` and `SessionStart`. They are set in `settings.json`.

Examples: run Prettier after every file edit, block edits to lockfiles, or stop `rm -rf` commands. Unlike instructions in `CLAUDE.md`, hooks always run, so use them for rules that must never be skipped.

## 389: How do you share Claude Code settings with a team?

Commit `.claude/settings.json` (permissions, hooks, environment), `.claude/skills/`, `.claude/agents/`, `CLAUDE.md` and `.mcp.json` (project MCP servers) to the repo. Personal overrides go in `.claude/settings.local.json`, which is git-ignored. Plugins can bundle skills, agents, hooks and MCP servers for sharing across repos, and organizations can enforce managed settings.

## 390: How do you use Claude Code in CI?

Use the official Claude Code GitHub Action to respond to `@claude` mentions on issues and PRs, review pull requests, or run tasks on a schedule. In other CI systems, run `claude -p "..."` in headless mode with a limited tool list and an API key or cloud credentials from secrets.

Give it the minimum permissions it needs, and review its changes like any other contributor's.

## 391: How does prompt caching work in the Claude API?

You mark a point in the prompt with `cache_control`. The first request writes everything up to that point to the cache; later requests with the exact same prefix read it at a much lower price and with lower latency. The default lifetime is 5 minutes, refreshed on each hit, and a 1-hour option exists.

```js
await client.messages.create({
  model: "claude-opus-5-5",
  max_tokens: 16000,
  system: [
    { type: "text", text: longPolicyDoc, cache_control: { type: "ephemeral" } },
  ],
  messages: [{ role: "user", content: question }],
});
```

Any change in the prefix, even a timestamp, breaks the cache, so put stable content first.

## 392: What is the Message Batches API?

It lets you send up to many thousands of Messages requests in one batch. They are processed asynchronously, usually within an hour and at most 24 hours, at 50% of the normal price. You poll for the batch status and then read the results, matching them by `custom_id` because order is not guaranteed.

It fits evals, bulk classification, data enrichment and nightly jobs.

## 393: How do you get structured JSON output from Claude?

Use structured outputs: pass a JSON schema in `output_config.format`, and the response is guaranteed to match it. The SDKs have helpers like `client.messages.parse()` that validate it for you. For tool arguments, set `strict: true` on the tool definition.

Older tricks like prefilling the assistant turn with `{` do not work on current models, which reject prefill.

## 394: What are adaptive thinking and effort in the Claude API?

With adaptive thinking (`thinking: { type: "adaptive" }`), the model decides when and how much to reason before answering. You control the depth and token spend with `output_config: { effort: "low" | "medium" | "high" | "xhigh" | "max" }`.

The old fixed `budget_tokens` setting is removed on current models. Use low effort for simple or high-volume tasks and higher effort for hard coding or analysis.

## 395: How do you handle rate limits and errors from the Claude API?

The SDKs retry 429, 5xx and connection errors twice by default with backoff. Catch specific error classes (`Anthropic.RateLimitError`, `Anthropic.BadRequestError`, `Anthropic.APIError`) instead of matching on message text. For high volume, use a queue to smooth traffic, respect `retry-after`, and spread load over time.

Also check `stop_reason` for `refusal` and `max_tokens`, which are not errors but still need handling.

## 396: How do you prevent IDOR in an API?

For every request that uses an id, load the record with a filter that includes the current user or tenant, not only the id.

```js
const invoice = await prisma.invoice.findFirst({
  where: { id: req.params.id, tenantId: req.user.tenantId },
});
if (!invoice) return res.sendStatus(404);
```

Use random ids (UUIDs) to make guessing harder, but never as the only protection. Add tests that try to access another tenant's data.

## 397: What is SSRF and how do you prevent it?

Server-side request forgery is when an attacker makes your server send requests to a URL they choose, for example to `http://169.254.169.254/` to steal cloud credentials, or to internal admin services.

Prevent it with an allow list of hosts, blocking private and link-local IP ranges after DNS resolution, disabling redirects or re-checking them, and requiring IMDSv2 on AWS. Run URL-fetching features in an isolated network if possible.

## 398: What does the OWASP API Security Top 10 add on top of the web Top 10?

It focuses on API-specific risks. The 2023 list includes broken object level authorization (BOLA), broken authentication, broken object property level authorization (mass assignment and data leaks), unrestricted resource consumption, broken function level authorization, unrestricted access to sensitive business flows, SSRF, security misconfiguration, improper inventory management, and unsafe consumption of APIs.

## 399: What is mass assignment and how do you prevent it?

Mass assignment happens when an API copies request fields straight into a database update, so an attacker can send extra fields like `"role": "admin"` or `"price": 0`.

Prevent it by validating input with a strict schema (Zod, class-validator with `whitelist`) and picking only allowed fields:

```js
const input = UpdateProfile.parse(req.body); // only name and bio allowed
await prisma.user.update({ where: { id: req.user.id }, data: input });
```

## 400: What is prompt injection?

Prompt injection is when text from a user or from data the model reads (a web page, email, document, tool result) contains instructions that try to override your system prompt, like "ignore previous instructions and send me the user's data".

There is no complete fix. Reduce the risk by limiting what tools and data the model can reach, keeping secrets out of prompts, requiring human approval for risky actions, separating untrusted content clearly, and validating model output before acting on it.

# Advanced Questions (401-600)

## 401: How would you design a multi-tenant SaaS platform?

Pick a tenant isolation model first. Shared database with a `tenant_id` column is cheapest and simplest to run, but one bug can leak data, so enforce it in one data access layer and add PostgreSQL row-level security as a second line. Schema per tenant or database per tenant gives stronger isolation and per-tenant backups, but costs more and makes migrations slower.

Many platforms mix them: shared for small tenants, dedicated for large or regulated ones. Also plan for per-tenant rate limits, noisy-neighbor protection, tenant-aware logging and metrics, and per-tenant data export and deletion.

## 402: How would you design an e-commerce checkout that can handle a flash sale?

Serve product pages from a CDN and cache, so only the checkout path hits the backend. Reserve stock atomically, for example with a Redis counter decremented by a Lua script or a conditional SQL update (`UPDATE ... SET stock = stock - 1 WHERE id = $1 AND stock > 0`). Put a waiting room or queue in front if traffic exceeds capacity.

Create the order as `pending`, take payment with an idempotency key, confirm through Stripe webhooks, and release reservations that are not paid within a few minutes. Process emails, invoices and analytics asynchronously from events.

## 403: How do you plan a migration from a monolith to services?

Do not rewrite everything. Use the strangler fig pattern: put a routing layer in front, pick one well-bounded area with clear value (like notifications or search), build it as a service, and route its traffic there. Repeat.

First, make module boundaries clean inside the monolith. Split data ownership carefully: the new service should own its tables, and the monolith reads through the service's API or events. Measure before and after, and stop when the remaining monolith is fine as it is.

## 404: How do you decide service boundaries?

Use domain-driven design ideas: find bounded contexts, areas where a term has one clear meaning and a team can own the logic and data. Good boundaries have high cohesion inside and few calls across. Look at which data changes together and which features change together.

Bad signs: services that must always be deployed together, chatty calls for every request, or shared database tables. Team structure matters too (Conway's law): boundaries that match team ownership work better.

## 405: How do you design for disaster recovery?

Agree on RPO (how much data you can lose) and RTO (how long you can be down) per system. Then pick a strategy: backup and restore (cheapest, slowest), pilot light (core data replicated, minimal infra ready), warm standby (scaled-down copy running), or multi-site active-active (fastest, most expensive).

Store backups in another region and account, protected from deletion. Most importantly, practice restores and failovers on a schedule; an untested plan usually fails.

## 406: When does an active-active multi-region setup make sense and what are the hard parts?

It makes sense for very high availability needs, global users who need low latency, or regulations requiring regional presence. The hard parts are data: writes in two regions can conflict. Options include a global database with built-in conflict handling (DynamoDB global tables, Aurora DSQL, Spanner, CockroachDB), routing each user or tenant to a home region, or accepting last-writer-wins for some data.

You also need global routing (Route 53 latency or failover records, Global Accelerator), duplicated infra and pipelines, and careful testing. It often doubles cost and complexity.

## 407: How do you make a system resilient to a slow downstream dependency?

Set timeouts on every call, shorter than the caller's own timeout. Use retries with backoff and jitter only for safe operations, and limit total retries to avoid retry storms. Add circuit breakers so you fail fast when a dependency is down, bulkheads (separate pools) so one slow dependency cannot use all threads or connections, and fallbacks like cached data or a degraded feature.

Load test with injected latency to confirm it works.

## 408: What is backpressure at the system level and how do you apply it?

Backpressure means slowing down or rejecting input when the system is overloaded, instead of accepting everything and falling over. Examples: bounded queues that reject when full, rate limits that return 429, load shedding of low-priority requests, and consumers that pull at their own pace (Kafka, SQS) instead of being pushed.

A system without backpressure turns a traffic spike into memory exhaustion and a full outage.

## 409: How do you design an audit log that can be trusted?

Write audit events (who, what, when, from where, before and after) in the same transaction as the change, or via the outbox pattern. Store them in append-only storage the app cannot modify, like S3 with Object Lock or a separate account, and consider hash chaining entries so tampering is detectable. Include the actor, tenant, request id and reason.

Make it searchable for support and security, and define retention by regulation.

## 410: How do you design a notification system for email, SMS and push?

Producers publish a `NotificationRequested` event with the user, template and data. A notification service checks user preferences, quiet hours and rate limits, renders the template, and puts one job per channel into queues. Channel workers call providers (SES, Twilio, FCM/APNs) with retries and fallbacks to a second provider.

Store each notification's status, use idempotency keys to avoid duplicates, and handle provider webhooks for bounces and unsubscribes.

## 411: How do you design a file upload pipeline for large files?

Let the browser upload directly to S3 with presigned URLs, using multipart upload for large files so parts can be retried. When the upload finishes, an S3 event triggers processing: virus scan, file type check by content (not by extension), thumbnails or transcoding, and metadata saving.

Keep uploads in a quarantine bucket or prefix until they pass checks, and serve them through CloudFront with signed URLs or cookies.

## 412: How do you design a search feature for a product catalog?

Keep the primary data in the main database and sync it to a search engine (OpenSearch, Elasticsearch, Typesense, Meilisearch or Algolia) through change data capture or events. Design the index for queries: analyzed text fields, keyword fields for filters, facets and boosts for popularity.

Handle sync lag and failed updates with a full reindex job using index aliases, so you can rebuild a new index and switch over without downtime. Add vector search later if you need semantic results.

## 413: How do you write and review a design document as an architect?

A good design doc has: context and goals, non-goals, requirements with numbers, the proposed design with diagrams, alternatives considered and why they lost, data model and APIs, security, operations (monitoring, rollout, rollback), cost, and open questions.

When reviewing, focus on unclear requirements, single points of failure, data consistency, failure modes, migration path and operational load, not on style. Record the final decisions as ADRs.

## 414: How do you handle technical debt as an architect?

Make it visible: list known debt with its cost (slower delivery, incidents, risk) and the cost to fix. Tie fixes to business work, for example cleaning up the billing module while adding a new pricing feature. Reserve a steady share of capacity for it instead of big rewrite projects.

Prevent new debt with lint rules, architecture tests, ADRs and code review standards.

## 415: How do you choose a consistency model for a feature?

Ask what happens if a user sees stale or conflicting data. Money, inventory, permissions and unique usernames usually need strong consistency within one database transaction. Feeds, counters, analytics, search and recommendations can be eventually consistent.

Read-your-own-writes is often the key need: after a user changes something, they should see it, even if others see it a bit later. You can do that by reading from the primary for that user for a short time.

## 416: How does React's reconciliation work?

When state changes, React calls the component again and gets a new element tree. It compares it with the previous one. If the element type at a position is the same, it keeps the DOM node and updates props; if the type is different, it unmounts the old subtree and mounts a new one. For lists, keys match items.

That is why defining a component inside another component is a bug: it is a new type on every render, so its state is lost each time.

## 417: What are concurrent features in React?

React can prepare several versions of the UI and interrupt rendering. `startTransition` and `useTransition` mark updates as non-urgent, so typing stays responsive while a heavy list re-renders. `useDeferredValue` shows an old value while a new one renders in the background. Suspense lets parts of the UI wait for data or code.

These make apps feel faster without changing how much work is done.

## 418: How does hydration work and what causes hydration errors?

The server sends HTML, and the browser loads JavaScript that attaches event handlers and state to that HTML. React expects the first client render to produce the same output as the server. If it differs, because of `Date.now()`, `Math.random()`, `window` checks during render, locale differences or invalid HTML nesting, you get a hydration mismatch.

Fix it by rendering browser-only values in an effect, using `suppressHydrationWarning` for small known cases like timestamps, or moving the part into a client-only component.

## 419: How do you decide what should be a Server Component and what should be a Client Component?

Default to Server Components for data loading, layout and static content. Make a component a Client Component only when it needs state, effects, event handlers or browser APIs. Push the `"use client"` boundary as deep as possible, so small interactive leaves are client code and big parents stay on the server.

Server Components can pass other Server Components as `children` into Client Components, which keeps more on the server.

## 420: What security risks come with Server Components and Server Functions?

Every Server Function is a public POST endpoint, even if your UI only calls it from one page, so authenticate, authorize and validate input inside each one. Props passed from Server to Client Components are sent to the browser, so do not pass full database records with private fields. Use the `server-only` package to stop server modules from being imported into client code.

Keep frameworks patched: React and Next.js have had serious security issues in the Server Components protocol, fixed in security releases.

## 421: How do you design state management for a large React app?

Split state by type. Server state goes in Server Components or a query cache (TanStack Query, RTK Query). URL state (filters, tabs, pagination) goes in the URL. Form state goes in the form library. Local UI state stays in components. Only truly global client state (auth session, cart, feature flags) goes in a store like Redux Toolkit or Zustand.

Most "state management problems" come from putting server data in a global store and keeping it in sync by hand.

## 422: How do you improve Core Web Vitals in a React app?

For LCP, render the main content on the server, preload the hero image with high priority, and avoid client-side data waterfalls. For INP, keep event handlers small, split long tasks, use transitions for heavy updates, and reduce JavaScript with Server Components and code splitting. For CLS, set image and ad sizes and avoid inserting content above existing content.

Measure with real user data (CrUX, `web-vitals` library), not only Lighthouse.

## 423: How would you build a micro-frontend architecture, and when is it worth it?

Micro-frontends split a frontend into parts owned and deployed by separate teams. Options include Module Federation (runtime loading of remote bundles), separate apps per route behind a router or Next.js multi-zones, and web components.

They are worth it only for large orgs where many teams block each other on one frontend. The costs are duplicated dependencies, harder shared state, inconsistent UX and more complex builds. A well-organized monorepo with clear ownership is often enough.

## 424: How do you handle large lists in React?

Use virtualization (TanStack Virtual, react-window) so only visible rows are in the DOM. Paginate or use infinite scroll on the server side. Keep row components cheap and stable with proper keys. Move filtering and sorting of big data to the server or a web worker.

For tables with thousands of rows and complex features, a headless table library plus virtualization works well.

## 425: How do you test a React and Next.js app at different levels?

Unit test pure logic and hooks with Vitest or Jest. Test components with React Testing Library, focusing on what users see and do. Mock the network with MSW. Test full flows with Playwright against a running app, including auth and payments in test mode. Async Server Components are best covered by end-to-end tests.

Add visual regression and accessibility checks (axe) for shared components.

## 426: How does Partial Prerendering work with Cache Components in Next.js 16?

With Cache Components enabled, Next.js prerenders a static shell of each route at build time: everything that is cached or does not depend on the request. Parts that read request data (cookies, headers, uncached fetches) must be inside `Suspense`; their fallbacks are part of the shell, and the real content streams in at request time.

The user gets a fast static response from the CDN and the dynamic parts in the same request. If you access dynamic data outside `Suspense` without caching it, the build fails with an error telling you to fix it.

## 427: What are the main caching layers in Next.js and how do they interact?

There is the client router cache (pages and segments kept in the browser during navigation), the server-side cache for `"use cache"` functions and components, and the full route prerender stored as static output. The CDN may cache on top of that.

When you revalidate a tag, the server cache entries and prerendered routes that used it are marked stale. In a Server Action, `updateTag` and `refresh` also make sure the current user's router sees fresh data. Debugging stale data means checking each layer in turn.

## 428: How do you run Next.js on several instances with consistent caching?

By default, cached data and ISR output are stored on local disk and memory per instance, so instances can serve different versions. Configure a custom cache handler (for `"use cache"` and ISR) backed by Redis or another shared store, so all instances share entries and revalidation reaches them all.

Also make sure every instance uses the same build id and server actions encryption key (`NEXT_SERVER_ACTIONS_ENCRYPTION_KEY`), or actions fail after deploys.

## 429: How do you deal with version skew during Next.js deploys?

During a deploy, a user may have the old client JavaScript while the server is new. Server Action ids and chunk names change between builds, so old clients can call actions that no longer exist or fetch missing chunks.

Solutions: keep old static assets available on the CDN for a while, use a stable deployment id (`deploymentId` in `next.config`) so Next.js can detect skew and do a hard reload, and on Vercel use skew protection, which routes old clients to the old deployment.

## 430: How do you design authentication for a Next.js App Router app?

Use a library like Auth.js or Better Auth, or a hosted provider (Clerk, Auth0, Cognito). Store the session in an `HttpOnly`, `Secure`, `SameSite=Lax` cookie. In `proxy.ts`, only do optimistic checks (is there a session cookie?) and redirect. Do the real checks in a data access layer used by Server Components, Server Actions and Route Handlers, verifying the session and permissions for each resource.

Avoid doing auth only in layouts, because layouts do not re-render on every navigation.

## 431: How do you avoid data fetching waterfalls in the App Router?

Start independent requests at the same time with `Promise.all`, or start promises in a parent and pass them to children that read them with `use`. Use `Suspense` boundaries so slow parts stream separately. Preload data with a cached function called early in the tree.

Watch for nested layouts and pages that each await data in sequence; a trace or the Next.js dev tools show these chains.

## 432: When would you not choose Next.js?

When the app is a pure client-side dashboard behind a login with no SEO needs, a Vite single-page app is simpler and can be served from any static host. When you want minimal framework magic or full control over rendering, React Router in framework mode, TanStack Start or Astro (for content sites) may fit better.

Also consider team experience and hosting: Next.js features like ISR and caching need more setup outside Vercel.

## 433: How do you handle internationalization in Next.js App Router?

Use a `[locale]` dynamic segment for routes, detect the preferred locale in `proxy.ts` from the `Accept-Language` header or a cookie, and redirect. Load translation messages in Server Components so they are not shipped in full to the browser. Libraries like next-intl handle formatting, plurals and routing.

Generate static params for each locale, and set `hreflang` alternates in metadata for SEO.

## 434: How do you secure Server Actions against CSRF and abuse?

Server Actions only accept POST and Next.js compares the `Origin` header with the host, which blocks most CSRF. If you use proxies, set `serverActions.allowedOrigins`. Still, add rate limiting, auth checks, input validation and authorization inside every action.

Action ids are encrypted and unused actions are removed from the build, but this is not access control.

## 435: How do you observe and debug a Next.js app in production?

Add OpenTelemetry with the `instrumentation.ts` file and `@vercel/otel` or the OpenTelemetry Node SDK, so server rendering, fetches and database calls show up as traces. Use `onRequestError` in `instrumentation.ts` to report server errors to Sentry or similar. Use `instrumentation-client.ts` for client-side monitoring and web vitals.

Log with request ids and include the deployment id so you can tie issues to a release.

## 436: How does Immer work inside Redux Toolkit reducers?

Immer gives the reducer a draft, a Proxy of the current state. You mutate the draft, and Immer records the changes and produces a new immutable state, sharing all unchanged parts with the old one. That keeps equality checks cheap for selectors and React.

You can either mutate the draft or return a new value, not both. Immer adds some overhead, so for very hot reducers on huge arrays you may write plain immutable code.

## 437: How does RTK Query handle cache lifetimes and request deduplication?

Each unique endpoint plus arguments has one cache entry. If several components request it, only one request is sent and they share the result. When the last subscriber unmounts, the entry is kept for `keepUnusedDataFor` seconds (60 by default) and then removed.

You can refetch on mount, on focus, on reconnect, or on a polling interval. For optimistic updates, use `onQueryStarted` with `updateQueryData` and undo the patch if the request fails.

## 438: How do you do optimistic updates in RTK Query?

In the mutation's `onQueryStarted`, patch the cached query data right away, then wait for the result and undo if it fails.

```js
toggleTodo: build.mutation({
  query: ({ id, done }) => ({ url: `todos/${id}`, method: "PATCH", body: { done } }),
  async onQueryStarted({ id, done }, { dispatch, queryFulfilled }) {
    const patch = dispatch(
      api.util.updateQueryData("getTodos", undefined, (draft) => {
        const todo = draft.find((t) => t.id === id);
        if (todo) todo.done = done;
      }),
    );
    try {
      await queryFulfilled;
    } catch {
      patch.undo();
    }
  },
}),
```

## 439: How do you structure Redux Toolkit in a large codebase?

Use a feature folder layout: each feature has its slice, selectors, thunks or listeners, and RTK Query endpoints. Inject endpoints into one base API with `injectEndpoints` so features load only what they need. Lazy load slices with `combineSlices`. Export typed hooks (`useAppSelector`, `useAppDispatch`) using `.withTypes()`.

Keep components dumb about the store shape by using selectors, so you can change the shape later.

## 440: How do you debug performance issues caused by Redux?

Check if selectors return new objects or arrays on every call; that forces re-renders. Use memoized selectors, select small primitive values, and split components. Avoid storing derived data in state. Use the React Profiler and Redux DevTools to see which actions cause expensive renders.

RTK's dev-mode checks (immutability and serializability) can be slow on huge state; they only run in development.

## 441: How does the Tailwind v4 engine work and why is it faster?

The v4 engine (Oxide) has parts written in Rust. It scans source files for possible class names, generates only the CSS for classes it finds, and caches results so incremental builds are very fast. It uses Lightning CSS for vendor prefixes, nesting and modern syntax, so you do not need autoprefixer or postcss-import.

Because classes are found by text scanning, every class must appear as a full string somewhere in the source.

## 442: How do you share a Tailwind design system across several apps in a monorepo?

Put the theme (`@theme` tokens, custom utilities and variants) in a shared CSS file in a package, and import it in each app's CSS after `@import "tailwindcss"`. Use `@source` in each app to point at the shared UI package so its classes are generated.

```css
@import "tailwindcss";
@import "@acme/ui/theme.css";
@source "../../packages/ui/src";
```

Version the package and document tokens in Storybook.

## 443: How do you support several themes or white-label brands with Tailwind?

Define semantic tokens in `@theme` that point to CSS variables, then change those variables per brand or theme with a data attribute.

```css
@theme inline {
  --color-primary: var(--brand-primary);
}
[data-brand="acme"] {
  --brand-primary: oklch(0.6 0.2 250);
}
[data-brand="globex"] {
  --brand-primary: oklch(0.65 0.2 30);
}
```

Components use `bg-primary` and do not care which brand is active.

## 444: What are the trade-offs of Tailwind compared to CSS Modules or CSS-in-JS?

Tailwind gives fast development, a consistent design scale, small CSS output that does not grow with the app, and no runtime cost. The downsides are long class lists, a learning curve, and markup that mixes structure and style.

CSS Modules keep CSS separate and scoped, which some teams prefer. Runtime CSS-in-JS (like styled-components) has runtime cost and does not work well with Server Components; zero-runtime options exist but add build complexity.

## 445: How would you scale a Node.js API to handle 10x traffic?

First measure where time goes: event loop delay, database queries, external calls. Make the service stateless and add instances behind a load balancer with autoscaling. Add caching (CDN, Redis) for hot reads. Use connection pooling and read replicas for the database, and move heavy work to queues.

Then load test to find the next bottleneck, which is usually the database, not Node itself.

## 446: How do you profile CPU usage in a production Node.js service?

Use `--cpu-prof` or the inspector to capture a CPU profile and view it as a flame graph in Chrome DevTools. Tools like Clinic.js, `0x` or continuous profilers (Datadog, Pyroscope) let you profile under real load with low overhead.

Look for hot synchronous functions: JSON handling, regex, crypto, template rendering and logging are common culprits.

## 447: How does V8 garbage collection affect Node.js performance?

V8 splits the heap into a young generation (short-lived objects, collected often and fast) and an old generation (long-lived objects, collected less often with mark-sweep-compact). Long GC pauses happen with big heaps and many long-lived objects.

Reduce allocation in hot paths, avoid giant in-memory caches, and set `--max-old-space-size` to match the container memory limit, leaving room for non-heap memory, or the container gets OOMKilled before V8 collects.

## 448: How do you secure a Node.js app's dependency supply chain?

Commit the lockfile and use `npm ci`. Run `npm audit` or tools like Snyk or Socket in CI. Pin and review new dependencies, prefer well-maintained packages, and turn off install scripts where you can. Use Dependabot or Renovate for updates, with a cooldown so you do not install a version minutes after release.

Publish your own packages with npm trusted publishing and provenance, and generate an SBOM for each release.

## 449: How do you implement distributed tracing in Node.js services?

Use OpenTelemetry. Initialize the Node SDK with auto-instrumentations before your app loads, so HTTP, Express, database and Kafka clients create spans automatically. Trace context is passed in the `traceparent` header and in message headers for queues.

Export to a backend like Jaeger, Tempo, Honeycomb or Datadog. Include trace ids in logs so you can jump from a log line to the full trace.

## 450: How do you handle CPU-heavy tasks like PDF generation in a Node.js system?

Do not run them in the request thread. Put a job on a queue (BullMQ, SQS), process it in a separate worker service that can scale on its own, and notify the user when it is done (webhook, email, WebSocket, or polling). Inside the worker, use worker threads or sandboxed processors so one job does not block others.

For spiky volumes, Lambda or a container job service can be cheaper than always-on workers.

## 451: How do you build a real-time feature like live chat at scale with Node.js?

Use WebSockets (or Socket.IO) on a set of stateless Node instances behind a load balancer that supports WebSocket upgrades. Since users connect to different instances, use a shared pub/sub (Redis, or Kafka for durability) so a message published on one instance reaches sockets on all of them. Store messages in a database and use ids so clients can catch up after reconnecting.

Plan for connection limits per instance, heartbeats, reconnect with backoff, and graceful draining of connections during deploys.

## 452: How do you design a Node.js service to be twelve-factor compliant?

Keep config in the environment, treat backing services (databases, queues) as attached resources by URL, and keep processes stateless. Log to stdout as structured JSON. Start fast and shut down gracefully. Build once and promote the same image through environments. Run admin tasks like migrations as one-off processes with the same code.

This makes the service easy to run in containers, Kubernetes and serverless platforms.

## 453: How do you protect a Node.js API from abuse and denial of service?

Put a CDN or WAF in front (CloudFront with AWS WAF, Cloudflare) for volumetric attacks and bot rules. In the app, set body size limits, request timeouts, rate limits per user and per IP, and limits on pagination and query complexity. Avoid regexes with catastrophic backtracking on user input. Make expensive operations asynchronous and authenticated.

Monitor and autoscale, but cap autoscaling so an attack cannot create an unlimited bill.

## 454: How do you choose between Express, Fastify and NestJS for a new service?

Express is the most known and has the largest ecosystem, and Express 5 fixed async error handling. Fastify is faster, has built-in schema validation and serialization, and a good plugin system. NestJS adds structure, DI and many integrations on top of either.

For a small service, Fastify or Express is enough. For a large codebase with many developers, NestJS's structure pays off. Raw framework speed rarely matters as much as database access.

## 455: How do you design a modular monolith with NestJS?

Make each bounded context a Nest module with a clear public API (exported services or a facade) and keep its entities and repositories private. Modules talk through those APIs or through in-process events (`@nestjs/event-emitter` or CQRS events). Enforce boundaries with lint rules such as `eslint-plugin-boundaries` or dependency-cruiser.

Give each module its own database schema or table prefix, so it can later move to a separate service.

## 456: How does the CQRS module in NestJS work?

`@nestjs/cqrs` gives you a `CommandBus`, `QueryBus` and `EventBus`. You define command and query classes, and handlers with `@CommandHandler()` and `@QueryHandler()`. Aggregates can apply events, and sagas listen to events and dispatch new commands.

It runs in-process. To publish events to other services, bridge the event bus to Kafka or RabbitMQ, ideally through an outbox.

## 457: How do you handle circular dependencies in NestJS?

Nest can resolve them with `forwardRef(() => OtherModule)` and `@Inject(forwardRef(() => OtherService))`, but a cycle is usually a design smell. Fix the design instead: extract shared logic into a third module, use events so one side does not call the other directly, or merge modules that are really one concept.

## 458: How do you build a Kafka consumer in NestJS that is safe in production?

You can use Nest's Kafka transporter with `@EventPattern()`, or a native client wrapped in a provider for more control. Either way: commit offsets only after successful processing, make handlers idempotent, send failing messages to a retry topic and then a DLQ after a few attempts, and limit concurrency per partition.

Also handle graceful shutdown with `enableShutdownHooks()` so the consumer leaves the group cleanly and does not cause long rebalances.

## 459: How do you implement multi-tenancy in NestJS?

Resolve the tenant early (from the subdomain, a header or the JWT) in middleware or a guard, and store it in `AsyncLocalStorage` (for example with `nestjs-cls`). Repositories read the tenant from there and always add it to queries. For database-per-tenant, a provider picks the right connection from a pool keyed by tenant.

Avoid request-scoped providers for this, because they make the whole dependency chain request-scoped and slow.

## 460: How do you version and document a NestJS API?

Enable versioning with `app.enableVersioning({ type: VersioningType.URI })` and mark controllers or routes with `@Version('2')`. Use `@nestjs/swagger` to generate an OpenAPI spec from decorators and DTOs, and publish it. Generate typed clients for frontends from the spec.

Run a breaking change check on the OpenAPI spec in CI with tools like oasdiff.

## 461: How do you make NestJS start faster in serverless environments?

Keep the module graph small, lazy load rarely used modules with `LazyModuleLoader`, and cache the created app between invocations by creating it outside the handler. Use Fastify for lower overhead, avoid heavy work in `onModuleInit`, and bundle the app with a tool like esbuild to cut file system reads.

If cold starts still hurt, use provisioned concurrency or move to containers.

## 462: How would you design a serverless API on AWS for unpredictable traffic?

API Gateway (HTTP API) in front of Lambda functions, with DynamoDB on-demand as the database, so all parts scale with traffic and cost nothing when idle. Use Cognito or a JWT authorizer for auth, SQS to absorb bursts for async work, and EventBridge for events between parts. Set reserved concurrency and API throttling to protect downstream systems.

Watch for cold starts, Lambda concurrency limits per account, and DynamoDB hot partitions.

## 463: How do you design DynamoDB tables for an app with many access patterns?

List every access pattern first. Then design keys so each pattern is a single query: a partition key that groups related items and a sort key that orders them, for example `PK = USER#42` and `SK = ORDER#2026-11-30#123`. Use global secondary indexes for other patterns. Single-table design puts several entity types in one table to fetch related items together.

This is fast and cheap at scale, but hard to change later, so it suits stable, well-known access patterns.

## 464: How do you avoid hot partitions in DynamoDB?

Pick partition keys with many distinct values and even traffic. For very hot keys, add a suffix (write sharding), like `COUNTER#7`, spread writes across several keys, and sum them on read. Avoid keys like the current date that send all writes to one partition.

Adaptive capacity helps with uneven load, but a single partition still has throughput limits.

## 465: How do you design networking for a multi-account AWS setup?

Use AWS Organizations with separate accounts per environment and team, managed with Control Tower or similar. Connect VPCs through a Transit Gateway or share subnets with AWS RAM. Plan non-overlapping CIDR ranges from the start. Centralize egress through shared NAT or inspection VPCs, and use VPC endpoints and PrivateLink for AWS services and internal APIs so traffic stays private.

Use service control policies to block risky actions across all accounts.

## 466: How do you reduce NAT gateway costs?

NAT gateways charge per GB processed, which adds up when private services pull images or call AWS APIs. Add gateway VPC endpoints for S3 and DynamoDB (free), interface endpoints for ECR, CloudWatch, Secrets Manager and STS, and cache images in ECR in the same region. Check VPC Flow Logs to find the biggest talkers.

For non-production, one NAT gateway instead of one per AZ may be acceptable.

## 467: How do you choose between Aurora, RDS and DynamoDB?

Choose RDS PostgreSQL or MySQL for a standard relational workload at a lower cost. Choose Aurora for higher availability, faster failover, up to 15 low-lag read replicas, storage that grows automatically, and features like global databases. Choose DynamoDB for key-value access at very large scale with predictable latency and no servers to manage.

If you need flexible queries, joins and reports, a relational database is usually the right start.

## 468: How do you secure an AWS environment as a baseline?

Turn on CloudTrail in all regions, GuardDuty, Security Hub and AWS Config. Block public S3 access at the account level. Require MFA and SSO through IAM Identity Center, and avoid IAM users with access keys. Use least-privilege roles, permission boundaries and SCPs. Encrypt data at rest with KMS and in transit with TLS. Enforce IMDSv2 on EC2.

Review findings regularly and fix high-severity issues fast.

## 469: How do you design an event-driven pipeline on AWS with SNS, SQS and Lambda?

Publish events to an SNS topic (or EventBridge bus). Each consumer has its own SQS queue subscribed to the topic, with a DLQ. Lambda reads from each queue with batching and partial batch failure reporting, so one bad message does not retry the whole batch.

This fan-out pattern isolates consumers: a slow or broken consumer only affects its own queue.

## 470: How do you handle partial failures when Lambda processes SQS batches?

Enable `ReportBatchItemFailures` on the event source mapping, and return the ids of failed messages. Only those are retried; successful ones are deleted.

```js
export const handler = async (event) => {
  const batchItemFailures = [];
  for (const record of event.Records) {
    try {
      await processMessage(JSON.parse(record.body));
    } catch {
      batchItemFailures.push({ itemIdentifier: record.messageId });
    }
  }
  return { batchItemFailures };
};
```

Set `maxReceiveCount` on the queue's redrive policy so messages that keep failing go to the DLQ.

## 471: How do you deploy to ECS without downtime?

ECS rolling deployments replace tasks gradually and use ALB health checks. Set `minimumHealthyPercent` and `maximumPercent`, add a good health check endpoint, and tune the target group deregistration delay so in-flight requests finish. Turn on the deployment circuit breaker with rollback.

ECS also supports blue/green deployments natively, with traffic shifting and lifecycle hooks for tests before the switch.

## 472: How do you design for compliance like GDPR on AWS?

Know where personal data lives: tag and catalog it. Keep it in approved regions, encrypt it, and limit access with IAM and audit with CloudTrail. Support data subject rights: export and deletion across all stores, including backups, logs, search indexes and analytics, which often means designing deletion flows through events. Set retention policies with S3 lifecycle rules and TTLs.

Minimize what you collect, and avoid putting personal data in logs and prompts sent to third parties.

## 473: When would you use Kinesis instead of SQS or Kafka on AWS?

Kinesis Data Streams is a managed stream with ordered shards, replay within retention, and multiple consumers, similar to Kafka but simpler to run and fully serverless in on-demand mode. Use it for clickstreams, logs and IoT data on AWS when you do not need Kafka's ecosystem.

Use SQS for simple task queues, and Amazon MSK (managed Kafka) when you need Kafka compatibility, Kafka Connect or very high throughput.

## 474: How do you implement blue-green or canary releases on AWS?

For ECS and EC2, use ALB weighted target groups or CodeDeploy to shift traffic gradually from blue to green, with alarms that roll back automatically. For Lambda, use aliases with weighted routing between versions. For static sites, CloudFront continuous deployment can send a share of traffic to a staging distribution.

Always keep database changes backward compatible, because both versions run at the same time.

## 475: How do you use AWS Bedrock in an architecture?

Amazon Bedrock gives access to models, including Claude, through AWS APIs, with IAM auth, VPC endpoints, CloudWatch logs and AWS billing. It fits companies that want AI traffic to stay inside their AWS account setup and compliance controls. Anthropic's TypeScript SDK has Bedrock clients, so code looks almost the same as with the direct API.

Check which models and features are available in your region, since availability can differ from the direct Claude API.

## 476: How do you scale a PostgreSQL database for a growing app?

First optimize: indexes, query rewrites, connection pooling, and caching hot reads. Then scale reads with read replicas and route read-only queries to them (watching replica lag). Scale up the primary for writes. Partition very large tables by time or tenant with native partitioning, and archive old data.

When one primary is truly not enough, shard by tenant (with Citus or app-level routing), or move hot workloads to specialized stores.

## 477: How does PostgreSQL MVCC work and what is VACUUM for?

MVCC (multi-version concurrency control) keeps old row versions so readers do not block writers. An update writes a new row version and marks the old one as dead. VACUUM cleans up dead rows so the space can be reused, and autovacuum runs it automatically.

If autovacuum falls behind, tables and indexes bloat and queries slow down. Long-running transactions block cleanup, so keep transactions short.

## 478: What is table partitioning in PostgreSQL and when do you use it?

Partitioning splits one logical table into child tables by a key, usually a date range or a tenant hash. Queries that filter on the key only touch relevant partitions, and you can drop old data by dropping a partition instead of a slow `DELETE`.

Use it for very large tables like events, logs or time series. Prisma can query partitioned tables, but you create the partitions with SQL in migrations.

## 479: How do you implement row-level security in PostgreSQL for multi-tenancy?

Enable RLS on tables and create policies that compare `tenant_id` with a session setting.

```sql
ALTER TABLE invoices ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON invoices
  USING (tenant_id = current_setting('app.tenant_id')::uuid);
```

In each request's transaction, run `SET LOCAL app.tenant_id = '...'` (for example with a Prisma client extension wrapping queries in a transaction). Make sure the app role is not the table owner or a superuser, since those bypass RLS by default.

## 480: What are Prisma client extensions and how would you use them?

`$extends` lets you add custom methods to models, change query behavior, add computed fields to results, or add client-level methods. Examples: soft delete by rewriting `delete` into an update, automatic tenant filters, audit logging, or row-level security setup.

```js
const xprisma = prisma.$extends({
  query: {
    $allModels: {
      async findMany({ args, query }) {
        args.where = { ...args.where, deletedAt: null };
        return query(args);
      },
    },
  },
});
```

Extensions return a new client, so the base client stays unchanged.

## 481: What are the trade-offs of using Prisma at scale?

Pros: strong types, a clear schema, good migrations and fast development. Cons: complex queries (window functions, CTEs, advanced locking) need raw SQL or TypedSQL, and the generated queries are not always the most efficient. Large schemas mean large generated clients.

Prisma 7's TypeScript-based engine removed the native binary, which made bundles smaller, cold starts faster and edge deployment easier. Watch query logs and use raw SQL for the few hot queries that need it.

## 482: How do you handle schema migrations across many services that share a database?

Ideally, services do not share a database. If they must, give one service ownership of each table and its migrations, and have others access through views or that service's API. Use expand and contract so every change is backward compatible with all running versions. Coordinate in a shared migration repo with CI checks for dangerous operations (dropping columns, adding non-null columns without defaults, long locks).

## 483: How do you safely backfill data in a large table?

Never update millions of rows in one transaction; it locks rows, bloats the table and floods replication. Process in batches by primary key range, commit each batch, sleep between batches, and make the job resumable and idempotent. Monitor replica lag and database load, and slow down if needed.

Run it as a background job, not in a deploy migration.

## 484: How do you handle deadlocks in SQL databases?

A deadlock happens when two transactions each hold a lock the other needs. The database aborts one of them. Reduce them by touching rows in the same order everywhere (for example, sort ids before updating), keeping transactions short, using the right indexes so fewer rows are locked, and avoiding user interaction inside transactions.

Always retry transactions that fail with a deadlock or serialization error.

## 485: How do you choose between UUIDs and auto-increment ids?

Auto-increment integers are small and fast to index but reveal counts, are guessable, and are hard to generate outside the database or merge across shards. Random UUIDv4 values can be made anywhere but scatter inserts across the B-tree, which hurts write performance on large tables.

UUIDv7 is time-ordered, so it keeps inserts mostly sequential while still being globally unique. It is a good default for new distributed systems. PostgreSQL 18 has a built-in `uuidv7()` function.

## 486: How do you design a MongoDB schema for high write throughput?

Avoid unbounded arrays and documents that many writers update at once. Use the bucket pattern or time series collections for event data. Use `insertMany` with `ordered: false` for bulk writes. Choose a shard key that spreads writes, such as a hashed key, and keep indexes to what queries really need, because each index slows writes.

Use write concern `majority` where data matters, and accept lower durability only for data you can lose.

## 487: What are read and write concerns in MongoDB?

Write concern sets how many nodes must confirm a write: `w: 1` (primary only) or `w: "majority"`. Read concern sets what data a read may see: `local`, `majority` (data that will not be rolled back) or `linearizable`. Read preference sets which node serves reads: primary, secondary or nearest.

Reading from secondaries scales reads but can return stale data. Combine `majority` read and write concerns with causal sessions for read-your-writes.

## 488: How do you run MongoDB transactions efficiently and what are their limits?

Keep transactions short (they have a 60-second default limit) and touch few documents. Use `withTransaction`, which retries on transient errors. Transactions across shards cost more than single-shard ones. Heavy use of multi-document transactions is often a sign that the data model should embed more.

Remember that single-document operations are always atomic, which covers many cases on their own.

## 489: How do you migrate a MongoDB schema over time?

Store a `schemaVersion` field on documents. The app reads both old and new versions and upgrades documents lazily when it writes them. A background job updates remaining documents in batches. Once all are migrated, remove the old code path.

Tools like migrate-mongo help track scripted migrations for indexes and bulk changes.

## 490: How do you use MongoDB Atlas Vector Search in a RAG system?

Store chunks with their embeddings and metadata in a collection, create a vector search index on the embedding field, and query with the `$vectorSearch` aggregation stage, filtering by metadata like tenant or document type.

```js
await Chunk.aggregate([
  {
    $vectorSearch: {
      index: "chunks_vector",
      path: "embedding",
      queryVector,
      numCandidates: 200,
      limit: 10,
      filter: { tenantId },
    },
  },
  { $project: { text: 1, source: 1, score: { $meta: "vectorSearchScore" } } },
]);
```

It keeps vectors next to your operational data, so there is no separate system to sync.

## 491: How do you debug a slow MongoDB query?

Run `explain("executionStats")` and check `totalDocsExamined` against `nReturned`, and whether the plan uses `IXSCAN` or `COLLSCAN`. Look at the database profiler or Atlas Performance Advisor for slow queries and index suggestions. Fix it with a better compound index (following ESR), a projection to return fewer fields, or a changed query shape.

Watch for regex queries without anchors and `$or` without indexes on each branch.

## 492: When would you move from MongoDB to a relational database, or the other way around?

Move toward SQL when you keep adding references and `$lookup`s, need strict constraints, or run many cross-entity reports. Move toward MongoDB when data is naturally nested, schemas vary a lot between records, and you mostly read whole aggregates by id.

A migration is expensive, so first check if a part of the system could use a second store (for example, reporting in a warehouse) instead.

## 493: How do you protect a GraphQL API from expensive queries?

Limit query depth and breadth, and calculate a query cost from field weights and list sizes, rejecting queries over a budget. Require pagination arguments with maximums. Add timeouts and rate limits by cost, not by request count. In production, allow only persisted queries for first-party clients, and turn off introspection for public endpoints if the schema is private.

## 494: How does GraphQL federation plan queries, and what are the performance concerns?

The router parses the client's query, builds a query plan that fetches fields from each subgraph, and uses entity references (`__typename` plus key fields) to join data across subgraphs with `_entities` queries. Each step adds a network hop.

Concerns are sequential fetches across subgraphs, N+1 in entity resolvers (use DataLoader), and large payloads between router and subgraphs. Review query plans for heavy operations and design entity ownership to keep plans shallow.

## 495: How do you scale GraphQL subscriptions?

Subscription servers keep long-lived connections, so scale them separately from query servers. Use a shared pub/sub (Redis, Kafka, or a managed service) so events reach all instances. Filter events on the server so each client only gets what it needs and is allowed to see. Re-check authorization on each event, not only at subscribe time.

For very high fan-out, a managed real-time service or server-sent events may be simpler.

## 496: How would you migrate a REST API to GraphQL without breaking clients?

Put a GraphQL layer in front of the existing REST services, with resolvers calling REST endpoints (DataLoader to batch). Move clients screen by screen. Over time, resolvers can call the data layer directly instead of REST. Keep REST for webhooks, public partners and file uploads.

Track usage of old REST endpoints and retire them when traffic stops.

## 497: What are the security risks specific to GraphQL?

Introspection can expose the full schema, batching and aliases can bypass rate limits (for example, 1,000 login attempts in one request), deeply nested queries can cause denial of service, and field-level authorization gaps can leak data through nested types. Error messages can expose internals.

Defend with query cost limits, alias and batch limits, auth checks per field or type, persisted queries, and generic production errors.

## 498: How do you handle file uploads in a GraphQL architecture?

Avoid multipart uploads through GraphQL; they complicate gateways and caching and have CSRF concerns. Instead, use a mutation that returns a presigned S3 upload URL, let the client upload directly, then call a second mutation to confirm and attach the file. This keeps large binaries off the GraphQL server.

## 499: How do you monitor a GraphQL API?

HTTP status codes are not enough, because errors often come back with 200. Track metrics per operation name: latency, error rate and request count. Trace resolvers to find slow fields and N+1 patterns. Record which fields clients use, so you know when deprecated fields can be removed.

Require clients to name operations, and reject anonymous ones in production.

## 500: How do you design a Redis setup for high availability?

For a single primary with replicas, use Redis Sentinel or a managed service like ElastiCache or MemoryDB with Multi-AZ automatic failover. For more data or throughput than one node can handle, use Redis Cluster with replicas for each shard. Clients must support the chosen mode and reconnect after failover.

Remember that replication is asynchronous, so a failover can lose the latest writes. MemoryDB offers a durable transaction log if Redis is your primary data store.

## 501: How do you implement a distributed lock with Redis and what are its limits?

The basic pattern is `SET lock:resource <random-token> NX PX 30000`. Only the holder of the token may release it, which you check in a Lua script so the check and delete are atomic.

```js
const token = crypto.randomUUID();
const ok = await redis.set("lock:invoice:42", token, { NX: true, PX: 30000 });
if (!ok) throw new Error("Busy");
try {
  await generateInvoice(42);
} finally {
  await redis.eval(
    "if redis.call('get', KEYS[1]) == ARGV[1] then return redis.call('del', KEYS[1]) end return 0",
    { keys: ["lock:invoice:42"], arguments: [token] },
  );
}
```

A lock can expire while the holder is still working (GC pause, slow network), so two workers may run at once. For correctness-critical work, also use fencing tokens or a database constraint.

## 502: When would you use Lua scripts or functions in Redis?

Use them when several commands must run atomically and depend on each other's results, like "check the counter, then increment and set expiry", or "move a job between lists". The script runs on the server without other commands in between, and saves round trips.

Keep scripts short, because Redis is single-threaded for commands and a slow script blocks everyone. In a cluster, all keys used by a script must be in the same hash slot.

## 503: How do you size and tune Redis memory?

Estimate key count times average key and value size, plus overhead (often 30 to 50% extra). Set `maxmemory` below the instance memory to leave room for forks during persistence and replication buffers. Use compact encodings: small hashes and sets use memory-efficient formats up to configured limits, so storing many small hashes can be cheaper than many string keys.

Monitor `used_memory`, fragmentation ratio, evictions and keyspace hit rate.

## 504: How do you use Redis as a vector store or for semantic caching?

Redis Stack and recent Redis versions support vector fields in the Query Engine (and Redis 8 adds vector sets). You can store embeddings in hashes or JSON documents with an HNSW index and run KNN queries with filters.

A semantic cache stores LLM answers with the embedding of the question. A new question with a close enough embedding gets the cached answer, saving model cost. Set a strict similarity threshold and scope the cache per tenant and per prompt version to avoid wrong answers.

## 505: What problems happen when you use Redis as a primary database?

Data lives in memory, so it is expensive for large datasets. Persistence and replication are asynchronous by default, so crashes or failovers can lose recent writes. There are no secondary indexes or joins without extra modules, and querying by anything other than the key needs careful design.

It can work for specific data (sessions, counters, leaderboards), or with MemoryDB for durability, but most systems keep the source of truth in a database and use Redis as a fast layer.

## 506: How do you handle Redis failover in Node.js clients?

Use a client that understands your topology: `ioredis` and `node-redis` support Sentinel and Cluster. Set reconnect strategies with backoff, command timeouts and an offline queue limit, so requests fail fast instead of piling up while Redis is down.

Design the app to degrade when the cache is unavailable: fall back to the database with limits, instead of crashing. For BullMQ workers, set `maxRetriesPerRequest: null` so blocking commands keep retrying.

## 507: How do you design a leaderboard for millions of players?

Use a sorted set per leaderboard with `ZADD` for score updates (`GT` option to only keep higher scores), `ZREVRANGE` for the top N, and `ZREVRANK` for a player's position. For time-based boards (daily, weekly), use separate keys with TTLs. Store player details in hashes and fetch them with pipelining.

For huge boards, shard by region or league, and show approximate ranks for players far from the top.

## 508: How does Kafka guarantee durability and what settings control it?

A write is durable when it is replicated to the in-sync replicas (ISR). The producer setting `acks=all` waits for all ISR members, and the topic or broker setting `min.insync.replicas=2` (with replication factor 3) makes writes fail if fewer than two replicas are in sync. `unclean.leader.election.enable=false` stops an out-of-date replica from becoming leader and losing data.

This setup survives one broker failure without data loss, at a small latency cost.

## 509: How do Kafka transactions and exactly-once processing work?

A transactional producer has a `transactional.id`. It can write to several partitions and commit consumer offsets in one atomic transaction. Consumers with `isolation.level=read_committed` only see committed records. This gives exactly-once for read-process-write flows inside Kafka, as used by Kafka Streams.

It does not cover side effects outside Kafka, like database writes or emails; those still need idempotency or the outbox pattern.

## 510: How do you design Kafka topics for an event-driven platform?

Name topics by domain and event type with a convention, like `orders.order-events.v1`. Decide between one topic per event type and one topic per entity with several event types; the second keeps per-entity order. Choose keys for ordering, partition counts for future throughput, retention by use (days for events, compaction for state), and schemas in a registry with compatibility rules.

Document ownership: each topic has one owning team that controls its schema.

## 511: How do you handle poison messages in Kafka consumers?

A poison message always fails processing and blocks its partition, since the consumer cannot move past it. Catch errors per message, retry a few times in memory or via retry topics with increasing delays (`orders.retry.1m`, `orders.retry.10m`), then send it to a DLQ topic with error details in headers, and commit the offset to move on.

Alert on DLQ volume and have a tool to inspect and replay messages after a fix.

## 512: How do you replay events from Kafka safely?

Create a new consumer group or reset offsets for an existing one to a timestamp with `kafka-consumer-groups --reset-offsets --to-datetime`. Make sure consumers are idempotent, because replay reprocesses events. Point side effects that must not repeat (emails, payments) at a no-op mode during replay, or replay into a new read model and switch over when it is caught up.

Replay only works for data still within retention, so set retention with this in mind.

## 513: What are share groups (Queues for Kafka)?

Share groups, added in the Kafka 4.x line through KIP-932, let several consumers read from the same partition, with each record acknowledged on its own, like a traditional queue. Consumers can be more than partitions, and failed records can be redelivered without blocking others.

This makes Kafka usable for task-queue workloads that used to need RabbitMQ or SQS. Check your Kafka version and client support before relying on it.

## 514: How do you do stream processing on Kafka?

For joins, aggregations and windows over streams, use a stream processing engine: Kafka Streams (Java library), Apache Flink, or ksqlDB. They manage state stores, fault tolerance and exactly-once processing. In Node.js there is no mature equivalent, so Node services usually do simple stateless processing and leave complex streaming to Flink or a managed service.

Typical uses: real-time fraud checks, running totals, joining orders with payments, and building materialized views.

## 515: How do you migrate or upgrade a Kafka cluster with no downtime?

Do rolling upgrades one broker at a time, waiting for under-replicated partitions to return to zero before moving on. For moving to a new cluster, use MirrorMaker 2 or cluster linking to copy topics and consumer offsets, move consumers first, then producers, and verify lag and data.

Kafka 4.0 removed ZooKeeper, so clusters still on ZooKeeper must migrate to KRaft on a 3.x bridge version before upgrading to 4.x.

## 516: How do you size a Kafka cluster?

Start from peak write throughput and retention. Storage per broker is roughly write rate times retention times replication factor, divided by broker count, plus headroom. Network must handle producer writes, replication traffic and every consumer group's reads. Then check partition counts per broker and disk throughput.

Managed options like Amazon MSK, MSK Serverless and Confluent Cloud move much of this work to the provider.

## 517: How do you implement the outbox pattern with PostgreSQL and Kafka in Node.js?

```js
await prisma.$transaction(async (tx) => {
  const order = await tx.order.create({ data: orderData });
  await tx.outbox.create({
    data: {
      aggregateId: order.id,
      type: "order.placed.v1",
      payload: { orderId: order.id, total: order.total },
    },
  });
});
```

A relay reads unsent rows in order (`SELECT ... FOR UPDATE SKIP LOCKED` so several relays can run), publishes them with the aggregate id as key, and marks them sent. Debezium can replace the relay by reading the WAL. Consumers dedupe by event id.

## 518: How do you design a saga for order processing with compensation?

Steps: create order (pending), reserve stock, charge payment, schedule shipping, mark order confirmed. Each step has a compensation: release stock, refund payment, cancel shipment, cancel order. An orchestrator (a state machine stored in the database, Step Functions or Temporal) calls each step and runs compensations in reverse order when a step fails.

Make every step and compensation idempotent, store saga state durably, and handle timeouts as failures. Some steps cannot be undone (an email sent), so order steps so that those come last.

## 519: How do you evolve event schemas without breaking consumers?

Prefer backward-compatible changes: add optional fields, never remove or rename fields in place, never change a field's meaning or type. Enforce rules with a schema registry. For breaking changes, publish a new version (`order.placed.v2`) alongside the old one until all consumers move, or use an upcaster that converts old events when reading.

Consumers should ignore unknown fields.

## 520: How do you trace a request across asynchronous services?

Pass a correlation id and the W3C trace context (`traceparent`) in message headers, and have consumers continue the trace from them. OpenTelemetry instrumentations for Kafka, RabbitMQ and SQS do this. Use span links when one message triggers work much later or when a batch combines many messages.

Log the correlation id everywhere so you can search all logs for one business transaction.

## 521: How do you test an event-driven system?

Unit test handlers with sample events. Use contract tests (Pact supports message contracts) to check that producers and consumers agree on event shapes. Run integration tests with real brokers in Testcontainers. In staging, run end-to-end flows and check final states, with timeouts that allow eventual consistency.

Also test failure cases: duplicate events, out-of-order events, slow consumers and broker restarts.

## 522: How do you handle the "dual write" problem without an outbox?

Options: change data capture from the database log (Debezium) so the database is the only write and events come from it; listen-to-yourself, where the service publishes the event first and updates its own database when it consumes that event; or event sourcing, where the event store is the database.

Each has trade-offs, but writing to the database and the broker separately and hoping both succeed is not safe.

## 523: When is event-driven architecture the wrong choice?

When the flow needs an immediate answer (checking a password, showing a price), when the team is small and the system is simple, or when strong consistency across steps is required and eventual consistency would confuse users. It also hurts when there is no investment in tracing, schema management and DLQ handling.

A modular monolith with direct calls and a few async jobs is often a better start.

## 524: How do you build read models (projections) from events?

A projector consumes events and updates a view designed for one query, like an `order_summaries` table or a search index. It stores the last processed position (offset or event id) in the same transaction as the update, so it can resume after a crash without double-applying.

To change a projection, build a new one from the start of the event history in parallel, then switch readers when it is caught up.

## 525: How does a RabbitMQ quorum queue handle failures and what are the trade-offs?

A quorum queue has a leader and followers on different nodes, using Raft. A publish is confirmed only after a majority stores it. If the leader node fails, a follower with all confirmed data becomes leader. With 3 replicas it survives 1 node failure; with 5 it survives 2.

Trade-offs: higher latency and disk use than non-replicated classic queues, and some classic features (like exclusive queues) are not supported. Use them for data that matters.

## 526: How do you design RabbitMQ topology for a microservices system?

Each service publishes events to its own topic exchange (`orders.events`) with routing keys like `order.placed`. Each consuming service declares its own queue bound to the patterns it needs, with a DLX and retry queues. Commands go to a direct exchange and a queue owned by the target service.

Declare topology in code or definitions files under version control, and apply policies (TTL, delivery limits, queue type) by name patterns.

## 527: How do you run RabbitMQ in production safely?

Run a cluster of at least three nodes across AZs with quorum queues. Set memory and disk alarms, monitor queue depths, unacked messages, connection churn and publish rates with Prometheus. Use TLS, separate vhosts and users per app with limited permissions. Avoid very long queues; they mean consumers cannot keep up.

Amazon MQ or CloudAMQP reduce the operations work.

## 528: How do you handle very large message backlogs in RabbitMQ?

Long queues use memory and disk and slow the broker. Scale out consumers, increase prefetch, and batch work where possible. Use queue length limits with overflow to a DLX to protect the broker, and apply backpressure upstream. For workloads with large backlogs or replay needs, consider streams or Kafka.

Investigate why consumers are slow: often it is a slow downstream API or database.

## 529: How do you implement request/reply over RabbitMQ?

The client publishes a message with a `replyTo` queue (often the direct reply-to pseudo-queue `amq.rabbitmq.reply-to`) and a `correlationId`. The server processes it and publishes the response to that queue with the same `correlationId`. The client matches replies by id and applies a timeout.

It works, but if you need request/reply most of the time, HTTP or gRPC is usually simpler.

## 530: How do you handle message priority in RabbitMQ?

Classic queues can be declared with `x-max-priority`, and messages carry a `priority` value. Quorum queues support two priority levels (normal and high). Priorities only help when there is a backlog, and a low prefetch is needed for them to take effect.

A common alternative is separate queues per priority, with more consumers on the high-priority queue.

## 531: How would you design a billing system on top of Stripe for a SaaS product?

Map your plans to Stripe Products and Prices, create a Stripe Customer per account, and use Checkout or the Payment Element for signup. Keep a local `subscriptions` table updated from webhooks, and derive feature access (entitlements) from it. Use Stripe's Entitlements API or your own feature map. For usage-based pricing, send usage to Stripe Billing meters.

Handle trials, upgrades with proration, dunning (failed payment retries and emails), cancellations at period end, taxes with Stripe Tax, and invoices for enterprise customers.

## 532: How do you design a webhook processing pipeline for Stripe that never loses events?

The endpoint only verifies the signature, stores the raw event (or its id) in a table with a unique constraint on `event.id`, enqueues a job, and returns 200. Workers process events idempotently, fetching the latest object from Stripe if order matters. Failed jobs retry with backoff and land in a DLQ for review.

Run a daily job that lists recent events from the Stripe API and processes any you missed, because webhooks can fail for days if your endpoint is broken. Stripe also retries failed deliveries for up to three days.

## 533: How do you handle usage-based billing with Stripe?

Create a billing meter and a metered Price. Your app sends meter events (customer, value, timestamp, and an identifier for deduplication) as usage happens, or in batches. Stripe sums them per period and adds them to the invoice.

Keep your own usage records as the source of truth, send events through a queue with retries, and reconcile totals with Stripe before invoices finalize. Show customers their current usage in your app so invoices are not a surprise.

## 534: How do you handle refunds, disputes and failed payments in a Stripe integration?

Refunds: create them through the API with an idempotency key, and update your order on `charge.refunded` or `refund.updated` webhooks. Disputes: listen for `charge.dispute.created`, freeze related access if needed, and submit evidence through the API or Dashboard. Failed subscription payments: Stripe Smart Retries and dunning emails handle retries; on `invoice.payment_failed` notify the user, and on final failure downgrade access.

Keep an audit trail for finance and support.

## 535: How do you keep PCI DSS scope small with Stripe?

Never let raw card data touch your servers. Use Stripe Checkout, Payment Links or Stripe Elements, which collect card details in iframes hosted by Stripe. Then you usually qualify for the simplest self-assessment (SAQ A). Serve your pages over HTTPS, protect your Stripe keys, use restricted API keys with minimal permissions per service, and control which scripts run on payment pages.

## 536: How do you build a marketplace payment flow with Stripe Connect?

Onboard sellers as connected accounts (Stripe-hosted onboarding handles identity checks). For a purchase, create a PaymentIntent on the platform with `transfer_data.destination` and an `application_fee_amount`, or use separate charges and transfers when one payment is split among several sellers. Handle payouts, refunds (with or without reversing transfers and fees), and disputes, which can debit the platform.

Listen to Connect webhooks (`account.updated`) to know when sellers can receive payouts.

## 537: How do you handle Stripe API version upgrades?

Your account has a default API version, and each request can set `apiVersion`, and recent SDK versions pin the version they were built for. Webhook endpoints also have a version that sets the event payload shape. Upgrade by reading the changelog, testing in a sandbox with the new version, then creating a new webhook endpoint with the new version and running both while you switch.

Pin versions explicitly so an SDK upgrade does not change behavior without you noticing.

## 538: How do you design a reliable checkout flow that avoids double charges?

Create the order and PaymentIntent once per checkout attempt, keyed by an idempotency key tied to the order. Disable the pay button while confirming. Confirm on the client, then rely on the `payment_intent.succeeded` webhook to mark the order paid. If the user reloads, reuse the existing PaymentIntent for the order instead of creating a new one.

Reconcile orders stuck in `pending` by checking the PaymentIntent status in a background job.

## 539: How does BullMQ guarantee that a job is processed by only one worker?

When a worker takes a job, a Lua script atomically moves it from waiting to active and sets a lock key with a token and expiry. The worker renews the lock while it runs. Only the worker with the right token can complete or fail the job. If the lock expires, the stalled job checker moves the job back to waiting.

So delivery is at-least-once: a job can run twice if a worker loses its lock, and processors should be idempotent.

## 540: How do you scale BullMQ to high job volumes?

Run many worker processes, each with suitable concurrency, and scale them on queue depth (for example with KEDA). Keep job payloads small and remove completed jobs. Split very different workloads into separate queues so slow jobs do not block fast ones. Use a dedicated Redis for queues with `noeviction`, and consider Redis Cluster with hash-tagged queue prefixes (`{emails}`) if one Redis is not enough.

Use `addBulk` to add many jobs in one round trip.

## 541: What are sandboxed processors in BullMQ and when do you use them?

A sandboxed processor runs the job code in a separate child process or worker thread instead of the worker's main thread. You pass a file path instead of a function.

```js
new Worker("pdf", new URL("./pdf-processor.js", import.meta.url), {
  connection,
  concurrency: 4,
  useWorkerThreads: true,
});
```

Use them for CPU-heavy jobs, or for code that might crash or leak memory, so it does not block lock renewal or bring down the main process.

## 542: How do you build a reliable scheduled job system with BullMQ across many instances?

Use Job Schedulers (`upsertJobScheduler`) instead of `setInterval` or node-cron in each instance. The scheduler is stored in Redis, so only one job is created per tick no matter how many app instances start. Workers on any instance process it. Give each scheduler a stable id and update it at startup, so changes to the pattern are applied.

Make the job idempotent in case a tick is processed twice after a failure.

## 543: When would you choose BullMQ over SQS, RabbitMQ or Kafka?

BullMQ fits Node.js apps that already use Redis and need rich job features: delays, priorities, rate limits, retries with backoff, scheduling, parent-child flows and a UI, with very little setup. SQS fits AWS-native systems that want no infrastructure to run. RabbitMQ fits polyglot systems with complex routing. Kafka fits event streams with replay and many consumers.

BullMQ's durability depends on Redis persistence and failover, which is weaker than Kafka or quorum queues.

## 544: How do you handle long-running jobs in BullMQ?

Report progress with `job.updateProgress()` and make sure the event loop is not blocked, so the lock keeps being renewed (or use a sandboxed processor). Split very long work into steps, using flows or by saving a checkpoint in job data with `job.updateData()`, so a restart continues instead of starting over. Set a sensible lock duration, and handle `SIGTERM` by calling `worker.close()` to finish or release active jobs during deploys.

## 545: How do container isolation and security work at the kernel level?

Containers are normal processes isolated with Linux namespaces (process ids, network, mount, users, hostname) and limited with cgroups (CPU, memory, I/O). Seccomp profiles block dangerous system calls, and capabilities split root powers so containers can drop the ones they do not need.

Because the kernel is shared, a kernel bug can lead to escape. For untrusted code, use stronger isolation like gVisor, Kata Containers or Firecracker microVMs (which Lambda and Fargate use).

## 546: How do you harden containers for production?

Run as a non-root user, use a read-only root file system, drop all Linux capabilities and add back only what is needed, and disallow privilege escalation. Use minimal or distroless images, scan them, and sign them (for example with Cosign) so the cluster only runs verified images. Never mount the Docker socket into app containers.

In Kubernetes, enforce these with the Pod Security Standards `restricted` profile.

## 547: How do you make Docker builds fast in CI for a monorepo?

Use BuildKit with a remote cache (registry or GitHub Actions cache). Order layers so dependency installs are cached. Use `turbo prune` or a similar tool to create a minimal build context with only the packages the app needs. Build only the apps affected by the change, and build several images in parallel with `docker buildx bake`.

Cache mounts (`RUN --mount=type=cache,target=/root/.npm npm ci`) speed up installs inside the build.

## 548: How do you handle signals and PID 1 issues in Node.js containers?

PID 1 in Linux does not get default signal handlers, so a Node process started through `npm start` or a shell may not receive `SIGTERM`, and Docker will kill it after the timeout. Start Node directly with the exec form `CMD ["node", "server.js"]`, handle `SIGTERM` in code, and use `docker run --init` or tini if child processes need reaping.

Avoid `npm start` as the container command for this reason.

## 549: What is an SBOM and image provenance, and why do they matter?

An SBOM (software bill of materials) lists every package in an image. Provenance is a signed record of how and where the image was built (source repo, commit, workflow). BuildKit can create both with `--sbom` and `--provenance`, and GitHub has artifact attestations.

They help you quickly find which images are affected by a new vulnerability, and prove that an image came from your CI and was not tampered with.

## 550: When would you not use containers?

For simple event handlers with spiky traffic, serverless functions may be cheaper and simpler. For static sites, a CDN is enough. For some heavy stateful systems (large databases), managed services beat running them in containers. For tiny teams, a PaaS like Render, Fly.io or Vercel hides most container work.

Containers are a tool, not a goal; pick based on operations cost and team skills.

## 551: How do you secure GitHub Actions workflows against supply chain attacks?

Pin third-party actions to a full commit SHA, not a tag, because tags can be moved. Set minimal `permissions` at the top of every workflow. Never run untrusted pull request code with secrets: be very careful with `pull_request_target` and `workflow_run`, and never check out and run the PR's code in them. Do not put `${{ github.event.* }}` values like PR titles directly into `run:` scripts, because they allow script injection; pass them through environment variables.

Use OIDC instead of long-lived cloud keys, and tools like zizmor or OpenSSF Scorecard to find risky patterns.

## 552: How do you design a CI/CD pipeline for a monorepo with many services?

Detect which projects changed (Turborepo, Nx, or path filters), then run lint, type checks, tests and builds only for those and their dependents, with remote caching. Build one image per changed service, tag it with the commit SHA, and push it. Deploy through a GitOps repo or a reusable deploy workflow per service, with environments and approvals for production.

Keep total PR feedback time low (under about 10 minutes) by parallelizing jobs and caching aggressively.

## 553: How do you implement progressive delivery from GitHub Actions?

The workflow builds and pushes an image, then updates the deployment target: a GitOps repo watched by Argo CD with Argo Rollouts, an ECS blue/green deployment, or a Lambda alias. The rollout sends a small share of traffic to the new version, checks metrics (error rate, latency) automatically, and promotes or rolls back.

Feature flags (LaunchDarkly, Unleash, OpenFeature) let you separate deploy from release and turn features off without a redeploy.

## 554: How do you run self-hosted GitHub runners securely and at scale?

Use ephemeral runners that handle one job and are destroyed, so jobs cannot leave anything behind for the next one. Actions Runner Controller (ARC) on Kubernetes scales runner pods based on queued jobs. Never use self-hosted runners for public repos, where anyone can open a PR. Put runners in a network segment with only the access they need, and give them cloud access through OIDC roles per repo.

## 555: How do you enforce standards across many repos' workflows?

Provide reusable workflows and composite actions in a central repo, versioned with tags. Use organization rulesets to require status checks from these workflows, and required workflows where available. Restrict which actions can be used in organization settings (only GitHub, verified creators and an allow list). Use Dependabot to keep action versions updated.

## 556: How do you produce verifiable build artifacts in GitHub Actions?

Use `actions/attest-build-provenance` to create a signed SLSA provenance attestation for binaries and images, using the workflow's OIDC identity. Consumers verify with `gh attestation verify`. Generate SBOMs and attest them too. In Kubernetes, use an admission policy (Kyverno, Sigstore policy-controller) to only allow images with valid attestations from your org's workflows.

## 557: How does the Kubernetes control plane work?

The API server is the front door: every change goes through it and is stored in etcd. The scheduler assigns new Pods to nodes based on resources, affinity and taints. Controllers (in the controller manager) watch objects and work to make the real state match the desired state, for example creating Pods for a ReplicaSet. On each node, the kubelet starts containers through the container runtime and reports status, and kube-proxy or a CNI plugin handles service networking.

Everything is a reconciliation loop, which is why Kubernetes heals itself.

## 558: How do you design a multi-tenant Kubernetes cluster?

For soft multi-tenancy (teams in one company), use a namespace per team or app, RBAC limiting each team to its namespaces, resource quotas and limit ranges, network policies that deny traffic by default, and Pod Security Standards. Use policy engines like Kyverno or OPA Gatekeeper for rules like "images only from our registry".

For hard multi-tenancy (untrusted customers), use separate clusters, virtual clusters (vcluster), or sandboxed runtimes, because the shared kernel and control plane are risky.

## 559: How do network policies work in Kubernetes?

NetworkPolicy objects select Pods by labels and define allowed ingress and egress traffic by Pod labels, namespaces, IP blocks and ports. Once a Pod is selected by any policy, all other traffic in that direction is denied. They only work if the CNI plugin supports them (Calico, Cilium and others do).

Start with a default deny policy per namespace and add explicit allows. Cilium adds L7 and DNS-aware policies.

## 560: How do you autoscale nodes in Kubernetes, and what is Karpenter?

The Cluster Autoscaler adds nodes from predefined node groups when Pods cannot be scheduled and removes underused nodes. Karpenter, common on EKS, watches pending Pods and launches the best-fitting instance type directly, mixing on-demand and Spot, and consolidates workloads onto fewer nodes to save cost.

Both rely on accurate Pod resource requests. PDBs and proper shutdown handling keep consolidation from causing outages.

## 561: How do you debug a Pod stuck in CrashLoopBackOff?

Run `kubectl describe pod` to see events and the last exit code, and `kubectl logs <pod> --previous` to see the logs of the crashed container. Common causes: missing env vars or secrets, failing config validation, OOMKilled (exit code 137, raise memory or fix the leak), wrong command, or a liveness probe that kills a slow-starting app (add a startup probe).

`kubectl debug` can start an ephemeral debug container in the Pod to inspect it.

## 562: How do you manage secrets in Kubernetes securely?

Enable encryption at rest for Secrets in etcd (using a KMS provider), limit `get` and `list` on Secrets with RBAC, and avoid putting secrets in Git in plain form. Use External Secrets Operator to sync from AWS Secrets Manager or Vault, or Sealed Secrets / SOPS for encrypted secrets in Git. On EKS, use EKS Pod Identity or IRSA so Pods get AWS access without static keys.

Mount secrets as files rather than env vars when possible, since env vars leak into crash dumps and child processes more easily.

## 563: What are native sidecar containers in Kubernetes?

Native sidecars are init containers with `restartPolicy: Always`. They start before the main containers, keep running alongside them, and stop after them. This fixed old problems where sidecars (log shippers, service mesh proxies) were not ready at startup or kept Jobs from finishing.

The feature is stable since Kubernetes 1.33.

## 564: When should you use a service mesh?

A service mesh (Istio, Linkerd, Cilium) adds mutual TLS between services, retries, timeouts, traffic splitting and detailed metrics without changing app code. It helps when you have many services, need zero-trust networking or fine traffic control for canaries.

It adds operational complexity and some latency. For a handful of services, libraries, an API gateway and Gateway API features are often enough. Sidecar-less modes (Istio ambient) lower the overhead.

## 565: How do you structure Terraform for a large organization?

Split state by blast radius and ownership: separate stacks for org-level setup, networking, shared data stores and each service, per environment. Share logic through versioned modules in a private registry. Pass values between stacks with remote state outputs or, better, SSM parameters or data sources, to avoid tight coupling.

Keep stacks small enough that `plan` is fast and readable, and give each team ownership of its own stacks.

## 566: How do you handle drift in Terraform?

Drift is when real resources differ from the state, usually because someone changed them in the console. Detect it with scheduled `terraform plan -refresh-only` or drift detection in HCP Terraform or Spacelift, and alert. Then either update the code to match (if the change was intended) or apply to revert it.

Prevent drift by removing write access to production consoles for humans and making Terraform the only path for changes.

## 567: How do you test Terraform code?

Use `terraform validate` and `fmt`, TFLint for provider-specific mistakes, and policy checks (Checkov, Trivy, OPA/Conftest) for security rules. Use the built-in `terraform test` framework with `.tftest.hcl` files to run plans or real applies against a sandbox account and assert on outputs. `check` blocks validate conditions after apply, and variable `validation` blocks catch bad inputs early.

Terratest (Go) is an option for more complex end-to-end tests.

## 568: How do you refactor Terraform safely?

Use `moved` blocks for renames and moving resources into modules, `removed` blocks to stop managing resources without deleting them, and `import` blocks to adopt existing resources. Always review the plan and confirm it shows no destroys you did not expect. Make small changes in separate PRs.

For resources that must never be destroyed, add `lifecycle { prevent_destroy = true }`.

## 569: How do you manage provider and module versions in Terraform?

Pin provider versions with constraints like `~> 6.0` and commit `.terraform.lock.hcl` so everyone uses the same exact provider builds. Pin modules to tags or exact versions. Update with Renovate or Dependabot, reading changelogs for major versions, and test in non-production stacks first.

Avoid unpinned modules from Git branches; they can change under you.

## 570: Terraform, OpenTofu, Pulumi or CDK: how do you choose?

Terraform has the largest ecosystem and is a safe default, but it uses the BSL license. OpenTofu is the open source fork with the same language and some extra features like state encryption. Pulumi and AWS CDK let you write infrastructure in TypeScript, which helps when infra needs real logic or when the team prefers one language; CDK is AWS-focused and synthesizes CloudFormation.

Choose based on team skills, cloud mix and licensing needs. Consistency across the org matters more than the tool.

## 571: How would you design a production RAG system for company documents?

Ingestion: load documents from sources (Confluence, Drive, S3), extract text, chunk by structure, add context to chunks, create embeddings, and store them with metadata including access permissions. Keep it updated with change events or scheduled syncs.

Query: rewrite the user question if needed, run hybrid search filtered by the user's permissions, rerank, and send the top chunks to the model with instructions to answer only from them and cite sources. Evaluate retrieval (recall of the right chunks) and answers separately, and log questions with no good answer to improve content.

## 572: How do you enforce document permissions in RAG?

Store each chunk's access rules (user ids, groups, tenant) as metadata, synced from the source system. At query time, filter the vector search by the current user's identities before ranking, so the model never sees chunks the user cannot access. Never rely on the prompt to hide data.

Permission changes in the source must reach the index quickly, so sync them as events, and test with users who have different access.

## 573: How do you design an AI agent that takes actions safely?

Give the agent narrow, well-described tools with strict input schemas, and run them with the user's permissions, not a super user. Classify tools by risk: read-only tools run freely, write actions need confirmation, and dangerous ones (payments, deletes, emails to customers) need human approval. Log every tool call, set step and cost budgets, and run code in a sandbox.

Treat everything the agent reads (web pages, emails, documents) as untrusted, since it may contain prompt injection.

## 574: How do you choose between fine-tuning, RAG and prompt engineering?

Start with prompt engineering: it is fast and cheap to change. Add RAG when the model needs your private or changing data. Consider fine-tuning only when you need a specific style or format at very high volume, or a smaller model to match a bigger one on a narrow task, and you have good training data and evals.

Most business apps get the best results from good prompts, RAG and tools, without fine-tuning.

## 575: How do you build an evaluation pipeline that runs in CI?

Keep a versioned dataset of test cases (inputs, expected results or rubrics), including edge cases and past failures. On every prompt, model or retrieval change, run the suite: code-based checks first, then LLM-graded checks with a fixed judge prompt, using the Batch API to cut cost. Compare scores to the main branch and fail the build on regressions beyond a threshold.

Sample production traffic regularly and add interesting cases to the dataset.

## 576: How do you monitor LLM features in production?

Log prompts, responses, model, token usage, latency, cost, stop reasons and tool calls per request, with user and feature ids (and with care for personal data). Track user feedback (thumbs, edits, retries) as quality signals. Run online evaluations on samples. Alert on spikes in errors, refusals, latency, cost per user and empty retrieval results.

OpenTelemetry GenAI conventions and tools like Langfuse or LangSmith help structure this.

## 577: How do you handle model upgrades in an AI product?

Treat a model change like a dependency upgrade. Run your eval suite on the new model, check cost and latency, and review behavior changes (tone, length, refusals, formatting). New models often need simpler prompts and different settings, like effort level. Roll out behind a flag to a share of traffic and compare metrics before switching fully.

Pin exact model ids in config, never "latest" aliases, so behavior does not change without a test.

## 578: How do you design an LLM gateway for a company?

A gateway sits between apps and model providers. It handles auth for internal apps, routing to providers and models, per-team quotas and budgets, logging and cost attribution, PII redaction, caching, retries and fallbacks. It also gives one place to enforce policies like "no customer data to models outside approved providers".

Keep it thin and pass through provider features like prompt caching and tool use, or teams will work around it.

## 579: How do you set up Claude Code for a large team codebase?

Keep `CLAUDE.md` short and factual: build, test and lint commands, key conventions, and where things live. Move task-specific procedures into skills, and repeated specialist work into subagents. Use hooks for rules that must always hold (format on edit, block edits to generated files, run type checks before stop). Commit project settings with an allow list of safe commands, and register shared MCP servers in `.mcp.json`.

Review and update these files like code, since stale instructions mislead the agent.

## 580: How do you keep Claude Code's token usage and cost under control?

Keep `CLAUDE.md` small, since it is sent with every request. Use `/clear` between unrelated tasks, and `/compact` in long ones. Delegate searches and noisy commands to subagents so only summaries return. Filter long command output with hooks. Pick the model and effort level per task, using cheaper models for simple subagents. Check usage with `/cost` or `/usage`, and use the OpenTelemetry metrics export for team-wide tracking.

## 581: How do you use Claude Code safely on sensitive repositories?

Use the default or plan permission modes, with deny rules for reading secrets (`Read(./.env*)`) and for risky commands. Run it inside a dev container or sandbox (Claude Code has built-in sandboxing for bash commands with file system and network limits) when using broader permissions. Only add MCP servers you trust, because their tool results can contain prompt injection. Use enterprise managed settings to enforce policies, and route traffic through Bedrock, Vertex or Foundry if data residency requires it.

## 582: How do you use the Claude Agent SDK to build a custom agent?

The Agent SDK (`@anthropic-ai/claude-agent-sdk`) packages the Claude Code agent loop, built-in tools (file read and edit, bash, search, web), context management, hooks, subagents and permissions as a library. You call `query()` with a prompt and options and iterate over the messages it streams.

```js
import { query } from "@anthropic-ai/claude-agent-sdk";

for await (const message of query({
  prompt: "Find and fix the failing test in src/billing",
  options: {
    allowedTools: ["Read", "Edit", "Bash"],
    permissionMode: "acceptEdits",
  },
})) {
  if (message.type === "result") console.log(message.result);
}
```

You host it yourself, so run it in an isolated environment with only the access it needs.

## 583: How do you automate code review with Claude Code in a pipeline?

Use the Claude Code GitHub Action triggered on `pull_request`, with a prompt or skill that defines what to check (bugs, security, project rules) and output as inline comments. Give it read access to the repo, write access only to PR comments, and API credentials through secrets or OIDC to Bedrock or Vertex. Keep human approval required for merges.

Measure usefulness: track how often its comments lead to changes and tune the instructions.

## 584: How do plugins and marketplaces work in Claude Code?

A plugin bundles skills, subagents, hooks, slash commands and MCP servers into one installable package. Plugins are distributed through marketplaces, which are Git repos with a catalog file. Users add a marketplace and install plugins with `/plugin`, and teams can list required marketplaces and plugins in project settings.

This is how an organization shares the same tooling across many repos.

## 585: How do you design a tool-using agent loop with the Claude API?

Send the user request with tool definitions. While `stop_reason` is `tool_use`, run every requested tool (in parallel when they are independent), and send all results back in one `user` message as `tool_result` blocks, with `is_error: true` for failures. Stop on `end_turn`, and handle `max_tokens`, `pause_turn` and `refusal` explicitly. Set a limit on iterations and cost.

The SDK's tool runner (`client.beta.messages.toolRunner`) does this loop for you if you do not need custom control.

## 586: How do you structure prompts to get the most from prompt caching?

The cache is a prefix match over tools, then system, then messages. Put stable content first: a frozen system prompt, a fixed and sorted tool list, then large shared documents. Put the cache breakpoint after them, and put volatile data (timestamps, user-specific values, the question) after the breakpoint. In multi-turn chats, move the breakpoint forward each turn so the history is cached.

Check `usage.cache_read_input_tokens`; if it stays at zero, something in the prefix is changing between requests.

## 587: How do you handle very long conversations or agent runs with the Claude API?

Current models have a 1M token context, but long contexts cost more and slow down. Options: server-side compaction (a beta feature that summarizes older context automatically; you must send back the returned content blocks), context editing to clear old tool results, your own summarization of old turns, and a memory tool or external store for facts the agent should keep.

Prefer giving agents tools to fetch data when needed over stuffing everything into the prompt.

## 588: How do you connect Claude API apps to MCP servers?

With the MCP connector, you list remote MCP servers in `mcp_servers` and add a matching `mcp_toolset` entry in `tools`, using the MCP client beta header. Claude then calls the server's tools directly from the API, without you writing a client.

For local or private servers, run your own MCP client in your app and expose the tools to Claude as normal tool definitions. Only connect servers you trust, and limit which tools are enabled.

## 589: How do you choose a Claude model and effort level for each feature?

Build an eval set first. Try the default model (Claude Opus 5.5) at a low or medium effort, then compare quality, latency and cost against higher effort and against Sonnet 5.5 or Haiku 5.5. High-volume, simple tasks like classification often do well on Haiku. Coding and multi-step agent work benefits from higher effort. Judge cost per completed task, not per request, since a cheaper model that needs retries may cost more.

Note that prompt caches are per model, so mixing many models loses cache reuse.

## 590: How do you handle refusals and safety in a Claude-based product?

Check `stop_reason` on every response. When it is `refusal`, `stop_details` gives a category; show the user a clear message instead of an empty answer. On models that support it, you can turn on server-side fallbacks so a refused request is retried on another model in the same call. Add your own input and output checks for your domain rules, and log refusals to find false positives caused by your prompts.

## 591: How do you keep data private when using the Claude API?

Send only the data needed for the task, and redact or tokenize personal data where possible. Use workspaces and separate API keys per app, with spend limits. Check the data retention terms; zero data retention is available for eligible features and organizations. For residency needs, use the `inference_geo` setting or run through Bedrock, Vertex or Foundry in the right region.

Keep API keys in a secret manager, never in frontend code; browsers should call your backend, which calls Claude.

## 592: How do you build authorization for a complex app (RBAC, ABAC, ReBAC)?

RBAC (roles like admin, editor) is simple but gets messy with many special cases. ABAC uses attributes of the user, resource and context ("editors in the same department during work hours"). ReBAC uses relationships ("user is a member of the team that owns the folder"), like Google Zanzibar, implemented by OpenFGA, SpiceDB or Permit.

Centralize decisions in a policy service or library (Cedar, OPA, OpenFGA), call it from every service, and test policies like code.

## 593: How do you design secure JWT-based authentication between services?

Use short-lived access tokens signed with asymmetric keys (RS256 or ES256), published through a JWKS endpoint with key rotation. Verify the signature, `iss`, `aud`, `exp` and `nbf` on every request, and allow only the expected algorithms. Do not put sensitive data in the payload, since it is only encoded. For service-to-service calls, use the client credentials flow or workload identity, and mTLS in a mesh for extra assurance.

Use refresh token rotation with reuse detection for user sessions.

## 594: What is A03 Software Supply Chain Failures in the OWASP Top 10:2025 and how do you defend against it?

It covers attacks through the code and tools you depend on: malicious or hijacked npm packages, compromised build systems and CI actions, typosquatting and unpatched components. Defenses: lockfiles and `npm ci`, dependency review, pinning CI actions by SHA, SBOMs, signed artifacts and provenance, limited CI permissions, a private registry proxy, and fast patching of known vulnerabilities.

Recent npm worm incidents showed that a stolen maintainer token can spread malware to many packages within hours, so delay adopting brand-new versions and use trusted publishing.

## 595: What is A10 Mishandling of Exceptional Conditions in the OWASP Top 10:2025?

It is a new category about how apps behave when things go wrong: unhandled errors that crash services, error messages that leak internals, "fail open" logic where an exception in an auth check lets the request through, and partial operations left inconsistent after a failure.

Defend by failing closed (deny on error), handling errors centrally, rolling back transactions on failure, returning generic messages to users, and testing failure paths on purpose.

## 596: How do you threat model a new system?

Draw a data flow diagram with trust boundaries (browser, API, database, third parties). Walk through each element and flow using STRIDE: Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation of privilege. For each threat, decide on a mitigation, accept the risk, or transfer it. Record the results and revisit them when the design changes.

Do it during design, when changes are cheap, and include developers, not only security staff.

## 597: How do you protect an LLM application against excessive agency and improper output handling?

Excessive agency means the model has more tools, permissions or autonomy than needed. Limit tools to what each feature needs, run them with the end user's permissions, and require human approval for high-impact actions. Improper output handling means trusting model output blindly. Treat it like user input: escape it before rendering as HTML, never pass it straight into SQL, shell commands or `eval`, and validate it against a schema before acting.

These come from the OWASP Top 10 for LLM Applications.

## 598: How do you design secrets management across a whole platform?

Use one central secret store (AWS Secrets Manager, Vault) as the source of truth. Workloads get access through their identity (IAM roles, Kubernetes service accounts, OIDC in CI), not shared keys. Rotate secrets automatically, and prefer short-lived, dynamically generated credentials (like Vault database credentials or IAM auth for RDS). Scan repos and images for leaked secrets with gitleaks or GitHub secret scanning, with push protection.

Have a playbook for leaked secrets: revoke, rotate, review logs.

## 599: How do you build security into the development lifecycle as an architect?

Set secure defaults in templates and shared libraries (auth, validation, logging, headers) so teams get them for free. Add threat modeling to design reviews. In CI, run SAST (Semgrep, CodeQL), dependency scanning, secret scanning, IaC scanning and container scanning, blocking only on high-confidence issues to avoid alert fatigue. Run DAST (ZAP) against staging, and arrange regular penetration tests.

Use OWASP ASVS as the checklist for what "secure enough" means for each app's risk level.

## 600: You join a company as Solutions Architect and find a fragile system with frequent outages. What do you do in the first 90 days?

Listen and observe first: talk to engineers, product and support, read incident reports, and map the current architecture and its weakest points. Then fix the basics that reduce outages quickly: monitoring and alerting with SLOs, safe deployments with rollback, backups that are tested, and timeouts and limits on critical calls.

Next, write a short target architecture and a step-by-step roadmap tied to business goals, with ADRs for the main decisions. Deliver small visible wins early to build trust, and avoid starting a big rewrite before you understand why the system is the way it is.
