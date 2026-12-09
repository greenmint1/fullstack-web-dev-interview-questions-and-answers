# Astro Interview Questions and Answers

_Last updated: December 9, 2026_

Astro is a web framework for content-focused sites built around islands architecture. This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The answers target Astro 6, the stable major release from March 2026, which needs Node 22 or newer.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Astro?](#1-what-is-astro)
- [2: What is islands architecture?](#2-what-is-islands-architecture)
- [3: How do you create a new Astro project?](#3-how-do-you-create-a-new-astro-project)
- [4: What do the main Astro commands do?](#4-what-do-the-main-astro-commands-do)
- [5: What does a typical Astro project folder look like?](#5-what-does-a-typical-astro-project-folder-look-like)
- [6: What is an .astro file?](#6-what-is-an-astro-file)
- [7: How does file-based routing work in Astro?](#7-how-does-file-based-routing-work-in-astro)
- [8: How do you pass data into an Astro component?](#8-how-do-you-pass-data-into-an-astro-component)
- [9: Can you use React components inside an Astro project?](#9-can-you-use-react-components-inside-an-astro-project)
- [10: How do you add an integration to Astro?](#10-how-do-you-add-an-integration-to-astro)
- [11: What is a client directive?](#11-what-is-a-client-directive)
- [12: What does client:load do?](#12-what-does-clientload-do)
- [13: What does client:idle do?](#13-what-does-clientidle-do)
- [14: What does client:visible do?](#14-what-does-clientvisible-do)
- [15: What does client:only do?](#15-what-does-clientonly-do)
- [16: Does an Astro component send JavaScript to the browser?](#16-does-an-astro-component-send-javascript-to-the-browser)
- [17: What are slots in Astro?](#17-what-are-slots-in-astro)
- [18: What is a layout in Astro?](#18-what-is-a-layout-in-astro)
- [19: How do you scope styles to one Astro component?](#19-how-do-you-scope-styles-to-one-astro-component)
- [20: How do you add a client-side script to an Astro component?](#20-how-do-you-add-a-client-side-script-to-an-astro-component)
- [21: What is the Astro global object?](#21-what-is-the-astro-global-object)
- [22: What does astro.config.mjs do?](#22-what-does-astroconfigmjs-do)
- [23: Why set the site option in the config?](#23-why-set-the-site-option-in-the-config)
- [24: What is the public folder for?](#24-what-is-the-public-folder-for)
- [25: How do you link to a file in the public folder?](#25-how-do-you-link-to-a-file-in-the-public-folder)
- [26: How do you optimize an image in Astro?](#26-how-do-you-optimize-an-image-in-astro)
- [27: What is the difference between Image and Picture?](#27-what-is-the-difference-between-image-and-picture)
- [28: What is getStaticPaths used for?](#28-what-is-getstaticpaths-used-for)
- [29: What is the difference between [slug] and [...slug]?](#29-what-is-the-difference-between-slug-and-slug)
- [30: How do Markdown files work in Astro?](#30-how-do-markdown-files-work-in-astro)
- [31: What is the default output mode in Astro?](#31-what-is-the-default-output-mode-in-astro)
- [32: What does output server mean?](#32-what-does-output-server-mean)
- [33: What is an adapter?](#33-what-is-an-adapter)
- [34: How do you prerender one page in server mode?](#34-how-do-you-prerender-one-page-in-server-mode)
- [35: What is an API endpoint in Astro?](#35-what-is-an-api-endpoint-in-astro)
- [36: How do you redirect from a page in Astro?](#36-how-do-you-redirect-from-a-page-in-astro)
- [37: What is middleware in Astro?](#37-what-is-middleware-in-astro)
- [38: How does middleware pass data to a page?](#38-how-does-middleware-pass-data-to-a-page)
- [39: How do you add a global CSS file?](#39-how-do-you-add-a-global-css-file)
- [40: What does the ClientRouter component do?](#40-what-does-the-clientrouter-component-do)
- [41: How do you animate an element between pages with view transitions?](#41-how-do-you-animate-an-element-between-pages-with-view-transitions)
- [42: What does the prefetch option do?](#42-what-does-the-prefetch-option-do)
- [43: What is a content collection?](#43-what-is-a-content-collection)
- [44: Where do you define content collections in Astro 6?](#44-where-do-you-define-content-collections-in-astro-6)
- [45: How do you define a content collection?](#45-how-do-you-define-a-content-collection)
- [46: How do you get all entries from a collection?](#46-how-do-you-get-all-entries-from-a-collection)
- [47: How do you get one entry from a collection?](#47-how-do-you-get-one-entry-from-a-collection)
- [48: How do you render the body of a collection entry?](#48-how-do-you-render-the-body-of-a-collection-entry)
- [49: What is the glob loader?](#49-what-is-the-glob-loader)
- [50: What is Zod used for in Astro?](#50-what-is-zod-used-for-in-astro)

### Moderate Questions (51-100)

- [51: What are Astro Actions?](#51-what-are-astro-actions)
- [52: How do actions validate input?](#52-how-do-actions-validate-input)
- [53: How do you call an action from client code?](#53-how-do-you-call-an-action-from-client-code)
- [54: How do you connect an action to an HTML form?](#54-how-do-you-connect-an-action-to-an-html-form)
- [55: How do you load data from a custom source into a content collection?](#55-how-do-you-load-data-from-a-custom-source-into-a-content-collection)
- [56: What are live content collections?](#56-what-are-live-content-collections)
- [57: What is the difference between a build time collection and a live collection?](#57-what-is-the-difference-between-a-build-time-collection-and-a-live-collection)
- [58: How do environment variables work in Astro?](#58-how-do-environment-variables-work-in-astro)
- [59: What is the astro:env module?](#59-what-is-the-astroenv-module)
- [60: How do you add a sitemap?](#60-how-do-you-add-a-sitemap)
- [61: How do you write a custom integration?](#61-how-do-you-write-a-custom-integration)
- [62: How do you read request headers in a page?](#62-how-do-you-read-request-headers-in-a-page)
- [63: How do you work with cookies in Astro?](#63-how-do-you-work-with-cookies-in-astro)
- [64: How do you set redirects for a set of URLs in the config?](#64-how-do-you-set-redirects-for-a-set-of-urls-in-the-config)
- [65: What does the trailingSlash option do?](#65-what-does-the-trailingslash-option-do)
- [66: How do you deploy an Astro site under a sub path?](#66-how-do-you-deploy-an-astro-site-under-a-sub-path)
- [67: What does the build format option change?](#67-what-does-the-build-format-option-change)
- [68: How does i18n routing work in Astro?](#68-how-does-i18n-routing-work-in-astro)
- [69: Can you pass a function as a prop to a framework island?](#69-can-you-pass-a-function-as-a-prop-to-a-framework-island)
- [70: How do you share state between islands?](#70-how-do-you-share-state-between-islands)
- [71: What are the trade-offs of client:only?](#71-what-are-the-trade-offs-of-clientonly)
- [72: How do you hydrate a component only after the user clicks?](#72-how-do-you-hydrate-a-component-only-after-the-user-clicks)
- [73: How do you run type checks in an Astro project?](#73-how-do-you-run-type-checks-in-an-astro-project)
- [74: What is the dev toolbar?](#74-what-is-the-dev-toolbar)
- [75: Can you prerender some routes in static mode and render others on demand?](#75-can-you-prerender-some-routes-in-static-mode-and-render-others-on-demand)
- [76: How do you handle a form that posts to an endpoint instead of an action?](#76-how-do-you-handle-a-form-that-posts-to-an-endpoint-instead-of-an-action)
- [77: How do you set cache headers for a server-rendered page?](#77-how-do-you-set-cache-headers-for-a-server-rendered-page)
- [78: How do you run a script on every page after view transitions?](#78-how-do-you-run-a-script-on-every-page-after-view-transitions)
- [79: What does transition:persist do?](#79-what-does-transitionpersist-do)
- [80: What is the difference between transition:persist and transition:animate?](#80-what-is-the-difference-between-transitionpersist-and-transitionanimate)
- [81: What replaced Astro.glob?](#81-what-replaced-astroglob)
- [82: How do you configure image optimization?](#82-how-do-you-configure-image-optimization)
- [83: How do you add syntax highlighting to code blocks?](#83-how-do-you-add-syntax-highlighting-to-code-blocks)
- [84: How do you add Markdown plugins?](#84-how-do-you-add-markdown-plugins)
- [85: How do you use MDX components?](#85-how-do-you-use-mdx-components)
- [86: How do you set up Tailwind CSS in Astro?](#86-how-do-you-set-up-tailwind-css-in-astro)
- [87: How do you deploy an Astro site to a static host?](#87-how-do-you-deploy-an-astro-site-to-a-static-host)
- [88: How do you deploy an Astro site that uses server rendering?](#88-how-do-you-deploy-an-astro-site-that-uses-server-rendering)
- [89: How do you add a custom 404 page?](#89-how-do-you-add-a-custom-404-page)
- [90: How do you pass slot content into a React island?](#90-how-do-you-pass-slot-content-into-a-react-island)
- [91: How do you type locals and environment variables in TypeScript?](#91-how-do-you-type-locals-and-environment-variables-in-typescript)
- [92: What does the class:list directive do?](#92-what-does-the-classlist-directive-do)
- [93: How do you render a list in an Astro template?](#93-how-do-you-render-a-list-in-an-astro-template)
- [94: How do you rewrite a request to a different page without a redirect?](#94-how-do-you-rewrite-a-request-to-a-different-page-without-a-redirect)
- [95: How do you set SEO meta tags in a layout?](#95-how-do-you-set-seo-meta-tags-in-a-layout)
- [96: How do you add an RSS feed?](#96-how-do-you-add-an-rss-feed)
- [97: How do you test an Astro project?](#97-how-do-you-test-an-astro-project)
- [98: How do you show a loading state while server data arrives?](#98-how-do-you-show-a-loading-state-while-server-data-arrives)
- [99: What is the difference between a page and an endpoint?](#99-what-is-the-difference-between-a-page-and-an-endpoint)
- [100: How do you compare build time data fetching and request time data fetching?](#100-how-do-you-compare-build-time-data-fetching-and-request-time-data-fetching)

### Advanced Questions (101-150)

- [101: How does the Astro compiler work?](#101-how-does-the-astro-compiler-work)
- [102: How does Astro 6 use the Vite Environment API?](#102-how-does-astro-6-use-the-vite-environment-api)
- [103: What are server islands?](#103-what-are-server-islands)
- [104: How do server islands differ from client islands?](#104-how-do-server-islands-differ-from-client-islands)
- [105: How does Astro stream HTML in server mode?](#105-how-does-astro-stream-html-in-server-mode)
- [106: What are the costs of hydration?](#106-what-are-the-costs-of-hydration)
- [107: How do you set up caching for a server-rendered site behind a CDN?](#107-how-do-you-set-up-caching-for-a-server-rendered-site-behind-a-cdn)
- [108: When should you prerender and when should you render on demand?](#108-when-should-you-prerender-and-when-should-you-render-on-demand)
- [109: What are the trade-offs of live content collections?](#109-what-are-the-trade-offs-of-live-content-collections)
- [110: How does the content layer store and update entries?](#110-how-does-the-content-layer-store-and-update-entries)
- [111: What is the Content Security Policy API in Astro 6?](#111-what-is-the-content-security-policy-api-in-astro-6)
- [112: How do you keep secrets safe in an Astro project?](#112-how-do-you-keep-secrets-safe-in-an-astro-project)
- [113: Why do you need to validate params and input on the server?](#113-why-do-you-need-to-validate-params-and-input-on-the-server)
- [114: How does sequence() help with middleware?](#114-how-does-sequence-help-with-middleware)
- [115: How do you protect pages with middleware?](#115-how-do-you-protect-pages-with-middleware)
- [116: What does an adapter do at runtime?](#116-what-does-an-adapter-do-at-runtime)
- [117: What limits do edge runtimes impose on Astro code?](#117-what-limits-do-edge-runtimes-impose-on-astro-code)
- [118: What did the Astro 6 dev server change?](#118-what-did-the-astro-6-dev-server-change)
- [119: How does Astro split JavaScript between islands?](#119-how-does-astro-split-javascript-between-islands)
- [120: How do you reduce the HTML payload of a page?](#120-how-do-you-reduce-the-html-payload-of-a-page)
- [121: What happens when you use several frameworks on one page?](#121-what-happens-when-you-use-several-frameworks-on-one-page)
- [122: What is checkOrigin in Astro?](#122-what-is-checkorigin-in-astro)
- [123: How do you design i18n for a large site?](#123-how-do-you-design-i18n-for-a-large-site)
- [124: How do you get incremental regeneration in Astro?](#124-how-do-you-get-incremental-regeneration-in-astro)
- [125: What breaking changes should you check when you move from Astro 5 to Astro 6?](#125-what-breaking-changes-should-you-check-when-you-move-from-astro-5-to-astro-6)
- [126: How would you handle a blog with ten thousand posts?](#126-how-would-you-handle-a-blog-with-ten-thousand-posts)
- [127: How would you show live prices on a mostly static product page?](#127-how-would-you-show-live-prices-on-a-mostly-static-product-page)
- [128: How would you move a React single page app to Astro?](#128-how-would-you-move-a-react-single-page-app-to-astro)
- [129: How would you build a protected dashboard?](#129-how-would-you-build-a-protected-dashboard)
- [130: How would you serve many tenants on subdomains?](#130-how-would-you-serve-many-tenants-on-subdomains)
- [131: How would you optimize an image-heavy marketing site?](#131-how-would-you-optimize-an-image-heavy-marketing-site)
- [132: How would you manage environment variables across preview and production?](#132-how-would-you-manage-environment-variables-across-preview-and-production)
- [133: How would you add spam protection to a contact form?](#133-how-would-you-add-spam-protection-to-a-contact-form)
- [134: How would you keep a large MDX site fast?](#134-how-would-you-keep-a-large-mdx-site-fast)
- [135: How would you rebuild only the changed pages when content changes?](#135-how-would-you-rebuild-only-the-changed-pages-when-content-changes)
- [136: How would you debug a hydration mismatch?](#136-how-would-you-debug-a-hydration-mismatch)
- [137: How would you set up SEO for a large site?](#137-how-would-you-set-up-seo-for-a-large-site)
- [138: How do you keep accessibility when view transitions are on?](#138-how-do-you-keep-accessibility-when-view-transitions-are-on)
- [139: How do you split code for pages that use a heavy library?](#139-how-do-you-split-code-for-pages-that-use-a-heavy-library)
- [140: How do you share UI components across two Astro apps in a monorepo?](#140-how-do-you-share-ui-components-across-two-astro-apps-in-a-monorepo)
- [141: How do trailing slash settings cause duplicate content?](#141-how-do-trailing-slash-settings-cause-duplicate-content)
- [142: What goes wrong with the base option and links?](#142-what-goes-wrong-with-the-base-option-and-links)
- [143: Why is Astro.url wrong behind a proxy, and how do you fix it?](#143-why-is-astrourl-wrong-behind-a-proxy-and-how-do-you-fix-it)
- [144: How do you avoid redirect loops with middleware and auth?](#144-how-do-you-avoid-redirect-loops-with-middleware-and-auth)
- [145: How would you set up a testing strategy for an Astro project?](#145-how-would-you-set-up-a-testing-strategy-for-an-astro-project)
- [146: How do you log useful information from an Astro server?](#146-how-do-you-log-useful-information-from-an-astro-server)
- [147: When would you choose Astro over Next.js?](#147-when-would-you-choose-astro-over-nextjs)
- [148: How do you write a custom loader for an API with change detection?](#148-how-do-you-write-a-custom-loader-for-an-api-with-change-detection)
- [149: How should you handle deprecations between Astro versions?](#149-how-should-you-handle-deprecations-between-astro-versions)
- [150: When would you not use islands architecture?](#150-when-would-you-not-use-islands-architecture)

---

# Easy Questions (1-50)

## 1: What is Astro?

Astro is a web framework for content-focused sites such as blogs, documentation and marketing pages. It renders most pages to plain HTML at build time and sends little or no JavaScript to the browser by default. Interactive parts can be added where you need them, and they load their own JavaScript.

## 2: What is islands architecture?

Islands architecture means a page is mostly static HTML with small, isolated interactive components called islands. Each island hydrates on its own, so only the parts that need JavaScript ship it. Astro uses this model by default.

## 3: How do you create a new Astro project?

Run `npm create astro@latest` and follow the prompts. Then move into the project folder and run `npm run dev` to start the dev server.

## 4: What do the main Astro commands do?

`astro dev` starts a dev server with hot reloading. `astro build` writes the production output to the dist folder. `astro preview` serves that build locally so you can test it before you deploy.

## 5: What does a typical Astro project folder look like?

The src/pages folder holds routes, src/components holds reusable components, and src/layouts holds page wrappers. The public folder holds static files that are copied as they are, and astro.config.mjs holds the project settings. Projects that use content collections also have src/content.config.ts.

## 6: What is an .astro file?

An .astro file is a component with two parts. The optional frontmatter sits between two `---` lines and holds server-side JavaScript or TypeScript. The template below it uses HTML-like markup with expressions in curly braces. The frontmatter never runs in the browser.

```astro
---
const title = "Hello";
---
<h1>{title}</h1>
```

## 7: How does file-based routing work in Astro?

Each file in src/pages becomes a route. The file src/pages/index.astro maps to /, src/pages/about.astro maps to /about, and src/pages/blog/first.md maps to /blog/first. Nested folders create nested URLs.

## 8: How do you pass data into an Astro component?

Pass props as attributes in the parent, then read them in the child with Astro.props. In TypeScript you usually describe the props with an interface.

```astro
---
interface Props {
  title: string;
}
const { title } = Astro.props;
---
<h2>{title}</h2>
```

Use it like this: `<Card title="Hi" />`.

## 9: Can you use React components inside an Astro project?

Yes. Add the React integration with `npx astro add react`, then import your .jsx or .tsx components into an .astro file. They render to HTML at build time, and they only hydrate in the browser if you add a client directive.

## 10: How do you add an integration to Astro?

Run `npx astro add <name>`, for example `npx astro add react`. The command installs the package and updates astro.config.mjs for you. You can also add integrations by hand in the integrations array of defineConfig.

## 11: What is a client directive?

A client directive tells Astro when to hydrate a framework component in the browser. The main ones are client:load, client:idle, client:visible, client:media and client:only. A framework component without a directive is rendered to HTML and never hydrated.

## 12: What does client:load do?

It hydrates the component as soon as the page loads. Use it for UI that must work right away, such as a menu toggle that the user sees first.

## 13: What does client:idle do?

It hydrates the component after the browser has finished its current work and is idle. Astro uses requestIdleCallback for this. It suits widgets that are not urgent.

## 14: What does client:visible do?

It hydrates the component when it scrolls into the viewport. This works well for components lower on the page, such as a comment form or a chart that sits below the fold.

## 15: What does client:only do?

It skips server rendering and renders the component only in the browser. You must name the framework, for example `client:only="react"`. Use it when the component depends on browser-only APIs such as window or localStorage.

## 16: Does an Astro component send JavaScript to the browser?

No. Astro components render to HTML and CSS during the build or on the server. Only framework components with a client directive send JavaScript. Client scripts in a `<script>` tag are also sent, because the browser must run them.

## 17: What are slots in Astro?

Slots let a parent pass content into a layout or component. The default slot is `<slot />`. A named slot looks like `<slot name="footer" />`, and the parent fills it with an element that has `slot="footer"`.

## 18: What is a layout in Astro?

A layout is a component that wraps pages with the shared parts of a page, such as the head, the header and the footer. It holds a `<slot />` where each page puts its own content.

## 19: How do you scope styles to one Astro component?

Put a `<style>` tag in the component. Astro scopes those styles to the component by default, so they do not leak to other parts of the page. Add `is:global` to the tag when you want global styles.

## 20: How do you add a client-side script to an Astro component?

Add a `<script>` tag. Astro bundles and processes it, and it runs in the browser. If you add `is:inline`, Astro leaves the script as written and skips processing.

## 21: What is the Astro global object?

Astro gives each component and endpoint an Astro object. It includes Astro.props, Astro.params, Astro.url, Astro.request, Astro.cookies, Astro.locals and the Astro.redirect() helper. The fields you can use depend on the route and output mode.

## 22: What does astro.config.mjs do?

It holds the project settings, such as the site URL, the output mode, the adapter, integrations, Markdown options, redirects and Vite options. You write it with the defineConfig helper.

```js
import { defineConfig } from "astro/config";

export default defineConfig({
  site: "https://example.com",
});
```

## 23: Why set the site option in the config?

The site option is the full URL of your deployed site. Astro uses it to build absolute URLs for things like sitemaps, canonical links and RSS feeds. You can read it at runtime with Astro.site.

## 24: What is the public folder for?

The public folder holds files that Astro copies to the output without changing them. Typical files are favicon.svg, robots.txt and images that you link by their root path. Files imported from src are processed, but files in public are not.

## 25: How do you link to a file in the public folder?

Use a root path in your markup, for example `<img src="/logo.svg" alt="Logo" />`. Do not import it, because public files are not processed by Astro.

## 26: How do you optimize an image in Astro?

Use the Image component from astro:assets and import the image from src. Astro then resizes and converts it at build time.

```astro
---
import { Image } from 'astro:assets';
import hero from '../assets/hero.jpg';
---
<Image src={hero} alt="A mountain lake" />
```

## 27: What is the difference between Image and Picture?

Image outputs one img element. Picture outputs a picture element with several image formats and a fallback. Use Picture when you want a modern format such as AVIF or WebP with a fallback for older browsers.

## 28: What is getStaticPaths used for?

It tells Astro which pages to generate for a dynamic route such as src/pages/blog/[slug].astro. It returns an array of objects with params for the route and props that the page can read.

```astro
---
export async function getStaticPaths() {
  return [
    { params: { slug: 'first-post' }, props: { title: 'First post' } },
    { params: { slug: 'second-post' }, props: { title: 'Second post' } },
  ];
}
const { title } = Astro.props;
---
<h1>{title}</h1>
```

## 29: What is the difference between [slug] and [...slug]?

The [slug] form matches one path segment. The rest form [...slug] matches any number of segments, so /docs/a/b/c can match one route. The value is an array in the rest form.

## 30: How do Markdown files work in Astro?

Any .md file in src/pages becomes a route and is rendered to HTML. Its frontmatter, the block of YAML at the top between `---` lines, is available as metadata. For components inside Markdown you need MDX, which comes from the @astrojs/mdx integration.

## 31: What is the default output mode in Astro?

The default is static. Astro builds every page to an HTML file at build time, and you can host those files on any static host. You can change it to server mode with the output option.

## 32: What does output server mean?

In server mode, Astro renders pages on demand on a server for each request. You need an adapter for your host. A route can still be prerendered by exporting `prerender = true` from it.

## 33: What is an adapter?

An adapter connects Astro's server output to a hosting platform such as Node, Vercel, Netlify or Cloudflare. You install the adapter package and pass it to the adapter option.

```js
import { defineConfig } from "astro/config";
import node from "@astrojs/node";

export default defineConfig({
  output: "server",
  adapter: node({ mode: "standalone" }),
});
```

## 34: How do you prerender one page in server mode?

Export a constant from the page file. Set it to true to build that page to static HTML, or to false to render it on every request.

```astro
---
export const prerender = true;
---
<h1>About us</h1>
```

## 35: What is an API endpoint in Astro?

An endpoint is a .js or .ts file in src/pages that exports functions named after HTTP methods, such as GET or POST. Each function receives a context object and returns a Response.

```ts
// src/pages/api/hello.ts
export async function GET({ url }) {
  return new Response(JSON.stringify({ hello: url.searchParams.get("name") }), {
    headers: { "Content-Type": "application/json" },
  });
}
```

## 36: How do you redirect from a page in Astro?

Return `Astro.redirect()` from the frontmatter. You can pass a status code as the second argument, for example `return Astro.redirect('/login', 302);`.

## 37: What is middleware in Astro?

Middleware is code that runs before Astro handles a request. You create src/middleware.js or src/middleware.ts and export an onRequest function. It receives the context and a next function, and it can change the request or the response.

## 38: How does middleware pass data to a page?

It stores values on context.locals. Pages and endpoints can read the same values from Astro.locals. In TypeScript you declare the shape of locals in src/env.d.ts.

## 39: How do you add a global CSS file?

Import the file in a layout's frontmatter, for example `import '../styles/global.css';`. Astro includes it in the output of every page that uses the layout.

## 40: What does the ClientRouter component do?

It turns on view transitions, so navigation between pages happens without a full reload. You import it from astro:transitions and place `<ClientRouter />` in the head of your layout.

## 41: How do you animate an element between pages with view transitions?

Add a transition:name attribute to the element on both pages. Astro matches elements with the same name and animates between them.

```astro
<img transition:name="hero" src="/hero.jpg" alt="Hero" />
```

## 42: What does the prefetch option do?

It preloads the pages that users are likely to open next, so navigation feels faster. Setting prefetch to true in the config turns it on. You can also add a data-astro-prefetch attribute to a single link.

## 43: What is a content collection?

A content collection is a typed group of related content, such as blog posts or docs pages. You define it once with a schema, and you query it with helpers from astro:content.

## 44: Where do you define content collections in Astro 6?

You define them in src/content.config.ts. Versions before Astro 5 used src/content/config.ts, so older tutorials may show that path.

## 45: How do you define a content collection?

Use defineCollection with a loader and a schema, then export a collections object. The glob loader reads files from a folder.

```ts
// src/content.config.ts
import { defineCollection } from "astro:content";
import { glob } from "astro/loaders";
import { z } from "astro/zod";

const blog = defineCollection({
  loader: glob({ pattern: "**/*.md", base: "./src/content/blog" }),
  schema: z.object({
    title: z.string(),
    pubDate: z.coerce.date(),
  }),
});

export const collections = { blog };
```

## 46: How do you get all entries from a collection?

Call getCollection with the collection name. It returns an array of entries, and you can pass a filter function as the second argument.

```astro
---
import { getCollection } from 'astro:content';
const posts = await getCollection('blog');
---
<ul>
  {posts.map((post) => <li>{post.data.title}</li>)}
</ul>
```

## 47: How do you get one entry from a collection?

Call getEntry with the collection name and the entry id. The id is derived from the file name, so a file called first-post.md has the id first-post.

## 48: How do you render the body of a collection entry?

Call the render function with the entry, then output the Content component it returns. In Astro 5 and later, render is a function imported from astro:content, not a method on the entry.

```astro
---
import { getEntry, render } from 'astro:content';
const post = await getEntry('blog', 'first-post');
const { Content } = await render(post);
---
<article>
  <h1>{post.data.title}</h1>
  <Content />
</article>
```

## 49: What is the glob loader?

The glob loader reads files that match a pattern, such as all Markdown or JSON files in a folder, and turns each file into an entry. You import it from astro/loaders. It is the usual loader for local content.

## 50: What is Zod used for in Astro?

Zod defines the schema for the frontmatter or data of a collection entry. Astro checks each entry against the schema at build time and reports errors when a file has the wrong fields. You import z from astro/zod.

# Moderate Questions (51-100)

## 51: What are Astro Actions?

Actions are typed server functions that you call from the browser or from a form. You define them in src/actions/index.ts and export them as the server object. Astro creates the HTTP endpoint for each action for you.

```ts
// src/actions/index.ts
import { defineAction } from "astro:actions";
import { z } from "astro:schema";

export const server = {
  subscribe: defineAction({
    accept: "form",
    input: z.object({ email: z.string().email() }),
    handler: async ({ email }) => {
      return { email };
    },
  }),
};
```

## 52: How do actions validate input?

You pass a Zod schema as the input option. Astro checks the incoming data against the schema before the handler runs. If the check fails, the caller gets an error and the handler does not run.

## 53: How do you call an action from client code?

Import actions from astro:actions and call the function you need. The call returns an object with data and error fields, so you check error before you use data.

```ts
import { actions } from "astro:actions";

const { data, error } = await actions.subscribe({ email: "me@example.com" });
if (error) {
  console.error(error.message);
}
```

## 54: How do you connect an action to an HTML form?

Set the action attribute of a form to the action function, and set method to POST. Astro sends the form data to the action. With accept set to form, the handler receives the submitted fields as typed values.

```astro
---
import { actions } from 'astro:actions';
---
<form method="POST" action={actions.subscribe}>
  <input name="email" type="email" required />
  <button>Subscribe</button>
</form>
```

## 55: How do you load data from a custom source into a content collection?

Write a loader that returns the entries. You can pass an async function as the loader, and it returns an array of objects that each have an id and the data for the entry. This is how you pull content from an API or a database at build time.

```ts
const products = defineCollection({
  loader: async () => {
    const res = await fetch("https://api.example.com/products");
    const items = await res.json();
    return items.map((item) => ({ id: String(item.id), ...item }));
  },
});
```

## 56: What are live content collections?

Live collections load data at request time instead of at build time. You define them with defineLiveCollection, and you read them with getLiveCollection and getLiveEntry. They suit data that changes often, such as stock levels. Live collections were experimental in Astro 5.10 and are stable in Astro 6.

## 57: What is the difference between a build time collection and a live collection?

A build time collection is read once while the site builds, so the data is fixed until the next build. A live collection calls its loader on each request, so the data is always current, but each request costs a fetch. Use the build time form for content that rarely changes.

## 58: How do environment variables work in Astro?

Values from .env files are available in server code through import.meta.env. Only variables that start with PUBLIC_ are exposed to browser code. Keep secrets without that prefix so they stay on the server.

## 59: What is the astro:env module?

It is a typed way to declare environment variables in astro.config.mjs with an env schema and the envField helper. You then import each value by name from astro:env/server or astro:env/client. Astro checks the values when the project starts, so a missing required value fails early.

## 60: How do you add a sitemap?

Install @astrojs/sitemap with `npx astro add sitemap`. It needs the site option in the config, because sitemap URLs must be absolute. Astro then writes a sitemap file to the build output.

## 61: How do you write a custom integration?

An integration is an object with a name and a hooks object. You use hooks such as astro:config:setup to change the config or add routes. You then add the object to the integrations array.

```js
export default function myIntegration() {
  return {
    name: "my-integration",
    hooks: {
      "astro:config:setup": ({ logger }) => {
        logger.info("Integration loaded");
      },
    },
  };
}
```

## 62: How do you read request headers in a page?

Read them from Astro.request.headers. It is a standard Headers object, so you call get with the header name. This works in server output, because a static page has no request at build time.

```astro
---
const agent = Astro.request.headers.get('user-agent');
---
<p>Your browser: {agent}</p>
```

## 63: How do you work with cookies in Astro?

Use Astro.cookies. The methods get, set and delete read and write cookies on the current request. You pass options such as path and httpOnly to set.

```astro
---
Astro.cookies.set('theme', 'dark', { path: '/', httpOnly: true });
const theme = Astro.cookies.get('theme')?.value;
---
```

## 64: How do you set redirects for a set of URLs in the config?

Add a redirects object to astro.config.mjs. Each key is an old path and each value is the new path. Astro sends the redirect for static builds and for server mode.

```js
export default defineConfig({
  redirects: {
    "/old-blog": "/blog",
  },
});
```

## 65: What does the trailingSlash option do?

It controls whether generated URLs end with a slash. The values are always, never and ignore. Pick one value and keep links consistent, because mixed slashes can create duplicate pages for search engines.

## 66: How do you deploy an Astro site under a sub path?

Set the base option to the sub path, for example '/docs'. Astro then prefixes asset and generated links with that path. Use import.meta.env.BASE_URL or the base value when you link to pages inside the site.

## 67: What does the build format option change?

The format option controls how pages are written. The value file writes about.html, directory writes about/index.html, and preserve keeps the form used in src/pages. The directory form gives clean URLs on most static hosts.

## 68: How does i18n routing work in Astro?

You set the i18n option with a defaultLocale, a list of locales and a routing setting. Astro then builds pages for each locale, such as /fr/about. Astro 6 changed the default of redirectToDefaultLocale from true to false, so check that setting when you upgrade.

## 69: Can you pass a function as a prop to a framework island?

No. Props sent to an island must be serializable, because Astro writes them into the HTML so the browser can read them. Functions, class instances and other non-serializable values fail. Pass plain data, and put event logic inside the island.

## 70: How do you share state between islands?

Islands are separate, so they do not share React or Vue state. A common approach is a small store library such as Nano Stores, which works with several frameworks. Each island subscribes to the same store.

## 71: What are the trade-offs of client:only?

The component has no server HTML, so the first paint is empty for that part of the page and layout can shift. It also cannot be indexed with its content. Use it only for components that cannot run on the server.

## 72: How do you hydrate a component only after the user clicks?

Use client:load on a small wrapper component that renders a button first, then import the heavy component dynamically when the button is clicked. The heavy code is only downloaded when it is needed.

## 73: How do you run type checks in an Astro project?

Install @astrojs/check and TypeScript, then run `npx astro check`. It checks .astro files as well as .ts files, and it reports errors in your frontmatter and templates.

## 74: What is the dev toolbar?

The dev toolbar is an overlay that appears during `astro dev`. It shows the islands on a page, the loaded integrations, and accessibility and performance hints. It is not included in production builds.

## 75: Can you prerender some routes in static mode and render others on demand?

Yes, with an adapter. In static output, a route that exports prerender = false needs an adapter so Astro can render it on request. Routes that do not set the export stay prerendered as HTML.

## 76: How do you handle a form that posts to an endpoint instead of an action?

Create an endpoint with a POST function in src/pages. It reads the form data from the request with request.formData(), then returns a Response or a redirect. Endpoints give you full control of the response, but actions give you typed input and errors.

```ts
// src/pages/contact.ts
export async function POST({ request, redirect }) {
  const data = await request.formData();
  const name = data.get("name");
  console.log("Message from", name);
  return redirect("/thanks", 303);
}
```

## 77: How do you set cache headers for a server-rendered page?

Use Astro.response.headers.set() in the frontmatter. You set Cache-Control and any other header the response needs. This affects what the CDN or the browser keeps.

```astro
---
Astro.response.headers.set('Cache-Control', 'public, max-age=60');
---
```

## 78: How do you run a script on every page after view transitions?

Listen for the astro:page-load event on the document. Scripts in a layout run only once on the first load unless you use this event, so the listener is how you re-run setup code after navigation.

```js
document.addEventListener("astro:page-load", () => {
  console.log("Page is ready");
});
```

## 79: What does transition:persist do?

It keeps an element or an island alive across page navigation, so its state and playing media do not reset. Use it for things like an audio player or a search box that should stay open between pages.

## 80: What is the difference between transition:persist and transition:animate?

transition:animate picks the animation used when an element enters or leaves the page, for example fade or slide. transition:persist keeps the same DOM node across navigations. The two options solve different problems.

## 81: What replaced Astro.glob?

import.meta.glob replaces Astro.glob, which Astro 6 removed. Pass eager: true when you need the modules at build time, and omit it to get loader functions instead.

```ts
const posts = import.meta.glob("../posts/*.md", { eager: true });
```

## 82: How do you configure image optimization?

Set the image option in astro.config.mjs. You can choose a service such as the default Sharp service, set quality, and set the allowed remote domains. Remote images must be in the allowed list before Astro can optimize them.

## 83: How do you add syntax highlighting to code blocks?

Astro uses Shiki by default, so code blocks in Markdown are highlighted at build time with no client JavaScript. Set the theme under markdown.shikiConfig in the config. You can also use the built-in Prism option if your project already relies on it.

## 84: How do you add Markdown plugins?

Put remark and rehype plugins in the markdown option of the config under remarkPlugins and rehypePlugins. The plugins run during the build and change the Markdown output.

## 85: How do you use MDX components?

Install the MDX integration and write components in .mdx files. You can import components at the top of the file and use them as tags in the body. Export a layout with a layout frontmatter field to wrap the page.

## 86: How do you set up Tailwind CSS in Astro?

With Tailwind CSS 4, add its Vite plugin, which is @tailwindcss/vite, to the vite plugins list in astro.config.mjs. Then import the Tailwind stylesheet in your layout. The older @astrojs/tailwind integration is for Tailwind 3 and is no longer the usual path.

## 87: How do you deploy an Astro site to a static host?

Run `astro build` and upload the dist folder to any static host, such as Netlify, GitHub Pages or an object store behind a CDN. No adapter is needed for a fully static site.

## 88: How do you deploy an Astro site that uses server rendering?

Install the adapter for your host, set output to server, and build. The adapter produces the entry file that the host runs. The adapter for Vercel, Netlify and Cloudflare each has its own deploy steps in the docs.

## 89: How do you add a custom 404 page?

Create src/pages/404.astro. Astro uses it for unknown routes in static builds and for missing paths on servers that support it. A matching 500.astro file handles server errors in the same way.

## 90: How do you pass slot content into a React island?

Framework components receive slot content as children. In an .astro file, you place the content between the component tags, and Astro renders it to HTML and passes it in. Named slots are passed as separate props when the framework supports it.

## 91: How do you type locals and environment variables in TypeScript?

Declare them in src/env.d.ts. Extend the App.Locals interface for context.locals, and extend ImportMetaEnv for variables you read through import.meta.env. The file is picked up by the type checker automatically.

```ts
// src/env.d.ts
declare namespace App {
  interface Locals {
    userId?: string;
  }
}
```

## 92: What does the class:list directive do?

It builds a class attribute from a list of values, and it skips falsy values. You can pass strings, arrays and objects. It is a cleaner way to add classes that depend on state than string concatenation.

```astro
<button class:list={['btn', { active: isActive }]}>Save</button>
```

## 93: How do you render a list in an Astro template?

Use JavaScript map inside curly braces. Return one element for each item, and give each element a unique key when you render a framework component. For conditions, use a ternary or the && operator.

## 94: How do you rewrite a request to a different page without a redirect?

Use Astro.rewrite() in a page or middleware. The browser keeps the original URL, but Astro renders the new path. This is useful for locale or A/B routing where the address should not change.

## 95: How do you set SEO meta tags in a layout?

Put the title, description, canonical link and Open Graph tags in the head of the layout. Build the canonical URL from Astro.site and Astro.url.pathname, so each page gets the right absolute link.

```astro
---
const canonical = new URL(Astro.url.pathname, Astro.site);
---
<link rel="canonical" href={canonical} />
```

## 96: How do you add an RSS feed?

Install @astrojs/rss and write an endpoint in src/pages that returns the Response from the rss helper. Pass it the blog collection entries and the site URL. The feed then updates with each build.

## 97: How do you test an Astro project?

Test utility functions with a unit test runner such as Vitest. Test full pages and flows with an end-to-end tool such as Playwright, which runs against the built or dev server. Testing the built output catches problems that the dev server can hide.

## 98: How do you show a loading state while server data arrives?

Use a server island with a fallback, or render a skeleton in the static part of the page and replace it with an island. Plain client-side fetches inside an island are another option. Pick the approach that keeps the first HTML useful.

## 99: What is the difference between a page and an endpoint?

A page returns HTML and is usually a .astro or .md file. An endpoint returns any Response you build, such as JSON, a file or a redirect, and it is a .js or .ts file that exports HTTP method functions.

## 100: How do you compare build time data fetching and request time data fetching?

Build time fetching runs once in the frontmatter of a prerendered page, so the data is baked into the HTML. Request time fetching runs for each visit in server mode. Use build time for content that changes rarely, and request time for data that must be fresh.

# Advanced Questions (101-150)

## 101: How does the Astro compiler work?

The compiler reads each .astro file and turns it into a render function. That function writes HTML strings, and any client scripts are bundled separately. The compile step runs at build time or when the dev server starts, so the runtime only deals with rendering.

## 102: How does Astro 6 use the Vite Environment API?

Astro 6 runs the client, server and prerender parts of the build as separate Vite environments. Each environment has its own module graph and config. This lets the dev server match the runtime that each adapter uses, instead of approximating it.

## 103: What are server islands?

A server island is a component marked with the server:defer attribute. The page is sent with a fallback in its place, and the browser then requests the real HTML for the island from the server. The slot named fallback holds the placeholder.

```astro
---
import UserBar from '../components/UserBar.astro';
---
<UserBar server:defer>
  <p slot="fallback">Loading account…</p>
</UserBar>
```

## 104: How do server islands differ from client islands?

A client island ships JavaScript and renders in the browser after hydration. A server island renders on the server after the page loads and needs no framework JavaScript for the fallback. Server islands are for personal or frequently changing parts of a page that should not slow down the static shell.

## 105: How does Astro stream HTML in server mode?

Astro writes the response as it renders, so the browser can start reading the head and the first parts of the body before the whole page is ready. Slow data in one part of the page does not block the earlier parts. Streaming lowers time to first byte for pages with many async parts.

## 106: What are the costs of hydration?

Hydration downloads the component code, runs it and attaches event handlers, which uses network and CPU on the client. Large islands with many props add to the cost, and so does hydrating many islands at once. Choose the lightest directive that still gives a good user experience.

## 107: How do you set up caching for a server-rendered site behind a CDN?

Send Cache-Control headers from pages and endpoints, for example public with max-age and stale-while-revalidate. The CDN caches responses that carry those headers. Cache keys must include anything that changes the output, such as cookies or language, or users will see the wrong page.

## 108: When should you prerender and when should you render on demand?

Prerender pages whose content changes rarely, because the build does the work once and the page is served as a file. Render on demand pages that depend on the request, such as personal pages. A mixed setup gives you both, with each route set to the right mode.

## 109: What are the trade-offs of live content collections?

Each request calls the loader, so the data is always current, but the loader adds latency and can hit rate limits on the source API. You need a cache inside the loader or in front of it for high traffic. Live collections also cannot use every feature of build time collections, such as MDX.

## 110: How does the content layer store and update entries?

Loaders write entries into a data store that Astro keeps between builds. Each entry gets a digest, so Astro knows when the data changed and can skip work for unchanged entries. This is what makes rebuilds faster when only a few files changed.

## 111: What is the Content Security Policy API in Astro 6?

Astro 6 includes a stable Content Security Policy API. You set it up in the config to control the policy that applies to the scripts and styles Astro generates, so you can tighten the policy without editing each page by hand.

## 112: How do you keep secrets safe in an Astro project?

Keep secrets in environment variables that have no PUBLIC_ prefix, and read them only in server code such as endpoints, actions and middleware. The astro:env module with the server context makes this split explicit. Never put a secret in a prop or a client script, because those ship to the browser.

## 113: Why do you need to validate params and input on the server?

Route params, query strings and form data all come from the client, so any of them can be wrong or hostile. Check them with a schema, such as the Zod input of an action, before you use them in a query or a file path. Validation on the client alone does not protect the server.

## 114: How does sequence() help with middleware?

The sequence function from astro:middleware combines several middleware functions and runs them in the order you list. Each one calls next to pass control on. This keeps logging, auth and locale code in separate files.

```ts
import { sequence } from "astro:middleware";
import { logger, auth } from "./handlers";

export const onRequest = sequence(logger, auth);
```

## 115: How do you protect pages with middleware?

Read a session cookie in middleware, check it against your auth store, and return a redirect to the login page when the check fails. Put the protected route checks in one place, so new pages are covered by default. Remember that middleware alone does not protect API data that is read by other paths.

## 116: What does an adapter do at runtime?

The adapter provides the entry point that receives each request, calls Astro's rendering pipeline, and returns a Response in the format that the host expects. It also maps the host's static files and environment into Astro's model. Each host runs the entry point in its own way, such as a Node server or an edge worker.

## 117: What limits do edge runtimes impose on Astro code?

Edge runtimes such as Cloudflare Workers do not provide the full Node API. You cannot read the file system at request time or use every Node module. Code that relies on those features must move to the build step or to an adapter-specific service.

## 118: What did the Astro 6 dev server change?

The dev server was redesigned to use the same environment model as the build and adapters. For Cloudflare, it can run the app in workerd, the same runtime that production uses. Bugs that only show in production are easier to catch during development.

## 119: How does Astro split JavaScript between islands?

Each island has its own chunk, and shared code moves to shared chunks that the browser caches. When two islands import the same library, that library loads once. Keeping islands small and importing heavy libraries only where needed reduces the total download.

## 120: How do you reduce the HTML payload of a page?

Avoid serializing large objects into props, because Astro writes each island's props into the HTML. Send only the fields the island needs. Trim the data in the frontmatter before you pass it down.

## 121: What happens when you use several frameworks on one page?

Each framework needs its own renderer and runtime in the browser. Two frameworks on one page mean two sets of runtime code to load and run. Prefer one framework for interactive islands when you can, and keep the number of islands low.

## 122: What is checkOrigin in Astro?

It is a security option that makes Astro reject form posts and actions from other origins. It helps block cross-site request forgery for form submissions. You can change it in the security section of the config, but keep it on for forms that change data.

## 123: How do you design i18n for a large site?

Put translated strings in a dictionary, use the locale from the URL in middleware or the route, and keep each locale's content in its own folder or collection. Add hreflang links in the head, and make the fallback locale explicit. Test each locale's routes and redirects in the build.

## 124: How do you get incremental regeneration in Astro?

Astro does not have a built-in ISR feature. You can use server output with cache headers so the CDN refreshes pages after the max-age expires. Another option is to trigger a rebuild from a webhook when the content changes, which works well with static hosting.

## 125: What breaking changes should you check when you move from Astro 5 to Astro 6?

Check that you run Node 22 or newer. Replace Astro.glob with import.meta.glob, and move any legacy content collection code to the current loader API. Review the i18n redirectToDefaultLocale default, and update Zod schemas for Zod 4. The official upgrade guide lists every change.

## 126: How would you handle a blog with ten thousand posts?

Prerender every post, and use getStaticPaths with the collection so each post becomes a static file. Paginate the listing pages at build time, and keep the listing data small by passing only the fields the list needs. A static host with a CDN can serve this site cheaply.

## 127: How would you show live prices on a mostly static product page?

Keep the product page static, and place a client island with client:visible on the price. The island polls a server endpoint or subscribes to a live collection. Cache the endpoint response for a short time so many visitors do not each hit the price source.

## 128: How would you move a React single page app to Astro?

Move each route to a page in src/pages, and keep the interactive widgets as React islands. Move data loading to frontmatter, actions or endpoints, depending on whether the data is static or live. Convert the router and layout first, then move one island at a time, and measure the JavaScript sent after each step.

## 129: How would you build a protected dashboard?

Use server output, a login endpoint that sets an httpOnly cookie, and middleware that checks the cookie on each request. Redirect guests to the login page, and load user data in the frontmatter of the dashboard page. Set the cookie with secure and sameSite options.

## 130: How would you serve many tenants on subdomains?

Read the host header in middleware, look up the tenant, and store it on context.locals. Pages then render the right content for that tenant. Cache results per host, and set the site option carefully, because absolute links depend on it.

## 131: How would you optimize an image-heavy marketing site?

Use Image or Picture for all local images, so Astro generates sized and modern formats at build time. Serve them from a CDN with long cache lifetimes, and lazy load images below the fold. Check the total image weight in the build report to catch regressions.

## 132: How would you manage environment variables across preview and production?

Keep one schema in the config and different values in each host's settings. Use the astro:env module to fail the build when a required variable is missing. Never commit real values to the repo.

## 133: How would you add spam protection to a contact form?

Use an action with a Zod input schema, and add a server-side check of a CAPTCHA token, such as Cloudflare Turnstile, before the handler sends the message. Reject requests without a valid token. Rate limit by IP in middleware or at the CDN.

## 134: How would you keep a large MDX site fast?

Keep most MDX pages prerendered, and use few client components inside them. Import only the components a page uses, and avoid client directives on components that only display text. Check the built HTML and JavaScript for each page.

## 135: How would you rebuild only the changed pages when content changes?

Connect your CMS webhook to a build hook on the host, so a new build runs on each change. The content layer's digests skip work for unchanged entries, so the build stays quick. For near-instant updates, switch the changed data to a live collection.

## 136: How would you debug a hydration mismatch?

Compare the server HTML with what the component renders in the browser. Typical causes are dates, random values, browser-only APIs and locale formatting that differ between the server and the browser. Move those values into a client:only island or make them stable on both sides.

## 137: How would you set up SEO for a large site?

Set the site option, generate a sitemap with the sitemap integration, and use canonical links on every page. Add a robots.txt file in public, and add structured data as JSON-LD in the layout. Check the output with a crawler after each big change.

## 138: How do you keep accessibility when view transitions are on?

Move focus to the main heading after navigation, and announce the new page title to screen readers with a live region. Respect the reduced motion setting in your animations. Test keyboard navigation after each route change, because the page no longer reloads.

## 139: How do you split code for pages that use a heavy library?

Import the library only in the island or script that needs it, or load it with a dynamic import when the user takes an action. Astro then creates a separate chunk for that code, so other pages do not download it.

## 140: How do you share UI components across two Astro apps in a monorepo?

Put the shared components in a package and import them with the workspace name. Add the package path to the Vite config if the build needs an alias. Keep the component package free of app-specific config so both apps can use it.

## 141: How do trailing slash settings cause duplicate content?

If both /about and /about/ return pages with the same content, search engines see two URLs for one page. Set trailingSlash to a single value, and use redirects if old links use the other form. Make sure canonical links match the setting.

## 142: What goes wrong with the base option and links?

Links and assets that do not use the base path return 404 errors after deployment. Use the base-aware URL helpers and import.meta.env.BASE_URL in links, and test the build with the same base as production. Check the file paths in the output after each change.

## 143: Why is Astro.url wrong behind a proxy, and how do you fix it?

Behind a proxy, the host and protocol that Astro sees can differ from the public URL. Set the site option to the public URL, and make sure the proxy forwards the original host header. Build absolute links from site, not from the request.

## 144: How do you avoid redirect loops with middleware and auth?

Make the login page and its assets exempt from the auth check. Also avoid redirecting when the user already is on the target page. Test the flow with an expired cookie, because that case often loops.

## 145: How would you set up a testing strategy for an Astro project?

Use unit tests for pure functions, component tests for layout logic, and end-to-end tests for key user flows against a built preview server. Test endpoints and actions directly with HTTP requests. Run the type check and the content schema check in CI.

## 146: How do you log useful information from an Astro server?

Use the logger that integrations receive in their hooks for build output. At runtime, log from endpoints and middleware with structured fields such as route, status and duration. Send the logs to the host's log service, and do not log secrets or full request bodies.

## 147: When would you choose Astro over Next.js?

Choose Astro for content-heavy sites where most pages are static and interactivity is small. Next.js suits apps with many dynamic pages and deep client state. Both can serve server rendered pages, so compare the JavaScript cost, the team's skills and the hosting model.

## 148: How do you write a custom loader for an API with change detection?

Write a loader function that fetches the data, then store each entry with its id and a digest. Use the store helpers that the loader receives, and only update entries whose digest changed. Unchanged entries stay as they are, which keeps rebuilds fast.

## 149: How should you handle deprecations between Astro versions?

Read the upgrade guide before you change versions, and run `npx @astrojs/upgrade` or `astro upgrade` to update packages. Fix deprecation warnings in the build output before you upgrade a major version. Pin the version in the lock file, so every build uses the same release.

## 150: When would you not use islands architecture?

Avoid it for apps where most of the screen is interactive and updates often, such as a chat tool or an editor. In those cases, each part of the page is an island, and the overhead of many islands and state sharing outweighs the benefit. A single client-rendered app is usually simpler there.
