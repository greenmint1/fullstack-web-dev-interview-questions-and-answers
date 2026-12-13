# System Design with Next.js Interview Questions and Answers

_Last updated: December 13, 2026_

150 system design questions about Next.js with answers, split into three levels: 50 easy, 50 moderate and 50 advanced. The answers target Next.js 16 and the App Router, including Cache Components, `proxy.ts`, the `use cache` directive and the revalidation APIs (`cacheLife`, `cacheTag`, `updateTag` and `revalidateTag`). Legacy APIs such as the Pages Router and the old route segment caching options are mentioned only where they still show up in real projects.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Next.js, and why would a team choose it as the system boundary for a web product?](#1-what-is-nextjs-and-why-would-a-team-choose-it-as-the-system-boundary-for-a-web-product)
- [2: What is the difference between the App Router and the Pages Router in system terms?](#2-what-is-the-difference-between-the-app-router-and-the-pages-router-in-system-terms)
- [3: How do files in the app directory map to URLs?](#3-how-do-files-in-the-app-directory-map-to-urls)
- [4: What do layout, template, loading, and error files do?](#4-what-do-layout-template-loading-and-error-files-do)
- [5: What is the difference between Server Components and Client Components?](#5-what-is-the-difference-between-server-components-and-client-components)
- [6: Why should you push the 'use client' boundary as far down the tree as possible?](#6-why-should-you-push-the-use-client-boundary-as-far-down-the-tree-as-possible)
- [7: What kinds of values can cross from a Server Component to a Client Component as props?](#7-what-kinds-of-values-can-cross-from-a-server-component-to-a-client-component-as-props)
- [8: What is static rendering, and when does Next.js use it?](#8-what-is-static-rendering-and-when-does-nextjs-use-it)
- [9: What is dynamic rendering, and what makes a route dynamic?](#9-what-is-dynamic-rendering-and-what-makes-a-route-dynamic)
- [10: What is streaming in the App Router, and what problem does it solve?](#10-what-is-streaming-in-the-app-router-and-what-problem-does-it-solve)
- [11: How do loading.tsx and Suspense boundaries improve perceived performance?](#11-how-do-loadingtsx-and-suspense-boundaries-improve-perceived-performance)
- [12: What happens between a request arriving and the browser showing a page?](#12-what-happens-between-a-request-arriving-and-the-browser-showing-a-page)
- [13: What is hydration, and why can it be expensive on large pages?](#13-what-is-hydration-and-why-can-it-be-expensive-on-large-pages)
- [14: How do Route Handlers differ from page routes in the App Router?](#14-how-do-route-handlers-differ-from-page-routes-in-the-app-router)
- [15: How do dynamic route segments work in Next.js 16?](#15-how-do-dynamic-route-segments-work-in-nextjs-16)
- [16: What are route groups and parallel routes, and why would you use them?](#16-what-are-route-groups-and-parallel-routes-and-why-would-you-use-them)
- [17: What is the purpose of next.config.ts?](#17-what-is-the-purpose-of-nextconfigts)
- [18: What is the Data Cache, and how is it different from request memoization?](#18-what-is-the-data-cache-and-how-is-it-different-from-request-memoization)
- [19: What is the Full Route Cache, and what replaced it in Next.js 16?](#19-what-is-the-full-route-cache-and-what-replaced-it-in-nextjs-16)
- [20: What is the Router Cache on the client?](#20-what-is-the-router-cache-on-the-client)
- [21: What does next build produce, and what should an engineer check in its output?](#21-what-does-next-build-produce-and-what-should-an-engineer-check-in-its-output)
- [22: What are Server Actions at a high level?](#22-what-are-server-actions-at-a-high-level)
- [23: What is the purpose of proxy.ts in Next.js 16?](#23-what-is-the-purpose-of-proxyts-in-nextjs-16)
- [24: What does the next/image component do?](#24-what-does-the-nextimage-component-do)
- [25: What is next/font, and why does it matter for performance?](#25-what-is-nextfont-and-why-does-it-matter-for-performance)
- [26: How does the Metadata API work, and when should you use generateMetadata?](#26-how-does-the-metadata-api-work-and-when-should-you-use-generatemetadata)
- [27: What is generateStaticParams used for?](#27-what-is-generatestaticparams-used-for)
- [28: What do not-found.tsx and the notFound function do?](#28-what-do-not-foundtsx-and-the-notfound-function-do)
- [29: Which environment variables are available in the browser?](#29-which-environment-variables-are-available-in-the-browser)
- [30: What is the difference between the Node.js runtime and the Edge runtime?](#30-what-is-the-difference-between-the-nodejs-runtime-and-the-edge-runtime)
- [31: What is incremental static regeneration (ISR) in simple terms?](#31-what-is-incremental-static-regeneration-isr-in-simple-terms)
- [32: What does revalidation mean in Next.js?](#32-what-does-revalidation-mean-in-nextjs)
- [33: What does Partial Prerendering (PPR) combine, and how does it relate to Cache Components?](#33-what-does-partial-prerendering-ppr-combine-and-how-does-it-relate-to-cache-components)
- [34: What does the Link component's prefetch behavior do?](#34-what-does-the-link-components-prefetch-behavior-do)
- [35: Does fetch cache responses by default in Next.js 15 and later?](#35-does-fetch-cache-responses-by-default-in-nextjs-15-and-later)
- [36: What is the difference between fetching data in a Server Component and in a useEffect?](#36-what-is-the-difference-between-fetching-data-in-a-server-component-and-in-a-useeffect)
- [37: How does deploying on Vercel differ from self-hosting Next.js at a high level?](#37-how-does-deploying-on-vercel-differ-from-self-hosting-nextjs-at-a-high-level)
- [38: What is the difference between SSR, SSG, and ISR?](#38-what-is-the-difference-between-ssr-ssg-and-isr)
- [39: Why must error.tsx be a Client Component?](#39-why-must-errortsx-be-a-client-component)
- [40: What are the differences between redirect, permanentRedirect, and notFound?](#40-what-are-the-differences-between-redirect-permanentredirect-and-notfound)
- [41: How are files in the public folder served and cached?](#41-how-are-files-in-the-public-folder-served-and-cached)
- [42: What are params and searchParams in a page, and what changed in Next.js 15?](#42-what-are-params-and-searchparams-in-a-page-and-what-changed-in-nextjs-15)
- [43: How do you set response headers from a Route Handler?](#43-how-do-you-set-response-headers-from-a-route-handler)
- [44: Which functions opt a route into dynamic rendering?](#44-which-functions-opt-a-route-into-dynamic-rendering)
- [45: What does the server-only package do?](#45-what-does-the-server-only-package-do)
- [46: How does Next.js differ from a plain React single-page app built with Vite?](#46-how-does-nextjs-differ-from-a-plain-react-single-page-app-built-with-vite)
- [47: What are the main commands in the Next.js development workflow?](#47-what-are-the-main-commands-in-the-nextjs-development-workflow)
- [48: Is Turbopack the default bundler in Next.js 16?](#48-is-turbopack-the-default-bundler-in-nextjs-16)
- [49: When should you use the Link component, and when should you call router.push?](#49-when-should-you-use-the-link-component-and-when-should-you-call-routerpush)
- [50: What do sitemap.xml and robots.txt look like as Next.js metadata routes?](#50-what-do-sitemapxml-and-robotstxt-look-like-as-nextjs-metadata-routes)

### Moderate Questions (51-100)

- [51: How do you choose between static, dynamic, and streamed rendering for a product listing page?](#51-how-do-you-choose-between-static-dynamic-and-streamed-rendering-for-a-product-listing-page)
- [52: When is it worth keeping a static shell for a route with Cache Components?](#52-when-is-it-worth-keeping-a-static-shell-for-a-route-with-cache-components)
- [53: How do you enable Cache Components, and what changes in your code?](#53-how-do-you-enable-cache-components-and-what-changes-in-your-code)
- [54: What does the 'use cache' directive do, and what can it cache?](#54-what-does-the-use-cache-directive-do-and-what-can-it-cache)
- [55: How do cacheLife profiles control freshness, and how do you define one?](#55-how-do-cachelife-profiles-control-freshness-and-how-do-you-define-one)
- [56: What is cacheTag, and how does tag-based invalidation differ from path-based invalidation?](#56-what-is-cachetag-and-how-does-tag-based-invalidation-differ-from-path-based-invalidation)
- [57: How do you refresh cached data immediately after a write in a Server Action?](#57-how-do-you-refresh-cached-data-immediately-after-a-write-in-a-server-action)
- [58: When do you use revalidateTag with the max profile instead of updateTag?](#58-when-do-you-use-revalidatetag-with-the-max-profile-instead-of-updatetag)
- [59: What does revalidatePath do, and when should you combine it with tags?](#59-what-does-revalidatepath-do-and-when-should-you-combine-it-with-tags)
- [60: How do you cache one database query without caching the whole page?](#60-how-do-you-cache-one-database-query-without-caching-the-whole-page)
- [61: When should you use Server Actions instead of Route Handlers?](#61-when-should-you-use-server-actions-instead-of-route-handlers)
- [62: What does useOptimistic do with Server Actions?](#62-what-does-useoptimistic-do-with-server-actions)
- [63: How should a Server Action validate input and check authorization?](#63-how-should-a-server-action-validate-input-and-check-authorization)
- [64: How do you return validation errors and form state from a Server Action?](#64-how-do-you-return-validation-errors-and-form-state-from-a-server-action)
- [65: What is the difference between useFormStatus and useActionState?](#65-what-is-the-difference-between-useformstatus-and-useactionstate)
- [66: What should proxy.ts do, and what should it avoid?](#66-what-should-proxyts-do-and-what-should-it-avoid)
- [67: Where should authorization checks live in a Next.js app?](#67-where-should-authorization-checks-live-in-a-nextjs-app)
- [68: How do you manage session cookies in the App Router?](#68-how-do-you-manage-session-cookies-in-the-app-router)
- [69: What is the data-fetching waterfall in Next.js, and how do you avoid it?](#69-what-is-the-data-fetching-waterfall-in-nextjs-and-how-do-you-avoid-it)
- [70: How do you parallelize data fetching across nested Server Components?](#70-how-do-you-parallelize-data-fetching-across-nested-server-components)
- [71: How do you pass a promise from a Server Component to a Client Component?](#71-how-do-you-pass-a-promise-from-a-server-component-to-a-client-component)
- [72: How does Suspense interact with data fetching order?](#72-how-does-suspense-interact-with-data-fetching-order)
- [73: What do you configure for remote images in next/image?](#73-what-do-you-configure-for-remote-images-in-nextimage)
- [74: How do you use next/image to serve responsive images without layout shift?](#74-how-do-you-use-nextimage-to-serve-responsive-images-without-layout-shift)
- [75: How do you build internationalization in the App Router?](#75-how-do-you-build-internationalization-in-the-app-router)
- [76: How do you set per-locale metadata and hreflang alternates for SEO?](#76-how-do-you-set-per-locale-metadata-and-hreflang-alternates-for-seo)
- [77: How do you structure a multi-tenant app that uses subdomains?](#77-how-do-you-structure-a-multi-tenant-app-that-uses-subdomains)
- [78: How do you support custom domains for tenants in a multi-tenant Next.js app?](#78-how-do-you-support-custom-domains-for-tenants-in-a-multi-tenant-nextjs-app)
- [79: How do you handle environment variables and secrets across build and runtime?](#79-how-do-you-handle-environment-variables-and-secrets-across-build-and-runtime)
- [80: What are the main trade-offs of self-hosting Next.js compared with a managed platform?](#80-what-are-the-main-trade-offs-of-self-hosting-nextjs-compared-with-a-managed-platform)
- [81: What does output: 'standalone' do, and when is it useful?](#81-what-does-output-standalone-do-and-when-is-it-useful)
- [82: How does ISR behave on a self-hosted deployment with several instances?](#82-how-does-isr-behave-on-a-self-hosted-deployment-with-several-instances)
- [83: How do you configure a custom cache handler for self-hosted Next.js?](#83-how-do-you-configure-a-custom-cache-handler-for-self-hosted-nextjs)
- [84: How do you structure a monorepo with several Next.js apps and shared packages?](#84-how-do-you-structure-a-monorepo-with-several-nextjs-apps-and-shared-packages)
- [85: How do you debug a hydration mismatch error?](#85-how-do-you-debug-a-hydration-mismatch-error)
- [86: How do you find and reduce client JavaScript on a page?](#86-how-do-you-find-and-reduce-client-javascript-on-a-page)
- [87: How do dynamic imports work in the App Router, and what does ssr: false do?](#87-how-do-dynamic-imports-work-in-the-app-router-and-what-does-ssr-false-do)
- [88: How do you add observability to a Next.js app?](#88-how-do-you-add-observability-to-a-nextjs-app)
- [89: How do you find out why a route is unexpectedly dynamic?](#89-how-do-you-find-out-why-a-route-is-unexpectedly-dynamic)
- [90: How do you verify webhooks and handle CORS in Route Handlers?](#90-how-do-you-verify-webhooks-and-handle-cors-in-route-handlers)
- [91: How do you implement draft mode for previewing CMS content?](#91-how-do-you-implement-draft-mode-for-previewing-cms-content)
- [92: How do you generate Open Graph images dynamically?](#92-how-do-you-generate-open-graph-images-dynamically)
- [93: How do you test a Next.js application?](#93-how-do-you-test-a-nextjs-application)
- [94: How do you run background jobs for a Next.js app?](#94-how-do-you-run-background-jobs-for-a-nextjs-app)
- [95: How do you handle file uploads in a Next.js app?](#95-how-do-you-handle-file-uploads-in-a-nextjs-app)
- [96: How do you implement real-time updates in a Next.js app?](#96-how-do-you-implement-real-time-updates-in-a-nextjs-app)
- [97: How do you keep client state and server data in sync after a mutation?](#97-how-do-you-keep-client-state-and-server-data-in-sync-after-a-mutation)
- [98: How do you implement pagination with cached queries in the App Router?](#98-how-do-you-implement-pagination-with-cached-queries-in-the-app-router)
- [99: How do you use feature flags and A/B tests without breaking caching?](#99-how-do-you-use-feature-flags-and-ab-tests-without-breaking-caching)
- [100: How do you keep the URL as the source of truth for filters and search?](#100-how-do-you-keep-the-url-as-the-source-of-truth-for-filters-and-search)

### Advanced Questions (101-150)

- [101: How would you design an e-commerce storefront on Next.js, splitting static, cached, and personalized parts?](#101-how-would-you-design-an-e-commerce-storefront-on-nextjs-splitting-static-cached-and-personalized-parts)
- [102: How would you design a SaaS dashboard on Next.js with per-user data?](#102-how-would-you-design-a-saas-dashboard-on-nextjs-with-per-user-data)
- [103: How would you build a blog with millions of pages on Next.js?](#103-how-would-you-build-a-blog-with-millions-of-pages-on-nextjs)
- [104: How do you design tag invalidation that reaches every region and instance?](#104-how-do-you-design-tag-invalidation-that-reaches-every-region-and-instance)
- [105: How is the cache key built for 'use cache' functions, and what causes over-caching?](#105-how-is-the-cache-key-built-for-use-cache-functions-and-what-causes-over-caching)
- [106: Why does a cached function fail when it reads cookies or headers directly, and how do you fix it?](#106-why-does-a-cached-function-fail-when-it-reads-cookies-or-headers-directly-and-how-do-you-fix-it)
- [107: How do you prevent user-specific data from leaking through a shared cache?](#107-how-do-you-prevent-user-specific-data-from-leaking-through-a-shared-cache)
- [108: What failure modes come from stale-while-revalidate, and how do you bound staleness?](#108-what-failure-modes-come-from-stale-while-revalidate-and-how-do-you-bound-staleness)
- [109: How do you prevent a cache stampede when a hot tag is revalidated?](#109-how-do-you-prevent-a-cache-stampede-when-a-hot-tag-is-revalidated)
- [110: How would you design a secure CMS webhook that triggers revalidation?](#110-how-would-you-design-a-secure-cms-webhook-that-triggers-revalidation)
- [111: What are the security risks of Server Actions, and how do you mitigate them?](#111-what-are-the-security-risks-of-server-actions-and-how-do-you-mitigate-them)
- [112: How do Server Actions handle concurrency and ordering?](#112-how-do-server-actions-handle-concurrency-and-ordering)
- [113: How do you handle request body size limits for Server Actions and Route Handlers?](#113-how-do-you-handle-request-body-size-limits-for-server-actions-and-route-handlers)
- [114: What was the proxy-only authorization bypass, and what does it teach about defense in depth?](#114-what-was-the-proxy-only-authorization-bypass-and-what-does-it-teach-about-defense-in-depth)
- [115: How do you protect against SSRF and open redirects in a Next.js app?](#115-how-do-you-protect-against-ssrf-and-open-redirects-in-a-nextjs-app)
- [116: How do you prevent XSS when rendering user-supplied HTML in Server Components?](#116-how-do-you-prevent-xss-when-rendering-user-supplied-html-in-server-components)
- [117: How do CSP nonces affect static rendering?](#117-how-do-csp-nonces-affect-static-rendering)
- [118: Where should data live in a multi-region Next.js deployment?](#118-where-should-data-live-in-a-multi-region-nextjs-deployment)
- [119: How does the RSC payload affect time to first byte and page weight on large pages?](#119-how-does-the-rsc-payload-affect-time-to-first-byte-and-page-weight-on-large-pages)
- [120: How do you diagnose a memory leak in a long-running Next.js Node server?](#120-how-do-you-diagnose-a-memory-leak-in-a-long-running-nextjs-node-server)
- [121: What is deployment skew, and how do you mitigate it?](#121-what-is-deployment-skew-and-how-do-you-mitigate-it)
- [122: How do you handle graceful shutdown and in-flight requests during deploys?](#122-how-do-you-handle-graceful-shutdown-and-in-flight-requests-during-deploys)
- [123: How do you design image optimization at scale?](#123-how-do-you-design-image-optimization-at-scale)
- [124: How do third-party scripts affect Core Web Vitals in a Next.js app?](#124-how-do-third-party-scripts-affect-core-web-vitals-in-a-nextjs-app)
- [125: How do you measure Core Web Vitals in production for a Next.js app?](#125-how-do-you-measure-core-web-vitals-in-production-for-a-nextjs-app)
- [126: How do you build i18n with locale-specific caching and SEO at scale?](#126-how-do-you-build-i18n-with-locale-specific-caching-and-seo-at-scale)
- [127: How do you design a multi-tenant SaaS with tenant-scoped cache tags?](#127-how-do-you-design-a-multi-tenant-saas-with-tenant-scoped-cache-tags)
- [128: How do you run several Next.js apps in a monorepo with a fast build pipeline?](#128-how-do-you-run-several-nextjs-apps-in-a-monorepo-with-a-fast-build-pipeline)
- [129: How would you migrate a large App Router app to Cache Components?](#129-how-would-you-migrate-a-large-app-router-app-to-cache-components)
- [130: Should the API live in Route Handlers or in a separate backend service?](#130-should-the-api-live-in-route-handlers-or-in-a-separate-backend-service)
- [131: How do you manage database connections for Next.js on serverless versus a long-running Node server?](#131-how-do-you-manage-database-connections-for-nextjs-on-serverless-versus-a-long-running-node-server)
- [132: How would you design a documentation site with search that uses ISR?](#132-how-would-you-design-a-documentation-site-with-search-that-uses-isr)
- [133: What happens to stale content when the origin is down, and how do you design for it?](#133-what-happens-to-stale-content-when-the-origin-is-down-and-how-do-you-design-for-it)
- [134: How do you solve a build that runs out of memory for a very large static site?](#134-how-do-you-solve-a-build-that-runs-out-of-memory-for-a-very-large-static-site)
- [135: What does dynamicParams: false do, and how does it interact with unknown paths?](#135-what-does-dynamicparams-false-do-and-how-does-it-interact-with-unknown-paths)
- [136: How do you test cache invalidation correctness in CI?](#136-how-do-you-test-cache-invalidation-correctness-in-ci)
- [137: What does request memoization do well, and where can it hurt?](#137-what-does-request-memoization-do-well-and-where-can-it-hurt)
- [138: How does streaming affect metadata and SEO for crawlers?](#138-how-does-streaming-affect-metadata-and-seo-for-crawlers)
- [139: How do you handle a long-running task that exceeds the platform's request timeout?](#139-how-do-you-handle-a-long-running-task-that-exceeds-the-platforms-request-timeout)
- [140: How do you rate-limit Server Actions and Route Handlers?](#140-how-do-you-rate-limit-server-actions-and-route-handlers)
- [141: How do you design end-to-end tracing across a server render, a Route Handler, and the database?](#141-how-do-you-design-end-to-end-tracing-across-a-server-render-a-route-handler-and-the-database)
- [142: How do you compare the cost of a managed platform and self-hosting at scale?](#142-how-do-you-compare-the-cost-of-a-managed-platform-and-self-hosting-at-scale)
- [143: How do you build an offline-capable or flaky-network experience in a Next.js app?](#143-how-do-you-build-an-offline-capable-or-flaky-network-experience-in-a-nextjs-app)
- [144: How do you share authentication across subdomains and custom domains?](#144-how-do-you-share-authentication-across-subdomains-and-custom-domains)
- [145: Scenario: an admin changes a product price, but some visitors still see the old price. How do you debug it?](#145-scenario-an-admin-changes-a-product-price-but-some-visitors-still-see-the-old-price-how-do-you-debug-it)
- [146: Scenario: TTFB spiked after a page started calling cookies() in a shared layout. What do you do?](#146-scenario-ttfb-spiked-after-a-page-started-calling-cookies-in-a-shared-layout-what-do-you-do)
- [147: Scenario: a 500,000-page product catalog exceeds the CI build time limit. How do you redesign it?](#147-scenario-a-500000-page-product-catalog-exceeds-the-ci-build-time-limit-how-do-you-redesign-it)
- [148: Scenario: a hydration error appears only in production, right after a deployment. How do you diagnose it?](#148-scenario-a-hydration-error-appears-only-in-production-right-after-a-deployment-how-do-you-diagnose-it)
- [149: Scenario: a flash sale must handle 50,000 requests per second for a product page. What architecture do you propose?](#149-scenario-a-flash-sale-must-handle-50000-requests-per-second-for-a-product-page-what-architecture-do-you-propose)
- [150: Scenario: a ticketing site must never oversell seats. How do you design the purchase flow in Next.js?](#150-scenario-a-ticketing-site-must-never-oversell-seats-how-do-you-design-the-purchase-flow-in-nextjs)

---

# Easy Questions (1-50)

## 1: What is Next.js, and why would a team choose it as the system boundary for a web product?

Next.js is a React framework that handles routing, rendering, data access, caching, and deployment in one system. Choosing it means the UI, the server-side data layer, and the HTTP entry point live in one codebase and one deployment unit. The main gain is fewer moving parts between the browser and the database, at the cost of coupling your architecture to the framework's rendering and caching model.

## 2: What is the difference between the App Router and the Pages Router in system terms?

The App Router (the `app/` directory) is built on React Server Components, nested layouts, streaming, and the newer caching model. The Pages Router (`pages/`) renders pages through `getServerSideProps` and `getStaticProps` and is still supported for existing apps. New systems should start with the App Router, and older systems can migrate one route at a time because both routers can run in the same project.

## 3: How do files in the app directory map to URLs?

Each folder under `app/` is a URL segment, and a `page.tsx` file makes that segment publicly routable. Other files such as `layout.tsx`, `loading.tsx`, and `error.tsx` attach behavior to that segment without making it a route. For example, `app/shop/[category]/page.tsx` serves `/shop/shoes`, and the `category` value arrives through the `params` prop.

## 4: What do layout, template, loading, and error files do?

A `layout.tsx` wraps all child segments and keeps its state across navigations, so it renders once and is not re-created when the user moves between children. A `template.tsx` is similar but re-mounts on every navigation. `loading.tsx` shows a fallback while a segment's server work is pending, and `error.tsx` catches errors thrown below it. Together they give each part of the page its own loading and failure boundary.

## 5: What is the difference between Server Components and Client Components?

Server Components run only on the server, can read databases and files directly, and send no JavaScript for their own code to the browser. Client Components are marked with `'use client'` and run on both the server for the first HTML and in the browser for interactivity. The main architectural rule is that interactivity belongs in small client leaves while data loading and heavy rendering stay on the server.

## 6: Why should you push the 'use client' boundary as far down the tree as possible?

Every module imported by a file that has `'use client'` becomes part of the client bundle, including its dependencies. Putting the directive high in the tree can pull large libraries and data helpers into the browser. Keeping it on small leaf components, such as a search input or a menu toggle, keeps the JavaScript shipped to users small and lets the rest of the tree render on the server.

## 7: What kinds of values can cross from a Server Component to a Client Component as props?

Props must be serializable with React's server-to-client protocol. That includes strings, numbers, booleans, plain objects and arrays, Dates, Maps, Sets, typed arrays, and Promises. Functions cannot cross the boundary unless they are Server Actions, and class instances and database client objects cannot cross at all. Passing only the data a client component needs keeps the serialized payload small.

## 8: What is static rendering, and when does Next.js use it?

With static rendering, Next.js generates the HTML and the RSC payload at build time, or on first request when a route is not prerendered, and serves the same output to everyone. It is used when a route reads no request-specific data such as cookies, headers, or search params. Static output can be cached at a CDN, which makes it the cheapest and fastest option for content that does not change per user.

## 9: What is dynamic rendering, and what makes a route dynamic?

Dynamic rendering produces HTML per request. A route becomes dynamic when it calls a request-time API such as `cookies()`, `headers()`, or reads `searchParams`, or when it uses uncached data in a way that depends on the request. Dynamic routes are slower to serve and cost more compute, so each one should exist for a reason that justifies per-request output.

## 10: What is streaming in the App Router, and what problem does it solve?

Streaming sends the HTML of a page in chunks as each part finishes rendering, rather than waiting for the slowest data source. The browser can paint the layout and the fast parts immediately while slower sections fill in later. It reduces time to first byte for the page shell and keeps one slow query from blocking the whole response.

## 11: How do loading.tsx and Suspense boundaries improve perceived performance?

Both tell React where a fallback can appear while a subtree waits on data. `loading.tsx` wraps the whole segment in a Suspense boundary automatically, and you can add `<Suspense>` manually around any async Server Component. Placing boundaries around independent sections lets each section stream when ready, so the user sees useful content sooner.

## 12: What happens between a request arriving and the browser showing a page?

For an incoming request, Next.js first matches the route and runs any proxy logic. It then renders the Server Components for that route, using the static shell if one exists and the cache where entries are valid. The server streams HTML plus an RSC payload, and the browser hydrates the Client Components so they become interactive.

## 13: What is hydration, and why can it be expensive on large pages?

Hydration is the step where React attaches event handlers and state to HTML that the server already rendered. It has to download and execute the JavaScript for every Client Component on the page, and it blocks interactivity until it finishes. Large client trees make this step slow on low-end devices, which is why keeping the client surface small matters.

## 14: How do Route Handlers differ from page routes in the App Router?

A page route returns UI, while a Route Handler is a `route.ts` file that exports functions named after HTTP methods, such as `GET` and `POST`, and returns a `Response`. Route Handlers suit webhooks, public JSON APIs, and file responses. They cannot coexist with a `page.tsx` in the same folder, because the two would compete for the same URL.

## 15: How do dynamic route segments work in Next.js 16?

A folder named `[slug]` captures one path segment, and `[...slug]` captures several. In Next.js 15 and later, the `params` prop is a Promise, so you must await it before reading values, for example `const { slug } = await params`. Forgetting the `await` is a common migration error that surfaces as undefined values rather than a clear exception.

## 16: What are route groups and parallel routes, and why would you use them?

A route group, written as `(marketing)`, organizes folders and lets segments share a layout without adding a URL segment. Parallel routes, written as `@modal` or `@analytics` slots, render several independent pages inside one layout at once. Teams use them to split a page into separately owned regions, or to show a modal over the current page while keeping its URL.

## 17: What is the purpose of next.config.ts?

`next.config.ts` configures build and runtime behavior, including image domains, redirects and rewrites, environment exposure, output mode, cache handlers, and experimental flags such as Cache Components. It is read at build time and at server start, so changes to it need a rebuild or restart. Keeping it typed with TypeScript catches typos in option names early.

## 18: What is the Data Cache, and how is it different from request memoization?

The Data Cache stores the results of `fetch` calls and cached functions across requests and deployments, subject to tags and lifetimes. Request memoization is a short-lived deduplication that removes repeated identical `fetch` calls within a single render pass. The first lives across requests and needs invalidation, while the second only prevents duplicate work during one request.

## 19: What is the Full Route Cache, and what replaced it in Next.js 16?

The Full Route Cache stored the rendered HTML and RSC payload of static routes on the server in earlier versions, so later visits skipped rendering. In Next.js 16 with Cache Components, caching is opt-in through the `use cache` directive and related APIs instead of this automatic route-level behavior. Older projects still meet the Full Route Cache in documentation and in migration work, so it is worth recognizing the name.

## 20: What is the Router Cache on the client?

The Router Cache keeps the RSC payloads of visited and prefetched routes in browser memory so back and forward navigation feels instant. It is separate from server caches and can keep stale UI for a while after a data change. Calls such as `router.refresh()` and revalidation from Server Actions clear or refresh parts of it.

## 21: What does next build produce, and what should an engineer check in its output?

The build compiles routes, bundles client JavaScript, prerenders static routes, and prints a route table that marks each route as static, dynamic, or part of a static shell. Engineers should read that table to confirm that high-traffic pages are static as intended. A route accidentally marked dynamic is one of the most common sources of unexpected server load.

## 22: What are Server Actions at a high level?

Server Actions are async functions marked with `'use server'` that run on the server and can be called from forms or Client Components. Next.js turns each one into a POST endpoint behind the scenes, so the function must check authentication and validate input itself. They replace many small API endpoints that exist only to serve the app's own UI.

## 23: What is the purpose of proxy.ts in Next.js 16?

`proxy.ts` replaces the older `middleware.ts` for request interception such as redirects, rewrites, header changes, and simple auth checks before a request reaches a route. It runs on the Node.js runtime in Next.js 16, so it can use the same libraries as the rest of the server. It should stay light, because it runs on every matched request.

## 24: What does the next/image component do?

`next/image` renders an `img` element with resized, format-converted images that are generated and cached by Next.js on demand. It sets width and height attributes so the browser reserves space, which prevents layout shift. It also lazy-loads images below the fold by default, which reduces the bytes a first visit downloads.

## 25: What is next/font, and why does it matter for performance?

`next/font` downloads Google Fonts or local font files at build time and serves them from your own origin. This avoids a separate round trip to a third-party font host and removes the layout shift that comes from fallback fonts swapping in late. It also lets you subset fonts and control the `display` behavior in one place.

## 26: How does the Metadata API work, and when should you use generateMetadata?

Pages export either a static `metadata` object or an async `generateMetadata` function that receives the same params as the page. Use the static form when values never change, and `generateMetadata` when the title or description depends on data such as a product name. Metadata is part of the response that search engines read, so the data it needs should be cached like any other page data.

## 27: What is generateStaticParams used for?

`generateStaticParams` tells Next.js which dynamic route values to prerender at build time, for example every product slug from the catalog API. Pages for those values are generated ahead of time and served as static HTML. Values not returned by the function are handled according to the `dynamicParams` setting, which controls whether they render on demand.

## 28: What do not-found.tsx and the notFound function do?

Calling `notFound()` from `next/navigation` stops rendering the current segment and shows the nearest `not-found.tsx` UI with a 404 status. It is the right response when a record does not exist, such as an unknown product slug. Throwing a normal error would show the error boundary with a 500 status, which is misleading for missing data.

## 29: Which environment variables are available in the browser?

Only variables prefixed with `NEXT_PUBLIC_` are inlined into the client bundle, and their values are fixed at build time. Other variables are available only on the server, in Server Components, Server Actions, and Route Handlers. Putting a secret in a `NEXT_PUBLIC_` variable exposes it to every visitor, so secrets should always stay unprefixed.

## 30: What is the difference between the Node.js runtime and the Edge runtime?

The Node.js runtime runs on a full Node process with access to most npm packages, filesystem APIs, and long execution times. The Edge runtime runs in a lightweight isolate with fewer APIs, which can start quickly and run close to users. Next.js 16 runs `proxy.ts` on Node.js, and Cache Components require Node.js, so Edge is now a niche choice for specific routes.

## 31: What is incremental static regeneration (ISR) in simple terms?

ISR serves a static page and rebuilds it in the background after a set time or when something invalidates it, so the page stays fast without going stale forever. In the App Router, the same effect comes from cache lifetimes on the data or from revalidation calls rather than from a single `revalidate` option on the page. The pattern is useful for catalogs and articles that change occasionally.

## 32: What does revalidation mean in Next.js?

Revalidation marks cached data or pages as stale so the next request fetches fresh content. It can happen on a timer, through a tag, or by path after a write. The goal is to keep cache hits high for most visitors while making sure changes show up within an acceptable delay.

## 33: What does Partial Prerendering (PPR) combine, and how does it relate to Cache Components?

Partial Prerendering serves a static shell for a route and streams the dynamic parts into the same response. In Next.js 16, enabling `cacheComponents` in the config turns this behavior on for the App Router, so static and cached parts prerender while request-time parts are filled in per request. Developers mostly control it by marking which data is cached and which depends on the request.

## 34: What does the Link component's prefetch behavior do?

`<Link>` prefetches the target route in the background when the link is visible in the viewport, so navigation feels immediate. Prefetching fetches the route's payload ahead of time and stores it in the Router Cache. It can be turned off per link with `prefetch={false}` when linking to many heavy routes would waste bandwidth.

## 35: Does fetch cache responses by default in Next.js 15 and later?

No. Since Next.js 15, `fetch` requests are not cached by default, so each request hits the upstream API unless you opt in. You opt in by wrapping the work in a `'use cache'` function, or by passing caching options such as tags to `fetch`. This change reduced surprise staleness, but it means you must add caching deliberately where it matters.

## 36: What is the difference between fetching data in a Server Component and in a useEffect?

A Server Component fetches data during rendering on the server, so the HTML already contains the result and no extra client request is needed. A `useEffect` fetch runs in the browser after the component mounts, which adds a round trip, a loading state, and a waterfall risk. Server-side fetching is usually faster for first load, and it keeps credentials and API keys off the client.

## 37: How does deploying on Vercel differ from self-hosting Next.js at a high level?

Vercel provides managed builds, CDN, image optimization, ISR storage, and function scaling as one platform. Self-hosting means you run the Node server, a CDN, and the caching layer yourself, with more control over cost and data location but more operational work. Both run the same framework code, but some features such as managed ISR and image optimization need equivalents or configuration when you self-host.

## 38: What is the difference between SSR, SSG, and ISR?

Server-side rendering (SSR) builds HTML for each request. Static site generation (SSG) builds HTML once, ahead of time. Incremental static regeneration (ISR) starts from static HTML and regenerates it after it becomes stale. In the App Router these are not separate settings, but outcomes of which data is cached, how long it lives, and whether it reads request-time values.

## 39: Why must error.tsx be a Client Component?

An error boundary needs to catch errors from its children and offer a reset button, and React only supports error boundaries on the client. That is why `error.tsx` starts with `'use client'` and receives `error` and `reset` props. A Server Component cannot act as an error boundary, so the error UI always runs in the browser.

## 40: What are the differences between redirect, permanentRedirect, and notFound?

`redirect()` sends the user to another URL for the current request with a temporary status, and `permanentRedirect()` sends a permanent status for SEO-sensitive moves. `notFound()` renders the 404 UI without changing the URL. All three are called from `next/navigation` and stop rendering the current segment, so no code after them runs.

## 41: How are files in the public folder served and cached?

Files in `public/` are served as-is from the root path, so `public/logo.svg` is available at `/logo.svg`. They are not processed or hashed by the bundler, so browsers may cache them with default headers. Assets that change should use a content hash in their name, or come from a versioned path, to avoid users seeing old files.

## 42: What are params and searchParams in a page, and what changed in Next.js 15?

`params` contains the dynamic route segments and `searchParams` contains the query string. Both are now Promises in Next.js 15 and later, so pages must await them. Reading `searchParams` makes a route dynamic, because the output depends on the request.

## 43: How do you set response headers from a Route Handler?

Return a `Response` object and pass a `headers` option, which is the standard Web API. This is how you set `Cache-Control`, content types, or CORS headers for a specific endpoint. Setting headers at the route level keeps behavior explicit, while global headers belong in `next.config.ts`.

```ts
// app/api/prices/route.ts
export async function GET() {
  const data = { sku: "A1", price: 1999 };
  return Response.json(data, {
    headers: { "Cache-Control": "public, max-age=60, s-maxage=300" },
  });
}
```

## 44: Which functions opt a route into dynamic rendering?

Calls to `cookies()`, `headers()`, `draftMode()`, and reads of `searchParams` depend on the incoming request, so they make the route render per request. Each is imported from `next/headers` or read from the page props. Because they are easy to call by accident in a shared layout, a single call near the top of the tree can make a whole site dynamic.

## 45: What does the server-only package do?

The `server-only` package is a module that throws a build error if a file that imports it is bundled into client code. Adding `import 'server-only'` to database helpers and secret-handling modules protects them from being imported by mistake into a Client Component. It is a cheap guard that turns a silent security leak into a build failure.

## 46: How does Next.js differ from a plain React single-page app built with Vite?

A Vite SPA ships a mostly empty HTML file and renders everything in the browser, so the user sees content only after the JavaScript loads. Next.js renders HTML on the server, streams it, and supports routing, data loading, caching, and API endpoints in one framework. The trade-off is more server infrastructure and more rules about where code runs, in return for faster first paint and better SEO.

## 47: What are the main commands in the Next.js development workflow?

`next dev` starts a development server with fast refresh, `next build` produces an optimized production build, and `next start` serves that build. Running the same `next build` in CI that you deploy keeps the route table and bundles consistent. Testing against `next start` catches problems that only appear with production caching and rendering.

## 48: Is Turbopack the default bundler in Next.js 16?

Yes. Turbopack is the default bundler for `next dev` and `next build` in Next.js 16, replacing webpack as the default. Projects with custom webpack configuration need to check whether it still applies or whether the Turbopack equivalent is in place. Build speed is the main reason teams adopt it, along with faster refresh in development.

## 49: When should you use the Link component, and when should you call router.push?

`<Link>` is best for anything the user clicks, because it renders a real anchor, supports prefetching, and works without JavaScript for the initial HTML. `router.push` from `next/navigation` is for navigation that happens after logic, such as after a form submission succeeds. Using a real link for ordinary navigation keeps the page accessible and crawlable.

## 50: What do sitemap.xml and robots.txt look like as Next.js metadata routes?

The App Router supports `app/sitemap.ts` and `app/robots.ts` files that export a function returning the sitemap or robots data, and Next.js serves them at the matching URLs. The sitemap function is a good place to read product or article slugs from the database, so the sitemap stays current. Both should use the same data source as the pages they describe, so search engines do not index dead URLs.

# Moderate Questions (51-100)

## 51: How do you choose between static, dynamic, and streamed rendering for a product listing page?

Start from the data. Category pages whose products change a few times a day can be cached with a lifetime and tags, so they render as static shells. Stock levels or a logged-in price should stream in as a dynamic section after the shell. The question to ask for each part of the page is how stale it may be, and who it is for, rather than picking one mode for the whole route.

## 52: When is it worth keeping a static shell for a route with Cache Components?

A shell pays off when the page has a large, shared layout and a few personalized parts, such as a header, navigation, and product grid on a storefront that also shows the user's name. The shell prerenders once and is served from the CDN, while the personalized part streams in per request. It does not help when every part of the page depends on the request, because there is no shared output to reuse.

## 53: How do you enable Cache Components, and what changes in your code?

Set `cacheComponents: true` at the top level of `next.config.ts`. Once it is on, data reads that are not cached run at request time, and you add `'use cache'` to the functions whose results may be shared. Route segment settings such as `dynamic`, `revalidate`, and `fetchCache` are replaced by these directives and cache APIs.

```ts
// next.config.ts
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  cacheComponents: true,
};

export default nextConfig;
```

## 54: What does the 'use cache' directive do, and what can it cache?

`'use cache'` at the top of an async function or file tells Next.js to store its return value and reuse it across requests until it expires. The function's arguments are part of the cache key, so different inputs produce different entries. The return value must be serializable, and the function cannot read request-time APIs such as `cookies()` directly.

## 55: How do cacheLife profiles control freshness, and how do you define one?

`cacheLife` sets how long a cached function's result is considered fresh and how long it may be served stale. Next.js ships named profiles such as `hours`, and you can define custom profiles in `next.config.ts` with their own timings. Picking a profile is a product decision about how wrong a page is allowed to be, so it should be documented next to the code.

```ts
import { cacheLife } from "next/cache";

export async function getCategory(slug: string) {
  "use cache";
  cacheLife("hours");
  return fetchCategory(slug); // fetchCategory is your own data helper
}
```

## 56: What is cacheTag, and how does tag-based invalidation differ from path-based invalidation?

`cacheTag` attaches one or more string labels to a cached function's result, such as `product:42` or `category:shoes`. Invalidating a tag refreshes every cached result that carries it, no matter which page uses it. Path-based invalidation only refreshes the named page, so tags are better when the same data appears on many pages.

## 57: How do you refresh cached data immediately after a write in a Server Action?

Call `updateTag` with the tag that the write affects, right after the database update succeeds. `updateTag` is available only in Server Actions, and it gives read-your-writes behavior, so the user who made the change sees it on the next render. This is the right pattern for an admin editing a product and wanting to see the new price straight away.

```ts
"use server";
import { updateTag } from "next/cache";

export async function updatePrice(id: string, price: number) {
  await db.product.update({ where: { id }, data: { price } });
  updateTag(`product:${id}`);
}
```

## 58: When do you use revalidateTag with the max profile instead of updateTag?

Use `revalidateTag(tag, 'max')` when the caller is not a Server Action, such as a CMS webhook or a background job, or when a short period of stale content is acceptable. With `max`, visitors receive the stale version while the page regenerates in the background, which keeps response times low. Use `updateTag` when the user who wrote the data must see the change in the same request.

## 59: What does revalidatePath do, and when should you combine it with tags?

`revalidatePath` invalidates the cached output of a specific page or layout path. It is useful for pages that read data without tags, or when the route itself changed, such as after a new page is added to a list. Combining it with tags covers both the data that changed and the route that displays it, which avoids pages that keep an old layout after a structural change.

## 60: How do you cache one database query without caching the whole page?

Move the query into its own helper and mark that helper with `'use cache'` and a `cacheTag`. The page can then stay dynamic for the parts that depend on the user, while the query result is shared. This keeps the caching boundary at the data level, where invalidation rules are easiest to reason about.

## 61: When should you use Server Actions instead of Route Handlers?

Server Actions are best for mutations that come from your own UI, such as forms, buttons, and inline edits, because they are called as functions and integrate with forms and revalidation. Route Handlers are best for endpoints that other systems call, such as webhooks, mobile clients, or public APIs with defined URLs. Using a Route Handler for internal UI mutations adds boilerplate, while using a Server Action for a webhook makes the endpoint hard to call from outside.

## 62: What does useOptimistic do with Server Actions?

`useOptimistic` from `react` shows an expected state immediately while the Server Action runs, and it reverts if the action fails. It is useful for actions such as liking a post or adding to a cart, where waiting for the server would feel slow. The optimistic value is only a display layer, so the server must still validate and store the real change.

## 63: How should a Server Action validate input and check authorization?

Treat every Server Action as a public HTTP endpoint. Parse the input with a schema library such as Zod, check that the current user is allowed to change that record, and only then write to the database. Skipping these checks because the function is "called from our UI" is a common and serious mistake.

## 64: How do you return validation errors and form state from a Server Action?

Return a plain object describing the result, such as `{ ok: false, errors }`, and read it on the client with `useActionState` from `react`. The action receives the previous state as its first argument, which makes multi-step or retry flows straightforward. Throwing an error instead sends it to the nearest error boundary, which is better for unexpected failures than for normal validation messages.

## 65: What is the difference between useFormStatus and useActionState?

`useFormStatus` from `react-dom` tells a child component whether its parent form is pending, which is useful for disabling a submit button. `useActionState` from `react` manages the action's returned state and the pending flag at the form level. Most forms use `useActionState` for results and `useFormStatus` only inside a reusable submit button.

## 66: What should proxy.ts do, and what should it avoid?

`proxy.ts` should handle lightweight, request-wide concerns such as redirects for old URLs, locale negotiation, bot filtering, and adding headers. It should avoid database queries, heavy JSON parsing, and complex authorization, because it runs for every matched request. Keeping it small keeps latency low and makes its behavior easy to review.

## 67: Where should authorization checks live in a Next.js app?

Put the real checks next to the data access, inside the Server Component data helper, Server Action, or Route Handler that reads or writes the record. Use `proxy.ts` only for coarse checks like "is there a session cookie", and use layouts for rendering decisions. Relying only on proxy or layout checks is risky, because data functions can still be called directly.

## 68: How do you manage session cookies in the App Router?

Set session cookies in a Server Action or Route Handler, not in a Server Component, because cookies can only be modified in those contexts. Use `httpOnly`, `secure`, and `sameSite` flags, and read the cookie through `cookies()` from `next/headers`. Most teams use an auth library such as Auth.js or a managed provider that wraps these details.

```ts
"use server";
import { cookies } from "next/headers";

export async function setSession(token: string) {
  const store = await cookies();
  store.set("session", token, {
    httpOnly: true,
    secure: true,
    sameSite: "lax",
    path: "/",
  });
}
```

## 69: What is the data-fetching waterfall in Next.js, and how do you avoid it?

A waterfall happens when one component waits for data before rendering a child that fetches its own data, so the requests run one after another. It is common when each nested layout or component awaits its query in turn. Avoid it by starting independent requests together with `Promise.all`, or by starting the fetch early and passing the promise down.

## 70: How do you parallelize data fetching across nested Server Components?

Start the independent calls at the top of the component that needs them, then await them together. For values used by several components, wrap the fetcher with React's `cache` function, which dedupes calls within a single render. This lets each component ask for what it needs without causing extra round trips.

```ts
import { cache } from "react";

export const getProduct = cache(async (id: string) =>
  db.product.findUnique({ where: { id } }),
);
```

## 71: How do you pass a promise from a Server Component to a Client Component?

Start the promise in the Server Component and pass it as a prop, then resolve it in the Client Component with the `use` hook from `react` inside a Suspense boundary. This starts the work early on the server and streams the result to the client when it is ready. The promise must not be created in the client, or the fetch would run twice.

## 72: How does Suspense interact with data fetching order?

Suspense boundaries let independent sections stream, but each section still waits for its own data. If two sections both wait on the same slow query, they wait together, so you should move shared queries up. The order in which you place boundaries controls what the user sees first, so it is part of the page design.

## 73: What do you configure for remote images in next/image?

Remote image hosts must be allowed explicitly with `images.remotePatterns` in `next.config.ts`, which lists the protocol, hostname, and path prefixes. Without it, optimization requests for those URLs are rejected. Restricting patterns prevents your image optimizer from being used as an open proxy.

## 74: How do you use next/image to serve responsive images without layout shift?

Give the image explicit `width` and `height`, or use the `fill` prop inside a sized container with a fixed aspect ratio. Add a `sizes` attribute that describes the rendered width at each breakpoint, so the browser picks a suitable file from the generated set. Without `sizes`, the browser may download a much larger image than the layout needs.

## 75: How do you build internationalization in the App Router?

The App Router has no built-in i18n routing like the Pages Router, so most apps use a dynamic `[lang]` segment. The `proxy.ts` file can detect the preferred locale and redirect users to the correct prefix. Dictionaries are loaded per locale in Server Components, which keeps translation files out of the client bundle unless a Client Component needs them.

## 76: How do you set per-locale metadata and hreflang alternates for SEO?

Read the locale from the route segment and return localized titles and descriptions from `generateMetadata`. Set `alternates.languages` in the metadata so each page lists its translations with `hreflang` tags. Without these tags, search engines may show the wrong language to users or treat translated pages as duplicates.

```ts
export async function generateMetadata({
  params,
}: {
  params: Promise<{ lang: string; slug: string }>;
}) {
  const { lang, slug } = await params;
  return {
    alternates: {
      languages: { en: `/en/blog/${slug}`, de: `/de/blog/${slug}` },
    },
  };
}
```

## 77: How do you structure a multi-tenant app that uses subdomains?

Use a wildcard domain such as `*.example.com` and read the tenant from the host header in `proxy.ts`, then rewrite the request to a tenant route such as `app/[tenant]/...`. The tenant value should be passed to every data helper so each query is scoped to that tenant. Shared code, such as the design system, stays in one app, and tenant data never crosses the boundary in cache keys or tags.

## 78: How do you support custom domains for tenants in a multi-tenant Next.js app?

Store a mapping from custom hostname to tenant ID, and look it up in `proxy.ts` or in a cached data helper before rewriting the request. Certificate provisioning is handled by the platform or a reverse proxy, and the app only needs to recognize the incoming host. Cache the mapping with a short lifetime, so changes to a tenant's domain take effect quickly.

## 79: How do you handle environment variables and secrets across build and runtime?

`NEXT_PUBLIC_` values are inlined at build time, so changing them requires a new build. Other variables are read at runtime, so they can be changed by restarting the server, which suits secrets and per-environment URLs. Keep secrets out of any variable with the public prefix, and validate required variables at startup so missing values fail fast.

## 80: What are the main trade-offs of self-hosting Next.js compared with a managed platform?

Self-hosting gives you control over region, cost structure, data residency, and the caching layer. The costs are operating Node processes, configuring a CDN, handling image optimization, and building a shared cache for ISR across instances. A managed platform removes most of that work, but it can make costs harder to predict when traffic has spikes or many pages revalidate.

## 81: What does output: 'standalone' do, and when is it useful?

Setting `output: 'standalone'` makes the build copy only the files needed to run the server into a minimal folder with its own `server.js`. This shrinks container images and speeds up deployment. It is a good default for Docker-based hosting, and it does not change how rendering or caching behaves.

## 82: How does ISR behave on a self-hosted deployment with several instances?

By default, each instance keeps its own cache in memory and on disk, so one instance can serve a fresh page while another still serves an old one. Revalidation on one instance may not reach the others. The fix is a shared cache handler, backed by Redis, a database, or object storage, so all instances read and invalidate the same entries.

## 83: How do you configure a custom cache handler for self-hosted Next.js?

Implement the cache handler interface that Next.js expects and register it with the `cacheHandlers` option in `next.config.ts`. The handler stores and retrieves cache entries and handles tag invalidation, so it must be shared across instances to be useful. Test it under concurrent writes, because a handler that loses tag updates will serve stale data without any error.

## 84: How do you structure a monorepo with several Next.js apps and shared packages?

A common layout is `apps/web`, `apps/admin`, and `packages/ui`, `packages/db`, and `packages/config`, managed by a tool such as Turborepo or pnpm workspaces. Shared packages that ship TypeScript source are imported by the apps and compiled through the `transpilePackages` setting when needed. A task runner with remote caching rebuilds only the apps affected by a change.

## 85: How do you debug a hydration mismatch error?

Hydration errors happen when the server HTML and the first client render differ, often because of `Date`, `Math.random`, `window` checks, locale formatting, or browser extensions. Find the element named in the error, then make the value identical on both sides, such as by rendering it on the client after mount. Reproduce it with `next start` rather than only in development, because the production build can hide or reveal different differences.

## 86: How do you find and reduce client JavaScript on a page?

Use `@next/bundle-analyzer` or the build output to see which packages land in client chunks. Move heavy libraries into Server Components or into leaf Client Components that load on demand. Replace large libraries with smaller alternatives where the feature set allows.

## 87: How do dynamic imports work in the App Router, and what does ssr: false do?

`next/dynamic` loads a component on demand so it does not block the initial bundle. Setting `ssr: false` skips server rendering for that component, which is useful for chart or map libraries that need `window`. This option is only allowed inside Client Components in the App Router, so the dynamic import itself must live in a client file.

## 88: How do you add observability to a Next.js app?

Use `instrumentation.ts` with an exported `register` function to start OpenTelemetry or another SDK when the server boots. Next.js emits spans for rendering, route handlers, and Server Actions that the SDK can export to a tracing backend. Pair traces with structured logs that include the request ID, so a slow render can be linked to the database calls it made.

## 89: How do you find out why a route is unexpectedly dynamic?

Start with the build output, which marks each route as static, dynamic, or partially static. Then search the route's layouts and data helpers for request-time APIs such as `cookies()`, `headers()`, or `searchParams`. Errors about request data outside a Suspense boundary or inside a cached function point to the exact call, which is usually the fastest way to find the cause.

## 90: How do you verify webhooks and handle CORS in Route Handlers?

Read the raw body with `await request.text()` before parsing it, then compare an HMAC signature from the provider's header using a constant-time comparison. Reject requests with missing or old timestamps to limit replay. For CORS, return explicit `Access-Control-Allow-Origin` headers only for origins you trust, rather than `*`, on endpoints that use cookies.

## 91: How do you implement draft mode for previewing CMS content?

Call `draftMode()` in a Route Handler that checks a secret token from the CMS, then enables draft mode with a cookie. Pages read `draftMode()` and fetch unpublished content when the cookie is present. Draft content must never be cached with the public tags, so the draft path should use separate tags or skip the cache.

## 92: How do you generate Open Graph images dynamically?

Add an `opengraph-image.tsx` file to a route segment and export a default function that returns an `ImageResponse` from `next/og`. Next.js serves the generated image at a stable URL and links it in the page metadata automatically. Keep the rendering light and cache the output, because each image generation costs CPU.

## 93: How do you test a Next.js application?

Unit-test pure functions and data mappers with a runner such as Vitest, and test Client Components with React Testing Library. Test Server Actions and Route Handlers by calling them with fake requests and a test database. Use Playwright for end-to-end flows, since they exercise the real server, caching, and cookie behavior that unit tests cannot cover.

## 94: How do you run background jobs for a Next.js app?

Next.js is a request-driven framework, so long-running or scheduled work belongs in a queue or job runner such as a worker process, a managed cron service, or a queue consumer. A Route Handler can accept the trigger, enqueue the job, and return quickly. Keeping the work outside the request path prevents timeouts and retries from affecting user-facing pages.

## 95: How do you handle file uploads in a Next.js app?

Send large files directly from the browser to object storage using a presigned URL that the server issues after checking the user's permission. Store only the metadata and the object key in the database. Routing big uploads through a Server Action or Route Handler ties up server memory and runs into body size limits.

## 96: How do you implement real-time updates in a Next.js app?

For one-way updates, a Route Handler can return a Server-Sent Events stream, which the browser reads with `EventSource`. For two-way or high-volume updates, a separate WebSocket or pub/sub service is usually a better fit, since serverless platforms limit long connections. Use the real-time channel for signals and refetch the data through normal server paths when a change arrives.

## 97: How do you keep client state and server data in sync after a mutation?

Call `router.refresh()` to re-render the current route's Server Components with fresh data while keeping client state. Revalidation from a Server Action also updates the rendered output on the next visit or navigation. Client state that lives in a store should be updated or reset explicitly, because a refresh does not clear it.

## 98: How do you implement pagination with cached queries in the App Router?

Read the page number or cursor from `searchParams` and pass it to a cached data function that takes the page as an argument. Each page becomes its own cache entry, so repeated visits are fast. Use cursor-based pagination for large or fast-changing lists, since offset pagination shifts results when items are added.

## 99: How do you use feature flags and A/B tests without breaking caching?

Evaluate flags at the edge of the request, in `proxy.ts` or a dynamic Server Component, and avoid putting per-user flag values into a shared cached function's arguments unless the flag is part of the cache key. A common pattern is to assign a variant from a cookie and rewrite to a route for that variant. Caching the variant pages separately keeps the shared cache correct.

## 100: How do you keep the URL as the source of truth for filters and search?

Store filters, sort order, and page numbers in search params, and read them in the Server Component that renders the list. Update them with `<Link>` or `router.push` so the state survives reloads, sharing, and back navigation. This pattern also makes the results cacheable by URL, which is a major advantage over keeping filter state only in client memory.

# Advanced Questions (101-150)

## 101: How would you design an e-commerce storefront on Next.js, splitting static, cached, and personalized parts?

Split each product page into layers with different lifetimes. The product description, images, and category tree come from cached functions tagged by product or category, so they are served from the CDN and revalidated when the catalog changes. Price, stock, and the cart badge are cached with short lifetimes or streamed in per request, and the logged-in user's header and recommendations render dynamically behind Suspense. Checkout is fully dynamic, uses Server Actions with server-side price and inventory checks, and never reads cached prices for the final charge.

## 102: How would you design a SaaS dashboard on Next.js with per-user data?

The shell (navigation, layout, and static UI) can be prerendered, while each widget loads its own data inside a Suspense boundary so one slow query does not block the page. Authorization is enforced in every data helper using the tenant and user from the session, not only in the layout. Shared aggregates, such as company-wide metrics, can be cached by tenant ID and tagged for invalidation, while personal views stay uncached. Client-side charts load with dynamic imports so the initial bundle stays small.

## 103: How would you build a blog with millions of pages on Next.js?

Do not prebuild millions of pages at deploy time. Prerender the most popular few thousand paths with `generateStaticParams`, set `dynamicParams` to true, and let the rest render on first request and be cached at the CDN with a lifetime. Use tags per article so a CMS edit revalidates only that article and the listing pages that show it. Sitemaps are split into chunks of at most 50,000 URLs each, generated from the content index rather than from the build.

## 104: How do you design tag invalidation that reaches every region and instance?

Treat invalidation as an event. The CMS webhook writes the change to a durable queue, and each region's cache handler consumes the event and marks the tags stale. The design must tolerate duplicate and out-of-order events, and it must expose metrics for how far behind each region is. Without a shared invalidation path, some regions keep serving old content until their local lifetime expires.

## 105: How is the cache key built for 'use cache' functions, and what causes over-caching?

The cache key includes the function's serializable arguments and the build identity, so a function that takes only an ID caches one entry per ID. Over-caching happens when a function receives an object with fields it does not use, such as a full user record, because each unique object creates a new entry. Pass only the fields the function needs to keep the key space small and the hit rate high.

## 106: Why does a cached function fail when it reads cookies or headers directly, and how do you fix it?

Request-time APIs depend on a single incoming request, so their values cannot be stored once and reused for others. Next.js rejects those reads inside a `'use cache'` function to prevent one user's data from being cached for everyone. The fix is to read the value in the uncached caller, then pass only the needed, non-sensitive value into the cached function as an argument.

## 107: How do you prevent user-specific data from leaking through a shared cache?

Any value that differs per user must either be excluded from the cached function or included in its arguments so it becomes part of the key. Cache entries for personal data should be keyed by the user or tenant ID and should not be readable by unrelated routes. Review every `'use cache'` function for hidden inputs, such as a global variable or a feature flag read from a request header, because those inputs are not part of the key and cause silent cross-user leaks.

## 108: What failure modes come from stale-while-revalidate, and how do you bound staleness?

Stale-while-revalidate serves old content while the new version is generated, which means a user can see a stale page for as long as the lifetime allows. If the origin is failing, the revalidation may never succeed, and stale content can persist for days. Bound the damage with a maximum stale window per content type, alerts on revalidation errors, and a clear rule for when stale data must be rejected, such as expired prices at checkout.

## 109: How do you prevent a cache stampede when a hot tag is revalidated?

When a popular tag is invalidated, many requests can arrive at once and each trigger a regeneration, which overloads the database. Check whether your cache handler coalesces concurrent regenerations for the same key, because without that every waiting request can hit the origin. Even with coalescing, a wide hot path still needs limits. Mitigate with staggered expiry, request coalescing at the origin, and serving stale content while one request regenerates.

## 110: How would you design a secure CMS webhook that triggers revalidation?

Require a shared secret or HMAC signature over the raw body, and reject requests older than a short timestamp window to stop replays. The handler should accept only an allowlisted set of event types and tags, and map each event to a specific `revalidateTag` call rather than accepting arbitrary tag names from the payload. Log each event with its ID and make the handler idempotent, because CMS providers retry deliveries.

## 111: What are the security risks of Server Actions, and how do you mitigate them?

Each Server Action is a reachable POST endpoint, so an attacker can call it directly without using your UI. Every action must authenticate the caller, authorize the specific resource, and validate input with a schema. Closed-over values are encrypted when sent to the client, but they should still be treated as untrusted when they return, and sensitive values should be read on the server each time instead.

## 112: How do Server Actions handle concurrency and ordering?

The client dispatches Server Actions one at a time in sequence, so a later action waits for the earlier one to finish. Parallel calls from separate tabs or devices still race on the server, so write operations need database-level guarantees such as unique constraints, row versions, or conditional updates. Treat the sequencing as a convenience for the UI, not a locking mechanism.

## 113: How do you handle request body size limits for Server Actions and Route Handlers?

Server Actions have a default body size limit, and larger payloads fail before your code runs. The limit can be raised in `next.config.ts` for specific needs, but raising it for upload-style payloads usually indicates the wrong design. Route Handlers receive the body as a stream, so you can enforce your own limits and stream large data to storage.

## 114: What was the proxy-only authorization bypass, and what does it teach about defense in depth?

In 2025, a vulnerability showed that a crafted internal request header could make affected Next.js versions skip middleware entirely. Any app that relied only on middleware for authentication was exposed until it was patched. The lesson is that proxy checks are a convenience layer, and every route and data function must enforce its own access rules.

## 115: How do you protect against SSRF and open redirects in a Next.js app?

For SSRF, never fetch a URL taken directly from user input, and when you must, resolve it, block private and link-local IP ranges, and restrict the allowed hosts. For open redirects, accept only relative paths or an allowlist of destination hosts in parameters such as `returnTo`. Image optimization and link previews are common SSRF surfaces, so they need the same controls.

## 116: How do you prevent XSS when rendering user-supplied HTML in Server Components?

React escapes text by default, so the risk comes from `dangerouslySetInnerHTML` or from HTML that is rendered through a library. Sanitize any user HTML with a well-maintained sanitizer on the server before rendering, and avoid rendering it in contexts that run script. A Content Security Policy adds a second layer by restricting which scripts can run, even if an injection slips through.

## 117: How do CSP nonces affect static rendering?

A nonce is a random value that must be unique for each response, so the page containing it cannot be the same static file for every visitor. Using nonces therefore pushes routes into dynamic rendering, which increases server cost. Teams often apply strict nonces only to sensitive pages and use hashes for static content, which keeps most of the site cacheable.

## 118: Where should data live in a multi-region Next.js deployment?

Put rendering close to users and keep the authoritative data in one primary region, or use a database built for multi-region reads with clear consistency rules. Reads that can be stale can come from regional replicas or caches, and writes go to the primary through Server Actions or a Route Handler. The main design question is which data is allowed to be stale in each region, since that decides the cache lifetimes.

## 119: How does the RSC payload affect time to first byte and page weight on large pages?

Server Components send a serialized tree describing the rendered output and the props for client components, which can be large when a page passes big lists to clients. A slow data source also delays the first chunk when no shell is streamed. Reduce the payload by passing only needed fields, moving lists into server-rendered HTML, and keeping shell content separate from slow data.

## 120: How do you diagnose a memory leak in a long-running Next.js Node server?

Capture heap snapshots over time under load and compare retained objects, focusing on caches, global maps, and unclosed database clients. Common causes are module-level caches with no size limit, event listeners added per request, and per-request database pools created instead of shared. Set a memory limit on the process and restart on a schedule only as a temporary fix, while the root cause is found.

## 121: What is deployment skew, and how do you mitigate it?

Deployment skew happens when a browser loaded an older build but makes a request to a server running a newer build. Server Action IDs and chunk filenames change between builds, so these requests can fail with errors. Mitigate with a stable deployment ID across instances, keeping old assets available for a short period, and prompting users to reload when a stale client is detected.

## 122: How do you handle graceful shutdown and in-flight requests during deploys?

On shutdown, the server should stop accepting new connections, let in-flight requests finish within a timeout, and close database pools. Orchestrators send a termination signal and wait a grace period before killing the process. Long Server Actions and streaming responses need enough grace time, or users see cut-off pages during rollouts.

## 123: How do you design image optimization at scale?

Use a CDN in front of the image optimizer, and keep optimized variants cached by URL with long lifetimes. A custom loader can point to a dedicated image service when the optimizer itself becomes the bottleneck. Restrict the sizes and formats you generate, since every unique size request creates a new cached variant that costs CPU and storage.

## 124: How do third-party scripts affect Core Web Vitals in a Next.js app?

Third-party scripts block the main thread and delay interactivity, which shows up as poor Interaction to Next Paint. The `next/script` component lets you choose a loading strategy such as `afterInteractive` or `lazyOnload` so scripts do not compete with the first render. Audit scripts regularly, because marketing tags tend to accumulate over time.

## 125: How do you measure Core Web Vitals in production for a Next.js app?

Report metrics from the browser using the web-vitals reporting hook that Next.js exposes, and send them to an analytics endpoint or a RUM provider. Break the data down by route and by device class, since an average hides the slow pages that matter most. Compare the numbers against a fixed threshold per route so regressions show up in the release process.

## 126: How do you build i18n with locale-specific caching and SEO at scale?

Make the locale part of the route and the cache key, so each locale's cached output is stored separately. Translations are loaded per locale in cached helpers and tagged by locale and content ID, so updating one language does not flush the others. Sitemaps list every locale with `hreflang` alternates, and fallback rules are defined for untranslated content so search engines never see empty pages.

## 127: How do you design a multi-tenant SaaS with tenant-scoped cache tags?

Build every tag from the tenant ID and the resource, such as `tenant:acme:product:42`, so a write in one tenant cannot invalidate or read another tenant's entries. Shared global data, such as a plan catalog, uses its own tags and is cached once. Add a test that creates two tenants and confirms that invalidating one leaves the other's cached pages unchanged.

## 128: How do you run several Next.js apps in a monorepo with a fast build pipeline?

Model the apps and packages as a task graph, so a change in `packages/ui` rebuilds only the apps that depend on it. Use a task runner with local and remote caching, and make each package expose a clear build output rather than importing other packages' source. Keep environment variables declared per task, otherwise the cache can return a build made with the wrong configuration.

## 129: How would you migrate a large App Router app to Cache Components?

Start by inventorying the routes that use the old segment settings and the data functions they call. Turn on `cacheComponents` in a branch, fix the errors that point to request-time reads, and wrap the cacheable data functions in `'use cache'` with tags. Roll it out one section at a time, and compare route output, latency, and origin load on a staging environment before enabling it for production.

## 130: Should the API live in Route Handlers or in a separate backend service?

Use Route Handlers and Server Actions when the API serves only your Next.js app and shares its deployment, team, and data access. Use a separate service when several clients need the same API, when a team owns the backend independently, or when the workload needs different scaling or runtime needs. A separate service adds network hops and a contract to maintain, so the decision should follow team boundaries and load profile.

## 131: How do you manage database connections for Next.js on serverless versus a long-running Node server?

A long-running server can keep a small pool that all requests share, which is efficient and predictable. Serverless functions can each open their own connections, so a traffic spike can exhaust the database's connection limit. Put a connection pooler such as PgBouncer or a managed proxy in front of the database, and reuse the client across invocations inside each process.

## 132: How would you design a documentation site with search that uses ISR?

Prerender every page at build time and rebuild the search index as a static JSON artifact in the same pipeline. When content changes, revalidate the affected pages by tag and regenerate the index as a separate job, so search stays consistent with the pages. Keep the index small enough to download, or split it by section, because search is usually the heaviest client asset on a docs site.

## 133: What happens to stale content when the origin is down, and how do you design for it?

A stale-while-revalidate cache keeps serving the last good copy when regeneration fails, which protects availability but can hide an outage. Decide per content type whether stale data is acceptable, and set an upper limit beyond which the page returns an error. Alert on revalidation failures, because a silent failure looks healthy until content is days old.

## 134: How do you solve a build that runs out of memory for a very large static site?

Stop prerendering every page at build time. Prerender only the highest-traffic paths, then render the rest on demand and cache the results, so the build time does not grow with the catalog. Split the work across builds if you must prerender many pages, and raise the memory limit only after checking that the build is not holding on to large objects.

## 135: What does dynamicParams: false do, and how does it interact with unknown paths?

With `dynamicParams` set to `false`, any path not returned by `generateStaticParams` returns a 404 and is not rendered on demand. This is safe when the list of valid values is complete and known at build time, such as country codes. Leaving it at its default lets new values render at request time, which suits catalogs that grow after deploys.

## 136: How do you test cache invalidation correctness in CI?

Write integration tests that read a page, perform a write through the Server Action, and then read again to confirm the new value appears. Use a real cache handler or a test double that behaves the same way, and run tests against `next start`, not only in dev mode. Add a test for each tag to confirm that invalidating it does not touch unrelated entries.

## 137: What does request memoization do well, and where can it hurt?

Request memoization removes duplicate identical calls within one render, so a layout and a page can both ask for the same user without an extra query. It can hurt when a long-running render relies on a value that changes mid-render, because all components see the first result. Its scope is one request, so it does not reduce load across users, and it should not be confused with a cache.

## 138: How does streaming affect metadata and SEO for crawlers?

Metadata is part of the document head, so Next.js waits for `generateMetadata` to finish before sending the head to crawlers that do not execute JavaScript. A slow metadata query therefore delays the whole response for those bots. Keep metadata queries fast and cached, and avoid putting slow data into the title or description.

## 139: How do you handle a long-running task that exceeds the platform's request timeout?

Move the work to a background job and return an accepted response with a job ID. The client polls a status endpoint or receives a notification when the job finishes. Keeping the request short makes retries safe and avoids the timeouts that platforms enforce on functions.

## 140: How do you rate-limit Server Actions and Route Handlers?

Apply limits at the edge or in front of the app, keyed by IP, user, or API key, because both kinds of endpoint are reachable by POST. Use a shared store such as Redis for the counters, since in-memory counters do not work across instances. Apply stricter limits to login, password reset, and checkout, where abuse has the highest cost.

## 141: How do you design end-to-end tracing across a server render, a Route Handler, and the database?

Propagate a trace context from the incoming request through the server render, data helpers, and database driver, so each query is a child span. Next.js emits spans for rendering and route handling that the SDK can attach to the same trace. Use `after()` from `next/server` for logging or metrics that should run after the response is sent, and make sure the trace is flushed before the process is stopped.

## 142: How do you compare the cost of a managed platform and self-hosting at scale?

Model costs per dimension: function or server compute, bandwidth, image transformations, cache storage, and revalidation writes. Managed platforms charge for each of these, so cost grows with traffic and with the number of revalidations, not only with users. Self-hosting shifts the cost to servers and engineers, so the break-even depends on traffic shape and the team's operational maturity.

## 143: How do you build an offline-capable or flaky-network experience in a Next.js app?

Next.js does not provide a service worker, so you add one with a library such as Serwist or by writing it by hand. Cache the app shell and critical data with a strategy suited to each resource, such as stale-while-revalidate for lists and network-first for account data. Test the offline path explicitly, because Server Actions and Route Handlers cannot run without a connection.

## 144: How do you share authentication across subdomains and custom domains?

Use a cookie with a `domain` attribute for a shared parent domain, and set `sameSite` and `secure` correctly for cross-site flows. For custom domains, the cookie cannot be shared with the main domain, so use a token exchange: the main app issues a short-lived signed token that the custom domain trades for its own session. Keep the exchange single-use, and verify the signature and audience on the server.

## 145: Scenario: an admin changes a product price, but some visitors still see the old price. How do you debug it?

Start by identifying which cache layer holds the old value, such as the CDN, the server cache, or the client Router Cache. Check whether the write called `updateTag` with the tag that the price function uses, and confirm the tag matches exactly, including tenant prefixes. If the value is stale only in the browser, a `router.refresh()` or a full reload clears the client cache, and the fix is to revalidate the correct tag in the Server Action.

## 146: Scenario: TTFB spiked after a page started calling cookies() in a shared layout. What do you do?

The shared layout is now dynamic, so every page under it lost its static shell and renders per request. Move the cookie read into the smaller component that needs it and wrap that part in Suspense, so the rest of the layout stays static. Compare the route table before and after the change and confirm the page is partially static again.

## 147: Scenario: a 500,000-page product catalog exceeds the CI build time limit. How do you redesign it?

Stop prerendering the full catalog at build time. Prerender the top few thousand products with `generateStaticParams`, leave `dynamicParams` enabled, and cache each other product on first request with a long lifetime and tags. Feed the sitemap from the catalog API in pages, and revalidate by tag when products change, so the build no longer depends on catalog size.

## 148: Scenario: a hydration error appears only in production, right after a deployment. How do you diagnose it?

A deployment-only hydration error often means the HTML came from one build while the JavaScript came from another, which points to deployment skew or a stale CDN response. Check the asset hashes in the HTML against the currently deployed build, and confirm the CDN serves the new files. If the code is the same, look for values that differ between server and client, such as a timestamp or a locale, that the production render exposes.

## 149: Scenario: a flash sale must handle 50,000 requests per second for a product page. What architecture do you propose?

Serve the product page as a static or cached shell from the CDN, with the price and stock streamed from a small cached function that has a short lifetime. Put rate limits and a waiting room at the edge to protect the origin. Keep the checkout write path separate, with inventory held in a fast store that uses atomic decrements, and load test the origin path before the event.

## 150: Scenario: a ticketing site must never oversell seats. How do you design the purchase flow in Next.js?

Seat availability can be shown from a cache, but the purchase must be decided in the database. A Server Action should reserve a seat with a conditional update or a transaction that fails if the seat is no longer free, and then return the result to the user. Add a time-limited hold for the checkout step, release holds on timeout, and make the action idempotent so a double click or a retry does not buy two seats.
