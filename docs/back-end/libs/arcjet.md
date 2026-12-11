# Arcjet Interview Questions and Answers

_Last updated: December 11, 2026_

This file has 150 questions about Arcjet: 50 easy, 50 moderate and 50 advanced. The answers target the `@arcjet/next` SDK 1.17.0 (the current release on npm as of December 2026) on Next.js 15 and 16, and they note where `@arcjet/node` or other SDKs differ. Code examples use JavaScript and Node.js with the Next.js App Router.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Arcjet?](#1-what-is-arcjet)
- [2: How is Arcjet different from a rate limiter written in application code?](#2-how-is-arcjet-different-from-a-rate-limiter-written-in-application-code)
- [3: Which Arcjet packages would you install for a Next.js app?](#3-which-arcjet-packages-would-you-install-for-a-nextjs-app)
- [4: How do you install and configure the Arcjet Next.js SDK?](#4-how-do-you-install-and-configure-the-arcjet-nextjs-sdk)
- [5: Where do you store the Arcjet key, and what do the key prefixes mean?](#5-where-do-you-store-the-arcjet-key-and-what-do-the-key-prefixes-mean)
- [6: What does the arcjet() function return?](#6-what-does-the-arcjet-function-return)
- [7: What do the key, rules and characteristics options of arcjet() do?](#7-what-do-the-key-rules-and-characteristics-options-of-arcjet-do)
- [8: What does aj.protect() do?](#8-what-does-ajprotect-do)
- [9: What does aj.protect() return, and does it throw?](#9-what-does-ajprotect-return-and-does-it-throw)
- [10: What is the difference between decision.isDenied() and decision.isAllowed()?](#10-what-is-the-difference-between-decisionisdenied-and-decisionisallowed)
- [11: What is decision.reason and how do you use it?](#11-what-is-decisionreason-and-how-do-you-use-it)
- [12: How do you check for a rate limit denial in a route handler?](#12-how-do-you-check-for-a-rate-limit-denial-in-a-route-handler)
- [13: What does the mode option do, and what are LIVE and DRY_RUN?](#13-what-does-the-mode-option-do-and-what-are-live-and-dry_run)
- [14: How do you add a rule to the rules array?](#14-how-do-you-add-a-rule-to-the-rules-array)
- [15: What does the shield rule protect against?](#15-what-does-the-shield-rule-protect-against)
- [16: What does detectBot() do in its simplest form?](#16-what-does-detectbot-do-in-its-simplest-form)
- [17: What is the allow list in detectBot()?](#17-what-is-the-allow-list-in-detectbot)
- [18: What are the bot categories?](#18-what-are-the-bot-categories)
- [19: What is the tokenBucket rule, and what are its main options?](#19-what-is-the-tokenbucket-rule-and-what-are-its-main-options)
- [20: What is the fixedWindow rule, and what options does it use?](#20-what-is-the-fixedwindow-rule-and-what-options-does-it-use)
- [21: What is the slidingWindow rule, and what options does it use?](#21-what-is-the-slidingwindow-rule-and-what-options-does-it-use)
- [22: How does Arcjet track clients by default?](#22-how-does-arcjet-track-clients-by-default)
- [23: What is the characteristics option?](#23-what-is-the-characteristics-option)
- [24: What is validateEmail used for?](#24-what-is-validateemail-used-for)
- [25: What is the sensitiveInfo rule used for?](#25-what-is-the-sensitiveinfo-rule-used-for)
- [26: What is a filter rule?](#26-what-is-a-filter-rule)
- [27: What does decision.ip give you?](#27-what-does-decisionip-give-you)
- [28: What does a decision id look like?](#28-what-does-a-decision-id-look-like)
- [29: What is the withRule method?](#29-what-is-the-withrule-method)
- [30: Why should you create one Arcjet client and reuse it?](#30-why-should-you-create-one-arcjet-client-and-reuse-it)
- [31: Which request object should you pass to protect() in a Next.js route handler?](#31-which-request-object-should-you-pass-to-protect-in-a-nextjs-route-handler)
- [32: What does request() from @arcjet/next do?](#32-what-does-request-from-arcjetnext-do)
- [33: What does the Node.js SDK look like?](#33-what-does-the-nodejs-sdk-look-like)
- [34: What does isSpoofedBot mean?](#34-what-does-isspoofedbot-mean)
- [35: What is ARCJET_ENV for?](#35-what-is-arcjet_env-for)
- [36: What does the requested option in protect() do?](#36-what-does-the-requested-option-in-protect-do)
- [37: Does Arcjet need a network connection?](#37-does-arcjet-need-a-network-connection)
- [38: What is the difference between a denied and an errored decision?](#38-what-is-the-difference-between-a-denied-and-an-errored-decision)
- [39: What does decision.ttl mean?](#39-what-does-decisionttl-mean)
- [40: What is a rule result, and how does it differ from the decision?](#40-what-is-a-rule-result-and-how-does-it-differ-from-the-decision)
- [41: Which runtime does @arcjet/next need?](#41-which-runtime-does-arcjetnext-need)
- [42: What is a verified bot?](#42-what-is-a-verified-bot)
- [43: What is Nosecone?](#43-what-is-nosecone)
- [44: What do the rule result states mean?](#44-what-do-the-rule-result-states-mean)
- [45: How do you find out which rule denied a request?](#45-how-do-you-find-out-which-rule-denied-a-request)
- [46: Which conclusion values can a decision have?](#46-which-conclusion-values-can-a-decision-have)
- [47: What does isMissingUserAgent check?](#47-what-does-ismissinguseragent-check)
- [48: How do you use the isAiAgent helper?](#48-how-do-you-use-the-isaiagent-helper)
- [49: How do you turn Arcjet on only in production?](#49-how-do-you-turn-arcjet-on-only-in-production)
- [50: What is the difference between Arcjet and a CDN?](#50-what-is-the-difference-between-arcjet-and-a-cdn)

### Moderate Questions (51-100)

- [51: How does a token bucket behave under a burst?](#51-how-does-a-token-bucket-behave-under-a-burst)
- [52: How can a fixed window allow a burst at the edge of two windows?](#52-how-can-a-fixed-window-allow-a-burst-at-the-edge-of-two-windows)
- [53: How does a sliding window reduce boundary bursts, and what does it cost?](#53-how-does-a-sliding-window-reduce-boundary-bursts-and-what-does-it-cost)
- [54: How do you choose between token bucket, fixed window and sliding window?](#54-how-do-you-choose-between-token-bucket-fixed-window-and-sliding-window)
- [55: How do you model AI token budgets with tokenBucket and requested?](#55-how-do-you-model-ai-token-budgets-with-tokenbucket-and-requested)
- [56: What happens when requested is larger than capacity?](#56-what-happens-when-requested-is-larger-than-capacity)
- [57: How do you rate limit per user after sign-in?](#57-how-do-you-rate-limit-per-user-after-sign-in)
- [58: How do you rate limit an API by API key?](#58-how-do-you-rate-limit-an-api-by-api-key)
- [59: How do you combine an IP limit and a user limit on one route?](#59-how-do-you-combine-an-ip-limit-and-a-user-limit-on-one-route)
- [60: How do you choose refillRate and capacity for a login endpoint?](#60-how-do-you-choose-refillrate-and-capacity-for-a-login-endpoint)
- [61: How do you protect an expensive search endpoint?](#61-how-do-you-protect-an-expensive-search-endpoint)
- [62: How do you allow search engines but block scrapers?](#62-how-do-you-allow-search-engines-but-block-scrapers)
- [63: How do you allow AI agents but block AI crawlers?](#63-how-do-you-allow-ai-agents-but-block-ai-crawlers)
- [64: What does an empty allow list mean in detectBot?](#64-what-does-an-empty-allow-list-mean-in-detectbot)
- [65: Why would you include UNKNOWN_BOT in an allow list?](#65-why-would-you-include-unknown_bot-in-an-allow-list)
- [66: How do you allow uptime monitors and link preview bots?](#66-how-do-you-allow-uptime-monitors-and-link-preview-bots)
- [67: How do you use a specific bot name in an allow list?](#67-how-do-you-use-a-specific-bot-name-in-an-allow-list)
- [68: How do you check for spoofed bots on a route?](#68-how-do-you-check-for-spoofed-bots-on-a-route)
- [69: How do you protect a signup form with Arcjet?](#69-how-do-you-protect-a-signup-form-with-arcjet)
- [70: How do you combine validateEmail and rate limiting on a signup route?](#70-how-do-you-combine-validateemail-and-rate-limiting-on-a-signup-route)
- [71: How do you block disposable email addresses?](#71-how-do-you-block-disposable-email-addresses)
- [72: How do you block a country with the filter rule?](#72-how-do-you-block-a-country-with-the-filter-rule)
- [73: How do you block VPN, proxy and Tor traffic?](#73-how-do-you-block-vpn-proxy-and-tor-traffic)
- [74: How do you use decision.ip.isHosting() in a policy?](#74-how-do-you-use-decisionipishosting-in-a-policy)
- [75: How does Arcjet find the client IP address?](#75-how-does-arcjet-find-the-client-ip-address)
- [76: Should you call protect() in middleware or in a route handler?](#76-should-you-call-protect-in-middleware-or-in-a-route-handler)
- [77: Why should protect() run only once per request?](#77-why-should-protect-run-only-once-per-request)
- [78: How do you protect a form that posts to a server action?](#78-how-do-you-protect-a-form-that-posts-to-a-server-action)
- [79: How do you deploy an Arcjet-protected Next.js app on Vercel?](#79-how-do-you-deploy-an-arcjet-protected-nextjs-app-on-vercel)
- [80: Which runtime should a protected Vercel route use?](#80-which-runtime-should-a-protected-vercel-route-use)
- [81: How do you configure proxies when the app sits behind a load balancer?](#81-how-do-you-configure-proxies-when-the-app-sits-behind-a-load-balancer)
- [82: What does the Cloudflare proxy helper do?](#82-what-does-the-cloudflare-proxy-helper-do)
- [83: How do you add sensitive information detection to a Next.js route?](#83-how-do-you-add-sensitive-information-detection-to-a-nextjs-route)
- [84: Why does Rampart need serverExternalPackages in next.config?](#84-why-does-rampart-need-serverexternalpackages-in-nextconfig)
- [85: How do you handle a prompt injection denial?](#85-how-do-you-handle-a-prompt-injection-denial)
- [86: How do you run detectPromptInjection against a chat message?](#86-how-do-you-run-detectpromptinjection-against-a-chat-message)
- [87: How do you log Arcjet decisions for later analysis?](#87-how-do-you-log-arcjet-decisions-for-later-analysis)
- [88: What should you do when a decision comes back as ERROR?](#88-what-should-you-do-when-a-decision-comes-back-as-error)
- [89: How do you decide between fail open and fail closed for a route?](#89-how-do-you-decide-between-fail-open-and-fail-closed-for-a-route)
- [90: How much latency does Arcjet add to a request?](#90-how-much-latency-does-arcjet-add-to-a-request)
- [91: How do you test a route that is protected by Arcjet?](#91-how-do-you-test-a-route-that-is-protected-by-arcjet)
- [92: How do you unit test decision handling without calling the cloud?](#92-how-do-you-unit-test-decision-handling-without-calling-the-cloud)
- [93: How do you run a DRY_RUN rollout?](#93-how-do-you-run-a-dry_run-rollout)
- [94: How do you compare DRY_RUN results before switching to LIVE?](#94-how-do-you-compare-dry_run-results-before-switching-to-live)
- [95: How do you use shield with other rules in the same client?](#95-how-do-you-use-shield-with-other-rules-in-the-same-client)
- [96: How does the filter rule expression language work?](#96-how-does-the-filter-rule-expression-language-work)
- [97: How do you give a paying customer a higher limit?](#97-how-do-you-give-a-paying-customer-a-higher-limit)
- [98: What happens if ARCJET_KEY is missing or wrong at startup?](#98-what-happens-if-arcjet_key-is-missing-or-wrong-at-startup)
- [99: How do you combine Arcjet with other Next.js security headers?](#99-how-do-you-combine-arcjet-with-other-nextjs-security-headers)
- [100: How do you decide between an Arcjet rule and your own application check?](#100-how-do-you-decide-between-an-arcjet-rule-and-your-own-application-check)

### Advanced Questions (101-150)

- [101: How do local analysis and the cloud decision API work together?](#101-how-do-local-analysis-and-the-cloud-decision-api-work-together)
- [102: How do you use a decision id in incident response?](#102-how-do-you-use-a-decision-id-in-incident-response)
- [103: How does DENY caching with ttl interact with a rule change?](#103-how-does-deny-caching-with-ttl-interact-with-a-rule-change)
- [104: How do rate limit counters behave across serverless instances?](#104-how-do-rate-limit-counters-behave-across-serverless-instances)
- [105: How do you size limits for a multi-region deployment?](#105-how-do-you-size-limits-for-a-multi-region-deployment)
- [106: How do you design an AI chat route with budgets, injection and PII checks?](#106-how-do-you-design-an-ai-chat-route-with-budgets-injection-and-pii-checks)
- [107: How do you prevent credential stuffing on a login endpoint?](#107-how-do-you-prevent-credential-stuffing-on-a-login-endpoint)
- [108: How do you defend a password reset endpoint against account enumeration?](#108-how-do-you-defend-a-password-reset-endpoint-against-account-enumeration)
- [109: How do you keep a webhook endpoint from being blocked by Arcjet?](#109-how-do-you-keep-a-webhook-endpoint-from-being-blocked-by-arcjet)
- [110: How do you design rules for an API used by both browsers and mobile apps?](#110-how-do-you-design-rules-for-an-api-used-by-both-browsers-and-mobile-apps)
- [111: What are the trade-offs of IP-based limits behind carrier-grade NAT?](#111-what-are-the-trade-offs-of-ip-based-limits-behind-carrier-grade-nat)
- [112: How do you confirm that forwarding headers cannot be spoofed?](#112-how-do-you-confirm-that-forwarding-headers-cannot-be-spoofed)
- [113: How does Arcjet compare with AWS WAF?](#113-how-does-arcjet-compare-with-aws-waf)
- [114: How does Arcjet compare with the Cloudflare WAF and rate limiting?](#114-how-does-arcjet-compare-with-the-cloudflare-waf-and-rate-limiting)
- [115: How does Arcjet compare with Upstash Ratelimit?](#115-how-does-arcjet-compare-with-upstash-ratelimit)
- [116: How would you migrate from Upstash Ratelimit to Arcjet?](#116-how-would-you-migrate-from-upstash-ratelimit-to-arcjet)
- [117: When is express-rate-limit the better choice than Arcjet?](#117-when-is-express-rate-limit-the-better-choice-than-arcjet)
- [118: When should you still keep a WAF in front of Arcjet?](#118-when-should-you-still-keep-a-waf-in-front-of-arcjet)
- [119: What are the privacy implications of sending IP and request metadata to Arcjet?](#119-what-are-the-privacy-implications-of-sending-ip-and-request-metadata-to-arcjet)
- [120: How do you keep sensitive content out of your logs when you use sensitiveInfo?](#120-how-do-you-keep-sensitive-content-out-of-your-logs-when-you-use-sensitiveinfo)
- [121: How do you guard against prompt injection in tool outputs and retrieved content?](#121-how-do-you-guard-against-prompt-injection-in-tool-outputs-and-retrieved-content)
- [122: How can clients bypass Arcjet, and what are the limits?](#122-how-can-clients-bypass-arcjet-and-what-are-the-limits)
- [123: How far does Arcjet go as a DDoS defense?](#123-how-far-does-arcjet-go-as-a-ddos-defense)
- [124: How do you detect distributed credential stuffing with characteristics?](#124-how-do-you-detect-distributed-credential-stuffing-with-characteristics)
- [125: How do you design a free tier with a burst allowance?](#125-how-do-you-design-a-free-tier-with-a-burst-allowance)
- [126: How do you protect a GraphQL endpoint with Arcjet?](#126-how-do-you-protect-a-graphql-endpoint-with-arcjet)
- [127: How do you protect a file upload route?](#127-how-do-you-protect-a-file-upload-route)
- [128: How do you write a wrapper around protect() for consistent responses?](#128-how-do-you-write-a-wrapper-around-protect-for-consistent-responses)
- [129: How do you test bot rules against real bots safely?](#129-how-do-you-test-bot-rules-against-real-bots-safely)
- [130: How do you set a timeout for the Arcjet decision call?](#130-how-do-you-set-a-timeout-for-the-arcjet-decision-call)
- [131: How do you measure Arcjet's effect on your metrics?](#131-how-do-you-measure-arcjets-effect-on-your-metrics)
- [132: How do you protect a route that streams server-sent events?](#132-how-do-you-protect-a-route-that-streams-server-sent-events)
- [133: How do you protect a public API key lookup from enumeration?](#133-how-do-you-protect-a-public-api-key-lookup-from-enumeration)
- [134: How do you use Arcjet in a multi-tenant SaaS?](#134-how-do-you-use-arcjet-in-a-multi-tenant-saas)
- [135: How do you handle false positives from shield?](#135-how-do-you-handle-false-positives-from-shield)
- [136: How do you tune token bucket values from observed traffic?](#136-how-do-you-tune-token-bucket-values-from-observed-traffic)
- [137: What is the blast radius of a bad rule in LIVE mode?](#137-what-is-the-blast-radius-of-a-bad-rule-in-live-mode)
- [138: How do you combine Arcjet with an authorization layer?](#138-how-do-you-combine-arcjet-with-an-authorization-layer)
- [139: What is @arcjet/guard, and how does it differ from @arcjet/next?](#139-what-is-arcjetguard-and-how-does-it-differ-from-arcjetnext)
- [140: How would you protect an MCP server endpoint served from a Next.js route?](#140-how-would-you-protect-an-mcp-server-endpoint-served-from-a-nextjs-route)
- [141: What should a review look like after a customer is blocked by mistake?](#141-what-should-a-review-look-like-after-a-customer-is-blocked-by-mistake)
- [142: How do you handle time-of-day limits?](#142-how-do-you-handle-time-of-day-limits)
- [143: How do you protect a checkout against card testing attacks?](#143-how-do-you-protect-a-checkout-against-card-testing-attacks)
- [144: How do you protect a public image or file download route from abuse?](#144-how-do-you-protect-a-public-image-or-file-download-route-from-abuse)
- [145: How do you budget for a long streaming AI response?](#145-how-do-you-budget-for-a-long-streaming-ai-response)
- [146: How do you keep Arcjet rules in version control and audit changes?](#146-how-do-you-keep-arcjet-rules-in-version-control-and-audit-changes)
- [147: Scenario: signup traffic spikes on launch day. What do you do?](#147-scenario-signup-traffic-spikes-on-launch-day-what-do-you-do)
- [148: Scenario: a search engine says its crawler is blocked. What do you check?](#148-scenario-a-search-engine-says-its-crawler-is-blocked-what-do-you-check)
- [149: Scenario: a customer gets a 403 for a valid request. How do you debug it?](#149-scenario-a-customer-gets-a-403-for-a-valid-request-how-do-you-debug-it)
- [150: Scenario: review the design of a passwordless login endpoint.](#150-scenario-review-the-design-of-a-passwordless-login-endpoint)

---

# Easy Questions (1-50)

## 1: What is Arcjet?

Arcjet is a runtime security SDK that you add to your application code. It gives you bot detection, rate limiting, a web application firewall (Shield), email validation, PII detection, prompt injection detection and request filters. You call one method, `protect()`, from inside a route handler, and it returns a decision that says whether to allow or deny the request. Most of the analysis runs in the Arcjet cloud, and some checks run locally in the SDK.

## 2: How is Arcjet different from a rate limiter written in application code?

A hand-written rate limiter keeps counters in your own store, so you have to build the algorithm, the key choice, the storage, the expiry and the monitoring yourself. Arcjet ships those pieces as rules and handles the counting and the threat signals for you. You still decide what to do with a denied request, and you still choose the limits. The trade-off is a dependency on an external decision service, which you should plan for (see the questions on fail-open behavior later in this file).

## 3: Which Arcjet packages would you install for a Next.js app?

Install `@arcjet/next` for route handlers, server actions and the Next.js helpers. You only need `@arcjet/inspect` if you want helper functions such as `isSpoofedBot`, and `@arcjet/sensitive-info-rampart` if you use the on-device PII detector. The Node.js SDK for plain Node servers is `@arcjet/node`, and the rules and decision API are the same across both.

```sh
npm install @arcjet/next
npm install @arcjet/inspect
```

## 4: How do you install and configure the Arcjet Next.js SDK?

Log in with the Arcjet CLI to get a site key, add the key to `.env.local`, and create one client in a shared module. The SDK is ESM only, so CommonJS projects will not load it.

```sh
npx @arcjet/cli auth login
```

```js
// .env.local
// ARCJET_KEY=ajkey_yourkey

// lib/arcjet.js
import arcjet, { shield } from "@arcjet/next";

export default arcjet({
  key: process.env.ARCJET_KEY,
  rules: [shield({ mode: "LIVE" })],
});
```

## 5: Where do you store the Arcjet key, and what do the key prefixes mean?

Store the key in an environment variable such as `ARCJET_KEY` and never commit it. The SDK expects an actor key that starts with `ajkey_`, and the Next.js quick start notes that the project key, which starts with `aj_prj_key_`, cannot be used by the SDK. Keys belong to the server, so do not expose them to the browser by giving them a `NEXT_PUBLIC_` prefix.

## 6: What does the arcjet() function return?

`arcjet()` creates a client object. You pass it an options object with `key` and `rules`, and optionally `characteristics`, `proxies`, `log` and `client`. The client has a `protect()` method, and a `withRule()` method that returns a new client with extra rules. Create the client once and reuse it, because the SDK caches configuration and decisions.

```js
import arcjet, { detectBot, shield } from "@arcjet/next";

const aj = arcjet({
  key: process.env.ARCJET_KEY,
  rules: [shield({ mode: "LIVE" }), detectBot({ mode: "LIVE", allow: [] })],
});
```

## 7: What do the key, rules and characteristics options of arcjet() do?

`key` identifies your site to the Arcjet service. `rules` is an array of rule objects, such as `shield()`, `detectBot()` or `tokenBucket()`, and every rule in the array runs on each `protect()` call. `characteristics` is an array of names that tell Arcjet how to group requests for rate limits, such as `["userId"]`. If you leave `characteristics` out, clients are tracked by IP address.

## 8: What does aj.protect() do?

`protect()` sends the request and any extra values to Arcjet and runs every configured rule against it. It returns a decision object that you check before you let the request continue. You call it once per request, usually at the top of a route handler, and pass the `Request` object as the first argument.

```js
export async function GET(request) {
  const decision = await aj.protect(request);
  if (decision.isDenied()) {
    return Response.json({ error: "Forbidden" }, { status: 403 });
  }
  return Response.json({ ok: true });
}
```

## 9: What does aj.protect() return, and does it throw?

It resolves to an `ArcjetDecision`. The Next.js README says `protect()` never throws for Arcjet errors. Instead, it returns a decision whose conclusion is `ERROR`, and `decision.isErrored()` returns true. Your own bugs, such as a missing `request` argument, can still throw, so keep an eye on exceptions from your own code.

## 10: What is the difference between decision.isDenied() and decision.isAllowed()?

`isDenied()` returns true when the conclusion is `DENY`, which means at least one live rule blocked the request. `isAllowed()` returns true when the conclusion is `ALLOW`. A decision can also be a `CHALLENGE` or an `ERROR`, so `isAllowed()` being false does not always mean the request was denied. Check `isDenied()` for blocking logic and `isErrored()` for failures.

## 11: What is decision.reason and how do you use it?

`decision.reason` tells you which kind of check produced the result. It has helper methods such as `isRateLimit()`, `isBot()`, `isShield()`, `isEmail()`, `isSensitiveInfo()`, `isPromptInjection()`, `isFilter()` and `isError()`. Use these after `isDenied()` to pick the right HTTP status or message for the client.

```js
if (decision.isDenied()) {
  if (decision.reason.isRateLimit()) {
    return Response.json({ error: "Too many requests" }, { status: 429 });
  }
  if (decision.reason.isBot()) {
    return Response.json(
      { error: "Automated clients not allowed" },
      { status: 403 },
    );
  }
  return Response.json({ error: "Forbidden" }, { status: 403 });
}
```

## 12: How do you check for a rate limit denial in a route handler?

Call `decision.isDenied()` and then `decision.reason.isRateLimit()`. Respond with `429 Too Many Requests`, because clients and proxies know how to handle that status. Avoid returning a 403 for rate limits, since that makes it harder for legitimate clients to back off.

## 13: What does the mode option do, and what are LIVE and DRY_RUN?

Every rule accepts a `mode` option. `"LIVE"` means a denial blocks the request. `"DRY_RUN"` means the rule runs and records what it would have done, but the request still goes ahead. Use `DRY_RUN` when you are testing a new rule, and switch to `LIVE` once you have checked the results in your logs.

```js
rules: [
  detectBot({ mode: "DRY_RUN", allow: [] }), // log only
  shield({ mode: "LIVE" }), // block attacks
];
```

## 14: How do you add a rule to the rules array?

Each rule is a function call that returns a rule object, and you list the calls in the `rules` array. The rules all run on each request, and the decision is the combined result. Order in the array does not change the result, but keep the list short so you can read it at a glance.

```js
import arcjet, { detectBot, shield, tokenBucket } from "@arcjet/next";

const aj = arcjet({
  key: process.env.ARCJET_KEY,
  characteristics: ["userId"],
  rules: [
    shield({ mode: "LIVE" }),
    detectBot({ mode: "LIVE", allow: ["CATEGORY:SEARCH_ENGINE"] }),
    tokenBucket({ mode: "LIVE", refillRate: 10, interval: "1m", capacity: 20 }),
  ],
});
```

## 15: What does the shield rule protect against?

`shield()` is Arcjet's web application firewall. It looks for common web attacks, including SQL injection and cross-site scripting, and the Arcjet docs say it covers the OWASP Top 10 categories. You only pass `mode` to it. Use `shield()` on every public route, because it does not need any per-route configuration.

## 16: What does detectBot() do in its simplest form?

`detectBot()` identifies automated clients and blocks them. With an empty `allow` list, every detected bot is blocked. Set `mode` to `"DRY_RUN"` first if you want to see what would be blocked without affecting real users.

```js
detectBot({ mode: "LIVE", allow: [] });
```

## 17: What is the allow list in detectBot()?

The `allow` list names the bots you want to let through, either as a category such as `CATEGORY:SEARCH_ENGINE` or as a specific bot name. Once you set `allow`, every other detected bot is denied. The `deny` option is the opposite style, and each rule takes one or the other, not both.

## 18: What are the bot categories?

Categories are written with a `CATEGORY:` prefix. The current list includes `ACADEMIC`, `ADVERTISING`, `AI`, `AI_AGENT`, `ARCHIVE`, `FEEDFETCHER`, `GOOGLE`, `MONITOR`, `OPTIMIZER`, `PREVIEW`, `SEARCH_ENGINE`, `SLACK`, `SOCIAL`, `TOOL`, `UNKNOWN`, `VERCEL` and `WEBHOOK`, among others. Check the bot list page on the Arcjet site before you rely on a category name, because the list changes over time.

## 19: What is the tokenBucket rule, and what are its main options?

`tokenBucket()` is a rate limit that starts with a full bucket of tokens. Each request removes tokens from the bucket, and the bucket refills at a steady rate. Its main options are `capacity` (the maximum tokens the bucket holds), `refillRate` (how many tokens come back each interval) and `interval` (the length of that refill period, such as `"1h"` or `60`).

```js
tokenBucket({
  mode: "LIVE",
  refillRate: 2000,
  interval: "1h",
  capacity: 5000,
});
```

## 20: What is the fixedWindow rule, and what options does it use?

`fixedWindow()` counts requests in a fixed time window, and blocks clients once they reach the limit until the window resets. The option names are `window` (the window length, such as `"60s"`) and `max` (the number of requests allowed in each window). It is easy to reason about, but a client can send the full limit at the end of one window and again at the start of the next.

```js
fixedWindow({ mode: "LIVE", window: "60s", max: 100 });
```

## 21: What is the slidingWindow rule, and what options does it use?

`slidingWindow()` counts requests over a window that moves with time, so it weighs the previous interval when it decides. Its option names are `interval` and `max`. It avoids the burst at window boundaries that a fixed window allows, at the cost of a slightly harder-to-predict limit.

```js
slidingWindow({ mode: "LIVE", interval: "60s", max: 100 });
```

## 22: How does Arcjet track clients by default?

By default, Arcjet tracks requests by the client IP address, which is the `ip.src` characteristic. That works for anonymous endpoints, but many users share one IP through a corporate network or mobile carrier. For logged-in areas, track by a stable user identifier instead.

## 23: What is the characteristics option?

`characteristics` tells Arcjet which values to group requests by when it counts them. You declare the names in `arcjet()` or in a rule, and then pass the matching values to `protect()`. For example, `characteristics: ["userId"]` lets you enforce a limit per user rather than per IP address.

```js
const aj = arcjet({
  key: process.env.ARCJET_KEY,
  characteristics: ["userId"],
  rules: [fixedWindow({ mode: "LIVE", window: "60s", max: 30 })],
});

const decision = await aj.protect(request, { userId: "user-123" });
```

## 24: What is validateEmail used for?

`validateEmail()` checks an email address and can deny addresses that are disposable, invalid, have no MX records or have no Gravatar. It is useful on signup and contact forms where fake addresses are common. You pass the address to `protect()` with the `email` key, and check `decision.reason.isEmail()` on denial.

```js
const aj = arcjet({
  key: process.env.ARCJET_KEY,
  rules: [
    validateEmail({
      mode: "LIVE",
      deny: ["DISPOSABLE", "INVALID", "NO_MX_RECORDS"],
    }),
  ],
});

const decision = await aj.protect(request, { email: "person@example.com" });
```

## 25: What is the sensitiveInfo rule used for?

`sensitiveInfo()` detects personal data in text you pass to `protect()`, such as email addresses, phone numbers, credit card numbers and government IDs. You pass the text in `sensitiveInfoValue`, and you choose the types to block with `deny`. Pair it with a backend such as `rampart()` so detection runs on the server without sending the text to a third party.

## 26: What is a filter rule?

`filter()` blocks or allows requests based on expressions that test request properties such as the IP address, headers, path and method. You write each expression as a string, using a syntax similar to Wireshark display filters. Use `deny` to list expressions that should be blocked, or `allow` to list the only expressions that should get through.

```js
import arcjet, { filter } from "@arcjet/next";

const aj = arcjet({
  key: process.env.ARCJET_KEY,
  rules: [
    filter({
      mode: "LIVE",
      deny: ['http.request.uri.path contains "/admin"'],
    }),
  ],
});
```

## 27: What does decision.ip give you?

`decision.ip` holds IP analysis for the request, and it has helper methods such as `isVpn()`, `isProxy()`, `isTor()` and `isHosting()`. It also exposes details such as `country`, `city` and `asn`. Use these helpers when you want a policy that depends on the type of network the client is using, rather than just the address.

```js
const decision = await aj.protect(request);
console.log(decision.ip.country, decision.ip.city, decision.ip.asn);
```

## 28: What does a decision id look like?

Each decision has an `id` that identifies the request in Arcjet's logs. Cloud decisions use an id that starts with `req_`, and decisions made by the local analysis use an id that starts with `lreq_`. Log the id with your own request id so you can match a user complaint to the exact decision.

## 29: What is the withRule method?

`withRule()` returns a new Arcjet client that has your base rules plus the extra rules you pass. The original client is not changed. Use it when one route needs a stricter bot rule or a separate rate limit on top of the shared rules.

```js
import aj from "@/lib/arcjet";
import { detectBot } from "@arcjet/next";

const routeAj = aj.withRule(detectBot({ mode: "LIVE", allow: [] }));

export async function POST(request) {
  const decision = await routeAj.protect(request);
  // ...
}
```

## 30: Why should you create one Arcjet client and reuse it?

The SDK caches configuration and decisions inside the client, so a new client per request throws that work away. Put the client in one module such as `lib/arcjet.js` and import it everywhere. Routes that need extra rules can derive a client with `withRule()` instead of building a new one.

## 31: Which request object should you pass to protect() in a Next.js route handler?

Pass the `Request` object that the route handler receives as its first argument. In a server action, which has no request argument, call `request()` from `@arcjet/next` to get one (see the question on server actions later in this file). Do not pass a parsed body or a plain object, because the SDK reads the headers and the URL from the request itself.

## 32: What does request() from @arcjet/next do?

`request()` returns the current request for code that runs outside a route handler, such as a server component or a server action. It is an async function, so you call it with `await`. You then pass the result to `protect()` in the usual way.

```js
import arcjet, { request, shield } from "@arcjet/next";

const aj = arcjet({
  key: process.env.ARCJET_KEY,
  rules: [shield({ mode: "LIVE" })],
});

export async function saveNote(formData) {
  "use server";
  const req = await request();
  const decision = await aj.protect(req);
  if (decision.isDenied()) {
    throw new Error("Forbidden");
  }
  // ...
}
```

## 33: What does the Node.js SDK look like?

`@arcjet/node` exposes the same `arcjet()` function and the same rule builders, but it takes Node's request object (`IncomingMessage`) instead of the Fetch API `Request`. The decision methods are the same. Use it in an Express or plain `node:http` server, and use `@arcjet/next` in a Next.js app.

```js
import http from "node:http";
import arcjet, { shield } from "@arcjet/node";

const aj = arcjet({
  key: process.env.ARCJET_KEY,
  rules: [shield({ mode: "LIVE" })],
});

http
  .createServer(async (req, res) => {
    const decision = await aj.protect(req);
    if (decision.isDenied()) {
      res.writeHead(403).end("Forbidden");
      return;
    }
    res.end("ok");
  })
  .listen(3000);
```

## 34: What does isSpoofedBot mean?

`isSpoofedBot()` comes from `@arcjet/inspect`, and you call it on each entry in `decision.results`. A request that claims to be a well-known crawler, such as Googlebot, is checked against the IP ranges and reverse DNS for that crawler. If the checks show that the request did not come from the crawler's operator, the result is labeled as spoofed.

```js
import { isSpoofedBot } from "@arcjet/inspect";

if (decision.results.some(isSpoofedBot)) {
  return Response.json({ error: "Forbidden" }, { status: 403 });
}
```

## 35: What is ARCJET_ENV for?

The Next.js quick start tells you to set `ARCJET_ENV=development` in `.env.local` while you develop locally. It tells the SDK that it is running in a development environment. Do not set it in production, and keep your production secrets in the hosting provider's environment settings rather than in a local file.

## 36: What does the requested option in protect() do?

`requested` is a number that Arcjet uses with a token bucket rule. The value is how many tokens this request costs, which lets you charge a large AI request more than a small one. It must be a positive integer and cannot be larger than the bucket's `capacity`.

```js
const decision = await aj.protect(request, { userId, requested: 500 });
```

## 37: Does Arcjet need a network connection?

Yes, for the decisions that depend on Arcjet's cloud service, such as bot identification, IP analysis and the Shield rules. The SDK also runs some analysis locally inside your process, and decisions from that local path have ids that start with `lreq_`. Plan for the case where the cloud call cannot finish, because the decision then comes back as an `ERROR` (see the fail-open questions later in this file).

## 38: What is the difference between a denied and an errored decision?

A denied decision means Arcjet ran the rules and at least one of them blocked the request. An errored decision means the SDK could not finish the check, for example because the network call timed out. Your code should treat the two cases differently: block on a denial, and decide on purpose what to do on an error.

```js
if (decision.isErrored()) {
  console.error("Arcjet error", decision.reason.message);
  // Choose: allow the request (fail open) or return 503 (fail closed).
}
```

## 39: What does decision.ttl mean?

`ttl` is the number of seconds for which a decision remains valid. The SDK caches a `DENY` decision for that length, so repeated requests from the same client can be refused locally without another network call. Keep this in mind when you change a rule, because the cached result may still apply for a short time.

## 40: What is a rule result, and how does it differ from the decision?

The decision is the overall outcome for the request. `decision.results` is an array with one result per rule, and each result has its own `id`, `state`, `conclusion` and `reason`. A request can have several results, for example a bot rule that allowed it and a rate limit that denied it, so the decision alone does not tell you which rule was responsible.

## 41: Which runtime does @arcjet/next need?

The SDK is ESM only, so your project must use ES modules and not CommonJS. The Next.js quick start supports Next.js 15 and 16. Route handlers use the Node.js runtime by default, and that is the safest choice. Some features, such as the on-device Rampart PII detector, need the Node.js runtime, so do not move those routes to the Edge runtime without checking the docs.

## 42: What is a verified bot?

A verified bot is a request that claims to be a known crawler and passes the IP and reverse DNS checks for that crawler. `isVerifiedBot()` from `@arcjet/inspect` returns true for these results. Verification is not always possible, because Arcjet needs enough IP data for the specific crawler, so treat a missing verification as unknown rather than as spoofed.

## 43: What is Nosecone?

Nosecone is a companion feature of Arcjet for setting security headers, such as `Content-Security-Policy`. It is separate from the `protect()` checks, so it does not change any decision. The Next.js README lists it as a feature, so check the Nosecone quick start in the Arcjet docs for the exact setup steps for your framework.

## 44: What do the rule result states mean?

Each result has a `state` that says how the rule ran. `RUN` means the rule was evaluated and counted for the decision. `DRY_RUN` means the rule was evaluated in `DRY_RUN` mode, so it logged the outcome without blocking. `NOT_RUN` means the rule was skipped, and `CACHED` means the result came from a previously cached decision.

## 45: How do you find out which rule denied a request?

Loop through `decision.results` and look for a result whose `conclusion` is `DENY`. Each result also has a `reason` that you can inspect. Log the rule id and the reason so that support can see the exact rule that blocked a request.

```js
const denied = decision.results.filter((r) => r.conclusion === "DENY");
console.log(denied.map((r) => ({ id: r.id, reason: r.reason })));
```

## 46: Which conclusion values can a decision have?

The `conclusion` of a decision is one of `ALLOW`, `DENY`, `CHALLENGE` or `ERROR`. `ALLOW` means the request can continue, `DENY` means at least one rule blocked it, and `CHALLENGE` means the client should prove it is a human. `ERROR` means the SDK could not complete the check. Handle all four in your code, even if you only expect two of them.

## 47: What does isMissingUserAgent check?

`isMissingUserAgent()` from `@arcjet/inspect` returns true when a request arrives with no `User-Agent` header. Many scripts and simple bots omit that header, so it is a useful signal, but real clients can also omit it. Use it as one input to a policy rather than as the only reason to block.

## 48: How do you use the isAiAgent helper?

`isAiAgent()` from `@arcjet/inspect` tells you whether a bot result is an AI agent that fetches a page on behalf of a person. Use it when you want to let AI agents read your content while you block crawlers that collect training data. Check the bot category list, because `CATEGORY:AI_AGENT` is the narrower category and is what you should allow.

## 49: How do you turn Arcjet on only in production?

Build the rules array based on an environment check, and return a pass-through client in other environments. This keeps local development and tests free of cloud calls. Be careful that the production check uses a real environment variable that is set on your host, because a wrong check can silently turn protection off.

```js
import arcjet, { shield } from "@arcjet/next";

const isProd = process.env.NODE_ENV === "production";

export default arcjet({
  key: process.env.ARCJET_KEY,
  rules: isProd ? [shield({ mode: "LIVE" })] : [shield({ mode: "DRY_RUN" })],
});
```

## 50: What is the difference between Arcjet and a CDN?

A CDN caches and delivers content from locations close to the user, and some CDNs also provide basic DDoS and firewall features. Arcjet runs inside your application and decides, per request, based on identity, user and request data that only your code knows. The two work well together: the CDN absorbs volume, and Arcjet applies application-aware rules.

# Moderate Questions (51-100)

## 51: How does a token bucket behave under a burst?

A token bucket lets a client spend its full `capacity` at once, so a short burst succeeds even if the average rate is low. After the burst, the bucket refills at `refillRate` per `interval`, and the client slows down to that sustained rate. The trade-off is that one large burst can leave a client blocked for a long time while the bucket refills.

## 52: How can a fixed window allow a burst at the edge of two windows?

With a fixed window of 60 seconds and a limit of 100, a client can send 100 requests at second 59 and another 100 at second 61. That is 200 requests in about two seconds, even though the rule says 100 per minute. A sliding window or a token bucket smooths that out, so pick one of those when stampedes matter.

## 53: How does a sliding window reduce boundary bursts, and what does it cost?

A sliding window counts requests over the last `interval` seconds, weighted against the previous window, so the edge burst is spread out. It costs a little more to compute, and the limit is less exact to explain to users. It is a good default for public APIs where you want steady traffic.

## 54: How do you choose between token bucket, fixed window and sliding window?

Use a token bucket when you want to allow bursts but cap the long-run rate, such as an API that charges credits. Use a fixed window when you need a simple, exact count for each period and can accept the edge burst. Use a sliding window when you want a steady limit without the edge burst, such as a public search endpoint.

## 55: How do you model AI token budgets with tokenBucket and requested?

Set `capacity` to the largest budget a user may spend at once, and `refillRate` and `interval` to the rate at which the budget comes back. Pass an estimate of the tokens a request will use as `requested` on each `protect()` call. Estimate before you call the model, and count the input tokens and the expected output tokens when you can.

```js
const aj = arcjet({
  key: process.env.ARCJET_KEY,
  characteristics: ["userId"],
  rules: [
    tokenBucket({
      mode: "LIVE",
      refillRate: 2000,
      interval: "1h",
      capacity: 5000,
    }),
  ],
});

const decision = await aj.protect(request, {
  userId,
  requested: estimatedTokens,
});
```

## 56: What happens when requested is larger than capacity?

The `requested` value must be at most the bucket's `capacity`. A value that is larger than that cannot be paid for by any full bucket, so you should clamp it or reject the request before you call `protect()`. Clamp the estimate and return a clear error to the user when a single request is too large.

## 57: How do you rate limit per user after sign-in?

Declare `characteristics: ["userId"]` on the client, and pass the signed-in user's id as `userId` in each `protect()` call. Read the id from your server-side session, not from a request header or a body field the client controls. Without that check, a client can send any user id and spend someone else's budget.

## 58: How do you rate limit an API by API key?

Declare a characteristic such as `apiKeyId` and pass the id of the key that the request used. Look up the key on the server first, and pass its stable id rather than the secret itself, so the secret never reaches the decision service. Keys that belong to the same customer can share a limit by passing the customer id instead.

## 59: How do you combine an IP limit and a user limit on one route?

Give the route two rate limit rules, one that uses the default IP tracking and one that uses a user characteristic. Use `withRule()` on the shared client to add the second one for that route only. The IP limit stops one address from flooding a login route, and the user limit stops one account from abusing a paid feature.

```js
const routeAj = aj.withRule(
  fixedWindow({ mode: "LIVE", window: "60s", max: 20 }),
);
```

## 60: How do you choose refillRate and capacity for a login endpoint?

Start from the number of attempts a real user needs in a short session, such as 5 failed attempts. Set `capacity` to that burst and `refillRate` so that a locked-out user recovers after a few minutes. Watch the dry run logs for a week, because the right numbers depend on how often your real users mistype their passwords.

## 61: How do you protect an expensive search endpoint?

Combine a bot rule that blocks scrapers with a sliding window limit that caps requests per user or per IP. Put the bot rule and the limit on the search route with `withRule()`, not on every route, so cheap pages stay fast. Measure the cost of a search before you pick the limit, because a slow query needs a tighter budget than a cached lookup.

## 62: How do you allow search engines but block scrapers?

Use an allow list that contains the search engine category, and leave everything else out. Any other detected bot is then denied.

```js
detectBot({
  mode: "LIVE",
  allow: ["CATEGORY:SEARCH_ENGINE"],
});
```

## 63: How do you allow AI agents but block AI crawlers?

Allow `CATEGORY:AI_AGENT` instead of denying `CATEGORY:AI`. Denying the whole `AI` category also blocks agents, because `AI_AGENT` is a subset of it. Check your logs in `DRY_RUN` first, since the category names come from Arcjet's bot list and can change.

```js
detectBot({
  mode: "LIVE",
  allow: ["CATEGORY:AI_AGENT", "CATEGORY:SEARCH_ENGINE"],
});
```

## 64: What does an empty allow list mean in detectBot?

An empty `allow` list blocks every detected bot. It is the strictest setting, and it is the right choice for a route that should only serve human browsers, such as a login form. Be aware that some real tools, such as uptime monitors and link preview crawlers, will also be blocked.

## 65: Why would you include UNKNOWN_BOT in an allow list?

Arcjet can detect a bot without identifying which one it is. When an allow list is set, those unidentified bots are blocked by default. Add `UNKNOWN_BOT` only if you have decided that unidentified automation is acceptable for that route, because it is a broad category.

## 66: How do you allow uptime monitors and link preview bots?

Add the `MONITOR` and `PREVIEW` categories to the allow list. Uptime checks and link unfurling then work, but other bots stay blocked. Keep these categories on public pages, since a blocked preview bot means links shared in chat apps show no title or image.

```js
detectBot({
  mode: "LIVE",
  allow: ["CATEGORY:SEARCH_ENGINE", "CATEGORY:MONITOR", "CATEGORY:PREVIEW"],
});
```

## 67: How do you use a specific bot name in an allow list?

Pass the bot's name rather than its category. The Arcjet bot list page gives the exact identifiers, such as `OPENAI_CRAWLER_SEARCH`, and you can mix names and categories in one array. Use a specific name when you want to allow one service without allowing its whole category.

```js
detectBot({
  mode: "LIVE",
  allow: ["CATEGORY:SEARCH_ENGINE", "OPENAI_CRAWLER_SEARCH"],
});
```

## 68: How do you check for spoofed bots on a route?

After `protect()`, run `isSpoofedBot` from `@arcjet/inspect` across `decision.results`, and deny the request if any result returns true. This catches a request that copies Googlebot's user agent but comes from an unrelated network. Verification is not always possible, so an unknown result should not be treated as spoofed.

```js
import { isSpoofedBot } from "@arcjet/inspect";

if (decision.results.some(isSpoofedBot)) {
  return Response.json({ error: "Forbidden" }, { status: 403 });
}
```

## 69: How do you protect a signup form with Arcjet?

Combine three rules on the signup route: a bot rule that blocks automated sign-ups, a rate limit per IP address, and `validateEmail()` for the address. Run `protect()` once in the route handler, passing the email in the same call. Return the same generic error for each denial, so attackers cannot tell which check caught them.

```js
import arcjet, { detectBot, fixedWindow, validateEmail } from "@arcjet/next";

const aj = arcjet({
  key: process.env.ARCJET_KEY,
  rules: [
    detectBot({ mode: "LIVE", allow: [] }),
    fixedWindow({ mode: "LIVE", window: "10m", max: 5 }),
    validateEmail({ mode: "LIVE", deny: ["DISPOSABLE", "INVALID"] }),
  ],
});

export async function POST(request) {
  const { email } = await request.json();
  const decision = await aj.protect(request, { email });
  if (decision.isDenied()) {
    return Response.json(
      { error: "Could not create account" },
      { status: 400 },
    );
  }
  // Create the account...
  return Response.json({ ok: true });
}
```

## 70: How do you combine validateEmail and rate limiting on a signup route?

Keep them as separate rules in one client, and let one `protect()` call evaluate both. Then check `decision.reason` to choose the response, so a rate limit returns 429 and a bad address returns 400. Keeping one call per request avoids paying for two checks on the same signup.

## 71: How do you block disposable email addresses?

Add `DISPOSABLE` to the `deny` list of `validateEmail()`. It is one of the email types that Arcjet can detect, along with `INVALID`, `NO_MX_RECORDS`, `NO_GRAVATAR` and `FREE`. Choose the list based on your product, because blocking `FREE` would also block most personal Gmail addresses.

## 72: How do you block a country with the filter rule?

Use an `allow` list with a country expression, so only the listed countries get through. The `ip.src.country` field holds the two-letter country code of the client address.

```js
filter({
  mode: "LIVE",
  allow: ['ip.src.country == "US"'],
});
```

## 73: How do you block VPN, proxy and Tor traffic?

Put the `ip.src.vpn`, `ip.src.proxy` and `ip.src.tor` fields in the `deny` list of a `filter()` rule. Use this for fraud-sensitive actions, such as a first purchase, and not for general pages, because many people legitimately use VPNs. Use `decision.ip` helpers in your own code when you want a softer policy, such as a step-up check rather than a block.

```js
filter({
  mode: "LIVE",
  deny: ["ip.src.vpn", "ip.src.proxy", "ip.src.tor"],
});
```

## 74: How do you use decision.ip.isHosting() in a policy?

`isHosting()` returns true when the client address belongs to a cloud or hosting provider. Scripts often run from servers, so a form that should only be filled in by people can reject these requests. Real users on a corporate VPN or on a hosted desktop can also match, so you may want a review step rather than a hard block.

```js
const decision = await aj.protect(request);
if (decision.ip.isHosting()) {
  return Response.json(
    { error: "Please try again from another network" },
    { status: 403 },
  );
}
```

## 75: How does Arcjet find the client IP address?

Arcjet reads the address that the request came from, and it looks at forwarding headers such as `X-Forwarded-For` when a proxy sits in front of your app. It only trusts those headers for the proxies you declare. If your app is behind a load balancer, you must configure `proxies` so that the rate limits and IP rules apply to the real client, not to the load balancer.

## 76: Should you call protect() in middleware or in a route handler?

Call `protect()` in the route handler. Middleware runs before the route is matched, so it does not know which route rules to apply or how to shape the response, and that makes route-specific rules awkward. The Arcjet best practices say to call `protect()` in handlers and keep middleware for coarse tasks such as redirects. In Next.js 16 the middleware file is called `proxy.ts` (the old `middleware.ts` name is deprecated), but the same advice applies.

## 77: Why should protect() run only once per request?

Each call sends a decision request, counts against your limits and may consume a rate limit token. Calling it in both middleware and a handler doubles that work, and it can make the same request count twice against a limit. Pick one place, usually the handler, and use the same call for every check on that request.

## 78: How do you protect a form that posts to a server action?

Call `request()` from `@arcjet/next` inside the action, then pass the result to `protect()`. Throw an error or return a result object when the decision is denied, so the form can show a message. The Arcjet docs note that sensitive-information detection is not supported in server actions, so use a route handler for those checks.

```js
"use server";

import { request } from "@arcjet/next";
import aj from "@/lib/arcjet";

export async function submitComment(formData) {
  const req = await request();
  const decision = await aj.protect(req, { email: formData.get("email") });
  if (decision.isDenied()) {
    return { ok: false, error: "Request blocked" };
  }
  // Save the comment...
  return { ok: true };
}
```

## 79: How do you deploy an Arcjet-protected Next.js app on Vercel?

Add `ARCJET_KEY` to the project's environment variables in the Vercel dashboard or with the Vercel CLI, and set it for production and preview. Deploy as usual, because Arcjet needs no build step beyond installing the package. Check that the key is not exposed to the browser, and that the routes you protect run on the Node.js runtime.

## 80: Which runtime should a protected Vercel route use?

Keep protected route handlers on the default Node.js runtime, since that is the runtime the Next.js SDK and its Rampart backend are tested against. Edge runtime routes may run quickly, but any rule that needs native libraries, such as Rampart, will fail there. If you move a route to the Edge runtime, test every rule on that route first.

## 81: How do you configure proxies when the app sits behind a load balancer?

Pass the addresses of the proxies you trust in the `proxies` option, so Arcjet can read the real client IP from the forwarding headers. The option accepts plain IP strings or service helpers such as `cloudflare`. Only list proxies that you control or that are published by a provider you trust, because a wrong entry lets a client fake its address.

```js
const aj = arcjet({
  key: process.env.ARCJET_KEY,
  proxies: ["100.100.100.100"],
  rules: [fixedWindow({ mode: "LIVE", window: "60s", max: 100 })],
});
```

## 82: What does the Cloudflare proxy helper do?

The `@arcjet/ip` package exports a `cloudflare` helper that stands in for a list of Cloudflare's proxy ranges. You pass it in the `proxies` array, so Arcjet trusts the forwarding headers that come from Cloudflare and not from other clients. Check the helper's current name and behavior in the package README, because the list of ranges is updated over time.

## 83: How do you add sensitive information detection to a Next.js route?

Install `@arcjet/sensitive-info-rampart`, configure the `sensitiveInfo()` rule with `backend: rampart()`, and pass the text in `sensitiveInfoValue`. Deny the entity types you never want in your data, such as `CREDIT_CARD_NUMBER`. Return a 400 response on a denial, with a message that tells the user which content to remove.

```js
import arcjet, { sensitiveInfo } from "@arcjet/next";
import { rampart } from "@arcjet/sensitive-info-rampart";

const aj = arcjet({
  key: process.env.ARCJET_KEY,
  rules: [
    sensitiveInfo({
      mode: "LIVE",
      deny: ["CREDIT_CARD_NUMBER", "EMAIL", "PHONE_NUMBER"],
      backend: rampart(),
    }),
  ],
});
```

## 84: Why does Rampart need serverExternalPackages in next.config?

Rampart loads a native ONNX runtime and a Hugging Face transformers package. Next.js tries to bundle packages it can see, and native binaries do not bundle cleanly, so you list the packages in `serverExternalPackages` to load them at runtime instead. The Arcjet README lists `@arcjet/sensitive-info-rampart`, `@huggingface/transformers` and `onnxruntime-node`.

```js
// next.config.mjs
const nextConfig = {
  serverExternalPackages: [
    "@arcjet/sensitive-info-rampart",
    "@huggingface/transformers",
    "onnxruntime-node",
  ],
};

export default nextConfig;
```

## 85: How do you handle a prompt injection denial?

Check `decision.isDenied()` and then `decision.reason.isPromptInjection()`, and return a 400 response that asks the user to rephrase. Do not reveal which phrase triggered the check, since that helps attackers tune their input. Log the decision id so you can review false positives later.

```js
if (decision.isDenied() && decision.reason.isPromptInjection()) {
  return Response.json(
    { error: "Please rephrase your message" },
    { status: 400 },
  );
}
```

## 86: How do you run detectPromptInjection against a chat message?

Create the rule with `detectPromptInjection({ mode: "LIVE" })` and pass the text to check in the `detectPromptInjectionMessage` option of `protect()`. Pass only the message the user just sent, unless you deliberately want to scan the whole history. Treat it as one layer of defense, because no detector catches every injection.

```js
const decision = await aj.protect(request, {
  detectPromptInjectionMessage: message,
});
```

## 87: How do you log Arcjet decisions for later analysis?

Write a structured log line with the decision id, the conclusion, the reason and the rule results. Keep the log free of raw personal data, because the request itself may contain names and emails. A short log entry is enough to answer a support ticket, and it keeps the storage cost low.

```js
console.log(
  JSON.stringify({
    arcjetId: decision.id,
    conclusion: decision.conclusion,
    path: new URL(request.url).pathname,
  }),
);
```

## 88: What should you do when a decision comes back as ERROR?

Check `decision.isErrored()`, log `decision.reason.message`, and choose a response on purpose. The Arcjet docs show the common pattern of logging the error and letting the request continue, which is fail open. For a route that handles payments or account recovery, return a temporary error instead, which is fail closed.

## 89: How do you decide between fail open and fail closed for a route?

Ask what happens if Arcjet is unreachable and an attacker gets through. On a public article page, fail open is fine because the damage is small. On a password reset or a payment route, a bypassed check can cost money or accounts, so fail closed with a 503 and a retry message. Write the choice in the route code as a comment so reviewers see it.

## 90: How much latency does Arcjet add to a request?

Each `protect()` call waits for a decision from the cloud, so every protected request pays a network round trip. Local checks are quicker, but they still add time. Keep the number of protected calls low, cache nothing you do not need to, and measure the added time at the 95th percentile in your own environment before you assume it is small.

## 91: How do you test a route that is protected by Arcjet?

Run the route with `ARCJET_ENV` set to development and the rules in `DRY_RUN` mode, then send requests with a normal browser user agent and with a curl user agent. Check the status codes and the logged decisions. Add an automated test that calls the route and asserts on the response, so a rule change that breaks a normal user gets noticed before deploy.

## 92: How do you unit test decision handling without calling the cloud?

Wrap the decision logic in a small function that takes a decision-like object and returns a response. In tests, pass a plain object that has `isDenied`, `isErrored` and `reason` methods. That tests your mapping from reasons to status codes without making any network call.

```js
export function toResponse(decision) {
  if (decision.isDenied() && decision.reason.isRateLimit()) {
    return Response.json({ error: "Too many requests" }, { status: 429 });
  }
  return null;
}
```

## 93: How do you run a DRY_RUN rollout?

Turn each new rule on in `DRY_RUN` mode, watch the logs for a few days, and count how many real users would have been blocked. Check the results in `decision.results`, where the state of a dry run rule is `DRY_RUN`. Once the false positive count is acceptable, switch the rule to `LIVE` in a single small change, so you can roll it back easily.

## 94: How do you compare DRY_RUN results before switching to LIVE?

Log each dry run result with the rule id and the conclusion, then group the entries by route and user agent. Look for legitimate customers, such as your own mobile app or a payment webhook, in the blocked group. Fix those with an allow list or a changed rule before you enable `LIVE`.

## 95: How do you use shield with other rules in the same client?

Add `shield()` to the base rules in the shared client, and add route-specific rules with `withRule()`. Shield runs on every request that passes through the client, so keep it on the shared client and not on one route. Set it to `DRY_RUN` first if your application accepts input that looks like SQL or HTML, such as a code editor.

## 96: How does the filter rule expression language work?

Each expression is a string made of fields, functions and operators. Fields include `http.request.uri.path`, `http.request.method`, `http.request.headers["user-agent"]` and `ip.src`, and functions such as `lower()` and `len()` can wrap them. Operators include `eq`, `ne`, `contains`, `matches` and the boolean `and`, `or` and `not`. Check the filter reference page for the full list of functions and operators before you write complex expressions.

```js
filter({
  mode: "LIVE",
  deny: ['ip.src.vpn and http.request.uri.path contains "/checkout"'],
});
```

## 97: How do you give a paying customer a higher limit?

Build a separate client or a `withRule()` extension with the higher limit for the plan, and choose it per request based on the user's plan. Read the plan from your server-side session. Keep the same `characteristics` so the counts still track the user, and avoid creating a new client per request.

```js
const plans = {
  free: aj.withRule(fixedWindow({ mode: "LIVE", window: "60s", max: 20 })),
  pro: aj.withRule(fixedWindow({ mode: "LIVE", window: "60s", max: 200 })),
};

const decision = await plans[user.plan].protect(request, { userId: user.id });
```

## 98: What happens if ARCJET_KEY is missing or wrong at startup?

A missing key or a wrong key shows up as errors on every `protect()` call, and your decisions come back as `ERROR`. Check the variable when the app starts, and fail fast with a clear message in production. A silent fail open after a bad deploy means your protection is off without anyone noticing.

```js
if (!process.env.ARCJET_KEY) {
  throw new Error("ARCJET_KEY is not set");
}
```

## 99: How do you combine Arcjet with other Next.js security headers?

Set your security headers in `next.config.mjs` or in a headers function, and use Arcjet for the request checks. The two do different jobs: headers tell the browser how to handle content, and Arcjet decides whether the request should reach your code at all. Nosecone is Arcjet's own option for headers, so check its docs if you want one configuration for both.

## 100: How do you decide between an Arcjet rule and your own application check?

Use Arcjet for signals that come from outside your app, such as bot identity, IP reputation, traffic volume and generic attack patterns. Use your own checks for business rules that only your app understands, such as whether a user owns a resource or has enough credit. Arcjet can slow a request and can fail, so keep authorization and business logic in your code, not in the rules.

# Advanced Questions (101-150)

## 101: How do local analysis and the cloud decision API work together?

Some checks run inside your process with WebAssembly, so they need no network call, and their decisions carry ids that start with `lreq_`. Other checks, such as bot identity, IP intelligence and the cloud-side rules, need the Arcjet decision service and return ids that start with `req_`. The SDK merges the results into one decision. Design your error handling for the cloud path, because that is where latency and outages show up.

## 102: How do you use a decision id in incident response?

Store the decision id with the request log line and return it in a support header or error body for internal tools. When a user reports a blocked request, look up that id in the Arcjet dashboard to see which rule decided and why. Avoid showing the id to end users if it reveals rule names that attackers could use.

## 103: How does DENY caching with ttl interact with a rule change?

The SDK can reuse a `DENY` decision for `ttl` seconds, so a client blocked just before you loosen a rule may stay blocked for a short time. Plan for this in rollbacks. If a fix must apply right away, wait out the ttl, or change the characteristic value the rule keys on, so the cached decision no longer matches the request.

## 104: How do rate limit counters behave across serverless instances?

Counters are kept by the Arcjet service, not in memory in each instance, so every lambda or edge instance sees the same count for a given characteristic. That is the main reason Arcjet works on serverless hosts where in-memory limiters fail. The cost is a network call per decision, so you should measure that latency and not assume a local counter.

## 105: How do you size limits for a multi-region deployment?

Decide whether a limit is global or per region, because a per region limit lets a client send the full quota to each region. Size the global limit from your backend capacity, not from the sum of regional quotas. Start with a dry run in every region, then compare the counts, since traffic patterns can differ between regions.

## 106: How do you design an AI chat route with budgets, injection and PII checks?

Create one client with `characteristics: ["userId"]`, a token bucket for the budget, `detectBot()` with an empty allow list, `shield()`, `sensitiveInfo()` with Rampart and `detectPromptInjection()`. Estimate tokens before the model call and pass them as `requested`. All the rules run inside one `protect()` call, so put that call before any model request and make sure nothing reaches the model when the decision is denied.

```js
const decision = await aj.protect(request, {
  userId,
  requested: estimate,
  sensitiveInfoValue: lastMessage,
  detectPromptInjectionMessage: lastMessage,
});

if (decision.isDenied()) {
  if (decision.reason.isRateLimit())
    return new Response("Budget exceeded", { status: 429 });
  return new Response("Request blocked", { status: 400 });
}
```

## 107: How do you prevent credential stuffing on a login endpoint?

Combine a per IP rate limit with a per account limit keyed on the username or email, plus a bot rule that blocks scripted clients. Credential stuffing spreads attempts across many IPs, so the per account limit is the one that matters most. Return the same error for a wrong password and a locked account, so the response does not confirm which accounts exist.

## 108: How do you defend a password reset endpoint against account enumeration?

Return the same response whether or not the email exists, and run the rate limit and email validation before any database lookup. Rate limit per IP and per target address, so an attacker cannot probe many addresses from one place. Keep the timing of the response similar in both cases, because a fast "not found" reply can leak the answer.

## 109: How do you keep a webhook endpoint from being blocked by Arcjet?

Webhook senders are usually bots, so a strict `detectBot()` rule would reject real events. Allow the sender's bot name or category, or leave bot rules off that route and verify the provider's signature in code instead. Keep rate limits generous for webhooks, and return a 2xx response to acknowledge events you have accepted.

## 110: How do you design rules for an API used by both browsers and mobile apps?

Browsers send a normal user agent and cookies, while a mobile app may send a custom user agent and an API token. Track the mobile app by its token id with `characteristics`, and apply the bot rule only to browser routes, with a separate client for the mobile API. This stops a mobile release from being blocked by a bot rule that was written for web traffic.

## 111: What are the trade-offs of IP-based limits behind carrier-grade NAT?

Many mobile users can share one public address, so an IP limit can block a large group of real people after one abuser. Use a per user or per session limit on authenticated routes, and use IP limits on anonymous routes with generous numbers. Review your dry run data by network type before you tighten the IP limit.

## 112: How do you confirm that forwarding headers cannot be spoofed?

Only trust `X-Forwarded-For` from the proxies you control, and list those proxies in the `proxies` option. Test by sending a request with a fake forwarding header from outside your network, then check the IP in the decision. If the decision shows your attacker's address as the client, your proxy list is wrong or missing.

## 113: How does Arcjet compare with AWS WAF?

AWS WAF is a rule engine that sits in front of your load balancer, API Gateway or CloudFront, and it works on the request before your code runs. Arcjet runs inside your code and knows the user, the plan and the route, so it can rate limit per user and check email addresses. Many teams use both: AWS WAF for volume and known attack patterns, and Arcjet for application-level policy.

## 114: How does Arcjet compare with the Cloudflare WAF and rate limiting?

Cloudflare's rules run at the edge before traffic reaches your origin, which is efficient for volumetric attacks. Arcjet works at the application layer, so it can use identity from your session and request body. Choose Cloudflare for protection that must stop traffic before it reaches your servers, and Arcjet for policies that depend on your data.

## 115: How does Arcjet compare with Upstash Ratelimit?

`@upstash/ratelimit` is a library that stores its counters in a Redis database that you provide, and it gives you `fixedWindow`, `slidingWindow` and `tokenBucket` limiters. You call `limit(identifier)` and check the `success` field. Arcjet also runs the counters for you, but it adds bot detection, IP analysis, email validation and PII checks, so you do not need to build those yourself.

```js
import { Ratelimit } from "@upstash/ratelimit";
import { Redis } from "@upstash/redis";

const ratelimit = new Ratelimit({
  redis: Redis.fromEnv(),
  limiter: Ratelimit.slidingWindow(10, "10 s"),
});

const { success } = await ratelimit.limit(userId);
```

## 116: How would you migrate from Upstash Ratelimit to Arcjet?

Map each limiter to its Arcjet rule: `slidingWindow` to `slidingWindow`, `fixedWindow` to `fixedWindow`, and `tokenBucket` to `tokenBucket`. Use `characteristics` in place of the identifier you passed to `limit()`. Run both in parallel in `DRY_RUN` for a while, compare the denials, then remove the Redis limiter once Arcjet's numbers match.

## 117: When is express-rate-limit the better choice than Arcjet?

`express-rate-limit` is a middleware for one Express process, and it keeps counters in memory or in a store you configure. It is a good fit when the app runs on a single server, the data must stay inside your network, and you do not need bot or identity checks. Arcjet fits better once you run several instances or need the extra checks.

## 118: When should you still keep a WAF in front of Arcjet?

Keep a WAF when you need to stop volumetric attacks before they reach your servers, or when you must block traffic at the network edge for compliance reasons. A WAF also protects services that do not run Arcjet, such as static assets or internal APIs. Arcjet then handles the application decisions that only your code can make.

## 119: What are the privacy implications of sending IP and request metadata to Arcjet?

Each decision sends the client IP, headers and the values you pass, such as a user id or an email address. Check your privacy policy and your data processing agreement with the vendor, and avoid sending data that you do not need for a decision. Hash or pseudonymize user ids before you pass them, if your policy requires it.

## 120: How do you keep sensitive content out of your logs when you use sensitiveInfo?

Pass the text in `sensitiveInfoValue`, but never log that value or the raw request body. Log the decision id, the conclusion and the entity types that were detected, not the text. Local detection with Rampart keeps the content in your process, which reduces exposure, but your own logs still need to be clean.

## 121: How do you guard against prompt injection in tool outputs and retrieved content?

`detectPromptInjection()` checks the message you pass, so you can also pass retrieved documents, web pages and tool results before you feed them to the model. Treat untrusted content as data, keep system instructions separate, and limit what tools the model can call. A detector reduces risk but it does not replace these design choices.

## 122: How can clients bypass Arcjet, and what are the limits?

Clients can rotate IP addresses, use residential proxies, forge user agents and spread attempts across accounts. Arcjet makes this more expensive, but no detector stops a determined attacker on its own. Layer rules, add application checks such as CAPTCHA or step-up verification for high-risk actions, and watch the decision logs for changing patterns.

## 123: How far does Arcjet go as a DDoS defense?

Arcjet is not a network-layer DDoS service. Its rate limits and rules protect your application logic from abuse, but a flood of traffic can still saturate your server or your network before a request reaches the code. Put a CDN or a dedicated DDoS service in front of your app for volumetric attacks.

## 124: How do you detect distributed credential stuffing with characteristics?

Add a characteristic for the target account, such as a hashed username, and a separate per IP limit. A stuffing attack sends a few attempts to many accounts from many IPs, so neither limit trips alone. Watch the decision logs for many distinct accounts with failed logins, and add a stricter rule on the login route when that count rises.

## 125: How do you design a free tier with a burst allowance?

Use a token bucket with a `capacity` that covers a normal burst, such as 20 requests, and a `refillRate` that matches the monthly quota spread across the period. Charge expensive operations more tokens with `requested`. Track the remaining budget in your own database so the user can see it, rather than relying on the SDK to report it.

## 126: How do you protect a GraphQL endpoint with Arcjet?

Put one route in front of the GraphQL server and run `protect()` there, with a rate limit keyed on the user. A single GraphQL request can ask for a lot of data, so the request count alone is not enough. Measure the query cost in your server, and pass that cost as `requested` to a token bucket so expensive queries use more of the budget.

## 127: How do you protect a file upload route?

Limit uploads per user with a rate limit, and check the size and type in your own code before you store the file. Arcjet does not inspect the file's bytes for you, so use a virus scanner or a file type check on the server for anything that will be served to other users. Keep the upload route on the Node.js runtime, so the streams and the size checks work as expected.

## 128: How do you write a wrapper around protect() for consistent responses?

Write one function that calls `protect()`, maps denials to status codes, and returns either a response or `null`. Each route then calls the wrapper with its own rules and gets the same JSON shape and headers back. This keeps the mapping in one place, so a new reason is added once and every route handles it.

```js
export async function guard(aj, request, props) {
  const decision = await aj.protect(request, props);
  if (decision.isDenied()) {
    const status = decision.reason.isRateLimit() ? 429 : 403;
    return Response.json({ error: "Request blocked" }, { status });
  }
  return null;
}
```

## 129: How do you test bot rules against real bots safely?

Use `DRY_RUN` on a staging host and send requests with the user agents of the bots you care about, such as a search engine's crawler, from a machine you control. Read the bot identity in the results and check that the verification result is what you expected. Do not test with traffic that you do not own, because that can break a third party's service and may breach their terms.

## 130: How do you set a timeout for the Arcjet decision call?

The SDK sends the decision request through a remote client that has a timeout. The Arcjet docs describe a conservative default of 2000 ms, which is short enough to avoid a slow page and long enough for normal calls. Set a shorter timeout only after you measure your own latency, and decide in advance what happens when the call times out.

## 131: How do you measure Arcjet's effect on your metrics?

Count the decisions by conclusion and by reason, and record the time each `protect()` call takes. Dashboard the denial rate per route and watch for a sudden jump after a rule change. Compare the denial rate with the traffic volume, since a rise in denials can mean an attack or a broken client.

## 132: How do you protect a route that streams server-sent events?

Run `protect()` once before the stream starts, so the decision applies to the whole connection. Do not call it for every chunk, because each call adds a network round trip. Limit the number of open streams per user with a rate limit, so one user cannot hold many connections at once.

## 133: How do you protect a public API key lookup from enumeration?

Rate limit by IP address for anonymous lookups, and return the same response for valid and invalid keys with the same timing. Keep the lookup cheap, and avoid returning details that reveal whether a key exists. Watch the denial rate for this route, since a steady stream of failures from one network often means someone is probing.

## 134: How do you use Arcjet in a multi-tenant SaaS?

Use the tenant id as a characteristic for the limits that belong to a tenant, and the user id for limits on individuals. Check that the tenant id comes from your session or your database, never from the request body. Keep one shared client and attach tenant limits with `withRule()` or by building a small set of clients by plan.

## 135: How do you handle false positives from shield?

Start with the route in `DRY_RUN`, and log the rule results that would have blocked a real user. When a legitimate request contains text such as SQL keywords, for example in a code editor or a blog about security, consider moving that route to a separate client with `shield` in `DRY_RUN`. Record each change so reviewers can see why a route is treated differently.

## 136: How do you tune token bucket values from observed traffic?

Collect the token cost of real requests for a week, then find the 95th and 99th percentile of spending per user per hour. Set `capacity` a little above the 99th percentile so normal users never see a limit, and set `refillRate` to the sustained rate you want to allow. Recheck the numbers after a product change, because a new feature can change the cost of a request.

## 137: What is the blast radius of a bad rule in LIVE mode?

A bad rule in `LIVE` can block every user on the routes that it covers, so the impact is as wide as the rule's scope. Limit the blast radius by applying new rules to one route first, using `withRule()` on that route only. Keep a fast way to roll back, such as a config flag that removes the rule, and test it before you need it.

## 138: How do you combine Arcjet with an authorization layer?

Authorization decides what a known user may do, and Arcjet decides whether the request should be processed at all, based on traffic signals. Run the authentication check first, then the `protect()` call, and then the authorization check, so denied traffic never reaches your database. Never rely on Arcjet to enforce access rules, because rules depend on signals that an attacker can influence.

## 139: What is @arcjet/guard, and how does it differ from @arcjet/next?

`@arcjet/guard` protects actions that do not come from an HTTP request, such as AI agent tool calls, MCP server handlers and background jobs. `@arcjet/next` protects HTTP route handlers and server actions in Next.js. The Next.js README lists rate limiting, prompt injection and PII detection in both, but bot protection, Shield and IP analysis only in the request SDK.

## 140: How would you protect an MCP server endpoint served from a Next.js route?

Decide first whether the endpoint is an HTTP request that the Next.js SDK can handle, or a tool call that the guard package covers. Keep tool authorization in your own code, because a rule cannot know which user may call which tool. Log every tool call with its decision id, so an agent action can be traced later.

## 141: What should a review look like after a customer is blocked by mistake?

Start from the decision id in your logs, then read the rule result that denied the request. Check whether the rule is in `LIVE` mode on the route, what the characteristic value was, and whether the client was behind a proxy with the right IP. Fix the rule or add an allow entry, then record the change and tell the customer what was wrong.

## 142: How do you handle time-of-day limits?

Arcjet's rules use fixed numbers in the configuration, so a limit that changes during the day needs your own logic. Pick the rule set in your code based on the current time, and build one client per rule set at startup rather than per request. Test both settings in `DRY_RUN` before the change goes live.

## 143: How do you protect a checkout against card testing attacks?

Card testing sends many small payment attempts from many cards, often through bots and VPNs. Combine a bot rule, a rate limit per IP and per account, and a filter that blocks anonymized traffic on the payment route. Keep a manual review path for real customers who are blocked, because a strict rule on checkout costs sales.

## 144: How do you protect a public image or file download route from abuse?

Rate limit by IP address for anonymous downloads and by user for signed-in users. Use a bot rule that allows search engines and link previews, so your public images still show in search results and chat apps. Serve popular files through a CDN cache, so the origin only sees the requests that miss the cache.

## 145: How do you budget for a long streaming AI response?

Estimate the cost before the stream starts, using the input tokens and a maximum output limit, and pass that as `requested`. Record the actual output tokens in your own database when the stream ends, and use that history to decide how much budget the next request should reserve. Set a hard maximum on output length so the estimate is always an upper bound.

## 146: How do you keep Arcjet rules in version control and audit changes?

Define the clients and rules in code under `lib/`, and review changes to them in pull requests like any other code. Use `DRY_RUN` for every rule change before `LIVE`, and record why each threshold was chosen. Keep the key itself out of the repository, and rotate it if it leaks.

## 147: Scenario: signup traffic spikes on launch day. What do you do?

First check the decision logs to see whether the spike is real users, a marketing campaign or abuse. If it is abuse, tighten the per IP limit on signup and the bot rule, and use email validation to block disposable addresses. If it is real demand, loosen the limit that is too strict for a real user, and watch the denial rate after each change.

## 148: Scenario: a search engine says its crawler is blocked. What do you check?

Look at the decision for a request from that crawler and check whether its bot category is in the allow list. Check whether the request was flagged as spoofed, because a failed verification can block a genuine crawler when the IP data is incomplete. Add the search engine category to the allow list, then use the search engine's own testing tools to confirm access.

## 149: Scenario: a customer gets a 403 for a valid request. How do you debug it?

Ask for the time and the request path, then find the decision id in your logs. Read `decision.results` to see which rule denied the request and what its reason was. Check the IP details, the user agent and the characteristic value, and reproduce the request with the same headers in `DRY_RUN` to confirm the fix.

## 150: Scenario: review the design of a passwordless login endpoint.

Check that the endpoint has a per IP limit and a per email limit, and that it returns the same response for known and unknown addresses. Make sure the magic link or code is single use, short lived and sent only to the address on file, and that the email check does not reveal account status. Add a bot rule, use `validateEmail()` on sign-up but not on sign-in, and review the decision logs for enumeration patterns after launch.
