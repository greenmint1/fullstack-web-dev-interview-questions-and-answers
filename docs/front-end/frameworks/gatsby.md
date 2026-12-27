# Gatsby Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers: 50 easy, 50 moderate and 50 advanced. The answers target Gatsby 5 (the 5.x line, with 5.16 as the latest release I could confirm from January 2026). Netlify acquired Gatsby in 2023 and development has slowed since then, so the last section covers migration away from Gatsby as well as how to work with it.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Gatsby?](#1-what-is-gatsby)
- [2: Which language and library is Gatsby built on?](#2-which-language-and-library-is-gatsby-built-on)
- [3: What does the Gatsby CLI do?](#3-what-does-the-gatsby-cli-do)
- [4: How do you create a new Gatsby site?](#4-how-do-you-create-a-new-gatsby-site)
- [5: What is the purpose of gatsby-config.js?](#5-what-is-the-purpose-of-gatsby-configjs)
- [6: What are the files in a typical Gatsby project?](#6-what-are-the-files-in-a-typical-gatsby-project)
- [7: How does routing work in Gatsby?](#7-how-does-routing-work-in-gatsby)
- [8: What is a page component?](#8-what-is-a-page-component)
- [9: How do you add a page title and meta tags?](#9-how-do-you-add-a-page-title-and-meta-tags)
- [10: What is GraphQL used for in Gatsby?](#10-what-is-graphql-used-for-in-gatsby)
- [11: What is a page query?](#11-what-is-a-page-query)
- [12: What is a static query?](#12-what-is-a-static-query)
- [13: What is the difference between a page query and a static query?](#13-what-is-the-difference-between-a-page-query-and-a-static-query)
- [14: What is the Link component?](#14-what-is-the-link-component)
- [15: Why should you use Link instead of a plain a tag for internal links?](#15-why-should-you-use-link-instead-of-a-plain-a-tag-for-internal-links)
- [16: What is the StaticImage component?](#16-what-is-the-staticimage-component)
- [17: What is the GatsbyImage component used for?](#17-what-is-the-gatsbyimage-component-used-for)
- [18: What is gatsby-plugin-image?](#18-what-is-gatsby-plugin-image)
- [19: What is gatsby-source-filesystem?](#19-what-is-gatsby-source-filesystem)
- [20: What is a source plugin?](#20-what-is-a-source-plugin)
- [21: What is a transformer plugin?](#21-what-is-a-transformer-plugin)
- [22: What is a plugin in Gatsby?](#22-what-is-a-plugin-in-gatsby)
- [23: How do you add a plugin to a Gatsby site?](#23-how-do-you-add-a-plugin-to-a-gatsby-site)
- [24: What is the GraphiQL explorer?](#24-what-is-the-graphiql-explorer)
- [25: What is the difference between gatsby develop and gatsby build?](#25-what-is-the-difference-between-gatsby-develop-and-gatsby-build)
- [26: How do you create pages from data?](#26-how-do-you-create-pages-from-data)
- [27: What is a template page?](#27-what-is-a-template-page)
- [28: How does a page query get the context value?](#28-how-does-a-page-query-get-the-context-value)
- [29: What does the gatsby-node.js file do?](#29-what-does-the-gatsby-nodejs-file-do)
- [30: What does onCreateNode do?](#30-what-does-oncreatenode-do)
- [31: What is createSchemaCustomization used for?](#31-what-is-createschemacustomization-used-for)
- [32: What is the Head API?](#32-what-is-the-head-api)
- [33: How does the Head API get data?](#33-how-does-the-head-api-get-data)
- [34: What is gatsby-browser.js used for?](#34-what-is-gatsby-browserjs-used-for)
- [35: What is gatsby-ssr.js used for?](#35-what-is-gatsby-ssrjs-used-for)
- [36: How do you wrap every page in a provider?](#36-how-do-you-wrap-every-page-in-a-provider)
- [37: How do you add a global CSS file?](#37-how-do-you-add-a-global-css-file)
- [38: What is the static folder?](#38-what-is-the-static-folder)
- [39: What does the public folder contain?](#39-what-does-the-public-folder-contain)
- [40: What is the .cache folder?](#40-what-is-the-cache-folder)
- [41: How do you run a Gatsby site locally on a different port?](#41-how-do-you-run-a-gatsby-site-locally-on-a-different-port)
- [42: What is pathPrefix?](#42-what-is-pathprefix)
- [43: What is the withPrefix helper?](#43-what-is-the-withprefix-helper)
- [44: How do you use environment variables in Gatsby?](#44-how-do-you-use-environment-variables-in-gatsby)
- [45: Why should you not put secret keys in GATSBY_ variables?](#45-why-should-you-not-put-secret-keys-in-gatsby_-variables)
- [46: What is a Gatsby Function?](#46-what-is-a-gatsby-function)
- [47: How do you fetch data in the browser from a Gatsby Function?](#47-how-do-you-fetch-data-in-the-browser-from-a-gatsby-function)
- [48: What is the Gatsby Image helper getImage?](#48-what-is-the-gatsby-image-helper-getimage)
- [49: What is the Script component in Gatsby?](#49-what-is-the-script-component-in-gatsby)
- [50: What is the difference between a Gatsby site and a Gatsby app?](#50-what-is-the-difference-between-a-gatsby-site-and-a-gatsby-app)

### Moderate Questions (51-100)

- [51: How do you build a blog from Markdown files?](#51-how-do-you-build-a-blog-from-markdown-files)
- [52: How do you query Markdown frontmatter?](#52-how-do-you-query-markdown-frontmatter)
- [53: How do you show the Markdown HTML in a page?](#53-how-do-you-show-the-markdown-html-in-a-page)
- [54: What is the difference between MDX and Markdown in Gatsby?](#54-what-is-the-difference-between-mdx-and-markdown-in-gatsby)
- [55: How do you sort and filter a GraphQL collection in Gatsby?](#55-how-do-you-sort-and-filter-a-graphql-collection-in-gatsby)
- [56: How do you add pagination to a Gatsby blog?](#56-how-do-you-add-pagination-to-a-gatsby-blog)
- [57: What does the limit and skip argument do in a query?](#57-what-does-the-limit-and-skip-argument-do-in-a-query)
- [58: How do you create a page that uses a dynamic route with a parameter?](#58-how-do-you-create-a-page-that-uses-a-dynamic-route-with-a-parameter)
- [59: What is the gatsby-plugin-sharp plugin?](#59-what-is-the-gatsby-plugin-sharp-plugin)
- [60: What is a placeholder in gatsby-plugin-image?](#60-what-is-a-placeholder-in-gatsby-plugin-image)
- [61: How do you make an image responsive?](#61-how-do-you-make-an-image-responsive)
- [62: What is the Gatsby Head export for a template?](#62-what-is-the-gatsby-head-export-for-a-template)
- [63: How do you add a sitemap?](#63-how-do-you-add-a-sitemap)
- [64: How do you add an RSS feed?](#64-how-do-you-add-an-rss-feed)
- [65: What is gatsby-plugin-manifest?](#65-what-is-gatsby-plugin-manifest)
- [66: What is Partytown?](#66-what-is-partytown)
- [67: How do you use a third-party analytics script with the Script component?](#67-how-do-you-use-a-third-party-analytics-script-with-the-script-component)
- [68: How do you pull data from a headless CMS?](#68-how-do-you-pull-data-from-a-headless-cms)
- [69: Why should CMS credentials be in environment variables?](#69-why-should-cms-credentials-be-in-environment-variables)
- [70: How do you handle a CMS that has many updates?](#70-how-do-you-handle-a-cms-that-has-many-updates)
- [71: What is a webhook in a Gatsby workflow?](#71-what-is-a-webhook-in-a-gatsby-workflow)
- [72: How do you show content on the client only?](#72-how-do-you-show-content-on-the-client-only)
- [73: What is the difference between useEffect and useLayoutEffect in Gatsby?](#73-what-is-the-difference-between-useeffect-and-uselayouteffect-in-gatsby)
- [74: How do you handle a 404 page?](#74-how-do-you-handle-a-404-page)
- [75: How do you add a custom 404 with a query?](#75-how-do-you-add-a-custom-404-with-a-query)
- [76: What is Deferred Static Generation?](#76-what-is-deferred-static-generation)
- [77: What is Server-Side Rendering in Gatsby?](#77-what-is-server-side-rendering-in-gatsby)
- [78: When should you pick SSR over a static page?](#78-when-should-you-pick-ssr-over-a-static-page)
- [79: What is the gatsby-plugin-offline or service worker feature?](#79-what-is-the-gatsby-plugin-offline-or-service-worker-feature)
- [80: How do you add a plugin that only runs in production?](#80-how-do-you-add-a-plugin-that-only-runs-in-production)
- [81: How do you set the redirect rules on a Gatsby site?](#81-how-do-you-set-the-redirect-rules-on-a-gatsby-site)
- [82: How do you create a page that has a lot of data but loads quickly?](#82-how-do-you-create-a-page-that-has-a-lot-of-data-but-loads-quickly)
- [83: What is the GraphQL field alias in Gatsby?](#83-what-is-the-graphql-field-alias-in-gatsby)
- [84: How do you check the data shape in Gatsby?](#84-how-do-you-check-the-data-shape-in-gatsby)
- [85: What is a fragment in a Gatsby query?](#85-what-is-a-fragment-in-a-gatsby-query)
- [86: How do you run a query only for some pages?](#86-how-do-you-run-a-query-only-for-some-pages)
- [87: How do you use TypeScript with Gatsby?](#87-how-do-you-use-typescript-with-gatsby)
- [88: How do you add Tailwind CSS to Gatsby?](#88-how-do-you-add-tailwind-css-to-gatsby)
- [89: How do you add styled-components to Gatsby?](#89-how-do-you-add-styled-components-to-gatsby)
- [90: What does the gatsby-plugin-sharp cache do?](#90-what-does-the-gatsby-plugin-sharp-cache-do)
- [91: How do you debug a slow Gatsby build?](#91-how-do-you-debug-a-slow-gatsby-build)
- [92: What is the Gatsby Cloud role in a Gatsby project today?](#92-what-is-the-gatsby-cloud-role-in-a-gatsby-project-today)
- [93: What are the main hosts for a static Gatsby site?](#93-what-are-the-main-hosts-for-a-static-gatsby-site)
- [94: How do you deploy a Gatsby site to Netlify?](#94-how-do-you-deploy-a-gatsby-site-to-netlify)
- [95: Why does a Gatsby site need a Node.js version set?](#95-why-does-a-gatsby-site-need-a-nodejs-version-set)
- [96: What is the gatsby-plugin-google-gtag plugin?](#96-what-is-the-gatsby-plugin-google-gtag-plugin)
- [97: How do you show a loading state for a client-side fetch?](#97-how-do-you-show-a-loading-state-for-a-client-side-fetch)
- [98: What is the difference between gatsby-link and the Link component?](#98-what-is-the-difference-between-gatsby-link-and-the-link-component)
- [99: How do you test a Gatsby site?](#99-how-do-you-test-a-gatsby-site)
- [100: How do you upgrade Gatsby to a new major version?](#100-how-do-you-upgrade-gatsby-to-a-new-major-version)

### Advanced Questions (101-150)

- [101: How is Gatsby's data layer stored internally?](#101-how-is-gatsbys-data-layer-stored-internally)
- [102: What does the internal block on a node hold?](#102-what-does-the-internal-block-on-a-node-hold)
- [103: How does Gatsby decide that a node has changed?](#103-how-does-gatsby-decide-that-a-node-has-changed)
- [104: Why does the sourceNodes contentDigest matter for performance?](#104-why-does-the-sourcenodes-contentdigest-matter-for-performance)
- [105: What is the order of the main Gatsby build APIs?](#105-what-is-the-order-of-the-main-gatsby-build-apis)
- [106: Why would you use createSchemaCustomization instead of inferring types?](#106-why-would-you-use-createschemacustomization-instead-of-inferring-types)
- [107: What does createResolvers do?](#107-what-does-createresolvers-do)
- [108: How do you change the webpack config in Gatsby?](#108-how-do-you-change-the-webpack-config-in-gatsby)
- [109: What is the page-data.json file?](#109-what-is-the-page-datajson-file)
- [110: What are the app-data.json and the page-data files for?](#110-what-are-the-app-datajson-and-the-page-data-files-for)
- [111: What is the lifecycle of a page navigation in Gatsby?](#111-what-is-the-lifecycle-of-a-page-navigation-in-gatsby)
- [112: How does Gatsby split JavaScript into chunks?](#112-how-does-gatsby-split-javascript-into-chunks)
- [113: How do you reduce the JavaScript size of a Gatsby site?](#113-how-do-you-reduce-the-javascript-size-of-a-gatsby-site)
- [114: What is the role of hydration in Gatsby?](#114-what-is-the-role-of-hydration-in-gatsby)
- [115: What causes a hydration mismatch in Gatsby?](#115-what-causes-a-hydration-mismatch-in-gatsby)
- [116: How do you make a Gatsby site handle very large content sets?](#116-how-do-you-make-a-gatsby-site-handle-very-large-content-sets)
- [117: What is the Gatsby image CDN?](#117-what-is-the-gatsby-image-cdn)
- [118: How does Gatsby handle caching of plugin work?](#118-how-does-gatsby-handle-caching-of-plugin-work)
- [119: What is the touchNode function for?](#119-what-is-the-touchnode-function-for)
- [120: What are the trade-offs of building a site with many pages at build time?](#120-what-are-the-trade-offs-of-building-a-site-with-many-pages-at-build-time)
- [121: How do you protect a Gatsby site from XSS when rendering CMS HTML?](#121-how-do-you-protect-a-gatsby-site-from-xss-when-rendering-cms-html)
- [122: How do you keep secrets safe in a static Gatsby build?](#122-how-do-you-keep-secrets-safe-in-a-static-gatsby-build)
- [123: Should GraphQL introspection be on in production?](#123-should-graphql-introspection-be-on-in-production)
- [124: How do you handle authentication in a Gatsby site?](#124-how-do-you-handle-authentication-in-a-gatsby-site)
- [125: How do you handle a preview of unpublished CMS content?](#125-how-do-you-handle-a-preview-of-unpublished-cms-content)
- [126: Is Gatsby still a good choice for a new project?](#126-is-gatsby-still-a-good-choice-for-a-new-project)
- [127: What happened to Gatsby after Netlify acquired it?](#127-what-happened-to-gatsby-after-netlify-acquired-it)
- [128: What is the current version of Gatsby to target?](#128-what-is-the-current-version-of-gatsby-to-target)
- [129: What signs show that a Gatsby project needs migration?](#129-what-signs-show-that-a-gatsby-project-needs-migration)
- [130: What are the main migration options from Gatsby?](#130-what-are-the-main-migration-options-from-gatsby)
- [131: How do you migrate a Gatsby blog to Astro?](#131-how-do-you-migrate-a-gatsby-blog-to-astro)
- [132: How do you migrate Gatsby pages to Next.js?](#132-how-do-you-migrate-gatsby-pages-to-nextjs)
- [133: What replaces the Head export when you migrate to Next.js?](#133-what-replaces-the-head-export-when-you-migrate-to-nextjs)
- [134: What replaces Gatsby's GraphQL data layer after a migration?](#134-what-replaces-gatsbys-graphql-data-layer-after-a-migration)
- [135: How do you move Gatsby's Markdown content during a migration?](#135-how-do-you-move-gatsbys-markdown-content-during-a-migration)
- [136: How do you keep SEO when moving from Gatsby to another framework?](#136-how-do-you-keep-seo-when-moving-from-gatsby-to-another-framework)
- [137: How do you migrate images from gatsby-plugin-image?](#137-how-do-you-migrate-images-from-gatsby-plugin-image)
- [138: What are the risks of staying on Gatsby for a long time?](#138-what-are-the-risks-of-staying-on-gatsby-for-a-long-time)
- [139: How do you run an old Gatsby site during a migration?](#139-how-do-you-run-an-old-gatsby-site-during-a-migration)
- [140: How do you test a migration from Gatsby?](#140-how-do-you-test-a-migration-from-gatsby)
- [141: What is a good way to split a large Gatsby site in a migration?](#141-what-is-a-good-way-to-split-a-large-gatsby-site-in-a-migration)
- [142: How do you handle Gatsby plugins that have no replacement?](#142-how-do-you-handle-gatsby-plugins-that-have-no-replacement)
- [143: How do you keep the Gatsby data layer in a hybrid setup?](#143-how-do-you-keep-the-gatsby-data-layer-in-a-hybrid-setup)
- [144: What should you check when you move a Gatsby site to SSR?](#144-what-should-you-check-when-you-move-a-gatsby-site-to-ssr)
- [145: How do you reduce the build time of a large Gatsby site?](#145-how-do-you-reduce-the-build-time-of-a-large-gatsby-site)
- [146: How do you choose between Gatsby and Astro for a content site?](#146-how-do-you-choose-between-gatsby-and-astro-for-a-content-site)
- [147: How do you choose between Gatsby and Next.js for an app?](#147-how-do-you-choose-between-gatsby-and-nextjs-for-an-app)
- [148: How do you write a migration plan for a Gatsby site?](#148-how-do-you-write-a-migration-plan-for-a-gatsby-site)
- [149: What would you tell a team that has a Gatsby site with many unmaintained plugins?](#149-what-would-you-tell-a-team-that-has-a-gatsby-site-with-many-unmaintained-plugins)
- [150: What is the most important thing to check before you choose Gatsby today?](#150-what-is-the-most-important-thing-to-check-before-you-choose-gatsby-today)

---

# Easy Questions (1-50)

## 1: What is Gatsby?

Gatsby is an open source framework for building fast websites and apps with React. It pulls data from many sources at build time, then creates static HTML, CSS and JavaScript files that you can host almost anywhere. It also supports server-side rendering and deferred rendering for some pages.

## 2: Which language and library is Gatsby built on?

Gatsby uses React for the UI and GraphQL for data. You write pages as React components, and you query your data with GraphQL. The build tool is webpack in Gatsby 4 and 5, and Gatsby has its own plugin system for Node.js build code.

## 3: What does the Gatsby CLI do?

The Gatsby CLI is the command line tool that runs your project. The main commands are `gatsby develop` for a local dev server, `gatsby build` for a production build, `gatsby serve` for previewing the build output, and `gatsby clean` to clear the cache.

```bash
npm install -g gatsby-cli
gatsby new my-site
cd my-site
gatsby develop
```

## 4: How do you create a new Gatsby site?

You can use the CLI with a starter, or start with `npm init gatsby`, which asks you a few questions and sets up the project. The starter gives you a `src` folder, a `gatsby-config.js` file and a `gatsby-node.js` file.

```bash
npm init gatsby
```

## 5: What is the purpose of gatsby-config.js?

`gatsby-config.js` is the main configuration file. It holds the site metadata, the list of plugins and their options, and the `flags` you turn on for new features. Gatsby reads this file once when it starts.

```js
// gatsby-config.js
module.exports = {
  siteMetadata: {
    title: "My Blog",
    siteUrl: "https://example.com",
  },
  plugins: ["gatsby-plugin-image", "gatsby-plugin-sharp"],
};
```

## 6: What are the files in a typical Gatsby project?

A typical project has `src/pages` for routes, `src/components` for shared UI, `src/images` for image files, `gatsby-config.js` for plugins and metadata, `gatsby-node.js` for build-time APIs, and `gatsby-browser.js` and `gatsby-ssr.js` for browser and server rendering hooks. The `static` folder holds files that are copied as they are.

## 7: How does routing work in Gatsby?

Gatsby uses file system routing. Each React component in `src/pages` becomes a page. For example, `src/pages/about.js` becomes `/about`, and `src/pages/index.js` becomes `/`. Nested folders make nested paths.

## 8: What is a page component?

A page component is a React component exported as the default from a file in `src/pages`. Gatsby renders it for the route that matches the file name. It receives props such as `data`, `pageContext` and `location` when you use them.

```jsx
// src/pages/about.js
import * as React from "react";

export default function AboutPage() {
  return <h1>About us</h1>;
}
```

## 9: How do you add a page title and meta tags?

Export a component named `Head` from the page file. Gatsby uses it to fill the document head. This Head API arrived in Gatsby 4.19. Older projects often use `react-helmet` for the same job.

```jsx
// src/pages/about.js
import * as React from "react";

export default function AboutPage() {
  return <h1>About us</h1>;
}

export function Head() {
  return (
    <>
      <title>About us</title>
      <meta name="description" content="Who we are" />
    </>
  );
}
```

## 10: What is GraphQL used for in Gatsby?

Gatsby stores all data from its sources in one GraphQL layer. Pages and components query this layer to get the data they need. The query runs at build time for page queries, so the page HTML already has the data in it.

## 11: What is a page query?

A page query is a GraphQL query written in a page file with the `graphql` tag and exported as `query`. Gatsby runs it at build time and gives the result to the page as the `data` prop.

```jsx
import * as React from "react";
import { graphql } from "gatsby";

export default function BlogPost({ data }) {
  return <h1>{data.site.siteMetadata.title}</h1>;
}

export const query = graphql`
  query {
    site {
      siteMetadata {
        title
      }
    }
  }
`;
```

## 12: What is a static query?

A static query runs in any component with the `useStaticQuery` hook. It is useful for data that is the same on every page, like a site title or a navigation menu. Unlike page queries, static queries cannot take variables.

```jsx
import * as React from "react";
import { graphql, useStaticQuery } from "gatsby";

export default function Header() {
  const data = useStaticQuery(graphql`
    query {
      site {
        siteMetadata {
          title
        }
      }
    }
  `);
  return <header>{data.site.siteMetadata.title}</header>;
}
```

## 13: What is the difference between a page query and a static query?

A page query is exported from a page file and can take variables from the page context, so it can fetch different data for each page. A static query is used inside any component and cannot take variables. Use page queries for page-specific data and static queries for shared data.

## 14: What is the Link component?

`Link` is the Gatsby component for internal navigation. It comes from the `gatsby` package and renders an `a` tag. Gatsby preloads the linked page so that navigation feels fast.

```jsx
import * as React from "react";
import { Link } from "gatsby";

export default function Nav() {
  return (
    <nav>
      <Link to="/about/">About</Link>
    </nav>
  );
}
```

## 15: Why should you use Link instead of a plain a tag for internal links?

`Link` lets Gatsby handle the page change in the browser and load the page data with prefetching. A plain `a` tag makes a full page load. For external links you still use a plain `a` tag.

## 16: What is the StaticImage component?

`StaticImage` comes from `gatsby-plugin-image`. It is for images whose file path is fixed at build time. Gatsby optimizes the image and creates the right sizes, and you pass the path directly as a string.

```jsx
import * as React from "react";
import { StaticImage } from "gatsby-plugin-image";

export default function Hero() {
  return (
    <StaticImage
      src="../images/hero.jpg"
      alt="A mountain view"
      placeholder="blurred"
    />
  );
}
```

## 17: What is the GatsbyImage component used for?

`GatsbyImage` renders images that come from GraphQL data, such as images in a Markdown post or a CMS. You pass the image data from `getImage` to its `image` prop. It is the dynamic counterpart to `StaticImage`.

## 18: What is gatsby-plugin-image?

`gatsby-plugin-image` is the official image plugin. It provides `StaticImage`, `GatsbyImage` and the `getImage` helper. It works with `gatsby-plugin-sharp` to resize images and make them load lazily with placeholders.

## 19: What is gatsby-source-filesystem?

`gatsby-source-filesystem` is a source plugin that reads files from a folder and adds them to the GraphQL layer as `File` nodes. You use it to query images, Markdown files and JSON files that are stored locally.

```js
// gatsby-config.js
module.exports = {
  plugins: [
    {
      resolve: "gatsby-source-filesystem",
      options: {
        name: "posts",
        path: "./content/posts",
      },
    },
  ],
};
```

## 20: What is a source plugin?

A source plugin fetches data from an outside place, such as a CMS, an API or a file folder, and creates nodes in Gatsby's data layer. Gatsby has many source plugins for systems like Contentful, WordPress and Sanity.

## 21: What is a transformer plugin?

A transformer plugin turns raw data into new types. For example, `gatsby-transformer-remark` takes Markdown files and adds an `html` field and frontmatter fields to them. `gatsby-plugin-mdx` does the same job for MDX files.

## 22: What is a plugin in Gatsby?

A plugin is a Node.js package that adds behavior to Gatsby. Plugins can source data, transform it, add build steps, or add features such as sitemaps and manifests. You list them in `gatsby-config.js`.

## 23: How do you add a plugin to a Gatsby site?

Install the package with npm, then add it to the `plugins` array in `gatsby-config.js`. Some plugins need options, which you pass as an object with a `resolve` key and an `options` key.

```bash
npm install gatsby-plugin-manifest
```

```js
// gatsby-config.js
module.exports = {
  plugins: [
    {
      resolve: "gatsby-plugin-manifest",
      options: {
        name: "My Site",
        short_name: "Site",
        start_url: "/",
        background_color: "#ffffff",
        theme_color: "#663399",
        display: "minimal-ui",
        icon: "src/images/icon.png",
      },
    },
  ],
};
```

## 24: What is the GraphiQL explorer?

GraphiQL is a browser tool that Gatsby runs during development. It lets you write queries against the data layer and see the results. You open it at `/___graphql` on your dev server.

## 25: What is the difference between gatsby develop and gatsby build?

`gatsby develop` runs a dev server with hot reloading and a GraphiQL explorer. It does not create the final production files. `gatsby build` runs all data queries and writes the optimized static files into the `public` folder.

## 26: How do you create pages from data?

Use the `createPages` API in `gatsby-node.js`. Inside it, you query the data layer and call `createPage` once for each item. Each page gets a path, a component and a `context` object that becomes available to its page query.

```js
// gatsby-node.js
const path = require("path");

exports.createPages = async ({ graphql, actions, reporter }) => {
  const { createPage } = actions;
  const result = await graphql(`
    query {
      allMarkdownRemark {
        nodes {
          frontmatter {
            slug
          }
        }
      }
    }
  `);

  if (result.errors) {
    reporter.panicOnBuild("Could not load posts", result.errors);
    return;
  }

  result.data.allMarkdownRemark.nodes.forEach((node) => {
    createPage({
      path: `/blog/${node.frontmatter.slug}`,
      component: path.resolve("./src/templates/post.js"),
      context: { slug: node.frontmatter.slug },
    });
  });
};
```

## 27: What is a template page?

A template page is a React component that Gatsby uses for many generated pages. For example, one `post.js` template can render every blog post. The data for each page comes from the `context` object passed to `createPage`.

## 28: How does a page query get the context value?

Gatsby passes each key in `context` to the page query as a GraphQL variable. You declare the variable in the query with a `$` sign, and Gatsby fills it in when it runs the query for that page.

```jsx
import * as React from "react";
import { graphql } from "gatsby";

export default function Post({ data }) {
  return <h1>{data.markdownRemark.frontmatter.title}</h1>;
}

export const query = graphql`
  query PostBySlug($slug: String!) {
    markdownRemark(frontmatter: { slug: { eq: $slug } }) {
      frontmatter {
        title
      }
    }
  }
`;
```

## 29: What does the gatsby-node.js file do?

`gatsby-node.js` runs in Node.js during the build. It holds the APIs that shape the data and pages, such as `createPages`, `onCreateNode`, `createSchemaCustomization` and `createResolvers`. The code here does not run in the browser.

## 30: What does onCreateNode do?

`onCreateNode` runs each time Gatsby creates a node in the data layer. You use it to add new fields to nodes, for example a `slug` field built from the file name. It is one of the most common hooks for Markdown sites.

```js
// gatsby-node.js
const { createFilePath } = require("gatsby-source-filesystem");

exports.onCreateNode = ({ node, actions, getNode }) => {
  const { createNodeField } = actions;
  if (node.internal.type === "MarkdownRemark") {
    const slug = createFilePath({ node, getNode, basePath: "posts" });
    createNodeField({ node, name: "slug", value: slug });
  }
};
```

## 31: What is createSchemaCustomization used for?

`createSchemaCustomization` lets you define your own GraphQL types and fields in `gatsby-node.js`. You use it to set exact types, to make fields nullable or required, or to add types that have no source data. It runs once before data is sourced.

## 32: What is the Head API?

The Head API is the `Head` export from a page or template. It is a React component that renders tags such as `title`, `meta` and `link`. Gatsby moves these tags into the document head of the built HTML.

## 33: How does the Head API get data?

The `Head` component receives the same `data`, `pageContext` and `location` props as the page. This means you can read page data from a page query and use it in the tags.

```jsx
export function Head({ data }) {
  return <title>{data.markdownRemark.frontmatter.title}</title>;
}
```

## 34: What is gatsby-browser.js used for?

`gatsby-browser.js` holds code that runs in the browser. Its most common use is wrapping the app in providers with `wrapRootElement`, or adding global CSS imports. It is loaded before the rest of the app starts.

## 35: What is gatsby-ssr.js used for?

`gatsby-ssr.js` runs during the static HTML build. It has the same wrapper APIs as the browser file, such as `wrapRootElement` and `wrapPageElement`, plus `onRenderBody`. Use it when a wrapper must also render into the HTML that is built.

## 36: How do you wrap every page in a provider?

Export `wrapRootElement` from `gatsby-browser.js` and `gatsby-ssr.js`. Both files need it when the provider must work during the static build too. The function receives `element` and returns it inside your provider.

```jsx
// gatsby-browser.js and gatsby-ssr.js
import * as React from "react";
import { ThemeProvider } from "./src/context/theme";

export const wrapRootElement = ({ element }) => (
  <ThemeProvider>{element}</ThemeProvider>
);
```

## 37: How do you add a global CSS file?

Import it in `gatsby-browser.js`, or import it in a layout component. Gatsby bundles the CSS for you. Importing in a layout keeps the CSS near the code that uses it.

```js
// gatsby-browser.js
import "./src/styles/global.css";
```

## 38: What is the static folder?

The `static` folder holds files that Gatsby copies to `public` without any processing. Use it for files like `robots.txt` or a favicon when they have to keep the same URL. The path in the URL is the path from the root of `static`.

## 39: What does the public folder contain?

The `public` folder is the output of `gatsby build`. It has HTML, CSS, JavaScript, image and data files that you can deploy. You should not edit files there by hand, because the next build replaces them.

## 40: What is the .cache folder?

The `.cache` folder is internal to Gatsby. It stores the data layer, compiled code and other build data so later builds can be faster. You can delete it with `gatsby clean`, and Gatsby rebuilds it.

## 41: How do you run a Gatsby site locally on a different port?

Pass the `-p` flag to `gatsby develop`. The default port is 8000. You can also set the port with the `--port` flag.

```bash
gatsby develop -p 9000
```

## 42: What is pathPrefix?

`pathPrefix` is a setting in `gatsby-config.js` that adds a base path to every page and asset URL. It is needed when the site is hosted under a subpath, such as `example.com/blog`. Gatsby adds the prefix to links for you.

```js
// gatsby-config.js
module.exports = {
  pathPrefix: "/blog",
};
```

## 43: What is the withPrefix helper?

`withPrefix` comes from `gatsby` and adds the configured `pathPrefix` to a path. You use it for plain links or image paths that are not created by `Link` or the image components. Without it, those paths break when `pathPrefix` is set.

## 44: How do you use environment variables in Gatsby?

Put them in a `.env.development` or `.env.production` file in the project root. Only variables that start with `GATSBY_` are exposed to browser code. Other variables are only for build code in Node.js.

```bash
# .env.production
GATSBY_API_URL=https://api.example.com
```

```jsx
const apiUrl = process.env.GATSBY_API_URL;
```

## 45: Why should you not put secret keys in GATSBY_ variables?

Any variable with the `GATSBY_` prefix is written into the JavaScript that the browser downloads. Anyone can read it. Keep secrets in variables without the prefix, and use them only in build code or in Gatsby Functions.

## 46: What is a Gatsby Function?

A Gatsby Function is a server-side API route. Files in `src/api` become endpoints such as `/api/hello`. They run on the server at request time, not during the build.

```js
// src/api/hello.js
export default function handler(req, res) {
  res.status(200).json({ message: "Hello from Gatsby" });
}
```

## 47: How do you fetch data in the browser from a Gatsby Function?

Call the route with `fetch` from a React component, like any other API. The route is at `/api/` followed by the file name. The function runs when the request comes in.

```jsx
import * as React from "react";

export default function Greeting() {
  const [text, setText] = React.useState("");

  React.useEffect(() => {
    fetch("/api/hello")
      .then((res) => res.json())
      .then((data) => setText(data.message));
  }, []);

  return <p>{text}</p>;
}
```

## 48: What is the Gatsby Image helper getImage?

`getImage` takes the image data from a GraphQL query and returns the object that `GatsbyImage` needs. You query `childImageSharp` with `gatsbyImageData`, pass the result to `getImage`, and then pass that to `GatsbyImage`.

## 49: What is the Script component in Gatsby?

The `Script` component from `gatsby` loads third-party scripts such as analytics. It lets you set a `strategy` that controls when the script loads, such as `post-hydrate` or `idle`. This keeps slow scripts from blocking the first render.

## 50: What is the difference between a Gatsby site and a Gatsby app?

Most Gatsby projects are mostly static content, such as blogs and marketing sites. A Gatsby app uses more client-side data and state, such as a dashboard with logins. Both use the same framework, but apps often use client-only routes, Gatsby Functions or SSR to get fresh data.

# Moderate Questions (51-100)

## 51: How do you build a blog from Markdown files?

Install `gatsby-source-filesystem` and `gatsby-transformer-remark`. Point the file source at your posts folder, then use `onCreateNode` to add a slug, and `createPages` to create a page for each post with a template. Each post's frontmatter is available in GraphQL.

## 52: How do you query Markdown frontmatter?

Frontmatter fields appear under `frontmatter` on the `MarkdownRemark` node. You select them in a query just like other fields. The rendered HTML is in the `html` field.

```jsx
export const query = graphql`
  query BlogList {
    allMarkdownRemark(sort: { frontmatter: { date: DESC } }) {
      nodes {
        excerpt
        frontmatter {
          title
          date(formatString: "MMMM D, YYYY")
        }
        fields {
          slug
        }
      }
    }
  }
`;
```

## 53: How do you show the Markdown HTML in a page?

Use the `html` field from the query and place it in the page with `dangerouslySetInnerHTML`. Only do this with content you trust, such as your own Markdown files.

```jsx
export default function Post({ data }) {
  const post = data.markdownRemark;
  return (
    <article>
      <h1>{post.frontmatter.title}</h1>
      <div dangerouslySetInnerHTML={{ __html: post.html }} />
    </article>
  );
}
```

## 54: What is the difference between MDX and Markdown in Gatsby?

Markdown is plain text with formatting. MDX is Markdown that can include React components and JSX. Use `gatsby-plugin-mdx` when you need components inside content, and use `gatsby-transformer-remark` for simple Markdown.

## 55: How do you sort and filter a GraphQL collection in Gatsby?

Use arguments like `sort` and `filter` on the collection field, for example `allMarkdownRemark`. The filter uses operators such as `eq`, `ne`, `in` and `regex`. This moves the work to build time, so the page gets only the data it needs.

```jsx
export const query = graphql`
  query DraftPosts {
    allMarkdownRemark(
      filter: { frontmatter: { draft: { ne: true } } }
      sort: { frontmatter: { date: DESC } }
      limit: 10
    ) {
      nodes {
        frontmatter {
          title
        }
      }
    }
  }
`;
```

## 56: How do you add pagination to a Gatsby blog?

Create the list pages in `createPages` by splitting the posts into groups, for example 10 per page. Pass the page number and the total page count as `context`, and use them in the template query to find the right posts. Link between pages with `Link`.

## 57: What does the limit and skip argument do in a query?

`limit` sets the maximum number of nodes returned, and `skip` drops the first nodes. Together they give you one page of results. In a paginated template, you can compute `skip` from the page number in `context`.

## 58: How do you create a page that uses a dynamic route with a parameter?

Create a page in `createPages` with a path that includes the value, for example `/tags/react`. Pass the value in `context`, and read it in the page query. For a route built from a node field, Gatsby also supports the file system route API. A file named `src/pages/{MarkdownRemark.frontmatter__slug}.js` creates one page per post.

## 59: What is the gatsby-plugin-sharp plugin?

`gatsby-plugin-sharp` uses the Sharp library to resize and convert images at build time. It creates the `childImageSharp` fields that `gatsby-plugin-image` reads. You need it for any optimized images in Gatsby.

## 60: What is a placeholder in gatsby-plugin-image?

A placeholder is a small image or color shown while the full image loads. The options are `blurred`, `dominantColor`, `tracedSVG` and `none`. Set it with the `placeholder` prop on `StaticImage` or `GatsbyImage`.

## 61: How do you make an image responsive?

Use `layout` in `StaticImage`, or set `layout` in the `gatsbyImageData` query options. A `constrained` layout keeps the image within its container. A `fullWidth` layout makes it stretch across the full width.

```jsx
<StaticImage
  src="../images/banner.jpg"
  alt="Banner"
  layout="fullWidth"
  placeholder="dominantColor"
/>
```

## 62: What is the Gatsby Head export for a template?

A template can export `Head` the same way a page does. It gets the page query data through props. Use this for per-post titles, meta descriptions and Open Graph tags.

## 63: How do you add a sitemap?

Install `gatsby-plugin-sitemap` and list it in `gatsby-config.js`. It creates a `sitemap-index.xml` file for your site when you build. It needs `siteUrl` in `siteMetadata` so the URLs are complete.

## 64: How do you add an RSS feed?

Install `gatsby-plugin-feed` and configure it with a GraphQL query that lists the posts. The plugin writes the feed file during the build. Set `siteUrl` in `siteMetadata` first.

## 65: What is gatsby-plugin-manifest?

`gatsby-plugin-manifest` creates a web app manifest and icons for your site. It makes the site installable on phones and desktops. You pass the app name, colors and an icon file in its options.

## 66: What is Partytown?

Partytown is a library that runs third-party scripts in a web worker, so they do not block the main thread. Gatsby has a `gatsby-plugin-partytown` plugin for it. You use it for analytics or tag managers that are slow to load.

## 67: How do you use a third-party analytics script with the Script component?

Import `Script` from `gatsby` in a layout, then set `strategy="post-hydrate"` or `strategy="idle"`. Pass the `src` or inline code to it. The strategy controls when the browser loads the script.

```jsx
import * as React from "react";
import { Script } from "gatsby";

export default function Layout({ children }) {
  return (
    <>
      {children}
      <Script src="https://www.example.com/analytics.js" strategy="idle" />
    </>
  );
}
```

## 68: How do you pull data from a headless CMS?

Install the source plugin for that CMS, for example `gatsby-source-contentful` or `gatsby-source-wordpress`. Add your credentials as environment variables. The plugin creates nodes in the data layer, and you query them like local files.

## 69: Why should CMS credentials be in environment variables?

Keeping the keys in `.env` files and CI settings stops them from going into your code repository. Only the build process needs the credentials. Keys that browser code needs should be read-only public tokens.

## 70: How do you handle a CMS that has many updates?

Gatsby needs a rebuild to show CMS changes on a static site. You can use webhooks from the CMS to trigger a build on your host, such as Netlify. Incremental builds and preview builds on your host help editors see changes sooner.

## 71: What is a webhook in a Gatsby workflow?

A webhook is a call the CMS sends to your build host when content changes. The host then starts a new build. This keeps the static site up to date without a manual deploy.

## 72: How do you show content on the client only?

Check that code runs in the browser before using browser APIs such as `window` or `localStorage`. Gatsby renders pages on the server during the build, so these APIs are missing at that point. Use `useEffect` to read them after the first render.

```jsx
import * as React from "react";

export default function Theme() {
  const [theme, setTheme] = React.useState("light");

  React.useEffect(() => {
    setTheme(window.localStorage.getItem("theme") || "light");
  }, []);

  return <p>Theme: {theme}</p>;
}
```

## 73: What is the difference between useEffect and useLayoutEffect in Gatsby?

Both run only in the browser after mount, so both are safe for browser APIs. `useLayoutEffect` runs before paint, which matters for layout work. In a static build, `useLayoutEffect` produces a warning during the server render, so use `useEffect` where you can.

## 74: How do you handle a 404 page?

Create `src/pages/404.js` and export a component from it. Gatsby uses this file for any route that does not match. You can export a `Head` from it for the title.

## 75: How do you add a custom 404 with a query?

Write a page query in `src/pages/404.js` like any other page. Gatsby runs it at build time for the 404 page. Use it for a site title or a link list in the not-found page.

## 76: What is Deferred Static Generation?

Deferred Static Generation, or DSG, is a Gatsby option that skips building some pages at build time. Gatsby builds those pages the first time a user requests them, then serves the saved HTML. This shortens builds for sites with many pages.

## 77: What is Server-Side Rendering in Gatsby?

SSR in Gatsby renders a page on the server for each request, instead of at build time. It is set per page, and the page docs show the exact export to use. It is useful for pages that need fresh data on each visit.

## 78: When should you pick SSR over a static page?

Pick SSR when the data changes per request, such as a user dashboard or a price that changes often. Static pages are faster to serve and cheaper to host. Use SSR only for the pages that need it.

## 79: What is the gatsby-plugin-offline or service worker feature?

Gatsby can add a service worker for offline use and faster repeat visits. Offline support is not part of a default Gatsby site, so you need to set it up yourself. Check the current plugin docs before you add a service worker to a project.

## 80: How do you add a plugin that only runs in production?

Use an `if` check in `gatsby-config.js` based on `process.env.NODE_ENV`. Gatsby sets this value to `production` for `gatsby build`. Plugins that only make sense in production, like analytics, can be added with a conditional.

```js
// gatsby-config.js
const plugins = [];

if (process.env.NODE_ENV === "production") {
  plugins.push("gatsby-plugin-google-gtag");
}

module.exports = {
  plugins,
};
```

## 81: How do you set the redirect rules on a Gatsby site?

Redirects are usually handled by the host. Netlify, for example, reads a `_redirects` file or a `netlify.toml` file. A file in the `static` folder is copied to the output, so a `static/_redirects` file ends up at the site root.

## 82: How do you create a page that has a lot of data but loads quickly?

Query only the fields you need, because Gatsby includes the query result in the page data. Use `gatsby-plugin-image` for images, and split large components with `React.lazy` where the component is not needed on first render. Avoid big JSON files in the page query.

## 83: What is the GraphQL field alias in Gatsby?

An alias lets you rename a field in the query result. You write `alias: field` in the query. This helps when two fields come from the same type with different arguments.

```jsx
export const query = graphql`
  query {
    latest: allMarkdownRemark(limit: 1) {
      nodes {
        frontmatter {
          title
        }
      }
    }
  }
`;
```

## 84: How do you check the data shape in Gatsby?

Open GraphiQL at `/___graphql` in the dev server. The explorer shows every type and field, and you can run queries to see the output. The schema helps you find the exact field names for your page queries.

## 85: What is a fragment in a Gatsby query?

A fragment is a reusable set of fields on a type. You define it with the `fragment` keyword and use it with `...`. Fragments keep queries short when several pages show the same fields.

```jsx
export const query = graphql`
  query {
    markdownRemark {
      ...PostFields
    }
  }

  fragment PostFields on MarkdownRemark {
    frontmatter {
      title
    }
  }
`;
```

## 86: How do you run a query only for some pages?

Page queries run for each page that uses them. You can use a `filter` in the query or a `context` value to limit the data. For a shared list, use a static query in one component instead of repeating the same page query.

## 87: How do you use TypeScript with Gatsby?

Start from the TypeScript starter, or rename your files to `.tsx` and add a `tsconfig.json`. Then type the `data` prop with a type that matches the page query.

## 88: How do you add Tailwind CSS to Gatsby?

Follow the Tailwind guide for Gatsby. In short, install Tailwind, add its directives to a CSS file, and import that file in your layout or `gatsby-browser.js`. The Tailwind config must list your `src` files in its `content` paths so unused classes are removed.

## 89: How do you add styled-components to Gatsby?

Install `styled-components` and `babel-plugin-styled-components`, or use the `gatsby-plugin-styled-components` plugin. The plugin adds server rendering support, so styles are included in the built HTML.

## 90: What does the gatsby-plugin-sharp cache do?

Sharp writes resized images to a cache so that later builds reuse them. Gatsby keeps this cache in its build folders. Clearing the cache with `gatsby clean` makes the next build slower.

## 91: How do you debug a slow Gatsby build?

Run the build with more output and look at the step times that Gatsby prints. Check the data layer size, big images, and plugins that query the whole collection. Splitting queries and reducing the number of pages usually helps the most.

## 92: What is the Gatsby Cloud role in a Gatsby project today?

Gatsby Cloud was a hosting and build service for Gatsby sites. Netlify took it over after the 2023 acquisition, and its features now live in Netlify. Existing projects may still see Gatsby Cloud docs, but new projects usually host on Netlify or another host.

## 93: What are the main hosts for a static Gatsby site?

Netlify, Vercel, Cloudflare Pages, GitHub Pages and AWS Amplify can all host the `public` output. You need to set the build command to `gatsby build` and the publish folder to `public`. SSR and Gatsby Functions need a host that supports those features.

## 94: How do you deploy a Gatsby site to Netlify?

Connect your repository in Netlify and set the build command to `gatsby build` and the publish directory to `public`. Netlify builds the site on each push. The Gatsby adapter handles Functions and SSR on Netlify.

## 95: Why does a Gatsby site need a Node.js version set?

Gatsby 5 needs a supported version of Node.js. Setting the version with an `.nvmrc` file, or with the `engines` field in `package.json`, makes local and CI builds use the same version. Mismatched versions cause hard-to-read build errors.

## 96: What is the gatsby-plugin-google-gtag plugin?

It adds Google Analytics 4 tracking with the Google tag. You set the measurement ID in the plugin options. The plugin sends page views when the route changes.

## 97: How do you show a loading state for a client-side fetch?

Store a loading flag in React state and set it to `true` before the request starts. Set it back to `false` when the response arrives or fails. Show a placeholder while it is `true`, because the build has no fetched data to show.

## 98: What is the difference between gatsby-link and the Link component?

`Link` is the component you import from `gatsby`. It is the same component that older code imports from `gatsby-link`. Use `Link` from `gatsby` in new code, and remove the separate `gatsby-link` import when you update old files.

## 99: How do you test a Gatsby site?

Use Jest or Vitest for component tests, and wrap the page in the same providers that `wrapRootElement` adds. Use Playwright or Cypress for end-to-end tests on the built site. Run the test against `gatsby build` and `gatsby serve` output to catch build problems.

## 100: How do you upgrade Gatsby to a new major version?

Read the migration guide for that version, then update `gatsby` and the Gatsby plugins together. Run `gatsby build` and check the warnings, because plugins with old versions often break. Upgrade one major version at a time to keep the changes manageable.

# Advanced Questions (101-150)

## 101: How is Gatsby's data layer stored internally?

Gatsby keeps nodes in a Redux store that runs in Node.js during the build. Each node is a plain object with an `id`, an `internal` block, and its fields. Gatsby also saves this store to the `.cache` folder so later builds can start from it.

## 102: What does the internal block on a node hold?

The `internal` block holds `type`, `contentDigest` and `owner`. Gatsby uses `contentDigest` to see if a node changed since the last build. `owner` is the plugin that created the node, so only that plugin can change it.

## 103: How does Gatsby decide that a node has changed?

Gatsby compares the `contentDigest` of the node with the value saved from the last build. If the digest is the same, Gatsby skips the work for that node. Plugins create the digest with `createContentDigest` from `gatsby-core-utils`.

```js
// gatsby-node.js
const { createContentDigest } = require("gatsby-core-utils");

exports.sourceNodes = ({ actions, createNodeId }) => {
  const { createNode } = actions;
  const post = { id: "1", title: "Hello" };
  createNode({
    id: createNodeId(`post-${post.id}`),
    title: post.title,
    internal: {
      type: "Post",
      contentDigest: createContentDigest(post),
    },
  });
};
```

## 104: Why does the sourceNodes contentDigest matter for performance?

Without a good digest, Gatsby reprocesses every node and downstream transformers on each build. A stable digest lets incremental builds skip unchanged data. Wrong digests can also hide changes, so the digest must cover every field that matters.

## 105: What is the order of the main Gatsby build APIs?

Roughly, Gatsby calls `onPreInit` and `onPreBootstrap` first, then `createSchemaCustomization`, then `sourceNodes`, with `onCreateNode` for each node as it is created. After that come `createResolvers` and `createPages`, and then `onPostBootstrap`. Page queries run after the pages exist, so the order matters when one API depends on another.

## 106: Why would you use createSchemaCustomization instead of inferring types?

Gatsby guesses field types from the data it sees, which can change between builds if a field is empty. An explicit schema makes types stable and lets you mark fields as required. It also lets you add computed fields on your own types without extra nodes.

```js
// gatsby-node.js
exports.createSchemaCustomization = ({ actions }) => {
  actions.createTypes(`
    type Post implements Node {
      title: String!
      publishedAt: Date @dateformat
    }
  `);
};
```

## 107: What does createResolvers do?

`createResolvers` adds or changes resolver functions for GraphQL types. You use it to compute a field from other data, such as a word count from a body field. The resolver runs when a query asks for that field.

## 108: How do you change the webpack config in Gatsby?

Use the `onCreateWebpackConfig` API in `gatsby-node.js`. It gives you the `actions.setWebpackConfig` function, which merges your config into the build. Use `stage` to limit changes to the build or develop stages.

```js
// gatsby-node.js
exports.onCreateWebpackConfig = ({ actions }) => {
  actions.setWebpackConfig({
    resolve: {
      alias: {
        "@components": require("path").resolve(__dirname, "src/components"),
      },
    },
  });
};
```

## 109: What is the page-data.json file?

Gatsby writes a `page-data.json` file for each page. It contains the page query result and the context. The browser fetches it when a user navigates to a page, so navigation does not need a full reload.

## 110: What are the app-data.json and the page-data files for?

`app-data.json` holds the data the app needs for every route, such as the build hash. `page-data` files hold the query results for each page. Together they let the browser load the next page without fetching the whole site data.

## 111: What is the lifecycle of a page navigation in Gatsby?

When you click a `Link`, Gatsby prefetches the page's JavaScript chunk and page data. On the click, it renders the new page in the same document without a reload. The browser history is updated, so back and forward buttons work.

## 112: How does Gatsby split JavaScript into chunks?

Gatsby uses webpack code splitting so each page has its own JavaScript chunk. Shared code goes into common chunks. A user only downloads the chunks for the pages they open, plus the framework code.

## 113: How do you reduce the JavaScript size of a Gatsby site?

Keep page components small, avoid importing large libraries in shared layouts, and use dynamic `import()` for heavy widgets. Check the bundle with a tool like `webpack-bundle-analyzer`. Moving work to build time with page queries also cuts the JavaScript a page needs.

## 114: What is the role of hydration in Gatsby?

Gatsby renders the HTML at build time. When the JavaScript loads in the browser, React hydrates the markup so it becomes interactive. A mismatch between the server markup and the first browser render causes a hydration warning, which you should fix.

## 115: What causes a hydration mismatch in Gatsby?

A common cause is rendering values that differ between build and browser, such as the current time, `window` checks in render code, or random IDs. Move these into `useEffect`, or make the value stable at build time. Fixing the cause is better than hiding the warning.

## 116: How do you make a Gatsby site handle very large content sets?

Use incremental builds, deferred static generation for rarely used pages, and paginated page lists. Limit each page query to the fields it needs. Store big images in a CDN with the image plugins, and keep the number of pages that rebuild on each content change small.

## 117: What is the Gatsby image CDN?

Gatsby Cloud had an image CDN that served resized images from its own servers. Since the Netlify acquisition, image hosting depends on your host and plugins. Check the current Netlify and Gatsby docs before you plan on a CDN for a new project.

## 118: How does Gatsby handle caching of plugin work?

Plugins can use Gatsby's cache API to store expensive results, such as remote image downloads. The cache persists in `.cache` between builds. A plugin should use a stable key so a later build can reuse the result.

## 119: What is the touchNode function for?

`touchNode` marks a node as still in use during a build. Gatsby removes nodes that no source created in the last build. A plugin calls `touchNode` for nodes that it did not change, so they are not deleted.

## 120: What are the trade-offs of building a site with many pages at build time?

Static pages are fast to serve and cheap to host, but builds get slower as the page count grows. Each content change can trigger a long rebuild. DSG, incremental builds and smaller query sets reduce this, and SSR moves the cost to each request.

## 121: How do you protect a Gatsby site from XSS when rendering CMS HTML?

Only render HTML from sources you trust, or sanitize it first with a library such as DOMPurify before using `dangerouslySetInnerHTML`. Restrict who can edit the CMS, and set a Content Security Policy header on the host. Never put raw user input in the HTML without cleaning it.

```jsx
import * as React from "react";
import DOMPurify from "dompurify";

export default function Comment({ html }) {
  return <div dangerouslySetInnerHTML={{ __html: DOMPurify.sanitize(html) }} />;
}
```

## 122: How do you keep secrets safe in a static Gatsby build?

Keep tokens in environment variables that have no `GATSBY_` prefix, and use them only in `gatsby-node.js` or Gatsby Functions. Anything in the browser bundle or the `public` folder is public. Check the built output with a search for your key before you deploy.

## 123: Should GraphQL introspection be on in production?

For a static build, the GraphQL layer is not served to the browser, so it is not a public API. Still, do not expose internal data in your pages. If you run a Gatsby Function that queries a CMS, limit what it returns.

## 124: How do you handle authentication in a Gatsby site?

A static site cannot keep a secret in the browser. Use an auth service that issues tokens, and do the protected work in Gatsby Functions or an SSR page. Client-only routes can check a token, but the content must be protected on the server too.

## 125: How do you handle a preview of unpublished CMS content?

Use a preview mode that builds or fetches draft content with a separate token. The CMS source plugin often has a preview option. Keep preview URLs on a separate host or behind a secret, so drafts do not leak to the public site.

## 126: Is Gatsby still a good choice for a new project?

It depends on the project. Gatsby still works and has a large plugin catalog, but its development pace has slowed since the Netlify acquisition. For a new project, compare it with Next.js, Astro and Remix, and pick the one your team can maintain for years.

## 127: What happened to Gatsby after Netlify acquired it?

Netlify bought Gatsby Inc. in February 2023 and took over Gatsby Cloud. The framework stayed open source, and Netlify said it would keep it maintained. Since then, development activity has slowed, so check the release history before you commit.

## 128: What is the current version of Gatsby to target?

Gatsby 5 is the current major line. The latest release I could confirm is 5.16, from January 2026, which added React 19 peer support. Check the npm registry or the release notes before you start a project, because newer patch releases may exist.

## 129: What signs show that a Gatsby project needs migration?

Watch for plugins that have not been updated in a long time, builds that fail on new Node.js versions, and security alerts with no fix. Also watch for React versions that the plugins cannot support. A project with several of these signs should plan a move.

## 130: What are the main migration options from Gatsby?

The common options are Next.js, Astro, Remix and plain React with a build tool such as Vite. Astro suits content sites that are mostly static, and Next.js suits apps that need SSR and server features. Pick based on the features you use, not on the framework that is most popular.

## 131: How do you migrate a Gatsby blog to Astro?

Move Markdown files into Astro content collections and convert the frontmatter schema. Replace page queries with collection queries in Astro's page files. Rebuild the layouts and move the images to Astro's image component.

## 132: How do you migrate Gatsby pages to Next.js?

Recreate each page in the `app` or `pages` folder that Next.js uses, since file routes are similar. Replace `Link` from `gatsby` with `Link` from `next/link`, and replace `StaticImage` and `GatsbyImage` with `next/image`. Move data fetching from GraphQL to `fetch` or your CMS client.

## 133: What replaces the Head export when you migrate to Next.js?

Next.js uses a `metadata` export or a `generateMetadata` function in the app router. You move the title and meta values into that export. The Gatsby `Head` component has no direct one-to-one match in Next.js, so each page needs its own export.

## 134: What replaces Gatsby's GraphQL data layer after a migration?

Most migrations replace GraphQL with direct data calls. Use the CMS SDK, a REST API or the file system in build code. Some teams keep GraphQL by using a separate GraphQL server, but that adds a new service to run.

## 135: How do you move Gatsby's Markdown content during a migration?

Copy the Markdown files and keep the same folder layout and slugs, so URLs stay the same. Convert the frontmatter to the new framework's schema, and check that the rendered HTML matches. Use redirects for any URL that changes.

## 136: How do you keep SEO when moving from Gatsby to another framework?

Keep the same URL paths, titles, descriptions and canonical tags. Set up 301 redirects for any path that changes. Compare the sitemap before and after the move, and submit the new sitemap to search engines.

## 137: How do you migrate images from gatsby-plugin-image?

Keep the original image files and replace the optimized image components with the new framework's image component. Check the sizes and placeholders on key pages. Set the same width and height values, so layout does not shift while images load.

## 138: What are the risks of staying on Gatsby for a long time?

Plugins may stop working with new versions of React or Node.js. Security fixes may come late, and hiring can get harder because fewer developers work with Gatsby. Plan the upgrade path early, so you do not have to move in a rush.

## 139: How do you run an old Gatsby site during a migration?

Keep the Gatsby site live while you build the new one in a separate repository. Route some paths to the new site with the host's rewrite rules, and move section by section. Compare the output of both sites before you switch all traffic.

## 140: How do you test a migration from Gatsby?

Build a list of important URLs and compare the title, main content and status codes between the old and new sites. Run visual tests on key layouts, and check that the sitemap and redirects work. Use a staging host for the new site before you change DNS.

## 141: What is a good way to split a large Gatsby site in a migration?

Move one section at a time, such as the blog, then the docs, then the marketing pages. Each section has its own routes and data, so you can test it alone. This keeps risk low and lets the team learn the new stack as they go.

## 142: How do you handle Gatsby plugins that have no replacement?

Check whether the feature is still needed. If it is, write a small module in the new framework that does the same job, and keep the function close to what the plugin did. Avoid copying the whole plugin, because its code may depend on Gatsby internals.

## 143: How do you keep the Gatsby data layer in a hybrid setup?

Some teams run the new framework for new pages and keep Gatsby for old pages, with one shared data source such as the CMS API. This avoids double work on content, but both builds must read the same content version. Set a clear date when the old site will be removed.

## 144: What should you check when you move a Gatsby site to SSR?

Check each browser-only API, such as `window` and `localStorage`, because the server has no browser. Watch for hydration mismatches, and check caching at the host. Measure the response time per request, since SSR costs more than static files.

## 145: How do you reduce the build time of a large Gatsby site?

Use incremental builds on a host that supports them, and limit the page queries to the fields you use. Move rarely used pages to DSG, and cache remote images through the plugin cache. Check for slow plugins with the build timing output.

## 146: How do you choose between Gatsby and Astro for a content site?

Astro ships less JavaScript by default and has content collections built in. Gatsby has a large set of source plugins and a GraphQL data layer that many teams already know. For a new content site with little interactivity, Astro is often the simpler choice today.

## 147: How do you choose between Gatsby and Next.js for an app?

Next.js has a larger community, supports SSR and server actions, and is actively used by many teams. Gatsby is mostly a static site tool, with some SSR and Functions support. For a web app with logins and server data, Next.js is usually the better fit.

## 148: How do you write a migration plan for a Gatsby site?

List the pages, plugins, data sources and integrations. Mark the ones that are hard to move, such as custom plugins and CMS previews. Set milestones for each section, a test plan, a rollback plan, and a date to switch traffic.

## 149: What would you tell a team that has a Gatsby site with many unmaintained plugins?

Start with an audit of the plugins and their last release dates. Update the ones that matter, remove the ones that do not, and write down the risks. Then plan a migration for the main sections and set a date, so the team is not forced to move later.

## 150: What is the most important thing to check before you choose Gatsby today?

Check the release history, the plugin health and the team's skills. Gatsby works well for a static blog or marketing site that the team already knows. For new work, weigh the slower pace of the project against the benefits of the framework, and keep a migration path in mind.
