# Netlify Interview Questions and Answers

_Last updated: December 6, 2026_

This file has 150 Netlify interview questions and answers: 50 easy, 50 moderate and 50 advanced. The answers follow the Netlify platform as it works in late 2026, including the current Functions API (the `(req, context)` style that returns a web `Response`), Edge Functions, Netlify Blobs and Netlify Database. Code examples use JavaScript and Node.js.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Netlify?](#1-what-is-netlify)
- [2: What kind of projects can you host on Netlify?](#2-what-kind-of-projects-can-you-host-on-netlify)
- [3: What is the Jamstack and how is Netlify related to it?](#3-what-is-the-jamstack-and-how-is-netlify-related-to-it)
- [4: How do you deploy a site to Netlify for the first time?](#4-how-do-you-deploy-a-site-to-netlify-for-the-first-time)
- [5: Which Git providers does Netlify support?](#5-which-git-providers-does-netlify-support)
- [6: What is Netlify Drop?](#6-what-is-netlify-drop)
- [7: What is the build command?](#7-what-is-the-build-command)
- [8: What is the publish directory?](#8-what-is-the-publish-directory)
- [9: What is netlify.toml?](#9-what-is-netlifytoml)
- [10: What is a deploy in Netlify?](#10-what-is-a-deploy-in-netlify)
- [11: What does an atomic deploy mean?](#11-what-does-an-atomic-deploy-mean)
- [12: What is an immutable deploy?](#12-what-is-an-immutable-deploy)
- [13: How do you roll back a deploy?](#13-how-do-you-roll-back-a-deploy)
- [14: What is a Deploy Preview?](#14-what-is-a-deploy-preview)
- [15: What is a branch deploy?](#15-what-is-a-branch-deploy)
- [16: What is the production branch?](#16-what-is-the-production-branch)
- [17: What are deploy contexts?](#17-what-are-deploy-contexts)
- [18: What is the default Netlify subdomain?](#18-what-is-the-default-netlify-subdomain)
- [19: How do you add a custom domain?](#19-how-do-you-add-a-custom-domain)
- [20: Does Netlify provide HTTPS?](#20-does-netlify-provide-https)
- [21: What is Netlify DNS?](#21-what-is-netlify-dns)
- [22: What is the _redirects file?](#22-what-is-the-_redirects-file)
- [23: How do you set up redirects in netlify.toml?](#23-how-do-you-set-up-redirects-in-netlifytoml)
- [24: What is the difference between a redirect and a rewrite?](#24-what-is-the-difference-between-a-redirect-and-a-rewrite)
- [25: How do you make a single page app work with client-side routing?](#25-how-do-you-make-a-single-page-app-work-with-client-side-routing)
- [26: How do you show a custom 404 page?](#26-how-do-you-show-a-custom-404-page)
- [27: What is the _headers file?](#27-what-is-the-_headers-file)
- [28: What are Netlify Functions?](#28-what-are-netlify-functions)
- [29: Where do you put function files?](#29-where-do-you-put-function-files)
- [30: How do you write a simple Netlify Function?](#30-how-do-you-write-a-simple-netlify-function)
- [31: How do you give a function a nicer URL?](#31-how-do-you-give-a-function-a-nicer-url)
- [32: What are Edge Functions?](#32-what-are-edge-functions)
- [33: What is the main difference between Functions and Edge Functions?](#33-what-is-the-main-difference-between-functions-and-edge-functions)
- [34: What is Netlify Forms?](#34-what-is-netlify-forms)
- [35: How do you protect Netlify Forms from spam?](#35-how-do-you-protect-netlify-forms-from-spam)
- [36: What is the Netlify CLI?](#36-what-is-the-netlify-cli)
- [37: What does netlify dev do?](#37-what-does-netlify-dev-do)
- [38: How do you deploy with the CLI?](#38-how-do-you-deploy-with-the-cli)
- [39: How do you set environment variables on Netlify?](#39-how-do-you-set-environment-variables-on-netlify)
- [40: How do you read environment variables in a function?](#40-how-do-you-read-environment-variables-in-a-function)
- [41: Which environment variables does Netlify set automatically during a build?](#41-which-environment-variables-does-netlify-set-automatically-during-a-build)
- [42: How do you choose the Node.js version for builds?](#42-how-do-you-choose-the-nodejs-version-for-builds)
- [43: What is a build hook?](#43-what-is-a-build-hook)
- [44: What are deploy notifications?](#44-what-are-deploy-notifications)
- [45: What is a Netlify team?](#45-what-is-a-netlify-team)
- [46: What does Netlify's CDN do for your site?](#46-what-does-netlifys-cdn-do-for-your-site)
- [47: What is the Netlify Image CDN?](#47-what-is-the-netlify-image-cdn)
- [48: What is Netlify Blobs?](#48-what-is-netlify-blobs)
- [49: What is the build log and why is it useful?](#49-what-is-the-build-log-and-why-is-it-useful)
- [50: What does "Clear cache and deploy site" do?](#50-what-does-clear-cache-and-deploy-site-do)

### Moderate Questions (51-100)

- [51: What does the context object in a function give you?](#51-what-does-the-context-object-in-a-function-give-you)
- [52: How do you use route parameters in a function path?](#52-how-do-you-use-route-parameters-in-a-function-path)
- [53: How do you limit a function to certain HTTP methods?](#53-how-do-you-limit-a-function-to-certain-http-methods)
- [54: What is preferStatic in function config?](#54-what-is-preferstatic-in-function-config)
- [55: What are the main limits of Netlify Functions?](#55-what-are-the-main-limits-of-netlify-functions)
- [56: What is a background function?](#56-what-is-a-background-function)
- [57: What is a scheduled function?](#57-what-is-a-scheduled-function)
- [58: How do you test a scheduled function locally?](#58-how-do-you-test-a-scheduled-function-locally)
- [59: What are event-triggered functions?](#59-what-are-event-triggered-functions)
- [60: How do you write an edge function?](#60-how-do-you-write-an-edge-function)
- [61: How do you redirect users by country with an edge function?](#61-how-do-you-redirect-users-by-country-with-an-edge-function)
- [62: Can you do country redirects without an edge function?](#62-can-you-do-country-redirects-without-an-edge-function)
- [63: How do you proxy API requests through Netlify?](#63-how-do-you-proxy-api-requests-through-netlify)
- [64: What is shadowing in Netlify redirects?](#64-what-is-shadowing-in-netlify-redirects)
- [65: In what order are redirect rules applied?](#65-in-what-order-are-redirect-rules-applied)
- [66: How do you use placeholders and splats in redirects?](#66-how-do-you-use-placeholders-and-splats-in-redirects)
- [67: How do you match query parameters in a redirect?](#67-how-do-you-match-query-parameters-in-a-redirect)
- [68: How do you set headers in netlify.toml?](#68-how-do-you-set-headers-in-netlifytoml)
- [69: Why should you be careful with long cache headers on Netlify?](#69-why-should-you-be-careful-with-long-cache-headers-on-netlify)
- [70: How do you control CDN caching for function responses?](#70-how-do-you-control-cdn-caching-for-function-responses)
- [71: What does stale-while-revalidate do on Netlify?](#71-what-does-stale-while-revalidate-do-on-netlify)
- [72: How do you purge cached content on demand?](#72-how-do-you-purge-cached-content-on-demand)
- [73: How do you store and read data with Netlify Blobs?](#73-how-do-you-store-and-read-data-with-netlify-blobs)
- [74: What is the difference between a site-wide store and a deploy store in Blobs?](#74-what-is-the-difference-between-a-site-wide-store-and-a-deploy-store-in-blobs)
- [75: How do you upload a user's file to Netlify Blobs?](#75-how-do-you-upload-a-users-file-to-netlify-blobs)
- [76: What is Netlify Database?](#76-what-is-netlify-database)
- [77: How are environment variable scopes used?](#77-how-are-environment-variable-scopes-used)
- [78: How do you give different values to a variable per context?](#78-how-do-you-give-different-values-to-a-variable-per-context)
- [79: What happens when a variable is marked as secret?](#79-what-happens-when-a-variable-is-marked-as-secret)
- [80: What is secrets scanning?](#80-what-is-secrets-scanning)
- [81: How do you stop Netlify from building when nothing relevant changed?](#81-how-do-you-stop-netlify-from-building-when-nothing-relevant-changed)
- [82: How do you set up a monorepo project on Netlify?](#82-how-do-you-set-up-a-monorepo-project-on-netlify)
- [83: What are Netlify build plugins?](#83-what-are-netlify-build-plugins)
- [84: How do you write a simple local build plugin?](#84-how-do-you-write-a-simple-local-build-plugin)
- [85: How does Netlify deploy a Next.js app?](#85-how-does-netlify-deploy-a-nextjs-app)
- [86: How do you deploy Astro or SvelteKit with server rendering on Netlify?](#86-how-do-you-deploy-astro-or-sveltekit-with-server-rendering-on-netlify)
- [87: How do forms work when the page is rendered by JavaScript?](#87-how-do-forms-work-when-the-page-is-rendered-by-javascript)
- [88: How do you submit a Netlify form with fetch?](#88-how-do-you-submit-a-netlify-form-with-fetch)
- [89: What do you need to do before Netlify starts detecting forms?](#89-what-do-you-need-to-do-before-netlify-starts-detecting-forms)
- [90: How do you protect a site or deploy previews with a password?](#90-how-do-you-protect-a-site-or-deploy-previews-with-a-password)
- [91: How do you run A/B tests with Netlify split testing?](#91-how-do-you-run-ab-tests-with-netlify-split-testing)
- [92: How do you read function logs?](#92-how-do-you-read-function-logs)
- [93: How do you link a local folder to an existing Netlify project?](#93-how-do-you-link-a-local-folder-to-an-existing-netlify-project)
- [94: How do you configure netlify dev for your framework?](#94-how-do-you-configure-netlify-dev-for-your-framework)
- [95: How do you write a function in TypeScript?](#95-how-do-you-write-a-function-in-typescript)
- [96: What is Lambda compatibility mode?](#96-what-is-lambda-compatibility-mode)
- [97: How do you include extra files in a function bundle?](#97-how-do-you-include-extra-files-in-a-function-bundle)
- [98: How do you allow remote images in the Image CDN?](#98-how-do-you-allow-remote-images-in-the-image-cdn)
- [99: How do you trigger a deploy from GitHub Actions instead of Netlify's Git integration?](#99-how-do-you-trigger-a-deploy-from-github-actions-instead-of-netlifys-git-integration)
- [100: What is Netlify Identity and what should you use today?](#100-what-is-netlify-identity-and-what-should-you-use-today)

### Advanced Questions (101-150)

- [101: What happens to a request on Netlify, step by step?](#101-what-happens-to-a-request-on-netlify-step-by-step)
- [102: How does Netlify upload only changed files on a deploy?](#102-how-does-netlify-upload-only-changed-files-on-a-deploy)
- [103: Why are rollbacks on Netlify fast and safe?](#103-why-are-rollbacks-on-netlify-fast-and-safe)
- [104: What are the downsides of atomic, immutable deploys for single page apps?](#104-what-are-the-downsides-of-atomic-immutable-deploys-for-single-page-apps)
- [105: How would you design a cache strategy for an SSR page that shows product data?](#105-how-would-you-design-a-cache-strategy-for-an-ssr-page-that-shows-product-data)
- [106: What does the durable directive do?](#106-what-does-the-durable-directive-do)
- [107: How do you cache different versions of a response for the same URL?](#107-how-do-you-cache-different-versions-of-a-response-for-the-same-url)
- [108: Why is varying on all query parameters usually a bad idea?](#108-why-is-varying-on-all-query-parameters-usually-a-bad-idea)
- [109: Can edge function responses be cached?](#109-can-edge-function-responses-be-cached)
- [110: How does context.next() affect performance in an edge function?](#110-how-does-contextnext-affect-performance-in-an-edge-function)
- [111: How do you handle errors in edge functions so the site stays up?](#111-how-do-you-handle-errors-in-edge-functions-so-the-site-stays-up)
- [112: How do you exclude paths from a wide edge function?](#112-how-do-you-exclude-paths-from-a-wide-edge-function)
- [113: How do you use npm packages in edge functions?](#113-how-do-you-use-npm-packages-in-edge-functions)
- [114: What limits apply to edge functions?](#114-what-limits-apply-to-edge-functions)
- [115: How would you check authentication at the edge?](#115-how-would-you-check-authentication-at-the-edge)
- [116: What is a signed proxy redirect?](#116-what-is-a-signed-proxy-redirect)
- [117: How do you verify outgoing webhooks from Netlify?](#117-how-do-you-verify-outgoing-webhooks-from-netlify)
- [118: How do you rate limit an endpoint on Netlify?](#118-how-do-you-rate-limit-an-endpoint-on-netlify)
- [119: How would you add a Content Security Policy with nonces?](#119-how-would-you-add-a-content-security-policy-with-nonces)
- [120: How do you keep secrets from leaking into the client bundle?](#120-how-do-you-keep-secrets-from-leaking-into-the-client-bundle)
- [121: What consistency does Netlify Blobs give you?](#121-what-consistency-does-netlify-blobs-give-you)
- [122: How do you avoid lost updates when two requests write the same blob?](#122-how-do-you-avoid-lost-updates-when-two-requests-write-the-same-blob)
- [123: When would you choose Blobs over Netlify Database?](#123-when-would-you-choose-blobs-over-netlify-database)
- [124: How do you run a transaction with Netlify Database?](#124-how-do-you-run-a-transaction-with-netlify-database)
- [125: Why is SQL injection less likely with db.sql, and when can it still happen?](#125-why-is-sql-injection-less-likely-with-dbsql-and-when-can-it-still-happen)
- [126: What are cold starts and how do you reduce them in Netlify Functions?](#126-what-are-cold-starts-and-how-do-you-reduce-them-in-netlify-functions)
- [127: How do you choose the region for functions?](#127-how-do-you-choose-the-region-for-functions)
- [128: How do you stream a response from a function?](#128-how-do-you-stream-a-response-from-a-function)
- [129: What does context.waitUntil do and when do you use it?](#129-what-does-contextwaituntil-do-and-when-do-you-use-it)
- [130: How do you make background functions safe to retry?](#130-how-do-you-make-background-functions-safe-to-retry)
- [131: How would you process a job that takes longer than 15 minutes?](#131-how-would-you-process-a-job-that-takes-longer-than-15-minutes)
- [132: How do you trigger a scheduled function more than once a minute or at exact times?](#132-how-do-you-trigger-a-scheduled-function-more-than-once-a-minute-or-at-exact-times)
- [133: How do functions in deploy previews interact with production data?](#133-how-do-functions-in-deploy-previews-interact-with-production-data)
- [134: How do you keep deploy previews from being indexed by search engines?](#134-how-do-you-keep-deploy-previews-from-being-indexed-by-search-engines)
- [135: How do you build a canary or gradual rollout on Netlify?](#135-how-do-you-build-a-canary-or-gradual-rollout-on-netlify)
- [136: How do you decide which deploy context a build is running in from code?](#136-how-do-you-decide-which-deploy-context-a-build-is-running-in-from-code)
- [137: How does build caching work and how can a plugin use it?](#137-how-does-build-caching-work-and-how-can-a-plugin-use-it)
- [138: A build works locally but fails on Netlify. How do you debug it?](#138-a-build-works-locally-but-fails-on-netlify-how-do-you-debug-it)
- [139: How do you speed up slow builds on a large site?](#139-how-do-you-speed-up-slow-builds-on-a-large-site)
- [140: How do monorepos with several Netlify projects avoid rebuilding everything?](#140-how-do-monorepos-with-several-netlify-projects-avoid-rebuilding-everything)
- [141: How do framework adapters talk to Netlify?](#141-how-do-framework-adapters-talk-to-netlify)
- [142: What happens when a function and a redirect rule match the same path?](#142-what-happens-when-a-function-and-a-redirect-rule-match-the-same-path)
- [143: How would you serve a multi-tenant site where each customer has their own domain?](#143-how-would-you-serve-a-multi-tenant-site-where-each-customer-has-their-own-domain)
- [144: How do you automate Netlify with its API?](#144-how-do-you-automate-netlify-with-its-api)
- [145: How do you call AI models from a Netlify function without managing API keys?](#145-how-do-you-call-ai-models-from-a-netlify-function-without-managing-api-keys)
- [146: How do you observe performance and errors in production on Netlify?](#146-how-do-you-observe-performance-and-errors-in-production-on-netlify)
- [147: A site suddenly uses a lot of bandwidth or function calls. How do you investigate?](#147-a-site-suddenly-uses-a-lot-of-bandwidth-or-function-calls-how-do-you-investigate)
- [148: What are the trade-offs of hosting on Netlify compared to running your own servers?](#148-what-are-the-trade-offs-of-hosting-on-netlify-compared-to-running-your-own-servers)
- [149: How would you migrate a site from another host to Netlify with no downtime?](#149-how-would-you-migrate-a-site-from-another-host-to-netlify-with-no-downtime)
- [150: Design a Netlify setup for an e-commerce site with a headless CMS.](#150-design-a-netlify-setup-for-an-e-commerce-site-with-a-headless-cms)

---

# Easy Questions (1-50)

## 1: What is Netlify?

Netlify is a platform for building, deploying and hosting web projects. You connect a Git repository, Netlify runs your build command, and it puts the output on its global CDN. On top of static hosting it gives you serverless functions, edge functions, form handling, a key-value store (Blobs), a Postgres database, image resizing and deploy previews for pull requests.

## 2: What kind of projects can you host on Netlify?

Any project that builds to static files works out of the box: plain HTML, React, Vue, Angular or Svelte single page apps, and static site generators like Hugo, Eleventy or Astro. Projects that need a server, like Next.js, Nuxt, SvelteKit, Remix or Astro with SSR, also work because Netlify turns their server parts into functions and edge functions through framework adapters.

## 3: What is the Jamstack and how is Netlify related to it?

Jamstack is an approach where the front end is pre-built into static files and served from a CDN, and dynamic parts come from JavaScript calling APIs. Netlify coined the term and built its platform around it. Today Netlify also supports server rendering, so the term matters less, but the idea of pre-building as much as possible and serving it from the edge is still how most Netlify projects work.

## 4: How do you deploy a site to Netlify for the first time?

The common way is to log in to the Netlify dashboard, choose "Add new project", pick "Import an existing project" and connect your Git provider. You select the repository and branch, check the build command and publish directory that Netlify detected, and click deploy. After that, every push to the branch triggers a new build and deploy.

## 5: Which Git providers does Netlify support?

Netlify connects to GitHub, GitLab, Bitbucket and Azure DevOps. Self-hosted GitHub Enterprise and GitLab are supported on higher plans. If you don't use Git at all, you can still deploy with the Netlify CLI or by dragging a folder into the browser.

## 6: What is Netlify Drop?

Netlify Drop is a page (app.netlify.com/drop) where you drag and drop a folder with your built site, and Netlify publishes it right away. There is no build step and no Git connection. It is handy for quick demos or for people who don't use Git, but it doesn't give you automatic deploys on push.

## 7: What is the build command?

The build command is the shell command Netlify runs to turn your source code into files it can serve, for example `npm run build` or `hugo`. Netlify runs it in a Linux build container after installing dependencies. If the command exits with a non-zero code, the deploy fails and the current live site stays as it was.

## 8: What is the publish directory?

The publish directory is the folder that holds the final built files that Netlify uploads to the CDN, such as `dist`, `build` or `public`. Only files in this folder are served. A common mistake is pointing it at the wrong folder, which leads to a "Page not found" on every URL.

## 9: What is netlify.toml?

`netlify.toml` is a config file you put in the root of the repository (or the base directory). It holds build settings, environment variables, redirects, headers, function settings, plugins and per-context settings. Settings in the file override the ones in the Netlify UI, and because it lives in Git, changes are reviewed and versioned like code.

```toml
[build]
  command = "npm run build"
  publish = "dist"

[build.environment]
  NODE_VERSION = "22"
```

## 10: What is a deploy in Netlify?

A deploy is one complete, uploaded version of your site. Every build creates a new deploy with its own ID and its own unique URL. Netlify keeps old deploys, so you can open any of them, compare them, or publish an older one again.

## 11: What does an atomic deploy mean?

An atomic deploy means the new version goes live all at once. Netlify uploads every file of the new deploy first, and only when everything is ready does it switch traffic to it. Visitors never see a mix of old and new files, and if the build fails, the old version just keeps running.

## 12: What is an immutable deploy?

Once a deploy is created, its files never change. Every deploy has its own permanent URL like `https://64f1a2b3--my-site.netlify.app`. This is what makes rollbacks instant: Netlify doesn't rebuild anything, it just points the main domain at a different existing deploy.

## 13: How do you roll back a deploy?

Open the Deploys page of the project, click an older successful deploy and choose "Publish deploy". The change is almost instant because the files of that deploy are already on the CDN. You can also lock publishing so new builds don't go live until you unlock it.

## 14: What is a Deploy Preview?

A Deploy Preview is a full build of a pull request or merge request, published on its own URL like `deploy-preview-42--my-site.netlify.app`. Netlify posts the link on the pull request. Reviewers, designers and QA can check the real change before it is merged, without touching production.

## 15: What is a branch deploy?

A branch deploy builds and publishes a Git branch other than the production branch, at a URL like `staging--my-site.netlify.app`. You choose in the settings whether all branches get deployed or only specific ones. Teams often use it for a long-lived `staging` or `develop` branch.

## 16: What is the production branch?

The production branch is the Git branch whose deploys go live on your main domain, usually `main`. Pushes to it trigger production deploys. You can change it in the project settings under build and deploy.

## 17: What are deploy contexts?

A deploy context tells Netlify what kind of deploy it is building. The main ones are `production`, `deploy-preview`, `branch-deploy` and `dev` (for local `netlify dev`). You can also target a specific branch by name. Each context can have its own build command, environment variables and settings.

```toml
[context.deploy-preview]
  command = "npm run build:preview"

[context.staging]
  environment = { API_URL = "https://staging-api.example.com" }
```

## 18: What is the default Netlify subdomain?

Every project gets a free subdomain like `my-site.netlify.app`. You can rename it in the project settings as long as the name isn't taken. It works with HTTPS right away and stays available even after you add a custom domain.

## 19: How do you add a custom domain?

In the project's domain settings you add the domain, then point DNS at Netlify. You can either move the domain's nameservers to Netlify DNS, or keep your current DNS provider and add a CNAME record for `www` pointing to `my-site.netlify.app`, plus an A, ALIAS or ANAME record for the apex domain. Netlify then issues a certificate automatically.

## 20: Does Netlify provide HTTPS?

Yes. Netlify issues free TLS certificates from Let's Encrypt for every custom domain and renews them automatically. The `netlify.app` subdomain is already covered. You can also upload your own certificate if your company requires a specific one.

## 21: What is Netlify DNS?

Netlify DNS is a managed DNS service. If you point your domain's nameservers to Netlify, it manages the records for you, sets up the apex and `www` records automatically, and creates subdomains for branch deploys. You can still add your own records like MX for email or TXT for verification.

## 22: What is the _redirects file?

`_redirects` is a plain text file in the publish directory where each line is a redirect or rewrite rule. A rule has a source path, a destination and an optional status code. Netlify reads it at deploy time and applies the rules at the CDN.

```text
/old-page    /new-page    301
/blog/*      /news/:splat 301
```

## 23: How do you set up redirects in netlify.toml?

Use one `[[redirects]]` block per rule. It does the same job as the `_redirects` file, but you get more readable options like headers and conditions.

```toml
[[redirects]]
  from = "/docs/*"
  to = "/documentation/:splat"
  status = 301
```

## 24: What is the difference between a redirect and a rewrite?

A redirect (status 301 or 302) sends the browser to a new URL, so the address bar changes. A rewrite (status 200) serves the content of another path while the URL in the address bar stays the same. Rewrites are used for single page apps and for proxying API calls.

## 25: How do you make a single page app work with client-side routing?

Without a rule, refreshing `/profile` returns a 404 because no `profile` file exists. Add a rewrite that serves `index.html` for every path. Real files like CSS and JS are still served first because Netlify only applies the rule when no file matches the path.

```text
/*    /index.html   200
```

## 26: How do you show a custom 404 page?

Put a `404.html` file at the root of the publish directory. Netlify serves it automatically for any path that doesn't exist, with a 404 status code. Most static site generators create this file for you if you add a 404 page.

## 27: What is the _headers file?

`_headers` is a plain text file in the publish directory that sets HTTP response headers for paths. You write a path, then indented header lines below it. It's often used for security headers and cache headers.

```text
/*
  X-Frame-Options: DENY
  X-Content-Type-Options: nosniff
```

## 28: What are Netlify Functions?

Netlify Functions are serverless functions you write in JavaScript, TypeScript or Go and deploy together with your site. They run on demand when a request comes in, so you don't manage servers. They are used for things like API endpoints, form processing, calling third-party APIs with secret keys and webhooks.

## 29: Where do you put function files?

By default Netlify looks in `netlify/functions` at the base of the project. Each file (or folder with an index file) becomes a function. You can change the folder with the `functions` setting under `[build]` in `netlify.toml`.

## 30: How do you write a simple Netlify Function?

Export a default async function that receives a standard `Request` and a `context` object and returns a standard `Response`. By default it is reachable at `/.netlify/functions/<name>`.

```js
// netlify/functions/hello.mjs
export default async (req, context) => {
  const name = new URL(req.url).searchParams.get("name") || "world";
  return new Response(`Hello, ${name}!`);
};
```

## 31: How do you give a function a nicer URL?

Export a `config` object with a `path`. The function then answers on that path instead of (not in addition to) `/.netlify/functions/<name>`.

```js
export default async () => Response.json({ ok: true });

export const config = { path: "/api/health" };
```

## 32: What are Edge Functions?

Edge Functions are functions that run on Netlify's edge network, close to the user, on the Deno runtime. They run before a request reaches the cache or your origin, so they are good for small, fast changes like redirects by country, A/B tests, auth checks, or rewriting HTML. They have stricter limits than normal functions.

## 33: What is the main difference between Functions and Edge Functions?

Functions run in one region (by default `us-east-2`) on Node.js, can run up to 60 seconds and can use any npm package. Edge Functions run in many locations near the user on Deno, start faster, but have a small CPU budget (50 ms per request) and are meant for light work. Use Functions for heavy or slow work, and Edge Functions for quick per-request logic.

## 34: What is Netlify Forms?

Netlify Forms lets you collect form submissions without writing a backend. You add `data-netlify="true"` (or the `netlify` attribute) and a `name` to an HTML form. At deploy time Netlify detects the form, and submissions show up in the Forms tab of the dashboard, where you can also set up email or Slack notifications.

```html
<form name="contact" method="POST" data-netlify="true">
  <input type="email" name="email" required />
  <textarea name="message"></textarea>
  <button type="submit">Send</button>
</form>
```

## 35: How do you protect Netlify Forms from spam?

Netlify filters spam with Akismet automatically. You can add a honeypot field: a hidden input that bots fill in and people don't, with `netlify-honeypot="bot-field"` on the form. You can also turn on reCAPTCHA by adding `data-netlify-recaptcha="true"` and a `<div data-netlify-recaptcha="true"></div>` where the widget should appear.

## 36: What is the Netlify CLI?

The Netlify CLI (`netlify-cli` on npm) is a command line tool for working with Netlify from your terminal. You can log in, link a local folder to a project, run the site locally with functions, deploy, manage environment variables and read function logs.

```bash
npm install -g netlify-cli
netlify login
netlify link
```

## 37: What does netlify dev do?

`netlify dev` starts a local development server that mimics production. It runs your framework's dev server, serves your functions and edge functions, applies redirects and headers, and injects environment variables from Netlify. This lets you test the full setup locally before you deploy.

## 38: How do you deploy with the CLI?

`netlify deploy` uploads a draft deploy and prints a unique preview URL. When you're happy with it, `netlify deploy --prod` publishes to the main domain. Add `--build` if you want the CLI to run the build first, or `--dir` to choose the folder to upload.

```bash
netlify deploy --build
netlify deploy --prod --dir=dist
```

## 39: How do you set environment variables on Netlify?

You can set them in the dashboard under the project's environment variables, with the CLI (`netlify env:set API_KEY abc123`), or in `netlify.toml` under `[build.environment]`. Values in the UI or CLI are better for secrets because they don't end up in Git. Each variable can have different values per deploy context.

## 40: How do you read environment variables in a function?

In a function you can use `process.env.NAME` or the `Netlify.env.get("NAME")` helper, which also works in Edge Functions where `process` doesn't exist.

```js
export default async () => {
  const key = Netlify.env.get("WEATHER_API_KEY");
  const res = await fetch(`https://api.example.com/weather?key=${key}`);
  return new Response(await res.text());
};
```

## 41: Which environment variables does Netlify set automatically during a build?

Netlify sets several read-only variables, such as `NETLIFY=true`, `CONTEXT` (production, deploy-preview, branch-deploy), `URL` (the main site URL), `DEPLOY_URL` (the unique URL of this deploy), `DEPLOY_PRIME_URL` (the branch or preview URL), `BRANCH`, `HEAD`, `COMMIT_REF` and `BUILD_ID`. Build scripts use them to change behavior per environment.

## 42: How do you choose the Node.js version for builds?

Set the `NODE_VERSION` environment variable, or add a `.nvmrc` or `.node-version` file in the repo with the version number. If nothing is set, Netlify uses the default version of its build image. Pinning the version avoids surprises when the default changes.

## 43: What is a build hook?

A build hook is a unique URL that starts a new build when you send a POST request to it. You create it in the project settings and choose which branch it builds. It's commonly called by a headless CMS when content changes, or by a cron job to rebuild a site on a schedule.

```bash
curl -X POST -d '{}' https://api.netlify.com/build_hooks/<hook_id>
```

## 44: What are deploy notifications?

Deploy notifications send a message when a deploy starts, succeeds or fails. Netlify supports email, Slack, outgoing webhooks and comments or commit statuses on GitHub and GitLab. Teams use them to know when a release is live or to trigger other systems after a deploy.

## 45: What is a Netlify team?

A team is the account that owns projects, members and billing. Members get roles such as Owner, Developer or Reviewer, which control what they can change. One person can belong to several teams, for example a personal one and a company one.

## 46: What does Netlify's CDN do for your site?

Netlify serves your files from many locations around the world, so users download them from a server near them. Static files are cached at the edge and the cache is cleared automatically on each new deploy, so you don't have to purge anything by hand. This gives fast load times without setting up a separate CDN.

## 47: What is the Netlify Image CDN?

The Image CDN resizes, crops and converts images on the fly. You request an image through the `/.netlify/images` path with query parameters, and Netlify returns an optimized version, often in a modern format like WebP or AVIF, and caches it.

```html
<img src="/.netlify/images?url=/photos/cat.jpg&w=600&q=75" alt="Cat" />
```

## 48: What is Netlify Blobs?

Netlify Blobs is a simple key-value store built into Netlify. You can save and read strings, JSON, or binary data like images from functions, edge functions and build plugins, without setting up a database or managing credentials. It's useful for caching, file uploads and small amounts of app data.

## 49: What is the build log and why is it useful?

The build log shows everything that happened during a build: the repo clone, dependency install, your build command output, function bundling and the upload. When a deploy fails, the log tells you which step broke and shows the error. It's the first place to look when something goes wrong.

## 50: What does "Clear cache and deploy site" do?

Netlify caches things like `node_modules` between builds to make them faster. "Clear cache and deploy site" runs a fresh build without that cache. You use it when a build behaves strangely, for example after changing the Node version or when a dependency seems stuck on an old version.

# Moderate Questions (51-100)

## 51: What does the context object in a function give you?

The second argument has useful request and deploy data. `context.geo` holds the user's country and city, `context.ip` the client IP, `context.params` the route parameters, `context.cookies` lets you read and set cookies, `context.deploy` and `context.site` describe the current deploy and project, and `context.requestId` helps match logs. `context.waitUntil()` lets you finish async work after the response is sent.

```js
export default async (req, context) => {
  context.cookies.set({ name: "seen", value: "1", path: "/" });
  return Response.json({ country: context.geo?.country?.code, ip: context.ip });
};
```

## 52: How do you use route parameters in a function path?

The `path` in `config` follows the URLPattern syntax, so you can use named parameters and wildcards. The values show up in `context.params`.

```js
// netlify/functions/product.mjs
export default async (req, context) => {
  const { id } = context.params;
  return Response.json({ id });
};

export const config = { path: "/api/products/:id" };
```

## 53: How do you limit a function to certain HTTP methods?

Add a `method` field to the config. Requests with other methods won't match the function and fall through to the rest of the routing.

```js
export const config = {
  path: "/api/orders",
  method: ["POST"],
};
```

## 54: What is preferStatic in function config?

By default a function with a custom `path` takes over that path even if a static file exists there. Setting `preferStatic: true` makes Netlify serve the static file if it exists and call the function only when it doesn't. It's handy for a catch-all function that should not shadow real assets.

## 55: What are the main limits of Netlify Functions?

Synchronous functions have a 60 second execution limit, run with 1024 MB of memory by default, and have a 6 MB limit on buffered request and response payloads. Scheduled functions have a 30 second limit, and background functions can run for 15 minutes. If you need longer or bigger work, split it up or move it to a background function or an outside service.

## 56: What is a background function?

A background function runs asynchronously for up to 15 minutes. You create one by adding `-background` to the file name, for example `netlify/functions/send-report-background.mjs`. The caller gets a `202` response right away, and the function keeps working. If it throws, Netlify retries it, so the code should be safe to run more than once.

## 57: What is a scheduled function?

A scheduled function runs on a cron schedule instead of on an HTTP request. You set the schedule in `config` with a cron string or shortcuts like `@hourly` or `@daily`. It only runs on published production deploys, has a 30 second limit, and the schedule is in UTC.

```js
export default async (req) => {
  const { next_run } = await req.json();
  console.log("Cleanup ran. Next run:", next_run);
};

export const config = { schedule: "0 3 * * *" };
```

## 58: How do you test a scheduled function locally?

Run `netlify dev` and then call it with `netlify functions:invoke <name>`. Netlify Dev doesn't run the schedule for you, so you trigger it by hand. In production you can also trigger it from the Functions page in the dashboard.

## 59: What are event-triggered functions?

These are functions with special file names that Netlify calls when a platform event happens. For example `submission-created` runs on every verified form submission, and `deploy-succeeded`, `deploy-failed` and `deploy-building` run on deploy events. They are good for sending a form to a CRM or posting a release message.

```js
// netlify/functions/submission-created.mjs
export default async (req) => {
  const { payload } = await req.json();
  await fetch(Netlify.env.get("CRM_WEBHOOK"), {
    method: "POST",
    body: JSON.stringify(payload.data),
  });
};
```

## 60: How do you write an edge function?

Put a file in `netlify/edge-functions` that exports a default handler and a `config` with the path. The handler gets a `Request` and a `context`. Calling `context.next()` passes the request to the next step (cache, static file or function) and gives you the response back so you can change it.

```js
// netlify/edge-functions/add-header.js
export default async (request, context) => {
  const response = await context.next();
  response.headers.set("x-country", context.geo?.country?.code ?? "unknown");
  return response;
};

export const config = { path: "/*" };
```

## 61: How do you redirect users by country with an edge function?

Read `context.geo.country.code` and return a redirect for the countries you care about. For everyone else, return nothing (or call `context.next()`) so the request continues normally.

```js
export default async (request, context) => {
  if (context.geo?.country?.code === "DE") {
    return Response.redirect(new URL("/de", request.url), 302);
  }
};

export const config = { path: "/", excludedPath: "/de" };
```

## 62: Can you do country redirects without an edge function?

Yes. Redirect rules support `Country` and `Language` conditions. They are simpler and cheaper than an edge function when you only need a redirect.

```toml
[[redirects]]
  from = "/"
  to = "/fr"
  status = 302
  conditions = { Country = ["FR", "BE"] }
```

## 63: How do you proxy API requests through Netlify?

Use a rewrite with status 200 to an external URL. The browser calls your own domain, so you avoid CORS issues and hide the real API host. Netlify forwards the request and returns the response.

```text
/api/*   https://api.example.com/:splat   200
```

## 64: What is shadowing in Netlify redirects?

By default a redirect rule is skipped if a file exists at the source path. That's why `/* /index.html 200` doesn't break your CSS files. If you want the rule to win even when a file exists, add `!` after the status in `_redirects` (`301!`) or `force = true` in `netlify.toml`.

## 65: In what order are redirect rules applied?

Netlify reads the `_redirects` file first, then the `[[redirects]]` from `netlify.toml`, and checks rules from top to bottom. The first matching rule wins. So put specific rules above general ones, and keep catch-all rules like `/*` at the end.

## 66: How do you use placeholders and splats in redirects?

A `*` in the source matches the rest of the path and is available as `:splat` in the target. Named segments like `:year` match one part of the path and can be reused in the target.

```text
/news/:year/:month/:slug   /blog/:year/:slug   301
/shop/*                    /store/:splat       301
```

## 67: How do you match query parameters in a redirect?

In `_redirects` you add the query params after the source path, and Netlify only matches if they are present. You can reuse the values in the target.

```text
/store id=:id   /products/:id   301
```

In `netlify.toml` use `query = { id = ":id" }`. By default query strings are passed through to the destination unless the rule says otherwise.

## 68: How do you set headers in netlify.toml?

Add a `[[headers]]` block with a `for` path and a `[headers.values]` table. Paths support wildcards.

```toml
[[headers]]
  for = "/assets/*"
  [headers.values]
    Cache-Control = "public, max-age=31536000, immutable"
```

## 69: Why should you be careful with long cache headers on Netlify?

Netlify already invalidates its CDN cache on every deploy and by default tells browsers to revalidate (`max-age=0, must-revalidate`). If you set a long `max-age` on files whose names don't change, browsers keep old versions even after you deploy. Only use long cache times for fingerprinted files like `app.3f9a1c.js`.

## 70: How do you control CDN caching for function responses?

Function responses aren't cached by default. You can return `Cache-Control` for the browser and `Netlify-CDN-Cache-Control` (or `CDN-Cache-Control`) for Netlify's edge. The Netlify-specific header is stripped before the response reaches the browser, so you can cache longer at the edge than in the browser.

```js
export default async () => {
  const data = await fetch("https://api.example.com/prices").then((r) =>
    r.json(),
  );
  return Response.json(data, {
    headers: {
      "Cache-Control": "public, max-age=0, must-revalidate",
      "Netlify-CDN-Cache-Control":
        "public, s-maxage=300, stale-while-revalidate=600",
    },
  });
};

export const config = { path: "/api/prices" };
```

## 71: What does stale-while-revalidate do on Netlify?

With `stale-while-revalidate`, when a cached response gets old, Netlify keeps serving the stale copy to users and refreshes it in the background. Users don't wait for the function to run again. It's a good fit for data that can be a little out of date, like product lists or blog content.

## 72: How do you purge cached content on demand?

Add a `Cache-Tag` (or `Netlify-Cache-Tag`) header to your responses, then call `purgeCache` from `@netlify/functions` with those tags when the data changes. You can also purge everything for a project by calling it with no options.

```js
import { purgeCache } from "@netlify/functions";

export default async () => {
  await purgeCache({ tags: ["products"] });
  return new Response("Purged", { status: 202 });
};
```

## 73: How do you store and read data with Netlify Blobs?

Install `@netlify/blobs`, open a store with `getStore`, and use `set`, `get`, `setJSON`, `delete` and `list`. Inside functions the credentials are set up for you.

```js
import { getStore } from "@netlify/blobs";

export default async (req) => {
  const store = getStore("visits");
  const count = (await store.get("home", { type: "json" })) ?? { n: 0 };
  count.n += 1;
  await store.setJSON("home", count);
  return Response.json(count);
};
```

## 74: What is the difference between a site-wide store and a deploy store in Blobs?

`getStore(name)` creates a store shared by all deploys of the project, so the data survives new deploys. `getDeployStore()` creates a store tied to one deploy, which is good for build output or cache data that should belong to a specific version. Deploy stores are removed along with the deploy.

## 75: How do you upload a user's file to Netlify Blobs?

Read the file from a `multipart/form-data` request with `req.formData()` and save it with `store.set`. You can store metadata like the content type next to it.

```js
import { getStore } from "@netlify/blobs";

export default async (req) => {
  const form = await req.formData();
  const file = form.get("file");
  const key = crypto.randomUUID();
  await getStore("uploads").set(key, file, { metadata: { type: file.type } });
  return Response.json({ key });
};

export const config = { path: "/api/upload", method: "POST" };
```

## 76: What is Netlify Database?

Netlify Database is a serverless Postgres database built into the platform, generally available since April 2026. You use the `@netlify/database` package, and `getDatabase()` picks up the connection for you inside functions, so there's no connection string to manage. It replaced the older Netlify DB beta that needed the Neon extension.

```js
import { getDatabase } from "@netlify/database";

export default async () => {
  const db = getDatabase();
  const rows =
    await db.sql`SELECT id, title FROM posts ORDER BY id DESC LIMIT 10`;
  return Response.json(rows);
};
```

## 77: How are environment variable scopes used?

Each environment variable can be limited to scopes: Builds, Functions, Runtime (edge functions and server code) and Post processing. If a secret is only needed by functions, don't give it the Builds scope, so build scripts and plugins can't read it. Scopes are set in the UI or with the CLI.

## 78: How do you give different values to a variable per context?

In the UI or CLI you can set one value for production, another for deploy previews, branch deploys or local development. With the CLI you pass `--context`.

```bash
netlify env:set API_URL https://api.example.com --context production
netlify env:set API_URL https://staging-api.example.com --context deploy-preview branch-deploy
```

## 79: What happens when a variable is marked as secret?

A variable marked as containing secret values can't be read back in the UI, CLI or API after it's saved; you can only replace or delete it. Netlify's secrets scanning also uses these values to look for leaks in your build output. It's the right setting for API keys and tokens.

## 80: What is secrets scanning?

During each build, Netlify checks the build output and bundled functions for environment variable values that are marked as secret, and also looks for things that look like common API keys. If it finds one, it fails the deploy so the secret doesn't get published. You can skip specific keys with `SECRETS_SCAN_OMIT_KEYS` or paths with `SECRETS_SCAN_OMIT_PATHS` when a value is meant to be public.

## 81: How do you stop Netlify from building when nothing relevant changed?

Use the `ignore` setting in `netlify.toml`. It's a shell command: exit code 0 means skip the build, 1 means build. This is common in monorepos so a change in one app doesn't rebuild every site.

```toml
[build]
  ignore = "git diff --quiet $CACHED_COMMIT_REF $COMMIT_REF -- apps/web packages/ui"
```

## 82: How do you set up a monorepo project on Netlify?

Set the base directory to where the build should start (often the repo root, so workspaces install correctly) and the package directory to the app, for example `apps/web`. The build command and publish directory are then relative to that. Netlify detects common tools like npm, pnpm, Yarn workspaces, Nx and Turborepo and suggests the settings.

## 83: What are Netlify build plugins?

Build plugins are npm packages or local folders that run code at certain points of the build, such as before the build, after it, or when the deploy succeeds. They're used for things like running Lighthouse, checking links, or caching extra folders. You add them in `netlify.toml`.

```toml
[[plugins]]
  package = "@netlify/plugin-lighthouse"
```

## 84: How do you write a simple local build plugin?

Create a folder with an `index.js` that exports event handlers and a `manifest.yml` with the plugin's name, then reference the folder in `netlify.toml`. The handlers get `utils` with helpers to fail the build or cache files.

```js
// plugins/check-env/index.js
export const onPreBuild = ({ utils }) => {
  if (!process.env.API_URL) {
    utils.build.failBuild("API_URL is not set");
  }
};
```

```toml
[[plugins]]
  package = "./plugins/check-env"
```

## 85: How does Netlify deploy a Next.js app?

Netlify detects Next.js and uses its OpenNext-based adapter automatically, so you don't need extra config. Static pages go to the CDN, server rendering and API routes run as Netlify Functions, middleware runs as an edge function, and ISR uses Netlify's durable cache with cache tags for revalidation. `next/image` is served through the Netlify Image CDN.

## 86: How do you deploy Astro or SvelteKit with server rendering on Netlify?

Add the framework's Netlify adapter: `@astrojs/netlify` for Astro or `@sveltejs/adapter-netlify` for SvelteKit, and enable it in the framework config. The adapter writes functions and edge functions into the right folders during the build, so Netlify picks them up. Static-only builds don't need an adapter.

```js
// astro.config.mjs
import { defineConfig } from "astro/config";
import netlify from "@astrojs/netlify";

export default defineConfig({
  output: "server",
  adapter: netlify(),
});
```

## 87: How do forms work when the page is rendered by JavaScript?

Netlify detects forms by parsing the HTML files at deploy time. If your form only exists after React or Vue renders it, Netlify never sees it. The fix is to add a hidden static HTML copy of the form (same name and fields) to the build, and to include a hidden `form-name` field in the real form.

## 88: How do you submit a Netlify form with fetch?

Send a POST with URL-encoded data to a static path, including `form-name`. Netlify handles the submission and returns a success response.

```js
async function submit(form) {
  const body = new URLSearchParams(new FormData(form)).toString();
  await fetch("/", {
    method: "POST",
    headers: { "Content-Type": "application/x-www-form-urlencoded" },
    body,
  });
}
```

With server-rendered frameworks, post to a real static file (for example `/__forms.html`) instead of `/`, because a function serving `/` would catch the request first.

## 89: What do you need to do before Netlify starts detecting forms?

On newer projects, form detection is turned off by default. You enable it in the project's Forms settings, then redeploy so Netlify scans the HTML. If forms don't show up in the dashboard, this setting and the static HTML copy of the form are the first two things to check.

## 90: How do you protect a site or deploy previews with a password?

In the project's access control settings you can set a site-wide password, or limit non-production deploys to members of your Netlify team. You can also use basic auth through the `_headers` file on paid plans. Team login on previews is a common way to keep work in progress private.

```text
/admin/*
  Basic-Auth: admin:change-me
```

## 91: How do you run A/B tests with Netlify split testing?

Split testing sends a percentage of traffic to different Git branches that have branch deploys. You turn it on in the dashboard and choose the split. Netlify sets an `nf_ab` cookie so a user keeps seeing the same branch. For finer tests on one page, many teams use an edge function instead.

## 92: How do you read function logs?

In the dashboard open the Logs and Functions pages, pick the function and see recent `console.log` output and errors. From the terminal you can stream them with the CLI.

```bash
netlify logs:function my-function
```

For long-term storage, Enterprise plans can send logs to tools like Datadog through log drains.

## 93: How do you link a local folder to an existing Netlify project?

Run `netlify link` in the folder and choose the project, or run `netlify init` to create a new one and connect Git. The link is saved in `.netlify/state.json`, which should not be committed. After linking, commands like `netlify dev`, `netlify env:list` and `netlify deploy` work for that project.

## 94: How do you configure netlify dev for your framework?

Netlify Dev usually detects the framework and its port. If it can't, set it in the `[dev]` block: the command to run, the port your framework uses, and the port Netlify Dev should listen on.

```toml
[dev]
  command = "npm run start"
  targetPort = 5173
  port = 8888
```

## 95: How do you write a function in TypeScript?

Use a `.ts` or `.mts` file and import the `Context` and `Config` types from `@netlify/functions`. Netlify compiles it during the build, so no extra setup is needed.

```ts
import type { Config, Context } from "@netlify/functions";

export default async (req: Request, context: Context) => {
  return Response.json({ city: context.geo?.city });
};

export const config: Config = { path: "/api/where" };
```

## 96: What is Lambda compatibility mode?

Older Netlify Functions used the AWS Lambda style: `export const handler = async (event, context) => ({ statusCode, body })`. Netlify still runs these, but they are now called Lambda compatibility mode. New code should use the web standard `Request` and `Response` style, which gives you custom paths, streaming and the newer context features.

## 97: How do you include extra files in a function bundle?

Netlify only bundles files that the code imports. If a function reads a file at runtime, for example a template with `fs.readFile`, add it with `included_files`. You can also mark heavy packages as external so they're copied instead of bundled.

```toml
[functions]
  node_bundler = "esbuild"
  included_files = ["templates/**"]
  external_node_modules = ["sharp"]
```

## 98: How do you allow remote images in the Image CDN?

For security, the Image CDN only transforms images from your own site by default. To allow images from another host, list a regex for it in `netlify.toml`.

```toml
[images]
  remote_images = ["https://images\\.example\\.com/.*"]
```

## 99: How do you trigger a deploy from GitHub Actions instead of Netlify's Git integration?

Build in GitHub Actions and push the result with the CLI using a personal access token and the project ID stored as secrets. This is useful when you need a custom build environment or want one pipeline for tests and deploys.

```yaml
- run: npm ci && npm run build
- run: npx netlify-cli deploy --prod --dir=dist
  env:
    NETLIFY_AUTH_TOKEN: ${{ secrets.NETLIFY_AUTH_TOKEN }}
    NETLIFY_SITE_ID: ${{ secrets.NETLIFY_SITE_ID }}
```

## 100: What is Netlify Identity and what should you use today?

Netlify Identity was Netlify's built-in user signup and login service, based on GoTrue. Netlify announced its deprecation in February 2025 and later said existing users can keep using it, but it gets little new work. For new projects most teams pick a dedicated auth provider like Auth0, Clerk or Supabase Auth and check the JWT in a function or edge function.

# Advanced Questions (101-150)

## 101: What happens to a request on Netlify, step by step?

Roughly: the request reaches the nearest edge location, firewall and traffic rules run, then any matching edge functions run. After that Netlify checks the CDN cache, then applies redirect and rewrite rules, and finally serves a static file or calls a function in its region. Knowing this order explains things like why an edge function sees requests that a redirect would have changed, and why headers from `_headers` don't apply to edge function responses.

## 102: How does Netlify upload only changed files on a deploy?

Netlify's deploy API is content-addressed. The client sends a list of file paths with their SHA1 hashes, Netlify answers with the hashes it doesn't already have, and only those files are uploaded. That's why redeploying a large site with small changes is fast, and why identical files across deploys don't cost extra upload time.

## 103: Why are rollbacks on Netlify fast and safe?

Every deploy is immutable and fully uploaded before it can go live. Publishing another deploy only changes which deploy the domain points to and clears the edge cache. No build runs, so a rollback takes seconds and can't fail because of a broken dependency or a flaky build step.

## 104: What are the downsides of atomic, immutable deploys for single page apps?

When a new deploy goes live, users with the old app open may request JS chunks that no longer exist, because chunk file names changed. You get errors like "Failed to fetch dynamically imported module". Common fixes are catching the chunk load error and reloading the page, or keeping the old chunks available, for example by copying recent build assets into the new deploy.

## 105: How would you design a cache strategy for an SSR page that shows product data?

Render it in a function and return `Netlify-CDN-Cache-Control: public, durable, s-maxage=3600, stale-while-revalidate=86400` with a `Netlify-Cache-Tag` like `product-123, products`. Keep the browser `Cache-Control` short so users always ask the edge. When the CMS or admin updates a product, a webhook function calls `purgeCache({ tags: ["product-123"] })`. Pages stay fast and fresh without rebuilding the site.

## 106: What does the durable directive do?

Normally each edge location caches responses on its own, so a cache miss at one location still calls your function. Adding `durable` to `Netlify-CDN-Cache-Control` stores the response in a shared durable cache, so other locations can get it from there instead of running the function again. It cuts function calls a lot for globally visited pages, and framework adapters use it for ISR.

## 107: How do you cache different versions of a response for the same URL?

Use the `Netlify-Vary` header to tell the CDN which parts of the request matter, for example a specific cookie, header, query parameter, language or country. Without it, all users share one cached copy, or you have to disable caching.

```js
return new Response(html, {
  headers: {
    "Content-Type": "text/html",
    "Netlify-CDN-Cache-Control": "public, s-maxage=600",
    "Netlify-Vary": "query=currency,cookie=ab_variant,country",
  },
});
```

## 108: Why is varying on all query parameters usually a bad idea?

Every unique query string becomes a separate cache entry, so tracking parameters like `utm_source` or `fbclid` split the cache into many copies. The hit rate drops and more requests reach your function. Vary only on the parameters that change the output, like `query=page|sort`.

## 109: Can edge function responses be cached?

By default edge functions run on every request and their output isn't cached. If you set `cache: "manual"` in the edge function config and return cache headers, Netlify can cache the response. This is useful when the edge function produces content that is the same for many users, but be careful with anything personalized.

```js
export const config = { path: "/feed", cache: "manual" };
```

## 110: How does context.next() affect performance in an edge function?

`context.next()` fetches the rest of the chain, which might be a cached static file or a function call in another region. If you only need to change headers, it's cheap. If you read and rewrite the whole body, you wait for the full response and use CPU time on parsing. Use streaming transforms like `HTMLRewriter`-style libraries or `TransformStream` for large HTML, and skip `context.next()` entirely when you can answer directly.

## 111: How do you handle errors in edge functions so the site stays up?

Set `onError` in the edge function config. `"bypass"` skips the edge function and serves the request as if it didn't exist, `"fail"` (the default) shows an error page, and a path like `"/oops"` serves that page instead. For optional work like adding a header, `bypass` keeps users from seeing errors.

```js
export const config = { path: "/*", onError: "bypass" };
```

## 112: How do you exclude paths from a wide edge function?

Use `excludedPath` in the config. Skipping static assets avoids paying the edge function cost on every image or JS file.

```js
export const config = {
  path: "/*",
  excludedPath: ["/*.css", "/*.js", "/images/*", "/.netlify/*"],
};
```

## 113: How do you use npm packages in edge functions?

Edge functions run on Deno, but Netlify bundles them and supports npm packages installed in your project, as well as `npm:` and URL imports. Packages that rely on Node-only APIs like native addons or `fs` may not work. Check bundle size too, since edge functions have a size limit after compression.

## 114: What limits apply to edge functions?

The main ones are 50 ms of CPU time per request (waiting on fetch doesn't count), 512 MB of memory, a 20 MB compressed bundle size, and a 40 second limit for the response headers to arrive. Rewrites from edge functions only work to the same site. Heavy work like image processing belongs in a normal function.

## 115: How would you check authentication at the edge?

Read the session cookie or `Authorization` header in an edge function, verify the JWT with a Web Crypto based library like `jose`, and either continue with `context.next()` or redirect to the login page. This blocks unauthenticated users before any HTML or function runs. Keep the JWKS cached and avoid calling the auth provider on every request.

```js
import { jwtVerify, createRemoteJWKSet } from "jose";

const jwks = createRemoteJWKSet(
  new URL("https://auth.example.com/.well-known/jwks.json"),
);

export default async (request, context) => {
  const token = context.cookies.get("session");
  try {
    await jwtVerify(token, jwks, { audience: "my-app" });
    return context.next();
  } catch {
    return Response.redirect(new URL("/login", request.url), 302);
  }
};

export const config = { path: "/app/*" };
```

## 116: What is a signed proxy redirect?

When Netlify proxies to your backend, anyone could call the backend directly. With `signed = "API_SIGNATURE_TOKEN"` on a proxy rule, Netlify adds an `X-Nf-Sign` header with a JWS signed with the secret stored in that environment variable. Your backend checks the signature and rejects requests that didn't come through Netlify.

```toml
[[redirects]]
  from = "/api/*"
  to = "https://backend.example.com/:splat"
  status = 200
  signed = "API_SIGNATURE_TOKEN"
```

## 117: How do you verify outgoing webhooks from Netlify?

When you set a JWS secret on a deploy notification webhook, Netlify sends an `X-Webhook-Signature` header. It is a JWT signed with HS256 that contains the SHA256 hash of the body. Your receiver verifies the token with the shared secret and compares the hash with the body it got, so fake or changed payloads are rejected.

## 118: How do you rate limit an endpoint on Netlify?

You can add a `rateLimit` block to the config of a function or edge function, and Netlify enforces it at the edge before your code runs. You choose the window size, the limit, and whether to count per IP or per domain. Rate limiting by rules is also available in the dashboard on paid plans.

```js
export const config = {
  path: "/api/login",
  rateLimit: {
    windowLimit: 10,
    windowSize: 60,
    aggregateBy: ["ip", "domain"],
  },
};
```

## 119: How would you add a Content Security Policy with nonces?

Static headers can't hold a nonce because it must change on every request. Netlify has a plugin, `@netlify/plugin-csp-nonce`, that uses an edge function to create a nonce per response, add it to the `Content-Security-Policy` header and inject it into `<script>` tags. You can start in report-only mode to find broken scripts before you enforce the policy.

## 120: How do you keep secrets from leaking into the client bundle?

Bundlers inline variables with public prefixes like `VITE_` or `NEXT_PUBLIC_` into JavaScript sent to the browser. Never give secrets those prefixes. Keep secret variables scoped to Functions only, mark them as secret so scanning catches leaks, and call third-party APIs from a function instead of the browser.

## 121: What consistency does Netlify Blobs give you?

By default Blobs are eventually consistent: a write is visible everywhere within about 60 seconds, and reads are fast because they can be served from cache. If you need to read your own write right away, pass `consistency: "strong"` to `getStore` or to a single `get`, which costs a bit more latency.

```js
const store = getStore({ name: "carts", consistency: "strong" });
```

## 122: How do you avoid lost updates when two requests write the same blob?

Blobs supports conditional writes with ETags. Read the blob with its ETag, and on write pass `onlyIfMatch` with that ETag. If someone else wrote in between, the write is not applied and you can retry. Use `onlyIfNew` to create a key only if it doesn't exist yet.

```js
const store = getStore({ name: "counters", consistency: "strong" });
const entry = await store.getWithMetadata("views", { type: "json" });
const next = { n: (entry?.data?.n ?? 0) + 1 };
const result = await store.setJSON("views", next, { onlyIfMatch: entry?.etag });
if (!result.modified) {
  // someone else wrote first, retry
}
```

## 123: When would you choose Blobs over Netlify Database?

Blobs is good for files, cached API responses, and simple key-value data where you look things up by a known key. Netlify Database (Postgres) is better when you need queries, joins, indexes, transactions or relations between records. Many apps use both: Postgres for business data and Blobs for uploads and caches.

## 124: How do you run a transaction with Netlify Database?

`db.sql` runs single queries. For a transaction, check out a client from `db.pool`, run `BEGIN`, your queries and `COMMIT`, roll back on error, and always release the client.

```js
import { getDatabase } from "@netlify/database";

export default async (req) => {
  const { from, to, amount } = await req.json();
  const client = await getDatabase().pool.connect();
  try {
    await client.query("BEGIN");
    await client.query(
      "UPDATE accounts SET balance = balance - $1 WHERE id = $2",
      [amount, from],
    );
    await client.query(
      "UPDATE accounts SET balance = balance + $1 WHERE id = $2",
      [amount, to],
    );
    await client.query("COMMIT");
    return new Response("OK");
  } catch (err) {
    await client.query("ROLLBACK");
    return new Response("Transfer failed", { status: 500 });
  } finally {
    client.release();
  }
};
```

## 125: Why is SQL injection less likely with db.sql, and when can it still happen?

`db.sql` is a tagged template, so values you put in `${}` are sent as parameters, not pasted into the query text. Injection can still happen if you build query text yourself, for example by concatenating a column name or `ORDER BY` value from user input into a string. Validate such values against an allowlist.

## 126: What are cold starts and how do you reduce them in Netlify Functions?

A cold start happens when a new function instance has to load your code before handling a request. Large bundles and heavy top-level work make it slower. Keep imports small, load rarely used libraries with dynamic `import()`, create clients like database pools at module level so warm instances reuse them, and cache responses at the CDN so fewer requests reach the function at all.

## 127: How do you choose the region for functions?

Functions run in one region, `us-east-2` (Ohio) by default. If your database or main API is in Europe, every query crosses the Atlantic, which adds a lot of latency. On paid plans you can change the functions region in the project settings to sit next to your data. Edge functions are not affected because they run everywhere.

## 128: How do you stream a response from a function?

Return a `Response` with a `ReadableStream` body. Netlify sends chunks to the client as they're produced, which is useful for LLM output or large reports. The first byte arrives quickly even if the whole response takes a while.

```js
export default async () => {
  const encoder = new TextEncoder();
  const stream = new ReadableStream({
    async start(controller) {
      for (const word of ["Hello", " from", " a", " stream"]) {
        controller.enqueue(encoder.encode(word));
        await new Promise((r) => setTimeout(r, 300));
      }
      controller.close();
    },
  });
  return new Response(stream, { headers: { "Content-Type": "text/plain" } });
};
```

## 129: What does context.waitUntil do and when do you use it?

`context.waitUntil(promise)` lets the function return a response right away while the platform keeps the instance alive until the promise settles. Use it for work the user shouldn't wait for, like sending analytics or writing a log entry. It is not a replacement for background functions: the work must still finish within the normal time limit.

```js
export default async (req, context) => {
  context.waitUntil(
    fetch("https://logs.example.com", { method: "POST", body: req.url }),
  );
  return new Response("OK");
};
```

## 130: How do you make background functions safe to retry?

Netlify retries a failed background function after one minute and again after two more minutes. If the function sends emails or charges cards, a retry can do it twice. Use an idempotency key from the request, store which jobs are done (for example in Blobs with `onlyIfNew` or in Postgres with a unique constraint), and skip work that already happened.

## 131: How would you process a job that takes longer than 15 minutes?

Split it into smaller steps. A background function can process one batch, save its progress in Blobs or the database, and then call itself (or another background function) for the next batch. For truly long or heavy jobs, hand the work to an external queue or worker service and use Netlify only to start it and show the result.

## 132: How do you trigger a scheduled function more than once a minute or at exact times?

You can't: the smallest cron step is one minute, the schedule is in UTC, and runs aren't guaranteed to start at the exact second. For tighter timing use an external scheduler that calls a normal function. Also remember scheduled functions only run on the published production deploy, not on previews.

## 133: How do functions in deploy previews interact with production data?

Deploy previews run real functions with the environment variables of the `deploy-preview` context. If those variables point at the production database or payment keys, a preview of untested code can change real data. Give previews their own values (test API keys, a separate database or branch) and limit who can open previews.

## 134: How do you keep deploy previews from being indexed by search engines?

Netlify adds an `X-Robots-Tag: noindex` header to deploy previews and branch deploys on `netlify.app` URLs, so they're not indexed by default. If you serve previews on your own domain or branch subdomains, add the header yourself for non-production contexts, or protect previews with team login.

## 135: How do you build a canary or gradual rollout on Netlify?

Split testing between branches is the built-in option: send 5% of traffic to a `next` branch deploy, watch errors, then increase. For more control, an edge function can pick a variant based on a cookie, header or user ID and rewrite to a different path or deploy URL. Keep the choice sticky with a cookie so users don't switch versions between requests.

## 136: How do you decide which deploy context a build is running in from code?

Read `process.env.CONTEXT` during the build. In functions, `context.deploy.context` tells you the same thing at runtime. A common use is turning on debug logging or test API keys outside production.

```js
export default async (req, context) => {
  const isProd = context.deploy.context === "production";
  return Response.json({ isProd });
};
```

## 137: How does build caching work and how can a plugin use it?

Netlify saves dependency folders between builds and restores them on the next build of the same project. Build plugins can save and restore extra folders with `utils.cache`, for example a framework's own cache or downloaded data. This can cut build time a lot for large static sites.

```js
export const onPreBuild = async ({ utils }) => {
  await utils.cache.restore("./.cache/images");
};

export const onPostBuild = async ({ utils }) => {
  await utils.cache.save("./.cache/images");
};
```

## 138: A build works locally but fails on Netlify. How do you debug it?

Compare the environments: Node version, package manager and lockfile, environment variables, and OS differences like case-sensitive file names (Linux cares about `Header.js` vs `header.js`). Try "Clear cache and deploy" to rule out a stale cache. Run `netlify build` locally to reproduce the Netlify build steps, and check that `CI=true` isn't turning warnings into errors.

## 139: How do you speed up slow builds on a large site?

First find the slow step in the build log. Common fixes are: cache framework output with a build plugin, use incremental builds if your generator supports them, skip builds with `ignore` when nothing relevant changed, move rarely changing pages to on-demand rendering with CDN caching instead of building them every time, and avoid fetching all CMS content on each build.

## 140: How do monorepos with several Netlify projects avoid rebuilding everything?

Each app is its own Netlify project with its own package directory. Netlify can detect which workspace packages an app depends on, and the `ignore` command (or Nx and Turborepo "affected" logic) skips builds when neither the app nor its dependencies changed. From the CLI you choose the app with `--filter`.

```bash
netlify deploy --build --filter web
```

## 141: How do framework adapters talk to Netlify?

Adapters write their output into the `.netlify/v1` folder in the Frameworks API format: functions, edge functions, a `config.json` with redirects, headers and image settings, and blob data. Netlify reads this folder after the build. This is how Next.js, Astro, SvelteKit, Nuxt and others plug into Netlify without custom build plugins.

## 142: What happens when a function and a redirect rule match the same path?

A function with a custom `path` in its config is matched before redirect rules from `_redirects` and `netlify.toml`, unless you set `preferStatic` and a static file exists. This can surprise you when a redirect seems to be ignored. Look at the order of routing and remove the overlap or move the redirect into the function.

## 143: How would you serve a multi-tenant site where each customer has their own domain?

Add each customer domain as a domain alias on one project (or use the API to add them automatically). An edge function reads the `Host` header, looks up the tenant in Blobs or the database, and rewrites to the tenant's content or passes the tenant ID to the page. Cache with `Netlify-Vary` on the host or include the host in the cache key so tenants never see each other's pages.

## 144: How do you automate Netlify with its API?

The REST API at `https://api.netlify.com/api/v1/` covers projects, deploys, environment variables, domains, forms and more, using a personal access token or OAuth. The `@netlify/api` client wraps it for Node.js. Teams use it to create preview environments, rotate env vars, or publish a known good deploy from a release script.

```js
import { NetlifyAPI } from "@netlify/api";

const client = new NetlifyAPI(process.env.NETLIFY_AUTH_TOKEN);
const deploys = await client.listSiteDeploys({
  site_id: process.env.NETLIFY_SITE_ID,
});
console.log(deploys[0].id, deploys[0].state);
```

## 145: How do you call AI models from a Netlify function without managing API keys?

Netlify AI Gateway sets the environment variables that official SDKs like OpenAI, Anthropic and Google Gemini read, and routes calls through Netlify, so you don't store your own provider keys. Usage is billed through your Netlify account. You can still set your own key if you want to use your own provider account.

```js
import Anthropic from "@anthropic-ai/sdk";

export default async (req) => {
  const { question } = await req.json();
  const client = new Anthropic();
  const message = await client.messages.create({
    model: "claude-haiku-5-5",
    max_tokens: 300,
    messages: [{ role: "user", content: question }],
  });
  return Response.json({ answer: message.content[0].text });
};
```

## 146: How do you observe performance and errors in production on Netlify?

Use the Observability or Metrics views in the dashboard for request counts, cache hit rates, function duration and errors. Read function and edge function logs for details. For long-term data and alerts, send logs to an external tool with log drains (Enterprise) or report errors from your code to Sentry or a similar service. Track Core Web Vitals with real user data, not only lab tests.

## 147: A site suddenly uses a lot of bandwidth or function calls. How do you investigate?

Check the usage and top paths in analytics to see which URLs or bots cause the traffic. Common causes are uncached function responses, large images served without the Image CDN, bots crawling query string variations, or a client polling an API in a loop. Fix it with CDN cache headers, the Image CDN, firewall or rate limit rules, and by blocking bad bots.

## 148: What are the trade-offs of hosting on Netlify compared to running your own servers?

You get fast setup, previews for every pull request, atomic deploys, a global CDN and serverless functions with almost no ops work. In return, you accept platform limits like function timeouts and payload sizes, less control over runtime and network, vendor-specific features (Forms, Blobs, edge config) that make moving harder, and costs that grow with traffic and function use. Long-running processes, WebSocket servers and heavy compute usually live elsewhere.

## 149: How would you migrate a site from another host to Netlify with no downtime?

Deploy the site to Netlify first and test it on the `netlify.app` URL and with a hosts file entry. Recreate redirects and headers in `_redirects`/`_headers` or `netlify.toml`, move environment variables, and lower the DNS TTL a day before. Add the custom domain in Netlify, switch DNS, wait for the certificate, and keep the old host running until traffic has fully moved.

## 150: Design a Netlify setup for an e-commerce site with a headless CMS.

Pre-render marketing pages at build time and server-render product and category pages in functions with durable CDN caching and cache tags per product. CMS and inventory webhooks call a function that purges the right tags, so there are no full rebuilds for content edits. Cart and checkout go through functions that talk to the payment provider with keys scoped to Functions only, with orders stored in Netlify Database. Images go through the Image CDN, an edge function handles country and currency, login and admin routes are checked at the edge, sensitive endpoints get rate limits, and every pull request gets a deploy preview that uses test keys and a separate database.
