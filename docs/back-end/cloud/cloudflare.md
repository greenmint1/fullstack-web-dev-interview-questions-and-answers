# Cloudflare Interview Questions and Answers

_Last updated: December 3, 2026_

450 Cloudflare interview questions with answers, split into three levels: 150 easy, 150 moderate and 150 advanced.

The answers reflect Cloudflare as of late 2026: the network and security products (DNS, CDN and Cache Rules, SSL/TLS, WAF, Bot Management, Turnstile, Zero Trust) and the developer platform (Workers with static assets, Wrangler 4, KV, R2, D1, Durable Objects with SQLite storage, Queues, Workflows, Hyperdrive, Workers AI, Vectorize, AI Gateway and Containers). Code examples use JavaScript and Node.js. Older features such as Page Rules, Workers Sites and the Service Worker syntax are mentioned where you will still meet them in real projects.

## Table of Contents

- [Easy Questions (1-150)](#easy-questions-1-150)
- [Moderate Questions (151-300)](#moderate-questions-151-300)
- [Advanced Questions (301-450)](#advanced-questions-301-450)

### Easy Questions (1-150)

- [1: What is Cloudflare?](#1-what-is-cloudflare)
- [2: How does Cloudflare act as a reverse proxy?](#2-how-does-cloudflare-act-as-a-reverse-proxy)
- [3: What is Anycast and why does Cloudflare use it?](#3-what-is-anycast-and-why-does-cloudflare-use-it)
- [4: What is an edge location or PoP?](#4-what-is-an-edge-location-or-pop)
- [5: What happens when you add a website to Cloudflare?](#5-what-happens-when-you-add-a-website-to-cloudflare)
- [6: What is a zone in Cloudflare?](#6-what-is-a-zone-in-cloudflare)
- [7: What is the difference between a full setup and a partial (CNAME) setup?](#7-what-is-the-difference-between-a-full-setup-and-a-partial-cname-setup)
- [8: What is the difference between a proxied record and a DNS-only record?](#8-what-is-the-difference-between-a-proxied-record-and-a-dns-only-record)
- [9: Which DNS records can be proxied?](#9-which-dns-records-can-be-proxied)
- [10: Why do proxied records always show TTL as Auto?](#10-why-do-proxied-records-always-show-ttl-as-auto)
- [11: What is CNAME flattening?](#11-what-is-cname-flattening)
- [12: What is DNSSEC and how do you enable it on Cloudflare?](#12-what-is-dnssec-and-how-do-you-enable-it-on-cloudflare)
- [13: What is 1.1.1.1?](#13-what-is-1111)
- [14: What is the Cloudflare CDN?](#14-what-is-the-cloudflare-cdn)
- [15: What does Cloudflare cache by default?](#15-what-does-cloudflare-cache-by-default)
- [16: What does the cf-cache-status header tell you?](#16-what-does-the-cf-cache-status-header-tell-you)
- [17: How can you purge the Cloudflare cache?](#17-how-can-you-purge-the-cloudflare-cache)
- [18: What is the difference between Edge Cache TTL and Browser Cache TTL?](#18-what-is-the-difference-between-edge-cache-ttl-and-browser-cache-ttl)
- [19: What are Cache Rules?](#19-what-are-cache-rules)
- [20: What are Page Rules and why are they considered legacy?](#20-what-are-page-rules-and-why-are-they-considered-legacy)
- [21: What is Development Mode?](#21-what-is-development-mode)
- [22: What is Always Online?](#22-what-is-always-online)
- [23: What are the SSL/TLS encryption modes in Cloudflare?](#23-what-are-the-ssltls-encryption-modes-in-cloudflare)
- [24: Why is the Flexible SSL mode risky?](#24-why-is-the-flexible-ssl-mode-risky)
- [25: What is Universal SSL?](#25-what-is-universal-ssl)
- [26: What is a Cloudflare Origin CA certificate?](#26-what-is-a-cloudflare-origin-ca-certificate)
- [27: What do Always Use HTTPS and HSTS do?](#27-what-do-always-use-https-and-hsts-do)
- [28: How do you set the minimum TLS version?](#28-how-do-you-set-the-minimum-tls-version)
- [29: Does Cloudflare support HTTP/2 and HTTP/3?](#29-does-cloudflare-support-http2-and-http3)
- [30: What is the Cloudflare WAF?](#30-what-is-the-cloudflare-waf)
- [31: How does Cloudflare protect against DDoS attacks?](#31-how-does-cloudflare-protect-against-ddos-attacks)
- [32: What is Under Attack Mode?](#32-what-is-under-attack-mode)
- [33: What types of challenges can Cloudflare show to visitors?](#33-what-types-of-challenges-can-cloudflare-show-to-visitors)
- [34: What is Bot Fight Mode?](#34-what-is-bot-fight-mode)
- [35: What is Turnstile?](#35-what-is-turnstile)
- [36: What are IP Access Rules?](#36-what-are-ip-access-rules)
- [37: What are rate limiting rules?](#37-what-are-rate-limiting-rules)
- [38: What are Redirect Rules, Transform Rules and Origin Rules?](#38-what-are-redirect-rules-transform-rules-and-origin-rules)
- [39: What are Bulk Redirects?](#39-what-are-bulk-redirects)
- [40: How does your origin server get the real visitor IP?](#40-how-does-your-origin-server-get-the-real-visitor-ip)
- [41: What is the CF-Ray header?](#41-what-is-the-cf-ray-header)
- [42: What is the CF-IPCountry header?](#42-what-is-the-cf-ipcountry-header)
- [43: What plans does Cloudflare offer?](#43-what-plans-does-cloudflare-offer)
- [44: What is the difference between an API token and the Global API Key?](#44-what-is-the-difference-between-an-api-token-and-the-global-api-key)
- [45: What is Cloudflare Workers?](#45-what-is-cloudflare-workers)
- [46: How are Workers different from containers or AWS Lambda functions?](#46-how-are-workers-different-from-containers-or-aws-lambda-functions)
- [47: Do Workers have cold starts?](#47-do-workers-have-cold-starts)
- [48: What does a basic Worker look like?](#48-what-does-a-basic-worker-look-like)
- [49: What are the request, env and ctx parameters of the fetch handler?](#49-what-are-the-request-env-and-ctx-parameters-of-the-fetch-handler)
- [50: What is Wrangler?](#50-what-is-wrangler)
- [51: How do you create a new Workers project?](#51-how-do-you-create-a-new-workers-project)
- [52: What does a basic Wrangler configuration file look like?](#52-what-does-a-basic-wrangler-configuration-file-look-like)
- [53: What is compatibility_date?](#53-what-is-compatibility_date)
- [54: How do you run a Worker locally?](#54-how-do-you-run-a-worker-locally)
- [55: How do you deploy a Worker?](#55-how-do-you-deploy-a-worker)
- [56: What is the workers.dev subdomain?](#56-what-is-the-workersdev-subdomain)
- [57: What is the difference between a Route and a Custom Domain for a Worker?](#57-what-is-the-difference-between-a-route-and-a-custom-domain-for-a-worker)
- [58: How do you set environment variables in a Worker?](#58-how-do-you-set-environment-variables-in-a-worker)
- [59: How do you store secrets for a Worker?](#59-how-do-you-store-secrets-for-a-worker)
- [60: What is a binding?](#60-what-is-a-binding)
- [61: Which APIs can you use inside a Worker?](#61-which-apis-can-you-use-inside-a-worker)
- [62: How do you return JSON from a Worker?](#62-how-do-you-return-json-from-a-worker)
- [63: How do you read a JSON request body in a Worker?](#63-how-do-you-read-a-json-request-body-in-a-worker)
- [64: How do you handle different routes in a plain Worker?](#64-how-do-you-handle-different-routes-in-a-plain-worker)
- [65: What is the request.cf object?](#65-what-is-the-requestcf-object)
- [66: How do you call another API from a Worker?](#66-how-do-you-call-another-api-from-a-worker)
- [67: What does ctx.waitUntil do?](#67-what-does-ctxwaituntil-do)
- [68: What are Cron Triggers?](#68-what-are-cron-triggers)
- [69: What are the main limits of the Workers Free plan?](#69-what-are-the-main-limits-of-the-workers-free-plan)
- [70: What is the difference between CPU time and wall-clock time in Workers?](#70-what-is-the-difference-between-cpu-time-and-wall-clock-time-in-workers)
- [71: How is Workers Paid priced?](#71-how-is-workers-paid-priced)
- [72: Which languages can you use with Workers?](#72-which-languages-can-you-use-with-workers)
- [73: How do you use TypeScript with Workers?](#73-how-do-you-use-typescript-with-workers)
- [74: What is the nodejs_compat flag?](#74-what-is-the-nodejs_compat-flag)
- [75: How do you see logs from a deployed Worker?](#75-how-do-you-see-logs-from-a-deployed-worker)
- [76: What is Workers Logs (observability)?](#76-what-is-workers-logs-observability)
- [77: What is Workers KV?](#77-what-is-workers-kv)
- [78: How do you read and write data in Workers KV?](#78-how-do-you-read-and-write-data-in-workers-kv)
- [79: What does eventual consistency mean in Workers KV?](#79-what-does-eventual-consistency-mean-in-workers-kv)
- [80: How do you make a KV key expire?](#80-how-do-you-make-a-kv-key-expire)
- [81: What is KV metadata?](#81-what-is-kv-metadata)
- [82: What is R2?](#82-what-is-r2)
- [83: Why does it matter that R2 has no egress fees?](#83-why-does-it-matter-that-r2-has-no-egress-fees)
- [84: How do you upload and download a file with the R2 binding?](#84-how-do-you-upload-and-download-a-file-with-the-r2-binding)
- [85: How do you use R2 with the AWS S3 SDK?](#85-how-do-you-use-r2-with-the-aws-s3-sdk)
- [86: How do you make R2 files public?](#86-how-do-you-make-r2-files-public)
- [87: What is D1?](#87-what-is-d1)
- [88: How do you query D1 from a Worker?](#88-how-do-you-query-d1-from-a-worker)
- [89: How do D1 migrations work?](#89-how-do-d1-migrations-work)
- [90: What are Durable Objects?](#90-what-are-durable-objects)
- [91: What are Cloudflare Queues?](#91-what-are-cloudflare-queues)
- [92: What is Cloudflare Pages?](#92-what-is-cloudflare-pages)
- [93: How do you serve static files from a Worker?](#93-how-do-you-serve-static-files-from-a-worker)
- [94: What does not_found_handling do for static assets?](#94-what-does-not_found_handling-do-for-static-assets)
- [95: What are Pages Functions?](#95-what-are-pages-functions)
- [96: What are preview deployments?](#96-what-are-preview-deployments)
- [97: What is Workers Builds?](#97-what-is-workers-builds)
- [98: How do you roll back a Worker deployment?](#98-how-do-you-roll-back-a-worker-deployment)
- [99: What is Workers AI?](#99-what-is-workers-ai)
- [100: What is AI Gateway?](#100-what-is-ai-gateway)
- [101: What is Vectorize?](#101-what-is-vectorize)
- [102: What is Hyperdrive?](#102-what-is-hyperdrive)
- [103: What is Cloudflare Images?](#103-what-is-cloudflare-images)
- [104: What is Cloudflare Stream?](#104-what-is-cloudflare-stream)
- [105: What is Email Routing?](#105-what-is-email-routing)
- [106: What is Cloudflare Tunnel?](#106-what-is-cloudflare-tunnel)
- [107: What is Cloudflare Access?](#107-what-is-cloudflare-access)
- [108: What is Cloudflare Zero Trust (Cloudflare One)?](#108-what-is-cloudflare-zero-trust-cloudflare-one)
- [109: What is the WARP client?](#109-what-is-the-warp-client)
- [110: What is Cloudflare Gateway?](#110-what-is-cloudflare-gateway)
- [111: What is Cloudflare Load Balancing?](#111-what-is-cloudflare-load-balancing)
- [112: What are health monitors in Load Balancing?](#112-what-are-health-monitors-in-load-balancing)
- [113: What is Argo Smart Routing?](#113-what-is-argo-smart-routing)
- [114: What is Tiered Cache?](#114-what-is-tiered-cache)
- [115: What is Cache Reserve?](#115-what-is-cache-reserve)
- [116: What is Polish?](#116-what-is-polish)
- [117: Does Cloudflare compress responses?](#117-does-cloudflare-compress-responses)
- [118: What happened to Auto Minify?](#118-what-happened-to-auto-minify)
- [119: What is Rocket Loader?](#119-what-is-rocket-loader)
- [120: What are Early Hints?](#120-what-are-early-hints)
- [121: What is Zaraz?](#121-what-is-zaraz)
- [122: What is Cloudflare Web Analytics?](#122-what-is-cloudflare-web-analytics)
- [123: What is Cloudflare Registrar?](#123-what-is-cloudflare-registrar)
- [124: What is Spectrum?](#124-what-is-spectrum)
- [125: What is Magic Transit?](#125-what-is-magic-transit)
- [126: What is Waiting Room?](#126-what-is-waiting-room)
- [127: What is Page Shield?](#127-what-is-page-shield)
- [128: How do you call the Cloudflare API?](#128-how-do-you-call-the-cloudflare-api)
- [129: How do you use the official Cloudflare Node.js SDK?](#129-how-do-you-use-the-official-cloudflare-nodejs-sdk)
- [130: Can you manage Cloudflare with Terraform?](#130-can-you-manage-cloudflare-with-terraform)
- [131: What is the origin server?](#131-what-is-the-origin-server)
- [132: What do errors 520, 521, 522, 523 and 524 mean?](#132-what-do-errors-520-521-522-523-and-524-mean)
- [133: What do errors 525 and 526 mean?](#133-what-do-errors-525-and-526-mean)
- [134: What do Cloudflare 1xxx errors mean?](#134-what-do-cloudflare-1xxx-errors-mean)
- [135: Can you customize Cloudflare error pages?](#135-can-you-customize-cloudflare-error-pages)
- [136: How are Workers different from Pages Functions?](#136-how-are-workers-different-from-pages-functions)
- [137: What are workerd and Miniflare?](#137-what-are-workerd-and-miniflare)
- [138: What is Hono and why is it popular on Workers?](#138-what-is-hono-and-why-is-it-popular-on-workers)
- [139: How do you see metrics for a Worker?](#139-how-do-you-see-metrics-for-a-worker)
- [140: Does Cloudflare proxy WebSockets?](#140-does-cloudflare-proxy-websockets)
- [141: How do you make sure only Cloudflare can reach your origin?](#141-how-do-you-make-sure-only-cloudflare-can-reach-your-origin)
- [142: How do accounts, members and roles work in Cloudflare?](#142-how-do-accounts-members-and-roles-work-in-cloudflare)
- [143: What are audit logs in Cloudflare?](#143-what-are-audit-logs-in-cloudflare)
- [144: What is Cloudflare Radar?](#144-what-is-cloudflare-radar)
- [145: What is Browser Rendering?](#145-what-is-browser-rendering)
- [146: What are Cloudflare Containers?](#146-what-are-cloudflare-containers)
- [147: What is Workflows?](#147-what-is-workflows)
- [148: Does Cloudflare support IPv6?](#148-does-cloudflare-support-ipv6)
- [149: What is Cloudflare's Agents SDK?](#149-what-is-cloudflares-agents-sdk)
- [150: What is Workers Analytics Engine?](#150-what-is-workers-analytics-engine)

### Moderate Questions (151-300)

- [151: How do you use the Cache API in a Worker?](#151-how-do-you-use-the-cache-api-in-a-worker)
- [152: How do you control caching of a fetch subrequest from a Worker?](#152-how-do-you-control-caching-of-a-fetch-subrequest-from-a-worker)
- [153: What is a cache key and how can you customize it?](#153-what-is-a-cache-key-and-how-can-you-customize-it)
- [154: What are CDN-Cache-Control and Cloudflare-CDN-Cache-Control?](#154-what-are-cdn-cache-control-and-cloudflare-cdn-cache-control)
- [155: Does Cloudflare support stale-while-revalidate?](#155-does-cloudflare-support-stale-while-revalidate)
- [156: How do you cache HTML for anonymous users but not for logged-in users?](#156-how-do-you-cache-html-for-anonymous-users-but-not-for-logged-in-users)
- [157: How do you purge groups of files with cache tags?](#157-how-do-you-purge-groups-of-files-with-cache-tags)
- [158: How does Cloudflare handle the Vary header?](#158-how-does-cloudflare-handle-the-vary-header)
- [159: How do you ignore query strings in the cache key?](#159-how-do-you-ignore-query-strings-in-the-cache-key)
- [160: How do Cloudflare TTLs interact with the origin's Cache-Control header?](#160-how-do-cloudflare-ttls-interact-with-the-origins-cache-control-header)
- [161: How do you debug a file that is never cached?](#161-how-do-you-debug-a-file-that-is-never-cached)
- [162: How do you change response headers in a Worker?](#162-how-do-you-change-response-headers-in-a-worker)
- [163: What is HTMLRewriter?](#163-what-is-htmlrewriter)
- [164: How does a Worker on a route pass requests through to the origin?](#164-how-does-a-worker-on-a-route-pass-requests-through-to-the-origin)
- [165: How do you redirect from a Worker?](#165-how-do-you-redirect-from-a-worker)
- [166: How do you handle CORS in a Worker?](#166-how-do-you-handle-cors-in-a-worker)
- [167: How do you verify a JWT in a Worker?](#167-how-do-you-verify-a-jwt-in-a-worker)
- [168: How do you verify a Turnstile token on the server?](#168-how-do-you-verify-a-turnstile-token-on-the-server)
- [169: How does your app verify a Cloudflare Access JWT?](#169-how-does-your-app-verify-a-cloudflare-access-jwt)
- [170: How do you set up staging and production environments with Wrangler?](#170-how-do-you-set-up-staging-and-production-environments-with-wrangler)
- [171: What is a service binding?](#171-what-is-a-service-binding)
- [172: How do you use RPC between Workers?](#172-how-do-you-use-rpc-between-workers)
- [173: What are gradual deployments?](#173-what-are-gradual-deployments)
- [174: How do you stream a response from a Worker?](#174-how-do-you-stream-a-response-from-a-worker)
- [175: How do you send Server-Sent Events from a Worker?](#175-how-do-you-send-server-sent-events-from-a-worker)
- [176: How do you handle a file upload in a Worker and save it to R2?](#176-how-do-you-handle-a-file-upload-in-a-worker-and-save-it-to-r2)
- [177: How do you write unit tests for Workers?](#177-how-do-you-write-unit-tests-for-workers)
- [178: How do you test a single function that needs env and ctx?](#178-how-do-you-test-a-single-function-that-needs-env-and-ctx)
- [179: How do you paginate through all keys in a KV namespace?](#179-how-do-you-paginate-through-all-keys-in-a-kv-namespace)
- [180: How do you use KV as a cache in front of a slow API?](#180-how-do-you-use-kv-as-a-cache-in-front-of-a-slow-api)
- [181: What are the main limits of Workers KV?](#181-what-are-the-main-limits-of-workers-kv)
- [182: How do you choose between KV, D1, R2 and Durable Objects?](#182-how-do-you-choose-between-kv-d1-r2-and-durable-objects)
- [183: How do you run several D1 queries as a transaction?](#183-how-do-you-run-several-d1-queries-as-a-transaction)
- [184: How do you make D1 queries faster?](#184-how-do-you-make-d1-queries-faster)
- [185: How do you run SQL against D1 from the command line?](#185-how-do-you-run-sql-against-d1-from-the-command-line)
- [186: Can you use an ORM with D1?](#186-can-you-use-an-orm-with-d1)
- [187: What is D1 Time Travel?](#187-what-is-d1-time-travel)
- [188: How do you export or back up a D1 database?](#188-how-do-you-export-or-back-up-a-d1-database)
- [189: How do you list R2 objects like folders?](#189-how-do-you-list-r2-objects-like-folders)
- [190: How do you upload a very large file to R2?](#190-how-do-you-upload-a-very-large-file-to-r2)
- [191: How do you create presigned URLs for R2?](#191-how-do-you-create-presigned-urls-for-r2)
- [192: How do you read only part of an R2 object?](#192-how-do-you-read-only-part-of-an-r2-object)
- [193: What are R2 lifecycle rules?](#193-what-are-r2-lifecycle-rules)
- [194: What is the R2 Infrequent Access storage class?](#194-what-is-the-r2-infrequent-access-storage-class)
- [195: How do you configure CORS for an R2 bucket?](#195-how-do-you-configure-cors-for-an-r2-bucket)
- [196: How can you react to new objects in an R2 bucket?](#196-how-can-you-react-to-new-objects-in-an-r2-bucket)
- [197: How do you send messages to a Queue?](#197-how-do-you-send-messages-to-a-queue)
- [198: How do you configure and write a Queue consumer?](#198-how-do-you-configure-and-write-a-queue-consumer)
- [199: What is the difference between ack, retry, ackAll and retryAll?](#199-what-is-the-difference-between-ack-retry-ackall-and-retryall)
- [200: What is a dead letter queue?](#200-what-is-a-dead-letter-queue)
- [201: How do you delay a message in Cloudflare Queues?](#201-how-do-you-delay-a-message-in-cloudflare-queues)
- [202: How do you define and call a Durable Object?](#202-how-do-you-define-and-call-a-durable-object)
- [203: What is the difference between idFromName, newUniqueId and getByName?](#203-what-is-the-difference-between-idfromname-newuniqueid-and-getbyname)
- [204: How do you use SQL storage in a Durable Object?](#204-how-do-you-use-sql-storage-in-a-durable-object)
- [205: What are Durable Object alarms?](#205-what-are-durable-object-alarms)
- [206: How do Durable Objects handle WebSockets with hibernation?](#206-how-do-durable-objects-handle-websockets-with-hibernation)
- [207: How do you control where a Durable Object is created?](#207-how-do-you-control-where-a-durable-object-is-created)
- [208: What are Durable Object migrations in the Wrangler config?](#208-what-are-durable-object-migrations-in-the-wrangler-config)
- [209: How do you use the rate limiting binding?](#209-how-do-you-use-the-rate-limiting-binding)
- [210: How do you stream a Workers AI response to the client?](#210-how-do-you-stream-a-workers-ai-response-to-the-client)
- [211: How do you build simple semantic search with Workers AI and Vectorize?](#211-how-do-you-build-simple-semantic-search-with-workers-ai-and-vectorize)
- [212: How do you send OpenAI or Anthropic calls through AI Gateway?](#212-how-do-you-send-openai-or-anthropic-calls-through-ai-gateway)
- [213: How do you connect to PostgreSQL through Hyperdrive?](#213-how-do-you-connect-to-postgresql-through-hyperdrive)
- [214: How does Hyperdrive query caching work?](#214-how-does-hyperdrive-query-caching-work)
- [215: How do you open a raw TCP connection from a Worker?](#215-how-do-you-open-a-raw-tcp-connection-from-a-worker)
- [216: How do you write a Workflow?](#216-how-do-you-write-a-workflow)
- [217: How do you configure retries for a Workflow step?](#217-how-do-you-configure-retries-for-a-workflow-step)
- [218: How do you make a Workflow wait for an outside event?](#218-how-do-you-make-a-workflow-wait-for-an-outside-event)
- [219: What is Smart Placement and when should you use it?](#219-what-is-smart-placement-and-when-should-you-use-it)
- [220: What does run_worker_first do for static assets?](#220-what-does-run_worker_first-do-for-static-assets)
- [221: What is the Cloudflare Vite plugin?](#221-what-is-the-cloudflare-vite-plugin)
- [222: How do you deploy a React single-page app with an API on one Worker?](#222-how-do-you-deploy-a-react-single-page-app-with-an-api-on-one-worker)
- [223: How do you run a Next.js app on Cloudflare?](#223-how-do-you-run-a-nextjs-app-on-cloudflare)
- [224: Which other web frameworks run on Cloudflare Workers?](#224-which-other-web-frameworks-run-on-cloudflare-workers)
- [225: How do you handle incoming email with an Email Worker?](#225-how-do-you-handle-incoming-email-with-an-email-worker)
- [226: How do you take a screenshot with Browser Rendering?](#226-how-do-you-take-a-screenshot-with-browser-rendering)
- [227: How do you resize images in a Worker?](#227-how-do-you-resize-images-in-a-worker)
- [228: What is a Tail Worker?](#228-what-is-a-tail-worker)
- [229: What is Logpush?](#229-what-is-logpush)
- [230: How do you get readable stack traces from a deployed Worker?](#230-how-do-you-get-readable-stack-traces-from-a-deployed-worker)
- [231: How do you debug a Worker locally with breakpoints?](#231-how-do-you-debug-a-worker-locally-with-breakpoints)
- [232: How do you handle errors in a Worker?](#232-how-do-you-handle-errors-in-a-worker)
- [233: How do you deploy a Worker from GitHub Actions?](#233-how-do-you-deploy-a-worker-from-github-actions)
- [234: Which permissions does an API token need to deploy Workers from CI?](#234-which-permissions-does-an-api-token-need-to-deploy-workers-from-ci)
- [235: How do you keep secrets in sync across environments in CI?](#235-how-do-you-keep-secrets-in-sync-across-environments-in-ci)
- [236: How do you write a WAF custom rule?](#236-how-do-you-write-a-waf-custom-rule)
- [237: How do you stop a WAF managed rule from blocking legitimate traffic?](#237-how-do-you-stop-a-waf-managed-rule-from-blocking-legitimate-traffic)
- [238: What is the WAF attack score?](#238-what-is-the-waf-attack-score)
- [239: How do you use bot scores in rules?](#239-how-do-you-use-bot-scores-in-rules)
- [240: What are the Turnstile widget modes?](#240-what-are-the-turnstile-widget-modes)
- [241: How do you review what the WAF blocked?](#241-how-do-you-review-what-the-waf-blocked)
- [242: What is leaked credentials detection?](#242-what-is-leaked-credentials-detection)
- [243: What is API Shield?](#243-what-is-api-shield)
- [244: How do you require client certificates (mTLS) for an API?](#244-how-do-you-require-client-certificates-mtls-for-an-api)
- [245: How do you set up Authenticated Origin Pulls?](#245-how-do-you-set-up-authenticated-origin-pulls)
- [246: How do you add security headers with Transform Rules?](#246-how-do-you-add-security-headers-with-transform-rules)
- [247: What is the difference between a URL rewrite and a redirect?](#247-what-is-the-difference-between-a-url-rewrite-and-a-redirect)
- [248: What can Origin Rules do?](#248-what-can-origin-rules-do)
- [249: What are Configuration Rules?](#249-what-are-configuration-rules)
- [250: What are Cloudflare Snippets?](#250-what-are-cloudflare-snippets)
- [251: What are the main parts of the Cloudflare Rules language?](#251-what-are-the-main-parts-of-the-cloudflare-rules-language)
- [252: How does session affinity and failover work in Load Balancing?](#252-how-does-session-affinity-and-failover-work-in-load-balancing)
- [253: How do you route several services through one Cloudflare Tunnel?](#253-how-do-you-route-several-services-through-one-cloudflare-tunnel)
- [254: How do you give employees access to a private network with Tunnel and WARP?](#254-how-do-you-give-employees-access-to-a-private-network-with-tunnel-and-warp)
- [255: What kinds of Access policies are there?](#255-what-kinds-of-access-policies-are-there)
- [256: How do scripts or servers call an app protected by Access?](#256-how-do-scripts-or-servers-call-an-app-protected-by-access)
- [257: How can you use Access for SSH or RDP?](#257-how-can-you-use-access-for-ssh-or-rdp)
- [258: What can Gateway DNS policies do?](#258-what-can-gateway-dns-policies-do)
- [259: What are device posture checks?](#259-what-are-device-posture-checks)
- [260: What is Advanced Certificate Manager?](#260-what-is-advanced-certificate-manager)
- [261: How do CAA records affect Cloudflare certificates?](#261-how-do-caa-records-affect-cloudflare-certificates)
- [262: How do you move DNS to Cloudflare without downtime?](#262-how-do-you-move-dns-to-cloudflare-without-downtime)
- [263: What should you watch for when putting Cloudflare in front of Vercel or Netlify?](#263-what-should-you-watch-for-when-putting-cloudflare-in-front-of-vercel-or-netlify)
- [264: How do you put Cloudflare in front of an AWS Application Load Balancer or S3?](#264-how-do-you-put-cloudflare-in-front-of-an-aws-application-load-balancer-or-s3)
- [265: How do you cache different versions for mobile and desktop?](#265-how-do-you-cache-different-versions-for-mobile-and-desktop)
- [266: How do you query Cloudflare analytics with the GraphQL API?](#266-how-do-you-query-cloudflare-analytics-with-the-graphql-api)
- [267: How do you set up alerts in Cloudflare?](#267-how-do-you-set-up-alerts-in-cloudflare)
- [268: How do you keep the Workers bill under control?](#268-how-do-you-keep-the-workers-bill-under-control)
- [269: How are Durable Objects billed?](#269-how-are-durable-objects-billed)
- [270: How do you keep a Worker's bundle small?](#270-how-do-you-keep-a-workers-bundle-small)
- [271: Why do some npm packages fail in Workers?](#271-why-do-some-npm-packages-fail-in-workers)
- [272: Why is it risky to store request data in global variables in a Worker?](#272-why-is-it-risky-to-store-request-data-in-global-variables-in-a-worker)
- [273: How do you read a request body twice?](#273-how-do-you-read-a-request-body-twice)
- [274: How do you verify a webhook signature in a Worker?](#274-how-do-you-verify-a-webhook-signature-in-a-worker)
- [275: How do you handle Stripe webhooks in a Worker?](#275-how-do-you-handle-stripe-webhooks-in-a-worker)
- [276: How do you redirect users by country in a Worker?](#276-how-do-you-redirect-users-by-country-in-a-worker)
- [277: How do you run an A/B test with a Worker?](#277-how-do-you-run-an-ab-test-with-a-worker)
- [278: How do you build feature flags with KV?](#278-how-do-you-build-feature-flags-with-kv)
- [279: How do you show a maintenance page with a Worker?](#279-how-do-you-show-a-maintenance-page-with-a-worker)
- [280: How do you serve private R2 files with signed links from a Worker?](#280-how-do-you-serve-private-r2-files-with-signed-links-from-a-worker)
- [281: How do you add HTTP basic auth in front of a site with a Worker?](#281-how-do-you-add-http-basic-auth-in-front-of-a-site-with-a-worker)
- [282: How can you cache responses to POST requests, such as GraphQL queries?](#282-how-can-you-cache-responses-to-post-requests-such-as-graphql-queries)
- [283: What are _headers and _redirects files?](#283-what-are-_headers-and-_redirects-files)
- [284: What happens to variables you set in the dashboard when you deploy with Wrangler?](#284-what-happens-to-variables-you-set-in-the-dashboard-when-you-deploy-with-wrangler)
- [285: How do you develop several Workers that call each other locally?](#285-how-do-you-develop-several-workers-that-call-each-other-locally)
- [286: When should you use a rate limiting rule, the rate limiting binding or a Durable Object?](#286-when-should-you-use-a-rate-limiting-rule-the-rate-limiting-binding-or-a-durable-object)
- [287: What is Secrets Store?](#287-what-is-secrets-store)
- [288: How do you keep data in a specific region on Cloudflare?](#288-how-do-you-keep-data-in-a-specific-region-on-cloudflare)
- [289: What is Cloudflare for SaaS?](#289-what-is-cloudflare-for-saas)
- [290: How do you serve a single-page app's routes and static files correctly with caching?](#290-how-do-you-serve-a-single-page-apps-routes-and-static-files-correctly-with-caching)
- [291: How do you give each customer their own D1 database?](#291-how-do-you-give-each-customer-their-own-d1-database)
- [292: How do you run Durable Object per user to store user state?](#292-how-do-you-run-durable-object-per-user-to-store-user-state)
- [293: How do you add personal content to a cached page?](#293-how-do-you-add-personal-content-to-a-cached-page)
- [294: What is the difference between Workers KV and the Cache API for caching?](#294-what-is-the-difference-between-workers-kv-and-the-cache-api-for-caching)
- [295: How do you run Wrangler commands against remote resources during local development?](#295-how-do-you-run-wrangler-commands-against-remote-resources-during-local-development)
- [296: Why does a fetch to another Worker on the same zone not reach that Worker?](#296-why-does-a-fetch-to-another-worker-on-the-same-zone-not-reach-that-worker)
- [297: How do you make Workers code work with both static assets and API routes in Hono?](#297-how-do-you-make-workers-code-work-with-both-static-assets-and-api-routes-in-hono)
- [298: How do you use environment-specific bindings in TypeScript safely?](#298-how-do-you-use-environment-specific-bindings-in-typescript-safely)
- [299: How do you schedule a task for a specific time per user?](#299-how-do-you-schedule-a-task-for-a-specific-time-per-user)
- [300: How do you protect a Worker API with an API key per client?](#300-how-do-you-protect-a-worker-api-with-an-api-key-per-client)

### Advanced Questions (301-450)

- [301: How does the Workers runtime keep tenants isolated from each other?](#301-how-does-the-workers-runtime-keep-tenants-isolated-from-each-other)
- [302: Why does Date.now() not advance while a Worker is computing?](#302-why-does-datenow-not-advance-while-a-worker-is-computing)
- [303: How can a Worker leak memory, and how do you notice it?](#303-how-can-a-worker-leak-memory-and-how-do-you-notice-it)
- [304: In what order does Cloudflare process an incoming HTTP request?](#304-in-what-order-does-cloudflare-process-an-incoming-http-request)
- [305: Where does a Worker sit relative to the Cloudflare cache?](#305-where-does-a-worker-sit-relative-to-the-cloudflare-cache)
- [306: How do Durable Objects guarantee consistency without locks?](#306-how-do-durable-objects-guarantee-consistency-without-locks)
- [307: What happens to Durable Object state if the object crashes or is moved?](#307-what-happens-to-durable-object-state-if-the-object-crashes-or-is-moved)
- [308: How would you build an exact rate limiter with Durable Objects?](#308-how-would-you-build-an-exact-rate-limiter-with-durable-objects)
- [309: How do you design a chat room service with Durable Objects?](#309-how-do-you-design-a-chat-room-service-with-durable-objects)
- [310: How do you handle a "hot" Durable Object that gets too much traffic?](#310-how-do-you-handle-a-hot-durable-object-that-gets-too-much-traffic)
- [311: What are the limits of Durable Object storage and when should you split data?](#311-what-are-the-limits-of-durable-object-storage-and-when-should-you-split-data)
- [312: How does Durable Object location affect latency?](#312-how-does-durable-object-location-affect-latency)
- [313: Are Durable Object alarms guaranteed to run exactly once?](#313-are-durable-object-alarms-guaranteed-to-run-exactly-once)
- [314: What is point-in-time recovery for Durable Objects?](#314-what-is-point-in-time-recovery-for-durable-objects)
- [315: When would you choose Durable Objects over D1?](#315-when-would-you-choose-durable-objects-over-d1)
- [316: How does D1 read replication work?](#316-how-does-d1-read-replication-work)
- [317: How do you use the D1 Sessions API?](#317-how-do-you-use-the-d1-sessions-api)
- [318: What are the scaling limits of D1 and how do you design around them?](#318-what-are-the-scaling-limits-of-d1-and-how-do-you-design-around-them)
- [319: Why can't you run interactive transactions in D1, and what do you do instead?](#319-why-cant-you-run-interactive-transactions-in-d1-and-what-do-you-do-instead)
- [320: How does Workers KV work internally?](#320-how-does-workers-kv-work-internally)
- [321: What mistakes do people make with KV consistency?](#321-what-mistakes-do-people-make-with-kv-consistency)
- [322: What consistency does R2 provide?](#322-what-consistency-does-r2-provide)
- [323: What is R2 Data Catalog?](#323-what-is-r2-data-catalog)
- [324: How do you migrate data from S3 to R2?](#324-how-do-you-migrate-data-from-s3-to-r2)
- [325: What delivery guarantees do Cloudflare Queues give?](#325-what-delivery-guarantees-do-cloudflare-queues-give)
- [326: How do you scale a Queue consumer?](#326-how-do-you-scale-a-queue-consumer)
- [327: What are pull consumers in Cloudflare Queues?](#327-what-are-pull-consumers-in-cloudflare-queues)
- [328: Why must code outside step.do in a Workflow be deterministic?](#328-why-must-code-outside-stepdo-in-a-workflow-be-deterministic)
- [329: How do you make Workflow steps safe to retry?](#329-how-do-you-make-workflow-steps-safe-to-retry)
- [330: How do you choose between Workflows, Queues and Durable Object alarms?](#330-how-do-you-choose-between-workflows-queues-and-durable-object-alarms)
- [331: How does Smart Placement decide where to run a Worker, and when can it hurt?](#331-how-does-smart-placement-decide-where-to-run-a-worker-and-when-can-it-hurt)
- [332: How does Hyperdrive pool connections internally?](#332-how-does-hyperdrive-pool-connections-internally)
- [333: How do you reduce latency when Workers talk to a database in one region?](#333-how-do-you-reduce-latency-when-workers-talk-to-a-database-in-one-region)
- [334: How do version overrides help test a new Worker version in production?](#334-how-do-version-overrides-help-test-a-new-worker-version-in-production)
- [335: How do you deploy database schema changes safely with gradual deployments?](#335-how-do-you-deploy-database-schema-changes-safely-with-gradual-deployments)
- [336: How does RPC over service bindings work under the hood?](#336-how-does-rpc-over-service-bindings-work-under-the-hood)
- [337: How do you manage the lifetime of RPC stubs?](#337-how-do-you-manage-the-lifetime-of-rpc-stubs)
- [338: What is Workers for Platforms?](#338-what-is-workers-for-platforms)
- [339: How would you design a multi-tenant SaaS on Cloudflare?](#339-how-would-you-design-a-multi-tenant-saas-on-cloudflare)
- [340: How do you protect a Worker from server-side request forgery?](#340-how-do-you-protect-a-worker-from-server-side-request-forgery)
- [341: Why should you compare secrets with timingSafeEqual?](#341-why-should-you-compare-secrets-with-timingsafeequal)
- [342: How do you process files larger than the Worker memory limit?](#342-how-do-you-process-files-larger-than-the-worker-memory-limit)
- [343: What do you do when a task needs more CPU than a Worker allows?](#343-what-do-you-do-when-a-task-needs-more-cpu-than-a-worker-allows)
- [344: How do you handle fan-out to many subrequests in one Worker?](#344-how-do-you-handle-fan-out-to-many-subrequests-in-one-worker)
- [345: How do you avoid request waterfalls in a Worker?](#345-how-do-you-avoid-request-waterfalls-in-a-worker)
- [346: How do you implement stale-while-revalidate yourself in a Worker?](#346-how-do-you-implement-stale-while-revalidate-yourself-in-a-worker)
- [347: What problems come from the Cache API being local to one data center?](#347-what-problems-come-from-the-cache-api-being-local-to-one-data-center)
- [348: What is cache poisoning and how do you prevent it on Cloudflare?](#348-what-is-cache-poisoning-and-how-do-you-prevent-it-on-cloudflare)
- [349: What is web cache deception and what does Cache Deception Armor do?](#349-what-is-web-cache-deception-and-what-does-cache-deception-armor-do)
- [350: How can you cache content for authenticated users safely?](#350-how-can-you-cache-content-for-authenticated-users-safely)
- [351: How do you purge cache efficiently at scale?](#351-how-do-you-purge-cache-efficiently-at-scale)
- [352: What is Regional Tiered Cache and when does it help?](#352-what-is-regional-tiered-cache-and-when-does-it-help)
- [353: How do you compare Cache Reserve with serving files from R2 directly?](#353-how-do-you-compare-cache-reserve-with-serving-files-from-r2-directly)
- [354: How do you design a highly available origin setup behind Cloudflare?](#354-how-do-you-design-a-highly-available-origin-setup-behind-cloudflare)
- [355: How does multi-provider DNS work with Cloudflare?](#355-how-does-multi-provider-dns-work-with-cloudflare)
- [356: What is Keyless SSL?](#356-what-is-keyless-ssl)
- [357: Does Cloudflare support post-quantum cryptography?](#357-does-cloudflare-support-post-quantum-cryptography)
- [358: What is Encrypted Client Hello?](#358-what-is-encrypted-client-hello)
- [359: How does Cloudflare's DDoS protection work internally?](#359-how-does-cloudflares-ddos-protection-work-internally)
- [360: How do you respond to an ongoing Layer 7 DDoS attack?](#360-how-do-you-respond-to-an-ongoing-layer-7-ddos-attack)
- [361: How do you tune the WAF without blocking real users?](#361-how-do-you-tune-the-waf-without-blocking-real-users)
- [362: How does Cloudflare tell bots from humans?](#362-how-does-cloudflare-tell-bots-from-humans)
- [363: How would you protect a login endpoint from credential stuffing?](#363-how-would-you-protect-a-login-endpoint-from-credential-stuffing)
- [364: How do you design API protection with Cloudflare?](#364-how-do-you-design-api-protection-with-cloudflare)
- [365: How would you replace a company VPN with Cloudflare Zero Trust?](#365-how-would-you-replace-a-company-vpn-with-cloudflare-zero-trust)
- [366: Why should an app behind Access still check the Access JWT?](#366-why-should-an-app-behind-access-still-check-the-access-jwt)
- [367: What problems come up with TLS inspection in Gateway?](#367-what-problems-come-up-with-tls-inspection-in-gateway)
- [368: What is the Data Localization Suite?](#368-what-is-the-data-localization-suite)
- [369: How do you build observability for Workers at scale?](#369-how-do-you-build-observability-for-workers-at-scale)
- [370: How do you find the cause of an error a user reports on a Worker?](#370-how-do-you-find-the-cause-of-an-error-a-user-reports-on-a-worker)
- [371: What does a good testing strategy for a Workers app look like?](#371-what-does-a-good-testing-strategy-for-a-workers-app-look-like)
- [372: How do you test Durable Objects and Workflows?](#372-how-do-you-test-durable-objects-and-workflows)
- [373: What differences between local and production can surprise you?](#373-what-differences-between-local-and-production-can-surprise-you)
- [374: How do you split infrastructure between Wrangler and Terraform?](#374-how-do-you-split-infrastructure-between-wrangler-and-terraform)
- [375: How do you rotate secrets used by Workers without downtime?](#375-how-do-you-rotate-secrets-used-by-workers-without-downtime)
- [376: Where does Workers cost usually come from, and how do you reduce it?](#376-where-does-workers-cost-usually-come-from-and-how-do-you-reduce-it)
- [377: How do you keep costs low for Durable Objects holding many WebSockets?](#377-how-do-you-keep-costs-low-for-durable-objects-holding-many-websockets)
- [378: How do you lower R2 costs for many small objects?](#378-how-do-you-lower-r2-costs-for-many-small-objects)
- [379: When would you pick Containers over Workers?](#379-when-would-you-pick-containers-over-workers)
- [380: How are Cloudflare Containers controlled from a Worker?](#380-how-are-cloudflare-containers-controlled-from-a-worker)
- [381: How would you port an Express app to Workers?](#381-how-would-you-port-an-express-app-to-workers)
- [382: How do you use WebAssembly in a Worker?](#382-how-do-you-use-webassembly-in-a-worker)
- [383: How do Python Workers work?](#383-how-do-python-workers-work)
- [384: How would you build a collaborative document editor on Cloudflare?](#384-how-would-you-build-a-collaborative-document-editor-on-cloudflare)
- [385: How would you design a URL shortener on Cloudflare?](#385-how-would-you-design-a-url-shortener-on-cloudflare)
- [386: How would you design an image service with R2 and Cloudflare Images?](#386-how-would-you-design-an-image-service-with-r2-and-cloudflare-images)
- [387: How would you build a global leaderboard?](#387-how-would-you-build-a-global-leaderboard)
- [388: How do you choose between globally exact and approximate rate limiting?](#388-how-do-you-choose-between-globally-exact-and-approximate-rate-limiting)
- [389: How would you manage user sessions on Workers?](#389-how-would-you-manage-user-sessions-on-workers)
- [390: How do you verify JWTs from an identity provider efficiently at the edge?](#390-how-do-you-verify-jwts-from-an-identity-provider-efficiently-at-the-edge)
- [391: How do you run A/B tests at the edge without breaking caching?](#391-how-do-you-run-ab-tests-at-the-edge-without-breaking-caching)
- [392: How can you improve SEO for a single-page app using Workers?](#392-how-can-you-improve-seo-for-a-single-page-app-using-workers)
- [393: How do you accept uploads larger than the request body limit?](#393-how-do-you-accept-uploads-larger-than-the-request-body-limit)
- [394: What timeouts should you know about when proxying through Cloudflare?](#394-what-timeouts-should-you-know-about-when-proxying-through-cloudflare)
- [395: How would you build a RAG system entirely on Cloudflare?](#395-how-would-you-build-a-rag-system-entirely-on-cloudflare)
- [396: How do Agents built with the Agents SDK keep state?](#396-how-do-agents-built-with-the-agents-sdk-keep-state)
- [397: What AI Gateway features matter in production?](#397-what-ai-gateway-features-matter-in-production)
- [398: How can you control AI crawlers that scrape your site?](#398-how-can-you-control-ai-crawlers-that-scrape-your-site)
- [399: What is Firewall for AI?](#399-what-is-firewall-for-ai)
- [400: How do you choose a database strategy for a global app on Cloudflare?](#400-how-do-you-choose-a-database-strategy-for-a-global-app-on-cloudflare)
- [401: How would you build an event-driven pipeline with Cloudflare products?](#401-how-would-you-build-an-event-driven-pipeline-with-cloudflare-products)
- [402: How do you implement idempotency keys for an API on Workers?](#402-how-do-you-implement-idempotency-keys-for-an-api-on-workers)
- [403: How would you process payments reliably on Cloudflare?](#403-how-would-you-process-payments-reliably-on-cloudflare)
- [404: How do you handle incoming webhooks reliably?](#404-how-do-you-handle-incoming-webhooks-reliably)
- [405: How do you stop cron jobs from overlapping?](#405-how-do-you-stop-cron-jobs-from-overlapping)
- [406: How do you broadcast a message to millions of WebSocket clients?](#406-how-do-you-broadcast-a-message-to-millions-of-websocket-clients)
- [407: Why does backpressure matter in Worker streams?](#407-why-does-backpressure-matter-in-worker-streams)
- [408: Does HTMLRewriter buffer the whole page?](#408-does-htmlrewriter-buffer-the-whole-page)
- [409: How can a Worker call an origin that only allows specific clients?](#409-how-can-a-worker-call-an-origin-that-only-allows-specific-clients)
- [410: How do Workers routes decide which Worker runs?](#410-how-do-workers-routes-decide-which-worker-runs)
- [411: What is orange-to-orange (O2O)?](#411-what-is-orange-to-orange-o2o)
- [412: How does Cloudflare connect to your origin, and what can you tune?](#412-how-does-cloudflare-connect-to-your-origin-and-what-can-you-tune)
- [413: A site behind Cloudflare shows error 522. How do you debug it?](#413-a-site-behind-cloudflare-shows-error-522-how-do-you-debug-it)
- [414: Your cache hit ratio dropped suddenly. How do you investigate?](#414-your-cache-hit-ratio-dropped-suddenly-how-do-you-investigate)
- [415: After a deploy, a Worker starts failing with "exceeded CPU" errors. What do you do?](#415-after-a-deploy-a-worker-starts-failing-with-exceeded-cpu-errors-what-do-you-do)
- [416: Users report a redirect loop on a site behind Cloudflare. What are the likely causes?](#416-users-report-a-redirect-loop-on-a-site-behind-cloudflare-what-are-the-likely-causes)
- [417: D1 queries became slow as data grew. How do you fix it?](#417-d1-queries-became-slow-as-data-grew-how-do-you-fix-it)
- [418: Users say they sometimes see old data after saving. KV is used for storage. What is happening?](#418-users-say-they-sometimes-see-old-data-after-saving-kv-is-used-for-storage-what-is-happening)
- [419: How would you move from CloudFront and Lambda@Edge to Cloudflare?](#419-how-would-you-move-from-cloudfront-and-lambdaedge-to-cloudflare)
- [420: How do you move a Cloudflare Pages project to Workers?](#420-how-do-you-move-a-cloudflare-pages-project-to-workers)
- [421: What should you consider before moving a Postgres app to D1?](#421-what-should-you-consider-before-moving-a-postgres-app-to-d1)
- [422: How do you reduce lock-in when building on Cloudflare?](#422-how-do-you-reduce-lock-in-when-building-on-cloudflare)
- [423: How do you stay available if Cloudflare itself has an outage?](#423-how-do-you-stay-available-if-cloudflare-itself-has-an-outage)
- [424: How does Cloudflare help with PCI DSS compliance?](#424-how-does-cloudflare-help-with-pci-dss-compliance)
- [425: How would you design an API gateway on Workers?](#425-how-would-you-design-an-api-gateway-on-workers)
- [426: How would you track API usage per customer for billing?](#426-how-would-you-track-api-usage-per-customer-for-billing)
- [427: Which Cloudflare products would you pick for a new SaaS app and why?](#427-which-cloudflare-products-would-you-pick-for-a-new-saas-app-and-why)
- [428: What are the main limitations of the Cloudflare developer platform?](#428-what-are-the-main-limitations-of-the-cloudflare-developer-platform)
- [429: How do Workers handle compatibility dates when Cloudflare changes behavior?](#429-how-do-workers-handle-compatibility-dates-when-cloudflare-changes-behavior)
- [430: What happens to in-flight requests when you deploy a new Worker version?](#430-what-happens-to-in-flight-requests-when-you-deploy-a-new-worker-version)
- [431: How do you change a Durable Object's data format without breaking existing objects?](#431-how-do-you-change-a-durable-objects-data-format-without-breaking-existing-objects)
- [432: How do Durable Objects deal with requests from many locations at once?](#432-how-do-durable-objects-deal-with-requests-from-many-locations-at-once)
- [433: How does the Workers request lifecycle relate to isolates and processes?](#433-how-does-the-workers-request-lifecycle-relate-to-isolates-and-processes)
- [434: How would you load test a Worker?](#434-how-would-you-load-test-a-worker)
- [435: How do you secure secrets and bindings so a compromised dependency can't leak them?](#435-how-do-you-secure-secrets-and-bindings-so-a-compromised-dependency-cant-leak-them)
- [436: How do you prevent a Worker from being used as an open proxy?](#436-how-do-you-prevent-a-worker-from-being-used-as-an-open-proxy)
- [437: How would you guarantee ordering for related messages when Queues doesn't?](#437-how-would-you-guarantee-ordering-for-related-messages-when-queues-doesnt)
- [438: How do you avoid thundering herds when a popular cache entry expires?](#438-how-do-you-avoid-thundering-herds-when-a-popular-cache-entry-expires)
- [439: How would you serve user-specific data with very low latency worldwide?](#439-how-would-you-serve-user-specific-data-with-very-low-latency-worldwide)
- [440: How do you deal with clock and time issues in distributed Workers code?](#440-how-do-you-deal-with-clock-and-time-issues-in-distributed-workers-code)
- [441: How would you migrate a large monolith to Cloudflare step by step?](#441-how-would-you-migrate-a-large-monolith-to-cloudflare-step-by-step)
- [442: What are common mistakes when using Cloudflare in front of an existing app?](#442-what-are-common-mistakes-when-using-cloudflare-in-front-of-an-existing-app)
- [443: How would you design data retention and deletion (for example GDPR erasure) on Cloudflare?](#443-how-would-you-design-data-retention-and-deletion-for-example-gdpr-erasure-on-cloudflare)
- [444: How do you reason about Workers performance for a request that is slow?](#444-how-do-you-reason-about-workers-performance-for-a-request-that-is-slow)
- [445: How would you build real-time presence (who is online) for a large app?](#445-how-would-you-build-real-time-presence-who-is-online-for-a-large-app)
- [446: How do you keep Cloudflare configuration consistent across many zones?](#446-how-do-you-keep-cloudflare-configuration-consistent-across-many-zones)
- [447: What happens when a Worker's subrequest goes to an origin that is also behind Cloudflare in the same account?](#447-what-happens-when-a-workers-subrequest-goes-to-an-origin-that-is-also-behind-cloudflare-in-the-same-account)
- [448: How do you plan capacity for a Durable Objects based design?](#448-how-do-you-plan-capacity-for-a-durable-objects-based-design)
- [449: How do you decide whether logic should run in rules, Snippets or Workers?](#449-how-do-you-decide-whether-logic-should-run-in-rules-snippets-or-workers)
- [450: How would you explain Cloudflare's overall architecture in an interview?](#450-how-would-you-explain-cloudflares-overall-architecture-in-an-interview)

---

# Easy Questions (1-150)

## 1: What is Cloudflare?

Cloudflare is a company that runs one of the largest networks in the world and sells services on top of it. The best known ones are DNS, a CDN, DDoS protection and a web application firewall. It also has a developer platform (Workers, R2, D1, KV, Durable Objects, Queues, Workers AI) and Zero Trust products for securing company networks.

Most of these products work by putting Cloudflare between visitors and your server, so Cloudflare can cache, filter and speed up traffic before it reaches you.

## 2: How does Cloudflare act as a reverse proxy?

When a DNS record is proxied, the DNS answer for your domain points to Cloudflare IP addresses instead of your server. The visitor connects to the nearest Cloudflare data center, which then decides what to do: serve a cached copy, block the request, run a Worker or forward the request to your origin server.

Your origin only sees traffic coming from Cloudflare IPs, and visitors never learn the real origin IP (as long as you don't leak it some other way).

## 3: What is Anycast and why does Cloudflare use it?

With Anycast, the same IP address is announced from many locations at once. Internet routing (BGP) sends each visitor to the closest location in network terms.

Cloudflare announces the same IPs from every data center. This gives low latency because users hit a nearby city, and it spreads DDoS traffic across the whole network instead of letting it pile up in one place. If one data center goes offline, routes move to the next nearest one automatically.

## 4: What is an edge location or PoP?

A PoP (point of presence) is a data center where Cloudflare runs its servers. Cloudflare has PoPs in more than 330 cities. "The edge" means these locations, close to users, as opposed to your origin server that may sit in one region.

Every Cloudflare server runs every service, so caching, WAF and Workers all run in each PoP.

## 5: What happens when you add a website to Cloudflare?

You add the domain in the dashboard, and Cloudflare scans your existing DNS records and imports them. It then gives you two Cloudflare nameservers. You change the nameservers at your domain registrar to those two.

Once the change spreads and Cloudflare sees it, the zone becomes active. From then on Cloudflare answers DNS for your domain, and proxied records send traffic through Cloudflare.

## 6: What is a zone in Cloudflare?

A zone is a domain (for example `example.com`) that you manage in Cloudflare, together with its DNS records and all its settings: caching, SSL, firewall rules, page rules and so on. Most settings in the dashboard are per zone.

A Cloudflare account can hold many zones. Some products, like Workers, R2 and Zero Trust, live at the account level instead.

## 7: What is the difference between a full setup and a partial (CNAME) setup?

- **Full setup:** Cloudflare becomes the authoritative DNS provider. You change nameservers at the registrar. This is the default and works on every plan.
- **Partial (CNAME) setup:** you keep your existing DNS provider and create CNAME records there that point to Cloudflare (for example `www.example.com.cdn.cloudflare.net`). It is available on Business and Enterprise plans.

Partial setup is used when a company can't move its DNS, for example because another team or tool controls it.

## 8: What is the difference between a proxied record and a DNS-only record?

In the dashboard, a proxied record shows an orange cloud, and a DNS-only record shows a grey cloud.

- **Proxied (orange):** DNS returns Cloudflare IPs. Traffic goes through Cloudflare, so you get caching, WAF, DDoS protection and Workers. Your origin IP is hidden.
- **DNS-only (grey):** DNS returns your real IP. Cloudflare only answers the DNS query, and traffic goes straight to your server with none of the other features.

Use DNS-only for things the proxy can't handle, like a mail server or SSH on a custom port.

## 9: Which DNS records can be proxied?

Only `A`, `AAAA` and `CNAME` records can be proxied, because those are the ones that point to a host that handles web traffic. `MX`, `TXT`, `NS`, `SRV`, `CAA` and others are always DNS-only.

A common mistake is pointing an `MX` record at a hostname whose `A` record is proxied. Mail would then go to Cloudflare, which does not proxy SMTP, so the mail host needs its own DNS-only record.

## 10: Why do proxied records always show TTL as Auto?

For proxied records Cloudflare controls the answer, and the IPs it returns are its own Anycast addresses, which rarely change. Cloudflare sets the TTL to 300 seconds and shows it as "Auto". If you change your origin IP, the visitor's DNS cache doesn't matter because the change happens behind Cloudflare and takes effect right away.

For DNS-only records you can choose the TTL yourself.

## 11: What is CNAME flattening?

The DNS standard does not allow a `CNAME` at the root of a domain (the apex, like `example.com`), because the apex also needs `SOA` and `NS` records. CNAME flattening lets you create a CNAME at the apex anyway. Cloudflare follows the CNAME chain itself and returns the final `A`/`AAAA` addresses to the client.

This is useful when a hosting provider gives you a hostname (for example `myapp.herokuapp.com`) instead of a fixed IP.

## 12: What is DNSSEC and how do you enable it on Cloudflare?

DNSSEC signs DNS records with cryptographic keys so resolvers can check that an answer was not forged or changed on the way. It protects against DNS spoofing and cache poisoning.

On Cloudflare you turn it on in the DNS settings. Cloudflare then gives you a DS record, which you add at your registrar. If Cloudflare is also your registrar, it adds the DS record for you.

## 13: What is 1.1.1.1?

1.1.1.1 is Cloudflare's free public DNS resolver, the kind of DNS server your laptop or router uses to look up domain names. It focuses on speed and privacy: Cloudflare promises not to sell query data and deletes logs quickly.

It supports DNS over HTTPS and DNS over TLS. There are also variants that filter malware (`1.1.1.2`) or malware and adult content (`1.1.1.3`). It is a different product from Cloudflare's authoritative DNS, which answers questions about your own domains.

## 14: What is the Cloudflare CDN?

A CDN (content delivery network) stores copies of your files in many locations so users can download them from a nearby server. Cloudflare's CDN is turned on for every proxied record. When a request comes in, the PoP checks its cache. On a hit it returns the file directly; on a miss it fetches it from your origin, returns it and stores it for next time.

This lowers latency for users and reduces load and bandwidth costs on your origin.

## 15: What does Cloudflare cache by default?

By default Cloudflare caches responses based on the file extension in the URL. Static files like `.js`, `.css`, `.png`, `.jpg`, `.svg`, `.woff2`, `.pdf` and `.zip` are cached. HTML and JSON are not cached by default, because they are often dynamic or personalized.

Cloudflare also respects origin headers: a response with `Cache-Control: private`, `no-store` or a `Set-Cookie` header is not cached. To cache HTML or API responses you need a Cache Rule.

## 16: What does the cf-cache-status header tell you?

Cloudflare adds `cf-cache-status` to responses so you can see what the cache did:

- `HIT`: served from cache.
- `MISS`: not in cache, fetched from origin.
- `EXPIRED`: was in cache but stale, fetched again.
- `REVALIDATED`: stale copy checked with the origin and reused.
- `STALE` / `UPDATING`: stale copy served while the cache refreshes.
- `BYPASS`: cache skipped, for example because of a cookie or a rule.
- `DYNAMIC`: not eligible for caching (for example HTML with default settings).

```bash
curl -sI https://example.com/app.js | grep -i cf-cache-status
```

## 17: How can you purge the Cloudflare cache?

You can purge from the dashboard or the API in several ways:

- **Purge everything:** clears all cached files for the zone.
- **Purge by URL:** clears specific files. Available on every plan.
- **Purge by tag, hostname or prefix:** available on all plans now, used to clear groups of files.

```bash
curl -X POST "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/purge_cache" \
  -H "Authorization: Bearer $CF_API_TOKEN" \
  -H "Content-Type: application/json" \
  --data '{"files":["https://example.com/app.js"]}'
```

Purges spread across the whole network within seconds.

## 18: What is the difference between Edge Cache TTL and Browser Cache TTL?

- **Edge Cache TTL** is how long Cloudflare keeps a file in its own cache before checking the origin again.
- **Browser Cache TTL** is how long the visitor's browser keeps the file. Cloudflare sets this through the `Cache-Control` header it sends to the browser.

They can differ. A common setup is a long edge TTL (Cloudflare can purge its own cache any time) and a short browser TTL (you can't purge a user's browser).

## 19: What are Cache Rules?

Cache Rules let you change caching behavior for requests that match a filter expression. For example you can mark a path as eligible for cache, bypass cache for logged-in users, set an edge TTL, or change the cache key.

```text
When incoming requests match:
  (http.host eq "example.com" and starts_with(http.request.uri.path, "/blog/"))
Then:
  Cache eligibility: Eligible for cache
  Edge TTL: Ignore cache-control header, use 1 hour
```

Cache Rules are part of the Rules engine and replace the caching parts of the older Page Rules.

## 20: What are Page Rules and why are they considered legacy?

Page Rules were Cloudflare's original way of changing settings per URL pattern, such as forcing HTTPS, setting cache level or redirecting. Each rule matched a URL with wildcards and could apply several settings at once.

They are now legacy. Cloudflare split them into specific products: Cache Rules, Redirect Rules, Configuration Rules, Origin Rules and Transform Rules. These use the same expression language as the WAF and are more flexible. You will still meet Page Rules on older zones, but new setups should use the newer rules.

## 21: What is Development Mode?

Development Mode temporarily bypasses the Cloudflare cache for a zone, so every request goes to the origin and you can see your changes right away. It turns itself off after three hours.

It only affects caching. Security features like the WAF and DDoS protection still run.

## 22: What is Always Online?

Always Online serves a cached copy of your pages from the Internet Archive's Wayback Machine when your origin is down and Cloudflare can't reach it. Visitors see an older version of the page with a banner instead of an error.

It only works for pages the Internet Archive has crawled, and it does not help with dynamic or logged-in content.

## 23: What are the SSL/TLS encryption modes in Cloudflare?

The mode controls how Cloudflare connects to your origin:

- **Off:** no HTTPS at all.
- **Flexible:** HTTPS between visitor and Cloudflare, plain HTTP between Cloudflare and origin.
- **Full:** HTTPS to the origin, but Cloudflare accepts any certificate, even self-signed or expired.
- **Full (strict):** HTTPS to the origin with a valid certificate (public CA or Cloudflare Origin CA) matching the hostname.

Full (strict) is the recommended mode. Cloudflare also has an automatic mode that picks the most secure mode your origin supports.

## 24: Why is the Flexible SSL mode risky?

In Flexible mode the visitor sees a padlock, but traffic from Cloudflare to your server travels as plain HTTP over the internet. Anyone on that path can read or change it, so the padlock gives a false sense of security.

It also causes redirect loops: if the origin redirects HTTP to HTTPS, Cloudflare keeps fetching over HTTP and gets the redirect again forever. Install a certificate on the origin and use Full (strict) instead.

## 25: What is Universal SSL?

Universal SSL is a free certificate Cloudflare issues automatically for every active zone. It covers the apex domain and one level of subdomains (`example.com` and `*.example.com`) and is used for the connection between visitors and Cloudflare.

It does not cover deeper subdomains like `a.b.example.com`. For those you need Advanced Certificate Manager or Total TLS.

## 26: What is a Cloudflare Origin CA certificate?

An Origin CA certificate is a free certificate that Cloudflare issues for you to install on your origin server. It is signed by Cloudflare's own CA, so browsers don't trust it, but Cloudflare does. That makes it valid for Full (strict) mode as long as traffic always goes through the proxy.

You can give it a long lifetime (up to 15 years), so you don't have to renew it often. If you later turn off the proxy, browsers will show certificate errors.

## 27: What do Always Use HTTPS and HSTS do?

- **Always Use HTTPS** makes Cloudflare redirect every `http://` request to `https://` with a 301.
- **HSTS** (HTTP Strict Transport Security) adds the `Strict-Transport-Security` header, which tells browsers to only use HTTPS for your domain for a set time, even if the user types `http://`.

Turn on HSTS carefully. Once browsers store it, your site must keep working over HTTPS for the whole `max-age`, and with `preload` it is very hard to undo.

## 28: How do you set the minimum TLS version?

In the SSL/TLS edge certificate settings, you choose a minimum TLS version (1.0, 1.1, 1.2 or 1.3). Clients using older versions can't connect. Most sites today set 1.2, since 1.0 and 1.1 are deprecated and failing PCI DSS rules.

TLS 1.3 is on by default for the visitor connection and gives a faster handshake and stronger ciphers.

## 29: Does Cloudflare support HTTP/2 and HTTP/3?

Yes. HTTP/2 is on for all zones that use HTTPS. HTTP/3, which runs over QUIC on top of UDP, can be turned on with one toggle in the Network settings. HTTP/3 helps most on mobile and lossy networks because a lost packet doesn't block other streams and connection setup is faster.

These settings only affect the connection between the visitor and Cloudflare. Cloudflare can talk to your origin over HTTP/1.1 or HTTP/2 separately.

## 30: What is the Cloudflare WAF?

The WAF (web application firewall) inspects HTTP requests and blocks malicious ones before they reach your origin. It has:

- **Managed rules:** rule sets maintained by Cloudflare, like the Cloudflare Managed Ruleset and the OWASP Core Ruleset, that catch SQL injection, XSS and known CVEs.
- **Custom rules:** your own rules written in the Rules language, for example block a country or a path.
- **Rate limiting rules:** limit how often a client can hit a URL.

A basic free managed ruleset is on for every plan. The full managed rulesets need a paid plan.

## 31: How does Cloudflare protect against DDoS attacks?

DDoS protection is on for every plan with no extra cost and no bandwidth limit. Because Cloudflare uses Anycast, attack traffic is spread across hundreds of data centers. Each server runs automatic detection that finds attack patterns and drops the bad packets or requests, both at the network layer (L3/L4, like SYN floods) and the HTTP layer (L7).

You can tune the HTTP DDoS managed ruleset sensitivity and actions if it blocks legitimate traffic.

## 32: What is Under Attack Mode?

Under Attack Mode is an emergency setting that shows a challenge page to every visitor before they reach your site. Real browsers pass it automatically after a few seconds, while many simple bots and attack scripts can't.

Use it only during an active Layer 7 attack, because it adds a delay for every visitor and can break APIs and other non-browser clients. Turning it on for specific paths with a rule is better than for the whole zone.

## 33: What types of challenges can Cloudflare show to visitors?

- **Managed Challenge:** the recommended option. Cloudflare decides what to do based on the request, often a non-interactive check, and only asks for interaction if needed.
- **JS Challenge:** the browser must run a small JavaScript task. Bots without a JS engine fail.
- **Interactive Challenge:** the visitor must click a checkbox.

A visitor who passes gets a `cf_clearance` cookie, so they are not challenged again for a while.

## 34: What is Bot Fight Mode?

Bot Fight Mode is a free setting that detects traffic from known bots and slows them down or challenges them. It works on simple patterns and can't be skipped for specific paths, so it may block good automation like your own monitoring or API clients.

Paid plans get Super Bot Fight Mode with more control, and Enterprise gets Bot Management, which gives every request a bot score from 1 to 99 that you can use in rules.

## 35: What is Turnstile?

Turnstile is Cloudflare's CAPTCHA replacement. You add a small widget to your form, and it checks the visitor in the background without making them click on pictures. The widget gives the browser a token, which your server must verify with Cloudflare.

```html
<script
  src="https://challenges.cloudflare.com/turnstile/v0/api.js"
  async
  defer
></script>
<form method="POST" action="/signup">
  <div class="cf-turnstile" data-sitekey="YOUR_SITE_KEY"></div>
  <button>Sign up</button>
</form>
```

It is free and works on any site, even one that is not on Cloudflare.

## 36: What are IP Access Rules?

IP Access Rules let you allow, block or challenge traffic by IP address, IP range, ASN or country. They are simple and quick to add, for example to block an abusive IP right away.

For anything more complex, such as matching a country only on one path, use WAF custom rules, which can combine many fields. IP Lists can also be shared between rules.

## 37: What are rate limiting rules?

Rate limiting rules count requests that match a filter and take action when a client goes over a limit in a time window. For example, block an IP that sends more than 5 `POST` requests to `/login` in 10 seconds.

```text
If: http.request.uri.path eq "/login" and http.request.method eq "POST"
Same characteristics: IP
When rate exceeds: 5 requests per 10 seconds
Then: Block for 1 minute
```

They protect against brute force, scraping and small floods. Higher plans can count by other things, like a header or an API key.

## 38: What are Redirect Rules, Transform Rules and Origin Rules?

- **Redirect Rules:** send the visitor to another URL with a 301/302, either one-off (single redirects) or from a big list (bulk redirects).
- **Transform Rules:** change the request or response on the way, such as rewriting the URL path or query, or adding and removing headers.
- **Origin Rules:** change where the request goes, such as overriding the host header, the DNS target or the destination port.

All of them run at the edge, so no request reaches your server just to be redirected or rewritten.

## 39: What are Bulk Redirects?

Bulk Redirects let you upload a list of many source-to-target URL pairs (thousands or more) and apply them with one rule. They are useful after a site migration where old URLs must point to new ones.

You create a Bulk Redirect List with the pairs and then a Bulk Redirect Rule that turns the list on. They are account level, so one list can cover several zones.

## 40: How does your origin server get the real visitor IP?

Because traffic comes from Cloudflare, the TCP connection on your origin shows a Cloudflare IP. Cloudflare passes the real client IP in headers:

- `CF-Connecting-IP`: the visitor's IP.
- `X-Forwarded-For`: the visitor's IP, appended to any existing value.

Configure your web server to trust these headers only from Cloudflare IP ranges, for example with `ngx_http_realip_module` in Nginx. Otherwise anyone could fake them by connecting directly.

## 41: What is the CF-Ray header?

`CF-Ray` is a unique ID Cloudflare adds to every request and response, like `8a1b2c3d4e5f6789-FRA`. The last part is the airport code of the data center that handled the request.

It helps with debugging: Cloudflare error pages show the Ray ID, you can search for it in logs, and Cloudflare support asks for it when you open a ticket.

## 42: What is the CF-IPCountry header?

When IP Geolocation is turned on, Cloudflare adds `CF-IPCountry` to requests sent to the origin. It holds the visitor's two-letter country code, like `US` or `DE`. `T1` means Tor, and `XX` means unknown.

Your app can use it to pick a language or show local prices without its own geo lookup. In Workers you get the same data, plus more, from `request.cf.country`.

## 43: What plans does Cloudflare offer?

Zone plans are Free, Pro, Business and Enterprise. Free includes DNS, CDN, Universal SSL, unmetered DDoS protection and basic WAF. Pro adds the managed WAF rulesets and image tools. Business adds things like custom SSL and a 100% uptime SLA. Enterprise adds Bot Management, dedicated support and custom contracts.

Developer products like Workers, R2 and D1 are billed separately at the account level, with a free tier and a Workers Paid plan.

## 44: What is the difference between an API token and the Global API Key?

- **API token:** you create it with only the permissions it needs (for example "Zone DNS Edit" on one zone) and can limit it by IP and expiry date. You send it as `Authorization: Bearer <token>`.
- **Global API Key:** an old style key with full access to everything your user can do. It is sent with `X-Auth-Email` and `X-Auth-Key`.

Always use scoped API tokens. The Global API Key is legacy and dangerous if it leaks.

## 45: What is Cloudflare Workers?

Cloudflare Workers is a serverless platform that runs your JavaScript, TypeScript, Python or WebAssembly code in every Cloudflare data center. A Worker receives an HTTP request and returns a response, so it can act as a whole API, a full-stack app, or a layer in front of another server.

You don't choose regions or manage servers. You deploy once and the code runs close to every user, and you pay per request and CPU time.

## 46: How are Workers different from containers or AWS Lambda functions?

Workers run in V8 isolates, the same sandbox Chrome uses to separate browser tabs. Thousands of isolates share one process, and each one starts in a few milliseconds and uses little memory. Lambda and container platforms start a whole container or micro VM for each instance, which takes longer and uses more resources.

The trade-off: Workers don't give you a full Linux machine. You can't run any binary or open raw ports, and you work with Web standard APIs plus a Node.js compatibility layer. For full containers Cloudflare has a separate product, Containers.

## 47: Do Workers have cold starts?

Practically no. An isolate starts in a few milliseconds, and Cloudflare also starts loading your Worker during the TLS handshake, as soon as it sees the hostname in the SNI. By the time the HTTP request arrives, the Worker is usually ready.

A large script or heavy work in the global scope can still add some startup time, so keep top-level code small.

## 48: What does a basic Worker look like?

Workers use ES module syntax. You export a default object with handler methods; `fetch` handles HTTP requests.

```js
export default {
  async fetch(request, env, ctx) {
    return new Response("Hello from the edge!", {
      headers: { "content-type": "text/plain" },
    });
  },
};
```

The older Service Worker syntax (`addEventListener("fetch", ...)`) still runs but is legacy. New Workers should use modules, because bindings like D1 and Durable Objects need them.

## 49: What are the request, env and ctx parameters of the fetch handler?

- **request:** a standard `Request` object with the URL, method, headers, body, plus a Cloudflare specific `request.cf` object.
- **env:** your bindings: environment variables, secrets, KV namespaces, R2 buckets, D1 databases, Durable Objects, service bindings and so on.
- **ctx:** the execution context, with `ctx.waitUntil()` to keep work running after the response is sent and `ctx.passThroughOnException()` to fall back to the origin on errors.

You can also import env anywhere with `import { env } from "cloudflare:workers"`, which is handy in helper modules.

## 50: What is Wrangler?

Wrangler is the official command line tool for Workers. You use it to create projects, run them locally, deploy them, manage secrets, create KV namespaces, R2 buckets and D1 databases, run migrations and stream logs. The current major version is Wrangler 4.

```bash
npx wrangler dev        # run locally
npx wrangler deploy     # deploy to Cloudflare
npx wrangler tail       # stream live logs
```

Install it as a dev dependency in each project so everyone uses the same version.

## 51: How do you create a new Workers project?

Use C3 (create-cloudflare), which scaffolds a project from a template and can set up a framework like React, Astro or Hono.

```bash
npm create cloudflare@latest my-worker
cd my-worker
npm run dev
```

It creates the Wrangler config, a `src/index.ts` (or `.js`), `package.json` with Wrangler installed, and can deploy right away if you want.

## 52: What does a basic Wrangler configuration file look like?

New projects use `wrangler.jsonc` (JSON with comments). `wrangler.toml` still works and has the same options.

```jsonc
{
  "$schema": "node_modules/wrangler/config-schema.json",
  "name": "my-worker",
  "main": "src/index.js",
  "compatibility_date": "2026-11-01",
  "vars": { "API_URL": "https://api.example.com" },
  "kv_namespaces": [{ "binding": "CACHE", "id": "<namespace-id>" }],
  "observability": { "enabled": true },
}
```

`name` is the Worker name, `main` is the entry file, and the rest declares bindings and settings.

## 53: What is compatibility_date?

`compatibility_date` pins the runtime behavior of your Worker to a date. When Cloudflare changes the runtime in a way that could break code, the change only applies to Workers whose compatibility date is on or after the date of that change.

This lets Cloudflare update the runtime without breaking old Workers. Set it to today's date for a new project and move it forward on purpose, after testing. `compatibility_flags` turn single features on or off, for example `nodejs_compat`.

## 54: How do you run a Worker locally?

Run `npx wrangler dev`. It starts your Worker in workerd, the open source Workers runtime, on `http://localhost:8787`, and reloads it when files change. Bindings like KV, R2, D1 and Durable Objects are simulated locally with data stored in a `.wrangler` folder.

In Wrangler 4 local mode is the default. You can mark single bindings as remote to use real resources on Cloudflare while the code runs locally.

## 55: How do you deploy a Worker?

Run `npx wrangler deploy`. Wrangler bundles your code with esbuild, uploads it with its config, and the new version goes live across the network within seconds.

```bash
npx wrangler deploy
# Uploaded my-worker
# Deployed my-worker triggers
#   https://my-worker.my-subdomain.workers.dev
```

You can also connect a Git repository with Workers Builds so every push to the main branch deploys automatically.

## 56: What is the workers.dev subdomain?

Each account gets a free subdomain like `my-account.workers.dev`. Every Worker can be reached at `<worker-name>.<subdomain>.workers.dev` without owning a domain, which is handy for testing and internal tools.

You can turn it off per Worker with `"workers_dev": false` when you only want the Worker on your own domain. Preview URLs for each version are also served on `workers.dev`.

## 57: What is the difference between a Route and a Custom Domain for a Worker?

- **Custom Domain:** the Worker is the origin for a whole hostname, like `api.example.com`. Cloudflare creates the DNS record and certificate for you. Nothing else sits behind it.
- **Route:** a URL pattern on an existing proxied zone, like `example.com/api/*`. The Worker runs in front of your existing origin and can call `fetch(request)` to pass the request through.

Use a Custom Domain when the Worker is the app. Use a Route when the Worker adds logic in front of another server.

```jsonc
{
  "routes": [
    { "pattern": "api.example.com", "custom_domain": true },
    { "pattern": "example.com/blog/*", "zone_name": "example.com" },
  ],
}
```

## 58: How do you set environment variables in a Worker?

Put plain text values in `vars` in the Wrangler config. They show up on `env`.

```jsonc
{ "vars": { "APP_ENV": "production", "MAX_ITEMS": "50" } }
```

```js
export default {
  async fetch(request, env) {
    return new Response(`Running in ${env.APP_ENV}`);
  },
};
```

Do not store secrets in `vars`, because the config file is usually committed to Git and the values are visible in the dashboard.

## 59: How do you store secrets for a Worker?

Use Wrangler secrets. They are encrypted and never shown again after you set them, but they appear on `env` like normal variables.

```bash
npx wrangler secret put STRIPE_KEY
```

For local development put them in a `.dev.vars` (or `.env`) file next to your config and add it to `.gitignore`.

```text
STRIPE_KEY=sk_test_123
```

For secrets shared by many Workers, Cloudflare also offers Secrets Store at the account level.

## 60: What is a binding?

A binding connects your Worker to a resource or a Cloudflare service. You declare it in the config with a name, and it appears on `env` as an object with methods. There are bindings for KV, R2, D1, Durable Objects, Queues, Workers AI, Vectorize, Hyperdrive, other Workers (service bindings), static assets and more.

Bindings have no URL or API key to manage. Access is granted by the platform, so the code can't leak a credential, and calls are fast because they stay inside Cloudflare.

## 61: Which APIs can you use inside a Worker?

Workers use Web standard APIs, the same as browsers: `fetch`, `Request`, `Response`, `Headers`, `URL`, `URLSearchParams`, Streams, `TextEncoder`, `crypto.subtle`, `crypto.randomUUID()`, `WebSocket`, `structuredClone`, `setTimeout` and the Cache API.

With Node.js compatibility you also get many Node modules like `node:buffer`, `node:crypto`, `node:events`, `node:stream`, `node:path` and `AsyncLocalStorage`. Things like `node:fs` are only partly supported, because there is no real disk.

## 62: How do you return JSON from a Worker?

Use `Response.json()`, which stringifies the data and sets `content-type: application/json`.

```js
export default {
  async fetch(request) {
    const user = { id: 1, name: "Ana" };
    return Response.json(user, { status: 200 });
  },
};
```

## 63: How do you read a JSON request body in a Worker?

Call `await request.json()`. Check the method first and handle bad JSON, because `json()` throws on invalid input.

```js
export default {
  async fetch(request) {
    if (request.method !== "POST") {
      return new Response("Method not allowed", { status: 405 });
    }
    let body;
    try {
      body = await request.json();
    } catch {
      return new Response("Invalid JSON", { status: 400 });
    }
    return Response.json({ received: body });
  },
};
```

The body is a stream and can only be read once. Use `request.clone()` if you need to read it twice.

## 64: How do you handle different routes in a plain Worker?

Parse the URL and branch on the method and path. For bigger apps use a router library such as Hono.

```js
export default {
  async fetch(request) {
    const url = new URL(request.url);
    if (request.method === "GET" && url.pathname === "/health") {
      return new Response("ok");
    }
    if (request.method === "GET" && url.pathname.startsWith("/users/")) {
      const id = url.pathname.split("/")[2];
      return Response.json({ id });
    }
    return new Response("Not found", { status: 404 });
  },
};
```

The standard `URLPattern` API is also available for matching paths with parameters.

## 65: What is the request.cf object?

`request.cf` holds extra data Cloudflare adds about the incoming request: `country`, `city`, `region`, `continent`, `latitude`, `longitude`, `timezone`, `colo` (the data center code), `asn`, `asOrganization`, `httpProtocol`, `tlsVersion` and more. Bot Management data is there too on plans that have it.

```js
export default {
  async fetch(request) {
    const { country, city, colo } = request.cf ?? {};
    return new Response(`Hi from ${city}, ${country} (served by ${colo})`);
  },
};
```

It is not present in every context (for example during some local tests), so guard against `undefined`.

## 66: How do you call another API from a Worker?

Use the global `fetch()`, the same as in a browser. Calls made from a Worker are called subrequests.

```js
export default {
  async fetch(request, env) {
    const res = await fetch("https://api.github.com/repos/cloudflare/workerd", {
      headers: { "user-agent": "my-worker" },
    });
    if (!res.ok) return new Response("Upstream error", { status: 502 });
    const repo = await res.json();
    return Response.json({ stars: repo.stargazers_count });
  },
};
```

There are limits on subrequests per invocation: 50 on the Free plan and much higher on Paid.

## 67: What does ctx.waitUntil do?

`ctx.waitUntil(promise)` tells the runtime to keep the Worker alive until the promise settles, even after the response has been returned. Use it for work the user shouldn't wait for, like logging, analytics or writing to a cache.

```js
export default {
  async fetch(request, env, ctx) {
    const response = new Response("Saved");
    ctx.waitUntil(
      fetch("https://logs.example.com", {
        method: "POST",
        body: JSON.stringify({ url: request.url, at: Date.now() }),
      }),
    );
    return response;
  },
};
```

Without it, the runtime may cancel unfinished promises once the response is sent. Work in `waitUntil` has a time limit of about 30 seconds after the response.

## 68: What are Cron Triggers?

Cron Triggers run a Worker on a schedule. You list cron expressions in the config and add a `scheduled` handler.

```jsonc
{ "triggers": { "crons": ["0 * * * *", "*/15 * * * *"] } }
```

```js
export default {
  async scheduled(controller, env, ctx) {
    if (controller.cron === "0 * * * *") {
      ctx.waitUntil(cleanupOldRows(env));
    }
  },
};
```

Times are in UTC. Use them for cleanup jobs, reports or syncing data. You can test them locally with `wrangler dev --test-scheduled`.

## 69: What are the main limits of the Workers Free plan?

- 100,000 requests per day across the account.
- 10 ms of CPU time per request.
- 50 subrequests per request.
- 128 MB of memory per isolate.
- A smaller script size limit than Paid.

Free is fine for hobby projects and testing. When you go over the daily request limit, requests fail with an error (or go to the origin, if you set the route to fail open).

## 70: What is the difference between CPU time and wall-clock time in Workers?

CPU time is the time your code actually runs on the processor. Wall-clock time is the total time from start to finish, including time spent waiting for `fetch`, KV, D1 or other I/O.

Workers bill and limit CPU time, not waiting time. A Worker that waits 2 seconds for a slow API but uses 3 ms of CPU only counts 3 ms. That makes Workers cheap for I/O heavy code like proxies and API glue.

## 71: How is Workers Paid priced?

The Workers Paid plan has a small monthly minimum ($5) that includes 10 million requests and 30 million CPU milliseconds per month. Usage above that is billed per million requests and per million CPU milliseconds. There are no charges for bandwidth or for time spent waiting on I/O.

The Paid plan also raises limits: default 30 seconds of CPU per request (configurable up to 5 minutes), more subrequests and bigger scripts.

## 72: Which languages can you use with Workers?

- **JavaScript and TypeScript:** first class, run directly on V8.
- **Python:** supported natively through Pyodide, with many popular packages.
- **Rust:** through the `workers-rs` crate, compiled to WebAssembly.
- **Other languages** that compile to WebAssembly, such as C, C++, Go or Kotlin, with more setup.

JavaScript and TypeScript have the best support, the most examples and the smallest startup cost.

## 73: How do you use TypeScript with Workers?

Wrangler bundles TypeScript out of the box, so you can write `src/index.ts` without any build setup. Run `wrangler types` to generate a `worker-configuration.d.ts` file with an `Env` type built from your bindings and the runtime types that match your compatibility date.

```ts
export default {
  async fetch(request, env, ctx): Promise<Response> {
    const value = await env.CACHE.get("greeting");
    return new Response(value ?? "none");
  },
} satisfies ExportedHandler<Env>;
```

Re-run `wrangler types` after changing bindings. The older `@cloudflare/workers-types` package is replaced by this generated file.

## 74: What is the nodejs_compat flag?

`nodejs_compat` turns on the Node.js compatibility layer, so you can import built-in modules like `node:buffer`, `node:crypto`, `node:stream` and `node:async_hooks`, and use many npm packages that depend on them.

For Workers with a compatibility date of August 4, 2026 or later, Node.js compatibility is on by default. For older dates you add it yourself:

```jsonc
{
  "compatibility_date": "2026-03-01",
  "compatibility_flags": ["nodejs_compat"],
}
```

You can opt out with the `no_nodejs_compat` flag if you don't want it.

## 75: How do you see logs from a deployed Worker?

- Use `console.log()` in your code.
- Run `npx wrangler tail` to stream live logs and exceptions from production to your terminal. You can filter by status, method or IP.
- Turn on Workers Logs in the config to store logs and search them in the dashboard.

```bash
npx wrangler tail my-worker --status error
```

## 76: What is Workers Logs (observability)?

Workers Logs stores the `console.log` output and invocation details of your Worker, and lets you search and filter them in the dashboard. You turn it on in the config:

```jsonc
{
  "observability": {
    "enabled": true,
    "head_sampling_rate": 1,
  },
}
```

Logs are kept for a few days (7 days on Paid). For high traffic Workers you can lower `head_sampling_rate` to log only a share of requests and save cost. For longer retention you send logs elsewhere with Logpush or a Tail Worker.

## 77: What is Workers KV?

Workers KV is a global key-value store. You write a value once, and it can be read with low latency from every Cloudflare location, because hot keys are cached at the edge.

It is built for many reads and fewer writes: config, feature flags, cached API responses, redirects, session data. It is eventually consistent, so it is not a good fit for counters or anything that needs to see its own write immediately everywhere.

## 78: How do you read and write data in Workers KV?

Declare a KV binding, then use `get`, `put`, `delete` and `list`.

```js
export default {
  async fetch(request, env) {
    await env.SETTINGS.put("theme", "dark");
    const theme = await env.SETTINGS.get("theme"); // "dark"
    const user = await env.SETTINGS.get("user:1", { type: "json" });
    const { keys } = await env.SETTINGS.list({ prefix: "user:" });
    await env.SETTINGS.delete("old-key");
    return Response.json({ theme, user, count: keys.length });
  },
};
```

`get` returns `null` when the key doesn't exist. Create a namespace with `npx wrangler kv namespace create SETTINGS`.

## 79: What does eventual consistency mean in Workers KV?

After you write a key, other locations may still return the old value for up to about 60 seconds, because they read from a cache. The location that did the write usually sees the new value right away.

So KV is fine for data where a short delay is OK, like configuration or cached pages. For data where every reader must see the latest write, such as a bank balance or a rate limit counter, use Durable Objects or D1.

## 80: How do you make a KV key expire?

Pass `expirationTtl` (seconds from now) or `expiration` (a Unix timestamp in seconds) when you write. The minimum TTL is 60 seconds.

```js
await env.CACHE.put("session:abc", JSON.stringify({ userId: 1 }), {
  expirationTtl: 3600, // one hour
});
```

KV deletes expired keys automatically, so this works well for sessions and cached responses.

## 81: What is KV metadata?

When writing a key you can attach a small JSON object as metadata (up to 1024 bytes). `list()` returns it with each key, so you can show or filter data without reading every value.

```js
await env.FILES.put("file:42", fileContent, {
  metadata: { name: "report.pdf", size: 2048 },
});
const { value, metadata } = await env.FILES.getWithMetadata("file:42");
```

## 82: What is R2?

R2 is Cloudflare's object storage, similar to Amazon S3. You store files (objects) in buckets: images, videos, backups, user uploads, data exports. It has an S3 compatible API, so most S3 tools and SDKs work with it.

Its main selling point is that there are no egress fees: you pay for storage and operations, but not for the bandwidth when data is read out.

## 83: Why does it matter that R2 has no egress fees?

With S3 and most clouds, downloading data costs money per GB, and for public files or data shared with other clouds that can be the biggest part of the bill. R2 charges nothing for data leaving the bucket.

This makes R2 cheap for serving public assets, media, large downloads, or for keeping data that is read by services in other clouds. You still pay for storage per GB-month and for Class A (writes, lists) and Class B (reads) operations.

## 84: How do you upload and download a file with the R2 binding?

```js
export default {
  async fetch(request, env) {
    const key = new URL(request.url).pathname.slice(1);

    if (request.method === "PUT") {
      await env.BUCKET.put(key, request.body, {
        httpMetadata: {
          contentType:
            request.headers.get("content-type") ?? "application/octet-stream",
        },
      });
      return new Response("Uploaded", { status: 201 });
    }

    const object = await env.BUCKET.get(key);
    if (!object) return new Response("Not found", { status: 404 });

    const headers = new Headers();
    object.writeHttpMetadata(headers);
    headers.set("etag", object.httpEtag);
    return new Response(object.body, { headers });
  },
};
```

`put` accepts a stream, string, `ArrayBuffer` or `Blob`, so you can stream uploads without loading them into memory.

## 85: How do you use R2 with the AWS S3 SDK?

Create an R2 API token to get an access key ID and secret, then point the S3 client at your account's R2 endpoint with region `auto`.

```js
import { S3Client, PutObjectCommand } from "@aws-sdk/client-s3";

const s3 = new S3Client({
  region: "auto",
  endpoint: `https://${process.env.CF_ACCOUNT_ID}.r2.cloudflarestorage.com`,
  credentials: {
    accessKeyId: process.env.R2_ACCESS_KEY_ID,
    secretAccessKey: process.env.R2_SECRET_ACCESS_KEY,
  },
});

await s3.send(
  new PutObjectCommand({ Bucket: "uploads", Key: "hello.txt", Body: "Hi" }),
);
```

This is how you use R2 from a Node.js server outside Cloudflare. Inside a Worker the binding is simpler and faster.

## 86: How do you make R2 files public?

Two options:

- **Custom domain:** connect a domain from your Cloudflare account to the bucket, like `files.example.com`. You get caching, WAF and the rest of Cloudflare in front of it. This is the right choice for production.
- **r2.dev subdomain:** turn on a public `*.r2.dev` URL for the bucket. It is rate limited and meant only for testing.

Buckets are private by default. For private files, use a Worker that checks access or presigned URLs.

## 87: What is D1?

D1 is Cloudflare's serverless SQL database, built on SQLite. You create a database with Wrangler, bind it to a Worker and run SQL queries. It supports SQLite SQL, indexes, JSON functions and full-text search (FTS5).

It is a good fit for app data like users, posts and orders. Each database has a size limit (10 GB), so the design favors many smaller databases, for example one per tenant, over one huge database.

## 88: How do you query D1 from a Worker?

Use prepared statements with `?` placeholders and `bind()`, which protects against SQL injection.

```js
export default {
  async fetch(request, env) {
    const { results } = await env.DB.prepare(
      "SELECT id, title FROM posts WHERE author_id = ? ORDER BY created_at DESC LIMIT 10",
    )
      .bind(1)
      .all();

    const post = await env.DB.prepare("SELECT * FROM posts WHERE id = ?")
      .bind(5)
      .first();

    await env.DB.prepare("INSERT INTO posts (title, author_id) VALUES (?, ?)")
      .bind("Hello", 1)
      .run();

    return Response.json({ results, post });
  },
};
```

`all()` returns all rows, `first()` returns one row or `null`, and `run()` is for writes and returns metadata like `meta.changes`.

## 89: How do D1 migrations work?

Migrations are numbered `.sql` files in a `migrations` folder. Wrangler tracks which ones have been applied in a table inside the database.

```bash
npx wrangler d1 migrations create my-db add_posts_table
# edit migrations/0001_add_posts_table.sql
npx wrangler d1 migrations apply my-db --local
npx wrangler d1 migrations apply my-db --remote
```

Always test with `--local` first, then apply with `--remote` to the real database, ideally from CI before deploying the Worker code that needs the change.

## 90: What are Durable Objects?

A Durable Object is a small stateful server with a unique ID. Each object runs in one place at a time and handles its requests one after another, and it has its own private storage (a SQLite database). Every request for the same ID reaches the same instance, anywhere in the world.

That makes them good for anything that needs coordination: chat rooms, multiplayer games, collaborative editing, rate limiters, counters or one "actor" per user. You write them as a JavaScript class and call them from Workers.

## 91: What are Cloudflare Queues?

Queues is a message queue for Workers. A producer Worker sends messages, and a consumer Worker receives them in batches and processes them in the background. Messages are retried if processing fails, and can go to a dead letter queue after too many failures.

Use Queues to move slow work out of the request path: sending emails, resizing images, calling slow APIs, or buffering writes to a database.

## 92: What is Cloudflare Pages?

Cloudflare Pages is a platform for deploying static sites and full-stack apps from a Git repository. Every push builds and deploys the site, and every branch or pull request gets its own preview URL. Server code runs as Pages Functions, which are Workers under the hood.

Pages is still supported, but Cloudflare now recommends Workers with static assets for new projects, since Workers gets new features first. There is a guide to move Pages projects to Workers.

## 93: How do you serve static files from a Worker?

Use Workers Static Assets. Point `assets.directory` at your build output, and Cloudflare uploads and serves those files directly. Requests for files that exist never run your Worker code and are free.

```jsonc
{
  "name": "my-site",
  "main": "src/index.js",
  "compatibility_date": "2026-11-01",
  "assets": {
    "directory": "./dist",
    "binding": "ASSETS",
    "not_found_handling": "single-page-application",
  },
}
```

Your Worker handles everything else, such as `/api/*` routes. This replaces Workers Sites, which is deprecated.

## 94: What does not_found_handling do for static assets?

It controls what happens when a request doesn't match any file:

- `"single-page-application"`: serve `index.html` for unknown paths, so client side routing in React, Vue or Angular works.
- `"404-page"`: serve the nearest `404.html`.
- `"none"` (default): run the Worker if there is one, otherwise return 404.

With SPA mode, navigation requests go to `index.html`, while API calls still reach your Worker code.

## 95: What are Pages Functions?

Pages Functions are server-side handlers in a Pages project, placed in a `functions` folder. The file path becomes the route, like `functions/api/users/[id].js` for `/api/users/:id`.

```js
export async function onRequestGet(context) {
  const { id } = context.params;
  return Response.json({ id });
}
```

They run on Workers and have the same bindings. If you are moving to Workers with static assets, you replace this file-based routing with your own router or a framework.

## 96: What are preview deployments?

A preview deployment is a version of your app with its own URL that doesn't affect production. Pages creates one for every branch and pull request. Workers can upload a version without deploying it and give it a preview URL:

```bash
npx wrangler versions upload --preview-alias pr-42
# https://pr-42-my-worker.my-subdomain.workers.dev
```

Teams use preview URLs to test and review changes before merging.

## 97: What is Workers Builds?

Workers Builds is Cloudflare's built-in CI/CD for Workers. You connect a GitHub or GitLab repository, set the build and deploy commands, and every push builds the project on Cloudflare. Pushes to the production branch deploy, and other branches can upload preview versions.

It saves you from writing your own pipeline. If you already use GitHub Actions, the `cloudflare/wrangler-action` does the same job there.

## 98: How do you roll back a Worker deployment?

Cloudflare keeps a history of versions. You can roll back to an earlier one from the dashboard or with Wrangler:

```bash
npx wrangler deployments list
npx wrangler rollback            # back to the previous version
npx wrangler rollback <version-id>
```

A rollback only switches code and config. It doesn't undo changes to data, such as D1 migrations or KV writes, so plan schema changes to be backward compatible.

## 99: What is Workers AI?

Workers AI lets you run AI models on Cloudflare's GPUs from a Worker with a simple binding. It has a catalog of open models for text generation (Llama, Qwen, Mistral and others), embeddings, image generation, speech to text, translation and classification.

```js
export default {
  async fetch(request, env) {
    const result = await env.AI.run("@cf/meta/llama-3.1-8b-instruct-fp8", {
      prompt: "Explain DNS in one sentence.",
    });
    return Response.json(result);
  },
};
```

You pay per use in units called Neurons, with a free daily amount.

## 100: What is AI Gateway?

AI Gateway is a proxy that sits between your app and AI providers like OpenAI, Anthropic, Google or Workers AI. You change the base URL of your API calls to the gateway, and you get logs, analytics, caching of repeated prompts, rate limiting, retries, fallbacks between providers and cost tracking.

It works from any app, not only Workers, and needs very little code change.

## 101: What is Vectorize?

Vectorize is Cloudflare's vector database. You store embeddings (arrays of numbers that describe the meaning of text or images) and search for the closest matches. It is used for semantic search, recommendations and RAG (retrieval augmented generation) with Workers AI.

You create an index with a fixed number of dimensions and a distance metric (cosine, euclidean or dot product), bind it to a Worker, and call `insert`, `upsert` and `query`.

## 102: What is Hyperdrive?

Hyperdrive makes it fast to use an existing PostgreSQL or MySQL database from Workers. It keeps a pool of database connections open near your database and can cache read queries at the edge.

Without it, every Worker request would open a new TCP and TLS connection to a far away database, which adds many round trips. With Hyperdrive you use a normal driver like `pg` or `postgres` with the connection string from the binding.

## 103: What is Cloudflare Images?

Cloudflare Images stores, resizes and optimizes images. You can upload images to Cloudflare and define variants (like `thumbnail` or `hero`), or keep images on your own origin or R2 and transform them on the fly through URLs.

```text
https://example.com/cdn-cgi/image/width=400,quality=80,format=auto/uploads/photo.jpg
```

`format=auto` serves AVIF or WebP to browsers that support them, which cuts file sizes a lot.

## 104: What is Cloudflare Stream?

Stream is a video platform. You upload a video (or stream live), and Stream encodes it into several sizes, stores it and delivers it with adaptive bitrate streaming (HLS and DASH). It includes an embeddable player.

You pay by minutes stored and minutes watched, and you don't have to run your own encoding pipeline.

## 105: What is Email Routing?

Email Routing lets you create addresses on your domain, like `hello@example.com`, and forward incoming mail to an existing inbox such as Gmail. Cloudflare sets up the MX and SPF records for you. It is free.

You can also send mail to an Email Worker to handle it in code, for example to parse it, store it or reply. It only receives mail; to send mail from a Worker there is a separate send email binding.

## 106: What is Cloudflare Tunnel?

Cloudflare Tunnel connects a server to Cloudflare without opening any inbound ports. You run a small daemon, `cloudflared`, on the server, and it makes outbound connections to Cloudflare. Traffic for your hostname then flows through those connections.

```bash
cloudflared tunnel login
cloudflared tunnel create my-app
cloudflared tunnel route dns my-app app.example.com
cloudflared tunnel run --url http://localhost:3000 my-app
```

Your server can stay behind a firewall with no public IP, so attackers can't reach it directly. It is also a quick way to share a local app.

## 107: What is Cloudflare Access?

Access protects internal apps by putting a login in front of them. Instead of a VPN, users go to `app.example.com`, sign in with your identity provider (Google, Okta, Microsoft Entra ID, GitHub, one-time PIN), and Access checks your policies before letting them through.

Policies can check email, group, country, device posture and more. After login, Access sends a signed JWT to your app in the `Cf-Access-Jwt-Assertion` header, which the app should verify.

## 108: What is Cloudflare Zero Trust (Cloudflare One)?

Cloudflare One is Cloudflare's set of security products for companies, built on the Zero Trust idea: never trust a request just because it comes from inside the network, and check every user and device every time.

It includes Access (app login), Gateway (DNS and web filtering), the WARP client on devices, Tunnel, a CASB for SaaS apps, browser isolation, DLP and email security. Together they replace a classic VPN and on-site security boxes.

## 109: What is the WARP client?

WARP is an app for laptops and phones. For consumers it is a free VPN-like service that encrypts traffic to Cloudflare. In a company setup it enrolls the device in Zero Trust, sends its traffic through Gateway for filtering, and lets the user reach private networks behind Tunnel.

It also reports device posture, like OS version or disk encryption, which Access policies can check.

## 110: What is Cloudflare Gateway?

Gateway is a secure web gateway. It filters company traffic by DNS, HTTP and network rules. For example, it can block malware and phishing domains, block whole categories like gambling, or stop file uploads to personal cloud storage.

It works with the WARP client, or by pointing office DNS to Gateway resolvers.

## 111: What is Cloudflare Load Balancing?

Load Balancing spreads traffic across several origin servers (pools) and sends it away from unhealthy ones. You define pools of origins, health monitors, and a steering policy, for example:

- **Off / failover:** use pools in order.
- **Random** or **weighted:** spread traffic.
- **Geo steering:** send users to a region you choose.
- **Dynamic steering:** pick the pool with the lowest latency.
- **Proximity:** pick the closest pool by location.

It works at DNS level (DNS-only) or at the proxy level (proxied), and can do session affinity with a cookie.

## 112: What are health monitors in Load Balancing?

A health monitor regularly sends requests (HTTP, HTTPS or TCP) to each origin from several Cloudflare locations. If an origin fails the check, for example returns a 5xx or times out, it is marked unhealthy and traffic goes to the others. When it recovers, traffic comes back.

You can set the path, expected status codes, expected body text, interval and timeout. Health check notifications can alert you when an origin goes down.

## 113: What is Argo Smart Routing?

Argo Smart Routing sends traffic from Cloudflare to your origin over the fastest paths in Cloudflare's network, using live latency data, instead of normal internet routing. It avoids congested or slow routes and reuses open connections.

It is a paid add-on billed per GB and helps most for dynamic content that can't be cached and for users far from the origin.

## 114: What is Tiered Cache?

Without Tiered Cache, every data center that misses its cache goes to your origin. With Tiered Cache, lower tier data centers ask an upper tier data center first, and only the upper tier talks to the origin.

This raises the cache hit ratio and cuts origin load. Smart Tiered Cache picks the best upper tier for your origin automatically and is free.

## 115: What is Cache Reserve?

Cache Reserve is a long-term cache layer stored in R2. Normal edge caches drop files that are not requested often. With Cache Reserve, eligible files stay in R2, and Cloudflare serves them from there instead of going back to your origin.

It helps sites with a long tail of rarely used files, like big image libraries. It is paid by storage and operations.

## 116: What is Polish?

Polish is an image optimization feature on paid plans. When an image passes through Cloudflare, Polish can strip metadata and compress it, lossless or lossy, and can convert it to WebP when the browser supports it. You don't change your URLs or your code.

For resizing and more control, Cloudflare Images transformations are the more flexible tool.

## 117: Does Cloudflare compress responses?

Yes. Cloudflare compresses text responses (HTML, CSS, JS, JSON, SVG) with Brotli or gzip depending on what the browser supports, and can also use Zstandard for clients that support it. If your origin already sent compressed content, Cloudflare passes it through.

Compression Rules let you change which encodings are used for which requests. Images and videos are already compressed and are not compressed again.

## 118: What happened to Auto Minify?

Auto Minify removed whitespace and comments from HTML, CSS and JS on the fly. Cloudflare deprecated and removed it in 2024, because modern build tools already minify files and on-the-fly minification sometimes broke code.

Today you should minify in your build step with tools like Vite, esbuild or Terser.

## 119: What is Rocket Loader?

Rocket Loader changes how JavaScript loads on your pages. It defers all scripts until the page content has rendered, which can improve paint times on script heavy sites.

It rewrites your `<script>` tags, so it can break scripts that depend on a strict load order. Test it carefully, and add `data-cfasync="false"` to scripts it should skip.

## 120: What are Early Hints?

Early Hints is the HTTP `103` status. Cloudflare caches the `Link: rel=preload` and `rel=preconnect` headers from your responses and sends them as a `103 Early Hints` response before your origin has finished building the page. The browser can start downloading CSS, fonts or scripts during that wait.

It is a single toggle in the Speed settings and helps most on pages where the origin is slow to respond.

## 121: What is Zaraz?

Zaraz loads third-party tools like Google Analytics, Meta Pixel or chat widgets on Cloudflare's edge instead of in the visitor's browser. Your page loads one small script, and Zaraz sends data to the tools from the server side.

This makes pages faster and gives you more control over what data goes to third parties, including a built-in consent manager.

## 122: What is Cloudflare Web Analytics?

Web Analytics is a free, privacy-friendly analytics tool. It doesn't use cookies or track users across sites. It shows page views, visits, top pages, referrers, countries and Core Web Vitals.

For proxied sites you can turn it on with one click. For other sites you add a small JavaScript beacon to your pages.

## 123: What is Cloudflare Registrar?

Cloudflare Registrar lets you buy and renew domains at cost: you pay what the registry charges plus ICANN fees, with no markup. It includes free WHOIS privacy and DNSSEC setup.

Domains registered there must use Cloudflare for DNS. It is a common way to keep domain and DNS in one place.

## 124: What is Spectrum?

The normal Cloudflare proxy handles HTTP and HTTPS. Spectrum extends the proxy to any TCP or UDP application, such as game servers, SSH, MQTT, mail or custom protocols. Those apps get DDoS protection and a hidden origin IP.

It is available on paid plans, with more protocols and ports on Enterprise.

## 125: What is Magic Transit?

Magic Transit protects whole IP networks, not just websites. Cloudflare announces your IP ranges over BGP, receives all traffic for them, filters out DDoS attacks and forwards clean traffic to your data center through tunnels (GRE or IPsec).

It is used by companies with their own network and data centers, such as hosting providers, banks and game companies.

## 126: What is Waiting Room?

Waiting Room puts visitors in a virtual queue when your site gets more traffic than it can handle, like during a ticket sale or product launch. You set how many active users the site can take, and extra visitors see a waiting page until there is room. They keep their place in line with a cookie.

It protects the origin from crashing and gives users a fair, first come, first served experience.

## 127: What is Page Shield?

Page Shield watches the JavaScript and connections loaded by your pages in visitors' browsers. It alerts you when a new or changed script shows up, or when a script talks to a known malicious domain. This helps catch supply chain and Magecart style attacks, where a third-party script is changed to steal card data.

Higher plans can enforce a Content Security Policy based allowlist.

## 128: How do you call the Cloudflare API?

The API is a REST API at `https://api.cloudflare.com/client/v4/`. You authenticate with an API token in the `Authorization` header.

```bash
curl "https://api.cloudflare.com/client/v4/zones/$ZONE_ID/dns_records" \
  -H "Authorization: Bearer $CF_API_TOKEN"
```

Responses are JSON with `success`, `errors`, `messages` and `result` fields. Almost everything you can do in the dashboard can also be done through the API.

## 129: How do you use the official Cloudflare Node.js SDK?

Install the `cloudflare` package and create a client with an API token.

```js
import Cloudflare from "cloudflare";

const client = new Cloudflare({ apiToken: process.env.CLOUDFLARE_API_TOKEN });

const record = await client.dns.records.create({
  zone_id: process.env.ZONE_ID,
  type: "A",
  name: "app.example.com",
  content: "203.0.113.10",
  proxied: true,
  ttl: 1,
});

for await (const zone of client.zones.list()) {
  console.log(zone.name);
}
```

The SDK is generated from Cloudflare's OpenAPI spec, so method names follow the API paths. List methods return async iterators that handle paging.

## 130: Can you manage Cloudflare with Terraform?

Yes, with the official `cloudflare/cloudflare` provider. The current major version is v5, a rewrite generated from the API spec. It renamed many resources and attributes compared with v4, and Cloudflare provides a migration tool.

```hcl
resource "cloudflare_dns_record" "app" {
  zone_id = var.zone_id
  name    = "app.example.com"
  type    = "A"
  content = "203.0.113.10"
  proxied = true
  ttl     = 1
}
```

Managing DNS, rules and Workers settings in Terraform makes changes reviewable and repeatable.

## 131: What is the origin server?

The origin is your own server or service that holds the real content, for example an Nginx server, a Node.js app on a VM, an S3 bucket or a load balancer in AWS. Cloudflare sits in front of it and forwards requests that it can't answer from cache.

With Workers, the Worker itself can be the origin, and there may be no other server at all.

## 132: What do errors 520, 521, 522, 523 and 524 mean?

They all mean Cloudflare had a problem talking to your origin:

- **520:** the origin returned an empty, unknown or unexpected response.
- **521:** the origin refused the connection (web server down or firewall blocking Cloudflare IPs).
- **522:** the connection to the origin timed out.
- **523:** the origin is unreachable, often because of a wrong DNS record or routing.
- **524:** the connection worked but the origin took longer than 100 seconds to respond.

These are usually fixed on the origin side, not in Cloudflare.

## 133: What do errors 525 and 526 mean?

- **525 SSL handshake failed:** Cloudflare could not finish a TLS handshake with your origin, for example because the origin doesn't listen on 443 or has no matching cipher.
- **526 invalid SSL certificate:** you are in Full (strict) mode and the origin's certificate is expired, self-signed or for a different hostname.

Fix the origin certificate (for example install an Origin CA certificate) instead of lowering the SSL mode.

## 134: What do Cloudflare 1xxx errors mean?

1xxx errors come from Cloudflare itself, not your origin. Common ones:

- **1020 Access denied:** a firewall or WAF rule blocked the request.
- **1015 You are being rate limited:** a rate limiting rule was hit.
- **1101 Worker threw exception:** your Worker crashed.
- **1102 Worker exceeded resource limits:** CPU or memory limit reached.
- **1016 Origin DNS error:** Cloudflare can't resolve the origin hostname.

The Ray ID on the error page helps you find the request in Security Events or logs.

## 135: Can you customize Cloudflare error pages?

Yes. With custom error pages you can replace the default pages for 5xx errors, WAF blocks, challenges, rate limiting and more with your own HTML hosted on a URL. Cloudflare fetches and stores your page and fills in placeholders like the Ray ID.

You can also use Custom Error Rules or a Worker to return your own error response.

## 136: How are Workers different from Pages Functions?

Both run on the same runtime and use the same bindings. The differences:

- **Pages Functions** use file-based routing in the `functions` folder and are tied to a Pages project with Git-based previews.
- **Workers** give you one entry point, full control of the config, and every feature: Cron Triggers, Queues consumers, Durable Object classes, Tail Workers, Smart Placement and gradual deployments.

Workers with static assets now covers both static sites and full-stack apps, so new projects usually start there.

## 137: What are workerd and Miniflare?

- **workerd** is the open source runtime that powers Workers. It is the same code Cloudflare runs in production, so local behavior matches production closely. It can also be self-hosted.
- **Miniflare** is a library that wraps workerd and simulates Cloudflare resources like KV, R2, D1, Durable Objects and Queues for local development and tests.

`wrangler dev` and the Vitest integration use both under the hood, so you rarely call them directly.

## 138: What is Hono and why is it popular on Workers?

Hono is a small, fast web framework built on Web standard APIs. It runs on Workers, Deno, Bun and Node.js, has an Express-like router and middleware, and has good TypeScript support for bindings.

```js
import { Hono } from "hono";

const app = new Hono();

app.get("/users/:id", async (c) => {
  const user = await c.env.DB.prepare("SELECT * FROM users WHERE id = ?")
    .bind(c.req.param("id"))
    .first();
  return user ? c.json(user) : c.notFound();
});

export default app;
```

It is a common choice for APIs on Workers because it adds almost no overhead.

## 139: How do you see metrics for a Worker?

The Worker's page in the dashboard shows requests, errors, CPU time, wall time and subrequests over time, split by version. Workers Logs adds searchable logs and traces.

For custom metrics you can write data points to Workers Analytics Engine and query them with SQL, or send OpenTelemetry data to an external tool.

## 140: Does Cloudflare proxy WebSockets?

Yes. WebSocket connections through proxied records work on all plans. Cloudflare upgrades the connection and passes messages between the client and your origin.

Long connections can be closed when Cloudflare deploys updates to its servers, so clients should reconnect automatically. Workers and Durable Objects can also accept WebSockets themselves.

## 141: How do you make sure only Cloudflare can reach your origin?

If attackers find your origin IP they can skip Cloudflare. Ways to stop that:

- Allow only Cloudflare IP ranges in your origin firewall (Cloudflare publishes them at `https://www.cloudflare.com/ips/`).
- Use Authenticated Origin Pulls, so the origin only accepts connections with Cloudflare's client certificate.
- Best: use Cloudflare Tunnel, so the origin has no open inbound ports at all.

Also avoid leaking the IP through DNS-only records, old DNS history or emails sent from the same server.

## 142: How do accounts, members and roles work in Cloudflare?

An account holds zones and account-level products. You invite members by email and give them roles, such as Administrator, Super Administrator, DNS, Firewall, Workers Admin or read-only roles. Roles can be limited to some zones.

For automation, create API tokens with only the permissions they need rather than sharing a person's login. Enterprise accounts can use SSO for dashboard login.

## 143: What are audit logs in Cloudflare?

Audit logs record who changed what in the account and when: DNS edits, rule changes, Worker deploys, member changes, API token use. You can view them in the dashboard, query them through the API, or push them to a SIEM with Logpush.

They help with security reviews and with finding out which change broke something.

## 144: What is Cloudflare Radar?

Cloudflare Radar is a free public site that shows internet trends based on Cloudflare's traffic: attack trends, internet outages, traffic by country, browser and OS share, AI bot traffic and domain rankings. It also has an API.

It is useful for research and for checking whether an outage is local or affecting a whole country or network.

## 145: What is Browser Rendering?

Browser Rendering lets Workers control a headless Chrome browser running on Cloudflare. You can take screenshots, make PDFs, scrape pages that need JavaScript, or test web pages. It works with Puppeteer and Playwright through Cloudflare's forks, and has a simple REST API for common tasks.

You don't have to host and scale browsers yourself.

## 146: What are Cloudflare Containers?

Containers let you run Docker container images on Cloudflare's network, controlled from a Worker. Each container instance is tied to a Durable Object, so the Worker can start a container per user or per job and route requests to it.

They are for workloads that don't fit in an isolate: any language, native binaries, more memory or a full file system. Containers became generally available in 2026 and are billed by the CPU, memory and disk you actually use.

## 147: What is Workflows?

Workflows is a durable execution engine on Workers. You write a multi-step process as code, and each step's result is saved. If a step fails it is retried, and if the process is interrupted it continues from the last finished step instead of starting over.

Steps can sleep for minutes or days and can wait for an outside event, like a user approving something. It is used for signup flows, order processing, data pipelines and AI agents.

## 148: Does Cloudflare support IPv6?

Yes. IPv6 compatibility is on by default, so proxied hostnames get `AAAA` records with Cloudflare IPv6 addresses even when your origin only has IPv4. Cloudflare talks to your origin over whatever it supports.

This lets your site reach IPv6-only users without any change on your server.

## 149: What is Cloudflare's Agents SDK?

The Agents SDK (the `agents` npm package) helps you build AI agents on Workers. An `Agent` is a class built on top of Durable Objects, so each agent instance has its own state, SQL storage, scheduled tasks and WebSocket connections that survive between requests.

It also has helpers for chat apps, calling tools, and building MCP (Model Context Protocol) servers that AI clients can connect to.

## 150: What is Workers Analytics Engine?

Analytics Engine stores large numbers of data points written from Workers and lets you query them with SQL. You write points with a binding, without awaiting, so it adds almost no latency.

```js
env.METRICS.writeDataPoint({
  blobs: [request.cf?.country ?? "XX", new URL(request.url).pathname],
  doubles: [1, responseTimeMs],
  indexes: [customerId],
});
```

It is used for usage-based billing, per-customer analytics and custom dashboards. Data is sampled at high volume, so it is meant for analytics, not exact accounting.

# Moderate Questions (151-300)

## 151: How do you use the Cache API in a Worker?

`caches.default` is a cache in the current data center that your Worker can read and write directly. Check it first, and on a miss build the response and store it with `ctx.waitUntil`.

```js
export default {
  async fetch(request, env, ctx) {
    const cache = caches.default;
    let response = await cache.match(request);
    if (response) return response;

    const data = await env.DB.prepare("SELECT * FROM products").all();
    response = Response.json(data.results, {
      headers: { "cache-control": "public, max-age=300" },
    });
    ctx.waitUntil(cache.put(request, response.clone()));
    return response;
  },
};
```

Only `GET` requests can be cached, the response needs a `Cache-Control` header that allows caching, and the cache is local to one data center. `cache.put` does nothing on `workers.dev` hostnames, so test it on a custom domain.

## 152: How do you control caching of a fetch subrequest from a Worker?

Pass the `cf` option to `fetch`. It tells Cloudflare's cache how to treat the response from the origin.

```js
const response = await fetch("https://origin.example.com/api/products", {
  cf: {
    cacheEverything: true,
    cacheTtlByStatus: { "200-299": 300, 404: 30, "500-599": 0 },
  },
});
```

`cacheEverything` caches content types that are normally not cached, like JSON or HTML. `cacheTtl` sets one TTL for all statuses, and `cacheTtlByStatus` sets it per status range. This uses the zone's normal cache, so other features like Tiered Cache and purge work with it.

## 153: What is a cache key and how can you customize it?

The cache key decides which requests share a cached response. By default it is the full URL including the query string, plus the scheme and host.

With Cache Rules you can change it, for example ignore the query string, include only some query parameters, or add a header, cookie, device type or country to the key. A good key avoids storing many copies of the same file (for example because of `utm_` tracking parameters) while still keeping different content apart.

## 154: What are CDN-Cache-Control and Cloudflare-CDN-Cache-Control?

They are headers your origin can send to set caching for CDNs separately from browsers.

- `Cache-Control` applies to browsers and every cache on the way.
- `CDN-Cache-Control` applies to CDNs, including Cloudflare, but not browsers.
- `Cloudflare-CDN-Cache-Control` applies only to Cloudflare.

```text
Cache-Control: public, max-age=60
Cloudflare-CDN-Cache-Control: max-age=86400
```

Here browsers cache for 1 minute and Cloudflare for 1 day. Cloudflare removes the CDN headers before sending the response to the browser.

## 155: Does Cloudflare support stale-while-revalidate?

Yes. If your origin sends `Cache-Control: max-age=60, stale-while-revalidate=300`, Cloudflare serves the stale copy for up to 5 minutes after it expires while it fetches a fresh copy from the origin in the background. Users get a fast response and the cache updates itself.

`stale-if-error` is also supported, so Cloudflare can serve a stale copy when the origin returns errors. Cloudflare also serves stale content by default when the origin is down, unless you turn that off.

## 156: How do you cache HTML for anonymous users but not for logged-in users?

Create a Cache Rule that makes HTML eligible for cache, and add a condition that skips the cache when the session cookie is present.

```text
Rule 1 (bypass):
  If: http.cookie contains "session_id"
  Then: Bypass cache

Rule 2 (cache):
  If: http.host eq "example.com" and not starts_with(http.request.uri.path, "/account")
  Then: Eligible for cache, Edge TTL 10 minutes
```

Also make sure the origin doesn't send `Set-Cookie` on public pages, because responses with `Set-Cookie` are not cached.

## 157: How do you purge groups of files with cache tags?

Your origin adds a `Cache-Tag` header listing tags for each response. Later you purge all files with a tag in one call.

```text
Cache-Tag: product-42, category-shoes
```

```js
await fetch(
  `https://api.cloudflare.com/client/v4/zones/${ZONE_ID}/purge_cache`,
  {
    method: "POST",
    headers: {
      authorization: `Bearer ${process.env.CF_API_TOKEN}`,
      "content-type": "application/json",
    },
    body: JSON.stringify({ tags: ["product-42"] }),
  },
);
```

When product 42 changes, you purge its tag, and every page that showed it is cleared. Cloudflare strips the `Cache-Tag` header before it reaches visitors.

## 158: How does Cloudflare handle the Vary header?

Cloudflare mostly ignores `Vary` for caching, except `Vary: Accept-Encoding`, which it handles because it serves compressed versions itself. A `Vary: User-Agent` or `Vary: Cookie` from your origin will not create separate cached copies.

For images, Cloudflare can respect `Vary: Accept` on paid plans so WebP and AVIF versions are cached separately. For other cases, add the header or cookie to the cache key with a Cache Rule.

## 159: How do you ignore query strings in the cache key?

Use a Cache Rule with a custom cache key and set the query string option to ignore all, or to include or exclude certain parameters.

```text
If: starts_with(http.request.uri.path, "/static/")
Then:
  Eligible for cache
  Cache key > Query string: Ignore query string
```

Be careful: if a parameter actually changes the response (like `?page=2` or `?lang=de`), ignoring it will serve the wrong content.

## 160: How do Cloudflare TTLs interact with the origin's Cache-Control header?

By default Cloudflare respects the origin's headers. `max-age` or `s-maxage` set how long Cloudflare caches, and `no-store`, `private` or `no-cache` stop caching. If the origin sends no cache header, Cloudflare uses default TTLs based on the status code.

A Cache Rule can override this: "Ignore cache-control header and use this TTL" forces your value, while "Use cache-control header if present, use default otherwise" keeps the origin in charge. Edge TTL and Browser TTL can be set separately.

## 161: How do you debug a file that is never cached?

Check these in order:

1. `cf-cache-status`: `DYNAMIC` means it is not eligible (for example HTML without a Cache Rule). `BYPASS` means a rule, header or cookie skipped the cache.
2. Origin headers: `Cache-Control: private/no-store`, `Set-Cookie` or `max-age=0`.
3. The record is proxied (orange cloud).
4. Cache Rules order: a later rule may override an earlier one.
5. Cache key: query strings or headers may make every request unique.

```bash
curl -sI https://example.com/page | grep -iE "cf-cache-status|cache-control|set-cookie|age"
```

Remember that the cache is per data center, so the first request in each location is a miss.

## 162: How do you change response headers in a Worker?

Responses from `fetch` have immutable headers. Create a new `Response` from the original to get headers you can change.

```js
export default {
  async fetch(request) {
    const originResponse = await fetch(request);
    const response = new Response(originResponse.body, originResponse);
    response.headers.set("x-frame-options", "DENY");
    response.headers.set("strict-transport-security", "max-age=31536000");
    response.headers.delete("x-powered-by");
    return response;
  },
};
```

Passing `originResponse.body` keeps the response streaming, so large files are not loaded into memory.

## 163: What is HTMLRewriter?

HTMLRewriter is a streaming HTML parser in Workers. You attach handlers to CSS selectors, and it changes the HTML as it flows through, without loading the whole page into memory.

```js
export default {
  async fetch(request) {
    const response = await fetch(request);
    return new HTMLRewriter()
      .on("a[href^='http://']", {
        element(el) {
          el.setAttribute(
            "href",
            el.getAttribute("href").replace("http://", "https://"),
          );
        },
      })
      .on("body", {
        element(el) {
          el.append('<div class="banner">Free shipping this week</div>', {
            html: true,
          });
        },
      })
      .transform(response);
  },
};
```

It is used for injecting scripts, A/B tests, rewriting links and adding personal content to cached pages.

## 164: How does a Worker on a route pass requests through to the origin?

On a route, calling `fetch(request)` with the incoming request sends it to the origin server behind the zone. The subrequest skips your Worker, so there is no loop, but still goes through Cloudflare's cache.

```js
export default {
  async fetch(request, env, ctx) {
    ctx.passThroughOnException();
    const url = new URL(request.url);
    if (url.pathname === "/maintenance-check") {
      return new Response("ok");
    }
    return fetch(request);
  },
};
```

`ctx.passThroughOnException()` makes Cloudflare send the request to the origin if the Worker throws, so a bug in the Worker doesn't take the site down.

## 165: How do you redirect from a Worker?

Use `Response.redirect(url, status)`. The URL must be absolute.

```js
export default {
  async fetch(request) {
    const url = new URL(request.url);
    if (url.hostname === "www.example.com") {
      url.hostname = "example.com";
      return Response.redirect(url.toString(), 301);
    }
    return fetch(request);
  },
};
```

For simple, static redirects, Redirect Rules are cheaper because they run without a Worker invocation.

## 166: How do you handle CORS in a Worker?

Answer preflight `OPTIONS` requests and add CORS headers to normal responses. Only allow origins you trust.

```js
const ALLOWED = new Set(["https://app.example.com"]);

function corsHeaders(origin) {
  return {
    "access-control-allow-origin": origin,
    "access-control-allow-methods": "GET, POST, OPTIONS",
    "access-control-allow-headers": "content-type, authorization",
    "access-control-max-age": "86400",
    vary: "Origin",
  };
}

export default {
  async fetch(request) {
    const origin = request.headers.get("origin");
    const headers = origin && ALLOWED.has(origin) ? corsHeaders(origin) : {};

    if (request.method === "OPTIONS") {
      return new Response(null, { status: 204, headers });
    }
    const response = Response.json({ ok: true });
    for (const [k, v] of Object.entries(headers)) response.headers.set(k, v);
    return response;
  },
};
```

Frameworks like Hono have a `cors()` middleware that does this for you.

## 167: How do you verify a JWT in a Worker?

Use a library built on Web Crypto, like `jose`, which runs in Workers without Node.js APIs.

```js
import { jwtVerify } from "jose";

export default {
  async fetch(request, env) {
    const auth = request.headers.get("authorization") ?? "";
    const token = auth.replace(/^Bearer /, "");
    try {
      const secret = new TextEncoder().encode(env.JWT_SECRET);
      const { payload } = await jwtVerify(token, secret, {
        issuer: "https://auth.example.com",
        audience: "my-api",
      });
      return Response.json({ userId: payload.sub });
    } catch {
      return new Response("Unauthorized", { status: 401 });
    }
  },
};
```

For tokens signed with public keys (RS256, ES256), use `createRemoteJWKSet` with the provider's JWKS URL.

## 168: How do you verify a Turnstile token on the server?

Send the token from the form and your secret key to the `siteverify` endpoint, and check `success`. Tokens are valid for 5 minutes and can be used only once.

```js
export default {
  async fetch(request, env) {
    const form = await request.formData();
    const token = form.get("cf-turnstile-response");

    const result = await fetch(
      "https://challenges.cloudflare.com/turnstile/v0/siteverify",
      {
        method: "POST",
        body: new URLSearchParams({
          secret: env.TURNSTILE_SECRET,
          response: token,
          remoteip: request.headers.get("cf-connecting-ip"),
        }),
      },
    ).then((r) => r.json());

    if (!result.success) {
      return new Response("Verification failed", { status: 403 });
    }
    return new Response("Thanks for signing up");
  },
};
```

Never trust the client side widget alone. Without server verification, anyone can post the form directly.

## 169: How does your app verify a Cloudflare Access JWT?

Access adds a signed JWT in the `Cf-Access-Jwt-Assertion` header. Verify its signature with your team's public keys and check the audience (AUD tag of the Access application).

```js
import { createRemoteJWKSet, jwtVerify } from "jose";

const TEAM = "https://myteam.cloudflareaccess.com";
const JWKS = createRemoteJWKSet(new URL(`${TEAM}/cdn-cgi/access/certs`));

export async function verifyAccess(request, aud) {
  const token = request.headers.get("cf-access-jwt-assertion");
  if (!token) throw new Error("missing token");
  const { payload } = await jwtVerify(token, JWKS, {
    issuer: TEAM,
    audience: aud,
  });
  return payload.email;
}
```

Checking it protects you if someone reaches your origin without going through Access.

## 170: How do you set up staging and production environments with Wrangler?

Define named environments in the config. Each one can override the name, routes, vars and bindings.

```jsonc
{
  "name": "my-api",
  "main": "src/index.js",
  "compatibility_date": "2026-11-01",
  "vars": { "APP_ENV": "development" },
  "env": {
    "staging": {
      "vars": { "APP_ENV": "staging" },
      "d1_databases": [
        {
          "binding": "DB",
          "database_name": "api-staging",
          "database_id": "<id>",
        },
      ],
    },
    "production": {
      "vars": { "APP_ENV": "production" },
      "routes": [{ "pattern": "api.example.com", "custom_domain": true }],
      "d1_databases": [
        { "binding": "DB", "database_name": "api-prod", "database_id": "<id>" },
      ],
    },
  },
}
```

```bash
npx wrangler deploy --env staging
```

Bindings and vars are not inherited from the top level, so you must repeat them in each environment. Each environment deploys as a separate Worker, like `my-api-staging`.

## 171: What is a service binding?

A service binding lets one Worker call another Worker directly, without going over the public internet or needing a public URL. The call stays inside Cloudflare, usually on the same machine, so it is fast and adds no extra request cost.

```jsonc
{ "services": [{ "binding": "AUTH", "service": "auth-worker" }] }
```

```js
const res = await env.AUTH.fetch("https://auth/verify", {
  headers: request.headers,
});
```

The target Worker can stay private (no route and `workers_dev` off), which is a good way to build internal services.

## 172: How do you use RPC between Workers?

Export a class that extends `WorkerEntrypoint`. Its public methods can then be called through a service binding like normal async functions.

```js
// auth-worker
import { WorkerEntrypoint } from "cloudflare:workers";

export class AuthService extends WorkerEntrypoint {
  async verify(token) {
    const userId = await this.env.SESSIONS.get(token);
    return userId ? { ok: true, userId } : { ok: false };
  }
}

export default {
  fetch() {
    return new Response("not public", { status: 404 });
  },
};
```

```jsonc
// caller's config
{
  "services": [
    {
      "binding": "AUTH",
      "service": "auth-worker",
      "entrypoint": "AuthService",
    },
  ],
}
```

```js
const result = await env.AUTH.verify(token);
```

RPC is easier than building HTTP requests, and arguments and return values can be any structured clonable value, plus functions and streams.

## 173: What are gradual deployments?

Gradual deployments let you send part of the traffic to a new version and the rest to the old one, then raise the share as you gain confidence.

```bash
npx wrangler versions upload
npx wrangler versions deploy <new-id>@10% <old-id>@90%
# later
npx wrangler versions deploy <new-id>@100%
```

You watch errors per version in the dashboard and roll back if needed. To keep a user on the same version across requests, you can set a version affinity key.

## 174: How do you stream a response from a Worker?

Return a `Response` with a `ReadableStream` body. A `TransformStream` is the easiest way to write chunks over time.

```js
export default {
  async fetch(request, env, ctx) {
    const { readable, writable } = new TransformStream();
    const writer = writable.getWriter();
    const encoder = new TextEncoder();

    ctx.waitUntil(
      (async () => {
        for (let i = 1; i <= 5; i++) {
          await writer.write(encoder.encode(`chunk ${i}\n`));
          await new Promise((r) => setTimeout(r, 500));
        }
        await writer.close();
      })(),
    );

    return new Response(readable, {
      headers: { "content-type": "text/plain" },
    });
  },
};
```

Streaming sends the first bytes quickly and keeps memory low for large responses.

## 175: How do you send Server-Sent Events from a Worker?

Use a stream and the `text/event-stream` content type. Each event is `data: ...` followed by a blank line.

```js
export default {
  async fetch(request, env, ctx) {
    const { readable, writable } = new TransformStream();
    const writer = writable.getWriter();
    const enc = new TextEncoder();

    ctx.waitUntil(
      (async () => {
        for (let i = 0; i < 3; i++) {
          await writer.write(
            enc.encode(`data: ${JSON.stringify({ tick: i })}\n\n`),
          );
          await new Promise((r) => setTimeout(r, 1000));
        }
        await writer.close();
      })(),
    );

    return new Response(readable, {
      headers: {
        "content-type": "text/event-stream",
        "cache-control": "no-cache",
      },
    });
  },
};
```

This is the usual way to stream AI chat responses to the browser.

## 176: How do you handle a file upload in a Worker and save it to R2?

Read the multipart form with `request.formData()`, then put the file into R2.

```js
export default {
  async fetch(request, env) {
    const form = await request.formData();
    const file = form.get("file");
    if (!(file instanceof File)) {
      return new Response("No file", { status: 400 });
    }
    const key = `uploads/${crypto.randomUUID()}-${file.name}`;
    await env.BUCKET.put(key, file.stream(), {
      httpMetadata: { contentType: file.type },
    });
    return Response.json({ key });
  },
};
```

Request bodies have a size limit that depends on the zone plan (100 MB on Free and Pro). For larger files, let the client upload straight to R2 with a presigned URL or multipart upload.

## 177: How do you write unit tests for Workers?

Use Vitest with `@cloudflare/vitest-pool-workers`. Tests run inside workerd with real local bindings, so KV, D1, R2 and Durable Objects behave like in production.

```js
// test/index.test.js
import { env, exports } from "cloudflare:workers";
import { describe, it, expect } from "vitest";

describe("worker", () => {
  it("returns health", async () => {
    const res = await exports.default.fetch("https://example.com/health");
    expect(res.status).toBe(200);
    expect(await res.text()).toBe("ok");
  });

  it("reads KV", async () => {
    await env.SETTINGS.put("theme", "dark");
    expect(await env.SETTINGS.get("theme")).toBe("dark");
  });
});
```

Each test gets isolated storage, so tests don't affect each other. Older guides import `env` and `SELF` from `cloudflare:test`; with Vitest 4 you import `env` and `exports` from `cloudflare:workers` instead.

## 178: How do you test a single function that needs env and ctx?

Import your handler and call it with the test `env` and an execution context you create, so you can also wait for `waitUntil` work.

```js
import { env } from "cloudflare:workers";
import {
  createExecutionContext,
  waitOnExecutionContext,
} from "cloudflare:test";
import worker from "../src/index.js";
import { it, expect } from "vitest";

it("logs after responding", async () => {
  const ctx = createExecutionContext();
  const res = await worker.fetch(new Request("https://example.com/"), env, ctx);
  await waitOnExecutionContext(ctx);
  expect(res.status).toBe(200);
});
```

This style lets you test the handler directly, while `exports.default.fetch()` tests it like a real request.

## 179: How do you paginate through all keys in a KV namespace?

`list()` returns up to 1000 keys at a time plus a `cursor`. Keep calling until `list_complete` is true.

```js
async function listAllKeys(kv, prefix) {
  const keys = [];
  let cursor;
  do {
    const page = await kv.list({ prefix, cursor });
    keys.push(...page.keys.map((k) => k.name));
    cursor = page.list_complete ? undefined : page.cursor;
  } while (cursor);
  return keys;
}
```

Listing is also eventually consistent, so very new keys may be missing for a short time.

## 180: How do you use KV as a cache in front of a slow API?

Use the cache-aside pattern: read from KV, and on a miss call the API and write the result back with a TTL.

```js
async function getWeather(env, ctx, city) {
  const key = `weather:${city}`;
  const cached = await env.CACHE.get(key, { type: "json", cacheTtl: 300 });
  if (cached) return cached;

  const data = await fetch(`https://api.weather.example/v1/${city}`).then((r) =>
    r.json(),
  );
  ctx.waitUntil(
    env.CACHE.put(key, JSON.stringify(data), { expirationTtl: 600 }),
  );
  return data;
}
```

`cacheTtl` on `get` controls how long the edge keeps the value in its local cache, which makes repeated reads even faster.

## 181: What are the main limits of Workers KV?

- Keys up to 512 bytes, values up to 25 MiB, metadata up to 1024 bytes.
- About one write per second to the same key. More frequent writes to one key get rate limited.
- Changes can take up to about 60 seconds to show up everywhere.
- `list()` returns at most 1000 keys per call.

These limits mean KV is great for read-heavy data spread over many keys, and a bad fit for a single hot counter.

## 182: How do you choose between KV, D1, R2 and Durable Objects?

- **KV:** small values, many reads, few writes, delay after writes is fine. Config, flags, cached responses.
- **D1:** relational data you query with SQL, joins and indexes. Users, orders, content.
- **R2:** files and large blobs. Images, uploads, backups, exports.
- **Durable Objects:** state that needs strong consistency and coordination in one place. Counters, rooms, locks, per-user state, WebSockets.

Many apps use several together, for example D1 for records, R2 for files and KV for cached pages.

## 183: How do you run several D1 queries as a transaction?

Use `batch()`. The statements run in order in one transaction, and if one fails, all are rolled back.

```js
const transfer = await env.DB.batch([
  env.DB.prepare("UPDATE accounts SET balance = balance - ? WHERE id = ?").bind(
    100,
    1,
  ),
  env.DB.prepare("UPDATE accounts SET balance = balance + ? WHERE id = ?").bind(
    100,
    2,
  ),
  env.DB.prepare(
    "INSERT INTO transfers (from_id, to_id, amount) VALUES (?, ?, ?)",
  ).bind(1, 2, 100),
]);
```

D1 doesn't support interactive transactions (`BEGIN`, then app logic, then `COMMIT`) from a Worker, so put logic in SQL itself, for example with `WHERE balance >= ?` checks.

## 184: How do you make D1 queries faster?

- Add indexes on columns used in `WHERE`, `JOIN` and `ORDER BY`.
- Check the plan with `EXPLAIN QUERY PLAN`.
- Select only the columns you need and use `LIMIT`.
- Use `batch()` to send many statements in one round trip.

```bash
npx wrangler d1 execute my-db --remote --command \
  "EXPLAIN QUERY PLAN SELECT * FROM posts WHERE author_id = 1"
```

D1 also reports `rows_read` in the query metadata. A high number means a full table scan, which is slow and costs more, since D1 bills per row read.

## 185: How do you run SQL against D1 from the command line?

Use `wrangler d1 execute` with `--command` for one statement or `--file` for a SQL file, and `--local` or `--remote` to choose the database.

```bash
npx wrangler d1 create my-db
npx wrangler d1 execute my-db --local --file=./seed.sql
npx wrangler d1 execute my-db --remote --command "SELECT COUNT(*) FROM users"
```

`--local` uses the SQLite file in `.wrangler`, so you can test safely without touching production.

## 186: Can you use an ORM with D1?

Yes. Drizzle ORM and Prisma both support D1. Drizzle is popular because it is light and type-safe.

```js
import { drizzle } from "drizzle-orm/d1";
import { sqliteTable, integer, text } from "drizzle-orm/sqlite-core";
import { eq } from "drizzle-orm";

const users = sqliteTable("users", {
  id: integer("id").primaryKey(),
  email: text("email").notNull().unique(),
});

export default {
  async fetch(request, env) {
    const db = drizzle(env.DB);
    const user = await db.select().from(users).where(eq(users.id, 1)).get();
    return Response.json(user ?? null);
  },
};
```

You can let Drizzle Kit generate SQL migrations and apply them with `wrangler d1 migrations apply`.

## 187: What is D1 Time Travel?

Time Travel is D1's point-in-time recovery. D1 keeps a log of changes, so you can restore a database to any minute in the last 30 days (7 days on the Free plan). No setup is needed.

```bash
npx wrangler d1 time-travel info my-db
npx wrangler d1 time-travel restore my-db --timestamp=2026-12-01T10:00:00Z
```

It is your safety net after a bad migration or an accidental `DELETE` without `WHERE`. A restore replaces the current data, so check the timestamp carefully.

## 188: How do you export or back up a D1 database?

Use `wrangler d1 export` to dump the schema and data to a SQL file.

```bash
npx wrangler d1 export my-db --remote --output=backup.sql
npx wrangler d1 export my-db --remote --no-data --output=schema.sql
```

You can import a SQL file with `wrangler d1 execute --file`. For regular backups, run the export from a scheduled CI job or use the REST export API from a Workflow and store the files in R2.

## 189: How do you list R2 objects like folders?

R2 has no real folders, only keys. Use `prefix` and `delimiter: "/"` to group keys like a directory listing.

```js
const listing = await env.BUCKET.list({
  prefix: "photos/2026/",
  delimiter: "/",
  limit: 100,
});

const files = listing.objects.map((o) => ({ key: o.key, size: o.size }));
const subfolders = listing.delimitedPrefixes; // ["photos/2026/01/", "photos/2026/02/"]

if (listing.truncated) {
  // call list() again with cursor: listing.cursor
}
```

## 190: How do you upload a very large file to R2?

Use a multipart upload: split the file into parts (at least 5 MiB each except the last), upload them separately and then complete the upload.

```js
const upload = await env.BUCKET.createMultipartUpload("videos/big.mp4");

const part1 = await upload.uploadPart(1, chunk1);
const part2 = await upload.uploadPart(2, chunk2);

const object = await upload.complete([part1, part2]);
```

Parts can be uploaded in parallel and retried on their own. If the client uploads parts over several requests, store the `uploadId` and use `env.BUCKET.resumeMultipartUpload(key, uploadId)` to continue. Call `upload.abort()` to clean up a failed upload.

## 191: How do you create presigned URLs for R2?

Use the S3 API with the AWS SDK presigner. The URL lets a client upload or download one object for a limited time without credentials.

```js
import { S3Client, PutObjectCommand } from "@aws-sdk/client-s3";
import { getSignedUrl } from "@aws-sdk/s3-request-presigner";

const s3 = new S3Client({
  region: "auto",
  endpoint: `https://${process.env.CF_ACCOUNT_ID}.r2.cloudflarestorage.com`,
  credentials: {
    accessKeyId: process.env.R2_ACCESS_KEY_ID,
    secretAccessKey: process.env.R2_SECRET_ACCESS_KEY,
  },
});

const url = await getSignedUrl(
  s3,
  new PutObjectCommand({
    Bucket: "uploads",
    Key: "avatars/42.png",
    ContentType: "image/png",
  }),
  { expiresIn: 600 },
);
```

This works in a Worker too. Presigned URLs work on the S3 endpoint, not on custom domains, and you need a CORS policy on the bucket for browser uploads.

## 192: How do you read only part of an R2 object?

Pass a `range` to `get`, or pass the request headers with `range` and `onlyIf` so R2 handles `Range`, `If-None-Match` and `If-Modified-Since` for you.

```js
const object = await env.BUCKET.get(key, {
  range: request.headers,
  onlyIf: request.headers,
});

if (object === null) return new Response("Not found", { status: 404 });

const headers = new Headers();
object.writeHttpMetadata(headers);
headers.set("etag", object.httpEtag);

if (!("body" in object)) {
  return new Response(null, { status: 304, headers });
}
return new Response(object.body, { status: object.range ? 206 : 200, headers });
```

When a condition fails, `get` returns the object metadata without a body. Range reads matter for video seeking and resuming downloads.

## 193: What are R2 lifecycle rules?

Lifecycle rules act on objects automatically based on age. You can delete objects after a number of days, move them to the Infrequent Access storage class, or abort multipart uploads that were never finished.

```bash
npx wrangler r2 bucket lifecycle add my-bucket --prefix "tmp/" --expire-days 7
```

They are useful for temporary uploads, logs and old backups, and help keep storage costs under control.

## 194: What is the R2 Infrequent Access storage class?

Infrequent Access is a cheaper storage class for data you rarely read, like old backups and archives. Storage costs less per GB, but each read has a data retrieval fee and objects have a 30-day minimum storage charge.

```js
await env.BUCKET.put("backups/2026-01.tar.gz", data, {
  storageClass: "InfrequentAccess",
});
```

Data still has no egress fees. Use lifecycle rules to move objects there after they get old.

## 195: How do you configure CORS for an R2 bucket?

Browsers need a CORS policy on the bucket to upload with presigned URLs or to fetch objects from another origin.

```json
[
  {
    "AllowedOrigins": ["https://app.example.com"],
    "AllowedMethods": ["GET", "PUT"],
    "AllowedHeaders": ["content-type"],
    "MaxAgeSeconds": 3600
  }
]
```

You set it in the bucket settings in the dashboard, with `wrangler r2 bucket cors set`, or with the S3 `PutBucketCors` API. A Worker serving R2 objects sets its own CORS headers instead.

## 196: How can you react to new objects in an R2 bucket?

Use R2 event notifications. They send a message to a Queue when objects are created or deleted, and a consumer Worker processes them.

```bash
npx wrangler r2 bucket notification create uploads \
  --event-type object-create --queue image-processing --prefix "raw/"
```

```js
export default {
  async queue(batch, env) {
    for (const msg of batch.messages) {
      const { object } = msg.body;
      console.log("new object", object.key, object.size);
      msg.ack();
    }
  },
};
```

This is the usual way to build image resizing, virus scanning or indexing pipelines.

## 197: How do you send messages to a Queue?

Add a producer binding and call `send` or `sendBatch`. The body can be any structured clonable value.

```jsonc
{ "queues": { "producers": [{ "binding": "EMAILS", "queue": "email-queue" }] } }
```

```js
export default {
  async fetch(request, env) {
    const { email } = await request.json();
    await env.EMAILS.send({ type: "welcome", email });
    await env.EMAILS.sendBatch([
      { body: { type: "audit", email } },
      { body: { type: "crm-sync", email }, delaySeconds: 60 },
    ]);
    return new Response("Queued", { status: 202 });
  },
};
```

The request returns right away, and the slow work happens in the consumer.

## 198: How do you configure and write a Queue consumer?

Declare the consumer in the config and add a `queue` handler.

```jsonc
{
  "queues": {
    "consumers": [
      {
        "queue": "email-queue",
        "max_batch_size": 10,
        "max_batch_timeout": 5,
        "max_retries": 3,
        "dead_letter_queue": "email-dlq",
      },
    ],
  },
}
```

```js
export default {
  async queue(batch, env, ctx) {
    for (const msg of batch.messages) {
      try {
        await sendEmail(msg.body, env);
        msg.ack();
      } catch (err) {
        msg.retry({ delaySeconds: 30 });
      }
    }
  },
};
```

The consumer gets a batch when it reaches `max_batch_size` messages or after `max_batch_timeout` seconds, whichever comes first.

## 199: What is the difference between ack, retry, ackAll and retryAll?

- `msg.ack()`: this message is done and won't be delivered again, even if others in the batch fail.
- `msg.retry()`: put this message back to be delivered later, optionally with `delaySeconds`.
- `batch.ackAll()` / `batch.retryAll()`: the same for every message in the batch.

If the handler throws without acking, the whole batch is retried. Acking messages one by one avoids repeating work that already succeeded.

## 200: What is a dead letter queue?

A dead letter queue (DLQ) is a separate queue that receives messages that failed more than `max_retries` times. Without a DLQ, those messages are deleted after the last retry.

With a DLQ you can inspect failed messages, fix the bug and replay them. You can add a consumer to the DLQ that alerts you or stores the messages in R2 or D1 for later.

## 201: How do you delay a message in Cloudflare Queues?

Pass `delaySeconds` when sending, or set a default `delivery_delay` on the producer in the config. The message won't be delivered to the consumer until the delay has passed.

```js
await env.REMINDERS.send(
  { userId: 7, kind: "trial-ending" },
  { delaySeconds: 3600 },
);
```

The maximum delay is 12 hours. For longer waits, such as a reminder in a week, use a Workflow with `step.sleep` or a Durable Object alarm.

## 202: How do you define and call a Durable Object?

Write a class that extends `DurableObject`, add a binding and a migration in the config, then get a stub and call its methods with RPC.

```js
import { DurableObject } from "cloudflare:workers";

export class Counter extends DurableObject {
  async increment(by = 1) {
    let value = (await this.ctx.storage.get("value")) ?? 0;
    value += by;
    await this.ctx.storage.put("value", value);
    return value;
  }
}

export default {
  async fetch(request, env) {
    const stub = env.COUNTER.getByName("page-views");
    const value = await stub.increment();
    return Response.json({ value });
  },
};
```

```jsonc
{
  "durable_objects": {
    "bindings": [{ "name": "COUNTER", "class_name": "Counter" }],
  },
  "migrations": [{ "tag": "v1", "new_sqlite_classes": ["Counter"] }],
}
```

Because each object handles one request at a time, the read-increment-write here is safe without locks.

## 203: What is the difference between idFromName, newUniqueId and getByName?

- `env.NS.idFromName("room-42")`: always gives the same ID for the same name. Use it when you have a natural key like a room name or user ID.
- `env.NS.newUniqueId()`: makes a random ID. You must store it somewhere to reach the same object again. It can be a bit faster for the first request, since no global name lookup is needed.
- `env.NS.getByName("room-42")`: a shortcut for `env.NS.get(env.NS.idFromName("room-42"))` that returns the stub directly.

```js
const id = env.ROOMS.idFromName("room-42");
const stub = env.ROOMS.get(id);
// same as
const stub2 = env.ROOMS.getByName("room-42");
```

## 204: How do you use SQL storage in a Durable Object?

SQLite-backed Durable Objects have `this.ctx.storage.sql`, a private SQLite database for each object. Queries run synchronously because the database is on the same machine.

```js
import { DurableObject } from "cloudflare:workers";

export class ChatRoom extends DurableObject {
  constructor(ctx, env) {
    super(ctx, env);
    ctx.blockConcurrencyWhile(async () => {
      this.ctx.storage.sql.exec(`CREATE TABLE IF NOT EXISTS messages (
        id INTEGER PRIMARY KEY, user TEXT, text TEXT, at INTEGER)`);
    });
  }

  addMessage(user, text) {
    this.ctx.storage.sql.exec(
      "INSERT INTO messages (user, text, at) VALUES (?, ?, ?)",
      user,
      text,
      Date.now(),
    );
  }

  recent(limit = 50) {
    return this.ctx.storage.sql
      .exec(
        "SELECT user, text, at FROM messages ORDER BY id DESC LIMIT ?",
        limit,
      )
      .toArray();
  }
}
```

`blockConcurrencyWhile` makes sure the table exists before any request is handled. The same storage also has a key-value API (`get`, `put`, `delete`).

## 205: What are Durable Object alarms?

An alarm wakes up a Durable Object at a time you choose and calls its `alarm()` method. Each object can have one alarm at a time.

```js
import { DurableObject } from "cloudflare:workers";

export class Session extends DurableObject {
  async touch() {
    await this.ctx.storage.setAlarm(Date.now() + 30 * 60 * 1000);
  }

  async alarm() {
    await this.ctx.storage.deleteAll();
  }
}
```

Alarms are retried with backoff if `alarm()` throws. Use them for timeouts, delayed jobs, batching writes or cleanup, and set the next alarm inside `alarm()` to make a repeating timer.

## 206: How do Durable Objects handle WebSockets with hibernation?

With the Hibernation API the Durable Object accepts the WebSocket through `this.ctx.acceptWebSocket()`. When nothing is happening, the object can be evicted from memory while the connections stay open, and you don't pay for idle time. A new message wakes it up and calls `webSocketMessage`.

```js
import { DurableObject } from "cloudflare:workers";

export class Room extends DurableObject {
  async fetch(request) {
    const [client, server] = Object.values(new WebSocketPair());
    this.ctx.acceptWebSocket(server);
    return new Response(null, { status: 101, webSocket: client });
  }

  async webSocketMessage(ws, message) {
    for (const peer of this.ctx.getWebSockets()) {
      if (peer !== ws) peer.send(message);
    }
  }

  async webSocketClose(ws, code, reason) {
    ws.close(code, reason);
  }
}
```

In-memory variables are lost when the object hibernates, so keep per-connection data with `ws.serializeAttachment()` or in storage.

## 207: How do you control where a Durable Object is created?

By default the object is created near the first request that uses it. You can pass a location hint to `get`, or create the namespace in a jurisdiction to keep data in a region.

```js
const stub = env.ROOMS.get(env.ROOMS.idFromName("eu-room"), {
  locationHint: "weur",
});

const euNamespace = env.USERS.jurisdiction("eu");
const userStub = euNamespace.get(euNamespace.idFromName("user-7"));
```

A location hint is only a preference and is used when the object is first created. A jurisdiction is a guarantee: the object runs and stores data only in that region, which helps with rules like GDPR.

## 208: What are Durable Object migrations in the Wrangler config?

Migrations tell Cloudflare when Durable Object classes are created, renamed or deleted. Each migration has a unique `tag` and is applied once, in order.

```jsonc
{
  "migrations": [
    { "tag": "v1", "new_sqlite_classes": ["Counter"] },
    {
      "tag": "v2",
      "renamed_classes": [{ "from": "Counter", "to": "PageCounter" }],
    },
    { "tag": "v3", "deleted_classes": ["OldRoom"] },
  ],
}
```

Never edit or remove a migration that has already been deployed; add a new one. `deleted_classes` deletes all objects and their data for that class.

## 209: How do you use the rate limiting binding?

The rate limiting binding gives you a fast counter per key, checked in the same data center, without a Durable Object.

```jsonc
{
  "ratelimits": [
    {
      "name": "API_LIMITER",
      "namespace_id": "1001",
      "simple": { "limit": 100, "period": 60 },
    },
  ],
}
```

```js
export default {
  async fetch(request, env) {
    const key =
      request.headers.get("x-api-key") ??
      request.headers.get("cf-connecting-ip");
    const { success } = await env.API_LIMITER.limit({ key });
    if (!success) return new Response("Too many requests", { status: 429 });
    return new Response("ok");
  },
};
```

The period can be 10 or 60 seconds. Counts are kept per location and are approximate, which is fine for abuse protection but not for exact quotas or billing.

## 210: How do you stream a Workers AI response to the client?

Pass `stream: true`. Workers AI then returns a `ReadableStream` of server-sent events that you can return directly.

```js
export default {
  async fetch(request, env) {
    const { question } = await request.json();
    const stream = await env.AI.run(
      "@cf/meta/llama-3.3-70b-instruct-fp8-fast",
      {
        messages: [
          { role: "system", content: "You are a helpful assistant." },
          { role: "user", content: question },
        ],
        stream: true,
      },
    );
    return new Response(stream, {
      headers: { "content-type": "text/event-stream" },
    });
  },
};
```

The user sees the first words right away instead of waiting for the full answer.

## 211: How do you build simple semantic search with Workers AI and Vectorize?

Create embeddings with an embedding model, store them in Vectorize with an ID and metadata, then embed the search text and query the index.

```js
const MODEL = "@cf/baai/bge-base-en-v1.5"; // 768 dimensions

export async function indexDoc(env, id, text) {
  const { data } = await env.AI.run(MODEL, { text: [text] });
  await env.VECTORIZE.upsert([{ id, values: data[0], metadata: { text } }]);
}

export async function search(env, query) {
  const { data } = await env.AI.run(MODEL, { text: [query] });
  const { matches } = await env.VECTORIZE.query(data[0], {
    topK: 5,
    returnMetadata: "all",
  });
  return matches.map((m) => ({
    id: m.id,
    score: m.score,
    text: m.metadata.text,
  }));
}
```

The index must be created with the same number of dimensions as the model:

```bash
npx wrangler vectorize create docs-index --dimensions=768 --metric=cosine
```

## 212: How do you send OpenAI or Anthropic calls through AI Gateway?

Change the SDK's base URL to your gateway URL. The rest of your code stays the same.

```js
import OpenAI from "openai";

const client = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY,
  baseURL: `https://gateway.ai.cloudflare.com/v1/${process.env.CF_ACCOUNT_ID}/my-gateway/openai`,
});

const completion = await client.chat.completions.create({
  model: "gpt-4o-mini",
  messages: [{ role: "user", content: "Hello" }],
});
```

Each provider has its own path segment (`/openai`, `/anthropic`, `/workers-ai` and so on). In the dashboard you then see every request, its tokens, cost and latency, and can turn on caching or rate limits.

## 213: How do you connect to PostgreSQL through Hyperdrive?

Create a Hyperdrive config with your database connection string, bind it, and pass `env.HYPERDRIVE.connectionString` to a normal Postgres driver.

```bash
npx wrangler hyperdrive create my-db --connection-string="postgres://user:pass@db.example.com:5432/app"
```

```jsonc
{
  "compatibility_flags": ["nodejs_compat"],
  "hyperdrive": [{ "binding": "HYPERDRIVE", "id": "<hyperdrive-id>" }],
}
```

```js
import postgres from "postgres";

export default {
  async fetch(request, env, ctx) {
    const sql = postgres(env.HYPERDRIVE.connectionString, { max: 5 });
    const users = await sql`SELECT id, email FROM users LIMIT 10`;
    ctx.waitUntil(sql.end());
    return Response.json(users);
  },
};
```

Creating a client per request is fine here, because the real connection pooling happens in Hyperdrive.

## 214: How does Hyperdrive query caching work?

Hyperdrive can cache the results of read queries (`SELECT`s that don't change data) at the edge. Repeated identical queries are answered from cache without reaching the database. Writes and queries with functions that change results, like `NOW()`, are never cached.

The default max age is short (60 seconds) and can be changed, or caching can be turned off per Hyperdrive config. If you need fresh data for some queries, create a second Hyperdrive config with caching off for them.

## 215: How do you open a raw TCP connection from a Worker?

Use `connect()` from `cloudflare:sockets`. It returns a socket with readable and writable streams, which database drivers and other TCP protocols use under the hood.

```js
import { connect } from "cloudflare:sockets";

export default {
  async fetch() {
    const socket = connect({ hostname: "tcpbin.example.com", port: 4242 });
    const writer = socket.writable.getWriter();
    await writer.write(new TextEncoder().encode("hello\n"));
    const { value } = await socket.readable.getReader().read();
    await socket.close();
    return new Response(new TextDecoder().decode(value));
  },
};
```

Outbound port 25 (SMTP) is blocked. Sockets can't be opened to Cloudflare IPs.

## 216: How do you write a Workflow?

Extend `WorkflowEntrypoint` and put each unit of work inside `step.do`. The return value of each step is saved, so finished steps are not run again after a failure.

```js
import { WorkflowEntrypoint } from "cloudflare:workers";

export class SignupFlow extends WorkflowEntrypoint {
  async run(event, step) {
    const user = await step.do("create user", async () => {
      return createUser(this.env, event.payload.email);
    });

    await step.do("send welcome email", async () => {
      await sendEmail(this.env, user.email, "Welcome!");
    });

    await step.sleep("wait three days", "3 days");

    await step.do("send tips email", async () => {
      await sendEmail(this.env, user.email, "Tips to get started");
    });
  }
}
```

```jsonc
{
  "workflows": [
    { "name": "signup-flow", "binding": "SIGNUP", "class_name": "SignupFlow" },
  ],
}
```

```js
const instance = await env.SIGNUP.create({
  params: { email: "ana@example.com" },
});
const status = await (await env.SIGNUP.get(instance.id)).status();
```

## 217: How do you configure retries for a Workflow step?

Pass a config object as the second argument to `step.do`.

```js
const charge = await step.do(
  "charge card",
  {
    retries: { limit: 5, delay: "10 seconds", backoff: "exponential" },
    timeout: "2 minutes",
  },
  async () => chargeCard(this.env, orderId),
);
```

To stop retrying on errors that will never succeed, like a declined card, throw a `NonRetryableError` (from `cloudflare:workflows`). The step and workflow then fail right away.

## 218: How do you make a Workflow wait for an outside event?

Use `step.waitForEvent` in the workflow, and `instance.sendEvent` from somewhere else, for example a webhook handler.

```js
// inside run()
const approval = await step.waitForEvent("wait for manager", {
  type: "expense-approved",
  timeout: "7 days",
});
```

```js
// in a fetch handler
const instance = await env.EXPENSES.get(instanceId);
await instance.sendEvent({
  type: "expense-approved",
  payload: { by: "maria@example.com" },
});
```

If the timeout passes, the step throws, and you can catch it to handle the "no answer" case.

## 219: What is Smart Placement and when should you use it?

By default a Worker runs in the data center closest to the user. If the Worker makes several calls to a database in one region, each call crosses the world, and that adds up. Smart Placement watches your Worker's traffic and runs it closer to its backend when that is faster overall.

```jsonc
{ "placement": { "mode": "smart" } }
```

It helps Workers that make many round trips to one backend. It doesn't help Workers that mostly use global services like KV or just return static content. The `cf-placement` response header shows where it ran.

## 220: What does run_worker_first do for static assets?

Normally a request that matches a static file is served without running your Worker. `run_worker_first` makes the Worker run first, so it can check auth, add headers or log before serving assets.

```jsonc
{
  "assets": {
    "directory": "./dist",
    "binding": "ASSETS",
    "run_worker_first": ["/app/*", "/api/*"],
  },
}
```

```js
export default {
  async fetch(request, env) {
    if (!(await isLoggedIn(request, env))) {
      return Response.redirect(new URL("/login", request.url), 302);
    }
    return env.ASSETS.fetch(request);
  },
};
```

You can set it to `true` for all paths, or give a list of patterns so public files stay free and fast.

## 221: What is the Cloudflare Vite plugin?

`@cloudflare/vite-plugin` runs your Worker code inside workerd during `vite dev`, so the dev server uses the real runtime and real bindings. It also builds the client and Worker together for deployment.

```js
// vite.config.js
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import { cloudflare } from "@cloudflare/vite-plugin";

export default defineConfig({
  plugins: [react(), cloudflare()],
});
```

It reads your `wrangler.jsonc`. `vite build` writes the output and a generated config, and `wrangler deploy` uploads it.

## 222: How do you deploy a React single-page app with an API on one Worker?

Use static assets for the built app and the Worker for `/api` routes. With the Vite plugin, C3 can set this up for you.

```jsonc
{
  "name": "my-app",
  "main": "worker/index.js",
  "compatibility_date": "2026-11-01",
  "assets": {
    "not_found_handling": "single-page-application",
    "run_worker_first": ["/api/*"],
  },
}
```

```js
export default {
  async fetch(request, env) {
    const url = new URL(request.url);
    if (url.pathname === "/api/me") {
      return Response.json({ name: "Ana" });
    }
    return new Response("Not found", { status: 404 });
  },
};
```

The front end and API share one domain, so you don't need CORS, and everything deploys with one command.

## 223: How do you run a Next.js app on Cloudflare?

Next.js is built for Node.js, so it needs an adapter to run on Workers. The most used option is the OpenNext adapter, `@opennextjs/cloudflare`, which builds the app into a Worker with static assets and supports most Next.js features such as the App Router, server actions and ISR (with R2 or KV for the cache).

```bash
npm create cloudflare@latest my-next-app -- --framework=next
npm run deploy
```

Cloudflare also has vinext, a Vite-based implementation of the Next.js APIs that its newer guides suggest for new apps. Check which features your app uses, like image optimization or middleware, before moving.

## 224: Which other web frameworks run on Cloudflare Workers?

Most modern frameworks have an official adapter or template: Astro, React Router (formerly Remix), SvelteKit, Nuxt, SolidStart, Qwik, Angular (SSR), TanStack Start, Vue and plain React with Vite. Back-end frameworks like Hono and itty-router are built for Workers directly.

C3 can scaffold any of them with the right adapter and config:

```bash
npm create cloudflare@latest my-app -- --framework=astro
```

Server-side code in these frameworks runs in a Worker and can use bindings through the framework's request context.

## 225: How do you handle incoming email with an Email Worker?

Route an address to a Worker in Email Routing, then add an `email` handler. You can check the sender, forward the message, reject it or parse it.

```js
export default {
  async email(message, env, ctx) {
    const allowed = ["boss@example.com", "team@example.com"];
    if (!allowed.includes(message.from)) {
      message.setReject("Address not allowed");
      return;
    }
    await env.MAIL_LOG.put(
      `mail:${Date.now()}`,
      message.headers.get("subject") ?? "",
    );
    await message.forward("me@gmail.com");
  },
};
```

`message.raw` is a stream of the full raw email, which you can parse with a library like `postal-mime`.

## 226: How do you take a screenshot with Browser Rendering?

Add a browser binding and use Cloudflare's Puppeteer fork.

```jsonc
{
  "browser": { "binding": "BROWSER" },
  "compatibility_flags": ["nodejs_compat"],
}
```

```js
import puppeteer from "@cloudflare/puppeteer";

export default {
  async fetch(request, env) {
    const target =
      new URL(request.url).searchParams.get("url") ?? "https://example.com";
    const browser = await puppeteer.launch(env.BROWSER);
    try {
      const page = await browser.newPage();
      await page.goto(target, { waitUntil: "networkidle0" });
      const img = await page.screenshot({ type: "png" });
      return new Response(img, { headers: { "content-type": "image/png" } });
    } finally {
      await browser.close();
    }
  },
};
```

Validate the target URL, otherwise anyone can use your Worker to visit any site. Cache results, since browser time is billed.

## 227: How do you resize images in a Worker?

Pass `cf.image` options to `fetch`. Cloudflare's image service resizes and converts the image on the way.

```js
export default {
  async fetch(request) {
    const url = new URL(request.url);
    const width = Number(url.searchParams.get("w") ?? 800);
    const accept = request.headers.get("accept") ?? "";
    const format = accept.includes("image/avif")
      ? "avif"
      : accept.includes("image/webp")
        ? "webp"
        : "jpeg";

    return fetch(`https://images.example.com${url.pathname}`, {
      cf: {
        image: {
          width: Math.min(width, 2000),
          quality: 80,
          format,
          fit: "scale-down",
        },
      },
    });
  },
};
```

Image transformations must be turned on for the zone. Limit the allowed widths so users can't create thousands of variants. There is also an Images binding (`env.IMAGES`) to transform images you already have as a stream, like objects from R2.

## 228: What is a Tail Worker?

A Tail Worker receives events about other Workers' invocations after they finish: logs, exceptions, status, timing. You use it to send logs to your own system or to alert on errors.

```jsonc
// producer worker config
{ "tail_consumers": [{ "service": "log-shipper" }] }
```

```js
// log-shipper worker
export default {
  async tail(events, env, ctx) {
    const errors = events.filter(
      (e) => e.outcome !== "ok" || e.exceptions.length > 0,
    );
    if (errors.length) {
      ctx.waitUntil(
        fetch(env.ALERT_WEBHOOK, {
          method: "POST",
          body: JSON.stringify(errors),
        }),
      );
    }
  },
};
```

Tail Workers run after the response is sent, so they don't slow down the main Worker.

## 229: What is Logpush?

Logpush sends logs from Cloudflare to a destination you choose: R2, S3, Google Cloud Storage, Azure, Datadog, Splunk, New Relic, an HTTP endpoint and others. Datasets include HTTP requests, firewall events, Workers trace events, DNS logs, audit logs and Zero Trust logs.

You pick the fields and filters, and Cloudflare pushes batches of logs every few minutes. HTTP request logs need an Enterprise plan, while Workers trace events are available on Workers Paid.

## 230: How do you get readable stack traces from a deployed Worker?

Turn on source map upload. Wrangler then uploads source maps with your code, and Cloudflare maps errors back to your original TypeScript files and line numbers.

```jsonc
{ "upload_source_maps": true }
```

Stack traces in Workers Logs, `wrangler tail` and Tail Workers then show your real file names instead of bundled code.

## 231: How do you debug a Worker locally with breakpoints?

Run `wrangler dev` and press `d` to open Chrome DevTools connected to the local Worker. You can set breakpoints, step through code, view `console` output and profile memory and CPU.

You can also attach VS Code's debugger to the inspector port that Wrangler opens (9229 by default) with a launch configuration.

## 232: How do you handle errors in a Worker?

Wrap your handler logic in `try/catch`, log the error, and return a proper error response instead of letting the Worker crash with a 1101 error.

```js
export default {
  async fetch(request, env, ctx) {
    try {
      return await handle(request, env, ctx);
    } catch (err) {
      console.error("unhandled error", {
        url: request.url,
        message: err.message,
        stack: err.stack,
      });
      return Response.json({ error: "Internal error" }, { status: 500 });
    }
  },
};
```

Don't send stack traces or internal details to clients. For Workers on routes in front of an origin, `ctx.passThroughOnException()` is another option.

## 233: How do you deploy a Worker from GitHub Actions?

Use the official `cloudflare/wrangler-action` with an API token and account ID stored as GitHub secrets.

```yaml
name: Deploy
on:
  push:
    branches: [main]
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
      - run: npm ci
      - run: npm test
      - uses: cloudflare/wrangler-action@v3
        with:
          apiToken: ${{ secrets.CLOUDFLARE_API_TOKEN }}
          accountId: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
          command: deploy --env production
```

You can also skip the action and run `npx wrangler deploy` with `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` set as environment variables.

## 234: Which permissions does an API token need to deploy Workers from CI?

Start from the "Edit Cloudflare Workers" template and trim it. Typical permissions:

- Account: Workers Scripts Edit (and Workers KV Storage, R2, D1 Edit only if the deploy manages those).
- Zone: Workers Routes Edit, only for the zones where you set routes.
- Account: Account Settings Read, used by Wrangler to look up the account.

Limit the token to one account and the needed zones, and set an expiry if your process allows it. A leaked broad token could change DNS or delete data.

## 235: How do you keep secrets in sync across environments in CI?

Store secrets in your CI secret store and push them with Wrangler during deploy, or set them once per environment and let them persist (secrets survive deploys).

```bash
echo "$STRIPE_KEY" | npx wrangler secret put STRIPE_KEY --env production
# or many at once from a JSON file
npx wrangler secret bulk secrets.json --env production
```

Never print secrets in CI logs. Use different values for staging and production, and rotate them by setting a new value and deploying.

## 236: How do you write a WAF custom rule?

Custom rules use the Rules language: a filter expression and an action (block, managed challenge, skip, log and so on).

```text
Expression:
  (http.request.uri.path contains "/wp-login.php")
  or (http.request.uri.path eq "/admin" and not ip.src in {203.0.113.0/24})
  or (ip.src.country in {"KP"} and http.request.method eq "POST")
Action: Block
```

Useful fields include `ip.src`, `ip.src.country`, `ip.src.asnum`, `http.request.uri.path`, `http.request.method`, `http.user_agent`, `http.host` and `cf.bot_management.score`. Rules run in order, so put specific allow or skip rules first.

## 237: How do you stop a WAF managed rule from blocking legitimate traffic?

Don't turn off the whole ruleset. Use a narrow exception:

- Find the rule ID in Security Events for the blocked request.
- Add an exception (skip) for that rule only, limited to the path or source that triggers it, like `/api/upload` from your own office IP.
- Or override that one rule's action to log or managed challenge.

Test changes in log mode first and keep exceptions as small as possible, so attackers can't use them.

## 238: What is the WAF attack score?

The attack score is a number from 1 to 99 that Cloudflare's machine learning model gives each request, showing how likely it is to be an attack like SQL injection, XSS or remote code execution. Lower means more likely malicious.

You use it in custom rules, for example block when `cf.waf.score lt 20`. It catches new variants of attacks that signature-based managed rules may miss. It is available on higher plans.

## 239: How do you use bot scores in rules?

With Bot Management, each request has `cf.bot_management.score` from 1 (almost certainly a bot) to 99 (almost certainly human), plus `cf.bot_management.verified_bot` for known good bots like Googlebot.

```text
Expression:
  http.request.uri.path eq "/checkout"
  and cf.bot_management.score lt 30
  and not cf.bot_management.verified_bot
Action: Managed Challenge
```

Start with log-only rules, look at the scores of your real traffic, then pick thresholds. The same data is available in Workers as `request.cf.botManagement`.

## 240: What are the Turnstile widget modes?

- **Managed:** Cloudflare decides whether to show a checkbox. This is the default and usually best.
- **Non-interactive:** shows a widget with a loading bar, but never asks the user to click.
- **Invisible:** nothing is shown to the user at all.

The mode is set on the widget in the dashboard. Turnstile can also issue pre-clearance, which gives the user a `cf_clearance` cookie so WAF challenges are skipped for them.

## 241: How do you review what the WAF blocked?

Use Security Events (in Security Analytics) in the dashboard. It shows every action taken by WAF rules, rate limits, bot rules and IP rules, with the rule ID, the action, IP, country, path, user agent and Ray ID.

You can filter by any field, see trends, and add exceptions straight from an event. For long-term storage or SIEM tools, export firewall events with Logpush or the GraphQL Analytics API.

## 242: What is leaked credentials detection?

Cloudflare checks login requests against a database of usernames and passwords leaked in past breaches. When a match is found, it can add a header (`Exposed-Credential-Check`) to the request sent to your origin, and you can use fields like `cf.waf.credential_check.password_leaked` in rules.

Your app can then force a password reset or ask for MFA, and you can rate limit or challenge logins that use leaked passwords. It works on common login forms automatically and can be set up for custom ones.

## 243: What is API Shield?

API Shield is a set of tools for protecting APIs:

- **Endpoint discovery:** finds API endpoints from traffic.
- **Schema validation:** blocks requests that don't match your OpenAPI schema.
- **mTLS:** requires client certificates, often for mobile or IoT clients.
- **JWT validation:** checks tokens at the edge before they reach your origin.
- **Sequence analytics and abuse detection:** finds clients calling endpoints in unusual orders or volumes.

Schema validation is a strong defense because it rejects anything your API doesn't expect.

## 244: How do you require client certificates (mTLS) for an API?

Create client certificates with the Cloudflare-managed CA (or bring your own CA on Enterprise), install them in your clients, enable mTLS for the hostname, and add a rule that blocks requests without a valid certificate.

```text
Expression:
  http.host eq "api.example.com" and not cf.tls_client_auth.cert_verified
Action: Block
```

In a Worker you can also read `request.cf.tlsClientAuth` to check the certificate details. mTLS works well for devices and server-to-server calls where you control the client.

## 245: How do you set up Authenticated Origin Pulls?

Authenticated Origin Pulls make Cloudflare present a client certificate when it connects to your origin, and your origin rejects connections without it. That stops anyone from bypassing Cloudflare by hitting your origin IP directly.

```nginx
ssl_client_certificate /etc/nginx/certs/cloudflare-origin-pull-ca.pem;
ssl_verify_client on;
```

Turn it on in the SSL/TLS Origin Server settings. The zone-level option uses a certificate shared by all Cloudflare customers, so for stronger protection upload your own certificate per zone or per hostname.

## 246: How do you add security headers with Transform Rules?

Create a Response Header Transform Rule that sets headers on matching responses. No Worker or origin change is needed.

```text
If: http.host eq "example.com"
Then (Set static):
  Strict-Transport-Security: max-age=31536000; includeSubDomains
  X-Content-Type-Options: nosniff
  Referrer-Policy: strict-origin-when-cross-origin
  Permissions-Policy: camera=(), microphone=()
Remove:
  X-Powered-By
```

Request Header Transform Rules can do the same for headers sent to the origin.

## 247: What is the difference between a URL rewrite and a redirect?

- A **redirect** sends a 301/302 back to the browser, which then makes a new request. The URL in the address bar changes.
- A **rewrite** changes the path or query on the way to the origin. The browser doesn't know, and the URL it shows stays the same.

```text
Rewrite (Transform Rule):
  If: starts_with(http.request.uri.path, "/blog/")
  Path: dynamic regex_replace(http.request.uri.path, "^/blog/", "/posts/")
```

Use redirects for moved pages and SEO. Use rewrites to hide internal URL structure or merge apps under one domain.

## 248: What can Origin Rules do?

Origin Rules change how Cloudflare connects to your origin for matching requests:

- **Host header override:** send a different `Host`, for example when the origin is an S3 bucket or another platform.
- **Resolve override (DNS record):** send the request to a different hostname.
- **Destination port:** connect on a port like 8080 without the visitor using it.
- **SNI override:** set the TLS server name sent to the origin.

A typical use is serving `example.com/docs/*` from a different backend than the rest of the site.

## 249: What are Configuration Rules?

Configuration Rules turn zone settings on or off for matching requests. For example, you can turn off Rocket Loader for `/checkout`, raise the Security Level for `/admin`, turn off Email Obfuscation on an API path, or change SSL mode, Polish or Automatic HTTPS Rewrites for one hostname.

They replace the "settings" part of the old Page Rules and use the same expression language as other rules.

## 250: What are Cloudflare Snippets?

Snippets are small pieces of JavaScript that run in the request pipeline, matched by a rule expression, for example to change headers, rewrite URLs or return a quick response. They use the same runtime as Workers but are simpler: no bindings, tight limits, and no extra per-request charge on paid plans.

```js
export default {
  async fetch(request) {
    const response = await fetch(request);
    const res = new Response(response.body, response);
    res.headers.set("x-region", request.cf?.continent ?? "unknown");
    return res;
  },
};
```

Use Snippets for small traffic tweaks that rules can't express. Use Workers for real application logic with storage.

## 251: What are the main parts of the Cloudflare Rules language?

An expression is made of fields, operators and functions, joined with `and`, `or` and `not`.

- **Fields:** request data like `http.host`, `http.request.uri.path`, `http.request.uri.query`, `http.cookie`, `ip.src`, `ip.src.country`, `http.request.headers["x-api-key"]`.
- **Operators:** `eq`, `ne`, `lt`, `gt`, `contains`, `matches` (regex, on paid plans), `in` (for sets and lists like `{"US" "CA"}` or `$my_ip_list`), `wildcard`.
- **Functions:** `lower()`, `starts_with()`, `ends_with()`, `len()`, `any()`, `regex_replace()`, `concat()` and others.

```text
(lower(http.request.uri.path) wildcard "/api/*" and not ip.src in $office_ips)
```

The same language is used in WAF, Cache, Redirect, Transform, Origin and Configuration Rules.

## 252: How does session affinity and failover work in Load Balancing?

With session affinity, the load balancer sets a `__cflb` cookie so a user keeps going to the same origin, which matters for apps with server-side sessions. If that origin becomes unhealthy, the user is moved to a healthy one.

For failover, you list pools in order with a fallback pool. If the primary pool has fewer healthy origins than its minimum, traffic moves to the next pool. Zero-downtime failover can also retry a failed request on another origin right away.

## 253: How do you route several services through one Cloudflare Tunnel?

Use ingress rules in the `cloudflared` config. Each rule maps a hostname (and optionally a path) to a local service. The last rule must be a catch-all.

```yaml
tunnel: 6ff42ae2-765d-4adf-8112-31c55c1551ef
credentials-file: /etc/cloudflared/6ff42ae2.json

ingress:
  - hostname: app.example.com
    service: http://localhost:3000
  - hostname: api.example.com
    path: ^/v1/
    service: http://localhost:8080
  - hostname: ssh.example.com
    service: ssh://localhost:22
  - service: http_status:404
```

Most teams now use dashboard-managed tunnels, where the ingress rules live in Cloudflare and `cloudflared` only needs a token: `cloudflared tunnel run --token <token>`.

## 254: How do you give employees access to a private network with Tunnel and WARP?

Run `cloudflared` in the private network and add the network's IP range (for example `10.0.0.0/16`) as a private network route on the tunnel. Employees install WARP and enroll in your Zero Trust organization. WARP sends traffic for that range through Cloudflare to the tunnel.

Then add Gateway network policies so only certain groups can reach certain IPs and ports. This replaces a traditional VPN, and the private network still has no inbound ports open.

## 255: What kinds of Access policies are there?

Each Access application has policies with an action:

- **Allow:** let users in if they match the rules (email, email domain, IdP group, country, device posture, and so on).
- **Block:** deny matching users.
- **Bypass:** skip Access for matching requests, for example a public health check path.
- **Service Auth:** allow non-human clients that send a service token or a valid mTLS certificate, without a login page.

Rules can be combined with Include (any), Require (all) and Exclude (none) to build conditions like "anyone in the Engineering group, who also uses a managed device, but not contractors".

## 256: How do scripts or servers call an app protected by Access?

Create an Access service token. It has a client ID and secret that the caller sends as headers. Add a Service Auth policy to the application that allows that token.

```js
const res = await fetch("https://internal.example.com/api/report", {
  headers: {
    "CF-Access-Client-Id": process.env.CF_ACCESS_CLIENT_ID,
    "CF-Access-Client-Secret": process.env.CF_ACCESS_CLIENT_SECRET,
  },
});
```

Service tokens have an expiry date, so set up alerts or rotation before they expire.

## 257: How can you use Access for SSH or RDP?

Expose the server through Cloudflare Tunnel and protect the hostname with an Access application. Users connect through `cloudflared access ssh` (configured as an SSH ProxyCommand) or through WARP, and must log in with your identity provider first.

Access can also issue short-lived SSH certificates, so you don't have to manage long-lived SSH keys on servers. Every session is logged. There is also a browser-rendered terminal for users without a local SSH client.

## 258: What can Gateway DNS policies do?

Gateway DNS policies decide how DNS queries from your devices and networks are answered. You can:

- Block security risks like malware, phishing and newly seen domains.
- Block content categories, such as gambling or adult content.
- Block or allow specific domains with lists.
- Override answers, for example to send a domain to an internal IP.

```text
Selector: Security Categories   in  {Malware, Phishing}  -> Block
Selector: Domain                in  $blocked_domains    -> Block
```

DNS filtering is light and works for all devices, but HTTP policies with TLS inspection give finer control.

## 259: What are device posture checks?

Posture checks collect information about a device through WARP or integrations with tools like CrowdStrike, Intune, Jamf or SentinelOne. Examples: OS version, disk encryption, firewall on, a certain file or certificate present, or the device is managed.

Access and Gateway policies can then require these checks, so a stolen password alone is not enough to reach internal apps from an unmanaged laptop.

## 260: What is Advanced Certificate Manager?

Advanced Certificate Manager (ACM) is a paid add-on for edge certificates. It lets you order certificates with custom hostnames, including multi-level subdomains like `a.b.example.com`, pick the certificate authority, and set the validity period. It also enables Total TLS, which issues certificates for every proxied hostname automatically.

Business and Enterprise plans can also upload their own custom certificates if company policy requires a specific CA or EV certificate.

## 261: How do CAA records affect Cloudflare certificates?

A CAA record says which certificate authorities can issue certificates for your domain. If you add CAA records that don't include the CAs Cloudflare uses (like Let's Encrypt or Google Trust Services), Universal SSL can't renew and your site will break when the certificate expires.

When Universal SSL is on, Cloudflare automatically adds the needed CAA entries for its CAs if you already have CAA records. Check this when you add CAA records by hand.

## 262: How do you move DNS to Cloudflare without downtime?

1. Add the zone and check that every imported record matches the old provider. Add missing ones, like TXT and MX.
2. Start with records as DNS-only (grey) if you want to change one thing at a time.
3. If DNSSEC is on at the old provider, turn it off at the registrar first and wait for the DS TTL to expire, or do a multi-signer migration.
4. Lower TTLs at the old provider a day before.
5. Change nameservers at the registrar. Both providers answer correctly during the switch, so there's no gap.
6. After the zone is active, turn on the proxy and set SSL to Full (strict).

The DNSSEC step is the one people most often get wrong, and it makes the domain fail to resolve for validating resolvers.

## 263: What should you watch for when putting Cloudflare in front of Vercel or Netlify?

Those platforms have their own CDN and certificates, so proxying through Cloudflare puts two CDNs in a row. That can break their certificate issuance, cache purges and bot protection, and it makes debugging harder. Both platforms recommend DNS-only (grey cloud) records pointing to them.

If you do proxy, use Full (strict), set the right host header, and know that cache settings on both sides affect the result. Often it's simpler to keep Cloudflare for DNS only on those hostnames.

## 264: How do you put Cloudflare in front of an AWS Application Load Balancer or S3?

- **ALB:** create a proxied CNAME to the ALB hostname, install a certificate on the ALB (ACM) for your domain and use Full (strict). Limit the ALB security group to Cloudflare IP ranges or use a shared secret header added by a Transform Rule.
- **S3:** for a static site bucket, point a proxied CNAME at the bucket's website endpoint and set the host header with an Origin Rule if the bucket name differs. Many teams now move such content to R2 instead, to avoid S3 egress fees.

In both cases the AWS side should only accept traffic that came through Cloudflare.

## 265: How do you cache different versions for mobile and desktop?

If your origin returns different HTML for mobile and desktop on the same URL, add the device type to the cache key with a Cache Rule (Cache by device type). Cloudflare then sorts visitors into mobile, tablet and desktop and caches each version separately, adding a `CF-Device-Type` header to origin requests.

A better long-term fix is responsive design, so one cached version works for every device.

## 266: How do you query Cloudflare analytics with the GraphQL API?

The GraphQL Analytics API gives you detailed traffic, cache, firewall and Workers data. You send queries to `https://api.cloudflare.com/client/v4/graphql` with an API token.

```js
const query = `query ($zone: String!, $since: Time!) {
  viewer {
    zones(filter: { zoneTag: $zone }) {
      httpRequestsAdaptiveGroups(limit: 10, filter: { datetime_geq: $since },
        orderBy: [count_DESC]) {
        count
        dimensions { clientRequestPath edgeResponseStatus }
      }
    }
  }
}`;

const res = await fetch("https://api.cloudflare.com/client/v4/graphql", {
  method: "POST",
  headers: {
    authorization: `Bearer ${process.env.CF_API_TOKEN}`,
    "content-type": "application/json",
  },
  body: JSON.stringify({
    query,
    variables: { zone: process.env.ZONE_ID, since: "2026-12-01T00:00:00Z" },
  }),
});
console.log(JSON.stringify(await res.json(), null, 2));
```

Data sets and how far back you can query depend on your plan.

## 267: How do you set up alerts in Cloudflare?

Use Notifications in the dashboard. You can be alerted by email, webhook or PagerDuty for events like origin health check failures, DDoS attacks, WAF spikes, SSL certificate problems, usage-based billing thresholds, Workers errors or Tunnel health changes.

Webhooks let you post alerts to Slack, Teams or your own incident tool.

## 268: How do you keep the Workers bill under control?

- Set a CPU limit per Worker with `limits.cpu_ms`, so a bug or attack can't run up huge CPU time.
- Turn on usage-based billing notifications.
- Serve static files through static assets (free) instead of Worker code.
- Cache responses so fewer requests run code that hits storage.
- Put rate limiting or WAF rules in front of expensive endpoints.
- Use sampling for logs on high traffic Workers.

```jsonc
{ "limits": { "cpu_ms": 50 } }
```

Requests that go over the limit fail with an error, so set it above your normal peak.

## 269: How are Durable Objects billed?

Durable Objects are billed for requests (including RPC calls, WebSocket messages and alarms), for duration (the time an object is active in memory, measured in GB-seconds) and for storage (rows read and written plus stored data for SQLite storage).

Duration is often the biggest cost for objects holding WebSockets. The Hibernation API helps a lot, because you don't pay duration while an object sleeps with open connections. SQLite-backed Durable Objects are also available on the Free plan with smaller limits.

## 270: How do you keep a Worker's bundle small?

- Check the size with `wrangler deploy --dry-run --outdir dist`.
- Avoid large libraries when a Web API does the job (for example `fetch` instead of `axios`, `crypto.subtle` instead of a crypto library).
- Import only what you use, so tree shaking can remove the rest.
- Load rarely used code with dynamic `import()` so it's only parsed when needed.
- Keep big data out of the bundle, in KV, R2 or static assets.

Smaller bundles start faster and stay under the size limit.

## 271: Why do some npm packages fail in Workers?

Packages fail when they depend on things Workers don't have, such as:

- Native addons (`.node` files compiled for Node.js).
- A real file system, child processes or long-running background threads.
- Node APIs that are not implemented, or old globals like `XMLHttpRequest`.
- Code that reads files at runtime, like templates or certificates, with `fs.readFileSync`.

Turning on Node.js compatibility fixes many cases. Otherwise look for a version that uses Web APIs, such as the edge or browser build of the package, or swap it for a lighter alternative.

## 272: Why is it risky to store request data in global variables in a Worker?

An isolate is reused for many requests, sometimes at the same time. A global variable is shared between them. If you put request data there, like the current user, another request may read or overwrite it, which can leak data between users.

```js
let currentUser; // shared by all requests in this isolate: don't do this

export default {
  async fetch(request) {
    currentUser = request.headers.get("x-user");
    await doWork();
    return new Response(`Hello ${currentUser}`); // may be another user's name
  },
};
```

Pass request data through function arguments or use `AsyncLocalStorage`. Globals are fine for caches of data that is the same for everyone, like a parsed config.

## 273: How do you read a request body twice?

A body is a stream that can be read only once. Clone the request (or response) before reading, or read it once into a variable and reuse it.

```js
export default {
  async fetch(request) {
    const copy = request.clone();
    const json = await request.json();
    await logRawBody(await copy.text());
    return Response.json(json);
  },
};
```

Cloning tees the stream, so both copies are buffered as they are read. For large bodies, prefer reading once.

## 274: How do you verify a webhook signature in a Worker?

Compute an HMAC of the raw body with your shared secret using `crypto.subtle` and compare it to the signature header in constant time.

```js
async function verifySignature(secret, body, signatureHex) {
  const enc = new TextEncoder();
  const key = await crypto.subtle.importKey(
    "raw",
    enc.encode(secret),
    { name: "HMAC", hash: "SHA-256" },
    false,
    ["verify"],
  );
  const sig = new Uint8Array(
    signatureHex.match(/.{2}/g).map((b) => parseInt(b, 16)),
  );
  return crypto.subtle.verify("HMAC", key, sig, enc.encode(body));
}

export default {
  async fetch(request, env) {
    const body = await request.text();
    const signature = request.headers.get("x-signature") ?? "";
    if (
      !/^[0-9a-f]{64}$/i.test(signature) ||
      !(await verifySignature(env.WEBHOOK_SECRET, body, signature))
    ) {
      return new Response("Bad signature", { status: 401 });
    }
    return new Response("ok");
  },
};
```

Always verify the raw body text, not re-serialized JSON, because any change in whitespace breaks the signature. `crypto.subtle.verify` compares in constant time.

## 275: How do you handle Stripe webhooks in a Worker?

The Stripe SDK works in Workers. Use the async verification method with the Web Crypto provider, since there is no Node.js `crypto` sync path.

```js
import Stripe from "stripe";

export default {
  async fetch(request, env) {
    const stripe = new Stripe(env.STRIPE_KEY);
    const body = await request.text();
    const signature = request.headers.get("stripe-signature");

    let event;
    try {
      event = await stripe.webhooks.constructEventAsync(
        body,
        signature,
        env.STRIPE_WEBHOOK_SECRET,
        undefined,
        Stripe.createSubtleCryptoProvider(),
      );
    } catch {
      return new Response("Invalid signature", { status: 400 });
    }

    await env.STRIPE_EVENTS.send({ id: event.id, type: event.type });
    return new Response("ok");
  },
};
```

Respond quickly and push the real work to a Queue, because Stripe retries if your endpoint is slow or fails.

## 276: How do you redirect users by country in a Worker?

Read `request.cf.country` and redirect to the right regional site. Keep a fallback for unknown countries.

```js
const SITES = { DE: "https://example.de", FR: "https://example.fr" };

export default {
  async fetch(request) {
    const url = new URL(request.url);
    const country = request.cf?.country;
    const target = SITES[country];
    if (target && url.pathname === "/") {
      return Response.redirect(target, 302);
    }
    return fetch(request);
  },
};
```

Use 302, not 301, because the right answer depends on who is asking. Also let users switch region manually and remember their choice in a cookie, since geolocation is not always right (VPNs, travelers).

## 277: How do you run an A/B test with a Worker?

Assign each visitor to a group once, store the group in a cookie, and send them to the matching version.

```js
export default {
  async fetch(request) {
    const url = new URL(request.url);
    if (url.pathname !== "/") return fetch(request);

    const cookie = request.headers.get("cookie") ?? "";
    let group = cookie.match(/ab_group=(a|b)/)?.[1];
    const isNew = !group;
    if (!group) group = Math.random() < 0.5 ? "a" : "b";

    url.pathname = group === "a" ? "/index-a.html" : "/index-b.html";
    const response = await fetch(url.toString(), request);
    const res = new Response(response.body, response);
    if (isNew)
      res.headers.append(
        "set-cookie",
        `ab_group=${group}; Path=/; Max-Age=2592000; Secure`,
      );
    return res;
  },
};
```

Since the choice happens at the edge, there is no flicker in the browser, and both versions can still be cached as separate URLs.

## 278: How do you build feature flags with KV?

Store flags as JSON in KV, read them with a local cache TTL, and evaluate them per request.

```js
async function getFlags(env) {
  return (await env.FLAGS.get("flags", { type: "json", cacheTtl: 60 })) ?? {};
}

export default {
  async fetch(request, env) {
    const flags = await getFlags(env);
    const userId = request.headers.get("x-user-id") ?? "";
    const inRollout =
      flags.newCheckout && hash(userId) % 100 < flags.newCheckout.percent;
    return Response.json({ newCheckout: Boolean(inRollout) });
  },
};

function hash(str) {
  let h = 0;
  for (const c of str) h = (h * 31 + c.charCodeAt(0)) >>> 0;
  return h;
}
```

Changes take up to about a minute to reach every location, which is fine for flags. Hashing the user ID keeps each user in the same group.

## 279: How do you show a maintenance page with a Worker?

Put a Worker on the route and return a maintenance page for everyone except your own team, which you can recognize by IP or a secret cookie.

```js
export default {
  async fetch(request, env) {
    const ip = request.headers.get("cf-connecting-ip");
    const bypass = env.ADMIN_IPS.split(",").includes(ip);
    if (env.MAINTENANCE === "on" && !bypass) {
      return new Response("<h1>Back soon</h1>", {
        status: 503,
        headers: { "content-type": "text/html", "retry-after": "3600" },
      });
    }
    return fetch(request);
  },
};
```

Return `503` with `Retry-After` so search engines know it is temporary and don't drop your pages.

## 280: How do you serve private R2 files with signed links from a Worker?

Make links that include an expiry time and an HMAC signature. The Worker checks both before streaming the file from R2.

```js
async function sign(secret, data) {
  const key = await crypto.subtle.importKey(
    "raw",
    new TextEncoder().encode(secret),
    { name: "HMAC", hash: "SHA-256" },
    false,
    ["sign"],
  );
  const mac = await crypto.subtle.sign(
    "HMAC",
    key,
    new TextEncoder().encode(data),
  );
  return btoa(String.fromCharCode(...new Uint8Array(mac))).replace(
    /[+/=]/g,
    (c) => ({ "+": "-", "/": "_", "=": "" })[c],
  );
}

export default {
  async fetch(request, env) {
    const url = new URL(request.url);
    const key = url.pathname.slice(1);
    const exp = Number(url.searchParams.get("exp"));
    const sig = url.searchParams.get("sig");

    if (!exp || Date.now() / 1000 > exp)
      return new Response("Link expired", { status: 403 });
    if (sig !== (await sign(env.LINK_SECRET, `${key}:${exp}`)))
      return new Response("Bad link", { status: 403 });

    const object = await env.BUCKET.get(key);
    if (!object) return new Response("Not found", { status: 404 });
    return new Response(object.body, {
      headers: {
        "content-type":
          object.httpMetadata?.contentType ?? "application/octet-stream",
      },
    });
  },
};
```

Your app generates links with the same `sign` function. This works on your own domain and with caching, unlike S3 presigned URLs.

## 281: How do you add HTTP basic auth in front of a site with a Worker?

Check the `Authorization` header and ask the browser for credentials if it's missing or wrong. Compare in constant time.

```js
async function safeEqual(a, b) {
  const enc = new TextEncoder();
  const [ha, hb] = await Promise.all([
    crypto.subtle.digest("SHA-256", enc.encode(a)),
    crypto.subtle.digest("SHA-256", enc.encode(b)),
  ]);
  return crypto.subtle.timingSafeEqual(ha, hb);
}

export default {
  async fetch(request, env) {
    const header = request.headers.get("authorization") ?? "";
    const expected = "Basic " + btoa(`${env.BASIC_USER}:${env.BASIC_PASS}`);
    if (!(await safeEqual(header, expected))) {
      return new Response("Login required", {
        status: 401,
        headers: { "www-authenticate": 'Basic realm="staging"' },
      });
    }
    return fetch(request);
  },
};
```

Basic auth is fine for a staging site. For real users, Cloudflare Access gives you SSO and logs with no code.

## 282: How can you cache responses to POST requests, such as GraphQL queries?

The Cache API and the CDN only cache `GET`. For read-only `POST` requests, build a `GET` cache key from a hash of the body and use the Cache API with it.

```js
export default {
  async fetch(request, env, ctx) {
    const body = await request.clone().text();
    const digest = await crypto.subtle.digest(
      "SHA-256",
      new TextEncoder().encode(body),
    );
    const hash = [...new Uint8Array(digest)]
      .map((b) => b.toString(16).padStart(2, "0"))
      .join("");
    const cacheKey = new Request(`https://cache.internal/graphql/${hash}`, {
      method: "GET",
    });

    const cache = caches.default;
    let response = await cache.match(cacheKey);
    if (!response) {
      response = await fetch(request);
      if (response.ok && !body.includes("mutation")) {
        response = new Response(response.body, response);
        response.headers.set("cache-control", "public, max-age=60");
        ctx.waitUntil(cache.put(cacheKey, response.clone()));
      }
    }
    return response;
  },
};
```

Only cache queries that are the same for every user, and never mutations. The string check here is simple; a real version should parse the operation type.

## 283: What are _headers and _redirects files?

They are plain text files in your static output folder that set headers and redirects without code. Pages introduced them, and Workers static assets support them too.

```text
# _redirects
/old-blog/*  /blog/:splat  301
/docs        https://docs.example.com  302
```

```text
# _headers
/assets/*
  Cache-Control: public, max-age=31536000, immutable
/*
  X-Frame-Options: DENY
```

They are applied before your Worker runs and only affect static asset responses.

## 284: What happens to variables you set in the dashboard when you deploy with Wrangler?

Wrangler treats the config file as the source of truth. A deploy replaces plain text variables with what is in the file, so vars added in the dashboard are removed. Secrets are not touched by deploys.

Set `"keep_vars": true` if you really need to keep dashboard vars. The better habit is to keep all non-secret settings in the config file in Git, and make dashboard edits only in emergencies.

## 285: How do you develop several Workers that call each other locally?

Run them together in one `wrangler dev` session by passing several config files. The first one is the main Worker, and service bindings between them work locally.

```bash
npx wrangler dev -c ./api/wrangler.jsonc -c ./auth/wrangler.jsonc
```

With the Vite plugin, you list the extra Workers in `auxiliaryWorkers`. This avoids running each Worker in its own terminal and wiring them together by hand.

## 286: When should you use a rate limiting rule, the rate limiting binding or a Durable Object?

- **Rate limiting rule (WAF):** blocks traffic before it reaches your Worker or origin. No code. Best for protecting endpoints from abuse by IP or header.
- **Rate limiting binding:** limits inside your Worker code with custom keys, like a user ID after auth. Fast, approximate, per location.
- **Durable Object:** exact global counts, like "1000 API calls per month per customer". Slower and costs more, but precise and consistent.

Many APIs use a WAF rule for abuse plus a Durable Object or database for paid quotas.

## 287: What is Secrets Store?

Secrets Store is an account-level store for secrets that many Workers (and other Cloudflare products) can share. You create a secret once, then bind it to each Worker that needs it, instead of setting the same API key on every Worker separately.

```jsonc
{
  "secrets_store_secrets": [
    {
      "binding": "OPENAI_KEY",
      "store_id": "<store-id>",
      "secret_name": "openai-key",
    },
  ],
}
```

```js
const key = await env.OPENAI_KEY.get();
```

Rotating the secret in one place updates it for every Worker. Access is controlled with account roles.

## 288: How do you keep data in a specific region on Cloudflare?

- **R2:** create the bucket with a jurisdiction (for example `eu`) so objects are stored only there.
- **Durable Objects:** use a jurisdiction namespace so objects run and store data only there.
- **D1:** set a jurisdiction when creating the database.
- **Data Localization Suite (Enterprise):** Regional Services limits where TLS is terminated and traffic is inspected, and Customer Metadata Boundary keeps logs and analytics in the EU or US.

Workers code itself still runs worldwide unless you limit it, so make sure personal data is only stored and processed in the regional services.

## 289: What is Cloudflare for SaaS?

Cloudflare for SaaS lets your customers use their own domains with your SaaS app. A customer creates a CNAME from `shop.customer.com` to your hostname, you add it as a custom hostname through the API, and Cloudflare issues and renews the certificate and sends the traffic to your fallback origin.

```js
await client.customHostnames.create({
  zone_id: process.env.ZONE_ID,
  hostname: "shop.customer.com",
  ssl: { method: "http", type: "dv" },
});
```

Your WAF, caching and Workers apply to all custom hostnames, and you can read the hostname in your app to know which customer it is.

## 290: How do you serve a single-page app's routes and static files correctly with caching?

Hashed build files like `assets/app.3f9a1c.js` never change, so cache them for a year with `immutable`. `index.html` changes every deploy and points to the new hashes, so cache it for a short time or revalidate it.

```text
# _headers
/assets/*
  Cache-Control: public, max-age=31536000, immutable
/index.html
  Cache-Control: public, max-age=0, must-revalidate
```

With Workers static assets, Cloudflare serves new files right after deploy, so users get the new `index.html` and the new hashed files together.

## 291: How do you give each customer their own D1 database?

Create a database per tenant through the API and keep a mapping from tenant to database ID. A Worker can't bind thousands of databases statically, so you either query them through the D1 REST API or use Workers for Platforms with a dispatch Worker per tenant.

```js
const db = await client.d1.database.create({
  account_id: process.env.CF_ACCOUNT_ID,
  name: `tenant-${tenantId}`,
});
```

Per-tenant databases keep data separate, make deleting a customer simple and spread load. The cost is more work for migrations, which you must run on every database.

## 292: How do you run Durable Object per user to store user state?

Use the user ID as the object name. Each user gets their own object with private SQLite storage, and all of that user's requests go to the same place.

```js
import { DurableObject } from "cloudflare:workers";

export class UserState extends DurableObject {
  async getCart() {
    return (await this.ctx.storage.get("cart")) ?? [];
  }
  async addToCart(item) {
    const cart = await this.getCart();
    cart.push(item);
    await this.ctx.storage.put("cart", cart);
    return cart;
  }
}

export default {
  async fetch(request, env) {
    const userId = await authenticate(request, env);
    const user = env.USER_STATE.getByName(userId);
    return Response.json(await user.getCart());
  },
};
```

This scales well because load is spread across millions of objects. Cross-user queries, like reports, need a separate store such as D1 or Analytics Engine.

## 293: How do you add personal content to a cached page?

Cache the shared HTML, then insert the personal parts in a Worker with HTMLRewriter for each request.

```js
export default {
  async fetch(request, env) {
    const page = await fetch(request); // cached by Cloudflare
    const user = await getUserFromCookie(request, env);
    return new HTMLRewriter()
      .on("#user-name", {
        element(el) {
          el.setInnerContent(user ? user.name : "Guest");
        },
      })
      .transform(page);
  },
};
```

The origin only builds the page once, and each user still sees their name. Make sure the cached HTML doesn't contain anyone's personal data.

## 294: What is the difference between Workers KV and the Cache API for caching?

- **Cache API:** local to one data center, free to use, can be evicted any time and can't be read by other locations. Good for short-term caching of responses.
- **KV:** global, durable until the TTL, readable from everywhere, but you pay for reads and writes and writes are limited per key.

Use the Cache API when a miss is cheap and the data is location-specific. Use KV when you want one write to be available everywhere, or when misses are expensive.

## 295: How do you run Wrangler commands against remote resources during local development?

In Wrangler 4 everything is local by default. You can mark single bindings as remote, so your local Worker uses the real resource on Cloudflare.

```jsonc
{
  "r2_buckets": [
    { "binding": "MEDIA", "bucket_name": "prod-media", "remote": true },
  ],
  "d1_databases": [
    { "binding": "DB", "database_name": "dev-db", "database_id": "<id>" },
  ],
}
```

Here `MEDIA` hits the real bucket while `DB` stays local. This is useful for bindings that don't have a local version, like Workers AI or Browser Rendering. Be careful not to write to production data by accident.

## 296: Why does a fetch to another Worker on the same zone not reach that Worker?

A subrequest from a Worker to a hostname on its own zone skips the Workers on that zone and goes to the origin. This prevents loops, but it surprises people who try to call `https://example.com/auth/*` (handled by another Worker) from a Worker on `example.com/api/*`.

The fix is a service binding. It needs no public URL, adds no extra request cost and is faster. Calling Workers in the same account through public URLs is also limited, so service bindings are the supported way for Workers to talk to each other.

## 297: How do you make Workers code work with both static assets and API routes in Hono?

Let Hono handle API routes and pass everything else to the assets binding.

```js
import { Hono } from "hono";

const app = new Hono();

app.get("/api/time", (c) => c.json({ now: new Date().toISOString() }));

app.all("*", (c) => c.env.ASSETS.fetch(c.req.raw));

export default app;
```

With `not_found_handling: "single-page-application"` the assets binding returns `index.html` for client routes.

## 298: How do you use environment-specific bindings in TypeScript safely?

Run `wrangler types` after changing bindings. It creates an `Env` interface that matches your config. With environments, it can include bindings from all of them, and you check for optional ones at runtime.

```ts
export default {
  async fetch(request, env): Promise<Response> {
    const greeting = await env.SETTINGS.get("greeting");
    return new Response(greeting ?? "hi");
  },
} satisfies ExportedHandler<Env>;
```

Add `wrangler types --check` to CI so the generated types fail the build if someone changes the config and forgets to regenerate them.

## 299: How do you schedule a task for a specific time per user?

Cron Triggers run on a global schedule, not per user. For per-user timing, use a Durable Object alarm (one per user) or a Workflow with `step.sleep` or `step.sleepUntil`.

```js
// inside a Workflow
await step.sleepUntil(
  "until renewal reminder",
  new Date(event.payload.renewAt).getTime() - 3 * 24 * 3600 * 1000,
);
await step.do("send reminder", () =>
  sendReminder(this.env, event.payload.userId),
);
```

Queues with `delaySeconds` also work for delays of up to 12 hours.

## 300: How do you protect a Worker API with an API key per client?

Store hashed API keys with their owner in KV or D1, hash the key sent by the client and look it up.

```js
async function sha256(text) {
  const digest = await crypto.subtle.digest(
    "SHA-256",
    new TextEncoder().encode(text),
  );
  return [...new Uint8Array(digest)]
    .map((b) => b.toString(16).padStart(2, "0"))
    .join("");
}

export default {
  async fetch(request, env) {
    const key = request.headers.get("x-api-key");
    if (!key) return new Response("Missing API key", { status: 401 });

    const client = await env.API_KEYS.get(await sha256(key), { type: "json" });
    if (!client || client.revoked)
      return new Response("Invalid API key", { status: 401 });

    return Response.json({ hello: client.name });
  },
};
```

Storing only hashes means a leak of the store doesn't leak working keys. Combine this with the rate limiting binding using the client ID as the key.

# Advanced Questions (301-450)

## 301: How does the Workers runtime keep tenants isolated from each other?

Many customers' Workers run in the same process, each in its own V8 isolate with a separate heap. On top of V8's sandbox, Cloudflare adds several layers: a second Linux-level sandbox around the process, grouping of isolates by trust level, quick patching of V8 security fixes (often faster than Chrome ships them), and limits on APIs that help with side-channel attacks.

To reduce Spectre-style timing attacks, Workers have no shared memory threads and timers don't advance during code execution. Cloudflare can also move a suspicious Worker to its own process.

## 302: Why does Date.now() not advance while a Worker is computing?

In Workers, `Date.now()` and `performance.now()` only move forward after I/O, such as a `fetch` or a storage call. During pure CPU work, the clock looks frozen.

This is a defense against Spectre-type attacks, which need a precise timer to measure tiny timing differences. The side effect is that you can't time a CPU-heavy function with `Date.now()` in production. Use the CPU time metrics in the dashboard, or profile locally with DevTools.

## 303: How can a Worker leak memory, and how do you notice it?

Isolates live for many requests, so anything you keep in global scope stays in memory. An in-memory cache without a size limit, event listeners added per request or arrays that keep growing will slowly use up the 128 MB limit. When that happens the isolate is reset and in-flight requests can fail with "exceeded memory" errors.

Bound every global cache (for example an LRU with a max size), avoid per-request globals, and watch for 1102 errors or memory errors in Workers Logs. Locally you can take heap snapshots in DevTools.

## 304: In what order does Cloudflare process an incoming HTTP request?

Roughly, a request goes through:

1. Network layer DDoS protection and TLS termination.
2. Security features: HTTP DDoS rules, IP Access rules, WAF custom rules, rate limiting rules, managed rules, bot rules.
3. URL rewrites, request header changes, redirects and configuration rules.
4. Workers (on routes or custom domains).
5. Cache lookup for the request (or the Worker's subrequest), then origin rules and the request to the origin on a miss.
6. Response header transforms, compression and other response features.

Knowing the order explains things like why a redirect rule runs before your Worker, and why a WAF block never reaches your Worker logs.

## 305: Where does a Worker sit relative to the Cloudflare cache?

A Worker runs in front of the cache. The incoming request hits the Worker first, and when the Worker calls `fetch()` to the origin, that subrequest goes through the zone's cache. So the Worker runs on every request, even when the response ends up coming from cache.

This means Workers can change cache keys, cache API responses, or skip the cache, but you pay for an invocation on every request. If a route only needs caching, a Cache Rule without a Worker is cheaper.

## 306: How do Durable Objects guarantee consistency without locks?

Each Durable Object runs in a single thread in one location, so only one piece of its code runs at a time. On top of that, the runtime uses input gates and output gates:

- **Input gates:** while the object waits for a storage operation, no new events are delivered, so another request can't sneak in between your read and your write.
- **Output gates:** responses and outgoing messages are held until the writes they depend on are durable, so a client never sees a result that could be lost.

Together they make simple code like "read, change, write" safe, as long as you don't `await` a `fetch` to an outside service in the middle, which opens the gate.

## 307: What happens to Durable Object state if the object crashes or is moved?

Anything in `ctx.storage` is durable and survives. In-memory variables are lost, because the object may be evicted when idle, restarted after an error, or moved after a deploy or machine failure.

So treat memory as a cache: rebuild it from storage in the constructor (inside `blockConcurrencyWhile`) or lazily. A deploy of new code also restarts all objects, and open WebSockets that are not hibernatable are disconnected, so clients must reconnect.

## 308: How would you build an exact rate limiter with Durable Objects?

Use one object per key (user, API key or IP). It keeps a sliding window of timestamps or a token bucket in memory and storage, and answers "allowed or not" for each call.

```js
import { DurableObject } from "cloudflare:workers";

export class TokenBucket extends DurableObject {
  async take(capacity = 60, refillPerSec = 1) {
    const now = Date.now() / 1000;
    const state = (await this.ctx.storage.get("b")) ?? {
      tokens: capacity,
      at: now,
    };
    state.tokens = Math.min(
      capacity,
      state.tokens + (now - state.at) * refillPerSec,
    );
    state.at = now;
    const allowed = state.tokens >= 1;
    if (allowed) state.tokens -= 1;
    await this.ctx.storage.put("b", state);
    return allowed;
  }
}
```

The single-threaded model makes the count exact. The cost is a round trip to the object's location, so for pure abuse protection the rate limiting binding or WAF rules are faster.

## 309: How do you design a chat room service with Durable Objects?

- One Durable Object per room, found with `getByName(roomId)`.
- The Worker authenticates the user, then forwards the WebSocket upgrade to the room object.
- The room accepts the socket with the Hibernation API, stores the user ID with `serializeAttachment`, and broadcasts messages to `ctx.getWebSockets()`.
- Messages are saved in the object's SQLite storage, so new users can load recent history.
- An alarm can trim old messages or archive them to R2.

Rooms scale horizontally because each one is independent. A very large room (tens of thousands of users) needs to be split across several objects that fan out messages.

## 310: How do you handle a "hot" Durable Object that gets too much traffic?

A single object handles requests one at a time on one thread, so there is a ceiling (roughly around a thousand simple requests per second, less with heavy work). If one key gets more than that, shard it:

- Split the key into N objects, like `counter:page:0` to `counter:page:9`, pick one at random for writes and sum them for reads.
- Batch writes in the Worker or in a Queue before sending them to the object.
- Keep reads off the object by caching results in KV or the Cache API.

Design keys so load spreads naturally, for example per user rather than one global object.

## 311: What are the limits of Durable Object storage and when should you split data?

Each SQLite-backed object has its own database with a size limit (10 GB on Paid). Since each object runs on one thread, both size and throughput are bounded per object.

Split data when one object would hold data for many independent users, when a single object approaches the size limit, or when it becomes a throughput bottleneck. The common pattern is one object per natural unit (user, document, room, tenant), with a separate database like D1 for queries across units.

## 312: How does Durable Object location affect latency?

An object lives in one data center, usually near where it was first used. Requests from users far away must travel to that location and back. For a chat room with users in the US and Europe, one group always pays extra latency.

You can reduce the impact with location hints when creating objects, by caching reads at the edge, and by keeping per-user objects near each user. For truly global low-latency reads, combine Durable Objects (for writes and coordination) with KV or the Cache API (for reads).

## 313: Are Durable Object alarms guaranteed to run exactly once?

No, they run at least once. An alarm is retried with exponential backoff if `alarm()` throws, and in rare failures it can run again even after succeeding. The `alarm()` handler gets an info object with `retryCount` and `isRetry`.

Make alarm handlers idempotent: check in storage whether the work was already done before doing it again, and set the next alarm only after the current work is saved.

## 314: What is point-in-time recovery for Durable Objects?

SQLite-backed Durable Objects keep a history of changes for 30 days. You can get a bookmark for a past time and restore the object's storage to that point.

```js
const bookmark = await this.ctx.storage.getBookmarkForTime(
  Date.now() - 60 * 60 * 1000,
);
await this.ctx.storage.onNextSessionRestoreBookmark(bookmark);
this.ctx.abort(); // restart the object so the restore takes effect
```

It is useful to recover one object (for example one customer's data) after a bug, without touching other objects.

## 315: When would you choose Durable Objects over D1?

Choose Durable Objects when:

- You need coordination: WebSockets, locks, ordered processing, real-time state.
- Data naturally splits per user, room or document, and each piece is small.
- You want compute and data in the same place, so queries are synchronous and very fast.

Choose D1 when you need SQL across all your data, a classic relational model, simple admin tooling, or when data doesn't split cleanly. Many apps use both: Durable Objects for live state and D1 for records and reporting.

## 316: How does D1 read replication work?

With read replication turned on, D1 keeps read-only copies of the database in several regions. Read queries can go to a nearby replica, while writes always go to the primary. Replicas lag behind the primary a little.

To keep reads consistent for a user, you use the Sessions API. A session tracks a bookmark (a point in the database's history) and makes sure later queries see at least that point, even if they hit a different replica.

## 317: How do you use the D1 Sessions API?

Start a session with `withSession`, run queries on it, and return the bookmark to the client so its next request continues from there.

```js
export default {
  async fetch(request, env) {
    const bookmark =
      request.headers.get("x-d1-bookmark") ?? "first-unconstrained";
    const session = env.DB.withSession(bookmark);

    if (request.method === "POST") {
      await session
        .prepare("INSERT INTO notes (text) VALUES (?)")
        .bind("hi")
        .run();
    }
    const { results } = await session
      .prepare("SELECT * FROM notes ORDER BY id DESC LIMIT 20")
      .all();

    const response = Response.json(results);
    response.headers.set("x-d1-bookmark", session.getBookmark() ?? "");
    return response;
  },
};
```

`first-unconstrained` lets the first query go to any replica. `first-primary` sends the first query to the primary to get the latest data. Passing the bookmark gives "read your own writes" consistency.

## 318: What are the scaling limits of D1 and how do you design around them?

Each D1 database is a single SQLite database with one writer, so writes are processed one at a time, and each database has a size limit of 10 GB. Query throughput depends on how long queries take: a 1 ms query allows about a thousand queries per second, a 100 ms query only about ten.

Design around it by:

- Keeping queries fast with indexes.
- Using read replication for read-heavy traffic.
- Splitting data into many databases, for example per tenant or per region.
- Moving heavy analytics to another system.

## 319: Why can't you run interactive transactions in D1, and what do you do instead?

D1 runs queries over the network to a single-writer database. An interactive transaction (`BEGIN`, read, think in the Worker, write, `COMMIT`) would hold the write lock while the Worker waits, blocking everyone else. So D1 offers `batch()` for atomic groups of statements instead.

Instead of read-then-write logic in JavaScript, put the condition in SQL:

```js
const result = await env.DB.prepare(
  "UPDATE inventory SET stock = stock - ? WHERE sku = ? AND stock >= ?",
)
  .bind(1, "SKU-1", 1)
  .run();

if (result.meta.changes === 0) {
  return new Response("Out of stock", { status: 409 });
}
```

For complex multi-step logic, a Durable Object with its own SQLite storage gives you real transactions with `transactionSync()`.

## 320: How does Workers KV work internally?

KV stores data in a small number of central stores. Each Cloudflare location caches values it reads, for at least 60 seconds by default. Reads of popular keys are served from the local cache and are very fast; reads of rare keys must go to a central store and are slower.

A write goes to the central store, and cached copies in other locations keep the old value until their cache expires. That is where the up to 60 second delay comes from. You can raise `cacheTtl` on `get` to keep values cached longer for faster reads, at the cost of seeing updates later.

## 321: What mistakes do people make with KV consistency?

- Writing a value and then reading it from a different location right away (for example in a second request handled elsewhere), expecting to see the new value.
- Using KV for counters with read-modify-write. Two writes at the same time overwrite each other, and the per-key write rate limit makes it worse.
- Using `list()` to find just-created keys.
- Storing session data and expecting instant logout everywhere.

For these cases, use Durable Objects or D1. Use KV for data that is written rarely and where a short delay is fine.

## 322: What consistency does R2 provide?

R2 is strongly consistent for object operations. After a `put` succeeds, any `get` from anywhere returns the new object, and after a `delete`, the object is gone. Listing is also strongly consistent.

That is different from KV and makes R2 safe for things like "upload, then immediately process". If you put a cache in front of R2 (for example with a custom domain), the cached copy can still be stale until it expires or is purged.

## 323: What is R2 Data Catalog?

R2 Data Catalog is a managed Apache Iceberg catalog built into R2. It lets you store large analytical tables as Iceberg tables in a bucket and query them with tools like Spark, Snowflake, DuckDB or PyIceberg, through the standard Iceberg REST catalog API.

Together with R2's zero egress fees, it lets you keep one copy of your data lake and query it from any cloud without paying to move the data. Cloudflare also offers R2 SQL for querying these tables directly.

## 324: How do you migrate data from S3 to R2?

Two built-in tools:

- **Super Slurper:** copies all objects (or a prefix) from S3, GCS or another S3-compatible store into R2 in one job.
- **Sippy:** incremental migration. R2 serves reads and, on a miss, fetches the object from S3, returns it and copies it to R2. Over time the hot data moves with no big copy job.

A common plan is to turn on Sippy, switch the app to read and write R2, then run Super Slurper for the remaining cold data, and finally remove the S3 bucket. This avoids paying S3 egress for everything at once.

## 325: What delivery guarantees do Cloudflare Queues give?

Queues give at-least-once delivery. A message is delivered until it is acked or runs out of retries. A consumer can see the same message more than once, for example if it processed the message but crashed before acking. Order is not guaranteed.

So consumers must be idempotent. Use a unique ID for each message and record processed IDs (in D1, KV or a Durable Object), or make the operation naturally safe to repeat, like an upsert.

## 326: How do you scale a Queue consumer?

Queues automatically runs several consumer invocations at once when the backlog grows, up to a maximum concurrency you can set. Each invocation gets a batch.

Tune it with:

- `max_batch_size` and `max_batch_timeout` to balance latency and per-invocation overhead.
- `max_concurrency` to protect a downstream service from too many parallel calls.
- `retry_delay` to back off when the downstream is failing.

If your consumer calls a rate-limited API, lower concurrency or use delays instead of letting retries hammer it.

## 327: What are pull consumers in Cloudflare Queues?

A pull consumer reads messages over HTTP instead of having a Worker invoked. Any service, for example a Node.js app in another cloud, can call the pull endpoint, get a batch with lease IDs, process it and ack each message.

```js
const base = `https://api.cloudflare.com/client/v4/accounts/${ACCOUNT_ID}/queues/${QUEUE_ID}/messages`;
const headers = {
  authorization: `Bearer ${TOKEN}`,
  "content-type": "application/json",
};

const pulled = await fetch(`${base}/pull`, {
  method: "POST",
  headers,
  body: JSON.stringify({ batch_size: 10, visibility_timeout_ms: 30000 }),
}).then((r) => r.json());

const acks = [];
for (const msg of pulled.result.messages) {
  await handle(msg.body);
  acks.push({ lease_id: msg.lease_id });
}
await fetch(`${base}/ack`, {
  method: "POST",
  headers,
  body: JSON.stringify({ acks }),
});
```

Messages not acked before the visibility timeout become available again.

## 328: Why must code outside step.do in a Workflow be deterministic?

When a Workflow resumes (after a sleep, a failure or a restart), the engine runs your `run` function again from the top. Finished steps return their saved results instantly instead of running again. Code between steps runs again every time.

So anything outside `step.do`, like `Math.random()`, `Date.now()` or a `fetch`, can give a different result on replay and send the workflow down a different path. Put all side effects and non-deterministic values inside steps, so they are recorded once.

```js
// wrong: different value on each replay
const id = crypto.randomUUID();

// right: recorded once
const id2 = await step.do("make id", async () => crypto.randomUUID());
```

## 329: How do you make Workflow steps safe to retry?

A step can run more than once if it fails partway through, or if the engine crashes after the work but before saving the result. So each step should be idempotent:

- Pass an idempotency key to outside APIs (Stripe, email providers) based on the instance ID and step name.
- Use upserts instead of inserts.
- Keep each step small, with one side effect, so a retry repeats as little as possible.

Step results must be serializable and have a size limit, so store large data in R2 and return only the key.

## 330: How do you choose between Workflows, Queues and Durable Object alarms?

- **Queues:** many independent jobs, high throughput, simple retry. Each message is one task.
- **Workflows:** multi-step processes with state between steps, long waits, waiting for events, and visibility into each instance's progress.
- **Durable Object alarms:** timers tied to a specific object's state, like expiring a session or flushing a buffer for one room.

Combine them: a Queue consumer can start a Workflow per order, and a Workflow step can call a Durable Object.

## 331: How does Smart Placement decide where to run a Worker, and when can it hurt?

Smart Placement measures how long your Worker's subrequests take from different locations. If it sees that running near the backend would make the whole request faster, it starts routing requests to a data center near that backend. It needs enough traffic to learn, and it may take some minutes to decide.

It can hurt when the Worker also does a lot of work that is better near the user, such as reading KV or serving cached data, or when it talks to backends in several regions. In that case, split the Worker: a front Worker near the user and a back Worker with Smart Placement, connected with a service binding.

## 332: How does Hyperdrive pool connections internally?

Hyperdrive keeps a pool of database connections in a location near your database. Worker requests connect to Hyperdrive in their own data center, which is fast because it's within Cloudflare, and Hyperdrive forwards queries over the already open connections.

It pools in transaction mode: a connection is given to a client for one transaction and then returned. This means session-level features that depend on a single connection, like `SET` without `LOCAL`, advisory locks held across transactions, or `LISTEN/NOTIFY`, don't behave as they would with a direct connection.

## 333: How do you reduce latency when Workers talk to a database in one region?

- Use Hyperdrive for pooling and caching reads.
- Use Smart Placement so the Worker runs close to the database.
- Batch queries or use a single query with joins instead of many round trips.
- Cache results at the edge (Cache API or KV) for read-heavy pages.
- Add read replicas in other regions and send read-only queries to the closest one.

The biggest win usually comes from cutting the number of round trips, because each one can cost 100+ ms across continents.

## 334: How do version overrides help test a new Worker version in production?

During a gradual deployment you can force a request to a specific version with a header, so testers or automated checks can hit the new version before real traffic does.

```bash
curl https://api.example.com/health \
  -H 'Cloudflare-Workers-Version-Overrides: my-api="<version-id>"'
```

You can also set a version affinity key so the same user consistently gets the same version during the rollout. This prevents a user from switching between old and new UI on every request.

## 335: How do you deploy database schema changes safely with gradual deployments?

During a gradual rollout, old and new code run at the same time against the same database. So schema changes must work with both versions. Use the expand and contract pattern:

1. Expand: add new columns or tables in a migration. Old code ignores them.
2. Deploy new code that writes to both old and new structures and reads from the new one.
3. Backfill old data.
4. Contract: once 100% is on the new code and stable, remove the old columns in a later migration.

Never rename or drop a column in the same release that stops using it.

## 336: How does RPC over service bindings work under the hood?

Service bindings use Cap'n Proto RPC between isolates. When both Workers run on the same machine, which is usually the case, the call doesn't touch the network. Objects are copied with the structured clone algorithm, while functions, class instances that extend `RpcTarget`, and other stubs are passed by reference, so the receiver gets a stub it can call back.

RPC also supports promise pipelining: you can call a method on the result of a call before the first call returns, and the runtime sends both together in one round trip.

```js
// one round trip, not two
const name = await env.USERS.getUser(id).getProfile().name;
```

## 337: How do you manage the lifetime of RPC stubs?

Stubs keep resources alive in the other Worker. If you receive a stub (for example an `RpcTarget` returned from a call), dispose of it when done, so the other side can release memory.

```js
using session = await env.AUTH.openSession(token);
const user = await session.whoami();
// session is disposed automatically at the end of the block
```

The `using` keyword calls `Symbol.dispose` at the end of the scope. Without it, stubs are released when the request ends, which is fine for short requests but can leak in long-lived contexts like Durable Objects.

## 338: What is Workers for Platforms?

Workers for Platforms lets you run your customers' code on Workers. You upload each customer's Worker into a dispatch namespace, and a dispatch Worker you write receives every request and decides which customer Worker to call.

```js
export default {
  async fetch(request, env) {
    const customer = new URL(request.url).hostname.split(".")[0];
    try {
      const userWorker = env.DISPATCHER.get(customer);
      return await userWorker.fetch(request);
    } catch {
      return new Response("Unknown customer", { status: 404 });
    }
  },
};
```

Customer Workers run in untrusted mode with their own isolated cache, and you can set per-customer CPU and subrequest limits. Platforms like Shopify and many SaaS tools use this pattern for custom code and plugins.

## 339: How would you design a multi-tenant SaaS on Cloudflare?

- **Domains:** Cloudflare for SaaS for customer custom domains, with automatic certificates.
- **Routing:** one Worker reads the hostname and finds the tenant (mapping in KV, cached).
- **Data:** D1 database per tenant or a shared D1 with tenant IDs; Durable Objects per tenant for live features and exact quotas.
- **Files:** R2 with tenant prefixes, served through signed URLs.
- **Custom code:** Workers for Platforms if tenants can run code.
- **Async work:** Queues and Workflows, with tenant ID in every message.
- **Analytics and billing:** Analytics Engine with the tenant ID as the index.

Isolation, noisy neighbor limits and per-tenant migrations are the main design questions.

## 340: How do you protect a Worker from server-side request forgery?

If your Worker fetches URLs given by users (link previews, webhooks, screenshots), an attacker can make it call things you didn't intend: internal services behind Tunnel, admin endpoints on your own zone, or cloud metadata services.

- Allow only `https:` URLs and check the hostname against an allowlist, or at least block your own domains and private IP ranges.
- Don't follow redirects automatically (`redirect: "manual"`), and validate each hop.
- Limit response size and time.
- Turn on the `global_fetch_strictly_public` compatibility flag so `fetch` always goes to the public internet instead of your zone's origin.

## 341: Why should you compare secrets with timingSafeEqual?

A normal `===` comparison stops at the first different character, so it takes a little longer when more characters match. Over many requests an attacker can measure that and guess a secret byte by byte.

`crypto.subtle.timingSafeEqual` compares in constant time. It needs inputs of the same length, so hash both values first:

```js
const enc = new TextEncoder();
const [a, b] = await Promise.all([
  crypto.subtle.digest("SHA-256", enc.encode(provided)),
  crypto.subtle.digest("SHA-256", enc.encode(expected)),
]);
const ok = crypto.subtle.timingSafeEqual(a, b);
```

Use it for API keys, webhook tokens and any shared secret check.

## 342: How do you process files larger than the Worker memory limit?

Stream them. A Worker has 128 MB of memory, but a stream passes data through in chunks, so a multi-gigabyte file never needs to be in memory at once.

```js
export default {
  async fetch(request, env) {
    const upstream = await fetch("https://files.example.com/huge.csv");
    const { readable, writable } = new TransformStream({
      transform(chunk, controller) {
        controller.enqueue(chunk); // inspect or change each chunk here
      },
    });
    upstream.body.pipeTo(writable);
    await env.BUCKET.put("copies/huge.csv", readable, {
      httpMetadata: { contentType: "text/csv" },
    });
    return new Response("Copied");
  },
};
```

Avoid `await response.arrayBuffer()` or `.text()` on big bodies. For R2 uploads of unknown length, use a multipart upload or `FixedLengthStream` when you know the size.

## 343: What do you do when a task needs more CPU than a Worker allows?

Options, from simple to big:

- Optimize the code: avoid repeated parsing, use WebAssembly for hot loops, cache results.
- Raise `limits.cpu_ms` on the Paid plan (up to 5 minutes).
- Split the job into smaller pieces and process them through a Queue or Workflow steps.
- Move it to Containers, which have no isolate CPU limit and can run any language.
- Call an external service built for heavy compute.

CPU-heavy work like video encoding or big data processing belongs in Containers or another compute service, not in a request handler.

## 344: How do you handle fan-out to many subrequests in one Worker?

Each invocation has a subrequest limit and a limit on open connections at once (six). Extra `fetch` calls wait for a free connection, so a `Promise.all` over 500 URLs doesn't run 500 in parallel.

For large fan-out:

- Batch requests to the backend if it supports it.
- Use a Queue: the Worker sends one message per item, and consumers process them in parallel across invocations.
- Use service bindings, which have separate limits, to spread work.

## 345: How do you avoid request waterfalls in a Worker?

Start independent I/O at the same time instead of awaiting each one in turn.

```js
// slow: three round trips in a row
const user = await env.DB.prepare("SELECT * FROM users WHERE id = ?")
  .bind(id)
  .first();
const prefs = await env.PREFS.get(`prefs:${id}`, { type: "json" });
const stats = await fetch(`https://stats.internal/u/${id}`).then((r) =>
  r.json(),
);

// fast: all three at once
const [user2, prefs2, stats2] = await Promise.all([
  env.DB.prepare("SELECT * FROM users WHERE id = ?").bind(id).first(),
  env.PREFS.get(`prefs:${id}`, { type: "json" }),
  fetch(`https://stats.internal/u/${id}`).then((r) => r.json()),
]);
```

When a call depends on another, try to merge them on the backend (one SQL query with a join) or use RPC promise pipelining.

## 346: How do you implement stale-while-revalidate yourself in a Worker?

Store the response with a timestamp. If it is fresh, return it. If it is stale but not too old, return it and refresh in the background with `ctx.waitUntil`.

```js
export default {
  async fetch(request, env, ctx) {
    const cache = caches.default;
    const key = new Request(request.url);
    const cached = await cache.match(key);

    if (cached) {
      const age =
        (Date.now() - Number(cached.headers.get("x-cached-at"))) / 1000;
      if (age > 60) ctx.waitUntil(refresh(key, cache));
      return cached;
    }
    return refresh(key, cache);
  },
};

async function refresh(key, cache) {
  const origin = await fetch(key.url, { headers: { "x-from-worker": "1" } });
  const res = new Response(origin.body, origin);
  res.headers.set("x-cached-at", String(Date.now()));
  res.headers.set("cache-control", "public, max-age=3600");
  await cache.put(key, res.clone());
  return res;
}
```

Users almost never wait for the origin, and the data is at most a little out of date.

## 347: What problems come from the Cache API being local to one data center?

Each data center has its own cache, so:

- A purge from the Cache API (`cache.delete`) only clears one location. Use the purge API for global purges.
- The hit ratio is lower for traffic spread across many locations.
- Different locations can serve different versions for a while.

If you need one cache shared everywhere, use the normal zone cache via `fetch` with `cf` options, which supports Tiered Cache and global purge, or KV.

## 348: What is cache poisoning and how do you prevent it on Cloudflare?

Cache poisoning happens when an attacker gets a harmful response stored in the cache under a key that normal users request. For example, a header that is not in the cache key (like `X-Forwarded-Host`) changes the page content, and that version gets cached for everyone.

Prevent it by:

- Making sure the origin doesn't use unkeyed headers to build responses, or adding them to the cache key.
- Normalizing URLs and stripping unknown query parameters only when they truly don't matter.
- Not caching error responses for long.
- Removing or blocking odd headers with Transform Rules.

## 349: What is web cache deception and what does Cache Deception Armor do?

Web cache deception tricks a cache into storing a private page by adding a static-looking extension to the URL, for example `https://example.com/account/profile.css`. If the origin ignores the extra part and returns the account page, a cache that caches by extension stores the victim's private page, and the attacker then requests the same URL.

Cache Deception Armor checks that the response content type matches the URL's extension before caching. If `/profile.css` returns HTML, it is not cached. Also make sure private pages send `Cache-Control: private` or `no-store`.

## 350: How can you cache content for authenticated users safely?

- Cache only what is the same for everyone and fill in personal parts at the edge or in the browser.
- If content is per group (like a plan or role), add that group, not the user ID, to the cache key, and make sure the Worker checks auth before serving.
- For per-user data, cache it in a per-user Durable Object or in the browser, not the shared cache.
- Always send `Cache-Control: private` on per-user responses from the origin, so a misconfigured rule can't store them.

The danger is always serving one user's data to another, so test cache rules with two different accounts.

## 351: How do you purge cache efficiently at scale?

- Use cache tags or prefixes instead of listing thousands of URLs.
- Group purges: collect changes for a few seconds and purge once, because purge calls have rate limits per plan.
- Version static asset URLs (hash in the filename) so you never need to purge them.
- Use short TTLs with `stale-while-revalidate` for content that changes often, so you rarely purge at all.

A purge is fast, but after a large purge every location misses at once, which can overload the origin. Tiered Cache softens this.

## 352: What is Regional Tiered Cache and when does it help?

Regional Tiered Cache adds a middle layer: lower-tier data centers ask a regional hub first, which asks the upper tier, which asks the origin. It is an add-on to Tiered Cache, mainly on Enterprise.

It helps when your traffic is spread across the world and the upper tier is far from many users. Misses in Asia, for example, are served from an Asian hub instead of crossing to an upper tier near a US origin.

## 353: How do you compare Cache Reserve with serving files from R2 directly?

- **Cache Reserve:** keeps files from your existing origin cached in R2 automatically. No app changes. You pay for storage and operations, and files can still expire based on TTL. Good when the origin stays the source of truth.
- **R2 as origin:** you store files in R2 yourself and serve them through a custom domain or Worker. You control the lifecycle, and there is no origin to protect.

If you are building something new, putting files in R2 directly is simpler. Cache Reserve fits sites that already have an origin with a long tail of files.

## 354: How do you design a highly available origin setup behind Cloudflare?

- Run origins in at least two regions or providers.
- Use Load Balancing with health monitors and failover pools.
- Turn on zero-downtime failover so failed requests are retried on another origin.
- Serve stale content on errors (`stale-if-error`) and cache what you can, so short outages are hidden.
- Keep data replicated between regions, since the load balancer only moves traffic.
- Have a static fallback page in R2 or static assets for total failure.

Test failover regularly by actually turning an origin off.

## 355: How does multi-provider DNS work with Cloudflare?

Cloudflare supports multi-provider DNS so another provider can also answer for your zone. Options:

- **Secondary DNS:** Cloudflare is secondary and transfers the zone from your primary with AXFR/IXFR, or Cloudflare is primary and others pull from it.
- **Multi-signer DNSSEC:** both providers sign the zone, so DNSSEC stays valid with both.

This protects against a single DNS provider outage. The cost is keeping records in sync and losing some Cloudflare-only features, like proxied records, on the other provider.

## 356: What is Keyless SSL?

Keyless SSL lets Cloudflare terminate TLS for your domain without holding your private key. Cloudflare sends the part of the handshake that needs the key to a key server you run, which signs it and sends it back. The session keys are then used by Cloudflare as usual.

It is for banks and other companies with rules that private keys must stay in their own hardware security modules. Geo Key Manager is a related feature that limits which Cloudflare regions can hold your keys.

## 357: Does Cloudflare support post-quantum cryptography?

Yes. Cloudflare supports a hybrid post-quantum key agreement (X25519 combined with ML-KEM) for TLS 1.3, both for visitors connecting to Cloudflare and, where the origin supports it, for connections from Cloudflare to origins. Modern versions of Chrome, Firefox and Safari use it by default, and a large share of Cloudflare's traffic is already post-quantum protected.

This protects against "harvest now, decrypt later" attacks, where someone records encrypted traffic today and decrypts it with a future quantum computer.

## 358: What is Encrypted Client Hello?

In normal TLS, the hostname you visit is sent in plain text in the ClientHello (SNI), so networks can see which site you are going to even with HTTPS. Encrypted Client Hello (ECH) encrypts that part using a public key published in DNS (HTTPS records).

Cloudflare supports ECH on its network, so for Cloudflare sites an observer only sees a shared Cloudflare name. Browsers need DNS over HTTPS to fetch the ECH config privately.

## 359: How does Cloudflare's DDoS protection work internally?

Every server runs detection systems that sample traffic and look for attack patterns. When they find one, they create a fingerprint and push a mitigation rule, which drops matching packets very early using eBPF and XDP in the Linux kernel, before they use much CPU. Detection runs locally on each server and also shares data across the network, so attacks are stopped in seconds without human help.

For TCP, a stateful system tracks connections to drop packets that don't belong to real sessions. At Layer 7, the HTTP DDoS ruleset looks at request features and can challenge or block.

## 360: How do you respond to an ongoing Layer 7 DDoS attack?

1. Look at Security Analytics to find patterns: paths, user agents, countries, ASNs, JA3/JA4 fingerprints.
2. Raise the HTTP DDoS ruleset sensitivity or set its action to block.
3. Add a WAF custom rule or rate limiting rule for the attacked path and the pattern you found.
4. Challenge broadly on the attacked path (Managed Challenge) if the pattern is unclear. Use Under Attack Mode only as a last resort.
5. Cache more aggressively so fewer requests reach the origin.
6. Make sure the origin only accepts Cloudflare traffic, so attackers can't go around.

After the attack, keep the useful rules in log mode so you can turn them on fast next time.

## 361: How do you tune the WAF without blocking real users?

- Turn on new managed rules in log mode first and watch Security Events for a week.
- Look for patterns in matches on known good traffic, like your own admin panel or API clients.
- Add narrow exceptions for those rule IDs and paths only.
- Use the OWASP ruleset's paranoia level and score threshold to set how strict it is.
- Use Managed Challenge rather than Block when you're not sure.

Re-check after app changes, because new features (like a rich text editor posting HTML) often trigger XSS rules.

## 362: How does Cloudflare tell bots from humans?

Bot Management combines several signals:

- **Machine learning** trained on traffic across Cloudflare's network.
- **Heuristics:** known bad patterns and fingerprints.
- **TLS and HTTP fingerprints** (JA3/JA4, HTTP/2 settings) that show which client library made the request, even when the user agent is fake.
- **Behavior analysis** for your site's traffic patterns.
- **JavaScript detections** that run small checks in the browser.
- **Verified bots** list for known good crawlers, checked by IP and reverse DNS.

The result is a score from 1 to 99 on each request, which you use in rules.

## 363: How would you protect a login endpoint from credential stuffing?

Combine several layers:

1. Rate limiting rules on `POST /login` by IP and by username (header or body field on higher plans).
2. Turnstile on the login form, verified on the server.
3. Leaked credentials detection, with forced password reset or MFA when a leaked password is used.
4. Bot score rules to challenge likely bots.
5. Account lockouts or delays in the app after several failures.
6. Alerts on spikes of failed logins.

No single layer is enough, because attackers spread attempts across many IPs and use real browsers.

## 364: How do you design API protection with Cloudflare?

- Put the API on its own hostname, so rules don't affect the website.
- Use API Shield schema validation from your OpenAPI file to block unexpected requests.
- Validate JWTs at the edge, or require mTLS for machine clients.
- Add rate limits per API key or per token claim, not just per IP.
- Use sequence and volumetric abuse detection to find unusual clients.
- Return proper JSON errors from WAF blocks so clients can handle them.

Avoid challenges on API endpoints, since non-browser clients can't solve them.

## 365: How would you replace a company VPN with Cloudflare Zero Trust?

1. Connect the identity provider (for example Okta or Entra ID) to Zero Trust.
2. Install `cloudflared` in each data center or VPC and publish internal web apps as Access applications with policies.
3. Add private network routes for non-web apps (SSH, databases, RDP).
4. Deploy WARP to company devices with an MDM, and add posture checks.
5. Turn on Gateway DNS and HTTP filtering.
6. Move teams in phases, watch logs, then turn off the VPN.

The result is per-app access instead of full network access, so a compromised laptop can only reach what its user is allowed to.

## 366: Why should an app behind Access still check the Access JWT?

Access protects the hostname at Cloudflare's edge. If an attacker can reach the origin some other way, for example a public IP, a misconfigured DNS-only record or another tunnel route, they skip Access completely. Verifying the `Cf-Access-Jwt-Assertion` token at the origin makes sure every request really came through Access with a logged-in user.

With Cloudflare Tunnel and no public IP the risk is smaller, but checking the JWT is still the recommended defense in depth, and it gives the app the user's identity.

## 367: What problems come up with TLS inspection in Gateway?

To filter HTTPS by URL or content, Gateway decrypts and re-encrypts traffic, so devices must trust a Cloudflare root certificate. Problems:

- Apps with certificate pinning (some banking apps, developer tools, some mobile apps) break.
- Tools with their own certificate stores (Node.js, Python, Java, Docker, git) need the root certificate added, for example through `NODE_EXTRA_CA_CERTS`.
- Privacy and legal concerns for some categories like health or banking.

Use Do Not Inspect rules for those apps and categories, and roll out inspection gradually.

## 368: What is the Data Localization Suite?

The Data Localization Suite is a set of Enterprise features for companies with data residency rules:

- **Regional Services:** TLS is terminated and traffic is inspected only in data centers inside a chosen region, like the EU.
- **Customer Metadata Boundary:** logs and analytics about your traffic stay in the EU or US.
- **Geo Key Manager:** private keys are stored only in chosen regions.

Combined with jurisdiction-bound R2, D1 and Durable Objects, you can keep both content and metadata in a region.

## 369: How do you build observability for Workers at scale?

- **Logs:** Workers Logs with head sampling for high traffic, plus Logpush of Workers trace events to R2 or a log tool for long retention.
- **Traces:** Workers automatic tracing, exported with OpenTelemetry to tools like Honeycomb, Grafana or Datadog.
- **Metrics:** dashboard metrics per version, plus custom metrics in Analytics Engine.
- **Errors:** source maps, and a Tail Worker that alerts on exceptions.
- **Correlation:** log the `cf-ray` value and pass a request ID to backends.

Use structured JSON logs so they can be filtered by fields.

## 370: How do you find the cause of an error a user reports on a Worker?

1. Get the Ray ID from the user (error page or response header) and the time.
2. Search Workers Logs for that Ray ID to see the request, logs and exception.
3. Check which version handled it, in case a gradual rollout is in progress.
4. Use the source-mapped stack trace to find the line.
5. If it is not reproducible, run `wrangler tail` with filters while trying again.
6. Reproduce locally with `wrangler dev` and the same input, add a test, fix it.

If nothing appears in Worker logs, check Security Events: the request may have been blocked before the Worker ran.

## 371: What does a good testing strategy for a Workers app look like?

- **Unit tests:** pure functions tested with plain Vitest.
- **Integration tests:** Vitest with `@cloudflare/vitest-pool-workers`, calling the Worker's `fetch` with real local KV, D1, R2, Durable Objects and Queues, with D1 migrations applied before tests.
- **Mock outbound calls:** stub `fetch` to third-party APIs so tests are fast and stable.
- **End-to-end tests:** Playwright against a preview URL from `wrangler versions upload`.
- **Contract checks:** `wrangler types --check` and a dry-run deploy in CI.

Because tests run in workerd, they catch runtime differences that Node.js tests miss.

## 372: How do you test Durable Objects and Workflows?

With the Vitest pool you can call Durable Object stubs from tests the same way as in production, and check the result. There are also helpers to run code inside an object to inspect its storage directly, and to trigger alarms.

```js
import { env } from "cloudflare:workers";
import { it, expect } from "vitest";

it("counts", async () => {
  const stub = env.COUNTER.getByName("test");
  await stub.increment();
  expect(await stub.increment()).toBe(2);
});
```

For Workflows, the testing helpers let you start an instance, mock step results or events, skip sleeps and wait for the instance to finish, so tests don't need to wait real days.

## 373: What differences between local and production can surprise you?

- KV is consistent locally but eventually consistent in production.
- Local resources are empty or seeded, not real data.
- `request.cf` may be missing or contain mock values locally.
- The Cache API and zone cache behave differently (and `cache.put` does nothing on `workers.dev`).
- CPU limits are not enforced the same way locally.
- WAF, rules, Access and other zone features don't run in `wrangler dev`.
- Some bindings, like Workers AI, always run remotely.

Use preview deployments on real infrastructure for the final check.

## 374: How do you split infrastructure between Wrangler and Terraform?

A common split:

- **Terraform:** zones, DNS, WAF and cache rules, Access apps, tunnels, R2 buckets, KV namespaces, D1 databases, API tokens and account settings. Things that change slowly and are shared.
- **Wrangler:** the Worker code, its bindings, routes, vars, and deploys from CI. Things that change with each code release.

Avoid managing the same resource in both, because each will try to undo the other's changes. Pass IDs created by Terraform into the Wrangler config, for example through generated config or environment variables.

## 375: How do you rotate secrets used by Workers without downtime?

1. Create the new secret at the provider while the old one still works.
2. Update the Worker: either set the new value with `wrangler secret put` (which creates a new version) or support both values for a while, for example `WEBHOOK_SECRET` and `WEBHOOK_SECRET_NEXT`.
3. Switch the other side (the provider or client) to the new secret.
4. Remove the old value after traffic using it stops.

Supporting two values at once is key for things like webhook signatures, where the sender and receiver can't change at exactly the same moment.

## 376: Where does Workers cost usually come from, and how do you reduce it?

- **Requests:** reduce with caching, static assets (free) and WAF rules that block junk before the Worker.
- **CPU time:** profile hot paths, avoid parsing large JSON on every request, cache computed results, use WebAssembly for heavy work.
- **Storage operations:** KV writes, D1 rows read (add indexes), R2 Class A operations (avoid many small writes).
- **Durable Objects duration:** use hibernation, avoid keeping objects busy with timers.
- **Logs:** sample logs on high traffic Workers.

Check the billing breakdown first; the expensive part is often not where you expect.

## 377: How do you keep costs low for Durable Objects holding many WebSockets?

- Use the Hibernation API so objects sleep between messages and you don't pay duration while idle.
- Avoid `setInterval` or frequent alarms that keep objects awake; use alarms only when needed.
- Use WebSocket auto-response (`setWebSocketAutoResponse`) for ping and pong, so pings don't wake the object.
- Batch outgoing messages instead of sending each tiny event.
- Close connections from inactive clients.

With these, an object with thousands of mostly idle connections costs very little.

## 378: How do you lower R2 costs for many small objects?

R2 charges per operation. Class A (writes, lists) costs more than Class B (reads). Millions of tiny objects mean high operation costs relative to storage.

- Batch small records into larger files (for example hourly NDJSON or Parquet files) instead of one object per event.
- Avoid frequent `list()` calls; keep an index in D1 or KV.
- Cache public reads in front of R2 with a custom domain, so repeated reads don't count as operations.
- Use Infrequent Access only for data that is truly rarely read.

## 379: When would you pick Containers over Workers?

Pick Containers when you need:

- A language or runtime Workers doesn't support well, or native binaries (FFmpeg, ImageMagick, headless tools).
- More memory than 128 MB or a real file system.
- A full existing app (for example an Express or Django server) without rewriting it.
- Long CPU-heavy tasks.

Workers start faster, scale to zero instantly and cost less for request-driven code. A typical design uses a Worker in front for routing and auth, and calls a container only for the heavy part.

## 380: How are Cloudflare Containers controlled from a Worker?

Each container instance is backed by a Durable Object. You define a class that extends `Container` (from `@cloudflare/containers`), set the port and how long it stays alive when idle, and get an instance by name from the Worker.

```js
import { Container, getContainer } from "@cloudflare/containers";

export class FfmpegContainer extends Container {
  defaultPort = 8080;
  sleepAfter = "5m";
}

export default {
  async fetch(request, env) {
    const container = getContainer(env.FFMPEG, "job-123");
    return container.fetch(request);
  },
};
```

The name decides which instance you get, so you can have one container per user, per session or a pool. Containers have a cold start of a few seconds, much longer than an isolate.

## 381: How would you port an Express app to Workers?

Options:

- **Rewrite routes with Hono:** similar API, best performance and full use of bindings.
- **Run Express directly:** with Node.js compatibility, Workers can now run many Express apps through the Node `http` server support, with smaller changes.
- **Use Containers:** run the app as is in a container when it depends on things Workers can't provide.

Whatever you choose, replace things like local files, in-memory sessions and long-lived database connections with Workers equivalents: R2, KV or Durable Objects, and Hyperdrive.

## 382: How do you use WebAssembly in a Worker?

Import a `.wasm` file directly; Wrangler bundles it as a compiled module. Then instantiate it.

```js
import mod from "./resize.wasm";

const instance = await WebAssembly.instantiate(mod);

export default {
  async fetch() {
    const result = instance.exports.add(2, 3);
    return new Response(String(result));
  },
};
```

WebAssembly helps for CPU-heavy work like image processing, parsing or crypto written in Rust or C. Keep the module small, because it counts toward script size and startup time, and calling across the JS/Wasm boundary has a cost.

## 383: How do Python Workers work?

Python Workers run on Pyodide, a version of CPython compiled to WebAssembly, inside the same V8 isolates. Cloudflare takes a memory snapshot after the interpreter and imports are loaded, so startup is fast. Packages from PyPI that are pure Python or supported by Pyodide can be used, and bindings are available through the `env` object.

```python
from workers import WorkerEntrypoint, Response

class Default(WorkerEntrypoint):
    async def fetch(self, request):
        value = await self.env.SETTINGS.get("greeting")
        return Response(value or "hello")
```

They are slower to start and use more memory than JavaScript Workers, so JavaScript is still the default for latency-sensitive code.

## 384: How would you build a collaborative document editor on Cloudflare?

- One Durable Object per document, holding the live state.
- Clients connect over WebSockets (hibernatable) to the document's object.
- Use a CRDT library like Yjs. The object applies updates and broadcasts them to other clients.
- Save snapshots and updates in the object's SQLite storage, and periodic full snapshots to R2.
- Store document lists and permissions in D1; check them in the Worker before connecting.
- Use alarms to compact update logs.

The single-threaded object gives one place where all edits for a document meet, which keeps the design simple.

## 385: How would you design a URL shortener on Cloudflare?

- **Create:** a `POST /links` Worker endpoint, authenticated, that makes a short code and stores `code -> URL` in KV (and the full record in D1 for owners and stats).
- **Redirect:** `GET /:code` reads KV (fast global reads) and returns a 301 or 302.
- **Stats:** write each click to Analytics Engine with `writeDataPoint`, which does not block the response.
- **Abuse:** check new URLs against a blocklist, and rate limit creation.
- **Unique codes:** generate random codes and retry on collision, checking D1 with a unique index, since KV has no "insert if absent".

KV's eventual consistency is fine here: a new link may take seconds to work in far locations, which most products accept, or the Worker can fall back to D1 on a KV miss.

## 386: How would you design an image service with R2 and Cloudflare Images?

- Users upload originals directly to R2 with presigned URLs.
- An R2 event notification sends a message to a Queue; a consumer checks the file type and size and records it in D1.
- Images are served from a Worker on `img.example.com` that reads the original from R2 and transforms it with the Images binding (size, format, quality) based on allowed presets.
- Responses are cached by Cloudflare with a long TTL and a cache key that includes the preset.
- Private images use signed URLs.

Limiting presets keeps the number of variants (and costs) under control.

## 387: How would you build a global leaderboard?

- One Durable Object per leaderboard (or per region and time period) stores scores in SQLite with an index on score.
- Score updates go to the object through RPC; it handles ordering and ties exactly.
- Reads of the top 100 are cached in KV or the Cache API for a few seconds, since everyone reads the same data.
- For very high write volume, shard writes into several objects and merge their top lists, or buffer writes with a Queue.

The object gives exact ranking without race conditions, and caching keeps reads cheap.

## 388: How do you choose between globally exact and approximate rate limiting?

- **Approximate (per location):** the rate limiting binding and WAF rules count in each data center. Very fast and cheap, but a client spread across locations can go over the limit a bit. Fine for abuse protection.
- **Exact (global):** a Durable Object per key sees every request, so limits are exact. Each check is a round trip to one location, and hot keys need sharding. Needed for paid quotas and billing.

Many systems do both: an approximate limit at the edge to stop floods, and an exact counter for business rules, updated in the background.

## 389: How would you manage user sessions on Workers?

Options:

- **Signed or encrypted cookies:** no storage lookup, fast, but hard to revoke before expiry. Good for short sessions with refresh tokens.
- **KV:** session ID in a cookie, data in KV with a TTL. Fast reads, but logout may take up to a minute to apply everywhere.
- **Durable Object per user or session:** strong consistency, instant revocation, but a round trip to the object's location.
- **D1:** simple, with indexes for "log out all devices".

A common mix: a short-lived signed cookie for most requests, plus a revocation check in a Durable Object or D1 for sensitive actions.

## 390: How do you verify JWTs from an identity provider efficiently at the edge?

Fetch the provider's JWKS once per isolate and reuse it, instead of fetching keys on every request. `jose`'s `createRemoteJWKSet` caches keys in memory and refreshes them when it sees an unknown key ID.

```js
import { createRemoteJWKSet, jwtVerify } from "jose";

const JWKS = createRemoteJWKSet(
  new URL("https://auth.example.com/.well-known/jwks.json"),
  {
    cooldownDuration: 30_000,
    cacheMaxAge: 10 * 60_000,
  },
);

export async function auth(request) {
  const token = request.headers.get("authorization")?.replace("Bearer ", "");
  const { payload } = await jwtVerify(token, JWKS, {
    issuer: "https://auth.example.com/",
    audience: "api",
  });
  return payload;
}
```

Creating `JWKS` in global scope is safe because it holds the same data for every request. Also check `exp`, `iss` and `aud`, which `jwtVerify` does when you pass the options.

## 391: How do you run A/B tests at the edge without breaking caching?

- Assign the group in the Worker and store it in a cookie.
- Fetch the variant from a different URL (`/home-a`, `/home-b`), so each variant has its own cache key, instead of varying one URL by cookie.
- Strip the experiment cookie from the subrequest to the origin, so the cache isn't bypassed by it.
- Log the assignment to Analytics Engine.

This way each variant is cached normally, users see no flicker, and the origin sees only two cacheable URLs.

## 392: How can you improve SEO for a single-page app using Workers?

Search engines and social preview bots may not run your JavaScript well. Options:

- Use a framework with server-side rendering on Workers (Astro, React Router, Next.js with an adapter).
- Use HTMLRewriter to inject per-page `<title>`, meta description and Open Graph tags into the shared `index.html`, based on the path and data from KV or D1.
- Prerender pages with Browser Rendering at build time or on demand and cache the HTML.

Injecting meta tags with HTMLRewriter is a cheap first step that fixes link previews without changing the app.

## 393: How do you accept uploads larger than the request body limit?

Cloudflare limits request body size by plan (100 MB on Free and Pro, 200 MB on Business, 500 MB by default on Enterprise). A Worker can't receive a bigger body. Instead:

- Have the Worker create an R2 multipart upload and give the client presigned URLs for each part, so the client uploads directly to R2's S3 endpoint.
- Or have the client upload parts to the Worker one at a time (each under the limit) and call `uploadPart` for each, then `complete`.

Both keep large data out of a single request and let uploads resume after network errors.

## 394: What timeouts should you know about when proxying through Cloudflare?

- **Origin response timeout:** Cloudflare waits up to 100 seconds for the origin to start responding; after that it returns 524. Enterprise can raise it.
- **Idle connections:** connections with no data for a long time can be closed.
- **Workers:** no fixed wall-clock limit while the client is connected, but CPU time is limited, and `waitUntil` work has about 30 seconds after the response.

For long jobs, return `202 Accepted` with a job ID, process in a Queue or Workflow, and let the client poll or listen for completion. For streaming responses, send bytes regularly so the connection stays active.

## 395: How would you build a RAG system entirely on Cloudflare?

- **Ingest:** upload documents to R2. An event notification triggers a Queue consumer or Workflow that splits documents into chunks, creates embeddings with Workers AI and upserts them into Vectorize with metadata (document ID, chunk text or a pointer to it).
- **Query:** a Worker embeds the question, queries Vectorize for the top chunks, optionally filters by metadata (like tenant ID), and sends the chunks with the question to a text model.
- **Serve:** stream the answer to the client, and log prompts and responses through AI Gateway.
- **Store:** chat history in D1 or a Durable Object per conversation.

Cloudflare also offers AI Search (formerly AutoRAG), a managed product that does the indexing and retrieval steps for you from an R2 bucket or website.

## 396: How do Agents built with the Agents SDK keep state?

Each agent instance is a Durable Object. It has a `state` object that is saved automatically and synced to connected clients, its own SQL database through `this.sql`, and a scheduler for tasks in the future.

```js
import { Agent } from "agents";

export class SupportAgent extends Agent {
  initialState = { tickets: 0 };

  async onRequest(request) {
    this.setState({ tickets: this.state.tickets + 1 });
    await this.schedule(3600, "followUp", { reason: "check in" });
    return Response.json(this.state);
  }

  async followUp(data) {
    console.log("follow up", data.reason);
  }
}
```

Because state lives with the agent, it can run long conversations, wait for users and resume after hours. The same SDK can expose an agent as a remote MCP server.

## 397: What AI Gateway features matter in production?

- **Caching:** identical prompts are answered from cache, saving cost and time.
- **Rate limiting:** caps request volume per gateway.
- **Fallbacks and retries:** if one provider or model fails, try another.
- **Logging and analytics:** tokens, cost and latency per request, with optional storage of prompts and responses.
- **Guardrails and DLP:** check prompts and responses for harmful content or sensitive data.
- **Unified billing and keys:** store provider keys in the gateway instead of each app.

It gives one place to control and observe AI traffic from many apps and providers.

## 398: How can you control AI crawlers that scrape your site?

Cloudflare can identify known AI crawlers by user agent and verified IPs and lets you block them with one setting, or decide per crawler in AI Crawl Control. You can manage `robots.txt` from the dashboard and see which crawlers respect it.

There is also pay per crawl, where publishers can charge AI crawlers per request, using HTTP `402` responses. For crawlers that pretend to be browsers, Bot Management scores and rules still apply.

## 399: What is Firewall for AI?

Firewall for AI is a WAF feature that inspects prompts sent to LLM applications behind Cloudflare. It can detect personal data in prompts, flag unsafe topics or prompt injection attempts, and lets you write WAF rules on those detections, for example to block prompts that contain credit card numbers.

It works for any AI app proxied by Cloudflare, not just ones using Workers AI, and complements rate limits on expensive AI endpoints.

## 400: How do you choose a database strategy for a global app on Cloudflare?

- **Mostly reads, small data, writes can be slow to spread:** KV.
- **Relational data, moderate scale, reads from many regions:** D1 with read replication and sessions.
- **Existing Postgres or MySQL:** keep it and use Hyperdrive plus caching; add regional read replicas.
- **Strongly consistent per-entity state with real-time needs:** Durable Objects.
- **Analytics and large datasets:** R2 with Data Catalog, or an external warehouse.

The deciding questions are where writes happen, how fresh reads must be, and whether data splits naturally per user or tenant.

## 401: How would you build an event-driven pipeline with Cloudflare products?

A typical flow for processing uploaded files:

1. Client uploads to R2 with a presigned URL.
2. An R2 event notification puts a message in a Queue.
3. A consumer Worker validates the file and starts a Workflow per file.
4. Workflow steps call Workers AI or a Container for processing, write results to R2 and metadata to D1.
5. The final step notifies the user's Durable Object, which pushes an update over WebSocket.
6. Failures go to a dead letter queue and alert through a Tail Worker or Notifications.

Each piece retries on its own, so a failure in one step doesn't lose the upload.

## 402: How do you implement idempotency keys for an API on Workers?

The client sends an `Idempotency-Key` header with each write request. The Worker stores the result per key, and repeats of the same key return the saved result instead of doing the work again.

```js
export default {
  async fetch(request, env) {
    const key = request.headers.get("idempotency-key");
    if (!key) return new Response("Missing Idempotency-Key", { status: 400 });

    const stub = env.IDEMPOTENCY.getByName(key);
    const saved = await stub.get();
    if (saved) return Response.json(saved.body, { status: saved.status });

    const result = await createOrder(await request.json(), env);
    await stub.save({ status: 201, body: result });
    return Response.json(result, { status: 201 });
  },
};
```

Two parallel requests with the same key could both run here, so the Durable Object should also have a "started" state that makes the second request wait or return `409`. A D1 table with a unique key on the idempotency key is another option.

## 403: How would you process payments reliably on Cloudflare?

- Start a Workflow per order, with the order ID as the instance ID, so the same order can't start twice.
- Step 1: reserve stock with a conditional SQL update in D1.
- Step 2: charge the card with the payment provider, passing an idempotency key based on the order ID.
- Step 3: wait for the provider's webhook with `step.waitForEvent`, with a timeout.
- Step 4: mark the order paid and send a confirmation email.
- On failure or timeout: release stock and refund if needed, in compensating steps.

Workflows give retries and saved progress, and the idempotency keys make retries safe at the provider.

## 404: How do you handle incoming webhooks reliably?

1. Verify the signature in the Worker.
2. Respond `200` quickly, after putting the event on a Queue (or starting a Workflow).
3. In the consumer, check whether the event ID was already processed (D1 table with a unique key), then do the work.
4. Use a dead letter queue for events that keep failing.
5. Store the raw event in R2 for replay and audit.

This avoids timeouts at the sender, handles duplicate deliveries and keeps events safe even when your downstream systems are down.

## 405: How do you stop cron jobs from overlapping?

A Cron Trigger can start a new run while the last one is still going, and in rare cases a trigger can run twice. Use a lock:

```js
import { DurableObject } from "cloudflare:workers";

export class JobLock extends DurableObject {
  async tryAcquire(ttlMs) {
    const until = (await this.ctx.storage.get("until")) ?? 0;
    if (Date.now() < until) return false;
    await this.ctx.storage.put("until", Date.now() + ttlMs);
    return true;
  }
  async release() {
    await this.ctx.storage.delete("until");
  }
}

export default {
  async scheduled(controller, env, ctx) {
    const lock = env.JOB_LOCK.getByName("nightly-report");
    if (!(await lock.tryAcquire(15 * 60 * 1000))) return;
    try {
      await buildReport(env);
    } finally {
      await lock.release();
    }
  },
};
```

The TTL makes sure a crashed run doesn't hold the lock forever. For long jobs, start a Workflow with a fixed instance ID per run, which prevents duplicates too.

## 406: How do you broadcast a message to millions of WebSocket clients?

One Durable Object can't hold millions of connections. Use a tree:

- Clients connect to many "edge" objects, each with a few thousand connections (for example sharded by user ID).
- A publisher sends the message to a small number of "fan-out" objects, which forward it to the edge objects with RPC.
- Each edge object sends the message to its sockets.

Batch messages and keep payloads small. For very large audiences where delivery can be best effort, consider Cloudflare's pub/sub style products or a streaming approach (SSE through cached endpoints) instead.

## 407: Why does backpressure matter in Worker streams?

If a Worker reads from a fast source and writes to a slow destination without waiting, data piles up in memory until the isolate hits its limit. Streams handle this with backpressure: `pipeTo` and `pipeThrough` only read when the destination is ready.

```js
// good: backpressure handled
await upstream.body.pipeThrough(new CompressionStream("gzip")).pipeTo(writable);

// risky: ignores backpressure
for await (const chunk of upstream.body) {
  writer.write(chunk); // not awaited
}
```

When writing by hand, `await writer.ready` or `await writer.write()` before writing the next chunk.

## 408: Does HTMLRewriter buffer the whole page?

No. HTMLRewriter is streaming: it parses HTML as chunks arrive and sends out changed chunks right away, so the first bytes reach the browser before the origin has finished. Memory stays low even for large pages.

The exceptions are handlers that need the whole content. Text handlers get text in chunks, so if you need a whole element's text you must collect it yourself, and async handlers pause the stream while they run. Keep handlers fast and avoid awaiting slow calls inside them.

## 409: How can a Worker call an origin that only allows specific clients?

Workers don't have fixed outbound IP addresses, so you can't simply allowlist "the Worker's IP". Options:

- **mTLS:** add an `mtls_certificates` binding so the Worker presents a client certificate the origin checks.
- **Shared secret:** send a header with a secret from Secrets Store and check it at the origin.
- **Cloudflare Tunnel + Access:** put the origin behind a tunnel and require a service token.
- **Signed requests:** sign each request (HMAC with timestamp) so it can't be replayed.

```js
const res = await env.ORIGIN_CERT.fetch(
  "https://internal-api.example.com/data",
);
```

mTLS or a tunnel is stronger than a static header, which can leak.

## 410: How do Workers routes decide which Worker runs?

When several route patterns match a request, the most specific pattern wins. For example, `example.com/api/v1/*` is chosen over `example.com/api/*`, and `example.com/*` is the most general. Only one Worker runs for a request.

Custom Domains are different: they map a whole hostname to one Worker and take priority as the origin for that hostname. Patterns can use a wildcard at the start of the host (`*.example.com/*`) and at the end of the path. Route patterns don't support query strings or regex, so finer routing goes inside the Worker.

## 411: What is orange-to-orange (O2O)?

O2O happens when your zone proxies traffic to a hostname that belongs to another Cloudflare customer who also proxies it, such as a SaaS platform on Cloudflare. The request goes through your zone's settings first, then through the other customer's settings.

You need to know about it because both zones' rules apply: your Worker runs, then the platform's rules and Worker may run too. Some settings, like SSL modes and caching, interact in surprising ways. Platforms built on Cloudflare for SaaS often document which O2O setups they support.

## 412: How does Cloudflare connect to your origin, and what can you tune?

Cloudflare opens connections from its data centers to your origin and reuses them across many visitors (connection pooling), so the origin sees far fewer connections than there are users. You can tune:

- The protocol to the origin: HTTP/1.1 or HTTP/2 (and gRPC needs HTTP/2).
- TLS settings and SSL mode.
- Argo Smart Routing and Tiered Cache to reduce long-distance or repeated connections.
- Timeouts (Enterprise) and keep-alive settings on your origin.

Make sure the origin's keep-alive timeout is longer than Cloudflare's idle timeout, otherwise you may see random 520 or 502 errors when connections close mid-request.

## 413: A site behind Cloudflare shows error 522. How do you debug it?

522 means Cloudflare couldn't finish a TCP connection to the origin in time.

1. Check that the origin server and web server are running and listening on the expected port.
2. Check the origin firewall, security groups or fail2ban: Cloudflare IP ranges must be allowed.
3. Check the DNS record points to the right IP.
4. Check origin load: a server out of connections or CPU can't accept new ones.
5. Check whether only some locations fail (routing issue) using the Ray ID data center codes.
6. Test directly: `curl -v --resolve example.com:443:<origin-ip> https://example.com/`.

A sudden 522 after a server change is usually a firewall that started blocking Cloudflare.

## 414: Your cache hit ratio dropped suddenly. How do you investigate?

1. Look at cache analytics by path and status: which content went from `HIT` to `MISS`, `BYPASS` or `DYNAMIC`.
2. Check recent deploys: did the origin start sending `Set-Cookie`, `Cache-Control: private` or `no-cache`?
3. Check rule changes: a new Cache Rule or Configuration Rule may bypass the cache.
4. Check the cache key: a new query parameter (like a tracking tag) or header can make every URL unique.
5. Check for a recent purge or a traffic shift to new regions.

Fix the cause at the origin or in rules, and consider Tiered Cache so fewer misses reach the origin.

## 415: After a deploy, a Worker starts failing with "exceeded CPU" errors. What do you do?

1. Roll back with `wrangler rollback` to stop the errors.
2. Compare CPU time per version in the dashboard to confirm the new version is the cause.
3. Look at what changed: heavier parsing, a new library, a loop over bigger data, or work moved to global scope.
4. Profile locally with DevTools using realistic input.
5. Fix by caching results, moving heavy work to a Queue or Workflow, using streaming instead of loading whole bodies, or raising `limits.cpu_ms` on Paid if the work is expected.

Use gradual deployments next time, so only a small share of traffic sees a bad version.

## 416: Users report a redirect loop on a site behind Cloudflare. What are the likely causes?

- **Flexible SSL with an origin that redirects to HTTPS:** Cloudflare connects over HTTP, the origin redirects to HTTPS, and it repeats. Fix: Full (strict) with a certificate on the origin.
- **Conflicting redirects:** a Redirect Rule or Page Rule sends `www` to the apex while the origin sends the apex to `www`.
- **Always Use HTTPS combined with an origin that redirects HTTPS to HTTP.**
- **A Worker** that redirects to a URL its own route matches.

Use `curl -sIL https://example.com` to see each redirect step and which one points back.

## 417: D1 queries became slow as data grew. How do you fix it?

1. Look at the slow queries in D1 metrics and check `rows_read` for each.
2. Run `EXPLAIN QUERY PLAN` to find full table scans.
3. Add indexes for the filters and sort orders used, including composite indexes in the right column order.
4. Avoid `SELECT *` and `OFFSET` pagination on big tables; use keyset pagination (`WHERE id > ? ORDER BY id LIMIT 50`).
5. Cache hot read queries at the edge.
6. If writes are the bottleneck, split the data into several databases.

Indexes also cut cost, since D1 bills by rows read.

## 418: Users say they sometimes see old data after saving. KV is used for storage. What is happening?

KV is eventually consistent. The user's next request may go to a different data center (or the same one with an old cached value) that still has the old value for up to about a minute.

Fixes:

- Move data that users edit and immediately read back to D1 or a Durable Object.
- If KV must stay, return the saved value in the response and keep it in the client, or write to a Durable Object that also updates KV in the background.
- Lower `cacheTtl` on reads where freshness matters (it can't go below 60 seconds).

KV is the wrong tool for read-after-write, so the real fix is usually changing the store.

## 419: How would you move from CloudFront and Lambda@Edge to Cloudflare?

1. Map features: CloudFront behaviors to Cache Rules, Lambda@Edge or CloudFront Functions to Workers, AWS WAF rules to Cloudflare WAF rules, signed URLs to Worker-based signing.
2. Rewrite edge functions as Workers. They use Web APIs (`Request`, `Response`) instead of the CloudFront event format.
3. Set up the zone and origins (S3 or ALB) with Full (strict) and origin protection.
4. Test on a staging hostname, comparing headers and cache behavior.
5. Move DNS, watch cache hit ratio and errors, and keep CloudFront ready for rollback.

Consider moving S3 content to R2 at the same time to cut egress costs.

## 420: How do you move a Cloudflare Pages project to Workers?

1. Add a Wrangler config with `assets.directory` set to your build output.
2. Move Pages Functions into a Worker entry point, using a router like Hono instead of file-based routing.
3. Keep `_headers` and `_redirects` files, which Workers static assets support.
4. Recreate bindings and environment variables in the config.
5. Set up Workers Builds or CI to deploy, and use preview URLs instead of Pages branch previews.
6. Move the custom domain from the Pages project to the Worker.

Frameworks with official adapters usually just need their Workers adapter instead of the Pages one.

## 421: What should you consider before moving a Postgres app to D1?

- **Size:** D1 databases are limited to 10 GB each, so large databases need splitting.
- **SQL dialect:** D1 is SQLite. Some Postgres features don't exist (rich types, stored procedures, `LISTEN/NOTIFY`, some JSON operators, extensions like PostGIS).
- **Transactions:** no interactive transactions from Workers, only batches.
- **Write throughput:** one writer per database.
- **Tooling:** ORMs like Drizzle and Prisma support both, which eases the move.

If the app depends heavily on Postgres features, keeping Postgres with Hyperdrive is often the better choice.

## 422: How do you reduce lock-in when building on Cloudflare?

- Write Workers with Web standard APIs and portable frameworks like Hono, which also run on Node.js, Deno and Bun.
- Keep business logic in plain modules separate from bindings, and access storage through small interfaces.
- Use R2 through its S3-compatible API where portability matters.
- Use standard SQL in D1 or a portable Postgres with Hyperdrive.
- Remember workerd is open source and can run your Worker elsewhere.

Durable Objects, Queues and Workflows are the most Cloudflare-specific parts, so isolate them behind your own interfaces if you may need to move.

## 423: How do you stay available if Cloudflare itself has an outage?

Cloudflare outages are rare but happen, and when one hits, every zone on it may be affected. Options:

- Keep a runbook for turning off the proxy (grey cloud) for critical records, which only works if your origin can handle direct traffic and DNS is still answering.
- Use multi-provider DNS so DNS keeps working.
- For critical apps, use a multi-CDN setup with DNS-based failover to another provider.
- Make sure internal tools (status page, incident chat) don't depend on the same Cloudflare account.

Most teams accept the risk for normal sites and invest in this only for critical services.

## 424: How does Cloudflare help with PCI DSS compliance?

Cloudflare is a PCI DSS Level 1 service provider. Useful features:

- WAF with managed rules (PCI requires a WAF or code reviews for public apps).
- Minimum TLS 1.2 and strong cipher settings.
- Page Shield to watch payment page scripts, which PCI DSS 4.0 requires.
- Logpush of firewall and access logs for audit.
- Access for admin interfaces with MFA.

Cloudflare covers its part of the shared responsibility, but your app, origin and data handling still need their own compliance work.

## 425: How would you design an API gateway on Workers?

- **Routing:** one Worker on `api.example.com` routes to backend services through service bindings or `fetch` to origins.
- **Auth:** verify JWTs or API keys at the edge.
- **Rate limiting and quotas:** rate limiting binding for bursts, Durable Objects for monthly quotas.
- **Caching:** cache GET responses per route with the Cache API.
- **Transform:** add request IDs, strip internal headers, change formats.
- **Observability:** log each request with the client ID, and record usage in Analytics Engine.
- **Protection:** WAF and API Shield in front.

Keep the gateway thin: business logic belongs in the backend services.

## 426: How would you track API usage per customer for billing?

- Write a data point per request to Analytics Engine with the customer ID as the index and counts or sizes as doubles. It is cheap and doesn't slow requests, but it is sampled at high volume.
- For exact counts, keep a counter in a Durable Object per customer, or buffer usage in the Worker and flush it to D1 through a Queue.
- Run a daily job that sums usage and sends it to your billing system.

Use Analytics Engine for dashboards and trends, and an exact store for anything you charge money for.

## 427: Which Cloudflare products would you pick for a new SaaS app and why?

A reasonable default stack:

- **Front end and API:** one Worker with static assets and Hono, deployed with Workers Builds.
- **Data:** D1 for relational data, R2 for files, KV for config and cached data.
- **Real time:** Durable Objects for live features and per-tenant coordination.
- **Background work:** Queues and Workflows.
- **AI features:** Workers AI and AI Gateway, Vectorize for search.
- **Security:** WAF, Turnstile on sign up, rate limiting rules, Access for the admin panel.
- **Customer domains:** Cloudflare for SaaS.

Start simple and add products only when you need them, since each one brings its own limits to learn.

## 428: What are the main limitations of the Cloudflare developer platform?

- Workers have a 128 MB memory limit and CPU limits per request.
- Not every Node.js API or npm package works.
- D1 has a per-database size limit and a single writer.
- KV is eventually consistent and limits writes per key.
- Durable Objects are single-threaded, so hot objects need sharding.
- Some products have regional or plan limits, and Enterprise features cost a lot more.
- Platform-specific APIs (Durable Objects, Workflows) mean some lock-in.

Most limits have a known workaround, but they should shape the design from the start, not after launch.

## 429: How do Workers handle compatibility dates when Cloudflare changes behavior?

When Cloudflare fixes a bug or changes an API in a way that could break existing code, it adds a compatibility flag with a default-on date. Workers with an older `compatibility_date` keep the old behavior. You can opt into a single new behavior early with its flag, or opt out of one with its `no_` flag.

Old dates keep working for a very long time, but you miss fixes and new APIs. Plan regular updates: move the date forward, read the list of flags in between, run tests, then deploy gradually.

## 430: What happens to in-flight requests when you deploy a new Worker version?

New requests start using the new version within seconds across the network. Requests already running on the old version are allowed to finish. Durable Objects are restarted with the new code, which disconnects non-hibernated WebSockets and drops in-memory state.

So deploys are effectively zero-downtime for stateless Workers. For Durable Objects, clients must reconnect and code must handle old data written by the previous version.

## 431: How do you change a Durable Object's data format without breaking existing objects?

Every object has data written by older code, and you can't migrate millions of objects at once. Use lazy migration:

- Store a schema version in each object.
- In the constructor, inside `blockConcurrencyWhile`, check the version and run the needed steps (for example `ALTER TABLE` or reshaping stored values), then update the version.
- Keep the new code able to read old data until every object has been upgraded.

```js
constructor(ctx, env) {
  super(ctx, env);
  ctx.blockConcurrencyWhile(async () => {
    const version = (await ctx.storage.get("schema")) ?? 1;
    if (version < 2) {
      ctx.storage.sql.exec("ALTER TABLE items ADD COLUMN tags TEXT DEFAULT '[]'");
      await ctx.storage.put("schema", 2);
    }
  });
}
```

Objects that are never used again are never migrated, which is fine.

## 432: How do Durable Objects deal with requests from many locations at once?

All requests for one object are routed to the single location where it lives, through Cloudflare's network. The object processes them one at a time, while its event loop lets it interleave requests that are waiting on I/O (other than storage, which holds the input gate).

For a global app this means: per-object throughput is limited, far users pay latency, and the object is the source of truth. Spread load across many objects and cache read-heavy results near users.

## 433: How does the Workers request lifecycle relate to isolates and processes?

When a request arrives, Cloudflare picks a server in the nearest data center, which finds or starts an isolate with your Worker's code. One isolate can handle many requests at the same time (concurrently, on one thread with an event loop). Isolates are evicted when idle or when memory is needed, and new ones start quickly.

Because isolates are reused, global-scope work like parsing config is done once per isolate, not per request. But you can't count on any isolate living long or on two requests sharing the same one.

## 434: How would you load test a Worker?

- Test against a staging environment, not production, and tell Cloudflare's systems what you are doing: very high traffic from few IPs can trigger DDoS or rate limiting rules. Add a WAF skip rule for your load test source.
- Use tools like k6 or autocannon from several regions, since traffic hits the nearest data center.
- Watch CPU time, errors, subrequests and backend latency in the dashboard.
- The Worker itself scales automatically; the usual bottleneck is a backend, a Durable Object or D1.

Load testing mostly tells you about your dependencies, not about Workers.

## 435: How do you secure secrets and bindings so a compromised dependency can't leak them?

- Keep dependencies few and audited, and pin versions in the lockfile.
- Don't pass the whole `env` to third-party libraries; give them only the values they need.
- Use `global_fetch_strictly_public` and outbound allowlists in code so a library can't call arbitrary hosts easily. (Workers can't block outbound requests by config, so code review matters.)
- Scope API tokens and R2 credentials to what the Worker needs.
- Split sensitive logic (like signing) into a separate Worker reached by an RPC service binding, so the main Worker never sees the key.

The service binding split is the strongest option, because the secret simply isn't in the public-facing Worker.

## 436: How do you prevent a Worker from being used as an open proxy?

If a Worker forwards requests to URLs from user input, anyone can use it to hide their traffic behind Cloudflare IPs or attack other sites.

- Only allow a fixed list of upstream hosts.
- Require authentication for proxy endpoints.
- Set limits on response size and request rate.
- Never forward the client's `Host` or auth headers to third parties.

Cloudflare's terms also forbid running open proxies, and abuse can get the account suspended.

## 437: How would you guarantee ordering for related messages when Queues doesn't?

- Route all messages for one entity (an order or user) to that entity's Durable Object, which processes them one at a time in order of a sequence number it checks.
- Include a version or timestamp in each message, and have consumers ignore messages older than the current state (last write wins).
- For workflows that must run step by step, use a Workflow per entity instead of independent messages.

Designing handlers that are order-independent (like setting a state rather than applying a delta) avoids the problem altogether.

## 438: How do you avoid thundering herds when a popular cache entry expires?

When a hot entry expires, many requests can miss at once and all hit the origin. Ways to avoid it:

- Use `stale-while-revalidate` so Cloudflare serves the old copy while one request refreshes it.
- Turn on Tiered Cache so only upper tiers contact the origin.
- Cloudflare's cache also collapses concurrent misses for the same URL in one location, so only one request goes to the origin while the others wait.
- In a Worker cache, refresh early with some randomness, or use a Durable Object as a single refresher.

## 439: How would you serve user-specific data with very low latency worldwide?

- Store the data in a Durable Object per user, created near the user (location hint or first access).
- Cache non-sensitive, read-heavy parts in KV for global reads.
- Keep auth checks local using signed tokens verified at the edge, so they don't need a round trip.
- When a user moves regions permanently, consider migrating their object (copy data to a new object near them and update the mapping).

Since most users stay in one region, a per-user object near them usually gives single-digit to low double-digit millisecond latency.

## 440: How do you deal with clock and time issues in distributed Workers code?

- Server clocks across data centers are close but not identical, and `Date.now()` doesn't advance during CPU work.
- Don't rely on timestamps from different locations to order events exactly; use a single Durable Object or database to assign order.
- Use database time (`CURRENT_TIMESTAMP` in D1) or the object's own clock when one source of truth is needed.
- Allow some skew when checking token expiry (`clockTolerance` in `jose`).

For scheduling, use alarms, Cron Triggers or `step.sleep`, not loops checking the time.

## 441: How would you migrate a large monolith to Cloudflare step by step?

1. Put the whole site behind Cloudflare: DNS, CDN, WAF, Full (strict). No code change.
2. Add Cache Rules and move static assets to R2 or static assets.
3. Put a Worker on a route in front of the origin and move one feature at a time to it (strangler pattern), passing the rest through with `fetch`.
4. Move sessions, files and config to Workers storage as features move.
5. Connect the remaining origin through Tunnel and Hyperdrive for the database.
6. Retire the monolith once traffic to it is near zero.

Each step is small, reversible and measurable.

## 442: What are common mistakes when using Cloudflare in front of an existing app?

- Using Flexible SSL and getting redirect loops or unencrypted origin traffic.
- Leaving the origin open to the internet, so attackers skip Cloudflare.
- Logging Cloudflare IPs instead of real visitor IPs.
- Caching pages that set cookies or contain personal data with a broad Cache Rule.
- Turning on Rocket Loader or other page-changing features without testing.
- Proxying non-HTTP services (mail, SSH) and wondering why they break.
- Setting HSTS with preload before HTTPS works on every subdomain.

A short checklist before go-live prevents most of these.

## 443: How would you design data retention and deletion (for example GDPR erasure) on Cloudflare?

- Know where personal data lives: D1 tables, R2 objects, KV keys, Durable Objects, logs and analytics.
- Use keys that include the user ID (`users/<id>/...` in R2, `user:<id>:...` in KV, one Durable Object per user) so deletion is easy.
- Run deletion as a Workflow: delete from each store in steps, with retries and a final record that it finished.
- Set TTLs on caches and KV entries, lifecycle rules on R2, and short log retention.
- Remember backups: D1 Time Travel and Durable Object PITR keep history for up to 30 days, so document that deleted data fully disappears after that window.

## 444: How do you reason about Workers performance for a request that is slow?

Break the time down:

- **Network to Cloudflare:** usually small thanks to Anycast.
- **Worker startup:** near zero, unless the bundle is huge.
- **CPU time:** visible in metrics; high CPU points to heavy code.
- **Subrequests:** usually the biggest part. Calls to a distant database or API, especially in sequence.
- **Origin time:** for pass-through requests.

Add `Server-Timing` headers or logs with timings around each call to see where time goes. Then cut round trips, run calls in parallel, cache, or move the Worker closer to the data with Smart Placement.

## 445: How would you build real-time presence (who is online) for a large app?

- One Durable Object per room or document tracks connected users through WebSockets with hibernation.
- Presence is the list of open sockets with their attachments, so it is accurate without extra storage writes.
- Use WebSocket auto-response for heartbeats, and remove users on close or when heartbeats stop.
- For an app-wide "online now" count, each room object reports its count to a sharded aggregate object every few seconds, and reads come from a cached value.

Avoid writing presence to storage on every change; keep it in memory and in socket attachments.

## 446: How do you keep Cloudflare configuration consistent across many zones?

- Use account-level features where possible: account WAF rulesets, Bulk Redirect lists, IP lists, Zero Trust policies.
- Manage zone settings with Terraform modules, one module applied to all zones.
- Enterprise accounts can deploy WAF rulesets and some settings to many zones at once.
- Audit drift regularly by comparing Terraform plans or using the API.

Clicking the same setting into 50 zones by hand always ends with differences.

## 447: What happens when a Worker's subrequest goes to an origin that is also behind Cloudflare in the same account?

If the hostname is on a zone in your account, the subrequest goes through that zone's settings (cache, rules, WAF) like any other request, but it doesn't run the Workers of the calling Worker's own zone for the same hostname. Cache Rules and WAF on the target zone still apply, so a WAF rule there can block your own Worker.

When the WAF blocks your Worker's calls, add a skip rule for those calls, identified by a secret header, not by IP, since Worker IPs are shared and change. For calls between your own Workers, use service bindings instead.

## 448: How do you plan capacity for a Durable Objects based design?

- Estimate requests per second per object at peak, not overall. Overall load spreads across objects; per-object load hits the single-thread limit.
- Estimate storage per object and growth over time against the per-object size limit.
- Find natural hot spots (a celebrity user, a global counter, a big room) and design sharding for them up front.
- Load test a single object with realistic operations to find its practical limit.

If any one object would need more than a few hundred heavy requests per second, change the key design.

## 449: How do you decide whether logic should run in rules, Snippets or Workers?

- **Rules (Cache, Redirect, Transform, Origin, WAF):** declarative, fast, no code and no per-request compute cost. Use them first for anything they can express.
- **Snippets:** small JavaScript for request and response changes rules can't express. No bindings and tight limits, included on paid plans.
- **Workers:** full applications with storage, external calls, state and complex logic, billed per request and CPU.

Choosing the lightest tool keeps costs down and makes behavior easier for others to see in the dashboard.

## 450: How would you explain Cloudflare's overall architecture in an interview?

Cloudflare runs one global Anycast network where every server in every data center runs the same software stack. A request reaches the nearest data center, is checked by DDoS protection, then passes through a pipeline of security features (WAF, bots, rate limits), rules (redirects, rewrites), Workers, the cache and finally the origin if needed. Configuration is pushed to every server within seconds.

The developer platform runs on the same machines: Workers in V8 isolates, with storage services (KV, R2, D1, Durable Objects) and other services exposed as bindings. Zero Trust products use the same network to carry company traffic. Because everything runs everywhere, adding a product doesn't add a hop, which is the key idea behind the design.
