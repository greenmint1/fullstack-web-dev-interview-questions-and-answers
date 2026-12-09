# v0, Bolt and Lovable Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions and answers about v0 (by Vercel), Bolt (bolt.new) and Lovable, three AI app builders that turn a text prompt into a working web app. There are 50 easy, 50 moderate and 50 advanced questions. The answers describe the hosted products as they work in late 2026, and they rely on the public docs and changelogs of each tool. Product features change quickly, so check the official changelog before you rely on a specific feature or limit.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is v0?](#1-what-is-v0)
- [2: What is Bolt?](#2-what-is-bolt)
- [3: What is Lovable?](#3-what-is-lovable)
- [4: What do v0, Bolt and Lovable have in common?](#4-what-do-v0-bolt-and-lovable-have-in-common)
- [5: What does vibe coding mean?](#5-what-does-vibe-coding-mean)
- [6: What is the main difference between v0 and Bolt?](#6-what-is-the-main-difference-between-v0-and-bolt)
- [7: What is the main difference between Lovable and Bolt?](#7-what-is-the-main-difference-between-lovable-and-bolt)
- [8: What is a prompt in an AI app builder?](#8-what-is-a-prompt-in-an-ai-app-builder)
- [9: What is a project in v0, Bolt and Lovable?](#9-what-is-a-project-in-v0-bolt-and-lovable)
- [10: What is the preview pane?](#10-what-is-the-preview-pane)
- [11: What is iterative prompting?](#11-what-is-iterative-prompting)
- [12: What is a starter template?](#12-what-is-a-starter-template)
- [13: What is Next.js?](#13-what-is-nextjs)
- [14: What is Vite?](#14-what-is-vite)
- [15: What is Tailwind CSS?](#15-what-is-tailwind-css)
- [16: What is shadcn/ui?](#16-what-is-shadcnui)
- [17: What is a component in these generated apps?](#17-what-is-a-component-in-these-generated-apps)
- [18: What is WebContainers?](#18-what-is-webcontainers)
- [19: What is a dev server?](#19-what-is-a-dev-server)
- [20: What does it mean to publish or deploy an app?](#20-what-does-it-mean-to-publish-or-deploy-an-app)
- [21: What is a Git repository and why does it matter here?](#21-what-is-a-git-repository-and-why-does-it-matter-here)
- [22: What is GitHub sync?](#22-what-is-github-sync)
- [23: What is a credit or token limit?](#23-what-is-a-credit-or-token-limit)
- [24: What is a free tier?](#24-what-is-a-free-tier)
- [25: What is a backend in these apps?](#25-what-is-a-backend-in-these-apps)
- [26: What is a database?](#26-what-is-a-database)
- [27: What is authentication?](#27-what-is-authentication)
- [28: What is Supabase?](#28-what-is-supabase)
- [29: What is an API route?](#29-what-is-an-api-route)
- [30: What is an environment variable?](#30-what-is-an-environment-variable)
- [31: Why should you never put a secret key in front end code?](#31-why-should-you-never-put-a-secret-key-in-front-end-code)
- [32: What is a component library?](#32-what-is-a-component-library)
- [33: What is responsive design?](#33-what-is-responsive-design)
- [34: What is a form in a generated app?](#34-what-is-a-form-in-a-generated-app)
- [35: What is validation?](#35-what-is-validation)
- [36: What is a responsive preview and why check it?](#36-what-is-a-responsive-preview-and-why-check-it)
- [37: What is hot reload?](#37-what-is-hot-reload)
- [38: What is a build step?](#38-what-is-a-build-step)
- [39: What is TypeScript and why does it appear in generated code?](#39-what-is-typescript-and-why-does-it-appear-in-generated-code)
- [40: What is a console error in the preview?](#40-what-is-a-console-error-in-the-preview)
- [41: What is a regression?](#41-what-is-a-regression)
- [42: What is a rollback?](#42-what-is-a-rollback)
- [43: What is a custom domain?](#43-what-is-a-custom-domain)
- [44: What is server side rendering?](#44-what-is-server-side-rendering)
- [45: What is a single page app?](#45-what-is-a-single-page-app)
- [46: What is a prompt used to explain code?](#46-what-is-a-prompt-used-to-explain-code)
- [47: What is a sandbox?](#47-what-is-a-sandbox)
- [48: What does it mean that the AI can make mistakes?](#48-what-does-it-mean-that-the-ai-can-make-mistakes)
- [49: What is a package manager?](#49-what-is-a-package-manager)
- [50: Why should you review the generated code?](#50-why-should-you-review-the-generated-code)

### Moderate Questions (51-100)

- [51: How do you write a good prompt for an AI app builder?](#51-how-do-you-write-a-good-prompt-for-an-ai-app-builder)
- [52: How do you keep a long chat from getting confused?](#52-how-do-you-keep-a-long-chat-from-getting-confused)
- [53: How do you ask an AI builder to fix a bug?](#53-how-do-you-ask-an-ai-builder-to-fix-a-bug)
- [54: How do you connect a Lovable app to Supabase?](#54-how-do-you-connect-a-lovable-app-to-supabase)
- [55: What is the Supabase anon key and is it safe in the browser?](#55-what-is-the-supabase-anon-key-and-is-it-safe-in-the-browser)
- [56: What is row level security?](#56-what-is-row-level-security)
- [57: Show a basic Supabase query in a React component.](#57-show-a-basic-supabase-query-in-a-react-component)
- [58: How do environment variables differ between Vite and Next.js?](#58-how-do-environment-variables-differ-between-vite-and-nextjs)
- [59: How do you add a Next.js route handler?](#59-how-do-you-add-a-nextjs-route-handler)
- [60: What is a server action?](#60-what-is-a-server-action)
- [61: How do you validate form input with Zod?](#61-how-do-you-validate-form-input-with-zod)
- [62: How do you fetch data in a React app generated by these tools?](#62-how-do-you-fetch-data-in-a-react-app-generated-by-these-tools)
- [63: How do you handle loading and error states in a generated page?](#63-how-do-you-handle-loading-and-error-states-in-a-generated-page)
- [64: What is client side routing?](#64-what-is-client-side-routing)
- [65: How does file based routing work in Next.js?](#65-how-does-file-based-routing-work-in-nextjs)
- [66: How do you deploy a v0 project?](#66-how-do-you-deploy-a-v0-project)
- [67: How do you add a custom domain to a Vercel deployment?](#67-how-do-you-add-a-custom-domain-to-a-vercel-deployment)
- [68: What happens when you edit generated code outside the builder?](#68-what-happens-when-you-edit-generated-code-outside-the-builder)
- [69: How do you debug a blank preview?](#69-how-do-you-debug-a-blank-preview)
- [70: What is a lint error and why does it matter?](#70-what-is-a-lint-error-and-why-does-it-matter)
- [71: How do you handle a dependency conflict in Bolt?](#71-how-do-you-handle-a-dependency-conflict-in-bolt)
- [72: How do you add file uploads with Supabase Storage?](#72-how-do-you-add-file-uploads-with-supabase-storage)
- [73: How do you add realtime updates?](#73-how-do-you-add-realtime-updates)
- [74: How do you set up SEO for a generated app?](#74-how-do-you-set-up-seo-for-a-generated-app)
- [75: How do you add payments to a generated app?](#75-how-do-you-add-payments-to-a-generated-app)
- [76: How do you test a generated app?](#76-how-do-you-test-a-generated-app)
- [77: What is an error boundary in React?](#77-what-is-an-error-boundary-in-react)
- [78: How do you make a generated page accessible?](#78-how-do-you-make-a-generated-page-accessible)
- [79: How do you improve the performance of a generated app?](#79-how-do-you-improve-the-performance-of-a-generated-app)
- [80: What is code splitting?](#80-what-is-code-splitting)
- [81: How do you manage state in a generated app?](#81-how-do-you-manage-state-in-a-generated-app)
- [82: What is the difference between server state and client state?](#82-what-is-the-difference-between-server-state-and-client-state)
- [83: How does Figma import or design handoff work with these tools?](#83-how-does-figma-import-or-design-handoff-work-with-these-tools)
- [84: What are v0 design systems?](#84-what-are-v0-design-systems)
- [85: What is a knowledge or instructions file in Lovable?](#85-what-is-a-knowledge-or-instructions-file-in-lovable)
- [86: How does Bolt use tokens, and why do large prompts cost more?](#86-how-does-bolt-use-tokens-and-why-do-large-prompts-cost-more)
- [87: How do teams share a project in these tools?](#87-how-do-teams-share-a-project-in-these-tools)
- [88: How do you reduce the chance of the AI rewriting working code?](#88-how-do-you-reduce-the-chance-of-the-ai-rewriting-working-code)
- [89: How do you use Git branches with an AI builder?](#89-how-do-you-use-git-branches-with-an-ai-builder)
- [90: How do you handle secrets when you share a project with others?](#90-how-do-you-handle-secrets-when-you-share-a-project-with-others)
- [91: How do you send transactional email from a generated app?](#91-how-do-you-send-transactional-email-from-a-generated-app)
- [92: How do you run scheduled jobs in a generated app?](#92-how-do-you-run-scheduled-jobs-in-a-generated-app)
- [93: What is optimistic UI?](#93-what-is-optimistic-ui)
- [94: How do you add analytics to a generated app?](#94-how-do-you-add-analytics-to-a-generated-app)
- [95: How do you structure a prompt that asks for a database schema?](#95-how-do-you-structure-a-prompt-that-asks-for-a-database-schema)
- [96: What does the auth.uid function do in Supabase policies?](#96-what-does-the-authuid-function-do-in-supabase-policies)
- [97: How do you handle the difference between development and production data?](#97-how-do-you-handle-the-difference-between-development-and-production-data)
- [98: What is a migration and why use one?](#98-what-is-a-migration-and-why-use-one)
- [99: How do you find out why a deployed app behaves differently from the preview?](#99-how-do-you-find-out-why-a-deployed-app-behaves-differently-from-the-preview)
- [100: How do you decide between v0, Bolt and Lovable for a project?](#100-how-do-you-decide-between-v0-bolt-and-lovable-for-a-project)

### Advanced Questions (101-150)

- [101: How does Bolt run a Node.js project inside a browser tab?](#101-how-does-bolt-run-a-nodejs-project-inside-a-browser-tab)
- [102: Why does WebContainers need cross origin isolation?](#102-why-does-webcontainers-need-cross-origin-isolation)
- [103: What are the security risks of running AI written code in a browser sandbox?](#103-what-are-the-security-risks-of-running-ai-written-code-in-a-browser-sandbox)
- [104: How do you assess the quality of generated code?](#104-how-do-you-assess-the-quality-of-generated-code)
- [105: What is prompt injection, and does it affect these tools?](#105-what-is-prompt-injection-and-does-it-affect-these-tools)
- [106: What are the most common RLS mistakes in AI generated Supabase apps?](#106-what-are-the-most-common-rls-mistakes-in-ai-generated-supabase-apps)
- [107: How do you test RLS policies?](#107-how-do-you-test-rls-policies)
- [108: Why is the service role key dangerous in these apps?](#108-why-is-the-service-role-key-dangerous-in-these-apps)
- [109: How do you handle authorization in a server route?](#109-how-do-you-handle-authorization-in-a-server-route)
- [110: How do you prevent server side request forgery in generated apps?](#110-how-do-you-prevent-server-side-request-forgery-in-generated-apps)
- [111: How does Next.js caching affect a generated app?](#111-how-does-nextjs-caching-affect-a-generated-app)
- [112: How do you set revalidation for a route in Next.js?](#112-how-do-you-set-revalidation-for-a-route-in-nextjs)
- [113: What causes hydration mismatch errors?](#113-what-causes-hydration-mismatch-errors)
- [114: How do you stream AI responses inside a generated app?](#114-how-do-you-stream-ai-responses-inside-a-generated-app)
- [115: How do you rate limit calls to an AI API in a generated app?](#115-how-do-you-rate-limit-calls-to-an-ai-api-in-a-generated-app)
- [116: How does connection pooling matter for Supabase apps at scale?](#116-how-does-connection-pooling-matter-for-supabase-apps-at-scale)
- [117: What are the trade offs of serverless functions in these apps?](#117-what-are-the-trade-offs-of-serverless-functions-in-these-apps)
- [118: How do you avoid vendor lock in with these builders?](#118-how-do-you-avoid-vendor-lock-in-with-these-builders)
- [119: How do you export a project from these tools?](#119-how-do-you-export-a-project-from-these-tools)
- [120: How would you design a multi-tenant app generated by an AI builder?](#120-how-would-you-design-a-multi-tenant-app-generated-by-an-ai-builder)
- [121: How do you monitor a generated app in production?](#121-how-do-you-monitor-a-generated-app-in-production)
- [122: How do you roll out a risky change safely?](#122-how-do-you-roll-out-a-risky-change-safely)
- [123: How do you keep AI generated dependencies under control?](#123-how-do-you-keep-ai-generated-dependencies-under-control)
- [124: How do you run a build and type check in CI for a generated project?](#124-how-do-you-run-a-build-and-type-check-in-ci-for-a-generated-project)
- [125: What is the difference between a preview deployment and a production deployment?](#125-what-is-the-difference-between-a-preview-deployment-and-a-production-deployment)
- [126: How do you handle database migrations across preview and production?](#126-how-do-you-handle-database-migrations-across-preview-and-production)
- [127: What is a materialized view and when would you use one?](#127-what-is-a-materialized-view-and-when-would-you-use-one)
- [128: How do you prevent N+1 queries in a generated app?](#128-how-do-you-prevent-n1-queries-in-a-generated-app)
- [129: How do you handle a long running AI generation job?](#129-how-do-you-handle-a-long-running-ai-generation-job)
- [130: How do you design a retry strategy for external API calls?](#130-how-do-you-design-a-retry-strategy-for-external-api-calls)
- [131: What is idempotency and why does it matter for payments?](#131-what-is-idempotency-and-why-does-it-matter-for-payments)
- [132: How do you secure webhooks in a generated app?](#132-how-do-you-secure-webhooks-in-a-generated-app)
- [133: What is CORS and how does it affect generated apps?](#133-what-is-cors-and-how-does-it-affect-generated-apps)
- [134: What is the difference between SSG, SSR and ISR in Next.js?](#134-what-is-the-difference-between-ssg-ssr-and-isr-in-nextjs)
- [135: How do you measure Core Web Vitals in a deployed app?](#135-how-do-you-measure-core-web-vitals-in-a-deployed-app)
- [136: What causes layout shift in generated pages, and how do you fix it?](#136-what-causes-layout-shift-in-generated-pages-and-how-do-you-fix-it)
- [137: How do you handle timezones in a generated app?](#137-how-do-you-handle-timezones-in-a-generated-app)
- [138: How do you choose between Postgres JSONB and normalized tables?](#138-how-do-you-choose-between-postgres-jsonb-and-normalized-tables)
- [139: How do you handle concurrent edits to the same row?](#139-how-do-you-handle-concurrent-edits-to-the-same-row)
- [140: What is an edge function, and when should a generated app use one?](#140-what-is-an-edge-function-and-when-should-a-generated-app-use-one)
- [141: How do you plan for scale when a prototype from one of these tools goes to production?](#141-how-do-you-plan-for-scale-when-a-prototype-from-one-of-these-tools-goes-to-production)
- [142: What security headers should a deployed generated app send?](#142-what-security-headers-should-a-deployed-generated-app-send)
- [143: How does a Content Security Policy interact with inline scripts and generated code?](#143-how-does-a-content-security-policy-interact-with-inline-scripts-and-generated-code)
- [144: How do you handle third party scripts safely?](#144-how-do-you-handle-third-party-scripts-safely)
- [145: How do you audit an app built with these tools before launch?](#145-how-do-you-audit-an-app-built-with-these-tools-before-launch)
- [146: How would you recover from a data leak caused by a misconfigured policy?](#146-how-would-you-recover-from-a-data-leak-caused-by-a-misconfigured-policy)
- [147: How would you pick a builder for a team that must keep the code long term?](#147-how-would-you-pick-a-builder-for-a-team-that-must-keep-the-code-long-term)
- [148: A stakeholder wants a prototype in two days. How do you use these tools responsibly?](#148-a-stakeholder-wants-a-prototype-in-two-days-how-do-you-use-these-tools-responsibly)
- [149: How would you explain the risks of AI app builders to a non technical manager?](#149-how-would-you-explain-the-risks-of-ai-app-builders-to-a-non-technical-manager)
- [150: How would you design a review process for code produced by these tools?](#150-how-would-you-design-a-review-process-for-code-produced-by-these-tools)

---

# Easy Questions (1-50)

## 1: What is v0?

v0 is a prompt-based app builder from Vercel. You describe a user interface or an app in plain language, and v0 generates code for it, mostly React and Next.js with Tailwind CSS and shadcn/ui components. You can preview the result, keep iterating in a chat, and deploy the project to Vercel.

## 2: What is Bolt?

Bolt, sold as bolt.new, is an AI app builder from StackBlitz. You describe the app you want, and Bolt writes the files, installs packages and runs a dev server in the browser. It can build front end and back end code, so it is often used for full stack prototypes.

## 3: What is Lovable?

Lovable is an AI app builder that generates a React single page app, usually with Vite, TypeScript and Tailwind CSS. You describe the app in a chat, Lovable edits the code and shows a live preview, and you can publish the app from the same interface. It has a built-in Supabase integration for data and authentication.

## 4: What do v0, Bolt and Lovable have in common?

All three turn natural language prompts into working web apps. Each one has a chat panel, a live preview, and a way to edit the generated code. They also use AI models to write and change files, and they all charge for usage through credits or tokens.

## 5: What does vibe coding mean?

Vibe coding is a way of building software where you describe what you want in natural language and let an AI write most of the code. You review the result by running it and looking at the preview, rather than reading every line. The term was popularized in 2025, and these three tools are common ways to do it.

## 6: What is the main difference between v0 and Bolt?

v0 focuses on generating UI and front end code that fits into a Next.js or React project, and it is tightly tied to the Vercel platform. Bolt runs a full Node.js environment in the browser, so it can install packages and run both front end and back end code in one place. In short, v0 is UI first and Bolt is full stack first.

## 7: What is the main difference between Lovable and Bolt?

Lovable generates a fixed style of app, a React and Vite project with Supabase as the usual backend, and it is built around that path. Bolt is more open in what it can run, because it executes code in a browser based Node.js environment. Lovable tends to give a more guided experience for apps with a database and login.

## 8: What is a prompt in an AI app builder?

A prompt is the text instruction you give the builder, such as "Add a settings page with a dark mode toggle". Good prompts name the page, the data, the layout and the behavior you expect. Most builders also let you attach images or refer to an earlier message to guide the output.

## 9: What is a project in v0, Bolt and Lovable?

A project is the container for one app. It holds the generated files, the chat history, the preview and the deployment settings. Each tool stores projects in its own workspace, and you can usually connect a project to a Git repository so you can keep the code outside the tool.

## 10: What is the preview pane?

The preview pane shows the running app as you build it. Each change you make in the chat updates the preview, so you can check the result without starting a local server. It is the main way beginners check whether a prompt worked.

## 11: What is iterative prompting?

Iterative prompting means you build an app in small steps. You start with a basic version, then ask for one change at a time, check the preview, and refine. Smaller prompts usually produce fewer errors than one large prompt that asks for everything.

## 12: What is a starter template?

A starter template is a pre-built app or layout that the builder can start from. Templates save time because they already include routing, styling and common components. Each tool offers its own set of templates, and you can also start from a blank project.

## 13: What is Next.js?

Next.js is a React framework from Vercel. It adds routing, server rendering, API routes and build tooling on top of React. v0 generates Next.js code by default, so knowing Next.js helps you read and edit the output.

## 14: What is Vite?

Vite is a fast build tool and development server for front end projects. It serves source files quickly during development and bundles them for production. Lovable generates Vite based projects, so a Vite app is a common output from that tool.

## 15: What is Tailwind CSS?

Tailwind CSS is a utility first CSS framework. You style elements by adding small classes like `flex` or `p-4` directly in the markup. All three tools use Tailwind in their generated code, so the styling in the output is usually utility based.

## 16: What is shadcn/ui?

shadcn/ui is a collection of accessible React components that you copy into your project instead of installing as a package. They are built with Tailwind CSS and Radix UI primitives. v0 uses shadcn/ui components heavily, which is why its output looks consistent across apps.

## 17: What is a component in these generated apps?

A component is a reusable piece of UI, such as a button, a card or a form. In React based output, each component is a function that returns JSX. Generated apps are split into many small components, and each one can be edited on its own.

## 18: What is WebContainers?

WebContainers is a technology from StackBlitz that runs a Node.js environment inside the browser. It lets Bolt install npm packages and start dev servers without a remote machine for each project. Because of it, Bolt can run a full project directly in the browser tab.

## 19: What is a dev server?

A dev server is a local process that serves your app while you develop it. It reloads the page when files change and handles things like module bundling. Bolt starts a dev server inside its browser environment, and Lovable and v0 handle the same job on their own infrastructure.

## 20: What does it mean to publish or deploy an app?

Publishing or deploying makes the app available on a public URL. Each tool has its own path for this. v0 deploys to Vercel, Lovable publishes to its own hosted domain, and Bolt can deploy through connected hosting services. A deployed app is separate from the preview.

## 21: What is a Git repository and why does it matter here?

A Git repository stores your code with its full history. Connecting an AI builder project to a repository lets you keep your own copy of the code, review changes with pull requests, and move the app to another host later. It is a safety net against vendor lock in.

## 22: What is GitHub sync?

GitHub sync keeps an AI builder project and a GitHub repository in step. Lovable supports two way sync with GitHub, so changes made in the chat appear in the repo and edits pushed to the repo show up in the builder. v0 and Bolt also support exporting or connecting code to GitHub, but the exact flow varies by tool and plan.

## 23: What is a credit or token limit?

Credits or tokens are the units of AI usage that each tool charges for. Every prompt, file read and generated response uses some of them. When you run out, you may be blocked from building until the next billing period or until you buy more. Large prompts and long chats tend to use more.

## 24: What is a free tier?

A free tier is a plan with a small monthly allowance of credits or messages, so you can try the tool without paying. Free plans usually have limits on private projects, deployments or advanced features. Check the current pricing page, because these limits change.

## 25: What is a backend in these apps?

A backend is the server side part of an app. It handles data storage, authentication, business rules and API calls that should not run in the browser. Bolt can generate backend code in Node.js, while Lovable usually uses Supabase as its backend, and v0 most often generates Next.js route handlers and server actions.

## 26: What is a database?

A database stores the data your app needs, such as users, orders or posts. Data survives page reloads and deployments, unlike state that lives only in the browser. AI app builders often connect to a hosted database such as Supabase or a Vercel service rather than a local file.

## 27: What is authentication?

Authentication confirms who a user is, usually with an email and password, a magic link or a social login. Apps also need authorization to decide what each user can do. Most generated apps use a managed auth service, which is safer than writing login code from scratch.

## 28: What is Supabase?

Supabase is an open source backend platform built on PostgreSQL. It provides a hosted Postgres database, authentication, file storage and APIs. Lovable has an integration with Supabase, so a generated app can store data and log users in without extra setup.

## 29: What is an API route?

An API route is a server side endpoint that handles requests from the browser. In Next.js, a route handler lives in the app folder and responds to HTTP methods like GET and POST. v0 often generates these routes when an app needs to call a service with a secret key.

## 30: What is an environment variable?

An environment variable is a named value set outside the code, such as an API key or a database URL. You store secrets in environment variables so they stay out of the source files. AI builders provide a settings area where you add these values for each project.

## 31: Why should you never put a secret key in front end code?

Front end code runs in the user's browser, so anyone can read it. A secret key placed there can be stolen and used to run up costs or read private data. Keys that must stay private belong on the server, and the browser should only receive the public keys the service expects.

## 32: What is a component library?

A component library is a set of ready made UI parts, such as buttons, dialogs and tables. Using one speeds up development and keeps the design consistent. shadcn/ui, Material UI and Chakra UI are common examples, and v0 is built around shadcn/ui.

## 33: What is responsive design?

Responsive design means a layout adapts to different screen sizes, such as phones and desktops. Tailwind CSS has breakpoint prefixes like `md:` and `lg:` that change styles at set widths. You can ask an AI builder to make a page responsive, then check it in the preview at several widths.

## 34: What is a form in a generated app?

A form collects input from the user, such as a sign up or contact form. Generated forms often use React state to track inputs and validation rules to check them. Some builders use libraries such as React Hook Form and Zod for this.

## 35: What is validation?

Validation checks that user input is in the right shape before the app uses it. For example, an email field must contain an at sign, and a price must be a positive number. Validation should happen on the server as well as in the browser, because the browser check can be bypassed.

## 36: What is a responsive preview and why check it?

A responsive preview shows how the app looks at different screen widths or devices. AI builders can produce layouts that look fine on desktop but break on a phone. Checking widths early saves rework later.

## 37: What is hot reload?

Hot reload updates the running app as soon as a file changes, without a full page reload when possible. It makes development faster because you see changes right away. The preview in these tools depends on hot reload or a similar live update mechanism.

## 38: What is a build step?

A build step turns source code into optimized files for production. It can minify code, bundle modules and check types. Before you deploy, the tool runs a build, and a build error will stop the deployment.

## 39: What is TypeScript and why does it appear in generated code?

TypeScript is JavaScript with static types. It catches many errors before the code runs. Lovable and v0 both generate TypeScript by default, so the output is typed and the editor can warn you about mistakes.

## 40: What is a console error in the preview?

A console error is a message the browser logs when something fails, such as a missing import or a network request that returns an error. Reading the console is often the fastest way to find out why a preview is blank. Copy the error into the chat when you ask the builder for a fix.

## 41: What is a regression?

A regression is a bug that appears in code that used to work, usually after a change. AI builders can cause regressions when they edit files they did not need to touch. Testing the main flows after each change helps you catch them.

## 42: What is a rollback?

A rollback returns the app to an earlier version. Most builders keep a version history, so you can restore a working state after a bad prompt. Using Git also gives you a rollback path.

## 43: What is a custom domain?

A custom domain is your own address, such as app.example.com, that points to the deployed app. Each tool lets you attach a domain in its publishing settings, and you must add DNS records with your domain provider. The exact steps differ by tool, so check its current docs.

## 44: What is server side rendering?

Server side rendering means the server builds the HTML for a page before sending it to the browser. This improves first load time and search engine indexing. Next.js, which v0 targets, supports server side rendering by default for many routes.

## 45: What is a single page app?

A single page app loads one HTML page and uses JavaScript to change the view as the user navigates. Lovable apps are usually single page apps built with React and a client side router. The trade off is that search engines and first page loads need extra care.

## 46: What is a prompt used to explain code?

You can ask the builder to explain a file, a function or an error. For example, "Explain how the cart total is calculated" makes the tool describe the logic in plain words. This helps you learn the generated code instead of accepting it blindly.

## 47: What is a sandbox?

A sandbox is an isolated environment where code runs with limited access to the rest of the system. Bolt's browser based runtime is one example. Sandboxes protect your machine and other projects from code that the AI writes.

## 48: What does it mean that the AI can make mistakes?

The model can produce code that looks right but fails, uses an API that does not exist, or ignores part of the prompt. You need to test each generated feature and read important logic. Treat the output as a draft that a developer reviews.

## 49: What is a package manager?

A package manager installs and tracks third party libraries. npm, pnpm and yarn are common ones in JavaScript projects. Bolt runs npm inside its browser environment, and v0 and Lovable manage dependencies in the generated project.

## 50: Why should you review the generated code?

Generated code can have security holes, slow queries, missing error handling or unused dependencies. Reviewing the code catches these issues before the app reaches real users. Even a short read of the main files teaches you how the app works.

---

# Moderate Questions (51-100)

## 51: How do you write a good prompt for an AI app builder?

Start with the goal, then name the pages, data and behavior you need. Mention the layout, the colors or the component library when they matter. Keep each prompt focused on one change, and mention what should not change so the tool leaves working parts alone.

## 52: How do you keep a long chat from getting confused?

Long chats fill up with old context, and the model can mix up earlier decisions. Start a fresh chat for a new feature, and summarize the current state of the app in the first message. Some tools let you save standing instructions, which helps the model stay consistent.

## 53: How do you ask an AI builder to fix a bug?

Give the exact error message, the steps to reproduce it and the file or page where it happens. Ask for a minimal fix that does not change unrelated code. If the first fix fails, paste the new error rather than repeating the same request.

## 54: How do you connect a Lovable app to Supabase?

In Lovable, you connect a Supabase project from the integrations area, or ask Lovable to create a new project for you. After the connection, the app can read and write tables through the Supabase client. Check the current Lovable docs for the exact menu names, since the UI changes often.

## 55: What is the Supabase anon key and is it safe in the browser?

The anon key is the public key that identifies your project to the Supabase API. It is meant for browser use, but it only gives the access that your row level security policies allow. The service role key is different, and it must never reach the browser.

## 56: What is row level security?

Row level security, or RLS, is a Postgres feature that limits which rows a user can read or change. In Supabase, you turn it on per table and write policies that check the user ID. Without RLS on a table, anyone with the anon key can read it through the API.

## 57: Show a basic Supabase query in a React component.

```js
import { createClient } from "@supabase/supabase-js";

const supabase = createClient(
  import.meta.env.VITE_SUPABASE_URL,
  import.meta.env.VITE_SUPABASE_ANON_KEY,
);

export async function loadTasks() {
  const { data, error } = await supabase
    .from("tasks")
    .select("id, title, done")
    .order("created_at", { ascending: false });

  if (error) throw error;
  return data;
}
```

This is a Vite style setup, so the variables use the `VITE_` prefix. A Next.js app would use `NEXT_PUBLIC_` names instead.

## 58: How do environment variables differ between Vite and Next.js?

Vite exposes variables that start with `VITE_` to the browser through `import.meta.env`. Next.js exposes variables that start with `NEXT_PUBLIC_` to the browser through `process.env`. Any variable without the public prefix stays on the server, which is where secrets should go.

## 59: How do you add a Next.js route handler?

Create a `route.js` file in the app folder, then export a function named after the HTTP method. The handler receives a Request and returns a Response.

```js
// app/api/health/route.js
export async function GET() {
  return Response.json({ status: "ok" });
}
```

v0 uses this pattern when an app needs a server endpoint, for example to call a paid API with a secret key.

## 60: What is a server action?

A server action is a function marked with `"use server"` that runs on the server and can be called from a form or client component. It removes the need to write a separate API route for simple mutations. Next.js handles the network call and serialization for you.

## 61: How do you validate form input with Zod?

Define a schema with Zod, then parse the input with it before saving. Zod returns a clear error when the data does not match.

```js
import { z } from "zod";

const signupSchema = z.object({
  email: z.email(),
  password: z.string().min(8),
});

const result = signupSchema.safeParse({
  email: "dev@example.com",
  password: "longpass1",
});
if (!result.success) {
  console.log(result.error.issues);
}
```

Use the same schema on the server, since browser checks can be skipped.

## 62: How do you fetch data in a React app generated by these tools?

For simple reads, you can call the API in a `useEffect` hook or use the framework's data loading. For caching, retries and loading states, many generated apps use TanStack Query. The library keeps server data separate from local UI state.

```js
import { useQuery } from "@tanstack/react-query";

export function useTasks() {
  return useQuery({
    queryKey: ["tasks"],
    queryFn: loadTasks,
  });
}
```

## 63: How do you handle loading and error states in a generated page?

Each data call has three states: loading, error and success. Render a skeleton or spinner while loading, a message with a retry button on error, and the data otherwise. Ask the builder to add these states explicitly, since the default output often shows only the success path.

## 64: What is client side routing?

Client side routing changes the visible page without a full browser reload. React Router is a common library for this in Vite based apps. Next.js uses file based routing with its App Router, so the folder structure defines the URLs.

## 65: How does file based routing work in Next.js?

Each folder under the app directory can hold a `page.js` file, which becomes a route. Nested folders create nested URLs, and a `layout.js` file wraps the pages below it. The folder name becomes part of the URL.

## 66: How do you deploy a v0 project?

You can deploy a v0 project to Vercel directly from the v0 interface. The deployment uses the project's Next.js build, and you can set environment variables in the Vercel project settings. Check the current v0 docs for the exact deploy button and settings.

## 67: How do you add a custom domain to a Vercel deployment?

Add the domain in the project settings on Vercel, then update your DNS records as Vercel instructs. Vercel issues the TLS certificate once the DNS check passes. Domains that point to Vercel should use the records shown in the dashboard, not guesses from another guide.

## 68: What happens when you edit generated code outside the builder?

The builder may overwrite your edits when you ask it to change the same file. Keep manual changes in a Git branch, and sync them back through the repo if the tool supports it. Tell the builder which files you edited by hand so it reads them before making changes.

## 69: How do you debug a blank preview?

Open the browser console and look for a runtime error, a failed import or a network error. Check that the entry file exists and exports a component. Then ask the builder for a fix with the exact error text, since a blank screen usually comes from one broken file.

## 70: What is a lint error and why does it matter?

A lint error is a rule violation reported by ESLint or a similar tool, such as an unused variable or a missing hook dependency. Some are real bugs, such as a stale value in an effect. Fix them when they point to a real issue, and avoid turning off rules just to silence the output.

## 71: How do you handle a dependency conflict in Bolt?

Bolt runs npm inside the browser, so install errors show up in its terminal output. Read the conflicting version ranges, then pin a compatible version in package.json. Ask Bolt to make the change in one step, then check that the dev server restarts without errors.

## 72: How do you add file uploads with Supabase Storage?

Create a bucket in Supabase Storage, set access policies, then call the upload method from the client. The policies control who can write to the bucket, so they are the main security control.

```js
const file = event.target.files[0];
const { data, error } = await supabase.storage
  .from("avatars")
  .upload(`public/${file.name}`, file, { upsert: true });
```

Use unique file names in production to avoid overwrites.

## 73: How do you add realtime updates?

Supabase Realtime can push table changes to subscribed clients. Subscribe to a channel for a table, handle the change events, and clean up the subscription when the component unmounts. Realtime respects your RLS policies, so users only receive rows they can read.

## 74: How do you set up SEO for a generated app?

Set a unique title and meta description for each page, use semantic headings, and add Open Graph tags for link previews. Next.js apps can export metadata from each route. Single page apps need extra work, such as pre-rendering or server rendering, before search engines index the content well.

## 75: How do you add payments to a generated app?

Most apps use Stripe Checkout or Stripe's hosted pages rather than building card forms. The server creates a checkout session with the secret key, and the browser redirects to the hosted page. Never put the secret key in the client, and verify webhook signatures on the server before you grant access.

## 76: How do you test a generated app?

Start with a few end to end tests for the main flows, such as sign up, creating an item and checking out. Playwright is a common choice because it drives a real browser. Unit tests with Vitest fit pure functions and validation logic. Ask the builder to write the tests after each feature, so regressions show up early.

## 77: What is an error boundary in React?

An error boundary is a component that catches render errors in its child tree and shows a fallback instead of a blank screen. React requires a class component for this, or a library such as react-error-boundary. Place boundaries around risky parts of the page, such as a chart or a third party widget.

```js
import { Component } from "react";

export class ErrorBoundary extends Component {
  state = { hasError: false };

  static getDerivedStateFromError() {
    return { hasError: true };
  }

  render() {
    if (this.state.hasError) return <p>Something went wrong.</p>;
    return this.props.children;
  }
}
```

## 78: How do you make a generated page accessible?

Use real button and link elements, add alt text to images, and make sure every form field has a label. Check that the page works with the keyboard alone and that color contrast is readable. shadcn/ui components are built on Radix primitives, which handle much of the focus and ARIA work for you.

## 79: How do you improve the performance of a generated app?

Compress and resize images, lazy load routes and heavy components, and avoid fetching the same data in many places. Check the bundle size after each big change, since AI generated code can pull in large libraries. Measure with Lighthouse or the browser performance panel rather than guessing.

## 80: What is code splitting?

Code splitting splits the bundle into smaller files that load when needed. In React, `React.lazy` and dynamic imports do this for components. It reduces the first load time, which matters for apps that include charts or editors.

```js
import { lazy, Suspense } from "react";

const Chart = lazy(() => import("./Chart.jsx"));

export function Dashboard() {
  return (
    <Suspense fallback={<p>Loading chart...</p>}>
      <Chart />
    </Suspense>
  );
}
```

## 81: How do you manage state in a generated app?

Keep local UI state in the component with `useState`, and move shared state to context or a store such as Zustand when several components need it. Server data belongs in a data fetching library rather than a global store. Ask the builder to explain where each piece of state lives before it adds a new store.

## 82: What is the difference between server state and client state?

Server state is data owned by a backend, such as a list of orders, and it can change without the client knowing. Client state is UI data that lives only in the browser, such as whether a menu is open. Mixing them often causes stale data, so keep them in separate tools.

## 83: How does Figma import or design handoff work with these tools?

v0 and Lovable can start from an image or a description of a design, and the generated code tries to match the layout. Figma is commonly used as a source of tokens such as colors and spacing that you describe in the prompt. The output matches the design only as closely as the prompt and the reference image allow, so compare the preview side by side with the design.

## 84: What are v0 design systems?

v0 added design system support in 2026, which lets a team give v0 its own components, colors, fonts and patterns. Generated apps then follow those rules instead of the default style. Check the current v0 docs for how a team sets up and shares a design system, since the feature is new and changing.

## 85: What is a knowledge or instructions file in Lovable?

Lovable lets you store project instructions that the model reads on each request. You can use them to describe coding conventions, naming rules or the design system. Keep the notes short and specific, since long instructions use more tokens and can conflict with each other.

## 86: How does Bolt use tokens, and why do large prompts cost more?

Bolt charges usage based on the tokens the model reads and writes. Large projects send more files as context, so each change costs more than in a small project. Smaller, focused prompts and fewer large file rewrites keep usage down.

## 87: How do teams share a project in these tools?

Each tool has team or workspace features that let several people edit the same project. Bolt added real time multiplayer collaboration in 2026, and Lovable has supported collaborators on projects. Roles and permissions differ by plan, so check the current docs before you give a client access.

## 88: How do you reduce the chance of the AI rewriting working code?

Name the files and functions you want changed, and say what must stay the same. Ask for one change per prompt, and check the diff or the preview after each step. If the builder keeps breaking a feature, ask it to add a test for that feature first.

## 89: How do you use Git branches with an AI builder?

Create a branch for each experiment or feature, and merge only after you test the result. Connect the builder project to a repo that is protected by pull requests. This keeps the main branch stable while the AI keeps changing the working copy.

## 90: How do you handle secrets when you share a project with others?

Keep secret values in the environment settings of the hosting platform, not in the code or the chat. Remove any keys pasted into a prompt, and rotate them if they leaked. Give team members access through the tool's roles rather than sharing one account.

## 91: How do you send transactional email from a generated app?

Use an email service such as Resend or Postmark, and call it from a server side route or a server action. Keep the API key on the server, and set up a verified sending domain. Calling the email API from the browser exposes the key and can allow spam.

## 92: How do you run scheduled jobs in a generated app?

Use a platform cron feature, such as Vercel Cron Jobs for a Vercel deployment, or a Supabase scheduled function, to call an endpoint on a schedule. The endpoint should check a secret header so that only the scheduler can call it. Keep jobs idempotent, so a retry does not charge a user twice.

## 93: What is optimistic UI?

Optimistic UI updates the screen before the server confirms the change, then rolls back if the request fails. It makes actions feel instant, such as liking a post. Libraries like TanStack Query support this with mutation callbacks.

## 94: How do you add analytics to a generated app?

Add an analytics script or SDK, such as Vercel Analytics for Vercel deployments, and track only the events you need. Respect consent rules for your users' region. Keep analytics keys in the environment settings and not in the source.

## 95: How do you structure a prompt that asks for a database schema?

Describe the entities, their fields and the relations between them, then ask for the SQL migration and the RLS policies together. Name the primary keys and the owner column that policies will check. Review the SQL before you run it on a shared database.

```sql
create table tasks (
  id uuid primary key default gen_random_uuid(),
  user_id uuid not null references auth.users(id),
  title text not null,
  done boolean not null default false,
  created_at timestamptz not null default now()
);

alter table tasks enable row level security;

create policy "Users manage own tasks"
on tasks for all
using (auth.uid() = user_id)
with check (auth.uid() = user_id);
```

## 96: What does the auth.uid function do in Supabase policies?

`auth.uid()` returns the ID of the user who made the request, based on the JWT. Policies compare that value with a column such as `user_id`. Because it comes from the token, the user cannot fake it from the browser.

## 97: How do you handle the difference between development and production data?

Use separate projects or databases for development and production, and point each environment at its own keys. Seed the development database with test data, never real customer records. Mixing them is a common way to leak data or break live users.

## 98: What is a migration and why use one?

A migration is a versioned change to a database schema, such as adding a column. Migrations let you apply the same change to every environment and track it in Git. Supabase supports migration files in its CLI, so ask the builder to write changes as migrations rather than manual edits in the dashboard.

## 99: How do you find out why a deployed app behaves differently from the preview?

Compare the environment variables, the build logs and the Node or runtime version between the two. A missing variable or a different base URL often causes the difference. Check the server logs for errors that the preview hides.

## 100: How do you decide between v0, Bolt and Lovable for a project?

Use v0 when you need polished UI inside a Next.js and Vercel project. Use Bolt when you want to run and install packages in a full Node.js environment in the browser. Use Lovable when you want a guided React app with Supabase for data and auth. Also consider code ownership, pricing, team needs and how much you plan to edit the code by hand.

# Advanced Questions (101-150)

## 101: How does Bolt run a Node.js project inside a browser tab?

Bolt relies on WebContainers, which boot a Node.js like runtime with a virtual file system, a process model and a networking layer, all compiled to WebAssembly and JavaScript. The dev server runs inside that runtime, and the preview is served from a virtual origin. This is why the project does not need a remote VM for each user, but it also means browser limits such as memory and cross origin isolation apply.

## 102: Why does WebContainers need cross origin isolation?

WebContainers use SharedArrayBuffer, and browsers only expose it when the page is cross origin isolated. The page must send the right Cross-Origin-Opener-Policy and Cross-Origin-Embedder-Policy headers. If those headers are missing, the runtime cannot start, so a self hosted copy of a WebContainer based tool needs careful header setup.

## 103: What are the security risks of running AI written code in a browser sandbox?

The sandbox limits what generated code can touch on your machine, but it does not stop code from calling external APIs or leaking data that the app can read. Malicious prompts can also ask the model to add a backdoor, a hidden request or a dependency with a supply chain risk. Review new dependencies and outbound requests before you trust the output.

## 104: How do you assess the quality of generated code?

Check correctness with tests, then review the architecture, error handling, data access and dependency list. Look at how state moves through the app and whether components have clear responsibilities. Run a type check, a linter and a build in CI, since the preview alone does not show type errors or unused code.

## 105: What is prompt injection, and does it affect these tools?

Prompt injection happens when text in the data the model reads tells it to do something the user did not intend. In an app builder, a pasted document, a scraped web page or a database row can carry such text. Treat any external content as data, and review generated changes that touch auth, payments or external calls.

## 106: What are the most common RLS mistakes in AI generated Supabase apps?

The most common mistake is leaving RLS off on a new table, which exposes it through the anon key. Another is writing a policy with `using (true)`, which allows every row. A third is using `user_metadata` in a policy, because users can change that field. Test each table as an anonymous user and as a second user.

## 107: How do you test RLS policies?

Run queries with the anon key and a real user token, then check that the rows returned match the expected owner. Write tests that try to read and update another user's rows, and expect them to fail. Supabase's SQL editor can run queries as a role, which helps during review.

## 108: Why is the service role key dangerous in these apps?

The service role key bypasses RLS, so any code that uses it has full access to the database. If it reaches the browser, an attacker can read or change any row. Keep it in server only environment variables, and use it in a small number of server routes with clear checks.

## 109: How do you handle authorization in a server route?

Verify the session or token on the server before doing any work, then check that the user owns or can access the requested resource. Do not trust IDs from the request body without a check. Return 403 for a known user without rights and 401 for a missing or invalid session.

```js
export async function DELETE(request, { params }) {
  const user = await getUserFromRequest(request);
  if (!user) return Response.json({ error: "Unauthorized" }, { status: 401 });

  const item = await findItem(params.id);
  if (!item || item.ownerId !== user.id) {
    return Response.json({ error: "Forbidden" }, { status: 403 });
  }

  await deleteItem(item.id);
  return new Response(null, { status: 204 });
}
```

Here `getUserFromRequest`, `findItem` and `deleteItem` stand in for your own helpers.

## 110: How do you prevent server side request forgery in generated apps?

If the server fetches a URL that a user provides, it can reach internal services or cloud metadata endpoints. Allow only known hosts, resolve and check the IP address, and block private ranges. Avoid following redirects to unexpected hosts.

## 111: How does Next.js caching affect a generated app?

Next.js caches fetch responses and rendered routes depending on the version and the route type. A page can show stale data if you do not set revalidation or dynamic rendering correctly. Check the caching rules for your Next.js version, since they changed across major releases.

## 112: How do you set revalidation for a route in Next.js?

Export a `revalidate` value from the route segment to set a time based cache, or call `revalidatePath` or `revalidateTag` after a mutation. The right choice depends on how fresh the data must be. Test the app after a write to confirm that the new data appears.

```js
export const revalidate = 60;
```

## 113: What causes hydration mismatch errors?

A hydration mismatch happens when the HTML from the server differs from the first render on the client. Common causes are reading `window` or `Date.now()` during render, or rendering random values. Move browser only logic into an effect or guard it with a client check.

## 114: How do you stream AI responses inside a generated app?

Stream the model output from a server route using a `ReadableStream` or the streaming helpers in the AI SDK. The browser reads chunks and appends them to the UI as they arrive. Handle aborts and errors, because a dropped connection can leave a half written message.

## 115: How do you rate limit calls to an AI API in a generated app?

Put the rate limit on the server route that calls the model, not in the browser. Use a per user key and a token bucket or a sliding window, and store counters in a shared store such as Redis or a database table. Return a 429 response with a retry hint when the limit is hit.

## 116: How does connection pooling matter for Supabase apps at scale?

Each Postgres connection uses server memory, so many serverless function instances can exhaust the connection limit. Supabase offers a pooler, such as Supavisor, that multiplexes connections. Use the pooled connection string for serverless functions, and keep the direct connection for migrations.

## 117: What are the trade offs of serverless functions in these apps?

Serverless functions scale to zero and need no server management, but each cold start adds latency. They also limit execution time and make long lived connections harder. Keep the work short, reuse clients across warm invocations, and move long jobs to a queue.

## 118: How do you avoid vendor lock in with these builders?

Connect the project to a Git repository you own, and keep the code in standard frameworks such as React and Next.js. Store the database schema as migrations, and keep the data in a database you can export. Avoid tool specific runtime features in the core logic so you can move the app later.

## 119: How do you export a project from these tools?

v0 projects can be opened in Git and moved to another host, and Bolt projects can be downloaded or synced to a repository. Lovable supports a GitHub connection for the code. Check the current export options in each tool, since the methods and the plan rules have changed over time.

## 120: How would you design a multi-tenant app generated by an AI builder?

Add a tenant ID to every row, enforce it with RLS or with a tenant check in every server query, and index the tenant column. Keep tenant data isolated in logs and caches, and test that one tenant cannot read another's rows. The prompt for the builder should state the tenancy rule explicitly, since the model may not add it by default.

## 121: How do you monitor a generated app in production?

Collect server logs, error tracking and uptime checks. Set up alerts for error rate spikes and slow routes, and tag errors with the release or commit ID. Without monitoring, a generated app can fail silently after a change.

## 122: How do you roll out a risky change safely?

Use a preview deployment or a branch to check the change first, then ship it behind a feature flag if the tool or your stack supports one. Run the database migration before the code that depends on it, and keep the old code path ready until the change is verified. Have a rollback plan that you have tried.

## 123: How do you keep AI generated dependencies under control?

Review each new package for maintenance, license and size, and prefer packages the project already uses. Lock versions with a lockfile and check for known vulnerabilities with `npm audit`. Remove unused packages, since the model often adds a library to solve a small problem.

## 124: How do you run a build and type check in CI for a generated project?

Add a workflow that installs dependencies with a lockfile, runs the type checker, the linter and the build, and fails if any step fails. Run the tests on each pull request. This catches errors that the preview hides, such as type mismatches.

```yaml
name: ci
on: [pull_request]
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
          cache: npm
      - run: npm ci
      - run: npx tsc --noEmit
      - run: npm run lint
      - run: npm run build
```

## 125: What is the difference between a preview deployment and a production deployment?

A preview deployment is built from a branch or pull request and gets its own URL, so you can test changes before they go live. A production deployment serves the main branch to real users. Use separate environment variables and databases for each, so a preview cannot write to production data.

## 126: How do you handle database migrations across preview and production?

Run migrations from the same versioned files in every environment, and apply them to the preview database before merging. Make changes backward compatible first, such as adding a nullable column, then deploy the code, then remove the old column in a later migration. This lets the old and new code run side by side during a rollout.

## 127: What is a materialized view and when would you use one?

A materialized view stores the result of a query as a table that you refresh on a schedule or on demand. It helps when a dashboard query is slow and the data can be a few minutes old. Refresh it with `refresh materialized view`, and index it like a normal table.

## 128: How do you prevent N+1 queries in a generated app?

An N+1 query runs one query for a list, then one more query for each item. Fetch related rows in one query with a join or an `in` filter, or use Supabase's nested select syntax. Check the query count in your logs when a page feels slow.

```js
const { data } = await supabase
  .from("orders")
  .select("id, total, customers(name)");
```

## 129: How do you handle a long running AI generation job?

Move the job out of the request cycle. The server creates a job row with a status, starts the work in a queue or background function, and the client polls or subscribes for updates. Store partial results so a failure does not lose the work already done.

## 130: How do you design a retry strategy for external API calls?

Retry only errors that may succeed later, such as timeouts, 429 and 5xx responses. Use exponential backoff with jitter, and set a maximum number of attempts. Make the write operations idempotent with an idempotency key, so a retry does not create duplicates.

## 131: What is idempotency and why does it matter for payments?

An idempotent operation gives the same result when repeated. Payment APIs such as Stripe accept an idempotency key so a retried request does not charge the customer twice. Store the key with the order, and return the saved result when the same key comes in again.

## 132: How do you secure webhooks in a generated app?

Verify the signature that the provider sends with the raw request body and the webhook secret. Reject requests with a stale timestamp to block replays. Process each event ID only once, because providers retry deliveries.

## 133: What is CORS and how does it affect generated apps?

CORS is a browser rule that blocks a page from reading responses from another origin unless that origin allows it. A generated front end that calls a separate API domain needs the API to send the right headers. Same origin calls, such as Next.js route handlers, avoid this problem entirely.

## 134: What is the difference between SSG, SSR and ISR in Next.js?

Static site generation builds the page once at build time. Server side rendering builds it on each request. Incremental static regeneration rebuilds a static page in the background after a set time or on demand. Pick the mode based on how fresh the data must be and how many users see the page.

## 135: How do you measure Core Web Vitals in a deployed app?

Use field data from the Chrome User Experience Report or a real user monitoring tool, and lab data from Lighthouse. Track Largest Contentful Paint, Interaction to Next Paint and Cumulative Layout Shift. Generated apps often fail on large hero images and on layout shifts from late loading fonts or ads.

## 136: What causes layout shift in generated pages, and how do you fix it?

Layout shift happens when an image, font or late loaded component changes the size of the page after it has rendered. Set width and height on images, reserve space for dynamic content, and use `font-display` settings for web fonts. Skeleton states with the same size as the final content also help.

## 137: How do you handle timezones in a generated app?

Store timestamps in UTC, such as `timestamptz` in Postgres, and convert to the user's timezone only when you display them. Use the Temporal API or a library such as date-fns-tz for conversions when the built in `Date` is not enough. Avoid storing a local time string without its zone.

## 138: How do you choose between Postgres JSONB and normalized tables?

JSONB works well for flexible, rarely queried fields, such as settings. Normalized tables suit data you filter, join or enforce with constraints, such as orders and line items. Index JSONB paths that you query often, and avoid putting core relations inside JSON.

## 139: How do you handle concurrent edits to the same row?

Use optimistic concurrency with a version column, and reject an update when the version no longer matches. Alternatively, use row locks in a transaction for short critical sections. Show the user a clear message when a conflict happens, instead of silently overwriting the other change.

## 140: What is an edge function, and when should a generated app use one?

An edge function runs close to the user on a CDN network with a limited runtime. It suits short tasks such as redirects, header changes and personalization that need low latency. Heavy database work and long running tasks are better in a regular server function, because edge runtimes limit APIs and execution time.

## 141: How do you plan for scale when a prototype from one of these tools goes to production?

Measure the current bottleneck before you change anything. Add indexes for the slow queries, cache reads that change rarely, and move long jobs to a queue. Review the number of connections, the rate limits and the cost per user. Rewriting everything is rarely needed, but the prototype usually needs a review of data access.

## 142: What security headers should a deployed generated app send?

Send a Content Security Policy, `Strict-Transport-Security`, `X-Content-Type-Options` set to `nosniff`, and a sensible `Referrer-Policy`. Restrict `frame-ancestors` to block clickjacking. Set these in the framework or the host config, and test them with a header checker.

## 143: How does a Content Security Policy interact with inline scripts and generated code?

A strict CSP blocks inline scripts and `eval`, which can break some generated code or third party widgets. Use nonces or hashes for the scripts you need, and load widgets from allowed domains. Test the policy in report only mode first, so you see the violations before they break users.

## 144: How do you handle third party scripts safely?

Load only the scripts you need, and pin them to a known version when the provider allows it. Use `defer` or the framework's script loader, and check what data each script can read. A compromised third party script can read the whole page, so limit how many you add.

## 145: How do you audit an app built with these tools before launch?

Check the auth flows, the RLS policies, the server routes for missing checks, the secrets in the repo and the build output, and the dependency list for known issues. Run a dependency audit and a basic dynamic scan. Ask a second person to review the changes to auth and payments.

## 146: How would you recover from a data leak caused by a misconfigured policy?

Disable the exposed path first, such as the endpoint or the table access, then rotate any keys that were exposed. Find out which rows and fields were read from the logs, and follow the legal and notification rules that apply. Fix the policy, add a test that would have caught it, and document the timeline.

## 147: How would you pick a builder for a team that must keep the code long term?

Choose the stack first: React with Next.js and Vercel suits v0, a Node.js focused project suits Bolt, and a Vite React app with Supabase suits Lovable. Check whether the output is standard enough that a new team can maintain it without the tool. Require Git access, tests and a CI pipeline from day one, so the tool is only a code generator inside a normal process.

## 148: A stakeholder wants a prototype in two days. How do you use these tools responsibly?

Build the prototype with one of the tools and keep the scope narrow. Use mock data for anything that touches payments or personal data, and mark the prototype as not production ready. Before the prototype becomes real, schedule a review of auth, data access and dependencies, and move the code into a repository with CI.

## 149: How would you explain the risks of AI app builders to a non technical manager?

Explain that the builder writes code quickly, but the code still needs review, tests and security checks. Give the main risks in plain terms: wrong data access rules, leaked keys, unclear ownership of the code and unpredictable costs. Suggest a short checklist that the team follows before each release.

## 150: How would you design a review process for code produced by these tools?

Require every change to come through a pull request with a short description of what changed and why. Run type checks, lint, tests and a security scan in CI, and require a human review for auth, data access, payments and dependency changes. Keep a list of rules for the team, such as the approved libraries and the required tests, and update it when the tools or the team change.
