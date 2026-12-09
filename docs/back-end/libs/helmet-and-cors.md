# Helmet and CORS Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The answers target Helmet 8.x and the cors package 2.8.x, and the code examples use Express 5 with ES module imports. Helmet and CORS are often set up in the same place, so the questions cover both the HTTP security headers Helmet sets and the CORS protocol with its cors middleware.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Helmet?](#1-what-is-helmet)
- [2: What is an HTTP security header?](#2-what-is-an-http-security-header)
- [3: How do you add Helmet to an Express app?](#3-how-do-you-add-helmet-to-an-express-app)
- [4: Where should app.use(helmet()) go in the middleware chain?](#4-where-should-appusehelmet-go-in-the-middleware-chain)
- [5: Which headers does helmet() set by default?](#5-which-headers-does-helmet-set-by-default)
- [6: What does X-Content-Type-Options: nosniff do?](#6-what-does-x-content-type-options-nosniff-do)
- [7: What does X-Frame-Options do?](#7-what-does-x-frame-options-do)
- [8: What is the Strict-Transport-Security header?](#8-what-is-the-strict-transport-security-header)
- [9: What does the Referrer-Policy header control?](#9-what-does-the-referrer-policy-header-control)
- [10: What is Content-Security-Policy?](#10-what-is-content-security-policy)
- [11: What is a CSP directive?](#11-what-is-a-csp-directive)
- [12: How do you turn off one Helmet middleware?](#12-how-do-you-turn-off-one-helmet-middleware)
- [13: What is the X-Powered-By header and how do you remove it?](#13-what-is-the-x-powered-by-header-and-how-do-you-remove-it)
- [14: What is CORS?](#14-what-is-cors)
- [15: What is the same-origin policy?](#15-what-is-the-same-origin-policy)
- [16: What is an origin?](#16-what-is-an-origin)
- [17: Does the browser block the request or the response in CORS?](#17-does-the-browser-block-the-request-or-the-response-in-cors)
- [18: What is a preflight request?](#18-what-is-a-preflight-request)
- [19: What is a simple request in CORS?](#19-what-is-a-simple-request-in-cors)
- [20: What does Access-Control-Allow-Origin do?](#20-what-does-access-control-allow-origin-do)
- [21: What is the cors npm package?](#21-what-is-the-cors-npm-package)
- [22: How do you turn on CORS for every route with the cors package?](#22-how-do-you-turn-on-cors-for-every-route-with-the-cors-package)
- [23: What does the origin option do in cors?](#23-what-does-the-origin-option-do-in-cors)
- [24: What does the credentials option do in cors?](#24-what-does-the-credentials-option-do-in-cors)
- [25: What are the default allowed methods in cors?](#25-what-are-the-default-allowed-methods-in-cors)
- [26: What does the allowedHeaders option do?](#26-what-does-the-allowedheaders-option-do)
- [27: What does the maxAge option do?](#27-what-does-the-maxage-option-do)
- [28: What is the Vary header and why does CORS set Vary: Origin?](#28-what-is-the-vary-header-and-why-does-cors-set-vary-origin)
- [29: What is the Cross-Origin-Resource-Policy header?](#29-what-is-the-cross-origin-resource-policy-header)
- [30: What is the Cross-Origin-Opener-Policy header?](#30-what-is-the-cross-origin-opener-policy-header)
- [31: What is the Cross-Origin-Embedder-Policy header?](#31-what-is-the-cross-origin-embedder-policy-header)
- [32: What does X-DNS-Prefetch-Control do?](#32-what-does-x-dns-prefetch-control-do)
- [33: Why does Helmet set X-XSS-Protection to 0?](#33-why-does-helmet-set-x-xss-protection-to-0)
- [34: Is CORS a server-side security control?](#34-is-cors-a-server-side-security-control)
- [35: Does CORS apply to curl or server-to-server calls?](#35-does-cors-apply-to-curl-or-server-to-server-calls)
- [36: What does exposedHeaders do?](#36-what-does-exposedheaders-do)
- [37: What is the default status code for preflight responses in cors?](#37-what-is-the-default-status-code-for-preflight-responses-in-cors)
- [38: Why does CSP block inline scripts by default?](#38-why-does-csp-block-inline-scripts-by-default)
- [39: How do you check which headers a server sends?](#39-how-do-you-check-which-headers-a-server-sends)
- [40: Why should you enable HSTS only on HTTPS sites?](#40-why-should-you-enable-hsts-only-on-https-sites)
- [41: How do Helmet and cors differ?](#41-how-do-helmet-and-cors-differ)
- [42: Does Helmet replace input validation?](#42-does-helmet-replace-input-validation)
- [43: What method does a preflight request use?](#43-what-method-does-a-preflight-request-use)
- [44: What does the error "blocked by CORS policy" mean?](#44-what-does-the-error-blocked-by-cors-policy-mean)
- [45: Does a CORS error appear when the server returns 500?](#45-does-a-cors-error-appear-when-the-server-returns-500)
- [46: Do you need cors when the front end and API share the same origin?](#46-do-you-need-cors-when-the-front-end-and-api-share-the-same-origin)
- [47: Is it safe to use origin: '*' for a public API?](#47-is-it-safe-to-use-origin--for-a-public-api)
- [48: What does Helmet do with the Content-Type of responses?](#48-what-does-helmet-do-with-the-content-type-of-responses)
- [49: Does the Helmet CSP stop clickjacking?](#49-does-the-helmet-csp-stop-clickjacking)
- [50: What is the first step when Helmet's CSP breaks a page?](#50-what-is-the-first-step-when-helmets-csp-breaks-a-page)

### Moderate Questions (51-100)

- [51: How do you set custom CSP directives in Helmet?](#51-how-do-you-set-custom-csp-directives-in-helmet)
- [52: How do you add an extra source to one default CSP directive?](#52-how-do-you-add-an-extra-source-to-one-default-csp-directive)
- [53: Why does a fetch to a separate API domain fail under the default CSP?](#53-why-does-a-fetch-to-a-separate-api-domain-fail-under-the-default-csp)
- [54: How do you generate a CSP nonce for each request in Express 5?](#54-how-do-you-generate-a-csp-nonce-for-each-request-in-express-5)
- [55: Why must a CSP nonce change on every request?](#55-why-must-a-csp-nonce-change-on-every-request)
- [56: What is Content-Security-Policy-Report-Only and how do you turn it on with Helmet?](#56-what-is-content-security-policy-report-only-and-how-do-you-turn-it-on-with-helmet)
- [57: How do you collect CSP violation reports?](#57-how-do-you-collect-csp-violation-reports)
- [58: How do you configure HSTS in Helmet?](#58-how-do-you-configure-hsts-in-helmet)
- [59: What does the preload directive in HSTS mean?](#59-what-does-the-preload-directive-in-hsts-mean)
- [60: How do you set the Referrer-Policy in Helmet?](#60-how-do-you-set-the-referrer-policy-in-helmet)
- [61: How do you set X-Frame-Options to DENY?](#61-how-do-you-set-x-frame-options-to-deny)
- [62: What does frame-ancestors do in CSP, and how does it differ from X-Frame-Options?](#62-what-does-frame-ancestors-do-in-csp-and-how-does-it-differ-from-x-frame-options)
- [63: How do you set the Cross-Origin-Opener-Policy header in Helmet?](#63-how-do-you-set-the-cross-origin-opener-policy-header-in-helmet)
- [64: What breaks when COOP is set to same-origin and your app opens a login popup?](#64-what-breaks-when-coop-is-set-to-same-origin-and-your-app-opens-a-login-popup)
- [65: What does Cross-Origin-Resource-Policy: same-site do?](#65-what-does-cross-origin-resource-policy-same-site-do)
- [66: Why do my images on a CDN fail to load after adding Helmet?](#66-why-do-my-images-on-a-cdn-fail-to-load-after-adding-helmet)
- [67: How do you enable Cross-Origin-Embedder-Policy in Helmet?](#67-how-do-you-enable-cross-origin-embedder-policy-in-helmet)
- [68: How do you read the default Helmet CSP directives in code?](#68-how-do-you-read-the-default-helmet-csp-directives-in-code)
- [69: How do you apply a CSP to only some routes?](#69-how-do-you-apply-a-csp-to-only-some-routes)
- [70: Why is it a problem to set headers on the response after it has been sent?](#70-why-is-it-a-problem-to-set-headers-on-the-response-after-it-has-been-sent)
- [71: How does helmet interact with express.static?](#71-how-does-helmet-interact-with-expressstatic)
- [72: What is the purpose of the Origin-Agent-Cluster header?](#72-what-is-the-purpose-of-the-origin-agent-cluster-header)
- [73: How do you set the cors origin to a list of allowed domains?](#73-how-do-you-set-the-cors-origin-to-a-list-of-allowed-domains)
- [74: How do you allow origins with a regular expression in cors?](#74-how-do-you-allow-origins-with-a-regular-expression-in-cors)
- [75: Why do you need to be careful with a regex origin check?](#75-why-do-you-need-to-be-careful-with-a-regex-origin-check)
- [76: How do you write a dynamic origin function in cors?](#76-how-do-you-write-a-dynamic-origin-function-in-cors)
- [77: Why does the origin function check for a missing origin?](#77-why-does-the-origin-function-check-for-a-missing-origin)
- [78: How do you load allowed origins from a database in cors?](#78-how-do-you-load-allowed-origins-from-a-database-in-cors)
- [79: How do you send cookies on a cross-origin request?](#79-how-do-you-send-cookies-on-a-cross-origin-request)
- [80: Why does the browser reject a credentialed request when the origin is *?](#80-why-does-the-browser-reject-a-credentialed-request-when-the-origin-is-)
- [81: Does a SameSite cookie affect CORS?](#81-does-a-samesite-cookie-affect-cors)
- [82: What happens when you use origin: true with credentials: true?](#82-what-happens-when-you-use-origin-true-with-credentials-true)
- [83: How do you allow the Authorization header in CORS?](#83-how-do-you-allow-the-authorization-header-in-cors)
- [84: How do you let the browser cache preflight results for longer?](#84-how-do-you-let-the-browser-cache-preflight-results-for-longer)
- [85: How do you apply CORS to only one route?](#85-how-do-you-apply-cors-to-only-one-route)
- [86: How do you handle a preflight for one route in Express 5?](#86-how-do-you-handle-a-preflight-for-one-route-in-express-5)
- [87: Why must cors come before the routes that handle OPTIONS?](#87-why-must-cors-come-before-the-routes-that-handle-options)
- [88: What does preflightContinue do?](#88-what-does-preflightcontinue-do)
- [89: What is the Vary: Origin issue with CDNs?](#89-what-is-the-vary-origin-issue-with-cdns)
- [90: How do you allow the browser to read a custom response header?](#90-how-do-you-allow-the-browser-to-read-a-custom-response-header)
- [91: Why do you set optionsSuccessStatus to 200 in some projects?](#91-why-do-you-set-optionssuccessstatus-to-200-in-some-projects)
- [92: Why do CORS errors hide the real error from the server?](#92-why-do-cors-errors-hide-the-real-error-from-the-server)
- [93: Where should app.use(cors()) go relative to the error handler?](#93-where-should-appusecors-go-relative-to-the-error-handler)
- [94: How do you test CORS and Helmet with supertest?](#94-how-do-you-test-cors-and-helmet-with-supertest)
- [95: How do you test a preflight request?](#95-how-do-you-test-a-preflight-request)
- [96: Why does a CORS-enabled WebSocket still need an origin check?](#96-why-does-a-cors-enabled-websocket-still-need-an-origin-check)
- [97: What does a page on file:// or a sandboxed iframe send as the Origin?](#97-what-does-a-page-on-file-or-a-sandboxed-iframe-send-as-the-origin)
- [98: How do you allow all subdomains of a site in cors?](#98-how-do-you-allow-all-subdomains-of-a-site-in-cors)
- [99: Why does a Vite or React dev server often break after adding Helmet?](#99-why-does-a-vite-or-react-dev-server-often-break-after-adding-helmet)
- [100: What is the trust proxy setting for, and does it matter for HSTS?](#100-what-is-the-trust-proxy-setting-for-and-does-it-matter-for-hsts)

### Advanced Questions (101-150)

- [101: How does a browser decide whether a request needs a preflight?](#101-how-does-a-browser-decide-whether-a-request-needs-a-preflight)
- [102: Which Content-Type values are CORS-safelisted?](#102-which-content-type-values-are-cors-safelisted)
- [103: Why does a credentialed request need a separate preflight check on the server?](#103-why-does-a-credentialed-request-need-a-separate-preflight-check-on-the-server)
- [104: What is Private Network Access, and how does it interact with CORS?](#104-what-is-private-network-access-and-how-does-it-interact-with-cors)
- [105: Why is a CSP with a nonce safer than an allowlist of domains?](#105-why-is-a-csp-with-a-nonce-safer-than-an-allowlist-of-domains)
- [106: What does 'strict-dynamic' do in CSP?](#106-what-does-strict-dynamic-do-in-csp)
- [107: Why does 'unsafe-inline' get ignored when a nonce is present?](#107-why-does-unsafe-inline-get-ignored-when-a-nonce-is-present)
- [108: What is Trusted Types, and how does CSP enable it?](#108-what-is-trusted-types-and-how-does-csp-enable-it)
- [109: How do you add the Trusted Types directive with Helmet?](#109-how-do-you-add-the-trusted-types-directive-with-helmet)
- [110: Why can a CSP with JSONP endpoints on an allowed domain be bypassed?](#110-why-can-a-csp-with-jsonp-endpoints-on-an-allowed-domain-be-bypassed)
- [111: What is the difference between a CSP hash and a nonce for inline scripts?](#111-what-is-the-difference-between-a-csp-hash-and-a-nonce-for-inline-scripts)
- [112: Why can a nonce break HTML caching?](#112-why-can-a-nonce-break-html-caching)
- [113: How should you roll out a strict CSP to an existing app?](#113-how-should-you-roll-out-a-strict-csp-to-an-existing-app)
- [114: What is the risk of a CSP that allows 'self' on a site with user-uploaded files?](#114-what-is-the-risk-of-a-csp-that-allows-self-on-a-site-with-user-uploaded-files)
- [115: How does Cross-Origin-Opener-Policy help with Spectre-style attacks?](#115-how-does-cross-origin-opener-policy-help-with-spectre-style-attacks)
- [116: How do you check whether a page is cross-origin isolated?](#116-how-do-you-check-whether-a-page-is-cross-origin-isolated)
- [117: What is the difference between Cross-Origin-Resource-Policy and CORS?](#117-what-is-the-difference-between-cross-origin-resource-policy-and-cors)
- [118: How does Sec-Fetch-Site help with cross-site request forgery (CSRF)?](#118-how-does-sec-fetch-site-help-with-cross-site-request-forgery-csrf)
- [119: Does CORS stop CSRF?](#119-does-cors-stop-csrf)
- [120: Why is reflecting the request origin dangerous when combined with credentials?](#120-why-is-reflecting-the-request-origin-dangerous-when-combined-with-credentials)
- [121: How does a null origin attack work?](#121-how-does-a-null-origin-attack-work)
- [122: How do CDN and proxy caches interact with the Vary header?](#122-how-do-cdn-and-proxy-caches-interact-with-the-vary-header)
- [123: What goes wrong if both Helmet and nginx set the same CSP header?](#123-what-goes-wrong-if-both-helmet-and-nginx-set-the-same-csp-header)
- [124: How do you avoid duplicate CORS headers behind a reverse proxy?](#124-how-do-you-avoid-duplicate-cors-headers-behind-a-reverse-proxy)
- [125: Why must trust proxy be set carefully?](#125-why-must-trust-proxy-be-set-carefully)
- [126: How would you design a CORS policy for a public API and a private dashboard on the same backend?](#126-how-would-you-design-a-cors-policy-for-a-public-api-and-a-private-dashboard-on-the-same-backend)
- [127: Why can a valid origin allowlist still fail in production?](#127-why-can-a-valid-origin-allowlist-still-fail-in-production)
- [128: How would you handle a CORS allowlist that changes at runtime?](#128-how-would-you-handle-a-cors-allowlist-that-changes-at-runtime)
- [129: What are the security risks of a Helmet CSP that uses report-only mode in production forever?](#129-what-are-the-security-risks-of-a-helmet-csp-that-uses-report-only-mode-in-production-forever)
- [130: How does Helmet affect embedding your page in an iframe for a partner integration?](#130-how-does-helmet-affect-embedding-your-page-in-an-iframe-for-a-partner-integration)
- [131: What is the trade-off of setting HSTS preload and a long max-age?](#131-what-is-the-trade-off-of-setting-hsts-preload-and-a-long-max-age)
- [132: How would you handle a third-party script that needs inline code?](#132-how-would-you-handle-a-third-party-script-that-needs-inline-code)
- [133: Why might a hash-based CSP break after a build step?](#133-why-might-a-hash-based-csp-break-after-a-build-step)
- [134: How do Helmet headers apply to responses from a serverless function?](#134-how-do-helmet-headers-apply-to-responses-from-a-serverless-function)
- [135: How do you test that every response from your app has the expected security headers?](#135-how-do-you-test-that-every-response-from-your-app-has-the-expected-security-headers)
- [136: What is a good way to find overly broad CORS responses in production?](#136-what-is-a-good-way-to-find-overly-broad-cors-responses-in-production)
- [137: How does CORS interact with a service worker?](#137-how-does-cors-interact-with-a-service-worker)
- [138: What is an opaque response, and how does it relate to CORS?](#138-what-is-an-opaque-response-and-how-does-it-relate-to-cors)
- [139: How would you migrate from a permissive CORS setup to an allowlist without breaking clients?](#139-how-would-you-migrate-from-a-permissive-cors-setup-to-an-allowlist-without-breaking-clients)
- [140: How does Helmet's Origin-Agent-Cluster header relate to site isolation?](#140-how-does-helmets-origin-agent-cluster-header-relate-to-site-isolation)
- [141: What happens if a route sends its own Access-Control-Allow-Origin header and cors also sends one?](#141-what-happens-if-a-route-sends-its-own-access-control-allow-origin-header-and-cors-also-sends-one)
- [142: What is the trade-off between a short and long maxAge for preflight?](#142-what-is-the-trade-off-between-a-short-and-long-maxage-for-preflight)
- [143: How would you investigate a report that a page works in Chrome but fails in Safari with a CORS error?](#143-how-would-you-investigate-a-report-that-a-page-works-in-chrome-but-fails-in-safari-with-a-cors-error)
- [144: How do you handle CORS for file downloads that the browser must save with a custom name?](#144-how-do-you-handle-cors-for-file-downloads-that-the-browser-must-save-with-a-custom-name)
- [145: How do Helmet defaults interact with embedded PDF or video content from another origin?](#145-how-do-helmet-defaults-interact-with-embedded-pdf-or-video-content-from-another-origin)
- [146: What is the risk of allowing data: or blob: URLs in the CSP?](#146-what-is-the-risk-of-allowing-data-or-blob-urls-in-the-csp)
- [147: How would you add a new security header that Helmet does not provide?](#147-how-would-you-add-a-new-security-header-that-helmet-does-not-provide)
- [148: How do you decide between a CSP nonce and a hash for a server-rendered page?](#148-how-do-you-decide-between-a-csp-nonce-and-a-hash-for-a-server-rendered-page)
- [149: What would you check first if a user reports that a logged-in API request is rejected after a deploy?](#149-what-would-you-check-first-if-a-user-reports-that-a-logged-in-api-request-is-rejected-after-a-deploy)
- [150: What is a sound default setup for a new Express 5 API that serves a React front end on another origin?](#150-what-is-a-sound-default-setup-for-a-new-express-5-api-that-serves-a-react-front-end-on-another-origin)

---

# Easy Questions (1-50)

## 1: What is Helmet?

Helmet is an npm package with a set of middleware functions for Express. Each one sets an HTTP response header that tells the browser how to handle the response safely. Helmet does not fix bugs in your code. It adds a layer of protection by sending headers that browsers enforce.

Install it with `npm install helmet`.

## 2: What is an HTTP security header?

It is a response header that gives the browser a security rule. The server sends the header, and the browser decides what the page may do. For example, a header can stop a page from being shown inside another site's frame, or stop the browser from guessing a file's content type.

## 3: How do you add Helmet to an Express app?

Import it and register it with `app.use`. The call with no arguments turns on the default set of headers.

```js
import express from "express";
import helmet from "helmet";

const app = express();

app.use(helmet());

app.get("/", (req, res) => {
  res.send("Hello");
});

app.listen(3000);
```

## 4: Where should app.use(helmet()) go in the middleware chain?

Put it near the top, before your routes and before `express.static`. Headers are added to the response object when the middleware runs, so a route that sends its response before Helmet runs will not get the headers. Registering Helmet first makes sure every response gets them.

## 5: Which headers does helmet() set by default?

In Helmet 8.x, the defaults are:

- Content-Security-Policy with a restrictive policy
- Cross-Origin-Opener-Policy set to same-origin
- Cross-Origin-Resource-Policy set to same-origin
- Origin-Agent-Cluster set to ?1
- Referrer-Policy set to no-referrer
- Strict-Transport-Security set to max-age=31536000; includeSubDomains
- X-Content-Type-Options set to nosniff
- X-DNS-Prefetch-Control set to off
- X-Download-Options set to noopen
- X-Frame-Options set to SAMEORIGIN
- X-Permitted-Cross-Domain-Policies set to none
- X-XSS-Protection set to 0

Helmet also removes the X-Powered-By header. Cross-Origin-Embedder-Policy is not set by default.

## 6: What does X-Content-Type-Options: nosniff do?

It tells the browser to trust the Content-Type the server sent and not to guess the type by looking at the content. Without it, a browser might run a file that was served as plain text but looks like a script. Helmet sets it to `nosniff` by default.

## 7: What does X-Frame-Options do?

It controls whether the page can be loaded inside an iframe, which helps stop clickjacking. The value `DENY` blocks all framing, and `SAMEORIGIN` allows framing only by the same site. Helmet sets `SAMEORIGIN` by default. Modern browsers prefer the `frame-ancestors` directive in Content-Security-Policy when both are set.

## 8: What is the Strict-Transport-Security header?

It is also called HSTS. It tells the browser to use HTTPS for the host for a given number of seconds, so the browser does not try plain HTTP again. Helmet's default is one year (`max-age=31536000`) with `includeSubDomains`.

## 9: What does the Referrer-Policy header control?

It controls how much of the current URL the browser sends in the Referer header when a user goes to another site or loads a resource from another origin. Helmet's default is `no-referrer`, which sends no referrer at all. You can choose a weaker setting such as `strict-origin-when-cross-origin` if your analytics or payment flows need the origin.

## 10: What is Content-Security-Policy?

It is a header that lists where scripts, styles, images, fonts, frames and other resources may come from. It can also block inline scripts and `eval`. A CSP is one of the strongest defenses against cross-site scripting (XSS) because injected code often cannot run.

## 11: What is a CSP directive?

A directive is one rule in the policy, written as a name followed by a list of allowed sources. For example, `default-src` is the fallback for other fetch directives, and `script-src` controls scripts only.

```js
app.use(
  helmet({
    contentSecurityPolicy: {
      directives: {
        defaultSrc: ["'self'"],
        scriptSrc: ["'self'", "https://cdn.example.com"],
      },
    },
  }),
);
```

In Helmet you write directive names in camelCase, and Helmet converts them to the header format.

## 12: How do you turn off one Helmet middleware?

Pass `false` for that option. The other headers stay on.

```js
app.use(helmet({ contentSecurityPolicy: false }));
```

## 13: What is the X-Powered-By header and how do you remove it?

Express sends `X-Powered-By: Express` by default. It tells attackers which framework you use, which helps them target known weaknesses. Helmet removes this header. You can also turn it off directly with `app.disable('x-powered-by')`.

## 14: What is CORS?

CORS stands for Cross-Origin Resource Sharing. It is a browser mechanism that lets a server say which other origins may read its responses. The server sets headers such as `Access-Control-Allow-Origin`, and the browser checks them before it gives the response to the JavaScript code.

## 15: What is the same-origin policy?

It is the browser rule that stops a script from one origin from reading responses from a different origin. CORS is the controlled way to relax this rule for origins that you choose.

## 16: What is an origin?

An origin is the combination of scheme, host and port. `https://app.example.com` and `http://app.example.com` are different origins because the scheme differs. `https://app.example.com` and `https://api.example.com` are also different origins because the host differs.

## 17: Does the browser block the request or the response in CORS?

In most cases the browser sends the request anyway. The block happens when JavaScript tries to read the response and the server did not allow the origin. This is why a server can still receive a cross-origin request and do work even when the browser hides the result.

## 18: What is a preflight request?

A preflight is an `OPTIONS` request that the browser sends before the real request. The browser sends it when the real request uses a method like `PUT` or `DELETE`, a `Content-Type` like `application/json`, or a custom header. The server answers the preflight with the allowed methods and headers, and the browser sends the real request only if the answer allows it.

## 19: What is a simple request in CORS?

A simple request uses `GET`, `HEAD` or `POST` with only the headers and content types that browsers consider safe, such as `text/plain` or form data. The browser does not send a preflight for these. The server still has to send `Access-Control-Allow-Origin` on the response, or the JavaScript code cannot read it.

## 20: What does Access-Control-Allow-Origin do?

It names the origin that may read the response, or it is `*` for any origin. The browser compares this value with the origin of the page that made the request. If they do not match, the browser blocks the response from the JavaScript code.

## 21: What is the cors npm package?

It is Express middleware that sets the CORS headers for you and answers preflight requests. Install it with `npm install cors`. It saves you from writing the header logic by hand.

## 22: How do you turn on CORS for every route with the cors package?

Register it with `app.use`. With no options, it allows any origin.

```js
import cors from "cors";

app.use(cors());
```

## 23: What does the origin option do in cors?

It sets which origins are allowed. The default is `'*'`, which allows any origin. You can pass one origin string, an array, a regular expression or a function. Passing `false` turns off the CORS headers.

```js
app.use(cors({ origin: "https://app.example.com" }));
```

## 24: What does the credentials option do in cors?

When `credentials: true`, cors sends `Access-Control-Allow-Credentials: true`. This lets the browser send cookies or HTTP authentication with a cross-origin request, and lets JavaScript read the response. The browser also needs the page to ask for credentials, and the origin must not be `*`.

## 25: What are the default allowed methods in cors?

The default is `GET,HEAD,PUT,PATCH,POST,DELETE`. The server sends this list in `Access-Control-Allow-Methods`. You can change it with the `methods` option, which takes a string or an array.

## 26: What does the allowedHeaders option do?

It sets `Access-Control-Allow-Headers`, the list of request headers the browser may send. If you do not set it, cors reflects the headers the browser asks for in `Access-Control-Request-Headers`. You usually set it to a short list such as `['Content-Type', 'Authorization']`.

## 27: What does the maxAge option do?

It sets `Access-Control-Max-Age`, which tells the browser how many seconds it may cache the preflight result. A longer value means fewer preflight requests. Browsers put their own upper limit on this value, so a very large number may be lowered.

```js
app.use(cors({ maxAge: 600 }));
```

## 28: What is the Vary header and why does CORS set Vary: Origin?

The Vary header tells caches which request headers changed the response. When the allowed origin is not `*`, the response depends on the Origin request header. cors adds `Vary: Origin` so a cache does not serve a response meant for one origin to a different origin.

## 29: What is the Cross-Origin-Resource-Policy header?

It tells the browser which sites may load a resource, such as an image or script, in a no-cors request. Helmet sets it to `same-origin` by default. This means another site cannot embed your resources.

## 30: What is the Cross-Origin-Opener-Policy header?

It controls whether a top-level page shares its browsing context group with cross-origin popups. This helps isolate the page from attacks that use `window.opener`. Helmet sets it to `same-origin` by default.

## 31: What is the Cross-Origin-Embedder-Policy header?

It requires every resource a page loads to opt in to being loaded cross-origin. It is needed, together with COOP, to make the page cross-origin isolated, which unlocks features such as `SharedArrayBuffer`. Helmet does not set it by default.

## 32: What does X-DNS-Prefetch-Control do?

It turns the browser's DNS prefetching on or off. Prefetching can leak which domains a user visits in some cases. Helmet sets it to `off` by default.

## 33: Why does Helmet set X-XSS-Protection to 0?

X-XSS-Protection was a filter in older browsers that tried to block reflected XSS. The filter could introduce new vulnerabilities, so modern guidance is to turn it off. Helmet sets the value to `0`, and you should rely on Content-Security-Policy instead.

## 34: Is CORS a server-side security control?

No. CORS is enforced by the browser. The server sends the headers, and the browser decides whether to show the response to the page. A server must still check authentication and authorization for every request.

## 35: Does CORS apply to curl or server-to-server calls?

No. Tools like curl and backend services do not enforce CORS. If an endpoint works in curl but fails in the browser, the problem is the CORS headers, not the endpoint.

## 36: What does exposedHeaders do?

It sets `Access-Control-Expose-Headers`. A browser lets JavaScript read only a few response headers by default. Use `exposedHeaders` to make a custom header, such as `X-Total-Count`, readable from the page.

```js
app.use(cors({ exposedHeaders: ["X-Total-Count"] }));
```

## 37: What is the default status code for preflight responses in cors?

The default is `204`. Some older browsers failed on a 204 response to a preflight, so you can set `optionsSuccessStatus: 200` if you need to support them.

## 38: Why does CSP block inline scripts by default?

A CSP with `script-src 'self'` allows scripts only from your own origin. An inline `<script>` block in the HTML, or an inline event handler such as `onclick`, is blocked. The browser shows a console error, and the code does not run. This is the main way CSP stops injected scripts from running.

## 39: How do you check which headers a server sends?

Use `curl -I` for a quick check, or open the Network tab in browser developer tools and read the response headers.

```bash
curl -I http://localhost:3000/
```

## 40: Why should you enable HSTS only on HTTPS sites?

Browsers ignore HSTS when it arrives over plain HTTP, so the header does nothing there. If you enable HSTS on a site that is not fully on HTTPS, users may be unable to reach parts of it until the max-age expires. Enable it after your whole host works over HTTPS.

## 41: How do Helmet and cors differ?

Helmet sets headers that protect your own responses, such as framing rules, content type rules and transport rules. The cors package works the other way around. It relaxes the same-origin rule for the other origins you choose, so they can read your responses from JavaScript. The two are often used together.

## 42: Does Helmet replace input validation?

No. Helmet adds browser-enforced headers, but it does not check request data. You still need to validate input, escape output and check permissions in your code.

## 43: What method does a preflight request use?

A preflight request uses `OPTIONS`. It also sends `Origin`, `Access-Control-Request-Method` and, if needed, `Access-Control-Request-Headers`.

## 44: What does the error "blocked by CORS policy" mean?

The browser received a response but the CORS headers did not allow the page's origin, or the preflight failed. Check the response headers from the server. The error is raised in the browser console, but the fix is almost always on the server.

## 45: Does a CORS error appear when the server returns 500?

Yes, if the error response lacks the CORS headers. Express error responses can bypass the headers you set earlier, so the browser may show a CORS error instead of the real status code. Check the server logs to find the real error.

## 46: Do you need cors when the front end and API share the same origin?

No. Requests from the same origin are not subject to CORS checks. You only need cors when a page on one origin calls an API on another origin.

## 47: Is it safe to use origin: '*' for a public API?

It is fine for a public, read-only API that does not depend on cookies or user sessions. Do not use it for APIs that return private data based on cookies, because browsers will not allow credentials with a wildcard origin anyway.

## 48: What does Helmet do with the Content-Type of responses?

Helmet does not change the Content-Type. It sets `X-Content-Type-Options: nosniff`, which tells the browser to trust the Content-Type your server sends. Set the right Content-Type in your response, such as with `res.json` or `res.type`.

## 49: Does the Helmet CSP stop clickjacking?

Partly. The default CSP includes `frame-ancestors 'self'`, which limits framing in modern browsers. The `X-Frame-Options` header covers older browsers. Together they reduce clickjacking risk.

## 50: What is the first step when Helmet's CSP breaks a page?

Open the browser console and read the violation message. It names the directive and the blocked resource, such as `script-src` and a specific inline script. Decide whether the resource should be allowed, then add it to the right directive or move the code to an external file.

# Moderate Questions (51-100)

## 51: How do you set custom CSP directives in Helmet?

Pass a `contentSecurityPolicy.directives` object. By default, Helmet merges your directives into its default policy. To use only your own list, set `useDefaults: false`.

```js
app.use(
  helmet({
    contentSecurityPolicy: {
      useDefaults: false,
      directives: {
        defaultSrc: ["'self'"],
        scriptSrc: ["'self'"],
        imgSrc: ["'self'", "data:", "https://images.example.com"],
      },
    },
  }),
);
```

When you set `useDefaults: false`, any directive you leave out is not set, so check the full list.

## 52: How do you add an extra source to one default CSP directive?

Keep the defaults and add your source to the directive you need. The defaults are available from `helmet.contentSecurityPolicy.getDefaultDirectives()`, so you can extend them without copying the list by hand.

```js
const directives = helmet.contentSecurityPolicy.getDefaultDirectives();
directives["connect-src"] = ["'self'", "https://api.example.com"];

app.use(helmet({ contentSecurityPolicy: { directives } }));
```

## 53: Why does a fetch to a separate API domain fail under the default CSP?

The default `default-src 'self'` allows connections only to your own origin. A call to `https://api.example.com` needs that origin in `connect-src`. Add it to `connectSrc`.

## 54: How do you generate a CSP nonce for each request in Express 5?

Create a random value in an early middleware, store it on `res.locals`, and read it from a directive function. Helmet calls the function with the request and response, so each response gets a fresh nonce.

```js
import crypto from "node:crypto";

app.use((req, res, next) => {
  res.locals.cspNonce = crypto.randomBytes(16).toString("base64");
  next();
});

app.use(
  helmet({
    contentSecurityPolicy: {
      directives: {
        scriptSrc: ["'self'", (req, res) => `'nonce-${res.locals.cspNonce}'`],
      },
    },
  }),
);

app.get("/", (req, res) => {
  res.send(
    `<script nonce="${res.locals.cspNonce}">console.log('ok');</script>`,
  );
});
```

The nonce must be unpredictable and new for every response. Reusing it across requests removes most of its protection.

## 55: Why must a CSP nonce change on every request?

A nonce is a one-time token that proves a script came from your server. If an attacker learns a nonce, they can inject a script that carries it. A fixed nonce gives the same protection as no nonce at all, so generate a new value for each response.

## 56: What is Content-Security-Policy-Report-Only and how do you turn it on with Helmet?

It is a header that reports violations without blocking the resource. Use it to test a new policy in production before you enforce it. Set `reportOnly: true` in the contentSecurityPolicy options.

```js
app.use(
  helmet({
    contentSecurityPolicy: {
      reportOnly: true,
      directives: {
        defaultSrc: ["'self'"],
      },
    },
  }),
);
```

Violations appear in the browser console, and you can also send them to a report endpoint.

## 57: How do you collect CSP violation reports?

Add a `report-to` or `report-uri` directive that points to an endpoint on your server. The browser then sends a JSON report for each violation. Browsers send CSP reports with the `application/csp-report` content type, so the JSON parser must accept it.

```js
app.use(express.json({ type: ["application/json", "application/csp-report"] }));

app.post("/csp-report", (req, res) => {
  console.warn("CSP violation", req.body);
  res.sendStatus(204);
});
```

The `report-uri` directive is deprecated in favor of `report-to`, but many browsers still accept it, so some setups send both.

## 58: How do you configure HSTS in Helmet?

Use the `strictTransportSecurity` option. You can change `maxAge`, turn `includeSubDomains` on or off, and turn on `preload` if you plan to submit the domain to the HSTS preload list.

```js
app.use(
  helmet({
    strictTransportSecurity: {
      maxAge: 63072000,
      includeSubDomains: true,
      preload: true,
    },
  }),
);
```

Only use `preload` after you check that every subdomain works over HTTPS, because removal from the preload list is slow.

## 59: What does the preload directive in HSTS mean?

It is a marker that says the domain agrees to be included in browser preload lists. Browsers that have the domain on the list use HTTPS from the first visit, before any header arrives. Adding `preload` alone does nothing, because the domain must also be submitted and accepted.

## 60: How do you set the Referrer-Policy in Helmet?

Use the `referrerPolicy` option with a `policy` value.

```js
app.use(
  helmet({ referrerPolicy: { policy: "strict-origin-when-cross-origin" } }),
);
```

Pick the policy based on what your analytics, login and payment flows need. A stricter policy can break a third-party flow that expects the referrer.

## 61: How do you set X-Frame-Options to DENY?

Use the `xFrameOptions` option with `action: 'deny'`. This blocks all framing, even from your own origin.

```js
app.use(helmet({ xFrameOptions: { action: "deny" } }));
```

Use `DENY` when your app never needs to be embedded. Use `SAMEORIGIN` when your own pages frame each other.

## 62: What does frame-ancestors do in CSP, and how does it differ from X-Frame-Options?

`frame-ancestors` lists the origins that may embed the page, such as `'self'` or `https://partner.example.com`. X-Frame-Options allows only one origin or none. Modern browsers use `frame-ancestors` when both headers exist, so use it when you need to allow several origins.

## 63: How do you set the Cross-Origin-Opener-Policy header in Helmet?

Use the `crossOriginOpenerPolicy` option. The default is `same-origin`. OAuth and payment popups often need `same-origin-allow-popups`, so the page can keep talking to the popup it opened.

```js
app.use(
  helmet({ crossOriginOpenerPolicy: { policy: "same-origin-allow-popups" } }),
);
```

## 64: What breaks when COOP is set to same-origin and your app opens a login popup?

The popup loses its link to the opener window, so `window.opener` is null and the popup cannot post a result back. The login flow appears to hang. Switch to `same-origin-allow-popups` for the page that opens the popup, and check the popup's own headers too.

## 65: What does Cross-Origin-Resource-Policy: same-site do?

It lets resources be loaded by pages on the same site, meaning the same registrable domain with different subdomains allowed. The default `same-origin` is stricter and blocks loads from other subdomains too.

## 66: Why do my images on a CDN fail to load after adding Helmet?

The default `Cross-Origin-Resource-Policy: same-origin` blocks other origins from embedding the image. If your front end runs on a different origin and loads the image with an `img` tag, the browser blocks it. Set the policy to `cross-origin` for public assets.

```js
app.use(
  "/public",
  helmet({ crossOriginResourcePolicy: { policy: "cross-origin" } }),
  express.static("public"),
);
```

Apply it only to the routes that serve public files, and keep the stricter default elsewhere.

## 67: How do you enable Cross-Origin-Embedder-Policy in Helmet?

Use the `crossOriginEmbedderPolicy` option. The `require-corp` value makes every subresource opt in with a CORP or CORS header.

```js
app.use(helmet({ crossOriginEmbedderPolicy: { policy: "require-corp" } }));
```

Turn it on only after you check that every third-party image, script and font sends a matching header. Otherwise those resources break.

## 68: How do you read the default Helmet CSP directives in code?

Call `helmet.contentSecurityPolicy.getDefaultDirectives()`. It returns an object with the directive names in camelCase, so you can print it or extend it in your own code.

## 69: How do you apply a CSP to only some routes?

Turn off the CSP in the global call, then add the CSP middleware only to the routes that serve HTML. Helmet exposes each header middleware as a property, such as `helmet.contentSecurityPolicy`, so you can call it with its own options.

```js
app.use(helmet({ contentSecurityPolicy: false }));

app.get(
  "/page",
  helmet.contentSecurityPolicy({ directives: { defaultSrc: ["'self'"] } }),
  (req, res) => {
    res.send("<h1>Page</h1>");
  },
);
```

## 70: Why is it a problem to set headers on the response after it has been sent?

Headers can be set only before the response starts. If a middleware tries to set a header after `res.send` or `res.json`, Express throws `ERR_HTTP_HEADERS_SENT`. Helmet sets its headers early, so it runs before your route handlers.

## 71: How does helmet interact with express.static?

Helmet should run before `express.static`. Static file responses are sent by the static middleware, so Helmet's headers appear only if Helmet is registered first. Otherwise images and HTML files from the folder lack the security headers.

## 72: What is the purpose of the Origin-Agent-Cluster header?

It asks the browser to give the origin its own agent cluster, which is a process boundary. This makes it harder for other pages to access the origin's memory through the same process. Helmet sets `?1` by default.

## 73: How do you set the cors origin to a list of allowed domains?

Pass an array of strings. cors allows a request when its Origin matches one of the entries.

```js
app.use(
  cors({
    origin: ["https://app.example.com", "https://admin.example.com"],
  }),
);
```

## 74: How do you allow origins with a regular expression in cors?

Pass a RegExp to `origin`. Anchor it with `^` and `$`. Without anchors, a pattern such as `/example\.com/` also matches `https://evil-example.com.attacker.net`.

```js
app.use(
  cors({
    origin: /^https:\/\/([a-z0-9-]+\.)?example\.com$/,
  }),
);
```

## 75: Why do you need to be careful with a regex origin check?

A loose pattern accepts domains that merely contain your domain name. Always anchor the start and end, escape the dots, and test the pattern with origins an attacker might control. Keep the list short and review it when you add new domains.

## 76: How do you write a dynamic origin function in cors?

Pass a function with two arguments, `origin` and `callback`. Call `callback(null, true)` to allow the origin, or `callback(null, false)` to deny it. You can also pass the allowed origin string to the callback.

```js
const allowed = new Set([
  "https://app.example.com",
  "https://admin.example.com",
]);

app.use(
  cors({
    origin(origin, callback) {
      if (!origin || allowed.has(origin)) {
        callback(null, true);
      } else {
        callback(null, false);
      }
    },
  }),
);
```

## 77: Why does the origin function check for a missing origin?

Requests from the same origin, and some non-browser tools, do not send an Origin header. The `origin` argument can be `undefined` in that case. Decide on purpose whether those requests are allowed, because a plain `!origin` check often lets all of them through.

## 78: How do you load allowed origins from a database in cors?

Look them up in the origin function, and pass any error to the callback. Cache the list for a short time, because a database query on every request adds latency to preflights.

```js
app.use(
  cors({
    origin(origin, callback) {
      getAllowedOrigins()
        .then((list) => callback(null, list.includes(origin)))
        .catch((err) => callback(err));
    },
  }),
);
```

## 79: How do you send cookies on a cross-origin request?

Set `credentials: true` in cors on the server. On the client, set `credentials: 'include'` in `fetch`, or `withCredentials = true` in XHR. The server must also name the exact origin, not `*`.

```js
// server
app.use(cors({ origin: "https://app.example.com", credentials: true }));

// client
await fetch("https://api.example.com/me", { credentials: "include" });
```

## 80: Why does the browser reject a credentialed request when the origin is *?

The CORS spec forbids a wildcard origin for credentialed requests. If the response says `Access-Control-Allow-Origin: *` together with `Access-Control-Allow-Credentials: true`, the browser blocks the response. Name the specific origin instead.

## 81: Does a SameSite cookie affect CORS?

Yes. A cookie with `SameSite=Lax` or `Strict` may not be sent on a cross-site fetch, even with the right CORS headers. For a cross-site API that uses cookies, the cookie usually needs `SameSite=None; Secure`, and browsers may still block it under third-party cookie rules.

## 82: What happens when you use origin: true with credentials: true?

cors reflects whatever Origin the browser sends and allows credentials for it. Any website can then make a logged-in request to your API and read the response. This is a serious hole. Use an explicit allowlist with credentials.

## 83: How do you allow the Authorization header in CORS?

Add it to `allowedHeaders`. Without it, the browser's preflight asks for the header, and the response does not allow it, so the request fails.

```js
app.use(
  cors({
    origin: "https://app.example.com",
    allowedHeaders: ["Content-Type", "Authorization"],
  }),
);
```

## 84: How do you let the browser cache preflight results for longer?

Set `maxAge` to a larger number of seconds. Browsers cap the value, and Chromium-based browsers cap it at 7200 seconds (2 hours), so a larger number does not help. Use a value such as 600 to 7200 for most APIs.

## 85: How do you apply CORS to only one route?

Pass the middleware to that route. Handle its preflight too, because the preflight uses `OPTIONS` and does not reach a `GET` route.

```js
app.get(
  "/products",
  cors({ origin: "https://app.example.com" }),
  (req, res) => {
    res.json([]);
  },
);
```

## 86: How do you handle a preflight for one route in Express 5?

Add an `OPTIONS` route for the path with `cors` in front. In Express 5, the bare `*` path is not valid, so use a named wildcard such as `/{*splat}` if you need a catch-all.

```js
app.options("/api/{*splat}", cors({ origin: "https://app.example.com" }));
```

## 87: Why must cors come before the routes that handle OPTIONS?

If a route handles `OPTIONS` first and sends its own response, the CORS headers may be missing from that reply. Register `app.use(cors(...))` before the routes so it answers the preflight first.

## 88: What does preflightContinue do?

When `preflightContinue: true`, cors passes the preflight response to the next handler, so your own code can answer the `OPTIONS` request. The default is `false`, which means cors ends the response itself.

## 89: What is the Vary: Origin issue with CDNs?

If a CDN caches a response with `Access-Control-Allow-Origin` for one origin and no `Vary: Origin`, it can serve that response to another origin, which then fails the CORS check. cors adds `Vary: Origin` for this reason. Make sure the CDN is set to keep that header in its cache key.

## 90: How do you allow the browser to read a custom response header?

Use `exposedHeaders`. Without it, JavaScript can read only the standard safelisted headers, and custom headers appear as null.

```js
app.use(cors({ exposedHeaders: ["X-Total-Count", "X-Request-Id"] }));
```

## 91: Why do you set optionsSuccessStatus to 200 in some projects?

Some older browsers and legacy embedded clients do not handle a 204 response to a preflight. Setting `optionsSuccessStatus: 200` avoids that issue. Most modern browsers accept 204.

## 92: Why do CORS errors hide the real error from the server?

If an error response does not include the CORS headers, the browser blocks it and reports a CORS failure, not the status code. Put the cors middleware before the routes and the error handler, so error responses also carry the headers.

## 93: Where should app.use(cors()) go relative to the error handler?

Register it before the routes and before the error handler. Headers set by earlier middleware are still present when the error handler sends its response, so the error reply can carry the CORS headers.

## 94: How do you test CORS and Helmet with supertest?

Send the `Origin` header in the test request and check the response headers. For a preflight, send an `OPTIONS` request with `Access-Control-Request-Method`.

```js
import request from "supertest";

const res = await request(app)
  .get("/api/items")
  .set("Origin", "https://app.example.com");

console.log(res.headers["access-control-allow-origin"]);
```

## 95: How do you test a preflight request?

Send an `OPTIONS` request with the `Origin` and `Access-Control-Request-Method` headers, then check the status and the allow headers.

```js
const res = await request(app)
  .options("/api/items")
  .set("Origin", "https://app.example.com")
  .set("Access-Control-Request-Method", "POST")
  .set("Access-Control-Request-Headers", "Content-Type");

console.log(res.status, res.headers["access-control-allow-methods"]);
```

## 96: Why does a CORS-enabled WebSocket still need an origin check?

Browsers do not apply the CORS rules to WebSocket handshakes. The server must check the `Origin` header itself, or any site can open a socket with the user's cookies. Reject sockets from origins you do not trust.

## 97: What does a page on file:// or a sandboxed iframe send as the Origin?

These pages can send the string `null` as the origin. Do not allow `null` in your allowlist unless you know you need it, because an attacker can create a sandboxed page that sends the same value.

## 98: How do you allow all subdomains of a site in cors?

Use a regular expression anchored at the start and end, for example `/^https:\/\/([a-z0-9-]+\.)?example\.com$/`. Make sure the pattern matches only the scheme and the domain you intend.

## 99: Why does a Vite or React dev server often break after adding Helmet?

The default CSP blocks the inline scripts and websocket connections the dev tooling uses for hot reload. Add the dev server origin to `connect-src` and allow `ws:` or the dev host in the policy, or apply the strict CSP only to production.

```js
const isDev = process.env.NODE_ENV !== "production";

app.use(
  helmet({
    contentSecurityPolicy: isDev ? false : undefined,
  }),
);
```

## 100: What is the trust proxy setting for, and does it matter for HSTS?

Behind a reverse proxy, Express sees plain HTTP unless you tell it to trust the proxy's `X-Forwarded-Proto` header. Set `app.set('trust proxy', 1)` so `req.secure` is correct. This matters for secure cookies and for any logic that checks whether the request came over HTTPS. HSTS itself is sent by the response, so the proxy path still needs to serve HTTPS to users.

# Advanced Questions (101-150)

## 101: How does a browser decide whether a request needs a preflight?

The browser sends a preflight when the request is not a simple request. That means a method other than `GET`, `HEAD` or `POST`, a header outside the CORS-safelisted set (such as `Authorization` or a custom `X-` header), or a `Content-Type` other than the three safelisted values. The check happens in the browser before any bytes leave, so the server only sees the preflight if the rules require one.

## 102: Which Content-Type values are CORS-safelisted?

They are `application/x-www-form-urlencoded`, `multipart/form-data` and `text/plain`. A POST with `application/json` is not safelisted, so it always triggers a preflight. This is why a JSON API almost always has preflight traffic.

## 103: Why does a credentialed request need a separate preflight check on the server?

The preflight response must include the exact origin, the allowed methods and the allowed headers. It must also include `Access-Control-Allow-Credentials: true` if the real request sends cookies. The browser checks the preflight first, so a missing header there blocks the real request even if the server would handle it correctly.

## 104: What is Private Network Access, and how does it interact with CORS?

Private Network Access is a browser rule that blocks public sites from calling private addresses such as `192.168.x.x` or `localhost`. Browsers may send a preflight with `Access-Control-Request-Private-Network: true`, and the server must answer with `Access-Control-Allow-Private-Network: true`. Without this, a public site cannot reach a local dev server from the browser.

## 105: Why is a CSP with a nonce safer than an allowlist of domains?

A domain allowlist trusts every script on that domain. If an attacker finds a JSONP endpoint or an old library on an allowed domain, the attacker can run code through it. A nonce works on a per-response basis, so an injected script without the nonce does not run, even if its domain is not listed.

## 106: What does 'strict-dynamic' do in CSP?

With a nonce or hash in `script-src`, `'strict-dynamic'` tells the browser to trust scripts that a trusted script loads, and to ignore host-based allowlist entries. This makes the policy work for apps that load scripts dynamically. Combined with a nonce, it removes the need to list every CDN domain.

```js
scriptSrc: ["'strict-dynamic'", (req, res) => `'nonce-${res.locals.cspNonce}'`],
```

Browsers that do not support `strict-dynamic` ignore it and use the other sources, so keep a fallback in mind.

## 107: Why does 'unsafe-inline' get ignored when a nonce is present?

Browsers that support nonces disable `'unsafe-inline'` in that directive once a nonce or hash is present. This is by design, because the nonce is the stricter control. The `'unsafe-inline'` keyword still works in older browsers that do not understand nonces, so it can act as a fallback.

## 108: What is Trusted Types, and how does CSP enable it?

Trusted Types is a browser API that blocks unsafe strings from reaching DOM sinks such as `innerHTML` unless they pass a policy. A CSP directive, `require-trusted-types-for 'script'`, turns the check on. It addresses DOM-based XSS, which a script-src policy alone cannot stop, because the attack comes from the page's own code.

## 109: How do you add the Trusted Types directive with Helmet?

Add the directive to the CSP object. Helmet passes the directive name through, so it works like any other.

```js
app.use(
  helmet({
    contentSecurityPolicy: {
      directives: {
        requireTrustedTypesFor: ["'script'"],
      },
    },
  }),
);
```

Test it in report-only mode first, because older front-end libraries may break under it.

## 110: Why can a CSP with JSONP endpoints on an allowed domain be bypassed?

A JSONP endpoint returns code that the browser runs as a script from an allowed source. An attacker can point a script tag at that endpoint with a callback name that runs arbitrary code. This is why allowlists of big CDN domains are weak. Prefer nonces or hashes, and remove JSONP where you can.

## 111: What is the difference between a CSP hash and a nonce for inline scripts?

A hash is the base64 digest of the exact script content, and it lets an inline script run if its text matches. A nonce is a random value sent in the header and in the HTML. Hashes suit static pages, because the content does not change. Nonces suit pages rendered per request, because the server can change the script without updating the header.

## 112: Why can a nonce break HTML caching?

A nonce must change for each response. If a CDN caches the HTML page, every visitor gets the same nonce, which defeats the purpose. Cache the HTML only if the nonce is not used, or use hashes for the cached pages, or skip the CDN cache for the HTML and cache the assets instead.

## 113: How should you roll out a strict CSP to an existing app?

Start with `Content-Security-Policy-Report-Only` and collect violation reports. Fix the inline code and third-party sources the reports show. Then switch to enforcing mode and keep the report endpoint running to catch regressions. Doing it in one step usually breaks the app.

## 114: What is the risk of a CSP that allows 'self' on a site with user-uploaded files?

An attacker can upload a file that is a valid script under your own origin, such as a JavaScript file in an uploads folder. The CSP then allows it because it comes from `'self'`. Serve uploads from a separate domain, set a strict Content-Type, and use `X-Content-Type-Options: nosniff`.

## 115: How does Cross-Origin-Opener-Policy help with Spectre-style attacks?

COOP cuts the link between the page and cross-origin windows, so other sites cannot hold a reference to the page's window. Combined with COEP, the page becomes cross-origin isolated. Only then can the browser offer high-resolution timers and `SharedArrayBuffer`, which were limited because they helped Spectre-style side-channel attacks.

## 116: How do you check whether a page is cross-origin isolated?

Read the global `crossOriginIsolated` value in the browser console. It is `true` only when COOP and COEP are both set correctly and every subresource passes the COEP check.

```js
console.log(crossOriginIsolated);
```

## 117: What is the difference between Cross-Origin-Resource-Policy and CORS?

CORP is checked on no-cors subresource loads, such as images, scripts and styles loaded with a tag, and it says who may embed the resource. CORS governs whether JavaScript can read a response from fetch or XHR. A resource can have a CORP header and still need a CORS header when it is read in code.

## 118: How does Sec-Fetch-Site help with cross-site request forgery (CSRF)?

Browsers send `Sec-Fetch-Site`, `Sec-Fetch-Mode` and `Sec-Fetch-Dest` on each request. A server can reject requests whose `Sec-Fetch-Site` is `cross-site` when the route should only serve its own UI. This is a useful defense that does not depend on CORS, and it works with older clients that still send these headers.

## 119: Does CORS stop CSRF?

Not on its own. A simple POST form from another site is sent by the browser without a preflight, and the server still processes it, even though the attacker cannot read the response. CORS protects reads, not writes. For CSRF, use SameSite cookies, anti-CSRF tokens or the `Sec-Fetch-Site` check.

## 120: Why is reflecting the request origin dangerous when combined with credentials?

Reflection means the server copies whatever Origin it receives into `Access-Control-Allow-Origin`. With credentials, that lets any site read private responses in the logged-in user's browser. An attacker only needs to host a page that calls your API. Validate the origin against a fixed list instead.

## 121: How does a null origin attack work?

A sandboxed iframe or a `data:` URL can make a request with the origin `null`. If the server allows `null` with credentials, the attacker's page can read private data from a logged-in user. Never allow `null` together with credentials.

## 122: How do CDN and proxy caches interact with the Vary header?

A cache stores one response per key, and the key usually includes the URL and some headers. If `Vary: Origin` is missing or dropped by the proxy, the cache may return the wrong `Access-Control-Allow-Origin` to another origin. Also check that the proxy keeps the `Vary` header when it adds its own `Vary` values, such as `Accept-Encoding` for compressed responses, because a replaced header loses `Origin`.

## 123: What goes wrong if both Helmet and nginx set the same CSP header?

Browsers combine multiple CSP headers, and each one applies as a separate policy. A resource must pass all of them, so a conflicting nginx policy can block scripts that your app allows. The same applies to duplicate `Access-Control-Allow-Origin` headers, which make the browser reject the response. Set each header in one place.

## 124: How do you avoid duplicate CORS headers behind a reverse proxy?

Pick one layer to add CORS headers, usually the app, and remove the matching directives from the proxy config. If both layers add the header, the browser sees two values and reports an error. Check the response with `curl -I` through the proxy to confirm there is only one.

## 125: Why must trust proxy be set carefully?

Setting `trust proxy` to `true` makes Express believe any `X-Forwarded-For` value sent by a client. That can break rate limits and IP-based checks. Set it to the number of proxy hops you control, so only the real proxy's headers are trusted.

```js
app.set("trust proxy", 1);
```

## 126: How would you design a CORS policy for a public API and a private dashboard on the same backend?

Use two rules. The public, read-only routes can use `origin: '*'` without credentials, so any site can read them. The private routes use an exact allowlist, `credentials: true`, `Vary: Origin` and a short `maxAge`. Mount them on different paths or subdomains, so one policy does not leak into the other.

```js
app.use("/public", cors());
app.use(
  "/dashboard",
  cors({ origin: ["https://dash.example.com"], credentials: true }),
);
```

Check that the private routes never fall through to the public one by mistake.

## 127: Why can a valid origin allowlist still fail in production?

Common causes are a missing scheme, a trailing slash, a different port, or a CDN domain used for the page. An origin is scheme, host and port, so `https://app.example.com/` with a slash does not match the string `https://app.example.com` in the list. Log the rejected origins during rollout and compare them to the list.

## 128: How would you handle a CORS allowlist that changes at runtime?

Store the list in a database or a config service, cache it in memory for a short time such as 60 seconds, and refresh it in the background. Use the cache in the origin function. A cold cache on every preflight adds latency, and a stale cache may keep a removed origin active for a while, so pick the cache time based on how fast you need removals to take effect.

## 129: What are the security risks of a Helmet CSP that uses report-only mode in production forever?

Report-only mode does not block anything. An attacker's injected script still runs, and the only effect is a report. Use report-only for rollout and then enforce. Leaving it on permanently gives you logs and no protection.

## 130: How does Helmet affect embedding your page in an iframe for a partner integration?

The default `X-Frame-Options: SAMEORIGIN` and CSP `frame-ancestors 'self'` block the partner from embedding the page. To allow one partner, set `frame-ancestors` to `'self' https://partner.example.com` and remove or relax `X-Frame-Options`, because `X-Frame-Options` cannot list multiple origins. Test in each target browser, since older ones only use `X-Frame-Options`.

## 131: What is the trade-off of setting HSTS preload and a long max-age?

A long max-age means that once a browser receives the header, it uses HTTPS for the host until the time runs out, even if you later drop HTTPS. The preload list makes that decision earlier, before any visit. If you move a subdomain back to HTTP, users may be unable to connect. Roll out in steps: short max-age first, then a year, then `includeSubDomains`, then `preload`.

## 132: How would you handle a third-party script that needs inline code?

Ask the vendor for a version that uses an external file or supports nonces. If that is not possible, compute the hash of the inline code and add it to `script-src`. Pin the hash to a specific version, because a vendor update changes the hash and breaks the page. Keep a test in CI that fails when the hash no longer matches.

## 133: Why might a hash-based CSP break after a build step?

A bundler or minifier changes the inline script text, so the hash no longer matches. Generate hashes from the final build output, not the source file. Some tools inject small inline scripts at build time, so the build must emit the hash list alongside the bundle.

## 134: How do Helmet headers apply to responses from a serverless function?

Helmet runs inside the function, so it sets headers only for responses that pass through Express. Static assets served by a CDN, or error pages created by the platform, do not get the headers. Set the headers at the CDN or platform layer for those paths, and make sure the two sources do not disagree.

## 135: How do you test that every response from your app has the expected security headers?

Write an integration test that requests key routes and checks the headers, including error responses and static files. Use supertest, and keep the list of expected headers in one place.

```js
const res = await request(app).get("/");
expect(res.headers["x-content-type-options"]).toBe("nosniff");
expect(res.headers["content-security-policy"]).toContain("default-src 'self'");
```

Also test a route that throws, because an error handler can skip middleware that a normal route runs.

## 136: What is a good way to find overly broad CORS responses in production?

Log the `Origin` value and the response decision for each request, then count the origins that receive `Access-Control-Allow-Origin` with credentials. Review unexpected entries. Combine it with a periodic check that calls the API with a fake origin and confirms the response does not reflect it.

## 137: How does CORS interact with a service worker?

A service worker intercepts fetch requests from the page, so the browser checks CORS on the response the service worker returns. An opaque response from a no-cors request cannot be read, and caching such a response hides the CORS error. Check the headers on the original server response when debugging.

## 138: What is an opaque response, and how does it relate to CORS?

An opaque response comes from a no-cors request to another origin. The page can use it for images or scripts, but it cannot read the status or body. The browser creates it instead of a CORS error. If you see a status of 0 in JavaScript, the request was probably no-cors or blocked by CORS.

## 139: How would you migrate from a permissive CORS setup to an allowlist without breaking clients?

First log the origins that call the API today. Add them to the allowlist, then turn on the new check in a mode that only logs rejections. After a review period, enforce the allowlist. Keep the old origins for one release if partners use the API from unknown sites.

## 140: How does Helmet's Origin-Agent-Cluster header relate to site isolation?

It asks the browser to put the origin in its own agent cluster, which can run in a separate process. It helps isolate the origin's JavaScript objects from other origins on the same site. It is a hint, so browsers may ignore it, and it does not replace COOP or CORP.

## 141: What happens if a route sends its own Access-Control-Allow-Origin header and cors also sends one?

The cors middleware uses `res.setHeader`, which replaces any value set earlier. The final result then depends on middleware order, and a manual header that conflicts with cors can cause the browser to reject the response. Choose one place for the logic, usually the cors middleware, and remove manual header writes.

## 142: What is the trade-off between a short and long maxAge for preflight?

A long max-age reduces preflight requests and speeds up the app, but a removed origin or changed method list stays cached in the browser until the time runs out. A short max-age picks up changes quickly but adds more preflight traffic. Most APIs use a few minutes to a couple of hours.

## 143: How would you investigate a report that a page works in Chrome but fails in Safari with a CORS error?

Compare the request and response headers in both browsers, including the preflight. Check that the `Origin` value and the `Access-Control-Allow-Headers` response match what each browser sends. Check cookie and third-party storage rules too, since browsers differ in how they handle third-party cookies.

## 144: How do you handle CORS for file downloads that the browser must save with a custom name?

A download with `fetch` needs `Access-Control-Expose-Headers` to read `Content-Disposition`, because that header is not safelisted. Expose it in cors, then read it in code. Otherwise the file saves under a generic name.

```js
app.use(
  cors({
    origin: "https://app.example.com",
    exposedHeaders: ["Content-Disposition"],
  }),
);
```

## 145: How do Helmet defaults interact with embedded PDF or video content from another origin?

The default CORP `same-origin` can block embedded resources from another origin. A PDF or video loaded by a tag from a CDN may fail. Set `crossOriginResourcePolicy` to `cross-origin` for those public assets, and check that the CSP `media-src` and `object-src` directives allow the source.

## 146: What is the risk of allowing data: or blob: URLs in the CSP?

A `data:` source lets an attacker embed content directly in a page, and some attack payloads use it for scripts or frames. A `blob:` source can run scripts created in the page. Allow them only for the directives that need them, such as `img-src data:`, and never in `script-src`.

## 147: How would you add a new security header that Helmet does not provide?

Set it yourself with `res.setHeader` in a small middleware, and register it after Helmet. For example, Helmet does not set `Permissions-Policy` by default, so you write that header. Keep the logic in one file so the header set is easy to review.

```js
app.use((req, res, next) => {
  res.setHeader("Permissions-Policy", "camera=(), microphone=()");
  next();
});
```

## 148: How do you decide between a CSP nonce and a hash for a server-rendered page?

Use nonces when the server renders per request and the inline scripts depend on request data. Use hashes when the inline scripts are fixed and the page is cached. Nonces need per-response generation and cannot be cached by a shared cache. Hashes need a build step that keeps them in sync with the code.

## 149: What would you check first if a user reports that a logged-in API request is rejected after a deploy?

Check the response headers for the failing request, including the preflight. Compare the origin with the allowlist, check `Access-Control-Allow-Credentials`, and check whether a proxy or CDN removed or duplicated the headers. Confirm the cookie is sent with `SameSite` rules in mind. Log the request origin and the decision, so the next report is faster to solve.

## 150: What is a sound default setup for a new Express 5 API that serves a React front end on another origin?

Use `helmet()` at the top of the app, and set the CSP for the API's JSON responses, which rarely need a broad policy. Use an exact origin allowlist in `cors` with `credentials: true` only if the front end uses cookies, add `Vary: Origin` through cors, and expose only the custom headers the client reads. Set a moderate `maxAge`, and test the preflight and error responses in CI. Review the setup when the front end domain changes.
