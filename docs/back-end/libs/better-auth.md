# Better Auth Interview Questions and Answers

_Last updated: December 11, 2026_

This file has 150 questions about Better Auth: 50 easy, 50 moderate and 50 advanced. The answers target Better Auth 1.x, the current stable line on npm (1.7.x at the time of writing), and they use the current option and client names. Examples use JavaScript and Node.js, with TypeScript where the types matter.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Better Auth?](#1-what-is-better-auth)
- [2: Why would you pick Better Auth over a hosted auth service?](#2-why-would-you-pick-better-auth-over-a-hosted-auth-service)
- [3: How do you install Better Auth?](#3-how-do-you-install-better-auth)
- [4: Where does the Better Auth config file usually live, and what should it export?](#4-where-does-the-better-auth-config-file-usually-live-and-what-should-it-export)
- [5: What does the betterAuth function take?](#5-what-does-the-betterauth-function-take)
- [6: How do you turn on email and password sign-in?](#6-how-do-you-turn-on-email-and-password-sign-in)
- [7: Which database options does Better Auth accept?](#7-which-database-options-does-better-auth-accept)
- [8: How do you set up a Postgres database with the pg Pool?](#8-how-do-you-set-up-a-postgres-database-with-the-pg-pool)
- [9: How do you use the Drizzle adapter?](#9-how-do-you-use-the-drizzle-adapter)
- [10: How do you use the Prisma adapter?](#10-how-do-you-use-the-prisma-adapter)
- [11: How do you use the MongoDB adapter?](#11-how-do-you-use-the-mongodb-adapter)
- [12: What does the CLI generate command do?](#12-what-does-the-cli-generate-command-do)
- [13: What does the CLI migrate command do?](#13-what-does-the-cli-migrate-command-do)
- [14: Which tables does the core schema contain?](#14-which-tables-does-the-core-schema-contain)
- [15: What does the user table store?](#15-what-does-the-user-table-store)
- [16: What does the session table store?](#16-what-does-the-session-table-store)
- [17: What does the account table store?](#17-what-does-the-account-table-store)
- [18: What is the verification table for?](#18-what-is-the-verification-table-for)
- [19: How do you mount the Better Auth handler in a Next.js App Router project?](#19-how-do-you-mount-the-better-auth-handler-in-a-nextjs-app-router-project)
- [20: How do you mount the Better Auth handler in Express?](#20-how-do-you-mount-the-better-auth-handler-in-express)
- [21: How do you mount the Better Auth handler in Hono?](#21-how-do-you-mount-the-better-auth-handler-in-hono)
- [22: What does createAuthClient do?](#22-what-does-createauthclient-do)
- [23: Which import path do you use for the React client?](#23-which-import-path-do-you-use-for-the-react-client)
- [24: How do you sign a user up with email and password on the client?](#24-how-do-you-sign-a-user-up-with-email-and-password-on-the-client)
- [25: How do you sign a user in with email and password on the client?](#25-how-do-you-sign-a-user-in-with-email-and-password-on-the-client)
- [26: How do you sign a user out on the client?](#26-how-do-you-sign-a-user-out-on-the-client)
- [27: What does the useSession hook return?](#27-what-does-the-usesession-hook-return)
- [28: How do you read the session on the server with auth.api.getSession?](#28-how-do-you-read-the-session-on-the-server-with-authapigetsession)
- [29: How do you get the session on the client without React?](#29-how-do-you-get-the-session-on-the-client-without-react)
- [30: What do the baseURL and secret options do?](#30-what-do-the-baseurl-and-secret-options-do)
- [31: What is the default auth base path?](#31-what-is-the-default-auth-base-path)
- [32: What does minPasswordLength do?](#32-what-does-minpasswordlength-do)
- [33: What is the default session lifetime?](#33-what-is-the-default-session-lifetime)
- [34: Which sign-in providers does Better Auth support?](#34-which-sign-in-providers-does-better-auth-support)
- [35: What callback URL do you register with a social provider?](#35-what-callback-url-do-you-register-with-a-social-provider)
- [36: What is the difference between authClient and auth.api?](#36-what-is-the-difference-between-authclient-and-authapi)
- [37: What does callbackURL do in a client call?](#37-what-does-callbackurl-do-in-a-client-call)
- [38: How do you sign a user in from the server?](#38-how-do-you-sign-a-user-in-from-the-server)
- [39: How do you get the current user id on the server?](#39-how-do-you-get-the-current-user-id-on-the-server)
- [40: What is the secret used for?](#40-what-is-the-secret-used-for)
- [41: What does the session object contain?](#41-what-does-the-session-object-contain)
- [42: What is the difference between data and error in a client result?](#42-what-is-the-difference-between-data-and-error-in-a-client-result)
- [43: What is a plugin in Better Auth?](#43-what-is-a-plugin-in-better-auth)
- [44: What is a database adapter in Better Auth?](#44-what-is-a-database-adapter-in-better-auth)
- [45: What do ipAddress and userAgent on a session help with?](#45-what-do-ipaddress-and-useragent-on-a-session-help-with)
- [46: How do you sign a user out on the server?](#46-how-do-you-sign-a-user-out-on-the-server)
- [47: What does the Set-Cookie header in a sign in response do?](#47-what-does-the-set-cookie-header-in-a-sign-in-response-do)
- [48: How do you update the user name or image from the client?](#48-how-do-you-update-the-user-name-or-image-from-the-client)
- [49: What is a typical folder layout for a Better Auth project?](#49-what-is-a-typical-folder-layout-for-a-better-auth-project)
- [50: How does the handler relate to the client baseURL?](#50-how-does-the-handler-relate-to-the-client-baseurl)

### Moderate Questions (51-100)

- [51: How do you turn on email verification?](#51-how-do-you-turn-on-email-verification)
- [52: How do you block sign in until the email is verified?](#52-how-do-you-block-sign-in-until-the-email-is-verified)
- [53: How do you resend a verification email from the client?](#53-how-do-you-resend-a-verification-email-from-the-client)
- [54: How do you set up a password reset email?](#54-how-do-you-set-up-a-password-reset-email)
- [55: How does the client run the password reset flow?](#55-how-does-the-client-run-the-password-reset-flow)
- [56: How do you add GitHub sign-in?](#56-how-do-you-add-github-sign-in)
- [57: How do you start a social sign-in from the client?](#57-how-do-you-start-a-social-sign-in-from-the-client)
- [58: How do you link another social account to a signed in user?](#58-how-do-you-link-another-social-account-to-a-signed-in-user)
- [59: What is account linking and how do you enable it?](#59-what-is-account-linking-and-how-do-you-enable-it)
- [60: What does trustedProviders do in account linking?](#60-what-does-trustedproviders-do-in-account-linking)
- [61: How does the session expiry get extended?](#61-how-does-the-session-expiry-get-extended)
- [62: What does freshAge control?](#62-what-does-freshage-control)
- [63: What is a fresh session and why does it matter?](#63-what-is-a-fresh-session-and-why-does-it-matter)
- [64: How do you turn on the cookie cache?](#64-how-do-you-turn-on-the-cookie-cache)
- [65: What do the cookie cache strategies compact, jwt and jwe mean?](#65-what-do-the-cookie-cache-strategies-compact-jwt-and-jwe-mean)
- [66: When would you pass disableCookieCache?](#66-when-would-you-pass-disablecookiecache)
- [67: How do you set up secondary storage with Redis?](#67-how-do-you-set-up-secondary-storage-with-redis)
- [68: What does session.storeSessionInDatabase do?](#68-what-does-sessionstoresessionindatabase-do)
- [69: How do you list and revoke sessions on the client?](#69-how-do-you-list-and-revoke-sessions-on-the-client)
- [70: How does a signed in user change their password?](#70-how-does-a-signed-in-user-change-their-password)
- [71: How do you add two-factor authentication?](#71-how-do-you-add-two-factor-authentication)
- [72: How do you enable and verify a TOTP code?](#72-how-do-you-enable-and-verify-a-totp-code)
- [73: How does the magicLink plugin work?](#73-how-does-the-magiclink-plugin-work)
- [74: How does the emailOTP plugin work?](#74-how-does-the-emailotp-plugin-work)
- [75: How do you use the username plugin?](#75-how-do-you-use-the-username-plugin)
- [76: How do you use the bearer plugin for mobile or API clients?](#76-how-do-you-use-the-bearer-plugin-for-mobile-or-api-clients)
- [77: How do you set up the apiKey plugin?](#77-how-do-you-set-up-the-apikey-plugin)
- [78: What can the multiSession plugin do?](#78-what-can-the-multisession-plugin-do)
- [79: How do you set up the admin plugin?](#79-how-do-you-set-up-the-admin-plugin)
- [80: What does the organization plugin add?](#80-what-does-the-organization-plugin-add)
- [81: How do you use the passkey plugin?](#81-how-do-you-use-the-passkey-plugin)
- [82: How do you issue JSON Web Tokens with the jwt plugin?](#82-how-do-you-issue-json-web-tokens-with-the-jwt-plugin)
- [83: How do you configure rate limiting?](#83-how-do-you-configure-rate-limiting)
- [84: What does trustedOrigins do?](#84-what-does-trustedorigins-do)
- [85: How do you write a before hook?](#85-how-do-you-write-a-before-hook)
- [86: How do you write an after hook?](#86-how-do-you-write-an-after-hook)
- [87: What are databaseHooks and when do you use them?](#87-what-are-databasehooks-and-when-do-you-use-them)
- [88: How do you protect a Next.js route with middleware?](#88-how-do-you-protect-a-nextjs-route-with-middleware)
- [89: Why is a cookie check in middleware not enough on its own?](#89-why-is-a-cookie-check-in-middleware-not-enough-on-its-own)
- [90: How do you protect data in a Server Component or Route Handler?](#90-how-do-you-protect-data-in-a-server-component-or-route-handler)
- [91: How do you protect a server action?](#91-how-do-you-protect-a-server-action)
- [92: How do you get the server Session type with $Infer?](#92-how-do-you-get-the-server-session-type-with-infer)
- [93: How do you get client-side types with $Infer?](#93-how-do-you-get-client-side-types-with-infer)
- [94: How do you add custom user fields with additionalFields?](#94-how-do-you-add-custom-user-fields-with-additionalfields)
- [95: What does input: false do on a custom field?](#95-what-does-input-false-do-on-a-custom-field)
- [96: How do you map provider profile data into a custom field?](#96-how-do-you-map-provider-profile-data-into-a-custom-field)
- [97: How do you pass custom fields during sign up?](#97-how-do-you-pass-custom-fields-during-sign-up)
- [98: How do you rename tables or columns?](#98-how-do-you-rename-tables-or-columns)
- [99: What happens to the plugin tables when you run generate or migrate again?](#99-what-happens-to-the-plugin-tables-when-you-run-generate-or-migrate-again)
- [100: How do you use your own password hashing function?](#100-how-do-you-use-your-own-password-hashing-function)

### Advanced Questions (101-150)

- [101: How are session tokens stored in the browser?](#101-how-are-session-tokens-stored-in-the-browser)
- [102: How does Better Auth hash passwords by default?](#102-how-does-better-auth-hash-passwords-by-default)
- [103: How does the signed cookie cache avoid database reads, and what does it cost?](#103-how-does-the-signed-cookie-cache-avoid-database-reads-and-what-does-it-cost)
- [104: How does the adapter layer map models to tables?](#104-how-does-the-adapter-layer-map-models-to-tables)
- [105: How do the ORM adapters differ when it comes to schema changes?](#105-how-do-the-orm-adapters-differ-when-it-comes-to-schema-changes)
- [106: How do you keep multi-step writes atomic inside hooks?](#106-how-do-you-keep-multi-step-writes-atomic-inside-hooks)
- [107: How do you run Better Auth across several app instances?](#107-how-do-you-run-better-auth-across-several-app-instances)
- [108: How does rate limiting choose the key for each client?](#108-how-does-rate-limiting-choose-the-key-for-each-client)
- [109: How do you configure trusted proxies behind a load balancer?](#109-how-do-you-configure-trusted-proxies-behind-a-load-balancer)
- [110: How does Better Auth protect against cross-site request forgery?](#110-how-does-better-auth-protect-against-cross-site-request-forgery)
- [111: How do you share the session cookie across subdomains?](#111-how-do-you-share-the-session-cookie-across-subdomains)
- [112: How do SameSite settings affect cross-site requests?](#112-how-do-samesite-settings-affect-cross-site-requests)
- [113: What breaks if you change the secret in production?](#113-what-breaks-if-you-change-the-secret-in-production)
- [114: How do you protect sign in from brute force attacks?](#114-how-do-you-protect-sign-in-from-brute-force-attacks)
- [115: How do you avoid user enumeration on sign up and password reset?](#115-how-do-you-avoid-user-enumeration-on-sign-up-and-password-reset)
- [116: How should verification tokens be protected from replay?](#116-how-should-verification-tokens-be-protected-from-replay)
- [117: How do you detect a possible session hijack?](#117-how-do-you-detect-a-possible-session-hijack)
- [118: How do OAuth state and PKCE protect social sign-in?](#118-how-do-oauth-state-and-pkce-protect-social-sign-in)
- [119: Why do two sign in methods collide on the same email?](#119-why-do-two-sign-in-methods-collide-on-the-same-email)
- [120: How do you separate authentication from authorization?](#120-how-do-you-separate-authentication-from-authorization)
- [121: How do you build role-based access with the admin plugin?](#121-how-do-you-build-role-based-access-with-the-admin-plugin)
- [122: How do you design organization-scoped permissions?](#122-how-do-you-design-organization-scoped-permissions)
- [123: How does key rotation work with the jwt plugin?](#123-how-does-key-rotation-work-with-the-jwt-plugin)
- [124: How do you verify a Better Auth JWT in a separate Express API?](#124-how-do-you-verify-a-better-auth-jwt-in-a-separate-express-api)
- [125: How do you handle bearer tokens securely in a mobile app?](#125-how-do-you-handle-bearer-tokens-securely-in-a-mobile-app)
- [126: How do you use API keys for machine access and rotate them?](#126-how-do-you-use-api-keys-for-machine-access-and-rotate-them)
- [127: How do you invalidate sessions after a password change or a compromise?](#127-how-do-you-invalidate-sessions-after-a-password-change-or-a-compromise)
- [128: How do you handle logout across several regions?](#128-how-do-you-handle-logout-across-several-regions)
- [129: How do you make logout take effect at once when the cookie cache is on?](#129-how-do-you-make-logout-take-effect-at-once-when-the-cookie-cache-is-on)
- [130: How do you add a custom endpoint with createAuthEndpoint?](#130-how-do-you-add-a-custom-endpoint-with-createauthendpoint)
- [131: How do you write a plugin that needs its own table?](#131-how-do-you-write-a-plugin-that-needs-its-own-table)
- [132: How do you migrate an app from Auth.js (NextAuth) to Better Auth?](#132-how-do-you-migrate-an-app-from-authjs-nextauth-to-better-auth)
- [133: How do you move users who have bcrypt password hashes?](#133-how-do-you-move-users-who-have-bcrypt-password-hashes)
- [134: How do you map NextAuth's accounts table to Better Auth's account table?](#134-how-do-you-map-nextauths-accounts-table-to-better-auths-account-table)
- [135: How do NextAuth callbacks map to Better Auth hooks?](#135-how-do-nextauth-callbacks-map-to-better-auth-hooks)
- [136: How do you test code that calls auth.api.getSession?](#136-how-do-you-test-code-that-calls-authapigetsession)
- [137: How do you write an integration test for sign up and sign in?](#137-how-do-you-write-an-integration-test-for-sign-up-and-sign-in)
- [138: How do you test a protected route with a real session cookie?](#138-how-do-you-test-a-protected-route-with-a-real-session-cookie)
- [139: How do you keep the schema in sync in CI?](#139-how-do-you-keep-the-schema-in-sync-in-ci)
- [140: What should you log and monitor in auth flows?](#140-what-should-you-log-and-monitor-in-auth-flows)
- [141: How do you handle client errors such as invalid credentials and rate limits?](#141-how-do-you-handle-client-errors-such-as-invalid-credentials-and-rate-limits)
- [142: How do you stop Next.js from caching a session read by mistake?](#142-how-do-you-stop-nextjs-from-caching-a-session-read-by-mistake)
- [143: How do you run Better Auth on serverless or edge runtimes?](#143-how-do-you-run-better-auth-on-serverless-or-edge-runtimes)
- [144: How do you send email without blocking sign up?](#144-how-do-you-send-email-without-blocking-sign-up)
- [145: How do you delete an account safely?](#145-how-do-you-delete-an-account-safely)
- [146: How do you design the auth schema for a multi-tenant SaaS?](#146-how-do-you-design-the-auth-schema-for-a-multi-tenant-saas)
- [147: How do you change a user's email address safely?](#147-how-do-you-change-a-users-email-address-safely)
- [148: What are the most common production mistakes with Better Auth?](#148-what-are-the-most-common-production-mistakes-with-better-auth)
- [149: How would you enforce MFA for admins only?](#149-how-would-you-enforce-mfa-for-admins-only)
- [150: How would you design auth for a SaaS with teams, roles, social login and MFA?](#150-how-would-you-design-auth-for-a-saas-with-teams-roles-social-login-and-mfa)

---

# Easy Questions (1-50)

## 1: What is Better Auth?

Better Auth is an open source authentication framework for TypeScript and JavaScript apps. You run it inside your own application, and it stores users, sessions and accounts in your own database. It supports email and password, social sign-in, and a large set of plugins for two-factor auth, passkeys, organizations and more.

## 2: Why would you pick Better Auth over a hosted auth service?

Better Auth runs in your code and your database, so you keep control of user data and you pay no per-user fee. The trade-off is that you own the operational work: secrets, email delivery, migrations and security updates. Teams often choose it when they want full control of the schema and the login flow.

## 3: How do you install Better Auth?

Install the package with npm, pnpm, yarn or bun. The package name is `better-auth`, so the command is `npm install better-auth`.

```bash
npm install better-auth
```

## 4: Where does the Better Auth config file usually live, and what should it export?

The config is usually in `auth.ts` at the project root, or in `lib/`, `utils/`, `src/lib/` or `server/`. It should export the instance, usually as a named export called `auth`. Other files import that instance to mount the handler or to read sessions on the server.

## 5: What does the betterAuth function take?

`betterAuth()` takes one options object. The main keys are `database`, `baseURL`, `secret`, `emailAndPassword`, `socialProviders`, `session`, `user`, `account`, `plugins` and `advanced`. It returns the auth instance.

```js
// lib/auth.js
import { betterAuth } from "better-auth";

export const auth = betterAuth({
  database: /* a database option, see question 7 */ undefined,
  emailAndPassword: { enabled: true },
});
```

## 6: How do you turn on email and password sign-in?

Set `emailAndPassword.enabled` to `true` in the config. Better Auth then adds the sign-up and sign-in endpoints under the auth base path. You still need a database before the endpoints can store users.

```js
export const auth = betterAuth({
  database: pool,
  emailAndPassword: { enabled: true },
});
```

## 7: Which database options does Better Auth accept?

The `database` option accepts a driver instance directly for some databases, or an adapter for an ORM. For SQLite you pass a `better-sqlite3` database, and for Postgres you pass a `pg` `Pool`. For ORMs you call an adapter function such as `drizzleAdapter`, `prismaAdapter` or `mongodbAdapter`.

## 8: How do you set up a Postgres database with the pg Pool?

Create a `Pool` from the `pg` package and pass it to `database`. The built-in Kysely adapter then runs on top of that pool. Keep the connection string in an environment variable.

```js
import { Pool } from "pg";
import { betterAuth } from "better-auth";

export const auth = betterAuth({
  database: new Pool({
    connectionString: process.env.DATABASE_URL,
  }),
});
```

## 9: How do you use the Drizzle adapter?

Import `drizzleAdapter` from `better-auth/adapters/drizzle`, pass your Drizzle `db` instance, and set the `provider` to the database dialect. The provider for Postgres is `"pg"`. Better Auth uses your Drizzle schema tables to read and write its models.

```js
import { betterAuth } from "better-auth";
import { drizzleAdapter } from "better-auth/adapters/drizzle";
import { db } from "./db";

export const auth = betterAuth({
  database: drizzleAdapter(db, { provider: "pg" }),
});
```

## 10: How do you use the Prisma adapter?

Import `prismaAdapter` from `better-auth/adapters/prisma`, pass your `PrismaClient`, and set the `provider` to the database name, such as `"postgresql"`. Better Auth's models must exist in your Prisma schema before the adapter can use them.

```js
import { betterAuth } from "better-auth";
import { prismaAdapter } from "better-auth/adapters/prisma";
import { PrismaClient } from "@prisma/client";

const prisma = new PrismaClient();

export const auth = betterAuth({
  database: prismaAdapter(prisma, { provider: "postgresql" }),
});
```

## 11: How do you use the MongoDB adapter?

Import `mongodbAdapter` from `better-auth/adapters/mongodb`. Pass the database object from your MongoDB client and pass the client as the `client` option. The client option is used for transactions.

```js
import { MongoClient } from "mongodb";
import { betterAuth } from "better-auth";
import { mongodbAdapter } from "better-auth/adapters/mongodb";

const client = new MongoClient(process.env.MONGODB_URI);
const db = client.db();

export const auth = betterAuth({
  database: mongodbAdapter(db, { client }),
});
```

## 12: What does the CLI generate command do?

`npx auth@latest generate` reads your Better Auth config and the plugins you enabled. It writes the schema for your setup: an ORM schema file for Drizzle or Prisma, or a SQL file for the built-in adapter. Run it again whenever you add a plugin or a custom field.

## 13: What does the CLI migrate command do?

`npx auth@latest migrate` creates or updates the tables directly in the database. It works with the built-in Kysely adapter, which covers SQLite, Postgres, MySQL and MSSQL. For Drizzle and Prisma, you use the generated schema with your own migration tool instead.

## 14: Which tables does the core schema contain?

The core schema has four tables: `user`, `session`, `account` and `verification`. Plugins can add more tables or add columns to these tables. Check the generated schema after you add a plugin, because the new tables are only created there.

## 15: What does the user table store?

The `user` table stores one row per person. Its core columns are an `id`, `name`, `email`, `emailVerified`, `image`, `createdAt` and `updatedAt`. Custom fields you add with `additionalFields` become extra columns on this table.

## 16: What does the session table store?

The `session` table stores one row per active login. It holds the session `token`, the `userId`, the `expiresAt` time, and optional `ipAddress` and `userAgent` values. The browser keeps only the token in a cookie, and the server looks up the rest.

## 17: What does the account table store?

The `account` table links a user to each sign-in method. A row exists for the credential password and for each social provider, with the provider id, the account id from that provider, and any tokens the provider returned. One user can have several account rows.

## 18: What is the verification table for?

The `verification` table stores short-lived values such as email verification tokens and password reset tokens. Each row has an identifier, a value, and an expiry time. Better Auth deletes or ignores rows once they expire or are used.

## 19: How do you mount the Better Auth handler in a Next.js App Router project?

Create a catch-all route at `app/api/auth/[...all]/route.ts`. Import the `auth` instance and pass it to `toNextJsHandler` from `better-auth/next-js`. Export the `GET` and `POST` handlers it returns.

```ts
// app/api/auth/[...all]/route.ts
import { auth } from "@/lib/auth";
import { toNextJsHandler } from "better-auth/next-js";

export const { GET, POST } = toNextJsHandler(auth);
```

## 20: How do you mount the Better Auth handler in Express?

Use `toNodeHandler` from `better-auth/node` and mount it on a path that matches the auth base path. In Express 5 the wildcard syntax is `{*any}`. Mount the Better Auth handler before `express.json()`, because Better Auth needs to read the raw request body itself.

```js
import express from "express";
import { toNodeHandler } from "better-auth/node";
import { auth } from "./lib/auth.js";

const app = express();

app.all("/api/auth/{*any}", toNodeHandler(auth));
app.use(express.json());
```

## 21: How do you mount the Better Auth handler in Hono?

Pass the raw request to `auth.handler`. Register the route for both `POST` and `GET` on the `/api/auth/*` path. The handler returns a standard `Response`, so Hono can return it directly.

```js
import { Hono } from "hono";
import { auth } from "./lib/auth.js";

const app = new Hono();

app.on(["POST", "GET"], "/api/auth/*", (c) => auth.handler(c.req.raw));
```

## 22: What does createAuthClient do?

`createAuthClient` builds a typed client that calls your auth endpoints from the browser or another app. You pass the `baseURL` of the server that mounts the handler. The client exposes methods such as `signIn`, `signUp`, `signOut` and `getSession`.

```js
import { createAuthClient } from "better-auth/client";

export const authClient = createAuthClient({
  baseURL: "http://localhost:3000",
});
```

## 23: Which import path do you use for the React client?

Use `better-auth/react` in React apps. It exports `createAuthClient`, and the object it returns also includes hooks such as `useSession`. Other frameworks have their own paths, such as `better-auth/vue` and `better-auth/svelte`.

```tsx
import { createAuthClient } from "better-auth/react";

export const { signIn, signUp, signOut, useSession } = createAuthClient({
  baseURL: "http://localhost:3000",
});
```

## 24: How do you sign a user up with email and password on the client?

Call `authClient.signUp.email` with an object that has `email`, `password` and `name`. The call returns a `{ data, error }` object, so check `error` before you use `data`. On success the server also sets the session cookie, unless you disabled automatic sign-in.

```js
const { data, error } = await authClient.signUp.email({
  email: "user@example.com",
  password: "a-long-password",
  name: "Ada",
});

if (error) {
  console.error(error.message);
}
```

## 25: How do you sign a user in with email and password on the client?

Call `authClient.signIn.email` with `email` and `password`. Like sign up, it returns `{ data, error }`. The session cookie is set by the response, so later calls from the same browser are authenticated.

```js
const { data, error } = await authClient.signIn.email({
  email: "user@example.com",
  password: "a-long-password",
});
```

## 26: How do you sign a user out on the client?

Call `authClient.signOut()`. The server deletes the session row and clears the session cookie. You can pass `fetchOptions` with an `onSuccess` callback to redirect the user after the sign out finishes.

```js
await authClient.signOut({
  fetchOptions: {
    onSuccess: () => {
      window.location.href = "/";
    },
  },
});
```

## 27: What does the useSession hook return?

`useSession()` is a React hook from the client created with `better-auth/react`. It returns an object with `data`, `isPending`, `error` and `refetch`. `data` holds the `session` and `user` objects, or is `null` when nobody is signed in.

```tsx
const { data: session, isPending } = useSession();

if (isPending) return <p>Loading</p>;
if (!session) return <p>Signed out</p>;
return <p>Hello {session.user.name}</p>;
```

## 28: How do you read the session on the server with auth.api.getSession?

Call `auth.api.getSession` and pass the incoming request headers. The headers must contain the session cookie, so the call can find the session row. The method returns the session and user, or `null` when the request is not signed in.

```ts
import { headers } from "next/headers";
import { auth } from "@/lib/auth";

const session = await auth.api.getSession({
  headers: await headers(),
});
```

## 29: How do you get the session on the client without React?

Call `authClient.getSession()`. It makes a request to the server and returns the same `{ data, error }` shape as the other client methods. Use it in vanilla JavaScript, Vue or any place where the React hook does not apply.

```js
const { data } = await authClient.getSession();

if (data) {
  console.log(data.user.email);
}
```

## 30: What do the baseURL and secret options do?

`baseURL` is the public URL of your app, including the protocol and any path prefix, and Better Auth uses it to build callback links. `secret` is the key Better Auth uses to sign cookies and tokens. Set them with the `BETTER_AUTH_URL` and `BETTER_AUTH_SECRET` environment variables, so the code stays free of secrets.

```js
export const auth = betterAuth({
  baseURL: process.env.BETTER_AUTH_URL,
  secret: process.env.BETTER_AUTH_SECRET,
});
```

## 31: What is the default auth base path?

The default base path is `/api/auth`. Every built-in endpoint lives under it, such as `/api/auth/sign-in/email` and `/api/auth/get-session`. You can change it with the `basePath` option when your app uses a different prefix.

## 32: What does minPasswordLength do?

`emailAndPassword.minPasswordLength` sets the shortest password the server accepts on sign up and password change. Better Auth also has a maximum length setting for password input. Keep the minimum at a sensible value, and rely on length rather than complex character rules.

```js
export const auth = betterAuth({
  emailAndPassword: {
    enabled: true,
    minPasswordLength: 12,
  },
});
```

## 33: What is the default session lifetime?

A session lasts seven days by default. The server stores the expiry in the `expiresAt` column of the session row. You change the lifetime with `session.expiresIn`, which takes seconds.

## 34: Which sign-in providers does Better Auth support?

Better Auth supports many OAuth providers under `socialProviders`, including GitHub, Google, Discord and Apple. Each provider has its own key and needs a client id and client secret from that provider. Check the provider list in the official docs before you assume a provider exists, because the list grows over time.

## 35: What callback URL do you register with a social provider?

Register `<baseURL>/api/auth/callback/<provider>`. For GitHub on a local machine this is `http://localhost:3000/api/auth/callback/github`. The provider redirects the user back to that URL after they approve the sign-in, and Better Auth finishes the login there.

## 36: What is the difference between authClient and auth.api?

`authClient` runs in the browser or in another client app and calls your server over HTTP. `auth.api` runs on the server, in the same process as your app, and calls the endpoint functions directly without a network hop. Use `auth.api` in server code and `authClient` in client code.

## 37: What does callbackURL do in a client call?

`callbackURL` is the page the user lands on after a flow finishes, such as a social sign-in or an email link. It is a path or a full URL. Better Auth only redirects to origins that are allowed by your `trustedOrigins` setting, so an external URL will not work unless you add it.

## 38: How do you sign a user in from the server?

Call `auth.api.signInEmail` with a `body` that holds the email and password. Pass `headers` if you need the response cookies. This is useful in a Route Handler or a server action that signs the user in as part of a larger request.

```ts
const result = await auth.api.signInEmail({
  body: {
    email: "user@example.com",
    password: "a-long-password",
  },
});
```

## 39: How do you get the current user id on the server?

Call `auth.api.getSession` with the request headers, then read `session.user.id`. Check that the session is not `null` first, because a signed out request returns `null` instead of throwing.

```ts
const session = await auth.api.getSession({ headers: await headers() });

if (!session) {
  throw new Error("Not signed in");
}

const userId = session.user.id;
```

## 40: What is the secret used for?

The secret signs the session cookie and other tokens so the server can detect tampering. If someone learns the secret, they can forge valid cookies. Store it in a secrets manager or an environment variable, and never commit it to git.

## 41: What does the session object contain?

The session object has two parts: `session` and `user`. The `session` part holds the token, `expiresAt`, `userId`, `ipAddress` and `userAgent`. The `user` part holds the profile fields such as `id`, `email`, `name` and any custom fields.

## 42: What is the difference between data and error in a client result?

Better Auth client methods do not throw on a failed request. They return `{ data, error }`, where `data` is set on success and `error` is set on failure. `error` includes a `message` and often a `status` and `code`, so check it before you use `data`.

## 43: What is a plugin in Better Auth?

A plugin adds features to the core. It can add endpoints, database tables, columns, hooks and rate limit rules. You add plugins to the server config and the matching client plugin to the client config, because the client needs to know the new endpoints.

## 44: What is a database adapter in Better Auth?

An adapter is the layer that translates Better Auth's model operations, such as "find a user by email", into queries for a specific database or ORM. The built-in Kysely adapter works with SQL databases, and the Drizzle, Prisma and MongoDB adapters work through those tools. Your app code does not call adapters directly.

## 45: What do ipAddress and userAgent on a session help with?

These fields record where and how the session was created. They help you show users a list of their devices, and they help you spot a session that comes from an unusual location. Better Auth can turn off IP tracking if your privacy rules require it.

## 46: How do you sign a user out on the server?

Call `auth.api.signOut` with the request headers. The call revokes the current session and returns headers that clear the cookie. Forward those headers in your response, so the browser drops the cookie.

```ts
const result = await auth.api.signOut({
  headers: await headers(),
});
```

## 47: What does the Set-Cookie header in a sign in response do?

The server sends a `Set-Cookie` header that stores the session token in the browser. The cookie is HTTP only, so JavaScript on the page cannot read it. The browser sends it back with later requests, and Better Auth uses it to find the session.

## 48: How do you update the user name or image from the client?

Call `authClient.updateUser` with the fields you want to change. Only fields that the server allows the user to set can change, and custom fields with `input: false` cannot be set this way. The call returns the same `{ data, error }` shape as the other methods.

```js
await authClient.updateUser({
  name: "Ada Lovelace",
  image: "https://example.com/avatar.png",
});
```

## 49: What is a typical folder layout for a Better Auth project?

Keep the server config in one file such as `lib/auth.ts`, and the mounted handler in the framework's route folder, such as `app/api/auth/[...all]/route.ts`. Put the client in `lib/auth-client.ts`. This layout keeps the server and client code apart and gives every file one job.

## 50: How does the handler relate to the client baseURL?

The client's `baseURL` must point to the server that mounts the Better Auth handler, and the path must match `basePath`. If they do not match, client calls go to a route that does not exist, and you get a 404. Check the base URL first when sign in fails with a 404.

# Moderate Questions (51-100)

## 51: How do you turn on email verification?

Add an `emailVerification` block to the config with a `sendVerificationEmail` function. Better Auth calls that function with the user, the verification `url` and the `token`. Your function sends the email through your mail provider, and it does not need to return anything.

```js
import { betterAuth } from "better-auth";
import { sendEmail } from "./mailer.js";

export const auth = betterAuth({
  emailVerification: {
    sendOnSignUp: true,
    sendVerificationEmail: async ({ user, url }) => {
      await sendEmail({
        to: user.email,
        subject: "Verify your email",
        text: `Open this link: ${url}`,
      });
    },
  },
});
```

## 52: How do you block sign in until the email is verified?

Set `emailAndPassword.requireEmailVerification` to `true`. A user who signs in with a password and has not verified the email gets an error until they click the link. Social sign-in is verified by the provider, so this setting mainly affects password accounts.

## 53: How do you resend a verification email from the client?

Call `authClient.sendVerificationEmail` with the user's `email` and a `callbackURL` for after verification. Show a cooldown in the UI, so users cannot send the email many times in a row. The server also applies rate limits to this endpoint.

```js
await authClient.sendVerificationEmail({
  email: "user@example.com",
  callbackURL: "/dashboard",
});
```

## 54: How do you set up a password reset email?

Add a `sendResetPassword` function under `emailAndPassword`. Better Auth calls it with the `user`, the reset `url` and the `token` when someone asks for a reset. Send the link to the user's email, and keep the response the same whether or not the account exists.

```js
export const auth = betterAuth({
  emailAndPassword: {
    enabled: true,
    sendResetPassword: async ({ user, url }) => {
      await sendEmail({
        to: user.email,
        subject: "Reset your password",
        text: `Reset link: ${url}`,
      });
    },
  },
});
```

## 55: How does the client run the password reset flow?

The flow has two calls. First, `authClient.requestPasswordReset` takes the `email` and a `redirectTo` page where the reset form lives. Second, the reset form calls `authClient.resetPassword` with the `newPassword` and the `token` from the URL.

```js
// Step 1: user asks for a reset link
await authClient.requestPasswordReset({
  email: "user@example.com",
  redirectTo: "/reset-password",
});

// Step 2: reset page reads ?token= from the URL
const token = new URLSearchParams(window.location.search).get("token");
await authClient.resetPassword({ newPassword: "a-new-long-password", token });
```

## 56: How do you add GitHub sign-in?

Add a `socialProviders` block with the `github` key, and pass the client id and client secret from your GitHub OAuth app. Read the secret from the environment, and make sure the GitHub app's callback URL matches the one Better Auth uses.

```js
export const auth = betterAuth({
  socialProviders: {
    github: {
      clientId: process.env.GITHUB_CLIENT_ID,
      clientSecret: process.env.GITHUB_CLIENT_SECRET,
    },
  },
});
```

## 57: How do you start a social sign-in from the client?

Call `authClient.signIn.social` with the `provider` name and a `callbackURL`. The browser goes to the provider's login page, and Better Auth redirects back to your `callbackURL` once the user is signed in.

```js
await authClient.signIn.social({
  provider: "github",
  callbackURL: "/dashboard",
});
```

## 58: How do you link another social account to a signed in user?

Call `authClient.linkSocial` with the provider you want to add. The flow sends the user to that provider, and when it returns the new account row is attached to the current user. Show this in account settings, and let users see which providers they have linked.

```js
await authClient.linkSocial({
  provider: "google",
  callbackURL: "/settings/accounts",
});
```

## 59: What is account linking and how do you enable it?

Account linking attaches several sign-in methods to one user row. Without it, a social login with an email that already exists could create a second account or fail. Turn it on with `account.accountLinking.enabled`.

```js
export const auth = betterAuth({
  account: {
    accountLinking: {
      enabled: true,
    },
  },
});
```

## 60: What does trustedProviders do in account linking?

`trustedProviders` lists the providers whose email you trust enough to link to an existing account without a new check. Providers that verify email, such as Google, are a common choice. Do not add a provider that lets users set any email address, or an attacker could claim someone else's account.

```js
export const auth = betterAuth({
  account: {
    accountLinking: {
      enabled: true,
      trustedProviders: ["google", "github"],
    },
  },
});
```

## 61: How does the session expiry get extended?

When a user makes a request, Better Auth can push `expiresAt` further into the future. `session.updateAge` sets how old the stored expiry must be before the server writes a new one. A short `updateAge` keeps active users logged in, and a long one saves database writes.

## 62: What does freshAge control?

`session.freshAge` sets how recently the user must have signed in for a session to count as fresh. Actions such as changing a password or changing the email are safer when the session is fresh. Setting `freshAge` to `0` turns the check off, which is rarely a good idea.

## 63: What is a fresh session and why does it matter?

A fresh session is one where the user has signed in recently enough, by the `freshAge` rule. Sensitive actions should only run with a fresh session, because a stolen cookie is less useful if it is old. If the session is stale, ask the user to sign in again before you run the action.

## 64: How do you turn on the cookie cache?

Set `session.cookieCache.enabled` to `true` and pick a `maxAge` in seconds. With the cache on, Better Auth stores a signed copy of the session in the cookie, so most requests skip the database read. Keep `maxAge` short, because the cached copy stays valid until it expires.

```js
export const auth = betterAuth({
  session: {
    cookieCache: {
      enabled: true,
      maxAge: 5 * 60,
    },
  },
});
```

## 65: What do the cookie cache strategies compact, jwt and jwe mean?

The `strategy` option sets the format of the cached session. `compact` is the default and is small and signed. `jwt` stores a signed JSON Web Token, and `jwe` stores an encrypted token, so the contents are hidden from the browser. Pick `jwe` when the cookie holds data you do not want users to read.

## 66: When would you pass disableCookieCache?

Pass `disableCookieCache: true` to `auth.api.getSession` when a request must read the latest session state from the database. Examples include the page right after a password change or a role change. Normal page loads can keep the cache, because it saves a database query on each request.

```ts
const session = await auth.api.getSession({
  headers: await headers(),
  query: { disableCookieCache: true },
});
```

## 67: How do you set up secondary storage with Redis?

Add a top-level `secondaryStorage` option with `get`, `set` and `delete` functions. Better Auth uses it to store session data in a fast key-value store. The example below uses the `ioredis` package.

```js
import Redis from "ioredis";
import { betterAuth } from "better-auth";

const redis = new Redis(process.env.REDIS_URL);

export const auth = betterAuth({
  secondaryStorage: {
    get: async (key) => redis.get(key),
    set: async (key, value, ttl) => {
      if (ttl) await redis.set(key, value, "EX", ttl);
      else await redis.set(key, value);
    },
    delete: async (key) => {
      await redis.del(key);
    },
  },
});
```

## 68: What does session.storeSessionInDatabase do?

When secondary storage is on, sessions live in it by default. Setting `session.storeSessionInDatabase` to `true` also writes each session to the database. You get a durable record for audit and reporting, at the cost of more writes.

## 69: How do you list and revoke sessions on the client?

Call `authClient.listSessions` to get the user's active sessions. Call `authClient.revokeSession` with a `token` to end one session, `authClient.revokeOtherSessions` to end all but the current one, or `authClient.revokeSessions` to end all of them.

```js
const { data: sessions } = await authClient.listSessions();

await authClient.revokeSession({ token: sessions[0].token });
await authClient.revokeOtherSessions();
```

## 70: How does a signed in user change their password?

Call `authClient.changePassword` with the `currentPassword`, the `newPassword`, and `revokeOtherSessions: true` if you want other devices signed out. Revoking the other sessions stops a stolen session from staying valid after the change.

```js
await authClient.changePassword({
  currentPassword: "old-password-here",
  newPassword: "a-new-long-password",
  revokeOtherSessions: true,
});
```

## 71: How do you add two-factor authentication?

Add the `twoFactor` plugin to the server and the `twoFactorClient` plugin to the client. Import the server plugin from `better-auth/plugins` and the client plugin from `better-auth/client/plugins`. Run the CLI generate step again, because the plugin adds a table and a column.

```js
// lib/auth.js
import { betterAuth } from "better-auth";
import { twoFactor } from "better-auth/plugins";

export const auth = betterAuth({
  appName: "My App",
  plugins: [twoFactor()],
});
```

```js
// lib/auth-client.js
import { createAuthClient } from "better-auth/client";
import { twoFactorClient } from "better-auth/client/plugins";

export const authClient = createAuthClient({
  plugins: [twoFactorClient()],
});
```

## 72: How do you enable and verify a TOTP code?

Call `authClient.twoFactor.enable` with the user's password. It returns a `totpURI` that you turn into a QR code for an authenticator app. Later, call `authClient.twoFactor.verifyTotp` with the six digit code to confirm the device works.

```js
const { data } = await authClient.twoFactor.enable({
  password: "current-password",
});

// data.totpURI goes into a QR code component

await authClient.twoFactor.verifyTotp({ code: "123456" });
```

## 73: How does the magicLink plugin work?

The `magicLink` plugin signs users in with a one-time link sent to their email. On the server you pass a `sendMagicLink` function that receives the `email` and the `url`. On the client you call `authClient.signIn.magicLink` with the email and a `callbackURL`.

```js
import { magicLink } from "better-auth/plugins";

export const auth = betterAuth({
  plugins: [
    magicLink({
      sendMagicLink: async ({ email, url }) => {
        await sendEmail({ to: email, subject: "Sign in", text: url });
      },
    }),
  ],
});
```

## 74: How does the emailOTP plugin work?

The `emailOTP` plugin sends a short numeric code to the user's email. Your `sendVerificationOTP` function receives the `email`, the `otp` and a `type` such as `"sign-in"`. The user types the code into the app, and the client calls `authClient.signIn.emailOtp` to finish the login.

```js
import { emailOTP } from "better-auth/plugins";

export const auth = betterAuth({
  plugins: [
    emailOTP({
      sendVerificationOTP: async ({ email, otp, type }) => {
        await sendEmail({
          to: email,
          subject: "Code",
          text: `${otp} (${type})`,
        });
      },
    }),
  ],
});
```

## 75: How do you use the username plugin?

Add the `username` plugin on the server and `usernameClient` on the client. Users can then sign up with a `username` and `password`, and sign in with `authClient.signIn.username`. The username sits alongside the email, which is still stored on the user row.

```js
import { username } from "better-auth/plugins";
import { usernameClient } from "better-auth/client/plugins";

// server
export const auth = betterAuth({ plugins: [username()] });

// client
const authClient = createAuthClient({ plugins: [usernameClient()] });

await authClient.signIn.username({
  username: "ada",
  password: "a-long-password",
});
```

## 76: How do you use the bearer plugin for mobile or API clients?

The `bearer` plugin lets clients send the session as an `Authorization: Bearer` header instead of a cookie. Add `bearer()` on the server. After sign in, the server returns the token in the `set-auth-token` response header, and the app stores it securely and sends it on later requests.

```js
import { bearer } from "better-auth/plugins";

export const auth = betterAuth({
  plugins: [bearer()],
});
```

## 77: How do you set up the apiKey plugin?

The `apiKey` plugin creates keys that scripts and services can use to call your API. It ships as the separate `@better-auth/api-key` package. Add `apiKey()` on the server and `apiKeyClient()` from `@better-auth/api-key/client` on the client. Your routes then check the key with the plugin's server API, instead of a session cookie.

```js
import { apiKey } from "@better-auth/api-key";

export const auth = betterAuth({
  plugins: [apiKey()],
});
```

## 78: What can the multiSession plugin do?

The `multiSession` plugin lets one browser stay signed in to several accounts at once. The user can switch between them without signing in again. Add `multiSession()` on the server and `multiSessionClient()` on the client, then use the plugin's device session methods to list and switch accounts.

## 79: How do you set up the admin plugin?

Add `admin()` on the server and `adminClient()` on the client. The plugin adds a `role` field to users, so you can mark some users as admins. Admins can then ban users, change roles and impersonate users through the plugin's methods.

```js
import { admin } from "better-auth/plugins";
import { adminClient } from "better-auth/client/plugins";

// server
export const auth = betterAuth({ plugins: [admin()] });

// client
const authClient = createAuthClient({ plugins: [adminClient()] });

await authClient.admin.banUser({ userId: "user_123" });
```

## 80: What does the organization plugin add?

The `organization` plugin adds teams, members, invitations and roles inside an organization. A user can belong to several organizations, and each membership carries a role. Add `organization()` on the server and `organizationClient()` on the client, then call the plugin's methods to create and manage organizations.

## 81: How do you use the passkey plugin?

Install the separate `@better-auth/passkey` package, import `passkey` from it, and pass the relying party settings: `rpID`, `rpName` and `origin`. The `rpID` is your domain without the protocol, and the `origin` is the full URL where users sign in. Add the client plugin, and then users can register and sign in with a device passkey.

```js
import { passkey } from "@better-auth/passkey";

export const auth = betterAuth({
  plugins: [
    passkey({
      rpID: "localhost",
      rpName: "My App",
      origin: "http://localhost:3000",
    }),
  ],
});
```

## 82: How do you issue JSON Web Tokens with the jwt plugin?

Add `jwt()` from `better-auth/plugins`. The plugin exposes a token endpoint that returns a signed JWT for the current session, and a JWKS endpoint that publishes the public keys. Other services can verify the token with the public keys, without calling Better Auth on each request.

```js
import { jwt } from "better-auth/plugins";

export const auth = betterAuth({
  plugins: [jwt()],
});
```

## 83: How do you configure rate limiting?

Set `rateLimit` in the config. Rate limiting is off in development by default, so set `rateLimit.enabled` to `true` to test it. Use `window` in seconds and `max` for the number of requests per window, and use `customRules` to give a path its own limit.

```js
export const auth = betterAuth({
  rateLimit: {
    enabled: true,
    window: 60,
    max: 20,
    customRules: {
      "/sign-in/email": { window: 10, max: 3 },
    },
  },
});
```

## 84: What does trustedOrigins do?

`trustedOrigins` is a list of origins that Better Auth accepts for requests and redirects. Requests that come from an origin outside this list are rejected, and callback URLs must point to an origin in the list. Add every frontend origin your app uses, including preview and mobile origins.

```js
export const auth = betterAuth({
  trustedOrigins: ["http://localhost:3000", "https://app.example.com"],
});
```

## 85: How do you write a before hook?

Use the `hooks.before` option with `createAuthMiddleware` from `better-auth/api`. The middleware gets the request `context`, and you can read or change the request before the endpoint runs. Throw an `APIError` to stop the request.

```js
import { createAuthMiddleware } from "better-auth/api";

export const auth = betterAuth({
  hooks: {
    before: createAuthMiddleware(async (ctx) => {
      if (
        ctx.path === "/sign-up/email" &&
        ctx.body?.email.endsWith("@spam.test")
      ) {
        throw new Error("Email domain not allowed");
      }
    }),
  },
});
```

## 86: How do you write an after hook?

Use `hooks.after` with `createAuthMiddleware`, the same way you write a before hook. Inside the function, `ctx.context.newSession` holds the session after a sign in or sign up, if one was created. Use after hooks for side effects such as analytics or welcome emails.

```js
export const auth = betterAuth({
  hooks: {
    after: createAuthMiddleware(async (ctx) => {
      const newSession = ctx.context.newSession;
      if (newSession) {
        console.log("signed in", newSession.user.id);
      }
    }),
  },
});
```

## 87: What are databaseHooks and when do you use them?

`databaseHooks` run around the database writes for a model, such as creating a user or a session. Use `databaseHooks.user.create.before` to change data before it is saved, or `databaseHooks.user.create.after` to react once the row exists. Keep the work small, because a slow hook slows the sign up request.

```js
export const auth = betterAuth({
  databaseHooks: {
    user: {
      create: {
        after: async (user) => {
          console.log("new user", user.id);
        },
      },
    },
  },
});
```

## 88: How do you protect a Next.js route with middleware?

Use the `getSessionCookie` helper from `better-auth/cookies` in your `proxy.ts` file, which is called `middleware.ts` before Next.js 16. If the cookie is missing, redirect to the sign in page. The check is fast because it does not query the database.

```ts
// proxy.ts
import { NextResponse, type NextRequest } from "next/server";
import { getSessionCookie } from "better-auth/cookies";

export function proxy(request: NextRequest) {
  const sessionCookie = getSessionCookie(request);
  if (!sessionCookie) {
    return NextResponse.redirect(new URL("/sign-in", request.url));
  }
  return NextResponse.next();
}

export const config = { matcher: ["/dashboard/:path*"] };
```

## 89: Why is a cookie check in middleware not enough on its own?

The middleware only checks that a cookie exists. It does not check that the session is still valid, so an expired or revoked session can still pass. Always do the full `auth.api.getSession` check in the page, route handler or server action that returns protected data.

## 90: How do you protect data in a Server Component or Route Handler?

Call `auth.api.getSession` with the request headers, and redirect or return 401 when the result is `null`. This check goes to the database or the cache and confirms the session is valid. Do it in each place that returns protected data.

```ts
// app/dashboard/page.tsx
import { headers } from "next/headers";
import { redirect } from "next/navigation";
import { auth } from "@/lib/auth";

export default async function Dashboard() {
  const session = await auth.api.getSession({ headers: await headers() });
  if (!session) redirect("/sign-in");
  return <p>Welcome, {session.user.name}</p>;
}
```

## 91: How do you protect a server action?

Read the session inside the action before you change any data. Server actions are public POST endpoints, so the page that shows the button does not protect them. Check the session and the user's permission in the action itself.

```ts
"use server";

import { headers } from "next/headers";
import { auth } from "@/lib/auth";

export async function deleteProject(projectId: string) {
  const session = await auth.api.getSession({ headers: await headers() });
  if (!session) throw new Error("Unauthorized");
  // check ownership of projectId here, then delete
}
```

## 92: How do you get the server Session type with $Infer?

Use `typeof auth.$Infer.Session` to get the full session type, which includes `session` and `user`. The `user` type includes your custom fields, so you do not need to write it by hand. This keeps the types in step with the config.

```ts
import type { auth } from "@/lib/auth";

type Session = typeof auth.$Infer.Session;
type User = Session["user"];
```

## 93: How do you get client-side types with $Infer?

The client has its own `$Infer` property. Use `typeof authClient.$Infer.Session` for the session type in the browser. If the client cannot import the server config, add `inferAdditionalFields` from `better-auth/client/plugins` and declare the custom fields there.

```ts
import { createAuthClient } from "better-auth/react";
import { inferAdditionalFields } from "better-auth/client/plugins";
import type { auth } from "@/lib/auth";

export const authClient = createAuthClient({
  plugins: [inferAdditionalFields<typeof auth>()],
});

type ClientSession = typeof authClient.$Infer.Session;
```

## 94: How do you add custom user fields with additionalFields?

Add the field under `user.additionalFields` in the config. Each entry has a `type` such as `"string"`, `"number"` or `"boolean"`, and can set `required` and `defaultValue`. Run the CLI generate step afterwards so the database column is created.

```js
export const auth = betterAuth({
  user: {
    additionalFields: {
      plan: {
        type: "string",
        required: false,
        defaultValue: "free",
      },
    },
  },
});
```

## 95: What does input: false do on a custom field?

`input: false` stops users from setting the field through the API. The server can still set it, for example from a hook or an admin action. Use it for fields such as `role` or `plan`, so a user cannot grant themselves more access.

```js
user: {
  additionalFields: {
    role: {
      type: "string",
      defaultValue: "user",
      input: false,
    },
  },
},
```

## 96: How do you map provider profile data into a custom field?

Use `mapProfileToUser` on the social provider config. It receives the profile the provider returns and returns an object with the values to save. This is how you fill a custom field such as `locale` from the GitHub or Google profile.

```js
socialProviders: {
  google: {
    clientId: process.env.GOOGLE_CLIENT_ID,
    clientSecret: process.env.GOOGLE_CLIENT_SECRET,
    mapProfileToUser: (profile) => ({
      locale: profile.locale,
    }),
  },
},
```

## 97: How do you pass custom fields during sign up?

Include them in the body of `authClient.signUp.email`. Only fields that are not marked `input: false` are accepted from the client. Validate the values on the server too, because the client can send anything.

```js
await authClient.signUp.email({
  email: "user@example.com",
  password: "a-long-password",
  name: "Ada",
  plan: "pro",
});
```

## 98: How do you rename tables or columns?

Use `modelName` on a model to rename its table, and `fields` to rename a column. Use this when your database already has tables with other names, so you do not have to move the data. Run the CLI generate step after the change, so the schema matches.

```js
export const auth = betterAuth({
  user: {
    modelName: "app_users",
    fields: {
      name: "display_name",
    },
  },
});
```

## 99: What happens to the plugin tables when you run generate or migrate again?

The CLI reads the current plugin list and produces the schema for all of them. If you add a plugin, the new tables and columns appear in the generated output. Review the generated SQL before you run it in production, because a migration can drop or rename a column if you change a field name.

## 100: How do you use your own password hashing function?

Set `emailAndPassword.password.hash` and `emailAndPassword.password.verify`. Both are async functions. Use this when you need a specific algorithm, such as bcrypt, or when you migrate hashes from another system.

```js
import bcrypt from "bcryptjs";

export const auth = betterAuth({
  emailAndPassword: {
    enabled: true,
    password: {
      hash: async (password) => bcrypt.hash(password, 12),
      verify: async ({ hash, password }) => bcrypt.compare(password, hash),
    },
  },
});
```

# Advanced Questions (101-150)

## 101: How are session tokens stored in the browser?

The browser holds a session cookie, by default named `better-auth.session_token`. On HTTPS the cookie uses the `__Secure-` prefix, which tells browsers to accept it only over secure connections. The cookie value is a signed token, and the server looks up the matching session row by that token.

## 102: How does Better Auth hash passwords by default?

Better Auth uses scrypt by default, a memory-hard key derivation function that makes offline cracking expensive. The hash lives on the `password` field of the credential account row, and it is never returned in API responses. If you need another algorithm, replace the hash and verify functions, as covered in the password hashing question.

## 103: How does the signed cookie cache avoid database reads, and what does it cost?

With the cookie cache on, the signed session data travels in the cookie, so the server can verify it without a query. The cost is that a cached session stays valid until the cache `maxAge` ends, even after the row is deleted. Keep `maxAge` short for sensitive apps, and use `disableCookieCache` for actions that need the real state.

## 104: How does the adapter layer map models to tables?

Better Auth works with abstract models: `user`, `session`, `account`, `verification` and any plugin models. The adapter maps each model and field to the real table and column names, using `modelName` and `fields` overrides. This is why the same core code runs on Kysely, Drizzle, Prisma and MongoDB.

## 105: How do the ORM adapters differ when it comes to schema changes?

With the built-in Kysely adapter, the CLI can create and migrate tables for you. With Drizzle and Prisma, the CLI generates a schema file, and your ORM's migration tool applies it. Plan for that split in CI, because a plugin change on the Drizzle side needs a Drizzle migration, not a Better Auth one.

## 106: How do you keep multi-step writes atomic inside hooks?

Hooks run in the request, so a failure after the first write can leave partial data. Put related writes in one database transaction where your adapter supports it, and throw an error to roll back. For external side effects such as sending email, do them after the commit, so a rollback does not leave a sent message for an account that does not exist.

## 107: How do you run Better Auth across several app instances?

Each instance must use the same `secret` and the same database, so any instance can read any session. If you enable the cookie cache or rate limiting in memory, each instance keeps its own copy, so use `secondaryStorage` or the database for shared state. Sticky sessions are not needed for a token that lives in the cookie and the database.

## 108: How does rate limiting choose the key for each client?

The limit is tracked per client, and the client is identified by its IP address for most endpoints. The IP comes from the request, so the source of that value matters. Behind a proxy, a wrong header lets one client send requests under many fake addresses, which defeats the limit.

## 109: How do you configure trusted proxies behind a load balancer?

Set `advanced.ipAddress.ipAddressHeaders` to the header your load balancer sets, such as `x-forwarded-for`. Set `advanced.ipAddress.trustedProxies` to the proxy addresses that you control, so Better Auth only trusts the header from them. Test this with a real request, because a missing or wrong setting silently breaks the rate limit.

```js
export const auth = betterAuth({
  advanced: {
    ipAddress: {
      ipAddressHeaders: ["x-forwarded-for"],
    },
  },
});
```

## 110: How does Better Auth protect against cross-site request forgery?

State-changing requests from browsers are checked against the allowed origins in `trustedOrigins`. Requests with an origin that is not allowed are rejected, which blocks most CSRF attacks on cookie-based sessions. Keep the origin list tight, and do not add a wildcard, because the check is only as strong as that list.

## 111: How do you share the session cookie across subdomains?

Turn on `advanced.crossSubDomainCookies` and set the parent `domain`. This lets `app.example.com` and `api.example.com` read the same cookie. Only enable it when the subdomains belong to you, because any subdomain can then read the cookie.

```js
export const auth = betterAuth({
  advanced: {
    crossSubDomainCookies: {
      enabled: true,
      domain: "example.com",
    },
  },
});
```

## 112: How do SameSite settings affect cross-site requests?

Browsers send a cookie on cross-site requests only when its `SameSite` value allows it. Better Auth sets secure defaults for the session cookie, so a separate frontend on another site may not receive the cookie. In that case, host the frontend and the API on one site, or review the cookie settings with a test in the target browsers.

## 113: What breaks if you change the secret in production?

Every existing signed cookie is checked against the new secret, so the old sessions stop validating. Users are signed out and must sign in again. Plan the change as a deploy with a maintenance note, and confirm which tokens depend on the secret, such as the JWT plugin's keys.

## 114: How do you protect sign in from brute force attacks?

Turn on rate limiting with a short window for the sign in path, using `customRules`. Add a lockout or a CAPTCHA at the app level for repeated failures. Log failed attempts with the IP and the email, so you can spot a password spray across many accounts.

## 115: How do you avoid user enumeration on sign up and password reset?

Return the same message whether or not the email exists, for example "check your inbox". Send the email in a background task, so the response time does not reveal whether an account was found. Do not show "email already in use" to the public, or attackers can test a list of addresses.

## 116: How should verification tokens be protected from replay?

A verification token should work once and expire quickly. Better Auth deletes a token when it is used and ignores expired tokens, but the link must still travel over HTTPS and must not be logged. If your app builds its own verification links, sign them and store a hash of the token, not the raw value.

## 117: How do you detect a possible session hijack?

Compare the `ipAddress` and `userAgent` on the session with the current request, and flag large changes. Show users their active sessions, so they can revoke an unknown device. Treat a flagged session as stale, and ask for a fresh sign in before any sensitive action.

## 118: How do OAuth state and PKCE protect social sign-in?

The `state` value ties the callback to the sign in that started it, so an attacker cannot send a victim a callback for their own account. PKCE adds a code verifier that only the original client knows, so a stolen authorization code is useless. Better Auth handles both for its built-in providers, and you should not replace them with a hand-written flow.

## 119: Why do two sign in methods collide on the same email?

A user might sign up with a password and later try Google with the same email. Without account linking, the second sign in would either fail or create a duplicate user. The `account` table lets one user row have several provider rows, which is how Better Auth resolves the collision once linking is allowed.

## 120: How do you separate authentication from authorization?

Authentication answers who the user is, and Better Auth's session answers that. Authorization answers what the user may do, and it belongs in your code or in a plugin such as `admin` or `organization`. Keep permission checks next to the data they protect, so a new route cannot skip them.

## 121: How do you build role-based access with the admin plugin?

The admin plugin stores a `role` on each user. Check that role in your server code before a sensitive action, for example `if (session.user.role !== "admin") throw`. Use a short list of roles, and keep the role change itself behind a check and an audit log.

## 122: How do you design organization-scoped permissions?

The organization plugin records who belongs to which organization and with which role. Check the membership and the role on every request that touches org data, using the org id from the route. Never trust an org id from the client without a membership check, or users can read other organizations.

## 123: How does key rotation work with the jwt plugin?

The JWT plugin publishes public keys at a JWKS endpoint, and it signs new tokens with a current key. Services verify tokens against the published keys, so they pick up new keys on their own after rotation. Keep old keys published for as long as your longest token lives, so tokens still verify during the change.

## 124: How do you verify a Better Auth JWT in a separate Express API?

Fetch the JWKS from the Better Auth server, then verify each token's signature and claims against it. Use a library such as `jose`, which caches the keys and handles rotation. The API never calls Better Auth for each request, which keeps the check fast.

```js
import express from "express";
import { createRemoteJWKSet, jwtVerify } from "jose";

const JWKS = createRemoteJWKSet(
  new URL("https://auth.example.com/api/auth/jwks"),
);

const app = express();

app.use(async (req, res, next) => {
  const token = req.headers.authorization?.split(" ")[1];
  try {
    req.user = (await jwtVerify(token, JWKS)).payload;
    next();
  } catch {
    res.status(401).end();
  }
});
```

## 125: How do you handle bearer tokens securely in a mobile app?

Store the token in the platform's secure storage, such as the iOS Keychain or Android Keystore, and never in plain local storage or logs. Send it only over HTTPS, and keep the API's allowed origins strict. Revoke the session on sign out, so a lost phone can be cut off from the server.

## 126: How do you use API keys for machine access and rotate them?

Create keys with the `apiKey` plugin for each service or script, and give each key a name and an expiry where the plugin supports one. Store only the key's hash on your side if you build your own storage, and show the raw key once when it is created. To rotate, issue a new key, move the service to it, then revoke the old one.

## 127: How do you invalidate sessions after a password change or a compromise?

Revoke the other sessions when the password changes, using `revokeOtherSessions: true` or `authClient.revokeOtherSessions`. For a suspected compromise, revoke all sessions for the user with the admin plugin or your own script that deletes the session rows. Then force a password reset, because a revoked session does not protect a leaked password.

## 128: How do you handle logout across several regions?

Sessions stored in one database are visible everywhere, so a revoke takes effect in each region once the write replicates. With secondary storage, the revoke must reach the same key store in every region, or a cached copy can survive. Test logout from a second region, and measure how long the replication delay is.

## 129: How do you make logout take effect at once when the cookie cache is on?

Sign out clears the cookie in the browser, so that browser is safe at once. Another device with a cached copy stays signed in until the cache `maxAge` ends. To close that gap, shorten `maxAge`, and pass `disableCookieCache: true` to `auth.api.getSession` on sensitive routes, so those routes read the real state from the database.

## 130: How do you add a custom endpoint with createAuthEndpoint?

Import `createAuthEndpoint` from `better-auth/api`. Give it a path, a method and a handler that receives the context. Return the result with `ctx.json`, and add the endpoint to a plugin's `endpoints` object, so it is mounted under the auth base path.

```js
import { createAuthEndpoint } from "better-auth/api";

export const hello = createAuthEndpoint(
  "/hello",
  { method: "GET" },
  async (ctx) => {
    return ctx.json({ message: "Hello from the plugin" });
  },
);
```

## 131: How do you write a plugin that needs its own table?

A plugin declares its tables in a `schema` object, with `fields` for each column. Its endpoints read and write that model through the context, so the adapter handles the database work. After you add the plugin, run the CLI generate step, then apply the migration.

```js
// lib/notes-plugin.ts (TypeScript)
import type { BetterAuthPlugin } from "better-auth";

export const notes = (): BetterAuthPlugin => ({
  id: "notes",
  schema: {
    note: {
      fields: {
        body: { type: "string", required: true },
        userId: { type: "string", required: true },
      },
    },
  },
});
```

## 132: How do you migrate an app from Auth.js (NextAuth) to Better Auth?

Plan the move in steps: create the new tables, import users and accounts, switch the login pages, and then remove the old routes. Users keep their profiles, but Auth.js session cookies are not valid in Better Auth, so everyone signs in again once. Run both systems side by side for a short period, and keep a rollback path until the old sessions expire.

## 133: How do you move users who have bcrypt password hashes?

Configure `emailAndPassword.password.verify` to accept the bcrypt hash, so existing users can sign in with their old password. On each successful sign in, hash the password again with the new function and update the row. Once most users have moved, remove the bcrypt path. Never try to convert bcrypt hashes in bulk, because you need the plain password to do it.

## 134: How do you map NextAuth's accounts table to Better Auth's account table?

Each NextAuth account row maps to one Better Auth `account` row, with the provider name in `providerId` and the provider's user id in `accountId`. Keep the same provider ids, or users cannot link to their old sign-in. Map the NextAuth user id to a Better Auth user row, and keep a table that links old ids to new ids during the migration.

## 135: How do NextAuth callbacks map to Better Auth hooks?

The `signIn` and `session` callbacks in NextAuth roughly map to hooks and session settings in Better Auth. `jwt` and custom session data move to `additionalFields` and the `$Infer` types. Check each callback before you move it, because some logic, such as blocking sign in for a domain, belongs in a before hook.

## 136: How do you test code that calls auth.api.getSession?

Mock `auth.api.getSession` in unit tests, and return a fake session for the signed in case and `null` for the signed out case. Test both branches, because a missing redirect is a common bug. Keep the mock close to the real return shape, so the test still matches the type.

```js
import { vi } from "vitest";

vi.mock("@/lib/auth", () => ({
  auth: {
    api: {
      getSession: vi.fn(async () => ({
        session: { id: "s1" },
        user: { id: "u1", name: "Ada" },
      })),
    },
  },
}));
```

## 137: How do you write an integration test for sign up and sign in?

Create the auth instance with a test database, then call the handler with a `Request` object. Use `auth.handler` for the raw HTTP path, or `auth.api` for direct calls. Reset the test database between tests, so each one starts with no users.

```js
const res = await auth.handler(
  new Request("http://localhost:3000/api/auth/sign-up/email", {
    method: "POST",
    headers: { "content-type": "application/json" },
    body: JSON.stringify({
      email: "test@example.com",
      password: "a-long-password",
      name: "Test",
    }),
  }),
);

console.log(res.status);
```

## 138: How do you test a protected route with a real session cookie?

Sign in through the handler, read the `set-cookie` header from the response, and send that cookie with the next request. This tests the real cookie path, including signing and lookup. Keep one such test per protected area, because it is slower than a mock.

## 139: How do you keep the schema in sync in CI?

Run the CLI generate or migrate step in CI against a fresh database, so the migration is applied the same way every time. Commit the generated schema or migration file, and review changes to it in the pull request. Fail the build if the generated output differs from the committed one.

## 140: What should you log and monitor in auth flows?

Log sign in and sign up outcomes, password reset requests, rate limit hits, and session revocations, with the user id and the request id. Do not log passwords, tokens, verification links or full cookies. Set alerts on spikes in failed sign ins, because they often mean an attack.

## 141: How do you handle client errors such as invalid credentials and rate limits?

Check `error` on each client result, then branch on `error.status` or `error.code`. Show a generic message for invalid credentials, and a "try again later" message for a 429 response. Read the `Retry-After` header if it is present, so the UI waits the right time.

## 142: How do you stop Next.js from caching a session read by mistake?

Reading `headers()` makes the route dynamic, so Next.js does not cache the rendered page across users. If you cache a session read in a shared cache or a `fetch` call, you can leak one user's data to another. Keep session reads inside the request, and never store the session in a global variable.

## 143: How do you run Better Auth on serverless or edge runtimes?

Use a database driver that works in the runtime, such as an HTTP based Postgres driver, and avoid long lived connection pools that the platform cannot keep alive. Check which Node.js APIs the runtime supports, because some adapters need them. Test the sign in flow after each deploy, since cold starts can expose connection limits.

## 144: How do you send email without blocking sign up?

Queue the email in a background task, and return the response right away. Log the failure and retry from the queue, so a slow mail provider does not hold the sign up request. Keep the content of the email free of secrets beyond the single link.

## 145: How do you delete an account safely?

Require a fresh session and the user's password before the delete. Delete or anonymize the user's sessions, accounts and app data in one transaction where you can, and revoke every session. Keep a record of the deletion for audit, without the personal data it removes.

## 146: How do you design the auth schema for a multi-tenant SaaS?

Use the `organization` plugin for tenant membership, and store the tenant id on every row your app owns. Check the tenant on every query, so one tenant cannot read another tenant's data. Keep the user table global, because one person can belong to several tenants.

## 147: How do you change a user's email address safely?

Send a verification link to the new address, and only switch the `email` field after the user clicks it. Notify the old address that a change was requested, so the owner can stop the change. Require a fresh session before you start, because changing the email can lead to a full account takeover.

## 148: What are the most common production mistakes with Better Auth?

Common mistakes include a wrong `baseURL` behind a proxy, a missing `trustedOrigins` entry for a new frontend, and a secret that differs between instances. Teams also skip the server side session check and rely only on middleware. Test each of these in a staging environment that matches production.

## 149: How would you enforce MFA for admins only?

Turn on the `twoFactor` plugin for every user, and check `session.user.role` in the admin routes. If the admin has no TOTP enrolled, send them to the enrolment page before any admin action. Log every admin sign in, and review the list each week.

## 150: How would you design auth for a SaaS with teams, roles, social login and MFA?

Use Better Auth with the database adapter your stack already uses, and turn on email and password plus social sign in with account linking limited to trusted providers. Add the `organization` plugin for teams and roles, and check membership on every tenant query. Turn on `twoFactor` for sensitive roles, set `trustedOrigins` and the rate limits, and protect every route with a server side session check. Keep the secret in a secrets manager, and test the full flow in staging before you launch.
