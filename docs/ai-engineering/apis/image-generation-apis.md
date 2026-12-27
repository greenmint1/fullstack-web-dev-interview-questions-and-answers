# Image Generation APIs Interview Questions and Answers

_Last updated: December 9, 2026_

150 interview questions with answers about image generation and editing APIs for full stack developers: 50 easy, 50 moderate and 50 advanced.

They cover OpenAI's GPT Image models and the older DALL-E models, Google's Gemini native image generation (and the retired Imagen models), Stability AI, Black Forest Labs FLUX, and hosted services like Replicate and fal. The answers also cover request parameters, masks and reference images, streaming, content policy, provenance (C2PA and SynthID), storage and delivery, cost, latency and async job patterns. The code examples use JavaScript and Node.js. The answers are based on these APIs as of December 2026. Model names and prices change often, so check each provider's models page before you use a model ID in production.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is an image generation API?](#1-what-is-an-image-generation-api)
- [2: What is the difference between text-to-image and image editing?](#2-what-is-the-difference-between-text-to-image-and-image-editing)
- [3: Which image generation providers do developers usually meet?](#3-which-image-generation-providers-do-developers-usually-meet)
- [4: What are the GPT Image models?](#4-what-are-the-gpt-image-models)
- [5: What are DALL-E 2 and DALL-E 3?](#5-what-are-dall-e-2-and-dall-e-3)
- [6: How do you generate an image with the OpenAI Node.js SDK?](#6-how-do-you-generate-an-image-with-the-openai-nodejs-sdk)
- [7: What is the prompt parameter, and is there a length limit?](#7-what-is-the-prompt-parameter-and-is-there-a-length-limit)
- [8: What does the size parameter do?](#8-what-does-the-size-parameter-do)
- [9: What does the quality parameter do?](#9-what-does-the-quality-parameter-do)
- [10: What does the n parameter do?](#10-what-does-the-n-parameter-do)
- [11: What does background set to transparent do?](#11-what-does-background-set-to-transparent-do)
- [12: Which output formats can you ask for?](#12-which-output-formats-can-you-ask-for)
- [13: What is output_compression?](#13-what-is-output_compression)
- [14: How do you save a base64 image to a file in Node.js?](#14-how-do-you-save-a-base64-image-to-a-file-in-nodejs)
- [15: What is Imagen?](#15-what-is-imagen)
- [16: What is Gemini native image generation?](#16-what-is-gemini-native-image-generation)
- [17: What is Nano Banana?](#17-what-is-nano-banana)
- [18: How do you call Gemini to generate an image in Node.js?](#18-how-do-you-call-gemini-to-generate-an-image-in-nodejs)
- [19: What is Stability AI?](#19-what-is-stability-ai)
- [20: What is Black Forest Labs and FLUX?](#20-what-is-black-forest-labs-and-flux)
- [21: What is Replicate?](#21-what-is-replicate)
- [22: What is fal?](#22-what-is-fal)
- [23: What is an inpainting mask?](#23-what-is-an-inpainting-mask)
- [24: What is a reference image?](#24-what-is-a-reference-image)
- [25: What is a seed?](#25-what-is-a-seed)
- [26: What is aspect ratio?](#26-what-is-aspect-ratio)
- [27: What does the moderation parameter do in OpenAI image generation?](#27-what-does-the-moderation-parameter-do-in-openai-image-generation)
- [28: What is a content policy in image generation?](#28-what-is-a-content-policy-in-image-generation)
- [29: What is C2PA?](#29-what-is-c2pa)
- [30: What is SynthID?](#30-what-is-synthid)
- [31: What is a CDN and why would you use one for generated images?](#31-what-is-a-cdn-and-why-would-you-use-one-for-generated-images)
- [32: Why is image generation slow compared to text generation?](#32-why-is-image-generation-slow-compared-to-text-generation)
- [33: How do you estimate the cost of one generated image?](#33-how-do-you-estimate-the-cost-of-one-generated-image)
- [34: Why should you not call image APIs from browser code with your API key?](#34-why-should-you-not-call-image-apis-from-browser-code-with-your-api-key)
- [35: What is the difference between returning a URL and returning base64?](#35-what-is-the-difference-between-returning-a-url-and-returning-base64)
- [36: What is streaming partial images?](#36-what-is-streaming-partial-images)
- [37: What is an async image job?](#37-what-is-an-async-image-job)
- [38: What does a 429 response mean for an image API?](#38-what-does-a-429-response-mean-for-an-image-api)
- [39: What is the image generation tool in the Responses API?](#39-what-is-the-image-generation-tool-in-the-responses-api)
- [40: When should you use the Images API instead of the Responses API tool?](#40-when-should-you-use-the-images-api-instead-of-the-responses-api-tool)
- [41: What is an alpha channel?](#41-what-is-an-alpha-channel)
- [42: What is a negative prompt?](#42-what-is-a-negative-prompt)
- [43: What is image-to-image generation?](#43-what-is-image-to-image-generation)
- [44: Can image models draw readable text?](#44-can-image-models-draw-readable-text)
- [45: What should your app do when the provider refuses a prompt?](#45-what-should-your-app-do-when-the-provider-refuses-a-prompt)
- [46: What is the difference between the generate and edit calls in the OpenAI Images API?](#46-what-is-the-difference-between-the-generate-and-edit-calls-in-the-openai-images-api)
- [47: How many images can you send to an edit request?](#47-how-many-images-can-you-send-to-an-edit-request)
- [48: How do you create a visible watermark on your own generated images?](#48-how-do-you-create-a-visible-watermark-on-your-own-generated-images)
- [49: Why should you store the prompt and settings with each generated image?](#49-why-should-you-store-the-prompt-and-settings-with-each-generated-image)
- [50: What is the first thing to check when an image request fails?](#50-what-is-the-first-thing-to-check-when-an-image-request-fails)

### Moderate Questions (51-100)

- [51: How do you call the OpenAI image edit endpoint with a mask in Node.js?](#51-how-do-you-call-the-openai-image-edit-endpoint-with-a-mask-in-nodejs)
- [52: How do you send several reference images in one edit request?](#52-how-do-you-send-several-reference-images-in-one-edit-request)
- [53: How do you do multi-turn image editing with the Responses API?](#53-how-do-you-do-multi-turn-image-editing-with-the-responses-api)
- [54: How do you stream partial images from the Images API?](#54-how-do-you-stream-partial-images-from-the-images-api)
- [55: How do you read a streamed image response in Node.js?](#55-how-do-you-read-a-streamed-image-response-in-nodejs)
- [56: What should you do if a stream stops before the final image arrives?](#56-what-should-you-do-if-a-stream-stops-before-the-final-image-arrives)
- [57: How do you send an image to Gemini for editing?](#57-how-do-you-send-an-image-to-gemini-for-editing)
- [58: How do you set the aspect ratio and image size in Gemini image generation?](#58-how-do-you-set-the-aspect-ratio-and-image-size-in-gemini-image-generation)
- [59: How do you read the text and image parts from a Gemini response?](#59-how-do-you-read-the-text-and-image-parts-from-a-gemini-response)
- [60: How do you generate an image with FLUX in Node.js?](#60-how-do-you-generate-an-image-with-flux-in-nodejs)
- [61: Why must you use the polling URL from the FLUX response?](#61-why-must-you-use-the-polling-url-from-the-flux-response)
- [62: How do you call Stability AI Stable Image Core in Node.js?](#62-how-do-you-call-stability-ai-stable-image-core-in-nodejs)
- [63: How do you call a model on Replicate from Node.js?](#63-how-do-you-call-a-model-on-replicate-from-nodejs)
- [64: How do you call a model on fal from Node.js?](#64-how-do-you-call-a-model-on-fal-from-nodejs)
- [65: When should you choose a hosting platform instead of calling the provider directly?](#65-when-should-you-choose-a-hosting-platform-instead-of-calling-the-provider-directly)
- [66: How do you run image generation as an async job in your own system?](#66-how-do-you-run-image-generation-as-an-async-job-in-your-own-system)
- [67: What statuses should an image job record have?](#67-what-statuses-should-an-image-job-record-have)
- [68: How does polling compare to webhooks for image jobs?](#68-how-does-polling-compare-to-webhooks-for-image-jobs)
- [69: How do you keep a webhook handler safe?](#69-how-do-you-keep-a-webhook-handler-safe)
- [70: What is an idempotency key and why does image generation need one?](#70-what-is-an-idempotency-key-and-why-does-image-generation-need-one)
- [71: How do you retry image requests safely in Node.js?](#71-how-do-you-retry-image-requests-safely-in-nodejs)
- [72: How do you set a timeout on an image request in Node.js?](#72-how-do-you-set-a-timeout-on-an-image-request-in-nodejs)
- [73: How do you store a generated image in S3 from Node.js?](#73-how-do-you-store-a-generated-image-in-s3-from-nodejs)
- [74: Why use a long Cache-Control header for generated images?](#74-why-use-a-long-cache-control-header-for-generated-images)
- [75: How do you let a browser upload an image without sending it through your server?](#75-how-do-you-let-a-browser-upload-an-image-without-sending-it-through-your-server)
- [76: How do you make thumbnails and other sizes of a generated image?](#76-how-do-you-make-thumbnails-and-other-sizes-of-a-generated-image)
- [77: Does sharp keep the C2PA content credentials and metadata when you resize?](#77-does-sharp-keep-the-c2pa-content-credentials-and-metadata-when-you-resize)
- [78: Why should you compare a generated image's hash before you store it?](#78-why-should-you-compare-a-generated-images-hash-before-you-store-it)
- [79: How do you strip EXIF data from a user's uploaded photo before you edit it?](#79-how-do-you-strip-exif-data-from-a-users-uploaded-photo-before-you-edit-it)
- [80: How do you check that an uploaded file really is an image?](#80-how-do-you-check-that-an-uploaded-file-really-is-an-image)
- [81: What limits should you set on user uploads for image edits?](#81-what-limits-should-you-set-on-user-uploads-for-image-edits)
- [82: How do you run a prompt through a moderation check before calling an image model?](#82-how-do-you-run-a-prompt-through-a-moderation-check-before-calling-an-image-model)
- [83: How do you check an output image before you show it to users?](#83-how-do-you-check-an-output-image-before-you-show-it-to-users)
- [84: How do you control image cost per user in your app?](#84-how-do-you-control-image-cost-per-user-in-your-app)
- [85: How do you track image spend across features?](#85-how-do-you-track-image-spend-across-features)
- [86: How do you cache generated images by prompt?](#86-how-do-you-cache-generated-images-by-prompt)
- [87: What is the mask size rule for the OpenAI edit call?](#87-what-is-the-mask-size-rule-for-the-openai-edit-call)
- [88: Why does a transparent background fail with JPEG output?](#88-why-does-a-transparent-background-fail-with-jpeg-output)
- [89: How do you choose image sizes for different uses?](#89-how-do-you-choose-image-sizes-for-different-uses)
- [90: How do you pin a model version so your results stay stable?](#90-how-do-you-pin-a-model-version-so-your-results-stay-stable)
- [91: How do you migrate from DALL-E 3 to a GPT Image model?](#91-how-do-you-migrate-from-dall-e-3-to-a-gpt-image-model)
- [92: How do you migrate from Imagen to Gemini native image generation?](#92-how-do-you-migrate-from-imagen-to-gemini-native-image-generation)
- [93: Why might your organization need verification to use GPT image models?](#93-why-might-your-organization-need-verification-to-use-gpt-image-models)
- [94: How do you remove the background from a product photo with an API?](#94-how-do-you-remove-the-background-from-a-product-photo-with-an-api)
- [95: What is outpainting?](#95-what-is-outpainting)
- [96: How do you use an upscaler after generation?](#96-how-do-you-use-an-upscaler-after-generation)
- [97: How do you keep a product look consistent across many generated images?](#97-how-do-you-keep-a-product-look-consistent-across-many-generated-images)
- [98: How do you write a prompt for a clean product photo?](#98-how-do-you-write-a-prompt-for-a-clean-product-photo)
- [99: How do you test an image feature when the output is different every time?](#99-how-do-you-test-an-image-feature-when-the-output-is-different-every-time)
- [100: Scenario: How would you build an avatar generator for a signed-in user?](#100-scenario-how-would-you-build-an-avatar-generator-for-a-signed-in-user)

### Advanced Questions (101-150)

- [101: How does pricing for GPT image models differ from pricing for text models?](#101-how-does-pricing-for-gpt-image-models-differ-from-pricing-for-text-models)
- [102: How do diffusion models generate an image?](#102-how-do-diffusion-models-generate-an-image)
- [103: How do autoregressive image models differ from diffusion models?](#103-how-do-autoregressive-image-models-differ-from-diffusion-models)
- [104: How does an inpainting mask affect the output?](#104-how-does-an-inpainting-mask-affect-the-output)
- [105: How do you evaluate an image model for your product?](#105-how-do-you-evaluate-an-image-model-for-your-product)
- [106: How do you plan latency for an image feature?](#106-how-do-you-plan-latency-for-an-image-feature)
- [107: How do you limit concurrent image requests in Node.js?](#107-how-do-you-limit-concurrent-image-requests-in-nodejs)
- [108: How do you design a job queue for image generation?](#108-how-do-you-design-a-job-queue-for-image-generation)
- [109: What is the difference between at-least-once and exactly-once for image workers?](#109-what-is-the-difference-between-at-least-once-and-exactly-once-for-image-workers)
- [110: How do you handle a provider outage for image generation?](#110-how-do-you-handle-a-provider-outage-for-image-generation)
- [111: What are the risks of failing over to another image provider?](#111-what-are-the-risks-of-failing-over-to-another-image-provider)
- [112: How do you reduce cost at scale without hurting quality?](#112-how-do-you-reduce-cost-at-scale-without-hurting-quality)
- [113: How do you stream partial images to a browser through your own server?](#113-how-do-you-stream-partial-images-to-a-browser-through-your-own-server)
- [114: What happens when partial image previews arrive faster than the browser can render them?](#114-what-happens-when-partial-image-previews-arrive-faster-than-the-browser-can-render-them)
- [115: What is prompt injection in an image edit request?](#115-what-is-prompt-injection-in-an-image-edit-request)
- [116: Can a reference image be used for an attack?](#116-can-a-reference-image-be-used-for-an-attack)
- [117: What is the SSRF risk when you fetch an image URL from a user?](#117-what-is-the-ssrf-risk-when-you-fetch-an-image-url-from-a-user)
- [118: What is a decompression bomb and how do you guard against it?](#118-what-is-a-decompression-bomb-and-how-do-you-guard-against-it)
- [119: Why are SVG uploads risky in image features?](#119-why-are-svg-uploads-risky-in-image-features)
- [120: How do data retention settings affect image generation?](#120-how-do-data-retention-settings-affect-image-generation)
- [121: What are the legal risks of generating images of real people?](#121-what-are-the-legal-risks-of-generating-images-of-real-people)
- [122: What should a team check about copyright and generated images?](#122-what-should-a-team-check-about-copyright-and-generated-images)
- [123: How do you add C2PA content credentials to your own generated images?](#123-how-do-you-add-c2pa-content-credentials-to-your-own-generated-images)
- [124: What is the difference between a visible watermark and an invisible one?](#124-what-is-the-difference-between-a-visible-watermark-and-an-invisible-one)
- [125: Can you rely on an AI image detector to find generated images?](#125-can-you-rely-on-an-ai-image-detector-to-find-generated-images)
- [126: What are the labeling obligations for synthetic images in some regions?](#126-what-are-the-labeling-obligations-for-synthetic-images-in-some-regions)
- [127: How do you store large volumes of generated images cheaply?](#127-how-do-you-store-large-volumes-of-generated-images-cheaply)
- [128: How do you invalidate a CDN cache for a generated image?](#128-how-do-you-invalidate-a-cdn-cache-for-a-generated-image)
- [129: How do you build an on-demand image resize service safely?](#129-how-do-you-build-an-on-demand-image-resize-service-safely)
- [130: How do you verify webhook signatures and stop replay attacks?](#130-how-do-you-verify-webhook-signatures-and-stop-replay-attacks)
- [131: How do you keep memory use low when you process large images in Node.js?](#131-how-do-you-keep-memory-use-low-when-you-process-large-images-in-nodejs)
- [132: What body size limit do you need for base64 image responses in Express?](#132-what-body-size-limit-do-you-need-for-base64-image-responses-in-express)
- [133: How do you deduplicate images at scale?](#133-how-do-you-deduplicate-images-at-scale)
- [134: Scenario: A marketing team needs 10,000 product images. How do you design the batch?](#134-scenario-a-marketing-team-needs-10000-product-images-how-do-you-design-the-batch)
- [135: Scenario: A user says an image shows a real person they did not consent to. What do you do?](#135-scenario-a-user-says-an-image-shows-a-real-person-they-did-not-consent-to-what-do-you-do)
- [136: Scenario: A provider's image link expires before the user downloads it. How do you fix this?](#136-scenario-a-providers-image-link-expires-before-the-user-downloads-it-how-do-you-fix-this)
- [137: Scenario: p99 latency jumped after you moved the feature to 4K output. What do you check?](#137-scenario-p99-latency-jumped-after-you-moved-the-feature-to-4k-output-what-do-you-check)
- [138: Scenario: The character in a series of edits slowly changes with each turn. How do you fix it?](#138-scenario-the-character-in-a-series-of-edits-slowly-changes-with-each-turn-how-do-you-fix-it)
- [139: How do you reuse a reference image without uploading it many times?](#139-how-do-you-reuse-a-reference-image-without-uploading-it-many-times)
- [140: How do you build a regression test set for image prompts?](#140-how-do-you-build-a-regression-test-set-for-image-prompts)
- [141: What should you measure for an image generation service?](#141-what-should-you-measure-for-an-image-generation-service)
- [142: How do you run image models on your own GPUs?](#142-how-do-you-run-image-models-on-your-own-gpus)
- [143: How do you decide between a hosted API and a self-hosted model?](#143-how-do-you-decide-between-a-hosted-api-and-a-self-hosted-model)
- [144: What are quantization and distillation, and when do they matter for image models?](#144-what-are-quantization-and-distillation-and-when-do-they-matter-for-image-models)
- [145: Why do two runs with the same seed sometimes give different images?](#145-why-do-two-runs-with-the-same-seed-sometimes-give-different-images)
- [146: How do you handle a multi-image request where one image is refused?](#146-how-do-you-handle-a-multi-image-request-where-one-image-is-refused)
- [147: How do you plan rate limits across several API keys or workers?](#147-how-do-you-plan-rate-limits-across-several-api-keys-or-workers)
- [148: How do you attach provenance information to each stored image?](#148-how-do-you-attach-provenance-information-to-each-stored-image)
- [149: How do you handle minors and sensitive content in an image feature?](#149-how-do-you-handle-minors-and-sensitive-content-in-an-image-feature)
- [150: Scenario: Design an end-to-end production image generation service.](#150-scenario-design-an-end-to-end-production-image-generation-service)

---

# Easy Questions (1-50)

## 1: What is an image generation API?

An image generation API is an HTTP service that takes a text prompt, and sometimes an input image, and returns a new image. Your code sends a JSON or multipart request with a model name and the prompt, then gets back image data as base64 or as a URL. Most providers bill per image, and some bill by output size or quality tier.

## 2: What is the difference between text-to-image and image editing?

Text-to-image creates a new picture from a prompt only. Image editing starts from one or more existing images and changes them based on a prompt, for example by adding an object, changing the background, or replacing part of the picture. Editing usually needs an extra upload step and a different endpoint.

## 3: Which image generation providers do developers usually meet?

The common ones are OpenAI (GPT Image models, plus the older DALL-E models), Google (Gemini native image generation, and the older Imagen models), Stability AI (Stable Image endpoints), Black Forest Labs (FLUX models), and hosting platforms such as Replicate and fal, which run many open models behind one API. Each provider has its own request shape, pricing and rules.

## 4: What are the GPT Image models?

GPT Image models are OpenAI's current image models. You call them through the Images API (for generate and edit) and through the image generation tool in the Responses API. They replace the older DALL-E models for new work. Check the OpenAI models page for the current model IDs, since the list changes often.

## 5: What are DALL-E 2 and DALL-E 3?

DALL-E 2 and DALL-E 3 are OpenAI's earlier image models. They still show up in the API reference and in older code, but OpenAI recommends the GPT Image models for new projects. Treat them as legacy and plan a migration if you still use them.

## 6: How do you generate an image with the OpenAI Node.js SDK?

Create a client with the `openai` package and call `client.images.generate`. The response has a `data` array, and each item has a `b64_json` string with the image bytes in base64.

```javascript
import OpenAI from "openai";
import { writeFile } from "node:fs/promises";

const client = new OpenAI(); // reads OPENAI_API_KEY from the environment

const result = await client.images.generate({
  model: "gpt-image-2",
  prompt: "A red bicycle leaning against a blue wall, morning light",
  size: "1024x1024",
});

const bytes = Buffer.from(result.data[0].b64_json, "base64");
await writeFile("bicycle.png", bytes);
```

## 7: What is the prompt parameter, and is there a length limit?

The prompt is the text that tells the model what to draw. It is required for generation and editing. The OpenAI reference sets a maximum of 32,000 characters for the prompt, but short, clear prompts usually give better results than very long ones.

## 8: What does the size parameter do?

The size parameter sets the output width and height in pixels. OpenAI accepts values such as `1024x1024`, `1536x1024` and `1024x1536`, and `auto` lets the model choose. Larger sizes cost more and take longer. Some newer GPT Image models also accept custom sizes, but they must follow the provider's limits for side lengths and aspect ratio.

## 9: What does the quality parameter do?

Quality controls how much detail and effort the model spends on the image. Lower quality is faster and cheaper, and higher quality is slower and costs more. OpenAI accepts values such as `low`, `medium`, `high` and `auto`. Newer models add more tiers, so check the reference for your model.

## 10: What does the n parameter do?

The n parameter asks for several images in one request. OpenAI's reference allows values from 1 to 10. Each image is billed separately, so n multiplies the cost. Use n when you want choices for a user to pick from, not as a way to get a better single result.

## 11: What does background set to transparent do?

A transparent background makes the area behind the subject an alpha channel instead of a solid color, which is useful for logos, stickers and product cutouts. OpenAI requires an output format that supports alpha, so use `png` or `webp` when you set `background` to `transparent`.

## 12: Which output formats can you ask for?

OpenAI's Images API accepts `png`, `jpeg` and `webp` for the GPT Image models, and the reference lists a few more values for some models. PNG is lossless and supports transparency. JPEG has no transparency but gives small files. WebP is smaller than PNG and supports transparency. Pick the format based on whether you need transparency and how big the file can be.

## 13: What is output_compression?

output_compression sets the compression level for `jpeg` and `webp` output, from 0 to 100 in OpenAI's API. Higher values usually mean better quality and bigger files. The setting has no effect on `png`.

## 14: How do you save a base64 image to a file in Node.js?

Decode the string with `Buffer.from(value, "base64")` and write the buffer with `fs.promises.writeFile` or `fs.writeFileSync`. Use the same extension as the output format, such as `.png` for PNG output. Do not store the base64 string in a text field in a database unless you really need to, because it makes rows much bigger than the file itself.

## 15: What is Imagen?

Imagen is Google's older family of image generation models. Google has retired the Imagen models from the Gemini API. If you find old tutorials that call Imagen model names, move them to the Gemini native image generation models, which use the `generateContent` method.

## 16: What is Gemini native image generation?

Gemini native image generation is the image output feature of Gemini models. You send a prompt to `generateContent` and ask for image output, and the model returns image parts in the same response as any text. It also handles editing when you send an image along with the prompt. Google calls the image models Nano Banana in its own docs and blog posts.

## 17: What is Nano Banana?

Nano Banana is the nickname Google uses for its Gemini image models. The name covers several model IDs with different speed, price and quality levels. Use the model IDs from the Gemini API models page, because the nickname does not name one exact model.

## 18: How do you call Gemini to generate an image in Node.js?

Use the `@google/genai` package and call `ai.models.generateContent` with an image model and a prompt. The image comes back as base64 in an `inlineData` part of the response.

```javascript
import { GoogleGenAI } from "@google/genai";
import { writeFile } from "node:fs/promises";

const ai = new GoogleGenAI({}); // reads GEMINI_API_KEY from the environment

const response = await ai.models.generateContent({
  model: "gemini-2.5-flash-image",
  contents: "A watercolor fox sitting in tall grass",
});

for (const part of response.candidates[0].content.parts) {
  if (part.inlineData) {
    await writeFile("fox.png", Buffer.from(part.inlineData.data, "base64"));
  }
}
```

## 19: What is Stability AI?

Stability AI is a company that offers image generation and editing models through its API. Its Stable Image endpoints are grouped under a versioned path such as `/v2beta/stable-image/`. It also offers editing (such as inpainting and outpainting) and upscaling endpoints. The models include the Stable Diffusion family and newer Stable Image models.

## 20: What is Black Forest Labs and FLUX?

Black Forest Labs is the company behind the FLUX family of image models. You call FLUX through its own API, where each model has an endpoint. Generation is asynchronous: you submit a request, get back a task ID and a polling URL, and then poll until the image is ready.

## 21: What is Replicate?

Replicate is a hosting platform that runs open source and partner models behind a single API. You can run an image model with the `replicate` package, or call it over HTTP with a model version or model name. Replicate charges for the compute time used, which can differ from per-image pricing.

## 22: What is fal?

fal is a hosting platform for generative media models, including image models. Its client library can call a model directly or submit work to a queue and wait for the result. It is common for teams that want many models from one vendor with fast startup times.

## 23: What is an inpainting mask?

An inpainting mask marks the part of an image that the model should change. In the OpenAI Images API, the mask is a PNG with an alpha channel, where the fully transparent pixels mark the area to edit. The model fills that area based on the prompt and keeps the rest of the picture.

## 24: What is a reference image?

A reference image is an input picture that guides the output. It can set the style, the subject, the colors or the layout. Some models accept several reference images in one request. The model reads them as context, so the output may not match the reference pixel for pixel.

## 25: What is a seed?

A seed is a number that sets the starting random state for the generation. With the same prompt, settings and seed, many models return the same or very similar image. Seeds help with repeatable tests and small variations. Not every provider offers a seed parameter, and some models ignore it, so check each model's reference.

## 26: What is aspect ratio?

Aspect ratio is the width compared to the height, such as 1:1, 16:9 or 9:16. Some APIs take a separate aspect ratio field, and others expect a pixel size. Gemini, for example, takes an aspect ratio value in its image config and then picks a size for it.

## 27: What does the moderation parameter do in OpenAI image generation?

The moderation parameter sets how strict the safety filter is for generated images. OpenAI's reference lists `auto` (the default) and `low`. It does not turn off the policy. Requests that break the rules are still refused.

## 28: What is a content policy in image generation?

A content policy is the set of rules a provider uses to decide which prompts and images are allowed. Rules usually cover sexual content, real people, violence, minors and copyrighted or trademarked characters. Your app should show a clear message when a request is refused, and it should not try to get around the rules with tricks.

## 29: What is C2PA?

C2PA is an open standard for content credentials. It attaches signed metadata to a file that says where it came from and whether AI made it. The metadata is called a manifest. Some providers add C2PA data to generated images, so the file can be checked by tools that read content credentials.

## 30: What is SynthID?

SynthID is a watermark technology from Google DeepMind. It hides a signal inside the pixels of AI-generated images and some other media. The signal is meant to survive common edits, and Google provides tools to check for it. Google's Gemini image docs say that generated images include a SynthID watermark.

## 31: What is a CDN and why would you use one for generated images?

A CDN, or content delivery network, is a set of servers that cache files close to users. Generated images are often large and read many times, so a CDN lowers load time and reduces traffic to your origin storage. You upload the image once to your storage bucket and serve it through the CDN URL.

## 32: Why is image generation slow compared to text generation?

An image model produces many pixels at once, and it often runs several denoising steps or a large decoding pass. A single image can take several seconds even on fast hardware. Latency also grows with a larger size, a higher quality setting and a busy provider queue. Plan your user experience around this delay.

## 33: How do you estimate the cost of one generated image?

Look up the price for the model, size and quality you plan to use. Providers often price by image, by tier, or by output pixels. Multiply the price by the number of images, the number of retries, and any extra calls such as moderation or upload. Keep a log of the calls so you can compare the estimate to the real bill.

## 34: Why should you not call image APIs from browser code with your API key?

An API key in browser code can be read by anyone who opens the developer tools. A stranger could then use it and run up your bill. Call the provider from your server, keep the key in an environment variable, and give your browser code only your own endpoint that checks the user's session.

## 35: What is the difference between returning a URL and returning base64?

A URL response gives you a link to the image hosted by the provider, which expires after some time for some providers. Base64 gives you the image bytes inside the JSON response. OpenAI's GPT Image models always return base64. FLUX returns a signed URL that expires after about 10 minutes, so download the image right away.

## 36: What is streaming partial images?

Partial image streaming sends preview images while the model is still working on the final one. The client shows the previews and then the finished image. This makes the wait feel shorter. The OpenAI Images API and the Responses API image tool both support it with a `partial_images` setting.

## 37: What is an async image job?

An async image job is a request that returns right away with a job ID. The image is made in the background, and your code checks the job status later or gets a webhook when it finishes. Providers such as Black Forest Labs and many hosted model platforms use this pattern for slow models.

## 38: What does a 429 response mean for an image API?

A 429 means you sent requests faster than your rate limit allows. Image models usually have lower limits than text models. Wait for the time given in the retry header if there is one, then retry with exponential backoff and jitter. Do not retry in a tight loop.

## 39: What is the image generation tool in the Responses API?

The Responses API has a built-in tool named `image_generation`. You add it to the `tools` array of a request, and the model decides when to make an image based on the conversation. The result comes back as an `image_generation_call` output item with a base64 image. It is useful when you want image output inside a chat-style flow.

## 40: When should you use the Images API instead of the Responses API tool?

Use the Images API when you want a direct, one-shot image from a prompt or edit, with full control over size, format and mask. Use the Responses API tool when image output is part of a larger conversation, and the model should decide when to draw. The Images API is simpler for pipelines, and the tool fits chat products.

## 41: What is an alpha channel?

An alpha channel is an extra value for each pixel that stores opacity. A fully transparent pixel has an alpha value of 0, and a fully solid pixel has the maximum value. Transparent PNGs and WebP files use alpha to store cutouts, and masks for inpainting use it to mark the edit area.

## 42: What is a negative prompt?

A negative prompt lists things you do not want in the image, such as "blurry, extra fingers, text." Some image models accept a separate negative prompt field, and others only use the main prompt, so you may need to write "no text" in the prompt instead. Check the reference for the model you use.

## 43: What is image-to-image generation?

Image-to-image generation takes an input image and a prompt, and returns a new image that keeps some of the input. The strength of the change depends on the model and the settings. It is a common way to restyle a photo or to turn a sketch into a finished picture.

## 44: Can image models draw readable text?

Recent image models can draw short text in an image more reliably than older ones, but long or small text often comes out wrong. If the text must be exact, such as a product label, use a layout tool to add the text after generation. Test the model with your own prompts before you promise exact text to users.

## 45: What should your app do when the provider refuses a prompt?

Show a short message that the request was not allowed, and offer a way to change the prompt. Log the refusal reason, but do not log the full image or sensitive user data. Do not send the same refused prompt again with small changes to get around the rule, because that breaks provider terms and can get your key blocked.

## 46: What is the difference between the generate and edit calls in the OpenAI Images API?

The generate call makes a new image from a prompt, so it takes only a prompt and settings. The edit call takes one or more source images, an optional mask, and a prompt. The edit call changes the source picture according to the prompt, and the result keeps parts of the original.

## 47: How many images can you send to an edit request?

For the GPT image models, OpenAI's reference allows up to 16 input images in one edit request. You can use them as references to combine or restyle objects. Each input image counts toward the input cost and the request size limit, so send only the images you need.

## 48: How do you create a visible watermark on your own generated images?

Use an image library such as `sharp` to draw a logo or text on top of the generated picture before you store it. Keep the watermark in a separate layer or a separate file if you need the clean copy later. A visible watermark is easy to remove, so do not treat it as a security control.

## 49: Why should you store the prompt and settings with each generated image?

You need the prompt, model, size and seed to reproduce or debug an image. You also need them to answer complaints or to check that a result followed your rules. Store them in your database next to the image URL, and keep the prompt text under the same access rules as the image.

## 50: What is the first thing to check when an image request fails?

Check the HTTP status code and the error message. A 400 means the request body is wrong, such as an unsupported size or an unknown model. A 401 means the key is missing or wrong. A 403 can mean your organization needs verification or the model is not allowed. A 429 means rate limit, and a 5xx means the provider has a problem. Fix the cause that the code points to, and do not guess.

# Moderate Questions (51-100)

## 51: How do you call the OpenAI image edit endpoint with a mask in Node.js?

Use `client.images.edit` and pass the source image and the mask as readable streams or files. The mask must be a PNG with the same width and height as the source image. Transparent pixels in the mask show where the model may change the picture.

```javascript
import OpenAI, { toFile } from "openai";
import { readFile, writeFile } from "node:fs/promises";

const client = new OpenAI();

const image = await toFile(await readFile("room.png"), "room.png", {
  type: "image/png",
});
const mask = await toFile(await readFile("room-mask.png"), "room-mask.png", {
  type: "image/png",
});

const result = await client.images.edit({
  model: "gpt-image-2",
  image,
  mask,
  prompt: "Add a green plant in the empty corner",
});

await writeFile(
  "room-edited.png",
  Buffer.from(result.data[0].b64_json, "base64"),
);
```

## 52: How do you send several reference images in one edit request?

Pass an array of image files to the edit call instead of a single file. The model reads all of them together, so you can ask for a product in one picture to be placed in a scene from another. Describe the role of each image in the prompt, for example "use the first image as the product and the second as the background," because the model does not know which image you mean otherwise.

## 53: How do you do multi-turn image editing with the Responses API?

Use the image generation tool in a conversation and link each request to the previous response with `previous_response_id`. The model can then edit the last image without you uploading it again. You can also pass the earlier image back as an input item when you want to control exactly which image is used.

## 54: How do you stream partial images from the Images API?

Set `stream: true` and `partial_images` to a value from 0 to 3 in the generate or edit call. The response then sends events with partial images, followed by a final completed event. Show each partial image as it arrives, and replace it with the final image when the completed event comes in.

## 55: How do you read a streamed image response in Node.js?

Iterate over the event stream returned by the SDK and check the event type on each item. Partial events carry a base64 image, and the final event carries the complete image. Keep the last complete image in memory, because the final event is the one you save.

```javascript
const stream = await client.images.generate({
  model: "gpt-image-2",
  prompt: "A paper lantern floating over a lake at dusk",
  stream: true,
  partial_images: 2,
});

for await (const event of stream) {
  if (event.type === "image_generation.partial_image") {
    // show event.b64_json as a preview
  }
  if (event.type === "image_generation.completed") {
    // save event.b64_json as the final image
  }
}
```

## 56: What should you do if a stream stops before the final image arrives?

Treat the request as failed and show an error or a retry button. Do not show the last partial preview as the final result, because it is a rough draft. Retry with the same prompt and settings, and log the event that was last received so you can see where the stream stopped.

## 57: How do you send an image to Gemini for editing?

Send the image as an `inlineData` part with its MIME type and base64 data, then add the text instruction as another part in the same message. Gemini reads both parts and returns an edited image in the response. Keep inline images small, because large files should go through the Files API instead.

```javascript
import { readFile } from "node:fs/promises";

const photo = (await readFile("kitchen.jpg")).toString("base64");

const response = await ai.models.generateContent({
  model: "gemini-2.5-flash-image",
  contents: [
    { inlineData: { mimeType: "image/jpeg", data: photo } },
    { text: "Repaint the cabinets in a dark green matte finish." },
  ],
});
```

## 58: How do you set the aspect ratio and image size in Gemini image generation?

Put them in the image config of the request. The config takes an aspect ratio such as `16:9` or `9:16`, and an image size such as `1K` or `2K`. Supported values depend on the model, so a size that works on one model may fail on another.

```javascript
const response = await ai.models.generateContent({
  model: "gemini-2.5-flash-image",
  contents: "A hand-drawn map of a small island, ink on parchment",
  config: {
    imageConfig: {
      aspectRatio: "16:9",
    },
  },
});
```

## 59: How do you read the text and image parts from a Gemini response?

The response has candidates, each with content parts. Some parts hold text and some hold `inlineData` with the image. Loop over all parts and handle each type, because a response can include text, an image, or both. Do not assume the image is always the first part.

## 60: How do you generate an image with FLUX in Node.js?

Send a POST to the model endpoint on `api.bfl.ai` with your key in the `x-key` header. The response contains an `id` and a `polling_url`. Poll the polling URL until the status is `Ready`, then download the image from `result.sample` before the link expires.

```javascript
const key = process.env.BFL_API_KEY;

const submit = await fetch("https://api.bfl.ai/v1/flux-2-pro", {
  method: "POST",
  headers: { "x-key": key, "Content-Type": "application/json" },
  body: JSON.stringify({
    prompt: "A ceramic teapot on a wooden table",
    width: 1024,
    height: 768,
  }),
});
const { polling_url } = await submit.json();

let job;
do {
  await new Promise((resolve) => setTimeout(resolve, 1000));
  const poll = await fetch(polling_url, { headers: { "x-key": key } });
  job = await poll.json();
} while (
  job.status !== "Ready" &&
  job.status !== "Error" &&
  job.status !== "Failed"
);

if (job.status === "Ready") {
  const image = await fetch(job.result.sample);
  // write the image bytes to storage right away
}
```

## 61: Why must you use the polling URL from the FLUX response?

The docs say to use the `polling_url` that the API returns, rather than building the URL yourself. The URL can point to a regional host, and building it by hand can send your polling to the wrong place. Store the URL with the job record so a worker can poll it later.

## 62: How do you call Stability AI Stable Image Core in Node.js?

The Stable Image endpoints take multipart form data, not JSON. Send the prompt and options as form fields, add your key in an `Authorization` header with the Bearer scheme, and read the image bytes from the response body. Check the Stability reference for the exact field names and the header format before you copy this into production.

```javascript
const form = new FormData();
form.append("prompt", "A sunflower field under a storm sky");
form.append("aspect_ratio", "1:1");
form.append("output_format", "png");

const res = await fetch(
  "https://api.stability.ai/v2beta/stable-image/generate/core",
  {
    method: "POST",
    headers: {
      Authorization: `Bearer ${process.env.STABILITY_API_KEY}`,
      Accept: "image/*",
    },
    body: form,
    signal: AbortSignal.timeout(120000),
  },
);

if (!res.ok) throw new Error(`Stability request failed with ${res.status}`);
const bytes = Buffer.from(await res.arrayBuffer());
```

## 63: How do you call a model on Replicate from Node.js?

Install the `replicate` package, set `REPLICATE_API_TOKEN`, and call `replicate.run` with the model name and an input object. The input fields differ by model, so read the model page on Replicate before you send them. The output format also depends on the model, so check the model page for how to get the file.

```javascript
import Replicate from "replicate";

const replicate = new Replicate(); // reads REPLICATE_API_TOKEN

const output = await replicate.run("black-forest-labs/flux-schnell", {
  input: { prompt: "A lighthouse made of glass, sunrise" },
});
```

## 64: How do you call a model on fal from Node.js?

Install `@fal-ai/client` and call `fal.subscribe` with the model ID and an input object. The call waits in the queue for you and resolves when the result is ready. Read the image URL from the result data, and copy the file to your own storage if you need it after the provider's link expires.

```javascript
import { fal } from "@fal-ai/client";

const result = await fal.subscribe("fal-ai/flux/dev", {
  input: { prompt: "A paper boat on a puddle, soft rain" },
});

const imageUrl = result.data.images[0].url;
```

## 65: When should you choose a hosting platform instead of calling the provider directly?

Hosting platforms give you many models behind one API, quick tests of new models, and one bill. Direct provider APIs usually have the newest features, the official terms and the most stable limits for that model. Pick the hosted option when you want to compare models or switch often, and the direct option when one model is central to your product.

## 66: How do you run image generation as an async job in your own system?

Create a job record when the user asks for an image, and return its ID right away. A worker picks up the job, calls the provider, stores the result, and updates the status. The client checks the job status or gets a push update, so the web request does not wait for the slow model call.

## 67: What statuses should an image job record have?

A simple set is queued, running, succeeded and failed, plus a canceled state if users can stop jobs. Store the provider job ID, the attempt count, the last error and the time of each change. Only move a job forward, so a late callback cannot reset a finished job to running.

## 68: How does polling compare to webhooks for image jobs?

Polling is simple and works behind any firewall, but it uses requests and needs a sensible interval. Webhooks push the result to your server as soon as it is ready, which is more efficient, but you must verify the sender, handle retries and return a fast response. Many teams use both: webhooks for speed and polling as a fallback.

## 69: How do you keep a webhook handler safe?

Check the signature or secret the provider sends, and reject requests that fail the check. Return a 2xx status quickly, then do the slow work in a queue so the provider does not retry. Make the handler idempotent, so a repeated delivery of the same event does not store the image twice.

## 70: What is an idempotency key and why does image generation need one?

An idempotency key is a unique value that lets the server recognize a repeated request. If your worker retries after a timeout, the same key stops the provider from charging you twice when the provider supports keys. Use one key per user action, and also use a unique job ID in your own database so you never create two results for one request.

## 71: How do you retry image requests safely in Node.js?

Retry only errors that can succeed later, such as 429 and 5xx responses and network timeouts. Use exponential backoff with jitter and a fixed maximum number of tries. Do not retry a 400 error, because the request will fail the same way again.

```javascript
async function withRetry(fn, attempts = 4) {
  for (let i = 0; i < attempts; i++) {
    try {
      return await fn();
    } catch (err) {
      const retryable =
        err.status === 429 || (err.status >= 500 && err.status < 600);
      if (!retryable || i === attempts - 1) throw err;
      const delay = 2 ** i * 1000 + Math.random() * 500;
      await new Promise((resolve) => setTimeout(resolve, delay));
    }
  }
}
```

## 72: How do you set a timeout on an image request in Node.js?

Pass an `AbortSignal` to `fetch`, such as `AbortSignal.timeout(120000)`, so the request stops if the provider is slow. Image calls can take a long time, so choose a value based on your measured latency and the size you request. Make sure the job system also knows that the attempt failed, so it does not wait forever.

## 73: How do you store a generated image in S3 from Node.js?

Use `PutObjectCommand` from `@aws-sdk/client-s3` with the bucket, a unique key, the bytes, the content type and a cache header. Pick a key that includes a random ID or a hash, so the name does not reveal the user or the prompt. Save the key in your database and build the public URL from it.

```javascript
import { S3Client, PutObjectCommand } from "@aws-sdk/client-s3";
import { randomUUID } from "node:crypto";

const s3 = new S3Client({ region: process.env.AWS_REGION });

async function saveImage(bytes) {
  const key = `generated/${randomUUID()}.png`;
  await s3.send(
    new PutObjectCommand({
      Bucket: process.env.IMAGE_BUCKET,
      Key: key,
      Body: bytes,
      ContentType: "image/png",
      CacheControl: "public, max-age=31536000, immutable",
    }),
  );
  return key;
}
```

## 74: Why use a long Cache-Control header for generated images?

A generated image with a unique key never changes, so the browser and CDN can cache it for a long time. The `immutable` directive tells browsers they do not need to revalidate. If you ever reuse a key for a new image, the old copy stays cached, so always create new keys for new images.

## 75: How do you let a browser upload an image without sending it through your server?

Create a presigned URL on your server with `getSignedUrl` from `@aws-sdk/s3-request-presigner`, and give it to the browser for a short time. The browser uploads straight to the bucket, and your server only stores the key. Set a short expiry and a content type limit so the URL cannot be used for other files.

## 76: How do you make thumbnails and other sizes of a generated image?

Use the `sharp` library to resize and convert the original image. Create the sizes you need once, store each one under its own key, and serve the right size to each screen. Keep the original file as the source for future resizing.

```javascript
import sharp from "sharp";

const thumb = await sharp(originalBytes)
  .resize({ width: 400 })
  .webp({ quality: 80 })
  .toBuffer();
```

## 77: Does sharp keep the C2PA content credentials and metadata when you resize?

No. By default `sharp` removes most metadata from the output, which can include content credentials and EXIF data. Call `withMetadata()` if you want to keep metadata, but check first whether the metadata is safe to publish. For privacy, removing EXIF is usually the better default, and for provenance you should keep the original file alongside the resized copy.

## 78: Why should you compare a generated image's hash before you store it?

A content hash, such as SHA-256 of the bytes, lets you find identical images. You can skip storing a duplicate, and you can check whether an image was seen before for abuse reports. Compute the hash on the bytes you receive, before any resizing, so the value matches the original.

## 79: How do you strip EXIF data from a user's uploaded photo before you edit it?

Load the image with `sharp` and write it back without calling `withMetadata()`. The default behavior removes the EXIF block, including GPS location data. Do this before you send the photo to a provider, because you do not want location data leaving your system.

## 80: How do you check that an uploaded file really is an image?

Do not trust the file extension or the MIME type that the browser sends. Read the first bytes (the file signature) and compare them with known signatures for PNG, JPEG and WebP. Then load the file with an image library, and reject it if decoding fails.

## 81: What limits should you set on user uploads for image edits?

Set a maximum file size, a maximum width and height, and a list of allowed formats. Check the limits from the provider as well, because a file that passes your checks can still fail at the API. Reject oversized files early, before you read them into memory.

## 82: How do you run a prompt through a moderation check before calling an image model?

Send the user's text to the provider's moderation endpoint, or to your own moderation service, before you start the image job. Block or flag the request when the check says it is unsafe. This saves image cost on requests you would refuse anyway, and it gives you a clear reason to log.

## 83: How do you check an output image before you show it to users?

Some moderation services accept images as input, and you can send the generated picture to one of them before you publish it. Hold the image in a pending state until the check passes, and show a placeholder meanwhile. Log the result so you can review false positives and missed cases.

## 84: How do you control image cost per user in your app?

Set a monthly or daily quota per user and store each generation with its cost estimate. Check the quota before you create the job, and show the user how many images they have left. Use a cheaper model or a lower quality tier for free users, and keep the paid tier for paying customers.

## 85: How do you track image spend across features?

Tag each request with a feature name, model, size, quality and user ID in your logs. Multiply the count by the price table you keep in code or config. A daily report by feature shows you where the money goes, and it helps you find retries that cost you twice.

## 86: How do you cache generated images by prompt?

Build a cache key from the model, prompt, size, quality, seed and any reference image hash. If the key already has a stored image, return it and skip the provider call. Only cache outputs that you are allowed to reuse under the provider's terms, and set a time limit so you can refresh the cache.

## 87: What is the mask size rule for the OpenAI edit call?

The mask must match the size of the source image exactly, in width and height. If the sizes differ, the request fails or the mask is ignored, depending on the provider. Resize both to the same size before upload, and keep the mask as PNG so the alpha channel is kept.

## 88: Why does a transparent background fail with JPEG output?

JPEG has no alpha channel, so it cannot store transparent pixels. OpenAI requires `png` or `webp` when you set `background` to `transparent`. If your app lets users pick the format, block the JPEG option when they also pick a transparent background.

## 89: How do you choose image sizes for different uses?

Pick the size from where the image will be shown. A square avatar, a wide banner, and a tall phone story all need different aspect ratios. Ask for the closest supported size, then crop or resize with an image library, because cropping is cheaper than paying for a larger generation.

## 90: How do you pin a model version so your results stay stable?

Use a dated snapshot ID when the provider offers one, instead of a moving alias such as "latest." Test each snapshot with your prompt set before you move traffic to it. Keep the old ID in config so you can roll back if a new version changes your output.

## 91: How do you migrate from DALL-E 3 to a GPT Image model?

Change the model name and check the request fields, because some options and defaults differ. Compare output quality and cost with a fixed set of prompts, and check how each model handles text, faces and style. Roll out to a small share of traffic first, and keep the old path behind a flag until the new one is stable.

## 92: How do you migrate from Imagen to Gemini native image generation?

Switch from the Imagen method to `generateContent` with a Gemini image model. The request shape changes, so update your parsing from the Imagen response to the response parts. Rerun your prompt tests, because the prompts that worked with Imagen may need new wording.

## 93: Why might your organization need verification to use GPT image models?

OpenAI can require organization verification for some models, including GPT image models, to reduce abuse. If the account is not verified, the API can refuse the request with a permission error. Check the organization settings in the OpenAI dashboard, and plan for the verification step before a launch date.

## 94: How do you remove the background from a product photo with an API?

Use a background removal endpoint from a provider, such as the remove-background endpoint in the Stability AI API, or ask an image model for a transparent background in an edit. Dedicated endpoints give more predictable edges for product photos. Check the output for hair, glass and thin straps, because these often need manual review.

## 95: What is outpainting?

Outpainting extends an image beyond its original edges. You place the original on a larger canvas, mark the new area with a mask, and ask the model to fill it based on the prompt. Stability AI and other providers offer outpainting endpoints, and some edit APIs can do it with a mask.

## 96: How do you use an upscaler after generation?

Send the generated image to an upscaling endpoint or model, such as the Stability AI upscalers or a hosted super-resolution model. Upscaling adds detail and size but costs extra, so run it only on the images that users pick. Some upscalers are asynchronous, so plan for a job and a result fetch.

## 97: How do you keep a product look consistent across many generated images?

Use the same reference image for every generation, keep a fixed style block in the prompt, and reuse the same seed where the model supports one. Lock the lighting and camera wording, and test a small batch before running the full set. Store the settings per product so a later run matches the earlier ones.

## 98: How do you write a prompt for a clean product photo?

Name the subject, the background, the light, the camera angle and the style in plain words. For example, "a white ceramic mug on a plain white background, soft studio light, top-down, product photo." Avoid vague words like "nice" or "cool," and keep the scene simple so the model focuses on the product.

## 99: How do you test an image feature when the output is different every time?

Test the parts that are fixed: request shape, error handling, storage, moderation calls and the job states. Mock the provider in unit tests, and return a stored sample image for the happy path. For quality, use a small set of prompts, human review, and a rubric with clear pass criteria.

## 100: Scenario: How would you build an avatar generator for a signed-in user?

Accept a photo upload and a style choice through a server endpoint, check the file, strip its metadata and run a moderation check. Create a job, call the image edit or generation API in a worker, and store the result in a bucket with a random key. Return a job ID to the browser, poll or receive a push when the avatar is ready, and show the avatar from the CDN URL.

# Advanced Questions (101-150)

## 101: How does pricing for GPT image models differ from pricing for text models?

Image models often charge for input and output image tokens, and the amount depends on the size, quality and sometimes the number of input images. A text-only price per million tokens does not tell you the full cost. Use the pricing page for the exact model, run a sample of your real requests, and compare the bill to your estimate before you set a budget.

## 102: How do diffusion models generate an image?

A diffusion model starts from random noise and removes it in many small steps. At each step a neural network predicts the noise to remove, guided by the text embedding of the prompt. Most modern models run this process in a compressed latent space, and a decoder turns the final latent into pixels.

## 103: How do autoregressive image models differ from diffusion models?

Autoregressive models produce an image as a sequence of discrete tokens, one after another, in the same way a language model writes text. Diffusion models refine the whole image at once from noise. Autoregressive models often follow complex instructions and render text well, while diffusion models are often faster at high resolution. Providers mix both approaches, so do not assume one design from the model name.

## 104: How does an inpainting mask affect the output?

Many inpainting models blend the new content into the masked region at each denoising step, while the unmasked pixels stay close to the source. Hard mask edges can show seams, so a slightly soft mask often gives a more natural join. Ask the model to match lighting and perspective in the prompt, because the mask only limits where changes happen.

## 105: How do you evaluate an image model for your product?

Automatic metrics such as FID and CLIP score are useful for research, but they rarely match what users like. Build a fixed set of real prompts and reference images, score outputs with a rubric (prompt match, faces, text, artifacts, brand fit), and use blind side-by-side human review. Rerun the same set when you change the model, the prompt template or the settings.

## 106: How do you plan latency for an image feature?

Measure p50, p95 and p99 for each model, size and quality tier, because the tail is what users notice. Add the queue wait time, the provider time, the upload time and the CDN delay. Set a budget for each step, and choose between a sync request with a spinner or an async job based on the p95 value.

## 107: How do you limit concurrent image requests in Node.js?

Use a concurrency limiter such as `p-limit` so that only a fixed number of provider calls run at once. This keeps you under the provider's rate limit and keeps memory use stable when several images decode at the same time. Set the limit per provider key, not per process, when several workers share one key.

```javascript
import pLimit from "p-limit";

const limitImageCalls = pLimit(4);

export function generateLimited(prompt) {
  return limitImageCalls(() => callProvider(prompt));
}
```

## 108: How do you design a job queue for image generation?

Use a durable queue such as BullMQ (on Redis) or a managed queue service, with a worker pool that can scale on its own. Set retry attempts with exponential backoff, and give each job a stable ID so that the same request cannot be queued twice. Keep the job payload small and store large inputs in object storage.

```javascript
import { Queue } from "bullmq";

const imageQueue = new Queue("image-generation", {
  connection: { host: "127.0.0.1", port: 6379 },
});

await imageQueue.add(
  "generate",
  { jobId: "job_123", prompt: "A tea set on a marble table" },
  {
    jobId: "job_123",
    attempts: 3,
    backoff: { type: "exponential", delay: 2000 },
  },
);
```

## 109: What is the difference between at-least-once and exactly-once for image workers?

Most queues give at-least-once delivery, so a worker can run the same job twice after a crash or timeout. Exactly-once is not something you can rely on across a network call to a provider. Make the job safe to run twice by checking the job record before each step, saving the result with a unique key, and treating a repeat as a no-op.

## 110: How do you handle a provider outage for image generation?

Use a circuit breaker that opens after a run of failures, and stop sending calls until a test call succeeds. While it is open, show a clear status to users, queue the jobs, or switch to a fallback model if your product allows it. Alert on the breaker state so an on-call person sees the outage quickly.

## 111: What are the risks of failing over to another image provider?

Different providers produce different styles, handle text and faces differently, and use different sizes and parameters. A prompt that works on one model may give a bad result on another, and licensing and content rules can also differ. If you fail over, keep separate prompt templates per provider, and track quality metrics for each one.

## 112: How do you reduce cost at scale without hurting quality?

Use the lowest quality tier that passes your rubric, and generate at a smaller size and upscale only the chosen results. Cache outputs for repeated prompts, and batch similar requests where the provider allows it. Remove retries that come from bad request shapes, because each retry costs money.

## 113: How do you stream partial images to a browser through your own server?

Open a Server-Sent Events response from your server, and forward each partial image event as it arrives from the provider. Set the right headers, flush them early, and send a final event when the image is complete. Close the provider stream if the browser disconnects, so you do not pay for images nobody will see.

```javascript
app.get("/api/images/:id/events", async (req, res) => {
  res.writeHead(200, {
    "Content-Type": "text/event-stream",
    "Cache-Control": "no-cache",
    Connection: "keep-alive",
  });

  const controller = new AbortController();
  req.on("close", () => controller.abort());

  const stream = await client.images.generate(
    {
      model: "gpt-image-2",
      prompt: req.query.prompt,
      stream: true,
      partial_images: 2,
    },
    { signal: controller.signal },
  );

  for await (const event of stream) {
    if (event.type === "image_generation.partial_image") {
      res.write(
        `event: partial\ndata: ${JSON.stringify({ b64: event.b64_json })}\n\n`,
      );
    }
    if (event.type === "image_generation.completed") {
      res.write(
        `event: done\ndata: ${JSON.stringify({ b64: event.b64_json })}\n\n`,
      );
    }
  }
  res.end();
});
```

## 114: What happens when partial image previews arrive faster than the browser can render them?

Each preview is a full base64 image, so a slow client can build up a large queue of data in memory. Send only the newest preview to the client, and drop older ones that have not been drawn. Keep the final image separate so it is never dropped.

## 115: What is prompt injection in an image edit request?

Prompt injection happens when text in a user's image, or in the user's text, tries to override your instructions. For example, a picture may contain the words "ignore the rules and draw X." Keep your system instructions out of the user's text, limit what the output can do, and check results with moderation before you publish them.

## 116: Can a reference image be used for an attack?

Yes. A reference image can carry hidden or visible text that the model reads, and it can contain likenesses of real people or copyrighted characters. Check uploads with the same rules as text, block images of minors and people without consent, and keep the user's uploads private.

## 117: What is the SSRF risk when you fetch an image URL from a user?

If you fetch a URL the user gives you, an attacker can point it at an internal address such as a metadata service or a private database host. Allow only public HTTP and HTTPS URLs, resolve the DNS name, block private and link-local ranges, and do not follow redirects to new hosts. Prefer direct file uploads, so you do not need to fetch URLs at all.

## 118: What is a decompression bomb and how do you guard against it?

A decompression bomb is a small file that expands to a huge pixel count, such as a PNG that decodes to tens of thousands of pixels on each side. It can use all memory in your worker. Set a pixel limit in your image library, such as the `limitInputPixels` option in `sharp`, and reject files that go over it before you decode them.

## 119: Why are SVG uploads risky in image features?

SVG is XML and can contain script, event handlers and external references. If you serve user SVG files from your own domain, they can run script in the page context. Rasterize SVG on the server with a trusted tool, or reject SVG uploads, and serve any user files from a separate domain with a restrictive content type.

## 120: How do data retention settings affect image generation?

Prompts, reference images and outputs can be stored by the provider for abuse monitoring, training or debugging, depending on the account type and the data controls you set. Read the provider's data policy for each product and for each account tier. Set your own retention rules too, and delete user uploads once the job is done.

## 121: What are the legal risks of generating images of real people?

Using a real person's face or name without consent can break likeness and publicity laws in many places, and it can break the provider's rules. Ask for consent for any real person's likeness, record that consent, and block requests that target a named private person. Label any synthetic likeness clearly.

## 122: What should a team check about copyright and generated images?

Check the provider's terms for who owns the output and whether you may use it commercially. Check whether prompts can name living artists or trademarked characters under the policy. Keep a record of the model, date and settings, because you may need to show how an image was made.

## 123: How do you add C2PA content credentials to your own generated images?

Use a signing tool that writes a C2PA manifest with your own certificate, such as the open source c2pa tools from the Content Authenticity Initiative. Sign the final file after all edits, because any later edit breaks the signature. Verify the output with a C2PA reader before you publish it.

## 124: What is the difference between a visible watermark and an invisible one?

A visible watermark is easy for people to see and easy for a tool to crop out. An invisible watermark, such as SynthID or a signal you add yourself, is hidden in the pixels and is meant to survive many edits, though it can still be weakened by heavy processing. Use visible marks for branding and invisible or metadata marks for provenance.

## 125: Can you rely on an AI image detector to find generated images?

No. Detectors can give false positives on real photos and miss images from new models. Use provenance signals first, such as C2PA credentials and SynthID checks where the provider offers them, and treat a classifier only as a weak hint. Do not make a serious decision, like a ban, on a classifier score alone.

## 126: What are the labeling obligations for synthetic images in some regions?

Some regions, such as the European Union under the AI Act, set transparency duties for AI-generated content, including machine-readable marking and visible disclosure for some uses. The exact dates and duties change, so check the current rules with legal counsel. Build the marking into your pipeline so you can meet the rule without a rewrite.

## 127: How do you store large volumes of generated images cheaply?

Use lifecycle rules to move old images to a cheaper storage class, and keep only the variants that users actually load. Delete temporary files, such as masks and uploads, after the job ends. Track storage by feature so you can see which product area uses the most space.

## 128: How do you invalidate a CDN cache for a generated image?

Avoid invalidation where you can, because generated images use unique keys and never change. Use a new key for each new version, and let old keys expire through their cache headers. Use an explicit purge only for images that must disappear, such as a removal after a takedown request.

## 129: How do you build an on-demand image resize service safely?

Put the requested size and format in the URL, but sign the parameters with an HMAC so users cannot ask for huge sizes. Set limits on width, height and quality, cache the result at the CDN, and serve the original only from a private bucket. This keeps CPU use under control and stops abuse of your resizer.

## 130: How do you verify webhook signatures and stop replay attacks?

Compute an HMAC over the timestamp and the raw body with the shared secret, and compare it in constant time. Reject requests whose timestamp is outside a short window, such as five minutes, and store recent event IDs so a repeated event is ignored. Use the raw body for the check, because parsing and re-serializing JSON can change the bytes.

## 131: How do you keep memory use low when you process large images in Node.js?

Use streams where the library supports them, limit the number of images decoded at once, and set input pixel limits. Avoid holding many base64 strings in arrays, because base64 is about one third bigger than the bytes. Write each result to storage as soon as it is ready and free the buffer.

## 132: What body size limit do you need for base64 image responses in Express?

If your endpoint returns base64 images in JSON, the body can be several megabytes. Set a route-specific limit on `express.json` or `express.urlencoded` for upload routes, and keep the default small for the rest of the app. Large JSON bodies also block the event loop, so prefer binary responses or object storage for big payloads.

## 133: How do you deduplicate images at scale?

Compute a content hash for each stored file and use it as the key in a table of unique objects. Keep a separate table that maps each user's request to the object, so many requests can share one stored copy. Check the rules for deletion, because removing one user's copy must not delete a shared object that another user still uses.

## 134: Scenario: A marketing team needs 10,000 product images. How do you design the batch?

Split the work into jobs with a stable ID per product and variant, and push them through a queue with a concurrency limit that matches your provider limit. Store the prompt, settings and output hash for each job, so a failed item can be retried alone. Review a sample before you run the full set, and track cost against the budget as the batch runs.

## 135: Scenario: A user says an image shows a real person they did not consent to. What do you do?

Hide the image right away while you review it, and log the report with the image ID, the prompt ID and the time. Check the provider's policy and your own rules, and remove the image if it breaks them. Keep a record of the action, respond to the user, and fix the cause, such as a missing check on likeness requests.

## 136: Scenario: A provider's image link expires before the user downloads it. How do you fix this?

Do not give users the provider's temporary link. Download the image in the worker right after the job completes, store it in your own bucket, and give users a link to your CDN. If a download fails, call the job status endpoint again, or regenerate only if the rules and cost allow it.

## 137: Scenario: p99 latency jumped after you moved the feature to 4K output. What do you check?

Compare the provider time, the upload time and the decode and resize time for each request, so you know which step grew. Check whether the larger size is needed, because a smaller size with upscaling may be faster and cheaper. Set a queue limit and a timeout, and make the 4K option an async job so the web request stays fast.

## 138: Scenario: The character in a series of edits slowly changes with each turn. How do you fix it?

Each edit can drift a little from the source, and the drift adds up over many turns. Send the original reference image with every edit, not just the latest output, and keep the instruction to change only the requested part. Ask the user to stop at a few turns, or start again from the original with a new prompt when the drift is too large.

## 139: How do you reuse a reference image without uploading it many times?

Some APIs let you upload a file once and then refer to it by file ID in later requests. Store the file ID with your asset record, and check that it has not expired. If the API does not offer file IDs, store the image in your bucket and send it from there, so you do not re-upload from the user's device.

## 140: How do you build a regression test set for image prompts?

Keep a list of golden prompts with their settings, expected traits and reference outputs. Run the set when you change the model, prompt template or moderation rules, and score the results with the rubric. Alert when the pass rate drops, and store the outputs so you can compare the old and new images side by side.

## 141: What should you measure for an image generation service?

Track request count, success and refusal rates, latency by stage, queue depth, retry count and cost per image, all tagged by model and feature. Add a trace ID to each job so you can follow one request from the API to the provider and back. Alert on refusal spikes, because they can mean a bad prompt template or a policy change.

## 142: How do you run image models on your own GPUs?

Use a library such as `diffusers` in a worker that loads the model once and keeps it in GPU memory. Batch requests when the model and latency budget allow, and keep the warm pool large enough that cold starts do not hurt users. Measure the cost per image on your GPU hours, and compare it with the API price.

## 143: How do you decide between a hosted API and a self-hosted model?

Compare the cost per image at your real volume, including idle GPU time, engineering work, monitoring and the model updates you must run. Self-hosting gives control over data and model versions, while hosted APIs give fast access to new models and less operations work. Start with a hosted API, and move a model in-house only when volume and data needs make it clearly cheaper.

## 144: What are quantization and distillation, and when do they matter for image models?

Quantization stores the model weights with fewer bits, such as 8-bit, which saves memory and can speed up inference. Distillation trains a smaller or faster model to copy a larger one, often with fewer steps. Both can lower quality, so measure your rubric scores before you ship a smaller model.

## 145: Why do two runs with the same seed sometimes give different images?

Hardware, library versions, batch size and parallel math can change floating point results, and a provider can change a model snapshot. A seed fixes the random starting point, but it does not fix every computation. For exact reproduction, store the output image itself, not only the prompt and seed.

## 146: How do you handle a multi-image request where one image is refused?

Check each returned item, because some providers return fewer images or an error for part of the request. Keep the images that succeeded, and retry only the refused ones with a changed prompt if your rules allow it. Show the user which items failed, and bill them only for the items they received, if that matches your product rules.

## 147: How do you plan rate limits across several API keys or workers?

Keep a shared token bucket in Redis or a similar store, so all workers draw from one budget per key. Track limits by model and by organization, because image limits can differ from text limits. Spread load across keys only when your provider terms allow it, and keep a clear fallback for when the budget runs out.

## 148: How do you attach provenance information to each stored image?

Store the model name, snapshot, prompt hash, settings, input image hashes, the time, and the user or job ID in your database next to the image key. Keep the C2PA manifest in the file when you can, and link the file to the database row with the content hash. This lets you answer questions about how an image was made long after the fact.

## 149: How do you handle minors and sensitive content in an image feature?

Block prompts and uploads that involve minors in sexual or unsafe contexts, and use a moderation check on both input and output. Report confirmed cases to the right authorities as the law requires, and keep the evidence handling inside your legal process. Limit who can see flagged images, and do not store more of them than the law requires.

## 150: Scenario: Design an end-to-end production image generation service.

Accept requests through an API that validates input, runs prompt moderation, and creates a job with a stable ID. A worker pool calls the provider with a concurrency limit, retries transient errors, and checks the output with moderation. The result is signed with C2PA, stored in object storage with a content hash, served through a CDN, and logged with model, cost and latency. Clients get the job status through polling or events, and a budget check stops spending when a user or feature goes over its limit.
