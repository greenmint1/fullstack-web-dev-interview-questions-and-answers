# Image and Media Optimization Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers about images and video on the web: formats, responsive images, lazy loading, loading priority, CDNs and Core Web Vitals. It has 50 easy, 50 moderate and 50 advanced questions. The answers assume modern browsers (current Chrome, Firefox, Safari and Edge) and current tooling such as sharp for build-time image processing.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: Why does image optimization matter for websites?](#1-why-does-image-optimization-matter-for-websites)
- [2: What is the difference between lossy and lossless compression?](#2-what-is-the-difference-between-lossy-and-lossless-compression)
- [3: When should you use JPEG?](#3-when-should-you-use-jpeg)
- [4: When should you use PNG?](#4-when-should-you-use-png)
- [5: What is WebP?](#5-what-is-webp)
- [6: What is AVIF?](#6-what-is-avif)
- [7: When should you use SVG?](#7-when-should-you-use-svg)
- [8: Why should you avoid GIF for animations?](#8-why-should-you-avoid-gif-for-animations)
- [9: What is a responsive image?](#9-what-is-a-responsive-image)
- [10: What does the srcset attribute do?](#10-what-does-the-srcset-attribute-do)
- [11: What does the sizes attribute do?](#11-what-does-the-sizes-attribute-do)
- [12: What is the difference between the w and x descriptors in srcset?](#12-what-is-the-difference-between-the-w-and-x-descriptors-in-srcset)
- [13: What does the picture element do?](#13-what-does-the-picture-element-do)
- [14: Show a basic picture element with AVIF, WebP and a JPEG fallback.](#14-show-a-basic-picture-element-with-avif-webp-and-a-jpeg-fallback)
- [15: What is the loading attribute on img?](#15-what-is-the-loading-attribute-on-img)
- [16: Should you use loading="lazy" on the hero image at the top of the page?](#16-should-you-use-loadinglazy-on-the-hero-image-at-the-top-of-the-page)
- [17: Why should you set width and height on img elements?](#17-why-should-you-set-width-and-height-on-img-elements)
- [18: What does the decoding attribute do?](#18-what-does-the-decoding-attribute-do)
- [19: Why is alt text important for images?](#19-why-is-alt-text-important-for-images)
- [20: What does object-fit do?](#20-what-does-object-fit-do)
- [21: What is the aspect-ratio CSS property used for with images?](#21-what-is-the-aspect-ratio-css-property-used-for-with-images)
- [22: What is a CDN?](#22-what-is-a-cdn)
- [23: What is an image CDN?](#23-what-is-an-image-cdn)
- [24: What does the Accept header have to do with image formats?](#24-what-does-the-accept-header-have-to-do-with-image-formats)
- [25: What is a poster image on a video element?](#25-what-is-a-poster-image-on-a-video-element)
- [26: What does the preload attribute do on a video element?](#26-what-does-the-preload-attribute-do-on-a-video-element)
- [27: What do autoplay, muted and playsinline do on video?](#27-what-do-autoplay-muted-and-playsinline-do-on-video)
- [28: What is Largest Contentful Paint (LCP)?](#28-what-is-largest-contentful-paint-lcp)
- [29: Which elements can count as an LCP candidate?](#29-which-elements-can-count-as-an-lcp-candidate)
- [30: What is Cumulative Layout Shift (CLS)?](#30-what-is-cumulative-layout-shift-cls)
- [31: What is lazy loading?](#31-what-is-lazy-loading)
- [32: Does loading="lazy" work on iframes too?](#32-does-loadinglazy-work-on-iframes-too)
- [33: What is a low quality image placeholder (LQIP)?](#33-what-is-a-low-quality-image-placeholder-lqip)
- [34: What is a device pixel ratio?](#34-what-is-a-device-pixel-ratio)
- [35: What does this CSS do for responsive images?](#35-what-does-this-css-do-for-responsive-images)
- [36: What is the difference between resizing an image in CSS and resizing the file?](#36-what-is-the-difference-between-resizing-an-image-in-css-and-resizing-the-file)
- [37: What is progressive JPEG?](#37-what-is-progressive-jpeg)
- [38: What is the quality setting in image encoders?](#38-what-is-the-quality-setting-in-image-encoders)
- [39: What is image metadata and why should you remove it?](#39-what-is-image-metadata-and-why-should-you-remove-it)
- [40: What are CSS sprites and are they still useful?](#40-what-are-css-sprites-and-are-they-still-useful)
- [41: What is the difference between an icon font and SVG icons?](#41-what-is-the-difference-between-an-icon-font-and-svg-icons)
- [42: What is the difference between MP4 and WebM?](#42-what-is-the-difference-between-mp4-and-webm)
- [43: Why does HTTP compression like gzip not help with JPEG and PNG?](#43-why-does-http-compression-like-gzip-not-help-with-jpeg-and-png)
- [44: What is the difference between the pixel size of an image and its file size?](#44-what-is-the-difference-between-the-pixel-size-of-an-image-and-its-file-size)
- [45: Why should you cache images for a long time?](#45-why-should-you-cache-images-for-a-long-time)
- [46: What is content hashing in file names?](#46-what-is-content-hashing-in-file-names)
- [47: What is a responsive image breakpoint?](#47-what-is-a-responsive-image-breakpoint)
- [48: What is the difference between a PNG and a JPEG for a screenshot?](#48-what-is-the-difference-between-a-png-and-a-jpeg-for-a-screenshot)
- [49: What is an image sprite used for in modern web development?](#49-what-is-an-image-sprite-used-for-in-modern-web-development)
- [50: Why is it important to check images on real devices?](#50-why-is-it-important-to-check-images-on-real-devices)

### Moderate Questions (51-100)

- [51: What does fetchpriority do and when should you use it?](#51-what-does-fetchpriority-do-and-when-should-you-use-it)
- [52: How do you preload the LCP image in HTML?](#52-how-do-you-preload-the-lcp-image-in-html)
- [53: How do you generate several image sizes at build time with sharp?](#53-how-do-you-generate-several-image-sizes-at-build-time-with-sharp)
- [54: How do you write AVIF and WebP files with sharp?](#54-how-do-you-write-avif-and-webp-files-with-sharp)
- [55: How do you pick the sizes value for a responsive layout?](#55-how-do-you-pick-the-sizes-value-for-a-responsive-layout)
- [56: How does the browser choose a file from srcset?](#56-how-does-the-browser-choose-a-file-from-srcset)
- [57: How do the priority, sizes and fill props work in the Next.js Image component?](#57-how-do-the-priority-sizes-and-fill-props-work-in-the-nextjs-image-component)
- [58: How do you give the LCP image a high fetch priority in React?](#58-how-do-you-give-the-lcp-image-a-high-fetch-priority-in-react)
- [59: How do you lazy load images with IntersectionObserver?](#59-how-do-you-lazy-load-images-with-intersectionobserver)
- [60: Why should you not lazy load images above the fold?](#60-why-should-you-not-lazy-load-images-above-the-fold)
- [61: What is the device pixel ratio's effect on image choice?](#61-what-is-the-device-pixel-ratios-effect-on-image-choice)
- [62: How do you optimize images for Retina screens without wasting bandwidth?](#62-how-do-you-optimize-images-for-retina-screens-without-wasting-bandwidth)
- [63: How do image CDN URL options work?](#63-how-do-image-cdn-url-options-work)
- [64: What does format=auto do on an image CDN?](#64-what-does-formatauto-do-on-an-image-cdn)
- [65: Why does the Vary header matter when you serve different formats from the same URL?](#65-why-does-the-vary-header-matter-when-you-serve-different-formats-from-the-same-url)
- [66: How should you set Cache-Control for hashed images?](#66-how-should-you-set-cache-control-for-hashed-images)
- [67: How do you add a video with several formats and a poster?](#67-how-do-you-add-a-video-with-several-formats-and-a-poster)
- [68: What is adaptive bitrate streaming?](#68-what-is-adaptive-bitrate-streaming)
- [69: How do you play an HLS stream in a browser?](#69-how-do-you-play-an-hls-stream-in-a-browser)
- [70: Why do videos need HTTP range requests?](#70-why-do-videos-need-http-range-requests)
- [71: What does moving the MP4 metadata to the start of the file do?](#71-what-does-moving-the-mp4-metadata-to-the-start-of-the-file-do)
- [72: How do you lazy load a video?](#72-how-do-you-lazy-load-a-video)
- [73: How do you measure LCP in the browser?](#73-how-do-you-measure-lcp-in-the-browser)
- [74: How do you collect Core Web Vitals with the web-vitals library?](#74-how-do-you-collect-core-web-vitals-with-the-web-vitals-library)
- [75: What is the Network Information API used for with images?](#75-what-is-the-network-information-api-used-for-with-images)
- [76: What is the Save-Data request header?](#76-what-is-the-save-data-request-header)
- [77: How do you prevent layout shift when images come from a CMS with unknown sizes?](#77-how-do-you-prevent-layout-shift-when-images-come-from-a-cms-with-unknown-sizes)
- [78: How do you reduce image size on the client before uploading it?](#78-how-do-you-reduce-image-size-on-the-client-before-uploading-it)
- [79: How do you optimize SVG files?](#79-how-do-you-optimize-svg-files)
- [80: How do you use the image-set function in CSS?](#80-how-do-you-use-the-image-set-function-in-css)
- [81: How do you lazy load a background image?](#81-how-do-you-lazy-load-a-background-image)
- [82: What is the difference between art direction and resolution switching?](#82-what-is-the-difference-between-art-direction-and-resolution-switching)
- [83: How do you use the media attribute on picture sources?](#83-how-do-you-use-the-media-attribute-on-picture-sources)
- [84: When should you use AVIF and when should you use WebP?](#84-when-should-you-use-avif-and-when-should-you-use-webp)
- [85: How does transparency work across image formats?](#85-how-does-transparency-work-across-image-formats)
- [86: How does sharp handle EXIF orientation?](#86-how-does-sharp-handle-exif-orientation)
- [87: Why should you strip metadata from images you publish?](#87-why-should-you-strip-metadata-from-images-you-publish)
- [88: How do you check the image file size and dimensions in a Node.js build?](#88-how-do-you-check-the-image-file-size-and-dimensions-in-a-nodejs-build)
- [89: How do you cache generated image variants on the server?](#89-how-do-you-cache-generated-image-variants-on-the-server)
- [90: What is an image transform endpoint and what risk does it have?](#90-what-is-an-image-transform-endpoint-and-what-risk-does-it-have)
- [91: How do you handle a hero video that autoplays in the background on mobile?](#91-how-do-you-handle-a-hero-video-that-autoplays-in-the-background-on-mobile)
- [92: How do you make a responsive video keep its shape?](#92-how-do-you-make-a-responsive-video-keep-its-shape)
- [93: What are common mistakes with srcset and sizes?](#93-what-are-common-mistakes-with-srcset-and-sizes)
- [94: How do you test that the browser picks the right image?](#94-how-do-you-test-that-the-browser-picks-the-right-image)
- [95: What does Lighthouse check for images?](#95-what-does-lighthouse-check-for-images)
- [96: When should you use SVG instead of PNG for a logo?](#96-when-should-you-use-svg-instead-of-png-for-a-logo)
- [97: How do you safely serve SVG files uploaded by users?](#97-how-do-you-safely-serve-svg-files-uploaded-by-users)
- [98: What is the best way to serve email images?](#98-what-is-the-best-way-to-serve-email-images)
- [99: How should you handle images in a list with infinite scroll?](#99-how-should-you-handle-images-in-a-list-with-infinite-scroll)
- [100: How do you decide which image formats to generate in a build pipeline?](#100-how-do-you-decide-which-image-formats-to-generate-in-a-build-pipeline)

### Advanced Questions (101-150)

- [101: How does the preload scanner affect image loading?](#101-how-does-the-preload-scanner-affect-image-loading)
- [102: Which elements does the browser consider for LCP and when does it stop?](#102-which-elements-does-the-browser-consider-for-lcp-and-when-does-it-stop)
- [103: Why can a lazy loaded image hurt LCP?](#103-why-can-a-lazy-loaded-image-hurt-lcp)
- [104: How would you design an image pipeline for a large site?](#104-how-would-you-design-an-image-pipeline-for-a-large-site)
- [105: What are the trade-offs between on-demand transforms and pre-generated variants?](#105-what-are-the-trade-offs-between-on-demand-transforms-and-pre-generated-variants)
- [106: How do query strings affect CDN caching for images?](#106-how-do-query-strings-affect-cdn-caching-for-images)
- [107: How do you protect an image transform endpoint from abuse?](#107-how-do-you-protect-an-image-transform-endpoint-from-abuse)
- [108: How do you choose how many widths to put in srcset?](#108-how-do-you-choose-how-many-widths-to-put-in-srcset)
- [109: What does the quality setting actually control?](#109-what-does-the-quality-setting-actually-control)
- [110: What is chroma subsampling and why does it matter?](#110-what-is-chroma-subsampling-and-why-does-it-matter)
- [111: Why is AVIF encoding slow and how can you control it?](#111-why-is-avif-encoding-slow-and-how-can-you-control-it)
- [112: How do color profiles affect web images?](#112-how-do-color-profiles-affect-web-images)
- [113: How does image decoding affect page performance?](#113-how-does-image-decoding-affect-page-performance)
- [114: How much memory does a decoded image use?](#114-how-much-memory-does-a-decoded-image-use)
- [115: How does HTTP/2 or HTTP/3 change the way you optimize many images?](#115-how-does-http2-or-http3-change-the-way-you-optimize-many-images)
- [116: What are early hints and how do they help images?](#116-what-are-early-hints-and-how-do-they-help-images)
- [117: How should a service worker cache images?](#117-how-should-a-service-worker-cache-images)
- [118: How do frameworks produce responsive images without client JavaScript?](#118-how-do-frameworks-produce-responsive-images-without-client-javascript)
- [119: What is a bitrate ladder for video?](#119-what-is-a-bitrate-ladder-for-video)
- [120: Why does keyframe interval matter for adaptive streaming?](#120-why-does-keyframe-interval-matter-for-adaptive-streaming)
- [121: How do codecs affect video playback on different devices?](#121-how-do-codecs-affect-video-playback-on-different-devices)
- [122: What is Media Source Extensions and when do you need it?](#122-what-is-media-source-extensions-and-when-do-you-need-it)
- [123: What is the difference between HLS and DASH?](#123-what-is-the-difference-between-hls-and-dash)
- [124: How do you reduce video startup time for a streamed video?](#124-how-do-you-reduce-video-startup-time-for-a-streamed-video)
- [125: What is low latency streaming?](#125-what-is-low-latency-streaming)
- [126: How do Core Web Vitals affect search rankings?](#126-how-do-core-web-vitals-affect-search-rankings)
- [127: What SEO issues can come from lazy loading?](#127-what-seo-issues-can-come-from-lazy-loading)
- [128: How does an image sitemap help?](#128-how-does-an-image-sitemap-help)
- [129: How do you keep URLs stable when you change image formats?](#129-how-do-you-keep-urls-stable-when-you-change-image-formats)
- [130: A page's LCP is a 4 MB JPEG hero image. How would you fix it?](#130-a-pages-lcp-is-a-4-mb-jpeg-hero-image-how-would-you-fix-it)
- [131: Lighthouse says to serve images in next-gen formats. What do you do?](#131-lighthouse-says-to-serve-images-in-next-gen-formats-what-do-you-do)
- [132: How would you design an image upload feature for user content?](#132-how-would-you-design-an-image-upload-feature-for-user-content)
- [133: How do you handle a background video hero on a slow connection?](#133-how-do-you-handle-a-background-video-hero-on-a-slow-connection)
- [134: How would you reduce a rising image CDN bill?](#134-how-would-you-reduce-a-rising-image-cdn-bill)
- [135: What security risks come with image processing libraries?](#135-what-security-risks-come-with-image-processing-libraries)
- [136: What is a decompression bomb and how do you defend against it?](#136-what-is-a-decompression-bomb-and-how-do-you-defend-against-it)
- [137: How do you use Content-Type and nosniff with user-uploaded images?](#137-how-do-you-use-content-type-and-nosniff-with-user-uploaded-images)
- [138: How do you prevent private data leaks from uploaded photos?](#138-how-do-you-prevent-private-data-leaks-from-uploaded-photos)
- [139: How do you choose between edge transforms and origin transforms?](#139-how-do-you-choose-between-edge-transforms-and-origin-transforms)
- [140: Why can an image be fully downloaded but the LCP still be late?](#140-why-can-an-image-be-fully-downloaded-but-the-lcp-still-be-late)
- [141: How do you use real user data to find image problems?](#141-how-do-you-use-real-user-data-to-find-image-problems)
- [142: What are the trade-offs of JavaScript-based lazy loading compared with native lazy loading?](#142-what-are-the-trade-offs-of-javascript-based-lazy-loading-compared-with-native-lazy-loading)
- [143: How should a team choose between serving AVIF only and serving fallbacks?](#143-how-should-a-team-choose-between-serving-avif-only-and-serving-fallbacks)
- [144: How do animated formats compare with video?](#144-how-do-animated-formats-compare-with-video)
- [145: When is lossless WebP better than PNG?](#145-when-is-lossless-webp-better-than-png)
- [146: What happens to images in a long list that is virtualized?](#146-what-happens-to-images-in-a-long-list-that-is-virtualized)
- [147: How do image decode and paint costs interact with scrolling?](#147-how-do-image-decode-and-paint-costs-interact-with-scrolling)
- [148: Why should you avoid large images inside a CSS transform animation?](#148-why-should-you-avoid-large-images-inside-a-css-transform-animation)
- [149: How would you explain the impact of image optimization to a product manager?](#149-how-would-you-explain-the-impact-of-image-optimization-to-a-product-manager)
- [150: How would you build a reusable responsive image component in React?](#150-how-would-you-build-a-reusable-responsive-image-component-in-react)

---

# Easy Questions (1-50)

## 1: Why does image optimization matter for websites?

Images are often the largest part of a page's download. Smaller files load faster, use less mobile data and make the page usable sooner. Optimization means choosing the right format, size and compression for each image, and loading it at the right time.

## 2: What is the difference between lossy and lossless compression?

Lossless compression keeps every pixel exactly as it was, so you can get the original back. Lossy compression throws away some data to make the file smaller. JPEG and most AVIF and WebP photo settings are lossy. PNG is lossless.

## 3: When should you use JPEG?

JPEG is a good choice for photos and images with many smooth color changes. It is supported everywhere, so it works well as a fallback. It does not support transparency.

## 4: When should you use PNG?

PNG is a good choice for images with sharp edges, flat colors, text or transparency. Photos usually get much bigger as PNG than as JPEG or WebP, so avoid PNG for photos.

## 5: What is WebP?

WebP is an image format from Google that supports lossy and lossless compression, transparency and animation. Photos are usually smaller in WebP than in JPEG at a similar quality. All current major browsers support it.

## 6: What is AVIF?

AVIF is an image format based on the AV1 video codec. It usually gives smaller files than WebP and JPEG at the same visual quality, and it supports transparency and HDR. Encoding AVIF is slower than encoding WebP, so build tools and CDNs often generate it ahead of time.

## 7: When should you use SVG?

SVG is a vector format written as XML. It is best for logos, icons and simple illustrations because it stays sharp at any size and is often very small. It is a bad choice for photos, since photos would be much bigger as SVG.

## 8: Why should you avoid GIF for animations?

GIF supports only 256 colors and makes large files for animated content. Animated WebP, animated AVIF or a short MP4 or WebM video is usually much smaller and looks better. Most sites use muted, looping video for this purpose.

## 9: What is a responsive image?

A responsive image is an image that the browser can choose from several versions, based on screen size, pixel density and layout. This means a phone gets a small file and a large desktop screen gets a sharp, bigger one. You build it with the srcset and sizes attributes or with the picture element.

## 10: What does the srcset attribute do?

srcset gives the browser a list of image files and the width or density of each one. The browser picks the best candidate for the current screen. The src attribute is still needed as a fallback for browsers that do not understand srcset.

## 11: What does the sizes attribute do?

sizes tells the browser how wide the image will be on screen, often with media conditions such as "(max-width: 600px) 100vw, 50vw". The browser combines this with the device pixel ratio to pick a file from srcset before it lays out the page. Without sizes, a width descriptor image assumes the full viewport width.

## 12: What is the difference between the w and x descriptors in srcset?

The w descriptor gives the real width of each file in pixels, for example "photo-800.jpg 800w". It is used together with sizes. The x descriptor gives the pixel density, for example "photo-2x.jpg 2x", and is used when the image has a fixed display width.

## 13: What does the picture element do?

The picture element lets you give the browser several source elements and choose one by format or by media query. Each source can list a type, such as image/avif, and a srcset. The img element inside it is the fallback and is required.

## 14: Show a basic picture element with AVIF, WebP and a JPEG fallback.

```html
<picture>
  <source srcset="/images/hero.avif" type="image/avif" />
  <source srcset="/images/hero.webp" type="image/webp" />
  <img
    src="/images/hero.jpg"
    alt="A mountain lake at sunrise"
    width="1600"
    height="900"
  />
</picture>
```

The browser uses the first source it supports and ignores the rest. The img tag is always used to show the image and provides the alt text.

## 15: What is the loading attribute on img?

The loading attribute tells the browser when to fetch an image. loading="lazy" delays the request until the image is near the viewport. loading="eager" is the default, which means the browser fetches the image as part of normal loading.

## 16: Should you use loading="lazy" on the hero image at the top of the page?

No. The hero image is usually the Largest Contentful Paint element, so delaying it makes the page look slower. Keep the hero image eager and give it a high fetch priority. Use lazy loading for images below the fold.

## 17: Why should you set width and height on img elements?

Setting width and height lets the browser reserve the right amount of space before the image loads. This prevents layout shift, which is measured by Cumulative Layout Shift. You can still style the image with CSS, for example with max-width: 100% and height: auto.

## 18: What does the decoding attribute do?

decoding accepts "async", "sync" or "auto". Setting decoding="async" lets the browser decode the image off the main thread when it can, which can reduce jank while the page is busy. It does not change when the image is downloaded.

## 19: Why is alt text important for images?

Alt text describes the image for screen reader users and for people who cannot load the image. It is also used by search engines to understand the page. Decorative images should use an empty alt attribute, alt="", so screen readers skip them.

## 20: What does object-fit do?

object-fit controls how an image or video is resized inside its box. The value cover fills the box and crops the extra part. The value contain shows the whole image and leaves empty space. The value fill stretches the image, which usually distorts it.

## 21: What is the aspect-ratio CSS property used for with images?

aspect-ratio sets the width to height ratio of an element, such as aspect-ratio: 16 / 9. It lets you reserve space for an image or video before it loads, even when the image has no width and height attributes. It is useful for images that come from a CMS or user uploads.

## 22: What is a CDN?

A CDN, or content delivery network, is a set of servers spread across many locations. It keeps copies of your files close to users, so they load with less delay. Images and video are common things to serve from a CDN.

## 23: What is an image CDN?

An image CDN is a CDN that can also transform images on request. You put options such as width, format and quality in the URL, and the CDN resizes or converts the image, then caches the result. This means you do not have to create every variant yourself.

## 24: What does the Accept header have to do with image formats?

Browsers send an Accept header that lists the image types they support, such as image/avif and image/webp. A server or CDN can read this header and send AVIF, WebP or JPEG for the same URL. This is called content negotiation, and it is what the format=auto option in many CDNs does.

## 25: What is a poster image on a video element?

The poster attribute on a video element is an image shown before the video plays. It keeps the layout stable and gives users something to look at while the video loads. Use a small, optimized JPEG or WebP for the poster.

## 26: What does the preload attribute do on a video element?

preload tells the browser how much of the video to fetch before the user presses play. "none" fetches nothing, "metadata" fetches the duration and dimensions, and "auto" lets the browser decide. Use "none" or "metadata" for videos below the fold to save bandwidth.

## 27: What do autoplay, muted and playsinline do on video?

autoplay starts playback when the page loads. Most browsers only allow autoplay when the video is muted, so you usually add muted too. playsinline stops iOS Safari from opening the video in full screen when it plays inline.

## 28: What is Largest Contentful Paint (LCP)?

LCP is a Core Web Vitals metric that measures how long it takes for the largest visible image or text block in the viewport to render. Google considers an LCP of 2.5 seconds or less good, and more than 4 seconds poor. Images are often the LCP element, so image loading has a direct effect on it.

## 29: Which elements can count as an LCP candidate?

Common LCP candidates are img elements, image elements inside SVG, video elements (using the poster image), and block elements with a background-image URL. Text blocks also count. The browser picks the largest one that is visible in the viewport during the page load.

## 30: What is Cumulative Layout Shift (CLS)?

CLS measures how much visible content moves unexpectedly during the page load. Images that load without reserved space are a common cause, because the text below them jumps when the image appears. A good CLS score is 0.1 or less.

## 31: What is lazy loading?

Lazy loading means delaying the download of a resource until it is needed, usually when it is about to enter the viewport. For images, it reduces the work the browser does at page load and saves bandwidth for users who never scroll down. The native way is the loading="lazy" attribute.

## 32: Does loading="lazy" work on iframes too?

Yes. Browsers that support native lazy loading also support loading="lazy" on iframe elements. This is useful for embedded videos from third-party sites, which can be heavy to load.

## 33: What is a low quality image placeholder (LQIP)?

An LQIP is a tiny, blurred version of an image shown while the full image loads. It is often a few hundred bytes, usually inlined as a data URL. It improves the perceived speed of the page, although the final image still has to download.

## 34: What is a device pixel ratio?

The device pixel ratio, or DPR, is the number of physical screen pixels for each CSS pixel. A phone with a DPR of 3 has three device pixels in each CSS pixel. High DPR screens need bigger image files to look sharp, which is why srcset often includes 2x or larger versions.

## 35: What does this CSS do for responsive images?

```css
img {
  max-width: 100%;
  height: auto;
}
```

The image never gets wider than its container, and its height scales with its width so it keeps its shape. This is a common base style for content images. It works best together with width and height attributes on the img element.

## 36: What is the difference between resizing an image in CSS and resizing the file?

CSS resizing changes how large the image is drawn, but the browser still downloads the full file. Resizing the file on the server or at build time makes the download smaller. Always resize the file to the largest size it is shown at, then add smaller variants for smaller screens.

## 37: What is progressive JPEG?

A progressive JPEG stores the image in several passes, so a blurry full image appears first and gets sharper as more data loads. A baseline JPEG draws from top to bottom. Progressive JPEG can feel faster on slow networks, although the total file size is about the same.

## 38: What is the quality setting in image encoders?

Most encoders have a quality setting, often from 0 to 100. Higher values keep more detail and make bigger files. Quality around 75 to 80 is a common starting point for JPEG and WebP photos, but you should compare the output by eye for each project.

## 39: What is image metadata and why should you remove it?

Image metadata, such as EXIF data, can include the camera model, the date, edit history and sometimes the GPS location. It adds bytes and can leak private information. Most image libraries strip metadata by default, and you can check the result with a tool such as exiftool.

## 40: What are CSS sprites and are they still useful?

A CSS sprite puts many small icons in one image and shows parts of it with background-position. It saved HTTP requests in the HTTP/1.1 era. With HTTP/2 and HTTP/3, the cost of many small requests is lower, so SVG icons or an icon system are usually a better choice now.

## 41: What is the difference between an icon font and SVG icons?

An icon font uses glyphs from a font file, so icons can be styled with CSS like text. SVG icons are separate vector images that can be inlined or loaded as files. SVG is usually better now because it does not load a whole font, supports multiple colors and is accessible when labeled correctly.

## 42: What is the difference between MP4 and WebM?

MP4 is a container that usually holds H.264 video and AAC audio. It has the widest support. WebM is a container designed for web use and usually holds VP9 or AV1 video with Opus audio. WebM files are often smaller at the same quality, so many sites offer WebM with an MP4 fallback.

## 43: Why does HTTP compression like gzip not help with JPEG and PNG?

JPEG, WebP, AVIF and PNG are already compressed, so gzip or Brotli cannot shrink them much more. Text formats such as SVG, HTML, CSS and JavaScript do benefit from Brotli or gzip. This is why you should compress SVG files on the server but not expect gains from it on photos.

## 44: What is the difference between the pixel size of an image and its file size?

The pixel size, such as 1600 by 900, is how many pixels the image has. The file size is how many bytes it takes to store. A large pixel size can still produce a small file if it is compressed well, and a small pixel size can have a large file if it is saved at a high quality or without compression.

## 45: Why should you cache images for a long time?

Images rarely change once they are published, so the browser and CDN can keep them for a long time. Set a long max-age in the Cache-Control header, for example max-age=31536000, combined with a hashed file name. When the image changes, the file name changes, so users always get the new version.

## 46: What is content hashing in file names?

Content hashing adds a hash of the file contents to its name, for example hero.4f9c2a.avif. When the content changes, the hash changes, and the new URL is requested. This allows long cache lifetimes without the risk of serving old files.

## 47: What is a responsive image breakpoint?

A breakpoint is a screen width at which the layout changes, such as 640px, 960px or 1280px. Image sizes are often chosen around these breakpoints. Choosing a small set of widths, instead of one for each pixel, keeps the build and cache size under control.

## 48: What is the difference between a PNG and a JPEG for a screenshot?

Screenshots have sharp edges, text and flat colors, so PNG usually looks better and can be a good choice. JPEG can create blurry artifacts around text. For a screenshot with a lot of photo-like content, WebP or AVIF in lossy mode can be a good compromise.

## 49: What is an image sprite used for in modern web development?

Modern sprites are rare, but icon sprites are still used in SVG form. An SVG sprite file holds many symbol elements, and each icon is referenced with a use element. This keeps one cached file for many icons without the old pixel-based approach.

## 50: Why is it important to check images on real devices?

Emulators and desktop browsers can hide problems such as slow decoding, wrong crops on small screens or the wrong size file being chosen. Testing on a real phone with a slow network shows what users actually download. Tools such as Chrome DevTools network throttling help, but they do not replace real devices.

# Moderate Questions (51-100)

## 51: What does fetchpriority do and when should you use it?

The fetchpriority attribute gives the browser a hint about how important a resource is. Set fetchpriority="high" on the LCP image so it gets fetched sooner. Set fetchpriority="low" on images that are visible but not important, such as thumbnails in a carousel that is not in view. The browser may still change the priority based on its own rules.

## 52: How do you preload the LCP image in HTML?

Add a link element with rel="preload", as="image", and the same URL the img will use. When the image has responsive variants, add imagesrcset and imagesizes so the preload picks the same file that the img would pick. This lets the browser start the download before it finds the img in the body.

```html
<link
  rel="preload"
  as="image"
  type="image/avif"
  href="/images/hero-960.avif"
  imagesrcset="/images/hero-480.avif 480w, /images/hero-960.avif 960w"
  imagesizes="100vw"
  fetchpriority="high"
/>
```

## 53: How do you generate several image sizes at build time with sharp?

sharp is a Node.js library that uses libvips for fast image processing. You can loop over a list of widths and write one file per width. The withoutEnlargement option stops sharp from making a small source image bigger than it is.

```js
import sharp from "sharp";

const widths = [480, 960, 1600];

for (const width of widths) {
  await sharp("src/images/hero.jpg")
    .rotate()
    .resize({ width, withoutEnlargement: true })
    .jpeg({ quality: 80, mozjpeg: true })
    .toFile(`dist/images/hero-${width}.jpg`);
}
```

## 54: How do you write AVIF and WebP files with sharp?

sharp has format methods such as avif(), webp() and jpeg(), each with its own quality options. AVIF is slower to encode than WebP, so use a lower effort value for faster builds and a higher one for the smallest files.

```js
import sharp from "sharp";

const input = sharp("src/images/hero.jpg")
  .rotate()
  .resize({ width: 960, withoutEnlargement: true });

await Promise.all([
  input
    .clone()
    .avif({ quality: 50, effort: 4 })
    .toFile("dist/images/hero-960.avif"),
  input.clone().webp({ quality: 75 }).toFile("dist/images/hero-960.webp"),
]);
```

The clone method lets you reuse the same pipeline for each output without decoding the image again.

## 55: How do you pick the sizes value for a responsive layout?

sizes should describe how wide the image is drawn at each breakpoint, not how wide the source file is. For example, a card that takes the full width on phones and half the width on tablets and up might use "(max-width: 700px) 100vw, (max-width: 1100px) 50vw, 550px". If the value is too large, the browser downloads bigger files than needed. If it is too small, the image looks blurry.

## 56: How does the browser choose a file from srcset?

The browser first works out the slot width from sizes, in CSS pixels. It multiplies this by the device pixel ratio to get the needed pixel width. Then it picks the smallest candidate that is at least that wide. The browser can also change the choice based on network speed and cache state.

## 57: How do the priority, sizes and fill props work in the Next.js Image component?

The Image component from next/image generates a srcset, serves modern formats and lazy loads by default. priority turns off lazy loading and preloads the image, so you should use it on the hero image. sizes tells Next.js how wide the image is on screen. fill makes the image take the size of its parent, which needs a positioned parent and a sizes value.

```jsx
import Image from "next/image";

export function Hero() {
  return (
    <div style={{ position: "relative", height: "60vh" }}>
      <Image
        src="/images/hero.jpg"
        alt="A mountain lake at sunrise"
        fill
        priority
        sizes="100vw"
        style={{ objectFit: "cover" }}
      />
    </div>
  );
}
```

## 58: How do you give the LCP image a high fetch priority in React?

React accepts the fetchPriority prop on img elements and passes it to the DOM. Set it to "high" on the hero image and leave the other images without it. You should also keep loading eager, which is the default.

```jsx
export function Hero({ src, alt }) {
  return (
    <img
      src={src}
      alt={alt}
      width={1600}
      height={900}
      fetchPriority="high"
      decoding="async"
    />
  );
}
```

## 59: How do you lazy load images with IntersectionObserver?

Use IntersectionObserver when you need custom behavior, or when you support browsers that do not handle loading="lazy". Store the real URL in a data attribute, then copy it to src when the image gets close to the viewport. Stop watching the image once it has loaded its source.

```js
const observer = new IntersectionObserver(
  (entries, obs) => {
    for (const entry of entries) {
      if (!entry.isIntersecting) continue;
      const img = entry.target;
      img.src = img.dataset.src;
      obs.unobserve(img);
    }
  },
  { rootMargin: "200px" },
);

document
  .querySelectorAll("img[data-src]")
  .forEach((img) => observer.observe(img));
```

## 60: Why should you not lazy load images above the fold?

Above-the-fold images are visible as soon as the page renders, so lazy loading does not save anything for them. It adds a delay before the image starts loading, and the browser can give those images a lower priority. This often makes the LCP later.

## 61: What is the device pixel ratio's effect on image choice?

On a 2x or 3x screen, the browser needs twice or three times as many pixels for the same CSS size. If you only provide a 1x image, it looks blurry. If you give a 3x image to a 1x screen, you waste bandwidth. The srcset candidates should cover the common pixel densities for each size.

## 62: How do you optimize images for Retina screens without wasting bandwidth?

Generate versions at 1x, 2x and maybe 3x for the sizes that matter, then let srcset choose. Use a moderate quality for large images, because compression artifacts are harder to see on dense screens. Avoid sending the largest version to every device, since that adds extra bytes to every page view.

## 63: How do image CDN URL options work?

Many image CDNs accept options in the URL, for example width, height, format and quality. Cloudflare Image Resizing, for example, uses a path such as /cdn-cgi/image/width=800,format=auto,quality=75/images/hero.jpg. Other services use query strings, but the idea is the same: the CDN generates and caches each variant the first time it is requested.

## 64: What does format=auto do on an image CDN?

With format=auto, the CDN checks the Accept header of the request and returns the best format the browser supports, such as AVIF, WebP or JPEG. The URL stays the same for all browsers. This is simpler than writing a picture element with several sources, although the picture element gives you more control.

## 65: Why does the Vary header matter when you serve different formats from the same URL?

If the response changes based on the Accept header, the server must send a Vary: Accept header. Without it, a cache could store the AVIF response and send it to a browser that only supports JPEG. Most CDNs add this automatically when they do format negotiation, but you should check it.

## 66: How should you set Cache-Control for hashed images?

Use a long max-age and the immutable directive for files with a content hash in the name, for example Cache-Control: public, max-age=31536000, immutable. The file never changes at that URL, so the browser does not need to check again. For images that keep the same name, use a shorter max-age and revalidate with an ETag.

## 67: How do you add a video with several formats and a poster?

List the sources from the most efficient format to the most compatible one. The browser plays the first one it supports. Add a poster image and set preload to a value that matches how much you want to download before the user presses play.

```html
<video
  controls
  preload="metadata"
  poster="/video/intro-poster.webp"
  width="1280"
  height="720"
>
  <source src="/video/intro.webm" type="video/webm" />
  <source src="/video/intro.mp4" type="video/mp4" />
  Your browser cannot play this video.
</video>
```

## 68: What is adaptive bitrate streaming?

Adaptive bitrate streaming splits a video into short segments, each encoded at several qualities. The player measures the network speed and switches to a higher or lower quality as it goes. HLS and MPEG-DASH are the two common formats.

## 69: How do you play an HLS stream in a browser?

Safari can play HLS natively, so the code uses the video element directly when canPlayType says it is supported. Other browsers need a library such as hls.js, which uses Media Source Extensions to feed the segments to the video element.

```js
import Hls from "hls.js";

const video = document.querySelector("video");
const src = "/video/intro/index.m3u8";

if (video.canPlayType("application/vnd.apple.mpegurl")) {
  video.src = src;
} else if (Hls.isSupported()) {
  const hls = new Hls();
  hls.loadSource(src);
  hls.attachMedia(video);
}
```

## 70: Why do videos need HTTP range requests?

A video player often asks for a part of the file, for example to seek to the middle. It uses the Range header, and the server replies with 206 Partial Content. Without range support, the player must download the whole file before it can seek, which is slow for large videos.

## 71: What does moving the MP4 metadata to the start of the file do?

The moov atom holds the metadata the player needs to start playback. If it is at the end of the file, the player must download the whole file before it can play. Running ffmpeg with -movflags +faststart moves it to the start, so the video can begin playing earlier.

## 72: How do you lazy load a video?

Use preload="none" or preload="metadata" so the browser does not fetch the video data early. Show the poster image until the user presses play, or start the video when it enters the viewport using an IntersectionObserver. Avoid autoplaying large videos below the fold.

## 73: How do you measure LCP in the browser?

The Largest Contentful Paint API is exposed through PerformanceObserver. The last entry in the buffer is the current LCP candidate, and the value changes until the user interacts with the page. Log or send the value once the page is hidden, because the final value is only known then.

```js
const observer = new PerformanceObserver((list) => {
  const entries = list.getEntries();
  const last = entries[entries.length - 1];
  console.log(
    "LCP (ms):",
    Math.round(last.startTime),
    "element:",
    last.element,
  );
});

observer.observe({ type: "largest-contentful-paint", buffered: true });
```

## 74: How do you collect Core Web Vitals with the web-vitals library?

The web-vitals library is a small package that reports Core Web Vitals using the same rules as Chrome. Call onLCP, onCLS and onINP with a function that sends the metric to your analytics. The library handles the timing details, such as waiting until the page is hidden.

```js
import { onLCP, onCLS, onINP } from "web-vitals";

function sendToAnalytics(metric) {
  navigator.sendBeacon(
    "/analytics",
    JSON.stringify({ name: metric.name, value: metric.value }),
  );
}

onLCP(sendToAnalytics);
onCLS(sendToAnalytics);
onINP(sendToAnalytics);
```

## 75: What is the Network Information API used for with images?

navigator.connection gives an estimate of the connection type, such as effectiveType, and a saveData flag when the user has turned on data saving. You can use it to send smaller images or skip autoplay video on slow connections. Support is limited, so Safari and Firefox do not provide it, and you should treat it as an optional enhancement.

## 76: What is the Save-Data request header?

Save-Data is a request header that browsers send when the user asks for lower data use. A server or CDN can read it and send lower quality images or smaller video. It is a hint, so the server should still work well when the header is missing.

## 77: How do you prevent layout shift when images come from a CMS with unknown sizes?

Store the width and height of each image in the CMS, or read them when the image is uploaded. Put them on the img element, so the browser reserves space. If you do not know the size, set an aspect-ratio on a wrapper that matches the common ratio for the content type.

## 78: How do you reduce image size on the client before uploading it?

A browser can read a file with createImageBitmap, draw it on an OffscreenCanvas at a smaller size, then export it with convertToBlob. This saves upload time and server work. Keep the output format and quality in mind, because the server still has to store the file.

```js
async function resizeToBlob(file, maxWidth) {
  const bitmap = await createImageBitmap(file, {
    imageOrientation: "from-image",
  });
  const scale = Math.min(1, maxWidth / bitmap.width);
  const canvas = new OffscreenCanvas(
    Math.round(bitmap.width * scale),
    Math.round(bitmap.height * scale),
  );

  canvas.getContext("2d").drawImage(bitmap, 0, 0, canvas.width, canvas.height);
  bitmap.close();

  return canvas.convertToBlob({ type: "image/webp", quality: 0.8 });
}
```

## 79: How do you optimize SVG files?

SVGO is a Node.js tool that removes editor metadata, comments and unused attributes from SVG files. Run it at build time, not in the browser. Check the result visually, because some optimizations can change how the icon looks in edge cases.

```js
import { optimize } from "svgo";
import { readFile, writeFile } from "node:fs/promises";

const input = await readFile("src/icons/logo.svg", "utf8");
const { data } = optimize(input, { multipass: true });

await writeFile("dist/icons/logo.svg", data);
```

## 80: How do you use the image-set function in CSS?

image-set lets the browser pick a background image based on the device pixel ratio. Each option gives a URL and a resolution such as 1x or 2x. You can also add a type value for format, so the browser skips formats it does not support.

```css
.logo {
  background-image: image-set(
    url("/images/logo.png") 1x,
    url("/images/logo@2x.png") 2x
  );
}
```

## 81: How do you lazy load a background image?

CSS background images are not lazy loaded by the browser in the same way as img elements. A common approach is to set the background only when the element enters the viewport, by adding a class with an IntersectionObserver. Another option is to use an img element with object-fit, since it supports loading="lazy".

## 82: What is the difference between art direction and resolution switching?

Resolution switching picks a different file for the same image based on pixel density or width, so the image looks the same but is sharper or smaller. Art direction shows a different crop or image for different screen sizes, for example a wide banner on desktop and a tall crop on phones. The picture element with a media attribute on the source handles art direction.

## 83: How do you use the media attribute on picture sources?

Each source element in a picture can have a media query. The browser uses the first source whose media query matches and whose type it supports. This lets you show a different crop for each screen size.

```html
<picture>
  <source
    media="(min-width: 900px)"
    srcset="/images/banner-wide.avif"
    type="image/avif"
  />
  <source srcset="/images/banner-square.avif" type="image/avif" />
  <img
    src="/images/banner-square.jpg"
    alt="Team photo"
    width="800"
    height="800"
  />
</picture>
```

## 84: When should you use AVIF and when should you use WebP?

AVIF usually produces smaller files, but it is slower to encode and can be slower to decode on older devices. WebP encodes fast, works well on almost all devices and is a good default. Many teams generate both, with AVIF first in the picture element and WebP as a fallback.

## 85: How does transparency work across image formats?

PNG, WebP, AVIF and SVG support transparency. JPEG does not. If you convert a transparent PNG to JPEG, the transparent areas become a solid color, usually black or white. Check transparent images after conversion, because a background color mismatch is a common mistake.

## 86: How does sharp handle EXIF orientation?

Many phone photos store the rotation in EXIF data instead of rotating the pixels. Calling rotate() with no arguments in sharp reads the orientation and applies it to the pixels. Without it, the image can appear sideways in some browsers after the metadata is stripped.

## 87: Why should you strip metadata from images you publish?

Metadata can include GPS coordinates, camera serial numbers and edit history. It adds bytes to every download. sharp removes metadata by default, and you need to call withMetadata() to keep it. Check the output with a tool if you need to be sure.

## 88: How do you check the image file size and dimensions in a Node.js build?

sharp exposes metadata() to read the width, height and format of an input file. You can also read the size of the output with the stat function from node:fs/promises. Logging these values in the build helps you catch images that grew after a change.

```js
import sharp from "sharp";
import { stat } from "node:fs/promises";

const meta = await sharp("src/images/hero.jpg").metadata();
const { size } = await stat("dist/images/hero-960.avif");

console.log(meta.width, meta.height, meta.format, size);
```

## 89: How do you cache generated image variants on the server?

Generate each variant once and store it with a name that includes the source hash, width, format and quality. On a later request, check if the file exists before running the transform again. This keeps request time low and avoids repeating expensive AVIF encodes.

## 90: What is an image transform endpoint and what risk does it have?

An image transform endpoint takes a source image and options from the URL, then returns a resized image. If it accepts any width, an attacker can request many unique sizes and fill your cache or use up CPU. Allow a fixed list of widths and formats, and reject everything else.

## 91: How do you handle a hero video that autoplays in the background on mobile?

Use a short, muted, looping video with playsinline and a poster image. Keep the file small with a low bitrate and a limited resolution. On slow connections or with Save-Data enabled, show the poster instead, since autoplay wastes data and battery.

## 92: How do you make a responsive video keep its shape?

Set width and height on the video, or use an aspect-ratio CSS property on a wrapper. Use max-width: 100% and height: auto so the video scales with its container. This prevents layout shift while the video loads.

## 93: What are common mistakes with srcset and sizes?

Common mistakes include leaving out sizes when using w descriptors, setting sizes that do not match the real layout and mixing w and x descriptors in one attribute. Another mistake is listing widths that are too close together, which adds build work without a real gain. Check the network panel to see which file is downloaded at each viewport.

## 94: How do you test that the browser picks the right image?

Open DevTools, go to the Network panel and filter by Img. Change the viewport and device pixel ratio, then reload and check the file names and sizes. You can also use the currentSrc property on an img element in the console to see which candidate the browser chose.

## 95: What does Lighthouse check for images?

Lighthouse reports several image audits, including serving images in modern formats, properly sizing images, using efficient image encodings and lazy loading offscreen images. These audits compare the download size with the displayed size. Use them as a checklist, not a final score, because a high score does not guarantee good real user performance.

## 96: When should you use SVG instead of PNG for a logo?

Use SVG for logos that need to look sharp at any size, change color with CSS or be small. PNG is a good fallback when the logo has effects that are hard to express in SVG, such as complex filters. SVG logos are often smaller than PNG logos, but a very complex SVG can be bigger.

## 97: How do you safely serve SVG files uploaded by users?

SVG can contain script elements and event handlers, so it can run code when opened directly. Serve user uploads from a separate domain, sanitize the file with a library such as DOMPurify configured for SVG, or convert it to a raster image. Loading the SVG through an img tag stops scripts from running in most cases, but you should not rely on that alone.

## 98: What is the best way to serve email images?

Many email clients have limited support for modern formats and CSS. Use JPEG or PNG for images in email, set explicit width and height attributes and keep the file small. Host the images on a reliable CDN and avoid background images in CSS.

## 99: How should you handle images in a list with infinite scroll?

Reserve the space for each item before its image loads. Use the known width and height or an aspect-ratio. Lazy load images that are off screen and keep the list items in the DOM only as long as you need them, which reduces memory use.

## 100: How do you decide which image formats to generate in a build pipeline?

Start from the formats your users' browsers support and the cost of generating each one. A common setup is AVIF and WebP for photos, PNG or JPEG as the fallback, and SVG for icons. Measure the total size and the build time before you add more formats, since each one multiplies the number of files on the CDN.

# Advanced Questions (101-150)

## 101: How does the preload scanner affect image loading?

The preload scanner is a part of the browser that reads the HTML ahead of the parser and starts downloads for images, scripts and styles early. It can find img elements in the markup before the parser builds the DOM. Images added by JavaScript or hidden behind lazy loading are not seen by the scanner, so they start later.

## 102: Which elements does the browser consider for LCP and when does it stop?

The browser records candidates such as img, svg image, video poster and block-level background images, and it keeps the largest one that is visible in the viewport. It stops updating the LCP after the first user input, such as a click, a key press or a scroll. Elements that are later removed from the page can still count if they were already the candidate, which is why the final value can differ from what users see at the end.

## 103: Why can a lazy loaded image hurt LCP?

If the LCP image is marked lazy, the browser may wait for layout before it starts the request, because it does not know the image is in the viewport until layout happens. Adding loading="lazy" to the hero image adds this delay. Remove lazy loading from it and set fetchpriority="high", so the request starts with the rest of the HTML.

## 104: How would you design an image pipeline for a large site?

A common design stores original files in object storage, runs an image transform service on demand and caches each variant at a CDN edge. Uploads trigger a job that creates a few standard sizes and checks the metadata. The HTML uses a single helper that builds srcset URLs, so changing the pipeline does not require editing every page.

## 105: What are the trade-offs between on-demand transforms and pre-generated variants?

Pre-generated variants are fast to serve and predictable, but they use more storage and need a build or upload step for every new size. On-demand transforms save storage and support any size, but the first request for each variant is slower and needs CPU capacity. Many teams pre-generate common sizes and use on-demand transforms for rare ones.

## 106: How do query strings affect CDN caching for images?

Most CDNs use the full URL, including query strings, as the cache key. Each combination of width, format and quality is its own cache entry. Too many options create many cache entries and lower the hit rate, while missing options can cause the wrong variant to be served. Normalize the parameters and sort them in one place.

## 107: How do you protect an image transform endpoint from abuse?

Limit the allowed widths, heights and formats to a fixed set. Sign the URLs with an HMAC so that only URLs created by your app are accepted. Set limits on input size and pixel count, and rate limit by client when you can.

## 108: How do you choose how many widths to put in srcset?

More widths give a closer fit for each screen, but they add build time, storage and more cache entries. Pick widths that are about 1.5x to 2x apart for most content, then check how much bandwidth the average visitor saves. Stop adding widths when the savings are too small for the extra work.

## 109: What does the quality setting actually control?

Quality controls how many bits the encoder spends on details, but the same number means different things in different encoders. A value of 75 in one encoder can look like 80 in another. Compare the output with metrics such as SSIM or Butteraugli, and check the result on real photos, because test images can mislead you.

## 110: What is chroma subsampling and why does it matter?

Chroma subsampling stores color information at a lower resolution than brightness. Most lossy encoders use 4:2:0 by default, which saves bytes with little visible loss in photos. For images with fine colored text or red lines on a white background, 4:4:4 can look better and is worth testing.

## 111: Why is AVIF encoding slow and how can you control it?

AVIF uses the AV1 encoder, which searches many more options than JPEG or WebP to find smaller files. The effort setting trades encoding time for file size. In sharp, the avif() method accepts an effort value from 0 to 9, and lower values encode faster with slightly bigger output.

## 112: How do color profiles affect web images?

Images can carry an ICC profile that describes their color space, such as Display P3. Browsers that do not handle the profile may show the colors wrong. Convert images to sRGB during the build with sharp's toColourspace method, unless you have a specific reason to keep a wide gamut.

## 113: How does image decoding affect page performance?

A browser must decode a compressed image into a bitmap before it can draw it. Large images take time on the main thread, which can cause jank. The decoding attribute and the img.decode() method let you control when this happens, so the page stays responsive while images are prepared.

```js
const img = new Image();
img.src = "/images/gallery-1.avif";

await img.decode();
document.querySelector("#gallery").append(img);
```

## 114: How much memory does a decoded image use?

A decoded image uses about width times height times four bytes in RGBA format. A 50 megapixel photo needs about 200 MB of memory once decoded, even if the file is only a few megabytes. This is why very large images can crash mobile browsers, and why you should downscale before the browser sees them.

## 115: How does HTTP/2 or HTTP/3 change the way you optimize many images?

Multiplexing lets many requests share one connection, so the cost of many small files is lower than it was with HTTP/1.1. You still gain from fewer, smaller files, because each request has header cost and the browser has to process each response. Priority matters more than the count, so the LCP image and critical resources should get attention first.

## 116: What are early hints and how do they help images?

103 Early Hints is an informational HTTP response that lets the server send Link headers with preload hints before the final response is ready. For a page with a known hero image, the server can tell the browser to start loading that image while it generates the HTML. This can reduce LCP on pages that take time to render on the server.

## 117: How should a service worker cache images?

Use a cache-first strategy for hashed static images, since they never change. For images that may change, use stale-while-revalidate so the user gets the cached copy quickly while a fresh copy is fetched. Set a limit on the cache size and remove old entries, because images can fill the storage quota fast.

## 118: How do frameworks produce responsive images without client JavaScript?

Server-rendered frameworks build the srcset and sizes attributes during rendering, so the HTML already has the right candidates. The browser then chooses the file without running JavaScript. This matters for SEO, for slow devices and for users who block scripts.

## 119: What is a bitrate ladder for video?

A bitrate ladder is a set of encoded versions of a video at different resolutions and bitrates, such as 360p, 720p and 1080p. Each rung has a target bitrate that matches a network speed. Adaptive streaming players choose a rung for each segment based on the measured bandwidth.

## 120: Why does keyframe interval matter for adaptive streaming?

The player can only switch quality at a keyframe, which is a frame that does not depend on earlier frames. A long keyframe interval means the player waits longer before it can switch. Common settings use a keyframe every two seconds, so the segments and switches line up.

## 121: How do codecs affect video playback on different devices?

H.264 has the widest hardware support. VP9 and AV1 often give smaller files, but older phones and TVs may decode them in software, which uses more battery. Choose the codec based on your audience, and use the codecs parameter in the type attribute so the browser can skip what it cannot play.

## 122: What is Media Source Extensions and when do you need it?

Media Source Extensions, or MSE, lets JavaScript add video and audio data to a media element as it arrives. Streaming libraries such as hls.js and dash.js use MSE to play segmented formats in browsers that do not support them natively. You need it when you build custom streaming or adaptive playback.

## 123: What is the difference between HLS and DASH?

HLS was created by Apple and is native on Safari and iOS. MPEG-DASH is an open standard and is common on Android and in other browsers through a library. Both use segmented files and manifests. Many services now package the same content in both formats with CMAF segments.

## 124: How do you reduce video startup time for a streamed video?

Use short segments and a low-bitrate first rendition, so the first frames arrive quickly. Preload only the manifest and the first segment, and start playback at a lower quality. Use a CDN close to users, and keep the first keyframe small.

## 125: What is low latency streaming?

Low latency streaming reduces the delay between a live event and what viewers see. LL-HLS and low latency DASH use partial segments, so the player can request data before a full segment is finished. This needs a CDN and an encoder that support these features, and it costs more to run.

## 126: How do Core Web Vitals affect search rankings?

Google uses Core Web Vitals as a ranking signal as part of its page experience signals. A slow LCP, a large CLS or a slow INP can lower a page's position, though relevance still matters most. Image optimization is often the fastest way to improve LCP on content-heavy pages.

## 127: What SEO issues can come from lazy loading?

Crawlers may not scroll the page, so images that depend on scroll-triggered code may never be fetched. Native loading="lazy" keeps the src in the HTML, so crawlers still see the image URL. Avoid lazy loading that only sets src after a user event, and keep important images in the HTML.

## 128: How does an image sitemap help?

An image sitemap lists image URLs with optional captions and titles. It helps search engines find images that are loaded by JavaScript or are not linked from the page's main content. Use it along with good alt text, descriptive file names and stable URLs.

## 129: How do you keep URLs stable when you change image formats?

Keep the image path or ID the same, and change only the extension or the transform options. Use the same canonical URL for the image in your sitemap and HTML. If you must move files, set up redirects, so that old links and cached search results still work.

## 130: A page's LCP is a 4 MB JPEG hero image. How would you fix it?

First, confirm that the hero is the LCP element and check the network timing. Then resize the source to the largest display size, convert it to AVIF and WebP, and generate a srcset with a few widths. Add a preload with fetchpriority="high", set explicit dimensions and remove lazy loading from it. Finally, check the LCP in field data, not only in a lab test.

## 131: Lighthouse says to serve images in next-gen formats. What do you do?

Generate AVIF and WebP versions at build time, or enable format negotiation on the CDN. Update the HTML to use a picture element or the CDN format option. Check that the fallback still works in older browsers and that the file names are cache-safe.

## 132: How would you design an image upload feature for user content?

Accept uploads through a signed URL that goes straight to object storage. Run a background job that checks the file type by its content, not the extension, removes metadata, generates the variants and stores the sizes. Show a placeholder until the processing is done, and reject files that are too large in pixels or bytes.

## 133: How do you handle a background video hero on a slow connection?

Detect slow connections with navigator.connection or Save-Data, and show the poster image instead of the video. On fast connections, load a low-bitrate version with preload set to metadata. Test the layout with the poster, because the video may not load at all for some users.

## 134: How would you reduce a rising image CDN bill?

Look at the cache hit rate first, because misses are expensive. Lower the number of variants by picking fewer widths and fixed quality settings. Use stronger compression for large images, remove unused files and consider pre-generated variants for popular images.

## 135: What security risks come with image processing libraries?

Image parsers have had serious bugs, such as the ImageTragick issues in ImageMagick. A crafted file can cause memory use or code execution. Keep libraries updated, run conversion in a sandboxed process or container, and set limits on input size and pixel count.

```js
import sharp from "sharp";

const image = sharp(uploadPath, { limitInputPixels: 40_000_000 });
await image.rotate().webp({ quality: 75 }).toFile(outputPath);
```

## 136: What is a decompression bomb and how do you defend against it?

A decompression bomb is a small file that expands into a huge image when decoded. For example, a file of a few kilobytes can claim a size of many gigapixels. Check the width and height from the metadata before decoding, and enforce a limit on total pixels. sharp's limitInputPixels option does this.

## 137: How do you use Content-Type and nosniff with user-uploaded images?

Serve each image with the correct Content-Type, such as image/jpeg or image/avif. Add X-Content-Type-Options: nosniff, so the browser does not guess a different type from the content. Without this, a file uploaded as an image could be treated as HTML or script in some cases.

## 138: How do you prevent private data leaks from uploaded photos?

Remove EXIF metadata, including GPS data, during processing. Use a random file name rather than the original name. Keep the originals private, and serve only the processed copies, with access controls if the photos are not public.

## 139: How do you choose between edge transforms and origin transforms?

Edge transforms run close to users, which lowers latency for cached and uncached requests. Origin transforms give you more control over libraries and CPU use, but they add distance and load to the origin. Edge platforms have limits on CPU time and memory, so heavy AVIF encoding is often better on the origin or during the build.

## 140: Why can an image be fully downloaded but the LCP still be late?

LCP measures when the element is painted, not when the bytes arrive. The browser may need to decode the image, wait for CSS, run JavaScript or wait for a font before it paints. Large decoded images and render-blocking resources can add delay after the download finishes.

## 141: How do you use real user data to find image problems?

Collect LCP, CLS and INP from real visitors with the web-vitals library or a RUM tool. Use the attribution build, which reports the LCP element and its URL, so you can see which images cause the most delay. Compare the results by device, country and connection type.

```js
import { onLCP } from "web-vitals/attribution";

onLCP((metric) => {
  const { url, element } = metric.attribution;
  navigator.sendBeacon(
    "/vitals",
    JSON.stringify({ value: metric.value, url, element }),
  );
});
```

## 142: What are the trade-offs of JavaScript-based lazy loading compared with native lazy loading?

Native lazy loading is simple, fast and does not need extra code. JavaScript lazy loading gives more control, such as loading images before they enter the viewport by a custom distance or handling background images. The downside is more code to maintain and the risk that images never load if the script fails.

## 143: How should a team choose between serving AVIF only and serving fallbacks?

Serving AVIF only can be simpler and smaller, but it can break for browsers that do not support it, and that group is small but real. Keeping WebP and JPEG as fallbacks adds storage and build time. Use analytics to see the share of unsupported browsers before you drop a fallback.

## 144: How do animated formats compare with video?

Animated GIF is the largest and lowest quality. Animated WebP and AVIF are smaller but still larger than video for long clips. MP4 or WebM with muted autoplay is usually the smallest and most flexible for longer animations. Use animated images only for short, simple animations where a video element is not an option.

## 145: When is lossless WebP better than PNG?

Lossless WebP is usually smaller than PNG for the same pixels, and it supports transparency. It is a good choice when you need an exact copy but want a smaller file. Check the decode support for your audience and the tools in your build, because some older systems may not handle WebP.

## 146: What happens to images in a long list that is virtualized?

Virtualization renders only the visible items, so the browser decodes fewer images at a time. Images that leave the DOM can be released from memory, which lowers memory use on mobile. Make sure each image has a reserved size, so the scroll position does not jump when items are added or removed.

## 147: How do image decode and paint costs interact with scrolling?

Large images that are decoded during a scroll can cause dropped frames. Downscale images to the displayed size, use decoding="async", and avoid animating large images with CSS transforms, since this can force new decodes in some browsers. Measure frame times with the Performance panel while scrolling.

## 148: Why should you avoid large images inside a CSS transform animation?

When an image is transformed, the browser may need to rasterize it again on each frame. A large image makes this expensive. Scale a smaller image or use a composited layer, and check that will-change is not applied to too many elements, since each layer uses memory.

## 149: How would you explain the impact of image optimization to a product manager?

Explain that images usually make up most of the bytes on a page, and that smaller images load faster and use less mobile data. Connect the work to LCP and conversion, since slower pages lose visitors. Show the before and after numbers from real user data, and state the cost of the change, such as build time or CDN spend.

## 150: How would you build a reusable responsive image component in React?

A good component takes the source path, the width and height, the sizes string and a priority flag. It builds a srcset from a list of widths and a CDN URL template, sets loading and fetchPriority from the priority flag and always sets width and height, so layout shift stays low. The example below uses a placeholder CDN domain.

```jsx
const WIDTHS = [480, 768, 1024, 1600];

function cdnUrl(path, width) {
  return `https://images.example.com/cdn-cgi/image/width=${width},format=auto,quality=75/${path}`;
}

export function ResponsiveImage({
  path,
  alt,
  sizes,
  width,
  height,
  priority = false,
}) {
  const srcSet = WIDTHS.map((w) => `${cdnUrl(path, w)} ${w}w`).join(", ");

  return (
    <img
      src={cdnUrl(path, width)}
      srcSet={srcSet}
      sizes={sizes}
      alt={alt}
      width={width}
      height={height}
      loading={priority ? "eager" : "lazy"}
      fetchPriority={priority ? "high" : "auto"}
      decoding="async"
    />
  );
}
```
