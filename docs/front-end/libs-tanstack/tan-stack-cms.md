# TanStack CMS Interview Questions and Answers

_Last updated: December 6, 2026_

This file has 120 questions and answers about TanStack CMS: 40 easy, 40 moderate and 40 advanced. The answers target the `TanStack/cms` repository on its main branch as of December 2026. The packages (`@tanstack/cms-core`, `@tanstack/cms-api`, `@tanstack/cms-ui-react`, `@tanstack/cms-client` and others) are at version 0.1.0 in alpha pre-release mode, so the API can still change. Where a question covers a general headless CMS idea, the answer says so.

## Table of Contents

- [Easy Questions (1-40)](#easy-questions-1-40)
- [Moderate Questions (41-80)](#moderate-questions-41-80)
- [Advanced Questions (81-120)](#advanced-questions-81-120)

### Easy Questions (1-40)

- [1: What is TanStack CMS?](#1-what-is-tanstack-cms)
- [2: Where does TanStack CMS run?](#2-where-does-tanstack-cms-run)
- [3: Which packages make up TanStack CMS?](#3-which-packages-make-up-tanstack-cms)
- [4: What is the difference between cms-core and cms-api?](#4-what-is-the-difference-between-cms-core-and-cms-api)
- [5: What does the cms-ui-react package do?](#5-what-does-the-cms-ui-react-package-do)
- [6: What is @tanstack/cms-client used for?](#6-what-is-tanstackcms-client-used-for)
- [7: What is the tanstack-cms command line tool?](#7-what-is-the-tanstack-cms-command-line-tool)
- [8: What is schema as code?](#8-what-is-schema-as-code)
- [9: What does defineCollection do?](#9-what-does-definecollection-do)
- [10: Why must a collection name be unique?](#10-why-must-a-collection-name-be-unique)
- [11: What is titleField for?](#11-what-is-titlefield-for)
- [12: Which field types does TanStack CMS support?](#12-which-field-types-does-tanstack-cms-support)
- [13: What is the difference between markdown and richtext fields?](#13-what-is-the-difference-between-markdown-and-richtext-fields)
- [14: What is a blocks field?](#14-what-is-a-blocks-field)
- [15: How does a slug field work?](#15-how-does-a-slug-field-work)
- [16: What is a relation field?](#16-what-is-a-relation-field)
- [17: What is the difference between cms.definition.ts and cms.config.ts?](#17-what-is-the-difference-between-cmsdefinitionts-and-cmsconfigts)
- [18: Why does cms.definition.ts avoid server code?](#18-why-does-cmsdefinitionts-avoid-server-code)
- [19: What does defineCmsDefinition do?](#19-what-does-definecmsdefinition-do)
- [20: What does createRoutes do?](#20-what-does-createroutes-do)
- [21: What does the tanstackCms Vite plugin do?](#21-what-does-the-tanstackcms-vite-plugin-do)
- [22: Which roles does TanStack CMS have out of the box?](#22-which-roles-does-tanstack-cms-have-out-of-the-box)
- [23: What can an author do that a viewer cannot?](#23-what-can-an-author-do-that-a-viewer-cannot)
- [24: What is a draft in TanStack CMS?](#24-what-is-a-draft-in-tanstack-cms)
- [25: What is the review queue?](#25-what-is-the-review-queue)
- [26: What is a revision?](#26-what-is-a-revision)
- [27: What is the audit trail?](#27-what-is-the-audit-trail)
- [28: What is a singleton collection?](#28-what-is-a-singleton-collection)
- [29: What does readOnly do on a collection?](#29-what-does-readonly-do-on-a-collection)
- [30: Where does TanStack CMS store data in development?](#30-where-does-tanstack-cms-store-data-in-development)
- [31: What database does TanStack CMS use?](#31-what-database-does-tanstack-cms-use)
- [32: How do you move the admin to a different URL?](#32-how-do-you-move-the-admin-to-a-different-url)
- [33: What is the /api/cms/v1 endpoint?](#33-what-is-the-apicmsv1-endpoint)
- [34: What is /api/mcp?](#34-what-is-apimcp)
- [35: How do you read a list of documents with the typed client?](#35-how-do-you-read-a-list-of-documents-with-the-typed-client)
- [36: What does the mode option of createCmsClient do?](#36-what-does-the-mode-option-of-createcmsclient-do)
- [37: How do you turn a CMS collection into a TanStack DB collection?](#37-how-do-you-turn-a-cms-collection-into-a-tanstack-db-collection)
- [38: How do you read that collection in a React component?](#38-how-do-you-read-that-collection-in-a-react-component)
- [39: What does loadMarkdownDir do?](#39-what-does-loadmarkdowndir-do)
- [40: How do you reset development content to the seed data?](#40-how-do-you-reset-development-content-to-the-seed-data)

### Moderate Questions (41-80)

- [41: What are the main steps to add TanStack CMS to a TanStack Start app?](#41-what-are-the-main-steps-to-add-tanstack-cms-to-a-tanstack-start-app)
- [42: Why must src/router.tsx import ./cms.config before the route tree?](#42-why-must-srcroutertsx-import-cmsconfig-before-the-route-tree)
- [43: How do you mount only some of the CMS routes?](#43-how-do-you-mount-only-some-of-the-cms-routes)
- [44: How do you add your own page next to the CMS routes?](#44-how-do-you-add-your-own-page-next-to-the-cms-routes)
- [45: How do you limit who can read a collection?](#45-how-do-you-limit-who-can-read-a-collection)
- [46: How do you write a custom access rule?](#46-how-do-you-write-a-custom-access-rule)
- [47: How do field-level access rules work?](#47-how-do-field-level-access-rules-work)
- [48: How does a user log in to TanStack CMS?](#48-how-does-a-user-log-in-to-tanstack-cms)
- [49: What does defaultRole do?](#49-what-does-defaultrole-do)
- [50: How do you run the admin locally without a real login?](#50-how-do-you-run-the-admin-locally-without-a-real-login)
- [51: How do you run code before a document is saved?](#51-how-do-you-run-code-before-a-document-is-saved)
- [52: What should you do after a document is saved, such as revalidating a cache?](#52-what-should-you-do-after-a-document-is-saved-such-as-revalidating-a-cache)
- [53: How do you save a document with the typed client?](#53-how-do-you-save-a-document-with-the-typed-client)
- [54: How do you run an action such as approve on a pending change?](#54-how-do-you-run-an-action-such-as-approve-on-a-pending-change)
- [55: How do you send an API key with the client?](#55-how-do-you-send-an-api-key-with-the-client)
- [56: What is CmsApiError?](#56-what-is-cmsapierror)
- [57: How do you join CMS content with data from another service in one query?](#57-how-do-you-join-cms-content-with-data-from-another-service-in-one-query)
- [58: How do insert, update and delete map to CMS operations in a TanStack DB collection?](#58-how-do-insert-update-and-delete-map-to-cms-operations-in-a-tanstack-db-collection)
- [59: What happens when a user without publish rights updates a row?](#59-what-happens-when-a-user-without-publish-rights-updates-a-row)
- [60: What does the live option do in createCmsCollectionOptions?](#60-what-does-the-live-option-do-in-createcmscollectionoptions)
- [61: When would you use refetchInterval?](#61-when-would-you-use-refetchinterval)
- [62: What is the getKey option for?](#62-what-is-the-getkey-option-for)
- [63: How do you load Markdown files as a collection?](#63-how-do-you-load-markdown-files-as-a-collection)
- [64: Why does the client's cache scope include the read mode?](#64-why-does-the-clients-cache-scope-include-the-read-mode)
- [65: What happens when two people edit the same document?](#65-what-happens-when-two-people-edit-the-same-document)
- [66: How do you schedule a publish or an unpublish?](#66-how-do-you-schedule-a-publish-or-an-unpublish)
- [67: How do you let editors embed images and videos in a markdown field?](#67-how-do-you-let-editors-embed-images-and-videos-in-a-markdown-field)
- [68: What happens the first time the app starts?](#68-what-happens-the-first-time-the-app-starts)
- [69: How do you change the fields of a collection that already has documents?](#69-how-do-you-change-the-fields-of-a-collection-that-already-has-documents)
- [70: How do you store one collection in a different database?](#70-how-do-you-store-one-collection-in-a-different-database)
- [71: How do you store uploaded media in S3 or Cloudflare R2?](#71-how-do-you-store-uploaded-media-in-s3-or-cloudflare-r2)
- [72: What are the export, import and backup commands for?](#72-what-are-the-export-import-and-backup-commands-for)
- [73: How do you send a webhook when a document is published?](#73-how-do-you-send-a-webhook-when-a-document-is-published)
- [74: Where should secrets go in the CMS config?](#74-where-should-secrets-go-in-the-cms-config)
- [75: Why do server function files use the .functions.ts name?](#75-why-do-server-function-files-use-the-functionsts-name)
- [76: How does a document get its public URL?](#76-how-does-a-document-get-its-public-url)
- [77: What is a singleton collection good for in practice?](#77-what-is-a-singleton-collection-good-for-in-practice)
- [78: What happens when someone deletes a document that other documents link to?](#78-what-happens-when-someone-deletes-a-document-that-other-documents-link-to)
- [79: How does the sitemap decide which pages to include?](#79-how-does-the-sitemap-decide-which-pages-to-include)
- [80: What should a blog collection declare for the CMS to work well?](#80-what-should-a-blog-collection-declare-for-the-cms-to-work-well)

### Advanced Questions (81-120)

- [81: What does "agent-native" mean in TanStack CMS?](#81-what-does-agent-native-mean-in-tanstack-cms)
- [82: Why are all agent writes staged for review?](#82-why-are-all-agent-writes-staged-for-review)
- [83: How is a staged change different from a draft?](#83-how-is-a-staged-change-different-from-a-draft)
- [84: What does expectedVersion protect against?](#84-what-does-expectedversion-protect-against)
- [85: What is the difference between force and forceDelete?](#85-what-is-the-difference-between-force-and-forcedelete)
- [86: How does expectedPendingVersion help two editors?](#86-how-does-expectedpendingversion-help-two-editors)
- [87: Why does TanStack CMS avoid real-time co-editing?](#87-why-does-tanstack-cms-avoid-real-time-co-editing)
- [88: Why does TanStack CMS use REST and OpenAPI, not GraphQL?](#88-why-does-tanstack-cms-use-rest-and-openapi-not-graphql)
- [89: How do the admin, the HTTP API, the client and MCP stay in sync?](#89-how-do-the-admin-the-http-api-the-client-and-mcp-stay-in-sync)
- [90: Why does the built-in admin call Start server functions directly?](#90-why-does-the-built-in-admin-call-start-server-functions-directly)
- [91: How do the read modes protect a public site?](#91-how-do-the-read-modes-protect-a-public-site)
- [92: How do API keys limit what a caller can do?](#92-how-do-api-keys-limit-what-a-caller-can-do)
- [93: What is an access context?](#93-what-is-an-access-context)
- [94: What is the trade-off of one config file that runs in both browser and server?](#94-what-is-the-trade-off-of-one-config-file-that-runs-in-both-browser-and-server)
- [95: How do webhook deliveries work, and what must the receiver do?](#95-how-do-webhook-deliveries-work-and-what-must-the-receiver-do)
- [96: What is an outbox, and why does the CMS use one for webhooks?](#96-what-is-an-outbox-and-why-does-the-cms-use-one-for-webhooks)
- [97: What is the orphan sweep for uploads?](#97-what-is-the-orphan-sweep-for-uploads)
- [98: How would you run TanStack CMS storage in production?](#98-how-would-you-run-tanstack-cms-storage-in-production)
- [99: What is the difference between a storage adapter and a media adapter?](#99-what-is-the-difference-between-a-storage-adapter-and-a-media-adapter)
- [100: How do you write a custom storage adapter?](#100-how-do-you-write-a-custom-storage-adapter)
- [101: What is the dogfood seam rule?](#101-what-is-the-dogfood-seam-rule)
- [102: How do custom roles work?](#102-how-do-custom-roles-work)
- [103: How do you map external users to CMS roles?](#103-how-do-you-map-external-users-to-cms-roles)
- [104: How would you move an existing site into TanStack CMS?](#104-how-would-you-move-an-existing-site-into-tanstack-cms)
- [105: What are the trade-offs of an embedded CMS compared with a hosted headless CMS?](#105-what-are-the-trade-offs-of-an-embedded-cms-compared-with-a-hosted-headless-cms)
- [106: How would you judge whether TanStack CMS is ready for a production site in 2026?](#106-how-would-you-judge-whether-tanstack-cms-is-ready-for-a-production-site-in-2026)
- [107: A store wants prices to update every hour on the storefront. How would you build that?](#107-a-store-wants-prices-to-update-every-hour-on-the-storefront-how-would-you-build-that)
- [108: An AI agent proposes fifty content edits overnight. How do you review them?](#108-an-ai-agent-proposes-fifty-content-edits-overnight-how-do-you-review-them)
- [109: A public site must show only published content, but the admin needs drafts. How do you set this up?](#109-a-public-site-must-show-only-published-content-but-the-admin-needs-drafts-how-do-you-set-this-up)
- [110: You need to rename a field on a collection that already has documents. What is the safe order?](#110-you-need-to-rename-a-field-on-a-collection-that-already-has-documents-what-is-the-safe-order)
- [111: How do you hide an internal field from authors but keep it for editors?](#111-how-do-you-hide-an-internal-field-from-authors-but-keep-it-for-editors)
- [112: An editor published the wrong content last night. How do you recover?](#112-an-editor-published-the-wrong-content-last-night-how-do-you-recover)
- [113: How do you test code that reads CMS content?](#113-how-do-you-test-code-that-reads-cms-content)
- [114: Why does soft delete matter for a governed CMS?](#114-why-does-soft-delete-matter-for-a-governed-cms)
- [115: How do comments and assignment work in the editor?](#115-how-do-comments-and-assignment-work-in-the-editor)
- [116: How does TanStack CMS handle more than one language?](#116-how-does-tanstack-cms-handle-more-than-one-language)
- [117: What is WebMCP, and why should you be careful with it?](#117-what-is-webmcp-and-why-should-you-be-careful-with-it)
- [118: How do you keep the HTTP MCP endpoint safe?](#118-how-do-you-keep-the-http-mcp-endpoint-safe)
- [119: Which security defaults does TanStack CMS set?](#119-which-security-defaults-does-tanstack-cms-set)
- [120: What do you check before you upgrade TanStack CMS in production?](#120-what-do-you-check-before-you-upgrade-tanstack-cms-in-production)

---

# Easy Questions (1-40)

## 1: What is TanStack CMS?

TanStack CMS is a content management system from the TanStack team. The repo describes it as an agent-native, schema-as-code CMS. You define your content in TypeScript. Editors get an admin UI. Your app reads and writes the content through TanStack DB, and AI agents work on the same content through the same operations. Every agent write goes into a human review queue first.

## 2: Where does TanStack CMS run?

It runs inside your TanStack Start app. It is not a separate hosted service that you call from outside. The admin pages, the public pages and the API endpoints are Start routes that ship in CMS packages. You mount them into your app with `createRoutes(definition)`.

## 3: Which packages make up TanStack CMS?

The main packages are:

- `@tanstack/cms-core`: the engine. It has `defineCms`, the schema, roles, storage and media adapters, workflow, SEO and webhooks. It does not use React.
- `@tanstack/cms-api`: the operations registry, the Start server functions, the HTTP handler, the MCP server and the markdown loader.
- `@tanstack/cms-ui-react`: the React admin, the public UI and the Start route set.
- `@tanstack/cms-client`: a typed fetch client for the HTTP API, plus TanStack DB bindings under `/db`.
- `@tanstack/cms-store-postgres`: the Postgres storage adapter.
- `@tanstack/cms-media-s3`: an S3-compatible media adapter.
- `@tanstack/cms-cli`: the `tanstack-cms` command line tool.

## 4: What is the difference between cms-core and cms-api?

`cms-core` holds the rules. It validates documents, checks access, keeps revisions and stages changes for review. It has no React and no HTTP code. `cms-api` sits on top. It exposes those rules as operations that the admin, the HTTP API, the MCP server and your own server functions can call. The split lets the same rules run in every place.

## 5: What does the cms-ui-react package do?

It holds the admin screens: a dashboard, a content list across all collections, the block editor, the media library, the review queue and a profile screen. It also holds the public page renderer. You mount these screens with `createRoutes` from `@tanstack/cms-ui-react/virtual-routes`. You also add the `tanstackCms()` Vite plugin from `@tanstack/cms-ui-react/vite`.

## 6: What is @tanstack/cms-client used for?

It is a typed client for the CMS HTTP API. You can use it from a browser, a server or a script. It gets its types from your CMS config. Its `/db` subpath turns CMS collections into TanStack DB collections, so your components can run live queries on them.

## 7: What is the tanstack-cms command line tool?

It is the CLI from `@tanstack/cms-cli`. The main commands are `init`, `migrate`, `seed`, `export`, `import` and `backup`. `init` sets up a new app. `migrate` upgrades stored data to the latest schema version. `seed` writes the seed content. `export`, `import` and `backup` move content in and out of the store.

## 8: What is schema as code?

Schema as code means your content model lives in source files, usually in git. You describe collections and fields in TypeScript, not in a web form. The benefits are the same as for other code: changes go through review, you can diff them, and the editor and the API use the same types. This is a general idea. TanStack CMS uses it with `defineCollection`.

## 9: What does defineCollection do?

It describes one content type. You give it a `name`, a `label`, a `titleField` and a list of `fields`. Other options set the public URL, the access rules, hooks and the admin list columns. Each collection becomes its own set of documents, its own admin list and its own API surface.

```ts
import { defineCollection } from "@tanstack/cms-core";

export const post = defineCollection({
  name: "post",
  label: "Posts",
  titleField: "title",
  fields: [
    { name: "title", label: "Title", type: "text", required: true },
    { name: "body", label: "Body", type: "markdown" },
  ],
});
```

## 10: Why must a collection name be unique?

The name is how the rest of the system refers to the collection. The API, the admin routes such as `/edit/$collection/$id`, and the document types all use it. `defineCms` throws an error if two collections use the same name.

## 11: What is titleField for?

`titleField` names the field that acts as the document title. Lists, search results and the page head use it. If you leave it out of the collection, you lose a clear title in those places.

## 12: Which field types does TanStack CMS support?

The field types are `text`, `textarea`, `markdown`, `richtext`, `number`, `boolean`, `image`, `blocks`, `select`, `multiselect`, `relation`, `date`, `datetime`, `json`, `slug`, `email`, `url`, `color`, `group` and `array`. Each type stores a fixed kind of value and can have its own limits, such as `min` and `max`.

## 13: What is the difference between markdown and richtext fields?

Both store a string, and both store Markdown. The `markdown` field uses a Markdown editor with a toolbar and a preview. The `richtext` field uses a rich text editor, but it still saves plain Markdown. Because the saved value is Markdown, the diffs in the review queue stay readable. Use `blocks` when you need structured page layouts.

## 14: What is a blocks field?

A `blocks` field holds an ordered list of typed blocks. Each block type comes from `blockTypes` in your CMS config. Editors add and reorder blocks in the block editor. Page layouts usually use blocks, while simple articles often use one markdown field.

## 15: How does a slug field work?

A `slug` field holds lowercase kebab-case text. If you save a document with an empty slug, the CMS creates one from the field named in `from`. By default that is the collection's `titleField`. With `nested: true`, the slug can contain slashes, for example `guides/intro`. The slug is also the document's locator, which is how the public URL and the API find it.

## 16: What is a relation field?

A `relation` field stores the ID of a document in another collection. With `many: true`, it stores an array of IDs. The CMS checks referential integrity, so you cannot leave a reference that points to nothing. Deleting a document that other documents reference needs extra care. You can see this in the review queue.

## 17: What is the difference between cms.definition.ts and cms.config.ts?

`cms.definition.ts` holds the content model: the collections, the admin base path and the plugin definitions. It imports only from `@tanstack/cms-core/definition`, so Vite and client code can load it safely. `cms.config.ts` holds the runtime setup: storage, auth, block types, seed data, AI and the server-side hooks. It is bound to the server.

## 18: Why does cms.definition.ts avoid server code?

The Vite config imports the definition to mount the routes. If the definition pulled in database drivers or secrets, that import would break the build or leak code. Keeping server setup in `cms.config.ts` keeps the definition safe to import anywhere.

## 19: What does defineCmsDefinition do?

It wraps the list of collections and the admin settings into one definition object. The Vite config passes that object to `createRoutes`, and `defineCms` uses it for the runtime config.

```ts
import {
  defineCmsDefinition,
  defineCollection,
} from "@tanstack/cms-core/definition";

const post = defineCollection({
  name: "post",
  label: "Posts",
  titleField: "title",
  fields: [{ name: "title", label: "Title", type: "text", required: true }],
});

export const definition = defineCmsDefinition({
  collections: [post],
  admin: { basePath: "/admin" },
});
```

## 20: What does createRoutes do?

It builds the list of route files that the CMS adds to your app. It covers the admin, the public pages and the API. You pass it to `tanstackStart` in `vite.config.ts` as the `virtualRouteConfig`. Your own routes in `src/routes` keep working next to them.

## 21: What does the tanstackCms Vite plugin do?

It keeps the CMS packages out of Vite's SSR externals and out of dependency pre-bundling. The CMS packages ship Start server functions and route files that the Start compiler must transform. Without this plugin, the build can fail or the server functions can run in the wrong place.

## 22: Which roles does TanStack CMS have out of the box?

The built-in roles are `viewer`, `author`, `editor` and `admin`. Each role grants a set of global permissions. You can add custom roles in `defineCms({ roles })`. You can also narrow access per collection and per field.

## 23: What can an author do that a viewer cannot?

An author can create and edit content. But an author cannot publish. When an author saves a change, the change goes into the review queue. A viewer can only read. An editor or an admin can publish directly.

## 24: What is a draft in TanStack CMS?

A draft is a working copy of a published document. When someone who can publish edits a live document, the live version stays the same. The edit is saved as a draft until someone publishes it. Drafts do not show in the review queue.

## 25: What is the review queue?

The review queue is the page at `/review`. It lists changes from authors and agents that are waiting for a decision. A reviewer can approve or reject each one. Nothing from an author or an agent goes live until it is approved. This is one of the main ideas of the project.

## 26: What is a revision?

A revision is a saved version of a document. Every commit creates one. You can restore an old revision. This is the same idea as version history in a document editor. It is a general CMS practice, and TanStack CMS uses it for every collection.

## 27: What is the audit trail?

The audit trail is a log of decisions. It records direct saves, approvals, rejections, discarded drafts, scheduled publishes and imports. Each entry names who or what made the change. The review screen shows the trail below the pending changes.

## 28: What is a singleton collection?

A singleton collection can hold only one document. Site settings and navigation are common examples. You set `isSingleton: true` on the collection. The admin opens the single document directly. A second create fails with a `CONFLICT` error.

## 29: What does readOnly do on a collection?

`readOnly: true` blocks create, update, stage and delete for that collection. Those actions fail with `FORBIDDEN`. If you give a collection a read-only storage adapter, it is read-only as well. A read-only collection still lets people read its documents.

## 30: Where does TanStack CMS store data in development?

By default, the data goes in a `.data` folder in the project root, or in the folder set by `dataDir` or the `CMS_DATA_DIR` environment variable. The database is an embedded Postgres called PGlite. It runs inside your Node process, so you do not need a separate database server while you develop. Uploaded files go to a `uploads` folder inside the same data folder.

## 31: What database does TanStack CMS use?

It uses Postgres as its only storage engine. For development, it uses embedded Postgres (PGlite), which needs no server. For production, you point it at a real Postgres server with `createPostgresStorage()`. Media files can go to local disk or to an S3-compatible bucket.

## 32: How do you move the admin to a different URL?

Set `admin.basePath` in the definition. For example, `admin: { basePath: '/admin' }` serves the admin under `/admin`. The routes come from the definition, so the change is one line.

## 33: What is the /api/cms/v1 endpoint?

It is the versioned HTTP API for the CMS. It returns JSON, and the repo ships an OpenAPI 3.1 document for it. Errors use a fixed set of codes. The typed client and other services can call this API. The 1.0 plan says that breaking changes will move to `/api/cms/v2`.

## 34: What is /api/mcp?

It is the HTTP endpoint of the CMS MCP server. Desktop and server-side AI clients use it to read and write content through the same operations as the admin. The endpoint uses role-scoped API keys for access. Writes from MCP clients go through the review queue.

## 35: How do you read a list of documents with the typed client?

Create a client with `createCmsClient`, then call `list`. Pass the collection name and a limit.

```ts
import { createCmsClient } from "@tanstack/cms-client";

const cms = createCmsClient({
  baseUrl: "https://cms.example.com",
  getAuthHeader: () =>
    process.env.CMS_API_KEY ? `Bearer ${process.env.CMS_API_KEY}` : undefined,
});

const { items, total } = await cms.list({ collection: "post", limit: 10 });
console.log(`${items.length} of ${total} posts`);
```

## 36: What does the mode option of createCmsClient do?

The `mode` option sets the read mode for every call. The values are `live`, `preview` and `edit`. The client sends the mode in the `x-cms-read-mode` header. `live` returns only published documents, even for an editor's key. `edit` returns the working copies that the caller may read, including drafts. If you do not set a mode, the server reads in `edit` mode.

## 37: How do you turn a CMS collection into a TanStack DB collection?

Call `createCmsCollectionOptions` from `@tanstack/cms-client/db`. Pass it the client, a `QueryClient`, and the collection name. Then pass the result to `createCollection` from `@tanstack/db`.

```ts
import { QueryClient } from "@tanstack/query-core";
import { createCollection } from "@tanstack/db";
import { createCmsClient } from "@tanstack/cms-client";
import { createCmsCollectionOptions } from "@tanstack/cms-client/db";

export const queryClient = new QueryClient();
const cms = createCmsClient({ baseUrl: "" });

export const productsCollection = createCollection(
  createCmsCollectionOptions<{ name: string; price: number }>(
    cms,
    queryClient,
    "product",
  ),
);
```

## 38: How do you read that collection in a React component?

Use `useLiveQuery` from `@tanstack/react-db`. Pass a query that starts from the collection.

```tsx
import { useLiveQuery } from "@tanstack/react-db";
import { productsCollection } from "../collections";

function ProductList() {
  const { data: products } = useLiveQuery({
    query: (q) => q.from({ p: productsCollection }).orderBy(({ p }) => p.name),
  });

  return (
    <ul>
      {products.map((p) => (
        <li key={p.id}>
          {p.name}: {p.price}
        </li>
      ))}
    </ul>
  );
}
```

## 39: What does loadMarkdownDir do?

It is in `@tanstack/cms-api/markdown`. It reads a folder of `.md` files, parses the YAML frontmatter and returns plain objects. Use it when some content lives in your repo as Markdown files. The content is not stored in the CMS database. You can expose the result from a server function and feed it into a TanStack DB query collection.

## 40: How do you reset development content to the seed data?

Stop the dev server and delete the `pglite` folder inside the data folder. Or run `tanstack-cms seed --force`. The seed data comes from the `seed` option in `defineCms`. This is for development only. Do not run it against production data.

# Moderate Questions (41-80)

## 41: What are the main steps to add TanStack CMS to a TanStack Start app?

First, install the runtime packages `@tanstack/cms-core`, `@tanstack/cms-api` and `@tanstack/cms-ui-react`. Then install `@tanstack/cms-cli` as a dev dependency. Run `npx tanstack-cms init` in the app root. The command creates the two config files, patches `vite.config.ts` and `src/router.tsx`, and adds `.data/` to `.gitignore`. The app needs Node.js 22.13 or newer.

## 42: Why must src/router.tsx import ./cms.config before the route tree?

The router loads `cms.config.ts` for its side effect. That call runs `defineCms()`. The route loaders and server functions read the config when they run. If the route tree loads first, a loader can run before the config exists. So the config import must come first.

```tsx
import { createRouter } from "@tanstack/react-router";
import "./cms.config";
import { routeTree } from "./routeTree.gen";

export const getRouter = () => createRouter({ routeTree });
```

## 43: How do you mount only some of the CMS routes?

Pass a second argument to `createRoutes`. Each surface (`public`, `admin`, `api`) takes `true`, `false`, a list of route keys, or an object. Setting a surface to `false` removes it. Passing a list keeps only those routes.

```ts
import { createRoutes } from "@tanstack/cms-ui-react/virtual-routes";

createRoutes(definition, {
  public: false,
  admin: { agent: false },
});
```

## 44: How do you add your own page next to the CMS routes?

Add it to the `custom` list in `createRoutes`. Use the `route` helper from `@tanstack/virtual-file-routes`. The route path and the file path are the two arguments.

```ts
import { route } from "@tanstack/virtual-file-routes";
import { createRoutes } from "@tanstack/cms-ui-react/virtual-routes";
import { definition } from "./src/cms.definition";

createRoutes(definition, {
  custom: [route("/pricing", "pricing.tsx")],
});
```

## 45: How do you limit who can read a collection?

Set the `access` option on the collection. Each action (`read`, `write`, `create`, `update`, `publish`, `delete`) takes a list of role names. Only those roles pass the check. If you leave an action out, the role's global permission applies.

```ts
import { defineCollection } from "@tanstack/cms-core";

export const invoice = defineCollection({
  name: "invoice",
  label: "Invoices",
  titleField: "number",
  access: {
    read: ["editor", "admin"],
    publish: ["admin"],
  },
  fields: [{ name: "number", label: "Number", type: "text", required: true }],
});
```

## 46: How do you write a custom access rule?

Replace the role list with a function. The function receives `session` and `doc`, and returns `true` or `false`. Use a function when the rule depends on the document or the user.

```ts
access: {
  delete: ({ session, doc }) => session.isAdmin && doc?.published !== true,
}
```

## 47: How do field-level access rules work?

A field can have its own `access` option. A failed `read` rule hides the field in the admin and in API responses. A failed `write` rule makes the server ignore changes to that field from that user. The collection can still be saved. Only the protected field is left alone.

```ts
{
  name: 'internalNotes',
  label: 'Internal notes',
  type: 'textarea',
  access: { read: ['admin'], write: ['admin'] },
}
```

## 48: How does a user log in to TanStack CMS?

TanStack CMS does not ship a login system. You bring your own identity provider. You write an `auth.getUser({ request })` function in `defineCms`. The function returns the current user, or `null` for an anonymous visitor. The CMS turns the result into a session and applies the roles.

```ts
import { defineCms } from "@tanstack/cms-core";

export const cms = defineCms(definition, {
  blockTypes: [],
  auth: {
    getUser: async ({ request }) => {
      // Read your session cookie or token from request and look up the user.
      // Keep the provider SDK in a server-only module.
      return null;
    },
    defaultRole: "viewer",
  },
});
```

## 49: What does defaultRole do?

It sets the role for signed-in users whose role is missing or is not a known CMS role. Without `defaultRole`, those users are signed in but have no CMS permissions. A safe choice is a low role, such as `viewer`.

## 50: How do you run the admin locally without a real login?

Use the mock auth helper named `createMockAuth`. Pass a `defaultRole`, such as `'author'`. It lets you switch between personas while you develop. It signs no one in when `NODE_ENV` is `production`, unless you pass `allowInProduction: true`. Do not turn that option on for a real site.

## 51: How do you run code before a document is saved?

Use a collection hook. The `preValidate` hook runs before validation. It can return a changed document, or it can throw to stop the write. Here is an example that trims the title.

```ts
import { defineCollection } from "@tanstack/cms-core";

export const article = defineCollection({
  name: "article",
  label: "Articles",
  titleField: "title",
  hooks: {
    preValidate: ({ doc }) => ({
      ...doc,
      title: typeof doc.title === "string" ? doc.title.trim() : doc.title,
    }),
    preDelete: ({ id }) => {
      if (id === "home") throw new Error("The home article cannot be deleted.");
    },
  },
  fields: [{ name: "title", label: "Title", type: "text", required: true }],
});
```

## 52: What should you do after a document is saved, such as revalidating a cache?

Use an event handler, not a hook. The docs say that `afterChange` and `afterDelete` are deprecated. Use `defineEventHandler` with `on: 'document.updated'` or another event name. Register it in `defineCms({ eventHandlers })`. For outgoing notifications to other services, webhooks are the better choice, because they are signed and retried.

## 53: How do you save a document with the typed client?

Call `save` with the collection, the ID and a patch. Send only the fields you want to change. The result has the document, its state and the actions the caller can take. The example below saves a draft change and then reads the state again.

```ts
import { createCmsClient } from "@tanstack/cms-client";

const cms = createCmsClient({
  baseUrl: "https://cms.example.com",
  getAuthHeader: () => `Bearer ${process.env.CMS_API_KEY}`,
});

const saved = await cms.save({
  collection: "post",
  id: "hello",
  doc: { title: "Hello again" },
});
console.log(saved.state.label);
```

## 54: How do you run an action such as approve on a pending change?

Call `act` with the collection, the ID and the action name. Check `availableActions` in the save result first. The client only shows an action when the caller is allowed to take it.

```ts
const saved = await cms.save({
  collection: "post",
  id: "hello",
  doc: { excerpt: "Short" },
});

if (saved.availableActions.some((a) => a.type === "approve")) {
  await cms.act({ collection: "post", id: "hello", action: "approve" });
}
```

## 55: How do you send an API key with the client?

Pass a `getAuthHeader` function to `createCmsClient`. The client calls it on every request and uses the value it returns as the auth header. Keep the key in an environment variable on the server. Do not put it in browser code.

## 56: What is CmsApiError?

It is the error class that the client throws for any non-2xx response. It has a `status` field for the HTTP status, a `code` field for the CMS error code, and an optional `details` field. For a bad request, `details` can hold the validation issues. Catch it when you want to show a useful message.

```ts
import { CmsApiError } from "@tanstack/cms-client";

try {
  await cms.save({ collection: "post", id: "hello", doc: { title: "" } });
} catch (err) {
  if (err instanceof CmsApiError && err.code === "BAD_REQUEST") {
    console.log(err.details);
  }
}
```

## 57: How do you join CMS content with data from another service in one query?

Make each source a TanStack DB collection. Then write one live query with `innerJoin`. The CMS can provide the copy, and another service can provide prices or stock. The join happens in the query, so the services do not need to know about each other.

```tsx
import { useLiveQuery } from "@tanstack/react-db";
import { and, eq } from "@tanstack/db";

function useCatalog(locale: string, region: string) {
  return useLiveQuery({
    query: (q) =>
      q
        .from({ pim: pimCollection })
        .innerJoin({ price: pricesCollection }, ({ pim, price }) =>
          eq(pim.id, price.productId),
        )
        .innerJoin({ copy: copyCollection }, ({ pim, copy }) =>
          eq(pim.id, copy.productId),
        )
        .where(({ price, copy }) =>
          and(eq(price.region, region), eq(copy.locale, locale)),
        )
        .select(({ pim, price, copy }) => ({
          id: pim.id,
          title: copy.title,
          price: price.amount,
        })),
  });
}
```

## 58: How do insert, update and delete map to CMS operations in a TanStack DB collection?

An `insert` runs the CMS `save` with `create` set. An `update` runs `save` with `publish` set, so the change goes live right away. A `delete` runs `deleteDoc`. All three still pass through validation, access rules and the review queue.

## 59: What happens when a user without publish rights updates a row?

The change is staged in the review queue. The live row keeps its old value until a reviewer approves the change. The optimistic update is rolled back if the server rejects it. You can pass an `onStaged` callback to `createCmsCollectionOptions` to show a message that the change is waiting for review.

## 60: What does the live option do in createCmsCollectionOptions?

With `live: true`, the browser opens an event stream to `/api/cms/v1/events` for that collection. When a document is published, unpublished, changed or deleted, the query is invalidated and the data is fetched again. The helper `subscribeCmsCollectionEvents` does the same job when you need to set it up yourself.

## 61: When would you use refetchInterval?

Use it as a fallback when the live stream is not enough. It makes the query fetch again every set number of milliseconds. A common case is when editors change content in the admin, and you want the storefront to show the change within a few seconds. Polling costs more requests, so keep the interval long enough for your load.

## 62: What is the getKey option for?

It tells TanStack DB how to find a row's key. The default uses `row.id`. Change it only when the row needs a different key. Every row from a CMS collection has an `id` field, because the document ID is added to its fields.

## 63: How do you load Markdown files as a collection?

Write a server function that calls `loadMarkdownDir`. Then feed the result into a TanStack DB query collection with `queryCollectionOptions`. Name the file `*.functions.ts`, not `*.server.ts`. Start refuses to build client code that imports a `*.server.*` file, even when the file only exports server functions.

```ts
import { join } from "node:path";
import { createServerFn } from "@tanstack/react-start";
import { loadMarkdownDir } from "@tanstack/cms-api/markdown";

export const listMarkdownDocs = createServerFn({ method: "GET" }).handler(
  async () => {
    const docs = await loadMarkdownDir(
      join(process.cwd(), "content", "posts"),
      {
        bodyField: "body",
      },
    );
    return docs.filter((doc) => doc.published !== false);
  },
);
```

## 64: Why does the client's cache scope include the read mode?

A `live` read and an `edit` read can return different documents. A `live` read hides drafts. An `edit` read shows them. If both used the same query key, one could show the data from the other. So the client adds the mode to its cache scope. The two reads stay in separate cache entries.

## 65: What happens when two people edit the same document?

The CMS uses optimistic concurrency. Each save can send the `expectedRevision` it last read. If the stored revision has moved on, the save fails with `CONFLICT`. The editor then reloads the document and tries again. TanStack CMS does not do real-time co-editing, so two people do not type into the same field at once.

## 66: How do you schedule a publish or an unpublish?

Editors can set a scheduled publish or unpublish from the sidebar of the block editor. A change set can also be scheduled from the review page. Agents can use the `schedule_document` tool, but the change still goes through the review queue first.

## 67: How do you let editors embed images and videos in a markdown field?

Set `media: true` on the markdown field. The editor then accepts uploaded images and videos. Files go to the media adapter, and the document stores the `/api/media/` URL.

```ts
{ name: 'body', label: 'Body', type: 'markdown', media: true }
```

## 68: What happens the first time the app starts?

The store runs its migrations. If the database has never been seeded, the CMS writes the seed data from `defineCms({ seed })`. After that, the seed data is not written again. To reset a development database, follow the steps in the reset question above.

## 69: How do you change the fields of a collection that already has documents?

Changing the fields does not change stored documents. To reshape old documents, add a `migrations` list to the collection. Each step has a `version` and an `up` function that takes the old document and returns the new one. Run `tanstack-cms migrate --dry-run` first. Then take a backup with `tanstack-cms backup` and run `migrate`.

```ts
migrations: [
  {
    version: 1,
    description: "Rename headline to title",
    up: ({ headline, ...doc }) => ({ ...doc, title: headline }),
  },
];
```

## 70: How do you store one collection in a different database?

Set the `storage` option on that collection. It overrides the global storage from `defineCms`. This is useful when one collection needs its own database or a read-only source. Other collections keep the global storage.

## 71: How do you store uploaded media in S3 or Cloudflare R2?

Use `createS3Media` from `@tanstack/cms-media-s3` and pass it as the `media` option. The options accept lazy values, so secrets are read only when they are needed. Set `endpoint` for R2, MinIO or other S3-compatible stores. Leave it out for AWS S3.

```ts
import { defineCms } from "@tanstack/cms-core";
import { createS3Media } from "@tanstack/cms-media-s3";

export const cms = defineCms(definition, {
  blockTypes: [],
  media: createS3Media({
    bucket: () => process.env.CMS_S3_BUCKET,
    region: () => process.env.CMS_S3_REGION,
    accessKeyId: () => process.env.CMS_S3_KEY,
    secretAccessKey: () => process.env.CMS_S3_SECRET,
    publicUrl: "https://cdn.example.com",
  }),
});
```

## 72: What are the export, import and backup commands for?

They move content in and out of the store. `tanstack-cms export` writes content out. `tanstack-cms import` reads it back in. `tanstack-cms backup` saves a full copy of the store. Run a backup before any risky step, such as a migration. Check the CLI reference for the flags.

## 73: How do you send a webhook when a document is published?

Add a `webhooks` list to `defineCms`. Each entry has a `url`, the `events` to send, and optionally the `collections` to watch. Webhooks are signed and retried, so the receiver should check the signature.

```ts
webhooks: [
  {
    url: 'https://api.example.com/hooks/cms',
    events: ['document.published', 'document.unpublished', 'document.deleted'],
    collections: ['post'],
    secret: () => process.env.CMS_WEBHOOK_SECRET,
  },
],
```

## 74: Where should secrets go in the CMS config?

Read them lazily, inside a function. The router loads `cms.config.ts` in the browser too, so any value read at the top of the file ends up in the browser bundle. Pass a function, such as `secret: () => process.env.CMS_WEBHOOK_SECRET`. The CMS calls the function only on the server, when it needs the value.

## 75: Why do server function files use the .functions.ts name?

TanStack Start checks file names when it builds the client bundle. A file named `*.server.ts` cannot be imported by client code, even if it only exports server functions. A `*.functions.ts` file can be imported from components, and Start turns its server functions into calls to the server.

## 76: How does a document get its public URL?

Set the `path` option on the collection. It is a function that takes the document and its ID, and returns the URL. Return `null` for documents that have no page. Alternatively, set `publicPrefix`, such as `/docs`, to serve the collection under that path.

```ts
path: (_doc, id) => `/post/${id}`,
```

## 77: What is a singleton collection good for in practice?

It holds one document that the whole site uses, such as the site name, the footer or the main navigation. Read it in your code with the `readSingletonAs` helper. Editors see it as one page in the admin, not as a list.

## 78: What happens when someone deletes a document that other documents link to?

The CMS checks referential integrity. A delete that would leave broken relations is blocked. A user with the right rights can force the delete with `forceDelete`. The forced delete is recorded in the revision history. This keeps links from breaking without anyone noticing.

## 79: How does the sitemap decide which pages to include?

It uses the `path` option, or the `publicPrefix` option, of each collection. Collections that have neither are left out of `/sitemap.xml`. Documents that return `null` from `path` are left out too.

## 80: What should a blog collection declare for the CMS to work well?

Declare the content roles. The CMS does not guess them from field names. Set `imageField`, `summaryField`, `bylineField`, `bodyField` and `dateField` on the collection. Post cards, the on-page editor, the page head and the JSON-LD output read these roles. A field that is not declared stays empty in those places.

```ts
defineCollection({
  name: "post",
  label: "Posts",
  titleField: "title",
  summaryField: "excerpt",
  bylineField: "author",
  bodyField: "body",
  dateField: "publishedOn",
  schemaType: "BlogPosting",
  path: (_doc, id) => `/blog/${id}`,
  fields: [
    { name: "title", label: "Title", type: "text", required: true },
    { name: "excerpt", label: "Excerpt", type: "textarea" },
    { name: "author", label: "Author", type: "text" },
    { name: "publishedOn", label: "Published on", type: "date" },
    { name: "body", label: "Body", type: "markdown" },
  ],
});
```

# Advanced Questions (81-120)

## 81: What does "agent-native" mean in TanStack CMS?

It means AI agents use the same operations as people. The admin, the HTTP API, the MCP server and the in-app content agent all call one set of operations. An agent has no back door. Its writes get the same validation, the same access checks and the same review. Each write is tagged with the actor that made it, such as `content-agent`, `mcp` or `webmcp`.

## 82: Why are all agent writes staged for review?

The agent tools for saving, deleting, unpublishing, restoring and scheduling all stage their change. None of them commits, publishes or deletes directly. This holds whatever role the user or API key has behind the agent. The project treats this as a rule. A collection can change this only through its workflow strategy, for example with `review.autoApprove` or `directStrategy()`. That is a deliberate choice that the team has to make on purpose.

## 83: How is a staged change different from a draft?

A draft is a private working copy of a published document. It does not appear in the review queue. The editor shows it on top of the live version. A staged change is a proposal. It appears in the review queue, with the name of its author, and a reviewer decides on it. Only a staged change has a `version` number that a reviewer must confirm.

## 84: What does expectedVersion protect against?

It protects a reviewer from approving a proposal they did not read. Each pending proposal has a `version` number that goes up with each change. When a reviewer approves or rejects, the call sends the `expectedVersion` they saw. If the proposal changed in the meantime, the call fails with a conflict. A rejected, replaced or already decided proposal also fails, even when `force` is set.

## 85: What is the difference between force and forceDelete?

`force` overrides a stale live revision. Use it when the live document changed after the proposal was made, and you accept that. `forceDelete` is separate. It allows a delete that would remove content other documents reference. The CMS records a forced deletion in the revision history. Giving `force` does not give you `forceDelete`.

## 86: How does expectedPendingVersion help two editors?

When an editor opens a document, the read returns `pendingVersion`. The editor sends that value back as `expectedPendingVersion` on save. If another editor changed the draft or proposal in the meantime, the save fails. Use `0` when there is no pending copy. The built-in editor does this for you.

## 87: Why does TanStack CMS avoid real-time co-editing?

The 1.0 tracker lists real-time co-editing as an intentional non-goal. The project uses optimistic concurrency instead. A save that uses an old revision fails with `CONFLICT`. This is simpler to reason about, and it fits the review model. Co-editing needs a different data model, such as operational transforms or CRDTs, and the project chose not to build that for 1.0.

## 88: Why does TanStack CMS use REST and OpenAPI, not GraphQL?

The 1.0 tracker lists GraphQL as an intentional non-goal, with REST and OpenAPI 3.1 as the design. This is a project decision, not a general rule. The HTTP API, the typed client and the MCP tools all come from the same operations, so one contract covers all three. The project does not give a full reason in the tracker, so treat this as the team's stated choice.

## 89: How do the admin, the HTTP API, the client and MCP stay in sync?

They are generated from one operations registry. The seams document calls this a rule: the HTTP API, the typed client and the MCP tools are views of the same operations. They share the same validation, actor checks, governance and error shapes. The seams document also says a contract test suite should run against all three transports, including the failure cases.

## 90: Why does the built-in admin call Start server functions directly?

The admin and your own loaders run inside the same Start process. They can call the CMS operations with no HTTP request in between. This saves a network hop. External clients still use the HTTP API. This is a common pattern in full stack frameworks, and the trade-off is that the admin depends on the framework's server runtime.

## 91: How do the read modes protect a public site?

The `live` read mode returns only published documents, even for a caller with editor rights. Use it on the public site. The `edit` mode returns drafts, which suits the admin. Because the mode also changes the cache key on the client, a public page cannot show a draft by mistake from the same cache. Keep the public client in `live` mode.

## 92: How do API keys limit what a caller can do?

API keys carry a role, so each key gets that role's permissions. A key can also be limited to a list of collections. A key from a reader can read, but it cannot publish. Agents that use a key still go through the review queue for every write. Keep keys in server-side secrets and rotate them when a person leaves.

## 93: What is an access context?

It is the set of facts the CMS uses to decide what a caller may see or change. It includes the session, the role, the read mode and the actor. The CMS builds it once for each request and passes it through every operation. Hooks and access rules receive it too. This keeps the rules the same in the admin, the API and the agents.

## 94: What is the trade-off of one config file that runs in both browser and server?

It keeps setup in one place. The router, the admin and the server all see the same config. The cost is that any top-level value ends up in the browser bundle. That is why secrets must be read lazily, and why the docs ask you to keep provider SDKs in server-only modules or lazy imports. The content model is split into its own file for the same reason.

## 95: How do webhook deliveries work, and what must the receiver do?

The 1.0 tracker says that webhook delivery is at-least-once. The same event can arrive more than once. The request includes an `x-cms-delivery` header, so the receiver can drop repeats. If you set event dispatch to manual, you must schedule a drain yourself, or events will sit unsent. The receiver should also verify the signature before it trusts the body.

## 96: What is an outbox, and why does the CMS use one for webhooks?

An outbox is a general pattern. You write the outgoing message to a table in the same transaction as the data change. A worker sends the messages later from that table. If the app crashes after the commit, the message is still stored. The 1.0 tracker says that CMS webhooks now go through a durable outbox like this.

## 97: What is the orphan sweep for uploads?

When an upload crashes halfway, its bytes can stay in the media store with no document that uses them. The orphan sweep is a cron job that finds those bytes and removes them. It is opt-in. Turn it on when you run a media store that grows, such as S3. The 1.0 tracker says the sweep reclaims the bytes of crashed uploads.

## 98: How would you run TanStack CMS storage in production?

Use `createPostgresStorage()` with a real Postgres server. Pass a connection string from an environment variable. Use a direct connection, or PgBouncer in session pooling mode, for migrations. Migration advisory locks do not work through PgBouncer transaction pooling. Budget the pool size across all app replicas. Keep PGlite for development and tests only.

```ts
import { defineCms } from "@tanstack/cms-core";
import { createPostgresStorage } from "@tanstack/cms-store-postgres";

export const cms = defineCms(definition, {
  blockTypes: [],
  storage: createPostgresStorage({
    connectionString: () => process.env.DATABASE_URL,
    migrationConnectionString: () => process.env.DIRECT_DATABASE_URL,
    prefix: "cms_",
  }),
});
```

## 99: What is the difference between a storage adapter and a media adapter?

A storage adapter saves records, such as documents, revisions and the audit trail. A media adapter saves bytes, such as images and videos, by key. Metadata like the file name, type and dimensions lives in the storage adapter. Documents store a portable `/api/media/` URL. So you can switch the media adapter without rewriting any content.

## 100: How do you write a custom storage adapter?

Implement the `StorageAdapter` interface from `@tanstack/cms-core`. The adapter stores records only. Validation, hooks, the review queue and access control stay in the engine. `transaction()` must be atomic and serialized. `init()` must be idempotent. Then the adapter must pass the shared conformance suite that ships with the packages.

## 101: What is the dogfood seam rule?

The seams document calls it S1. The built-in admin, at `/content`, `/edit`, `/review`, `/agent` and `/settings`, may use only the public UI tool primitives from `@tanstack/cms-ui-react/tools`. It may not use private components. This matters because a team that builds a custom screen must be able to build it with the same tools. If the admin uses a private component, the custom path cannot reach the same features.

## 102: How do custom roles work?

Pass a `roles` list to `defineCms`. Each role has a name and a set of permissions. A custom role name is valid anywhere a role name is accepted: in `getUser`, in `defaultRole`, in collection and field rules, and in API keys. The built-in roles still exist, so custom roles can narrow or extend them.

## 103: How do you map external users to CMS roles?

The 1.0 tracker says that a user-to-role mapping is done. You map an external identity, such as an email or a provider user ID, to a CMS role, and you can edit that mapping in the admin. The identity still comes from `auth.getUser`. The CMS owns only the role. This keeps login with your provider and access rules in the CMS separate.

## 104: How would you move an existing site into TanStack CMS?

The repo has migration guides for Payload, WordPress, Astro Starlight, EmDash and Sanity. It also has agent skills that help with a move from Payload, WordPress, Starlight and EmDash. The general steps are: model the content as collections, move the data with the migration tools, check every document with a dry run, and then switch the traffic. Compare the content models carefully, because field types differ across systems.

## 105: What are the trade-offs of an embedded CMS compared with a hosted headless CMS?

This is a general comparison. An embedded CMS runs in your own app and database. You control the data, the deploy and the upgrade path. You also carry the operating cost, and your team must run the database and backups. A hosted headless CMS takes that work away, but your content lives in the vendor's system and you depend on its limits and pricing. The 1.0 tracker says TanStack CMS is a library you deploy with your app, not a hosted service.

## 106: How would you judge whether TanStack CMS is ready for a production site in 2026?

Check the version and the tracker first. The packages are at 0.1.0 in alpha pre-release mode. The 1.0 tracker lists the blockers and marks some as done. It also says some Postgres paths were checked only by type checks and still need a run against a live database before release. Read the upgrading guide. From 1.0, the project promises semantic versioning. Before 1.0, expect breaking changes, and pin exact versions.

## 107: A store wants prices to update every hour on the storefront. How would you build that?

For a small store, use `refetchInterval` on the collection, with the interval set to one hour or less. For a store that must update at once, use `live: true` so the browser hears about each publish. For server pages that are cached, use a webhook on `document.published` to clear the cache for the changed page. Keep the prices in the CMS only if the editor needs to change them there. Otherwise, a price service is a better owner.

## 108: An AI agent proposes fifty content edits overnight. How do you review them?

The agent's writes all land in the review queue, one proposal each. Each proposal shows its author as the agent, and its own version number. A reviewer can read each change and approve or reject it. The audit trail records every decision. Keep the reviewer role separate from the agent's key, so the agent cannot approve its own work. For large batches, plan a review routine rather than trusting a single click.

## 109: A public site must show only published content, but the admin needs drafts. How do you set this up?

Use two clients. The public client uses `mode: 'live'`, and it has no editor key. The live read mode returns only published documents, so drafts stay out of the public responses. The admin uses the built-in admin, which reads in `edit` mode for the caller. The client adds the mode to its cache scope, so the public page never reads a cached draft.

## 110: You need to rename a field on a collection that already has documents. What is the safe order?

Add a migration step to the collection. Its `up` function converts the old shape to the new shape. Run `tanstack-cms migrate --dry-run` to check that each document converts and validates. Take a backup with `tanstack-cms backup`. Then run `tanstack-cms migrate`. The migration runs in one transaction per collection, so an invalid result writes nothing. Keep the `up` function pure, because reads run it on every old document.

## 111: How do you hide an internal field from authors but keep it for editors?

Add an `access` rule on the field with `read` set to the editor roles, and `write` set to the same roles. Authors then do not see the field in the admin or in the API. Filters and sorts on that field also fail with `FORBIDDEN` for those users. Test the rule with a session for each role, because a rule that is wrong shows up only at runtime.

## 112: An editor published the wrong content last night. How do you recover?

Open the document and restore an earlier revision. Each commit creates a revision, so the old version is still there. The audit trail shows who published the bad change and when. For a bigger problem, such as a bad migration or a corrupt database, restore from the backup you took before the change. Restores are a write, so they also go through the review queue when the editor cannot publish.

## 113: How do you test code that reads CMS content?

The repo's recent test changes moved most suites to an in-memory storage adapter and kept PGlite for the rest. You can use the same idea in your app. `createPgliteStorage()` with no arguments gives an ephemeral in-memory database. Seed it with the data your test needs, run the code, and check the result. Keep a few tests on the real Postgres adapter, because behaviour can differ.

## 114: Why does soft delete matter for a governed CMS?

Without soft delete, a delete removes the document at once and cannot be undone. The 1.0 tracker lists that as a blocker, and it marks soft delete as done. Deleted documents now go to a trash view. An editor can restore them. This fits the rest of the system, where most writes can be reviewed and reverted.

## 115: How do comments and assignment work in the editor?

The 1.0 tracker says editorial collaboration is done. It covers inline comments, assignment of a document to a person, and notifications. Comments are removed when a document is purged, not when it goes to the trash. This means a trashed document keeps its comments, so a restore brings them back.

## 116: How does TanStack CMS handle more than one language?

The 1.0 tracker lists field-level internationalization as done. That means translations are handled at the field level. Check the schema reference for the exact locale settings before you design a site around them. This is a case where the docs decide the details, so check them for the version you run.

## 117: What is WebMCP, and why should you be careful with it?

WebMCP lets an AI agent inside the browser use the CMS tools. An MCP server runs inside the page and talks to the agent with `postMessage`. The docs say WebMCP is experimental. It builds on a draft browser API, and its exports have the `unstable_` prefix. The behaviour can change in a minor release. Use it for demos or internal tools, and pin your versions if you rely on it.

## 118: How do you keep the HTTP MCP endpoint safe?

Give each client its own API key, with the lowest role it needs. A key can also be limited to some collections. Agent writes still go to the review queue, so a key cannot publish on its own. Set allowed origins and rate limits in the `security` config. Watch the audit trail for the actor names `mcp` and `webmcp`.

## 119: Which security defaults does TanStack CMS set?

The README lists these defaults: no implicit admin in production, scoped API keys, CSRF checks, rate limits, upload limits, and SVG sanitization. Uploads cap the file size, and SVG files are blocked unless you allow them. You still need to set allowed origins, secrets and the identity provider yourself. Do not treat the defaults as a full security review.

## 120: What do you check before you upgrade TanStack CMS in production?

Read the breaking changes and the versioning policy in the upgrading guide. Take a backup. Run `tanstack-cms migrate --dry-run` on a copy of the data, then run the real migration. The guide says a newer release always opens and migrates the stored data. Test the public routes, the admin, the API and any webhook receivers. Keep the old version ready to redeploy until the new one has run for a while.
