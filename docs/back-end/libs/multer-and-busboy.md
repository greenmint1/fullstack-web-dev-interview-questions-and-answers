# Multer and Busboy Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers about Multer and Busboy: 50 easy, 50 moderate and 50 advanced. Multer is an Express middleware for handling `multipart/form-data` uploads, and Busboy is the streaming multipart parser that Multer uses under the hood. The answers target Multer 2.x (the 2.2.0 security release is the latest one covered here) and Busboy 1.x (1.6.0), with JavaScript and Node.js code examples.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Multer?](#1-what-is-multer)
- [2: What is Busboy?](#2-what-is-busboy)
- [3: How are Multer and Busboy related?](#3-how-are-multer-and-busboy-related)
- [4: What is multipart/form-data?](#4-what-is-multipartform-data)
- [5: How do you install Multer?](#5-how-do-you-install-multer)
- [6: How do you install Busboy?](#6-how-do-you-install-busboy)
- [7: What does a multipart request body look like?](#7-what-does-a-multipart-request-body-look-like)
- [8: What is the boundary?](#8-what-is-the-boundary)
- [9: How do you create a Multer instance with default settings?](#9-how-do-you-create-a-multer-instance-with-default-settings)
- [10: What does upload.single('avatar') do?](#10-what-does-uploadsingleavatar-do)
- [11: Where does the uploaded file appear on the request?](#11-where-does-the-uploaded-file-appear-on-the-request)
- [12: Where do text fields from a multipart form go?](#12-where-do-text-fields-from-a-multipart-form-go)
- [13: What does upload.array('photos', 5) do?](#13-what-does-uploadarrayphotos-5-do)
- [14: What does upload.fields() do?](#14-what-does-uploadfields-do)
- [15: What does upload.any() do, and why be careful with it?](#15-what-does-uploadany-do-and-why-be-careful-with-it)
- [16: What does upload.none() do?](#16-what-does-uploadnone-do)
- [17: What is the difference between memory storage and disk storage?](#17-what-is-the-difference-between-memory-storage-and-disk-storage)
- [18: How do you use memory storage explicitly?](#18-how-do-you-use-memory-storage-explicitly)
- [19: How do you use disk storage?](#19-how-do-you-use-disk-storage)
- [20: What does the dest option do?](#20-what-does-the-dest-option-do)
- [21: What properties does req.file have with memory storage?](#21-what-properties-does-reqfile-have-with-memory-storage)
- [22: What properties does req.file have with disk storage?](#22-what-properties-does-reqfile-have-with-disk-storage)
- [23: What is originalname, and can you trust it?](#23-what-is-originalname-and-can-you-trust-it)
- [24: What is mimetype, and can you trust it?](#24-what-is-mimetype-and-can-you-trust-it)
- [25: What does the limits option do?](#25-what-does-the-limits-option-do)
- [26: What happens when you do not set limits?](#26-what-happens-when-you-do-not-set-limits)
- [27: What error do you get when a file is too big?](#27-what-error-do-you-get-when-a-file-is-too-big)
- [28: What is MulterError?](#28-what-is-multererror)
- [29: How do you handle Multer errors in Express?](#29-how-do-you-handle-multer-errors-in-express)
- [30: What is fileFilter?](#30-what-is-filefilter)
- [31: How do you reject a file in fileFilter?](#31-how-do-you-reject-a-file-in-filefilter)
- [32: What does cb(null, true) do in fileFilter?](#32-what-does-cbnull-true-do-in-filefilter)
- [33: What does cb(null, false) do in fileFilter?](#33-what-does-cbnull-false-do-in-filefilter)
- [34: How do you use Multer in a route?](#34-how-do-you-use-multer-in-a-route)
- [35: Why does middleware order matter for uploads?](#35-why-does-middleware-order-matter-for-uploads)
- [36: What does fieldname mean on a file object?](#36-what-does-fieldname-mean-on-a-file-object)
- [37: What does encoding mean on a file object?](#37-what-does-encoding-mean-on-a-file-object)
- [38: What does preservePath do?](#38-what-does-preservepath-do)
- [39: What is the default charset for text fields?](#39-what-is-the-default-charset-for-text-fields)
- [40: Does Multer write files to disk when you use memory storage?](#40-does-multer-write-files-to-disk-when-you-use-memory-storage)
- [41: How do you save a file from memory storage to disk?](#41-how-do-you-save-a-file-from-memory-storage-to-disk)
- [42: Why can't you use express.json() for file uploads?](#42-why-cant-you-use-expressjson-for-file-uploads)
- [43: What is a Buffer?](#43-what-is-a-buffer)
- [44: What is a stream in Node.js?](#44-what-is-a-stream-in-nodejs)
- [45: Where does Multer create the destination folder?](#45-where-does-multer-create-the-destination-folder)
- [46: What does the filename function in disk storage receive?](#46-what-does-the-filename-function-in-disk-storage-receive)
- [47: What is the flush option in diskStorage?](#47-what-is-the-flush-option-in-diskstorage)
- [48: Does Multer add a file extension when you use disk storage?](#48-does-multer-add-a-file-extension-when-you-use-disk-storage)
- [49: What happens when a client sends a file to a field the route does not accept?](#49-what-happens-when-a-client-sends-a-file-to-a-field-the-route-does-not-accept)
- [50: What is Busboy's factory function?](#50-what-is-busboys-factory-function)

### Moderate Questions (51-100)

- [51: How do you generate safe, unique file names with disk storage?](#51-how-do-you-generate-safe-unique-file-names-with-disk-storage)
- [52: How do you choose a destination folder per user?](#52-how-do-you-choose-a-destination-folder-per-user)
- [53: How do you allow only certain file types with fileFilter?](#53-how-do-you-allow-only-certain-file-types-with-filefilter)
- [54: Why use an Error or a MulterError in fileFilter instead of cb(null, false)?](#54-why-use-an-error-or-a-multererror-in-filefilter-instead-of-cbnull-false)
- [55: How do you pass a custom limit based on the request?](#55-how-do-you-pass-a-custom-limit-based-on-the-request)
- [56: How do you return a clean JSON error for every upload problem?](#56-how-do-you-return-a-clean-json-error-for-every-upload-problem)
- [57: What does LIMIT_FILE_SIZE mean, and how do you show it to users?](#57-what-does-limit_file_size-mean-and-how-do-you-show-it-to-users)
- [58: What does LIMIT_UNEXPECTED_FILE mean?](#58-what-does-limit_unexpected_file-mean)
- [59: How do you limit the number of files and the number of text fields?](#59-how-do-you-limit-the-number-of-files-and-the-number-of-text-fields)
- [60: What is fieldSize, and how is it different from fileSize?](#60-what-is-fieldsize-and-how-is-it-different-from-filesize)
- [61: What does the default fieldNameSize limit do?](#61-what-does-the-default-fieldnamesize-limit-do)
- [62: How does a file stream get cut off when it hits fileSize in Busboy?](#62-how-does-a-file-stream-get-cut-off-when-it-hits-filesize-in-busboy)
- [63: How do you read the text fields and files in the same route with Multer fields()?](#63-how-do-you-read-the-text-fields-and-files-in-the-same-route-with-multer-fields)
- [64: What is the difference between req.body values and req.files values for array fields?](#64-what-is-the-difference-between-reqbody-values-and-reqfiles-values-for-array-fields)
- [65: How do you validate text fields that arrive with a file?](#65-how-do-you-validate-text-fields-that-arrive-with-a-file)
- [66: Why do you need to clean up files when validation fails?](#66-why-do-you-need-to-clean-up-files-when-validation-fails)
- [67: What happens to disk files when a request is aborted mid-upload?](#67-what-happens-to-disk-files-when-a-request-is-aborted-mid-upload)
- [68: What is the difference between disk storage and memory storage for a 500 MB upload?](#68-what-is-the-difference-between-disk-storage-and-memory-storage-for-a-500-mb-upload)
- [69: How do you convert a memory-storage upload into a readable stream?](#69-how-do-you-convert-a-memory-storage-upload-into-a-readable-stream)
- [70: How do you get the file size before processing a disk upload?](#70-how-do-you-get-the-file-size-before-processing-a-disk-upload)
- [71: How do you upload a file to Amazon S3 after Multer finishes?](#71-how-do-you-upload-a-file-to-amazon-s3-after-multer-finishes)
- [72: Should you use memory storage or disk storage before an S3 upload?](#72-should-you-use-memory-storage-or-disk-storage-before-an-s3-upload)
- [73: What does the Upload helper from @aws-sdk/lib-storage do?](#73-what-does-the-upload-helper-from-aws-sdklib-storage-do)
- [74: How do you stream a Busboy file directly to S3?](#74-how-do-you-stream-a-busboy-file-directly-to-s3)
- [75: Why should you wait for every upload to finish before you send the response?](#75-why-should-you-wait-for-every-upload-to-finish-before-you-send-the-response)
- [76: How do you handle a file that is too big when you stream it to S3?](#76-how-do-you-handle-a-file-that-is-too-big-when-you-stream-it-to-s3)
- [77: What is the difference between a file event and a field event in Busboy?](#77-what-is-the-difference-between-a-file-event-and-a-field-event-in-busboy)
- [78: What is the info object on the file event?](#78-what-is-the-info-object-on-the-file-event)
- [79: Why must you consume every file stream in Busboy?](#79-why-must-you-consume-every-file-stream-in-busboy)
- [80: What does the close event on the Busboy parser mean?](#80-what-does-the-close-event-on-the-busboy-parser-mean)
- [81: What events does Busboy emit when a limit is reached?](#81-what-events-does-busboy-emit-when-a-limit-is-reached)
- [82: How do you use Busboy with Express?](#82-how-do-you-use-busboy-with-express)
- [83: Why should you not use info.filename as a file path in Busboy?](#83-why-should-you-not-use-infofilename-as-a-file-path-in-busboy)
- [84: What is the default for preservePath in Busboy?](#84-what-is-the-default-for-preservepath-in-busboy)
- [85: How do you set a per-request timeout for large uploads?](#85-how-do-you-set-a-per-request-timeout-for-large-uploads)
- [86: How do you handle upload progress?](#86-how-do-you-handle-upload-progress)
- [87: Why might a multipart request from a browser fail with a 413 status before Multer runs?](#87-why-might-a-multipart-request-from-a-browser-fail-with-a-413-status-before-multer-runs)
- [88: What is the best way to test a Multer route?](#88-what-is-the-best-way-to-test-a-multer-route)
- [89: How do you test a file that is too big without a large fixture?](#89-how-do-you-test-a-file-that-is-too-big-without-a-large-fixture)
- [90: What does the file.mimetype value look like for a text-based file like CSV?](#90-what-does-the-filemimetype-value-look-like-for-a-text-based-file-like-csv)
- [91: What is the difference between upload.single and upload.array for the same field name?](#91-what-is-the-difference-between-uploadsingle-and-uploadarray-for-the-same-field-name)
- [92: How do you upload a file and a JSON-like object together?](#92-how-do-you-upload-a-file-and-a-json-like-object-together)
- [93: How does Multer handle an empty file input?](#93-how-does-multer-handle-an-empty-file-input)
- [94: How do you accept an optional file?](#94-how-do-you-accept-an-optional-file)
- [95: How do you save uploads in a different folder for each environment?](#95-how-do-you-save-uploads-in-a-different-folder-for-each-environment)
- [96: Why can a large memory upload slow down the whole server?](#96-why-can-a-large-memory-upload-slow-down-the-whole-server)
- [97: How do you limit how many uploads run at the same time?](#97-how-do-you-limit-how-many-uploads-run-at-the-same-time)
- [98: What is the difference between a 400 and a 413 status for upload errors?](#98-what-is-the-difference-between-a-400-and-a-413-status-for-upload-errors)
- [99: How do you let the browser send a file with fetch?](#99-how-do-you-let-the-browser-send-a-file-with-fetch)
- [100: What is a common cause of Multer not seeing any body fields?](#100-what-is-a-common-cause-of-multer-not-seeing-any-body-fields)

### Advanced Questions (101-150)

- [101: How does Busboy parse a multipart body without loading it all into memory?](#101-how-does-busboy-parse-a-multipart-body-without-loading-it-all-into-memory)
- [102: What do highWaterMark and fileHwm control in Busboy?](#102-what-do-highwatermark-and-filehwm-control-in-busboy)
- [103: How does backpressure work between the request and a file stream?](#103-how-does-backpressure-work-between-the-request-and-a-file-stream)
- [104: Why is pipeline from node:stream/promises better than pipe for upload code?](#104-why-is-pipeline-from-nodestreampromises-better-than-pipe-for-upload-code)
- [105: What is the storage engine interface in Multer?](#105-what-is-the-storage-engine-interface-in-multer)
- [106: How do you write a custom Multer storage engine?](#106-how-do-you-write-a-custom-multer-storage-engine)
- [107: Why does _removeFile matter?](#107-why-does-_removefile-matter)
- [108: What is the difference between memory storage and disk storage in terms of request failure?](#108-what-is-the-difference-between-memory-storage-and-disk-storage-in-terms-of-request-failure)
- [109: What is a partial file, and how can you detect one?](#109-what-is-a-partial-file-and-how-can-you-detect-one)
- [110: How do you clean up when the client disconnects during an upload?](#110-how-do-you-clean-up-when-the-client-disconnects-during-an-upload)
- [111: What is the CVE-2026-5079 problem in Multer, and how do you avoid it?](#111-what-is-the-cve-2026-5079-problem-in-multer-and-how-do-you-avoid-it)
- [112: What is the CVE-2026-5038 problem in Multer?](#112-what-is-the-cve-2026-5038-problem-in-multer)
- [113: How do you choose the Multer version for a new project?](#113-how-do-you-choose-the-multer-version-for-a-new-project)
- [114: Why is Busboy 1.x not the same as @fastify/busboy?](#114-why-is-busboy-1x-not-the-same-as-fastifybusboy)
- [115: How does the request path differ between Multer and direct Busboy use?](#115-how-does-the-request-path-differ-between-multer-and-direct-busboy-use)
- [116: What is a zip bomb, and does it apply to multipart uploads?](#116-what-is-a-zip-bomb-and-does-it-apply-to-multipart-uploads)
- [117: How do you check the real file type of an upload?](#117-how-do-you-check-the-real-file-type-of-an-upload)
- [118: Can you check the file type while streaming, before the upload finishes?](#118-can-you-check-the-file-type-while-streaming-before-the-upload-finishes)
- [119: How do you prevent path traversal with uploads?](#119-how-do-you-prevent-path-traversal-with-uploads)
- [120: What does preservePath add to path traversal risk?](#120-what-does-preservepath-add-to-path-traversal-risk)
- [121: How do you set a file size limit that works for both memory and disk?](#121-how-do-you-set-a-file-size-limit-that-works-for-both-memory-and-disk)
- [122: What is a slowloris-style attack on uploads?](#122-what-is-a-slowloris-style-attack-on-uploads)
- [123: Why does a stream error need an error listener on the file stream?](#123-why-does-a-stream-error-need-an-error-listener-on-the-file-stream)
- [124: How do you handle the error event on the Busboy parser?](#124-how-do-you-handle-the-error-event-on-the-busboy-parser)
- [125: What is the difference between a MulterError and a plain Error from Multer?](#125-what-is-the-difference-between-a-multererror-and-a-plain-error-from-multer)
- [126: How do you stop accepting files after the first invalid one?](#126-how-do-you-stop-accepting-files-after-the-first-invalid-one)
- [127: What happens to the rest of the request after fileFilter rejects a file with cb(null, false)?](#127-what-happens-to-the-rest-of-the-request-after-filefilter-rejects-a-file-with-cbnull-false)
- [128: How does the order of fields and files affect Multer?](#128-how-does-the-order-of-fields-and-files-affect-multer)
- [129: How do you stop the parser when a text field is too long?](#129-how-do-you-stop-the-parser-when-a-text-field-is-too-long)
- [130: What is the memory cost of many small text fields?](#130-what-is-the-memory-cost-of-many-small-text-fields)
- [131: How do you test backpressure in an upload handler?](#131-how-do-you-test-backpressure-in-an-upload-handler)
- [132: What is the risk of starting an S3 upload before the file is fully validated?](#132-what-is-the-risk-of-starting-an-s3-upload-before-the-file-is-fully-validated)
- [133: How do you handle virus scanning in an upload pipeline?](#133-how-do-you-handle-virus-scanning-in-an-upload-pipeline)
- [134: Should uploads go through your app server or straight to object storage?](#134-should-uploads-go-through-your-app-server-or-straight-to-object-storage)
- [135: How do you make an upload route resumable?](#135-how-do-you-make-an-upload-route-resumable)
- [136: How does Multer decide the field name when a file has no name?](#136-how-does-multer-decide-the-field-name-when-a-file-has-no-name)
- [137: How do you avoid memory spikes when Multer stores many small files?](#137-how-do-you-avoid-memory-spikes-when-multer-stores-many-small-files)
- [138: What is the role of the highWaterMark in disk writes for uploads?](#138-what-is-the-role-of-the-highwatermark-in-disk-writes-for-uploads)
- [139: Why does Multer need an explicit storage option for production?](#139-why-does-multer-need-an-explicit-storage-option-for-production)
- [140: How do you run Multer safely behind a load balancer with several instances?](#140-how-do-you-run-multer-safely-behind-a-load-balancer-with-several-instances)
- [141: How do you handle a request that sends the same field name for different file types?](#141-how-do-you-handle-a-request-that-sends-the-same-field-name-for-different-file-types)
- [142: Design question: how would you build an avatar upload for a large app?](#142-design-question-how-would-you-build-an-avatar-upload-for-a-large-app)
- [143: Design question: how would you accept 2 GB video uploads?](#143-design-question-how-would-you-accept-2-gb-video-uploads)
- [144: Design question: how would you protect an upload route that is open to the public?](#144-design-question-how-would-you-protect-an-upload-route-that-is-open-to-the-public)
- [145: Design question: how do you test that a route rejects a file type that is spoofed?](#145-design-question-how-do-you-test-that-a-route-rejects-a-file-type-that-is-spoofed)
- [146: How do you monitor uploads in production?](#146-how-do-you-monitor-uploads-in-production)
- [147: How do you keep an upload folder from filling the disk?](#147-how-do-you-keep-an-upload-folder-from-filling-the-disk)
- [148: Why should you not trust the Content-Length header for upload size?](#148-why-should-you-not-trust-the-content-length-header-for-upload-size)
- [149: What happens if the same Busboy instance is used for two requests?](#149-what-happens-if-the-same-busboy-instance-is-used-for-two-requests)
- [150: How would you explain the trade-offs of Multer and Busboy to a team?](#150-how-would-you-explain-the-trade-offs-of-multer-and-busboy-to-a-team)

---

# Easy Questions (1-50)

## 1: What is Multer?

Multer is a Node.js middleware for Express that handles `multipart/form-data` requests. That is the content type browsers use for forms with file inputs. Multer reads the request body, saves the files (in memory or on disk), and puts the file details on `req.file` or `req.files`. Text fields go to `req.body`.

## 2: What is Busboy?

Busboy is a low-level Node.js library that parses `multipart/form-data` streams. It emits events for each field and each file as it reads them, so it never has to load the whole request into memory first. Multer is built on top of Busboy.

## 3: How are Multer and Busboy related?

Multer is the Express-friendly layer. It adds route helpers like `single()` and `array()`, storage engines, and error handling. Busboy does the actual parsing. If you only need a small amount of control, you can use Busboy directly with a plain `http` server. If you want Express middleware with less code, use Multer.

## 4: What is multipart/form-data?

It is an HTTP request body format that splits the body into parts, separated by a boundary string. Each part has its own headers and content. A part can be a text field or a file. Browsers use this format when a form has `enctype="multipart/form-data"`, which is required for file inputs.

## 5: How do you install Multer?

Run `npm install multer`. Then import it in your app with `const multer = require('multer');` or `import multer from 'multer';`. Multer works with Express, so install `express` too if your project does not have it yet.

## 6: How do you install Busboy?

Run `npm install busboy`. The package is for Node.js. Version 1.x takes a config object and returns a writable parser stream, so you pipe the request into it.

## 7: What does a multipart request body look like?

Here is a small example. Each part starts with the boundary, then part headers, a blank line, and the content.

```text
POST /upload HTTP/1.1
Content-Type: multipart/form-data; boundary=----WebKitFormBoundary7MA4YWxk

------WebKitFormBoundary7MA4YWxk
Content-Disposition: form-data; name="title"

My photo
------WebKitFormBoundary7MA4YWxk
Content-Disposition: form-data; name="avatar"; filename="me.png"
Content-Type: image/png

<binary data>
------WebKitFormBoundary7MA4YWxk--
```

## 8: What is the boundary?

The boundary is a string that separates the parts in a multipart body. It is listed in the `Content-Type` header as `boundary=...`. The parser uses it to find where each part starts and ends, so it must not appear inside the file data.

## 9: How do you create a Multer instance with default settings?

Call `multer()` with no options. The default storage keeps files in memory, so each file is available as a `buffer` on the request object.

```js
const express = require("express");
const multer = require("multer");

const app = express();
const upload = multer();

app.post("/profile", upload.single("avatar"), (req, res) => {
  res.json({ name: req.file.originalname, size: req.file.size });
});
```

## 10: What does upload.single('avatar') do?

It returns an Express middleware that accepts one file in the form field named `avatar`. The file goes to `req.file`. Text fields go to `req.body`. If the request has more than one file in that field, or a file in a field with another name, Multer raises an error.

## 11: Where does the uploaded file appear on the request?

For `single()`, the file is on `req.file`. For `array()` and `any()`, it is in `req.files` as an array. For `fields()`, `req.files` is an object keyed by field name. For `none()`, there are no files.

## 12: Where do text fields from a multipart form go?

They go to `req.body`, as strings, the same as in a URL-encoded form. Multer only parses the parts it is told to handle. Any text field in the form ends up in `req.body`, and file fields go to `req.file` or `req.files`.

## 13: What does upload.array('photos', 5) do?

It accepts up to five files in the field named `photos`. The files are placed in `req.files` as an array. If a client sends more than five files, Multer raises a `LIMIT_UNEXPECTED_FILE` error.

```js
app.post("/gallery", upload.array("photos", 5), (req, res) => {
  res.json({ count: req.files.length });
});
```

## 14: What does upload.fields() do?

It accepts files from several named fields in one route. You pass an array of objects with a `name` and an optional `maxCount`. The files are placed in `req.files` as an object, where each key is a field name.

```js
const cpUpload = upload.fields([
  { name: "avatar", maxCount: 1 },
  { name: "gallery", maxCount: 8 },
]);

app.post("/profile", cpUpload, (req, res) => {
  const avatar = req.files.avatar[0];
  const gallery = req.files.gallery ?? [];
  res.json({ avatar: avatar.originalname, gallery: gallery.length });
});
```

## 15: What does upload.any() do, and why be careful with it?

`any()` accepts files from any field name and puts them all in `req.files` as an array. It is handy when you do not know the field names ahead of time. It is risky because a client can send files in any field, so you have to check each file yourself. Do not use it as global middleware for the whole app.

## 16: What does upload.none() do?

It accepts only text fields. If the client sends a file, Multer raises a `LIMIT_UNEXPECTED_FILE` error. Use it for a route that takes `multipart/form-data` but should never receive files.

## 17: What is the difference between memory storage and disk storage?

With memory storage, Multer keeps each file in a `Buffer` in RAM. With disk storage, Multer writes each file to a folder on the server and gives you the path. Memory storage is simpler and fast for small files. Disk storage is safer for large files, because they do not fill up the process memory.

## 18: How do you use memory storage explicitly?

Pass `multer.memoryStorage()` as the `storage` option. This is the same as the default.

```js
const upload = multer({ storage: multer.memoryStorage() });
```

## 19: How do you use disk storage?

Pass `multer.diskStorage()` with a `destination` and a `filename` function. The `destination` can be a string or a function. The `filename` function sets the name the file is saved under.

```js
const storage = multer.diskStorage({
  destination: "uploads/",
  filename: (req, file, cb) => {
    cb(null, `${Date.now()}-${file.originalname}`);
  },
});

const upload = multer({ storage });
```

## 20: What does the dest option do?

`dest` is a shortcut. `multer({ dest: 'uploads/' })` is the same as using disk storage with that folder and random file names. Files are saved with names that Multer generates, which have no extension. For control over file names, use `multer.diskStorage()` instead.

## 21: What properties does req.file have with memory storage?

The common properties are `fieldname`, `originalname`, `encoding`, `mimetype`, and `size`. Memory storage adds `buffer`, which holds the file bytes. There is no `path` or `filename` with memory storage.

## 22: What properties does req.file have with disk storage?

The common properties are the same as memory storage. Disk storage adds `destination`, `filename`, and `path`. The `path` is the full location of the saved file, which you can pass to `fs` functions.

## 23: What is originalname, and can you trust it?

`originalname` is the file name the client sent in the `Content-Disposition` header. It is useful for display, but a client can send any value. It can include path segments such as `../`, very long strings, or characters that are not safe for a file system. Do not use it as a file path without cleaning it first.

## 24: What is mimetype, and can you trust it?

`mimetype` is the `Content-Type` the client sent for that part. The client controls this value, so a file named `script.exe` can be sent as `image/png`. Use it as a hint only, and check the actual file bytes if the type matters for security.

## 25: What does the limits option do?

`limits` sets caps on the size and count of parts in the request. Examples are `fileSize` (bytes per file), `files` (number of files), `fields` (number of text fields), and `fieldSize` (bytes per text field). When a limit is hit, Multer stops and raises an error.

## 26: What happens when you do not set limits?

Multer uses its defaults. For `fileSize`, `files`, and `parts`, the default is no limit, so a client can send very large files and fill up disk or memory. Always set `fileSize` and `files` for public routes.

```js
const upload = multer({
  storage: multer.memoryStorage(),
  limits: {
    fileSize: 5 * 1024 * 1024, // 5 MB per file
    files: 3,
  },
});
```

## 27: What error do you get when a file is too big?

Multer raises a `MulterError` with the code `LIMIT_FILE_SIZE`. The error is passed to the next middleware, so you handle it with an error middleware in Express.

## 28: What is MulterError?

`MulterError` is the error class Multer uses for problems caused by the upload itself. You get it from `multer.MulterError`. It has a `code` property, such as `LIMIT_FILE_SIZE` or `LIMIT_UNEXPECTED_FILE`, and a `field` property when the problem is about a specific field.

## 29: How do you handle Multer errors in Express?

Add an error middleware with four arguments after your routes. Check whether the error is a `multer.MulterError` and send a clear response. Other errors can go to the default handler.

```js
app.use((err, req, res, next) => {
  if (err instanceof multer.MulterError) {
    return res.status(400).json({ error: err.code, field: err.field });
  }
  next(err);
});
```

## 30: What is fileFilter?

`fileFilter` is a function Multer calls for each file before saving it. It receives `req`, `file`, and a callback. You use it to accept or reject a file based on its name, type, or other details.

## 31: How do you reject a file in fileFilter?

Call the callback with `(null, false)` to skip the file. The request still continues, and the file is not saved. Call it with an `Error` to fail the whole request.

```js
const upload = multer({
  storage: multer.memoryStorage(),
  fileFilter: (req, file, cb) => {
    if (file.mimetype === "image/png" || file.mimetype === "image/jpeg") {
      cb(null, true);
    } else {
      cb(null, false);
    }
  },
});
```

## 32: What does cb(null, true) do in fileFilter?

It accepts the file. Multer then stores it with the storage engine and adds it to `req.file` or `req.files`.

## 33: What does cb(null, false) do in fileFilter?

It skips the file. The file is not stored and does not appear on the request. For `array()`, a skipped file does not count toward `maxCount`. Your handler still runs, so you should check that the file you need is present.

## 34: How do you use Multer in a route?

Place the Multer middleware before your handler. The middleware reads the body, fills in `req.file` or `req.files`, and then calls `next()`. Your handler can then read the file and the text fields.

```js
app.post("/docs", upload.single("doc"), (req, res) => {
  if (!req.file) {
    return res.status(400).json({ error: "No file sent" });
  }
  res.status(201).json({ name: req.file.originalname });
});
```

## 35: Why does middleware order matter for uploads?

Multer must run before any code that reads the file. It fills in `req.file` and `req.files`, so a validation step placed before Multer sees empty values. A JSON body parser like `express.json()` does not read `multipart/form-data`, so it does not replace Multer on upload routes.

## 36: What does fieldname mean on a file object?

It is the name of the form field the file came from. For example, if the input is `<input type="file" name="avatar">`, then `fieldname` is `avatar`. You use it to tell files apart when a route accepts several fields.

## 37: What does encoding mean on a file object?

It is the `Content-Transfer-Encoding` value the client sent for that part, such as `7bit` or `binary`. It describes how the part was encoded in the request. Most apps do not need to use it.

## 38: What does preservePath do?

By default, Multer removes the folder parts from the client file name, so `a/b/c.txt` becomes `c.txt`. With `preservePath: true`, the path stays in `originalname`. It does not clean the path for you, so keep it off unless you have a special reason.

## 39: What is the default charset for text fields?

Multer uses `utf8` for text field values when the part does not declare a charset. You can change it with `defCharset`. Non-extended header parameters, such as the file name in some older clients, default to `latin1` through `defParamCharset`.

## 40: Does Multer write files to disk when you use memory storage?

No. Memory storage keeps the bytes in a Buffer on the request. The data stays in process memory until the request ends or you write it somewhere yourself.

## 41: How do you save a file from memory storage to disk?

Use `fs.promises.writeFile` with the buffer and a path you chose. Make sure the path is safe and the folder exists.

```js
const fs = require("node:fs/promises");
const path = require("node:path");

async function saveReport(file) {
  await fs.mkdir("uploads", { recursive: true });
  await fs.writeFile(path.join("uploads", "report.pdf"), file.buffer);
}
```

## 42: Why can't you use express.json() for file uploads?

`express.json()` only parses JSON bodies. A file upload uses `multipart/form-data`, which JSON parsing does not understand. You need Multer, Busboy, or another multipart parser to read files.

## 43: What is a Buffer?

A Buffer is a Node.js object that holds raw bytes. Memory storage gives you the file contents as a Buffer on `req.file.buffer`. You can pass a Buffer to `fs.writeFile`, to a hash function, or to an upload API.

## 44: What is a stream in Node.js?

A stream is an object that moves data in chunks instead of all at once. Readable streams produce data, and writable streams accept it. Busboy gives each file as a readable stream, so you can process large files without holding them in memory.

## 45: Where does Multer create the destination folder?

With disk storage, Multer creates the folder only when `destination` is a string. If you give it a function, the function must create the folder itself.

## 46: What does the filename function in disk storage receive?

It receives `req`, the `file` object, and a callback. You call `cb(null, name)` with the file name you want. The name should be safe, unique, and free of path segments.

## 47: What is the flush option in diskStorage?

`flush` is a boolean that is off by default. When it is on, Multer makes sure the file contents reach the disk (with an fsync) before your handler runs. It does not sync the folder entry. Use it when you need a file to be durable right after upload.

## 48: Does Multer add a file extension when you use disk storage?

No. The `filename` function you provide decides the full file name. Multer does not add an extension, so include it yourself. For the default `dest` option, the saved files have no extension at all.

## 49: What happens when a client sends a file to a field the route does not accept?

Multer raises `LIMIT_UNEXPECTED_FILE` when a file arrives in a field name the route does not list. The error goes to your error middleware, and your handler does not run.

## 50: What is Busboy's factory function?

In Busboy 1.x, the module exports a function called `busboy`. You call it with a config object, usually with the request headers, and it returns a writable parser stream. You then pipe the request into it and listen for events.

```js
const http = require("node:http");
const busboy = require("busboy");

http
  .createServer((req, res) => {
    if (req.method === "POST") {
      const bb = busboy({ headers: req.headers });
      bb.on("field", (name, value) => console.log("field", name, value));
      bb.on("file", (name, file, info) => {
        console.log("file", name, info.filename);
        file.resume(); // always consume the file stream
      });
      bb.on("close", () => res.end("done"));
      req.pipe(bb);
    } else {
      res.end();
    }
  })
  .listen(3000);
```

# Moderate Questions (51-100)

## 51: How do you generate safe, unique file names with disk storage?

Use `crypto.randomUUID()` for the base name and keep only a safe extension from the original name. The UUID avoids clashes, and the extension lets other tools know the file type. Never trust the client file name for the path.

```js
const crypto = require("node:crypto");
const path = require("node:path");

const storage = multer.diskStorage({
  destination: "uploads/",
  filename: (req, file, cb) => {
    const ext = path.extname(file.originalname).toLowerCase();
    cb(null, `${crypto.randomUUID()}${ext}`);
  },
});
```

## 52: How do you choose a destination folder per user?

Pass a function as `destination`. Inside it, read values from `req`, such as the user ID that an auth middleware set earlier. Create the folder yourself, and check that the user ID is safe to use in a path.

```js
const fs = require("node:fs");

const storage = multer.diskStorage({
  destination: (req, file, cb) => {
    const dir = path.join("uploads", String(req.user.id));
    fs.mkdir(dir, { recursive: true }, (err) => cb(err, dir));
  },
  filename: (req, file, cb) => cb(null, crypto.randomUUID()),
});
```

## 53: How do you allow only certain file types with fileFilter?

Check an allowlist of MIME types and, ideally, the file extension too. Reject anything else with `cb(null, false)` or an error. Remember that `mimetype` comes from the client, so this is a first check, not a full security check.

```js
const ALLOWED = new Set(["image/png", "image/jpeg", "image/webp"]);

const upload = multer({
  storage: multer.memoryStorage(),
  fileFilter: (req, file, cb) => {
    if (!ALLOWED.has(file.mimetype)) {
      return cb(
        new multer.MulterError("LIMIT_UNEXPECTED_FILE", file.fieldname),
      );
    }
    cb(null, true);
  },
});
```

## 54: Why use an Error or a MulterError in fileFilter instead of cb(null, false)?

With `cb(null, false)`, the request continues and the handler sees no file. That can be fine for an optional upload. An error stops the request, which is better when the file is required or the client sent a bad type. The error then goes to your error middleware, where you can return a clear status code.

## 55: How do you pass a custom limit based on the request?

Set `limits` to a function that takes `req` and returns the limits object. Multer calls it once per request before parsing. Use it when different users or routes have different size rules.

```js
const upload = multer({
  storage: multer.memoryStorage(),
  limits: (req) => ({
    fileSize: req.user?.isPremium ? 50 * 1024 * 1024 : 5 * 1024 * 1024,
    files: 1,
  }),
});
```

## 56: How do you return a clean JSON error for every upload problem?

Wrap the Multer middleware in your own function. Call the Multer middleware, and in its callback check whether the error is a `MulterError`. Map the code to a message and status, and send it back. This keeps the route code short and the error messages consistent.

```js
function handleUpload(middleware) {
  return (req, res, next) => {
    middleware(req, res, (err) => {
      if (!err) return next();
      if (err instanceof multer.MulterError) {
        return res.status(400).json({ error: err.code, field: err.field });
      }
      return next(err);
    });
  };
}

app.post("/avatar", handleUpload(upload.single("avatar")), handler);
```

## 57: What does LIMIT_FILE_SIZE mean, and how do you show it to users?

It means one file was bigger than `limits.fileSize`. Respond with status `413 Payload Too Large` or `400 Bad Request`, and tell the user the size limit in plain words. Do not show the internal code name in a user-facing message.

## 58: What does LIMIT_UNEXPECTED_FILE mean?

It means the request had a file in a field name that the route does not accept, or it had more files than `maxCount` allows for that field. The fix is usually in the form. Check the field name in the frontend and the `maxCount` on the route.

## 59: How do you limit the number of files and the number of text fields?

Set `limits.files` for the count of file parts and `limits.fields` for the count of non-file parts. Set `limits.parts` to cap the total of both. Use these to stop a client from sending thousands of tiny parts.

```js
const upload = multer({
  storage: multer.memoryStorage(),
  limits: { files: 5, fields: 20, parts: 25, fieldSize: 64 * 1024 },
});
```

## 60: What is fieldSize, and how is it different from fileSize?

`fieldSize` limits the size of a text field's value in bytes, and the default is 1 MB. `fileSize` limits the size of one uploaded file. Text fields are read into memory, so a low `fieldSize` protects the process from large strings.

## 61: What does the default fieldNameSize limit do?

It limits the length of a field name in bytes. Busboy uses 100 bytes by default. Long names are truncated, and the field name is marked as truncated. Keep it at the default unless you have a specific reason to change it.

## 62: How does a file stream get cut off when it hits fileSize in Busboy?

Busboy stops the file at the size limit and emits a `limit` event on the file stream. The data after the limit is dropped, and the file is marked as truncated. Multer turns this into an error, so your handler does not see a partial file as a success.

## 63: How do you read the text fields and files in the same route with Multer fields()?

Use `fields()` with the names of both file fields and text-only fields you expect. Text fields still arrive in `req.body`. Use `req.body` for values such as a title and `req.files` for the files.

## 64: What is the difference between req.body values and req.files values for array fields?

Text fields that repeat, such as `tags`, arrive in `req.body` as an array when they are sent more than once. Files that repeat under one name arrive in `req.files` as an array. Check the type before you loop, because one value may be a string and not an array.

## 65: How do you validate text fields that arrive with a file?

Run your own validator after Multer. Use a library such as Zod, Joi, or Yup to check `req.body`, and check that `req.file` exists when it is required. If validation fails, delete any files Multer already saved, because the handler will not run to do it.

## 66: Why do you need to clean up files when validation fails?

Multer saves files before your handler runs. If your validation rejects the request, the files stay on disk unless you delete them. This leaves orphaned files that fill the disk over time.

```js
const fs = require("node:fs/promises");

app.post("/profile", upload.single("avatar"), async (req, res) => {
  const bad = !req.body.name;
  if (bad) {
    if (req.file?.path) await fs.unlink(req.file.path).catch(() => {});
    return res.status(400).json({ error: "name is required" });
  }
  res.json({ ok: true });
});
```

## 67: What happens to disk files when a request is aborted mid-upload?

Multer and Busboy stop reading, but partial files may remain on disk if nothing deletes them. This was a real issue in the 2.x line, and the 2.2.0 security release addresses orphaned partial files left by aborted or malformed uploads. Upgrade to the latest version, and still run a cleanup job for old files in the upload folder.

## 68: What is the difference between disk storage and memory storage for a 500 MB upload?

Memory storage holds all 500 MB in the process memory before your handler runs. That can crash the process or slow down other requests. Disk storage writes the data to the file system as it arrives, so memory use stays low. For uploads this large, use disk storage or stream the data to its final destination.

## 69: How do you convert a memory-storage upload into a readable stream?

Use `stream.Readable.from(buffer)` or a PassThrough stream. This is useful when an API expects a stream and you already have the bytes in memory.

```js
const { Readable } = require("node:stream");

const body = Readable.from(req.file.buffer);
```

## 70: How do you get the file size before processing a disk upload?

Use `req.file.size`, which Multer fills in for disk storage. You can also call `fs.promises.stat(req.file.path)` for the on-disk size. Use the stat value if you want to be sure the file on disk matches what Multer reported.

## 71: How do you upload a file to Amazon S3 after Multer finishes?

With memory storage, pass `req.file.buffer` as `Body` to `PutObjectCommand` from `@aws-sdk/client-s3`. With disk storage, create a read stream with `fs.createReadStream(req.file.path)` and pass it as `Body`. Set `ContentType` from a checked value, not from the raw client header.

```js
const { S3Client, PutObjectCommand } = require("@aws-sdk/client-s3");
const crypto = require("node:crypto");

const s3 = new S3Client({ region: "us-east-1" });

async function saveToS3(file) {
  const key = `uploads/${crypto.randomUUID()}`;
  await s3.send(
    new PutObjectCommand({
      Bucket: "my-bucket",
      Key: key,
      Body: file.buffer,
      ContentType: file.mimetype,
    }),
  );
  return key;
}
```

## 72: Should you use memory storage or disk storage before an S3 upload?

For small files, memory storage is simpler because you already have the buffer. For large files, disk storage with a read stream keeps memory use low. A third option is to use Busboy directly and pipe each file stream into an S3 `Upload` helper, so the file never has to be fully stored.

## 73: What does the Upload helper from @aws-sdk/lib-storage do?

It splits a stream or buffer into parts and uploads them with multipart upload, with a limit on how many parts run at once. It is useful when you have a stream of unknown size. You call `.done()` to wait for the upload to finish.

## 74: How do you stream a Busboy file directly to S3?

Listen for the `file` event and pass the stream to `Upload` from `@aws-sdk/lib-storage`. Start the upload as soon as the event fires, and wait for `done()` before you send the response. Handle the `limit` event on the file stream to stop early.

```js
const { Upload } = require("@aws-sdk/lib-storage");
const { S3Client } = require("@aws-sdk/client-s3");
const busboy = require("busboy");

const s3 = new S3Client({ region: "us-east-1" });

function uploadWithBusboy(req, res) {
  const bb = busboy({
    headers: req.headers,
    limits: { fileSize: 100 * 1024 * 1024 },
  });
  const uploads = [];

  bb.on("file", (name, file, info) => {
    const up = new Upload({
      client: s3,
      params: {
        Bucket: "my-bucket",
        Key: `uploads/${Date.now()}`,
        Body: file,
        ContentType: info.mimeType,
      },
    });
    uploads.push(up);
    file.on("limit", () => {
      uploads.forEach((u) => u.abort());
      res.writeHead(413).end("File too large");
    });
  });

  bb.on("close", async () => {
    try {
      await Promise.all(uploads.map((u) => u.done()));
      res.end("uploaded");
    } catch {
      res.writeHead(500).end("Upload failed");
    }
  });

  req.pipe(bb);
}
```

## 75: Why should you wait for every upload to finish before you send the response?

If you send the response too early, the client may think the upload is done while the data is still being written. It can also hide errors from the S3 upload. Collect the promises and wait for them before you respond.

## 76: How do you handle a file that is too big when you stream it to S3?

Set `fileSize` in Busboy's limits. When the file is truncated, Busboy emits `limit` on the file stream. Abort the S3 upload, which deletes the partial multipart upload, and send a 413 response. Otherwise, the partial object can stay in the bucket.

## 77: What is the difference between a file event and a field event in Busboy?

A `file` event fires for each file part and gives you a readable stream with the file data. A `field` event fires for each text part and gives you the name and the string value. Text fields are already complete when the event fires, but file streams must be read.

## 78: What is the info object on the file event?

It holds the file details. In Busboy 1.x, `info.filename` is the name from the client, `info.encoding` is the transfer encoding, and `info.mimeType` is the part content type. Treat `filename` as untrusted, the same as Multer's `originalname`.

## 79: Why must you consume every file stream in Busboy?

If you ignore a file stream, Busboy stops reading the request because the stream has backpressure. The `close` event on the parser never fires, and the request hangs. Use `file.resume()` to discard a file you do not need.

## 80: What does the close event on the Busboy parser mean?

It means Busboy has finished parsing the whole body and all file streams are done. Send your response from this event, or wait for all of your own async work before you respond.

## 81: What events does Busboy emit when a limit is reached?

Busboy emits `partsLimit` when `limits.parts` is hit, `filesLimit` when `limits.files` is hit, and `fieldsLimit` when `limits.fields` is hit. After that event, Busboy stops emitting the matching `file` or `field` events. You can respond with an error at that point.

## 82: How do you use Busboy with Express?

Create the parser with the request headers and pipe `req` into it. Express does not parse the body for you when you use Busboy directly, so do not put `express.json()` on that route. Respond in the `close` event.

```js
const fs = require("node:fs");
const path = require("node:path");
const express = require("express");
const busboy = require("busboy");

const app = express();

app.post("/upload", (req, res) => {
  const bb = busboy({ headers: req.headers });
  bb.on("field", (name, value) => console.log(name, value));
  bb.on("file", (name, file, info) => {
    const safeName = `${Date.now()}-${path.basename(info.filename ?? "file")}`;
    file.pipe(fs.createWriteStream(path.join("uploads", safeName)));
  });
  bb.on("close", () => res.json({ ok: true }));
  req.pipe(bb);
});
```

## 83: Why should you not use info.filename as a file path in Busboy?

The name can contain `../`, absolute paths, or characters that do not work on the file system. Using it as a path can write files outside your upload folder. Generate your own name, or use `path.basename` and a strict allowlist, before you use it.

## 84: What is the default for preservePath in Busboy?

It is `false`. Busboy removes folder segments from the file name. Set `preservePath: true` only if you have a clear need and you clean the path yourself afterward.

## 85: How do you set a per-request timeout for large uploads?

Set `server.requestTimeout` and `server.headersTimeout` on the HTTP server, or set a timeout on the request socket. Node.js 18 and later enables a default `requestTimeout`, which can cut off long uploads. Raise it for the upload route, and keep it reasonable for the rest of the app.

## 86: How do you handle upload progress?

With Busboy, you can count bytes as the file stream emits `data` events and compare the total with the `Content-Length` header. Send progress to the client over a separate channel, such as WebSocket or server-sent events. Multer does not give you progress events, so count bytes in a stream if you need them.

## 87: Why might a multipart request from a browser fail with a 413 status before Multer runs?

A reverse proxy or load balancer can have its own body size limit, such as `client_max_body_size` in nginx. That limit applies before Express sees the request. Raise the limit in the proxy as well as in Multer.

## 88: What is the best way to test a Multer route?

Use `supertest` with `.attach('avatar', 'test/fixtures/photo.png')` and `.field('name', 'Ada')`. Test the success case, a file that is too large, a wrong MIME type, and a missing file. Assert the status code and the response body for each.

```js
const request = require("supertest");

await request(app)
  .post("/avatar")
  .field("name", "Ada")
  .attach("avatar", "test/fixtures/photo.png")
  .expect(200);
```

## 89: How do you test a file that is too big without a large fixture?

Lower the `fileSize` limit in the test app, then upload a small file that is larger than the test limit. This checks the error path without creating a large file in the repo.

## 90: What does the file.mimetype value look like for a text-based file like CSV?

Browsers often send `text/csv`, but some systems send `application/vnd.ms-excel` or `application/octet-stream`. Do not assume one value. Use an allowlist of the values you accept, and check the file content if the type matters.

## 91: What is the difference between upload.single and upload.array for the same field name?

`single()` accepts exactly one file in that field and puts it on `req.file`. `array()` accepts several files and puts them on `req.files`. If a client sends two files to a `single()` field, Multer raises `LIMIT_UNEXPECTED_FILE`.

## 92: How do you upload a file and a JSON-like object together?

Send a text field that holds JSON, such as `metadata`, and parse it in your handler. Multipart cannot send nested objects directly, so the client must send a string. Parse it inside a try block and validate the result.

```js
app.post("/items", upload.single("image"), (req, res) => {
  let meta;
  try {
    meta = JSON.parse(req.body.metadata ?? "{}");
  } catch {
    return res.status(400).json({ error: "metadata must be valid JSON" });
  }
  res.json({ meta, file: req.file?.originalname ?? null });
});
```

## 93: How does Multer handle an empty file input?

If the user does not choose a file, browsers still send the part with an empty file name and empty content. Check for `req.file` and its `size` before you process it, and treat a zero-byte file the same as a missing one.

## 94: How do you accept an optional file?

Use `upload.single('image')` and check `req.file` in your handler. If it is missing, skip the file step. Do not mark the route as failed just because the file is absent when the file is optional.

## 95: How do you save uploads in a different folder for each environment?

Read the folder from an environment variable and pass it to `destination`. Keep the default value in code for local development. Make sure the folder exists in production, and that the app user can write to it.

```js
const UPLOAD_DIR = process.env.UPLOAD_DIR ?? "uploads";
const storage = multer.diskStorage({
  destination: UPLOAD_DIR,
  filename: (req, file, cb) => cb(null, crypto.randomUUID()),
});
```

## 96: Why can a large memory upload slow down the whole server?

Each request holds its file in RAM until it finishes. Many large uploads at once use up memory, and Node.js starts garbage collection more often. Other requests can slow down or fail. Limit file sizes and concurrency, or stream to disk.

## 97: How do you limit how many uploads run at the same time?

Put a queue or a rate limiter in front of the upload route, such as a semaphore that allows a fixed number of concurrent requests. For a single server, you can also set a connection limit at the proxy. This keeps memory and disk writes under control.

## 98: What is the difference between a 400 and a 413 status for upload errors?

`400 Bad Request` means the request is wrong, such as a missing field or a file of the wrong type. `413 Payload Too Large` means the body or a file is over the size limit. Use the status that matches the problem, so the client can show the right message.

## 99: How do you let the browser send a file with fetch?

Create a `FormData` object, call `append` with the field name and the `File` object, and pass the `FormData` as the body. Do not set the `Content-Type` header yourself, because the browser must add the boundary.

```js
const form = new FormData();
form.append("title", "My photo");
form.append("avatar", fileInput.files[0]);

await fetch("/profile", { method: "POST", body: form });
```

## 100: What is a common cause of Multer not seeing any body fields?

The client sent the request with a content type other than `multipart/form-data`, or Multer was not in the route. Another common cause is a body parser that already read the stream, such as a global middleware that consumed the body. Check the `Content-Type` header and the route order.

# Advanced Questions (101-150)

## 101: How does Busboy parse a multipart body without loading it all into memory?

Busboy is a Writable stream. It reads the incoming bytes in chunks and searches each chunk for the boundary. Text parts are collected into strings, and file parts are pushed into a Readable stream that you consume. Only the current chunk and a small amount of state stay in memory, so the size of the upload does not set the memory use.

## 102: What do highWaterMark and fileHwm control in Busboy?

`highWaterMark` sets the buffer size of the parser stream itself. `fileHwm` sets the buffer size of each file stream. Larger values can make parsing faster, but use more memory per upload. With many concurrent uploads, keep them small.

## 103: How does backpressure work between the request and a file stream?

If a file stream's buffer is full, the stream's `write` returns false. Busboy stops pulling data from the parser until the consumer reads more. The request then pauses at the socket, and the client's upload slows down. This is why a slow S3 upload can slow down the client.

## 104: Why is pipeline from node:stream/promises better than pipe for upload code?

`pipe` does not forward errors or destroy the other streams when one side fails. `pipeline` does both, and it returns a promise you can await. If the client disconnects or the disk write fails, `pipeline` cleans up all the streams, so you avoid file handle leaks.

```js
const { pipeline } = require("node:stream/promises");
const fs = require("node:fs");

bb.on("file", (name, file, info) => {
  const out = fs.createWriteStream(path.join("uploads", crypto.randomUUID()));
  pipeline(file, out).catch((err) => console.error("write failed", err));
});
```

## 105: What is the storage engine interface in Multer?

A storage engine is an object with two methods, `_handleFile(req, file, cb)` and `_removeFile(req, file, cb)`. `_handleFile` writes the file stream to its destination and calls `cb` with the details to add to `req.file`. `_removeFile` deletes what `_handleFile` made, and Multer calls it when a request fails. You can write your own engine for a database, a cloud bucket, or another target.

## 106: How do you write a custom Multer storage engine?

Create a class with the two methods and pass an instance as `storage`. Read the stream in `_handleFile`, and call the callback once. Keep the callback to one call, because calling it twice causes confusing errors.

```js
const fs = require("node:fs");
const crypto = require("node:crypto");
const path = require("node:path");

class HashedStorage {
  constructor(dir) {
    this.dir = dir;
  }

  _handleFile(req, file, cb) {
    const target = path.join(this.dir, crypto.randomUUID());
    const hash = crypto.createHash("sha256");
    const out = fs.createWriteStream(target);
    file.stream.on("data", (chunk) => hash.update(chunk));
    file.stream.pipe(out);
    out.on("error", cb);
    out.on("finish", () =>
      cb(null, {
        path: target,
        size: out.bytesWritten,
        sha256: hash.digest("hex"),
      }),
    );
  }

  _removeFile(req, file, cb) {
    fs.unlink(file.path, cb);
  }
}

const upload = multer({ storage: new HashedStorage("uploads") });
```

## 107: Why does _removeFile matter?

Multer calls `_removeFile` when a request fails after the file was stored, for example when a later file is rejected by `fileFilter` or a limit is hit. Without it, the stored file stays on disk. A custom engine that writes to a bucket must implement a delete here, or it leaves orphaned objects.

## 108: What is the difference between memory storage and disk storage in terms of request failure?

With memory storage, a failed request frees the buffer when the request object is garbage collected. With disk storage, the partial or complete file stays on disk until `_removeFile` runs or your own cleanup deletes it. Disk storage needs explicit cleanup, which is the area where the 2.2.0 fix for orphaned partial files applies.

## 109: What is a partial file, and how can you detect one?

A partial file is a file that was written only up to the point where the request ended or was aborted. Its size is smaller than the size the client declared, and Multer may not have finished the storage call. Clean them up in a sweep job by checking modification times and removing old files in the upload folder that are not linked to a database record.

## 110: How do you clean up when the client disconnects during an upload?

Listen for `close` or `aborted` on `req` and delete the files that were started. Avoid deleting files that a finished request still needs. Combine this with a periodic sweep, because the event does not fire in every error path.

```js
app.post("/upload", (req, res, next) => {
  let savedPath = null;
  res.on("close", () => {
    // The response closed before it was sent, so the client gave up.
    if (!res.writableFinished && savedPath) {
      fs.unlink(savedPath, () => {});
    }
  });
  upload.single("file")(req, res, (err) => {
    if (err) return next(err);
    savedPath = req.file?.path ?? null;
    res.json({ ok: true });
  });
});
```

## 111: What is the CVE-2026-5079 problem in Multer, and how do you avoid it?

It is a denial-of-service issue where deeply nested field names, such as `a[b][c][d]...`, make the parser do a lot of work. Multer 2.2.0 fixes it. Set `limits.fieldNestingDepth` and `limits.fieldArrayIndexLimit` as well, so the app limits the work even if the library has a bug.

```js
const upload = multer({
  storage: multer.memoryStorage(),
  limits: { fieldNestingDepth: 5, fieldArrayIndexLimit: 100 },
});
```

## 112: What is the CVE-2026-5038 problem in Multer?

It affects aborted or malformed multipart uploads when `diskStorage` is used. The partial files can stay on disk after the request fails. The fix is in Multer 2.2.0. Upgrade, then add a cleanup job for files that have no matching record in your database.

## 113: How do you choose the Multer version for a new project?

Use the latest Multer 2.x release, which includes the security fixes listed in the Express security notices. Check `npm view multer version` at the time you start. Pin the version in your lock file and watch the security advisories for Express.

## 114: Why is Busboy 1.x not the same as @fastify/busboy?

`@fastify/busboy` is a fork that Fastify maintains. It is API-compatible in many places, but it has its own version numbers and fixes. Pick one package per project, and import it by the name you installed. Mixing the two in one codebase can cause confusing errors when the defaults differ.

## 115: How does the request path differ between Multer and direct Busboy use?

Multer calls Busboy for you, reads the file streams, and runs the storage engine. Your handler gets `req.file` after the storage is done. With direct Busboy, you control when the streams run, so you can pipe them to S3 as they arrive, but you must handle every error, every limit, and the response yourself.

## 116: What is a zip bomb, and does it apply to multipart uploads?

A zip bomb is a small compressed archive that expands to a huge size. It is a risk when your code unzips uploads. Multer does not unzip files, so it does not expand them. If you unzip after upload, check the uncompressed size and file count before you extract, and stop at a set limit.

## 117: How do you check the real file type of an upload?

Read the first bytes of the file and compare them with known signatures, which are called magic numbers. For example, PNG files start with `89 50 4E 47 0D 0A 1A 0A`. Check the bytes from the buffer or from the first chunk of the stream. Trust the signature over the `mimetype` from the client.

```js
const PNG_SIG = Buffer.from([0x89, 0x50, 0x4e, 0x47, 0x0d, 0x0a, 0x1a, 0x0a]);

function isPng(buffer) {
  return buffer.length >= 8 && buffer.subarray(0, 8).equals(PNG_SIG);
}
```

## 118: Can you check the file type while streaming, before the upload finishes?

Yes. Read the first chunk of the file stream, check the signature, and decide whether to continue. Pass the chunks you read to the next stage with a PassThrough stream or by unshifting them back. Doing this keeps memory low, but the code is harder to write than a simple buffer check.

## 119: How do you prevent path traversal with uploads?

Never use the client file name as the path. Generate a name, such as a UUID, and write files only into one fixed folder. If you must keep the original name, use `path.basename`, remove any characters outside a safe set, and then check that the resolved path starts with the upload folder.

```js
function safePath(root, name) {
  const target = path.resolve(root, name);
  if (!target.startsWith(path.resolve(root) + path.sep)) {
    throw new Error("Path escapes the upload folder");
  }
  return target;
}
```

## 120: What does preservePath add to path traversal risk?

With `preservePath: true`, folder parts from the client file name stay in `originalname`, such as `../../etc/passwd`. If your code joins that value with a folder, it can write outside the folder. Keep `preservePath` off, and do not build paths from `originalname`.

## 121: How do you set a file size limit that works for both memory and disk?

Set `limits.fileSize` on the Multer instance. Multer stops the file when it passes the limit and raises `LIMIT_FILE_SIZE`. For memory storage, this protects RAM. For disk storage, it protects the disk. Also set a reverse proxy body limit, so the proxy stops the request before Node gets it.

## 122: What is a slowloris-style attack on uploads?

The attacker sends the body very slowly, so the server keeps the connection and any memory open for a long time. Many such connections can exhaust the server. Set request and header timeouts on the server, and put the upload route behind a proxy that has its own timeouts.

## 123: Why does a stream error need an error listener on the file stream?

An unhandled `error` event on a stream crashes the Node.js process. Busboy can emit errors, and so can the file stream when the client sends bad data. Attach `error` listeners to the parser and to each file stream, or use `pipeline`, which takes care of it.

## 124: How do you handle the error event on the Busboy parser?

Listen for `error` on the parser. It fires when the input is malformed or a limit is broken in a way Busboy reports as an error. Respond with a 400 status, destroy any open file streams, and delete any partial files.

```js
bb.on("error", (err) => {
  console.error("parse error", err.message);
  if (!res.headersSent) res.writeHead(400).end("Bad upload");
});
```

## 125: What is the difference between a MulterError and a plain Error from Multer?

A `MulterError` describes a problem with the upload that your client can fix, such as a size or count limit. A plain `Error` usually means a storage failure, such as a full disk or a permission problem. Map them to different status codes, and log the plain errors with full details.

## 126: How do you stop accepting files after the first invalid one?

Use `fileFilter` to set a flag on `req`, and check it in the handler. Busboy still reads the rest of the body, so you cannot stop the parse early with `cb(null, false)`. Alternatively, return an error from `fileFilter`, which stops the request right away.

## 127: What happens to the rest of the request after fileFilter rejects a file with cb(null, false)?

Multer skips that file, but it still reads the rest of the body and runs the handler. That means the client can keep sending data, which uses bandwidth and time. For strict limits, return an error so the request ends.

## 128: How does the order of fields and files affect Multer?

Multer handles parts in the order the client sends them. Text fields that come after a file are still in `req.body` when the handler runs, because Multer waits for the whole body. But `fileFilter` runs before later text fields arrive, so a filter cannot rely on a text field that comes after the file.

## 129: How do you stop the parser when a text field is too long?

Set `fieldSize` in Busboy or Multer. When a field goes over the limit, Busboy truncates it and sets `valueTruncated` in the `info` object of the `field` event. Check that flag, and reject the request if the truncated value matters.

## 130: What is the memory cost of many small text fields?

Each field name and value is kept in memory until the handler runs. A request with thousands of fields can use a lot of memory even when each value is small. Set `limits.fields`, `limits.parts`, and `limits.fieldNameSize` to bound the total.

## 131: How do you test backpressure in an upload handler?

Send a large upload with a slow consumer, for example by adding a delay in the write stream. Watch the memory use and check that the request does not grow without limit. A simple load test with `autocannon` or a custom script can show whether the process memory stays flat.

## 132: What is the risk of starting an S3 upload before the file is fully validated?

You may upload a file that you then reject, and it stays in the bucket. To avoid this, validate the file signature and the size first, or upload to a temporary prefix, and move the object only after it passes. Delete the temporary object when validation fails.

## 133: How do you handle virus scanning in an upload pipeline?

Store the file in a quarantine location first. Run the scanner, such as ClamAV, on the stored file. Only move it to the public or final location after it passes. Do not serve quarantined files to users, and log every scan result.

## 134: Should uploads go through your app server or straight to object storage?

For large files, a presigned URL is often better. The browser sends the file straight to S3 or a similar store, so your server does not carry the bytes. Your server only issues the URL and records the result. Use Multer or Busboy when you need server-side checks before the data is stored.

## 135: How do you make an upload route resumable?

Use a protocol such as tus, or split the file into chunks on the client and send each chunk with an index and a checksum. The server stores the chunks and assembles them at the end. Multer alone does not resume an upload, because a failed request must start over.

## 136: How does Multer decide the field name when a file has no name?

The `fieldname` comes from the form part's `name` attribute. Do not assume every part has a useful name. Check the field names your handler expects, and reject anything else.

## 137: How do you avoid memory spikes when Multer stores many small files?

Each file adds an object and a buffer, so thousands of tiny files create many objects. Limit `files` for the route, and combine small files into one archive on the client. For disk storage, group the writes or use a single file per batch.

## 138: What is the role of the highWaterMark in disk writes for uploads?

Node.js writes to disk in chunks, and the write stream's buffer decides how many bytes it holds before it applies backpressure. A small value keeps memory low, but can slow large writes. The default is usually a good start, and you should measure before you change it.

## 139: Why does Multer need an explicit storage option for production?

The default is memory storage, which is fine for small files, but risky for large or many uploads. An explicit `storage` option makes the choice clear to the team and to reviewers. Set `diskStorage` or a custom engine with a clear folder and a cleanup plan.

## 140: How do you run Multer safely behind a load balancer with several instances?

Disk storage writes to the local folder of each instance. A later request from the same user may hit another instance and not find the file. Use shared storage such as S3, or a network file system, and store the key in the database. Memory storage has the same issue, because the buffer lives on one process.

## 141: How do you handle a request that sends the same field name for different file types?

Use `fields()` with separate names for each type, rather than one name for many types. Then check `req.files` for each field and validate its type separately. This keeps the route clear and avoids mixing files in one array.

## 142: Design question: how would you build an avatar upload for a large app?

Use a presigned URL flow, or a server route with Multer and memory storage for small images. Check the file signature, resize the image in a worker, and store the original and the resized copies in S3. Save the object keys in the database, and clean up unfinished uploads with a lifecycle rule on the bucket.

## 143: Design question: how would you accept 2 GB video uploads?

Use a resumable upload protocol or direct-to-storage uploads with presigned multipart URLs. Do not use memory storage. The server checks the signature and size, starts a transcoding job, and returns a status URL. Set proxy and server timeouts that match the expected upload time.

## 144: Design question: how would you protect an upload route that is open to the public?

Require authentication and set a per-user rate limit. Set strict `limits` for size and count. Check the file signature and store the file under a random name in a private bucket. Scan the file, serve it only through signed URLs, and log each upload for audit.

## 145: Design question: how do you test that a route rejects a file type that is spoofed?

Send a file named `photo.png` with a `Content-Type` of `image/png`, but with the bytes of a text file or an executable. Expect a 400 response from the signature check. Add this case to the test suite, so a future change to the check is caught.

## 146: How do you monitor uploads in production?

Track the count, size, and duration of each upload, and the number of `MulterError` codes. Alert when the error rate goes up or when disk usage in the upload folder grows. Log the request ID with each upload, so you can trace a failure to its request.

## 147: How do you keep an upload folder from filling the disk?

Set a size quota with a sweep job, or move old files to cold storage. Use a lifecycle rule on the bucket if the files are in S3. Monitor the free disk space and alert before the disk is full. Never rely on the file name or the client for cleanup.

## 148: Why should you not trust the Content-Length header for upload size?

The client sets `Content-Length`, so it can be wrong or missing. For chunked transfer, the header is absent. Use `limits.fileSize` and count the bytes as they arrive, instead of trusting the header.

## 149: What happens if the same Busboy instance is used for two requests?

A Busboy parser is for one request. Its state holds the boundary and the parsing progress, so reusing it for another request corrupts both. Create a new parser for every request, with that request's headers.

## 150: How would you explain the trade-offs of Multer and Busboy to a team?

Multer is quick to add to an Express app and handles storage, limits, and errors for you. Busboy gives you full control over streams, backpressure, and errors, but you write more code. Use Multer for normal forms and small to medium files, and use Busboy with streams or presigned URLs for large files and high-volume pipelines. In both cases, set limits, check the file bytes, and clean up after failures.
