# Supabase Interview Questions and Answers

_Last updated: December 9, 2026_

100 Supabase interview questions with answers, split into three levels: 50 easy, 50 moderate and 50 advanced. The answers target supabase-js v2 (the 2.x line), Postgres with Row Level Security, the Supabase CLI and the newer publishable and secret API keys. The older anon and service_role keys are mentioned where you will still find them in existing projects. Code examples are in JavaScript and Node.js, with SQL and shell where the topic needs them.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Supabase?](#1-what-is-supabase)
- [2: What is supabase-js?](#2-what-is-supabase-js)
- [3: What are the main parts of Supabase?](#3-what-are-the-main-parts-of-supabase)
- [4: What is PostgREST and how does Supabase use it?](#4-what-is-postgrest-and-how-does-supabase-use-it)
- [5: How do you create a Supabase client in a Node.js script?](#5-how-do-you-create-a-supabase-client-in-a-nodejs-script)
- [6: What is the publishable key?](#6-what-is-the-publishable-key)
- [7: What is the secret key?](#7-what-is-the-secret-key)
- [8: Why must you never put the secret key in a browser app?](#8-why-must-you-never-put-the-secret-key-in-a-browser-app)
- [9: How do you read rows from a table with supabase-js?](#9-how-do-you-read-rows-from-a-table-with-supabase-js)
- [10: How do you filter rows in a query?](#10-how-do-you-filter-rows-in-a-query)
- [11: How do you insert a row and get it back?](#11-how-do-you-insert-a-row-and-get-it-back)
- [12: How do you update rows?](#12-how-do-you-update-rows)
- [13: How do you delete rows?](#13-how-do-you-delete-rows)
- [14: How do you insert or update a row in one call?](#14-how-do-you-insert-or-update-a-row-in-one-call)
- [15: What does a supabase-js response look like?](#15-what-does-a-supabase-js-response-look-like)
- [16: How do you sort and limit results?](#16-how-do-you-sort-and-limit-results)
- [17: How do you get a row count without loading the rows?](#17-how-do-you-get-a-row-count-without-loading-the-rows)
- [18: What is Row Level Security?](#18-what-is-row-level-security)
- [19: How do you turn on RLS for a table?](#19-how-do-you-turn-on-rls-for-a-table)
- [20: What happens to a table with RLS on and no policies?](#20-what-happens-to-a-table-with-rls-on-and-no-policies)
- [21: What is a Storage bucket?](#21-what-is-a-storage-bucket)
- [22: What is Supabase Realtime?](#22-what-is-supabase-realtime)
- [23: What is the Supabase CLI used for?](#23-what-is-the-supabase-cli-used-for)
- [24: How do you start the local Supabase stack?](#24-how-do-you-start-the-local-supabase-stack)
- [25: What is an Edge Function?](#25-what-is-an-edge-function)
- [26: What is the auth.users table?](#26-what-is-the-authusers-table)
- [27: How do you sign up a user with an email and password?](#27-how-do-you-sign-up-a-user-with-an-email-and-password)
- [28: How do you sign in with an email and password?](#28-how-do-you-sign-in-with-an-email-and-password)
- [29: How do you sign a user out?](#29-how-do-you-sign-a-user-out)
- [30: How do you get the current user in the browser?](#30-how-do-you-get-the-current-user-in-the-browser)
- [31: What is the difference between getUser and getSession?](#31-what-is-the-difference-between-getuser-and-getsession)
- [32: What is onAuthStateChange used for?](#32-what-is-onauthstatechange-used-for)
- [33: How do you sign in with a third party provider such as Google?](#33-how-do-you-sign-in-with-a-third-party-provider-such-as-google)
- [34: What is a magic link or one time code login?](#34-what-is-a-magic-link-or-one-time-code-login)
- [35: What does auth.uid() return in SQL?](#35-what-does-authuid-return-in-sql)
- [36: How do you upload a file to a Storage bucket?](#36-how-do-you-upload-a-file-to-a-storage-bucket)
- [37: How do you get a public URL for a file?](#37-how-do-you-get-a-public-url-for-a-file)
- [38: What is a signed URL?](#38-what-is-a-signed-url)
- [39: How do you download a file from Storage?](#39-how-do-you-download-a-file-from-storage)
- [40: How do you call an Edge Function from supabase-js?](#40-how-do-you-call-an-edge-function-from-supabase-js)
- [41: How do you write a basic Edge Function?](#41-how-do-you-write-a-basic-edge-function)
- [42: How do you create a new database migration?](#42-how-do-you-create-a-new-database-migration)
- [43: How do you push migrations to a remote project?](#43-how-do-you-push-migrations-to-a-remote-project)
- [44: What does supabase gen types do?](#44-what-does-supabase-gen-types-do)
- [45: How do you load related rows in one query?](#45-how-do-you-load-related-rows-in-one-query)
- [46: What are the anon and authenticated roles?](#46-what-are-the-anon-and-authenticated-roles)
- [47: How do you call a Postgres function from supabase-js?](#47-how-do-you-call-a-postgres-function-from-supabase-js)
- [48: What is a view and how do you query one?](#48-what-is-a-view-and-how-do-you-query-one)
- [49: What is the public schema?](#49-what-is-the-public-schema)
- [50: What is the SQL Editor in the Supabase dashboard?](#50-what-is-the-sql-editor-in-the-supabase-dashboard)

### Moderate Questions (51-100)

- [51: How do you write a policy so users can read only their own rows?](#51-how-do-you-write-a-policy-so-users-can-read-only-their-own-rows)
- [52: What is the difference between USING and WITH CHECK?](#52-what-is-the-difference-between-using-and-with-check)
- [53: How do you let users insert only rows that belong to them?](#53-how-do-you-let-users-insert-only-rows-that-belong-to-them)
- [54: Why should you wrap auth.uid() in a select statement inside a policy?](#54-why-should-you-wrap-authuid-in-a-select-statement-inside-a-policy)
- [55: Why do columns used in policies need indexes?](#55-why-do-columns-used-in-policies-need-indexes)
- [56: What is the difference between permissive and restrictive policies?](#56-what-is-the-difference-between-permissive-and-restrictive-policies)
- [57: How do you check a custom role stored in the JWT?](#57-how-do-you-check-a-custom-role-stored-in-the-jwt)
- [58: How do you add custom claims to a user's token?](#58-how-do-you-add-custom-claims-to-a-users-token)
- [59: What are auth hooks?](#59-what-are-auth-hooks)
- [60: How do you create a profile row when a user signs up?](#60-how-do-you-create-a-profile-row-when-a-user-signs-up)
- [61: Why should a security definer function set search_path?](#61-why-should-a-security-definer-function-set-search_path)
- [62: When do you use a security definer function to get around RLS?](#62-when-do-you-use-a-security-definer-function-to-get-around-rls)
- [63: How do you listen for database changes with Realtime?](#63-how-do-you-listen-for-database-changes-with-realtime)
- [64: Why does a table not send Postgres Changes events?](#64-why-does-a-table-not-send-postgres-changes-events)
- [65: How do you stop a Realtime subscription?](#65-how-do-you-stop-a-realtime-subscription)
- [66: What is Broadcast in Realtime?](#66-what-is-broadcast-in-realtime)
- [67: What is Presence in Realtime?](#67-what-is-presence-in-realtime)
- [68: What are private channels in Realtime?](#68-what-are-private-channels-in-realtime)
- [69: How do you set limits on a Storage bucket?](#69-how-do-you-set-limits-on-a-storage-bucket)
- [70: How do you let users access only their own folder in Storage?](#70-how-do-you-let-users-access-only-their-own-folder-in-storage)
- [71: How does an Edge Function know which user called it?](#71-how-does-an-edge-function-know-which-user-called-it)
- [72: How do you store secrets for Edge Functions?](#72-how-do-you-store-secrets-for-edge-functions)
- [73: What does verify_jwt do in an Edge Function?](#73-what-does-verify_jwt-do-in-an-edge-function)
- [74: How do you handle errors from supabase-js?](#74-how-do-you-handle-errors-from-supabase-js)
- [75: How do you use Supabase Auth in a Next.js app?](#75-how-do-you-use-supabase-auth-in-a-nextjs-app)
- [76: What is the seed file in a Supabase project?](#76-what-is-the-seed-file-in-a-supabase-project)
- [77: What does supabase db reset do?](#77-what-does-supabase-db-reset-do)
- [78: How do you connect a local project to a remote project?](#78-how-do-you-connect-a-local-project-to-a-remote-project)
- [79: What does supabase db diff do?](#79-what-does-supabase-db-diff-do)
- [80: How do you run full text search in Postgres?](#80-how-do-you-run-full-text-search-in-postgres)
- [81: How do you do vector search with pgvector?](#81-how-do-you-do-vector-search-with-pgvector)
- [82: How do you filter on a field inside a JSONB column?](#82-how-do-you-filter-on-a-field-inside-a-jsonb-column)
- [83: How do you call a function that takes arguments and filter its results?](#83-how-do-you-call-a-function-that-takes-arguments-and-filter-its-results)
- [84: What is pg_cron used for in Supabase?](#84-what-is-pg_cron-used-for-in-supabase)
- [85: How do you run an Edge Function on a schedule?](#85-how-do-you-run-an-edge-function-on-a-schedule)
- [86: What are database webhooks?](#86-what-are-database-webhooks)
- [87: How do you add an index to speed up a query?](#87-how-do-you-add-an-index-to-speed-up-a-query)
- [88: How do you use the secret key in a Node.js backend?](#88-how-do-you-use-the-secret-key-in-a-nodejs-backend)
- [89: How do you replace an existing file during upload?](#89-how-do-you-replace-an-existing-file-during-upload)
- [90: How do you resize an image served from Storage?](#90-how-do-you-resize-an-image-served-from-storage)
- [91: How do you run several writes in one transaction with supabase-js?](#91-how-do-you-run-several-writes-in-one-transaction-with-supabase-js)
- [92: How do you paginate results?](#92-how-do-you-paginate-results)
- [93: How do you filter by a field of a related table?](#93-how-do-you-filter-by-a-field-of-a-related-table)
- [94: How do you reset a user's password?](#94-how-do-you-reset-a-users-password)
- [95: How do you protect a server route with the user's session?](#95-how-do-you-protect-a-server-route-with-the-users-session)
- [96: How do you test your RLS policies?](#96-how-do-you-test-your-rls-policies)
- [97: How does the Supabase REST API differ from a direct Postgres connection?](#97-how-does-the-supabase-rest-api-differ-from-a-direct-postgres-connection)
- [98: How do you use Supabase with an ORM such as Prisma?](#98-how-do-you-use-supabase-with-an-orm-such-as-prisma)
- [99: What is the Supabase Auth admin API?](#99-what-is-the-supabase-auth-admin-api)
- [100: How do you get the logs for an API request?](#100-how-do-you-get-the-logs-for-an-api-request)

### Advanced Questions (101-150)

- [101: How does a request get from PostgREST to Postgres and RLS?](#101-how-does-a-request-get-from-postgrest-to-postgres-and-rls)
- [102: How are the JWT claims passed into Postgres?](#102-how-are-the-jwt-claims-passed-into-postgres)
- [103: What are JWT signing keys in Supabase?](#103-what-are-jwt-signing-keys-in-supabase)
- [104: Why did Supabase introduce publishable and secret keys?](#104-why-did-supabase-introduce-publishable-and-secret-keys)
- [105: What is Supavisor and which pool mode should you use?](#105-what-is-supavisor-and-which-pool-mode-should-you-use)
- [106: Why do serverless functions run out of Postgres connections?](#106-why-do-serverless-functions-run-out-of-postgres-connections)
- [107: When would you choose a direct connection over the pooler?](#107-when-would-you-choose-a-direct-connection-over-the-pooler)
- [108: How would you design RLS for a multi tenant app?](#108-how-would-you-design-rls-for-a-multi-tenant-app)
- [109: What are the risks of security definer functions and how do you lock them down?](#109-what-are-the-risks-of-security-definer-functions-and-how-do-you-lock-them-down)
- [110: How does Postgres Changes apply RLS?](#110-how-does-postgres-changes-apply-rls)
- [111: When would you use Broadcast instead of Postgres Changes?](#111-when-would-you-use-broadcast-instead-of-postgres-changes)
- [112: Why does a delete event sometimes show no old values?](#112-why-does-a-delete-event-sometimes-show-no-old-values)
- [113: How do you deal with duplicate or out of order Realtime events?](#113-how-do-you-deal-with-duplicate-or-out-of-order-realtime-events)
- [114: How do you add a NOT NULL column to a large table safely?](#114-how-do-you-add-a-not-null-column-to-a-large-table-safely)
- [115: How do you make schema changes without downtime?](#115-how-do-you-make-schema-changes-without-downtime)
- [116: How do you back up and restore a Supabase database?](#116-how-do-you-back-up-and-restore-a-supabase-database)
- [117: What are read replicas and when do you use them?](#117-what-are-read-replicas-and-when-do-you-use-them)
- [118: How do you find and fix a slow query?](#118-how-do-you-find-and-fix-a-slow-query)
- [119: When do you use GIN or GiST indexes instead of btree?](#119-when-do-you-use-gin-or-gist-indexes-instead-of-btree)
- [120: How would you add rate limiting to an Edge Function?](#120-how-would-you-add-rate-limiting-to-an-edge-function)
- [121: How do you make a webhook handler idempotent?](#121-how-do-you-make-a-webhook-handler-idempotent)
- [122: How does the Edge Functions runtime differ from Node.js?](#122-how-does-the-edge-functions-runtime-differ-from-nodejs)
- [123: How do you run work after the response is sent in an Edge Function?](#123-how-do-you-run-work-after-the-response-is-sent-in-an-edge-function)
- [124: What is pgmq and how would you use it for background jobs?](#124-what-is-pgmq-and-how-would-you-use-it-for-background-jobs)
- [125: How do you keep private files safe at scale?](#125-how-do-you-keep-private-files-safe-at-scale)
- [126: How do you upload large files that can resume after a failure?](#126-how-do-you-upload-large-files-that-can-resume-after-a-failure)
- [127: How would you build an audit log of changes?](#127-how-would-you-build-an-audit-log-of-changes)
- [128: How does supabase-js refresh a user's session?](#128-how-does-supabase-js-refresh-a-users-session)
- [129: How do you audit a Supabase project for security problems?](#129-how-do-you-audit-a-supabase-project-for-security-problems)
- [130: How do you add multi factor authentication with TOTP?](#130-how-do-you-add-multi-factor-authentication-with-totp)
- [131: How does the GraphQL endpoint work in Supabase?](#131-how-does-the-graphql-endpoint-work-in-supabase)
- [132: When would you use a database function instead of an Edge Function?](#132-when-would-you-use-a-database-function-instead-of-an-edge-function)
- [133: How do you manage local, staging and production environments?](#133-how-do-you-manage-local-staging-and-production-environments)
- [134: How would you run migrations from a CI pipeline?](#134-how-would-you-run-migrations-from-a-ci-pipeline)
- [135: What is schema drift and how do you prevent it?](#135-what-is-schema-drift-and-how-do-you-prevent-it)
- [136: What are the limits of pg_net for outgoing HTTP calls?](#136-what-are-the-limits-of-pg_net-for-outgoing-http-calls)
- [137: How does Realtime authorization work for Broadcast and Presence?](#137-how-does-realtime-authorization-work-for-broadcast-and-presence)
- [138: How do you rank full text search results across several columns?](#138-how-do-you-rank-full-text-search-results-across-several-columns)
- [139: How do you send reliable events from the database with an outbox table?](#139-how-do-you-send-reliable-events-from-the-database-with-an-outbox-table)
- [140: How do you scale vector search with an HNSW index?](#140-how-do-you-scale-vector-search-with-an-hnsw-index)
- [141: How do you reduce cold starts for Edge Functions?](#141-how-do-you-reduce-cold-starts-for-edge-functions)
- [142: How do you handle long running work in an Edge Function?](#142-how-do-you-handle-long-running-work-in-an-edge-function)
- [143: How do you model Storage access with metadata in tables?](#143-how-do-you-model-storage-access-with-metadata-in-tables)
- [144: How do you paginate large tables without offset?](#144-how-do-you-paginate-large-tables-without-offset)
- [145: How would you scale a chat app that handles many messages?](#145-how-would-you-scale-a-chat-app-that-handles-many-messages)
- [146: What is the risk of a view that bypasses RLS and how do you fix it?](#146-what-is-the-risk-of-a-view-that-bypasses-rls-and-how-do-you-fix-it)
- [147: How do you test a Supabase project in CI?](#147-how-do-you-test-a-supabase-project-in-ci)
- [148: How would you move an app from Firebase to Supabase?](#148-how-would-you-move-an-app-from-firebase-to-supabase)
- [149: How do you monitor a Supabase project in production?](#149-how-do-you-monitor-a-supabase-project-in-production)
- [150: A user says a query returns no rows. How do you debug it?](#150-a-user-says-a-query-returns-no-rows-how-do-you-debug-it)

---

# Easy Questions (1-50)

## 1: What is Supabase?

Supabase is an open source backend platform built around PostgreSQL. It gives you a Postgres database, a REST API generated from your tables, user authentication, file storage, realtime messages, and serverless Edge Functions. Developers can use it from a web or mobile app without writing and hosting their own backend server for common tasks.

## 2: What is supabase-js?

supabase-js is the official JavaScript client library for Supabase. It works in browsers, Node.js, Deno and edge runtimes. You create one client and use it to query tables, manage auth, upload files, subscribe to realtime changes and call Edge Functions.

```bash
npm install @supabase/supabase-js
```

## 3: What are the main parts of Supabase?

The main parts are the Postgres database, the auto-generated REST API (PostgREST), Auth (GoTrue), Storage, Realtime, Edge Functions and the Supabase CLI. Each part is available as its own service in a project, and they all share the same project URL and keys. Most apps use the database, auth and storage together.

## 4: What is PostgREST and how does Supabase use it?

PostgREST is an open source tool that turns a Postgres schema into a REST API. Supabase runs it for you, so every table and view in the exposed schemas gets endpoints automatically. supabase-js sends its requests to this API, so you rarely write raw HTTP calls for database work.

## 5: How do you create a Supabase client in a Node.js script?

You call createClient with the project URL and a key. In a Node.js backend, use the secret key so the script can bypass Row Level Security. Keep the key in an environment variable and never commit it.

```javascript
import { createClient } from "@supabase/supabase-js";

const supabase = createClient(
  process.env.SUPABASE_URL,
  process.env.SUPABASE_SECRET_KEY,
);
```

## 6: What is the publishable key?

The publishable key is the key that browsers, mobile apps and command line tools use. It replaces the older anon key in the new API key system. It is safe to include in client code because the access it gives is limited by Row Level Security policies.

## 7: What is the secret key?

The secret key is for trusted server code, such as a backend service or an Edge Function. It replaces the older service_role key. It bypasses Row Level Security, so it must stay on the server and must never be shipped to a browser or mobile app.

## 8: Why must you never put the secret key in a browser app?

Anything in a browser bundle can be read by any visitor. A secret key lets the holder read and write every table in the project, including tables protected by RLS. If it leaks, the attacker has full access to the database, auth users and storage, so rotate the key right away.

## 9: How do you read rows from a table with supabase-js?

Call from with the table name, then select with the columns you want. The result is a promise that resolves to an object with data and error properties.

```javascript
const { data, error } = await supabase.from("todos").select("id, title, done");

if (error) throw error;
console.log(data);
```

## 10: How do you filter rows in a query?

Filters are methods chained after select. Common ones are eq for equals, neq for not equal, gt and lt for comparisons, in for a list of values, and is for null checks. Filters are sent to Postgres, so the database does the work.

```javascript
const { data, error } = await supabase
  .from("todos")
  .select("*")
  .eq("done", false)
  .gt("priority", 2)
  .in("category", ["work", "home"]);
```

## 11: How do you insert a row and get it back?

Chain select after insert. Without select, insert returns no rows. With it, you get the new row, including default values such as the generated id.

```javascript
const { data, error } = await supabase
  .from("todos")
  .insert({ title: "Buy milk", done: false })
  .select()
  .single();
```

## 12: How do you update rows?

Call update with the new values, then filter with eq or another filter so you only change the rows you mean to change. Without a filter, the update applies to every row the policies allow.

```javascript
const { error } = await supabase
  .from("todos")
  .update({ done: true })
  .eq("id", 42);
```

## 13: How do you delete rows?

Call delete and filter the rows to remove. Like update, always add a filter.

```javascript
const { error } = await supabase.from("todos").delete().eq("id", 42);
```

## 14: How do you insert or update a row in one call?

Use upsert. It inserts the row, or updates it when a row with the same primary key or unique column already exists. Pass onConflict to name the unique column to match on.

```javascript
const { data, error } = await supabase
  .from("profiles")
  .upsert({ user_id: "abc", display_name: "Ana" }, { onConflict: "user_id" })
  .select();
```

## 15: What does a supabase-js response look like?

Every query returns an object with data, error, count, status and statusText. When the call works, error is null and data holds the result. When it fails, data is null and error holds a message, a code and details, so you should check error before using data.

## 16: How do you sort and limit results?

Use order to sort by a column and limit to cap the number of rows. You can also use range for pages, which is covered later in the file.

```javascript
const { data, error } = await supabase
  .from("posts")
  .select("*")
  .order("created_at", { ascending: false })
  .limit(10);
```

## 17: How do you get a row count without loading the rows?

Pass count with the value exact in the select options, and use head set to true. Supabase then returns only the count in the count property and sends no rows.

```javascript
const { count, error } = await supabase
  .from("posts")
  .select("*", { count: "exact", head: true });

console.log(count);
```

## 18: What is Row Level Security?

Row Level Security, or RLS, is a Postgres feature that limits which rows a user can read or write. You write policies for each table, and Postgres checks them on every query. Supabase relies on RLS to keep data safe when the browser talks directly to the database API.

## 19: How do you turn on RLS for a table?

Run an alter table statement with enable row level security. After that, Postgres blocks access that no policy allows.

```sql
alter table public.todos enable row level security;
```

## 20: What happens to a table with RLS on and no policies?

For the anon and authenticated roles, the table acts as if it has no rows to give. Reads return an empty list and writes fail. Server code that uses the secret key still sees all rows, because that key bypasses RLS.

## 21: What is a Storage bucket?

A bucket is a container for files in Supabase Storage, similar to a folder at the top level. Each bucket can be public or private. Files in a public bucket have a URL anyone can open, while private files need a signed URL or an authorized request.

## 22: What is Supabase Realtime?

Realtime lets clients receive messages as they happen. It has three features: Postgres Changes, which sends database inserts, updates and deletes; Broadcast, which sends messages between clients; and Presence, which tracks who is online in a channel.

## 23: What is the Supabase CLI used for?

The CLI runs a local copy of the Supabase stack, creates and applies database migrations, generates TypeScript types, deploys Edge Functions and manages secrets. Teams use it so that the schema lives in version control and changes go through migration files.

## 24: How do you start the local Supabase stack?

Run supabase init once in the project folder, then supabase start. The command starts Postgres, Auth, Storage, Realtime and the other services in Docker containers and prints local URLs and keys.

```bash
supabase init
supabase start
```

## 25: What is an Edge Function?

An Edge Function is a small TypeScript or JavaScript function that runs on Supabase's servers, close to users. It runs on Deno, and you deploy it with the Supabase CLI. Use it for code that needs a server, such as webhooks, payment calls or work that needs the secret key.

## 26: What is the auth.users table?

auth.users is a table in the auth schema that Supabase Auth manages. It stores one row for each user, with the user id, email, hashed password, and timestamps. You normally do not change it directly. Instead, you create a profiles table in the public schema that links to it by id.

## 27: How do you sign up a user with an email and password?

Call auth.signUp with the email and password. By default, Supabase sends a confirmation email, and the user is not fully signed in until they confirm, unless email confirmation is turned off in the project settings.

```javascript
const { data, error } = await supabase.auth.signUp({
  email: "ana@example.com",
  password: "a-long-password-here",
});
```

## 28: How do you sign in with an email and password?

Call auth.signInWithPassword. On success, the client saves the session in local storage in the browser by default, and later requests include the access token automatically.

```javascript
const { data, error } = await supabase.auth.signInWithPassword({
  email: "ana@example.com",
  password: "a-long-password-here",
});
```

## 29: How do you sign a user out?

Call auth.signOut. It ends the session on the server and removes the local session in the client.

```javascript
const { error } = await supabase.auth.signOut();
```

## 30: How do you get the current user in the browser?

Use auth.getUser to ask the Auth server for the user. For a quick check of the local session without a network call, use auth.getSession. Use getUser when security matters, because the local session can be stale or changed.

```javascript
const {
  data: { user },
} = await supabase.auth.getUser();
console.log(user?.id);
```

## 31: What is the difference between getUser and getSession?

getSession reads the session stored in the client and returns the access token and user without checking the token with the Auth server. getUser sends the access token to the Auth server, which checks that it is still valid. For server code and access checks, use getUser. Note that getSession data should not be trusted for authorization decisions on the server.

## 32: What is onAuthStateChange used for?

onAuthStateChange lets you run a callback when the user signs in, signs out, or when the token refreshes. Apps use it to update the UI and to load data for the new user. It fires an initial event with the current session as well.

```javascript
const {
  data: { subscription },
} = supabase.auth.onAuthStateChange((event, session) => {
  console.log(event, session?.user?.email);
});

// later, when the component unmounts
subscription.unsubscribe();
```

## 33: How do you sign in with a third party provider such as Google?

Call auth.signInWithOAuth with the provider name and a redirect URL. The user goes to the provider, approves the login, and returns to your app with a session. The provider must be turned on in the Auth settings of the project first.

```javascript
const { data, error } = await supabase.auth.signInWithOAuth({
  provider: "google",
  options: { redirectTo: "https://app.example.com/dashboard" },
});
```

## 34: What is a magic link or one time code login?

Supabase can send the user an email with a link or a six digit code, and the user signs in without a password. In supabase-js, you call auth.signInWithOtp with the email. The method is the same for phone logins with the phone option, which sends an SMS.

```javascript
const { error } = await supabase.auth.signInWithOtp({
  email: "ana@example.com",
});
```

## 35: What does auth.uid() return in SQL?

auth.uid() is a Postgres function that returns the id of the user who made the current request, taken from the JWT. It returns null for anonymous requests. Policies use it to compare a row's owner with the signed in user.

```sql
select auth.uid();
```

## 36: How do you upload a file to a Storage bucket?

Call storage.from with the bucket name, then upload with a path and the file. The path can include folders, such as user id and file name, which makes access rules easier to write.

```javascript
const { data, error } = await supabase.storage
  .from("avatars")
  .upload(`${userId}/photo.png`, file, {
    contentType: "image/png",
    upsert: true,
  });
```

## 37: How do you get a public URL for a file?

Use getPublicUrl on a public bucket. The method does not make a network call. It builds the URL from the project URL, the bucket and the path. For a private bucket, the URL will not work without a signed URL.

```javascript
const { data } = supabase.storage
  .from("avatars")
  .getPublicUrl(`${userId}/photo.png`);

console.log(data.publicUrl);
```

## 38: What is a signed URL?

A signed URL is a link to a private file that works for a limited time. You create it with createSignedUrl and set the number of seconds it stays valid. Anyone with the link can open the file until it expires, so keep the expiry short.

```javascript
const { data, error } = await supabase.storage
  .from("invoices")
  .createSignedUrl("2026/invoice-17.pdf", 60);

console.log(data.signedUrl);
```

## 39: How do you download a file from Storage?

Call download on the bucket with the file path. supabase-js returns a Blob in the browser. In Node.js, the Blob can be converted to a Buffer with arrayBuffer.

```javascript
const { data, error } = await supabase.storage
  .from("invoices")
  .download("2026/invoice-17.pdf");

const buffer = Buffer.from(await data.arrayBuffer());
```

## 40: How do you call an Edge Function from supabase-js?

Use functions.invoke with the function name and an optional body. supabase-js adds the user's access token to the request, so the function can check who called it.

```javascript
const { data, error } = await supabase.functions.invoke("send-receipt", {
  body: { orderId: "ord_123" },
});
```

## 41: How do you write a basic Edge Function?

Create a folder under supabase/functions with an index.ts file. Use Deno.serve to handle requests and return a Response. The function reads the request body, does its work and sends back JSON.

```typescript
Deno.serve(async (req) => {
  const { name } = await req.json();

  return new Response(JSON.stringify({ message: `Hello ${name}` }), {
    headers: { "Content-Type": "application/json" },
  });
});
```

## 42: How do you create a new database migration?

Run supabase migration new with a short name. The CLI creates a timestamped SQL file in supabase/migrations. You write the SQL changes in that file, then apply them locally with supabase db reset or supabase migration up.

```bash
supabase migration new create_todos_table
```

## 43: How do you push migrations to a remote project?

Link the local folder to the remote project once, then run supabase db push. The command applies every migration that has not run on the remote database yet. Use it from a terminal or a CI job rather than making changes in the dashboard.

```bash
supabase link --project-ref your-project-ref
supabase db push
```

## 44: What does supabase gen types do?

It reads your database schema and writes TypeScript types for each table, view and function. You pass those types to createClient so that queries get autocomplete and type checks. Run it again after each schema change.

```bash
supabase gen types typescript --local > src/database.types.ts
```

## 45: How do you load related rows in one query?

supabase-js follows foreign keys in the select string. Write the related table name inside parentheses, and Supabase returns the related rows nested in the result. Give the relation an alias with a colon to rename it.

```javascript
const { data, error } = await supabase
  .from("posts")
  .select("title, author:profiles(display_name)");
```

## 46: What are the anon and authenticated roles?

They are Postgres roles that PostgREST switches to for each request. anon is used when there is no valid user token, and authenticated is used when the request carries a valid user token. Grants and RLS policies are written for these roles, so a policy for authenticated users does not apply to anonymous visitors.

## 47: How do you call a Postgres function from supabase-js?

Use rpc with the function name and an object of named arguments. The function returns its result as data. This is useful for logic that is easier to write in SQL, such as searches or multi step changes.

```javascript
const { data, error } = await supabase.rpc("get_top_posts", {
  min_likes: 100,
});
```

## 48: What is a view and how do you query one?

A view is a saved query in Postgres. You create it with create view and read it like a table with from. Views can hide columns or join tables, but the roles that read them need a grant. Be careful with RLS here: a view runs with the rights of its owner by default, so it can skip the RLS policies of the base tables. Setting security_invoker to true on the view, which Postgres 15 and later support, makes it follow the caller's RLS.

## 49: What is the public schema?

public is the default schema in Postgres, and it is the one PostgREST exposes by default. Tables in other schemas, such as auth and storage, are not exposed through the REST API unless you add them to the exposed schemas setting. Keep app tables in public and keep internal data in its own schema.

## 50: What is the SQL Editor in the Supabase dashboard?

The SQL Editor is a page in the dashboard where you run SQL against your project's database. It is useful for testing queries, creating tables and checking policies. Changes you make there are not stored in your migration files, so copy important changes into a migration to keep them in version control.

# Moderate Questions (51-100)

## 51: How do you write a policy so users can read only their own rows?

Create a policy for select on the table and check that the owner column equals auth.uid(). The USING clause decides which rows a query can see. Postgres adds this condition to every read, so the filter happens in the database.

```sql
create policy "users read own todos"
on public.todos
for select
to authenticated
using ((select auth.uid()) = user_id);
```

## 52: What is the difference between USING and WITH CHECK?

USING filters existing rows for select, update and delete. It decides which rows the user can see or touch. WITH CHECK runs on new or changed rows for insert and update, and it decides whether the new values are allowed. A policy for update often needs both.

## 53: How do you let users insert only rows that belong to them?

Create an insert policy with a WITH CHECK clause that compares the new row's user_id with auth.uid(). Without this, a user could insert a row for another user by changing the value in the request.

```sql
create policy "users insert own todos"
on public.todos
for insert
to authenticated
with check ((select auth.uid()) = user_id);
```

## 54: Why should you wrap auth.uid() in a select statement inside a policy?

When the policy uses (select auth.uid()), Postgres runs the function once per statement and caches the result. Without the select, it can run the function for every row. On large tables this makes a clear difference in speed.

## 55: Why do columns used in policies need indexes?

Policies add conditions to every query, such as user_id equals the current user. If that column has no index, Postgres may scan the whole table for each request. Add a btree index on the columns that appear in USING and WITH CHECK clauses, then check the query plan.

```sql
create index todos_user_id_idx on public.todos (user_id);
```

## 56: What is the difference between permissive and restrictive policies?

Permissive policies are the default. Rows are allowed when any permissive policy for the command passes, so policies add access. Restrictive policies must all pass as well, so they narrow access. Use restrictive policies for rules that must always apply, such as a tenant check.

## 57: How do you check a custom role stored in the JWT?

Store the role in app_metadata, which only server code can change, and read it with auth.jwt(). The claim is a JSON value, so you use the arrow operators to pull out the field. Do not use user_metadata for roles, because users can edit it.

```sql
create policy "admins read all reports"
on public.reports
for select
to authenticated
using (
  (select auth.jwt() -> 'app_metadata' ->> 'role') = 'admin'
);
```

## 58: How do you add custom claims to a user's token?

Supabase has an auth hook called the custom access token hook. It runs a Postgres function before a token is issued, and the function can add claims to the token. This lets policies check claims without an extra table lookup.

## 59: What are auth hooks?

Auth hooks are functions that Supabase Auth calls at certain points, such as before a token is issued or before a user is created. You write them in Postgres or as HTTP endpoints and turn them on in the Auth settings. They are used for custom claims, extra checks on sign up and sending email through other services.

## 60: How do you create a profile row when a user signs up?

Create a trigger on auth.users that runs after an insert. The trigger function inserts a row into your profiles table with the new user's id. The function must have security definer, because the Auth role does not have rights on your table.

```sql
create function public.handle_new_user()
returns trigger
language plpgsql
security definer
set search_path = ''
as $$
begin
  insert into public.profiles (id, display_name)
  values (new.id, new.raw_user_meta_data ->> 'name');
  return new;
end;
$$;

create trigger on_auth_user_created
after insert on auth.users
for each row execute function public.handle_new_user();
```

## 61: Why should a security definer function set search_path?

A security definer function runs with the rights of the user who created it. If the function does not set search_path, a user could create a table or function with the same name in a schema earlier in the path and trick the function into running it. Setting search_path to an empty string and writing full schema names prevents this.

## 62: When do you use a security definer function to get around RLS?

Use it when a user needs an action that their policies would normally block, but the action is safe when the function checks the rules itself. A common case is a function that lets a user join a team only when an invite exists. The function must check auth.uid() and the business rule before it changes any rows.

## 63: How do you listen for database changes with Realtime?

Create a channel, then call on with postgres_changes and the table and event you want, then call subscribe. Each change sends a payload with the new and old rows. Unsubscribe when the component goes away.

```javascript
const channel = supabase
  .channel("todos-changes")
  .on(
    "postgres_changes",
    { event: "*", schema: "public", table: "todos" },
    (payload) => console.log(payload.eventType, payload.new),
  )
  .subscribe();
```

## 64: Why does a table not send Postgres Changes events?

The table must be in the supabase_realtime publication. Postgres Changes reads from the publication, so a table that is not added there sends nothing. Add it with an alter publication statement, or turn it on from the dashboard.

```sql
alter publication supabase_realtime add table public.todos;
```

## 65: How do you stop a Realtime subscription?

Call removeChannel with the channel object. It closes the subscription and frees the connection for that channel. Calling unsubscribe on the channel also works, but removeChannel also removes it from the client's list.

```javascript
await supabase.removeChannel(channel);
```

## 66: What is Broadcast in Realtime?

Broadcast lets clients send small messages to each other through a named channel. The server does not store the messages. Use it for things such as cursor positions, typing indicators or game moves, where the database does not need to keep each event.

```javascript
const room = supabase.channel("room-1");

room.on("broadcast", { event: "cursor" }, ({ payload }) => {
  console.log(payload.x, payload.y);
});

room.subscribe((status) => {
  if (status === "SUBSCRIBED") {
    room.send({
      type: "broadcast",
      event: "cursor",
      payload: { x: 10, y: 20 },
    });
  }
});
```

## 67: What is Presence in Realtime?

Presence tracks which clients are connected to a channel and shares their state, such as the user name or status. Each client calls track with its state, and any client can read the list with presenceState. When a client disconnects, its state is removed for everyone else.

```javascript
const room = supabase.channel("room-1", {
  config: { presence: { key: userId } },
});

room
  .on("presence", { event: "sync" }, () => {
    console.log(room.presenceState());
  })
  .subscribe(async (status) => {
    if (status === "SUBSCRIBED") {
      await room.track({ name: "Ana", online_at: new Date().toISOString() });
    }
  });
```

## 68: What are private channels in Realtime?

By default, any client that knows a channel name can join it. A private channel checks access with RLS policies on the realtime.messages table. Turn it on by passing config with private set to true when you create the channel. This matters for chat rooms or any channel with private data.

```javascript
const channel = supabase.channel("org:42:alerts", {
  config: { private: true },
});
```

## 69: How do you set limits on a Storage bucket?

Set a file size limit and a list of allowed MIME types when you create the bucket. Uploads that break the rules fail before they are stored. You can also change these values later with updateBucket.

```javascript
const { data, error } = await supabase.storage.createBucket("avatars", {
  public: true,
  fileSizeLimit: "2MB",
  allowedMimeTypes: ["image/png", "image/jpeg"],
});
```

## 70: How do you let users access only their own folder in Storage?

Storage stores file metadata in the storage.objects table, and you write RLS policies on that table. A common pattern is to check that the first folder name in the path equals the user id. The helper storage.foldername returns the folder parts of a path.

```sql
create policy "users manage own avatars"
on storage.objects
for all
to authenticated
using (
  bucket_id = 'avatars'
  and (storage.foldername(name))[1] = (select auth.uid())::text
)
with check (
  bucket_id = 'avatars'
  and (storage.foldername(name))[1] = (select auth.uid())::text
);
```

## 71: How does an Edge Function know which user called it?

supabase-js sends the user's access token in the Authorization header when you call functions.invoke. Inside the function, you can create a client that forwards that header, then call getUser. Queries made through that client follow the user's RLS policies.

```typescript
import { createClient } from "npm:@supabase/supabase-js@2";

Deno.serve(async (req) => {
  const supabase = createClient(
    Deno.env.get("SUPABASE_URL")!,
    Deno.env.get("SUPABASE_ANON_KEY")!,
    {
      global: { headers: { Authorization: req.headers.get("Authorization")! } },
    },
  );

  const {
    data: { user },
  } = await supabase.auth.getUser();
  if (!user) return new Response("Unauthorized", { status: 401 });

  return Response.json({ id: user.id });
});
```

## 72: How do you store secrets for Edge Functions?

Use supabase secrets set with name and value pairs, or put them in a local env file for testing. Inside the function, read them with Deno.env.get. Never hard code keys in the function source.

```bash
supabase secrets set STRIPE_KEY=sk_test_123
```

## 73: What does verify_jwt do in an Edge Function?

When verify_jwt is true, which is the default, the platform checks the JWT before your code runs and returns 401 if it is missing or invalid. Set it to false in supabase/config.toml for webhooks that come from outside services, since those calls do not carry a Supabase token. Such functions must check their own signature or secret.

```toml
[functions.stripe-webhook]
verify_jwt = false
```

## 74: How do you handle errors from supabase-js?

Check the error object. It has code, message, details and hint. PostgREST error codes such as PGRST116 mean a single row was expected but none or many were found. Postgres codes such as 23505 mean a unique constraint failed. Map these to clear messages in your app.

```javascript
const { data, error } = await supabase
  .from("profiles")
  .select("*")
  .eq("id", userId)
  .single();

if (error?.code === "PGRST116") {
  console.log("No profile found");
}
```

## 75: How do you use Supabase Auth in a Next.js app?

Use the @supabase/ssr package. Its createServerClient and createBrowserClient helpers store the session in cookies, so the server can read the user during rendering. A middleware refreshes the session on each request.

```javascript
import { createServerClient } from "@supabase/ssr";
import { cookies } from "next/headers";

export async function createClient() {
  const cookieStore = await cookies();

  return createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL,
    process.env.NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY,
    {
      cookies: {
        getAll: () => cookieStore.getAll(),
        setAll: (items) =>
          items.forEach(({ name, value, options }) =>
            cookieStore.set(name, value, options),
          ),
      },
    },
  );
}
```

## 76: What is the seed file in a Supabase project?

supabase/seed.sql is a SQL file that runs after migrations when you reset the local database. Use it for test data that developers need locally. Do not put production data in it, and do not rely on it for schema changes.

## 77: What does supabase db reset do?

It drops the local database, runs every migration in order, then runs the seed file. It is the fastest way to check that your migrations work from an empty database. It only affects the local stack, not the remote project.

```bash
supabase db reset
```

## 78: How do you connect a local project to a remote project?

Run supabase link with the project ref from the dashboard URL. The CLI asks for the database password the first time, or you can set it in an environment variable. After linking, commands such as db push and functions deploy target that remote project.

```bash
supabase link --project-ref abcdefghijklmnop
```

## 79: What does supabase db diff do?

It compares your local database with the migrations and writes the difference as a new migration file. This helps when you made changes in the Studio and want to save them in version control. Review the generated SQL before you commit it.

```bash
supabase db diff -f add_profile_bio
```

## 80: How do you run full text search in Postgres?

Create a tsvector column or expression, then query it with textSearch. The text search config, such as english, controls stemming and stop words. Index the expression with GIN for good speed on large tables.

```javascript
const { data, error } = await supabase
  .from("articles")
  .select("id, title")
  .textSearch("body", "'postgres' & 'index'", { config: "english" });
```

## 81: How do you do vector search with pgvector?

Enable the vector extension, store embeddings in a vector column, and write a Postgres function that orders rows by distance to the query embedding. Call the function with rpc from your app. Keeping the search in a function keeps the SQL out of the client.

```sql
create extension if not exists vector with schema extensions;

create function public.match_documents(query_embedding vector(1536), match_count int)
returns table (id bigint, content text, similarity float)
language sql stable
as $$
  select id, content, 1 - (embedding <=> query_embedding) as similarity
  from public.documents
  order by embedding <=> query_embedding
  limit match_count;
$$;
```

## 82: How do you filter on a field inside a JSONB column?

Use the column name with a path in the filter string, such as meta->>plan. The ->> operator returns text, so compare it with a string value. Use -> when you need JSON back, and add an index on the expression for large tables.

```javascript
const { data, error } = await supabase
  .from("accounts")
  .select("id, meta")
  .eq("meta->>plan", "pro");
```

## 83: How do you call a function that takes arguments and filter its results?

Call rpc, then chain filters on the result, as you would with a table. This works when the function returns a set of rows, such as a table or setof type. Filters run on the result set returned by the function.

```javascript
const { data, error } = await supabase
  .rpc("search_products", { term: "lamp" })
  .gt("price", 20)
  .order("price");
```

## 84: What is pg_cron used for in Supabase?

pg_cron is a Postgres extension that runs SQL on a schedule. You enable it in the dashboard, then call cron.schedule with a name, a cron expression and a SQL command. It is useful for cleanup jobs, nightly reports or refreshing a materialized view.

```sql
select cron.schedule(
  'delete-old-sessions',
  '0 3 * * *',
  $$ delete from public.sessions where created_at < now() - interval '30 days' $$
);
```

## 85: How do you run an Edge Function on a schedule?

Use pg_cron with the pg_net extension. The cron job calls net.http_post with the function URL and a token, so the function runs at the set time. The example uses a placeholder token. In a real project, keep the token in Supabase Vault and read it inside the SQL, so the secret is not stored as plain text in the job definition.

```sql
select cron.schedule(
  'send-daily-digest',
  '0 8 * * *',
  $$ select net.http_post(
       url := 'https://your-project.supabase.co/functions/v1/send-digest',
       headers := jsonb_build_object('Authorization', 'Bearer <token>')
     ) $$
);
```

## 86: What are database webhooks?

Database webhooks send an HTTP request to a URL when rows change in a table. Supabase builds them on the pg_net extension, which makes the call from inside Postgres. Use them to notify another service when a record is created or updated.

## 87: How do you add an index to speed up a query?

Create an index on the columns used in filters, joins and order by clauses. A btree index is the default and works for equality and ranges. Check the effect with explain analyze before and after.

```sql
create index posts_created_at_idx on public.posts (created_at desc);

explain analyze
select * from public.posts order by created_at desc limit 20;
```

## 88: How do you use the secret key in a Node.js backend?

Store the key in an environment variable on the server and create a client once at startup. Do not forward end user requests with this client, because it skips RLS. For user requests, use a client that carries the user's token instead.

```javascript
import { createClient } from "@supabase/supabase-js";

export const adminClient = createClient(
  process.env.SUPABASE_URL,
  process.env.SUPABASE_SECRET_KEY,
  { auth: { persistSession: false, autoRefreshToken: false } },
);
```

## 89: How do you replace an existing file during upload?

Pass upsert set to true in the upload options. Without it, uploading to a path that already exists returns an error. The file is replaced at the same path, so any signed or public URL that points to it shows the new content.

```javascript
const { error } = await supabase.storage
  .from("avatars")
  .upload(`${userId}/photo.png`, file, { upsert: true });
```

## 90: How do you resize an image served from Storage?

Pass a transform option to getPublicUrl or createSignedUrl with width, height and resize settings. Supabase resizes the image on the fly and caches the result. Image transformations are a paid feature on some plans, so check the pricing page before you rely on them.

```javascript
const { data } = supabase.storage
  .from("avatars")
  .getPublicUrl(`${userId}/photo.png`, {
    transform: { width: 200, height: 200, resize: "cover" },
  });
```

## 91: How do you run several writes in one transaction with supabase-js?

supabase-js sends each call as its own HTTP request, so it cannot wrap several calls in one transaction. Put the writes in a Postgres function, which runs in one transaction, and call it with rpc. If any step fails, the whole function is rolled back.

```sql
create function public.place_order(p_user uuid, p_item int, p_qty int)
returns uuid
language plpgsql
as $$
declare
  new_order uuid;
begin
  insert into public.orders (user_id) values (p_user) returning id into new_order;
  insert into public.order_items (order_id, item_id, qty)
  values (new_order, p_item, p_qty);
  return new_order;
end;
$$;
```

## 92: How do you paginate results?

Use range with a start index and an end index, both inclusive. Page 1 with 20 rows per page is range(0, 19). Ask for the total with count exact when the UI needs page numbers.

```javascript
const page = 2;
const pageSize = 20;
const from = page * pageSize;
const to = from + pageSize - 1;

const { data, error } = await supabase
  .from("posts")
  .select("*")
  .order("id")
  .range(from, to);
```

## 93: How do you filter by a field of a related table?

Add !inner after the related table name in the select. This turns the join into an inner join, so rows without a match are removed. Then you can filter on the related column with dot notation.

```javascript
const { data, error } = await supabase
  .from("posts")
  .select("title, author:profiles!inner(display_name, country)")
  .eq("author.country", "GE");
```

## 94: How do you reset a user's password?

Call resetPasswordForEmail with the email and a redirect URL. The user clicks the link, lands on your page with a recovery session, and then calls updateUser with the new password. Keep the reset page on your own domain.

```javascript
await supabase.auth.resetPasswordForEmail("ana@example.com", {
  redirectTo: "https://app.example.com/reset-password",
});

// on the reset page
await supabase.auth.updateUser({ password: "a-new-long-password" });
```

## 95: How do you protect a server route with the user's session?

In a server route or middleware, create a client that reads the user's cookies or the Authorization header, then call getUser. If there is no user, return 401 before the route runs any query. Avoid trusting getSession on the server for this check.

## 96: How do you test your RLS policies?

Run queries as a role and with a JWT claim set. Use set role authenticated, and set request.jwt.claims with set_config to the user's id. Then select from the table and check the rows that come back. Wrap these tests in a transaction and roll them back.

```sql
begin;
set local role authenticated;
select set_config('request.jwt.claims', '{"sub": "11111111-1111-1111-1111-111111111111"}', true);

select * from public.todos;

rollback;
```

## 97: How does the Supabase REST API differ from a direct Postgres connection?

The REST API is PostgREST over HTTP, so it applies roles and RLS for each request from the JWT. A direct Postgres connection with a connection string runs as the role in that string, which is usually postgres and bypasses RLS. Use the REST API for browser and mobile clients, and direct connections for migrations, backups and backends that need full SQL features.

## 98: How do you use Supabase with an ORM such as Prisma?

Use the connection string from the dashboard that goes through the pooler, usually on port 6543 in transaction mode. ORMs often open many connections, so the pooler keeps Postgres from running out. Use a second connection string on port 5432 for migrations, because migration tools need session features.

## 99: What is the Supabase Auth admin API?

It is a set of methods on supabase.auth.admin, such as createUser, listUsers, updateUserById and deleteUser. You can call them only with the secret key, on a server. Use them for tasks such as creating users from an import or banning an account.

```javascript
const { data, error } = await adminClient.auth.admin.createUser({
  email: "ana@example.com",
  email_confirm: true,
});
```

## 100: How do you get the logs for an API request?

Open the Logs Explorer in the dashboard, pick the API, Postgres, Auth or Edge Function source, and filter by status or time. Each row shows the request path and the response status. Use the logs first when a request returns an error that is hard to explain from the client side.

# Advanced Questions (101-150)

## 101: How does a request get from PostgREST to Postgres and RLS?

PostgREST reads the JWT from the Authorization header, checks its signature, and then opens a transaction. It sets the role from the token's role claim, stores the claims in a setting that auth.jwt() reads, and runs your query. RLS policies then apply to that role, so the database enforces access even if the client code has a bug.

## 102: How are the JWT claims passed into Postgres?

PostgREST runs set_config for the request, storing the full claim set in the request.jwt.claims setting and the role in request.jwt.claim.role. Functions such as auth.uid() and auth.jwt() read these settings. Because the settings are per transaction, one request cannot see the claims of another request.

## 103: What are JWT signing keys in Supabase?

Supabase used a shared secret to sign access tokens, so anyone who could verify a token could also forge one. JWT signing keys move signing to asymmetric keys, usually ES256 or RS256, and publish the public key in a JWKS endpoint. Other services can verify tokens without holding a secret that can mint them.

## 104: Why did Supabase introduce publishable and secret keys?

The old anon and service_role keys were long lived JWTs, which made rotation hard and made the keys look like user tokens. The new keys are opaque strings that map to a role on the server. They can be rotated without changing the JWT secret, and each key can be revoked on its own.

## 105: What is Supavisor and which pool mode should you use?

Supavisor is the connection pooler Supabase runs in front of Postgres. Transaction mode gives each query a connection for a short time, so many clients can share a few server connections. Session mode keeps one connection per client, which is needed for prepared statements, advisory locks and some migration tools.

## 106: Why do serverless functions run out of Postgres connections?

Each serverless instance may open its own connection pool, so a traffic spike can open hundreds of connections. Postgres has a fixed connection limit, and each one uses memory. Route the functions through the transaction mode pooler, keep the pool size at one or two per instance, and close connections when the work is done.

## 107: When would you choose a direct connection over the pooler?

A direct connection on port 5432 supports every Postgres feature, such as session settings, LISTEN and NOTIFY and long migrations. Use it from a single long running server or a migration job. Some networks only support IPv6 for direct connections, so check whether your host needs the IPv4 add-on.

## 108: How would you design RLS for a multi tenant app?

Add a tenant id column to each table, and keep a membership table that maps users to tenants. Write a helper function that returns true when the current user belongs to the row's tenant. Use that function in every policy, mark it stable, and index both the tenant id and the membership columns.

```sql
create function public.is_member(tenant uuid)
returns boolean
language sql
stable
security definer
set search_path = ''
as $$
  select exists (
    select 1 from public.memberships m
    where m.tenant_id = tenant and m.user_id = auth.uid()
  );
$$;

create policy "members read tenant projects"
on public.projects
for select
to authenticated
using (public.is_member(tenant_id));
```

## 109: What are the risks of security definer functions and how do you lock them down?

A security definer function runs with its owner's rights, so a bug in it can expose data the caller should not see. By default, Postgres grants execute to public, so every role can call it. Revoke execute from public and grant it only to the roles that need it. Also set search_path, validate every input, and check auth.uid() before the function writes anything.

```sql
revoke execute on function public.place_order(uuid, int, int) from public;
grant execute on function public.place_order(uuid, int, int) to authenticated;
```

## 110: How does Postgres Changes apply RLS?

Realtime checks each change against the RLS policies for the subscriber. A client receives a row only if its role can select that row. This is correct, but it has a cost, because Realtime runs the check for every subscriber on each change. On tables with many subscribers and heavy writes, this can slow down delivery.

## 111: When would you use Broadcast instead of Postgres Changes?

Postgres Changes ties every message to a row change, so it can be slow for high volume updates and each subscriber makes a check. Broadcast sends a message to the channel without touching a table, which suits chat, cursor and game updates. Save the important state with a normal insert or update, and send the fast updates with Broadcast.

## 112: Why does a delete event sometimes show no old values?

By default, Postgres only puts the primary key in the old row for update and delete. To get the full old row, set the table's replica identity to full. The change costs more disk space in the write ahead log, so turn it on only for tables that need it.

```sql
alter table public.todos replica identity full;
```

## 113: How do you deal with duplicate or out of order Realtime events?

Realtime does not promise exact order or delivery once, so the client must handle both. Store the last seen updated_at or a version number for each row, and ignore events older than that. Re-fetch the row after a reconnect, because events sent while the socket was down are lost.

## 114: How do you add a NOT NULL column to a large table safely?

Add the column as nullable first, so Postgres does not rewrite the table. Backfill the values in small batches. Then add a CHECK constraint that the column is not null, using NOT VALID so the table is not scanned while the lock is held, and validate it in a separate step. Postgres 12 and later can use the validated check to set the column to NOT NULL without a full rescan. Deploy the app code that writes the column before the constraint is enforced.

```sql
alter table public.orders add column currency text;

update public.orders set currency = 'USD'
where id in (select id from public.orders where currency is null limit 5000);

alter table public.orders
add constraint orders_currency_not_null check (currency is not null) not valid;

alter table public.orders validate constraint orders_currency_not_null;
```

## 115: How do you make schema changes without downtime?

Use the expand and contract pattern. First add the new column or table, and make the app write to both old and new places. Then backfill, switch reads to the new place, and remove the old column in a later release. Each step is a separate migration, so you can roll back the app without losing data.

## 116: How do you back up and restore a Supabase database?

Paid plans include daily backups, and some include point in time recovery, which lets you restore to a chosen second. For your own copy, run pg_dump against the direct connection string, and restore with pg_restore or psql. Test the restore on a separate project, because a backup you have never restored is not proven.

```bash
pg_dump "$DIRECT_DB_URL" --format=custom --file=backup.dump
pg_restore --clean --no-owner --dbname "$TARGET_DB_URL" backup.dump
```

## 117: What are read replicas and when do you use them?

Read replicas are copies of your database that receive changes from the primary, with a small delay. Your app can send read only queries to a replica to lower the load on the main database. Use them for reports or heavy reads, and not for reads that must see the latest write, such as the value a user just saved.

## 118: How do you find and fix a slow query?

Start with the Query Performance report in the dashboard, which uses pg_stat_statements to list the slowest queries. Run explain analyze on the query to see if Postgres scans the whole table. Add an index on the filter columns, or rewrite the query so it can use one.

```sql
explain (analyze, buffers)
select * from public.posts
where author_id = 'b3c1a2f4-0000-0000-0000-000000000000'
order by created_at desc
limit 20;
```

## 119: When do you use GIN or GiST indexes instead of btree?

Btree works for equality and ranges on plain values. GIN suits values that hold many items, such as jsonb, arrays and tsvector full text search columns. GiST suits geometric data and some range and nearest neighbor queries. Pick the index type that matches the operator in your query.

## 120: How would you add rate limiting to an Edge Function?

Keep a counter table keyed by user id and time window, and update it in one step with an upsert. Check the count before doing the work, and return 429 when the limit is reached. Put this logic in a Postgres function so the check and the update happen in one call, which avoids race conditions between requests.

```sql
create function public.hit_rate_limit(p_key text, p_window timestamptz, p_limit int)
returns boolean
language plpgsql
as $$
declare
  current_count int;
begin
  insert into public.rate_limits (key, window_start, hits)
  values (p_key, p_window, 1)
  on conflict (key, window_start)
  do update set hits = public.rate_limits.hits + 1
  returning hits into current_count;

  return current_count <= p_limit;
end;
$$;
```

## 121: How do you make a webhook handler idempotent?

Services such as Stripe can send the same event more than once. Store each event id in a table with a unique constraint, and insert the id before you run the work. If the insert fails with a unique violation, the event was already handled, so return 200 without running the work again.

## 122: How does the Edge Functions runtime differ from Node.js?

Edge Functions run on Deno and use web standard APIs such as fetch, Request, Response and crypto. Node built-ins are available through the node: prefix, and npm packages can be loaded with the npm: specifier. The runtime has CPU time and memory limits, and it is not a full server, so long jobs and file system work need other tools.

## 123: How do you run work after the response is sent in an Edge Function?

Use EdgeRuntime.waitUntil with a promise. The response returns to the caller right away, and the runtime keeps the promise running in the background for a limited time. Use it for logging or sending an email, but not for work the caller needs to see the result of.

```typescript
Deno.serve(async (req) => {
  const payload = await req.json();

  EdgeRuntime.waitUntil(sendAuditEvent(payload));

  return new Response("accepted", { status: 202 });
});

async function sendAuditEvent(payload: unknown) {
  await fetch("https://audit.example.com/events", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(payload),
  });
}
```

## 124: What is pgmq and how would you use it for background jobs?

pgmq is a Postgres extension that adds message queues to the database. You send a message with pgmq.send, read a batch with pgmq.read, and delete it with pgmq.delete once the work is done. A cron job or Edge Function can read the queue, so jobs survive restarts and stay in the same transaction as your data.

## 125: How do you keep private files safe at scale?

Keep the bucket private, write RLS policies on storage.objects that check the path and the user, and hand out signed URLs with short lives. Avoid listing folders from the client, because it exposes file names. Store file metadata in a table with its own RLS, and check it before you create a signed URL.

## 126: How do you upload large files that can resume after a failure?

Storage supports resumable uploads with the TUS protocol. The client splits the file into chunks, and if the network drops, it can continue from the last chunk instead of starting over. The standard upload call is fine for small files, while large files should use the resumable endpoint with the tus-js-client library.

## 127: How would you build an audit log of changes?

Create an audit table, then write a trigger function that inserts the old row, the new row, the operation and auth.uid() on each change. Use security definer so the trigger can always write, and revoke direct write access to the audit table from the API roles. Keep the audit table append only, and add RLS so only admins can read it.

## 128: How does supabase-js refresh a user's session?

The client stores the access and refresh tokens, and autoRefreshToken is on by default. Before the access token expires, the client uses the refresh token to get a new one and fires a TOKEN_REFRESHED event. Requests made during a refresh wait for the new token, so apps should listen to onAuthStateChange rather than reading the token once.

## 129: How do you audit a Supabase project for security problems?

Use the Security Advisor and the Performance Advisor in the dashboard. They flag tables without RLS, views that skip RLS, functions with mutable search paths and missing indexes. Also test policies with real roles and claims, and check that no secret key is in client code or in public repositories.

## 130: How do you add multi factor authentication with TOTP?

Call auth.mfa.enroll with the factor type totp to get a QR code and a secret. The user adds it to an authenticator app, then you call challenge and verify with the six digit code. Until the user verifies the factor, it is not active, and the session needs the aal2 level to pass policies that require MFA.

```javascript
const { data, error } = await supabase.auth.mfa.enroll({
  factorType: "totp",
  friendlyName: "Work phone",
});

const { data: challenge } = await supabase.auth.mfa.challenge({
  factorId: data.id,
});

await supabase.auth.mfa.verify({
  factorId: data.id,
  challengeId: challenge.id,
  code: "123456",
});
```

## 131: How does the GraphQL endpoint work in Supabase?

Supabase exposes GraphQL through the pg_graphql extension, which builds a schema from your tables and their foreign keys. Requests go to the /graphql/v1 path, and RLS still applies because the request runs as the same role. It is a good fit when the frontend already uses GraphQL, but the REST API covers most app needs.

## 132: When would you use a database function instead of an Edge Function?

Database functions run next to the data, so they avoid network hops and keep multi step writes in one transaction. Edge Functions suit work outside the database, such as calling a payment API, sending email or working with files. Put data rules in SQL where possible, and use Edge Functions for external calls.

## 133: How do you manage local, staging and production environments?

Keep the schema in migrations and the settings in supabase/config.toml. Use one Supabase project per environment, or use Supabase Branching to create a preview database from a pull request. Set environment variables and secrets per environment, and never reuse production keys in local tests.

## 134: How would you run migrations from a CI pipeline?

Run the CLI in the pipeline with an access token and the project ref stored as CI secrets. Start with a lint or diff check, then run supabase db push against the staging project, run tests, and only then push to production. Require a manual approval step before the production push.

```bash
supabase link --project-ref "$SUPABASE_PROJECT_REF"
supabase db push --include-all
```

## 135: What is schema drift and how do you prevent it?

Schema drift happens when the live database differs from the migration files, usually because someone edited the schema in the dashboard. It breaks new environments and makes deploys unpredictable. Prevent it by making every change in a migration, using supabase db diff to capture manual edits, and running db diff in CI to catch new drift.

## 136: What are the limits of pg_net for outgoing HTTP calls?

pg_net sends HTTP requests from Postgres asynchronously. The response is stored in a table, so the query that made the call does not wait for it. Requests are queued and sent by a background worker, so you must check the response table for failures, and very large or slow calls can fill the queue.

## 137: How does Realtime authorization work for Broadcast and Presence?

For private channels, Realtime checks RLS policies on the realtime.messages table when a client joins or sends. Policies can read the topic name and the user's claims, so a policy can allow a user to join only a room they belong to. Without a policy, the join is denied, so every private channel needs explicit rules.

```sql
create policy "members join room"
on realtime.messages
for select
to authenticated
using (
  realtime.topic() like 'room:%'
  and exists (
    select 1 from public.room_members m
    where m.user_id = (select auth.uid())
      and 'room:' || m.room_id::text = realtime.topic()
  )
);
```

## 138: How do you rank full text search results across several columns?

Build a tsvector for each column and give it a weight with setweight, where A is the most important and D the least. Combine them with the || operator, index the result with GIN, and sort with ts_rank. This lets a match in the title count more than a match in the body.

```sql
alter table public.articles add column search tsvector generated always as (
  setweight(to_tsvector('english', coalesce(title, '')), 'A') ||
  setweight(to_tsvector('english', coalesce(body, '')), 'B')
) stored;

create index articles_search_idx on public.articles using gin (search);
```

## 139: How do you send reliable events from the database with an outbox table?

Write the event to an outbox table in the same transaction as the business change, so the event is saved only when the change commits. A worker, such as a pg_cron job or an Edge Function, reads unsent rows, delivers them, and marks them as sent. Because delivery can repeat, the receiver must handle duplicates.

## 140: How do you scale vector search with an HNSW index?

Create an HNSW index on the embedding column with the distance operator your queries use, such as vector_cosine_ops. HNSW gives fast approximate nearest neighbor results with good recall, and it can be built while the table grows. Tune the search with hnsw.ef_search and check recall against an exact scan on a sample.

```sql
create index documents_embedding_idx
on public.documents
using hnsw (embedding vector_cosine_ops);
```

## 141: How do you reduce cold starts for Edge Functions?

Keep the function small, and avoid large dependencies that load at startup. Import only the modules the request path uses, and cache clients in module scope so they are reused across requests in the same instance. Measure the first request after a deploy, since cold start time depends on the code size and the runtime.

## 142: How do you handle long running work in an Edge Function?

Edge Functions have a wall clock limit and a CPU time limit, so long jobs can be cut off. Split the work into smaller steps, store progress in a table, and let a scheduled job or queue continue the work. Use waitUntil only for short background tasks that can finish in the time limit.

## 143: How do you model Storage access with metadata in tables?

Storage controls the bytes, but your app often needs to know who owns a file, which project it belongs to and its status. Keep a files table with the storage path, owner id and project id, and give it RLS. Check that table before creating a signed URL, and write the path to the table in the same flow as the upload.

## 144: How do you paginate large tables without offset?

Use keyset pagination. Sort by a unique, indexed column and pass the last value from the previous page as the cursor. The next query filters for rows after that value, so Postgres reads only the rows it needs. Offset pagination gets slower as the offset grows, because Postgres still reads and skips the earlier rows.

```javascript
const { data, error } = await supabase
  .from("events")
  .select("id, created_at, name")
  .order("created_at", { ascending: false })
  .order("id", { ascending: false })
  .lt("created_at", lastSeen.created_at)
  .limit(20);
```

## 145: How would you scale a chat app that handles many messages?

Store messages in a table indexed by room and time, and load them with keyset pagination. Use Broadcast for live delivery to users in the room, and save each message with an insert so history survives reconnects. For very large volumes, partition the table by time and archive old partitions.

## 146: What is the risk of a view that bypasses RLS and how do you fix it?

A view runs with its owner's rights by default, so it can return rows that the caller cannot read directly. Postgres 15 added the security_invoker option, which makes the view check permissions as the caller. Set it on every view that exposes table data, and review views in the Security Advisor.

```sql
create view public.my_todos
with (security_invoker = true)
as select id, title, done from public.todos;
```

## 147: How do you test a Supabase project in CI?

Start a local stack with supabase start in the CI job, then run migrations with db reset. Write database tests with pgTAP in the supabase/tests folder and run them with supabase test db. Add app tests that call the local API with test users, so RLS is checked end to end.

```bash
supabase start
supabase db reset
supabase test db
```

## 148: How would you move an app from Firebase to Supabase?

Start by mapping the data model, since Firestore documents often become normalized tables with foreign keys. Move users with a script that uses the Auth admin API, and plan for password hashes, which may need a reset flow. Then replace Firestore listeners with Realtime, and write RLS policies to match the Firestore security rules, testing each one with real roles.

## 149: How do you monitor a Supabase project in production?

Use the Logs Explorer for API, Postgres, Auth and Edge Function logs, and the usage pages for database size, connections and bandwidth. Set up log drains to send logs to your own tool if you need long retention. Add alerts on error rates in your app, because platform metrics alone do not show a broken feature.

## 150: A user says a query returns no rows. How do you debug it?

Check first that the user is signed in and that the request carries the right token. Next, run the same query as the authenticated role with the user's claims, as in the RLS test example, and see if the policy filters the rows. Then check grants, the row values, and whether a view or function behaves differently from the table.
