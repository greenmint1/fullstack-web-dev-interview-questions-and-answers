# Web Fonts and Typography Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions about web fonts and typography: 50 easy, 50 moderate and 50 advanced. The answers describe how browsers load and render web fonts today, using the CSS Fonts, `@font-face`, Font Loading API and modern CSS typography features. Where a feature has limited browser support, the answer says so.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is a web font?](#1-what-is-a-web-font)
- [2: How do web fonts differ from system fonts?](#2-how-do-web-fonts-differ-from-system-fonts)
- [3: What does a basic @font-face rule look like?](#3-what-does-a-basic-font-face-rule-look-like)
- [4: Which font file formats do browsers support today?](#4-which-font-file-formats-do-browsers-support-today)
- [5: Why should you serve WOFF2 files?](#5-why-should-you-serve-woff2-files)
- [6: What is the difference between a font family and a font face?](#6-what-is-the-difference-between-a-font-family-and-a-font-face)
- [7: Why do you need a fallback font stack?](#7-why-do-you-need-a-fallback-font-stack)
- [8: How do you declare a bold font file for a font family?](#8-how-do-you-declare-a-bold-font-file-for-a-font-family)
- [9: What does font-weight accept in CSS?](#9-what-does-font-weight-accept-in-css)
- [10: What is font-display and what values does it take?](#10-what-is-font-display-and-what-values-does-it-take)
- [11: What does font-display: swap do?](#11-what-does-font-display-swap-do)
- [12: What is FOUT?](#12-what-is-fout)
- [13: What is FOIT and why do browsers show it?](#13-what-is-foit-and-why-do-browsers-show-it)
- [14: What does font-display: auto do?](#14-what-does-font-display-auto-do)
- [15: What does font-display: optional do?](#15-what-does-font-display-optional-do)
- [16: What is unicode-range?](#16-what-is-unicode-range)
- [17: What is a variable font?](#17-what-is-a-variable-font)
- [18: What is the difference between static and variable fonts in terms of files?](#18-what-is-the-difference-between-static-and-variable-fonts-in-terms-of-files)
- [19: Why should you quote font family names that have spaces?](#19-why-should-you-quote-font-family-names-that-have-spaces)
- [20: What are generic font families?](#20-what-are-generic-font-families)
- [21: What does system-ui do?](#21-what-does-system-ui-do)
- [22: What is line-height and why use unitless values?](#22-what-is-line-height-and-why-use-unitless-values)
- [23: What is the difference between em, rem and px for font sizes?](#23-what-is-the-difference-between-em-rem-and-px-for-font-sizes)
- [24: What is letter-spacing?](#24-what-is-letter-spacing)
- [25: What is kerning and how is it controlled?](#25-what-is-kerning-and-how-is-it-controlled)
- [26: What is a glyph?](#26-what-is-a-glyph)
- [27: What is a ligature?](#27-what-is-a-ligature)
- [28: What is font-synthesis?](#28-what-is-font-synthesis)
- [29: What is the difference between a typeface and a font?](#29-what-is-the-difference-between-a-typeface-and-a-font)
- [30: What are the common font metrics?](#30-what-are-the-common-font-metrics)
- [31: What does font-variant-numeric do?](#31-what-does-font-variant-numeric-do)
- [32: How do you self-host a Google Font?](#32-how-do-you-self-host-a-google-font)
- [33: What does font-optical-sizing do?](#33-what-does-font-optical-sizing-do)
- [34: What is the font shorthand property and what order do its parts go in?](#34-what-is-the-font-shorthand-property-and-what-order-do-its-parts-go-in)
- [35: What is text-rendering and when would you change it?](#35-what-is-text-rendering-and-when-would-you-change-it)
- [36: What does font-stretch do?](#36-what-does-font-stretch-do)
- [37: How does the browser pick a font for a character that the first font lacks?](#37-how-does-the-browser-pick-a-font-for-a-character-that-the-first-font-lacks)
- [38: What is the difference between serif and sans-serif?](#38-what-is-the-difference-between-serif-and-sans-serif)
- [39: What is a font license and why does it matter for web use?](#39-what-is-a-font-license-and-why-does-it-matter-for-web-use)
- [40: Why is 16px the common base for body text?](#40-why-is-16px-the-common-base-for-body-text)
- [41: What is hyphens: auto and what does it need?](#41-what-is-hyphens-auto-and-what-does-it-need)
- [42: What is the role of the lang attribute in typography?](#42-what-is-the-role-of-the-lang-attribute-in-typography)
- [43: What is the difference between font-weight and font-style?](#43-what-is-the-difference-between-font-weight-and-font-style)
- [44: What is a monospace font used for?](#44-what-is-a-monospace-font-used-for)
- [45: What is a web-safe font?](#45-what-is-a-web-safe-font)
- [46: What is a point (pt) and how does it relate to px?](#46-what-is-a-point-pt-and-how-does-it-relate-to-px)
- [47: What is the ex unit?](#47-what-is-the-ex-unit)
- [48: What is a font subset?](#48-what-is-a-font-subset)
- [49: What is the difference between font-weight and font-stretch in a variable font?](#49-what-is-the-difference-between-font-weight-and-font-stretch-in-a-variable-font)
- [50: What is the difference between a web font and an icon font?](#50-what-is-the-difference-between-a-web-font-and-an-icon-font)

### Moderate Questions (51-100)

- [51: How do you preload a web font?](#51-how-do-you-preload-a-web-font)
- [52: Why must a font preload include crossorigin even for a same-origin font?](#52-why-must-a-font-preload-include-crossorigin-even-for-a-same-origin-font)
- [53: When should you not preload a font?](#53-when-should-you-not-preload-a-font)
- [54: How does a @font-face rule with several src URLs work?](#54-how-does-a-font-face-rule-with-several-src-urls-work)
- [55: What does local() do in a src descriptor, and what is the pitfall?](#55-what-does-local-do-in-a-src-descriptor-and-what-is-the-pitfall)
- [56: How do you subset a font with a Node.js script?](#56-how-do-you-subset-a-font-with-a-nodejs-script)
- [57: How do you subset by Unicode range with the fonttools CLI?](#57-how-do-you-subset-by-unicode-range-with-the-fonttools-cli)
- [58: How does unicode-range help with multilingual sites?](#58-how-does-unicode-range-help-with-multilingual-sites)
- [59: How does font-display affect Largest Contentful Paint?](#59-how-does-font-display-affect-largest-contentful-paint)
- [60: What causes layout shift (CLS) from web fonts?](#60-what-causes-layout-shift-cls-from-web-fonts)
- [61: What is size-adjust and how do you use it?](#61-what-is-size-adjust-and-how-do-you-use-it)
- [62: How do ascent-override, descent-override and line-gap-override help?](#62-how-do-ascent-override-descent-override-and-line-gap-override-help)
- [63: What is the trade-off between font-display swap and optional?](#63-what-is-the-trade-off-between-font-display-swap-and-optional)
- [64: What is the Font Loading API?](#64-what-is-the-font-loading-api)
- [65: How do you add a font with the FontFace constructor?](#65-how-do-you-add-a-font-with-the-fontface-constructor)
- [66: What does document.fonts.check() return?](#66-what-does-documentfontscheck-return)
- [67: What events does FontFaceSet fire?](#67-what-events-does-fontfaceset-fire)
- [68: How do you wait for a font before you draw on a canvas?](#68-how-do-you-wait-for-a-font-before-you-draw-on-a-canvas)
- [69: What are variable font axes and how do you set them in CSS?](#69-what-are-variable-font-axes-and-how-do-you-set-them-in-css)
- [70: How do you make weight fluid with a variable font?](#70-how-do-you-make-weight-fluid-with-a-variable-font)
- [71: How does clamp() help with fluid typography?](#71-how-does-clamp-help-with-fluid-typography)
- [72: How do you calculate a clamp() value between two sizes?](#72-how-do-you-calculate-a-clamp-value-between-two-sizes)
- [73: Why is a fluid font size that uses only vw a problem?](#73-why-is-a-fluid-font-size-that-uses-only-vw-a-problem)
- [74: What is a modular type scale?](#74-what-is-a-modular-type-scale)
- [75: What line-height should you use for body text and headings?](#75-what-line-height-should-you-use-for-body-text-and-headings)
- [76: What is a good line length for reading?](#76-what-is-a-good-line-length-for-reading)
- [77: What do text-wrap: balance and text-wrap: pretty do?](#77-what-do-text-wrap-balance-and-text-wrap-pretty-do)
- [78: How do you handle the text box for vertical spacing?](#78-how-do-you-handle-the-text-box-for-vertical-spacing)
- [79: How do you make a font look tidy on a dark background?](#79-how-do-you-make-a-font-look-tidy-on-a-dark-background)
- [80: What is -webkit-font-smoothing and is it standard?](#80-what-is--webkit-font-smoothing-and-is-it-standard)
- [81: What is font-feature-settings and how is it different from font-variant?](#81-what-is-font-feature-settings-and-how-is-it-different-from-font-variant)
- [82: How do you load a font from a third-party host efficiently?](#82-how-do-you-load-a-font-from-a-third-party-host-efficiently)
- [83: What are the benefits of self-hosting fonts compared with a third-party host?](#83-what-are-the-benefits-of-self-hosting-fonts-compared-with-a-third-party-host)
- [84: How should you set cache headers for font files?](#84-how-should-you-set-cache-headers-for-font-files)
- [85: Why must a font server send CORS headers?](#85-why-must-a-font-server-send-cors-headers)
- [86: How does a Content Security Policy affect web fonts?](#86-how-does-a-content-security-policy-affect-web-fonts)
- [87: How do you measure the layout shift caused by web fonts?](#87-how-do-you-measure-the-layout-shift-caused-by-web-fonts)
- [88: How do you test how a page looks while fonts load?](#88-how-do-you-test-how-a-page-looks-while-fonts-load)
- [89: What is the Font Loading API's FontFace status property?](#89-what-is-the-font-loading-apis-fontface-status-property)
- [90: How do you show a font with a timeout in JavaScript?](#90-how-do-you-show-a-font-with-a-timeout-in-javascript)
- [91: What happens if you call FontFace.load() twice?](#91-what-happens-if-you-call-fontfaceload-twice)
- [92: What is the Local Font Access API?](#92-what-is-the-local-font-access-api)
- [93: What are the common ways to use an icon font with accessibility in mind?](#93-what-are-the-common-ways-to-use-an-icon-font-with-accessibility-in-mind)
- [94: How do you use a font in an email or a PDF?](#94-how-do-you-use-a-font-in-an-email-or-a-pdf)
- [95: What is the default font for a button or input?](#95-what-is-the-default-font-for-a-button-or-input)
- [96: How do you use font-size-adjust?](#96-how-do-you-use-font-size-adjust)
- [97: What does the font-face descriptor "tech()" do?](#97-what-does-the-font-face-descriptor-tech-do)
- [98: What is the difference between preload and prefetch for fonts?](#98-what-is-the-difference-between-preload-and-prefetch-for-fonts)
- [99: What is the difference between a web font and a system font for printing?](#99-what-is-the-difference-between-a-web-font-and-a-system-font-for-printing)
- [100: How do you choose between a system font stack and a web font?](#100-how-do-you-choose-between-a-system-font-stack-and-a-web-font)

### Advanced Questions (101-150)

- [101: How does the browser choose a face from a font family?](#101-how-does-the-browser-choose-a-face-from-a-font-family)
- [102: How do the font-display periods work internally?](#102-how-do-the-font-display-periods-work-internally)
- [103: Why do web fonts delay rendering, and how do you shorten the chain?](#103-why-do-web-fonts-delay-rendering-and-how-do-you-shorten-the-chain)
- [104: How do you calculate size-adjust from glyph widths?](#104-how-do-you-calculate-size-adjust-from-glyph-widths)
- [105: Why does a preload sometimes download a font twice?](#105-why-does-a-preload-sometimes-download-a-font-twice)
- [106: How do fonts behave in a server-rendered app with client-side navigation?](#106-how-do-fonts-behave-in-a-server-rendered-app-with-client-side-navigation)
- [107: How does partitioned caching affect shared font CDNs?](#107-how-does-partitioned-caching-affect-shared-font-cdns)
- [108: How do you reduce a variable font by pinning or limiting an axis?](#108-how-do-you-reduce-a-variable-font-by-pinning-or-limiting-an-axis)
- [109: Which font features can you remove when you subset for the web?](#109-which-font-features-can-you-remove-when-you-subset-for-the-web)
- [110: What is the difference between CFF and TrueType outlines?](#110-what-is-the-difference-between-cff-and-truetype-outlines)
- [111: How do color fonts work with CSS?](#111-how-do-color-fonts-work-with-css)
- [112: How does fetchpriority change font loading?](#112-how-does-fetchpriority-change-font-loading)
- [113: How can HTTP headers preload fonts?](#113-how-can-http-headers-preload-fonts)
- [114: How do you diagnose a layout shift caused by a font swap?](#114-how-do-you-diagnose-a-layout-shift-caused-by-a-font-swap)
- [115: A product page has a CLS of 0.2 caused by fonts. How do you fix it?](#115-a-product-page-has-a-cls-of-02-caused-by-fonts-how-do-you-fix-it)
- [116: How does next/font handle fonts in Next.js?](#116-how-does-nextfont-handle-fonts-in-nextjs)
- [117: What is the risk of font-display: optional on a slow connection?](#117-what-is-the-risk-of-font-display-optional-on-a-slow-connection)
- [118: How do you handle font loading in a single-page app with route changes?](#118-how-do-you-handle-font-loading-in-a-single-page-app-with-route-changes)
- [119: What happens to text when the browser zooms or changes the root font size?](#119-what-happens-to-text-when-the-browser-zooms-or-changes-the-root-font-size)
- [120: Why does text width differ across operating systems, and what does it mean for metric overrides?](#120-why-does-text-width-differ-across-operating-systems-and-what-does-it-mean-for-metric-overrides)
- [121: How do you measure text width in JavaScript for truncation or layout?](#121-how-do-you-measure-text-width-in-javascript-for-truncation-or-layout)
- [122: How does text shaping differ between Latin and scripts like Arabic or Devanagari?](#122-how-does-text-shaping-differ-between-latin-and-scripts-like-arabic-or-devanagari)
- [123: How does font fingerprinting relate to web fonts and system fonts?](#123-how-does-font-fingerprinting-relate-to-web-fonts-and-system-fonts)
- [124: What are the licensing issues when you embed a font in a desktop or mobile app?](#124-what-are-the-licensing-issues-when-you-embed-a-font-in-a-desktop-or-mobile-app)
- [125: How do you design a font loading policy for a design system?](#125-how-do-you-design-a-font-loading-policy-for-a-design-system)
- [126: How do you check that a fallback font is close enough to the web font?](#126-how-do-you-check-that-a-fallback-font-is-close-enough-to-the-web-font)
- [127: How do container query units work with fluid type?](#127-how-do-container-query-units-work-with-fluid-type)
- [128: What do WCAG text spacing requirements mean for typography?](#128-what-do-wcag-text-spacing-requirements-mean-for-typography)
- [129: Why does iOS zoom in on inputs with small fonts?](#129-why-does-ios-zoom-in-on-inputs-with-small-fonts)
- [130: What is text-size-adjust and when do you use it?](#130-what-is-text-size-adjust-and-when-do-you-use-it)
- [131: How does the browser shape and cache glyphs for rendering?](#131-how-does-the-browser-shape-and-cache-glyphs-for-rendering)
- [132: How do fonts load inside an SVG?](#132-how-do-fonts-load-inside-an-svg)
- [133: What is a font's risk when it comes from a user upload?](#133-what-is-a-fonts-risk-when-it-comes-from-a-user-upload)
- [134: How do emoji fallbacks work in a font stack?](#134-how-do-emoji-fallbacks-work-in-a-font-stack)
- [135: How do you handle font loading in a service worker?](#135-how-do-you-handle-font-loading-in-a-service-worker)
- [136: What is the FontFaceObserver library, and what replaces it?](#136-what-is-the-fontfaceobserver-library-and-what-replaces-it)
- [137: How do you choose between many static fonts and one variable font?](#137-how-do-you-choose-between-many-static-fonts-and-one-variable-font)
- [138: How do you audit how many font files a page downloads?](#138-how-do-you-audit-how-many-font-files-a-page-downloads)
- [139: How do you test that the font stack works on a page that has no web font loaded?](#139-how-do-you-test-that-the-font-stack-works-on-a-page-that-has-no-web-font-loaded)
- [140: How does a hydration mismatch relate to fonts?](#140-how-does-a-hydration-mismatch-relate-to-fonts)
- [141: How would you handle fonts on a marketing site that serves Chinese, Japanese and Korean content?](#141-how-would-you-handle-fonts-on-a-marketing-site-that-serves-chinese-japanese-and-korean-content)
- [142: What does the Lighthouse font-display audit check?](#142-what-does-the-lighthouse-font-display-audit-check)
- [143: Why is @import a poor way to load fonts?](#143-why-is-import-a-poor-way-to-load-fonts)
- [144: How do you explain the cost of a brand font to a product manager?](#144-how-do-you-explain-the-cost-of-a-brand-font-to-a-product-manager)
- [145: Why can an icon or symbol font produce a flash on a repeat visit?](#145-why-can-an-icon-or-symbol-font-produce-a-flash-on-a-repeat-visit)
- [146: How does Server-Timing help with font performance analysis?](#146-how-does-server-timing-help-with-font-performance-analysis)
- [147: How do you add a new language to a site that uses a subset font?](#147-how-do-you-add-a-new-language-to-a-site-that-uses-a-subset-font)
- [148: Why do ligatures disappear when you add letter-spacing?](#148-why-do-ligatures-disappear-when-you-add-letter-spacing)
- [149: How do you structure typography design tokens so they work across platforms?](#149-how-do-you-structure-typography-design-tokens-so-they-work-across-platforms)
- [150: What is your default font strategy for a new content site?](#150-what-is-your-default-font-strategy-for-a-new-content-site)

---

# Easy Questions (1-50)

## 1: What is a web font?

A web font is a font file that the browser downloads along with the page, so the text can use a typeface the visitor does not have installed. You declare it with `@font-face` in CSS and then use its family name in `font-family` like any other font.

## 2: How do web fonts differ from system fonts?

System fonts are already installed on the device, such as Arial on Windows or San Francisco on macOS. They load instantly because nothing has to be downloaded. Web fonts are served by your site or a CDN, so they cost a network request and can cause a delay or a layout change while they load. Web fonts let you control the exact look of the text on every device.

## 3: What does a basic @font-face rule look like?

```css
@font-face {
  font-family: "Inter";
  src: url("/fonts/inter-latin.woff2") format("woff2");
  font-weight: 100 900;
  font-style: normal;
  font-display: swap;
}

body {
  font-family: "Inter", sans-serif;
}
```

The `font-family` descriptor inside `@font-face` names the font for your CSS. The `src` descriptor points to the file. The other descriptors tell the browser when the file applies.

## 4: Which font file formats do browsers support today?

The formats you will see are TrueType (`.ttf`), OpenType (`.otf`), WOFF (`.woff`), WOFF2 (`.woff2`), and older formats like EOT and SVG fonts. All modern browsers support TrueType, OpenType, WOFF and WOFF2. EOT was only needed for old Internet Explorer versions, and SVG fonts are no longer supported in Chromium. In practice you ship WOFF2 and, if you need very old browser support, WOFF as a fallback.

## 5: Why should you serve WOFF2 files?

WOFF2 uses Brotli compression, so it is usually 25 to 30 percent smaller than WOFF, and WOFF is already compressed compared with raw TrueType or OpenType. Smaller font files mean less data for the visitor and faster text rendering. Every current browser supports WOFF2, so it is the default format for new projects.

## 6: What is the difference between a font family and a font face?

A font family is a group of related styles, such as Inter. A font face is one specific file in that family, with a specific weight and style, such as Inter Bold Italic. Each `@font-face` rule creates one font face. The family name ties them together, so the browser can pick the right face when your CSS asks for `font-weight: 700` and `font-style: italic`.

## 7: Why do you need a fallback font stack?

The font stack is the list in `font-family`. The browser uses the first font that is available. If your web font has not loaded yet, fails to load, or does not contain a character, the browser moves to the next name in the list. A good stack ends with a generic family such as `sans-serif`, so the text always has a font to render with.

```css
body {
  font-family: "Inter", "Helvetica Neue", Arial, sans-serif;
}
```

## 8: How do you declare a bold font file for a font family?

You add a second `@font-face` rule with the same `font-family` and a different `font-weight`. The browser uses the matching file for each weight.

```css
@font-face {
  font-family: "Inter";
  src: url("/fonts/inter-regular.woff2") format("woff2");
  font-weight: 400;
}

@font-face {
  font-family: "Inter";
  src: url("/fonts/inter-bold.woff2") format("woff2");
  font-weight: 700;
}
```

## 9: What does font-weight accept in CSS?

`font-weight` takes a number from 1 to 1000, and the common values are 100 (Thin), 200 (ExtraLight), 300 (Light), 400 (Regular or Normal), 500 (Medium), 600 (SemiBold), 700 (Bold), 800 (ExtraBold) and 900 (Black). It also accepts the keywords `normal` (400) and `bold` (700). In `@font-face`, you can give a range such as `font-weight: 100 900` when one file covers many weights.

## 10: What is font-display and what values does it take?

`font-display` is a descriptor inside `@font-face` that tells the browser what to show while the font file is loading. It accepts `auto`, `block`, `swap`, `fallback` and `optional`. Each value sets how long the browser hides the text and whether it switches to the web font later.

## 11: What does font-display: swap do?

With `swap`, the browser shows the text right away in a fallback font. When the web font finishes loading, the browser replaces the fallback with the web font. This means the text is always visible, but the visitor may see a change in typeface, and the text may move if the two fonts have different sizes.

## 12: What is FOUT?

FOUT stands for Flash of Unstyled Text. It happens when text appears first in a fallback font and then switches to the web font after it loads. `font-display: swap` allows FOUT on purpose. You can reduce how noticeable it is by choosing a fallback font with similar metrics.

## 13: What is FOIT and why do browsers show it?

FOIT stands for Flash of Invisible Text. The browser hides the text while it waits for the web font, so the visitor sees empty space for a moment. Browsers use a short invisible period (called the block period) by default so the text does not switch fonts. Long invisible periods are a common complaint, and they are the reason `font-display: swap` is often recommended.

## 14: What does font-display: auto do?

`auto` leaves the choice to the browser. In most browsers, the default behavior is the same as `block`, which means the text can be invisible for a while. Because the behavior depends on the browser, most teams set `font-display` explicitly instead of using `auto`.

## 15: What does font-display: optional do?

With `optional`, the browser waits a very short time, about 100 milliseconds, for the web font. If the font is ready by then, the browser uses it. If not, the browser keeps the fallback for the whole page view and does not swap later. The font may still download and be used on the next page view, because it gets cached. This option is useful when layout stability matters more than the exact typeface.

## 16: What is unicode-range?

`unicode-range` is a descriptor in `@font-face` that limits which characters a font file should be used for. The browser only downloads the file when the page has a character inside that range. Google Fonts uses it to split one family into separate files for Latin, Latin Extended, Cyrillic and other scripts.

```css
@font-face {
  font-family: "Inter";
  src: url("/fonts/inter-latin.woff2") format("woff2");
  unicode-range: U+0000-00FF, U+2000-206F;
}
```

## 17: What is a variable font?

A variable font is a single font file that contains many styles, controlled by axes. Common axes are `wght` for weight, `wdth` for width, `ital` for italic, `slnt` for slant and `opsz` for optical size. You can pick any value on an axis within its range, so one file can replace several static files.

## 18: What is the difference between static and variable fonts in terms of files?

A static font has one file for each style, such as Regular, Bold and Bold Italic. A variable font has one file that covers a range of styles. A variable file is often larger than one static file, but it is smaller than the total of several static files, and you can use any weight in between. The trade-off is that a variable file can be bigger if you only need one or two styles.

## 19: Why should you quote font family names that have spaces?

CSS identifiers cannot contain unquoted spaces, so a name such as `Open Sans` must be quoted in `font-family` and in `@font-face`. Quoting is safe for every name, so many teams quote all family names. The names are matched exactly, so `"Open Sans"` and `"OpenSans"` are different.

## 20: What are generic font families?

Generic families are keywords that map to a font category chosen by the browser or operating system. The main ones are `serif`, `sans-serif`, `monospace`, `cursive` and `fantasy`. There are also `system-ui`, `ui-serif`, `ui-sans-serif`, `ui-monospace` and `ui-rounded`, which map to the operating system's interface fonts. Generic families always go at the end of the stack.

## 21: What does system-ui do?

`system-ui` tells the browser to use the operating system's default interface font, such as Segoe UI on Windows or the system UI font on macOS. It needs no download, so it is a good fallback or a choice for apps that should match the device. The result looks different on each platform, so designs that need a fixed look should use a web font.

## 22: What is line-height and why use unitless values?

`line-height` sets the space between lines of text. A unitless value, such as `1.5`, is multiplied by the element's own font size. When the font size changes, the line height changes with it. A value like `24px` stays fixed, which can cause cramped text if a child element uses a bigger font.

```css
body {
  font-size: 1rem;
  line-height: 1.5;
}

h1 {
  font-size: 2.5rem;
  line-height: 1.15;
}
```

## 23: What is the difference between em, rem and px for font sizes?

`px` is an absolute length that does not scale with the user's font settings. `rem` is relative to the font size of the root element (`html`), so it follows the browser's default font size. `em` is relative to the font size of the parent element, and it compounds when nested. For accessible text, use `rem` for font sizes, because it respects the user's preferred default size.

## 24: What is letter-spacing?

`letter-spacing` adds or removes space between characters. Small positive values often help all-uppercase text, such as labels or buttons, because capital letters look crowded together. Negative values can tighten large headings. Avoid letter-spacing on long body text, because it reduces readability.

```css
.label {
  text-transform: uppercase;
  letter-spacing: 0.08em;
}
```

## 25: What is kerning and how is it controlled?

Kerning is the adjustment of space between specific pairs of letters, such as "AV" or "To", so they look even. Browsers apply kerning from the font's data by default at normal text sizes. You control it with `font-kerning`, where `normal` lets the browser decide, `auto` is the same in most cases, and `none` turns it off.

## 26: What is a glyph?

A glyph is the visual shape of a character in a font. One character can have several glyphs, such as a different form for the letter "a" in italic, and one glyph can be shared by several characters in some fonts. Font files store glyphs, and the browser maps characters to glyphs using the font's character map.

## 27: What is a ligature?

A ligature is a single glyph that replaces two or more characters, such as "fi" or "ffl". Browsers turn on common ligatures by default for most text. You can control them with `font-variant-ligatures`, for example `font-variant-ligatures: none` to turn them off, which can help when text is used in code-like contexts or when you need exact letter shapes.

## 28: What is font-synthesis?

`font-synthesis` controls whether the browser may fake a bold or italic style when a font family has no matching file. The browser makes bold text by thickening the glyphs, and italic by slanting them. The default is to allow both. You can turn it off with `font-synthesis: none` when a fake style would look wrong, or you can limit it to `font-synthesis-weight: none` or `font-synthesis-style: none`.

## 29: What is the difference between a typeface and a font?

A typeface is a design family, such as Garamond or Helvetica. A font is a specific file or set of files that delivers that design in a given weight and style, such as Garamond Bold Italic. In everyday web work, people use the two words for the same thing, but in interviews the difference is a sign of care.

## 30: What are the common font metrics?

Font metrics are numbers stored in the font that describe its vertical and horizontal size. The main ones are the ascent (space above the baseline), the descent (space below the baseline), the line gap (extra space between lines), the x-height (height of lowercase letters such as "x") and the cap height (height of capital letters). Browsers use these values to place text inside a line box, and differences between fonts are the main cause of layout shift when a font swaps.

## 31: What does font-variant-numeric do?

`font-variant-numeric` controls how numbers look. `tabular-nums` makes every digit the same width, so numbers in columns line up. `proportional-nums` is the default for many fonts. `oldstyle-nums` and `lining-nums` change the height of digits, and `slashed-zero` helps tell "0" from "O" in data.

```css
table td {
  font-variant-numeric: tabular-nums;
  text-align: right;
}
```

## 32: How do you self-host a Google Font?

You download the font files and put them in your project, then write `@font-face` rules that point to your own URLs. Google Fonts offers a download option, and the Fontsource project publishes many fonts as npm packages you can install with a package manager. Self-hosting removes a request to a third-party domain and lets you control caching and privacy.

## 33: What does font-optical-sizing do?

`font-optical-sizing` controls the `opsz` axis of a variable font when the font has one. With `auto`, the browser sets the optical size to match the font size, so small text gets a wider, sturdier design and large text gets a finer one. Most fonts with an `opsz` axis enable this by default.

## 34: What is the font shorthand property and what order do its parts go in?

`font` sets several properties at once. The order is `font-style`, `font-variant`, `font-weight`, `font-stretch`, `font-size` (with optional `/line-height`), and then `font-family`. The font size and family are required. Any value that is not set goes back to its initial value.

```css
p {
  font:
    italic 400 1rem/1.5 "Inter",
    sans-serif;
}
```

## 35: What is text-rendering and when would you change it?

`text-rendering` gives the browser a hint about how to balance speed and quality. `optimizeSpeed` turns off some features, `optimizeLegibility` turns on kerning and ligatures, and `geometricPrecision` aims for exact glyph sizes at any scale. Most sites leave it at `auto`. Changing it rarely helps much, and results depend on the browser.

## 36: What does font-stretch do?

`font-stretch` selects a wider or narrower face in a family, such as Condensed or Expanded. It accepts keywords from `ultra-condensed` to `ultra-expanded` and percentages. For variable fonts, it maps to the `wdth` axis. The font must have a condensed or expanded face for the change to show.

## 37: How does the browser pick a font for a character that the first font lacks?

The browser walks through the font stack from left to right. For each character, it uses the first font that has a glyph for it. If none of the named fonts has the glyph, the browser may use a system font that covers the script, such as a Japanese or Arabic system font. This is why a stack that lacks a script can still show text correctly, but in a different look.

## 38: What is the difference between serif and sans-serif?

A serif font has small strokes, called serifs, at the ends of the letter strokes. A sans-serif font does not have them. Serif fonts are often used for long printed text, and sans-serif fonts are common for screens and interfaces. Both can be used for body text, and the choice is mostly about the look and brand.

## 39: What is a font license and why does it matter for web use?

A font license is the legal terms that say how you may use the font. Some fonts use the SIL Open Font License (OFL), which allows web use and self-hosting. Commercial fonts often have web licenses that limit the number of page views, the domains or the number of users. Check the license before you put a font on a public site.

## 40: Why is 16px the common base for body text?

Browsers use 16px as the default font size for the root element. Most users keep this default, so a body size of `1rem` matches the user's preference. Many style guides start body text at 16px because it is easy to read on most screens. Going much smaller hurts readability, especially for older users.

## 41: What is hyphens: auto and what does it need?

`hyphens: auto` lets the browser break words at syllable boundaries when a line is too long. It needs the `lang` attribute on the `html` element, or on the element that holds the text, so the browser knows which language rules to use. Without `lang`, the browser may not hyphenate at all.

```html
<html lang="en">
  <body>
    <p class="justified">Long words can now break at the right place.</p>
  </body>
</html>
```

```css
.justified {
  text-align: justify;
  hyphens: auto;
}
```

## 42: What is the role of the lang attribute in typography?

The `lang` attribute tells the browser and assistive technology what language the text is in. Browsers use it to pick the right hyphenation rules, quote marks, line breaking and sometimes the font that shows a character with regional variants, such as Chinese characters used in Japanese. It also helps screen readers pronounce text correctly.

## 43: What is the difference between font-weight and font-style?

`font-weight` controls how thick the glyphs look, from 100 to 900. `font-style` controls whether the text is `normal`, `italic` or `oblique`. Italic uses a true italic design when the font has one, and oblique is a slanted version of the regular design. The two are independent, so a bold italic needs both values to match a file.

## 44: What is a monospace font used for?

A monospace font gives every character the same width. Developers use it for code, terminal output and tables where columns need to line up. In CSS, use the `monospace` generic family or a font such as JetBrains Mono, and set a slightly smaller size, because monospace fonts often look larger than sans-serif text at the same size.

## 45: What is a web-safe font?

A web-safe font is a font that is installed on most devices, so you can use it without loading a web font. Examples include Arial, Georgia, Times New Roman and Verdana. The idea became less useful over time, because many systems now ship with a wider set of fonts, and the best fallback depends on the platform the visitor uses.

## 46: What is a point (pt) and how does it relate to px?

A point is a print unit where 1 pt equals 1/72 of an inch. In CSS, the browser treats 1pt as 1.333px. Points are common in print and PDF design, while CSS on screens usually uses `px`, `rem` or `em`. Use `pt` only when you need the same size as a printed document.

## 47: What is the ex unit?

`ex` is a relative unit based on the height of the lowercase letter "x" in the current font. It is less common than `em` and `rem`, but it can size text relative to the visual height of lowercase letters. Browsers fall back to half of `em` when the font has no x-height data.

## 48: What is a font subset?

A font subset is a smaller font file that includes only some characters or features of the original font, such as Latin letters and basic punctuation. Subsets reduce file size because the browser downloads less data. You create subsets with build tools, and you reference them with `unicode-range` so the right file loads for each language.

## 49: What is the difference between font-weight and font-stretch in a variable font?

`font-weight` maps to the `wght` axis, and `font-stretch` maps to the `wdth` axis. A variable font with both axes lets you change thickness and width separately. The two properties work together, so you can set a light, condensed heading and a bold, wide label from the same file.

## 50: What is the difference between a web font and an icon font?

A web font is used for text. An icon font is a font where each glyph is a picture, such as a magnifying glass or a bell, and you show it by putting the character in the page. Icon fonts were common, but they cause accessibility problems, can be blurry at some sizes and do not support multiple colors well. Many teams now use SVG icons instead.

# Moderate Questions (51-100)

## 51: How do you preload a web font?

Add a `link` tag with `rel="preload"` in the `head`. Set `as="font"`, the file's `type`, and the `crossorigin` attribute. Preloading tells the browser to start the download early, before it finds the `@font-face` rule in CSS.

```html
<link
  rel="preload"
  href="/fonts/inter-latin.woff2"
  as="font"
  type="font/woff2"
  crossorigin
/>
```

## 52: Why must a font preload include crossorigin even for a same-origin font?

Fonts are always fetched in CORS mode, so the browser checks the request in a special way. If the preload does not have `crossorigin`, the browser makes a request in a different mode, does not reuse the preloaded response, and downloads the font a second time. Always add `crossorigin` to font preloads, even when the font is on your own domain.

## 53: When should you not preload a font?

Preload only the font that the first screen needs, usually one file for the main body or heading text. Preloading many fonts, or fonts for text that is not on the first screen, uses bandwidth that could go to more important resources. Each preload should also match a real use on the page. If the font is never used on the page, the browser shows a warning in the console.

## 54: How does a @font-face rule with several src URLs work?

You can list several sources separated by commas. The browser tries them in order and uses the first one it can load and understand. This is how you offer WOFF2 first and WOFF second. Each source can use `format()` so the browser can skip formats it does not support without downloading them.

```css
@font-face {
  font-family: "Inter";
  src:
    url("/fonts/inter.woff2") format("woff2"),
    url("/fonts/inter.woff") format("woff");
  font-display: swap;
}
```

## 55: What does local() do in a src descriptor, and what is the pitfall?

`local()` tells the browser to use a font already installed on the device, by its full name or PostScript name. For example, `src: local("Inter Regular"), url("/fonts/inter.woff2")` uses the installed copy when it exists. The pitfall is that installed versions can differ from your file, so the look may vary between visitors. Many teams use `local()` only as a source for fallback metrics, not for the main font.

## 56: How do you subset a font with a Node.js script?

The `subset-font` package takes a font buffer and a string of text, and returns a new font with only those characters. It is built on HarfBuzz compiled to WebAssembly, and it can write WOFF2 output.

```js
import { readFile, writeFile } from "node:fs/promises";
import subsetFont from "subset-font";

const input = await readFile("fonts/Inter-Regular.ttf");
const text =
  "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789 .,!?";

const output = await subsetFont(input, text, { targetFormat: "woff2" });
await writeFile("fonts/inter-regular-subset.woff2", output);
```

Subsetting by text is useful for a short page or a logo, but for a whole site you usually subset by Unicode range, because the text can change.

## 57: How do you subset by Unicode range with the fonttools CLI?

The `pyftsubset` command from the fonttools project keeps the Unicode ranges you list and writes the output format you choose. It is a common tool in build pipelines, even when the rest of the project is JavaScript.

```bash
pyftsubset Inter-Regular.ttf \
  --unicodes="U+0000-00FF,U+0131,U+0152-0153,U+2000-206F,U+20AC" \
  --layout-features='kern,liga,calt' \
  --flavor=woff2 \
  --output-file=inter-latin-400.woff2
```

WOFF2 output needs the Brotli Python package installed.

## 58: How does unicode-range help with multilingual sites?

Split one family into several `@font-face` rules, each with its own `unicode-range`. The browser checks which characters are on the page and downloads only the files that cover them. A Latin page never downloads the Cyrillic file, so the total cost is much lower than one file that covers every script.

## 59: How does font-display affect Largest Contentful Paint?

If the largest text element on the page uses a web font with `block` or `auto`, the browser may hide it during the block period, which can delay the paint of the largest element. With `swap`, the text appears at once in the fallback font, so the paint is earlier. `optional` gives the most predictable paint time, since the browser never waits longer than about 100 milliseconds. Preloading the font also helps because the download starts sooner.

## 60: What causes layout shift (CLS) from web fonts?

When the fallback font is swapped for the web font, the glyph widths and vertical metrics change. Lines wrap in new places, and the height of text blocks can change, which moves the content below. The browser counts that movement as a layout shift. The shift is large when the fallback and the web font have very different metrics.

## 61: What is size-adjust and how do you use it?

`size-adjust` is a descriptor in `@font-face` that scales a font's glyphs by a percentage. You define a fallback font with `local()` and set `size-adjust` so its text width matches the web font. The browser then renders the fallback at a similar width, so line breaks stay close to the final layout.

```css
@font-face {
  font-family: "Inter Fallback";
  src: local("Arial");
  size-adjust: 107%;
}

body {
  font-family: "Inter", "Inter Fallback", sans-serif;
}
```

The percentage is a starting point. You measure the average width of text in both fonts and adjust until they match.

## 62: How do ascent-override, descent-override and line-gap-override help?

These three descriptors change the vertical metrics of a `@font-face` font. Use them with `size-adjust` on a fallback font so the line box height matches the web font. Each value is a percentage of the font size. You take the values from the web font's `hhea` or `OS/2` table, divided by its units per em. Libraries such as Capsize and fontaine generate these values for you.

```css
@font-face {
  font-family: "Inter Fallback";
  src: local("Arial");
  size-adjust: 107%;
  ascent-override: 90.2%;
  descent-override: 22.5%;
  line-gap-override: 0%;
}
```

The numbers above are examples. Generate the real values from your own font.

## 63: What is the trade-off between font-display swap and optional?

`swap` always shows the web font eventually, which keeps the brand look, but the text may change after first paint, so layout shift can happen. `optional` avoids any swap, so layout is stable, but a first-time visitor on a slow network may never see the web font on that page. Choose `swap` for brand typography that must show, and `optional` for body text where stability matters more than the exact font.

## 64: What is the Font Loading API?

The Font Loading API lets JavaScript load, check and track fonts. The main entry point is `document.fonts`, which is a `FontFaceSet`. It holds every font face the document uses. You can call `document.fonts.load()` to start a download, `document.fonts.check()` to test whether a font is ready, and `document.fonts.ready` to wait until the browser has finished loading fonts for the current content.

## 65: How do you add a font with the FontFace constructor?

Create a `FontFace` object, add it to `document.fonts`, then call `load()`. This lets you load a font from JavaScript without a `@font-face` rule in the CSS.

```js
const inter = new FontFace("Inter", "url(/fonts/inter-latin.woff2)", {
  weight: "100 900",
  display: "swap",
});

document.fonts.add(inter);

await inter.load();
document.documentElement.classList.add("fonts-loaded");
```

## 66: What does document.fonts.check() return?

`document.fonts.check()` takes a font string such as `"16px Inter"` and returns `true` when the fonts it needs are loaded, or when no font needs to load. It returns `false` if a font is still loading. It does not start a download, so pair it with `load()` when you need to fetch a font.

```js
if (document.fonts.check("1rem Inter")) {
  console.log("Inter is ready");
}
```

## 67: What events does FontFaceSet fire?

`FontFaceSet` fires `loading`, `loadingdone` and `loadingerror` events. `loading` runs when a font starts downloading, `loadingdone` runs when all pending fonts have loaded, and `loadingerror` runs when at least one font fails. You can use these events to add a class to the page or to log failures.

```js
document.fonts.addEventListener("loadingerror", (event) => {
  console.warn("Font failed to load", event);
});
```

## 68: How do you wait for a font before you draw on a canvas?

Canvas text uses whatever font is loaded at the moment you draw. If the font is not ready, the canvas uses the fallback and does not redraw on its own. Call `document.fonts.load()` for the exact font string, wait for the promise, and then draw.

```js
const canvas = document.querySelector("canvas");
const ctx = canvas.getContext("2d");

await document.fonts.load('32px "Inter"');
ctx.font = '32px "Inter"';
ctx.fillText("Hello", 20, 50);
```

## 69: What are variable font axes and how do you set them in CSS?

Each axis is a named setting, such as `wght`, `wdth`, `slnt`, `ital` or `opsz`. The easiest way is the matching named property: `font-weight`, `font-stretch`, `font-style` and `font-optical-sizing`. For axes that have no named property, or to set a custom axis, use `font-variation-settings` with the axis tag and a value.

```css
.headline {
  font-weight: 640;
  font-variation-settings:
    "wdth" 85,
    "slnt" -6;
}
```

Use `font-variation-settings` sparingly, because it overrides the named properties for the whole element and is harder to maintain.

## 70: How do you make weight fluid with a variable font?

Because a variable font accepts any value in its range, you can use weights between the named steps, such as 650 for a heading or 350 for light body copy. Keep the weight range in the `@font-face` rule in sync with the values you use, so the browser does not clamp values outside the declared range.

```css
@font-face {
  font-family: "Inter";
  src: url("/fonts/inter-var.woff2") format("woff2");
  font-weight: 100 900;
}

h1 {
  font-weight: 650;
}

.lead {
  font-weight: 350;
}
```

## 71: How does clamp() help with fluid typography?

`clamp(min, preferred, max)` gives a value that grows with the viewport but stays between a minimum and a maximum. The preferred value is usually a mix of `rem` and `vw`, so the size can scale smoothly between two breakpoints without media queries.

```css
h1 {
  font-size: clamp(2rem, 1.2rem + 3vw, 3.5rem);
}
```

## 72: How do you calculate a clamp() value between two sizes?

Pick a minimum size at a minimum viewport width, and a maximum size at a maximum viewport width. The slope is `(maxSize - minSize) / (maxViewport - minViewport)`, and the intercept is `minSize - slope * minViewport`. Put the intercept in `rem` and the slope in `vw`.

For example, go from 16px at 320px to 20px at 1280px. The slope is 4 / 960, which is about 0.4167vw. The intercept is 16px minus 0.4167 percent of 320px, which is about 14.667px, or 0.9167rem. The result is `clamp(1rem, 0.9167rem + 0.4167vw, 1.25rem)`.

## 73: Why is a fluid font size that uses only vw a problem?

If the font size uses only `vw`, such as `font-size: 4vw`, the text does not respond to the user's browser zoom or default font size. Users who need bigger text can end up with text that is still small. WCAG 1.4.4 (Resize Text) expects text to scale up to 200 percent. Always add a `rem` term to the preferred value so the size still grows with user settings.

## 74: What is a modular type scale?

A modular type scale is a set of font sizes made by multiplying a base size by a fixed ratio, such as 1.25 or 1.333, each step. For example, with a base of 1rem and a ratio of 1.25, the sizes are 1, 1.25, 1.5625, 1.953 and so on. Teams use a scale to keep headings, body text and captions in clear proportion. You can store the scale as CSS custom properties.

```css
:root {
  --step-0: 1rem;
  --step-1: 1.25rem;
  --step-2: 1.5625rem;
  --step-3: 1.953rem;
}
```

## 75: What line-height should you use for body text and headings?

Body text usually works well with a line height of about 1.5, which helps reading across many lines. Headings look better with a tighter line height, often between 1.1 and 1.3, because large text has more space above and below each letter. Use unitless values so the line height scales with each element's font size.

## 76: What is a good line length for reading?

A common guideline is 45 to 75 characters per line, with about 65 as a target for body text. You set this with `max-width` in `ch` units, which is based on the width of the "0" character in the current font. Longer lines make it hard for readers to find the next line, and very short lines break up reading.

```css
article p {
  max-width: 65ch;
}
```

## 77: What do text-wrap: balance and text-wrap: pretty do?

`text-wrap: balance` makes the lines of a short block, such as a heading, about the same length. This avoids a single word on the last line. `text-wrap: pretty` avoids short last lines in paragraphs without changing the rest of the text. Use `balance` for headings and `pretty` for body text. Both are available in current browsers, and older browsers ignore them.

```css
h1,
h2 {
  text-wrap: balance;
}

p {
  text-wrap: pretty;
}
```

## 78: How do you handle the text box for vertical spacing?

Line height adds space above and below each line, so the box around a heading includes space that is not visible. The `text-box` shorthand, with `text-box-trim` and `text-box-edge`, removes that space from the start and end of a block, so the edges line up with the cap height and the baseline. It is supported in recent Chromium and Safari. Firefox support is limited, so use it as an enhancement and keep normal margins as a fallback.

```css
h1 {
  text-box: trim-both cap alphabetic;
}
```

## 79: How do you make a font look tidy on a dark background?

Light text on a dark background can look heavier and wider than the same text in dark on light. Many designers reduce the font weight a little and increase the letter spacing a small amount in dark mode. Check the contrast ratio too, because WCAG requires 4.5 to 1 for normal text and 3 to 1 for large text.

## 80: What is -webkit-font-smoothing and is it standard?

`-webkit-font-smoothing: antialiased` changes how text is smoothed on macOS. It makes light text on dark backgrounds look thinner. It is not part of the CSS standard, and it only works on macOS in WebKit and Blink. Many teams still use it, but it should not be relied on for layout or accessibility.

## 81: What is font-feature-settings and how is it different from font-variant?

`font-feature-settings` takes an OpenType feature tag, such as `"smcp"` for small caps, with a value. It is low level and overrides other settings. `font-variant-*` properties, such as `font-variant-caps` and `font-variant-numeric`, name the feature for you. Prefer `font-variant-*` when it exists, and use `font-feature-settings` only for features that have no named property.

```css
.small-caps {
  font-variant-caps: all-small-caps;
}

.fraction {
  font-feature-settings: "frac" 1;
}
```

## 82: How do you load a font from a third-party host efficiently?

Add a `preconnect` hint for the font host, so the browser opens the connection early. Google Fonts, for example, needs a preconnect to `fonts.gstatic.com` with `crossorigin`. Only add the hint for hosts that serve a font on the first screen, because each open connection uses resources and an unused hint wastes effort.

```html
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
```

## 83: What are the benefits of self-hosting fonts compared with a third-party host?

Self-hosting removes an extra DNS lookup and connection, and it lets you set your own cache headers, pick the exact subset and keep the font under your control. It also stops sending visitor IP addresses to the font host, which helps with privacy rules in some countries. Third-party caches are less useful than they once were, because browsers now partition caches by site.

## 84: How should you set cache headers for font files?

Fonts that have a hashed file name, such as `inter-latin.4f2a9c.woff2`, can be cached for a long time. Use `Cache-Control: public, max-age=31536000, immutable`. When you update the font, the file name changes, so visitors get the new file. Fonts without a hash need a shorter cache time, because an update would not reach visitors that have the old copy.

## 85: Why must a font server send CORS headers?

Browsers fetch fonts in CORS mode, so a font served from another origin needs an `Access-Control-Allow-Origin` header that allows the page's origin. Without it, the browser blocks the font and shows the fallback. Same-origin fonts do not need the header, but they still need the `crossorigin` attribute on preloads, as explained earlier.

## 86: How does a Content Security Policy affect web fonts?

Fonts follow the `font-src` directive, not `style-src` or `img-src`. If you use a third-party host for fonts and your policy does not list it under `font-src`, the browser blocks the font. A common policy is `font-src 'self' https://fonts.gstatic.com`. Self-hosted fonts only need `'self'`.

## 87: How do you measure the layout shift caused by web fonts?

Use the Layout Instability API. A `PerformanceObserver` for `layout-shift` entries reports shifts with their score. Entries that have `hadRecentInput` set to true come from user actions, so you can skip them.

```js
let cumulativeShift = 0;

new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    if (!entry.hadRecentInput) {
      cumulativeShift += entry.value;
    }
  }
  console.log("CLS so far:", cumulativeShift);
}).observe({ type: "layout-shift", buffered: true });
```

To see which element moved because of a font swap, look at the `sources` array on each entry.

## 88: How do you test how a page looks while fonts load?

Use the Network panel in Chrome DevTools and set throttling to Slow 3G or a custom profile. Then reload the page and watch the text. You can also block the font request in DevTools, which shows the fallback look. In Playwright, route font requests to a delayed response. Test both the first visit and a repeat visit, because the cache changes the timing.

## 89: What is the Font Loading API's FontFace status property?

Each `FontFace` has a `status` property with the value `unloaded`, `loading`, `loaded` or `error`. Use it to check the current state of one face without waiting for an event. For example, you can check `inter.status === "loaded"` before you show a component that depends on the font.

## 90: How do you show a font with a timeout in JavaScript?

Use `Promise.race` between `document.fonts.load()` and a timer. If the timer wins, keep the fallback and let the font load in the background. Store the result in a class on the document so CSS can react to it.

```js
const timeout = new Promise((resolve) => setTimeout(resolve, 3000));

await Promise.race([document.fonts.load('1rem "Inter"'), timeout]);
document.documentElement.classList.add("fonts-ready");
```

Keep in mind that the font may still finish after the timer, so the class may be added late.

## 91: What happens if you call FontFace.load() twice?

The second call returns the same promise as the first, because the font only downloads once. It is safe to call `load()` more than once. The promise resolves to the same `FontFace` object, or rejects if the download failed. The `status` value is `error` after a failure, and a new `FontFace` object is needed to try again.

## 92: What is the Local Font Access API?

The Local Font Access API lets a page read the list of fonts installed on the user's device, with the user's permission. You call `window.queryLocalFonts()`. It is available in Chromium-based browsers and needs a user gesture or permission. Use it for design tools that need the user's fonts, not for normal text, because it exposes information that can identify the user.

## 93: What are the common ways to use an icon font with accessibility in mind?

If you must use an icon font, mark the decorative icon with `aria-hidden="true"` so screen readers skip it, and put visible or hidden text next to it for the meaning. Avoid using the private use area character as the only label. For interactive icons, give the button an accessible name with `aria-label` or visible text.

## 94: How do you use a font in an email or a PDF?

Email clients support only a small set of fonts reliably, and most do not load `@font-face` at all. Use web-safe stacks in emails, or images for the brand text. For PDFs, the generator must embed the font, and many libraries will embed only the glyphs used in the document. Check the license, because some licenses forbid embedding in documents.

## 95: What is the default font for a button or input?

Browsers do not inherit `font-family` for form controls by default. Buttons, inputs, selects and textareas use the system font with a smaller size. You fix this with a rule that sets the font inheritance for those elements.

```css
button,
input,
select,
textarea {
  font: inherit;
}
```

## 96: How do you use font-size-adjust?

`font-size-adjust` sets the font size based on the x-height of the font, so text in different fonts looks the same size. You give a ratio, such as `font-size-adjust: 0.5`, and the browser scales the font to match. It is a good tool for keeping a fallback font visually close to the web font. Check the current support tables before you rely on it, because support has changed over time.

## 97: What does the font-face descriptor "tech()" do?

The `tech()` function is part of the CSS Fonts Level 4 draft and lets a source say which font technologies it needs, such as `variations`, `color-COLRv1` or `palettes`. The browser skips sources that do not support the listed technology. It is useful when a color font or a variable font has a fallback file for older browsers. Support is still limited, so provide a regular source too.

## 98: What is the difference between preload and prefetch for fonts?

`rel="preload"` fetches a resource that the current page needs soon, with high priority. `rel="prefetch"` fetches a resource that a later navigation might need, at low priority and when the browser is idle. For a font used on the current page, use preload. Prefetch is for a font on the next page of a flow, such as a checkout step, and it does not help the first paint.

## 99: What is the difference between a web font and a system font for printing?

On a screen, the browser can use a web font as soon as it loads. For printing, the browser must have the font ready before the print dialog starts. Wait for `document.fonts.ready` before printing, or use a print stylesheet that depends only on fonts you embed. Otherwise the printed page may use fallback fonts.

```js
await document.fonts.ready;
window.print();
```

## 100: How do you choose between a system font stack and a web font?

Use a system font stack when speed and zero download cost matter most, such as in an app shell, a docs site or a tool that many visitors open on different devices. Use a web font when the brand needs a fixed look, or when the design depends on specific metrics, weights or features. Consider the performance cost, the license and the privacy effect before you add a web font.

# Advanced Questions (101-150)

## 101: How does the browser choose a face from a font family?

The CSS Fonts spec describes a matching algorithm. The browser first filters faces by `font-stretch`, then by `font-style`, and then by `font-weight`. If the family has no exact match, it uses a fixed order: for a weight below 400, it looks at lighter weights first and then heavier ones, and for a weight above 500, it looks at heavier weights first. Knowing this helps you explain why a 450 weight can pick the 400 file and a 550 weight can pick the 600 file when you have no 500.

## 102: How do the font-display periods work internally?

Each font display setting defines a block period and a swap period. During the block period, text is invisible if the font is not loaded. During the swap period, the browser shows the fallback, and it swaps to the web font when it arrives. After the swap period ends, the browser keeps the fallback for the rest of the page view.

The values in the CSS Fonts spec are as follows:

- `block`: a block period of about 3 seconds, and an infinite swap period.
- `swap`: no block period, and an infinite swap period.
- `fallback`: a block period of about 100 milliseconds, and a swap period of about 3 seconds.
- `optional`: a block period of about 100 milliseconds, and no swap period.

Browsers can use their own rules for `auto`, and the spec allows some variation, so test in each browser you support.

## 103: Why do web fonts delay rendering, and how do you shorten the chain?

The font is found only after the browser parses the HTML, downloads the CSS, parses the `@font-face` rule and decides it needs the font. That creates a request chain: HTML, then CSS, then font. Each link adds a round trip. To shorten it, add a `preload` for the font in the HTML, or inline the `@font-face` rule for the critical font in a `style` element in the `head`. Preload works best when the font URL is known at build time.

## 104: How do you calculate size-adjust from glyph widths?

`size-adjust` is the ratio that makes the fallback's glyphs as wide as the web font's glyphs. A simple way is to measure the average width of a sample text in both fonts at the same size, then divide the web font's width by the fallback's width.

For example, if the sample text measures 92 units wide in the web font and 86 units wide in the fallback, `size-adjust` is 92 / 86, which is about 107 percent. Tools such as Capsize and fontaine do this with a fixed character set, and they also compute the vertical overrides.

## 105: Why does a preload sometimes download a font twice?

The browser matches a preload to a later request by URL and by request mode. If the URL differs, for example with a different query string or a different path after a rebuild, the preload is not used. If the preload lacks `crossorigin`, the mode differs, and the later request starts a new download. Both cases show a console warning that the preloaded resource was not used. Generate the preload and the `@font-face` URL from the same build value to avoid the mismatch.

## 106: How do fonts behave in a server-rendered app with client-side navigation?

The server sends the HTML with the `@font-face` rules and preloads, so the first page has fonts from the start. After hydration, the app may add more fonts with the FontFace API. Those fonts are not in the server HTML, so they load later. Avoid adding the same font twice: check `document.fonts` for an existing face before you add a new one. Use `document.fonts.ready` in the app's startup code if a component needs the font to measure its text.

## 107: How does partitioned caching affect shared font CDNs?

Browsers now split the HTTP cache by the top-level site, so a font cached while visiting one site is not reused when a second site asks for the same URL. The old benefit of a shared public CDN, where many sites reused one cached Roboto file, is much smaller. Self-hosting or a font you control gives you better cache control, and you can set long cache times for files with hashed names.

## 108: How do you reduce a variable font by pinning or limiting an axis?

The fonttools `varLib.instancer` tool can fix an axis to one value, or limit it to a range. Pinning removes the axis, so the file gets smaller and is no longer variable on that axis. Limiting keeps the axis but narrows it.

```bash
# Pin the weight axis to 400
fonttools varLib.instancer Inter-VF.ttf wght=400 -o Inter-Regular.ttf

# Keep weights from 400 to 700 only
fonttools varLib.instancer Inter-VF.ttf wght=400:700 -o Inter-400-700.ttf
```

Run the instancer before the subsetting step, and convert the result to WOFF2 last.

## 109: Which font features can you remove when you subset for the web?

You can remove hinting, which is the instruction set that helps glyphs look right at small pixel sizes on some Windows and low-resolution systems. Many web font builds drop hinting, since modern browsers render well without it. You can also drop OpenType layout features you do not use, such as stylistic sets, and keep only `kern`, `liga`, `calt` or the features your design needs. In pyftsubset, use `--no-hinting` and `--layout-features` for this.

The trade-off is that removing features can change how text looks in some languages, so check the output with real content before you ship it.

## 110: What is the difference between CFF and TrueType outlines?

TrueType outlines use quadratic Bézier curves and are stored in `glyf` tables. CFF outlines, used in `.otf` files, use cubic Bézier curves in a compact format. Neither one is always smaller. A CFF file is often smaller for big character sets, and WOFF2 compression reduces the difference. The outline type affects rendering only slightly, but it matters for font tools that convert between formats.

## 111: How do color fonts work with CSS?

Color fonts store color glyphs in tables such as COLRv1, which lets one glyph use several colors and gradients. Browsers that support COLRv1 render the glyph in color. The `font-palette` property selects one of the palettes in the font, and `@font-palette-values` lets you define your own palette or override a named one.

```css
@font-palette-values --warm {
  font-family: "Icon Color";
  base-palette: 1;
  override-colors:
    0 #ff6b35,
    1 #ffd166;
}

.logo-text {
  font-family: "Icon Color";
  font-palette: --warm;
}
```

## 112: How does fetchpriority change font loading?

`fetchpriority` gives the browser a hint about how important a resource is. On a preload for the main font, `fetchpriority="high"` tells the browser to put the font ahead of less important requests. Use it for the one font that is on the first screen, because too many high-priority requests compete with each other and the benefit is lost.

```html
<link
  rel="preload"
  href="/fonts/inter-latin.woff2"
  as="font"
  type="font/woff2"
  crossorigin
  fetchpriority="high"
/>
```

## 113: How can HTTP headers preload fonts?

A `Link` header with `rel=preload` tells the browser about a resource before it reads the HTML. HTTP/2 and HTTP/3 servers can send `103 Early Hints` responses that carry these headers while the main response is still being prepared. This moves the font request earlier. The header needs the same `as`, `type` and `crossorigin` values as an HTML preload.

```
Link: </fonts/inter-latin.woff2>; rel=preload; as=font; type="font/woff2"; crossorigin
```

## 114: How do you diagnose a layout shift caused by a font swap?

Open the Performance panel or use a `layout-shift` observer and check each entry's `sources` list. The list shows the element that moved, with its previous and current rectangles. If the moved elements are text blocks that change height when the font loads, the cause is the font swap. Then compare the fallback and web font metrics, and check whether the swap happens after first paint.

## 115: A product page has a CLS of 0.2 caused by fonts. How do you fix it?

Start by confirming the cause with layout-shift sources. Next, define a fallback face with `size-adjust`, `ascent-override`, `descent-override` and `line-gap-override` so the fallback matches the web font. Preload the main font so it arrives early, and use `font-display: optional` for body text if the brand font is less critical. Last, retest with throttling and check that the shift is gone on both the first and repeat visits. Expect that some shift remains when the fallback is a different typeface with different letter shapes.

## 116: How does next/font handle fonts in Next.js?

The `next/font` module downloads Google Fonts at build time and serves them from your own domain, so the browser does not contact Google. It also generates a fallback `@font-face` with metric adjustments for supported fonts, which reduces layout shift. It handles preloading and the CSS variable output too. Local fonts can be loaded with `next/font/local`. The exact option names change between major versions, so check the current docs before you use them.

## 117: What is the risk of font-display: optional on a slow connection?

With `optional`, a slow first visit can keep the fallback font for the whole page view. The web font may still download and be cached, so the next visit uses it. This is a good trade-off for body text, but it can be confusing for a brand headline. Test on a slow profile and decide per role: display text usually needs `swap`, and body text can use `optional`.

## 118: How do you handle font loading in a single-page app with route changes?

Load the fonts for the app shell once at startup, and keep the `FontFaceSet` across routes. Do not add the same `FontFace` each time a route renders. If a new route needs a different font, load it with `document.fonts.load()` before you measure or paint text that depends on it. Use a shared promise so two components that ask for the same font do not start two downloads.

## 119: What happens to text when the browser zooms or changes the root font size?

Text that uses `rem` scales with the user's default font size, and `em` scales with its parent. Layout shifts can occur if a fixed-height container holds text that grows past its box. Avoid fixed heights for text blocks, and let the height grow with content. Test with a 200 percent zoom and with a larger default font size in the browser settings.

## 120: Why does text width differ across operating systems, and what does it mean for metric overrides?

Each platform rasterizes text differently. It uses its own hinting, subpixel positioning and gamma. This changes the rendered width of a line by small amounts. Metric overrides match the font's design metrics, not each platform's pixel output, so they reduce shift but cannot make two systems identical. Aim to keep the layout tolerant of a few pixels of difference, such as with flexible widths and wrapping.

## 121: How do you measure text width in JavaScript for truncation or layout?

You can use `canvas.measureText()`, which gives the advance width for a font string, or you can measure a DOM element with a `Range` and `getBoundingClientRect()`. The canvas method is faster and does not affect layout, but it needs the same font to be loaded, and it does not include CSS letter-spacing or kerning rules from the element. Wait for `document.fonts.load()` before you measure, and cache the results by font string and text, since measuring is still a cost.

```js
const ctx = document.createElement("canvas").getContext("2d");
await document.fonts.load('16px "Inter"');
ctx.font = '16px "Inter"';
const { width } = ctx.measureText("Hello world");
console.log(width);
```

## 122: How does text shaping differ between Latin and scripts like Arabic or Devanagari?

Shaping is the step that turns characters into glyphs, choosing contextual forms, ligatures and positions. Browsers use HarfBuzz for this. Arabic letters change shape depending on their neighbors, and Devanagari uses conjuncts and vowel signs that move around the base letter. A font with the right OpenType shaping tables renders these correctly, and a font without them can show broken text even when every glyph is present.

## 123: How does font fingerprinting relate to web fonts and system fonts?

Fingerprinting scripts can measure text in many fonts to see which ones the user has installed, and the result helps identify the device. Browsers limit this by reporting only a small set of system fonts and by isolating some measurements. Local Font Access exposes the installed list, which is why it requires permission. When you add web fonts, you add a file download, not a fingerprint, but a font list from the device is sensitive data.

## 124: What are the licensing issues when you embed a font in a desktop or mobile app?

A font license may allow web embedding but forbid embedding in an app, or it may limit the number of installs or devices. Some licenses restrict how a font can be bundled, subset or modified. The OFL allows bundling and subsetting, but a font that declares a Reserved Font Name requires modified versions to use a different name. Read the license for each use: the website, the native app and any PDF output may each need a different right.

## 125: How do you design a font loading policy for a design system?

Give each text role a clear policy. For example, the display font for headings uses `swap` with a preload and a tuned fallback, and body text uses `optional` with a fallback that matches metrics. Create one place in the codebase for the `@font-face` rules and the fallback values, and generate the metric values in the build. Document the policy so new components follow it, and test the most common pages with throttling and layout-shift checks.

## 126: How do you check that a fallback font is close enough to the web font?

Render the same page twice, once with the web font and once with the fallback forced on, and compare the layout. You can use Playwright to block the web font request and take a screenshot, then use a visual diff to find moved text. Check the line count of headings and paragraphs, the height of key blocks, and the layout-shift score on a slow profile. A good fallback keeps the line count the same and moves the content only a little.

## 127: How do container query units work with fluid type?

Container query units such as `cqi` (1 percent of the container's inline size) let a component size its text from its parent container rather than the viewport. The container needs `container-type: inline-size`, and the value must have a size. Without a size, the units resolve to zero or a fallback, so set a width on the container.

```css
.card {
  container-type: inline-size;
}

.card h2 {
  font-size: clamp(1.25rem, 0.75rem + 4cqi, 2rem);
}
```

## 128: What do WCAG text spacing requirements mean for typography?

WCAG 1.4.12 (Text Spacing) says that content must not break when users override the text spacing. The override sets line height to at least 1.5 times the font size, paragraph spacing to 2 times the font size, letter spacing to 0.12 times, and word spacing to 0.16 times. Designs should avoid fixed heights and absolute positions for text, so the content still fits when the user changes the spacing.

## 129: Why does iOS zoom in on inputs with small fonts?

Safari on iOS zooms into a form field when the font size of the focused input is below 16px. The zoom makes the page harder to use, and it can shift the layout. The usual fix is to set the input's font size to at least 16px. Avoid fixing this by disabling user zoom, because that breaks accessibility.

```css
input,
select,
textarea {
  font-size: 1rem; /* 16px with the default root font size */
}
```

## 130: What is text-size-adjust and when do you use it?

`text-size-adjust` controls whether mobile browsers may enlarge text after an orientation change or on some layouts. Browsers can scale text up to fit their idea of readable size. Setting `text-size-adjust: 100%` stops the browser from changing the size. The property is standard, and `-webkit-text-size-adjust` is the older prefixed name for WebKit. Use it with care, since it can override a user's preference.

## 131: How does the browser shape and cache glyphs for rendering?

The browser maps text to glyph IDs, runs shaping to set positions, and then rasterizes the glyphs at the needed size. It keeps a glyph cache, so the same letter at the same size and font is drawn from the cache. Changing the font, size or subpixel position can create new cache entries. Frequent font changes can make rendering costlier, especially in animations, so animate transforms rather than font sizes.

## 132: How do fonts load inside an SVG?

An inline SVG in the page uses the page's fonts, so `@font-face` and preloads work as usual. An SVG loaded through an `img` element runs in a restricted mode. It cannot load external fonts or other resources, so text in that SVG uses system fonts or fonts embedded in the SVG file. Plan the SVG's fonts before you decide between inline and `img`.

## 133: What is a font's risk when it comes from a user upload?

Font parsers are a common source of security bugs, because font files have complex binary structures. Browsers run an OpenType Sanitizer before they use a font, and a server that accepts user fonts should do the same. Serve user fonts from a separate domain with no cookies, restrict their types, limit the size, and run conversion or subsetting in a sandboxed process.

## 134: How do emoji fallbacks work in a font stack?

Emoji are usually in a color font that the operating system provides, such as Apple Color Emoji on macOS and iOS, Segoe UI Emoji on Windows and Noto Color Emoji on many Linux systems. If your stack does not list an emoji font, the browser may still pick one, but the look can be inconsistent. Add the common emoji family names at the end of the stack, before the generic family, so emoji look right across systems.

```css
body {
  font-family:
    "Inter", "Apple Color Emoji", "Segoe UI Emoji", "Noto Color Emoji",
    sans-serif;
}
```

## 135: How do you handle font loading in a service worker?

A service worker can cache font files with Cache Storage, so repeat visits and offline use get the font without a network request. A common pattern is cache-first for hashed font files, since they never change. For a font URL that might change, use stale-while-revalidate. Make sure the font responses include the CORS headers, because the service worker returns the same response the page would have received.

## 136: What is the FontFaceObserver library, and what replaces it?

FontFaceObserver is a small library that wraps the font loading check, using timers and a test element to detect when a font is ready. Before the Font Loading API was widely available, it was a common choice. Today, `document.fonts.load()` and the `FontFace` object give the same information without the timer. Use the native API in new projects and remove the library when you refactor old code.

## 137: How do you choose between many static fonts and one variable font?

Count the styles you use. If you need only regular and bold, two static files may be smaller than a variable file that covers the full range. If you use many weights, italics and widths, a variable file usually wins, since it replaces many files and allows intermediate values. Check the file sizes after subsetting, because the variable file may be larger before subsetting. Use the instancer to pin unused axes.

## 138: How do you audit how many font files a page downloads?

Open the Network panel and filter by the Font type, then count the requests and their sizes. In code, `performance.getEntriesByType("resource")` returns entries with an `initiatorType` and a `name`, and you can filter for `.woff2` URLs. Set a budget, such as one or two font files for the first view, and check it in CI with a test that loads the page and counts the font entries.

```js
const fontRequests = performance
  .getEntriesByType("resource")
  .filter((entry) => /\.(woff2?|ttf|otf)$/i.test(entry.name));

console.log(
  fontRequests.length,
  fontRequests.map((e) => e.name),
);
```

## 139: How do you test that the font stack works on a page that has no web font loaded?

Force the fallback by blocking the font URLs in the test browser, then check that the text is readable, the layout holds and no critical content is hidden. Also check the case where the font loads late, to see whether the swap changes the layout. Include both checks in automated visual tests, so a change to the fallback values does not break the page silently.

## 140: How does a hydration mismatch relate to fonts?

Text that changes between the server and the client can cause a hydration mismatch if the component measures text or reads a font state during render. Avoid reading `document.fonts` state during the first render on the server. Wait until the client has mounted, then read the font status in an effect, and keep the first client render the same as the server render.

## 141: How would you handle fonts on a marketing site that serves Chinese, Japanese and Korean content?

CJK fonts are very large, often several megabytes each, because they cover thousands of glyphs. Shipping one file for the whole set is too costly. Split the font by language with separate files, or use a family designed for web subsetting that splits into many small slices with `unicode-range`. Many teams also use the system CJK fonts for body text, since each operating system ships one, and keep a web font only for headings. Set the `lang` attribute on each block so the browser picks the right regional glyph forms.

## 142: What does the Lighthouse font-display audit check?

The Lighthouse audit "Ensure text remains visible during webfont load" looks at each `@font-face` rule and flags those without a `font-display` value. It is a way to catch a block period that hides text for too long. The audit does not check the value you choose, so a value of `block` passes the audit but can still hide text. Set the value on purpose, and check the actual visible time with a slow profile.

## 143: Why is @import a poor way to load fonts?

When a stylesheet uses `@import` to load a CSS file that holds `@font-face` rules, the browser must first download the outer stylesheet, parse it, and then download the inner one. That adds a round trip before the font request starts. Use a `link` tag for the font stylesheet in the HTML, or preload the font file directly, so the request starts earlier.

## 144: How do you explain the cost of a brand font to a product manager?

Explain it in terms they can weigh. A brand font adds a file download, and on a slow mobile connection that file can delay the first visible text by a noticeable amount. It also adds a risk of layout shift if the fallback differs. The team can reduce both with subsetting, preloading and fallback metric matching, but each step takes engineering time. Give a number, such as the file size in kilobytes and the change in Largest Contentful Paint on a test device, so the decision is based on data.

## 145: Why can an icon or symbol font produce a flash on a repeat visit?

A cached font still needs to be parsed and used after it is read from the cache. If the page uses the font for text on the first screen and the browser has not yet built the font data, a short block or swap can still occur, even when no network request is made. Preloading and caching shorten this time, but they do not remove the parse step. Test repeat visits as well as first visits.

## 146: How does Server-Timing help with font performance analysis?

`Server-Timing` is a response header that lets a server report timing values to the browser, which can then show them in the Performance panel and the Resource Timing API. You can add a value for the font CDN's processing time, or for the time the server spent producing a subset. This helps you tell whether slow font loads come from your server, the network or the browser.

## 147: How do you add a new language to a site that uses a subset font?

Add the new Unicode ranges to the subset build, regenerate the font files, and add matching `@font-face` rules with `unicode-range` for the new script. Check that the new glyphs exist in the font, and that the fallback shows correct text if a glyph is missing. Update the offline cache list in the service worker, so the new file is cached, and test the new language on real devices.

## 148: Why do ligatures disappear when you add letter-spacing?

Browsers turn off optional ligatures, such as "fi" and "ffl", when the letter spacing is not zero, because a ligature would join letters that the spacing is meant to keep apart. The rule comes from the CSS Text spec. If you need the ligatures and the spacing, you can set `font-variant-ligatures` to the value you want, but the browser may still disable the ligatures, so check the result visually.

## 149: How do you structure typography design tokens so they work across platforms?

Keep the tokens as named roles, such as `body-md` or `heading-lg`, and store each role's family, weight, size, line height and letter spacing as separate values. Use unitless line heights, and store sizes in `rem` so they follow the user's settings. Generate the platform output with a tool such as Style Dictionary, so the web CSS, the mobile values and the design tool all read from the same source. Keep the fallback values next to the font family, so a new platform gets the same fallback policy.

## 150: What is your default font strategy for a new content site?

Start with a system font stack for body text, since it has no download cost and matches the device. Add one variable web font for the brand headings if the design needs it. Self-host and subset the font to the Latin range, preload it, set `font-display: swap` for headings and `optional` for body text if layout stability matters more, and tune a fallback with matching metrics. Measure the result with real devices and a slow network, and remove any font that does not earn its download cost.
