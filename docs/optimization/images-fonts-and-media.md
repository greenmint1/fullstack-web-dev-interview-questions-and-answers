# Images, Fonts and Media Optimization Interview Questions and Answers

_Last updated: December 7, 2026_

This file has 150 questions about making images, fonts, and video load faster and cost less. It has 50 easy, 50 moderate, and 50 advanced questions. The answers target modern browsers, current HTML and CSS features, and current Node.js APIs for the server-side examples.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: Why are images often the biggest part of a page's download size?](#1-why-are-images-often-the-biggest-part-of-a-pages-download-size)
- [2: What is the difference between lossy and lossless compression?](#2-what-is-the-difference-between-lossy-and-lossless-compression)
- [3: When would you pick JPEG, PNG, WebP, or AVIF?](#3-when-would-you-pick-jpeg-png-webp-or-avif)
- [4: What is WebP?](#4-what-is-webp)
- [5: What is AVIF and what is its main trade-off?](#5-what-is-avif-and-what-is-its-main-trade-off)
- [6: Why use SVG for icons and logos?](#6-why-use-svg-for-icons-and-logos)
- [7: What is the width and height attribute on an img tag for?](#7-what-is-the-width-and-height-attribute-on-an-img-tag-for)
- [8: What does loading="lazy" do?](#8-what-does-loadinglazy-do)
- [9: Should you lazy load the hero image at the top of a page?](#9-should-you-lazy-load-the-hero-image-at-the-top-of-a-page)
- [10: What does decoding="async" do on an img?](#10-what-does-decodingasync-do-on-an-img)
- [11: What is the default value of the loading attribute?](#11-what-is-the-default-value-of-the-loading-attribute)
- [12: What is WOFF2 and why is it the preferred font format?](#12-what-is-woff2-and-why-is-it-the-preferred-font-format)
- [13: What is font-display?](#13-what-is-font-display)
- [14: What are FOIT and FOUT?](#14-what-are-foit-and-fout)
- [15: What is Largest Contentful Paint?](#15-what-is-largest-contentful-paint)
- [16: What is Cumulative Layout Shift?](#16-what-is-cumulative-layout-shift)
- [17: What does srcset do?](#17-what-does-srcset-do)
- [18: What does the sizes attribute do?](#18-what-does-the-sizes-attribute-do)
- [19: What is the difference between the w and x descriptors in srcset?](#19-what-is-the-difference-between-the-w-and-x-descriptors-in-srcset)
- [20: What does the picture element do?](#20-what-does-the-picture-element-do)
- [21: What is a variable font?](#21-what-is-a-variable-font)
- [22: What is font subsetting?](#22-what-is-font-subsetting)
- [23: What does unicode-range do?](#23-what-does-unicode-range-do)
- [24: What is preconnect?](#24-what-is-preconnect)
- [25: What is fetchpriority?](#25-what-is-fetchpriority)
- [26: What does preload="metadata" do on a video element?](#26-what-does-preloadmetadata-do-on-a-video-element)
- [27: What is the poster attribute on video?](#27-what-is-the-poster-attribute-on-video)
- [28: What is a CDN and why does it help images?](#28-what-is-a-cdn-and-why-does-it-help-images)
- [29: How many bytes does a decoded image use in memory?](#29-how-many-bytes-does-a-decoded-image-use-in-memory)
- [30: What is the cost of serving an image that is bigger than its display size?](#30-what-is-the-cost-of-serving-an-image-that-is-bigger-than-its-display-size)
- [31: What does aspect-ratio do in CSS?](#31-what-does-aspect-ratio-do-in-css)
- [32: Why should you not gzip or brotli WOFF2 files?](#32-why-should-you-not-gzip-or-brotli-woff2-files)
- [33: What is the main difference between an img tag and a CSS background-image?](#33-what-is-the-main-difference-between-an-img-tag-and-a-css-background-image)
- [34: What is a 2x image and why can it be costly?](#34-what-is-a-2x-image-and-why-can-it-be-costly)
- [35: Why do autoplaying videos need the muted attribute?](#35-why-do-autoplaying-videos-need-the-muted-attribute)
- [36: What is an icon font and why do many teams avoid it now?](#36-what-is-an-icon-font-and-why-do-many-teams-avoid-it-now)
- [37: How can you check an image's real dimensions in the browser?](#37-how-can-you-check-an-images-real-dimensions-in-the-browser)
- [38: What is a low quality image placeholder?](#38-what-is-a-low-quality-image-placeholder)
- [39: What is the difference between a raster image and a vector image?](#39-what-is-the-difference-between-a-raster-image-and-a-vector-image)
- [40: What is EXIF metadata and why strip it?](#40-what-is-exif-metadata-and-why-strip-it)
- [41: What is the link element with rel preload used for?](#41-what-is-the-link-element-with-rel-preload-used-for)
- [42: Why does HTTP caching matter for images?](#42-why-does-http-caching-matter-for-images)
- [43: What is a content hash in a file name?](#43-what-is-a-content-hash-in-a-file-name)
- [44: What can happen when a site loads too many font weights and styles?](#44-what-can-happen-when-a-site-loads-too-many-font-weights-and-styles)
- [45: What is the difference between intrinsic size and display size?](#45-what-is-the-difference-between-intrinsic-size-and-display-size)
- [46: Why should you avoid animated GIFs for long animations?](#46-why-should-you-avoid-animated-gifs-for-long-animations)
- [47: What is a preload scanner?](#47-what-is-a-preload-scanner)
- [48: What is a web font fallback?](#48-what-is-a-web-font-fallback)
- [49: What is an image sprite?](#49-what-is-an-image-sprite)
- [50: What is one simple step to make a page with many images faster?](#50-what-is-one-simple-step-to-make-a-page-with-many-images-faster)

### Moderate Questions (51-100)

- [51: How does the browser choose a source inside picture?](#51-how-does-the-browser-choose-a-source-inside-picture)
- [52: How do you serve AVIF, WebP, and JPEG with a fallback?](#52-how-do-you-serve-avif-webp-and-jpeg-with-a-fallback)
- [53: How do you create several image sizes and formats in Node.js?](#53-how-do-you-create-several-image-sizes-and-formats-in-nodejs)
- [54: How do you write a sizes value for a product grid?](#54-how-do-you-write-a-sizes-value-for-a-product-grid)
- [55: Why is lazy loading the LCP image a bad idea?](#55-why-is-lazy-loading-the-lcp-image-a-bad-idea)
- [56: How do you prioritize the LCP image?](#56-how-do-you-prioritize-the-lcp-image)
- [57: What is the purpose of imagesrcset and imagesizes on a preload link?](#57-what-is-the-purpose-of-imagesrcset-and-imagesizes-on-a-preload-link)
- [58: How do you preload a web font?](#58-how-do-you-preload-a-web-font)
- [59: What goes wrong if a font preload has no crossorigin attribute?](#59-what-goes-wrong-if-a-font-preload-has-no-crossorigin-attribute)
- [60: How can you reduce layout shift caused by a web font swap?](#60-how-can-you-reduce-layout-shift-caused-by-a-web-font-swap)
- [61: What does size-adjust do?](#61-what-does-size-adjust-do)
- [62: How do you know when a web font has loaded in JavaScript?](#62-how-do-you-know-when-a-web-font-has-loaded-in-javascript)
- [63: How do you add a font with the FontFace API?](#63-how-do-you-add-a-font-with-the-fontface-api)
- [64: How do you subset a font with fonttools?](#64-how-do-you-subset-a-font-with-fonttools)
- [65: When is one variable font better than several static font files?](#65-when-is-one-variable-font-better-than-several-static-font-files)
- [66: How do you declare a variable font in @font-face?](#66-how-do-you-declare-a-variable-font-in-font-face)
- [67: How does unicode-range help a multilingual site?](#67-how-does-unicode-range-help-a-multilingual-site)
- [68: Why self-host web fonts instead of loading them from a font host?](#68-why-self-host-web-fonts-instead-of-loading-them-from-a-font-host)
- [69: What does font-display optional do for performance?](#69-what-does-font-display-optional-do-for-performance)
- [70: What is the difference between preconnect and dns-prefetch?](#70-what-is-the-difference-between-preconnect-and-dns-prefetch)
- [71: How do you lazy load an embedded YouTube video?](#71-how-do-you-lazy-load-an-embedded-youtube-video)
- [72: How do you lazy load a video that is far down the page?](#72-how-do-you-lazy-load-a-video-that-is-far-down-the-page)
- [73: What are the trade-offs of preload none, metadata, and auto on video?](#73-what-are-the-trade-offs-of-preload-none-metadata-and-auto-on-video)
- [74: Why do video files need HTTP range requests?](#74-why-do-video-files-need-http-range-requests)
- [75: What is adaptive streaming and why is it used?](#75-what-is-adaptive-streaming-and-why-is-it-used)
- [76: How do you order multiple video sources?](#76-how-do-you-order-multiple-video-sources)
- [77: How do you set long cache headers for hashed images with Express?](#77-how-do-you-set-long-cache-headers-for-hashed-images-with-express)
- [78: What is Vary: Accept and when do you need it?](#78-what-is-vary-accept-and-when-do-you-need-it)
- [79: What are the costs of an on-the-fly image transform service?](#79-what-are-the-costs-of-an-on-the-fly-image-transform-service)
- [80: How do you stream a large video from Node.js with range support?](#80-how-do-you-stream-a-large-video-from-nodejs-with-range-support)
- [81: What does sharp do with metadata by default?](#81-what-does-sharp-do-with-metadata-by-default)
- [82: What does the Save-Data request header mean?](#82-what-does-the-save-data-request-header-mean)
- [83: How do you use image-set in CSS?](#83-how-do-you-use-image-set-in-css)
- [84: How do you keep a carousel fast when it holds many images?](#84-how-do-you-keep-a-carousel-fast-when-it-holds-many-images)
- [85: How do you avoid layout shift for user uploaded images?](#85-how-do-you-avoid-layout-shift-for-user-uploaded-images)
- [86: What does next/image do for performance?](#86-what-does-nextimage-do-for-performance)
- [87: What does next/font add to reduce layout shift?](#87-what-does-nextfont-add-to-reduce-layout-shift)
- [88: How do you find the LCP element in the browser?](#88-how-do-you-find-the-lcp-element-in-the-browser)
- [89: How do you find which image or font causes layout shift?](#89-how-do-you-find-which-image-or-font-causes-layout-shift)
- [90: What does img.decode do?](#90-what-does-imgdecode-do)
- [91: How does a blur-up placeholder work?](#91-how-does-a-blur-up-placeholder-work)
- [92: How does IntersectionObserver rootMargin affect lazy loading?](#92-how-does-intersectionobserver-rootmargin-affect-lazy-loading)
- [93: How do you choose a quality value for lossy images?](#93-how-do-you-choose-a-quality-value-for-lossy-images)
- [94: How do you avoid sending 2x images to every device?](#94-how-do-you-avoid-sending-2x-images-to-every-device)
- [95: How do you reduce the size of an SVG file?](#95-how-do-you-reduce-the-size-of-an-svg-file)
- [96: What is the difference between max-age and s-maxage?](#96-what-is-the-difference-between-max-age-and-s-maxage)
- [97: What does stale-while-revalidate do for images and media?](#97-what-does-stale-while-revalidate-do-for-images-and-media)
- [98: What is an Early Hints response and how do you send one in Node.js?](#98-what-is-an-early-hints-response-and-how-do-you-send-one-in-nodejs)
- [99: How do you process user uploaded images at scale?](#99-how-do-you-process-user-uploaded-images-at-scale)
- [100: Why should you replace a large animated GIF with a video?](#100-why-should-you-replace-a-large-animated-gif-with-a-video)

### Advanced Questions (101-150)

- [101: How do you set an image budget for a page?](#101-how-do-you-set-an-image-budget-for-a-page)
- [102: Why are CSS background images found later than img elements?](#102-why-are-css-background-images-found-later-than-img-elements)
- [103: How does the browser choose a candidate from srcset?](#103-how-does-the-browser-choose-a-candidate-from-srcset)
- [104: How does decoding affect main thread time for large images?](#104-how-does-decoding-affect-main-thread-time-for-large-images)
- [105: What are the parts of LCP that you can measure separately?](#105-what-are-the-parts-of-lcp-that-you-can-measure-separately)
- [106: How do you choose an AVIF encoder effort level?](#106-how-do-you-choose-an-avif-encoder-effort-level)
- [107: How would you design an image transform service with caching?](#107-how-would-you-design-an-image-transform-service-with-caching)
- [108: How do you stop someone from abusing an on-the-fly resize endpoint?](#108-how-do-you-stop-someone-from-abusing-an-on-the-fly-resize-endpoint)
- [109: How do you handle font loading in a single page app with route based code splitting?](#109-how-do-you-handle-font-loading-in-a-single-page-app-with-route-based-code-splitting)
- [110: How does font-display interact with the font block period?](#110-how-does-font-display-interact-with-the-font-block-period)
- [111: How do you reduce the cost of third party fonts?](#111-how-do-you-reduce-the-cost-of-third-party-fonts)
- [112: How do you reduce a variable font to only the axes you need?](#112-how-do-you-reduce-a-variable-font-to-only-the-axes-you-need)
- [113: Does HTTP/2 or HTTP/3 remove the cost of many small image requests?](#113-does-http2-or-http3-remove-the-cost-of-many-small-image-requests)
- [114: How does the Vary header affect CDN cache hit rates?](#114-how-does-the-vary-header-affect-cdn-cache-hit-rates)
- [115: How do origin shields help image caching?](#115-how-do-origin-shields-help-image-caching)
- [116: How would you estimate cost savings from moving to AVIF?](#116-how-would-you-estimate-cost-savings-from-moving-to-avif)
- [117: When is Cache-Control immutable safe to use?](#117-when-is-cache-control-immutable-safe-to-use)
- [118: What is the trade off of short segments in adaptive streaming?](#118-what-is-the-trade-off-of-short-segments-in-adaptive-streaming)
- [119: How do you transcode video in a Node.js worker?](#119-how-do-you-transcode-video-in-a-nodejs-worker)
- [120: Why does the video poster matter for LCP?](#120-why-does-the-video-poster-matter-for-lcp)
- [121: How does font-display affect LCP when the LCP element is text?](#121-how-does-font-display-affect-lcp-when-the-lcp-element-is-text)
- [122: What happens to LCP when a text element waits on a late font request?](#122-what-happens-to-lcp-when-a-text-element-waits-on-a-late-font-request)
- [123: What are the memory and GPU costs of video on a page?](#123-what-are-the-memory-and-gpu-costs-of-video-on-a-page)
- [124: What goes wrong when sizes uses vw inside a narrow container?](#124-what-goes-wrong-when-sizes-uses-vw-inside-a-narrow-container)
- [125: How do you enforce an image size budget in CI?](#125-how-do-you-enforce-an-image-size-budget-in-ci)
- [126: How does the fetchpriority attribute change the browser's queue?](#126-how-does-the-fetchpriority-attribute-change-the-browsers-queue)
- [127: How do you verify that the LCP image is fetched early?](#127-how-do-you-verify-that-the-lcp-image-is-fetched-early)
- [128: How does a long list of images affect memory, and how do you control it?](#128-how-does-a-long-list-of-images-affect-memory-and-how-do-you-control-it)
- [129: How do you keep an infinite scroll of images fast?](#129-how-do-you-keep-an-infinite-scroll-of-images-fast)
- [130: Why does high DPR make image cost grow so fast?](#130-why-does-high-dpr-make-image-cost-grow-so-fast)
- [131: How do you convert images to sRGB in sharp?](#131-how-do-you-convert-images-to-srgb-in-sharp)
- [132: How do you cache fonts and images with a service worker?](#132-how-do-you-cache-fonts-and-images-with-a-service-worker)
- [133: Why do video requests need special handling in a service worker?](#133-why-do-video-requests-need-special-handling-in-a-service-worker)
- [134: How do you avoid layout thrash from images that load after measurement?](#134-how-do-you-avoid-layout-thrash-from-images-that-load-after-measurement)
- [135: What does a low fetch priority give you for offscreen images?](#135-what-does-a-low-fetch-priority-give-you-for-offscreen-images)
- [136: How can lazy loading hurt SEO or content discovery?](#136-how-can-lazy-loading-hurt-seo-or-content-discovery)
- [137: How would you move a site from JPEG to AVIF with low risk?](#137-how-would-you-move-a-site-from-jpeg-to-avif-with-low-risk)
- [138: How do you collect real user metrics for images and fonts?](#138-how-do-you-collect-real-user-metrics-for-images-and-fonts)
- [139: Why does SVG benefit from brotli or gzip?](#139-why-does-svg-benefit-from-brotli-or-gzip)
- [140: What are the trade offs of inlining small images as data URIs?](#140-what-are-the-trade-offs-of-inlining-small-images-as-data-uris)
- [141: How do you pick a fallback font stack that minimizes shift across operating systems?](#141-how-do-you-pick-a-fallback-font-stack-that-minimizes-shift-across-operating-systems)
- [142: What is the risk of using src local in an @font-face rule?](#142-what-is-the-risk-of-using-src-local-in-an-font-face-rule)
- [143: What are the performance and privacy risks of hotlinking images from third party hosts?](#143-what-are-the-performance-and-privacy-risks-of-hotlinking-images-from-third-party-hosts)
- [144: When would you convert a GIF to a short MP4 in a build step?](#144-when-would-you-convert-a-gif-to-a-short-mp4-in-a-build-step)
- [145: How does preload with a media attribute avoid wasted downloads?](#145-how-does-preload-with-a-media-attribute-avoid-wasted-downloads)
- [146: How do you choose a video bitrate ladder?](#146-how-do-you-choose-a-video-bitrate-ladder)
- [147: Why is will-change: transform a poor fit for every video or image?](#147-why-is-will-change-transform-a-poor-fit-for-every-video-or-image)
- [148: How do you guard against image regressions with Lighthouse CI?](#148-how-do-you-guard-against-image-regressions-with-lighthouse-ci)
- [149: Scenario: an e-commerce product grid has poor LCP. How do you find and fix the cause?](#149-scenario-an-e-commerce-product-grid-has-poor-lcp-how-do-you-find-and-fix-the-cause)
- [150: Scenario: a marketing page loads four font weights from a third party and has high CLS. What do you change?](#150-scenario-a-marketing-page-loads-four-font-weights-from-a-third-party-and-has-high-cls-what-do-you-change)

---

# Easy Questions (1-50)

## 1: Why are images often the biggest part of a page's download size?

Images are usually the largest files on a page. A single photo can be several megabytes, while the whole HTML document is often under 100 KB. Because images take the most bytes, shrinking them usually gives the biggest speed gain for the effort.

## 2: What is the difference between lossy and lossless compression?

Lossless compression keeps every pixel exactly as it was, so the file can be rebuilt bit for bit. Lossy compression throws away detail that the eye is less likely to notice, which makes the file much smaller. JPEG, WebP, and AVIF can be lossy. PNG is lossless.

## 3: When would you pick JPEG, PNG, WebP, or AVIF?

JPEG is a good default for photos when no modern format is available. PNG fits images with sharp edges, text, or transparency when you need lossless output. WebP and AVIF are smaller than JPEG and PNG at similar quality, so they are the best picks for photos and graphics on the web today. AVIF is usually the smallest, but it is slower to encode.

## 4: What is WebP?

WebP is an image format from Google. It supports lossy and lossless compression, transparency, and animation. Current browsers all support it, so it is a safe choice for most sites that do not need AVIF.

## 5: What is AVIF and what is its main trade-off?

AVIF is an image format based on the AV1 video codec. For the same visual quality, it often produces files that are much smaller than WebP or JPEG. Its main trade-off is encoding time. Creating an AVIF file takes far more CPU time than creating a JPEG, so generate AVIF files ahead of time instead of on each request.

## 6: Why use SVG for icons and logos?

SVG is a vector format. It describes shapes with math, so one small file looks sharp at any size and on any screen density. For icons and logos made of simple shapes, an SVG file is often a few hundred bytes, while a PNG at several sizes adds up to much more.

## 7: What is the width and height attribute on an img tag for?

The width and height attributes tell the browser the image's proportions before the file arrives. The browser reserves the right amount of space, so the page does not jump when the image loads. Setting them is one of the simplest ways to prevent layout shift.

## 8: What does loading="lazy" do?

The loading attribute with the value lazy tells the browser to delay fetching an image until it is near the visible part of the screen. Images far below the fold do not compete with the content the user needs first. The browser decides the exact distance, so do not expect a fixed number.

```html
<img
  src="/photos/team.jpg"
  width="800"
  height="600"
  alt="The team at lunch"
  loading="lazy"
/>
```

## 9: Should you lazy load the hero image at the top of a page?

No. The hero image is often the Largest Contentful Paint element. Lazy loading it delays its fetch, which makes the page look slower. Use loading="eager" (the default) or leave the attribute out for images that show without scrolling.

## 10: What does decoding="async" do on an img?

It tells the browser it can decode the image off the main thread, so decoding does not block other work like scrolling or typing. It is a hint, not a guarantee. It is a low-risk attribute to add to most images.

## 11: What is the default value of the loading attribute?

The default is eager. Eager means the browser fetches the image as soon as it finds it, following its normal priority rules. Lazy is an opt-in setting.

## 12: What is WOFF2 and why is it the preferred font format?

WOFF2 is a web font format that uses Brotli compression inside the font file. It is often much smaller than the older WOFF format for the same font. All current browsers support it, so you can skip shipping TTF or OTF files to the browser.

## 13: What is font-display?

font-display is a descriptor inside an @font-face rule. It controls what the browser shows while a web font is still downloading. Common values are auto, block, swap, fallback, and optional.

## 14: What are FOIT and FOUT?

FOIT means flash of invisible text. The browser hides text until the web font loads, so the user sees blank space. FOUT means flash of unstyled text. The browser shows text in a fallback font first, then swaps to the web font when it is ready. The FOUT case can cause layout shift if the two fonts have different sizes.

## 15: What is Largest Contentful Paint?

Largest Contentful Paint, or LCP, measures how long it takes for the largest visible content element in the viewport to render. That element is often a hero image, a video poster, or a large block of text. Google treats a good LCP as 2.5 seconds or less at the 75th percentile of page loads.

## 16: What is Cumulative Layout Shift?

Cumulative Layout Shift, or CLS, measures how much visible content moves unexpectedly while the page loads or while the user interacts with it. Images without reserved space and fonts that change text size are common causes. A good CLS score is 0.1 or lower.

## 17: What does srcset do?

The srcset attribute lists several versions of the same image, each with its width or density. The browser picks the best one for the screen size and pixel density. A phone can download a 480 pixel image while a large desktop screen downloads a 1600 pixel image.

```html
<img
  src="/photos/hero-800.jpg"
  srcset="
    /photos/hero-480.jpg   480w,
    /photos/hero-800.jpg   800w,
    /photos/hero-1600.jpg 1600w
  "
  sizes="100vw"
  width="1600"
  height="900"
  alt="Mountain lake at sunrise"
/>
```

## 18: What does the sizes attribute do?

The sizes attribute tells the browser how wide the image will be on screen, before the CSS is applied. The browser uses that width together with the screen pixel density to choose a candidate from srcset. If sizes is missing or wrong, the browser can download a file that is much bigger than needed.

## 19: What is the difference between the w and x descriptors in srcset?

The w descriptor gives the real width of the file in pixels, and it works with sizes. The x descriptor gives a pixel density, such as 1x or 2x, and it does not need sizes. Use w for images that change width with the layout, and x for images with a fixed display size.

## 20: What does the picture element do?

The picture element lets you give the browser several image sources. The browser checks each source in order and uses the first one that matches its supported types or media conditions. A common use is to offer AVIF, then WebP, then a JPEG fallback.

## 21: What is a variable font?

A variable font packs many styles into one font file. Common axes are weight, width, slant, and optical size. One variable file can replace several static files, such as regular, bold, and light, which often reduces total font bytes.

## 22: What is font subsetting?

Font subsetting removes glyphs that the page never uses, such as characters for other languages or unused symbols. The result is a smaller font file. Subsetting is useful when the site uses only Latin text, but it must cover every character the site can show.

## 23: What does unicode-range do?

unicode-range is a descriptor in @font-face that tells the browser which characters a font file covers. The browser downloads a font file only when the page uses a character in that range. This lets you split one font into separate files by script, such as Latin and Cyrillic.

## 24: What is preconnect?

preconnect is a resource hint that opens the network connection (DNS lookup, TCP, and TLS) to another origin before the browser needs a file from it. It saves time when your page loads resources from a CDN or font host. Use it for origins you know you will need soon, and only for a few of them.

```html
<link rel="preconnect" href="https://cdn.example.com" crossorigin />
```

## 25: What is fetchpriority?

fetchpriority is an attribute on img, link, and script elements. It tells the browser how important the resource is compared to other resources. Setting fetchpriority="high" on the LCP image helps it start downloading earlier, and fetchpriority="low" on offscreen images frees bandwidth for more important files.

## 26: What does preload="metadata" do on a video element?

It tells the browser to fetch only the metadata, such as duration, dimensions, and the first frame. The browser does not download the full video until the user plays it. This keeps the page light while still showing the video's size and a first frame.

## 27: What is the poster attribute on video?

The poster attribute sets an image that appears before the video plays. The poster is a regular image, so it should be optimized like any other image. Using a poster keeps the layout stable and gives the user something to see while the video loads.

## 28: What is a CDN and why does it help images?

A CDN, or content delivery network, is a set of servers spread across many locations. It keeps copies of your files close to users. A nearby cache answers faster and takes load off your origin server. Images are a good fit because they are static and are often reused across requests.

## 29: How many bytes does a decoded image use in memory?

A decoded image uses roughly width times height times 4 bytes, because the browser stores each pixel as red, green, blue, and alpha values. A 4000 by 3000 pixel photo takes about 48 MB once decoded, even if the file is only 1 MB on disk. This is why serving the right size matters for memory use, not only download time.

## 30: What is the cost of serving an image that is bigger than its display size?

The browser still downloads the full file, which uses bandwidth and delays rendering. It then decodes the full size and holds more memory, and it scales the image down on screen. You pay the network cost, the decode cost, and the memory cost for pixels the user never sees.

## 31: What does aspect-ratio do in CSS?

The aspect-ratio property sets the width to height ratio of an element. It lets you reserve space for an image or video before the file loads, even when the image has no width and height attributes. It is a useful tool for user uploads and embeds with unknown sizes.

```css
.card img {
  width: 100%;
  height: auto;
  aspect-ratio: 16 / 9;
  object-fit: cover;
}
```

## 32: Why should you not gzip or brotli WOFF2 files?

WOFF2 already uses Brotli compression, so compressing it again usually gives no gain and wastes CPU on the server. Images such as JPEG, WebP, and AVIF are also already compressed. Text formats like HTML, CSS, JavaScript, and SVG do benefit from gzip or brotli.

## 33: What is the main difference between an img tag and a CSS background-image?

An img tag is found early by the browser's preload scanner, and it supports loading, srcset, and sizes. A background image is only found after the CSS is parsed and the element is styled, so it often starts loading later. Background images also do not have native alt text. Use img for content images and CSS backgrounds for decoration.

## 34: What is a 2x image and why can it be costly?

A 2x image has twice the pixels in each direction, so it is four times the number of pixels of a 1x image. It is made for high density screens so edges look sharp. Serving 2x files to every device wastes bandwidth, so use srcset with density or width candidates to send them only where they help.

## 35: Why do autoplaying videos need the muted attribute?

Browsers block autoplay with sound until the user interacts with the page. Adding muted lets the video start on its own in most browsers. Add playsinline so iPhone Safari plays the video inside the page instead of full screen.

```html
<video muted autoplay loop playsinline poster="/media/intro-poster.jpg">
  <source src="/media/intro.mp4" type="video/mp4" />
</video>
```

## 36: What is an icon font and why do many teams avoid it now?

An icon font puts icons into a font file and displays them as text characters. It was popular before SVG support was good. Icon fonts load the whole font even when the page uses three icons, they are harder to size and color, and they can hurt accessibility. Inline SVG or an SVG sprite is usually smaller and more flexible.

## 37: How can you check an image's real dimensions in the browser?

After the image loads, read naturalWidth and naturalHeight on the img element. These values show the file's real pixel size, not the size shown on screen. You can compare them with the displayed width to find images that are too large.

```js
const img = document.querySelector("img");
img.addEventListener("load", () => {
  console.log(img.naturalWidth, img.naturalHeight, img.clientWidth);
});
```

## 38: What is a low quality image placeholder?

A low quality image placeholder, often called LQIP, is a tiny blurred version of the image that loads first. It appears while the full image loads and gives the user something to see. Keep the placeholder very small, a few hundred bytes to a few KB, so it does not slow the page.

## 39: What is the difference between a raster image and a vector image?

A raster image stores pixels in a grid, so it can look blurry when scaled up. A vector image stores shapes and paths, so it stays sharp at any size. Photos are usually raster, while logos, icons, and simple illustrations often work best as vectors.

## 40: What is EXIF metadata and why strip it?

EXIF is metadata stored inside photos, such as camera model, GPS location, and capture settings. It can add many kilobytes to a file that the browser never uses. Removing it lowers file size and protects user privacy. Tools like sharp remove most metadata by default when you save an image.

## 41: What is the link element with rel preload used for?

It asks the browser to download a resource now because the page will need it soon. You can use it for critical fonts, the LCP image, or a critical script. Use it only for resources that the page really needs early, because each preload competes with other downloads.

## 42: Why does HTTP caching matter for images?

Images rarely change, so the browser can keep them for a long time. A Cache-Control header with a long max-age lets the browser reuse the file on later visits without a network request. Good cache settings are one of the cheapest ways to make repeat visits faster.

## 43: What is a content hash in a file name?

A content hash is a short fingerprint of the file's bytes added to its name, such as hero.3f9a1c.webp. When the file changes, its name changes too. This lets you set a very long cache lifetime, because a new version always has a new URL.

## 44: What can happen when a site loads too many font weights and styles?

Each weight or style is a separate file in most setups, so the browser downloads each one. Loading regular, medium, semibold, bold, and italic can add hundreds of kilobytes. Use only the weights the design needs, or use one variable font.

## 45: What is the difference between intrinsic size and display size?

The intrinsic size is the real pixel size of the image file. The display size is the size the image takes on the screen, set by CSS or layout. The gap between the two shows how much pixel data is wasted. Ideally, the intrinsic size is close to the display size times the device pixel ratio.

## 46: Why should you avoid animated GIFs for long animations?

GIFs store each frame as an image with at most 256 colors and do little compression between frames, so they are often very large. A short MP4 or WebM video of the same animation is usually many times smaller. Use the img tag for simple loops only when a video will not work, and prefer video for anything longer.

## 47: What is a preload scanner?

The preload scanner is a part of the browser that reads ahead in the HTML while the main parser waits on scripts or styles. It starts downloads for images, stylesheets, and fonts early. Images in HTML are found quickly this way, but images set only in CSS are found later.

## 48: What is a web font fallback?

A fallback is a font from the font-family list that the browser uses if the web font is missing or still loading. Good fallbacks look close to the web font in size and spacing. A close match reduces layout shift when the web font finally loads.

## 49: What is an image sprite?

An image sprite is one image that holds many small icons, and CSS shows one part at a time with background-position. It was used to reduce the number of HTTP requests. With HTTP/2 and HTTP/3, the gain is smaller, and SVG sprites are often easier to manage.

## 50: What is one simple step to make a page with many images faster?

Serve each image at the size it is shown, convert photos to WebP or AVIF, and add width, height, and loading="lazy" to images below the fold. These three steps cover most of the wins for a typical content page. Measure the result with Lighthouse or real user data to confirm the gain.

# Moderate Questions (51-100)

## 51: How does the browser choose a source inside picture?

The browser reads the source elements in order. For each one, it checks the type attribute against the formats it supports, and the media attribute against the current viewport. It stops at the first source that matches and ignores the rest. The img element inside picture is the fallback when no source matches.

## 52: How do you serve AVIF, WebP, and JPEG with a fallback?

List the newest format first, then the older ones, and end with a plain img that points to a JPEG or PNG. Browsers that do not know AVIF skip that source without downloading it. This keeps the file small for modern browsers and safe for old ones.

```html
<picture>
  <source
    type="image/avif"
    srcset="/img/room-800.avif 800w, /img/room-1600.avif 1600w"
    sizes="(max-width: 800px) 100vw, 800px"
  />
  <source
    type="image/webp"
    srcset="/img/room-800.webp 800w, /img/room-1600.webp 1600w"
    sizes="(max-width: 800px) 100vw, 800px"
  />
  <img
    src="/img/room-800.jpg"
    srcset="/img/room-800.jpg 800w, /img/room-1600.jpg 1600w"
    sizes="(max-width: 800px) 100vw, 800px"
    width="800"
    height="533"
    alt="Bright hotel room"
  />
</picture>
```

## 53: How do you create several image sizes and formats in Node.js?

Use the sharp package. Load the source once, then write one file for each width and format. Run the jobs in a loop or with a small queue so the CPU is not overloaded. Generate these files at build time or in a background job, not in the request path.

```js
import sharp from "sharp";

const widths = [480, 800, 1600];

for (const width of widths) {
  const image = sharp("originals/room.jpg").rotate().resize({ width });
  await image.clone().webp({ quality: 75 }).toFile(`out/room-${width}.webp`);
  await image.clone().avif({ quality: 50 }).toFile(`out/room-${width}.avif`);
}
```

## 54: How do you write a sizes value for a product grid?

Describe the width the image takes at each breakpoint. For example, a grid with one column on phones, two on tablets, and four on desktops might use sizes="(max-width: 600px) 100vw, (max-width: 1024px) 50vw, 25vw". Then the browser picks a file close to the real slot width. Test the values in the browser, because a wrong sizes value is one of the most common causes of oversized downloads.

## 55: Why is lazy loading the LCP image a bad idea?

Lazy loading starts the fetch only after the browser decides the image is near the viewport. Layout has to run first, so the request starts later than it could. For the LCP image, that delay goes straight into the LCP time. Keep the LCP image eager and give it a higher fetch priority.

## 56: How do you prioritize the LCP image?

Add fetchpriority="high" to the img element, and do not lazy load it. For responsive images, you can also preload it in the head with imagesrcset and imagesizes, so the browser starts the download before it parses the body. Make sure the preload and the img use the same candidate list, or the browser downloads the image twice.

```html
<link
  rel="preload"
  as="image"
  imagesrcset="/img/hero-640.avif 640w, /img/hero-1280.avif 1280w"
  imagesizes="100vw"
  fetchpriority="high"
/>
```

## 57: What is the purpose of imagesrcset and imagesizes on a preload link?

They copy the srcset and sizes values from the img element into the preload link. The browser can then pick the same candidate for the preload that it will use for the image. Without them, the preload may fetch a file the img does not use, and the bytes are wasted.

## 58: How do you preload a web font?

Add a link element with rel="preload", as="font", type set to the MIME type of the file, and the crossorigin attribute. Preload only the font the first screen needs, usually one regular weight of the body font. Preloading too many fonts slows down other important downloads.

```html
<link
  rel="preload"
  href="/fonts/inter-latin-400.woff2"
  as="font"
  type="font/woff2"
  crossorigin
/>
```

## 59: What goes wrong if a font preload has no crossorigin attribute?

Fonts are always fetched in CORS mode, even when they come from the same origin. A preload without crossorigin uses a different request mode, so the browser cannot reuse it. The font then downloads a second time when the CSS asks for it. The fix is to add crossorigin to the preload link.

## 60: How can you reduce layout shift caused by a web font swap?

Make the fallback font close to the web font in size and line height. You can change the fallback's metrics with the size-adjust, ascent-override, descent-override, and line-gap-override descriptors in @font-face. When the web font arrives, the text takes roughly the same space, so the layout barely moves.

## 61: What does size-adjust do?

size-adjust is a percentage that scales the glyphs of a fallback font, so their average width matches the web font. You can define a local fallback with src: local() and then apply size-adjust to it. Tools such as Capsize and Fontaine calculate these values from the font's metrics.

```css
@font-face {
  font-family: "Inter Fallback";
  src: local("Arial");
  size-adjust: 107%;
  ascent-override: 90%;
  descent-override: 22%;
  line-gap-override: 0%;
}

body {
  font-family: "Inter", "Inter Fallback", sans-serif;
}
```

## 62: How do you know when a web font has loaded in JavaScript?

Use the document.fonts API. document.fonts.ready is a promise that resolves when pending font loads finish. document.fonts.check returns true if the given font is already available for the given text. You can also call document.fonts.load to start a specific font and wait for it.

```js
await document.fonts.load("400 1em Inter");
document.documentElement.classList.add("fonts-loaded");
```

## 63: How do you add a font with the FontFace API?

Create a FontFace object with the family name, the source URL, and any descriptors. Call load() on it, then add it to document.fonts. The font is available after the promise resolves. This is useful when you want to load a font only after some user action or after the first paint.

```js
const font = new FontFace("Inter", "url(/fonts/inter-latin-400.woff2)", {
  weight: "400",
  display: "swap",
});

await font.load();
document.fonts.add(font);
```

## 64: How do you subset a font with fonttools?

Run pyftsubset from the fonttools package. Pass the Unicode range you need and an output format. For WOFF2, the Brotli package must be installed. Keep the license in mind, because some fonts do not allow subsetting or self-hosting.

```bash
pyftsubset Inter-Regular.ttf \
  --unicodes="U+0000-00FF,U+0131,U+0152-0153,U+2000-206F" \
  --layout-features='*' \
  --flavor=woff2 \
  --output-file=inter-latin-400.woff2
```

## 65: When is one variable font better than several static font files?

A variable font wins when you need many weights or styles, because one file can cover all of them with smaller total bytes. A single static file is smaller when you need only one weight. Compare the total bytes of the files you would actually load, not the size of the variable file alone.

## 66: How do you declare a variable font in @font-face?

Set font-weight to a range, such as 100 900, so the browser knows the file supports every weight in that range. Then set font-weight on the text as usual. The browser applies the right instance from the same file.

```css
@font-face {
  font-family: "Inter";
  src: url("/fonts/inter-latin-wght.woff2") format("woff2");
  font-weight: 100 900;
  font-style: normal;
  font-display: swap;
}
```

## 67: How does unicode-range help a multilingual site?

You can split one font into several files, each covering a script. You then declare each file in its own @font-face block with a matching unicode-range. A page with only Latin text downloads only the Latin file, and a Cyrillic page downloads the Cyrillic file when it needs it.

## 68: Why self-host web fonts instead of loading them from a font host?

Self-hosting removes a DNS lookup and a connection to a third-party host, and it gives you control of cache headers. Since Chrome partitioned caches by site in 2020, a font cached on one site no longer speeds up another site, so the shared cache benefit is gone. Self-hosted fonts also work under strict privacy and security policies.

## 69: What does font-display optional do for performance?

With optional, the browser waits a very short time for the font. If it is not ready, the browser uses the fallback for the whole page view and does not swap later. This avoids layout shift and extra font downloads on slow connections, at the cost of the user sometimes seeing the fallback font.

## 70: What is the difference between preconnect and dns-prefetch?

dns-prefetch only resolves the host name. preconnect does the DNS lookup, the TCP handshake, and the TLS handshake. preconnect saves more time, but it also keeps a connection open, so use it only for origins you will really use soon. You can use dns-prefetch as a fallback for older browsers.

## 71: How do you lazy load an embedded YouTube video?

Set loading="lazy" on the iframe, so the browser does not load it until it is near the viewport. For heavier embeds, use a facade: show a thumbnail and a play button, and load the iframe only after the user clicks. This avoids loading the player's scripts for a video the user may never play.

## 72: How do you lazy load a video that is far down the page?

Set preload="none" and keep the src out of the HTML at first. Use an IntersectionObserver to set the source when the video comes near the viewport. Call load() on the video after you set the source, so the browser starts the fetch.

```js
const videos = document.querySelectorAll("video[data-src]");

const observer = new IntersectionObserver(
  (entries) => {
    for (const entry of entries) {
      if (!entry.isIntersecting) continue;
      const video = entry.target;
      video.src = video.dataset.src;
      video.load();
      observer.unobserve(video);
    }
  },
  { rootMargin: "200px" },
);

videos.forEach((video) => observer.observe(video));
```

## 73: What are the trade-offs of preload none, metadata, and auto on video?

none downloads nothing until play, which saves the most bandwidth. metadata fetches only the duration and first frame, which is a good middle ground. auto tells the browser it may download the full video early, which uses more bandwidth. Browsers can ignore these hints, and mobile Safari ignores preload on many devices.

## 74: Why do video files need HTTP range requests?

A video player asks for parts of the file to start playback and to seek. The server must answer with status 206 and the byte range the client asked for. Without range support, the player must download the whole file before it can seek, which is slow for large videos.

## 75: What is adaptive streaming and why is it used?

Adaptive streaming, such as HLS or MPEG-DASH, splits a video into short segments encoded at several bitrates. The player picks the quality for each segment based on the network speed. This gives smooth playback on slow and fast networks, and it avoids sending a 4K file to a phone on a weak signal.

## 76: How do you order multiple video sources?

Put the format the browser is most likely to play efficiently first, and add a type attribute to each source. The browser skips a source whose type it cannot play. Include an MP4 with H.264 as a safe fallback, and add WebM or AV1 sources before it for smaller files.

## 77: How do you set long cache headers for hashed images with Express?

Use express.static with maxAge and immutable options for files with a content hash in their name. Keep short cache times for HTML, since HTML points to the hashed files. The immutable flag tells browsers not to revalidate the file while it is fresh.

```js
import express from "express";

const app = express();

app.use(
  "/img",
  express.static("public/img", {
    maxAge: "1y",
    immutable: true,
  }),
);

app.listen(3000);
```

## 78: What is Vary: Accept and when do you need it?

Vary tells caches that the response depends on a request header. If one URL returns AVIF to some clients and WebP to others based on the Accept header, the response needs Vary: Accept. Without it, a cache can send the AVIF file to a browser that cannot read it. Vary also splits the cache, so use it only when the content really changes with that header.

## 79: What are the costs of an on-the-fly image transform service?

Each new width or format needs CPU work, and the first request for each variant is slow. A CDN cache helps only if the URL is the same for every visitor. Wide sets of parameters can create many cache entries, so limit the allowed sizes and formats.

## 80: How do you stream a large video from Node.js with range support?

Parse the Range header, send 206 with Content-Range, and pipe only the requested bytes from a read stream. Set Accept-Ranges to bytes on every response. This keeps memory use low, because the server never loads the whole file. The example handles only the start-end form of the Range header, so a production server should also handle suffix ranges and invalid ranges.

```js
import { createReadStream } from "node:fs";
import { stat } from "node:fs/promises";

export async function sendVideo(req, res, path) {
  const { size } = await stat(path);
  const range = req.headers.range;

  if (!range) {
    res.writeHead(200, {
      "Content-Length": size,
      "Content-Type": "video/mp4",
      "Accept-Ranges": "bytes",
    });
    return createReadStream(path).pipe(res);
  }

  const [startText, endText] = range.replace(/bytes=/, "").split("-");
  const start = Number(startText);
  const end = endText ? Number(endText) : size - 1;

  res.writeHead(206, {
    "Content-Range": `bytes ${start}-${end}/${size}`,
    "Accept-Ranges": "bytes",
    "Content-Length": end - start + 1,
    "Content-Type": "video/mp4",
  });
  createReadStream(path, { start, end }).pipe(res);
}
```

## 81: What does sharp do with metadata by default?

sharp removes most metadata, such as EXIF, when it writes an image. It also applies the EXIF orientation when you call rotate() with no arguments. If you need the metadata, call withMetadata(). For most web images, the default is the right choice.

## 82: What does the Save-Data request header mean?

Save-Data is a client hint that the user wants to reduce data use. Your server can read it and send smaller images or lower-bitrate video. The header is sent only by some browsers, so treat it as a best effort hint. Also check navigator.connection.saveData in JavaScript, which is available only in Chromium-based browsers.

## 83: How do you use image-set in CSS?

image-set lets the browser pick a background image by pixel density, much like srcset does for img. Each entry gives a URL, a resolution, and a type. This is useful for decorative images, because the browser can choose the right file without JavaScript.

```css
.logo {
  background-image: image-set(
    url("/img/logo.avif") type("image/avif") 1x,
    url("/img/logo.webp") type("image/webp") 1x,
    url("/img/logo-2x.webp") type("image/webp") 2x
  );
}
```

## 84: How do you keep a carousel fast when it holds many images?

Load only the first slide with eager loading and high priority. Give the other slides loading="lazy" and fetchpriority="low", and set their sizes to match the carousel width. Avoid preloading every slide, because the user may never reach most of them.

## 85: How do you avoid layout shift for user uploaded images?

Store the width and height of each image when it is uploaded, and send them to the page with the image URL. Render the img with those values, or use aspect-ratio on the container. Without stored dimensions, the page cannot reserve the right space before the file loads.

## 86: What does next/image do for performance?

next/image renders an img with srcset and sizes, lazy loads by default, and can serve WebP or AVIF based on the Accept header if you enable it in the config. Set the priority prop on the LCP image, so Next.js adds a preload and eager loading. Always pass sizes for fill images, or the browser may pick a file that is too large.

```js
import Image from "next/image";

export default function Hero() {
  return (
    <Image
      src="/img/hero.jpg"
      width={1600}
      height={900}
      sizes="100vw"
      priority
      alt="Mountain lake at sunrise"
    />
  );
}
```

## 87: What does next/font add to reduce layout shift?

next/font downloads the font at build time and serves it from the same origin, so there is no request to a font host at runtime. For Google fonts, it also generates a fallback font with matching size metrics. Together these steps reduce both network cost and layout shift.

## 88: How do you find the LCP element in the browser?

Use a PerformanceObserver with the type largest-contentful-paint. Each entry has an element, a url for images, and a startTime. The last entry before the user interacts is the final LCP candidate. Log it during development to see which element is the slowest.

```js
new PerformanceObserver((list) => {
  const entries = list.getEntries();
  const last = entries[entries.length - 1];
  console.log(
    "LCP element:",
    last.element,
    "time:",
    last.startTime,
    "url:",
    last.url,
  );
}).observe({ type: "largest-contentful-paint", buffered: true });
```

## 89: How do you find which image or font causes layout shift?

Observe layout-shift entries with a PerformanceObserver. Each entry has a value and a sources list. Each source has the node that moved, with its previous and current rectangles. Ignore entries where hadRecentInput is true, because those are caused by user actions and do not count toward CLS.

```js
new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    if (entry.hadRecentInput) continue;
    for (const source of entry.sources) {
      console.log("shift", entry.value.toFixed(4), source.node);
    }
  }
}).observe({ type: "layout-shift", buffered: true });
```

## 90: What does img.decode do?

img.decode returns a promise that resolves when the image is loaded and decoded. You can await it before inserting the image into the DOM, so the browser does not decode it during a paint. This is useful for image galleries where you want to swap images without a visible flicker.

```js
const img = new Image();
img.src = "/img/next-photo.jpg";
await img.decode();
gallery.replaceChildren(img);
```

## 91: How does a blur-up placeholder work?

The page shows a tiny blurred version of the image first, often as an inline data URI or a small file. When the full image loads, it fades in over the placeholder. This keeps the layout and gives the user quick feedback. The main cost is one more image per item, so keep the placeholder tiny.

## 92: How does IntersectionObserver rootMargin affect lazy loading?

rootMargin grows or shrinks the area used to check visibility. A positive value like 200px starts loading elements before they enter the screen. Use a larger margin for images that are slow to fetch, but not so large that the page loads everything at once.

## 93: How do you choose a quality value for lossy images?

Start with a common default, such as quality 70 to 80 for WebP and about 50 for AVIF in sharp, then compare outputs by eye on real photos. Tools that compute SSIM or other quality scores can help you compare settings at scale. Pick the lowest quality that looks right at the largest display size.

## 94: How do you avoid sending 2x images to every device?

Send 2x candidates only in srcset, and let the browser choose them by device pixel ratio. Do not use JavaScript to replace every image with its 2x version. Limit the largest candidate to the largest size the layout actually shows, since bigger files give little visible gain.

## 95: How do you reduce the size of an SVG file?

Run svgo to remove editor metadata, comments, empty groups, and unused definitions. It can also round numbers and merge paths. Review the result visually, because some optimizations can change how an SVG renders in old tools.

```bash
npx svgo logo.svg -o logo.min.svg
```

## 96: What is the difference between max-age and s-maxage?

max-age sets how long the browser can reuse a response. s-maxage sets the same for shared caches, like a CDN. You can use a short max-age for browsers and a longer s-maxage for the CDN, so you can purge the CDN without waiting for each browser cache to expire.

## 97: What does stale-while-revalidate do for images and media?

It lets a cache serve a stale copy for a set time while it fetches a fresh one in the background. Users get a fast response and the cache stays current. It works well for images that change rarely but must be updated eventually, such as product photos.

## 98: What is an Early Hints response and how do you send one in Node.js?

A 103 Early Hints response tells the browser about resources it will need, such as fonts or hero images, before the full response is ready. Node.js lets you send it with writeEarlyHints. Only send it for resources the final page really uses, or you waste bandwidth.

```js
import { createServer } from "node:http";

createServer((req, res) => {
  res.writeEarlyHints({
    link: [
      '</fonts/inter-latin-400.woff2>; rel=preload; as=font; type="font/woff2"; crossorigin',
      "</img/hero-1280.avif>; rel=preload; as=image",
    ],
  });
  res.writeHead(200, { "Content-Type": "text/html; charset=utf-8" });
  res.end("<!doctype html><title>Home</title>");
}).listen(3000);
```

## 99: How do you process user uploaded images at scale?

Accept the upload, store the original in object storage, and put a job on a queue. A worker creates the sizes and formats and writes them back with content hashes. The page reads the generated URLs once they exist. This keeps uploads fast and keeps heavy image work out of the request path.

## 100: Why should you replace a large animated GIF with a video?

An MP4 or WebM video uses inter-frame compression, so each frame stores only the changes. Videos are often many times smaller than the same animation as a GIF. Use the video element with muted, autoplay, loop, and playsinline attributes.

# Advanced Questions (101-150)

## 101: How do you set an image budget for a page?

Start from the performance goal, such as an LCP under 2.5 seconds on a mid-range phone over a typical mobile network. Work backward to a total byte budget for images above the fold, then split it by element. Enforce the budget in CI and in monitoring, because budgets set once tend to drift as designers add content.

## 102: Why are CSS background images found later than img elements?

The preload scanner reads the raw HTML ahead of the main parser, so it can find img src and srcset values right away. Background images are only in CSS, so the browser must download the stylesheet, parse it, match the selectors, and build the render tree before it knows the image URL. If the LCP image is a CSS background, add a preload link for it in the head.

## 103: How does the browser choose a candidate from srcset?

The browser combines the sizes value, the device pixel ratio, and the viewport to get an effective width for the slot. It then picks the smallest candidate that covers that width at the current density. The browser also takes network conditions and its own cache into account. Because the choice is made by the browser, the sizes value matters more than the srcset list.

## 104: How does decoding affect main thread time for large images?

Decoding turns compressed bytes into pixels on the CPU or in a hardware decoder. A large photo can take tens of milliseconds to decode, which blocks other work on the main thread if it happens at the wrong time. Using decoding="async" and sizing images correctly both reduce that cost. Large decodes during a scroll or animation are a common cause of jank.

## 105: What are the parts of LCP that you can measure separately?

LCP has four subparts: time to first byte, resource load delay (time between the request starting and the download starting), resource load duration, and element render delay (time from the download finishing to the element painting). The LCP entry in the Performance API and the Chrome performance panel expose these. Knowing which part is slow tells you whether the fix is on the server, in the HTML, in the network, or in rendering.

## 106: How do you choose an AVIF encoder effort level?

In sharp, the effort option trades encode time for file size. Higher effort gives smaller files but takes much longer to encode. For build time work, a middle value is often a good balance, and you can use a higher value for final assets that you encode once. Measure both encode time and output size on your own images, because the results depend on the content.

## 107: How would you design an image transform service with caching?

Build one endpoint that takes the source path and a set of parameters such as width, format, and quality. Hash the normalized parameters into a cache key, store the result in object storage, and serve it through a CDN with long cache headers. Normalize the parameters, so the same visual result always maps to the same key. Put a worker pool around the encoder so one large request cannot take all the CPU.

## 108: How do you stop someone from abusing an on-the-fly resize endpoint?

Limit widths to a fixed list, cap the output dimensions, and reject unknown formats. Sign the URLs with an HMAC so only your pages can create new variants. Rate limit requests from clients that create many unique variants. Without these limits, one client can fill your cache and your CPU with unique sizes.

## 109: How do you handle font loading in a single page app with route based code splitting?

Keep the fonts for the first screen in the critical path. Load fonts for other routes when the route is first needed, using the FontFace API, or put them in a separate CSS file for that route. Avoid loading every font on every route, since the user pays for fonts the current page does not show. Watch for layout shift when a route swaps fonts after render.

## 110: How does font-display interact with the font block period?

When a web font is still loading, the browser runs a block period first. During that time it hides text, or shows it with the fallback, depending on the value. After the block period ends, the browser uses the fallback and can still swap in the web font later. The values block, swap, fallback, and optional control how long each phase lasts and whether a late swap is allowed. Pick the value based on how much you care about showing the brand font versus avoiding layout shift.

## 111: How do you reduce the cost of third party fonts?

Self-host the font files so the browser does not open a connection to another host. Subset the fonts to the characters you use, and drop unused weights and styles. Serve WOFF2 with long cache headers, and preload the one font the first screen needs. These steps cut the extra connection, the download size, and the chance of a late swap.

## 112: How do you reduce a variable font to only the axes you need?

Use fonttools to create an instance that fixes an axis to one value. The varLib instancer command can pin weight or width and remove the axis from the file. This can shrink a large variable font to a size close to a static font. Keep the full variable font only when the design needs continuous values.

```bash
fonttools varLib.instancer Inter-VF.ttf wght=400 -o Inter-Regular-static.ttf
```

## 113: Does HTTP/2 or HTTP/3 remove the cost of many small image requests?

They reduce the cost of many requests, because they multiplex many requests on one connection and reduce head of line blocking. Each request still has headers, server work, and a place in the queue, though. Many small images can still slow the page, so the real fix is fewer and smaller requests, not only faster transport.

## 114: How does the Vary header affect CDN cache hit rates?

Each value of a varied header creates a separate cache entry. If the response varies on the full Accept header, every browser with a slightly different header can get its own copy. Use a simpler Vary, or pick the format on the server and route to separate URLs, so the cache holds a small number of variants per image.

## 115: How do origin shields help image caching?

An origin shield is a CDN cache tier that sits between edge caches and your origin. When many edge nodes miss the same image, they all ask the shield, and the shield asks the origin once. This cuts origin load and raises the overall hit rate, which lowers both latency and cost for popular images.

## 116: How would you estimate cost savings from moving to AVIF?

Multiply the number of image requests by the average size reduction, then multiply the saved bytes by the egress rate you pay. Remember that only a share of visitors will get AVIF, based on browser support, so use real request logs for the format mix. Subtract the extra encode cost and storage for the new variants.

## 117: When is Cache-Control immutable safe to use?

It is safe when the URL changes whenever the content changes, for example with a content hash in the file name. A browser that sees immutable skips revalidation during the freshness window, even on reload. Do not use it on URLs that can hold different content over time, because users would keep old files.

## 118: What is the trade off of short segments in adaptive streaming?

Short segments start playback and switch quality faster, which helps on bad networks and reduces latency for live video. They also add more requests, more manifest data, and less efficient compression, because each segment starts with a keyframe. Longer segments are more efficient but react more slowly. Most services pick a value in the range of a few seconds.

## 119: How do you transcode video in a Node.js worker?

Call ffmpeg with child_process.spawn and pass the arguments as an array. Avoid exec, which runs a shell and can be unsafe with user file names. Read the stderr output for progress, and set a timeout so a stuck job does not block the worker.

```js
import { spawn } from "node:child_process";

export function transcodeToMp4(input, output) {
  return new Promise((resolve, reject) => {
    const ffmpeg = spawn("ffmpeg", [
      "-y",
      "-i",
      input,
      "-c:v",
      "libx264",
      "-crf",
      "23",
      "-preset",
      "medium",
      "-c:a",
      "aac",
      "-movflags",
      "+faststart",
      output,
    ]);

    ffmpeg.on("error", reject);
    ffmpeg.on("close", (code) =>
      code === 0 ? resolve() : reject(new Error(`ffmpeg exited with ${code}`)),
    );
  });
}
```

## 120: Why does the video poster matter for LCP?

If the video is the largest element in the first screen, the poster is what the browser paints first, so the poster may be the LCP element. A large or late poster delays LCP even though the video itself is not loaded yet. Serve a small, optimized poster, and give it fetchpriority="high" when it is above the fold.

## 121: How does font-display affect LCP when the LCP element is text?

If the LCP element is a block of text, the browser cannot paint it until the font is ready, unless it uses the fallback. With block, the LCP waits for the web font. With swap or optional, the text paints with the fallback and LCP happens earlier. Measure both, because a late swap can move the text and add layout shift, even when LCP improves.

## 122: What happens to LCP when a text element waits on a late font request?

The font request starts only after the browser parses the CSS and matches a rule to the text. If the font is far down a chain of stylesheets or imports, the text waits a long time. Preloading the font, inlining the font face rule in critical CSS, and removing render blocking CSS imports reduce that wait.

## 123: What are the memory and GPU costs of video on a page?

Each playing video uses a decoder, and decoded frames use GPU and system memory. Several autoplaying videos on one page can exhaust memory on phones and cause the tab to reload. Pause or unload videos that are off screen with IntersectionObserver, and keep the number of playing videos low.

## 124: What goes wrong when sizes uses vw inside a narrow container?

vw is based on the viewport width, not the width of the parent element. If a card sits in a sidebar that is 300 pixels wide on a 1600 pixel screen, sizes="50vw" tells the browser the image is 800 pixels wide. The browser then downloads a file much bigger than it needs. Use a size that matches the container, or fix the layout so the value is accurate.

## 125: How do you enforce an image size budget in CI?

Write a script that reads the built files, checks each image's size on disk, and exits with an error when a file goes over its limit. Keep the limit in a config file, and allow exceptions by path. Pair the script with Lighthouse CI or a bundle report so the check covers real pages too.

```js
import { readdir, stat } from "node:fs/promises";
import path from "node:path";

const limitBytes = 300 * 1024;
const dir = "dist/img";
const failures = [];

for (const name of await readdir(dir)) {
  const file = path.join(dir, name);
  const { size } = await stat(file);
  if (size > limitBytes) failures.push(`${file}: ${size} bytes`);
}

if (failures.length > 0) {
  console.error(failures.join("\n"));
  process.exit(1);
}
```

## 126: How does the fetchpriority attribute change the browser's queue?

fetchpriority changes the priority the browser gives a request in its queue. A high value helps an LCP image start sooner, and a low value lets important files go first on a busy connection. It does not guarantee the order, because the browser still weighs its own rules, such as whether the image is in the viewport.

## 127: How do you verify that the LCP image is fetched early?

Open the network waterfall in DevTools and check the start time of the LCP image. Then check the priority column, and confirm the request is not waiting for the stylesheet or a script. Use Server-Timing or RUM data to compare the real pages before and after the change.

## 128: How does a long list of images affect memory, and how do you control it?

Each rendered image holds decoded pixels, so a list with hundreds of large images can use a lot of memory. Virtualize the list so only the visible rows exist in the DOM, and use lazy loading for the rest. Keep the image sizes close to the display size, so each decoded bitmap stays small.

## 129: How do you keep an infinite scroll of images fast?

Use a fixed aspect ratio so the layout does not jump as items load. Lazy load images near the viewport, and use fetchpriority="low" for those far away. Unload or replace very old items when the list gets long, so decoded images do not grow without limit.

## 130: Why does high DPR make image cost grow so fast?

Each axis doubles at 2x density, so the pixel count quadruples. A 300 by 200 CSS pixel slot on a 3x phone needs a 900 by 600 bitmap for sharp results, which is nine times the pixels of the 1x file. Cap the largest candidate in srcset to a size where visible gain stops, rather than sending the biggest file to every high density screen.

## 131: How do you convert images to sRGB in sharp?

Use toColourspace('srgb') before writing the file. Many camera photos use other profiles, such as Display P3 or Adobe RGB, and browsers may show them with wrong colors if you strip the profile. Converting to sRGB keeps colors consistent and avoids embedding large profiles in every file.

```js
import sharp from "sharp";

await sharp("photo.jpg")
  .rotate()
  .toColourspace("srgb")
  .avif({ quality: 50 })
  .toFile("photo.avif");
```

## 132: How do you cache fonts and images with a service worker?

Precache the font files your app needs in the install step, and use a cache first strategy for files with content hashes. Set a size limit or expiry for images so the cache does not grow forever. Do not cache HTML first, or users can keep an old version of the page after a deploy.

## 133: Why do video requests need special handling in a service worker?

The browser asks for video with Range headers, and the Cache API does not split a stored full file into ranges on its own. A naive cache first handler can return the full response when the browser wanted a 206 part, which breaks seeking. Handle range requests in the worker by slicing the cached blob, or let video requests skip the worker.

## 134: How do you avoid layout thrash from images that load after measurement?

Set width and height or aspect-ratio before the image loads, so the layout is final from the first paint. If JavaScript reads sizes before and after load, it forces extra layout work. Reserving space in CSS removes the need for those reads.

## 135: What does a low fetch priority give you for offscreen images?

It tells the browser to fetch those images after more important resources, such as the LCP image and critical scripts. On a slow or busy connection, this keeps bandwidth for content above the fold. Pair it with loading="lazy" so offscreen images are not fetched at all until needed.

## 136: How can lazy loading hurt SEO or content discovery?

Search crawlers that do not scroll can miss images and content loaded only after a scroll or an interaction. Native loading="lazy" is supported by Googlebot, but custom lazy loading that relies on scroll events often is not. Keep images that carry important content in the HTML with a real src, and lazy load only the ones below the fold.

## 137: How would you move a site from JPEG to AVIF with low risk?

Generate AVIF files next to the existing JPEG files and use a picture element with the JPEG as the fallback. Roll out to a small share of traffic, and compare LCP, CLS, error rates, and image bytes in RUM. Keep both formats in storage until the data shows the change is safe.

## 138: How do you collect real user metrics for images and fonts?

Use PerformanceObserver for LCP, layout-shift, and resource timing entries, then send the data with navigator.sendBeacon when the page is hidden. Group results by page, device, and connection type. Real user data shows the mobile and slow network cases that lab tests can miss.

```js
let lcp = 0;

new PerformanceObserver((list) => {
  lcp = list.getEntries().at(-1).startTime;
}).observe({ type: "largest-contentful-paint", buffered: true });

// Send once when the page is hidden, which covers tab close and navigation.
addEventListener("visibilitychange", () => {
  if (document.visibilityState !== "hidden" || lcp === 0) return;
  const body = JSON.stringify({
    name: "lcp",
    value: lcp,
    page: location.pathname,
  });
  navigator.sendBeacon("/rum", body);
});
```

## 139: Why does SVG benefit from brotli or gzip?

SVG is text in XML form, so it compresses well with gzip or brotli, often by a large share. Images in JPEG, WebP, and AVIF are already compressed, so extra compression gives little gain. Serve SVG with the same text compression as your HTML and CSS.

## 140: What are the trade offs of inlining small images as data URIs?

A data URI removes one request, which can help very small icons. The base64 text is about a third larger than the binary file, and the image is repeated in every HTML or CSS file that uses it. The browser also cannot cache it separately. Use data URIs only for tiny images that are used once on a page.

## 141: How do you pick a fallback font stack that minimizes shift across operating systems?

Choose system fonts with similar metrics for each platform, such as Arial on Windows and Helvetica on macOS. Then tune size-adjust for each fallback so the average width and line height match your web font. Test on each platform, since the same name can map to different versions.

## 142: What is the risk of using src local in an @font-face rule?

local() uses a font already installed on the user's machine, so it saves a download when it works. The installed version can differ from your design, which changes metrics and glyph shapes. If the font is missing, the browser falls through to the next src value, so always give a url source after local.

## 143: What are the performance and privacy risks of hotlinking images from third party hosts?

Each third-party host adds a DNS lookup and a connection, and you cannot control its cache headers or uptime. The host also sees every visitor's IP address and referrer, which can be a privacy concern. Copy important images to your own CDN, and keep hotlinking for content you do not own only when it is truly needed.

## 144: When would you convert a GIF to a short MP4 in a build step?

Convert it when the animation is longer than a few seconds, has many frames, or is shown on many pages. Use ffmpeg to create an MP4 with the same frame rate, and keep a GIF fallback only if the target browsers cannot play video. Check the result, because very short loops may be smaller as animated WebP.

## 145: How does preload with a media attribute avoid wasted downloads?

A preload link can include a media query, so the browser preloads only on matching screens. This lets you preload a phone image on small screens and a desktop image on large ones. Without media, both preloads can download, and one of them is wasted.

```html
<link
  rel="preload"
  as="image"
  href="/img/hero-mobile.avif"
  type="image/avif"
  media="(max-width: 600px)"
  fetchpriority="high"
/>
<link
  rel="preload"
  as="image"
  href="/img/hero-desktop.avif"
  type="image/avif"
  media="(min-width: 601px)"
  fetchpriority="high"
/>
```

## 146: How do you choose a video bitrate ladder?

Pick several resolutions and bitrates, such as 480p, 720p, and 1080p, based on the real screen sizes and network speeds in your audience. Each step should be noticeably different, or extra rungs add storage and encode time without much gain. Test the ladder with real content, because static scenes and fast motion need very different bitrates.

## 147: Why is will-change: transform a poor fit for every video or image?

will-change tells the browser to prepare a layer in advance, which uses GPU memory. Setting it on many images or videos can use a lot of memory and slow the page. Add it only to an element that is about to animate, and remove it when the animation ends.

## 148: How do you guard against image regressions with Lighthouse CI?

Add @lhci/cli to the build, run it on key URLs, and set assertions for LCP, CLS, and the image audits. Save the results per run, so you can compare the trend, not only a single score. Lab scores vary between runs, so use a few runs per URL and set thresholds with some room.

## 149: Scenario: an e-commerce product grid has poor LCP. How do you find and fix the cause?

First, confirm the LCP element is the first product image in the grid, using the LCP entry. Check whether it is lazy loaded, whether its sizes is wrong, and whether a large original file is served. Then serve a right-sized AVIF or WebP with eager loading, fetchpriority="high", and a width and height. Measure again on a mid-range phone, and check that the other rows still lazy load.

## 150: Scenario: a marketing page loads four font weights from a third party and has high CLS. What do you change?

Replace the four static files with one self-hosted variable font, or with only the two weights the design uses. Subset the file to the characters the site needs, and serve it as WOFF2 with long cache headers. Add a fallback with size-adjust so the text takes the same space when the font arrives. Preload the one regular weight the first screen uses, then verify the CLS drop in RUM.
