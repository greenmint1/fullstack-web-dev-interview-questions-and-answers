# UploadThing Interview Questions and Answers

_Last updated: December 11, 2026_

This file has 150 questions about UploadThing: 50 easy, 50 moderate and 50 advanced. The answers target UploadThing v7 (the `uploadthing` 7.x package and `@uploadthing/react` 7.x), with examples mostly for Next.js App Router, and they note where other frameworks differ. Where an API is only partly verified, the answer says so.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is UploadThing?](#1-what-is-uploadthing)
- [2: How is UploadThing different from saving uploads to your own server disk?](#2-how-is-uploadthing-different-from-saving-uploads-to-your-own-server-disk)
- [3: How do you install UploadThing in a Next.js project?](#3-how-do-you-install-uploadthing-in-a-nextjs-project)
- [4: Which packages does a Next.js project need for UploadThing?](#4-which-packages-does-a-nextjs-project-need-for-uploadthing)
- [5: What is UPLOADTHING_TOKEN and where do you get it?](#5-what-is-uploadthing_token-and-where-do-you-get-it)
- [6: What is a file router in UploadThing?](#6-what-is-a-file-router-in-uploadthing)
- [7: What does createUploadthing return?](#7-what-does-createuploadthing-return)
- [8: What is the FileRouter type used for?](#8-what-is-the-filerouter-type-used-for)
- [9: How do you define a route that accepts images?](#9-how-do-you-define-a-route-that-accepts-images)
- [10: Which route config options does UploadThing support?](#10-which-route-config-options-does-uploadthing-support)
- [11: What is maxFileSize and what values can it take?](#11-what-is-maxfilesize-and-what-values-can-it-take)
- [12: What do maxFileCount and minFileCount control?](#12-what-do-maxfilecount-and-minfilecount-control)
- [13: How do you create the route handler in the Next.js App Router?](#13-how-do-you-create-the-route-handler-in-the-nextjs-app-router)
- [14: What does createRouteHandler return?](#14-what-does-createroutehandler-return)
- [15: What endpoint does the client call?](#15-what-endpoint-does-the-client-call)
- [16: How do you add an upload button to a page?](#16-how-do-you-add-an-upload-button-to-a-page)
- [17: What does generateUploadButton do?](#17-what-does-generateuploadbutton-do)
- [18: What does generateUploadDropzone do?](#18-what-does-generateuploaddropzone-do)
- [19: What does the endpoint prop take?](#19-what-does-the-endpoint-prop-take)
- [20: How do you react to a successful upload on the client?](#20-how-do-you-react-to-a-successful-upload-on-the-client)
- [21: How do you handle an upload error on the client?](#21-how-do-you-handle-an-upload-error-on-the-client)
- [22: What is UploadThingError and when do you throw it?](#22-what-is-uploadthingerror-and-when-do-you-throw-it)
- [23: How do you get the uploaded file URL in onUploadComplete?](#23-how-do-you-get-the-uploaded-file-url-in-onuploadcomplete)
- [24: What is ufsUrl?](#24-what-is-ufsurl)
- [25: What is the url field on an uploaded file?](#25-what-is-the-url-field-on-an-uploaded-file)
- [26: What does the middleware function do?](#26-what-does-the-middleware-function-do)
- [27: What does onUploadComplete receive?](#27-what-does-onuploadcomplete-receive)
- [28: How do you return data from onUploadComplete to the client?](#28-how-do-you-return-data-from-onuploadcomplete-to-the-client)
- [29: What is the input method on a file route?](#29-what-is-the-input-method-on-a-file-route)
- [30: How do you pass extra data from the client with the input prop?](#30-how-do-you-pass-extra-data-from-the-client-with-the-input-prop)
- [31: What is generateReactHelpers?](#31-what-is-generatereacthelpers)
- [32: What does useUploadThing return?](#32-what-does-useuploadthing-return)
- [33: How do you start an upload with startUpload?](#33-how-do-you-start-an-upload-with-startupload)
- [34: What does isUploading tell you?](#34-what-does-isuploading-tell-you)
- [35: How do you show upload progress?](#35-how-do-you-show-upload-progress)
- [36: What is the difference between UploadDropzone and UploadButton?](#36-what-is-the-difference-between-uploaddropzone-and-uploadbutton)
- [37: What does config.mode do?](#37-what-does-configmode-do)
- [38: How do you restrict file types in a route?](#38-how-do-you-restrict-file-types-in-a-route)
- [39: How do you change the button text?](#39-how-do-you-change-the-button-text)
- [40: How do you change the look of the component?](#40-how-do-you-change-the-look-of-the-component)
- [41: What is NextSSRPlugin for?](#41-what-is-nextssrplugin-for)
- [42: What is extractRouterConfig and where is it used?](#42-what-is-extractrouterconfig-and-where-is-it-used)
- [43: How do you set up Tailwind for UploadThing?](#43-how-do-you-set-up-tailwind-for-uploadthing)
- [44: What does withUt do?](#44-what-does-withut-do)
- [45: When would you use the prebuilt components instead of useUploadThing?](#45-when-would-you-use-the-prebuilt-components-instead-of-useuploadthing)
- [46: What does the disabled prop do?](#46-what-does-the-disabled-prop-do)
- [47: What does onBeforeUploadBegin do?](#47-what-does-onbeforeuploadbegin-do)
- [48: What is the uploadthing package used for on the server?](#48-what-is-the-uploadthing-package-used-for-on-the-server)
- [49: What is the UTApi class?](#49-what-is-the-utapi-class)
- [50: What does UTApi.deleteFiles do?](#50-what-does-utapideletefiles-do)

### Moderate Questions (51-100)

- [51: How do you upload files from your server with UTApi.uploadFiles?](#51-how-do-you-upload-files-from-your-server-with-utapiuploadfiles)
- [52: What do the results of UTApi.uploadFiles contain?](#52-what-do-the-results-of-utapiuploadfiles-contain)
- [53: How do you upload a generated file with a custom name?](#53-how-do-you-upload-a-generated-file-with-a-custom-name)
- [54: What does customId do on a UTFile?](#54-what-does-customid-do-on-a-utfile)
- [55: How do you list files with UTApi?](#55-how-do-you-list-files-with-utapi)
- [56: How do you rename files with UTApi?](#56-how-do-you-rename-files-with-utapi)
- [57: How do you upload a file from a remote URL?](#57-how-do-you-upload-a-file-from-a-remote-url)
- [58: How do you delete files with UTApi?](#58-how-do-you-delete-files-with-utapi)
- [59: What URL format should you use to link a public file?](#59-what-url-format-should-you-use-to-link-a-public-file)
- [60: How do you check authentication in middleware?](#60-how-do-you-check-authentication-in-middleware)
- [61: How do you read cookies or headers in middleware?](#61-how-do-you-read-cookies-or-headers-in-middleware)
- [62: How do you pass per-user data from middleware to onUploadComplete?](#62-how-do-you-pass-per-user-data-from-middleware-to-onuploadcomplete)
- [63: How do you reject an upload from middleware?](#63-how-do-you-reject-an-upload-from-middleware)
- [64: What does the client see when middleware throws a plain Error?](#64-what-does-the-client-see-when-middleware-throws-a-plain-error)
- [65: How do you validate the input value on the server?](#65-how-do-you-validate-the-input-value-on-the-server)
- [66: How do you validate input with Zod?](#66-how-do-you-validate-input-with-zod)
- [67: How do you limit how many uploads a user can make?](#67-how-do-you-limit-how-many-uploads-a-user-can-make)
- [68: What is the callbackUrl option?](#68-what-is-the-callbackurl-option)
- [69: Why do callbacks not reach localhost, and how does dev mode handle it?](#69-why-do-callbacks-not-reach-localhost-and-how-does-dev-mode-handle-it)
- [70: How do callbacks work in production?](#70-how-do-callbacks-work-in-production)
- [71: What does the token option in createRouteHandler do?](#71-what-does-the-token-option-in-createroutehandler-do)
- [72: What does the logLevel option do?](#72-what-does-the-loglevel-option-do)
- [73: How do you set a log format?](#73-how-do-you-set-a-log-format)
- [74: Why would you pass a custom fetch to createRouteHandler?](#74-why-would-you-pass-a-custom-fetch-to-createroutehandler)
- [75: How do you point the client helpers at a different API host?](#75-how-do-you-point-the-client-helpers-at-a-different-api-host)
- [76: How do you use UploadThing with the Pages Router?](#76-how-do-you-use-uploadthing-with-the-pages-router)
- [77: How do you use UploadThing with Express?](#77-how-do-you-use-uploadthing-with-express)
- [78: What adapters does UploadThing provide?](#78-what-adapters-does-uploadthing-provide)
- [79: How do you build a fully custom upload UI?](#79-how-do-you-build-a-fully-custom-upload-ui)
- [80: How do you show a preview before the upload starts?](#80-how-do-you-show-a-preview-before-the-upload-starts)
- [81: How do you show a loading state during an upload?](#81-how-do-you-show-a-loading-state-during-an-upload)
- [82: How do you stop the user from picking more files than the limit?](#82-how-do-you-stop-the-user-from-picking-more-files-than-the-limit)
- [83: What does appendOnPaste do?](#83-what-does-appendonpaste-do)
- [84: How do you send an auth header with client uploads?](#84-how-do-you-send-an-auth-header-with-client-uploads)
- [85: How do you cancel an upload in progress?](#85-how-do-you-cancel-an-upload-in-progress)
- [86: What does onUploadAborted do?](#86-what-does-onuploadaborted-do)
- [87: How do you save the uploaded file in your database?](#87-how-do-you-save-the-uploaded-file-in-your-database)
- [88: How do you link an uploaded file to a database row?](#88-how-do-you-link-an-uploaded-file-to-a-database-row)
- [89: How do you delete the old file when a user replaces an avatar?](#89-how-do-you-delete-the-old-file-when-a-user-replaces-an-avatar)
- [90: How do you test an upload flow without touching production storage?](#90-how-do-you-test-an-upload-flow-without-touching-production-storage)
- [91: How do you mock UTApi in unit tests?](#91-how-do-you-mock-utapi-in-unit-tests)
- [92: How do you test the upload UI end to end?](#92-how-do-you-test-the-upload-ui-end-to-end)
- [93: How do you set up next/image for UploadThing URLs?](#93-how-do-you-set-up-nextimage-for-uploadthing-urls)
- [94: What does remotePatterns do?](#94-what-does-remotepatterns-do)
- [95: Why does next/image throw an error for an UploadThing image?](#95-why-does-nextimage-throw-an-error-for-an-uploadthing-image)
- [96: How do you show an uploaded image with a plain img tag?](#96-how-do-you-show-an-uploaded-image-with-a-plain-img-tag)
- [97: How do you show a PDF or another non-image file in the UI?](#97-how-do-you-show-a-pdf-or-another-non-image-file-in-the-ui)
- [98: How do you show a thumbnail for an uploaded image?](#98-how-do-you-show-a-thumbnail-for-an-uploaded-image)
- [99: What should you do with the file name and type from the browser?](#99-what-should-you-do-with-the-file-name-and-type-from-the-browser)
- [100: What changed between UploadThing v6 and v7?](#100-what-changed-between-uploadthing-v6-and-v7)

### Advanced Questions (101-150)

- [101: How do presigned uploads work, and why do the bytes skip your server?](#101-how-do-presigned-uploads-work-and-why-do-the-bytes-skip-your-server)
- [102: What does the server send back to the client during the upload request?](#102-what-does-the-server-send-back-to-the-client-during-the-upload-request)
- [103: What happens in the registration step?](#103-what-happens-in-the-registration-step)
- [104: How does the completion callback reach your server?](#104-how-does-the-completion-callback-reach-your-server)
- [105: How should you verify a callback?](#105-how-should-you-verify-a-callback)
- [106: What is awaitServerData and when should you use it?](#106-what-is-awaitserverdata-and-when-should-you-use-it)
- [107: What is the callback-result endpoint for?](#107-what-is-the-callback-result-endpoint-for)
- [108: Why do callbacks fail in development, and how do you fix it?](#108-why-do-callbacks-fail-in-development-and-how-do-you-fix-it)
- [109: How does the dev-mode stream work?](#109-how-does-the-dev-mode-stream-work)
- [110: Why should onUploadComplete stay short?](#110-why-should-onuploadcomplete-stay-short)
- [111: How do you make onUploadComplete safe to run more than once?](#111-how-do-you-make-onuploadcomplete-safe-to-run-more-than-once)
- [112: What should you trust in onUploadComplete?](#112-what-should-you-trust-in-onuploadcomplete)
- [113: How do you check that a file's content matches its type?](#113-how-do-you-check-that-a-files-content-matches-its-type)
- [114: How do you handle malware risk in uploads?](#114-how-do-you-handle-malware-risk-in-uploads)
- [115: How do you make a file private?](#115-how-do-you-make-a-file-private)
- [116: How do you give a user access to a private file?](#116-how-do-you-give-a-user-access-to-a-private-file)
- [117: What is the difference between generateSignedURL and getSignedURL?](#117-what-is-the-difference-between-generatesignedurl-and-getsignedurl)
- [118: How do you change the ACL of existing files?](#118-how-do-you-change-the-acl-of-existing-files)
- [119: What do you do when a signed URL expires?](#119-what-do-you-do-when-a-signed-url-expires)
- [120: How do resumable uploads work?](#120-how-do-resumable-uploads-work)
- [121: How would you handle a failed upload in a client?](#121-how-would-you-handle-a-failed-upload-in-a-client)
- [122: What size limits apply to uploads?](#122-what-size-limits-apply-to-uploads)
- [123: How would you handle very large files?](#123-how-would-you-handle-very-large-files)
- [124: How do the signed URL parameters protect against tampering?](#124-how-do-the-signed-url-parameters-protect-against-tampering)
- [125: What is the security model of UPLOADTHING_TOKEN?](#125-what-is-the-security-model-of-uploadthing_token)
- [126: How do you rotate the UploadThing token?](#126-how-do-you-rotate-the-uploadthing-token)
- [127: How do you protect the upload endpoint from abuse?](#127-how-do-you-protect-the-upload-endpoint-from-abuse)
- [128: How do you rate limit uploads?](#128-how-do-you-rate-limit-uploads)
- [129: How do you restrict who can delete files?](#129-how-do-you-restrict-who-can-delete-files)
- [130: How do you keep secrets out of client props?](#130-how-do-you-keep-secrets-out-of-client-props)
- [131: How does UploadThing handle many uploads at once?](#131-how-does-uploadthing-handle-many-uploads-at-once)
- [132: How are file keys generated, and can someone guess them?](#132-how-are-file-keys-generated-and-can-someone-guess-them)
- [133: How do you set the callbackUrl behind a proxy or in a container?](#133-how-do-you-set-the-callbackurl-behind-a-proxy-or-in-a-container)
- [134: What does the region setting affect?](#134-what-does-the-region-setting-affect)
- [135: How do you share the file router type in a monorepo?](#135-how-do-you-share-the-file-router-type-in-a-monorepo)
- [136: How do you build a type-safe upload helper?](#136-how-do-you-build-a-type-safe-upload-helper)
- [137: How should you handle errors from UTApi calls in production?](#137-how-should-you-handle-errors-from-utapi-calls-in-production)
- [138: How do you observe uploads in production?](#138-how-do-you-observe-uploads-in-production)
- [139: How would you design a processing pipeline after upload?](#139-how-would-you-design-a-processing-pipeline-after-upload)
- [140: How do you replace a file safely?](#140-how-do-you-replace-a-file-safely)
- [141: How do you clean up orphaned files?](#141-how-do-you-clean-up-orphaned-files)
- [142: How does UploadThing compare with S3 presigned URLs?](#142-how-does-uploadthing-compare-with-s3-presigned-urls)
- [143: How does UploadThing compare with Vercel Blob?](#143-how-does-uploadthing-compare-with-vercel-blob)
- [144: How does UploadThing compare with Cloudinary?](#144-how-does-uploadthing-compare-with-cloudinary)
- [145: Where should image resizing happen?](#145-where-should-image-resizing-happen)
- [146: When would you choose your own S3 bucket over UploadThing?](#146-when-would-you-choose-your-own-s3-bucket-over-uploadthing)
- [147: How do storage and bandwidth costs compare?](#147-how-do-storage-and-bandwidth-costs-compare)
- [148: How would you migrate files off UploadThing?](#148-how-would-you-migrate-files-off-uploadthing)
- [149: What would you check before launching an app that uses UploadThing?](#149-what-would-you-check-before-launching-an-app-that-uses-uploadthing)
- [150: How would you design uploads for a multi-tenant SaaS app?](#150-how-would-you-design-uploads-for-a-multi-tenant-saas-app)

---

# Easy Questions (1-50)

## 1: What is UploadThing?

UploadThing is a file upload service for web apps. You define file routes on your server, and the UploadThing SDK handles the upload UI on the client, the storage, and the callbacks back to your server. It is built for TypeScript projects, and it supports Next.js, Express, and other frameworks through adapters.

## 2: How is UploadThing different from saving uploads to your own server disk?

With disk storage, your server receives every byte, needs enough disk space, and has to serve the files itself. With UploadThing, the browser sends the bytes straight to UploadThing's storage, and your server only authorizes the upload and receives a callback when it finishes. You get a stored file key and a public URL back.

## 3: How do you install UploadThing in a Next.js project?

Install the server package and the React package. The server package provides `createUploadthing` and `createRouteHandler`, and the React package provides the upload components.

```bash
npm install uploadthing @uploadthing/react
```

## 4: Which packages does a Next.js project need for UploadThing?

Two packages are needed: `uploadthing` for the server side (the file router, route handler, `UTApi`, and `UploadThingError`), and `@uploadthing/react` for the client side (the components and hooks). Both are at v7 in the current release line.

## 5: What is UPLOADTHING_TOKEN and where do you get it?

`UPLOADTHING_TOKEN` is the secret that lets your server talk to UploadThing. You create an app in the UploadThing dashboard and copy its token into your environment file. The SDK reads it from the environment by default.

```bash
# .env
UPLOADTHING_TOKEN=your_token_here
```

## 6: What is a file router in UploadThing?

A file router is a plain object that maps route names to file route definitions. Each key is an endpoint slug that the client uses to request an upload. It is the central place where you declare which files are allowed, who can upload them, and what happens after.

```ts
// app/api/uploadthing/core.ts
import { createUploadthing, type FileRouter } from "uploadthing/next";

const f = createUploadthing();

export const ourFileRouter = {
  imageUploader: f({ image: { maxFileSize: "4MB" } })
    .middleware(async () => ({}))
    .onUploadComplete(async ({ file }) => {
      console.log("Uploaded", file.ufsUrl);
    }),
} satisfies FileRouter;

export type OurFileRouter = typeof ourFileRouter;
```

## 7: What does createUploadthing return?

`createUploadthing()` returns a builder function `f`. You call `f` with a route config object, such as `f({ image: {...} })`, and it returns a file route builder. You then chain `.middleware()` and `.onUploadComplete()` onto that builder. You can create it once and reuse it across routes.

## 8: What is the FileRouter type used for?

`FileRouter` is the TypeScript type for the file router object. Using `satisfies FileRouter` checks the shape of your router at compile time. The `OurFileRouter` type, which is `typeof ourFileRouter`, is what you pass to the client helpers so the endpoint names and input types are checked in the browser code too.

## 9: How do you define a route that accepts images?

Pass an object with an `image` key to the route config. The key names the file category, and the value sets its limits. The example below accepts one image of up to 4 MB.

```ts
const f = createUploadthing();

export const ourFileRouter = {
  avatar: f({
    image: { maxFileSize: "4MB", maxFileCount: 1 },
  }).onUploadComplete(async ({ file }) => {
    return { url: file.ufsUrl };
  }),
} satisfies FileRouter;
```

## 10: Which route config options does UploadThing support?

The route config is keyed by file type, such as `image`, `video`, `pdf`, `audio`, `text`, or `blob`. Each type takes limits like `maxFileSize`, `maxFileCount`, and `minFileCount`. Values are strings such as `"4MB"` for size and numbers for counts.

## 11: What is maxFileSize and what values can it take?

`maxFileSize` is the largest size allowed for one file in that route. It is a string with a unit, such as `"4MB"` or `"16MB"`. If a file is larger, the request is rejected before the bytes are accepted, so the limit is enforced by UploadThing, not only by the browser.

## 12: What do maxFileCount and minFileCount control?

`maxFileCount` sets the most files a user can send in one upload action, and `minFileCount` sets the fewest. Use `maxFileCount: 1` for a single avatar. Use a larger value for a gallery, and set `minFileCount` when the form needs at least a certain number of files.

## 13: How do you create the route handler in the Next.js App Router?

Create a route file that calls `createRouteHandler` with your file router, then export the `GET` and `POST` handlers. UploadThing uses both methods, so both must be exported.

```ts
// app/api/uploadthing/route.ts
import { createRouteHandler } from "uploadthing/next";
import { ourFileRouter } from "./core";

export const { GET, POST } = createRouteHandler({
  router: ourFileRouter,
});
```

## 14: What does createRouteHandler return?

`createRouteHandler` returns an object with `GET` and `POST` functions. These are the request handlers for the UploadThing endpoint. You pass the file router as the `router` option, and you can pass a `config` object for other settings such as the callback URL.

## 15: What endpoint does the client call?

The client components call the path your route handler is mounted on, which is `/api/uploadthing` in the examples above. The endpoint slug, such as `imageUploader`, is sent in the request to pick which file route runs. You do not write the HTTP calls yourself when you use the components.

## 16: How do you add an upload button to a page?

Create the component with `generateUploadButton` and pass the `OurFileRouter` type. Then render it with an `endpoint` prop that matches a key in your router. The example below wires up the `imageUploader` route.

```tsx
// src/utils/uploadthing.ts
import { generateUploadButton } from "@uploadthing/react";
import type { OurFileRouter } from "@/app/api/uploadthing/core";

export const UploadButton = generateUploadButton<OurFileRouter>();
```

```tsx
// app/page.tsx
import { UploadButton } from "@/utils/uploadthing";

export default function Page() {
  return (
    <UploadButton
      endpoint="imageUploader"
      onClientUploadComplete={(res) => console.log(res)}
      onUploadError={(err) => alert(err.message)}
    />
  );
}
```

## 17: What does generateUploadButton do?

`generateUploadButton<OurFileRouter>()` returns a pre-typed `UploadButton` component. The generic type tells the component which endpoint names exist and what input each one expects. You create it once in a shared file and import it wherever you need an upload button.

## 18: What does generateUploadDropzone do?

`generateUploadDropzone<OurFileRouter>()` returns a pre-typed `UploadDropzone` component. It shows a drop area where users can drag files, as well as a file picker. It accepts the same `endpoint` and callback props as `UploadButton`.

## 19: What does the endpoint prop take?

The `endpoint` prop takes one of the keys of your file router, as a string, such as `"imageUploader"`. Because the component is typed with `OurFileRouter`, TypeScript warns you if you pass a name that does not exist.

## 20: How do you react to a successful upload on the client?

Pass a callback to `onClientUploadComplete`. It runs after the file is stored and receives an array of uploaded file results, one entry per file. Use it to update your UI or save the URL through your own API call.

## 21: How do you handle an upload error on the client?

Pass a callback to `onUploadError`. It receives an error object, and its `message` describes what went wrong, such as a file that is too large or an error thrown by your middleware. Show the message to the user or log it.

## 22: What is UploadThingError and when do you throw it?

`UploadThingError` is an error class imported from `uploadthing/server`. Throw it from middleware to reject an upload with a message the client can show, such as "Unauthorized". Its message is returned to the client, so keep it free of internal details.

```ts
import { UploadThingError } from "uploadthing/server";

throw new UploadThingError("Unauthorized");
```

## 23: How do you get the uploaded file URL in onUploadComplete?

The `file` argument of `onUploadComplete` has the URL fields. Use `file.ufsUrl` for the URL, as shown in the examples. Returning data from `onUploadComplete` also lets you pass a value back to the client.

## 24: What is ufsUrl?

`ufsUrl` is the URL of the uploaded file. It is the field the current docs use in examples, and it points to the file on UploadThing's storage. Store this value in your database when you need a link to the file later.

## 25: What is the url field on an uploaded file?

`url` is an older field that holds the file URL in earlier versions of the SDK. The v7 examples read `ufsUrl`, so new code should use `ufsUrl`. Check your SDK version if you see `url` in older code samples.

## 26: What does the middleware function do?

`.middleware()` runs on the server before the upload is accepted. It receives the request and returns an object, which becomes the `metadata` value for the upload. Throw an error inside it to reject the upload, such as when the user is not logged in.

```ts
.middleware(async ({ req }) => {
  const user = await getUser(req);
  if (!user) throw new UploadThingError("Unauthorized");
  return { userId: user.id };
})
```

## 27: What does onUploadComplete receive?

`onUploadComplete` receives an object with `file` and `metadata`. The `file` object describes the stored file, including its URL and key. The `metadata` value is whatever the middleware returned, so you know which user uploaded the file.

## 28: How do you return data from onUploadComplete to the client?

Return a value from `onUploadComplete`. The value is sent back to the browser as part of the upload response, so the client can read it in `onClientUploadComplete`. Keep the returned object small, and avoid returning secrets.

## 29: What is the input method on a file route?

`.input()` declares the data the client sends with the upload, such as a folder ID or a post ID. You pass a Zod schema, and UploadThing validates the incoming data against it before your middleware runs. The validated value is available in the middleware as `input`.

## 30: How do you pass extra data from the client with the input prop?

Give the component an `input` prop with the data. The value must match the schema you defined with `.input()`. The example below sends a post ID that the server reads in the middleware.

```tsx
<UploadButton
  endpoint="postImage"
  input={{ postId: "p_123" }}
  onClientUploadComplete={() => {}}
/>
```

## 31: What is generateReactHelpers?

`generateReactHelpers<OurFileRouter>()` returns a set of helpers for custom UI: `useUploadThing`, `uploadFiles`, and `getRouteConfig`. Use it when the prebuilt components do not fit your design and you want to build your own upload interface.

## 32: What does useUploadThing return?

`useUploadThing` returns an object with `startUpload`, `isUploading`, and `routeConfig`. `startUpload` begins the upload for a list of files. `isUploading` is true while an upload is in progress, which you can use to disable a submit button.

## 33: How do you start an upload with startUpload?

Call `startUpload` with an array of `File` objects, such as the files from an input element. You can pass the `input` value as the second argument. The upload runs the route on the server and calls `onClientUploadComplete` when it is done.

```tsx
// src/utils/uploadthing.ts
import { generateReactHelpers } from "@uploadthing/react";
import type { OurFileRouter } from "@/app/api/uploadthing/core";

export const { useUploadThing } = generateReactHelpers<OurFileRouter>();
```

```tsx
const { startUpload } = useUploadThing("imageUploader", {
  onClientUploadComplete: (res) => console.log(res),
});

<input
  type="file"
  onChange={(e) => startUpload(Array.from(e.target.files ?? []))}
/>;
```

## 34: What does isUploading tell you?

`isUploading` is a boolean that is `true` while `startUpload` is working. Use it to show a spinner, disable the button, or prevent a second upload from starting while the first is still running.

## 35: How do you show upload progress?

The helpers accept an `onUploadProgress` callback, which receives a percentage as the upload moves forward. Set `uploadProgressGranularity` to control how often the callback runs. The default is `"coarse"`, so the callback fires less often than with `"all"`.

## 36: What is the difference between UploadDropzone and UploadButton?

`UploadButton` shows a button that opens the file picker. `UploadDropzone` shows a larger area that accepts drag and drop. Both take the same endpoint and callback props, so you can switch between them without changing your route.

## 37: What does config.mode do?

`config.mode` controls whether files upload as soon as they are picked or wait for the user to confirm. The values are `"auto"` and `"manual"`. The docs list `"auto"` as the default for `UploadButton` and `"manual"` for `UploadDropzone`.

## 38: How do you restrict file types in a route?

The key you use in the route config is the file type filter. For example, `image` accepts image files, `pdf` accepts PDFs, and `blob` covers other file types. Check the current file type keys in the docs before you rely on a less common one. You can define several keys in one route to allow more than one type.

```ts
f({ image: { maxFileSize: "4MB" }, pdf: { maxFileSize: "8MB" } });
```

## 39: How do you change the button text?

Use the `content` prop on the component to set the text for each state, such as the label before a file is picked or the text while uploading. The exact keys are described in the UploadThing theming guide, so check the current names there before you use them.

## 40: How do you change the look of the component?

Use the `appearance` prop to pass class names or style overrides for each part of the component. Theming is described in the UploadThing guides. Check the theming page for the current keys, because the React reference lists the behavior props but not every styling key.

## 41: What is NextSSRPlugin for?

`NextSSRPlugin` is a component from `@uploadthing/react/next-ssr-plugin`. It sends the router configuration to the client during server rendering, so the upload components show the correct limits and file types on the first render instead of after a fetch.

## 42: What is extractRouterConfig and where is it used?

`extractRouterConfig` is imported from `uploadthing/server`. It takes your file router and returns its public configuration, without the server-only code. You pass the result to `NextSSRPlugin` in the root layout.

```tsx
// app/layout.tsx
import { NextSSRPlugin } from "@uploadthing/react/next-ssr-plugin";
import { extractRouterConfig } from "uploadthing/server";
import { ourFileRouter } from "@/app/api/uploadthing/core";

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>
        <NextSSRPlugin routerConfig={extractRouterConfig(ourFileRouter)} />
        {children}
      </body>
    </html>
  );
}
```

## 43: How do you set up Tailwind for UploadThing?

Wrap your Tailwind config with `withUt` from `uploadthing/tw`. This adds the class names the UploadThing components need, so they are not stripped by Tailwind's purge step. Keep your own `content` paths in the same config.

## 44: What does withUt do?

`withUt` takes your Tailwind config object and returns a new config with UploadThing's classes and content paths added. Without it, the prebuilt components can look unstyled because Tailwind does not generate their classes.

```ts
// tailwind.config.ts
import { withUt } from "uploadthing/tw";

export default withUt({
  content: ["./src/**/*.{ts,tsx,mdx}"],
});
```

## 45: When would you use the prebuilt components instead of useUploadThing?

Use the prebuilt components when a standard button or dropzone is enough, since they handle file selection, progress, and errors for you. Use `useUploadThing` when you need full control of the layout, such as a custom preview grid or an upload that starts from a form submit.

## 46: What does the disabled prop do?

`disabled` stops the component from accepting new files. Set it while your form is saving or when the user has reached a limit your UI tracks. It defaults to `false`.

## 47: What does onBeforeUploadBegin do?

`onBeforeUploadBegin` runs after the user picks files and before the upload starts. It receives the array of `File` objects and must return an array. Use it to filter out files, rename them, or resize them in the browser before they are sent.

## 48: What is the uploadthing package used for on the server?

The `uploadthing` package holds the server code: the file router builders, `createRouteHandler`, the `UTApi` class, `UTFile`, and `UploadThingError`. The `@uploadthing/react` package holds the browser code, so it should be imported only in client components.

## 49: What is the UTApi class?

`UTApi` is a server-side class from `uploadthing/server`. It lets your own code upload, list, rename, and delete files in UploadThing outside of the normal file route flow. Create one instance with your token and call its methods from route handlers, server actions, or scripts.

```ts
import { UTApi } from "uploadthing/server";

export const utapi = new UTApi();
```

## 50: What does UTApi.deleteFiles do?

`deleteFiles` removes one or more files from UploadThing storage by their keys. Call it when a user deletes an item or replaces a file, so the old file does not stay in storage. Check that the user owns the file before you delete it.

# Moderate Questions (51-100)

## 51: How do you upload files from your server with UTApi.uploadFiles?

Create a `UTApi` instance and call `uploadFiles` with the file or files you already have on the server. This skips the file router, so there is no middleware and no callback. Use it for files your code generates, such as a PDF invoice, after you have checked them yourself.

```ts
import { UTApi } from "uploadthing/server";

const utapi = new UTApi();
const response = await utapi.uploadFiles(file);
```

## 52: What do the results of UTApi.uploadFiles contain?

The call returns a result for each file, with a data object for successes and an error for failures. Read the result and check for the error before you save anything. The success data includes the file key and its URL, so store those in your database.

## 53: How do you upload a generated file with a custom name?

Wrap the bytes in a `UTFile`. Its constructor takes the content parts, the file name, and an options object with a MIME type. Pass the `UTFile` to `uploadFiles`, and the stored file keeps that name.

```ts
import { UTApi, UTFile } from "uploadthing/server";

const utapi = new UTApi();
const report = new UTFile([csvText], "report.csv", { type: "text/csv" });
await utapi.uploadFiles(report);
```

## 54: What does customId do on a UTFile?

`customId` is an optional string you attach to the file, so you can find it later with your own ID, such as an order number or a user ID. It is passed in the options object of the `UTFile` constructor. Use it to map files back to your records without storing the key yourself.

## 55: How do you list files with UTApi?

Call `utapi.listFiles` to get a page of files for your app. It is useful for admin screens or for finding orphaned files. Use the pagination options in the docs to fetch more than one page, because a single call does not return every file.

## 56: How do you rename files with UTApi?

Call `utapi.renameFiles` with the file keys and the new names. It changes the display name of the stored file, but it does not change the key. Check the current argument shape in the UTApi reference before you write the call.

## 57: How do you upload a file from a remote URL?

Call `utapi.uploadFilesFromUrl` with a URL string or an array of URLs. UploadThing fetches the file on its side and stores it, so your server does not download and re-upload the bytes. Check the file type and the source before you accept user-provided URLs, because this can fetch any address you pass in.

## 58: How do you delete files with UTApi?

Call `utapi.deleteFiles` with the key or array of keys to remove. Keep the key in your database, so you know which file to delete later. Delete only after confirming the current user owns the record, since the call cannot check ownership for you.

```ts
await utapi.deleteFiles(["abc123.png"]);
```

## 59: What URL format should you use to link a public file?

The generic form is `https://utfs.io/f/<FILE_KEY>`. UploadThing documents this format as the one that always works for public files, and the SDK returns it as the default URL. Prefer the URL from the upload result over building your own, so the link keeps working if storage changes.

## 60: How do you check authentication in middleware?

Read the session from the request inside `.middleware()`, then throw an `UploadThingError` if there is no user. The request object is passed to the function, so you can use the same auth helper your route handlers use. Reject first, and return metadata only for valid users.

```ts
.middleware(async ({ req }) => {
  const session = await getSessionFromRequest(req);
  if (!session) throw new UploadThingError("Unauthorized");
  return { userId: session.userId };
})
```

## 61: How do you read cookies or headers in middleware?

The `req` value in middleware is a standard `Request`, so `req.headers.get("cookie")` returns the raw cookie header. Most apps use their auth library's helper instead of parsing cookies by hand. Use whichever helper your auth setup already provides.

## 62: How do you pass per-user data from middleware to onUploadComplete?

Return an object from `.middleware()`. UploadThing stores it with the upload and passes it to `onUploadComplete` as `metadata`. Keep it to a few IDs, since it is part of the upload record.

```ts
.middleware(async ({ req }) => {
  const user = await getUser(req);
  return { userId: user.id, folder: "avatars" };
})
.onUploadComplete(async ({ metadata, file }) => {
  await saveAvatar(metadata.userId, file.ufsUrl);
});
```

## 63: How do you reject an upload from middleware?

Throw an error inside `.middleware()`. The upload stops before any bytes are accepted, so no file is stored. Throw `UploadThingError` when you want the client to see a clear message.

## 64: What does the client see when middleware throws a plain Error?

A plain `Error` can reach the client as a generic failure, so the message may not be useful to the user. Throw `UploadThingError` with a safe message when you want users to see the reason. Never put database errors or stack traces in the message.

## 65: How do you validate the input value on the server?

Declare a schema with `.input()`. UploadThing parses the client value with that schema before the middleware runs. If the value does not match, the upload is rejected, so the middleware receives only valid data.

## 66: How do you validate input with Zod?

Pass a Zod object schema to `.input()`. Use `z.infer` on the same schema when you want a TypeScript type for the value in your own code. Keep the schema in a shared file, so the client and server use the same rules.

```ts
import { z } from "zod";

const f = createUploadthing();

export const ourFileRouter = {
  postImage: f({ image: { maxFileCount: 4 } })
    .input(z.object({ postId: z.string().min(1) }))
    .middleware(async ({ input, req }) => {
      const user = await getUser(req);
      if (!user) throw new UploadThingError("Unauthorized");
      return { userId: user.id, postId: input.postId };
    })
    .onUploadComplete(async ({ metadata, file }) => {
      await addImageToPost(metadata.postId, file.ufsUrl);
    }),
} satisfies FileRouter;
```

## 67: How do you limit how many uploads a user can make?

UploadThing does not enforce per-user quotas for you, so check them in middleware. Count the user's recent uploads or stored bytes in your database, and throw an error when the user is over the limit. Record the new upload in `onUploadComplete` so the count stays accurate.

## 68: What is the callbackUrl option?

`callbackUrl` is a `config` option of `createRouteHandler`. It is the full absolute URL where UploadThing sends the upload-complete callback. UploadThing tries to detect this URL automatically, and you set it when detection fails, such as behind a proxy.

```ts
export const { GET, POST } = createRouteHandler({
  router: ourFileRouter,
  config: { callbackUrl: "https://app.example.com/api/uploadthing" },
});
```

## 69: Why do callbacks not reach localhost, and how does dev mode handle it?

A cloud service cannot reach `localhost`, so the callback never arrives during local development. In dev mode, the registration step returns a stream of hook payloads instead, and the SDK forwards them to your local route handler. You do not need a public tunnel for the basic dev flow.

## 70: How do callbacks work in production?

In production, UploadThing sends a webhook-style POST to your `callbackUrl` after the upload completes. The request carries a signed header that your handler checks, and then the SDK runs `onUploadComplete`. Make sure the URL is public, uses HTTPS, and points to the same route handler.

## 71: What does the token option in createRouteHandler do?

The `token` option sets the UploadThing token that the handler uses. By default it reads `UPLOADTHING_TOKEN` from the environment. Set it in code only when you have a reason to use a different token, and keep it out of client code.

## 72: What does the logLevel option do?

`logLevel` controls how much the SDK logs on the server. The levels are `Error`, `Warning`, `Info`, `Debug`, and `Trace`, and the default is `Info`. Use `Debug` while troubleshooting, then move back to a quieter level in production.

## 73: How do you set a log format?

The `logFormat` option controls the output shape. The docs list `json`, `logFmt`, `structured`, and `pretty`. The default is `pretty` in development and `json` elsewhere, so production logs can be parsed by a log service.

## 74: Why would you pass a custom fetch to createRouteHandler?

The `fetch` option lets you replace the global `fetch` the SDK uses for its requests. This is useful in tests, where you want to stub network calls, or behind a proxy that needs custom headers. The default is `globalThis.fetch`.

## 75: How do you point the client helpers at a different API host?

Pass a URL as the first argument to `generateUploadButton`, `generateUploadDropzone`, or `generateReactHelpers`. Use this when the upload route is hosted on another domain, such as a separate backend. The default uses the current origin and the `/api/uploadthing` path.

## 76: How do you use UploadThing with the Pages Router?

Use the same file router, but create the route handler in the Pages Router API folder and export it as the docs show for that framework. The client components and `OurFileRouter` type are the same. Follow the Next.js Pages Router guide, because the export shape differs from the App Router.

## 77: How do you use UploadThing with Express?

Import `createRouteHandler` from `uploadthing/express` and mount its handler on the route your client uses, such as `/api/uploadthing`. Parse JSON before the route if your app needs it. Keep the same file router, so the client code stays unchanged.

## 78: What adapters does UploadThing provide?

UploadThing has adapters for several frameworks, including Next.js (App Router and Pages Router), Express, and others listed in the getting started guides. Each adapter exports a `createRouteHandler` for its framework. Pick the import path that matches your framework, such as `uploadthing/next` or `uploadthing/express`.

## 79: How do you build a fully custom upload UI?

Use `generateReactHelpers` and call `useUploadThing` in your component. Start uploads with `startUpload`, read `isUploading`, and handle the callbacks yourself. This gives you a custom layout while the server side stays the same.

## 80: How do you show a preview before the upload starts?

Create an object URL with `URL.createObjectURL(file)` for each selected file and render it in an `img` tag. Revoke the URL with `URL.revokeObjectURL` when the component unmounts or the file is removed, so the browser frees the memory.

## 81: How do you show a loading state during an upload?

Read `isUploading` from `useUploadThing` and use it to disable the form button and show a spinner. This prevents double submits while the upload and the callback are running.

## 82: How do you stop the user from picking more files than the limit?

Set the same limit in the route config with `maxFileCount`, so the server rejects extra files. In the UI, also check the count before calling `startUpload`, so the user gets an early message. The server check is what enforces the limit.

## 83: What does appendOnPaste do?

`config.appendOnPaste` is an option for the upload components. When it is `true`, a user can paste a file from the clipboard into the component. It defaults to `false`, so enable it only when pasting makes sense for your form.

## 84: How do you send an auth header with client uploads?

Pass a `headers` prop to the component, or a `headers` option to the helpers. Use a function when the token can change, so each upload gets the current value. The server reads the header in `.middleware()` through `req.headers`.

## 85: How do you cancel an upload in progress?

Pass an `AbortSignal` as the `signal` option to `useUploadThing`. When you call `abort()` on the controller, the upload stops. Handle the `onUploadAborted` callback to reset your UI.

## 86: What does onUploadAborted do?

`onUploadAborted` runs when an upload is stopped before it finishes, either by the user or by an `AbortSignal`. Use it to clear progress indicators and show a message. It is separate from `onUploadError`, which runs when the upload fails.

## 87: How do you save the uploaded file in your database?

Save the URL or key in `onUploadComplete` on the server, using the `file` argument and the `metadata` you passed in middleware. Doing it on the server is safer than letting the browser save the URL, because the browser could send any value.

## 88: How do you link an uploaded file to a database row?

Store the file key, the URL, the name, and the size in a `files` table, with a foreign key to the owning row. Insert the row in `onUploadComplete`, using the `metadata` to find the owner. Keep the key so you can delete the file later.

## 89: How do you delete the old file when a user replaces an avatar?

After the new upload completes and its row is saved, call `utapi.deleteFiles` with the old key. Delete the old file after the new one is safe, so a failed upload does not leave the user with no avatar.

## 90: How do you test an upload flow without touching production storage?

Use a separate UploadThing app or token for development and test environments. Point `UPLOADTHING_TOKEN` at that app in your test environment file. This keeps test files out of the production app's storage.

## 91: How do you mock UTApi in unit tests?

Replace the module with a mock in Vitest or Jest, so calls like `utapi.deleteFiles` never reach the network. Assert that your code calls the mock with the right keys. This is faster and avoids real charges and side effects.

```ts
import { vi } from "vitest";

vi.mock("uploadthing/server", () => ({
  UTApi: class {
    deleteFiles = vi.fn().mockResolvedValue({ success: true });
  },
}));
```

## 92: How do you test the upload UI end to end?

Use Playwright or Cypress to open the page, pick a file with `setInputFiles`, and wait for the success text. Run the test against a dev or test app with a test token. Check that the file size and type limits show the expected errors.

## 93: How do you set up next/image for UploadThing URLs?

Add the UploadThing hosts to `images.remotePatterns` in `next.config`. Without this entry, `next/image` refuses to load the URL and throws an error. Restrict the protocol, host, and path to what you use.

```js
// next.config.mjs
export default {
  images: {
    remotePatterns: [
      { protocol: "https", hostname: "utfs.io", pathname: "/f/**" },
    ],
  },
};
```

## 94: What does remotePatterns do?

`remotePatterns` is a list of allowed external image sources for `next/image`. Next.js only optimizes images from hosts in this list, which protects your server from being used to fetch arbitrary URLs. Use exact hosts and paths where you can.

## 95: Why does next/image throw an error for an UploadThing image?

The error appears when the image host is not in `remotePatterns`. Add the host, restart the dev server, and try again. If the image still fails, check the URL in the browser, because a wrong host or path causes the same error.

## 96: How do you show an uploaded image with a plain img tag?

Use a normal `img` element with the stored `ufsUrl` as the `src`. This skips the Next.js image optimizer, so `remotePatterns` is not needed. Use it for a quick preview, or when you do not need resizing.

## 97: How do you show a PDF or another non-image file in the UI?

Check the file type from the upload result, then render a link for non-images instead of an `img` tag. Use an icon and the file name, and let the user open the URL in a new tab. Avoid rendering unknown files inline.

## 98: How do you show a thumbnail for an uploaded image?

Use the same image URL and let the layout scale it with CSS, or use `next/image` with explicit `width` and `height` and a `sizes` value. UploadThing does not change the image for you in this setup, so resize in the UI or in your own processing step.

## 99: What should you do with the file name and type from the browser?

Treat them as untrusted input. The browser can send any name or MIME type, so do not use the name as a path on your server, and do not trust the type alone for security decisions. Check the stored file and its type in `onUploadComplete` before you show or process it.

## 100: What changed between UploadThing v6 and v7?

v7 changed the server config, with options such as `token`, `logLevel`, and `ingestUrl` moved into the handler's `config`. The examples use `ufsUrl` for the file URL, and `getSignedURL` is no longer the recommended call for private files. Check the v7 release notes and the migration guide before you upgrade an older project.

# Advanced Questions (101-150)

## 101: How do presigned uploads work, and why do the bytes skip your server?

The browser asks your server to start an upload for a file route. Your server validates the request, builds a signed URL on UploadThing's ingest host, and returns it. The browser then sends the file with a `PUT` to that URL, so the bytes go straight to storage and never pass through your server. Your server only sees the metadata and the completion callback.

## 102: What does the server send back to the client during the upload request?

The server returns one signed upload URL per file. Each URL carries query parameters for the file size, name, expiry, and the route slug, plus an HMAC SHA-256 signature. The client uses the URL as is, so it cannot change the parameters without breaking the signature.

## 103: What happens in the registration step?

After it signs the URLs, the server registers the upload with UploadThing. The request includes the file keys, the metadata from middleware, the `callbackUrl`, and a callback slug. UploadThing stores this so it knows where to send the completion callback later.

## 104: How does the completion callback reach your server?

When the upload finishes, UploadThing sends a POST request to the registered `callbackUrl`. The request carries an `uploadthing-hook` header that identifies it as a hook call, and an `x-uploadthing-signature` header that proves it came from UploadThing. Your route handler runs `onUploadComplete` for that request.

## 105: How should you verify a callback?

The SDK checks the signature for you when you use `createRouteHandler`, so you rarely need to write this yourself. If you build a custom handler, compute an HMAC over the body with your secret and compare it to the signature header with a constant-time check. Reject requests that fail, so attackers cannot trigger `onUploadComplete`.

## 106: What is awaitServerData and when should you use it?

`awaitServerData` is a registration option that makes the upload request wait until your server returns data from `onUploadComplete`. Use it when the client needs that data right away, such as a server-generated ID. It makes the upload take longer, so leave it off when you do not need the value.

## 107: What is the callback-result endpoint for?

When `awaitServerData` is on, the handler sends the value from `onUploadComplete` back to UploadThing through the callback-result step. UploadThing then returns it to the client. Without that option, the client does not wait for the callback result.

## 108: Why do callbacks fail in development, and how do you fix it?

The callback is a server-to-server request, and a machine on the internet cannot reach `localhost`. The SDK handles this in dev mode by streaming the hook payloads back to your local handler. If callbacks fail, check that the dev server is running, that the route handler is mounted at the same path, and that the `callbackUrl` is correct.

## 109: How does the dev-mode stream work?

With `isDev` on, the registration response is a `ReadableStream` rather than plain JSON. Each chunk holds a payload, a signature, and a hook name. The SDK forwards each chunk to your local endpoint as a POST with the matching headers, which simulates the real callback.

## 110: Why should onUploadComplete stay short?

The callback is part of the upload's life cycle, and slow work delays the response and risks a timeout. Keep the handler to fast steps, such as saving the URL. Move heavy work, such as image processing or scanning, to a background job queue that runs after the callback returns.

## 111: How do you make onUploadComplete safe to run more than once?

Webhook-style callbacks can be retried or delivered twice, so the handler must tolerate repeats. Use the file key as a unique key in your database, and insert with an upsert or check for an existing row first. This way a second delivery does not create a duplicate record.

## 112: What should you trust in onUploadComplete?

Trust the `file` data that UploadThing reports and the `metadata` your middleware created on the server. Do not trust values the client sent unless you validated them with `.input()` or checked them in middleware. Re-check permissions in the handler if they matter for the saved record.

## 113: How do you check that a file's content matches its type?

The browser's MIME type can be faked, so check the file's content on the server. Read the first bytes and compare them with the known signature for that format, which is often called the magic bytes. Do this in a background job after the upload, and reject or delete files that do not match.

## 114: How do you handle malware risk in uploads?

Scan the file after it lands, before you show it to other users. Send the file URL to a scanning service or run a scanner in a worker, and mark the file unsafe in your database if it fails. Delete the file with `utapi.deleteFiles` when it is infected, and keep users from loading it until the scan passes.

## 115: How do you make a file private?

Use the `acl` option with the value `private` when you upload with `UTApi` or when you set the ACL for a file route. Public files get `public-read`. The default comes from your app settings, and per-request overrides only work when the app allows them, so check the dashboard setting.

## 116: How do you give a user access to a private file?

Create a short-lived signed access URL on the server, after you check that the user may see the file, and send that URL to the client. The docs describe signed access URLs for private files that expire on their own. Check the current UTApi method name in the reference, since it has changed between versions.

## 117: What is the difference between generateSignedURL and getSignedURL?

Both create signed upload URLs for custom uploads, so they are not the same as access URLs for private files. `generateSignedURL` is the recommended call and returns the `ufsUrl`. `getSignedURL` is not recommended anymore, because it makes an extra API request, which adds latency, and it returns a `url` as well.

## 118: How do you change the ACL of existing files?

Call `utapi.updateACL` with the file keys, the new ACL value, and the key type. Use it when a file that was public must become private, or the reverse. Check the key type option in the reference, because it decides how the keys are read.

## 119: What do you do when a signed URL expires?

Do not store signed URLs in your database, since they expire. Create a new one on demand when the user asks for the file, and check their permission again at that moment. For private files, this keeps access short-lived and tied to the current user.

## 120: How do resumable uploads work?

A resumable upload lets the client continue after a dropped connection instead of sending the whole file again. The client sends a `HEAD` request to the signed URL and reads the `x-ut-range-start` header to learn how many bytes the server has. It then sends the rest of the file with a `PUT` that includes a `Range: bytes=N-` header.

## 121: How would you handle a failed upload in a client?

Catch the error from `onUploadError` and retry with a backoff, since many failures are temporary network issues. For large files, use the resumable flow so only the missing bytes are sent. Tell the user what happened, and let them retry manually after a few attempts.

## 122: What size limits apply to uploads?

Each file route sets its own `maxFileSize`, and the signed URL includes the expected size, so a mismatch fails the upload. Your UploadThing plan can also set limits and storage quotas. Check the current limits on the pricing and limits pages, since they change over time.

## 123: How would you handle very large files?

Use the resumable flow so a network failure does not restart the whole transfer, and raise `maxFileSize` only as far as your product needs. For files of several gigabytes, consider whether a direct cloud bucket with multipart uploads fits better. Also check the plan limits before you promise a size to users.

## 124: How do the signed URL parameters protect against tampering?

The signature covers the parameters, including the size, name, and slug. If a client changes any of them, the signature check fails and the upload is rejected. The client cannot raise the size limit or send a file under a different route.

## 125: What is the security model of UPLOADTHING_TOKEN?

The token grants full API access to your UploadThing app, including uploads, deletes, and ACL changes. Keep it on the server only and never place it in a client bundle or a public repository. Anyone with the token can act as your app, so treat it like a database password.

## 126: How do you rotate the UploadThing token?

Create a new token in the dashboard, deploy it to your environment, and confirm uploads work. Then revoke the old token. Plan the rotation so the old token is not revoked before every running instance has the new value.

## 127: How do you protect the upload endpoint from abuse?

Require authentication in `.middleware()` for every route that stores files, so anonymous users cannot upload. Limit file sizes and counts in the route config, and check per-user quotas in the middleware. Log rejected attempts so you can spot patterns.

## 128: How do you rate limit uploads?

UploadThing does not give you per-user rate limits in the file router, so add them yourself. Keep a counter in a fast store such as Redis, keyed by user ID, and reject the request in `.middleware()` when the limit is reached. Apply the same check to any server-side `UTApi` calls that users can trigger.

## 129: How do you restrict who can delete files?

Put `utapi.deleteFiles` behind a server function that checks ownership in your database. Never pass a raw key from the client straight to the delete call, since the client could delete files it does not own. Log deletes so you can audit them later.

## 130: How do you keep secrets out of client props?

Do not pass tokens or internal IDs to client components as props, since props end up in the page's HTML. Use the `metadata` value on the server to hold secrets, and return only the values the browser needs. Check the `headers` prop too, because it can carry an auth token to the client.

## 131: How does UploadThing handle many uploads at once?

Each upload is an independent request, so many can run in parallel. Your route middleware runs for each one, so keep it fast and avoid heavy database locks. Use connection pooling in your database client, because each middleware call can open a query.

## 132: How are file keys generated, and can someone guess them?

File keys are generated by the server from the app ID and a random seed, so they are not sequential. Guessing a key is impractical, but a public file's key still gives anyone with the URL access. Use private ACLs for files that must not be shared through a link.

## 133: How do you set the callbackUrl behind a proxy or in a container?

Set the `callbackUrl` option to the public HTTPS address of your route handler. Automatic detection often reads the internal host name, which the callback cannot reach. Check the URL with a test upload after each deploy.

## 134: What does the region setting affect?

The signed URL points at a regional ingest host, so the region determines where the upload first lands. Regions are configured for your app, and the docs describe them in the regions guide. Choose the region closest to most of your users, and check the guide for the current options before you rely on a specific one.

## 135: How do you share the file router type in a monorepo?

Put the file router in a shared package, export `OurFileRouter` from it, and import the type in both the server and the client app. Keep the router code in the server build, and export only the type to the client. This keeps the endpoint names and inputs in sync across apps.

## 136: How do you build a type-safe upload helper?

Create one helper with `generateReactHelpers<OurFileRouter>()` and export `useUploadThing` and `uploadFiles` from it. Pass the endpoint names as typed literals, so a typo fails at compile time. Wrap the helper in your own hook when you need shared behavior, such as toasts or logging.

## 137: How should you handle errors from UTApi calls in production?

Check the `error` field on each result and never assume success. Retry transient failures with a backoff, and do not retry validation errors. Log the key and the operation, but not the full token or file contents.

## 138: How do you observe uploads in production?

Set `logLevel` to `Info` or `Warning` and choose a JSON `logFormat` so logs go to your log service in a structured form. Add your own logs in `onUploadComplete` with the file key and user ID. Track the number of failed callbacks, since they show a broken setup.

## 139: How would you design a processing pipeline after upload?

In `onUploadComplete`, save the file record with a status such as `pending`, then enqueue a job. The worker downloads the file, scans it, creates thumbnails, and sets the status to `ready`. If a step fails, the record stays visible as failed, and the job can retry.

## 140: How do you replace a file safely?

Upload the new file first, save its record, and update the owner's pointer in one database transaction. Delete the old file only after the transaction commits. This way a failed upload never leaves the user without a file.

## 141: How do you clean up orphaned files?

Orphans are files uploaded but never linked to a record, such as after a closed tab. Run a scheduled job that lists files with `utapi.listFiles`, compares the keys with your database, and deletes unmatched files older than a grace period. Set the grace period longer than your longest save flow, so you do not delete files still in use.

## 142: How does UploadThing compare with S3 presigned URLs?

With S3, you run the bucket, IAM policies, CORS rules, and the presign code, and you get the lowest-level control. UploadThing handles the signing, the callback, and the React components, so you write less code. The trade-off is that you depend on a third-party service and its pricing.

## 143: How does UploadThing compare with Vercel Blob?

Vercel Blob fits projects that already run on Vercel and want storage bound to that platform. Both let the browser upload directly, and both give you a URL. UploadThing adds prebuilt React components and a file router, while Vercel Blob fits closer to Vercel's own tooling and billing.

## 144: How does UploadThing compare with Cloudinary?

Cloudinary is a media platform with a large set of image and video transformations, delivered through URL parameters. UploadThing focuses on storing files and handling the upload flow in your app. Choose Cloudinary when you need heavy media processing, and UploadThing when you mainly need reliable uploads with a simple server model.

## 145: Where should image resizing happen?

You can resize in the browser before upload, in a background job after upload, or on the fly through a delivery service. Browser resizing reduces upload size but cannot be trusted for security. A background job or a delivery service gives you one consistent output, so it is usually the better choice for product images.

## 146: When would you choose your own S3 bucket over UploadThing?

Pick your own bucket when you need control over data location, custom lifecycle rules, or a contract with your cloud provider. It also makes sense when you already have IAM, backups, and monitoring in place. UploadThing saves setup time, but a large app with strict rules may prefer to own the storage layer.

## 147: How do storage and bandwidth costs compare?

Your cost depends on how much you store, how often files are downloaded, and the plan you choose. Serving files through a CDN with long cache headers reduces repeated downloads. Compare the current UploadThing pricing with S3 and Vercel Blob using your own usage numbers, not a generic rate.

## 148: How would you migrate files off UploadThing?

List every file key your database stores, download each file, and upload it to the new storage with the same key or a mapping table. Update the stored URLs in batches, and keep a redirect or a proxy for old links during the switch. Verify a sample of files before you delete anything from UploadThing.

## 149: What would you check before launching an app that uses UploadThing?

Confirm that `UPLOADTHING_TOKEN` is set only on the server, the callback URL is public and matches the route handler, and each route checks authentication. Test a real upload and callback in the production environment, and check the size and count limits. Also confirm `next/image` hosts, deletion rules, and the logging level.

## 150: How would you design uploads for a multi-tenant SaaS app?

Create a route per file category and check the tenant ID in middleware against the signed-in user's membership. Store the tenant ID in the metadata and in the database row, and filter every list and delete by tenant. Give each tenant its own quota, and make sure one tenant's files can never be listed or deleted through another tenant's request.
