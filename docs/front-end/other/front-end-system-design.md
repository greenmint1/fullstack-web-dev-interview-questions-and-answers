# Front-End System Design Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 front-end system design questions: 50 easy, 50 moderate and 50 advanced. It covers the interview format and the RADIO framework, requirements, component architecture, data and API design, rendering choices, performance, accessibility, i18n, security and offline support, plus classic scenarios such as a news feed, autocomplete, a chat app and a checkout flow. Code examples use JavaScript and current browser APIs.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is front-end system design, and how is it different from a coding question?](#1-what-is-front-end-system-design-and-how-is-it-different-from-a-coding-question)
- [2: What does a typical front-end system design interview look like?](#2-what-does-a-typical-front-end-system-design-interview-look-like)
- [3: What is the RADIO framework?](#3-what-is-the-radio-framework)
- [4: How do you clarify requirements at the start of the interview?](#4-how-do-you-clarify-requirements-at-the-start-of-the-interview)
- [5: What is the difference between functional and non-functional requirements on the front end?](#5-what-is-the-difference-between-functional-and-non-functional-requirements-on-the-front-end)
- [6: How do you choose the scope of a design in a short interview?](#6-how-do-you-choose-the-scope-of-a-design-in-a-short-interview)
- [7: How do you estimate the load on a front-end application?](#7-how-do-you-estimate-the-load-on-a-front-end-application)
- [8: What are the main parts of a front-end architecture?](#8-what-are-the-main-parts-of-a-front-end-architecture)
- [9: How do you break a UI into a component tree?](#9-how-do-you-break-a-ui-into-a-component-tree)
- [10: What is the difference between props and state?](#10-what-is-the-difference-between-props-and-state)
- [11: What is lifting state up, and when do you do it?](#11-what-is-lifting-state-up-and-when-do-you-do-it)
- [12: What is the difference between client-side rendering, server-side rendering and static site generation?](#12-what-is-the-difference-between-client-side-rendering-server-side-rendering-and-static-site-generation)
- [13: What is hydration?](#13-what-is-hydration)
- [14: What is the difference between REST and GraphQL for a front-end client?](#14-what-is-the-difference-between-rest-and-graphql-for-a-front-end-client)
- [15: What is pagination, and what are the common types?](#15-what-is-pagination-and-what-are-the-common-types)
- [16: What is the difference between offset and cursor pagination?](#16-what-is-the-difference-between-offset-and-cursor-pagination)
- [17: What is debouncing, and when do you use it?](#17-what-is-debouncing-and-when-do-you-use-it)
- [18: What is throttling, and how does it differ from debouncing?](#18-what-is-throttling-and-how-does-it-differ-from-debouncing)
- [19: What is optimistic UI?](#19-what-is-optimistic-ui)
- [20: Why should every data-driven view have loading, error and empty states?](#20-why-should-every-data-driven-view-have-loading-error-and-empty-states)
- [21: How does HTTP caching help a front-end app?](#21-how-does-http-caching-help-a-front-end-app)
- [22: What is a CDN, and what does it do for a front-end app?](#22-what-is-a-cdn-and-what-does-it-do-for-a-front-end-app)
- [23: What is the difference between polling, long polling, Server-Sent Events and WebSockets?](#23-what-is-the-difference-between-polling-long-polling-server-sent-events-and-websockets)
- [24: What are the basic accessibility rules for interactive components?](#24-what-are-the-basic-accessibility-rules-for-interactive-components)
- [25: What is the difference between cookies, localStorage and sessionStorage?](#25-what-is-the-difference-between-cookies-localstorage-and-sessionstorage)
- [26: What is XSS, and how do you prevent it in a front-end app?](#26-what-is-xss-and-how-do-you-prevent-it-in-a-front-end-app)
- [27: What is a Content Security Policy?](#27-what-is-a-content-security-policy)
- [28: What is CSRF, and how do browser defaults help?](#28-what-is-csrf-and-how-do-browser-defaults-help)
- [29: Which metrics matter most for front-end performance?](#29-which-metrics-matter-most-for-front-end-performance)
- [30: What is code splitting, and how do you do it?](#30-what-is-code-splitting-and-how-do-you-do-it)
- [31: How do you lazy load images?](#31-how-do-you-lazy-load-images)
- [32: How do you handle internationalization for text in an app?](#32-how-do-you-handle-internationalization-for-text-in-an-app)
- [33: How do you format numbers, dates and lists for different locales?](#33-how-do-you-format-numbers-dates-and-lists-for-different-locales)
- [34: How do pluralization rules work across languages?](#34-how-do-pluralization-rules-work-across-languages)
- [35: What is a service worker?](#35-what-is-a-service-worker)
- [36: What is an offline-first app?](#36-what-is-an-offline-first-app)
- [37: What is the difference between a single-page app and a multi-page app?](#37-what-is-the-difference-between-a-single-page-app-and-a-multi-page-app)
- [38: What is a design system, and what goes into one?](#38-what-is-a-design-system-and-what-goes-into-one)
- [39: What are design tokens?](#39-what-are-design-tokens)
- [40: What is an error boundary, and where do you place one?](#40-what-is-an-error-boundary-and-where-do-you-place-one)
- [41: How do you choose a state management approach?](#41-how-do-you-choose-a-state-management-approach)
- [42: What is data normalization in a client store?](#42-what-is-data-normalization-in-a-client-store)
- [43: How do you handle feature flags in a front-end app?](#43-how-do-you-handle-feature-flags-in-a-front-end-app)
- [44: When do you use a skeleton screen instead of a spinner?](#44-when-do-you-use-a-skeleton-screen-instead-of-a-spinner)
- [45: What is a virtual list, and when do you need one?](#45-what-is-a-virtual-list-and-when-do-you-need-one)
- [46: What is progressive enhancement?](#46-what-is-progressive-enhancement)
- [47: What is retry with exponential backoff?](#47-what-is-retry-with-exponential-backoff)
- [48: How do you test a front-end system?](#48-how-do-you-test-a-front-end-system)
- [49: What is observability on the front end?](#49-what-is-observability-on-the-front-end)
- [50: What mistakes do candidates often make in front-end system design interviews?](#50-what-mistakes-do-candidates-often-make-in-front-end-system-design-interviews)

### Moderate Questions (51-100)

- [51: How would you walk through the RADIO steps for a news feed?](#51-how-would-you-walk-through-the-radio-steps-for-a-news-feed)
- [52: How would you model the data for a news feed on the client?](#52-how-would-you-model-the-data-for-a-news-feed-on-the-client)
- [53: How do you implement infinite scroll correctly?](#53-how-do-you-implement-infinite-scroll-correctly)
- [54: How do you keep the scroll position when the user comes back to a feed?](#54-how-do-you-keep-the-scroll-position-when-the-user-comes-back-to-a-feed)
- [55: How do you virtualize a long feed so the DOM stays small?](#55-how-do-you-virtualize-a-long-feed-so-the-dom-stays-small)
- [56: How do you handle new posts that arrive while the user is reading the feed?](#56-how-do-you-handle-new-posts-that-arrive-while-the-user-is-reading-the-feed)
- [57: How do you design an autocomplete component?](#57-how-do-you-design-an-autocomplete-component)
- [58: How do you stop an old autocomplete response from overwriting a newer one?](#58-how-do-you-stop-an-old-autocomplete-response-from-overwriting-a-newer-one)
- [59: How do you make an autocomplete accessible?](#59-how-do-you-make-an-autocomplete-accessible)
- [60: How do you cache autocomplete results?](#60-how-do-you-cache-autocomplete-results)
- [61: How do you build an image carousel that works without much JavaScript?](#61-how-do-you-build-an-image-carousel-that-works-without-much-javascript)
- [62: How do you make a carousel accessible?](#62-how-do-you-make-a-carousel-accessible)
- [63: How do you preload the next image in a carousel?](#63-how-do-you-preload-the-next-image-in-a-carousel)
- [64: How do you design the message list in a chat app?](#64-how-do-you-design-the-message-list-in-a-chat-app)
- [65: How do you handle reconnects in a chat app over WebSocket?](#65-how-do-you-handle-reconnects-in-a-chat-app-over-websocket)
- [66: How do you send messages optimistically and then reconcile with the server?](#66-how-do-you-send-messages-optimistically-and-then-reconcile-with-the-server)
- [67: How do you design the state of a multi-step checkout?](#67-how-do-you-design-the-state-of-a-multi-step-checkout)
- [68: Why do checkout submissions need idempotency keys?](#68-why-do-checkout-submissions-need-idempotency-keys)
- [69: Where should validation live in a checkout form?](#69-where-should-validation-live-in-a-checkout-form)
- [70: How do you handle price changes during checkout?](#70-how-do-you-handle-price-changes-during-checkout)
- [71: How does adaptive bitrate streaming work in a video player?](#71-how-does-adaptive-bitrate-streaming-work-in-a-video-player)
- [72: How does a web video player use Media Source Extensions?](#72-how-does-a-web-video-player-use-media-source-extensions)
- [73: Which video player events and state should you track?](#73-which-video-player-events-and-state-should-you-track)
- [74: How do you build theming for a component library with CSS custom properties?](#74-how-do-you-build-theming-for-a-component-library-with-css-custom-properties)
- [75: How do you version and release a component library?](#75-how-do-you-version-and-release-a-component-library)
- [76: What are headless components, and why use them?](#76-what-are-headless-components-and-why-use-them)
- [77: How do you keep a component library tree-shakeable?](#77-how-do-you-keep-a-component-library-tree-shakeable)
- [78: When do you use a data fetching library instead of hand-written fetch calls?](#78-when-do-you-use-a-data-fetching-library-instead-of-hand-written-fetch-calls)
- [79: What does stale-while-revalidate mean for client data?](#79-what-does-stale-while-revalidate-mean-for-client-data)
- [80: How do you update the cache after a mutation?](#80-how-do-you-update-the-cache-after-a-mutation)
- [81: How do you design a file upload that can resume after a failure?](#81-how-do-you-design-a-file-upload-that-can-resume-after-a-failure)
- [82: How do you upload a file straight to cloud storage from the browser?](#82-how-do-you-upload-a-file-straight-to-cloud-storage-from-the-browser)
- [83: How do you build a drag-and-drop list that works with a keyboard?](#83-how-do-you-build-a-drag-and-drop-list-that-works-with-a-keyboard)
- [84: How do you design a search results page with state in the URL?](#84-how-do-you-design-a-search-results-page-with-state-in-the-url)
- [85: What are micro frontends, and what are the trade-offs?](#85-what-are-micro-frontends-and-what-are-the-trade-offs)
- [86: What is Module Federation?](#86-what-is-module-federation)
- [87: What is a hydration mismatch, and how do you avoid it?](#87-what-is-a-hydration-mismatch-and-how-do-you-avoid-it)
- [88: What is streaming server-side rendering?](#88-what-is-streaming-server-side-rendering)
- [89: What are React Server Components, and what problem do they solve?](#89-what-are-react-server-components-and-what-problem-do-they-solve)
- [90: What is edge rendering, and when do you use it?](#90-what-is-edge-rendering-and-when-do-you-use-it)
- [91: How do you store auth tokens safely in a single-page app?](#91-how-do-you-store-auth-tokens-safely-in-a-single-page-app)
- [92: How do you design an offline sync queue for form submissions?](#92-how-do-you-design-an-offline-sync-queue-for-form-submissions)
- [93: How do cache-first, network-first and stale-while-revalidate differ in a service worker?](#93-how-do-cache-first-network-first-and-stale-while-revalidate-differ-in-a-service-worker)
- [94: How do you move heavy computation off the main thread?](#94-how-do-you-move-heavy-computation-off-the-main-thread)
- [95: How do you prefetch and preconnect resources?](#95-how-do-you-prefetch-and-preconnect-resources)
- [96: How do you show live updates on a dashboard without flooding the UI?](#96-how-do-you-show-live-updates-on-a-dashboard-without-flooding-the-ui)
- [97: How do you keep a notification count in sync across browser tabs?](#97-how-do-you-keep-a-notification-count-in-sync-across-browser-tabs)
- [98: How do you sync state between tabs in a larger app?](#98-how-do-you-sync-state-between-tabs-in-a-larger-app)
- [99: How do you handle network failures consistently across a large app?](#99-how-do-you-handle-network-failures-consistently-across-a-large-app)
- [100: What are the trade-offs of a monorepo for front-end teams?](#100-what-are-the-trade-offs-of-a-monorepo-for-front-end-teams)

### Advanced Questions (101-150)

- [101: How would you design a Google Docs-style collaborative editor at a high level?](#101-how-would-you-design-a-google-docs-style-collaborative-editor-at-a-high-level)
- [102: What is operational transformation, and how does it work?](#102-what-is-operational-transformation-and-how-does-it-work)
- [103: What are CRDTs, and how do they differ from OT?](#103-what-are-crdts-and-how-do-they-differ-from-ot)
- [104: How do you model a rich text document?](#104-how-do-you-model-a-rich-text-document)
- [105: Why is contentEditable hard to get right?](#105-why-is-contenteditable-hard-to-get-right)
- [106: How do you implement undo and redo in a collaborative editor?](#106-how-do-you-implement-undo-and-redo-in-a-collaborative-editor)
- [107: How do you show other users' cursors and selections?](#107-how-do-you-show-other-users-cursors-and-selections)
- [108: How do you design the rendering loop for a canvas or whiteboard app?](#108-how-do-you-design-the-rendering-loop-for-a-canvas-or-whiteboard-app)
- [109: How do you keep the interaction latency (INP) low in a complex UI?](#109-how-do-you-keep-the-interaction-latency-inp-low-in-a-complex-ui)
- [110: How does the scheduler help keep the main thread responsive?](#110-how-does-the-scheduler-help-keep-the-main-thread-responsive)
- [111: How do you find and fix memory leaks in a single-page app?](#111-how-do-you-find-and-fix-memory-leaks-in-a-single-page-app)
- [112: How do you set a performance budget and enforce it in CI?](#112-how-do-you-set-a-performance-budget-and-enforce-it-in-ci)
- [113: What is islands architecture?](#113-what-is-islands-architecture)
- [114: How do you design an analytics client that batches events?](#114-how-do-you-design-an-analytics-client-that-batches-events)
- [115: How do you run an A/B test on the front end without a flash of the wrong content?](#115-how-do-you-run-an-ab-test-on-the-front-end-without-a-flash-of-the-wrong-content)
- [116: How do you design a multi-region front end with CDN cache invalidation?](#116-how-do-you-design-a-multi-region-front-end-with-cdn-cache-invalidation)
- [117: How do you choose a rendering strategy for a dashboard versus a marketing site?](#117-how-do-you-choose-a-rendering-strategy-for-a-dashboard-versus-a-marketing-site)
- [118: How do you design a tree view for a file manager with a million nodes?](#118-how-do-you-design-a-tree-view-for-a-file-manager-with-a-million-nodes)
- [119: How do you design a Kanban board where users move cards with optimistic updates?](#119-how-do-you-design-a-kanban-board-where-users-move-cards-with-optimistic-updates)
- [120: How do you design i18n so you do not ship every language to every user?](#120-how-do-you-design-i18n-so-you-do-not-ship-every-language-to-every-user)
- [121: How do you write a strict Content Security Policy for an app with third-party scripts?](#121-how-do-you-write-a-strict-content-security-policy-for-an-app-with-third-party-scripts)
- [122: What are Trusted Types?](#122-what-are-trusted-types)
- [123: What is Subresource Integrity, and when do you use it?](#123-what-is-subresource-integrity-and-when-do-you-use-it)
- [124: How do you implement OAuth 2.0 with PKCE in a single-page app?](#124-how-do-you-implement-oauth-20-with-pkce-in-a-single-page-app)
- [125: How do you design a client-side retry policy with jitter?](#125-how-do-you-design-a-client-side-retry-policy-with-jitter)
- [126: How do you design an offline sync system with conflict resolution?](#126-how-do-you-design-an-offline-sync-system-with-conflict-resolution)
- [127: How do you choose between IndexedDB and Cache Storage?](#127-how-do-you-choose-between-indexeddb-and-cache-storage)
- [128: How do you roll out a service worker update without breaking users?](#128-how-do-you-roll-out-a-service-worker-update-without-breaking-users)
- [129: How do you design a web push notification flow?](#129-how-do-you-design-a-web-push-notification-flow)
- [130: How do you design a GraphQL client cache?](#130-how-do-you-design-a-graphql-client-cache)
- [131: What are persisted queries, and why do they matter?](#131-what-are-persisted-queries-and-why-do-they-matter)
- [132: What is a Backend for Frontend, and how does it change front-end design?](#132-what-is-a-backend-for-frontend-and-how-does-it-change-front-end-design)
- [133: How do you version an API that front-end clients depend on?](#133-how-do-you-version-an-api-that-front-end-clients-depend-on)
- [134: How would you design the UI of a WebRTC video call?](#134-how-would-you-design-the-ui-of-a-webrtc-video-call)
- [135: How would you design a live stock dashboard?](#135-how-would-you-design-a-live-stock-dashboard)
- [136: How would you design the rendering and state of a Figma-style design tool?](#136-how-would-you-design-the-rendering-and-state-of-a-figma-style-design-tool)
- [137: How do you build an infinite canvas with zoom and pan?](#137-how-do-you-build-an-infinite-canvas-with-zoom-and-pan)
- [138: How do you measure and reduce the cost of hydration?](#138-how-do-you-measure-and-reduce-the-cost-of-hydration)
- [139: How do you design a front-end error reporting pipeline with source maps?](#139-how-do-you-design-a-front-end-error-reporting-pipeline-with-source-maps)
- [140: How would you design the front end for a multi-tenant SaaS app?](#140-how-would-you-design-the-front-end-for-a-multi-tenant-saas-app)
- [141: How do you govern a design system across many teams?](#141-how-do-you-govern-a-design-system-across-many-teams)
- [142: How do you add accessibility testing to CI?](#142-how-do-you-add-accessibility-testing-to-ci)
- [143: How would you design the homepage of a video streaming site, from rendering to CDN?](#143-how-would-you-design-the-homepage-of-a-video-streaming-site-from-rendering-to-cdn)
- [144: How do you choose between client-side and server-side sorting and filtering in a data table?](#144-how-do-you-choose-between-client-side-and-server-side-sorting-and-filtering-in-a-data-table)
- [145: How do you design a web app that works well on slow networks and low-end devices?](#145-how-do-you-design-a-web-app-that-works-well-on-slow-networks-and-low-end-devices)
- [146: How do you stop a third-party script from slowing down your page?](#146-how-do-you-stop-a-third-party-script-from-slowing-down-your-page)
- [147: How do you add request deduplication and rate limiting on the client?](#147-how-do-you-add-request-deduplication-and-rate-limiting-on-the-client)
- [148: How do you design a multi-step wizard that survives reloads and works across devices?](#148-how-do-you-design-a-multi-step-wizard-that-survives-reloads-and-works-across-devices)
- [149: How do you design a chat widget that loads without hurting page performance?](#149-how-do-you-design-a-chat-widget-that-loads-without-hurting-page-performance)
- [150: How do you wrap up a front-end system design interview well?](#150-how-do-you-wrap-up-a-front-end-system-design-interview-well)

---

# Easy Questions (1-50)

## 1: What is front-end system design, and how is it different from a coding question?

Front-end system design is the process of planning how a user interface is built at a larger scale. A coding question asks you to write a function or a small component. A system design question asks you to decide how the pieces fit together: the component tree, where state lives, how data is fetched and cached, how the page renders, and how the app stays fast, accessible and safe. The interviewer cares more about your reasoning and trade-offs than about a single correct answer.

## 2: What does a typical front-end system design interview look like?

You get a vague prompt, such as "design a news feed" or "design an autocomplete component." You have about 35 to 45 minutes. A good session starts with questions about the product, moves to a high-level design with the main components and data flow, then goes deeper into one or two hard parts, such as data fetching, rendering or performance. Most of the time you talk, sketch and answer follow-up questions.

## 3: What is the RADIO framework?

RADIO is a five-step structure for front-end design interviews. The letters stand for Requirements, Architecture, Data model, Interface definition and Optimizations. You clarify requirements first, then draw the architecture, then define the data model, then the API or component interfaces, and last you discuss optimizations such as performance, accessibility and offline support. Following these steps in order keeps the answer organized and makes it easy for the interviewer to follow.

## 4: How do you clarify requirements at the start of the interview?

Ask questions before you draw anything. Find out who the users are, which platforms matter (desktop, mobile web, native wrapper), which features are in scope, and which are out. Ask about the expected scale, such as the number of items on a page or the number of concurrent users. Confirm any constraints, like a required browser list or a deadline. Write the agreed list down so you can refer back to it later.

## 5: What is the difference between functional and non-functional requirements on the front end?

Functional requirements describe what the user can do, such as "the user can filter the list by date" or "the user can save a draft." Non-functional requirements describe how well the app does it, such as "the first content appears in under 2.5 seconds," "the page works with a screen reader," or "the app works offline for 10 minutes." Interviewers often expect you to name the non-functional requirements yourself, since they shape many design choices.

## 6: How do you choose the scope of a design in a short interview?

You cannot design everything in 45 minutes, so pick a focus. Propose a scope out loud, for example "I will cover the feed, infinite scroll and the post card, and I will leave comments and notifications for later." Ask the interviewer to confirm. Then spend most of your time on the hardest part of that scope, since that is where the interviewer learns the most about how you think.

## 7: How do you estimate the load on a front-end application?

Start with the number of users and how often they use the app, then estimate how many requests and how much data each page view needs. For example, 10 million daily users who each open 5 pages means 50 million page views a day, or about 580 per second on average. Peak traffic is often two to three times the average. These numbers help you decide on caching, a CDN, pagination size and whether you need real-time updates.

## 8: What are the main parts of a front-end architecture?

A typical front-end app has a rendering layer (the components and the UI library), a state layer (local UI state and shared state), a data layer (API clients, caching and request handling), a routing layer (URLs and navigation), a styling layer (CSS, design tokens) and an infrastructure layer (build tooling, CDN, monitoring). Naming these parts gives you a checklist, and you can explain how each one connects to the others.

## 9: How do you break a UI into a component tree?

Look at the screen and draw boxes around the parts that have one job and can be reused. A product page might have a Page, a Header, a ProductGallery, a PriceBox, an AddToCartButton and a ReviewList. Keep the tree shallow where possible, and put shared data at the level of the lowest common parent. A good rule is that a component should have a clear name and one reason to change.

```jsx
function ProductPage({ productId }) {
  return (
    <>
      <Header />
      <ProductGallery productId={productId} />
      <PriceBox productId={productId} />
      <AddToCartButton productId={productId} />
      <ReviewList productId={productId} />
    </>
  );
}
```

## 10: What is the difference between props and state?

Props are values that a parent passes into a child. The child reads them but should not change them. State is data that a component owns and can change over time, such as whether a menu is open or the text in an input. When state changes, the component renders again. A common mistake is copying props into state, which can leave the UI out of sync with the parent.

## 11: What is lifting state up, and when do you do it?

Lifting state up means moving state to the closest common parent of the components that need it. Two sibling components that both read or change the same filter value should not each hold their own copy. The parent holds the value and passes it down with a callback to change it. Do this when two parts of the UI must agree, and keep state local when only one component uses it.

## 12: What is the difference between client-side rendering, server-side rendering and static site generation?

Client-side rendering (CSR) sends a small HTML shell and JavaScript, and the browser builds the page. Server-side rendering (SSR) builds the HTML on the server for each request, so the user sees content sooner. Static site generation (SSG) builds the HTML at build time, and a CDN serves the same file to everyone. CSR suits highly interactive apps behind a login, SSR suits pages with personal or fast-changing data, and SSG suits content that changes rarely, such as docs or blog posts.

## 13: What is hydration?

Hydration is the step where client-side JavaScript attaches event handlers and state to HTML that the server already rendered. The page looks ready before hydration, but buttons and inputs do not respond until the JavaScript loads and runs. A large bundle makes hydration slow, which is why teams often send less JavaScript or hydrate only the parts that need it.

## 14: What is the difference between REST and GraphQL for a front-end client?

REST exposes resources at URLs, such as GET /articles/42, and each endpoint returns a fixed shape. GraphQL exposes one endpoint where the client sends a query that names the fields it wants. REST is simple to cache with standard HTTP tools and fits most CRUD apps. GraphQL reduces over-fetching and under-fetching, which helps when one screen needs data from many resources, but it needs more work for caching and for protecting the server from expensive queries.

```js
// REST: fixed response shape per endpoint
const res = await fetch("/api/articles/42");
const article = await res.json();

// GraphQL: the client asks only for the fields it needs
const res2 = await fetch("/graphql", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({
    query: "{ article(id: 42) { title author { name } } }",
  }),
});
const { data } = await res2.json();
```

## 15: What is pagination, and what are the common types?

Pagination splits a long list into smaller pages so the client does not load everything at once. The common types are offset pagination (page number and page size, such as ?page=3&size=20), cursor pagination (the server returns an opaque token that points to the next page, such as ?cursor=abc123) and keyset pagination (the next page starts after the last item's sort key). Each type trades off simplicity, stability and speed, and the right choice depends on how often the data changes.

## 16: What is the difference between offset and cursor pagination?

Offset pagination is easy to build and lets users jump to page 10, but it can skip or repeat items when new rows are added while the user browses. Cursor pagination follows a stable position in the list, so a new item at the top does not shift the next page. It does not allow jumping to a random page, which makes it a good fit for feeds and infinite scroll. Offset pagination also gets slower on large tables because the database still reads the skipped rows.

## 17: What is debouncing, and when do you use it?

Debouncing delays a function until the caller stops calling it for a set time. It is useful for search boxes, resize handlers and validation, where you only care about the last value. Each new call resets the timer.

```js
function debounce(fn, waitMs) {
  let timerId;
  return function debounced(...args) {
    clearTimeout(timerId);
    timerId = setTimeout(() => fn.apply(this, args), waitMs);
  };
}

const onSearch = debounce((text) => console.log("search:", text), 300);
```

## 18: What is throttling, and how does it differ from debouncing?

Throttling runs a function at most once per time window, no matter how many times it is called. Debouncing waits for quiet time, while throttling guarantees a regular rate. Use throttling for scroll or pointer move handlers, where you want steady updates while the user keeps moving, and use debouncing for input where only the final value matters.

## 19: What is optimistic UI?

Optimistic UI updates the screen right away, before the server confirms the change. For example, when a user likes a post, the heart fills in at once, and the app sends the request in the background. If the request fails, the app rolls back the change and shows an error. It makes the app feel fast, but the code must handle failure and avoid showing a state that never happened.

## 20: Why should every data-driven view have loading, error and empty states?

A view that loads data has at least four states: loading, success, error and empty. If you only design the success state, users see a blank screen during loading, a broken layout on error, or a confusing empty box when there are no results. Designing all four states is part of the front-end design, and it often matters more to users than small visual details.

## 21: How does HTTP caching help a front-end app?

The browser and CDNs can reuse responses instead of fetching them again. The Cache-Control header controls this, for example Cache-Control: public, max-age=31536000, immutable works well for fingerprinted JavaScript and CSS files, since their names change when their content changes. For API data, use Cache-Control: no-cache or a short max-age, and use ETag or Last-Modified so the server can answer 304 Not Modified when nothing changed.

## 22: What is a CDN, and what does it do for a front-end app?

A content delivery network (CDN) is a group of servers spread across many regions. It stores copies of your static files and sometimes cached responses, so users download them from a server near them. This cuts latency and takes load off your origin server. Most static assets, such as images, fonts and bundles, should be served through a CDN, and HTML pages can be cached there too when they are not personalized.

## 23: What is the difference between polling, long polling, Server-Sent Events and WebSockets?

Polling asks the server for updates on a timer, which is simple but wastes requests. Long polling holds a request open until the server has news, then the client asks again. Server-Sent Events (SSE) keep one HTTP connection open, and the server pushes text messages to the browser, which works well for one-way feeds like notifications. WebSockets open a two-way connection, which suits chat and games. Choose the simplest one that meets the latency and direction needs.

## 24: What are the basic accessibility rules for interactive components?

Use native HTML elements first, such as button, a and input, because they come with keyboard support and roles. Every control must be reachable and usable with a keyboard, and focus must be visible. Give each form field a label. Use alt text for meaningful images and an empty alt for decorative ones. Keep color contrast high enough to read, and do not use color as the only way to show meaning.

## 25: What is the difference between cookies, localStorage and sessionStorage?

Cookies are sent to the server with every matching request, so they suit session identifiers. They can be marked HttpOnly so JavaScript cannot read them, and Secure and SameSite to limit exposure. localStorage keeps a string value per origin until it is cleared, and it is not sent to the server, so it suits user preferences. sessionStorage works like localStorage but only lasts for one tab's session. Do not store secrets or long-lived tokens in localStorage, since any script on the page can read them.

## 26: What is XSS, and how do you prevent it in a front-end app?

Cross-site scripting (XSS) happens when an attacker gets the app to run their script in another user's browser, usually by inserting untrusted data into the page. Prevent it by letting the framework escape values by default, and avoiding raw HTML insertion. When you must render HTML from users, sanitize it with a library such as DOMPurify. Avoid innerHTML with unsanitized input.

```js
import DOMPurify from "dompurify";

// Unsafe: the script in the comment would run
// element.innerHTML = userComment;

// Safer: strip scripts and dangerous attributes first
element.innerHTML = DOMPurify.sanitize(userComment);

// Safest for plain text: let the browser treat it as text
element.textContent = userComment;
```

## 27: What is a Content Security Policy?

A Content Security Policy (CSP) is an HTTP response header that tells the browser which sources are allowed for scripts, styles, images and other resources. For example, Content-Security-Policy: default-src 'self'; script-src 'self' blocks inline scripts and scripts from other domains. A strict CSP limits the damage of an XSS bug, since the browser refuses to run injected code. Start with a report-only policy so you can find breakage before you enforce it.

## 28: What is CSRF, and how do browser defaults help?

Cross-site request forgery (CSRF) tricks a logged-in user's browser into sending a request to your site from another site. Cookies are attached automatically, so the request looks real. The SameSite cookie attribute helps: SameSite=Lax stops most cross-site POST requests from sending the cookie, and SameSite=Strict stops more. Add a CSRF token or check the Origin header for state-changing requests when the cookie is needed for cross-site cases.

## 29: Which metrics matter most for front-end performance?

Google's Core Web Vitals are the common starting point. Largest Contentful Paint (LCP) measures how fast the main content appears, and a good value is 2.5 seconds or less. Interaction to Next Paint (INP) measures how quickly the page responds to user input, with a good value of 200 milliseconds or less. Cumulative Layout Shift (CLS) measures unexpected movement of content, with a good value of 0.1 or less. Track these for real users, not just in a lab test.

## 30: What is code splitting, and how do you do it?

Code splitting breaks a large bundle into smaller files that load when needed. Dynamic import() creates a split point, and the bundler (such as Vite, webpack or esbuild) puts the imported module in its own chunk. Route-based splitting is the most common approach, since users rarely need every page at once.

```js
// The chart library loads only when the user opens the report page
button.addEventListener("click", async () => {
  const { renderChart } = await import("./chart.js");
  renderChart(data);
});
```

## 31: How do you lazy load images?

Use the native loading="lazy" attribute on images below the fold, and give every image width and height attributes so the browser reserves space and avoids layout shift. Keep the first image that appears above the fold eager, and mark it with fetchpriority="high" when it is the largest visual element.

```html
<img
  src="/photos/hero.avif"
  width="1200"
  height="630"
  fetchpriority="high"
  alt="Team photo"
/>
<img
  src="/photos/gallery-4.avif"
  width="600"
  height="400"
  loading="lazy"
  alt="Office kitchen"
/>
```

## 32: How do you handle internationalization for text in an app?

Move every user-facing string out of components and into message catalogs keyed by ID, such as one JSON file per locale. Load only the catalog for the user's locale. Use a library or a small helper to look up messages and fill in placeholders. Never build sentences by joining strings in code, since word order changes between languages. Keep the keys stable, and add a check in CI that fails when a key is missing in a locale.

## 33: How do you format numbers, dates and lists for different locales?

Use the built-in Intl APIs instead of writing your own formatting. Intl.NumberFormat handles currency and digits, Intl.DateTimeFormat handles dates and times, and Intl.ListFormat joins items with the right words and punctuation. Pass the user's locale and the options you need. Keep time zones explicit when you show times to users.

```js
const price = new Intl.NumberFormat("de-DE", {
  style: "currency",
  currency: "EUR",
}).format(1234.5);
// "1.234,50 €"

const date = new Intl.DateTimeFormat("en-GB", {
  dateStyle: "long",
  timeZone: "UTC",
}).format(new Date(0));
// "1 January 1970"

const list = new Intl.ListFormat("en", {
  style: "long",
  type: "conjunction",
}).format(["tea", "coffee", "juice"]);
// "tea, coffee, and juice"
```

## 34: How do pluralization rules work across languages?

English has two plural forms, one and other, but many languages have more. Russian and Polish use different forms for 1, 2 to 4, and 5 and up. Arabic has six forms. Intl.PluralRules tells you which category a number falls into, and your message catalog should provide one message for each category the locale needs.

```js
const rules = new Intl.PluralRules("ru");
const forms = {
  one: "{n} файл",
  few: "{n} файла",
  many: "{n} файлов",
  other: "{n} файла",
};

function formatCount(n) {
  const category = rules.select(n);
  return forms[category].replace("{n}", n);
}

formatCount(21); // "21 файл"
formatCount(3); // "3 файла"
formatCount(11); // "11 файлов"
```

## 35: What is a service worker?

A service worker is a script that runs in the background, separate from the page, and it can intercept network requests from your app. It lets you cache files, serve them when the network is down, and receive push messages. It must be served over HTTPS (or localhost during development), and it runs in its own lifecycle with install, activate and fetch events. Register it from your page with navigator.serviceWorker.register('/sw.js').

## 36: What is an offline-first app?

An offline-first app treats the local copy of data as the main source, and syncs with the server when a connection is available. The user can read and make changes without waiting for the network. Local data lives in IndexedDB or Cache Storage, changes go into a queue, and a sync step sends them later. This design makes the app fast and resilient, but it needs a plan for conflicts when two users or devices change the same data.

## 37: What is the difference between a single-page app and a multi-page app?

A multi-page app (MPA) loads a new HTML document for each page, so the browser handles navigation and the server renders each page. A single-page app (SPA) loads one HTML shell, and JavaScript updates the view as the user moves through the app. SPAs feel fast after the first load and suit app-like tools. MPAs are simpler for content sites, are easier to make SEO-friendly, and often start faster on slow devices. Many modern apps mix both.

## 38: What is a design system, and what goes into one?

A design system is a shared set of rules and components that teams use to build consistent interfaces. It usually includes design tokens (colors, spacing, type), a component library with documented props and states, usage guidelines, accessibility rules and a process for changes. The design system helps teams move faster, and it keeps the product consistent across many pages and products.

## 39: What are design tokens?

Design tokens are named values for design decisions, such as color.brand.primary, space.4 or font.size.body. Designers and developers share them, and tools convert them into CSS custom properties, JavaScript objects or native code. When a brand color changes, you update the token once and every component that uses it updates too.

```css
:root {
  --color-brand-primary: #1d4ed8;
  --space-4: 1rem;
  --font-size-body: 1rem;
}

.button {
  background: var(--color-brand-primary);
  padding: var(--space-4);
}
```

## 40: What is an error boundary, and where do you place one?

An error boundary is a component that catches errors thrown while rendering its child components, and it shows a fallback UI instead of a blank screen. In React, you create one with a class component that implements componentDidCatch or getDerivedStateFromError, or use a library that provides one. Place boundaries around independent parts of the page, such as a sidebar or a comments section, so one broken widget does not take down the whole app.

## 41: How do you choose a state management approach?

Start with the simplest option. Keep state local to a component when only that component uses it. Use the framework's context or a signal-based store for shared UI state, such as the theme or the current user. Use a data-fetching library, such as TanStack Query, for server data, because it handles caching, retries and refetching. Reach for a larger store only when many parts of the app need the same complex state and the simpler options become hard to manage.

## 42: What is data normalization in a client store?

Normalization stores each entity once, keyed by its ID, and keeps relationships as IDs instead of nested copies. A comment list and a user profile can both point to the same user record. When the user's name changes, every view that reads that record updates. Normalized data avoids duplicate copies that drift apart, and it makes updates cheaper to write.

```js
// Normalized: each entity is stored once
const state = {
  users: { 7: { id: 7, name: "Ana" } },
  posts: { 1: { id: 1, authorId: 7, title: "Hello" } },
  postIds: [1],
};
```

## 43: How do you handle feature flags in a front-end app?

A feature flag is a switch that turns a feature on or off without a new deploy. Fetch the flags for the current user from a flag service or a config endpoint, and check them in one place rather than in many components. Keep the default off for unknown flags, and avoid flag checks that cause layout shifts by loading the flags before the first render, or by rendering a stable placeholder. Remove flags once the feature is fully launched.

## 44: When do you use a skeleton screen instead of a spinner?

Use a skeleton screen when the layout of the content is known, such as a list of cards, because it shows the shape of what is coming and reduces the feeling of waiting. Use a spinner for a short, unknown wait, such as a button that submits a form. Skeletons should not flash for very fast responses, so add a short delay before showing them. Keep them accessible by using aria-busy on the region and announcing the loaded content.

## 45: What is a virtual list, and when do you need one?

A virtual list renders only the rows that are visible on screen, plus a small buffer, and it uses padding or absolute positioning to keep the scroll height correct. You need one when a list has thousands of rows, since rendering all of them makes the DOM large and slows the page. For short lists, a normal list is simpler and works fine.

## 46: What is progressive enhancement?

Progressive enhancement starts with a page that works using only HTML and then adds CSS and JavaScript for a better experience. A form should still submit when JavaScript fails to load, and a link should still navigate. This approach makes the app more robust on slow networks, old devices and failed script loads, and it often improves accessibility as a side effect.

## 47: What is retry with exponential backoff?

When a request fails with a temporary error, such as a 503 or a network timeout, the client retries after a delay that doubles each time, such as 1 second, 2 seconds and 4 seconds. Add a random jitter so many clients do not retry at the same moment. Only retry safe or idempotent requests, and stop after a fixed number of attempts.

```js
async function fetchWithRetry(url, options = {}, maxAttempts = 4) {
  for (let attempt = 1; ; attempt++) {
    try {
      const res = await fetch(url, options);
      if (res.status < 500 || attempt === maxAttempts) return res;
    } catch (err) {
      if (attempt === maxAttempts) throw err;
    }
    const base = 2 ** (attempt - 1) * 1000;
    await new Promise((resolve) =>
      setTimeout(resolve, base + Math.random() * 500),
    );
  }
}
```

## 48: How do you test a front-end system?

Use the testing pyramid. Write many unit tests for pure functions and small logic, a good number of component tests that render a component and check its behavior, and fewer end-to-end tests with a tool such as Playwright that run the full app in a browser. Add visual regression tests for design-heavy screens, and accessibility checks with axe. Mock the network at the boundary with a tool such as Mock Service Worker so tests stay fast and stable.

## 49: What is observability on the front end?

Observability means knowing what happens in real users' browsers. Real user monitoring (RUM) collects Core Web Vitals and timing data from actual sessions. Error tracking captures uncaught errors and unhandled promise rejections, with stack traces. Upload source maps to your error tool, not to the public site, so you can read stack traces without exposing your source. Add logs for key user actions, and sample them when the volume is high.

## 50: What mistakes do candidates often make in front-end system design interviews?

Common mistakes include jumping into code or drawing boxes before asking any questions, ignoring loading and error states, forgetting accessibility and performance, and designing for a scale the product does not need. Another mistake is talking only about the happy path. Candidates also tend to name many technologies without explaining why they fit. Interviewers respond well to a clear plan, a stated assumption that you can revise, and a discussion of trade-offs.

# Moderate Questions (51-100)

## 51: How would you walk through the RADIO steps for a news feed?

Start with requirements: a logged-in user sees posts from people they follow, the feed loads in pages, new posts can appear, and posts include text, images and reactions. Then draw the architecture: a feed page, a list container, post cards, a composer and a notification badge, with a data layer that fetches pages. Define the data model for a post and a feed page, then the API, which is a cursor-based GET request. Finish with optimizations: image sizes, virtual rendering, caching and accessibility of the list.

## 52: How would you model the data for a news feed on the client?

Store posts in a normalized map keyed by ID, and keep the feed as an ordered array of IDs. Each page of results adds IDs to the array and the post objects to the map. Keep the cursor for the next page separately, along with a flag for whether more pages exist. This layout makes it cheap to update a single post, such as a like count, without touching the list.

```js
const feed = {
  postsById: {
    p1: {
      id: "p1",
      authorId: "u9",
      text: "Hi",
      likes: 3,
      imageUrl: "/i/1.avif",
    },
  },
  orderedIds: ["p1"],
  nextCursor: "c_abc",
  hasMore: true,
};
```

## 53: How do you implement infinite scroll correctly?

Place a sentinel element at the bottom of the list and watch it with an IntersectionObserver. When the sentinel is near the viewport, request the next page, and guard the request so you do not send duplicates while one is already in flight. Stop observing when the server says there are no more pages. Handle errors by showing a retry button at the bottom rather than failing silently.

```js
const sentinel = document.querySelector("#feed-sentinel");
let loading = false;

const observer = new IntersectionObserver(
  async (entries) => {
    if (!entries[0].isIntersecting || loading || !feed.hasMore) return;
    loading = true;
    try {
      await loadNextPage(); // appends items and updates the cursor
    } finally {
      loading = false;
    }
  },
  { rootMargin: "400px" },
);

observer.observe(sentinel);
```

## 54: How do you keep the scroll position when the user comes back to a feed?

Save the scroll position and the loaded IDs when the user leaves the feed, for example in history state or in an in-memory store. When the user returns, restore the loaded items first, then set the scroll position after the layout is ready. If the data is stale, show the saved content and refresh in the background. Without this, the user loses their place every time they open a post and press back.

## 55: How do you virtualize a long feed so the DOM stays small?

Measure the viewport height and the known or estimated height of each item, compute which items are visible from the scroll offset, and render only those items plus a small overscan. Use a spacer element or padding so the scrollbar stays accurate. Libraries such as TanStack Virtual handle the math. Images in virtualized items need reserved space, so the layout does not jump when they load.

## 56: How do you handle new posts that arrive while the user is reading the feed?

Do not insert new posts at the top while the user reads, because the content jumps under their cursor. Instead, count the new items and show a button such as "Show 5 new posts." When the user clicks it, prepend the items and keep the view stable. If the user is already at the top, you can insert them right away. Announce the new count to screen readers using a polite live region.

## 57: How do you design an autocomplete component?

Treat it as a combination of input handling, a debounced request, a results list and keyboard navigation. Debounce the input by about 200 to 300 milliseconds, and skip requests for empty or very short text. Show a loading state, an empty state and an error state for the list. When the user selects an item, set the input value, close the list and move focus back to the input. Support cancellation, caching and accessibility, which the next questions cover.

## 58: How do you stop an old autocomplete response from overwriting a newer one?

Cancel the previous request with AbortController when the input changes. Each request gets its own controller, and the code ignores errors that come from aborting. This keeps the network from doing unneeded work, and it also avoids showing results for text the user has already changed.

```js
let controller;

async function search(query) {
  controller?.abort();
  controller = new AbortController();
  try {
    const res = await fetch(`/api/suggest?q=${encodeURIComponent(query)}`, {
      signal: controller.signal,
    });
    return await res.json();
  } catch (err) {
    if (err.name === "AbortError") return null; // a newer query replaced this one
    throw err;
  }
}
```

## 59: How do you make an autocomplete accessible?

Use the ARIA combobox pattern. The input has role="combobox", aria-expanded to show whether the list is open, aria-controls pointing to the list, and aria-activedescendant to name the highlighted option. The list uses role="listbox" with role="option" items. Arrow keys move the highlight, Enter selects, and Escape closes the list. Announce the number of results with a live region, so screen reader users know the suggestions changed.

## 60: How do you cache autocomplete results?

Keep a small in-memory map from query text to results, and check it before making a request. Limit its size with a simple least-recently-used policy, since a user can type many queries in one session. Use a short time-to-live for results that change often. If the user types "rea" and then "react," you can also filter the cached "rea" results on the client while the new request runs, which makes the list feel instant.

## 61: How do you build an image carousel that works without much JavaScript?

Use a horizontal flex container with overflow-x: auto and scroll-snap-type, and give each slide scroll-snap-align: start. The browser handles touch, trackpad and keyboard scrolling, and the snap points keep one slide aligned. JavaScript then adds previous and next buttons that call scrollBy or scrollIntoView, which is a better base than moving a track with transforms.

```css
.carousel {
  display: flex;
  overflow-x: auto;
  scroll-snap-type: x mandatory;
  gap: 1rem;
}

.carousel > figure {
  flex: 0 0 100%;
  scroll-snap-align: start;
}
```

## 62: How do you make a carousel accessible?

Make the slides regions with role="group" and an aria-roledescription of "slide" and a label such as "2 of 5." Use real buttons for previous and next, with accessible names. Do not auto-advance, or if you do, provide a pause button and respect the prefers-reduced-motion setting. Keep all slides in the tab order only when they are visible, and do not hide the content of the current slide from assistive technology.

## 63: How do you preload the next image in a carousel?

Load the current and the next one or two images with normal requests, and set loading="lazy" on the rest. When the user moves to a slide, create an Image object for the one after that, which starts the download before the user reaches it. Give every image width and height so the carousel does not shift as images load.

```js
function preload(url) {
  const img = new Image();
  img.src = url;
}

function onSlideChange(index, urls) {
  if (urls[index + 2]) preload(urls[index + 2]);
}
```

## 64: How do you design the message list in a chat app?

Store messages in order by a server-assigned sequence or timestamp, and give each message a stable ID. Messages you send before the server confirms them need a client-generated ID, so you can match the server's reply to the local copy. Group messages by sender and time for display. Load older messages with cursor pagination when the user scrolls up, and keep the scroll anchored to the message the user was reading.

## 65: How do you handle reconnects in a chat app over WebSocket?

Connections drop often on mobile networks, so the client must reconnect with exponential backoff and jitter. After reconnecting, ask the server for everything since the last sequence number the client saw, so no message is missed. Show a small "reconnecting" banner, and disable sending only if the send would be lost. Avoid reconnecting while the device is offline by listening to the online and offline events.

## 66: How do you send messages optimistically and then reconcile with the server?

When the user presses send, add the message to the list at once with a temporary client ID and a pending status. Send it over the socket or HTTP with that ID. When the server acknowledges it, replace the temporary entry with the server copy that has the final ID and timestamp. If the send fails, mark the message as failed and offer a retry. The server must treat repeated sends with the same client ID as one message, so retries do not create duplicates.

## 67: How do you design the state of a multi-step checkout?

Model the checkout as a small state machine with steps such as cart, shipping, payment, review and confirmed. Store the cart and form data in one place, and save the draft to storage after each step, so a reload does not lose the user's work. Move forward only when the current step is valid, and let users go back to edit earlier steps without losing data. Keep payment details out of your own storage, and let the payment provider's hosted fields handle them.

## 68: Why do checkout submissions need idempotency keys?

A user who double-clicks the pay button or loses a connection can send the same order twice. An idempotency key is a unique value the client creates once per purchase attempt and sends with each retry. The server stores the result for that key and returns the same response for repeated requests, so the customer is charged only once. Generate the key with crypto.randomUUID() and keep it until the order is confirmed.

```js
const idempotencyKey = crypto.randomUUID();

async function placeOrder(order) {
  const res = await fetch("/api/orders", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "Idempotency-Key": idempotencyKey,
    },
    body: JSON.stringify(order),
  });
  return res.json();
}
```

## 69: Where should validation live in a checkout form?

Validate on the client for fast feedback, such as a missing postal code or an invalid card number format. Always validate again on the server, because the client can be changed and other clients can call the API directly. Show server errors next to the matching field, and do not reveal internal details. Validate on blur or on submit rather than on every keystroke for fields like email, so users are not interrupted while typing.

## 70: How do you handle price changes during checkout?

Prices and stock can change between the cart page and the payment step. The server is the source of truth, so when the user places the order, the server recalculates totals and compares them with the amount the user saw. If the total changed, the server returns a clear conflict response, and the client shows the new price and asks the user to confirm before continuing. Never trust a total sent from the browser.

## 71: How does adaptive bitrate streaming work in a video player?

Adaptive bitrate streaming splits a video into short segments encoded at several quality levels. The player downloads a manifest that lists the levels, measures the download speed and buffer level, and picks the next segment's quality to match. HLS (HTTP Live Streaming) and MPEG-DASH are the two main formats. The result is smooth playback when the network changes, with few stalls. Native HLS works in Safari, and most other browsers use a library such as hls.js.

## 72: How does a web video player use Media Source Extensions?

Media Source Extensions (MSE) let JavaScript feed video and audio data into an HTML video element. You create a MediaSource, attach it to the video with URL.createObjectURL, add a SourceBuffer with a MIME codec string, and append segments as the player fetches them. The player controls buffering and quality, which is what libraries like hls.js and dash.js do. Native playback with a single file source does not need MSE.

```js
const video = document.querySelector("video");
const mediaSource = new MediaSource();
video.src = URL.createObjectURL(mediaSource);

mediaSource.addEventListener("sourceopen", async () => {
  const buffer = mediaSource.addSourceBuffer(
    'video/mp4; codecs="avc1.42E01E, mp4a.40.2"',
  );
  const data = await (await fetch("/video/segment-1.m4s")).arrayBuffer();
  buffer.addEventListener("updateend", () => mediaSource.endOfStream(), {
    once: true,
  });
  buffer.appendBuffer(data);
});
```

## 73: Which video player events and state should you track?

Track the states the player moves through, such as loading, playing, paused, buffering, ended and error. Listen to media events on the video element, such as playing, waiting, stalled, canplay, timeupdate and error. Send analytics for start, quarter, half and complete milestones, and for buffering time and the quality level chosen. These numbers show whether users see stalls, and they guide decisions about encoding and CDN setup.

## 74: How do you build theming for a component library with CSS custom properties?

Define the base tokens on :root, and let components read them with var(). A theme is a set of overrides applied to a parent element or a data attribute, such as [data-theme="dark"]. This works at runtime without a rebuild, and it lets one component serve many themes. Keep component-level variables for the parts a consumer might change, and keep the number of them small.

```css
:root {
  --surface: #ffffff;
  --text: #111827;
}

[data-theme="dark"] {
  --surface: #111827;
  --text: #f9fafb;
}

.card {
  background: var(--surface);
  color: var(--text);
}
```

## 75: How do you version and release a component library?

Use semantic versioning: a major version for breaking changes, such as a renamed prop, a minor version for new components or props, and a patch version for fixes. Write a changelog and a migration guide for each major release. Publish from CI with a tool such as Changesets, which records each change and builds the version bump and notes. Keep old major versions patched for a fixed period, so teams can upgrade on their own schedule.

## 76: What are headless components, and why use them?

A headless component handles behavior, state and accessibility, such as a dropdown's open state, keyboard handling and ARIA attributes, but it renders no markup or styles. The consumer supplies the look. This lets a library support many designs without forking its logic. Libraries such as Radix UI and React Aria follow this model.

## 77: How do you keep a component library tree-shakeable?

Export each component from its own module, and use named exports rather than one default object that holds everything. Mark the package as side-effect free in package.json with "sideEffects": false, or list the files that do have side effects, such as global CSS. Avoid importing a whole utility library in one file when you only need one function. Ship ES modules, and check the bundle size of a sample app after each release.

## 78: When do you use a data fetching library instead of hand-written fetch calls?

Hand-written fetch works for a small app with a few requests. A data fetching library, such as TanStack Query or SWR, handles caching, deduplication of identical requests, background refetching, retries, loading and error states, and pagination helpers. Once several screens share the same server data, these features save a lot of code and bugs. The library still uses fetch under the hood, so you keep control of the request.

## 79: What does stale-while-revalidate mean for client data?

Stale-while-revalidate returns the cached data right away, marked as possibly out of date, and fetches fresh data in the background. When the new data arrives, the UI updates. Users see content instantly, and the data becomes current without a manual refresh. The HTTP Cache-Control directive with the same name works the same way at the browser and CDN level.

## 80: How do you update the cache after a mutation?

After a create, update or delete, either invalidate the affected queries so they refetch, or write the new data into the cache directly. Direct writes feel faster but need careful code, while invalidation is simpler and always correct. For a list, invalidating the list query is usually enough. For a single item, update that item in the cache so the detail page changes at once.

```js
// TanStack Query v5: refetch every list that starts with 'todos'
await queryClient.invalidateQueries({ queryKey: ["todos"] });

// Or update one item in the cache right away
queryClient.setQueryData(["todos", todo.id], updatedTodo);
```

## 81: How do you design a file upload that can resume after a failure?

Split the file into fixed-size chunks, such as 5 MB each. Upload each chunk separately and track which chunks the server has confirmed. Ask the server for the list of received chunks before resuming, so an upload that fails halfway continues from the last good chunk. Store the upload ID in localStorage so a page reload can resume the same upload. Verify the final file with a checksum on the server.

## 82: How do you upload a file straight to cloud storage from the browser?

Ask your backend for a presigned URL, which lets the browser write to one object for a short time without your credentials. The browser then sends a PUT request with the file as the body. The backend never handles the file bytes, which saves bandwidth and time. Set the content type to match what the URL was signed for, and show progress with a fetch or XMLHttpRequest upload progress event.

```js
async function uploadToStorage(file, presignedUrl) {
  const res = await fetch(presignedUrl, {
    method: "PUT",
    headers: { "Content-Type": file.type },
    body: file,
  });
  if (!res.ok) throw new Error(`Upload failed with status ${res.status}`);
}
```

## 83: How do you build a drag-and-drop list that works with a keyboard?

Use native HTML drag events for mouse and touch if you need them, but do not depend on drag alone. Give each item a focusable handle, and let the user press Space to pick up the item, the arrow keys to move it, and Space or Enter to drop it. Announce each move with a live region, such as "Moved to position 3 of 8." Update the order in state, and send the change to the server once the user drops the item.

## 84: How do you design a search results page with state in the URL?

Put the query, filters, sort order and page in the URL, such as /search?q=shoes&color=red&page=2. The page reads these values on load and updates them when the user changes a filter. This makes results shareable, lets the back button work, and lets the page restore its state after a reload. Use replaceState for small changes like typing, and pushState for filter changes the user might want to undo.

## 85: What are micro frontends, and what are the trade-offs?

Micro frontends split a large web app into pieces that teams build and deploy on their own, and the pieces combine at runtime or build time. Each team can pick its own release schedule and stack to a degree. The costs are duplicated libraries, a harder shared design, and more work for routing, shared state and testing. Use them when many teams need independent releases, not as a default for a small team.

## 86: What is Module Federation?

Module Federation is a webpack and Rspack feature (and a related approach in Vite plugins) where one build exposes modules, and another build loads them at runtime. A host app can load a header or a checkout widget from a remote app without rebuilding. Shared libraries, such as React, are declared as singletons so the page loads them once. It enables micro frontend setups, but version mismatches must be managed carefully.

## 87: What is a hydration mismatch, and how do you avoid it?

A hydration mismatch happens when the HTML the server sent differs from what the client renders during hydration. Common causes are reading the current time or a random number during render, using browser-only values such as window or localStorage in the first render, and rendering different content for different locales or time zones. Fix it by making the first client render match the server output, and move browser-only work into an effect that runs after mount.

## 88: What is streaming server-side rendering?

Streaming SSR sends the HTML in chunks as each part is ready, rather than waiting for the whole page. The shell with the header and layout reaches the browser first, and slow parts, such as a recommendations panel, arrive later with a placeholder replaced in place. Users see content sooner, and a slow data source no longer blocks the whole page. React 18 and later support this with renderToPipeableStream and Suspense boundaries.

## 89: What are React Server Components, and what problem do they solve?

React Server Components run on the server and send their rendered output to the client, without shipping their code or their dependencies to the browser. A component that reads from a database and formats data can stay on the server, and only interactive parts are sent as client components. This cuts the JavaScript the user must download and lets data access sit next to the component. Client components are marked with a "use client" directive at the top of the file.

## 90: What is edge rendering, and when do you use it?

Edge rendering runs your server code in data centers close to the user, using platforms such as Cloudflare Workers, Vercel Edge or Deno Deploy. It cuts latency for personalized pages that are too dynamic to cache, such as a page that varies by country or a logged-in header. Edge runtimes have limits, such as no full Node.js API and short execution times, so heavy database work often stays in a central region.

## 91: How do you store auth tokens safely in a single-page app?

Avoid storing long-lived access tokens in localStorage, since any injected script can read them. The safer pattern is a backend-for-frontend that holds the tokens and sets an HttpOnly, Secure, SameSite cookie for the browser. The SPA then calls its own backend, and the backend forwards requests with the token. Keep access tokens short-lived, and rotate refresh tokens on the server.

## 92: How do you design an offline sync queue for form submissions?

When the user submits while offline, save the request in IndexedDB as a pending item with a client-generated ID, a timestamp and the payload. A queue worker replays the items in order when the connection returns. Each item uses an idempotency key, so a retry after a timeout does not create duplicates. Show the pending status to the user, and let them edit or cancel an item before it sends.

## 93: How do cache-first, network-first and stale-while-revalidate differ in a service worker?

Cache-first checks the cache and uses the network only on a miss, which suits static, fingerprinted assets. Network-first tries the network and falls back to the cache when it fails, which suits pages where fresh content matters. Stale-while-revalidate returns the cached copy and updates the cache in the background, which suits content that can be a little old. Pick one per route, not one for the whole site.

```js
// sw.js
self.addEventListener("fetch", (event) => {
  const { request } = event;
  if (request.destination === "style" || request.destination === "script") {
    event.respondWith(
      caches.match(request).then((cached) => cached || fetch(request)),
    );
  }
});
```

## 94: How do you move heavy computation off the main thread?

Use a Web Worker. Create it with new Worker(url, { type: 'module' }), send data with postMessage, and listen for the reply with onmessage. The worker runs in its own thread, so the UI stays responsive while it works. Transferable objects, such as ArrayBuffer, move without copying. Workers cannot touch the DOM, so send back only the results you need to render.

```js
// main.js
const worker = new Worker(new URL("./sort-worker.js", import.meta.url), {
  type: "module",
});
worker.postMessage(bigArray);
worker.onmessage = (event) => renderTable(event.data);

// sort-worker.js
self.onmessage = (event) => {
  const sorted = event.data.toSorted((a, b) => a.price - b.price);
  self.postMessage(sorted);
};
```

## 95: How do you prefetch and preconnect resources?

Use resource hints in the HTML head. preconnect opens the connection (DNS, TCP and TLS) to an origin you will need soon, such as a font or API host. dns-prefetch does only the DNS part. prefetch downloads a resource for a likely next page, and preload fetches a resource needed for the current page, such as the hero image or a key font. Use these sparingly, since each one uses bandwidth.

```html
<link rel="preconnect" href="https://api.example.com" />
<link
  rel="preload"
  href="/fonts/inter.woff2"
  as="font"
  type="font/woff2"
  crossorigin
/>
<link rel="prefetch" href="/checkout" />
```

## 96: How do you show live updates on a dashboard without flooding the UI?

Batch incoming updates and apply them on a timer or on the next animation frame, rather than re-rendering on every message. Keep a buffer of the latest value per metric, and drop intermediate values that the user will never see. Use a throttle for charts that redraw, and only update the parts of the screen that changed. This keeps the main thread free and the numbers readable.

## 97: How do you keep a notification count in sync across browser tabs?

Use BroadcastChannel to send messages between tabs of the same origin. When one tab marks notifications as read, it posts a message, and the other tabs update their counts. For shared data, the storage event on window also fires in other tabs when localStorage changes. Keep the message small, and treat the server as the source of truth when tabs disagree.

```js
const channel = new BroadcastChannel("notifications");

function markAllRead() {
  unreadCount = 0;
  render();
  channel.postMessage({ type: "read-all" });
}

channel.onmessage = (event) => {
  if (event.data.type === "read-all") {
    unreadCount = 0;
    render();
  }
};
```

## 98: How do you sync state between tabs in a larger app?

Pick one tab as the owner of the connection, such as a shared worker or a leader tab elected with the Web Locks API, and let the other tabs listen for its messages. Share the data through BroadcastChannel, and store the latest snapshot in IndexedDB so a new tab starts with current data. Avoid having every tab open its own socket, since that multiplies server load and can hit connection limits.

## 99: How do you handle network failures consistently across a large app?

Put the network logic in one client module that wraps fetch. It should add auth headers, parse errors into one shape, retry safe requests with backoff, and report failures to monitoring. Components then show one of a small set of error messages, and the user can retry from the same place. Consistent handling keeps the UI predictable and makes bugs easier to find.

## 100: What are the trade-offs of a monorepo for front-end teams?

A monorepo keeps shared components, tooling and types in one place, which makes atomic changes across apps easy and helps keep versions aligned. The costs are slower CI unless you use build caching and affected-only tasks, larger clones, and a need for clear ownership so one team's change does not break another. Tools such as pnpm workspaces, Turborepo and Nx handle much of this. Choose a monorepo when apps share code often, and keep the boundaries between them explicit.

# Advanced Questions (101-150)

## 101: How would you design a Google Docs-style collaborative editor at a high level?

Start with requirements: many users edit one document at once, changes show up within a second, edits are never lost, and the document works offline for short periods. The client holds a local document model and applies edits immediately. Edits go to a sync service that orders them and fans them out to other clients. The server stores the document as a log of operations plus periodic snapshots. Cursor and presence data travel on a separate, lossy channel. Conflict resolution uses either operational transformation or CRDTs.

## 102: What is operational transformation, and how does it work?

Operational transformation (OT) adjusts an operation so it can be applied after other concurrent operations and still give the same result for everyone. If one user inserts "A" at position 2 and another deletes the character at position 1, the server or client transforms the insert to position 1 before applying it. Google Docs and many older editors use OT with a central server that orders the operations. It is correct when the transform functions handle every pair of operation types, which makes it hard to get right.

## 103: What are CRDTs, and how do they differ from OT?

A conflict-free replicated data type (CRDT) is a data structure designed so that replicas converge to the same state when they receive the same set of updates, in any order. Each character or item gets a unique, ordered ID, so inserts never need a central transform step. CRDTs work well for peer-to-peer and offline-first apps, and libraries such as Yjs and Automerge implement them. The trade-off is more metadata per character and garbage collection for deleted items.

## 104: How do you model a rich text document?

Store the document as a tree of nodes with types, attributes and children, not as an HTML string or a raw contentEditable DOM. Each text node carries marks such as bold or link. The model is the source of truth, and the view renders it, so you can validate the structure and transform it safely. Editors such as ProseMirror, Tiptap and Lexical use this approach, and it makes undo, export and collaboration much easier.

```js
const doc = {
  type: "doc",
  content: [
    {
      type: "paragraph",
      content: [
        { type: "text", text: "Hello " },
        { type: "text", text: "world", marks: [{ type: "bold" }] },
      ],
    },
  ],
};
```

## 105: Why is contentEditable hard to get right?

The browser decides how contentEditable changes the DOM, and each browser does it differently. Typing, pasting, spell check, input methods for Asian languages, and selection behavior all produce different DOM changes. If your app reads the DOM to learn what changed, it can lose text or break formatting. Mature editors listen to input events, compute the change against their own model, and then control the DOM rendering themselves.

## 106: How do you implement undo and redo in a collaborative editor?

Undo should only reverse your own changes, not other people's edits. Track the operations you made, and generate inverse operations that are transformed against the changes that came after them. A simple approach groups rapid keystrokes into one undo step using a time window. Many collaborative libraries provide an UndoManager that tracks only local origin, which is the easiest starting point.

## 107: How do you show other users' cursors and selections?

Store each user's selection as positions relative to the document model, not as pixel offsets, since the text moves when others edit. Send presence updates through a separate channel with a short time to live, so stale cursors disappear when a user leaves. Render each remote cursor as an absolutely positioned overlay, and throttle the updates so a fast typist does not flood the network. Assign each user a color and show a name label.

## 108: How do you design the rendering loop for a canvas or whiteboard app?

Keep the scene as data, such as an array of shapes with positions and styles, and separate it from drawing. Schedule drawing with requestAnimationFrame, and redraw only when the scene changes or the viewport moves. For large scenes, draw in layers, cache static layers on an offscreen canvas, and use spatial indexes to skip shapes outside the viewport. Pointer events update the data, and the next frame draws the result.

```js
let dirty = true;

function markDirty() {
  dirty = true;
  requestAnimationFrame(frame);
}

function frame() {
  if (!dirty) return;
  dirty = false;
  ctx.clearRect(0, 0, canvas.width, canvas.height);
  for (const shape of visibleShapes()) drawShape(ctx, shape);
}
```

## 109: How do you keep the interaction latency (INP) low in a complex UI?

Find the slow event handlers with the Performance panel or the web-vitals library's attribution data. Keep work inside a handler small, and move expensive work after the next paint. Avoid large synchronous re-renders when a user types, by keeping the input state local and deferring the heavy list update with a transition or a debounced value. Reduce the number of DOM nodes and the cost of style recalculation, since each interaction must finish its paint quickly.

## 110: How does the scheduler help keep the main thread responsive?

Long tasks, which run more than 50 milliseconds, block input and make the page feel slow. The scheduler.yield() method, available in recent Chromium-based browsers, lets a long task give control back to the browser so it can handle input, then continue. Where it is not supported, a common fallback is a promise based on setTimeout. Break work into chunks, and check the time spent in each chunk, so the loop yields regularly.

```js
async function processItems(items, handle) {
  let last = performance.now();
  for (const item of items) {
    handle(item);
    if (performance.now() - last > 50) {
      await (globalThis.scheduler?.yield?.() ??
        new Promise((r) => setTimeout(r, 0)));
      last = performance.now();
    }
  }
}
```

## 111: How do you find and fix memory leaks in a single-page app?

Common causes are event listeners and timers that are never removed, subscriptions that stay open after a component unmounts, and caches that grow without limit. Take heap snapshots in Chrome DevTools before and after an action that should release memory, then compare the retained objects. Use AbortController to remove listeners in one call, clear intervals on teardown, and bound your caches with a size limit or a time to live.

```js
const controller = new AbortController();

window.addEventListener("resize", onResize, { signal: controller.signal });
document.addEventListener("keydown", onKey, { signal: controller.signal });

// Later, when the component unmounts, one call removes both listeners
controller.abort();
```

## 112: How do you set a performance budget and enforce it in CI?

A performance budget sets limits, such as a JavaScript size of 170 KB compressed for the home page, an LCP under 2.5 seconds on a test profile, and no regression of more than 5 percent per release. Measure with Lighthouse CI or a similar tool on each pull request, and fail the build when a limit is broken. Use bundle analysis to find which dependency grew. Keep the budget realistic, and review it when the product changes.

## 113: What is islands architecture?

Islands architecture renders most of a page as static HTML and adds JavaScript only to small interactive regions, called islands. A product page might be static apart from an "add to cart" button and a photo carousel, and only those two components ship JavaScript and hydrate. Astro is the best-known framework built on this idea. It cuts the JavaScript sent to the browser and keeps the page fast, though a page full of islands can still cost a lot to coordinate.

## 114: How do you design an analytics client that batches events?

Collect events in memory with a timestamp and a session ID, and send them in batches every few seconds or when the batch reaches a set size. Use navigator.sendBeacon or fetch with keepalive when the page is closing, so the last events are not lost. Add a sequence number so the server can detect gaps and duplicates. Sample high-volume events, and never send personal data that the user has not agreed to share.

```js
const queue = [];

function track(name, props = {}) {
  queue.push({ name, props, ts: Date.now() });
}

function flush() {
  if (queue.length === 0) return;
  const body = JSON.stringify(queue.splice(0));
  navigator.sendBeacon(
    "/analytics",
    new Blob([body], { type: "application/json" }),
  );
}

setInterval(flush, 5000);
addEventListener("pagehide", flush);
```

## 115: How do you run an A/B test on the front end without a flash of the wrong content?

Decide the variant before the first paint. The server can pick the variant and render it in the HTML, which avoids any flicker. If the test runs on the client, a small script in the head can read the assignment from a cookie and apply a class that hides the test area until the variant is set. Keep the assignment sticky with a cookie, and record exposure only when the user actually sees the variant. Make sure the test does not hurt accessibility or performance.

## 116: How do you design a multi-region front end with CDN cache invalidation?

Serve static assets with fingerprinted file names and long cache times, so they never need invalidation. For HTML and API responses, use short cache times and a stale-while-revalidate policy, and purge specific paths on publish rather than the whole cache. Route users to the nearest region with DNS or anycast, and keep the data that must be consistent in one primary region. Test the purge path, since a slow purge can serve old content for hours.

## 117: How do you choose a rendering strategy for a dashboard versus a marketing site?

A marketing site changes rarely, is read by search engines and loads on slow networks, so static generation with a CDN fits best. A dashboard shows personal, live data behind a login, so client rendering or streaming SSR with the data fetched on the server works better, and the page can show a shell while data loads. The choice depends on the data freshness, the personalization and the importance of first paint and search indexing.

## 118: How do you design a tree view for a file manager with a million nodes?

Keep the tree data normalized, with each node storing its ID, parent ID and child IDs, and load children only when the user expands a folder. Render visible rows only, using a virtual list over a flattened array of expanded nodes. Keep the expanded state in a set, and update the flat list when a folder opens or closes. Use keyboard navigation with the ARIA tree pattern, so screen reader users hear the level and the expanded state.

## 119: How do you design a Kanban board where users move cards with optimistic updates?

Store the board as columns with ordered card IDs, and update the order locally when a user drags a card. Send a move request with the card ID, the target column and a position key, not the full list, so concurrent moves merge better. If the request fails, roll the card back and show a message. Use fractional ranks or a similar key for the position, so inserting between two cards does not renumber the whole column. Subscribe to the board's live channel to apply moves from other users.

## 120: How do you design i18n so you do not ship every language to every user?

Split message catalogs by locale and load only the one the user needs, using dynamic import or a per-locale request. Put the locale in the URL or in a cookie so the server can pick the right catalog before the first render. Keep shared strings in one place, and let the build fail when a message key is missing in the default locale. For right-to-left languages, use logical CSS properties such as margin-inline-start, so the layout flips without extra rules.

## 121: How do you write a strict Content Security Policy for an app with third-party scripts?

Avoid inline scripts and eval, and allow scripts with a per-response nonce or a hash. A policy such as script-src 'nonce-RANDOM' 'strict-dynamic' lets a trusted, nonced loader script add other scripts, while the browser ignores host allowlists in browsers that support strict-dynamic. Serve the nonce in the header and in the script tag, generate a new value for each response, and list the connection and image sources your app needs. Use a report-only policy first and monitor the reports.

```js
// Server: create a fresh nonce for every HTML response
const nonce = crypto.randomBytes(16).toString("base64");
res.setHeader(
  "Content-Security-Policy",
  `script-src 'nonce-${nonce}' 'strict-dynamic'; object-src 'none'; base-uri 'none'`,
);
// The HTML must use the same value: <script nonce="...">
```

## 122: What are Trusted Types?

Trusted Types is a browser feature that blocks dangerous DOM sinks, such as innerHTML and script src, unless the value comes from a policy. You enable it with the Content-Security-Policy directive require-trusted-types-for 'script'. A policy you create with trustedTypes.createPolicy sanitizes input, and the browser accepts only the typed value it returns. This stops many DOM-based XSS bugs at the sink, even when code paths are hard to review.

```js
const policy = window.trustedTypes.createPolicy("sanitizer", {
  createHTML: (input) =>
    DOMPurify.sanitize(input, { RETURN_TRUSTED_TYPE: true }),
});

element.innerHTML = policy.createHTML(userComment);
```

## 123: What is Subresource Integrity, and when do you use it?

Subresource Integrity (SRI) lets you add an integrity attribute with a hash to a script or stylesheet tag. The browser downloads the file, checks the hash, and refuses to run it if the content changed. This protects against a compromised CDN or a tampered file. Use it for scripts and styles loaded from third-party hosts, and update the hash when you change the file.

```html
<script
  src="https://cdn.example.com/lib/1.4.2/lib.min.js"
  integrity="sha384-REPLACE_WITH_REAL_HASH"
  crossorigin="anonymous"
></script>
```

## 124: How do you implement OAuth 2.0 with PKCE in a single-page app?

Generate a random code verifier, derive a code challenge from it with SHA-256, and send the user to the authorization endpoint with the challenge. After login, the provider redirects back with a code, and the app exchanges the code and the original verifier for tokens. PKCE protects the code from interception. Keep the state parameter to block CSRF, and use a library such as oidc-client-ts or the provider's SDK rather than writing the flow by hand.

```js
function base64UrlEncode(bytes) {
  return btoa(String.fromCharCode(...bytes))
    .replace(/\+/g, "-")
    .replace(/\//g, "_")
    .replace(/=+$/, "");
}

const verifierBytes = crypto.getRandomValues(new Uint8Array(32));
const verifier = base64UrlEncode(verifierBytes);
const digest = await crypto.subtle.digest(
  "SHA-256",
  new TextEncoder().encode(verifier),
);
const challenge = base64UrlEncode(new Uint8Array(digest));
// Send challenge with code_challenge_method=S256 to the authorization endpoint
```

## 125: How do you design a client-side retry policy with jitter?

Decide which errors are retryable, such as network errors, 429 and 503 responses, and do not retry validation or permission errors. Respect a Retry-After header when the server sends one. Use exponential backoff with full jitter, which picks a random delay between zero and the backoff cap, so many clients do not retry together. Limit the total time as well as the attempts, and make the request idempotent before retrying writes.

## 126: How do you design an offline sync system with conflict resolution?

Store every local change as an operation with a unique ID, the entity ID, the base version it was made against, and the new values. When the device reconnects, send the queue to the server in order. The server applies each operation if the base version still matches, and returns a conflict when it does not. Resolve conflicts with a rule that fits the data: last write wins for simple settings, merged fields for independent properties, and a user prompt for content such as a long document. Every operation must be safe to retry.

## 127: How do you choose between IndexedDB and Cache Storage?

Cache Storage holds request and response pairs, which makes it the right store for files a service worker serves, such as app shell assets and API responses keyed by URL. IndexedDB is a transactional key-value and index database that holds structured records, such as a queue of pending writes or a local copy of a table. Use Cache Storage for HTTP responses and IndexedDB for app data you query and update. Wrap IndexedDB with a small library, such as idb, to avoid the callback-heavy API.

## 128: How do you roll out a service worker update without breaking users?

A new service worker installs in the background and waits until all tabs using the old one close, unless you call skipWaiting. That wait can leave users on old code for days. Plan for it: version the cache names, delete old caches during activate, and avoid changing the shape of data that the old page and the new worker both read. Offer a "new version available" prompt that reloads the page when the user agrees, so the new worker takes over at a safe moment.

```js
// sw.js
const CACHE = "app-v42";

self.addEventListener("install", (event) => {
  event.waitUntil(
    caches.open(CACHE).then((cache) => cache.addAll(["/", "/app.js"])),
  );
});

self.addEventListener("activate", (event) => {
  event.waitUntil(
    caches
      .keys()
      .then((keys) =>
        Promise.all(
          keys.filter((key) => key !== CACHE).map((key) => caches.delete(key)),
        ),
      ),
  );
});
```

## 129: How do you design a web push notification flow?

Ask for permission only after the user does something that makes the request clear, such as turning on alerts in settings, since a prompt on the first page load is often denied. Subscribe with the Push API using the service worker's pushManager.subscribe and your VAPID public key, then send the subscription to your backend. The backend sends messages through a push service, and the service worker shows them with showNotification. Handle subscription expiry by removing dead subscriptions when the push service returns a gone status.

## 130: How do you design a GraphQL client cache?

A normalized cache, as in Apollo Client or urql's graphcache, stores each object once by a type name and ID, such as Article:42, and each query points to those records. When a mutation returns an updated article, every query that shows it updates at once. The client needs the ID field in each selection set, and objects without IDs must be stored inside their parent. Set cache policies per field for pagination, so new pages merge into the list.

## 131: What are persisted queries, and why do they matter?

A persisted query is a GraphQL operation that the client identifies by a hash, and the server stores the full text. The client sends only the hash, which cuts request size and lets the server allow only known operations. Persisted queries also make GET requests cacheable at the CDN, because the URL stays short and stable. Automatic persisted queries let the client send the hash first, and it sends the full query only when the server does not know it.

## 132: What is a Backend for Frontend, and how does it change front-end design?

A Backend for Frontend (BFF) is a thin server layer built for one client, such as the web app or the mobile app. It calls several internal services, shapes the data for the screen, handles auth cookies and returns one response per screen. The front end gets simpler and faster, because it makes fewer calls and needs less logic. The cost is another service to run and to keep in step with the front end, so each team should own its BFF.

## 133: How do you version an API that front-end clients depend on?

Avoid breaking changes in place. Add fields and endpoints freely, since clients ignore fields they do not know. For a breaking change, add a new version path, such as /v2/, or a new GraphQL field, keep the old one for a set period, and track which clients still use it. Use deprecation headers such as Deprecation and Sunset to tell clients about the change. Mobile apps may run old versions for months, so the window must be long.

## 134: How would you design the UI of a WebRTC video call?

Signaling, which exchanges session descriptions and ICE candidates, runs over a WebSocket or another channel your server provides. The media flows peer to peer through RTCPeerConnection, with a TURN server as a relay when direct connections fail. The UI shows a grid of remote video tiles, local preview, mute and camera controls, and a connection state indicator. The app should handle joining late, dropped connections and devices changing, and it should use getUserMedia with clear permission messages.

## 135: How would you design a live stock dashboard?

Subscribe to a stream of price ticks over WebSocket or Server-Sent Events, and keep the latest price per symbol in a store. Batch the updates and redraw each tile on the next animation frame rather than on every tick, since ticks can arrive hundreds of times per second. Keep historical data in a chart library with downsampling, so the chart stays responsive over long ranges. Use a sequence number to detect gaps and resync a symbol from a snapshot endpoint.

## 136: How would you design the rendering and state of a Figma-style design tool?

The document is a tree of objects, such as frames, shapes and text, stored in a normalized, versioned model that supports multi-user edits, usually with CRDT or OT rules. Rendering uses a canvas or WebGL scene graph, which draws only the objects in view and caches complex parts. Input is handled with pointer events that create operations, and the model applies them and notifies the renderer. Undo, selection and multi-user presence all sit on top of the same operation log.

## 137: How do you build an infinite canvas with zoom and pan?

Keep a view transform with a scale and an offset, and convert between screen and world coordinates with it. Zoom around the cursor by keeping the world point under the pointer fixed while the scale changes. Apply the transform with ctx.setTransform on a canvas, or with a CSS transform on a container. Limit the scale range, and draw only the objects inside the visible rectangle in world space.

```js
function zoomAt(view, screenX, screenY, factor) {
  const worldX = (screenX - view.x) / view.scale;
  const worldY = (screenY - view.y) / view.scale;
  view.scale = Math.min(8, Math.max(0.1, view.scale * factor));
  view.x = screenX - worldX * view.scale;
  view.y = screenY - worldY * view.scale;
}
```

## 138: How do you measure and reduce the cost of hydration?

Measure the time spent in hydration with the Performance panel, which shows long tasks during the script run, and use real user data to see the impact on INP. Reduce the cost by shipping less JavaScript, splitting code by route and by component, and deferring hydration for parts below the fold or off screen. Some frameworks support partial or resumable hydration, which avoids replaying work the server already did. Measure again after each change, since a smaller bundle does not always mean less work.

## 139: How do you design a front-end error reporting pipeline with source maps?

Capture window errors and unhandled promise rejections, add the release version, the route and a breadcrumb trail of recent actions, then send them to an error service. Generate source maps at build time, upload them to the error service in CI, and do not serve them publicly, so the code stays private. Group similar errors by stack, and sample high-volume errors to control cost. Use the release ID to match each error with the correct source map.

## 140: How would you design the front end for a multi-tenant SaaS app?

Resolve the tenant from the subdomain or the path early, and store it in a context that every API call uses. Load tenant settings, such as the theme, feature flags and enabled modules, once at startup. Keep tenant data out of shared caches or prefix cache keys with the tenant ID, so one customer never sees another's data. Use tenant-specific themes with design tokens, and test with more than one tenant configuration in CI.

## 141: How do you govern a design system across many teams?

Assign a small core team that owns the components and sets the contribution rules. Accept changes from other teams through a documented process, with review for accessibility, naming and visual consistency. Track adoption with telemetry or code search, and publish a deprecation policy with migration guides. Keep a visible roadmap and a release cadence so teams can plan upgrades. Governance matters as much as the code, since an unmanaged system splits into many forks.

## 142: How do you add accessibility testing to CI?

Run automated checks with axe, through a tool such as axe-core with Playwright or Jest, on the key pages and on each component's stories. Fail the build on serious and critical violations, and report the rest as warnings to fix over time. Automated tools find only part of the issues, so add manual checks with a screen reader and keyboard for new screens. Keep a short list of known exceptions with an expiry date, so they do not hide forever.

## 143: How would you design the homepage of a video streaming site, from rendering to CDN?

Render the page on the server or at the edge, so the first screen has the top row of titles and the hero image without waiting for client code. Send the hero image and the first row as preloaded, sized images in a modern format, and load the rest of the rows as the user scrolls. Cache the static parts on a CDN with a short stale-while-revalidate time, and personalize the rows on the client or at the edge. Use posters with fixed sizes and a skeleton, and start the video player only when the user chooses a title.

## 144: How do you choose between client-side and server-side sorting and filtering in a data table?

Use client-side operations when the full dataset is small, such as a few hundred rows, since the response is instant and the code is simple. Move sorting, filtering and paging to the server when the data is large or changes often. Keep the sort and filter state in the URL so it can be shared. Show the loading state while the server works, and keep the previous rows on screen until the new page arrives, so the table does not flash.

## 145: How do you design a web app that works well on slow networks and low-end devices?

Set a budget for JavaScript and images, and test on a throttled network and a mid-range or low-end phone profile. Render content on the server or as static HTML so the first view is useful before the JavaScript loads. Use system fonts or subset web fonts with font-display: swap, and avoid heavy animation. Save data by sending smaller images and paging lists, and cache the app shell with a service worker for repeat visits.

## 146: How do you stop a third-party script from slowing down your page?

Load third-party scripts after the main content, using async or defer, or load them when the user interacts. Add them through a tag manager with rules, and review each script's cost. Run risky scripts in a sandboxed iframe or a worker when the vendor supports it. Set a time budget and a monitor that reports the script's effect on INP and load time. Remove scripts that no one uses.

## 147: How do you add request deduplication and rate limiting on the client?

Deduplicate by keeping an in-flight map from a request key to its promise, so two components asking for the same data share one request. Rate limit by queuing requests and sending them at a set pace, or by using a token bucket for actions such as search. Respect 429 responses and the Retry-After header by pausing that request group. Cache short-lived results so repeated clicks do not repeat the same request.

```js
const inFlight = new Map();

function dedupedFetch(url) {
  if (inFlight.has(url)) return inFlight.get(url);
  const promise = fetch(url)
    .then((res) => res.json())
    .finally(() => inFlight.delete(url));
  inFlight.set(url, promise);
  return promise;
}
```

## 148: How do you design a multi-step wizard that survives reloads and works across devices?

Store the wizard's step and answers on the server as a draft, keyed by a draft ID in the URL. Save each step when the user moves on, and show the saved state on reload. Keep the local copy as a fallback for brief offline use, then sync it. Validate on the server before the final step, since the client draft may be stale or changed on another device. Expire old drafts after a set time to keep storage under control.

## 149: How do you design a chat widget that loads without hurting page performance?

Load the widget's code after the page is interactive, and show only a small launcher button in the initial HTML. Open the connection and load the full bundle when the user clicks the button, or during idle time with requestIdleCallback where it is supported. Keep the widget in an iframe if you need isolation from page styles and scripts. Measure its impact on LCP, INP and total blocking time, and set a budget that the team must meet before shipping.

## 150: How do you wrap up a front-end system design interview well?

Summarize the design in two or three sentences, then name the main trade-offs you made and the parts you would change at larger scale. Mention what you would measure in production, such as LCP, INP, error rate and the success rate of a key flow. Point out the risks you did not cover, and say how you would test them. Ask the interviewer which part they want to explore further. A clear close shows that you can make decisions and explain them.
