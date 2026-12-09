# Payload CMS Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions about Payload CMS: 50 easy, 50 moderate and 50 advanced. The answers target the Payload 3.x line, which runs inside a Next.js App Router app and uses the `payload` package with a database adapter such as Postgres, MongoDB or SQLite. Where an older Payload 2 pattern still shows up in real projects, the answer labels it as legacy.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Payload CMS?](#1-what-is-payload-cms)
- [2: How is Payload different from a traditional CMS like WordPress?](#2-how-is-payload-different-from-a-traditional-cms-like-wordpress)
- [3: What does it mean that Payload is Next.js native?](#3-what-does-it-mean-that-payload-is-nextjs-native)
- [4: What is a collection in Payload?](#4-what-is-a-collection-in-payload)
- [5: What is a global in Payload?](#5-what-is-a-global-in-payload)
- [6: How do you define a collection?](#6-how-do-you-define-a-collection)
- [7: What is a field in Payload?](#7-what-is-a-field-in-payload)
- [8: Which field types are used most often?](#8-which-field-types-are-used-most-often)
- [9: What does buildConfig do?](#9-what-does-buildconfig-do)
- [10: Why does Payload use a path alias like @payload-config?](#10-why-does-payload-use-a-path-alias-like-payload-config)
- [11: What does the admin panel give you without extra code?](#11-what-does-the-admin-panel-give-you-without-extra-code)
- [12: Which databases does Payload support?](#12-which-databases-does-payload-support)
- [13: How do you start a new Payload project?](#13-how-do-you-start-a-new-payload-project)
- [14: What does withPayload do in next.config?](#14-what-does-withpayload-do-in-nextconfig)
- [15: What is the secret option in the config?](#15-what-is-the-secret-option-in-the-config)
- [16: What is an auth collection?](#16-what-is-an-auth-collection)
- [17: What does timestamps add to a collection?](#17-what-does-timestamps-add-to-a-collection)
- [18: How do you make a field required and unique?](#18-how-do-you-make-a-field-required-and-unique)
- [19: What is a relationship field?](#19-what-is-a-relationship-field)
- [20: What is an upload collection?](#20-what-is-an-upload-collection)
- [21: What is the difference between a select field and a radio field?](#21-what-is-the-difference-between-a-select-field-and-a-radio-field)
- [22: How do you read documents with the Local API?](#22-how-do-you-read-documents-with-the-local-api)
- [23: What REST routes does Payload create for a collection?](#23-what-rest-routes-does-payload-create-for-a-collection)
- [24: How do you get GraphQL in Payload?](#24-how-do-you-get-graphql-in-payload)
- [25: What does payload generate:types do?](#25-what-does-payload-generatetypes-do)
- [26: How do you fetch one document by ID with the Local API?](#26-how-do-you-fetch-one-document-by-id-with-the-local-api)
- [27: What does the depth option do?](#27-what-does-the-depth-option-do)
- [28: How do you sort and paginate results?](#28-how-do-you-sort-and-paginate-results)
- [29: How do you filter documents with a where clause?](#29-how-do-you-filter-documents-with-a-where-clause)
- [30: How do you create a document with the Local API?](#30-how-do-you-create-a-document-with-the-local-api)
- [31: How do you update one document and many documents?](#31-how-do-you-update-one-document-and-many-documents)
- [32: How do you delete documents?](#32-how-do-you-delete-documents)
- [33: How do you read and update a global?](#33-how-do-you-read-and-update-a-global)
- [34: How do you log in a user through the REST API?](#34-how-do-you-log-in-a-user-through-the-rest-api)
- [35: What is the difference between a layout field and a data field?](#35-what-is-the-difference-between-a-layout-field-and-a-data-field)
- [36: What is an array field?](#36-what-is-an-array-field)
- [37: What is a blocks field?](#37-what-is-a-blocks-field)
- [38: Which rich text editor does Payload 3 use?](#38-which-rich-text-editor-does-payload-3-use)
- [39: What is the hasMany option on a select field?](#39-what-is-the-hasmany-option-on-a-select-field)
- [40: How do you set a default value for a field?](#40-how-do-you-set-a-default-value-for-a-field)
- [41: What does admin.useAsTitle do?](#41-what-does-adminuseastitle-do)
- [42: What does admin.defaultColumns do?](#42-what-does-admindefaultcolumns-do)
- [43: How do you let anonymous visitors read published posts?](#43-how-do-you-let-anonymous-visitors-read-published-posts)
- [44: What arguments do access functions receive?](#44-what-arguments-do-access-functions-receive)
- [45: What are the four basic access operations?](#45-what-are-the-four-basic-access-operations)
- [46: How do you turn on drafts for a collection?](#46-how-do-you-turn-on-drafts-for-a-collection)
- [47: What is a hook in Payload?](#47-what-is-a-hook-in-payload)
- [48: Which collection hooks run around a write?](#48-which-collection-hooks-run-around-a-write)
- [49: What does the dev script do in a Payload project?](#49-what-does-the-dev-script-do-in-a-payload-project)
- [50: Where does Payload store uploaded files by default?](#50-where-does-payload-store-uploaded-files-by-default)

### Moderate Questions (51-100)

- [51: How do you restrict access to a single field?](#51-how-do-you-restrict-access-to-a-single-field)
- [52: How do you write row-level access that depends on the user?](#52-how-do-you-write-row-level-access-that-depends-on-the-user)
- [53: What does overrideAccess do in the Local API?](#53-what-does-overrideaccess-do-in-the-local-api)
- [54: How do you run a Local API call as a specific user?](#54-how-do-you-run-a-local-api-call-as-a-specific-user)
- [55: Why should hooks pass req to nested Local API calls?](#55-why-should-hooks-pass-req-to-nested-local-api-calls)
- [56: How do you generate a slug automatically from a title?](#56-how-do-you-generate-a-slug-automatically-from-a-title)
- [57: What is the difference between beforeChange and afterChange?](#57-what-is-the-difference-between-beforechange-and-afterchange)
- [58: How do you refresh a Next.js page after content changes?](#58-how-do-you-refresh-a-nextjs-page-after-content-changes)
- [59: How do you add a custom REST endpoint to a collection?](#59-how-do-you-add-a-custom-rest-endpoint-to-a-collection)
- [60: How do you protect a custom endpoint?](#60-how-do-you-protect-a-custom-endpoint)
- [61: How do you turn on autosave and scheduled publishing?](#61-how-do-you-turn-on-autosave-and-scheduled-publishing)
- [62: How do you read draft versions in the Local API?](#62-how-do-you-read-draft-versions-in-the-local-api)
- [63: What does maxPerDoc do?](#63-what-does-maxperdoc-do)
- [64: How do you turn on localization?](#64-how-do-you-turn-on-localization)
- [65: How do you read content in a specific locale?](#65-how-do-you-read-content-in-a-specific-locale)
- [66: How does live preview work?](#66-how-does-live-preview-work)
- [67: How do you preview drafts in a Next.js page?](#67-how-do-you-preview-drafts-in-a-nextjs-page)
- [68: What is a join field?](#68-what-is-a-join-field)
- [69: How do you link to documents in more than one collection?](#69-how-do-you-link-to-documents-in-more-than-one-collection)
- [70: How do you return only some fields from a query?](#70-how-do-you-return-only-some-fields-from-a-query)
- [71: How do you run custom validation on a field?](#71-how-do-you-run-custom-validation-on-a-field)
- [72: How do you add a custom React component to the admin panel?](#72-how-do-you-add-a-custom-react-component-to-the-admin-panel)
- [73: How do you store uploads in an S3 bucket?](#73-how-do-you-store-uploads-in-an-s3-bucket)
- [74: How do image sizes work for uploads?](#74-how-do-image-sizes-work-for-uploads)
- [75: How do you use the generated types in a frontend?](#75-how-do-you-use-the-generated-types-in-a-frontend)
- [76: How does the migration workflow work?](#76-how-does-the-migration-workflow-work)
- [77: Why is push mode risky in production?](#77-why-is-push-mode-risky-in-production)
- [78: How do you seed data in Payload?](#78-how-do-you-seed-data-in-payload)
- [79: How do you run Payload code outside Next.js?](#79-how-do-you-run-payload-code-outside-nextjs)
- [80: How do plugins work?](#80-how-do-plugins-work)
- [81: Name some official Payload plugins.](#81-name-some-official-payload-plugins)
- [82: How do you customize one field in the admin panel without replacing the whole form?](#82-how-do-you-customize-one-field-in-the-admin-panel-without-replacing-the-whole-form)
- [83: What is the job queue for?](#83-what-is-the-job-queue-for)
- [84: How do you define a job task?](#84-how-do-you-define-a-job-task)
- [85: How do you queue a job from a hook?](#85-how-do-you-queue-a-job-from-a-hook)
- [86: How do you run queued jobs on a dedicated server?](#86-how-do-you-run-queued-jobs-on-a-dedicated-server)
- [87: How do you run jobs on a serverless host?](#87-how-do-you-run-jobs-on-a-serverless-host)
- [88: What happens when a job fails?](#88-what-happens-when-a-job-fails)
- [89: What are workflows in the job queue?](#89-what-are-workflows-in-the-job-queue)
- [90: How do you authenticate with an API key?](#90-how-do-you-authenticate-with-an-api-key)
- [91: How do you control login sessions and failed logins?](#91-how-do-you-control-login-sessions-and-failed-logins)
- [92: How do you add roles to users?](#92-how-do-you-add-roles-to-users)
- [93: How do password reset and email verification work?](#93-how-do-password-reset-and-email-verification-work)
- [94: How do you send email from Payload?](#94-how-do-you-send-email-from-payload)
- [95: What are the cors and csrf options for?](#95-what-are-the-cors-and-csrf-options-for)
- [96: How do you choose the rich text features?](#96-how-do-you-choose-the-rich-text-features)
- [97: How do you add a block type to a blocks field?](#97-how-do-you-add-a-block-type-to-a-blocks-field)
- [98: How do you cache Payload data in Next.js?](#98-how-do-you-cache-payload-data-in-nextjs)
- [99: How do you avoid loading too much related data?](#99-how-do-you-avoid-loading-too-much-related-data)
- [100: How do you get only the ID of a related document?](#100-how-do-you-get-only-the-id-of-a-related-document)

### Advanced Questions (101-150)

- [101: How do the Local API and the REST API differ internally?](#101-how-do-the-local-api-and-the-rest-api-differ-internally)
- [102: How do the SQL adapters use Drizzle?](#102-how-do-the-sql-adapters-use-drizzle)
- [103: How does Payload handle transactions across hooks?](#103-how-does-payload-handle-transactions-across-hooks)
- [104: How do you scale a Payload app across several servers?](#104-how-do-you-scale-a-payload-app-across-several-servers)
- [105: How does the admin panel run under the App Router?](#105-how-does-the-admin-panel-run-under-the-app-router)
- [106: What is the importMap and why does it need regenerating?](#106-what-is-the-importmap-and-why-does-it-need-regenerating)
- [107: What are the trade-offs of putting the CMS in the same Next.js app as the frontend?](#107-what-are-the-trade-offs-of-putting-the-cms-in-the-same-nextjs-app-as-the-frontend)
- [108: How do you avoid N+1 queries in custom hooks?](#108-how-do-you-avoid-n1-queries-in-custom-hooks)
- [109: How would you model a multi-tenant site?](#109-how-would-you-model-a-multi-tenant-site)
- [110: How would you run zero-downtime schema changes?](#110-how-would-you-run-zero-downtime-schema-changes)
- [111: How do you investigate a slow admin list view?](#111-how-do-you-investigate-a-slow-admin-list-view)
- [112: When should you add an index to a field?](#112-when-should-you-add-an-index-to-a-field)
- [113: How do you cache public pages safely?](#113-how-do-you-cache-public-pages-safely)
- [114: What are the risks of overrideAccess set to true?](#114-what-are-the-risks-of-overrideaccess-set-to-true)
- [115: How do you write access functions that stay fast?](#115-how-do-you-write-access-functions-that-stay-fast)
- [116: How does Payload store passwords and sessions?](#116-how-does-payload-store-passwords-and-sessions)
- [117: How do you defend the login endpoint from brute force attacks?](#117-how-do-you-defend-the-login-endpoint-from-brute-force-attacks)
- [118: How do you test access control and hooks?](#118-how-do-you-test-access-control-and-hooks)
- [119: How do you keep test data separate from development data?](#119-how-do-you-keep-test-data-separate-from-development-data)
- [120: How do you write a custom endpoint that accepts file uploads?](#120-how-do-you-write-a-custom-endpoint-that-accepts-file-uploads)
- [121: When would you pick Payload over a hosted headless CMS?](#121-when-would-you-pick-payload-over-a-hosted-headless-cms)
- [122: How do you handle a draft workflow with review and publish steps?](#122-how-do-you-handle-a-draft-workflow-with-review-and-publish-steps)
- [123: How do scheduled publishing and locales interact?](#123-how-do-scheduled-publishing-and-locales-interact)
- [124: How do you turn rich text into output for a frontend?](#124-how-do-you-turn-rich-text-into-output-for-a-frontend)
- [125: What changed from Payload 2 to Payload 3?](#125-what-changed-from-payload-2-to-payload-3)
- [126: How would you design a content pipeline for a news site with editors, reviewers and scheduled releases?](#126-how-would-you-design-a-content-pipeline-for-a-news-site-with-editors-reviewers-and-scheduled-releases)
- [127: Why must job handlers be idempotent?](#127-why-must-job-handlers-be-idempotent)
- [128: How would you sync content to an external search index?](#128-how-would-you-sync-content-to-an-external-search-index)
- [129: How do you prevent two editors from overwriting each other?](#129-how-do-you-prevent-two-editors-from-overwriting-each-other)
- [130: How would you encrypt one field at rest?](#130-how-would-you-encrypt-one-field-at-rest)
- [131: How do you give a headless frontend read-only access to content?](#131-how-do-you-give-a-headless-frontend-read-only-access-to-content)
- [132: How would you rate limit custom endpoints?](#132-how-would-you-rate-limit-custom-endpoints)
- [133: What are the risks of GraphQL in production?](#133-what-are-the-risks-of-graphql-in-production)
- [134: How do you keep the admin safe from unsafe rich text?](#134-how-do-you-keep-the-admin-safe-from-unsafe-rich-text)
- [135: How would you build an audit log?](#135-how-would-you-build-an-audit-log)
- [136: How do you back up a Payload site?](#136-how-do-you-back-up-a-payload-site)
- [137: How would you implement soft delete?](#137-how-would-you-implement-soft-delete)
- [138: A scheduled job creates duplicate documents. How do you debug it?](#138-a-scheduled-job-creates-duplicate-documents-how-do-you-debug-it)
- [139: The admin panel is slow with 500,000 documents. What do you change?](#139-the-admin-panel-is-slow-with-500000-documents-what-do-you-change)
- [140: A hook updates the same document it runs on and causes a loop. How do you fix it?](#140-a-hook-updates-the-same-document-it-runs-on-and-causes-a-loop-how-do-you-fix-it)
- [141: What is req.context and when should you use it?](#141-what-is-reqcontext-and-when-should-you-use-it)
- [142: How do you deploy Payload on Vercel with Postgres?](#142-how-do-you-deploy-payload-on-vercel-with-postgres)
- [143: How do you handle a long import of thousands of records?](#143-how-do-you-handle-a-long-import-of-thousands-of-records)
- [144: How do you keep the schema and types in sync in CI?](#144-how-do-you-keep-the-schema-and-types-in-sync-in-ci)
- [145: The REST API and the Local API return different data for the same query. Why?](#145-the-rest-api-and-the-local-api-return-different-data-for-the-same-query-why)
- [146: How does Payload store dates and time zones?](#146-how-does-payload-store-dates-and-time-zones)
- [147: When should you use a global instead of a collection?](#147-when-should-you-use-a-global-instead-of-a-collection)
- [148: How do you handle responsive images and focal points?](#148-how-do-you-handle-responsive-images-and-focal-points)
- [149: How does building on Payload compare with a custom admin on top of Prisma?](#149-how-does-building-on-payload-compare-with-a-custom-admin-on-top-of-prisma)
- [150: What do you check before upgrading a Payload 3.x minor version?](#150-what-do-you-check-before-upgrading-a-payload-3x-minor-version)

---

# Easy Questions (1-50)

## 1: What is Payload CMS?

Payload is an open-source headless CMS and application framework written in TypeScript. You describe your data in a config file, and Payload gives you a database layer, an admin panel, REST and GraphQL APIs, authentication, access control and file uploads. In Payload 3.x it runs directly inside a Next.js app, so your frontend and your CMS can share one codebase and one deployment.

## 2: How is Payload different from a traditional CMS like WordPress?

WordPress ships with its own theme system and PHP runtime, and content is usually rendered by the same site. Payload is headless: it stores and serves data, and you build the frontend yourself with React or any other tool. Because the config is plain TypeScript, your data model is versioned in Git and type-checked like the rest of your code.

## 3: What does it mean that Payload is Next.js native?

In Payload 3, the admin panel and the API are mounted as routes inside your Next.js app. You install Payload into an existing `app` directory instead of running a separate Express server. Server Components can call Payload directly, so you do not need to make an HTTP request to your own CMS to read data.

## 4: What is a collection in Payload?

A collection is a group of documents that share the same shape, such as posts, users or products. Each collection has a `slug`, which becomes its API path and database table name, and a list of `fields`. Think of a collection as a table plus its admin screens and API routes, all generated from one config object.

## 5: What is a global in Payload?

A global is a single document with no list of entries, used for site-wide settings such as a header menu, a footer or the site title. You read it with `findGlobal` and save it with `updateGlobal` in the Local API, or with the `/api/globals/<slug>` REST route.

## 6: How do you define a collection?

You create a `CollectionConfig` object and add it to the `collections` array in `buildConfig`. Here is a small example.

```ts
// src/collections/Posts.ts
import type { CollectionConfig } from "payload";

export const Posts: CollectionConfig = {
  slug: "posts",
  admin: {
    useAsTitle: "title",
  },
  fields: [
    { name: "title", type: "text", required: true },
    { name: "slug", type: "text", required: true, unique: true },
    { name: "body", type: "richText" },
  ],
};
```

## 7: What is a field in Payload?

A field is one property of a document. Each field has a `name` and a `type`, plus options such as `required`, `unique`, `defaultValue` and `index`. The admin panel builds an input for each field based on its type, and the database column or document property is created from the same definition.

## 8: Which field types are used most often?

The common types are `text`, `textarea`, `email`, `number`, `checkbox`, `date`, `select`, `radio`, `relationship`, `upload`, `array`, `blocks`, `group`, `richText` and `json`. Layout types such as `row`, `tabs` and `collapsible` group fields on the screen without adding a level of nesting in the data. Most projects use a mix of text, relationship and blocks fields.

## 9: What does buildConfig do?

`buildConfig` takes the whole config object and returns a validated, normalized config that Payload uses at runtime. It is where you list collections and globals, pick a database adapter, set the rich text editor, configure uploads and the secret, and add plugins. It is usually the default export of a file called `payload.config.ts`.

```ts
// src/payload.config.ts
import { buildConfig } from "payload";
import { postgresAdapter } from "@payloadcms/db-postgres";
import { lexicalEditor } from "@payloadcms/richtext-lexical";
import { Posts } from "./collections/Posts";
import { Users } from "./collections/Users";

export default buildConfig({
  secret: process.env.PAYLOAD_SECRET ?? "",
  admin: { user: Users.slug },
  editor: lexicalEditor(),
  collections: [Users, Posts],
  db: postgresAdapter({
    pool: { connectionString: process.env.DATABASE_URI ?? "" },
  }),
});
```

## 10: Why does Payload use a path alias like @payload-config?

Payload's own tools and the Next.js integration need a stable way to load your config from any file. The `create-payload-app` template adds a `@payload-config` path alias in `tsconfig.json` that points to `src/payload.config.ts`. You then import the config as `import config from '@payload-config'` in server code.

## 11: What does the admin panel give you without extra code?

The admin panel is generated from your collections and globals. You get list views with search and filters, create and edit forms for every field, a relationship picker, upload previews, document history when versions are on, and a login screen for users with an auth collection. You can replace parts of it with custom React components later.

## 12: Which databases does Payload support?

Payload 3 ships official database adapters for Postgres (`@payloadcms/db-postgres`), MongoDB (`@payloadcms/db-mongodb`) and SQLite (`@payloadcms/db-sqlite`). The SQL adapters use Drizzle under the hood. You pick one adapter in `buildConfig` under the `db` key, and the rest of your config stays the same.

## 13: How do you start a new Payload project?

Run `npx create-payload-app@latest` and choose a template, a database and whether you want the Next.js app. The generator creates a Next.js project with `src/payload.config.ts`, the admin route group and a starter `users` collection. You then start the dev server with the `dev` script the template provides, which runs `payload dev` under the hood.

## 14: What does withPayload do in next.config?

`withPayload` is a wrapper from `@payloadcms/next` that adds the Webpack and Next.js settings Payload needs. You wrap your Next config with it, for example `export default withPayload(nextConfig)`. Without it, the admin panel's build and some server packages may not load correctly.

## 15: What is the secret option in the config?

The `secret` option is a random string that Payload uses to sign auth tokens and related data. You set it from an environment variable, such as `PAYLOAD_SECRET`. If the secret changes, existing logins stop working, so keep it stable and store it in a secrets manager in production.

## 16: What is an auth collection?

An auth collection is a normal collection with `auth: true` added to its config. Payload then adds fields for email and password, handles hashed passwords, issues login tokens, and creates login, logout, me and password reset routes. Most projects use a collection called `users` and point the admin panel at it with `admin: { user: 'users' }`.

```ts
// src/collections/Users.ts
import type { CollectionConfig } from "payload";

export const Users: CollectionConfig = {
  slug: "users",
  auth: true,
  admin: {
    useAsTitle: "email",
  },
  fields: [],
};
```

## 17: What does timestamps add to a collection?

By default, every collection gets `createdAt` and `updatedAt` fields that Payload sets automatically. You can use them in sorts and filters, for example `sort: '-createdAt'` in a `find` call. You can turn them off per collection with `timestamps: false` if a collection does not need them.

## 18: How do you make a field required and unique?

Set `required: true` and `unique: true` on the field definition. `required` is checked during validation on create and update. `unique` creates a constraint in the database, so two documents cannot share the same value, which is safer than a check in code alone.

## 19: What is a relationship field?

A `relationship` field links a document to one or more documents in another collection. You set `relationTo` to the target slug, and optionally `hasMany: true` for multiple links. Payload stores only the ID in the document, and `depth` decides how much of the related document is returned.

```ts
{ name: 'author', type: 'relationship', relationTo: 'users' }
```

## 20: What is an upload collection?

An upload collection is a collection with an `upload` option, which lets documents store files such as images or PDFs. Payload saves the file, records its MIME type, size and URL, and can generate resized copies when you set image sizes. You then reference an upload collection from other collections with an `upload` field.

## 21: What is the difference between a select field and a radio field?

Both let an editor choose one value from a fixed list. A `select` field shows a dropdown and can allow multiple values with `hasMany: true`. A `radio` field shows all options as buttons, which works better when there are only a few choices and the user should see them all at once.

## 22: How do you read documents with the Local API?

Use `getPayload` to get a Payload instance, then call `find` with the collection slug. The Local API runs in the same process as your app, so it does not make an HTTP request.

```ts
import { getPayload } from "payload";
import config from "@payload-config";

const payload = await getPayload({ config });

const { docs } = await payload.find({
  collection: "posts",
  limit: 10,
});
```

## 23: What REST routes does Payload create for a collection?

For a collection with the slug `posts`, Payload creates `GET /api/posts` for a list, `GET /api/posts/:id` for one document, `POST /api/posts` to create, `PATCH /api/posts/:id` to update, and `DELETE /api/posts/:id` to delete. Globals use `/api/globals/:slug`. The list route accepts query parameters such as `where`, `limit`, `sort` and `depth`.

## 24: How do you get GraphQL in Payload?

GraphQL is included in the default setup and is served at `/api/graphql`. Payload builds the schema from your collections, globals and fields, so you do not write resolvers for basic reads and writes. If a project does not need GraphQL, you can turn it off in the config, which keeps the public API surface smaller.

## 25: What does payload generate:types do?

The `generate:types` command reads your config and writes a TypeScript file, usually `src/payload-types.ts`, that contains an interface for each collection and global. You import those types into your frontend code, so fetched data is typed without writing the interfaces by hand. Run it again after you change fields.

```bash
npx payload generate:types
```

## 26: How do you fetch one document by ID with the Local API?

Use `payload.findByID` with the collection slug and the document ID. It returns the document directly and throws an error when the ID does not exist.

```ts
const post = await payload.findByID({
  collection: "posts",
  id: "6650f1c2a1b2c3d4e5f60718",
});
```

## 27: What does the depth option do?

`depth` controls how many levels of relationship and upload fields Payload fills in with full documents. A depth of `0` returns only IDs, a depth of `1` returns the directly linked documents, and deeper values follow links further. A higher depth costs more database queries, so keep it as low as the page needs.

## 28: How do you sort and paginate results?

Pass `sort` with a field name, and add a leading minus sign for descending order, such as `sort: '-createdAt'`. Use `limit` for the page size and `page` for the page number. The result includes `totalDocs`, `totalPages`, `page`, `hasNextPage` and `hasPrevPage`, which you need for a pager.

## 29: How do you filter documents with a where clause?

A `where` object maps a field name to an operator and a value. Common operators are `equals`, `not_equals`, `greater_than`, `less_than`, `like`, `contains` and `in`, and `exists` checks whether a value is set. You combine conditions with `and` and `or` arrays.

```ts
const { docs } = await payload.find({
  collection: "posts",
  where: {
    and: [
      { status: { equals: "published" } },
      { title: { contains: "payload" } },
    ],
  },
});
```

## 30: How do you create a document with the Local API?

Call `payload.create` with the collection slug and a `data` object. Payload runs validation, hooks and access checks, and then saves the document and returns it.

```ts
const post = await payload.create({
  collection: "posts",
  data: {
    title: "Hello world",
    slug: "hello-world",
  },
});
```

## 31: How do you update one document and many documents?

Use `payload.update` with an `id` to change one document. To change many at once, pass a `where` clause instead of an `id`, and Payload updates every match. Bulk updates still run hooks for each document, so they can be slow on large collections.

```ts
await payload.update({
  collection: "posts",
  id: postId,
  data: { status: "published" },
});

await payload.update({
  collection: "posts",
  where: { status: { equals: "draft" } },
  data: { status: "archived" },
});
```

## 32: How do you delete documents?

Use `payload.delete` with an `id` for one document or a `where` clause for several. Deletes run access checks and hooks, and the `beforeDelete` and `afterDelete` hooks give you a place to clean up related data.

## 33: How do you read and update a global?

Use `payload.findGlobal` with the global's slug, and `payload.updateGlobal` to save changes. The Local API returns the whole document, so the code can read a single field without knowing the database layout.

```ts
const header = await payload.findGlobal({ slug: "header" });

await payload.updateGlobal({
  slug: "header",
  data: { siteName: "My Site" },
});
```

## 34: How do you log in a user through the REST API?

Send a `POST` request to `/api/<auth-collection>/login` with an `email` and `password` in a JSON body, for example `/api/users/login`. On success Payload returns a `token` and sets an HTTP-only cookie. Later requests can send the token in an `Authorization` header with the `JWT` prefix or rely on the cookie.

## 35: What is the difference between a layout field and a data field?

Layout fields such as `row`, `tabs` and `collapsible` only change how fields look in the admin panel. A `group` field, by contrast, is a data field that nests its children under one key in the document. Choosing between them changes the shape of the stored data, so make that choice early.

## 36: What is an array field?

An `array` field holds a list of repeated sub-documents, each with the same fields. Each row gets its own ID, which makes it easy to reorder or link to a specific item. Use arrays for things like a list of team members or FAQ entries, where each item has a few fields.

## 37: What is a blocks field?

A `blocks` field holds a list of layout blocks, and each block has its own `slug` and its own fields. Editors add blocks in any order, which is useful for page builders with hero, text and image sections. Your frontend checks each block's `blockType` and renders the matching component.

## 38: Which rich text editor does Payload 3 use?

Payload 3 uses the Lexical editor, installed with `@payloadcms/richtext-lexical`. You turn it on by passing `lexicalEditor()` as the `editor` option in `buildConfig`. Older Slate-based editors are legacy and were removed from the default setup.

## 39: What is the hasMany option on a select field?

`hasMany: true` lets an editor pick several values from the list instead of only one. The stored value becomes an array. Use it for tags or categories where a document can belong to more than one option.

## 40: How do you set a default value for a field?

Set `defaultValue` on the field. It can be a plain value or a function that returns one. The default is applied when a new document is created and the field is empty.

```ts
{ name: 'status', type: 'select', options: ['draft', 'published'], defaultValue: 'draft' }
```

## 41: What does admin.useAsTitle do?

`useAsTitle` names the field that the admin panel shows as the label for a document in lists, relation pickers and the browser tab. Without it, the admin panel falls back to the ID, which is hard to read. Set it to a clear field like `title` or `email`.

## 42: What does admin.defaultColumns do?

`defaultColumns` is an array of field names that the list view shows by default. It keeps the table short and readable. Editors can still change the columns in the UI, but the default is what they see first.

## 43: How do you let anonymous visitors read published posts?

Add an `access` object to the collection with a `read` function. Return `true` for everyone, or return a `where` clause that limits which documents are visible. The example below lets logged-in users see everything and everyone else see only published posts.

```ts
access: {
  read: ({ req: { user } }) => {
    if (user) return true
    return { status: { equals: 'published' } }
  },
},
```

## 44: What arguments do access functions receive?

Access functions receive an object whose `req` property holds the current user, the request and the Payload instance. Return `true` or `false` for a simple yes or no, or return a `where` clause to filter which rows the caller can see. Access checks that only need the user should stay cheap, because they run on every query.

## 45: What are the four basic access operations?

Collections support `create`, `read`, `update` and `delete` access functions. Each one runs before its operation, and each can return a boolean or a `where` query. If you leave an operation out, Payload allows it, so set the ones your app needs explicitly.

## 46: How do you turn on drafts for a collection?

Add `versions: { drafts: true }` to the collection config. Editors can then save drafts without changing the published version. The Local API and REST API can read drafts when you pass `draft: true`.

```ts
export const Posts: CollectionConfig = {
  slug: "posts",
  versions: {
    drafts: true,
  },
  fields: [{ name: "title", type: "text" }],
};
```

## 47: What is a hook in Payload?

A hook is a function that runs at a fixed point in a document's life, such as before it is validated, after it is saved or before it is deleted. Hooks let you set computed values, call other services and enforce rules. You can add hooks at the collection level, at the field level, or in the config.

## 48: Which collection hooks run around a write?

The write hooks are `beforeOperation`, `beforeValidate`, `beforeChange` and `afterChange`, and `beforeDelete` and `afterDelete` cover deletes. Read hooks are `beforeRead` and `afterRead`. Each hook receives an object with `data` or `doc`, `req` and `operation`, and it should return the data or document.

## 49: What does the dev script do in a Payload project?

The dev script runs `payload dev`, which starts the Next.js development server with the admin panel. It also creates the database tables when you use a push-style setup in development. In production you do not use `payload dev`, you run a normal Next.js build and start.

## 50: Where does Payload store uploaded files by default?

When you use an upload collection without a cloud adapter, Payload saves files in a local folder. You set this folder with `upload: { staticDir: 'media' }` in the collection config. Local storage is fine for development, but production apps usually use a storage plugin such as `@payloadcms/storage-s3` so files survive redeploys.

# Moderate Questions (51-100)

## 51: How do you restrict access to a single field?

Put an `access` object on the field itself. Field-level `read`, `create` and `update` functions run for that field only, so you can hide a value like internal notes from the public while the rest of the document stays visible. If a field-level read returns false, the field is left out of the response.

```ts
{
  name: 'internalNotes',
  type: 'textarea',
  access: {
    read: ({ req: { user } }) => Boolean(user),
    update: ({ req: { user } }) => Boolean(user),
  },
}
```

## 52: How do you write row-level access that depends on the user?

Return a `where` clause from the access function. For example, an author can edit only the posts they wrote. Payload adds the clause to the query, so update and delete operations also stop at rows the user does not own. This is better than fetching a document and checking it in code, because the database does the filtering.

```ts
access: {
  update: ({ req: { user } }) => {
    if (!user) return false
    if (user.roles?.includes('admin')) return true
    return { author: { equals: user.id } }
  },
},
```

## 53: What does overrideAccess do in the Local API?

`overrideAccess` controls whether access functions run for a Local API call. Payload treats the Local API as trusted server code, so the default is `true` and access checks are skipped. If you pass the logged-in user and set `overrideAccess: false`, the same access rules apply as they would for a REST request.

## 54: How do you run a Local API call as a specific user?

Pass `user` and `overrideAccess: false` to the call. Payload then evaluates the access functions with that user, which is the right approach inside a custom endpoint or a server action that acts on behalf of a visitor.

```ts
const posts = await payload.find({
  collection: "posts",
  user,
  overrideAccess: false,
});
```

## 55: Why should hooks pass req to nested Local API calls?

When a hook calls `payload.create` or `payload.update`, passing the `req` from the hook keeps the nested call inside the same transaction. If the outer save fails, the nested write rolls back too. Creating a new request object loses that link, so a partial write can stay in the database.

## 56: How do you generate a slug automatically from a title?

Use a `beforeValidate` hook on the field or on the collection. The hook runs before validation, so a generated value passes the `required` check. Only fill the slug when it is empty, so editors can still set a custom value.

```ts
{
  name: 'slug',
  type: 'text',
  required: true,
  unique: true,
  hooks: {
    beforeValidate: [
      ({ value, data }) => {
        if (value) return value
        return data?.title?.toLowerCase().trim().replace(/\s+/g, '-')
      },
    ],
  },
}
```

## 57: What is the difference between beforeChange and afterChange?

`beforeChange` runs after validation but before the database write, so you can change `data` and the new values get saved. `afterChange` runs after the write, with the saved `doc`, so it is the right place for side effects like sending an email or calling a webhook. Changing `doc` in `afterChange` does not change what is stored.

## 58: How do you refresh a Next.js page after content changes?

Call `revalidatePath` or `revalidateTag` from `next/cache` inside an `afterChange` hook. The next request then rebuilds the cached page with fresh data. Use `revalidatePath` for a specific URL and tags when many pages share the same data.

```ts
import { revalidatePath } from 'next/cache'

hooks: {
  afterChange: [
    ({ doc }) => {
      revalidatePath(`/posts/${doc.slug}`)
      return doc
    },
  ],
},
```

## 59: How do you add a custom REST endpoint to a collection?

Add an `endpoints` array to the collection config. Each entry has a `path`, a `method` such as `get` or `post`, and a `handler` that receives the Payload request and returns a `Response`. The endpoint is served under the collection's route, for example `/api/posts/stats`.

```ts
endpoints: [
  {
    path: '/stats',
    method: 'get',
    handler: async (req) => {
      if (!req.user) {
        return Response.json({ message: 'Unauthorized' }, { status: 401 })
      }
      const { totalDocs } = await req.payload.count({
        collection: 'posts',
        req,
      })
      return Response.json({ totalDocs })
    },
  },
],
```

## 60: How do you protect a custom endpoint?

Check `req.user` inside the handler and return a `401` response when it is empty. For role checks, read the roles from `req.user` and return `403` when the role is missing. Custom endpoints do not get access control from the collection automatically, so you must add the check yourself.

## 61: How do you turn on autosave and scheduled publishing?

Set `drafts` to an object in the `versions` option. Use `autosave: true` to save drafts while the editor types, and `schedulePublish: true` to let editors set a future publish date. Both features depend on the drafts setting being on.

```ts
versions: {
  drafts: {
    autosave: true,
    schedulePublish: true,
  },
},
```

## 62: How do you read draft versions in the Local API?

Pass `draft: true` to `find`, `findByID` or `findGlobal`. Payload then returns the latest draft instead of the published version. Use this on a preview route so editors can see changes before they go live.

## 63: What does maxPerDoc do?

`maxPerDoc` sets how many saved versions Payload keeps for each document. Older versions are removed once the limit is reached. Set a limit on large collections, because every saved version takes database space.

## 64: How do you turn on localization?

Add a `localization` object to `buildConfig` with the list of `locales` and a `defaultLocale`. Mark fields that should differ per language with `localized: true`. The other fields are shared by all locales.

```ts
localization: {
  locales: ['en', 'de'],
  defaultLocale: 'en',
  fallback: true,
},
```

## 65: How do you read content in a specific locale?

Pass a `locale` option to the Local API call, for example `locale: 'de'`. Payload returns the localized values for that locale. With `fallback: true`, missing values fall back to the default locale instead of coming back empty.

## 66: How does live preview work?

Add `admin.livePreview` to a collection with a `url` function. The admin panel loads your frontend page in a side pane and sends the edited draft to it, so editors see changes as they type. Your frontend needs a route that reads drafts and renders them, which is usually protected by draft mode in Next.js.

## 67: How do you preview drafts in a Next.js page?

Turn on draft mode with `draftMode()` from `next/headers` in a preview route, then in your page check `draftMode().isEnabled` and fetch with `draft: true` when it is set. This keeps the cached published page separate from the preview page.

## 68: What is a join field?

A `join` field shows documents that point back at the current document through a relationship field. You do not store the list. For example, a `category` page can show all posts whose `category` field links to it. Join fields are read-only and are filled in when you request the document.

## 69: How do you link to documents in more than one collection?

Set `relationTo` to an array of slugs on a relationship field, such as `['posts', 'pages']`. The value is then stored with the target collection name, so your frontend must check the `relationTo` value before rendering the link.

## 70: How do you return only some fields from a query?

Pass a `select` option to `find` or `findByID`, listing the fields you need. Payload then leaves the other fields out of the response and the database query. This keeps responses small on list pages.

```ts
const { docs } = await payload.find({
  collection: "posts",
  select: { title: true, slug: true },
});
```

## 71: How do you run custom validation on a field?

Add a `validate` function to the field. It receives the value and returns `true` when the value is valid, or a string with the error message when it is not. Validation runs on create and update through the admin panel, the REST API and the Local API.

```ts
{
  name: 'slug',
  type: 'text',
  validate: (value) => {
    if (!value) return 'Slug is required'
    if (!/^[a-z0-9-]+$/.test(value)) return 'Use lowercase letters, numbers and dashes'
    return true
  },
}
```

## 72: How do you add a custom React component to the admin panel?

Add the component to `admin.components` on the collection or field, using a file path string that starts with an alias such as `@/components/...`. Run `payload generate:importmap` after you add or change components, so Payload can find them. The importMap file maps those paths to the modules the admin panel loads.

## 73: How do you store uploads in an S3 bucket?

Install `@payloadcms/storage-s3` and add its plugin to the `plugins` array with the bucket and region options. The plugin uploads each file to S3 and changes the stored URL, so the local folder is not used for new files. Existing files need a separate migration step.

## 74: How do image sizes work for uploads?

Set `imageSizes` on the upload config with a name, width and height for each size you want. Payload uses the `sharp` package to create resized copies when an image is saved. The frontend then reads the size it needs from the document's `sizes` object.

```ts
upload: {
  staticDir: 'media',
  imageSizes: [
    { name: 'thumbnail', width: 400, height: 300, position: 'centre' },
    { name: 'card', width: 768, height: 512, position: 'centre' },
  ],
},
```

## 75: How do you use the generated types in a frontend?

Run `generate:types` and import the interfaces from the generated file, for example `import type { Post } from '@/payload-types'`. Your fetch functions can then return those types, so a missing or renamed field shows as a compile error after you regenerate the file.

## 76: How does the migration workflow work?

In Postgres projects, you create a migration file with `payload migrate:create`, which compares your config with the database and writes the SQL or Drizzle steps. You run pending migrations with `payload migrate`, and check them with `payload migrate:status`. Commit the migration files to Git so every environment applies the same changes.

## 77: Why is push mode risky in production?

Push mode changes the database schema directly from the current config, without a migration file. That is convenient in development, but it can drop columns or tables without a review step. Production should always use committed migrations, so the change is visible and can be rolled back or rehearsed first.

## 78: How do you seed data in Payload?

Add an `onInit` function to `buildConfig`, which runs once when Payload starts, and create the seed documents there after checking whether they exist. You can also write a standalone script that calls `getPayload` and creates the records. Keep seed logic idempotent, so running it twice does not duplicate data.

## 79: How do you run Payload code outside Next.js?

Import `getPayload` and your config in a script, then call `getPayload({ config })`. Run the script with a TypeScript runner that understands the `@payload-config` path alias, such as `tsx` with a `tsconfig` that defines the paths. The script then uses the same collections and database as the app.

## 80: How do plugins work?

A plugin is a function that takes the config and returns a changed config. You add plugins to the `plugins` array in `buildConfig`, and each one can add collections, fields, hooks or endpoints. Plugins run in order, so a later plugin can see changes made by an earlier one.

## 81: Name some official Payload plugins.

Payload maintains plugins for SEO fields (`@payloadcms/plugin-seo`), form building (`@payloadcms/plugin-form-builder`), search indexing (`@payloadcms/plugin-search`), multi-tenant setups (`@payloadcms/plugin-multi-tenant`) and cloud storage such as S3 (`@payloadcms/storage-s3`). Check the Payload docs for the current list, because new plugins appear with each release.

## 82: How do you customize one field in the admin panel without replacing the whole form?

Use `admin.components.Field` on that field and point it at a custom component. The component receives the field's value and a setter, and it renders its own input. Other fields keep the default inputs, so the change stays small.

## 83: What is the job queue for?

The job queue runs work outside the request that started it, such as sending emails, calling slow APIs, generating reports or processing uploads. A hook can queue a job and return quickly, and the job runs later in a worker. This keeps editors from waiting on slow tasks.

## 84: How do you define a job task?

Add a `jobs` option to `buildConfig` with a `tasks` array. Each task has a `slug`, an `inputSchema` that describes the input fields, and a `handler` function that does the work and returns an `output` object.

```ts
jobs: {
  tasks: [
    {
      slug: 'sendWelcomeEmail',
      inputSchema: [{ name: 'userId', type: 'text', required: true }],
      handler: async ({ input, req }) => {
        const user = await req.payload.findByID({
          collection: 'users',
          id: input.userId,
        })
        // send the email here
        return { output: { sentTo: user.email } }
      },
    },
  ],
},
```

## 85: How do you queue a job from a hook?

Call `req.payload.jobs.queue` with the task slug and an `input` object. Pass the `req` so the job is tied to the same request context. The job record is saved in the database, and a worker picks it up later.

```ts
afterChange: [
  async ({ doc, req }) => {
    await req.payload.jobs.queue({
      task: 'sendWelcomeEmail',
      input: { userId: doc.id },
    })
    return doc
  },
],
```

## 86: How do you run queued jobs on a dedicated server?

You can run a worker with `payload.jobs.run` in a script, or with the `jobs:run` CLI command from a process manager. You can also set `autoRun` in the `jobs` config, which runs a cron-style loop inside the server. Pick one approach per queue, so two workers do not process the same job list at the same time.

## 87: How do you run jobs on a serverless host?

Serverless functions cannot keep a loop running, so use the HTTP route that Payload provides, such as `/api/payload-jobs/run`, and call it from a scheduled job like a Vercel cron or an external scheduler. Do not combine that route with `autoRun` on the same queue, because the two can pick up the same job.

## 88: What happens when a job fails?

Payload records the error on the job and retries it when the task allows retries. A job that keeps failing is marked as failed and stays in the `payload-jobs` collection, where you can inspect it. Your handler should be safe to run again, because a retry can run code that already partly succeeded.

## 89: What are workflows in the job queue?

A workflow groups several tasks that run in order, and Payload can resume a failed workflow from the step that failed instead of starting over. Use a workflow when a process has several steps that depend on each other, such as charging a card and then sending a receipt.

## 90: How do you authenticate with an API key?

Enable `useAPIKey: true` in the auth collection's config, then create a key for a user in the admin panel. Requests send the key in the `Authorization` header in the form `<collection-slug> API-Key <key>`, for example `users API-Key abc123`. The key acts as that user, so give the account only the access it needs.

## 91: How do you control login sessions and failed logins?

Set `tokenExpiration` in the auth config to control how long a login token lasts. Use `maxLoginAttempts` to limit wrong passwords and `lockTime` to set how long the account stays locked after too many failures. These settings are in the collection's `auth` options.

## 92: How do you add roles to users?

Add a `select` field with `hasMany: true` to the users collection, such as `roles` with values like `admin` and `editor`. Then write access functions that check `req.user.roles`. Keep role checks in one helper function, so the rule is the same across collections.

## 93: How do password reset and email verification work?

Turn on `verify` in the auth config to send a verification email on signup. Payload provides `forgotPassword` and `resetPassword` operations for the reset flow, and they can be called from the Local API or the REST routes. You need an email adapter configured before these emails can be sent.

## 94: How do you send email from Payload?

Configure an email adapter in `buildConfig`, using an adapter package such as `@payloadcms/email-nodemailer` for SMTP. Payload uses that adapter for verification and password reset emails, and you can call the same adapter from your own hooks and jobs to send custom messages.

## 95: What are the cors and csrf options for?

`cors` sets which browser origins may call your Payload API, which matters when the frontend runs on a different domain. `csrf` lists trusted origins for requests that change data with cookies. Set both to your real frontend and admin domains, and avoid a wildcard in production.

## 96: How do you choose the rich text features?

Pass a function to `lexicalEditor` that receives `defaultFeatures` and returns the list you want, adding or removing features such as links or headings. This controls what editors can insert, so it also controls what your frontend must be able to render.

```ts
editor: lexicalEditor({
  features: ({ defaultFeatures }) => [...defaultFeatures],
}),
```

## 97: How do you add a block type to a blocks field?

Add an entry to the `blocks` array with a `slug` and a `fields` list. Editors pick the block from a menu, and each block saves its own fields under a `blockType` value. Your frontend switches on `blockType` to pick the component to render.

```ts
{
  name: 'layout',
  type: 'blocks',
  blocks: [
    {
      slug: 'hero',
      fields: [
        { name: 'heading', type: 'text', required: true },
        { name: 'image', type: 'upload', relationTo: 'media' },
      ],
    },
  ],
}
```

## 98: How do you cache Payload data in Next.js?

Wrap fetch calls in `unstable_cache` from `next/cache` with a cache key and tags, and call `revalidateTag` from a hook when the content changes. The cache holds the result between requests, and the hook clears only the tags that changed. This avoids hitting the database on every page view.

## 99: How do you avoid loading too much related data?

Use a low `depth` for list pages, such as `depth: 0` or `1`, and a higher depth only on detail pages. Add `select` to return only the fields the page shows. Relationship fields fetched at depth 0 come back as IDs, which is often enough for list links.

## 100: How do you get only the ID of a related document?

Pass `depth: 0` to the call. Payload then returns the relationship field as the raw ID or as an object with `relationTo` and `value`, depending on the field. Fetch the related document separately only when the page needs its other fields.

# Advanced Questions (101-150)

## 101: How do the Local API and the REST API differ internally?

Both call the same operation functions, such as `find` and `create`, so hooks, validation and access checks behave the same way. The REST handler parses the HTTP request, reads the user from the cookie or token, and then calls the operation. The Local API skips the HTTP layer and takes the arguments directly, which is why it is faster and why `overrideAccess` defaults to `true` there.

## 102: How do the SQL adapters use Drizzle?

The Postgres and SQLite adapters generate Drizzle table definitions from your collection and field config. Payload uses Drizzle to build queries and to produce the migration SQL. Knowing this helps when you debug a slow query, because you can log the SQL and see the joins that the depth and relationship settings create.

## 103: How does Payload handle transactions across hooks?

Payload passes a transaction ID through `req`, so writes made inside one request share a database transaction. If a hook or a nested operation throws, the whole outer operation rolls back. You keep this guarantee only by passing `req` into every nested call, so a hook that creates its own request loses it.

## 104: How do you scale a Payload app across several servers?

Keep the app stateless. Store sessions and login state in the database instead of memory, use a shared Postgres or MongoDB server, and keep uploads in object storage. Run the job queue in one of the supported modes, and make sure only one worker handles each queue. Then you can add Next.js instances behind a load balancer.

## 105: How does the admin panel run under the App Router?

The admin panel lives in a route group, usually `app/(payload)`, with pages such as `admin/[[...segments]]`. The server side loads the config, builds the admin screens and passes them to client components as serializable props. Custom components that need browser state must be client components, marked with `'use client'`, while data loading can stay on the server.

## 106: What is the importMap and why does it need regenerating?

The importMap is a generated file that maps the string paths used in `admin.components` to real React components. The admin panel cannot discover components by scanning the file system at runtime, so Payload needs this map. Run `payload generate:importmap` after you add or rename a component, or the admin panel shows a missing component error.

## 107: What are the trade-offs of putting the CMS in the same Next.js app as the frontend?

The benefits are one deployment, one type system and direct Local API calls from Server Components. The costs are that a heavy admin bundle can share resources with public traffic, and that a CMS outage can take the site down with it. Some teams split the admin onto its own deployment or put a cache in front of the public pages to reduce that risk.

## 108: How do you avoid N+1 queries in custom hooks?

Do not call `findByID` inside a loop over many documents. Collect the IDs first, fetch them in one `find` with an `in` operator, and then map the results in memory. The same rule applies to access functions, which run on every row of a list, so keep them free of database calls where you can.

## 109: How would you model a multi-tenant site?

You can add a `tenant` relationship field to every tenant-owned collection and add access functions that filter by the user's tenant. The official multi-tenant plugin automates that pattern and adds a tenant switcher to the admin panel. Decide early whether tenants share a database with row filters or use separate databases, because switching later is expensive.

## 110: How would you run zero-downtime schema changes?

Use the expand and contract pattern. First add the new column as optional and deploy code that writes both the old and new fields. Backfill the data with a job, switch reads to the new field, and only then remove the old column in a later migration. Each step must work with the code that is running at that moment.

## 111: How do you investigate a slow admin list view?

Start with the database. Check the query Payload runs for the list, look for missing indexes on the sort and filter fields, and reduce the `defaultColumns` so fewer relationship fields load. Turn on `index: true` for fields used in filters, and avoid sorting on fields that are not indexed in a large collection.

## 112: When should you add an index to a field?

Add `index: true` to fields that are used often in `where` clauses or in `sort`, such as `slug`, `status` or `publishedAt`. Indexes speed up reads but slow down writes and take disk space, so skip fields that are rarely queried. Check the query plan with the database's own tools before and after you add one.

## 113: How do you cache public pages safely?

Use Next.js caching and revalidation for public pages, and set the tags so a content change only clears the pages it touches. Keep preview and draft routes uncached, because they must read the latest draft. Think about access too: a cached response must never contain data that only logged-in users should see.

## 114: What are the risks of overrideAccess set to true?

Any Local API call with `overrideAccess: true` skips your access rules, which is the intended behavior for trusted server code. The risk is a Server Action or a route that accepts user input and passes it to the Local API without checking who the user is. Always pass the real user with `overrideAccess: false` when the code acts for a visitor.

## 115: How do you write access functions that stay fast?

Return a boolean when the check only needs the user object, and return a `where` clause when the rule depends on the row. Avoid extra database reads inside access functions, and cache any lookup, such as a team membership list, in `req.context` for the rest of the request. Measure the cost on your largest collection.

## 116: How does Payload store passwords and sessions?

Payload stores a hash of each password, not the password itself, and it signs login tokens with the `secret`. Sessions are tracked so that logouts and password resets can invalidate older tokens. Rotate the secret only with a plan, because changing it logs everyone out.

## 117: How do you defend the login endpoint from brute force attacks?

Set `maxLoginAttempts` and `lockTime` in the auth config so repeated failures lock the account for a while. Put a rate limit in front of the login route at your proxy or CDN, which can also block many accounts being tried from one address. Log failed logins and watch for spikes.

## 118: How do you test access control and hooks?

Test the access functions as plain functions by passing a fake `req` object with a user, and assert on the boolean or the `where` clause they return. For hooks, use an integration test that calls the Local API against a separate test database. Running the real database catches problems that mocks hide, such as a missing transaction.

## 119: How do you keep test data separate from development data?

Give tests their own database URL, for example from a `DATABASE_URI_TEST` variable, and reset the database before each run. Use `getPayload` with that config in the test setup. Never point tests at the database a developer uses for the admin panel.

## 120: How do you write a custom endpoint that accepts file uploads?

Read the form data with `req.formData()` in the handler, then pass the file to `req.payload.create` on an upload collection. The Local API takes the file as a `file` object with its bytes, MIME type, name and size. The file is then stored like any other upload. Check the file type and size yourself before you pass it on, since the endpoint is a public entry point.

## 121: When would you pick Payload over a hosted headless CMS?

Pick Payload when you want the data model in code, you need custom access rules or workflows, you want to own the database, or you already run Next.js. A hosted CMS is faster to start and removes hosting work, but it limits custom logic and adds a vendor. The choice often comes down to who runs the infrastructure and who changes the schema.

## 122: How do you handle a draft workflow with review and publish steps?

Use drafts with a custom `status` field such as `draft`, `in_review` and `published`. Restrict who can move a document to `published` with a field-level or row-level access check. Notify reviewers from an `afterChange` hook or a job, and record each change through versions, so you can see who approved what.

## 123: How do scheduled publishing and locales interact?

Scheduled publishing works on the document version, and locales are stored inside the same document, so a publish date can apply to all locales at once. If each locale needs its own date, model the dates as localized fields and check them in a job. Test the rule with two locales before you rely on it for launches.

## 124: How do you turn rich text into output for a frontend?

Lexical stores the content as JSON, not HTML. Render it with the official Lexical renderer for React, or convert it to HTML or plain text in your own function. Do not insert the JSON as raw HTML. If you convert to HTML, sanitize the output, because an editor could paste unsafe markup into a custom block.

## 125: What changed from Payload 2 to Payload 3?

Payload 2 ran as a separate Express server and started with `payload.init` and a bundler setup. Payload 3 installs into a Next.js app, uses `getPayload` for the Local API and the `@payloadcms/next` package, and runs database operations through the adapters. Treat any `payload.init` example you find online as legacy, and check the upgrade guide before you move a project.

## 126: How would you design a content pipeline for a news site with editors, reviewers and scheduled releases?

Model each article as a collection with drafts and a `status` field. Limit publish rights to a reviewer role with access functions, and use `schedulePublish` for timed releases. A job checks for scheduled items and triggers cache revalidation after each publish. Versions give the audit trail, and a hook posts a notification to the review channel on each status change.

## 127: Why must job handlers be idempotent?

The queue guarantees that a job runs at least once, so a crash after the side effect but before the job is marked complete can cause a second run. A handler that sends an email or charges a card must check whether the action already happened, usually by storing a key such as an order ID or an idempotency key in the database. Without that check, retries create duplicate effects.

## 128: How would you sync content to an external search index?

Use an `afterChange` hook for create and update, and an `afterDelete` hook for removals, and have each hook queue a small job with the document ID. The job reads the latest version from Payload and writes it to the search service. Queuing keeps the editor's save fast and lets retries handle outages in the search service.

## 129: How do you prevent two editors from overwriting each other?

Payload's admin panel does not give you a conflict check for every custom save path, so add one where it matters. Send the `updatedAt` value the editor loaded along with the update, then compare it with the stored value in a custom endpoint or a hook. If the stored value is newer, reject the save and ask the editor to reload. This is optimistic locking, and it is cheap because it needs no extra table.

## 130: How would you encrypt one field at rest?

Encrypt the value in a `beforeChange` hook with a key from a secrets manager, and decrypt it in an `afterRead` hook for users who have access. Store the key outside the database and rotate it on a schedule. Remember that search, sorting and `where` filters will not work on encrypted values, so keep the field out of those features.

## 131: How do you give a headless frontend read-only access to content?

Create a separate `api-client` collection with `useAPIKey: true` and a role that only allows reads on published documents. The frontend sends that key in the `Authorization` header from the server, never from browser code. This keeps drafts and internal fields private while the frontend stays simple.

## 132: How would you rate limit custom endpoints?

Payload does not add rate limits to custom endpoints by default, so put a limit in front of them. Options include a proxy or CDN rule, a Next.js middleware that counts requests per IP address, or a shared store such as Redis that all instances use. A limit kept in memory on one server does not hold up once you run several servers.

## 133: What are the risks of GraphQL in production?

GraphQL lets a client ask for deep, expensive shapes in one request, so a single query can load many relationships. Limit query depth and complexity, keep `depth` settings sensible, and disable GraphQL on public routes you do not use. Also make sure access functions apply to every field the schema exposes.

## 134: How do you keep the admin safe from unsafe rich text?

Store rich text as Lexical JSON, which is a structured format rather than raw HTML, and restrict the features editors can use with the `lexicalEditor` features list. Render with a component that only outputs known node types. If you must output HTML, sanitize it with a library such as DOMPurify on the server.

## 135: How would you build an audit log?

Turn on versions with a reasonable `maxPerDoc`, so each change keeps a snapshot with its author. For a permanent log, add an `afterChange` and `afterDelete` hook that writes a row to a separate `audit-log` collection with the user, action and changed fields. Restrict that collection so editors cannot change or delete entries.

## 136: How do you back up a Payload site?

Back up the database with the provider's point-in-time recovery or a scheduled dump, and back up the uploads storage with object versioning or a replicated bucket. Keep the code and migrations in Git, because the config is part of the system. Test a restore on a staging database, since a backup you have not restored is not proven.

## 137: How would you implement soft delete?

Add a `deletedAt` date field and change delete requests into updates that set it. Then add a `where` clause to the read access function that hides rows where `deletedAt` is set, so the frontend and the admin list skip them. A job can permanently remove old soft-deleted rows, and a restore sets the field back to null.

## 138: A scheduled job creates duplicate documents. How do you debug it?

Check the `payload-jobs` collection for the job runs and see whether two workers picked up the same queue. Look at the cron configuration, since `autoRun` and a serverless HTTP trigger for the same queue will both fire. Then make the task idempotent with a unique key, so a second run cannot create a second document.

## 139: The admin panel is slow with 500,000 documents. What do you change?

Reduce the default columns and avoid relationship fields in list views. Add indexes on the fields used in filters and sorts, and set `useAsTitle` to a short, indexed field. Use pagination with a sensible limit, and consider archiving old documents into a separate collection so the main list stays small.

## 140: A hook updates the same document it runs on and causes a loop. How do you fix it?

Use `req.context` as a flag. Set a value such as `req.context.skipSync = true` before the nested update, and check it at the top of the hook so the second run returns early. Another option is to move the derived update into a job, which runs after the first save has finished.

## 141: What is req.context and when should you use it?

`req.context` is an object that lasts for one request and is shared by every hook and nested Local API call in that request. You can use it to cache a lookup, pass a flag between hooks or avoid loops. Its values do not persist after the request ends, so do not store anything there that must survive a restart.

## 142: How do you deploy Payload on Vercel with Postgres?

Use a Postgres provider with a connection pooler, because each serverless function can open its own connection and exhaust the database. Set the database URL and `PAYLOAD_SECRET` in project settings, run migrations as a separate deploy step, and trigger the jobs HTTP route with a cron. Check the function timeout for long migrations and bulk jobs.

## 143: How do you handle a long import of thousands of records?

Do not run the import inside one request. Split the file into batches, queue one job per batch with the job queue, and have each job create or update its records in a transaction. Track progress in a small import collection, so a failed batch can be retried without repeating the whole file.

## 144: How do you keep the schema and types in sync in CI?

Commit the migration files and the generated `payload-types.ts`, then run `generate:types` in CI and fail the build if the output differs from the committed file. Run the migration status check against a test database so a missing migration is caught before deploy. This stops the code and the database from drifting apart.

## 145: The REST API and the Local API return different data for the same query. Why?

The usual causes are different `overrideAccess` values, since REST applies access checks and Local API calls often skip them. A different `depth` or `select`, a missing `draft: true` flag or a locale that was not passed can also change the result. Compare the two calls with the same user and options before you assume a bug in the database.

## 146: How does Payload store dates and time zones?

Date fields are stored as timestamps, and the admin panel shows them in the editor's local time zone. A value that must mean the same calendar day everywhere, such as an event date, needs care: store the date and its intended zone together, or store a plain date string. Convert in the frontend when you format the output for a visitor, and check the date field options in the current docs before you rely on a specific zone setting.

## 147: When should you use a global instead of a collection?

Use a global when there is exactly one document for the whole site, such as a header, footer or settings page. Use a collection when there are many items, even if you only have one today, because a collection gives you a list, IDs and relationships. Choosing a global for a list makes later growth awkward.

## 148: How do you handle responsive images and focal points?

Turn on `imageSizes` so Payload creates resized copies, and set `focalPoint` on the upload config so editors can pick the important area of an image. Render the image with the right size for each breakpoint and pass the focal point as the object position in CSS. Store the original too, so you can regenerate sizes later.

## 149: How does building on Payload compare with a custom admin on top of Prisma?

With Prisma, you write the admin screens, the access rules and the API yourself, which takes longer but gives full control. Payload gives you those parts from the config, along with auth, drafts, uploads and jobs, so you write less. The trade-off is that you adopt Payload's conventions and must follow its upgrade path.

## 150: What do you check before upgrading a Payload 3.x minor version?

Read the release notes for breaking changes, and check the Node.js version the release requires. Update all `@payloadcms` packages together so they match, then run the migration status and generate types, and rebuild the importMap. Test the admin login, a create and update flow, uploads and jobs on staging before you deploy to production.
