# Sharp (Image Processing) Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers about Sharp, the Node.js image processing library: 50 easy, 50 moderate and 50 advanced. The answers target sharp 0.34.x, the release line you asked for. The current npm release is 0.35.6, and the core API used here (resize, format outputs, metadata, rotate, streams, cache and concurrency) is the same in the current docs.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Sharp?](#1-what-is-sharp)
- [2: What library does Sharp use to do the image work?](#2-what-library-does-sharp-use-to-do-the-image-work)
- [3: Why is Sharp often faster than other Node.js image libraries?](#3-why-is-sharp-often-faster-than-other-nodejs-image-libraries)
- [4: How do you install Sharp?](#4-how-do-you-install-sharp)
- [5: Which Node.js versions can run Sharp 0.34?](#5-which-nodejs-versions-can-run-sharp-034)
- [6: How do you read an image and save a resized copy to disk?](#6-how-do-you-read-an-image-and-save-a-resized-copy-to-disk)
- [7: How do you get the processed image as a Buffer?](#7-how-do-you-get-the-processed-image-as-a-buffer)
- [8: What kinds of input does sharp() accept?](#8-what-kinds-of-input-does-sharp-accept)
- [9: Are Sharp methods chainable?](#9-are-sharp-methods-chainable)
- [10: How do you resize an image to 300 pixels wide and keep the aspect ratio?](#10-how-do-you-resize-an-image-to-300-pixels-wide-and-keep-the-aspect-ratio)
- [11: What is the default fit mode for resize?](#11-what-is-the-default-fit-mode-for-resize)
- [12: How do the fit options cover, contain, fill, inside and outside differ?](#12-how-do-the-fit-options-cover-contain-fill-inside-and-outside-differ)
- [13: What does the withoutEnlargement option do?](#13-what-does-the-withoutenlargement-option-do)
- [14: How do you choose the output format?](#14-how-do-you-choose-the-output-format)
- [15: Which output formats does Sharp support?](#15-which-output-formats-does-sharp-support)
- [16: How do you set the JPEG quality?](#16-how-do-you-set-the-jpeg-quality)
- [17: What are the default quality settings for WebP and AVIF?](#17-what-are-the-default-quality-settings-for-webp-and-avif)
- [18: How do you convert a PNG file to WebP?](#18-how-do-you-convert-a-png-file-to-webp)
- [19: What does toBuffer resolve with by default?](#19-what-does-tobuffer-resolve-with-by-default)
- [20: What fields does info contain after toBuffer or toFile?](#20-what-fields-does-info-contain-after-tobuffer-or-tofile)
- [21: How do you read image metadata without changing the image?](#21-how-do-you-read-image-metadata-without-changing-the-image)
- [22: Which fields does metadata return?](#22-which-fields-does-metadata-return)
- [23: Does the width and height in metadata include the EXIF rotation?](#23-does-the-width-and-height-in-metadata-include-the-exif-rotation)
- [24: What does rotate() do when you call it with no arguments?](#24-what-does-rotate-do-when-you-call-it-with-no-arguments)
- [25: How do you rotate an image by a fixed angle?](#25-how-do-you-rotate-an-image-by-a-fixed-angle)
- [26: What is autoOrient?](#26-what-is-autoorient)
- [27: How do you crop an image to a rectangle?](#27-how-do-you-crop-an-image-to-a-rectangle)
- [28: What does trim do?](#28-what-does-trim-do)
- [29: How do you add padding around an image?](#29-how-do-you-add-padding-around-an-image)
- [30: How do you convert an image to grayscale?](#30-how-do-you-convert-an-image-to-grayscale)
- [31: How do you blur an image?](#31-how-do-you-blur-an-image)
- [32: How do you sharpen an image?](#32-how-do-you-sharpen-an-image)
- [33: What does flatten do?](#33-what-does-flatten-do)
- [34: How do you read an image from a file path?](#34-how-do-you-read-an-image-from-a-file-path)
- [35: Is a Sharp instance a Node.js stream?](#35-is-a-sharp-instance-a-nodejs-stream)
- [36: How do you pipe an HTTP request body through Sharp into a response?](#36-how-do-you-pipe-an-http-request-body-through-sharp-into-a-response)
- [37: What is the difference between toFile and toBuffer?](#37-what-is-the-difference-between-tofile-and-tobuffer)
- [38: Can you use one Sharp pipeline to create two different outputs?](#38-can-you-use-one-sharp-pipeline-to-create-two-different-outputs)
- [39: What does clone do?](#39-what-does-clone-do)
- [40: What does stats return?](#40-what-does-stats-return)
- [41: How do you find the Sharp and libvips versions at runtime?](#41-how-do-you-find-the-sharp-and-libvips-versions-at-runtime)
- [42: What is sharp.format?](#42-what-is-sharpformat)
- [43: What does the failOn constructor option control?](#43-what-does-the-failon-constructor-option-control)
- [44: What is limitInputPixels?](#44-what-is-limitinputpixels)
- [45: What is the density option?](#45-what-is-the-density-option)
- [46: How do you process one page of a multi-page file or one frame of an animated file?](#46-how-do-you-process-one-page-of-a-multi-page-file-or-one-frame-of-an-animated-file)
- [47: What is sequentialRead?](#47-what-is-sequentialread)
- [48: How do you convert an image to AVIF?](#48-how-do-you-convert-an-image-to-avif)
- [49: Does Sharp keep the metadata of the input when it writes the output?](#49-does-sharp-keep-the-metadata-of-the-input-when-it-writes-the-output)
- [50: What does withMetadata do?](#50-what-does-withmetadata-do)

### Moderate Questions (51-100)

- [51: How do you generate several sizes from one uploaded image?](#51-how-do-you-generate-several-sizes-from-one-uploaded-image)
- [52: How do you pick which part of the image is kept when you crop with cover?](#52-how-do-you-pick-which-part-of-the-image-is-kept-when-you-crop-with-cover)
- [53: What does the attention strategy do?](#53-what-does-the-attention-strategy-do)
- [54: What is the kernel option in resize?](#54-what-is-the-kernel-option-in-resize)
- [55: What does fastShrinkOnLoad do?](#55-what-does-fastshrinkonload-do)
- [56: What does withoutReduction do?](#56-what-does-withoutreduction-do)
- [57: How would you generate responsive images for a srcset attribute?](#57-how-would-you-generate-responsive-images-for-a-srcset-attribute)
- [58: How do you place one image on top of another?](#58-how-do-you-place-one-image-on-top-of-another)
- [59: What is the blend option in composite?](#59-what-is-the-blend-option-in-composite)
- [60: How do you add a text watermark?](#60-how-do-you-add-a-text-watermark)
- [61: How do you create a blank image from nothing?](#61-how-do-you-create-a-blank-image-from-nothing)
- [62: How should you handle errors from a Sharp pipeline?](#62-how-should-you-handle-errors-from-a-sharp-pipeline)
- [63: How do you keep memory use under control in a long-running server?](#63-how-do-you-keep-memory-use-under-control-in-a-long-running-server)
- [64: What are the default cache limits in Sharp?](#64-what-are-the-default-cache-limits-in-sharp)
- [65: What is the default concurrency?](#65-what-is-the-default-concurrency)
- [66: How do you limit the number of threads Sharp uses?](#66-how-do-you-limit-the-number-of-threads-sharp-uses)
- [67: What does sharp.counters return?](#67-what-does-sharpcounters-return)
- [68: What is sharp.simd?](#68-what-is-sharpsimd)
- [69: How do you set a time limit on a Sharp operation?](#69-how-do-you-set-a-time-limit-on-a-sharp-operation)
- [70: How do you resize an image uploaded to an Express route?](#70-how-do-you-resize-an-image-uploaded-to-an-express-route)
- [71: How do you upload a Sharp result to S3?](#71-how-do-you-upload-a-sharp-result-to-s3)
- [72: How do you stream a large image to storage without holding it all in memory?](#72-how-do-you-stream-a-large-image-to-storage-without-holding-it-all-in-memory)
- [73: Can Sharp read HEIC photos from iPhones?](#73-can-sharp-read-heic-photos-from-iphones)
- [74: How do you check at runtime that an output format is available?](#74-how-do-you-check-at-runtime-that-an-output-format-is-available)
- [75: How do you keep an ICC colour profile in the output?](#75-how-do-you-keep-an-icc-colour-profile-in-the-output)
- [76: How do you convert an image to sRGB?](#76-how-do-you-convert-an-image-to-srgb)
- [77: How do you save a transparent PNG as a JPEG?](#77-how-do-you-save-a-transparent-png-as-a-jpeg)
- [78: What does removeAlpha do, and how is it different from flatten?](#78-what-does-removealpha-do-and-how-is-it-different-from-flatten)
- [79: How do you change brightness, saturation and hue?](#79-how-do-you-change-brightness-saturation-and-hue)
- [80: How do you invert an image?](#80-how-do-you-invert-an-image)
- [81: What does normalise do?](#81-what-does-normalise-do)
- [82: How can Sharp find the main colour of an image?](#82-how-can-sharp-find-the-main-colour-of-an-image)
- [83: How do you convert an animated GIF to an animated WebP?](#83-how-do-you-convert-an-animated-gif-to-an-animated-webp)
- [84: What does the palette option in png do?](#84-what-does-the-palette-option-in-png-do)
- [85: What is compressionLevel in the png method?](#85-what-is-compressionlevel-in-the-png-method)
- [86: What does mozjpeg do in the jpeg method?](#86-what-does-mozjpeg-do-in-the-jpeg-method)
- [87: What does progressive do for JPEG files?](#87-what-does-progressive-do-for-jpeg-files)
- [88: How do you read the orientation of an image without changing the pixels?](#88-how-do-you-read-the-orientation-of-an-image-without-changing-the-pixels)
- [89: Can I call Sharp from a worker thread?](#89-can-i-call-sharp-from-a-worker-thread)
- [90: What is a simple way to run heavy resizing without blocking the main thread?](#90-what-is-a-simple-way-to-run-heavy-resizing-without-blocking-the-main-thread)
- [91: When should you use resize and when should you use extract?](#91-when-should-you-use-resize-and-when-should-you-use-extract)
- [92: How do you add a coloured border to an image?](#92-how-do-you-add-a-coloured-border-to-an-image)
- [93: How do you resize to an exact size and keep the centre of the photo?](#93-how-do-you-resize-to-an-exact-size-and-keep-the-centre-of-the-photo)
- [94: What happens if you call toFormat with a format Sharp cannot write?](#94-what-happens-if-you-call-toformat-with-a-format-sharp-cannot-write)
- [95: How do you save raw pixels after processing?](#95-how-do-you-save-raw-pixels-after-processing)
- [96: How do you read raw pixel data into Sharp?](#96-how-do-you-read-raw-pixel-data-into-sharp)
- [97: How do you get the output size of an image without saving it?](#97-how-do-you-get-the-output-size-of-an-image-without-saving-it)
- [98: What is the difference between the sharp input and the output format methods?](#98-what-is-the-difference-between-the-sharp-input-and-the-output-format-methods)
- [99: How do you test code that uses Sharp?](#99-how-do-you-test-code-that-uses-sharp)
- [100: How do you handle a big batch of images from a folder?](#100-how-do-you-handle-a-big-batch-of-images-from-a-folder)

### Advanced Questions (101-150)

- [101: How does libvips process an image so it can be fast with low memory?](#101-how-does-libvips-process-an-image-so-it-can-be-fast-with-low-memory)
- [102: What trade-off comes with sequentialRead?](#102-what-trade-off-comes-with-sequentialread)
- [103: How does the operation cache work in libvips?](#103-how-does-the-operation-cache-work-in-libvips)
- [104: What do the memory, files and items cache limits control?](#104-what-do-the-memory-files-and-items-cache-limits-control)
- [105: Why does the default concurrency become 1 on some Linux systems?](#105-why-does-the-default-concurrency-become-1-on-some-linux-systems)
- [106: How do you reduce memory growth on glibc Linux without changing your code?](#106-how-do-you-reduce-memory-growth-on-glibc-linux-without-changing-your-code)
- [107: What does simd depend on in the libvips build?](#107-what-does-simd-depend-on-in-the-libvips-build)
- [108: How do you protect a server from decompression bombs?](#108-how-do-you-protect-a-server-from-decompression-bombs)
- [109: What are the risks of accepting SVG uploads?](#109-what-are-the-risks-of-accepting-svg-uploads)
- [110: How do you keep an image service from fetching internal URLs?](#110-how-do-you-keep-an-image-service-from-fetching-internal-urls)
- [111: How do you choose between AVIF, WebP and JPEG for web delivery?](#111-how-do-you-choose-between-avif-webp-and-jpeg-for-web-delivery)
- [112: What does the effort option do for AVIF?](#112-what-does-the-effort-option-do-for-avif)
- [113: Why can WebP lossless output be bigger than lossy output?](#113-why-can-webp-lossless-output-be-bigger-than-lossy-output)
- [114: How do you keep colour accurate from input to output?](#114-how-do-you-keep-colour-accurate-from-input-to-output)
- [115: What is pipelineColourspace?](#115-what-is-pipelinecolourspace)
- [116: Why does Sharp sometimes return an error for a file that opens in other tools?](#116-why-does-sharp-sometimes-return-an-error-for-a-file-that-opens-in-other-tools)
- [117: How do you create a tile pyramid for a large image viewer?](#117-how-do-you-create-a-tile-pyramid-for-a-large-image-viewer)
- [118: How do you read a PDF with Sharp?](#118-how-do-you-read-a-pdf-with-sharp)
- [119: How do you know which libvips version a deployed Sharp uses?](#119-how-do-you-know-which-libvips-version-a-deployed-sharp-uses)
- [120: How do prebuilt binaries get picked during npm install?](#120-how-do-prebuilt-binaries-get-picked-during-npm-install)
- [121: What is the risk of copying node_modules from macOS into a Linux container?](#121-what-is-the-risk-of-copying-node_modules-from-macos-into-a-linux-container)
- [122: What are the main choices for Sharp on AWS Lambda?](#122-what-are-the-main-choices-for-sharp-on-aws-lambda)
- [123: How does Lambda memory size affect image processing?](#123-how-does-lambda-memory-size-affect-image-processing)
- [124: How do you use a globally installed libvips instead of the bundled one?](#124-how-do-you-use-a-globally-installed-libvips-instead-of-the-bundled-one)
- [125: How do you build a Docker image that runs Sharp reliably?](#125-how-do-you-build-a-docker-image-that-runs-sharp-reliably)
- [126: How would you design an image resize service with caching?](#126-how-would-you-design-an-image-resize-service-with-caching)
- [127: How do you design a worker pool around Sharp?](#127-how-do-you-design-a-worker-pool-around-sharp)
- [128: How do you apply backpressure when you pipe streams through Sharp?](#128-how-do-you-apply-backpressure-when-you-pipe-streams-through-sharp)
- [129: What happens if you pipe into Sharp and never read the output?](#129-what-happens-if-you-pipe-into-sharp-and-never-read-the-output)
- [130: How do you cancel a Sharp job when the client disconnects?](#130-how-do-you-cancel-a-sharp-job-when-the-client-disconnects)
- [131: What is the effect of resizing with a gamma-correct pipeline?](#131-what-is-the-effect-of-resizing-with-a-gamma-correct-pipeline)
- [132: When should you sharpen after a resize?](#132-when-should-you-sharpen-after-a-resize)
- [133: How do you choose a resize kernel for downscaling?](#133-how-do-you-choose-a-resize-kernel-for-downscaling)
- [134: How do you test that output quality is good enough?](#134-how-do-you-test-that-output-quality-is-good-enough)
- [135: Why is metadata privacy a concern when you process user photos?](#135-why-is-metadata-privacy-a-concern-when-you-process-user-photos)
- [136: How do you handle many tenants sharing one Sharp process?](#136-how-do-you-handle-many-tenants-sharing-one-sharp-process)
- [137: What does a sudden memory spike under image load usually mean?](#137-what-does-a-sudden-memory-spike-under-image-load-usually-mean)
- [138: How do you diagnose slow image requests?](#138-how-do-you-diagnose-slow-image-requests)
- [139: What changed in Sharp 0.34 that can break older code?](#139-what-changed-in-sharp-034-that-can-break-older-code)
- [140: How do you check which sharp version is installed in a project?](#140-how-do-you-check-which-sharp-version-is-installed-in-a-project)
- [141: What is the risk of a memory leak from many small Sharp objects?](#141-what-is-the-risk-of-a-memory-leak-from-many-small-sharp-objects)
- [142: What should you check before you deploy an upgrade to Sharp?](#142-what-should-you-check-before-you-deploy-an-upgrade-to-sharp)
- [143: How do you handle image processing in a serverless function with a time limit?](#143-how-do-you-handle-image-processing-in-a-serverless-function-with-a-time-limit)
- [144: How do you process an image that is already in a Node.js Buffer with a known format?](#144-how-do-you-process-an-image-that-is-already-in-a-nodejs-buffer-with-a-known-format)
- [145: How do you produce an image from text and a shape in one pipeline?](#145-how-do-you-produce-an-image-from-text-and-a-shape-in-one-pipeline)
- [146: How do you design a thumbnail endpoint that avoids repeated work?](#146-how-do-you-design-a-thumbnail-endpoint-that-avoids-repeated-work)
- [147: How do you combine Sharp with a job queue such as BullMQ?](#147-how-do-you-combine-sharp-with-a-job-queue-such-as-bullmq)
- [148: When should you check metadata before you process an image?](#148-when-should-you-check-metadata-before-you-process-an-image)
- [149: Scenario: a Node.js image service runs out of memory during peak traffic. What do you check?](#149-scenario-a-nodejs-image-service-runs-out-of-memory-during-peak-traffic-what-do-you-check)
- [150: Scenario: AVIF thumbnails take too long to generate on a busy server. What would you change?](#150-scenario-avif-thumbnails-take-too-long-to-generate-on-a-busy-server-what-would-you-change)

---

# Easy Questions (1-50)

## 1: What is Sharp?

Sharp is a Node.js library for reading, changing and saving images. You chain methods such as resize, rotate and format changes, and then write the result to a file, a buffer or a stream. It is one of the most used image libraries for Node.js servers.

## 2: What library does Sharp use to do the image work?

Sharp is a wrapper around libvips, a fast image processing library written in C. Sharp adds a JavaScript API on top of it and handles the binding to Node.js. Most of the speed comes from libvips.

## 3: Why is Sharp often faster than other Node.js image libraries?

libvips processes images in small parts and does not load the full decoded image into memory at once when it can avoid it. It also uses several threads for one image. Sharp uses this engine directly, so it usually needs less memory and time than libraries that decode the whole image first.

## 4: How do you install Sharp?

Run npm install sharp in your project folder. npm downloads a prebuilt libvips binary for your platform, so you do not need to compile anything in most cases.

```bash
npm install sharp
```

## 5: Which Node.js versions can run Sharp 0.34?

Sharp uses the Node-API interface, and its install page says it needs a Node-API v9 compatible runtime, such as Node.js 20.9.0 or later. Check the engines field in the package.json of the exact version you install, because the minimum can change between releases.

## 6: How do you read an image and save a resized copy to disk?

Pass the input to sharp(), call the methods you need, and then call toFile with the output path. The methods run when you await the output call.

```js
const sharp = require("sharp");

await sharp("photos/cat.jpg").resize(800).toFile("out/cat-800.jpg");
```

## 7: How do you get the processed image as a Buffer?

Call toBuffer() at the end of the chain. It resolves with a Buffer that holds the encoded image. This is useful when you want to send the image in an HTTP response or upload it to object storage.

```js
const data = await sharp("photos/cat.jpg").resize(400).webp().toBuffer();
```

## 8: What kinds of input does sharp() accept?

It accepts a file path string, a Buffer, an ArrayBuffer, a Uint8Array or Uint8ClampedArray holding encoded image data, and raw pixel data when you also pass the raw option. It can also take no input at all when you want to read from a stream. An array of inputs can be joined together in newer releases.

## 9: Are Sharp methods chainable?

Yes. Most methods, such as resize, rotate, extract and webp, return the same Sharp instance, so you can chain them. The work does not run until you call an output method such as toFile, toBuffer or pipe.

## 10: How do you resize an image to 300 pixels wide and keep the aspect ratio?

Pass only the width to resize. Sharp calculates the height from the original aspect ratio.

```js
await sharp(input).resize(300).toBuffer();
```

## 11: What is the default fit mode for resize?

The default fit is cover. Cover fills the whole target box and crops the parts that do not fit. When you pass both width and height, the image is scaled so it covers the box, and the extra edges are cut away.

## 12: How do the fit options cover, contain, fill, inside and outside differ?

Cover scales the image to fill the box and crops the overflow. Contain scales the image to fit inside the box and adds padding so the box size stays the same. Fill stretches the image to the box size and can change the aspect ratio. Inside scales the image down or up until it fits inside the box with the aspect ratio kept. Outside scales the image until it covers the box, so one side can be bigger than the target.

```js
await sharp(input)
  .resize(300, 300, { fit: "contain", background: "#ffffff" })
  .toBuffer();
```

## 13: What does the withoutEnlargement option do?

When it is set to true, Sharp will not make the image bigger than its original size. Small source images stay the same size instead of being stretched up to the target. Use it for thumbnails when you do not want blurry upscaled output.

```js
await sharp(input).resize(1200, null, { withoutEnlargement: true }).toBuffer();
```

## 14: How do you choose the output format?

Call a format method at the end of the chain, such as jpeg, png, webp or avif. You can also call toFormat with a format name. If you do not call any format method, Sharp keeps the format of the input when it can.

```js
await sharp(input).toFormat("webp").toFile("out.webp");
```

## 15: Which output formats does Sharp support?

The main output formats are JPEG, PNG, WebP, AVIF, GIF, TIFF, HEIF and raw pixel data. The format methods are jpeg, png, webp, avif, gif, tiff, heif and raw. Support for each format depends on the libvips build, so check sharp.format if you need to know what your install can read or write.

## 16: How do you set the JPEG quality?

Pass a quality value from 1 to 100 to the jpeg method. A lower value gives a smaller file with more visible loss. The default is 80.

```js
await sharp(input).jpeg({ quality: 75 }).toFile("out.jpg");
```

## 17: What are the default quality settings for WebP and AVIF?

WebP uses a quality of 80 by default. AVIF uses a quality of 50 by default. You can change either one with the quality option, and both accept integers from 1 to 100.

## 18: How do you convert a PNG file to WebP?

Read the PNG, call the webp method, and write the output. Sharp handles the conversion for you.

```js
await sharp("logo.png").webp({ quality: 85 }).toFile("logo.webp");
```

## 19: What does toBuffer resolve with by default?

By default toBuffer resolves with only the image data as a Buffer. If you want the image info too, pass resolveWithObject set to true. Then it resolves with an object that has data and info.

```js
const { data, info } = await sharp(input)
  .resize(200)
  .toBuffer({ resolveWithObject: true });

console.log(info.width, info.height, info.format);
```

## 20: What fields does info contain after toBuffer or toFile?

The info object has the output width, height, channels and size in bytes, and the format of the output. Use it to log results or to store the final dimensions in your database.

## 21: How do you read image metadata without changing the image?

Call metadata() on a Sharp instance. It returns a Promise with details about the input file, such as its format, width and height.

```js
const meta = await sharp("photo.jpg").metadata();
console.log(meta.format, meta.width, meta.height);
```

## 22: Which fields does metadata return?

The common fields are format, mediaType, width, height, space (the colour space), channels, depth, density, hasAlpha, orientation and pages. It also returns raw metadata buffers such as exif, icc, iptc and xmp when those are in the file. For animated or multi-page files, pages tells you how many frames or pages there are.

## 23: Does the width and height in metadata include the EXIF rotation?

No. The width and height from metadata are the stored pixel sizes. EXIF orientation is not applied to them. If you need the size as people will see it, use the autoOrient property from the metadata result, which already has the rotation applied.

## 24: What does rotate() do when you call it with no arguments?

With no arguments, rotate reads the EXIF orientation tag and turns the image to match it. This fixes photos taken on a phone that are stored sideways. Sharp also removes the orientation tag from the output after applying it.

```js
await sharp("phone-photo.jpg").rotate().toFile("upright.jpg");
```

## 25: How do you rotate an image by a fixed angle?

Pass the angle in degrees to rotate. Sharp turns the angle into a positive rotation, so rotate(-90) and rotate(270) give the same result. Angles other than a multiple of 90 need a background colour for the empty corners.

```js
await sharp(input).rotate(90).toBuffer();
```

## 26: What is autoOrient?

autoOrient is a method that applies the EXIF orientation to the pixels and then removes the orientation tag. It does the same job as calling rotate with no arguments. Sharp 0.34 also accepts an autoOrient option in the constructor.

## 27: How do you crop an image to a rectangle?

Use extract with the left, top, width and height of the area you want to keep. The values are in pixels from the top left corner of the image.

```js
await sharp(input)
  .extract({ left: 100, top: 50, width: 400, height: 300 })
  .toFile("cropped.jpg");
```

## 28: What does trim do?

trim removes the border around an image that matches the background colour in the top left corner. It is useful for removing blank space around logos or scanned pages. You can set a threshold to control how close a colour must be to count as background.

## 29: How do you add padding around an image?

Use extend with the number of pixels to add on each side. Set the background colour with the background option. The extend method is the one to use when you want to make the canvas bigger without scaling the picture.

```js
await sharp(input)
  .extend({ top: 10, bottom: 10, left: 10, right: 10, background: "#ffffff" })
  .toBuffer();
```

## 30: How do you convert an image to grayscale?

Call the grayscale method, or its British spelling greyscale. The output has one channel and no colour data.

```js
await sharp(input).grayscale().toFile("gray.jpg");
```

## 31: How do you blur an image?

Call blur with no arguments for a fast, light blur that uses a 3 by 3 box filter. Pass a sigma value to control the strength of a Gaussian blur.

```js
await sharp(input).blur(4).toBuffer();
```

## 32: How do you sharpen an image?

Call sharpen with no arguments to apply a fast, mild sharpen. Use the options object to set a sigma value or the more detailed settings when you need more control. Sharpening is often used after a large downscale, because resizing can make edges soft.

```js
await sharp(input).resize(640).sharpen().toBuffer();
```

## 33: What does flatten do?

flatten removes the alpha (transparency) channel by putting the image on a solid background. The default background is black, so set your own colour when you want a white page for transparent PNG files. This is needed before saving a transparent PNG as JPEG, which does not support transparency.

```js
await sharp("logo.png")
  .flatten({ background: "#ffffff" })
  .jpeg()
  .toFile("logo.jpg");
```

## 34: How do you read an image from a file path?

Pass the path string to sharp. Sharp opens the file when the pipeline runs.

```js
const pipeline = sharp("/images/banner.png");
```

## 35: Is a Sharp instance a Node.js stream?

Yes. A Sharp instance is a duplex stream, so you can pipe data into it and pipe the output out. This is useful for HTTP uploads and downloads, where you do not want to hold the whole file in memory.

## 36: How do you pipe an HTTP request body through Sharp into a response?

Create a Sharp transform with no input, pipe the request into it, and pipe the output into the response. Set the content type header to match the output format.

```js
const http = require("node:http");
const sharp = require("sharp");

http
  .createServer((req, res) => {
    res.setHeader("Content-Type", "image/webp");
    req.pipe(sharp().resize(300).webp()).pipe(res);
  })
  .listen(3000);
```

## 37: What is the difference between toFile and toBuffer?

toFile writes the output to a path on disk and resolves with info about the file. toBuffer keeps the output in memory and resolves with a Buffer. Use toFile for batch jobs and toBuffer when the next step is an HTTP response or an upload.

## 38: Can you use one Sharp pipeline to create two different outputs?

Not directly, because a pipeline is used once. Call clone() on the instance to make a copy of the pipeline before you add the output steps. Each clone can then have its own resize and output format.

## 39: What does clone do?

clone creates a new Sharp instance with the same pipeline steps as the original. You can then add steps to the clone without changing the original. It is useful when you want several sizes from one input read.

```js
const base = sharp(input);
const small = base.clone().resize(200).webp();
const large = base.clone().resize(1200).webp();

await small.toFile("small.webp");
await large.toFile("large.webp");
```

## 40: What does stats return?

stats returns channel statistics for the image, such as the minimum, maximum, mean and standard deviation of each channel. It also returns the dominant colour and whether the image is opaque. Use it to detect blank images or to pick a background colour.

## 41: How do you find the Sharp and libvips versions at runtime?

Read sharp.versions. It is an object that contains the Sharp version and the versions of libvips and the other libraries it depends on. Log it at startup so support requests include the exact versions.

```js
console.log(sharp.versions);
```

## 42: What is sharp.format?

sharp.format is an object that lists every format Sharp knows about. For each format it shows whether input and output are supported. Use it to check support before you accept an upload or set an output type.

```js
if (sharp.format.avif.output.file) {
  // AVIF output works with this install
}
```

## 43: What does the failOn constructor option control?

failOn sets how strict Sharp is about broken input. The default is warning, which reports most problems and stops on serious ones. Set it to error to stop on any problem, or to none to ignore almost all of them. Use a strict value for untrusted uploads.

```js
const image = sharp(upload, { failOn: "error" });
```

## 44: What is limitInputPixels?

limitInputPixels is a limit on the number of pixels Sharp accepts from the input. The default is 268402689 pixels, which is roughly 268 million pixels. It protects your server from decompression bombs, which are small files that expand to huge pixel counts. You can set it to false to remove the limit, but that is not safe for user uploads.

## 45: What is the density option?

density sets the resolution in DPI of the input when the file does not say it. The default is 72 DPI. It matters for vector inputs such as SVG and PDF, where density changes how large the rendered output is.

## 46: How do you process one page of a multi-page file or one frame of an animated file?

Use the page option to choose a page number, starting from 0. Use the pages option to choose how many pages to read. For animated GIF or WebP input, set animated to true to read every frame.

```js
const firstPage = sharp("scan.tiff", { page: 0 });
const allFrames = sharp("loop.gif", { animated: true });
```

## 47: What is sequentialRead?

sequentialRead is a constructor option that tells libvips to read the input from start to end in order. It is on by default. It uses less memory and works well for most resize and convert jobs. Some operations need random access, so turn it off when you see errors or odd results with those operations.

## 48: How do you convert an image to AVIF?

Call the avif method. Pass quality if you want to change it from the default of 50. AVIF files are usually smaller than JPEG or WebP at the same visual quality, but encoding takes longer.

```js
await sharp(input).avif({ quality: 50, effort: 4 }).toFile("out.avif");
```

## 49: Does Sharp keep the metadata of the input when it writes the output?

No, by default Sharp does not copy the metadata of the input, such as EXIF, ICC and XMP data. This keeps output files small and avoids leaking location data from photos. Call withMetadata when you need to keep the metadata.

## 50: What does withMetadata do?

withMetadata copies the metadata from the input to the output. It keeps EXIF, ICC profile and XMP data when they are in the input. Use it when the metadata matters to you, such as the colour profile for print work. If you only want the image to look right, call rotate or autoOrient and leave the rest of the metadata out.

```js
await sharp(input).withMetadata().jpeg().toFile("out.jpg");
```

# Moderate Questions (51-100)

## 51: How do you generate several sizes from one uploaded image?

Create the base pipeline once from the input buffer, then clone it for each size. Each clone adds its own resize and output steps. This keeps the code short and avoids decoding the input more than needed when the operations are similar.

```js
async function makeSizes(buffer) {
  const base = sharp(buffer);
  const sizes = [320, 640, 1280];

  return Promise.all(
    sizes.map((width) =>
      base
        .clone()
        .resize({ width, withoutEnlargement: true })
        .webp()
        .toBuffer(),
    ),
  );
}
```

## 52: How do you pick which part of the image is kept when you crop with cover?

Set the position option in resize. The default is centre. You can pass a compass value such as north or southeast, or a named position such as left top. For cover you can also use the entropy or attention strategy, which look for the most detailed part of the image.

```js
await sharp(input)
  .resize(400, 400, { fit: "cover", position: "north" })
  .toBuffer();
```

## 53: What does the attention strategy do?

The attention strategy scores parts of the image that are likely to draw the eye, such as faces and areas with high contrast, and keeps the highest scoring area when it crops. It is a simple smart crop. Entropy is a similar method that looks for the area with the most detail. Both only apply with the cover fit.

## 54: What is the kernel option in resize?

The kernel is the math used to pick new pixel values when the image changes size. The default is lanczos3, which gives sharp results for most photos. Other options include nearest, cubic and mks2021. Use nearest for pixel art where you do not want smoothing, and keep the default for normal photos.

```js
await sharp(input).resize(800, 600, { kernel: "lanczos3" }).toBuffer();
```

## 55: What does fastShrinkOnLoad do?

When it is on, which is the default, libvips can shrink a JPEG while it decodes it. This is much faster for big photos shrunk to thumbnails. The output looks almost the same. Turn it off only if you see differences you cannot accept.

## 56: What does withoutReduction do?

withoutReduction stops Sharp from making the image smaller than its original size. It is the opposite of withoutEnlargement. Use it when a process must never lose pixels, such as when the image is already at the minimum size you need.

## 57: How would you generate responsive images for a srcset attribute?

Make a list of target widths, resize the image to each one, and save each file with its width in the name. Then build a srcset string with each file and its width descriptor. Store the generated files, or create them on the first request and cache them.

```js
const widths = [480, 800, 1200];

for (const width of widths) {
  await sharp(input)
    .resize({ width, withoutEnlargement: true })
    .webp({ quality: 80 })
    .toFile(`photo-${width}.webp`);
}

const srcset = widths.map((w) => `photo-${w}.webp ${w}w`).join(", ");
```

## 58: How do you place one image on top of another?

Use the composite method. Pass an array of layers, and each layer has an input and optional gravity, top, left and blend values. The base image is the one you call composite on.

```js
await sharp("photo.jpg")
  .composite([{ input: "logo.png", gravity: "southeast" }])
  .toFile("photo-with-logo.jpg");
```

## 59: What is the blend option in composite?

blend sets how the overlay pixels mix with the pixels underneath. The default is over, which places the overlay on top. Other modes include multiply and screen, which change the colour in a different way. Test the mode you pick with real images, because the result depends on the colours.

## 60: How do you add a text watermark?

Create a text input with sharp and the text option, then pass that image to composite as a layer on your photo. You can set the font, width, the dpi, and the text colour with the rgba option. This needs a font that the libvips build can find on the machine.

```js
const watermark = await sharp({
  text: {
    text: "Sample",
    width: 300,
    height: 60,
    rgba: true,
  },
})
  .png()
  .toBuffer();

await sharp(input)
  .composite([{ input: watermark, gravity: "southeast" }])
  .toBuffer();
```

## 61: How do you create a blank image from nothing?

Pass a create object to sharp with the width, height, channels (3 or 4) and background colour. This is handy for placeholders, solid colour banners or the canvas that other images are composited on.

```js
await sharp({
  create: {
    width: 600,
    height: 200,
    channels: 4,
    background: { r: 255, g: 255, b: 255, alpha: 1 },
  },
})
  .png()
  .toFile("blank.png");
```

## 62: How should you handle errors from a Sharp pipeline?

Each output method returns a Promise, so use try and catch with await, or add a catch to the chain. Errors often come from bad input, an unsupported format or a file that is over the pixel limit. Return a clear message to the caller and log the original error for debugging.

```js
try {
  await sharp(upload).resize(800).webp().toBuffer();
} catch (err) {
  console.error("Image processing failed", err.message);
}
```

## 63: How do you keep memory use under control in a long-running server?

Limit the size of libvips' operation cache, limit the number of threads it uses, and limit how many images you process at the same time. Sharp's cache, concurrency and queue settings do this. Also remove large buffers when you no longer need them.

## 64: What are the default cache limits in Sharp?

The default cache allows 50 MB of memory, 20 open files and 100 cached operations. You can read or change these values with sharp.cache(). Passing false turns the operation cache off, which uses less memory but may repeat some work.

```js
sharp.cache({ memory: 100, files: 20, items: 100 });
```

## 65: What is the default concurrency?

By default libvips uses one thread per CPU core for each image. On glibc Linux without jemalloc, the default is 1 because the default allocator does not work well with many threads. Read the value with sharp.concurrency() and set it with the same function.

## 66: How do you limit the number of threads Sharp uses?

Call sharp.concurrency with the number you want. Setting 0 resets it to the number of CPU cores. A web server that handles many requests at once often gets better results with a small value, because the requests already run in parallel.

```js
sharp.concurrency(2);
```

## 67: What does sharp.counters return?

sharp.counters returns an object with a queue value and a process value. The queue value counts tasks that wait for a worker thread, and the process value counts resize tasks that are running now. Log these values when you suspect the server is backing up.

```js
console.log(sharp.counters()); // for example { queue: 2, process: 4 }
```

## 68: What is sharp.simd?

sharp.simd turns on or off the use of SIMD vector instructions in libvips. It is on by default and speeds up resize, blur and sharpen when the libvips build includes highway support. You rarely need to change it, but it can help when you test a suspected CPU-specific bug.

## 69: How do you set a time limit on a Sharp operation?

Call timeout with a number of seconds on the instance. If the processing takes longer, Sharp stops it and the Promise rejects. This protects your server from a file that takes too long to decode.

```js
await sharp(input).timeout({ seconds: 10 }).resize(800).toBuffer();
```

## 70: How do you resize an image uploaded to an Express route?

If you use multer with memory storage, the file is in req.file.buffer. Pass that buffer to sharp, process it, and send the result back. Validate the size and type before processing.

```js
app.post("/avatar", upload.single("image"), async (req, res) => {
  const output = await sharp(req.file.buffer)
    .rotate()
    .resize(256, 256)
    .webp()
    .toBuffer();

  res.type("image/webp").send(output);
});
```

## 71: How do you upload a Sharp result to S3?

Process the image to a buffer, then pass the buffer to your S3 client's put command with the right content type. This is simple and works well for images under a few megabytes. For large files, stream the result instead.

```js
// s3 is an S3Client from @aws-sdk/client-s3 (AWS SDK v3)
const body = await sharp(input).resize(1200).jpeg({ quality: 80 }).toBuffer();

await s3.send(
  new PutObjectCommand({
    Bucket: "my-images",
    Key: "photos/cat.jpg",
    Body: body,
    ContentType: "image/jpeg",
  }),
);
```

## 72: How do you stream a large image to storage without holding it all in memory?

Create a Sharp transform, pipe the input stream into it, and pipe the output into a write stream or an upload stream. Use stream.pipeline from node:stream/promises so errors close every stream. This keeps memory use low for big files.

```js
const { pipeline } = require("node:stream/promises");
const fs = require("node:fs");

await pipeline(
  fs.createReadStream("huge.tif"),
  sharp().resize(2000).jpeg({ quality: 80 }),
  fs.createWriteStream("huge-resized.jpg"),
);
```

## 73: Can Sharp read HEIC photos from iPhones?

It depends on the libvips build and on whether HEIF input is included. Do not assume it works. Test with real HEIC files on the platform you deploy to, and check sharp.format.heif.input.file at startup. Many teams convert HEIC on the client or with another tool first.

## 74: How do you check at runtime that an output format is available?

Read sharp.format for the format name and check output.file or output.buffer. This gives true or false for each kind of output. Check it at startup and fail fast if a format your app needs is missing.

```js
if (!sharp.format.avif.output.file) {
  throw new Error("This sharp build cannot write AVIF");
}
```

## 75: How do you keep an ICC colour profile in the output?

Keep the profile with withIccProfile and a profile name such as srgb, or pass a path to a profile file. You can also keep metadata with withMetadata. If the input profile is wrong for your target, use toColourspace to convert the pixels to a known space.

## 76: How do you convert an image to sRGB?

Call toColourspace with the value srgb. toColorspace is the same method with the American spelling. Converting to sRGB is a good default for web output, because browsers expect that space.

```js
await sharp(input).toColourspace("srgb").jpeg().toFile("web.jpg");
```

## 77: How do you save a transparent PNG as a JPEG?

JPEG has no alpha channel, so the transparent areas turn black unless you act first. Call flatten with a background colour before the jpeg method. The background becomes the colour of the transparent areas in the output.

```js
await sharp("logo.png")
  .flatten({ background: "#ffffff" })
  .jpeg({ quality: 85 })
  .toFile("logo.jpg");
```

## 78: What does removeAlpha do, and how is it different from flatten?

removeAlpha removes the alpha channel but keeps the colour values underneath. flatten puts the image on a solid background first and then removes the alpha channel. In Sharp 0.34, removeAlpha removes all alpha channels. Use flatten when you want a clear result on a known colour.

## 79: How do you change brightness, saturation and hue?

Use the modulate method. Brightness and saturation are multipliers, where 1 means no change. Hue is an angle in degrees that shifts the colours. This is useful for colour themes or simple tuning.

```js
await sharp(input)
  .modulate({ brightness: 1.1, saturation: 0.9, hue: 30 })
  .toBuffer();
```

## 80: How do you invert an image?

Call negate. The output reverses each colour channel, so light areas become dark and the reverse. Use it for scanned documents or special effects.

## 81: What does normalise do?

normalise stretches the contrast so the darkest and lightest parts of the image reach the ends of the range. The default lower and upper values are 1 and 99 percent. It is a quick fix for washed-out photos or scans. The American spelling normalize works too.

```js
await sharp(input).normalise().toBuffer();
```

## 82: How can Sharp find the main colour of an image?

Call stats() and read the dominant field. It gives an object with r, g and b values for the most common colour. You can use it to set a page background, pick a placeholder colour while the image loads, or sort images by colour.

```js
const { dominant } = await sharp(input).stats();
const css = `rgb(${dominant.r}, ${dominant.g}, ${dominant.b})`;
```

## 83: How do you convert an animated GIF to an animated WebP?

Read the file with animated set to true, then call webp. Sharp keeps the frames and the delays. Set the quality and effort on the webp call to balance file size and encoding time.

```js
await sharp("loop.gif", { animated: true })
  .webp({ quality: 80 })
  .toFile("loop.webp");
```

## 84: What does the palette option in png do?

When palette is true, Sharp reduces the image to a small set of colours and writes an indexed PNG. The file is often much smaller, and the look stays fine for graphics with few colours. It can cause banding in photos, so check the output first.

```js
await sharp(input).png({ palette: true, quality: 80 }).toFile("small.png");
```

## 85: What is compressionLevel in the png method?

compressionLevel controls how hard zlib works to shrink the PNG. It takes a value from 0 to 9, and the default is 6. A higher value gives a smaller file and takes longer. The pixels do not change, so this option is lossless.

```js
await sharp(input).png({ compressionLevel: 9 }).toBuffer();
```

## 86: What does mozjpeg do in the jpeg method?

Setting mozjpeg to true uses the mozjpeg encoder settings. The files are usually smaller at the same quality, but encoding is slower. It is a good choice for images that are served many times and encoded once.

```js
await sharp(input).jpeg({ mozjpeg: true, quality: 80 }).toBuffer();
```

## 87: What does progressive do for JPEG files?

progressive writes the JPEG in stages, so a browser can show a rough version before the full file loads. The file size is usually similar. It helps on slow connections.

## 88: How do you read the orientation of an image without changing the pixels?

Read the orientation field from metadata(). It is a number from 1 to 8 when the file has an EXIF orientation tag. Use it for logging, for checking uploads, or for deciding whether a rotation is needed before you process the file.

## 89: Can I call Sharp from a worker thread?

Yes. Sharp works inside worker threads. Measure the thread use when you run several workers, because the work from each worker adds up. A high concurrency value in every worker can use more CPU and memory than the machine has.

## 90: What is a simple way to run heavy resizing without blocking the main thread?

Sharp already does most of its work in libuv worker threads, so the event loop stays responsive. For very heavy jobs, send them to a separate worker pool or a job queue, and limit the number of jobs that run at once. This keeps request handling fast while images are processed.

## 91: When should you use resize and when should you use extract?

Use resize to change the size of the whole image. Use extract to cut out a part of it at the same scale. A common pattern is to extract a square from a tall photo and then resize that square to a thumbnail.

```js
await sharp(input)
  .extract({ left: 0, top: 0, width: 1000, height: 1000 })
  .resize(200)
  .toBuffer();
```

## 92: How do you add a coloured border to an image?

Use extend with a background colour and the border width on each side. Then, if you want to keep the original size, call resize with the final width and height. extend does not scale the picture, so the border adds to the canvas.

```js
await sharp(input)
  .extend({ top: 8, bottom: 8, left: 8, right: 8, background: "#1e88e5" })
  .toBuffer();
```

## 93: How do you resize to an exact size and keep the centre of the photo?

Pass both width and height to resize with the fit set to cover. The centre is the default position, so the middle of the photo stays visible and the edges are cropped. This is the standard way to make avatars and cards.

```js
await sharp(input)
  .resize(300, 300, { fit: "cover", position: "centre" })
  .toBuffer();
```

## 94: What happens if you call toFormat with a format Sharp cannot write?

Sharp rejects the Promise with an error that names the problem. Do not rely on the error alone. Check sharp.format before you accept a user's format choice, and keep a list of allowed formats in your code, so bad input never reaches the pipeline.

## 95: How do you save raw pixels after processing?

Call raw at the end of the chain, then toBuffer with resolveWithObject set to true. The output is the raw pixel data with no file header. The info object tells you the width, height and channels you need to read it back.

```js
const { data, info } = await sharp(input)
  .resize(64, 64)
  .raw()
  .toBuffer({ resolveWithObject: true });
```

## 96: How do you read raw pixel data into Sharp?

Pass the buffer to sharp with a raw option that has width, height and channels. Sharp then knows how to read the bytes without a file header. This is used for data from a camera, a game or another tool that gives plain pixels.

```js
const image = sharp(rawBuffer, {
  raw: { width: 640, height: 480, channels: 4 },
});
```

## 97: How do you get the output size of an image without saving it?

Call toBuffer with resolveWithObject set to true, then read info.width and info.height. The output is in memory, so you can check it before you write it or send it. This is useful for quota checks and for deciding if a second pass is needed.

## 98: What is the difference between the sharp input and the output format methods?

The input format comes from the file or the bytes you pass in, and Sharp detects it for you. The output format is set by the format method at the end of the chain, such as webp or jpeg. If you set no output format, Sharp keeps the input format where the output supports it.

## 99: How do you test code that uses Sharp?

Keep a small set of sample images in your test folder and run the function on them. Check the metadata of the output, such as width, height and format, instead of comparing bytes, because encoder versions can change the bytes. Add a test for the error cases too, such as a corrupt file.

```js
const out = await sharp("fixtures/cat.jpg").resize(300).webp().toBuffer();
const meta = await sharp(out).metadata();
assert.equal(meta.width, 300);
assert.equal(meta.format, "webp");
```

## 100: How do you handle a big batch of images from a folder?

Read the list of files, then process them with a limit on how many run at once. Promise.all over a very long list can use too much memory. A small worker pool or a loop with a fixed batch size is a safer choice. Keep the concurrency setting in mind too.

```js
const { readdir } = require("node:fs/promises");
const path = require("node:path");

const files = await readdir("incoming");
for (let i = 0; i < files.length; i += 4) {
  await Promise.all(
    files.slice(i, i + 4).map((f) =>
      sharp(path.join("incoming", f))
        .resize(800)
        .webp()
        .toFile(path.join("out", f + ".webp")),
    ),
  );
}
```

# Advanced Questions (101-150)

## 101: How does libvips process an image so it can be fast with low memory?

libvips works on images as a graph of operations. It does not compute every step on the full image at once. It asks each step for a small region, such as a tile, when the output needs it. This is called demand-driven processing, and it lets libvips stop early for operations like a small crop from a big file.

## 102: What trade-off comes with sequentialRead?

With sequentialRead on, libvips reads the input in order and can free data it no longer needs, which keeps memory low. Some operations need to look back or jump around in the file. In those cases the read may be slower or fail. Check your pipeline with real inputs before you turn it off or leave it on for every case.

## 103: How does the operation cache work in libvips?

libvips keeps the results of recent operations so the same work does not run again when a pipeline repeats it. Sharp exposes the limits through sharp.cache. Caching helps when the same image is processed many times in a row, such as in a batch of sizes. It can also keep memory in use after a job ends, which is why servers often tune it.

## 104: What do the memory, files and items cache limits control?

The memory value is the maximum amount of memory the cache can hold, in megabytes. The files value is the maximum number of open file handles the cache keeps. The items value is the maximum number of cached operations. Lower the memory limit first when a server uses too much RAM, and lower the files limit when you see too many open files.

## 105: Why does the default concurrency become 1 on some Linux systems?

The default glibc memory allocator does not handle many threads doing long work well, and memory use can grow over time. Sharp detects this case and sets concurrency to 1 by default when jemalloc is not in use. You can change it with sharp.concurrency, but test memory use under real load before you set a higher value.

## 106: How do you reduce memory growth on glibc Linux without changing your code?

Use an alternative allocator such as jemalloc. The Sharp install guidance recommends this on glibc systems, because it avoids the memory growth caused by the default allocator with many threads. You can preload jemalloc with an environment variable such as LD_PRELOAD in a container. Test the change in staging first.

## 107: What does simd depend on in the libvips build?

simd uses SIMD vector instructions, which speed up some operations. It needs libvips to be built with the highway library. Sharp's prebuilt binaries include that support on most platforms. You can turn it off at runtime with sharp.simd(false) for debugging, but the normal result should be the same, only slower.

## 108: How do you protect a server from decompression bombs?

Keep limitInputPixels at its default or set a lower limit for your use case. Set failOn to error or warning so broken input is rejected early. Check the metadata before a full decode when the size matters, and reject files with a huge width or height. Also limit the upload size at the HTTP layer.

```js
const meta = await sharp(buffer, { limitInputPixels: 50_000_000 }).metadata();
if (meta.width * meta.height > 50_000_000) {
  throw new Error("Image is too large");
}
```

## 109: What are the risks of accepting SVG uploads?

SVG is an XML format, so a crafted file can contain unexpected content or large rendering work. Sharp renders SVG through libvips, but rendering is still work you pay for. Treat SVG as a separate case: limit the size, set a timeout, and sanitize or reject it when users do not need vector uploads.

## 110: How do you keep an image service from fetching internal URLs?

If the service downloads images from URLs that users give, the URL can point to a private address such as an internal service or a cloud metadata endpoint. This is a server-side request forgery risk, not a Sharp problem, but Sharp will happily process what the server downloads. Resolve the host name, block private IP ranges, set redirect limits and a timeout, and only then pass the bytes to Sharp.

## 111: How do you choose between AVIF, WebP and JPEG for web delivery?

Use AVIF for the smallest files when your users' browsers support it and you can afford longer encoding. Use WebP as a broad, faster choice that has good support. Keep JPEG as the fallback for older clients or for workflows that need plain files. Serve the formats with the Accept header or with a picture element, and cache each result.

## 112: What does the effort option do for AVIF?

effort controls how much time the encoder spends looking for smaller output. It takes values from 0, the fastest, to 9, the slowest, and the default is 4. Higher effort can save bytes at the same quality. For on-demand resizing on a server, a low effort value is often the right choice, because the image is encoded in the request path.

## 113: Why can WebP lossless output be bigger than lossy output?

Lossless WebP keeps every pixel, so the file has to store more detail. A lossy WebP at quality 80 throws away detail that people do not see, so it is much smaller. Use lossless for graphics that need exact pixels, such as icons with sharp edges, and use lossy for photos. Check the size of both before you choose.

## 114: How do you keep colour accurate from input to output?

Keep the ICC profile of the input with withMetadata or withIccProfile, and convert with toColourspace when the output must be sRGB for the web. Mixing profiles can shift colours, especially for wide-gamut photos and CMYK files. Test with the real files that your users send, because the result depends on the source profile.

## 115: What is pipelineColourspace?

pipelineColourspace is a method on the Sharp instance that sets the colour space libvips uses while it processes the image. The default is usually fine for web work. Changing it can help when you process wide-gamut or 16-bit images and need to keep their colours. Set it once per pipeline and check the output colours after the change.

## 116: Why does Sharp sometimes return an error for a file that opens in other tools?

Sharp uses libvips and a strict decoder. Files with broken headers, truncated data or unusual features can fail even when an image viewer shows them. Set failOn to none if you accept partly broken files, but then you may get partly decoded output. For uploads, it is usually better to reject the file with a clear message.

## 117: How do you create a tile pyramid for a large image viewer?

Call the tile method on the pipeline and write the output in a deep zoom format, such as the one used by OpenSeadragon. Sharp creates the tile files and a descriptor file. Choose the tile size and overlap that your viewer expects, and write to a folder with enough free disk space.

```js
await sharp("map.tif", { limitInputPixels: false })
  .tile({ size: 512 })
  .toFile("tiles/map.dzi");
```

## 118: How do you read a PDF with Sharp?

Pass the PDF as input. You can choose the page with the page option and set the rendering density with density. Use pdfBackground to set the colour behind transparent areas in the rendered page. PDF support depends on the libvips build, so test it on the platform you deploy to.

## 119: How do you know which libvips version a deployed Sharp uses?

Read sharp.versions in the running process. It includes the libvips version that the installed Sharp was built with. Include the result in your health check or startup log, so you can tell which version a container uses without opening a shell.

## 120: How do prebuilt binaries get picked during npm install?

Sharp uses optional dependencies for each platform, with packages under the @img scope such as @img/sharp-linux-x64 or @img/sharp-darwin-arm64. npm installs only the package that matches your OS, CPU and libc. If the install skips the binary, the usual cause is a platform flag mismatch, such as building on macOS for a Linux container.

## 121: What is the risk of copying node_modules from macOS into a Linux container?

The native binaries in node_modules are for a specific OS and CPU. A copy from macOS includes the macOS binary and not the Linux one, so the app fails to load Sharp at runtime. Install dependencies inside the container, or in a build stage that uses the same image, so the right binary gets in.

## 122: What are the main choices for Sharp on AWS Lambda?

Install the package for linux-x64 or linux-arm64, matching the function architecture, and include node_modules in the deployment package. Symlinks are not supported in that package, so use a flat node_modules folder rather than a symlinked layout such as the one pnpm creates by default. You can also use a Lambda layer from a third party. Test each deploy, because a wrong architecture fails at cold start.

## 123: How does Lambda memory size affect image processing?

Lambda gives CPU in proportion to memory, so a bigger memory setting gives more CPU time. The Sharp guidance says a 1536 MB function gets about 12 times the CPU time of a 128 MB function. For image jobs the faster run can cost less in total, so test a few memory sizes and pick the cheapest one that meets your latency target.

## 124: How do you use a globally installed libvips instead of the bundled one?

Install libvips on the system with the version that package.json asks for, and make sure pkg-config can find it. Sharp checks for a global copy during install. Set SHARP_IGNORE_GLOBAL_LIBVIPS to skip it, or SHARP_FORCE_GLOBAL_LIBVIPS to require it. Mixing versions can cause hard to find crashes, so pin the version in your build image.

## 125: How do you build a Docker image that runs Sharp reliably?

Use a multi-stage build. Install dependencies in the same base image family as the runtime stage, so the binaries match the libc. Copy only the production dependencies into the final stage. Keep the image on one architecture per build, unless you build for several platforms on purpose.

```dockerfile
FROM node:20-bookworm-slim AS deps
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev

FROM node:20-bookworm-slim
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
CMD ["node", "server.js"]
```

## 126: How would you design an image resize service with caching?

Put the requested options in a cache key, such as the source ID, width, height, format and fit. Check the cache before you process, and store the result after. Add a CDN in front, and send cache headers so repeated requests do not reach the server. Limit the number of images processed at the same time, and reject options outside an allowed list.

## 127: How do you design a worker pool around Sharp?

Put image jobs in a queue and run a fixed number of workers. Each worker takes one job at a time, or a few at a time when the machine has spare cores. Track the queue length, the time each job takes and the error rate. Retry only the jobs that can succeed later, such as jobs that failed from a timeout.

## 128: How do you apply backpressure when you pipe streams through Sharp?

Use stream.pipeline, which passes pressure and errors between the streams. When the output is slow, the transform stops reading the input. If you write your own loops with write and data events, you must wait for drain events, or memory will grow with the size of the file.

## 129: What happens if you pipe into Sharp and never read the output?

The output side fills up and stops taking data, so the input stops too. The pipeline stays open and holds memory and a socket. Always attach an error handler and consume the output, or destroy the streams when a request is cancelled.

## 130: How do you cancel a Sharp job when the client disconnects?

Listen for the close event on the response or request. When the client is gone, destroy the Sharp stream and the input stream. With toBuffer there is no stream to close, so use the timeout method to cap the work, and skip writing the result when the request is gone.

## 131: What is the effect of resizing with a gamma-correct pipeline?

Resizing in linear light gives more correct average colours than resizing in gamma-encoded values, especially for high contrast edges. Sharp exposes a gamma method for this kind of adjustment. Gamma-correct work costs time, so use it for product images or other work where accurate blending matters, and check the result on real images.

## 132: When should you sharpen after a resize?

Resizing down with a good kernel makes the image slightly soft, so a light sharpen can make it look crisp. Apply it after the resize, not before, so the sharpen works at the final size. Keep the amount low, because too much creates halos around edges.

## 133: How do you choose a resize kernel for downscaling?

lanczos3 is a good default for photos. mks2021 and mitchell give different trade-offs between sharpness and ringing. nearest is for pixel art or when you want the exact pixels. Compare two or three kernels on a sample of your real images, and pick the one with the best look at the size you serve.

## 134: How do you test that output quality is good enough?

Create a fixed set of test images and a set of expected sizes and formats. Check the metadata, and compare file size against a budget. For visual checks, save a contact sheet and review it, or use a perceptual metric in a separate tool. Byte-for-byte comparisons fail when the libvips or encoder version changes.

## 135: Why is metadata privacy a concern when you process user photos?

Photos from phones often include GPS location in EXIF data. Sharp does not copy metadata by default, which removes that data from the output. Keep this default for user uploads, and use withMetadata only when you have a reason to keep it, such as a colour profile for print work.

## 136: How do you handle many tenants sharing one Sharp process?

Limit each tenant's job count and file size, so one tenant cannot use all the threads and memory. Use a queue with per-tenant limits, and track the time each tenant uses. Sharp's global settings, such as concurrency and cache, apply to the whole process, so changes affect everyone.

## 137: What does a sudden memory spike under image load usually mean?

It often means too many images are in progress at the same time, or the cache holds a lot of memory. Read sharp.counters to see the queue and process counts, lower the concurrency limit, and check the cache settings. Also check for very large inputs that pass the limit, and for buffers you keep after each request.

## 138: How do you diagnose slow image requests?

Time each step: read, metadata, processing and encoding. Compare the time for the same image with different formats and effort values. Use sharp.counters to see whether jobs wait in the queue. If most of the time is in the queue, add capacity or lower the work per request.

## 139: What changed in Sharp 0.34 that can break older code?

In 0.34, input arrays can be joined or animated, removeAlpha removes all alpha channels, and non-animated GIF output no longer loops forever by default. Code that relied on the old GIF loop or the old alpha behavior needs a check. Read the changelog before you upgrade a production service.

## 140: How do you check which sharp version is installed in a project?

Run npm ls sharp to see the version in the dependency tree, and read sharp.versions in the running app to see the version and libvips build. Both checks matter, because the lock file and the running container can differ. Pin the version in your lock file and rebuild the image after each upgrade.

```bash
npm ls sharp
```

## 141: What is the risk of a memory leak from many small Sharp objects?

Each Sharp instance holds the pipeline state. If you create instances in a loop and never run them, or keep references to them, memory grows. Create the instance when you need it, run it, and drop the reference. Upgrade to a recent release when a leak is fixed in the changelog.

## 142: What should you check before you deploy an upgrade to Sharp?

Run the test suite with real fixtures for every format you support, check the output metadata, and measure memory and time under load. Install on the same OS and CPU as production. Check the changelog for changed defaults, such as metadata or alpha handling, because they can change the output without a code change.

## 143: How do you handle image processing in a serverless function with a time limit?

Keep each request small, use a timeout, and avoid big files. Move big jobs to a queue that runs on a server with more time and memory. For each function call, process only what the request needs, and write the result to object storage so the next request can read it.

## 144: How do you process an image that is already in a Node.js Buffer with a known format?

Pass the buffer to sharp. Sharp detects the format from the bytes, so you do not need the file name. Check the format in metadata before you process when the input must be a specific type, and reject anything else.

## 145: How do you produce an image from text and a shape in one pipeline?

Create a base image with create, add a text layer with the text input, and composite the text on top. You can also add a generated SVG as a layer, since Sharp can read SVG input. This is useful for social cards, where the text changes but the layout stays the same.

## 146: How do you design a thumbnail endpoint that avoids repeated work?

Use an ETag or a cache key based on the original file version and the options. If the file has not changed, serve the stored thumbnail. Set immutable cache headers on the output, and let a CDN handle most requests. This keeps Sharp for new combinations only.

## 147: How do you combine Sharp with a job queue such as BullMQ?

Put the source key and the processing options in the job data, not the image bytes. The worker reads the file from storage, processes it with Sharp, writes the result and records the output key. Set the worker concurrency to match the CPU and memory of the worker machine, and retry failed jobs with a backoff.

## 148: When should you check metadata before you process an image?

Check metadata before a full decode when the cost of processing is high or the input is not trusted. The metadata call reads only the header, so it is fast for most formats. Use it to reject files that are too big, have the wrong format or have too many pages, before you spend CPU on them.

## 149: Scenario: a Node.js image service runs out of memory during peak traffic. What do you check?

First check the number of jobs in progress with sharp.counters and the queue length. Then check the cache limits and the concurrency value, and lower them if they are high. Look for large upload sizes, unbounded Promise.all calls and buffers that stay in memory after each request. Add a queue with a fixed worker count, and set a timeout on each job.

## 150: Scenario: AVIF thumbnails take too long to generate on a busy server. What would you change?

Lower the AVIF effort value, since encoding time grows quickly with effort. Consider WebP for the on-demand path and AVIF for images that are generated once and served many times. Cache the results, and move the bulk of the encoding to a background job. Measure the time and file size for each option before you choose.
