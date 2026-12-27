# TanStack Docs Interview Questions and Answers

_Last updated: December 6, 2026_

This file has 120 interview questions and answers about TanStack Docs, the tanstack.com website and docs system: 40 easy, 40 moderate and 40 advanced. The answers describe the tanstack.com repository as it is on the main branch in December 2026. Library docs are read from each TanStack repository, so the details of each library's own docs live in its own repo.

## Table of Contents

- [Easy Questions (1-40)](#easy-questions-1-40)
- [Moderate Questions (41-80)](#moderate-questions-41-80)
- [Advanced Questions (81-120)](#advanced-questions-81-120)

### Easy Questions (1-40)

- [1: What is tanstack.com?](#1-what-is-tanstackcom)
- [2: What is tanstack.com built with?](#2-what-is-tanstackcom-built-with)
- [3: What do you need to run the site on your machine?](#3-what-do-you-need-to-run-the-site-on-your-machine)
- [4: What URL shape does a library doc page have?](#4-what-url-shape-does-a-library-doc-page-have)
- [5: What does the version segment "latest" mean?](#5-what-does-the-version-segment-latest-mean)
- [6: Where is the list of TanStack libraries kept?](#6-where-is-the-list-of-tanstack-libraries-kept)
- [7: What does the repo field look like on a library entry?](#7-what-does-the-repo-field-look-like-on-a-library-entry)
- [8: Where do the library doc pages come from?](#8-where-do-the-library-doc-pages-come-from)
- [9: What is the docs/config.json file for?](#9-what-is-the-docsconfigjson-file-for)
- [10: What happens if a library has no docs/config.json?](#10-what-happens-if-a-library-has-no-docsconfigjson)
- [11: What are the top-level keys in config.json?](#11-what-are-the-top-level-keys-in-configjson)
- [12: What fields does a sidebar section have?](#12-what-fields-does-a-sidebar-section-have)
- [13: What does the to field hold in a sidebar entry?](#13-what-does-the-to-field-hold-in-a-sidebar-entry)
- [14: What do addedAt and updatedAt do?](#14-what-do-addedat-and-updatedat-do)
- [15: What is the badge field for?](#15-what-is-the-badge-field-for)
- [16: Which values can the tab field take?](#16-which-values-can-the-tab-field-take)
- [17: What is docsRoot and what is its default?](#17-what-is-docsroot-and-what-is-its-default)
- [18: What does defaultDocs do?](#18-what-does-defaultdocs-do)
- [19: What does a framework-specific page path look like?](#19-what-does-a-framework-specific-page-path-look-like)
- [20: Which frameworks can a library list?](#20-which-frameworks-can-a-library-list)
- [21: What is the redirect_from field in a docs page?](#21-what-is-the-redirect_from-field-in-a-docs-page)
- [22: How do you write a callout in a docs page?](#22-how-do-you-write-a-callout-in-a-docs-page)
- [23: How do you show code examples as file tabs?](#23-how-do-you-show-code-examples-as-file-tabs)
- [24: What is a package manager tab?](#24-what-is-a-package-manager-tab)
- [25: How do you give a package command only for one framework?](#25-how-do-you-give-a-package-command-only-for-one-framework)
- [26: What modes does the package manager tab support?](#26-what-modes-does-the-package-manager-tab-support)
- [27: Which Markdown features do the docs support?](#27-which-markdown-features-do-the-docs-support)
- [28: What frontmatter fields do docs pages use?](#28-what-frontmatter-fields-do-docs-pages-use)
- [29: Which search engine does tanstack.com use?](#29-which-search-engine-does-tanstackcom-use)
- [30: Can each library set its own search index?](#30-can-each-library-set-its-own-search-index)
- [31: What is llms.txt on tanstack.com?](#31-what-is-llmstxt-on-tanstackcom)
- [32: What is the Copy page button?](#32-what-is-the-copy-page-button)
- [33: How do you get a doc page as raw Markdown?](#33-how-do-you-get-a-doc-page-as-raw-markdown)
- [34: Does each library have an npm stats page?](#34-does-each-library-have-an-npm-stats-page)
- [35: What happens when an optional service is not configured?](#35-what-happens-when-an-optional-service-is-not-configured)
- [36: Does local development need internet access?](#36-does-local-development-need-internet-access)
- [37: What is the Kapa docs assistant?](#37-what-is-the-kapa-docs-assistant)
- [38: Which tab on a library page lists examples?](#38-which-tab-on-a-library-page-lists-examples)
- [39: Where do you send a bug report about the website?](#39-where-do-you-send-a-bug-report-about-the-website)
- [40: What does the MCP server on tanstack.com provide now?](#40-what-does-the-mcp-server-on-tanstackcom-provide-now)

### Moderate Questions (41-80)

- [41: How does the site load a doc page in production?](#41-how-does-the-site-load-a-doc-page-in-production)
- [42: How does local development choose between a local copy and GitHub?](#42-how-does-local-development-choose-between-a-local-copy-and-github)
- [43: How do you force remote docs in development?](#43-how-do-you-force-remote-docs-in-development)
- [44: Why does an edit to a local docs file not show up right away?](#44-why-does-an-edit-to-a-local-docs-file-not-show-up-right-away)
- [45: How do you preview a change to a library's docs?](#45-how-do-you-preview-a-change-to-a-librarys-docs)
- [46: What must you do when you add a new docs page to a library?](#46-what-must-you-do-when-you-add-a-new-docs-page-to-a-library)
- [47: How do library doc changes reach the live site?](#47-how-do-library-doc-changes-reach-the-live-site)
- [48: Which pushes does the webhook watch?](#48-which-pushes-does-the-webhook-watch)
- [49: What does scripts/sync-docs-webhooks.ts do?](#49-what-does-scriptssync-docs-webhooksts-do)
- [50: What does the ref field in a doc's frontmatter do?](#50-what-does-the-ref-field-in-a-docs-frontmatter-do)
- [51: What is testedWith for?](#51-what-is-testedwith-for)
- [52: What does the updated frontmatter field mean?](#52-what-does-the-updated-frontmatter-field-mean)
- [53: Why should you not bulk-update the updated field?](#53-why-should-you-not-bulk-update-the-updated-field)
- [54: How does the config loader set cache headers?](#54-how-does-the-config-loader-set-cache-headers)
- [55: How do version numbers map to git refs?](#55-how-do-version-numbers-map-to-git-refs)
- [56: What is the difference between latestVersion and availableVersions?](#56-what-is-the-difference-between-latestversion-and-availableversions)
- [57: What happens when someone opens the latest version by its number?](#57-what-happens-when-someone-opens-the-latest-version-by-its-number)
- [58: How do you add a new major version of a library to the site?](#58-how-do-you-add-a-new-major-version-of-a-library-to-the-site)
- [59: Why is docsRoot needed for monorepos?](#59-why-is-docsroot-needed-for-monorepos)
- [60: What does the visible flag do?](#60-what-does-the-visible-flag-do)
- [61: What is the sitemap field on a library entry?](#61-what-is-the-sitemap-field-on-a-library-entry)
- [62: How do runnable code blocks in a docs page work?](#62-how-do-runnable-code-blocks-in-a-docs-page-work)
- [63: What are the rules for a group name?](#63-what-are-the-rules-for-a-group-name)
- [64: What does the collapsed attribute do on a code block?](#64-what-does-the-collapsed-attribute-do-on-a-code-block)
- [65: What happens if the group metadata is invalid?](#65-what-happens-if-the-group-metadata-is-invalid)
- [66: What is the reserved file path for runnable examples?](#66-what-is-the-reserved-file-path-for-runnable-examples)
- [67: What does every runnable entry file need?](#67-what-does-every-runnable-entry-file-need)
- [68: How are repository examples embedded in a docs page?](#68-how-are-repository-examples-embedded-in-a-docs-page)
- [69: Which editors can open an example in a new tab?](#69-which-editors-can-open-an-example-in-a-new-tab)
- [70: What is the badge field on a library entry?](#70-what-is-the-badge-field-on-a-library-entry)
- [71: What does statsAvailable do?](#71-what-does-statsavailable-do)
- [72: What is npmPackageNames used for?](#72-what-is-npmpackagenames-used-for)
- [73: How does a library get its own npm stats page?](#73-how-does-a-library-get-its-own-npm-stats-page)
- [74: How do the badges and colors of a library get set?](#74-how-do-the-badges-and-colors-of-a-library-get-set)
- [75: What does the MCP server on tanstack.com expose?](#75-what-does-the-mcp-server-on-tanstackcom-expose)
- [76: How do you use the TanStack documentation tools over MCP now?](#76-how-do-you-use-the-tanstack-documentation-tools-over-mcp-now)
- [77: How does the site find the docs folder of a library from its config?](#77-how-does-the-site-find-the-docs-folder-of-a-library-from-its-config)
- [78: What does the Open in Claude button send?](#78-what-does-the-open-in-claude-button-send)
- [79: What is the site's rule for keeping the TanChat chat product private?](#79-what-is-the-sites-rule-for-keeping-the-tanchat-chat-product-private)
- [80: What happened to the standalone Builder product?](#80-what-happened-to-the-standalone-builder-product)

### Advanced Questions (81-120)

- [81: Why does tanstack.com read docs from GitHub instead of keeping its own copy?](#81-why-does-tanstackcom-read-docs-from-github-instead-of-keeping-its-own-copy)
- [82: What is the main trade-off of the docs cache?](#82-what-is-the-main-trade-off-of-the-docs-cache)
- [83: How does the config loader handle bad input?](#83-how-does-the-config-loader-handle-bad-input)
- [84: Why does the config schema mark docSearch as deprecated?](#84-why-does-the-config-schema-mark-docsearch-as-deprecated)
- [85: How does the tab value resolve when a section and a child both set it?](#85-how-does-the-tab-value-resolve-when-a-section-and-a-child-both-set-it)
- [86: How would you move a docs page to a new path without breaking links?](#86-how-would-you-move-a-docs-page-to-a-new-path-without-breaking-links)
- [87: What should you check before adding a redirect_from entry?](#87-what-should-you-check-before-adding-a-redirect_from-entry)
- [88: How is the updated date computed for a page that uses ref?](#88-how-is-the-updated-date-computed-for-a-page-that-uses-ref)
- [89: Why must the freshness date come from content and not from the request time?](#89-why-must-the-freshness-date-come-from-content-and-not-from-the-request-time)
- [90: What is the risk of setting testedWith without running the example?](#90-what-is-the-risk-of-setting-testedwith-without-running-the-example)
- [91: How does the runnable example run in the browser?](#91-how-does-the-runnable-example-run-in-the-browser)
- [92: What do you lose when you use an example with no group or entry?](#92-what-do-you-lose-when-you-use-an-example-with-no-group-or-entry)
- [93: How do you test a docs change that includes a runnable example?](#93-how-do-you-test-a-docs-change-that-includes-a-runnable-example)
- [94: How does loadDocsRoute decide what to return for a docs path?](#94-how-does-loaddocsroute-decide-what-to-return-for-a-docs-path)
- [95: What is the purpose of the docs path manifest?](#95-what-is-the-purpose-of-the-docs-path-manifest)
- [96: How does the route tree handle versions?](#96-how-does-the-route-tree-handle-versions)
- [97: What happens when a library has a new branch name for a version?](#97-what-happens-when-a-library-has-a-new-branch-name-for-a-version)
- [98: How would you debug a docs page that shows old content after a merge?](#98-how-would-you-debug-a-docs-page-that-shows-old-content-after-a-merge)
- [99: How would you debug a sidebar entry that does not show?](#99-how-would-you-debug-a-sidebar-entry-that-does-not-show)
- [100: What are the main quality gates for the site repo?](#100-what-are-the-main-quality-gates-for-the-site-repo)
- [101: How does content collections fit in the build?](#101-how-does-content-collections-fit-in-the-build)
- [102: How are database changes applied to the site?](#102-how-are-database-changes-applied-to-the-site)
- [103: Which site features stop working without a database?](#103-which-site-features-stop-working-without-a-database)
- [104: How does the site deploy?](#104-how-does-the-site-deploy)
- [105: Why does the GitHub token matter for the docs?](#105-why-does-the-github-token-matter-for-the-docs)
- [106: What does the session secret affect?](#106-what-does-the-session-secret-affect)
- [107: A reader says a new example on a page does not run. What do you check?](#107-a-reader-says-a-new-example-on-a-page-does-not-run-what-do-you-check)
- [108: A new library shows its docs under latest but not under an older version. Why?](#108-a-new-library-shows-its-docs-under-latest-but-not-under-an-older-version-why)
- [109: How would you add a new TanStack library to tanstack.com?](#109-how-would-you-add-a-new-tanstack-library-to-tanstackcom)
- [110: Why is visible set to false during an alpha?](#110-why-is-visible-set-to-false-during-an-alpha)
- [111: How does the site decide which docs entries the llms.txt file lists?](#111-how-does-the-site-decide-which-docs-entries-the-llmstxt-file-lists)
- [112: Why keep the llms.txt and the sidebar in sync?](#112-why-keep-the-llmstxt-and-the-sidebar-in-sync)
- [113: How do docs freshness rules affect the sitemap?](#113-how-do-docs-freshness-rules-affect-the-sitemap)
- [114: How does a pull request to a library's docs get reviewed on tanstack.com?](#114-how-does-a-pull-request-to-a-librarys-docs-get-reviewed-on-tanstackcom)
- [115: What risk does the Open in Claude or ChatGPT link carry?](#115-what-risk-does-the-open-in-claude-or-chatgpt-link-carry)
- [116: Why is the config loader wrapped in a server function?](#116-why-is-the-config-loader-wrapped-in-a-server-function)
- [117: How do the client and server share the docs config?](#117-how-do-the-client-and-server-share-the-docs-config)
- [118: What would you check before you change the schema of config.json?](#118-what-would-you-check-before-you-change-the-schema-of-configjson)
- [119: What is the maintainer documentation for the site?](#119-what-is-the-maintainer-documentation-for-the-site)
- [120: What is the status of the Builder product in tanstack.com?](#120-what-is-the-status-of-the-builder-product-in-tanstackcom)

---

# Easy Questions (1-40)

## 1: What is tanstack.com?

It is the home of the TanStack ecosystem. The site has landing pages for each library, the library docs, the blog, npm stats pages, the ecosystem and partner pages, and the chat product. The repo README describes it as the marketing and docs site for all TanStack projects.

## 2: What is tanstack.com built with?

It is a TanStack Start app. The stack uses React 19, TanStack Router, TanStack Query, Vite 8 and Tailwind CSS 4. It is deployed on Cloudflare Workers. You can see the exact versions in `package.json`.

## 3: What do you need to run the site on your machine?

Node.js 22.12 or newer and pnpm 11. Then run `pnpm install` and `pnpm dev`. The site starts at `http://localhost:3000`. You do not need an environment file, a Cloudflare account or a database for the basic setup.

## 4: What URL shape does a library doc page have?

The URL has the library id, the version, then `docs`, then the page path. For example, `https://tanstack.com/router/latest/docs/overview` is the Router overview page on the latest version. The docs route is `src/routes/_library/$libraryId/$version/docs/$`.

## 5: What does the version segment "latest" mean?

The site maps `latest` to the library's `latestBranch`, which is usually `main`. It calls `getBranch` in `src/libraries/index.tsx` to do this. Any other version string is used as the git ref itself.

## 6: Where is the list of TanStack libraries kept?

In `src/libraries/libraries.ts`. Each entry follows the `LibrarySlim` type in `src/libraries/types.ts`. An entry holds fields such as `id`, `name`, `repo`, `frameworks`, `latestVersion` and `availableVersions`.

## 7: What does the repo field look like on a library entry?

It is the GitHub owner and repository name, joined by a slash. The Router entry uses `tanstack/router`. The site uses this value to read files from that repository.

## 8: Where do the library doc pages come from?

They come from the library's own repository. The site reads Markdown files from the folder named by `docsRoot`, which defaults to `docs`. Pages are read from GitHub or from a local sibling checkout in development.

## 9: What is the docs/config.json file for?

It describes the docs sidebar. It lists the sections, the pages in each section, and the framework groups. The site loads it from `${docsRoot}/config.json` and parses it with a valibot schema in `src/utils/config.ts`. The JSON schema `tanstack-docs-config.schema.json` at the root of the tanstack.com repo describes the same shape for editors.

## 10: What happens if a library has no docs/config.json?

The site uses an empty config with no sections. The loader returns `{ sections: [] }` when the file is missing. It does not fail the page.

## 11: What are the top-level keys in config.json?

The schema allows `sections`, `docSearch` and `users`. `sections` is required. `docSearch` is deprecated and ignored. `users` is an optional list of user names.

## 12: What fields does a sidebar section have?

A section needs a `label` and a `children` array. It can also have `frameworks`, a default `tab`, `collapsible` and `defaultCollapsed`. Each child page needs a `label` and a `to` path.

## 13: What does the to field hold in a sidebar entry?

It is the page path relative to the docs root, without the file extension. For example, `framework/react/guides/queries` points at a Markdown file under the docs root.

## 14: What do addedAt and updatedAt do?

They are ISO dates. The sidebar shows a "New" pill for seven days after `addedAt`. It shows an "Updated" pill for seven days after `updatedAt`.

## 15: What is the badge field for?

It is a free-form tag for a page. The tag is added to that page's entry in the generated `llms.txt` file. The sidebar does not show it.

## 16: Which values can the tab field take?

The schema allows `home`, `get-started`, `tutorial`, `guides`, `api` and `examples`. These are the docs navigation tabs above the sidebar. A child page can set its own tab. Otherwise it uses the section tab.

## 17: What is docsRoot and what is its default?

It is the folder in the library repo that holds the docs. The default is `docs`. Some libraries use a different folder. Router uses `docs/router`, TanStack Start uses `docs/start`, and Oracles uses `packages/oracles/docs`.

## 18: What does defaultDocs do?

It sets the page that opens when a visitor goes to the docs root of a library. The default is `overview`. TanStack Start sets it to `framework/react/overview`.

## 19: What does a framework-specific page path look like?

It starts with `framework/` and then the framework name. For example, `framework/react/guides/queries` is the React version of the Query guides page. The framework name must be in the library's `frameworks` list.

## 20: Which frameworks can a library list?

The type allows Angular, Alpine, Ember, Lit, Marko, Octane, Preact, Qwik, React, Solid, Svelte, Vanilla and Vue. A library lists the ones it supports. Router uses `react` and `solid`.

## 21: What is the redirect_from field in a docs page?

It is a list in the page frontmatter. Each entry is an old URL path. When someone opens an old path, the site redirects them to the canonical page. You do not need to edit any central redirect file.

## 22: How do you write a callout in a docs page?

Use a GitHub-style alert block, such as `> [!NOTE]` on the first line, followed by the text in quoted lines. You can add a custom title after the type, such as `> [!TIP] Custom title`. Types include NOTE and TIP.

## 23: How do you show code examples as file tabs?

Wrap consecutive fenced code blocks in a tabs block with `variant="files"`. Put a `title="..."` or `file="..."` value on each fence. The site builds one tab per file.

## 24: What is a package manager tab?

It is a tabs block with `variant="package-manager"`. Each line is a package or command. The site turns each line into an install command for the package manager the reader picks, such as npm, pnpm, yarn or bun.

## 25: How do you give a package command only for one framework?

Start the line with the framework name and a colon, such as `react: <package>`. Lines without a prefix show for every framework. The selected framework gets its own lines plus the shared lines.

## 26: What modes does the package manager tab support?

It supports `install` (the default), `dev-install`, `local-install`, `create` and `custom`. Use the `mode` attribute to pick one.

## 27: Which Markdown features do the docs support?

They support GitHub-flavored Markdown. That includes headings, links, lists, tables, fenced code blocks, images, blockquotes and task lists.

## 28: What frontmatter fields do docs pages use?

The loader reads `title`, `redirect_from`, `ref`, `updated` and `testedWith`. The last two are used for freshness. The `ref` field lets one page reuse content from another file.

## 29: Which search engine does tanstack.com use?

Algolia. The site uses the `algoliasearch` lite client and the InstantSearch components. The search modal is in `src/components/SearchModal.tsx`.

## 30: Can each library set its own search index?

No. The search client and index are set in the site code, in `SearchModal.tsx` and `SearchShared.tsx`. The `docSearch` block in a library's config.json is ignored.

## 31: What is llms.txt on tanstack.com?

It is a generated text index of the docs, made for language models. The site serves a site-wide `/llms.txt`, a longer `/llms-full.txt`, and a per-library, per-version `/<library>/<version>/llms.txt`.

## 32: What is the Copy page button?

It is a menu on doc pages. It copies the page and offers actions such as View as Markdown, Open in Claude, Open in ChatGPT, Open in T3 Chat and Open in Cursor. The AI links open the provider with the page text as a prompt.

## 33: How do you get a doc page as raw Markdown?

Add `.md` to the page path, such as `/<library>/<version>/docs/<page>.md`. The site has a route for that suffix.

## 34: Does each library have an npm stats page?

Yes. Each library version has a `docs/npm-stats` route. The site also has a global `/stats` area that redirects to `/stats/npm`.

## 35: What happens when an optional service is not configured?

The site still starts. The matching feature is turned off. For example, without a database, the showcase lists and accounts are empty or unavailable. Without GitHub sign-in settings, the sign-in button is hidden.

## 36: Does local development need internet access?

Yes. It needs internet access to install dependencies and to read remote docs from GitHub when a local copy is not found.

## 37: What is the Kapa docs assistant?

It is a hosted docs assistant. You enable it by setting `VITE_KAPA_INTEGRATION_ID`. Without that value, the assistant is not available on the site.

## 38: Which tab on a library page lists examples?

The examples tab, which is one of the docs navigation tabs. Framework examples have their own route under `docs/framework/<framework>/examples`.

## 39: Where do you send a bug report about the website?

To the GitHub issues of `TanStack/tanstack.com`. The README also points to GitHub Discussions and the TanStack Discord for questions.

## 40: What does the MCP server on tanstack.com provide now?

It provides one authenticated tool, `npm_stats`. The documentation tools moved to the TanStack CLI. You run them with `npx @tanstack/cli mcp`.

# Moderate Questions (41-80)

## 41: How does the site load a doc page in production?

It calls `fetchRepoFile` with the repo, the git ref, and the path. In production that reads the raw file from `raw.githubusercontent.com` through a cache layer. The same path is used for the config file and for each page.

## 42: How does local development choose between a local copy and GitHub?

In development, the site looks for a local checkout of the repo first. It checks the folder named by `TANSTACK_LOCAL_REPOS_DIR`, a sibling folder of the tanstack.com checkout, and `~/GitHub/<repo>`. If none exists, it reads from GitHub.

## 43: How do you force remote docs in development?

Set `TANSTACK_DOCS_USE_REMOTE=true`. The site then skips local files and reads from GitHub. Outside development, local files are never used.

## 44: Why does an edit to a local docs file not show up right away?

The dev server does not push the change to the open browser tab. The README says to reload the page by hand after you change a doc.

## 45: How do you preview a change to a library's docs?

Edit the library's `docs/` folder in its own checkout, such as `../form/docs/`. Then open `http://localhost:3000/form/latest/docs/overview` in the browser. The site reads that checkout because it is a sibling folder.

## 46: What must you do when you add a new docs page to a library?

Add a matching entry to that library's `docs/config.json`. The README warns about this. A page that is not listed in the config is not in the sidebar.

## 47: How do library doc changes reach the live site?

The site has a GitHub webhook at `/api/github/webhook`. On a push, it checks the signature and clears the cached copies of that repo's docs. The next request then reads the new files.

## 48: Which pushes does the webhook watch?

The site keeps a list of watched sources. Each source is a library repo and the `latestBranch` of each library. Pushes to other branches are not used to refresh the live docs.

## 49: What does scripts/sync-docs-webhooks.ts do?

It creates or updates the webhooks on the library repos so they send push events to the site. It needs `GITHUB_WEBHOOK_SECRET`. Running it with `--dry-run` shows the plan without changing anything.

## 50: What does the ref field in a doc's frontmatter do?

It points the page at another file in the same repo. The site loads that file and uses its content. If the file has its own `ref`, the site follows the chain. The current page can replace content or sections of the source.

## 51: What is testedWith for?

It records the exact installed package versions that were used to test a runnable example or recipe. It is a map from each package name to the exact version that was installed. It is set only after the example was run, and never copied from a version range in the manifest.

## 52: What does the updated frontmatter field mean?

It is a quoted `YYYY-MM-DD` date. Set it only when the content changes in a real way. Rebuilds, formatting changes and unrelated commits should not change it. The page and its sitemap entry use this date.

## 53: Why should you not bulk-update the updated field?

Setting every page to today's date makes the freshness signal useless. Readers and search engines cannot tell which pages changed. The site rules say not to stamp old pages with the current date.

## 54: How does the config loader set cache headers?

On success it sets `Cache-Control: public, max-age=0, must-revalidate`. It also sets a CDN cache header of `max-age=300` with `stale-while-revalidate=300`. It adds cache tags such as `docs-config:<repo>:<branch>` so the webhook can clear them.

## 55: How do version numbers map to git refs?

The site first looks at `latestVersion` and `latestBranch`. A version that matches `latestVersion` maps to `latestBranch`. Any other version string is used as the git ref. A library with `availableVersions` of `v5`, `v4` and `v3` needs a git ref named `v4` for the v4 docs.

## 56: What is the difference between latestVersion and availableVersions?

`latestVersion` is the version that `latest` points to. `availableVersions` is the full list of versions the site shows in the version picker. The list can include older versions that are not the latest.

## 57: What happens when someone opens the latest version by its number?

The site redirects permanently to the `/latest` URL. For example, `/query/v5` goes to `/query/latest`. The code comment says this keeps one URL indexed for the same content.

## 58: How do you add a new major version of a library to the site?

Add the new version string to `availableVersions`, set `latestVersion` and `latestBranch` to the new version, and make sure the repo has the matching ref. The changes are in the library's entry in `libraries.ts`.

## 59: Why is docsRoot needed for monorepos?

A monorepo can keep its docs in a nested package folder. `docsRoot` tells the site where to start looking. Oracles uses `packages/oracles/docs` for that reason.

## 60: What does the visible flag do?

When it is `false`, the library is hidden from the sidebar navigation. Its pages also get a `noindex` meta tag. It defaults to `true`. It is used for alpha or private libraries.

## 61: What is the sitemap field on a library entry?

It has two booleans, `includeLandingPage` and `includeDocsPages`. They decide which pages of that library go into the sitemap.

## 62: How do runnable code blocks in a docs page work?

Adjacent fenced code blocks that share a `group` value form one example. Each block needs a `file` path. Exactly one block needs `entry`. The entry block also needs `env`, such as `env=react`.

## 63: What are the rules for a group name?

It must be 1 to 64 ASCII letters, digits, underscores or hyphens. It must start with a letter or digit. Reusing a group name later in the page makes a second, separate example.

## 64: What does the collapsed attribute do on a code block?

It puts a support file under a "Support files" heading in the static view. The file still belongs to the example. It can be used on support files, but not on the entry file.

## 65: What happens if the group metadata is invalid?

The code stays as ordinary static code blocks. The reader still sees the code, but no runnable example is made. A valid group can still fail when it compiles, so the running example needs its own check.

## 66: What is the reserved file path for runnable examples?

`/__tanstack-example-entry.ts`. The environment creates it to mount the example. You must not use that path for your own file.

## 67: What does every runnable entry file need?

A default export. The environment supplies the mounting code and creates the `#root` element if it is missing. The entry file is the component the reader sees.

## 68: How are repository examples embedded in a docs page?

The site reads the example files from the GitHub repo through `src/utils/github-example.server.ts`. It filters out files that should not be shown. A repo example can set `runtime.type` to `webcontainer` in `src/utils/client-example-config.ts` to run install and dev commands in the browser.

## 69: Which editors can open an example in a new tab?

CodeSandbox and StackBlitz. Each library picks one with `embedEditor`. The `hideCodesandboxUrl` and `hideStackblitzUrl` flags hide the matching link. These tabs open a separate service, so their behavior is not set by the site.

## 70: What is the badge field on a library entry?

It shows a small tag next to the library. The allowed values are `new`, `soon`, `alpha`, `beta`, `fresh` and `RC`. It is optional.

## 71: What does statsAvailable do?

It controls whether the library gets npm stats. It defaults to available. A maintainer sets it to `false` until reliable package metrics exist for that library.

## 72: What is npmPackageNames used for?

It lists the npm packages that belong to the library, such as `@tanstack/query-core` for Query. The stats query code reads this list when it loads download counts.

## 73: How does a library get its own npm stats page?

Each version route has a `docs/npm-stats` page. A library without usable package metrics can be kept off the stats views with `statsAvailable: false`.

## 74: How do the badges and colors of a library get set?

The library entry sets the style fields, such as `cardStyles`, `colorFrom` and `colorTo`. The docs use the accent fields when they exist. If the accent fields are missing, the docs use the `colorFrom` and `colorTo` values.

## 75: What does the MCP server on tanstack.com expose?

Only `npm_stats`, and that tool needs authentication. The server instructions say that the documentation tools moved to the `@tanstack/cli` package.

## 76: How do you use the TanStack documentation tools over MCP now?

Run `npx @tanstack/cli mcp`, or `tanstack mcp` if the CLI is installed globally. The site's server instructions name the tools, such as `tanstack_doc` and `tanstack_search_docs`.

## 77: How does the site find the docs folder of a library from its config?

The docs path manifest is loaded for the repo, branch and docsRoot. The site uses it to know which pages exist. The config query uses the same three values, so a change to any of them loads a fresh copy.

## 78: What does the Open in Claude button send?

It opens `https://claude.ai/new?q=` with the page text as the prompt. The Open in ChatGPT button uses `https://chatgpt.com/?q=` in the same way. The prompt travels in the URL.

## 79: What is the site's rule for keeping the TanChat chat product private?

Access is by invite only. Signing in to TanStack does not unlock it. Maintainers with a linked GitHub account have automatic access. Other users need a single-use invite.

## 80: What happened to the standalone Builder product?

It was replaced by TanChat. The route `/builder` now redirects to `/chat`. The Builder menu item was removed. Existing project links redirect to their TanChat equivalents.

# Advanced Questions (81-120)

## 81: Why does tanstack.com read docs from GitHub instead of keeping its own copy?

Docs live next to the code they describe. A library change and its docs change can ship in one pull request. The site does not need its own content database for pages. The trade-off is that the site depends on GitHub being reachable and on the cache rules being correct.

## 82: What is the main trade-off of the docs cache?

Pages can be served from cache for a short time. The cache is cleared by the webhook on push, so a merged change should appear quickly. If the webhook fails or the repo is not in the watched list, the page can stay stale until the cache expires.

## 83: How does the config loader handle bad input?

It parses the JSON, then runs a valibot schema. If the JSON or the schema fails, the loader logs the issues and throws `Invalid docs/config.json file`. A file that is missing or cannot be fetched with a recoverable error gives an empty sidebar.

## 84: Why does the config schema mark docSearch as deprecated?

Search moved to one site-wide Algolia setup in the site code. A library can no longer set its own search app or index. Old config files can keep the block, but the site ignores it.

## 85: How does the tab value resolve when a section and a child both set it?

The child value wins. The section value is the default for each child. A child with no `tab` uses the section's `tab`. If neither is set, the site guesses a tab from the labels and the path.

## 86: How would you move a docs page to a new path without breaking links?

Keep the page at its new canonical path. List the old paths in its `redirect_from` frontmatter. The site then sends old URLs to the canonical page. Do not leave two pages with the same content at both paths.

## 87: What should you check before adding a redirect_from entry?

Make sure the same old path is not listed on another page. The redirect code reports duplicate `redirect_from` entries. A duplicate makes the redirect map unclear, so one path has two possible targets.

## 88: How is the updated date computed for a page that uses ref?

The site takes the latest validated date from every document in the reference chain. If any source in the chain has no date, the combined date is left out. Each source must have its own valid `updated` date.

## 89: Why must the freshness date come from content and not from the request time?

The sitemap and the page show the date. If a request or deploy time were used, every page would look new after each deploy. That would make the date a false signal. The site rules say to never substitute request or deploy time for a missing content date.

## 90: What is the risk of setting testedWith without running the example?

The field claims that the recipe was tested with those versions. A reader may trust that claim and skip their own check. The site rule is to set it only after the example runs, record the command and the result in the pull request, and retest when the recipe changes.

## 91: How does the runnable example run in the browser?

For code fences, the site uses a browser esbuild compiler and a sandboxed iframe. For repo examples with `runtime.type` set to `webcontainer`, the example runs install and dev-server commands in a WebContainer. Other examples use the same browser compiler with an explicit entry file.

## 92: What do you lose when you use an example with no group or entry?

Nothing runs. The code stays a static block, so the reader sees the source only. The site does not turn that block into a runnable example.

## 93: How do you test a docs change that includes a runnable example?

Open the page in the local site and press Run on the example. Check the console, the compile step and the runtime. A valid group can still fail when it runs, so the static source check is not enough.

## 94: How does loadDocsRoute decide what to return for a docs path?

It receives the repo, the branch, the docsRoot, the default docs path, the framework list and the latest branch. It returns either the page or a redirect result. The route then throws a redirect to the right URL.

## 95: What is the purpose of the docs path manifest?

It lists the docs paths that exist for a repo, branch and docsRoot. The site uses it to decide whether a requested path is a real page. Its query key includes all three values, so each combination has its own cache entry.

## 96: How does the route tree handle versions?

Library routes live under `src/routes/_library/$libraryId/$version`. The version segment is a dynamic segment. A file such as `router.$version.index.tsx` gives the library's index page. The generated `routeTree.gen.ts` file lists all the routes.

## 97: What happens when a library has a new branch name for a version?

The site uses the version string as the git ref, so the new branch must exist in the repo with that name. Otherwise the docs fetch finds no files for that version. Update `availableVersions` so it matches the real branch names.

## 98: How would you debug a docs page that shows old content after a merge?

First check that the push was to the library's `latestBranch`. Then check that the webhook is set on that repo. Next check the cache tags for the repo and branch. Finally, check whether the requested version maps to the branch you pushed to.

## 99: How would you debug a sidebar entry that does not show?

Check that the `to` path matches a real Markdown file under the docs root. Check that config.json passes the schema. A bad config makes the loader throw `Invalid docs/config.json file`, so look at the server log for the validation issues.

## 100: What are the main quality gates for the site repo?

`pnpm test` runs TypeScript checks, lint, unit tests, chat tests and desktop tests. The `pretest` step builds the content collections first. Lint runs `oxlint` with type-aware checks, and formatting uses `oxfmt`.

## 101: How does content collections fit in the build?

The `content:build` script runs before lint and tests. The lint script calls it first, and `pretest` calls it too. The lint and test steps depend on that generated output.

## 102: How are database changes applied to the site?

With Drizzle. `pnpm db:generate` creates a migration, and `pnpm db:migrate` applies it. The builder and chat schemas have their own verify scripts. A developer who wants a database must set `DATABASE_URL` and run the migrations.

## 103: Which site features stop working without a database?

Showcase and Intent registry lists are empty. The feedback leaderboard is empty. Accounts and writes are not available. The README lists these as the features that need a database.

## 104: How does the site deploy?

It deploys to Cloudflare Workers. The build uses the Cloudflare Vite plugin, and `wrangler.jsonc` holds the bindings. The `deploy:cloudflare` script runs the database preparation, the build and the Workers deploy.

## 105: Why does the GitHub token matter for the docs?

Public REST and raw-file calls work without a token. They are subject to GitHub's anonymous rate limits. A token raises those limits. Private sponsor data is left out when no token is set.

## 106: What does the session secret affect?

Saved sessions. In development the site makes a random secret for the worker, so a reload signs you out. In production a `SESSION_SECRET` is required. Production will not run without one.

## 107: A reader says a new example on a page does not run. What do you check?

Check the group name and the file paths first. Make sure exactly one block has `entry` and that the block has `env`. Check that the entry file has a default export. Then check the example in the browser, because a valid group can still fail at runtime.

## 108: A new library shows its docs under latest but not under an older version. Why?

Each version maps to a git ref. `latest` maps to `latestBranch`, but the older version uses its own ref name. If that ref does not exist in the repo, the older version has no docs. Check the ref name against `availableVersions`.

## 109: How would you add a new TanStack library to tanstack.com?

Add a `LibrarySlim` entry in `src/libraries/libraries.ts` with the id, name, repo, frameworks, version fields and docsRoot. Add the matching route under `src/routes/_library`. Then add a `docs/config.json` to the library repo. The webhook list picks up the new repo from the library entries.

## 110: Why is visible set to false during an alpha?

The library is still reachable by URL, but it is hidden from the navigation. Its pages carry a `noindex` tag, so search engines skip them. This lets the team test the docs before the public launch.

## 111: How does the site decide which docs entries the llms.txt file lists?

It is built from each library's sidebar config. The `badge` value of a page, if set, is added to that page's entry. The longer index is served at `/llms-full.txt`.

## 112: Why keep the llms.txt and the sidebar in sync?

Both come from the same config.json. An AI tool that reads `llms.txt` sees the same page list a human sees in the sidebar. A page missing from the config is missing from both.

## 113: How do docs freshness rules affect the sitemap?

The sitemap entry for a page uses the same validated `updated` date as the page. Pages without a valid date do not get one. This keeps the sitemap and the visible date in agreement.

## 114: How does a pull request to a library's docs get reviewed on tanstack.com?

The reviewer checks the Markdown and the config in the library repo. They run the local preview from tanstack.com against the sibling checkout. For runnable examples, they run the example and record the versions in the pull request before setting `testedWith`.

## 115: What risk does the Open in Claude or ChatGPT link carry?

The prompt goes into the URL as a query value. A long prompt makes a long URL. The text is sent to that provider when the reader clicks the link.

## 116: Why is the config loader wrapped in a server function?

`createServerFn` runs the fetch and the parse on the server. The browser calls it through the query client. The server can then set the cache headers and the cache tags, which a plain client fetch cannot set.

## 117: How do the client and server share the docs config?

The client uses a query with the key `docs-config`, the repo, the branch and the docsRoot. The server function returns the parsed config. React Query keeps the result for each key, so each library and branch has its own cached copy.

## 118: What would you check before you change the schema of config.json?

Check every library's config.json, because the site parses all of them with the same schema. A new required field would break the sidebar for every library that lacks it. Prefer an optional field, and update the JSON schema file in the same change.

## 119: What is the maintainer documentation for the site?

Three files in the repo root explain it. `docs-info.md` covers the Markdown features, redirects and tabs. `sandboxes-info.md` covers runnable examples and runtimes. `docs-freshness.md` covers the `updated` and `testedWith` fields.

## 120: What is the status of the Builder product in tanstack.com?

It is retired. TanChat replaced it, the Builder menu item was removed, and the esbuild experiment was retired. The `/builder` route now redirects to `/chat`. The change is described in `docs/builder-retirement.md` in the tanstack.com repo.
