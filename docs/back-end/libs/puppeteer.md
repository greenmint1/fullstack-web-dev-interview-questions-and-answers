# Puppeteer Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 Puppeteer interview questions and answers: 50 easy, 50 moderate and 50 advanced. The answers target Puppeteer 26 for Node.js (26.0.0 is the latest release on npm at the time of writing), with notes where the older v24 and v25 code looks different. Code examples use JavaScript and Node.js with ES modules, since Puppeteer 25 and later ship as ESM only.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Puppeteer?](#1-what-is-puppeteer)
- [2: What is the difference between puppeteer and puppeteer-core?](#2-what-is-the-difference-between-puppeteer-and-puppeteer-core)
- [3: How do you install Puppeteer and what Node.js version does it need?](#3-how-do-you-install-puppeteer-and-what-nodejs-version-does-it-need)
- [4: How do you launch a browser with Puppeteer?](#4-how-do-you-launch-a-browser-with-puppeteer)
- [5: How do you open a new page and go to a URL?](#5-how-do-you-open-a-new-page-and-go-to-a-url)
- [6: What does headless mode mean in Puppeteer?](#6-what-does-headless-mode-mean-in-puppeteer)
- [7: Why should you close the browser when you are finished?](#7-why-should-you-close-the-browser-when-you-are-finished)
- [8: What is the difference between browser.close and browser.disconnect?](#8-what-is-the-difference-between-browserclose-and-browserdisconnect)
- [9: How do you read the HTML of a page?](#9-how-do-you-read-the-html-of-a-page)
- [10: How do you read the title and URL of a page?](#10-how-do-you-read-the-title-and-url-of-a-page)
- [11: What does the waitUntil option in page.goto control?](#11-what-does-the-waituntil-option-in-pagegoto-control)
- [12: How do you take a screenshot?](#12-how-do-you-take-a-screenshot)
- [13: How do you save a page as a PDF?](#13-how-do-you-save-a-page-as-a-pdf)
- [14: How do you run JavaScript inside the page?](#14-how-do-you-run-javascript-inside-the-page)
- [15: Why does page.evaluate not see my Node.js variables?](#15-why-does-pageevaluate-not-see-my-nodejs-variables)
- [16: How do you type text and press keys?](#16-how-do-you-type-text-and-press-keys)
- [17: How do you click an element?](#17-how-do-you-click-an-element)
- [18: How do you choose an option in a select element?](#18-how-do-you-choose-an-option-in-a-select-element)
- [19: What is the difference between page.$ and page.$$?](#19-what-is-the-difference-between-page-and-page)
- [20: What is page.locator and why should you use it?](#20-what-is-pagelocator-and-why-should-you-use-it)
- [21: Which selector formats does Puppeteer support?](#21-which-selector-formats-does-puppeteer-support)
- [22: How do you set the viewport size?](#22-how-do-you-set-the-viewport-size)
- [23: How do you change the user agent?](#23-how-do-you-change-the-user-agent)
- [24: Which browser does Puppeteer use by default?](#24-which-browser-does-puppeteer-use-by-default)
- [25: How do you wait for a fixed amount of time?](#25-how-do-you-wait-for-a-fixed-amount-of-time)
- [26: What is the difference between a browser and a page?](#26-what-is-the-difference-between-a-browser-and-a-page)
- [27: How do you add HTTP headers to every request from a page?](#27-how-do-you-add-http-headers-to-every-request-from-a-page)
- [28: How do you see console output from the page in Node.js?](#28-how-do-you-see-console-output-from-the-page-in-nodejs)
- [29: How do you catch errors thrown by page JavaScript?](#29-how-do-you-catch-errors-thrown-by-page-javascript)
- [30: What events does a Puppeteer page emit?](#30-what-events-does-a-puppeteer-page-emit)
- [31: How do you handle a JavaScript alert or confirm dialog?](#31-how-do-you-handle-a-javascript-alert-or-confirm-dialog)
- [32: How do you upload a file to a file input?](#32-how-do-you-upload-a-file-to-a-file-input)
- [33: How do you read the text of one element?](#33-how-do-you-read-the-text-of-one-element)
- [34: What is the difference between $eval and $$eval?](#34-what-is-the-difference-between-eval-and-eval)
- [35: How do you wait for an element to appear?](#35-how-do-you-wait-for-an-element-to-appear)
- [36: How do you wait for a locator to be ready?](#36-how-do-you-wait-for-a-locator-to-be-ready)
- [37: What is an ElementHandle?](#37-what-is-an-elementhandle)
- [38: What is a JSHandle?](#38-what-is-a-jshandle)
- [39: How do you pass values into page.evaluate?](#39-how-do-you-pass-values-into-pageevaluate)
- [40: Can page.evaluate return a DOM element to Node.js?](#40-can-pageevaluate-return-a-dom-element-to-nodejs)
- [41: How do you set a cookie?](#41-how-do-you-set-a-cookie)
- [42: How do you read cookies from a page?](#42-how-do-you-read-cookies-from-a-page)
- [43: How do you emulate a mobile device?](#43-how-do-you-emulate-a-mobile-device)
- [44: What is the default timeout in Puppeteer?](#44-what-is-the-default-timeout-in-puppeteer)
- [45: How do you change the default timeout for one page?](#45-how-do-you-change-the-default-timeout-for-one-page)
- [46: How do you run a Puppeteer script?](#46-how-do-you-run-a-puppeteer-script)
- [47: How do you check whether an element exists without an error?](#47-how-do-you-check-whether-an-element-exists-without-an-error)
- [48: What does the ::-p-text selector do?](#48-what-does-the--p-text-selector-do)
- [49: How do you scroll an element into view?](#49-how-do-you-scroll-an-element-into-view)
- [50: How do you go back and forward in the browser history?](#50-how-do-you-go-back-and-forward-in-the-browser-history)

### Moderate Questions (51-100)

- [51: How do you wait for a navigation that a click starts?](#51-how-do-you-wait-for-a-navigation-that-a-click-starts)
- [52: Why are locators more reliable than element handles?](#52-why-are-locators-more-reliable-than-element-handles)
- [53: What do locator.filter and locator.map do?](#53-what-do-locatorfilter-and-locatormap-do)
- [54: How do you set a timeout for one locator?](#54-how-do-you-set-a-timeout-for-one-locator)
- [55: How do you wait for a condition in the page?](#55-how-do-you-wait-for-a-condition-in-the-page)
- [56: What does page.waitForNetworkIdle do?](#56-what-does-pagewaitfornetworkidle-do)
- [57: What is the difference between networkidle0 and networkidle2?](#57-what-is-the-difference-between-networkidle0-and-networkidle2)
- [58: How do you block images and fonts to make a page load faster?](#58-how-do-you-block-images-and-fonts-to-make-a-page-load-faster)
- [59: How do you mock an API response in a test?](#59-how-do-you-mock-an-api-response-in-a-test)
- [60: How do you change headers or the body of a request?](#60-how-do-you-change-headers-or-the-body-of-a-request)
- [61: How do you read the body of a response?](#61-how-do-you-read-the-body-of-a-response)
- [62: How do you wait for one specific request or response?](#62-how-do-you-wait-for-one-specific-request-or-response)
- [63: How do you call Node.js code from the page?](#63-how-do-you-call-nodejs-code-from-the-page)
- [64: What does page.evaluateOnNewDocument do?](#64-what-does-pageevaluateonnewdocument-do)
- [65: How do you create an isolated browser context?](#65-how-do-you-create-an-isolated-browser-context)
- [66: When would you use the default browser context?](#66-when-would-you-use-the-default-browser-context)
- [67: Which PDF options are useful?](#67-which-pdf-options-are-useful)
- [68: How do you take a screenshot of one element?](#68-how-do-you-take-a-screenshot-of-one-element)
- [69: When should you use JPEG instead of PNG for screenshots?](#69-when-should-you-use-jpeg-instead-of-png-for-screenshots)
- [70: What does headless: 'shell' do?](#70-what-does-headless-shell-do)
- [71: What is the difference between the new headless mode and the old one?](#71-what-is-the-difference-between-the-new-headless-mode-and-the-old-one)
- [72: How do you connect to a Chrome that is already running?](#72-how-do-you-connect-to-a-chrome-that-is-already-running)
- [73: What is the difference between browserURL and browserWSEndpoint?](#73-what-is-the-difference-between-browserurl-and-browserwsendpoint)
- [74: When do you need the --no-sandbox flag?](#74-when-do-you-need-the---no-sandbox-flag)
- [75: How do you keep a logged-in session between runs?](#75-how-do-you-keep-a-logged-in-session-between-runs)
- [76: How do you use a system Chrome with puppeteer-core?](#76-how-do-you-use-a-system-chrome-with-puppeteer-core)
- [77: How do you debug a flaky script locally?](#77-how-do-you-debug-a-flaky-script-locally)
- [78: What does a TimeoutError mean in Puppeteer?](#78-what-does-a-timeouterror-mean-in-puppeteer)
- [79: How do you see the console messages from the page when a test fails?](#79-how-do-you-see-the-console-messages-from-the-page-when-a-test-fails)
- [80: How do you read the arguments of a console message?](#80-how-do-you-read-the-arguments-of-a-console-message)
- [81: How do you handle a link that opens a new tab?](#81-how-do-you-handle-a-link-that-opens-a-new-tab)
- [82: How do you work with iframes?](#82-how-do-you-work-with-iframes)
- [83: Do CSS selectors work inside shadow DOM?](#83-do-css-selectors-work-inside-shadow-dom)
- [84: How do you match an element by its accessible name?](#84-how-do-you-match-an-element-by-its-accessible-name)
- [85: How do you replace page.$x in current code?](#85-how-do-you-replace-pagex-in-current-code)
- [86: How do you drag and drop with Puppeteer?](#86-how-do-you-drag-and-drop-with-puppeteer)
- [87: How do you press a key combination such as Ctrl plus A?](#87-how-do-you-press-a-key-combination-such-as-ctrl-plus-a)
- [88: How do you hover over an element to show a menu?](#88-how-do-you-hover-over-an-element-to-show-a-menu)
- [89: How do you use an HTTP or SOCKS proxy?](#89-how-do-you-use-an-http-or-socks-proxy)
- [90: How do you run Puppeteer tests with the Node.js test runner?](#90-how-do-you-run-puppeteer-tests-with-the-nodejs-test-runner)
- [91: How do you run many pages in parallel?](#91-how-do-you-run-many-pages-in-parallel)
- [92: How do you stop a long running scraper from leaking memory?](#92-how-do-you-stop-a-long-running-scraper-from-leaking-memory)
- [93: How do you retry a flaky step?](#93-how-do-you-retry-a-flaky-step)
- [94: How do you read localStorage from a page?](#94-how-do-you-read-localstorage-from-a-page)
- [95: How do you click at fixed screen coordinates?](#95-how-do-you-click-at-fixed-screen-coordinates)
- [96: How do you measure page performance numbers?](#96-how-do-you-measure-page-performance-numbers)
- [97: How do you collect JavaScript code coverage?](#97-how-do-you-collect-javascript-code-coverage)
- [98: How do you emulate a slow network?](#98-how-do-you-emulate-a-slow-network)
- [99: How do you set a value on a date or range input?](#99-how-do-you-set-a-value-on-a-date-or-range-input)
- [100: What is a good way to organize Puppeteer code in a project?](#100-what-is-a-good-way-to-organize-puppeteer-code-in-a-project)

### Advanced Questions (101-150)

- [101: How does Puppeteer talk to Chrome?](#101-how-does-puppeteer-talk-to-chrome)
- [102: How does Puppeteer support Firefox?](#102-how-does-puppeteer-support-firefox)
- [103: Why would Chrome and Firefox tests behave differently in Puppeteer?](#103-why-would-chrome-and-firefox-tests-behave-differently-in-puppeteer)
- [104: How does Puppeteer find or download the browser binary?](#104-how-does-puppeteer-find-or-download-the-browser-binary)
- [105: What is the object model in Puppeteer?](#105-what-is-the-object-model-in-puppeteer)
- [106: Where does page.evaluate run, and why does it matter?](#106-where-does-pageevaluate-run-and-why-does-it-matter)
- [107: What does Puppeteer need to serialize when you pass values to evaluate?](#107-what-does-puppeteer-need-to-serialize-when-you-pass-values-to-evaluate)
- [108: Why can ElementHandle objects cause memory problems?](#108-why-can-elementhandle-objects-cause-memory-problems)
- [109: What is explicit resource management in Puppeteer?](#109-what-is-explicit-resource-management-in-puppeteer)
- [110: What checks does a Locator action make before it acts?](#110-what-checks-does-a-locator-action-make-before-it-acts)
- [111: How do locator timeouts and retries work?](#111-how-do-locator-timeouts-and-retries-work)
- [112: What race conditions do Puppeteer scripts commonly hit?](#112-what-race-conditions-do-puppeteer-scripts-commonly-hit)
- [113: How does request interception affect performance?](#113-how-does-request-interception-affect-performance)
- [114: How do you design a resilient scraper?](#114-how-do-you-design-a-resilient-scraper)
- [115: How do you scale Puppeteer to many jobs?](#115-how-do-you-scale-puppeteer-to-many-jobs)
- [116: How do you run Puppeteer in AWS Lambda?](#116-how-do-you-run-puppeteer-in-aws-lambda)
- [117: What should a Puppeteer Dockerfile include?](#117-what-should-a-puppeteer-dockerfile-include)
- [118: What causes zombie Chrome processes, and how do you prevent them?](#118-what-causes-zombie-chrome-processes-and-how-do-you-prevent-them)
- [119: What are the security risks when Puppeteer opens untrusted pages?](#119-what-are-the-security-risks-when-puppeteer-opens-untrusted-pages)
- [120: Why should you protect the remote debugging port?](#120-why-should-you-protect-the-remote-debugging-port)
- [121: How do you handle cookies and tokens safely in a scraper?](#121-how-do-you-handle-cookies-and-tokens-safely-in-a-scraper)
- [122: How do you send a raw CDP command?](#122-how-do-you-send-a-raw-cdp-command)
- [123: How do you record a trace of page activity?](#123-how-do-you-record-a-trace-of-page-activity)
- [124: How do you find out why a page is using too much memory?](#124-how-do-you-find-out-why-a-page-is-using-too-much-memory)
- [125: Why can a stable test still fail on a different machine?](#125-why-can-a-stable-test-still-fail-on-a-different-machine)
- [126: How do you run Puppeteer in a way that respects a site's rules?](#126-how-do-you-run-puppeteer-in-a-way-that-respects-a-sites-rules)
- [127: Is it legal to scrape a website with Puppeteer?](#127-is-it-legal-to-scrape-a-website-with-puppeteer)
- [128: Is using a stealth plugin to avoid bot detection acceptable?](#128-is-using-a-stealth-plugin-to-avoid-bot-detection-acceptable)
- [129: How should a scraper handle CAPTCHAs?](#129-how-should-a-scraper-handle-captchas)
- [130: What is the main architectural difference between Puppeteer and Playwright?](#130-what-is-the-main-architectural-difference-between-puppeteer-and-playwright)
- [131: How do Puppeteer and Playwright compare on locators and waiting?](#131-how-do-puppeteer-and-playwright-compare-on-locators-and-waiting)
- [132: How do Puppeteer and Playwright compare on browser support?](#132-how-do-puppeteer-and-playwright-compare-on-browser-support)
- [133: How do Puppeteer and Playwright compare on the test runner?](#133-how-do-puppeteer-and-playwright-compare-on-the-test-runner)
- [134: How do Puppeteer and Playwright compare on the browser binaries?](#134-how-do-puppeteer-and-playwright-compare-on-the-browser-binaries)
- [135: When would you choose Puppeteer over Playwright?](#135-when-would-you-choose-puppeteer-over-playwright)
- [136: When would you choose Playwright over Puppeteer?](#136-when-would-you-choose-playwright-over-puppeteer)
- [137: How do you migrate a test suite from Puppeteer to Playwright?](#137-how-do-you-migrate-a-test-suite-from-puppeteer-to-playwright)
- [138: How do you upgrade Puppeteer across a major version?](#138-how-do-you-upgrade-puppeteer-across-a-major-version)
- [139: Which Puppeteer APIs were removed, and what replaces them?](#139-which-puppeteer-apis-were-removed-and-what-replaces-them)
- [140: Why does Puppeteer 25 require ESM?](#140-why-does-puppeteer-25-require-esm)
- [141: Design question: how would you build a price monitor that checks 500 product pages a day?](#141-design-question-how-would-you-build-a-price-monitor-that-checks-500-product-pages-a-day)
- [142: A CI test passes locally but fails often in CI. How do you debug it?](#142-a-ci-test-passes-locally-but-fails-often-in-ci-how-do-you-debug-it)
- [143: How do you test a login flow that uses two-factor authentication?](#143-how-do-you-test-a-login-flow-that-uses-two-factor-authentication)
- [144: A Puppeteer script works on your laptop, but a PDF is missing fonts on the server. What do you check?](#144-a-puppeteer-script-works-on-your-laptop-but-a-pdf-is-missing-fonts-on-the-server-what-do-you-check)
- [145: How do you tell when a single page app has finished rendering?](#145-how-do-you-tell-when-a-single-page-app-has-finished-rendering)
- [146: How do you mock a third-party API for a whole test suite?](#146-how-do-you-mock-a-third-party-api-for-a-whole-test-suite)
- [147: How do you separate scraping logic from browser lifecycle code?](#147-how-do-you-separate-scraping-logic-from-browser-lifecycle-code)
- [148: How do you handle errors from the browser process itself?](#148-how-do-you-handle-errors-from-the-browser-process-itself)
- [149: How do you log what a Puppeteer job did so you can debug it later?](#149-how-do-you-log-what-a-puppeteer-job-did-so-you-can-debug-it-later)
- [150: How do you keep a Puppeteer project working as Chrome and Puppeteer change?](#150-how-do-you-keep-a-puppeteer-project-working-as-chrome-and-puppeteer-change)

---

# Easy Questions (1-50)

## 1: What is Puppeteer?

Puppeteer is a Node.js library that controls a browser through the Chrome DevTools Protocol. You use it to open pages, click buttons, fill forms, read the DOM, take screenshots, make PDFs and run JavaScript inside a page. It is often used for end-to-end tests, scraping, and automating repetitive browser work. It drives Chrome and Chromium by default and can drive Firefox through WebDriver BiDi.

## 2: What is the difference between puppeteer and puppeteer-core?

The `puppeteer` package installs Puppeteer and downloads a matching build of Chrome for Testing when you run `npm install`. The `puppeteer-core` package is the same library without the browser download. Use `puppeteer-core` when you already have a Chrome install, when you run in a constrained environment such as a Lambda function, or when you want to control the exact browser binary. With `puppeteer-core` you must pass an `executablePath` when you launch.

```javascript
import puppeteer from "puppeteer-core";

const browser = await puppeteer.launch({
  executablePath: "/usr/bin/google-chrome",
});
```

## 3: How do you install Puppeteer and what Node.js version does it need?

Run `npm install puppeteer` in your project. Puppeteer 26 requires Node.js 22.12 or newer, according to its `engines` field. Puppeteer 25 and later are ESM only, so use `import` syntax in your files, set `"type": "module"` in `package.json`, or use the `.mjs` extension.

## 4: How do you launch a browser with Puppeteer?

Call `puppeteer.launch()`. It returns a `Browser` object. Headless mode is on by default.

```javascript
import puppeteer from "puppeteer";

const browser = await puppeteer.launch();
const page = await browser.newPage();
await page.goto("https://example.com");
await browser.close();
```

## 5: How do you open a new page and go to a URL?

Create a page with `browser.newPage()`, then call `page.goto(url)`. `goto` resolves when the navigation reaches the default `waitUntil` state, which is `load`. You can pass another value such as `domcontentloaded`.

```javascript
const page = await browser.newPage();
await page.goto("https://example.com", { waitUntil: "domcontentloaded" });
```

## 6: What does headless mode mean in Puppeteer?

Headless mode runs the browser without a visible window. It is faster and works on servers and in CI, where there is no display. Puppeteer runs headless by default. Pass `headless: false` when you want to watch the browser while you debug a script.

## 7: Why should you close the browser when you are finished?

Each browser is a set of operating system processes. If the script exits without closing it, those processes can keep running and use memory. Close the browser in a `finally` block so the close runs even when an error is thrown.

```javascript
const browser = await puppeteer.launch();
try {
  const page = await browser.newPage();
  await page.goto("https://example.com");
} finally {
  await browser.close();
}
```

## 8: What is the difference between browser.close and browser.disconnect?

`browser.close()` shuts down the browser process that Puppeteer launched. `browser.disconnect()` only drops the connection from your script and leaves the browser running. Use `disconnect` when you attached to a browser that someone else started, for example with `puppeteer.connect()`.

## 9: How do you read the HTML of a page?

Call `page.content()`. It returns the current DOM serialized as an HTML string, including changes made by JavaScript after the page loaded.

```javascript
const html = await page.content();
```

## 10: How do you read the title and URL of a page?

Use `await page.title()` for the document title and `page.url()` for the current address. `url()` is synchronous and returns the last known URL.

## 11: What does the waitUntil option in page.goto control?

It tells Puppeteer when a navigation counts as finished. Common values are `load` (the default, after the load event), `domcontentloaded` (after the HTML is parsed), `networkidle0` (no network connections for 500 ms) and `networkidle2` (no more than two network connections for 500 ms). Single page apps often need a selector or a function wait after `goto` instead of a network idle state.

## 12: How do you take a screenshot?

Call `page.screenshot()`. Pass a `path` to save a file. Set `fullPage: true` to capture the whole scrollable page.

```javascript
await page.screenshot({ path: "home.png", fullPage: true });
```

## 13: How do you save a page as a PDF?

Call `page.pdf()`. Set `format` (for example `'A4'`) and `printBackground: true` to keep background colors. PDF generation works only in headless mode.

```javascript
await page.pdf({ path: "report.pdf", format: "A4", printBackground: true });
```

## 14: How do you run JavaScript inside the page?

Use `page.evaluate(fn, ...args)`. The function runs in the browser page context, not in Node.js, so it cannot use Node variables or modules unless you pass them as arguments. The return value is copied back to Node.js.

```javascript
const title = await page.evaluate(() => document.title);
```

## 15: Why does page.evaluate not see my Node.js variables?

The function is serialized and sent to the browser. Closures do not survive that step. Pass values explicitly as extra arguments instead.

```javascript
const selector = "h1";
const text = await page.evaluate((sel) => {
  return document.querySelector(sel)?.textContent ?? null;
}, selector);
```

## 16: How do you type text and press keys?

Use `locator.fill(text)` to set the value of an input in one call. Use `page.keyboard.type(text)` to type one key at a time, and `page.keyboard.press('Enter')` to press a single key. `fill` is usually more reliable for form fields.

## 17: How do you click an element?

Create a locator and call `click()` on it. The locator waits until the element is visible, stable and enabled before it clicks.

```javascript
await page.locator('button[type="submit"]').click();
```

## 18: How do you choose an option in a select element?

Call `page.select(selector, ...values)`. The values match the `value` attribute of the options. It returns the values that were selected.

```javascript
await page.select("select#country", "NL");
```

## 19: What is the difference between page.$ and page.$$?

`page.$(selector)` returns the first matching `ElementHandle`, or `null` if nothing matches. `page.$$(selector)` returns an array of all matching handles. Both return handles that point to live DOM nodes, so you must use them while the node still exists.

## 20: What is page.locator and why should you use it?

`page.locator(selector)` returns a `Locator`. It describes how to find an element but does not find it right away. Each action on a locator searches again and waits for the element, so it is less likely to fail with stale or missing nodes than a handle from `page.$`. Prefer locators for clicks, fills and reads in new code.

## 21: Which selector formats does Puppeteer support?

Plain CSS selectors work by default. Puppeteer also adds custom selector handlers with a `::-p-` prefix. Examples are `::-p-text(Save)` to match by text, `::-p-aria(Submit)` to match by accessible name and role, and `::-p-xpath(//button)` for XPath. They work with `page.locator`, `page.$` and `page.waitForSelector`.

## 22: How do you set the viewport size?

Call `page.setViewport({ width, height, deviceScaleFactor })`. Set it before you take a screenshot if the layout depends on width, since the default viewport is 800 by 600 pixels.

```javascript
await page.setViewport({ width: 1280, height: 800 });
```

## 23: How do you change the user agent?

Call `page.setUserAgent(userAgentString)` before you navigate. Changing the user agent does not change how the browser behaves otherwise, so do not use it to hide automation from sites you do not have permission to access.

## 24: Which browser does Puppeteer use by default?

With the `puppeteer` package, the default is a Chrome for Testing build that Puppeteer downloads into a local cache. The version matches the release you installed. You can point Puppeteer at a different binary with the `executablePath` launch option or the `PUPPETEER_EXECUTABLE_PATH` environment variable.

## 25: How do you wait for a fixed amount of time?

Use a plain `setTimeout` promise. `page.waitForTimeout()` was removed in Puppeteer 22 and later, so older examples that call it will fail.

```javascript
await new Promise((resolve) => setTimeout(resolve, 500));
```

Fixed waits make scripts slow and flaky. Prefer waiting for a selector or a condition.

## 26: What is the difference between a browser and a page?

A browser is the whole browser process. A page is one tab inside it. One browser can have many pages, and each page has its own DOM, JavaScript context and navigation history.

## 27: How do you add HTTP headers to every request from a page?

Call `page.setExtraHTTPHeaders({ 'Accept-Language': 'en-US' })`. The headers are sent with every request the page makes after the call.

## 28: How do you see console output from the page in Node.js?

Listen for the `console` event on the page. The message object gives you `msg.type()` and `msg.text()`.

```javascript
page.on("console", (msg) => {
  console.log(`[page ${msg.type()}] ${msg.text()}`);
});
```

## 29: How do you catch errors thrown by page JavaScript?

Listen for the `pageerror` event. It gives you the uncaught error. Errors from failed requests show up as `requestfailed` events on the page instead.

## 30: What events does a Puppeteer page emit?

Common events include `request`, `response`, `requestfinished`, `requestfailed`, `console`, `dialog`, `load`, `domcontentloaded`, `framenavigated`, `popup` and `pageerror`. Use `page.on(name, handler)` to subscribe, and `page.off(name, handler)` to remove the handler.

## 31: How do you handle a JavaScript alert or confirm dialog?

Listen for the `dialog` event. The dialog object has `accept()` and `dismiss()` methods. If you do not handle a dialog, the page can get stuck until the script times out.

```javascript
page.on("dialog", async (dialog) => {
  await dialog.accept();
});
```

## 32: How do you upload a file to a file input?

Get the input as an element handle and call `uploadFile` with one or more absolute paths. The input must be a real `<input type="file">` element.

```javascript
const input = await page.$('input[type="file"]');
await input.uploadFile("/absolute/path/to/photo.jpg");
```

## 33: How do you read the text of one element?

Use `page.$eval(selector, fn)`. It runs the function on the first matching element and returns the result. It throws if nothing matches.

```javascript
const heading = await page.$eval("h1", (el) => el.textContent.trim());
```

## 34: What is the difference between $eval and $$eval?

`$eval` runs a function on the first matching element. `$$eval` runs a function on an array of all matching elements and returns the function's result for the whole array. Use `$$eval` to collect a list of values in one round trip.

```javascript
const links = await page.$$eval("a", (anchors) => anchors.map((a) => a.href));
```

## 35: How do you wait for an element to appear?

Call `page.waitForSelector(selector)`. It resolves with the element handle once the element is attached to the DOM. Add `{ visible: true }` to wait until it is also visible.

```javascript
await page.waitForSelector("#results", { visible: true });
```

## 36: How do you wait for a locator to be ready?

Call `locator.wait()`. It waits until the element is found and passes the actionability checks, then returns an element handle. Most of the time you do not need to call it, because actions on the locator already wait.

## 37: What is an ElementHandle?

An `ElementHandle` is a reference to one DOM node in the page. It is created by `page.$`, `page.$$` and similar calls. It keeps the node alive in the browser until you dispose it, so long lived handles can leak memory. Locators are usually a better choice for new code.

## 38: What is a JSHandle?

A `JSHandle` is a reference to any JavaScript object in the page, not only a DOM node. Use `page.evaluateHandle(fn)` to create one. Use `handle.jsonValue()` to copy its value back to Node.js.

## 39: How do you pass values into page.evaluate?

Add them as extra arguments after the function. They are serialized and passed to the page function in the same order.

```javascript
const count = await page.evaluate((min) => {
  return document.querySelectorAll("li").length >= min;
}, 3);
```

## 40: Can page.evaluate return a DOM element to Node.js?

No. DOM nodes cannot be copied to Node.js, so returning one does not give you a usable element. Return plain data such as strings, numbers or arrays instead. If you need to keep a reference to the node, use `page.evaluateHandle` and get back an `ElementHandle` or `JSHandle`.

## 41: How do you set a cookie?

Call `page.setCookie({ name, value, domain })`. You can pass several cookie objects in one call. The domain must match the site you want the cookie for.

```javascript
await page.setCookie({
  name: "session",
  value: "abc123",
  domain: "example.com",
});
```

## 42: How do you read cookies from a page?

Call `page.cookies()`. It returns the cookies that apply to the current page URL. Pass URLs as arguments to read cookies for other sites.

## 43: How do you emulate a mobile device?

Use `page.emulate(device)` with an entry from `KnownDevices`. The device sets the viewport, user agent and touch support together.

```javascript
import puppeteer, { KnownDevices } from "puppeteer";

const iPhone = KnownDevices["iPhone 13"];
await page.emulate(iPhone);
```

## 44: What is the default timeout in Puppeteer?

Navigation and wait functions time out after 30 seconds by default. You can change the default for the page with `page.setDefaultTimeout(ms)` and the navigation default with `page.setDefaultNavigationTimeout(ms)`. You can also pass a `timeout` option to a single call.

## 45: How do you change the default timeout for one page?

Call `page.setDefaultTimeout(60_000)` for waits and actions, or `page.setDefaultNavigationTimeout(60_000)` for navigations. Both apply only to that page.

## 46: How do you run a Puppeteer script?

Save the code in a file such as `scrape.mjs` and run `node scrape.mjs`. If you use the `.js` extension, set `"type": "module"` in `package.json`. Puppeteer 25 and later do not support `require()`.

## 47: How do you check whether an element exists without an error?

Use `page.$(selector)` and check whether the result is `null`. For a locator, you can wait with a short timeout and catch the `TimeoutError` if the element does not show up.

```javascript
const button = await page.$("#cookie-accept");
if (button) {
  await button.click();
}
```

## 48: What does the ::-p-text selector do?

`::-p-text(...)` matches elements by their text content. It is useful when the element has no good id or class. For example, `page.locator('::-p-text(Sign in)').click()` clicks an element whose text is "Sign in". Check the selector docs for the exact matching rules before you rely on them for exact text.

## 49: How do you scroll an element into view?

Call `locator.scroll()` or `elementHandle.scrollIntoView()`. Locator actions also scroll the target into the viewport when needed, so you usually do not have to call it yourself.

## 50: How do you go back and forward in the browser history?

Call `page.goBack()` and `page.goForward()`. Each method returns the response of the page that loads, or `null` when there is no history entry to move to.

---

# Moderate Questions (51-100)

## 51: How do you wait for a navigation that a click starts?

Start the wait before the click, and run both in parallel with `Promise.all`. If you click first, the navigation can finish before you start listening.

```javascript
await Promise.all([
  page.waitForNavigation({ waitUntil: "load" }),
  page.locator("a.next-page").click(),
]);
```

## 52: Why are locators more reliable than element handles?

A handle points to one DOM node. If the page re-renders, the node is replaced and the handle becomes stale. A locator stores the selector and looks up the element again on every action, and it waits for the element to be ready. That makes it the better choice for pages that update often.

## 53: What do locator.filter and locator.map do?

`filter` keeps only the elements that match a predicate, and `map` transforms each element. Both return a new locator, so you can chain them. They are useful for picking one row out of a list.

```javascript
const row = page
  .locator("tr")
  .filter((el) => el.textContent.includes("Invoice 42"));
await row.locator("button.download").click();
```

## 54: How do you set a timeout for one locator?

Call `locator.setTimeout(ms)`. It returns a new locator that uses that timeout. It is cleaner than passing a timeout to every call when one step is known to be slow.

## 55: How do you wait for a condition in the page?

Use `page.waitForFunction(fn, options, ...args)`. The function runs in the page repeatedly until it returns a truthy value. Use the `polling` option to control how often it runs, such as `'raf'` or a number of milliseconds.

```javascript
await page.waitForFunction(
  () => {
    return document.querySelectorAll(".card").length >= 10;
  },
  { timeout: 10_000 },
);
```

## 56: What does page.waitForNetworkIdle do?

It resolves after the page has had no network activity for a set time. It is handy for single page apps that load data after the first render. Use a selector or a function wait when you know exactly what you need, since network idle can be fooled by polling requests.

## 57: What is the difference between networkidle0 and networkidle2?

Both are checked after the page has been quiet for 500 ms. `networkidle0` requires zero open network connections. `networkidle2` allows up to two open connections, which helps with pages that keep a long poll or analytics connection open.

## 58: How do you block images and fonts to make a page load faster?

Turn on request interception, then abort requests by type. Each request is paused until you call `continue`, `abort` or `respond`, so always answer every request.

```javascript
await page.setRequestInterception(true);
page.on("request", (request) => {
  const type = request.resourceType();
  if (type === "image" || type === "font") {
    request.abort();
  } else {
    request.continue();
  }
});
```

## 59: How do you mock an API response in a test?

Intercept the request and call `request.respond()` with the status, headers and body you want. The real server is never contacted for that request.

```javascript
page.on("request", (request) => {
  if (request.url().endsWith("/api/user")) {
    request.respond({
      status: 200,
      contentType: "application/json",
      body: JSON.stringify({ name: "Test user" }),
    });
  } else {
    request.continue();
  }
});
```

## 60: How do you change headers or the body of a request?

Call `request.continue()` with overrides. You can pass `headers`, `method`, `postData` and `url`. Overrides apply only to the request you continue.

## 61: How do you read the body of a response?

Listen for the `response` event. Call `response.json()` or `response.text()` for the body, and `response.status()` for the status code. Read the body only for responses your test needs, since large bodies use memory.

```javascript
page.on("response", async (response) => {
  if (response.url().includes("/api/orders")) {
    const data = await response.json();
    console.log(data.length);
  }
});
```

## 62: How do you wait for one specific request or response?

Use `page.waitForRequest(urlOrPredicate)` or `page.waitForResponse(urlOrPredicate)`. Start the wait before you trigger the request, and run both in parallel with the action.

```javascript
const [response] = await Promise.all([
  page.waitForResponse((res) => res.url().includes("/api/search")),
  page.locator("#search-button").click(),
]);
```

## 63: How do you call Node.js code from the page?

Use `page.exposeFunction(name, fn)`. The page can then call `window[name]` and get a promise for the result. Use it for small bridges, such as logging or reading a value from a server. Keep the exposed function small, because every call crosses the process boundary.

## 64: What does page.evaluateOnNewDocument do?

It registers a script that runs in every new document before the page's own scripts run. Use it to stub browser APIs or set a value that the page reads at startup, such as a fake clock for tests.

```javascript
await page.evaluateOnNewDocument(() => {
  window.__featureFlag = true;
});
```

## 65: How do you create an isolated browser context?

Call `browser.createBrowserContext()`. Each context has its own cookies, local storage and cache, but they share the browser process. Open pages in the context with `context.newPage()`, and close the context when you are done.

```javascript
const context = await browser.createBrowserContext();
const page = await context.newPage();
// ... run the test ...
await context.close();
```

## 66: When would you use the default browser context?

`browser.defaultBrowserContext()` is the context that exists when the browser starts. Pages opened with `browser.newPage()` use it. Use a separate context when you need a clean session per test or per user.

## 67: Which PDF options are useful?

`format` sets the paper size, `landscape` switches orientation, `printBackground` keeps colors and images, `margin` sets the page margins, and `displayHeaderFooter` with `headerTemplate` and `footerTemplate` adds headers and footers. Use `preferCSSPageSize: true` when the page's CSS sets the size with `@page`.

## 68: How do you take a screenshot of one element?

Call `screenshot()` on the locator or element handle. It captures only the element's bounding box. Use `clip` on `page.screenshot` when you need a fixed rectangle of the page.

```javascript
await page.locator("#chart").screenshot({ path: "chart.png" });
```

## 69: When should you use JPEG instead of PNG for screenshots?

Use PNG when you need lossless output, such as for visual diffs. Use JPEG with a `quality` option when you care more about file size, such as for previews. JPEG does not support transparency.

## 70: What does headless: 'shell' do?

It starts `chrome-headless-shell`, a smaller build of Chrome that runs the old headless mode. It is faster and uses less memory for automation that does not need the full Chrome feature set. Use `headless: true` when you need the full browser behavior, such as extensions or some rendering details.

```javascript
const browser = await puppeteer.launch({ headless: "shell" });
```

## 71: What is the difference between the new headless mode and the old one?

Since Puppeteer 22, `headless: true` runs Chrome's new headless mode, which uses the same rendering code as headed Chrome. The old headless mode lives in the separate `chrome-headless-shell` binary, and Puppeteer selects it with `headless: 'shell'`. Pages can render slightly differently between the two, so check your screenshots when you switch.

## 72: How do you connect to a Chrome that is already running?

Start Chrome with `--remote-debugging-port=9222`, then call `puppeteer.connect({ browserURL: 'http://127.0.0.1:9222' })`. Puppeteer attaches to the running browser and does not launch a new one.

## 73: What is the difference between browserURL and browserWSEndpoint?

`browserURL` is the HTTP address of the debugging endpoint, and Puppeteer looks up the WebSocket address from it. `browserWSEndpoint` is the full WebSocket URL. Use the WebSocket form when you already have the exact address, for example from a remote browser service that gives you one.

## 74: When do you need the --no-sandbox flag?

Chrome's sandbox needs kernel features that are often missing in Docker containers and some CI runners. Adding `--no-sandbox` turns it off. Only do this when the environment is trusted, because the sandbox protects you when a page is hostile. Prefer running the container with the right privileges or a non-root user.

```javascript
const browser = await puppeteer.launch({
  args: ["--no-sandbox", "--disable-setuid-sandbox"],
});
```

## 75: How do you keep a logged-in session between runs?

Set `userDataDir` in the launch options to a folder. Chrome stores cookies and local storage there, so the next launch starts logged in. Use a separate folder for each account, and keep it out of source control.

## 76: How do you use a system Chrome with puppeteer-core?

Set `executablePath` to the full path of the Chrome binary. The path differs by operating system, so read it from an environment variable such as `PUPPETEER_EXECUTABLE_PATH` in production code.

## 77: How do you debug a flaky script locally?

Run with `headless: false` and `slowMo` so you can watch each step. Log the page's console and failed requests. Take a screenshot at the point of failure, and check whether the locator actually matches the element you expect.

## 78: What does a TimeoutError mean in Puppeteer?

It means a wait, navigation or action did not finish before its timeout. The usual causes are a selector that does not match, an element hidden behind another element, a navigation that never ends, or an earlier step that failed silently. Check the selector and the page state at that point before raising the timeout.

## 79: How do you see the console messages from the page when a test fails?

Subscribe to the `console` event before you navigate, and store the messages in an array. Print the array in the failure handler. Subscribing after `goto` misses anything logged during the load.

## 80: How do you read the arguments of a console message?

Use `msg.args()`, which returns `JSHandle` objects. Call `jsonValue()` on each one to get the value back in Node.js. The text form from `msg.text()` is simpler, but it loses object structure.

## 81: How do you handle a link that opens a new tab?

Listen for the `popup` event on the page, or for `targetcreated` on the browser. Each new tab is a new `Page` object, so you must call `waitForSelector` or a locator on that new page, not on the old one.

```javascript
const [popup] = await Promise.all([
  new Promise((resolve) => page.once("popup", resolve)),
  page.locator('a[target="_blank"]').click(),
]);
await popup.waitForNetworkIdle();
```

## 82: How do you work with iframes?

Use `page.frames()` to list them, or `page.mainFrame()` for the top frame. Frames have their own `locator`, `$` and `evaluate` methods. Find the frame by its name or URL, then query inside it.

```javascript
const frame = page.frames().find((f) => f.url().includes("checkout"));
await frame.locator('input[name="card"]').fill("4242 4242 4242 4242");
```

## 83: Do CSS selectors work inside shadow DOM?

Yes, for open shadow roots. Puppeteer's CSS selectors pierce open shadow roots by default. Closed shadow roots cannot be reached by normal selectors, and you need the page's own code or a different approach to reach them.

## 84: How do you match an element by its accessible name?

Use `::-p-aria(name)` with the accessible name. It matches the name that assistive technology gives the element, so it works when the markup has no good id. Check the selector docs for the bracket form if you need to filter by role as well.

```javascript
await page.locator("::-p-aria(Submit order)").click();
```

## 85: How do you replace page.$x in current code?

`page.$x` was removed. Use an XPath selector with the `::-p-xpath` prefix instead. `page.$$('::-p-xpath(//button[@type="submit"])')` returns the same kind of handles as the old call.

```javascript
const buttons = await page.$$('::-p-xpath(//button[@type="submit"])');
```

## 86: How do you drag and drop with Puppeteer?

Use the mouse methods on `page.mouse`. Move to the start point, call `down()`, move to the end point, then call `up()`. Some drag targets need several small moves to start the drag, so add intermediate steps if nothing happens.

```javascript
await page.mouse.move(100, 200);
await page.mouse.down();
await page.mouse.move(400, 200, { steps: 10 });
await page.mouse.up();
```

## 87: How do you press a key combination such as Ctrl plus A?

Hold the modifier with `page.keyboard.down('Control')`, press the key with `press('KeyA')`, then release the modifier with `page.keyboard.up('Control')`. Use `Meta` instead of `Control` on macOS.

## 88: How do you hover over an element to show a menu?

Call `locator.hover()`. Then wait for the menu with a locator or `waitForSelector`. The menu may close if the pointer moves away, so do the next action right after the hover.

## 89: How do you use an HTTP or SOCKS proxy?

Pass `--proxy-server=host:port` in `args` when you launch. For a proxy that needs a login, call `page.authenticate({ username, password })` before you navigate.

```javascript
const browser = await puppeteer.launch({
  args: ["--proxy-server=http://proxy.example.com:8080"],
});
const page = await browser.newPage();
await page.authenticate({ username: "user", password: "secret" });
```

## 90: How do you run Puppeteer tests with the Node.js test runner?

Use `node:test` with `before` and `after` hooks. Launch the browser in `before`, open a fresh page in `beforeEach`, and close the page or context in `afterEach`. Keep the browser open for the whole file, since starting Chrome is slow.

## 91: How do you run many pages in parallel?

Use one browser with several pages, or several browser contexts. Limit how many run at once with a small queue or a package such as `p-limit`. Each Chrome page uses memory, so the right limit depends on the machine and the sites you visit.

## 92: How do you stop a long running scraper from leaking memory?

Close pages and contexts after each job, remove event listeners you no longer need with `page.off`, and drop references to old handles. Restart the browser after a set number of jobs as a safety net. Watch the memory of the Chrome processes, not only of Node.js.

## 93: How do you retry a flaky step?

Wrap the step in a helper with a limited number of attempts and a short delay between them. Retry only errors you expect, such as `TimeoutError`, and do not retry on a bad selector, since it will fail every time.

```javascript
async function withRetry(fn, attempts = 3) {
  let lastError;
  for (let i = 1; i <= attempts; i++) {
    try {
      return await fn();
    } catch (error) {
      lastError = error;
    }
  }
  throw lastError;
}
```

## 94: How do you read localStorage from a page?

Use `page.evaluate(() => localStorage.getItem('key'))`. Storage is per origin, so you must be on the page's domain first. Writing it works the same way with `setItem`.

## 95: How do you click at fixed screen coordinates?

Call `page.mouse.click(x, y)`. It works without a selector, but the layout must be stable and the viewport size must match the coordinates you measured. Prefer locators, since coordinates break when the layout shifts.

## 96: How do you measure page performance numbers?

Call `page.metrics()` for counters such as `JSHeapUsedSize`, `Nodes` and `TaskDuration`. For timing data, read `performance.getEntriesByType('navigation')` through `page.evaluate`. For full traces, use the tracing API with `page.tracing.start()` and `page.tracing.stop()`.

## 97: How do you collect JavaScript code coverage?

Use `page.coverage.startJSCoverage()` before navigating, then `stopJSCoverage()` after the page is done. The result lists each script with the ranges that ran. Use the same approach with `startCSSCoverage()` for stylesheets.

## 98: How do you emulate a slow network?

Call `page.emulateNetworkConditions({ download, upload, latency })` with values in bytes per second and milliseconds. Use `page.emulateNetworkConditions(null)` to turn it off. It is useful for checking loading states and timeouts.

## 99: How do you set a value on a date or range input?

Use `locator.fill()` with the value format the input expects, such as `2026-12-09` for a date. For range inputs, `fill` may not trigger the page's listeners, so set the value with `evaluate` and dispatch an `input` event.

## 100: What is a good way to organize Puppeteer code in a project?

Keep browser launch and shutdown in one module. Put page actions in small functions that take a `page` argument, such as `login(page, user)`. Keep selectors in one place so a page change only needs one edit. Test the functions against a local copy of the page when you can.

---

# Advanced Questions (101-150)

## 101: How does Puppeteer talk to Chrome?

Puppeteer sends commands over a WebSocket connection using the Chrome DevTools Protocol (CDP). Each command has an id and a method name such as `Page.navigate`, and Chrome replies with a result or an error. Events such as network requests come back over the same connection. Launching Chrome starts it with a debugging port, and Puppeteer connects to that port.

## 102: How does Puppeteer support Firefox?

Firefox support uses WebDriver BiDi, a W3C standard protocol. Puppeteer's `launch` accepts `browser: 'firefox'`, and the default protocol for Firefox is `webDriverBiDi`. Because Chrome and Firefox speak different protocols, some APIs behave differently or are missing for Firefox, so check the compatibility table before you rely on a feature in both.

## 103: Why would Chrome and Firefox tests behave differently in Puppeteer?

The browsers have different rendering engines, different default settings, and different protocol support. Some CDP-only features, such as certain tracing and coverage calls, may not exist for Firefox. Timing can also differ. Run the same suite on both browsers in CI and treat any gap as a known difference, not a bug in your code.

## 104: How does Puppeteer find or download the browser binary?

The `puppeteer` package uses `@puppeteer/browsers` to download a matching Chrome for Testing build into a cache folder. You can move that cache with `PUPPETEER_CACHE_DIR`. Set `PUPPETEER_SKIP_CHROME_DOWNLOAD` to skip the download during install, for example in a Docker build that copies in a browser on its own.

## 105: What is the object model in Puppeteer?

A `Browser` owns one or more `BrowserContext` objects. Each context owns `Page` objects, one per tab. A page has a main `Frame` plus child frames. Each `Target` is a page, worker or other browser target. A `CDPSession` is a low level connection to one target. Events flow from the browser to the matching object.

## 106: Where does page.evaluate run, and why does it matter?

It runs in the page's main JavaScript world, which means the page's own scripts can see and change anything it touches. Puppeteer's selector and handle code runs in a separate isolated world, so the page cannot easily break it. Keep this in mind when you patch a global variable from your script, because the page can see the change.

## 107: What does Puppeteer need to serialize when you pass values to evaluate?

Arguments and return values are copied through JSON-like serialization. Functions, DOM nodes, and objects with cycles cannot be copied as they are. Return plain data, or keep a handle and read a value from it later.

## 108: Why can ElementHandle objects cause memory problems?

Each handle keeps a reference in the browser that stops the node from being garbage collected. Handles from a loop that never disposes them grow the browser's memory use over time. Dispose handles you no longer need with `handle.dispose()`, or use explicit resource management with `await using`, which Puppeteer supports since version 25.4.

## 109: What is explicit resource management in Puppeteer?

It uses the JavaScript `using` and `await using` syntax to dispose a resource when the block ends. Puppeteer's handle and page objects support it, so the cleanup runs even when an error is thrown. It replaces many manual `dispose` and `finally` blocks.

## 110: What checks does a Locator action make before it acts?

Before a click or fill, the locator waits for the element to be attached, visible, stable (its bounding box stops moving), enabled, and in the viewport. Each check can be turned off or changed with methods such as `setWaitForStableBoundingBox`, `setWaitForEnabled`, `setEnsureElementIsInTheViewport` and `setVisibility`. Turning checks off makes scripts faster but more fragile.

## 111: How do locator timeouts and retries work?

A locator action retries the lookup and the checks until the timeout ends. Each attempt is short, so a slow element is caught as soon as it appears. If the timeout passes, the call throws `TimeoutError`. The timeout is set per locator with `setTimeout`, or per page with `setDefaultTimeout`.

## 112: What race conditions do Puppeteer scripts commonly hit?

The usual one is a navigation or response that finishes before the listener is attached. Another is a click that starts a request, followed by a check that runs too early. Start listeners before the trigger and await them together. A third is a reading of the DOM taken before the page finished rendering.

## 113: How does request interception affect performance?

Every intercepted request waits for your code to answer it, so a slow handler slows the page. Keep the handler synchronous when you can, avoid network calls inside it, and only turn on interception when you need it. Requests that you do not intercept still flow normally, but turning interception on for all requests adds a round trip for each one.

## 114: How do you design a resilient scraper?

Respect the site's rules, add delays with jitter, and cap concurrency per domain. Retry transient failures with exponential backoff. Save partial results so a crash does not lose the whole run. Log the URL, the step, and a screenshot for each failure so you can debug later.

## 115: How do you scale Puppeteer to many jobs?

Start with one browser and many contexts or pages, then add more browser processes when CPU or memory limits are reached. A common design is a pool of browser workers behind a queue. Each worker recycles its browser after a set number of jobs. Measure memory per page on your target sites, since heavy pages can use far more than a blank one.

## 116: How do you run Puppeteer in AWS Lambda?

Use `puppeteer-core` with a Chromium build made for Lambda, such as the `@sparticuz/chromium` package. Pass its `executablePath()` and its recommended `args` to `launch`. Lambda gives you a small writable folder at `/tmp` and a limited package size, so keep the bundle small and give the function enough memory, since memory also sets the CPU share. Reuse the browser across invocations to avoid a slow cold start.

```javascript
import chromium from "@sparticuz/chromium";
import puppeteer from "puppeteer-core";

const browser = await puppeteer.launch({
  args: chromium.args,
  executablePath: await chromium.executablePath(),
  headless: true,
});
```

Check the package's README for the current options, since they change between releases.

## 117: What should a Puppeteer Dockerfile include?

Use a base image that already has the browser's shared libraries, or install them with the package manager. Run as a non-root user, and set `ipc: host` or `--disable-dev-shm-usage` so Chrome does not run out of shared memory. Add an init process such as `tini` or the `--init` flag so zombie Chrome processes are reaped. Keep `PUPPETEER_SKIP_CHROME_DOWNLOAD` set when the browser is installed another way.

## 118: What causes zombie Chrome processes, and how do you prevent them?

They happen when the Node.js process exits or crashes without closing the browser, or when the browser's parent process is not reaped. Close the browser in a `finally` block. On `SIGTERM` and `SIGINT`, close the browser before the process exits. Run under an init process in containers.

## 119: What are the security risks when Puppeteer opens untrusted pages?

A malicious page can try to exploit the browser or reach internal network addresses. Keep the sandbox on when you can, run the browser as a non-root user, and block requests to private IP ranges if the script loads user-supplied URLs. Do not reuse a profile that holds sessions for other accounts.

## 120: Why should you protect the remote debugging port?

Anyone who can reach the debugging port can control the browser, read its cookies and run code in its pages. Bind it to `127.0.0.1` or a private network, and do not expose it to the internet. Use an authenticated gateway when a remote browser service needs to be reached from outside.

## 121: How do you handle cookies and tokens safely in a scraper?

Store them in a secret store or an encrypted file, not in source control or plain logs. Use a separate profile per account. Delete them when the job ends if you do not need to keep the session.

## 122: How do you send a raw CDP command?

Create a session with `page.createCDPSession()`, then call `client.send(method, params)`. Listen for protocol events with `client.on(eventName, handler)`. Use this for features that have no high level method, but keep in mind that raw commands can break across Chrome versions.

```javascript
const client = await page.createCDPSession();
await client.send("Emulation.setCPUThrottlingRate", { rate: 4 });
```

## 123: How do you record a trace of page activity?

Start tracing with `page.tracing.start({ path })` before the work you want to record, and stop it with `page.tracing.stop()`. Open the file in the Chrome DevTools performance panel. Recent versions also accept a `bufferSize` option to control memory use.

## 124: How do you find out why a page is using too much memory?

Call `page.metrics()` at several points and compare `JSHeapUsedSize` and `Nodes`. Look for growing counts of DOM nodes after navigations. For details, take a heap snapshot through a CDP session with the `HeapProfiler` domain.

## 125: Why can a stable test still fail on a different machine?

Fonts, screen size, time zone, language, GPU settings and network speed all differ between machines. Fix the viewport, locale and timezone in the test, use the same browser build in CI, and keep animation off when you take screenshots. Compare images with a tolerance instead of an exact match.

## 126: How do you run Puppeteer in a way that respects a site's rules?

Read the site's terms of service and its `robots.txt` file, and follow the rules that apply to your use. Identify your client honestly with a contact address in the user agent when the site asks for one. Rate limit requests per domain, cache results you already have, and stop when the site returns errors that ask you to slow down.

## 127: Is it legal to scrape a website with Puppeteer?

It depends on the site, the data, the country and what you do with the data. Some sites forbid automated access in their terms. Personal data can fall under privacy laws such as GDPR. Public data is not automatically free to reuse. Ask a lawyer for anything involving personal data or a commercial product, and prefer an official API when one exists.

## 128: Is using a stealth plugin to avoid bot detection acceptable?

Using a plugin to hide automation from a site that does not allow automated access is a problem, even when the technique works. It can break the site's terms and it hides your traffic from the operator. Use a bot-detection bypass only where the site owner has agreed, and do not use one to get around access controls.

## 129: How should a scraper handle CAPTCHAs?

Do not build a system that solves CAPTCHAs to get past a site's access control. If a CAPTCHA appears, stop the job for that site, log it, and ask whether you have permission or an API to use instead. Treat the block as a signal to slow down, not a challenge to beat.

## 130: What is the main architectural difference between Puppeteer and Playwright?

Puppeteer is built around the Chrome DevTools Protocol and Chrome first, with Firefox support added through WebDriver BiDi. Playwright has its own protocol layer and drives Chromium, Firefox and WebKit through one API. Playwright also bundles its browser builds and ships a test runner. Puppeteer is a lighter library that gives you direct access to Chrome.

## 131: How do Puppeteer and Playwright compare on locators and waiting?

Both have locators that wait for the element before they act. Playwright's locator model is the center of its API and works the same way across browsers. Puppeteer added `page.locator` later, so some older examples still use `$` and `waitForSelector`. Both need explicit waits for navigations and network changes, so the code looks similar for simple actions.

## 132: How do Puppeteer and Playwright compare on browser support?

Puppeteer covers Chrome and Chromium, and Firefox through WebDriver BiDi. Playwright covers Chromium, Firefox and WebKit, which is the engine behind Safari. If you must test on Safari's engine, Playwright is the better fit.

## 133: How do Puppeteer and Playwright compare on the test runner?

Playwright includes `@playwright/test`, which adds parallel workers, fixtures, retries, traces and a reporter. Puppeteer has no test runner of its own, so you pair it with `node:test`, Jest, Vitest or Mocha. Teams that want a complete test framework often prefer Playwright for that reason.

## 134: How do Puppeteer and Playwright compare on the browser binaries?

Puppeteer downloads Chrome for Testing for you, and you can point it at a system Chrome. Playwright installs its own browser builds with `npx playwright install`. In both cases, check the binaries in your CI image and pin the versions.

## 135: When would you choose Puppeteer over Playwright?

Choose Puppeteer when you work in Chrome only, need direct access to CDP, or are already invested in an existing Puppeteer codebase or a Chrome-based service. It is also a good fit for small scripts and browser automation tools that do not need a full test runner.

## 136: When would you choose Playwright over Puppeteer?

Choose Playwright when you need the same tests to run on Chromium, Firefox and WebKit, when you want a built-in test runner, or when you want the richer tracing and reporting. It is also the better fit for teams starting fresh on a large end-to-end suite.

## 137: How do you migrate a test suite from Puppeteer to Playwright?

Map each Puppeteer call to its Playwright equivalent. Replace `page.$` and `waitForSelector` with locators, replace `page.setRequestInterception` with `page.route`, and switch cookie and context calls to the Playwright names. Migrate one test file at a time, run both suites in CI during the move, and compare results before you remove the old one.

## 138: How do you upgrade Puppeteer across a major version?

Read the official changelog for each major version between your current version and the target, since breaking changes can touch clicks, input, target lists and extension support. Check the Node.js minimum. Move to ESM if you are still on CommonJS. Upgrade in a branch, run the full suite, and compare screenshots before you merge.

## 139: Which Puppeteer APIs were removed, and what replaces them?

`page.waitForTimeout` was removed, so use a `setTimeout` promise or a real condition instead. `page.$x` was removed, so use `page.$$` with an `::-p-xpath(...)` selector. Older code that set `puppeteer.product` or used `browser.isConnected()` on older versions also needs updating, since those were removed in Puppeteer 25.

## 140: Why does Puppeteer 25 require ESM?

Puppeteer packages moved to ESM only in version 25. Code that uses `require()` must switch to `import`, and the project must be set up as a module with `"type": "module"` or `.mjs` files. Dynamic `import()` works from CommonJS code when you need to load Puppeteer lazily.

## 141: Design question: how would you build a price monitor that checks 500 product pages a day?

Use HTTP requests first and only fall back to Puppeteer for pages that need JavaScript to render. Use a queue with per-domain limits and jittered delays. Reuse one browser per worker, block images and fonts, and recycle the browser after a set number of pages. Store results with timestamps so you can detect changes and rerun failed items. Check the site's terms and use an official feed if one exists.

## 142: A CI test passes locally but fails often in CI. How do you debug it?

Capture the console output, failed requests and a screenshot at the failure point, and save them as CI artifacts. Compare the viewport, locale, timezone and browser version with your machine. Look for timing issues by adding a wait for the real condition instead of a fixed delay. Run the test many times in CI to measure how often it fails.

## 143: How do you test a login flow that uses two-factor authentication?

Do not automate a real second factor with a real account. Use a test account in a staging environment with a fixed test code, or use a backend hook that skips the second factor for test users. Store the session in a `userDataDir` or in cookies so the rest of the suite does not log in each time.

## 144: A Puppeteer script works on your laptop, but a PDF is missing fonts on the server. What do you check?

Check which fonts are installed on the server, since Chrome uses the system fonts. Install the fonts the page needs, or embed them with `@font-face`. Wait for `document.fonts.ready` before you call `page.pdf()`. Make sure the page finished loading before the PDF call.

```javascript
await page.evaluate(() => document.fonts.ready);
await page.pdf({ path: "invoice.pdf", printBackground: true });
```

## 145: How do you tell when a single page app has finished rendering?

Waiting for network idle is not always enough, because the app can render from local state. Wait for a selector or a function that checks the content you need, such as a loaded list with the expected count. Use `waitForNetworkIdle` as an extra check, not the only one.

## 146: How do you mock a third-party API for a whole test suite?

Turn on request interception once per page and route matching URLs to fixtures with `request.respond()`. Keep the fixtures in files that the tests load, so changing a response is a one-file edit. Let unmatched requests continue so the page still works when a new endpoint appears.

## 147: How do you separate scraping logic from browser lifecycle code?

Write the scraping logic as functions that take a `page` and return data. Put the browser start, pool and shutdown in a separate module. The logic module then needs no launch code, so you can test it with a local HTML fixture and reuse it in a job runner or a test.

## 148: How do you handle errors from the browser process itself?

Listen for the `disconnected` event on the browser and mark the worker as dead. Replace the browser and retry the job. Do not reuse a page or context from a crashed browser, since its handles are no longer valid.

## 149: How do you log what a Puppeteer job did so you can debug it later?

Log the job id, the URL, each step name, the elapsed time, and the error if one happens. Save a screenshot and the HTML on failure. Use one correlation id per job so logs from parallel workers can be sorted out. Keep logs free of cookies, tokens and personal data.

## 150: How do you keep a Puppeteer project working as Chrome and Puppeteer change?

Pin the Puppeteer version in the lockfile and upgrade on purpose. Keep the browser version aligned with the Puppeteer release by installing the browser through Puppeteer. Read each release's notes before upgrading. Run a small smoke suite against real pages on each upgrade, and keep the selectors in one place so a change is easy to fix.
