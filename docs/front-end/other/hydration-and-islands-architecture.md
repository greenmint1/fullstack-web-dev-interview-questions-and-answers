# Hydration and Islands Architecture Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions about hydration and islands architecture: 50 easy, 50 moderate and 50 advanced. The answers cover hydration in React 19, Astro 5, Angular 19 and later, Vue 3.5, Qwik, Fresh 2 and Svelte 5, with the React Server Components model where it matters. Code examples are in JavaScript, TypeScript, JSX and Astro templates.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is hydration?](#1-what-is-hydration)
- [2: Why do server-rendered pages need hydration?](#2-why-do-server-rendered-pages-need-hydration)
- [3: What is the difference between client-side rendering and server-side rendering?](#3-what-is-the-difference-between-client-side-rendering-and-server-side-rendering)
- [4: What does "interactive" mean for a loaded page?](#4-what-does-interactive-mean-for-a-loaded-page)
- [5: What is a hydration mismatch?](#5-what-is-a-hydration-mismatch)
- [6: What does hydrateRoot do in React?](#6-what-does-hydrateroot-do-in-react)
- [7: How is hydrateRoot different from createRoot?](#7-how-is-hydrateroot-different-from-createroot)
- [8: What is an island in islands architecture?](#8-what-is-an-island-in-islands-architecture)
- [9: What is partial hydration?](#9-what-is-partial-hydration)
- [10: What is progressive hydration?](#10-what-is-progressive-hydration)
- [11: What is selective hydration?](#11-what-is-selective-hydration)
- [12: What is resumability?](#12-what-is-resumability)
- [13: What does hydration cost the user?](#13-what-does-hydration-cost-the-user)
- [14: Why does a page look ready but ignore clicks?](#14-why-does-a-page-look-ready-but-ignore-clicks)
- [15: What is the difference between static HTML and a hydrated page?](#15-what-is-the-difference-between-static-html-and-a-hydrated-page)
- [16: What does suppressHydrationWarning do in React?](#16-what-does-suppresshydrationwarning-do-in-react)
- [17: What is Astro's default approach to JavaScript?](#17-what-is-astros-default-approach-to-javascript)
- [18: What does client:load do in Astro?](#18-what-does-clientload-do-in-astro)
- [19: What does client:idle do in Astro?](#19-what-does-clientidle-do-in-astro)
- [20: What does client:visible do in Astro?](#20-what-does-clientvisible-do-in-astro)
- [21: What does client:only do in Astro?](#21-what-does-clientonly-do-in-astro)
- [22: What does client:media do in Astro?](#22-what-does-clientmedia-do-in-astro)
- [23: Can you mix UI frameworks on one Astro page?](#23-can-you-mix-ui-frameworks-on-one-astro-page)
- [24: What is Fresh?](#24-what-is-fresh)
- [25: Where do islands go in a Fresh project?](#25-where-do-islands-go-in-a-fresh-project)
- [26: What is Qwik?](#26-what-is-qwik)
- [27: What is component$ in Qwik?](#27-what-is-component-in-qwik)
- [28: What is the dollar sign convention in Qwik?](#28-what-is-the-dollar-sign-convention-in-qwik)
- [29: Why does Date.now() in a render cause a mismatch?](#29-why-does-datenow-in-a-render-cause-a-mismatch)
- [30: Why does a check like typeof window !== 'undefined' cause a mismatch?](#30-why-does-a-check-like-typeof-window--undefined-cause-a-mismatch)
- [31: What is useId in React for?](#31-what-is-useid-in-react-for)
- [32: What does the 'use client' directive do?](#32-what-does-the-use-client-directive-do)
- [33: What is a React Server Component?](#33-what-is-a-react-server-component)
- [34: Does a React Server Component send JavaScript to the browser?](#34-does-a-react-server-component-send-javascript-to-the-browser)
- [35: What is Angular's provideClientHydration?](#35-what-is-angulars-provideclienthydration)
- [36: What is the @defer block in Angular?](#36-what-is-the-defer-block-in-angular)
- [37: What does ngSkipHydration do?](#37-what-does-ngskiphydration-do)
- [38: What is Vue's createSSRApp?](#38-what-is-vues-createssrapp)
- [39: What is streaming SSR?](#39-what-is-streaming-ssr)
- [40: What is the difference between hydration and re-rendering?](#40-what-is-the-difference-between-hydration-and-re-rendering)
- [41: Why do islands send less JavaScript?](#41-why-do-islands-send-less-javascript)
- [42: What is a static site generator?](#42-what-is-a-static-site-generator)
- [43: What are the main goals of partial hydration?](#43-what-are-the-main-goals-of-partial-hydration)
- [44: What is Time to Interactive?](#44-what-is-time-to-interactive)
- [45: What is Svelte 5's hydrate function?](#45-what-is-svelte-5s-hydrate-function)
- [46: What is the difference between SSR and SSG for hydration?](#46-what-is-the-difference-between-ssr-and-ssg-for-hydration)
- [47: What is a hydration error in the browser console?](#47-what-is-a-hydration-error-in-the-browser-console)
- [48: How do you find hydration problems during development?](#48-how-do-you-find-hydration-problems-during-development)
- [49: Does an island need its own framework runtime?](#49-does-an-island-need-its-own-framework-runtime)
- [50: Is hydration the same as the framework running on the page?](#50-is-hydration-the-same-as-the-framework-running-on-the-page)

### Moderate Questions (51-100)

- [51: How do you avoid a mismatch with locale-specific dates?](#51-how-do-you-avoid-a-mismatch-with-locale-specific-dates)
- [52: Why must server and client render the same markup?](#52-why-must-server-and-client-render-the-same-markup)
- [53: How does React 19 report hydration errors?](#53-how-does-react-19-report-hydration-errors)
- [54: What does onRecoverableError do in hydrateRoot?](#54-what-does-onrecoverableerror-do-in-hydrateroot)
- [55: How do you render browser-only data in React without a mismatch?](#55-how-do-you-render-browser-only-data-in-react-without-a-mismatch)
- [56: How does useSyncExternalStore help with hydration?](#56-how-does-usesyncexternalstore-help-with-hydration)
- [57: How does Suspense enable selective hydration in React 18 and later?](#57-how-does-suspense-enable-selective-hydration-in-react-18-and-later)
- [58: What is prioritized hydration on interaction in React?](#58-what-is-prioritized-hydration-on-interaction-in-react)
- [59: How do you turn off server rendering for one component in Next.js?](#59-how-do-you-turn-off-server-rendering-for-one-component-in-nextjs)
- [60: How does Astro hydrate each island?](#60-how-does-astro-hydrate-each-island)
- [61: How do you pass props to an Astro island?](#61-how-do-you-pass-props-to-an-astro-island)
- [62: How do Astro islands share state?](#62-how-do-astro-islands-share-state)
- [63: What is an Astro server island?](#63-what-is-an-astro-server-island)
- [64: What are the limits on props for Astro server islands?](#64-what-are-the-limits-on-props-for-astro-server-islands)
- [65: What is the fallback slot in a server island?](#65-what-is-the-fallback-slot-in-a-server-island)
- [66: Why should you not put client directives on .astro components?](#66-why-should-you-not-put-client-directives-on-astro-components)
- [67: What is the Fresh rule for islands and props?](#67-what-is-the-fresh-rule-for-islands-and-props)
- [68: What are useSignal and useStore in Qwik?](#68-what-are-usesignal-and-usestore-in-qwik)
- [69: What is the difference between useTask$ and useVisibleTask$ in Qwik?](#69-what-is-the-difference-between-usetask-and-usevisibletask-in-qwik)
- [70: How does onClick$ work in Qwik?](#70-how-does-onclick-work-in-qwik)
- [71: What is a QRL in Qwik?](#71-what-is-a-qrl-in-qwik)
- [72: What must be true of values a Qwik closure captures?](#72-what-must-be-true-of-values-a-qwik-closure-captures)
- [73: How do you enable hydration in Angular?](#73-how-do-you-enable-hydration-in-angular)
- [74: What does @defer (on viewport) do in Angular?](#74-what-does-defer-on-viewport-do-in-angular)
- [75: What do the placeholder, loading and error blocks do in an Angular defer block?](#75-what-do-the-placeholder-loading-and-error-blocks-do-in-an-angular-defer-block)
- [76: What are the hydrate triggers in Angular incremental hydration?](#76-what-are-the-hydrate-triggers-in-angular-incremental-hydration)
- [77: How do you combine triggers in an Angular defer block?](#77-how-do-you-combine-triggers-in-an-angular-defer-block)
- [78: What does hydrate never do in Angular?](#78-what-does-hydrate-never-do-in-angular)
- [79: What is withNoIncrementalHydration in Angular?](#79-what-is-withnoincrementalhydration-in-angular)
- [80: What is the difference between hydrate on interaction and hydrate on hover in Angular?](#80-what-is-the-difference-between-hydrate-on-interaction-and-hydrate-on-hover-in-angular)
- [81: Why does a third-party DOM change break Angular hydration?](#81-why-does-a-third-party-dom-change-break-angular-hydration)
- [82: How does Vue 3.5 do lazy hydration?](#82-how-does-vue-35-do-lazy-hydration)
- [83: What does hydrateOnVisible do in Vue?](#83-what-does-hydrateonvisible-do-in-vue)
- [84: What does hydrateOnInteraction do in Vue?](#84-what-does-hydrateoninteraction-do-in-vue)
- [85: What does hydrateOnMediaQuery do in Vue?](#85-what-does-hydrateonmediaquery-do-in-vue)
- [86: What is the RSC payload?](#86-what-is-the-rsc-payload)
- [87: What is the boundary between server and client components?](#87-what-is-the-boundary-between-server-and-client-components)
- [88: What props can a server component pass to a client component?](#88-what-props-can-a-server-component-pass-to-a-client-component)
- [89: How do React Server Components differ from SSR?](#89-how-do-react-server-components-differ-from-ssr)
- [90: What is the trade-off between resumability and hydration?](#90-what-is-the-trade-off-between-resumability-and-hydration)
- [91: How do you hydrate a third-party widget inside an island?](#91-how-do-you-hydrate-a-third-party-widget-inside-an-island)
- [92: Why do browser extensions cause hydration errors?](#92-why-do-browser-extensions-cause-hydration-errors)
- [93: How does invalid HTML nesting cause a mismatch?](#93-how-does-invalid-html-nesting-cause-a-mismatch)
- [94: How do CSS-in-JS libraries affect hydration?](#94-how-do-css-in-js-libraries-affect-hydration)
- [95: How do you test for hydration mismatches in CI?](#95-how-do-you-test-for-hydration-mismatches-in-ci)
- [96: How do you measure the cost of hydration?](#96-how-do-you-measure-the-cost-of-hydration)
- [97: How do islands fit with progressive enhancement?](#97-how-do-islands-fit-with-progressive-enhancement)
- [98: How do you choose which components should be islands?](#98-how-do-you-choose-which-components-should-be-islands)
- [99: When should you use hydrateRoot instead of createRoot?](#99-when-should-you-use-hydrateroot-instead-of-createroot)
- [100: What happens to a page's cache when hydration is stale?](#100-what-happens-to-a-pages-cache-when-hydration-is-stale)

### Advanced Questions (101-150)

- [101: How does React match server markup during hydration?](#101-how-does-react-match-server-markup-during-hydration)
- [102: What does React do after a hydration mismatch?](#102-what-does-react-do-after-a-hydration-mismatch)
- [103: Why does React fall back to the nearest Suspense boundary on mismatch?](#103-why-does-react-fall-back-to-the-nearest-suspense-boundary-on-mismatch)
- [104: How does React replay events that happen before hydration?](#104-how-does-react-replay-events-that-happen-before-hydration)
- [105: What is the difference between onShellReady and onAllReady in renderToPipeableStream?](#105-what-is-the-difference-between-onshellready-and-onallready-in-rendertopipeablestream)
- [106: How does streaming SSR work in edge runtimes?](#106-how-does-streaming-ssr-work-in-edge-runtimes)
- [107: What does the bootstrap script do during hydration?](#107-what-does-the-bootstrap-script-do-during-hydration)
- [108: How do you choose the granularity of islands?](#108-how-do-you-choose-the-granularity-of-islands)
- [109: How many islands is too many on one page?](#109-how-many-islands-is-too-many-on-one-page)
- [110: How do server islands avoid request waterfalls?](#110-how-do-server-islands-avoid-request-waterfalls)
- [111: How does caching apply to Astro server islands?](#111-how-does-caching-apply-to-astro-server-islands)
- [112: How does Qwik load code after the server render?](#112-how-does-qwik-load-code-after-the-server-render)
- [113: What are the trade-offs of Qwik's fine-grained lazy loading?](#113-what-are-the-trade-offs-of-qwiks-fine-grained-lazy-loading)
- [114: How do you avoid eager work in Qwik components?](#114-how-do-you-avoid-eager-work-in-qwik-components)
- [115: What are the cost trade-offs between hydration and resumability for a large app?](#115-what-are-the-cost-trade-offs-between-hydration-and-resumability-for-a-large-app)
- [116: How does Angular incremental hydration know which nodes to reuse?](#116-how-does-angular-incremental-hydration-know-which-nodes-to-reuse)
- [117: Why does Angular fetch deferred code before it hydrates a block?](#117-why-does-angular-fetch-deferred-code-before-it-hydrates-a-block)
- [118: What is the HTTP transfer cache in Angular?](#118-what-is-the-http-transfer-cache-in-angular)
- [119: How does event replay work in Angular?](#119-how-does-event-replay-work-in-angular)
- [120: What does ngSkipHydration cost, and when is it the wrong choice?](#120-what-does-ngskiphydration-cost-and-when-is-it-the-wrong-choice)
- [121: How do you design a product page where the price depends on the user's location?](#121-how-do-you-design-a-product-page-where-the-price-depends-on-the-users-location)
- [122: How would you split a dashboard into islands?](#122-how-would-you-split-a-dashboard-into-islands)
- [123: How would you migrate a React single-page app to islands?](#123-how-would-you-migrate-a-react-single-page-app-to-islands)
- [124: How do you debug a hydration mismatch that only happens in production?](#124-how-do-you-debug-a-hydration-mismatch-that-only-happens-in-production)
- [125: How do third-party tags interfere with hydration?](#125-how-do-third-party-tags-interfere-with-hydration)
- [126: What accessibility issues can occur during hydration?](#126-what-accessibility-issues-can-occur-during-hydration)
- [127: How does hydration affect search engine indexing?](#127-how-does-hydration-affect-search-engine-indexing)
- [128: How does the back-forward cache affect hydrated pages?](#128-how-does-the-back-forward-cache-affect-hydrated-pages)
- [129: How do Astro view transitions interact with islands?](#129-how-do-astro-view-transitions-interact-with-islands)
- [130: Why must secrets never be passed as island props?](#130-why-must-secrets-never-be-passed-as-island-props)
- [131: How do serialized props affect page weight?](#131-how-do-serialized-props-affect-page-weight)
- [132: How do you avoid memory leaks in hydrated components?](#132-how-do-you-avoid-memory-leaks-in-hydrated-components)
- [133: How does development mode differ from production for hydration?](#133-how-does-development-mode-differ-from-production-for-hydration)
- [134: How do low-end devices affect hydration?](#134-how-do-low-end-devices-affect-hydration)
- [135: How do you measure INP for hydrated pages?](#135-how-do-you-measure-inp-for-hydrated-pages)
- [136: How would you choose between Astro, Fresh, Qwik and a full SPA for a content-heavy site?](#136-how-would-you-choose-between-astro-fresh-qwik-and-a-full-spa-for-a-content-heavy-site)
- [137: How do bundlers help islands stay small?](#137-how-do-bundlers-help-islands-stay-small)
- [138: How does hydration work across multiple roots or micro frontends?](#138-how-does-hydration-work-across-multiple-roots-or-micro-frontends)
- [139: How does hydration work with edge-rendered personalized pages?](#139-how-does-hydration-work-with-edge-rendered-personalized-pages)
- [140: How does hydration affect layout stability?](#140-how-does-hydration-affect-layout-stability)
- [141: What causes hydration waterfalls with nested Suspense boundaries?](#141-what-causes-hydration-waterfalls-with-nested-suspense-boundaries)
- [142: How do you avoid hydrating the same state twice?](#142-how-do-you-avoid-hydrating-the-same-state-twice)
- [143: How do you isolate errors in one island so the page keeps working?](#143-how-do-you-isolate-errors-in-one-island-so-the-page-keeps-working)
- [144: How does streaming interact with script order during hydration?](#144-how-does-streaming-interact-with-script-order-during-hydration)
- [145: When is partial hydration a poor fit?](#145-when-is-partial-hydration-a-poor-fit)
- [146: How do you test islands in isolation?](#146-how-do-you-test-islands-in-isolation)
- [147: How do React Server Components interact with Suspense for data?](#147-how-do-react-server-components-interact-with-suspense-for-data)
- [148: How do you decide between islands, RSC and a full client app for a new project?](#148-how-do-you-decide-between-islands-rsc-and-a-full-client-app-for-a-new-project)
- [149: How are island props serialized and read on the client in Astro?](#149-how-are-island-props-serialized-and-read-on-the-client-in-astro)
- [150: How would you hydrate a checkout page where the form must work right away?](#150-how-would-you-hydrate-a-checkout-page-where-the-form-must-work-right-away)

---

# Easy Questions (1-50)

## 1: What is hydration?

Hydration is the step where a JavaScript framework attaches event listeners and component state to HTML that the server (or a build step) already rendered. The page is visible before hydration, but buttons, forms and other controls only start working once the framework has run on the client and matched its component tree to the existing DOM.

## 2: Why do server-rendered pages need hydration?

Server rendering gives the browser real HTML quickly, so the user sees content early. The page still needs JavaScript for interactivity, such as menus, forms and client-side routing. Hydration connects that JavaScript to the markup that is already on screen, so the framework does not have to throw the DOM away and build it again.

## 3: What is the difference between client-side rendering and server-side rendering?

With client-side rendering (CSR), the server sends a mostly empty HTML shell and the browser builds the whole page with JavaScript. With server-side rendering (SSR), the server runs the components and sends the finished HTML. SSR shows content sooner, but the page is not interactive until hydration finishes. CSR skips the HTML step but can show a blank screen for longer on slow devices.

## 4: What does "interactive" mean for a loaded page?

A page is interactive when its event handlers are attached and it responds to clicks, typing and other input. A page can look finished and still be non-interactive. This gap is the main reason hydration matters, and it is the period that metrics like Time to Interactive and Interaction to Next Paint try to measure.

## 5: What is a hydration mismatch?

A hydration mismatch happens when the markup the client renders on its first pass is different from the HTML the server sent. The framework expects the two to match, so it either reports an error, patches the DOM, or re-renders part of the page. Common causes are dates and random numbers, browser-only checks like window, and invalid HTML nesting.

## 6: What does hydrateRoot do in React?

hydrateRoot from react-dom/client attaches React to a container that already holds server-rendered HTML. It reuses the existing DOM nodes instead of creating new ones and attaches event listeners. The call looks like this:

```jsx
import { hydrateRoot } from "react-dom/client";
import App from "./App";

hydrateRoot(document.getElementById("root"), <App />);
```

## 7: How is hydrateRoot different from createRoot?

createRoot is for client-only rendering. It creates DOM from scratch and clears what was in the container first. hydrateRoot expects the container to already have matching markup, so it reuses those nodes and only attaches listeners and state. Using createRoot on server-rendered HTML throws away the work the server did and causes a flash of content.

## 8: What is an island in islands architecture?

An island is a small, interactive component that is hydrated on its own, inside a page that is otherwise static HTML. The rest of the page ships no JavaScript. The idea became popular in the late 2010s, and Astro and Fresh are two well-known frameworks built around it.

## 9: What is partial hydration?

Partial hydration means only some parts of a page are hydrated. Static parts stay as plain HTML with no framework code. Islands architecture is one form of partial hydration. Other approaches hydrate parts of a page that have Suspense or defer boundaries, so the rest of the page is not hydrated at all.

## 10: What is progressive hydration?

Progressive hydration hydrates a page in stages, not all at once. A component is hydrated when it becomes visible, when the browser is idle, or when the user first interacts with it. The page becomes interactive piece by piece instead of waiting for one large hydration pass.

## 11: What is selective hydration?

Selective hydration is a React feature in which React hydrates parts of the page in separate chunks, based on Suspense boundaries. If a user clicks on a part that is not hydrated yet, React moves that part to the front of the queue. Parts that are not used can wait.

## 12: What is resumability?

Resumability means the server serializes the application state and listeners into the HTML, so the browser can start the app without running a hydration pass over the whole component tree. The framework loads code only when a user triggers an event. Qwik is the main framework that uses this model.

## 13: What does hydration cost the user?

Hydration costs three things: the browser must download the JavaScript, parse it, and run the component code to rebuild the tree and attach listeners. On a slow phone, this can block the main thread for a long time. During that time the page looks ready but does not respond to taps, which hurts Interaction to Next Paint.

## 14: Why does a page look ready but ignore clicks?

The HTML has arrived and is visible, but the JavaScript that attaches event handlers is still downloading, parsing or running. Until hydration finishes, the buttons have no listeners. This is one of the most common complaints about server-rendered apps on slow networks, and it is the reason partial hydration and resumability exist.

## 15: What is the difference between static HTML and a hydrated page?

Static HTML is only markup. It has no component state, no event listeners and no client-side routing. A hydrated page is the same markup plus a running framework that owns the state and handles events. A static page is cheaper to ship and cannot break from a mismatch, but it cannot respond to input without help.

## 16: What does suppressHydrationWarning do in React?

suppressHydrationWarning is a prop that you add to a single element, such as a time element with a locale-specific date. It tells React not to warn when the text or attributes of that element differ from the server output. It only affects that one element and its direct text or attributes, not its children, and it does not fix the mismatch.

```jsx
export default function Clock() {
  return (
    <time suppressHydrationWarning>{new Date().toLocaleTimeString()}</time>
  );
}
```

## 17: What is Astro's default approach to JavaScript?

Astro ships zero JavaScript by default. Components render to static HTML at build time or on the server. Only components that you explicitly mark with a client directive, such as client:load, send JavaScript to the browser. This makes Astro a natural fit for content sites and pages that have a few interactive widgets.

## 18: What does client:load do in Astro?

client:load tells Astro to hydrate a UI framework component as soon as the page loads. It is the most direct option and the most expensive for the page, so you should use it only for controls that must work right away.

```astro
---
import SearchBox from '../components/SearchBox.jsx';
---
<SearchBox client:load />
```

## 19: What does client:idle do in Astro?

client:idle waits until the browser's main thread is idle before it hydrates the component. The browser calls requestIdleCallback, and if that API is not available the component is hydrated on the load event. Use it for widgets that the user will need soon but not immediately, such as a chat launcher.

## 20: What does client:visible do in Astro?

client:visible hydrates a component when it enters the viewport. Astro uses an IntersectionObserver to detect this. It is a good choice for components far down the page, such as a comment form or an image carousel below the fold.

## 21: What does client:only do in Astro?

client:only skips server rendering for the component and renders it only in the browser. You must give the framework name, for example client:only="react". Use it for components that cannot run on the server, such as ones that depend on window or a canvas, but remember that the page will have an empty space until the client renders the component.

## 22: What does client:media do in Astro?

client:media hydrates a component only when a CSS media query matches. For example, a mobile navigation menu can hydrate only on small screens. The directive takes a media query string in parentheses.

```astro
<MobileMenu client:media="(max-width: 50em)" />
```

## 23: Can you mix UI frameworks on one Astro page?

Yes. Each framework component is an island on its own, so one page can have a React search box, a Svelte form and a Vue menu. Astro loads each framework's runtime only when a component from that framework needs it. This is useful when you migrate from one framework to another, one component at a time.

## 24: What is Fresh?

Fresh is a web framework for the Deno runtime that uses islands. Pages and layouts render on the server and ship no JavaScript by default. Components that need interactivity go into a special islands directory, and Fresh hydrates only those components in the browser.

## 25: Where do islands go in a Fresh project?

In Fresh, interactive components go in the islands folder. Components outside that folder are server-only. A component in the islands folder gets its JavaScript sent to the browser and is hydrated there. This keeps the server-only code out of the client bundle.

## 26: What is Qwik?

Qwik is a framework that uses resumability instead of hydration. The server renders HTML and serializes the state and event listeners into it. In the browser, Qwik does not rebuild the component tree. It loads small pieces of code only when a user interacts with a specific element.

## 27: What is component$ in Qwik?

component$ is the function that defines a Qwik component. The dollar sign marks a lazy boundary, so the code for that component can be split off and loaded only when it is needed. Qwik's optimizer rewrites a component$ call and the handlers marked with $ into separate lazy-loaded chunks.

## 28: What is the dollar sign convention in Qwik?

In Qwik, a function name ending in $ marks a point where the code can be split and loaded lazily. Examples are component$, onClick$ and useTask$. The optimizer moves the code to its own file and leaves a reference behind, so the server can serialize that reference into the HTML.

## 29: Why does Date.now() in a render cause a mismatch?

The server runs Date.now() at one time and the client runs it later, so the values differ. The HTML says one time and the client renders another. Any value that changes between server and client runs, such as a random number, a timestamp or a locale-specific string, is a common source of mismatches.

## 30: Why does a check like typeof window !== 'undefined' cause a mismatch?

On the server, window does not exist, so the code takes one branch. On the client, window exists and the code takes the other branch. If the two branches render different markup, the HTML from the server does not match what the client renders during hydration. The fix is to render the same output on both sides first and change the output after mount.

## 31: What is useId in React for?

useId creates an ID that is the same on the server and the client for a given component position. It is useful for linking a label to an input or setting an aria-describedby attribute. Using Math.random() or a counter for IDs can cause mismatches. useId avoids this by producing stable IDs during hydration.

```jsx
import { useId } from "react";

export default function Field({ label }) {
  const id = useId();
  return (
    <>
      <label htmlFor={id}>{label}</label>
      <input id={id} />
    </>
  );
}
```

## 32: What does the 'use client' directive do?

The 'use client' directive marks a file as a client boundary in React Server Components. Components in that file, and the components they import, are sent to the browser and hydrated. The directive must be at the top of the file, before any imports.

## 33: What is a React Server Component?

A React Server Component is a component that runs only on the server. It can read files, query a database and fetch data, and it sends its output to the browser as a serialized tree, not as HTML that must be hydrated. Its code is not included in the client bundle.

## 34: Does a React Server Component send JavaScript to the browser?

No. The component's code stays on the server. The browser receives the rendered result, which React calls the RSC payload. Client components inside the tree still send their JavaScript, so the page only gets code for the interactive parts.

## 35: What is Angular's provideClientHydration?

provideClientHydration is a function that you add to the providers list in the app config. It tells Angular to reuse the server-rendered DOM on the client instead of destroying and re-creating it. You enable it in the bootstrap configuration of an app that uses server-side rendering.

```typescript
import { ApplicationConfig } from "@angular/core";
import { provideClientHydration } from "@angular/platform-browser";

export const appConfig: ApplicationConfig = {
  providers: [provideClientHydration()],
};
```

## 36: What is the @defer block in Angular?

@defer is a template control flow block that lazy-loads part of a template. The deferred content is split into its own chunk and loaded when a trigger fires. Examples of triggers are on viewport, on idle and on interaction. Angular also has placeholder, loading and error blocks for the states before and around the deferred content.

```html
@defer (on viewport) {
<app-comments />
} @placeholder {
<p>Comments will load when you scroll here.</p>
}
```

## 37: What does ngSkipHydration do?

ngSkipHydration is an attribute that you put on a component's host element. It tells Angular to skip hydrating that component, so Angular destroys the server-rendered DOM and renders the component again on the client. Use it for components that cannot be hydrated because their DOM is changed by a third-party library or depends on browser state.

## 38: What is Vue's createSSRApp?

createSSRApp is the Vue function for creating an app that will hydrate server-rendered markup. It works like createApp but expects the HTML from the server. You create the app on the client with createSSRApp and mount it to the same container.

```javascript
import { createSSRApp } from "vue";
import App from "./App.vue";

createSSRApp(App).mount("#app");
```

## 39: What is streaming SSR?

Streaming SSR sends the HTML to the browser in chunks while the server is still rendering the rest of the page. A slow data fetch inside a Suspense boundary does not hold back the whole page. The browser shows the shell first and the remaining parts as they arrive.

## 40: What is the difference between hydration and re-rendering?

Hydration reuses the DOM that the server created and only attaches behavior. Re-rendering updates the DOM to match new state, and it usually happens after an interaction or a data change. Hydration is a one-time pass that connects the existing markup to the framework. If a framework has to rebuild the DOM during hydration, you are seeing a mismatch or a skipped hydration.

## 41: Why do islands send less JavaScript?

In islands architecture, only the interactive components become islands, and only they are sent to the browser. The rest of the page is static HTML with no runtime. This means the page carries the JavaScript cost of the islands alone, not the cost of the whole page's component tree.

## 42: What is a static site generator?

A static site generator builds HTML files at build time, before any user visits the site. The output is served from a CDN. Astro, Gatsby and Nuxt in generate mode are examples. Hydration is still possible on a static site, because the built HTML can contain islands that load JavaScript in the browser.

## 43: What are the main goals of partial hydration?

Partial hydration aims to reduce the amount of JavaScript the browser must download and run, to make the page interactive sooner, and to keep the cost of hydration from growing with the size of the page. Lower hydration cost usually improves Time to Interactive and Interaction to Next Paint on slow devices.

## 44: What is Time to Interactive?

Time to Interactive (TTI) is a metric that measures how long it takes for a page to become reliably interactive. The metric is useful for understanding hydration cost, because a long hydration pass delays TTI. Interaction to Next Paint (INP) is the newer Core Web Vitals metric that measures responsiveness across the whole visit.

## 45: What is Svelte 5's hydrate function?

In Svelte 5, the hydrate function from the svelte package attaches a component to server-rendered markup in a target element. It is the counterpart to mount for client-only rendering. The call takes the component and an options object with the target.

```javascript
import { hydrate } from "svelte";
import App from "./App.svelte";

hydrate(App, { target: document.getElementById("app") });
```

## 46: What is the difference between SSR and SSG for hydration?

SSR renders HTML for each request on the server. SSG renders HTML once at build time. Both produce HTML that the browser can show before JavaScript runs, and both can hydrate on the client. The main difference is when the markup is generated and how fresh it is.

## 47: What is a hydration error in the browser console?

A hydration error is a message from the framework that the server HTML does not match the client render. React and other frameworks print it to the console in development. In production builds, the error message may be shorter, but the framework still recovers by re-rendering part of the page.

## 48: How do you find hydration problems during development?

Open the browser console while you run the app in development mode. React, Vue, Angular and Qwik all print hydration warnings in development. You can also load the page with JavaScript disabled to check the server HTML, and compare it with the output after the client starts. Development builds give the most detail.

## 49: Does an island need its own framework runtime?

Each framework that has islands on the page loads its runtime once, and every island that uses that framework shares it. An island that uses React and an island that uses Vue each load their own runtime. Astro loads only the runtimes that the page needs, which keeps the page lighter when most islands share one framework.

## 50: Is hydration the same as the framework running on the page?

No. Hydration is the first pass where the framework connects to existing DOM and attaches handlers. After that, the framework keeps running in the browser for state changes, routing and updates. A page can have a framework running with no hydration (client-only rendering), and a page can have hydration with no framework running on the rest of the page (static islands).

# Moderate Questions (51-100)

## 51: How do you avoid a mismatch with locale-specific dates?

Format dates the same way on the server and client. The usual fix is to pass the same locale and time zone to Intl.DateTimeFormat, or to store the timestamp as ISO text and format it on the server. If the output must depend on the user's browser settings, render a placeholder during the server pass and fill in the formatted value after mount.

```jsx
import { useEffect, useState } from "react";

export default function LocalDate({ iso }) {
  const [text, setText] = useState("");

  useEffect(() => {
    setText(new Date(iso).toLocaleDateString());
  }, [iso]);

  return <time dateTime={iso}>{text}</time>;
}
```

## 52: Why must server and client render the same markup?

Hydration reuses the existing DOM by walking it in step with the component tree. If the server output has a different number of nodes, different tags or different text, the walk goes wrong. The framework then either patches the DOM, throws away a subtree or reports an error. Matching output is the contract that makes hydration cheap.

## 53: How does React 19 report hydration errors?

React 19 groups hydration errors and reports them through the error handlers passed to createRoot and hydrateRoot. The message shows the expected and actual markup in a diff-like format. React then recovers by client-rendering the affected part of the tree, so the page keeps working but loses the server-rendered content in that area.

## 54: What does onRecoverableError do in hydrateRoot?

onRecoverableError is an option that receives errors React can recover from, such as hydration mismatches. The callback runs when React falls back to client rendering. You can send these errors to your logging service to find mismatches in production.

```jsx
import { hydrateRoot } from "react-dom/client";
import App from "./App";
import { reportError } from "./logging";

hydrateRoot(document.getElementById("root"), <App />, {
  onRecoverableError(error) {
    reportError(error);
  },
});
```

## 55: How do you render browser-only data in React without a mismatch?

Render the same markup on the server and the first client pass, then update after mount. A common pattern is a mounted flag set in an effect. You can also use useSyncExternalStore with a getServerSnapshot function, which tells React what value to use during server rendering and hydration.

## 56: How does useSyncExternalStore help with hydration?

useSyncExternalStore reads a value from an external source, such as localStorage or a media query. Its third argument, getServerSnapshot, supplies the value used during server rendering and during hydration. React then switches to the client value after hydration, so the server and client first passes match.

```jsx
import { useSyncExternalStore } from "react";

function subscribe(callback) {
  window.addEventListener("resize", callback);
  return () => window.removeEventListener("resize", callback);
}

export default function Width() {
  const width = useSyncExternalStore(
    subscribe,
    () => window.innerWidth,
    () => 0,
  );
  return <p>Width: {width}</p>;
}
```

## 57: How does Suspense enable selective hydration in React 18 and later?

When React hydrates a page, a Suspense boundary that is not ready can be skipped and hydrated later. The rest of the page becomes interactive first. React also prioritizes a boundary that the user interacts with, so clicks on it are handled soon after the interaction.

## 58: What is prioritized hydration on interaction in React?

If a user clicks or focuses a part of the page that has not hydrated yet, React hydrates that Suspense boundary first and replays the event after hydration finishes. The user does not need to click twice. This is the main reason selective hydration feels faster than a single hydration pass for large pages.

## 59: How do you turn off server rendering for one component in Next.js?

Use next/dynamic with the ssr option set to false. The component is loaded and rendered only in the browser, so the server output has no markup for it. This is the simplest way to avoid a mismatch with a component that depends on the browser, but it also removes the component from the first HTML.

```jsx
import dynamic from "next/dynamic";

const Map = dynamic(() => import("../components/Map"), { ssr: false });

export default function Page() {
  return <Map />;
}
```

## 60: How does Astro hydrate each island?

Each island is a separate root in the HTML, and Astro adds a custom element around it with the component's props serialized as attributes. Each island has its own client directive, so one island can hydrate on load while another waits until it is visible. Islands do not depend on each other to hydrate.

## 61: How do you pass props to an Astro island?

Props are serialized into the HTML so the client can read them when the island hydrates. Props must be serializable, which means plain data such as strings, numbers, arrays and objects. You cannot pass functions. For behavior, the island should own its handler or receive events from a shared store.

## 62: How do Astro islands share state?

Islands are isolated, so they need a shared store to communicate. A common choice is nanostores, a small store library that works across frameworks. Each island subscribes to the store, and when one island writes a value, the others update. Custom DOM events are another option for simple one-way messages.

## 63: What is an Astro server island?

A server island is an Astro component that is rendered on the server after the rest of the page. You mark it with the server:defer directive. Astro sends the page with a placeholder, then requests the island separately and inserts the result. Server islands let slow or personalized parts of a page load without blocking the static shell.

```astro
---
import UserMenu from '../components/UserMenu.astro';
import Skeleton from '../components/Skeleton.astro';
---
<UserMenu server:defer>
  <Skeleton slot="fallback" />
</UserMenu>
```

## 64: What are the limits on props for Astro server islands?

Props for a server island go into the request, so they must be serializable and small. Functions cannot be passed. Props are sent in the query string of a GET request, and if the URL gets longer than about 2 KB, Astro switches to POST. Prerendered pages cannot pass query parameters as props.

## 65: What is the fallback slot in a server island?

The fallback slot holds the content that the browser shows while the server island is loading. It is passed as a child element with slot="fallback". This keeps the layout stable and avoids a jump when the real content arrives.

## 66: Why should you not put client directives on .astro components?

.astro components render only to HTML and have no client runtime. A client directive only works on a UI framework component, such as React, Vue, Svelte or Solid. If you need interactivity inside an Astro component, move the interactive part into a framework component and use the directive there.

## 67: What is the Fresh rule for islands and props?

In Fresh, the props passed from a route or page to an island must be serializable, because they are sent to the browser in the page HTML. The server sends those props inside the page so the browser can hydrate the island with the same values. Keep island props small and never put secrets in them.

## 68: What are useSignal and useStore in Qwik?

useSignal creates a reactive value in a Qwik component, and useStore creates a reactive object. Both are serializable, so Qwik can save their values into the HTML and restore them in the browser without rerunning the component on load. Reading the value in JSX subscribes the component to changes.

```tsx
import { component$, useSignal } from "@builder.io/qwik";

export default component$(() => {
  const count = useSignal(0);
  return (
    <button onClick$={() => count.value++}>Clicked {count.value} times</button>
  );
});
```

## 69: What is the difference between useTask$ and useVisibleTask$ in Qwik?

useTask$ runs on the server during render and again in the browser when its tracked values change. useVisibleTask$ runs only in the browser, after the component becomes visible. Use useVisibleTask$ for browser-only work such as a chart library, because it never runs on the server.

## 70: How does onClick$ work in Qwik?

onClick$ registers a handler that Qwik saves in the HTML as a reference. The handler's code is not loaded until the user clicks the element. When the user clicks, Qwik downloads the small chunk that contains the handler and runs it. This is why a Qwik page can be interactive without downloading the whole app first.

## 71: What is a QRL in Qwik?

A QRL (Qwik resource locator) is a reference to a lazy-loaded piece of code. The optimizer creates QRLs for functions marked with $. The QRL is serialized into the HTML, and Qwik loads the code behind it when that code is first needed.

## 72: What must be true of values a Qwik closure captures?

A Qwik closure that is serialized into HTML can only capture serializable values, such as primitives, plain objects, arrays, signals and stores. Capturing a non-serializable value, like a DOM node or a function created outside the closure, causes an error or breaks resumability. Qwik's dev tools show a warning when this happens.

## 73: How do you enable hydration in Angular?

Angular enables hydration with provideClientHydration in the application config for the client. For server rendering, the server app config uses the same provider through the server bootstrap. Enabling it lets Angular reuse the server DOM instead of rendering the app again from scratch.

## 74: What does @defer (on viewport) do in Angular?

The on viewport trigger loads the deferred block's code and renders it when the placeholder enters the viewport. You can add an optional element reference to watch a specific element. Angular uses an IntersectionObserver for this trigger.

```html
@defer (on viewport) {
<app-chart />
} @loading (minimum 300ms) {
<p>Loading chart...</p>
}
```

## 75: What do the placeholder, loading and error blocks do in an Angular defer block?

The placeholder block shows content before the trigger fires. The loading block shows while the deferred code is being downloaded and rendered. The error block shows if the download fails. Together they let you keep the layout stable and handle network failures in a deferred section.

## 76: What are the hydrate triggers in Angular incremental hydration?

Incremental hydration adds hydrate triggers to @defer blocks. The main ones are hydrate on idle, hydrate on viewport, hydrate on interaction, hydrate on hover, hydrate on immediate, hydrate on timer and hydrate when a condition is true. The defer block's server-rendered content stays in place until its trigger fires.

## 77: How do you combine triggers in an Angular defer block?

Put a semicolon between triggers inside the parentheses. The block hydrates when any one of them fires. For example, a block can hydrate when it is visible or when the user hovers on it.

```html
@defer (on viewport; hydrate on hover) {
<app-product-gallery />
}
```

## 78: What does hydrate never do in Angular?

hydrate never tells Angular to keep the server-rendered content of a defer block as static HTML and never hydrate it. The block has no event listeners and cannot respond to input. It is useful for static sections such as footers, article bodies and read-only tables that do not need JavaScript.

## 79: What is withNoIncrementalHydration in Angular?

withNoIncrementalHydration is a feature option you can pass to provideClientHydration to turn off incremental hydration. Angular then hydrates the whole app in one pass, even if your templates contain hydrate triggers. Teams use it to compare behavior when they debug hydration.

## 80: What is the difference between hydrate on interaction and hydrate on hover in Angular?

Hydrate on interaction fires on a click, a tap or a keypress inside the block. Hydrate on hover fires when the pointer enters the block, using mouse events, and also when the block receives focus. Hover is quicker for desktop users, but it does nothing on touch devices unless focus or a tap also occurs.

## 81: Why does a third-party DOM change break Angular hydration?

Angular expects the server DOM to match its component tree. If a third-party script such as a tag manager or an injected widget inserts or removes nodes before hydration, the count and order of nodes differ. Angular reports a mismatch and re-renders the component. Keep such scripts out of the hydrated subtree or mark the component with ngSkipHydration.

## 82: How does Vue 3.5 do lazy hydration?

Vue 3.5 lets an async component choose when to hydrate. You pass a hydrate strategy in defineAsyncComponent, such as hydrateOnIdle or hydrateOnVisible. Until the strategy fires, Vue leaves the server-rendered markup in place and does not attach the component's listeners.

```javascript
import { defineAsyncComponent, hydrateOnIdle } from "vue";

const Comments = defineAsyncComponent({
  loader: () => import("./Comments.vue"),
  hydrate: hydrateOnIdle(),
});
```

## 83: What does hydrateOnVisible do in Vue?

hydrateOnVisible hydrates an async component when its placeholder enters the viewport. It uses an IntersectionObserver and accepts observer options such as rootMargin, so you can start hydration a little before the component is visible.

```javascript
import { defineAsyncComponent, hydrateOnVisible } from "vue";

const Footer = defineAsyncComponent({
  loader: () => import("./Footer.vue"),
  hydrate: hydrateOnVisible({ rootMargin: "200px" }),
});
```

## 84: What does hydrateOnInteraction do in Vue?

hydrateOnInteraction waits for a chosen event on the component, such as click or focus, before it hydrates. Until then, the server markup stays as it is. Use it for a control that is not needed right away but should respond the first time a user touches it.

## 85: What does hydrateOnMediaQuery do in Vue?

hydrateOnMediaQuery hydrates an async component only when a CSS media query matches. It works the same way as the Astro client:media directive. A desktop-only sidebar can skip hydration on phones, which saves JavaScript work on small screens.

## 86: What is the RSC payload?

The RSC payload is a serialized description of the server component tree. It contains the rendered output of server components and placeholders for client components, plus their props. The browser reads the payload and builds the React tree, and it hydrates only the client components that appear in it.

## 87: What is the boundary between server and client components?

The boundary is the import of a file marked with 'use client'. Everything above that import runs on the server. Client components can import other client components, and they can receive server-rendered children as props, but a client component cannot import a server component directly.

## 88: What props can a server component pass to a client component?

Props that cross the boundary must be serializable. This includes strings, numbers, booleans, plain objects, arrays, Dates, Maps, Sets and React elements. Functions cannot cross the boundary unless they are Server Actions, which are marked with 'use server'. Passing a class instance or a function that closes over server state is an error.

## 89: How do React Server Components differ from SSR?

SSR renders the whole app to HTML on the server, and the client then hydrates all of it. RSC renders a component tree to a serialized payload. Server components are never hydrated because they have no client code. Only client components run in the browser, so RSC lowers the JavaScript cost even when the page is interactive.

## 90: What is the trade-off between resumability and hydration?

Hydration runs the component tree again in the browser, which is simple to reason about but costs time on slow devices. Resumability skips that pass, which cuts startup cost, but it needs the framework to serialize state and handlers carefully. Qwik code also has to follow rules such as only capturing serializable values, which adds constraints for developers.

## 91: How do you hydrate a third-party widget inside an island?

Create the widget in a useEffect or onMount callback, not during render, so it runs only in the browser. The server renders a placeholder element with a stable ID, and the effect fills it in after hydration. Clean up the widget in the effect's return function to avoid leaks.

## 92: Why do browser extensions cause hydration errors?

Extensions can inject elements, change attributes or rewrite text in the page before hydration. The DOM no longer matches the server HTML, so the framework reports a mismatch. Test the page in a clean profile or incognito window to find out whether an extension is the cause.

## 93: How does invalid HTML nesting cause a mismatch?

The browser's HTML parser fixes invalid nesting, such as a div inside a p or a table row outside a table. The server markup then differs from what the framework built in memory. For example, React renders a div inside a p, but the browser moves the div out, so the DOM no longer matches. Keep your markup valid HTML.

## 94: How do CSS-in-JS libraries affect hydration?

Some CSS-in-JS libraries generate class names or inject style tags at runtime. If the server and client generate different class names or insert styles in a different order, the markup can differ. Most current libraries support server rendering with a stable hash or extraction step, so check your library's SSR guide.

## 95: How do you test for hydration mismatches in CI?

Load the page in a headless browser with a tool like Playwright. Collect console errors, and fail the test when a hydration warning appears. Compare the server HTML with the DOM after hydration when the markup should not change. Run the same test in development mode, because warnings are stripped from production builds.

```javascript
import { test, expect } from "@playwright/test";

test("home page has no hydration errors", async ({ page }) => {
  const errors = [];
  page.on("console", (msg) => {
    if (msg.type() === "error") errors.push(msg.text());
  });
  await page.goto("http://localhost:3000/");
  await page.waitForLoadState("networkidle");
  expect(errors.filter((e) => /hydrat/i.test(e))).toEqual([]);
});
```

## 96: How do you measure the cost of hydration?

Use the Chrome DevTools Performance panel to find long tasks during the hydration window. The Performance API can also mark the start and end of hydration in your code with performance.mark and performance.measure. Real user monitoring with a library that reports INP helps you see the cost on real devices.

## 97: How do islands fit with progressive enhancement?

A static island that uses a plain HTML form works before any JavaScript loads. The form submits to the server and the page reloads. When the island hydrates, it can intercept the submit and make the request in the background. The page works at each stage, which is the goal of progressive enhancement.

## 98: How do you choose which components should be islands?

Make a component an island when it needs state or event handling and does not depend on the rest of the page. Keep content, layout and navigation static when they do not change after the server renders them. A useful rule is to measure how much JavaScript the component adds and whether the user needs it right away.

## 99: When should you use hydrateRoot instead of createRoot?

Use hydrateRoot when the container already holds HTML that the server rendered for the same component tree. Use createRoot when there is no server HTML, or when the page is client-only. Using createRoot on server markup throws the markup away and renders again, which causes a flash and loses the work of the server pass. ReactDOM.render and ReactDOM.hydrate were removed in React 19, so use these two root APIs instead.

## 100: What happens to a page's cache when hydration is stale?

A cached HTML response may hold data that is older than the JavaScript that runs after it. If the client expects new props, a mismatch can appear. Deploy the HTML and its JavaScript chunks together, or keep old chunks online until old pages are gone. When a chunk fails to load after a deploy, a reload usually fixes it, and many frameworks let you catch that error to trigger the reload.

# Advanced Questions (101-150)

## 101: How does React match server markup during hydration?

React walks the fiber tree and the DOM in parallel. For each element it expects, it takes the next DOM node of the same type and reuses it, attaching props and event listeners. Text is matched by content, and React checks attributes in development. If the next node does not fit, React records a mismatch for that subtree.

## 102: What does React do after a hydration mismatch?

React throws away the server output for the nearest Suspense boundary and renders that part on the client. If there is no boundary, the whole root is re-rendered. React reports the problem through onRecoverableError, and the page keeps working. The server HTML for the affected part is lost, which can cause a visible flash.

## 103: Why does React fall back to the nearest Suspense boundary on mismatch?

A Suspense boundary is a unit React can hydrate and render on its own, so it is the smallest safe place to recover. If the mismatch is inside a boundary, React only re-renders that boundary. Without a boundary, the recovery has to go up to the root, which is more costly and removes more server output.

## 104: How does React replay events that happen before hydration?

React records discrete events, such as clicks and key presses, that target a dehydrated Suspense boundary during hydration. It attaches listeners at the root to capture them. When the target boundary hydrates, React replays the queued events in order. This makes the page feel responsive even when hydration is not finished.

## 105: What is the difference between onShellReady and onAllReady in renderToPipeableStream?

onShellReady fires when the app shell, the part outside any unresolved Suspense boundary, is ready to send. onAllReady fires when all Suspense boundaries have resolved, which is the point where the whole HTML is complete. Start sending on onShellReady for streaming. Waiting for onAllReady gives you the complete HTML in one response, which is simpler for bots and for pages where a streamed shell would look wrong.

```javascript
import { renderToPipeableStream } from "react-dom/server";

function handleRequest(req, res) {
  const { pipe } = renderToPipeableStream(<App />, {
    bootstrapScripts: ["/client.js"],
    onShellReady() {
      res.setHeader("Content-Type", "text/html");
      pipe(res);
    },
    onError(error) {
      console.error(error);
    },
  });
}
```

## 106: How does streaming SSR work in edge runtimes?

Edge runtimes use Web Streams, so React provides renderToReadableStream instead of the Node pipe API. The function returns a stream that you pass to the response. The stream resolves the shell first and sends Suspense content as it becomes ready, the same as the Node version.

## 107: What does the bootstrap script do during hydration?

The bootstrap script loads the client bundle that runs hydrateRoot. Streaming SSR can put the script at the end of the stream, or insert Suspense content with small inline scripts that swap the placeholder HTML. A missing or late script delays hydration even if the HTML is already visible. Keep the scripts stable and cacheable.

## 108: How do you choose the granularity of islands?

A large island keeps more state together and needs less coordination, but it ships more JavaScript and hydrates more at once. Many small islands reduce the code for each one, but they need shared state and add a little overhead for each root. A practical rule is to put one island around each independent interactive feature, such as a cart widget or a filter panel, and keep the static content around it.

## 109: How many islands is too many on one page?

There is no fixed number. The cost comes from each framework runtime, each island's code and the work to hydrate it. Pages with dozens of islands from one framework usually share a single runtime and do fine. Pages with many islands from several frameworks pay for each runtime, so reduce the number of frameworks first.

## 110: How do server islands avoid request waterfalls?

Astro server islands are requested separately from the page, and the browser sends the requests in parallel when the page loads. This means a slow personalized block does not delay the static shell or the other islands. The cost is one extra request per island, so combine small islands when you can.

## 111: How does caching apply to Astro server islands?

Each server island response is a separate HTTP response, so its caching headers apply to that island alone. A personalized island should send private or no-store caching headers, while a shared island can use a longer cache. Because props go into the request, cache keys depend on the props too.

## 112: How does Qwik load code after the server render?

The optimizer splits the app into many small chunks, one for each lazy boundary. The server serializes the state, handlers and QRL references into the HTML. When a user triggers a handler, Qwik loads the chunk that holds that handler, and it can also prefetch likely chunks in the background so the first click feels fast.

## 113: What are the trade-offs of Qwik's fine-grained lazy loading?

Fine-grained loading means the initial JavaScript is small and the browser loads only what each interaction needs. The trade-off is more requests, and the need to design components so their state stays serializable. Large graphs of objects, closures over non-serializable values or many tiny chunks can make Qwik apps slower than expected.

## 114: How do you avoid eager work in Qwik components?

Put browser-only work in useVisibleTask$ or inside an event handler, not in useTask$ or the component body. Keep DOM access out of render. Qwik runs the component body on the server and the browser resumes from serialized state, so code in the body must not depend on browser APIs.

## 115: What are the cost trade-offs between hydration and resumability for a large app?

Hydration pays a large one-time cost to rebuild the component tree and attach listeners, and that cost grows with the page size. Resumability removes that pass, but the app still needs to download the code for each interaction, and the HTML is larger because it carries serialized state. For a page that is mostly read, resumability wins. For a complex app that runs a lot of client-side logic at startup, hydration with islands or Suspense can be simpler.

## 116: How does Angular incremental hydration know which nodes to reuse?

During server rendering, Angular adds markers to the HTML for each defer block and its content. On the client, the hydration step reads those markers to find the DOM for each block. When a trigger fires, Angular loads the deferred code, matches the block's DOM, and attaches listeners. If the markers do not match the template, Angular reports a hydration error.

## 117: Why does Angular fetch deferred code before it hydrates a block?

Hydration needs the component code to attach behavior to the DOM. A defer block's code lives in its own chunk, so the browser must download it first. The trigger decides when this download starts. Hydrate on interaction still needs the code for the block before the first click can be processed, so prefetch triggers help reduce the wait.

## 118: What is the HTTP transfer cache in Angular?

The HTTP transfer cache stores the responses of HTTP requests made during server rendering and sends them to the browser inside the HTML. When the client makes the same request during hydration, Angular reads the stored response instead of calling the server again. This avoids a second request for data that the page already has.

## 119: How does event replay work in Angular?

During hydration, clicks and other events can happen on elements that have not hydrated yet. Angular's event replay records these events on the page, and after the relevant component hydrates it replays them. This gives users a response even when they act before hydration finishes.

## 120: What does ngSkipHydration cost, and when is it the wrong choice?

ngSkipHydration removes the server DOM for the component and renders it again on the client. This can cause a flash of content and layout shift, and it loses the benefit of the server pass. It is a good choice for a component that the server cannot render accurately, such as one that depends on a browser-only API. It is a poor choice for a large section of the page, where the mismatch should be fixed at the source.

## 121: How do you design a product page where the price depends on the user's location?

Render the price on the server using the location from the request, such as a country header or a cookie, so the server output and the client's first pass match. Keep the rest of the page static and make the price an island only if the user can change the location. Avoid reading geolocation in the first client pass, because the server cannot know it and the result would differ from the HTML.

## 122: How would you split a dashboard into islands?

Keep the page shell, navigation and static headings as HTML. Make each chart an island that hydrates when visible, and make filters an island with client:load because they change the other islands. Pass the filter state through a shared store so each chart updates without a page reload. Charts that need a large library can use client:only if they cannot render on the server.

## 123: How would you migrate a React single-page app to islands?

Start by finding parts of the page that have little interactivity, such as headers, articles and footers, and move them to static HTML rendered on the server. Keep the interactive parts as React components and mount each as an island. Move shared state into a store that all islands can read. Measure JavaScript size and INP after each step to confirm the gains.

## 124: How do you debug a hydration mismatch that only happens in production?

Development builds show the full diff, but production builds show a short error with a minified code. Reproduce the problem by running a production build locally, then use the error handler to log the mismatched markup. Compare server output for the same request in a test, because the difference is often time-based, locale-based or caused by data that differs between the server and the client.

## 125: How do third-party tags interfere with hydration?

Tag managers, A/B testing scripts and chat widgets often insert or change nodes before the framework hydrates. The DOM then differs from the server HTML, and the framework reports a mismatch. Load these scripts after hydration, keep them outside the hydrated root, or mount them into a separate container.

## 126: What accessibility issues can occur during hydration?

When a mismatch causes a subtree to be re-rendered, focus can move or be lost, and screen readers may announce the content again. Keep the markup stable so that focus and the reading position stay put. If you use a placeholder that swaps to real content, make sure the change does not break labels or ARIA relationships.

## 127: How does hydration affect search engine indexing?

Crawlers that read the server HTML see the content without running JavaScript, so SSR, SSG and islands all help indexing. Client-only content is harder to index. A mismatch that changes text after hydration can confuse crawlers that do run scripts. Keep the important text in the server output and avoid replacing it on the client.

## 128: How does the back-forward cache affect hydrated pages?

The browser's back-forward cache can restore a page with its JavaScript state intact. Some hydration code runs again on a restored page, and some does not. Pages that use the unload event or that hold open connections may be excluded from the cache. Test navigation with the back button, and handle the pageshow event if your code needs to react to a restored page.

## 129: How do Astro view transitions interact with islands?

View transitions swap the page content without a full reload. Islands in the new page hydrate again, so their state resets unless you mark them to persist. Astro's transition:persist directive keeps an element and its island state across navigations. Use it for media players and other controls that must not restart.

## 130: Why must secrets never be passed as island props?

Props for islands and client components are serialized into the HTML or the RSC payload, so anyone who views the page source can read them. Any value in props must be safe to publish. Keep API keys, session tokens and private data on the server, and let the server handle the calls that need them.

## 131: How do serialized props affect page weight?

Every prop is written into the HTML or payload, and the browser must parse it. Large arrays or deeply nested objects can add a lot of bytes and slow down the first load. Send only the fields the island needs, and fetch the rest from the client when the user asks for it.

## 132: How do you avoid memory leaks in hydrated components?

Remove event listeners, timers and subscriptions in the cleanup function of the effect or lifecycle hook that created them. A subscription that outlives its component keeps the component and its DOM in memory. Check the browser's memory panel after navigating between pages, because a leak in an island often shows up only after several route changes.

## 133: How does development mode differ from production for hydration?

Development builds run extra checks, print warnings and show full error diffs. Production builds skip those checks, so a mismatch may go unnoticed or cause a silent re-render. Test hydration in a production build before you ship, because a page can look correct in development and still fail in production.

## 134: How do low-end devices affect hydration?

A low-end phone runs JavaScript more slowly, so the hydration pass takes longer and blocks input for more time. Long tasks during hydration raise INP for the first interaction. Test with CPU throttling in DevTools, and reduce the work done during hydration by making fewer islands hydrate at once.

## 135: How do you measure INP for hydrated pages?

Use the web-vitals library or the Performance API's event timing to collect INP from real users. The library can attribute slow interactions to the element or script that caused them. Compare INP before and after you move a component to an island, and watch for slow events that happen during hydration.

## 136: How would you choose between Astro, Fresh, Qwik and a full SPA for a content-heavy site?

For a content site with a few interactive widgets, Astro or Fresh is a good fit because most of the page is static HTML. Qwik suits apps where interactions are many but each one is small, and where the team accepts its programming model. A full SPA is simpler for a dashboard-style app with heavy client state. Pick the tool that matches the page mix, and measure JavaScript and INP before you commit.

## 137: How do bundlers help islands stay small?

Bundlers tree-shake unused exports and split code by dynamic import. Astro and Fresh build each island as its own entry, so only its dependencies are included. Server-only imports, such as database clients, must stay out of the island's import graph, or the bundle grows and may leak server code.

## 138: How does hydration work across multiple roots or micro frontends?

Each micro frontend can have its own root, and each root hydrates separately. Roots must not share the same DOM container, and they should avoid assuming the other roots have hydrated. Shared state, such as the logged-in user, should come from a common store that is hydrated before the roots read it.

## 139: How does hydration work with edge-rendered personalized pages?

An edge function can render a personalized shell and inject user data into the HTML. The client must hydrate with the same data the edge used, or the markup will differ. Pass the personalization data as serializable props or in a cookie, and keep the client's first pass consistent with the edge output.

## 140: How does hydration affect layout stability?

If the server output and the hydrated output differ in size, the page can shift when hydration finishes. This shows up as a layout shift in Cumulative Layout Shift. Reserve space for islands with CSS, such as a fixed height or an aspect ratio, and match the placeholder's size to the final component.

## 141: What causes hydration waterfalls with nested Suspense boundaries?

If a child boundary depends on a parent boundary, React has to hydrate the parent first, then the child. Each boundary that waits for another adds a delay before the child can become interactive. Flatten the boundaries when their content is independent, so they can hydrate in parallel.

## 142: How do you avoid hydrating the same state twice?

When the server sends state in the HTML and the client also fetches it, the page can render twice with different values. Use the server state as the initial value, and fetch only when the data is stale. Frameworks such as Next.js and Nuxt provide ways to read data from the server payload during hydration.

## 143: How do you isolate errors in one island so the page keeps working?

Wrap each island in an error boundary so a crash affects only that island. React uses error boundaries and Angular uses the @error block in @defer. Astro islands fail independently, so an error in one does not stop the others from hydrating. Log the error and show a fallback in place of the broken island.

## 144: How does streaming interact with script order during hydration?

When the server streams HTML, the bootstrap scripts must load after the markup they need. If a script runs before its target is in the DOM, hydration can fail or wait. Frameworks handle this with inline scripts that replace placeholders as content arrives. When you write custom streaming code, keep the order of the HTML and the scripts consistent.

## 145: When is partial hydration a poor fit?

Partial hydration works best when most of the page is static. A page where almost every element is interactive, such as a spreadsheet or a canvas editor, gets little benefit from islands and may be simpler as a client-only app. The overhead of many islands can also outweigh the savings.

## 146: How do you test islands in isolation?

Render each island in a test runner or Storybook with its props, using the same framework and runtime. Test the server output by rendering the component to a string, and test the client by hydrating that string in a DOM environment such as jsdom or a browser. Check that the two match, and use an end-to-end test for the full page.

## 147: How do React Server Components interact with Suspense for data?

A server component can await data, and React streams the result when the promise resolves. A Suspense boundary around the component shows a fallback while it waits. The client receives the fallback first and the real content later, which avoids blocking the whole page on one slow query.

## 148: How do you decide between islands, RSC and a full client app for a new project?

Pick islands for content-heavy sites where most of the page is static. Pick RSC when the app is built on React and needs server data access close to the components, with client components only for interactive parts. Pick a full client app when the product is a tool with heavy client state and little need for SEO or first-paint speed. Many teams combine these, so measure what each page needs.

## 149: How are island props serialized and read on the client in Astro?

Astro writes the props as JSON into an attribute on the island's custom element. When the island hydrates, Astro parses the attribute and passes the values to the framework component. Because the props live in the HTML, the props must survive a round trip through JSON, which rules out functions, class instances and undefined values inside objects.

## 150: How would you hydrate a checkout page where the form must work right away?

Hydrate the form and payment controls with client:load or hydrate on immediate, because users need them as soon as the page appears. Keep the order summary and marketing content static or deferred. Make sure the form also works as a plain HTML form before hydration, so the submit path is safe if the script fails or loads late.
