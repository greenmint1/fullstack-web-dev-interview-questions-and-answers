# Lighthouse and Performance Budgets Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions and answers about Lighthouse and performance budgets: 50 easy, 50 moderate and 50 advanced. The answers target Lighthouse 13, the current major version at the time of writing, and Lighthouse CI as used with it. Where an older Lighthouse version behaves differently, the answer says so.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Lighthouse?](#1-what-is-lighthouse)
- [2: Where can you run Lighthouse?](#2-where-can-you-run-lighthouse)
- [3: How do you run Lighthouse from the command line?](#3-how-do-you-run-lighthouse-from-the-command-line)
- [4: What are the default Lighthouse categories?](#4-what-are-the-default-lighthouse-categories)
- [5: What does a Lighthouse score mean?](#5-what-does-a-lighthouse-score-mean)
- [6: How is the Performance score calculated?](#6-how-is-the-performance-score-calculated)
- [7: What are the weights of the Performance metrics?](#7-what-are-the-weights-of-the-performance-metrics)
- [8: Why is Total Blocking Time weighted the most?](#8-why-is-total-blocking-time-weighted-the-most)
- [9: What is the difference between lab data and field data?](#9-what-is-the-difference-between-lab-data-and-field-data)
- [10: What is the Chrome User Experience Report?](#10-what-is-the-chrome-user-experience-report)
- [11: What is PageSpeed Insights?](#11-what-is-pagespeed-insights)
- [12: What is the difference between the PageSpeed Insights lab section and the field section?](#12-what-is-the-difference-between-the-pagespeed-insights-lab-section-and-the-field-section)
- [13: What are Core Web Vitals?](#13-what-are-core-web-vitals)
- [14: What are the Core Web Vitals thresholds?](#14-what-are-the-core-web-vitals-thresholds)
- [15: What is First Contentful Paint?](#15-what-is-first-contentful-paint)
- [16: What is Largest Contentful Paint?](#16-what-is-largest-contentful-paint)
- [17: What is Cumulative Layout Shift?](#17-what-is-cumulative-layout-shift)
- [18: What is Speed Index?](#18-what-is-speed-index)
- [19: What is Time to Interactive?](#19-what-is-time-to-interactive)
- [20: What is Interaction to Next Paint?](#20-what-is-interaction-to-next-paint)
- [21: How do you run Lighthouse from Node.js?](#21-how-do-you-run-lighthouse-from-nodejs)
- [22: What is the lhr object?](#22-what-is-the-lhr-object)
- [23: What is a Lighthouse audit?](#23-what-is-a-lighthouse-audit)
- [24: What is the difference between an opportunity and a diagnostic?](#24-what-is-the-difference-between-an-opportunity-and-a-diagnostic)
- [25: What is the difference between a navigation run and a snapshot run?](#25-what-is-the-difference-between-a-navigation-run-and-a-snapshot-run)
- [26: What is a performance budget?](#26-what-is-a-performance-budget)
- [27: Why do teams use performance budgets?](#27-why-do-teams-use-performance-budgets)
- [28: What kinds of budgets can you set?](#28-what-kinds-of-budgets-can-you-set)
- [29: What is the budget.json file?](#29-what-is-the-budgetjson-file)
- [30: What does a budget.json file look like?](#30-what-does-a-budgetjson-file-look-like)
- [31: What units does budget.json use?](#31-what-units-does-budgetjson-use)
- [32: How do you run Lighthouse with a budget file from the command line?](#32-how-do-you-run-lighthouse-with-a-budget-file-from-the-command-line)
- [33: What is Lighthouse CI?](#33-what-is-lighthouse-ci)
- [34: How do you install and run Lighthouse CI?](#34-how-do-you-install-and-run-lighthouse-ci)
- [35: What is a lighthouserc file?](#35-what-is-a-lighthouserc-file)
- [36: What does a basic lighthouserc.js file look like?](#36-what-does-a-basic-lighthousercjs-file-look-like)
- [37: What are the assertion levels in Lighthouse CI?](#37-what-are-the-assertion-levels-in-lighthouse-ci)
- [38: What is the difference between minScore and maxNumericValue?](#38-what-is-the-difference-between-minscore-and-maxnumericvalue)
- [39: What is an assertion preset in Lighthouse CI?](#39-what-is-an-assertion-preset-in-lighthouse-ci)
- [40: How do you assert a budget from a budget file in Lighthouse CI?](#40-how-do-you-assert-a-budget-from-a-budget-file-in-lighthouse-ci)
- [41: Can you put budgets directly in the lighthouserc file?](#41-can-you-put-budgets-directly-in-the-lighthouserc-file)
- [42: What is the upload step in Lighthouse CI?](#42-what-is-the-upload-step-in-lighthouse-ci)
- [43: How do you run Lighthouse CI on GitHub Actions?](#43-how-do-you-run-lighthouse-ci-on-github-actions)
- [44: What is the Lighthouse preset setting?](#44-what-is-the-lighthouse-preset-setting)
- [45: What is the default mobile test profile in Lighthouse?](#45-what-is-the-default-mobile-test-profile-in-lighthouse)
- [46: How do you set a custom screen size in Lighthouse?](#46-how-do-you-set-a-custom-screen-size-in-lighthouse)
- [47: What is the Lighthouse only categories flag?](#47-what-is-the-lighthouse-only-categories-flag)
- [48: What does the output format flag do?](#48-what-does-the-output-format-flag-do)
- [49: What is the Lighthouse extension in Chrome?](#49-what-is-the-lighthouse-extension-in-chrome)
- [50: What is the Performance panel in Chrome DevTools used for compared with Lighthouse?](#50-what-is-the-performance-panel-in-chrome-devtools-used-for-compared-with-lighthouse)

### Moderate Questions (51-100)

- [51: What are the three throttling methods in Lighthouse?](#51-what-are-the-three-throttling-methods-in-lighthouse)
- [52: Why is simulated throttling the default?](#52-why-is-simulated-throttling-the-default)
- [53: When would you choose devtools throttling?](#53-when-would-you-choose-devtools-throttling)
- [54: What is the provided throttling method used for?](#54-what-is-the-provided-throttling-method-used-for)
- [55: How do you set the throttling method in Lighthouse CI or the CLI?](#55-how-do-you-set-the-throttling-method-in-lighthouse-ci-or-the-cli)
- [56: Why do Lighthouse scores vary between runs?](#56-why-do-lighthouse-scores-vary-between-runs)
- [57: How do you reduce score variability in Lighthouse CI?](#57-how-do-you-reduce-score-variability-in-lighthouse-ci)
- [58: Why should you run Lighthouse more than once?](#58-why-should-you-run-lighthouse-more-than-once)
- [59: What does the Lighthouse Clear storage option do?](#59-what-does-the-lighthouse-clear-storage-option-do)
- [60: What is the difference between a cold and a warm cache test?](#60-what-is-the-difference-between-a-cold-and-a-warm-cache-test)
- [61: What are user flows in Lighthouse?](#61-what-are-user-flows-in-lighthouse)
- [62: What are the modes of a Lighthouse user flow?](#62-what-are-the-modes-of-a-lighthouse-user-flow)
- [63: When should you use timespan mode instead of navigation mode?](#63-when-should-you-use-timespan-mode-instead-of-navigation-mode)
- [64: How do you write a user flow with Puppeteer?](#64-how-do-you-write-a-user-flow-with-puppeteer)
- [65: What is the Lighthouse report for a user flow?](#65-what-is-the-lighthouse-report-for-a-user-flow)
- [66: What are Lighthouse insights?](#66-what-are-lighthouse-insights)
- [67: Name some of the new insight audits in Lighthouse 13.](#67-name-some-of-the-new-insight-audits-in-lighthouse-13)
- [68: Which older audits were replaced by insights in Lighthouse 13?](#68-which-older-audits-were-replaced-by-insights-in-lighthouse-13)
- [69: Why does Lighthouse 13 matter for existing scripts that read audit IDs?](#69-why-does-lighthouse-13-matter-for-existing-scripts-that-read-audit-ids)
- [70: What Node version does Lighthouse 13 need?](#70-what-node-version-does-lighthouse-13-need)
- [71: What is the Lighthouse budget table?](#71-what-is-the-lighthouse-budget-table)
- [72: How do you set a resource count budget?](#72-how-do-you-set-a-resource-count-budget)
- [73: What resource types can you use in budgets?](#73-what-resource-types-can-you-use-in-budgets)
- [74: What is the difference between a total size budget and a script size budget?](#74-what-is-the-difference-between-a-total-size-budget-and-a-script-size-budget)
- [75: How does Lighthouse measure resource sizes in a budget?](#75-how-does-lighthouse-measure-resource-sizes-in-a-budget)
- [76: What is the difference between bundle size and transfer size?](#76-what-is-the-difference-between-bundle-size-and-transfer-size)
- [77: How do you set a timing budget in budget.json?](#77-how-do-you-set-a-timing-budget-in-budgetjson)
- [78: What metrics are good to use in a timing budget?](#78-what-metrics-are-good-to-use-in-a-timing-budget)
- [79: Why should lab budgets be set below the Core Web Vitals thresholds?](#79-why-should-lab-budgets-be-set-below-the-core-web-vitals-thresholds)
- [80: What is the Lighthouse Performance score threshold most teams use?](#80-what-is-the-lighthouse-performance-score-threshold-most-teams-use)
- [81: How do you compare two Lighthouse runs?](#81-how-do-you-compare-two-lighthouse-runs)
- [82: What does the Lighthouse CI server do?](#82-what-does-the-lighthouse-ci-server-do)
- [83: How do you set a Lighthouse CI assertion for an accessibility score?](#83-how-do-you-set-a-lighthouse-ci-assertion-for-an-accessibility-score)
- [84: How do you assert that a specific audit passes in Lighthouse CI?](#84-how-do-you-assert-that-a-specific-audit-passes-in-lighthouse-ci)
- [85: What is the difference between the assertion aggregation method pessimistic and optimistic?](#85-what-is-the-difference-between-the-assertion-aggregation-method-pessimistic-and-optimistic)
- [86: How do you run Lighthouse CI on many URLs?](#86-how-do-you-run-lighthouse-ci-on-many-urls)
- [87: What is staticDistDir in Lighthouse CI?](#87-what-is-staticdistdir-in-lighthouse-ci)
- [88: How do you test a page behind a login in Lighthouse CI?](#88-how-do-you-test-a-page-behind-a-login-in-lighthouse-ci)
- [89: What is the difference between Lighthouse and bundle analysis tools?](#89-what-is-the-difference-between-lighthouse-and-bundle-analysis-tools)
- [90: What is size-limit?](#90-what-is-size-limit)
- [91: How do you set up size-limit in package.json?](#91-how-do-you-set-up-size-limit-in-packagejson)
- [92: What is bundlesize?](#92-what-is-bundlesize)
- [93: What does a bundlesize config look like?](#93-what-does-a-bundlesize-config-look-like)
- [94: What are webpack performance hints?](#94-what-are-webpack-performance-hints)
- [95: How do you set webpack performance hints?](#95-how-do-you-set-webpack-performance-hints)
- [96: Why do webpack hints measure the output before compression?](#96-why-do-webpack-hints-measure-the-output-before-compression)
- [97: How do bundle size budgets connect to Lighthouse budgets?](#97-how-do-bundle-size-budgets-connect-to-lighthouse-budgets)
- [98: What is code splitting, and how does it help a budget?](#98-what-is-code-splitting-and-how-does-it-help-a-budget)
- [99: What is a third-party budget?](#99-what-is-a-third-party-budget)
- [100: How do you stop a budget from failing on a known and accepted change?](#100-how-do-you-stop-a-budget-from-failing-on-a-known-and-accepted-change)

### Advanced Questions (101-150)

- [101: How does Lighthouse compute a metric score from a raw value?](#101-how-does-lighthouse-compute-a-metric-score-from-a-raw-value)
- [102: Why can the same page get a different score after a Lighthouse upgrade?](#102-why-can-the-same-page-get-a-different-score-after-a-lighthouse-upgrade)
- [103: How does the simulator estimate timings in simulate mode?](#103-how-does-the-simulator-estimate-timings-in-simulate-mode)
- [104: What are the limits of simulated throttling?](#104-what-are-the-limits-of-simulated-throttling)
- [105: What is the default CPU slowdown multiplier for mobile in Lighthouse?](#105-what-is-the-default-cpu-slowdown-multiplier-for-mobile-in-lighthouse)
- [106: How do Lighthouse runs handle the service worker?](#106-how-do-lighthouse-runs-handle-the-service-worker)
- [107: How do you keep Lighthouse budgets reliable in a noisy CI environment?](#107-how-do-you-keep-lighthouse-budgets-reliable-in-a-noisy-ci-environment)
- [108: What is a good way to measure budget noise?](#108-what-is-a-good-way-to-measure-budget-noise)
- [109: How do third-party scripts affect Lighthouse results?](#109-how-do-third-party-scripts-affect-lighthouse-results)
- [110: How do you block third-party requests during a Lighthouse run?](#110-how-do-you-block-third-party-requests-during-a-lighthouse-run)
- [111: How does the Lighthouse scoring of Total Blocking Time work?](#111-how-does-the-lighthouse-scoring-of-total-blocking-time-work)
- [112: How is Cumulative Layout Shift calculated in a lab run?](#112-how-is-cumulative-layout-shift-calculated-in-a-lab-run)
- [113: How does Lighthouse handle the page after load for interaction metrics?](#113-how-does-lighthouse-handle-the-page-after-load-for-interaction-metrics)
- [114: What is the difference between a lab proxy and a field metric?](#114-what-is-the-difference-between-a-lab-proxy-and-a-field-metric)
- [115: How do you combine field data with lab budgets?](#115-how-do-you-combine-field-data-with-lab-budgets)
- [116: Why is field data sometimes missing for a URL in PageSpeed Insights?](#116-why-is-field-data-sometimes-missing-for-a-url-in-pagespeed-insights)
- [117: How does the CrUX API differ from the PageSpeed Insights API?](#117-how-does-the-crux-api-differ-from-the-pagespeed-insights-api)
- [118: How do you call the PageSpeed Insights API?](#118-how-do-you-call-the-pagespeed-insights-api)
- [119: What is the difference between origin and URL level field data?](#119-what-is-the-difference-between-origin-and-url-level-field-data)
- [120: How do you enforce budgets for a monorepo with several apps?](#120-how-do-you-enforce-budgets-for-a-monorepo-with-several-apps)
- [121: How do you enforce budgets on pull requests without blocking every change?](#121-how-do-you-enforce-budgets-on-pull-requests-without-blocking-every-change)
- [122: How do you compare budgets between a pull request and the main branch?](#122-how-do-you-compare-budgets-between-a-pull-request-and-the-main-branch)
- [123: How do you keep a budget in sync when the site changes?](#123-how-do-you-keep-a-budget-in-sync-when-the-site-changes)
- [124: What are the risks of setting a budget too tight?](#124-what-are-the-risks-of-setting-a-budget-too-tight)
- [125: What are the risks of setting a budget too loose?](#125-what-are-the-risks-of-setting-a-budget-too-loose)
- [126: How would you design a performance budget for a new product?](#126-how-would-you-design-a-performance-budget-for-a-new-product)
- [127: How do you handle a budget failure on a deploy to production?](#127-how-do-you-handle-a-budget-failure-on-a-deploy-to-production)
- [128: How would you set up a Lighthouse CI pipeline for a site with a staging and a production environment?](#128-how-would-you-set-up-a-lighthouse-ci-pipeline-for-a-site-with-a-staging-and-a-production-environment)
- [129: How do you test a page that renders differently for each user?](#129-how-do-you-test-a-page-that-renders-differently-for-each-user)
- [130: How does server rendering affect Lighthouse results?](#130-how-does-server-rendering-affect-lighthouse-results)
- [131: How do you find which resource is the Largest Contentful Paint element?](#131-how-do-you-find-which-resource-is-the-largest-contentful-paint-element)
- [132: What are the phases of Largest Contentful Paint?](#132-what-are-the-phases-of-largest-contentful-paint)
- [133: How do you fix a slow LCP caused by a late image discovery?](#133-how-do-you-fix-a-slow-lcp-caused-by-a-late-image-discovery)
- [134: How do you find the source of Cumulative Layout Shift?](#134-how-do-you-find-the-source-of-cumulative-layout-shift)
- [135: How do font loading choices affect Lighthouse budgets?](#135-how-do-font-loading-choices-affect-lighthouse-budgets)
- [136: What does the render-blocking insight measure?](#136-what-does-the-render-blocking-insight-measure)
- [137: Why does the duplicated JavaScript insight matter?](#137-why-does-the-duplicated-javascript-insight-matter)
- [138: What does the legacy JavaScript insight check?](#138-what-does-the-legacy-javascript-insight-check)
- [139: What is the use cache insight in Lighthouse 13?](#139-what-is-the-use-cache-insight-in-lighthouse-13)
- [140: How do you set a budget for the document latency?](#140-how-do-you-set-a-budget-for-the-document-latency)
- [141: How do you use Lighthouse with a custom audit or a custom config?](#141-how-do-you-use-lighthouse-with-a-custom-audit-or-a-custom-config)
- [142: How do you keep Lighthouse runs fast in CI?](#142-how-do-you-keep-lighthouse-runs-fast-in-ci)
- [143: What is the security concern with Lighthouse CI on public URLs?](#143-what-is-the-security-concern-with-lighthouse-ci-on-public-urls)
- [144: How do you protect secrets in a Lighthouse CI run that uses a login script?](#144-how-do-you-protect-secrets-in-a-lighthouse-ci-run-that-uses-a-login-script)
- [145: How would you explain a score drop to a product manager?](#145-how-would-you-explain-a-score-drop-to-a-product-manager)
- [146: How do you handle a budget that fails only in one region?](#146-how-do-you-handle-a-budget-that-fails-only-in-one-region)
- [147: What is the role of a CDN in Lighthouse results?](#147-what-is-the-role-of-a-cdn-in-lighthouse-results)
- [148: How do you avoid false positives from browser extensions?](#148-how-do-you-avoid-false-positives-from-browser-extensions)
- [149: How would you choose the right budgets for a page with a long list of items?](#149-how-would-you-choose-the-right-budgets-for-a-page-with-a-long-list-of-items)
- [150: What is your approach to adding Lighthouse budgets to an existing project with many problems?](#150-what-is-your-approach-to-adding-lighthouse-budgets-to-an-existing-project-with-many-problems)

---

# Easy Questions (1-50)

## 1: What is Lighthouse?

Lighthouse is an open source auditing tool from the Chrome team at Google. You point it at a page, and it loads the page in a headless Chrome, measures how it performs, and checks it against audits for accessibility, best practices, SEO and performance. It produces a report with scores, failed audits and suggestions for fixes.

## 2: Where can you run Lighthouse?

You can run Lighthouse in several places:

- Chrome DevTools, in the Lighthouse panel
- The command line, with the `lighthouse` npm package
- Node.js code, through the same package
- PageSpeed Insights, which runs Lighthouse on Google's servers
- Continuous integration, usually through Lighthouse CI

## 3: How do you run Lighthouse from the command line?

Install the package and pass a URL. The output can be a report file in several formats.

```bash
npm install -g lighthouse
lighthouse https://example.com --output html --output-path ./report.html --only-categories=performance
```

## 4: What are the default Lighthouse categories?

Lighthouse 13 has four categories: Performance, Accessibility, Best Practices and SEO. The Progressive Web App category was removed in Lighthouse 12, so you won't see it in current versions. Each category gets a score from 0 to 100.

## 5: What does a Lighthouse score mean?

A score of 90 to 100 is shown as green, 50 to 89 as orange, and 0 to 49 as red. The score tells you how the page did on the audits in that category. It is a summary of the audit results, not a measure of how good the site is overall.

## 6: How is the Performance score calculated?

The Performance score is a weighted average of several metric scores. Lighthouse converts each raw metric value into a score from 0 to 100 using a curve, then multiplies each score by its weight. The metrics are First Contentful Paint, Speed Index, Largest Contentful Paint, Total Blocking Time and Cumulative Layout Shift.

## 7: What are the weights of the Performance metrics?

In the current scoring, the weights are: First Contentful Paint 10%, Speed Index 10%, Largest Contentful Paint 25%, Total Blocking Time 30% and Cumulative Layout Shift 25%. The Lighthouse 13 release notes say performance scoring did not change in that version, so these are the weights to use for current reports.

## 8: Why is Total Blocking Time weighted the most?

Total Blocking Time has the highest weight at 30%. It measures how long the main thread was blocked by long tasks between First Contentful Paint and Time to Interactive, and JavaScript work is the usual cause. It is a lab stand-in for responsiveness, which is why it counts for so much in a lab test.

## 9: What is the difference between lab data and field data?

Lab data comes from a controlled test run, such as a Lighthouse run on your machine. Field data, also called real user monitoring data, comes from real visitors using real devices and networks. Lab data is repeatable and good for debugging. Field data shows what your users actually experience.

## 10: What is the Chrome User Experience Report?

The Chrome User Experience Report, usually called CrUX, is a public dataset of field performance data. It is built from Chrome users who opted in to sending usage statistics. It covers real page loads for many origins and URLs, and it is the source of field data in PageSpeed Insights.

## 11: What is PageSpeed Insights?

PageSpeed Insights is a free tool from Google. You enter a URL, and it shows field data from CrUX when enough data exists, and lab data from a Lighthouse run. It also lists audits and opportunities for improvement. It has an API that returns the same data as JSON.

## 12: What is the difference between the PageSpeed Insights lab section and the field section?

The field section shows metrics from CrUX collected from real users over the last 28 days. The lab section shows the result of one Lighthouse run on Google's servers with simulated conditions. The two can disagree because the lab run uses one device profile and one network profile, while the field data covers the mix of real visitors.

## 13: What are Core Web Vitals?

Core Web Vitals are three metrics that Google uses to measure user experience: Largest Contentful Paint for loading, Interaction to Next Paint for responsiveness, and Cumulative Layout Shift for visual stability. Google uses the 75th percentile of field data to judge a page against these metrics.

## 14: What are the Core Web Vitals thresholds?

For Largest Contentful Paint, good is 2.5 seconds or less and poor is above 4 seconds. For Interaction to Next Paint, good is 200 milliseconds or less and poor is above 500 milliseconds. For Cumulative Layout Shift, good is 0.1 or less and poor is above 0.25.

## 15: What is First Contentful Paint?

First Contentful Paint is the time from navigation start until the browser renders the first piece of content from the DOM, such as text or an image. It tells you when the user first sees something happen. It is part of the Performance score with a 10% weight.

## 16: What is Largest Contentful Paint?

Largest Contentful Paint is the time until the largest image or text block in the viewport is rendered. It is a loading metric that is closer to what users feel as a page being ready. A good value is 2.5 seconds or less at the 75th percentile.

## 17: What is Cumulative Layout Shift?

Cumulative Layout Shift measures how much visible content moves unexpectedly during the page life. It sums the layout shift scores of unexpected shifts, grouped into session windows. A value of 0.1 or less is good. Images and ads without set dimensions are common causes.

## 18: What is Speed Index?

Speed Index measures how quickly the visible parts of a page are filled in during load. A lower value is better. It is calculated from the visual progress of the page over time, and it has a 10% weight in the Performance score.

## 19: What is Time to Interactive?

Time to Interactive is the time until the page looks loaded and reacts to user input within a short window. Lighthouse 10 removed it from the Performance score, and it now appears only as a diagnostic. Newer reports rely more on Total Blocking Time and Interaction to Next Paint.

## 20: What is Interaction to Next Paint?

Interaction to Next Paint, or INP, measures the delay from a user interaction, such as a click, a tap or a key press, to the next frame the browser paints in response. It replaced First Input Delay as a Core Web Vital. Lighthouse does not put INP in the Performance score, but it reports INP through an insight audit.

## 21: How do you run Lighthouse from Node.js?

Use the `lighthouse` package together with `chrome-launcher` to start Chrome. Then read the score and metric values from the result.

```js
import lighthouse from "lighthouse";
import { launch } from "chrome-launcher";

const chrome = await launch({ chromeFlags: ["--headless"] });
const result = await lighthouse("https://example.com", {
  port: chrome.port,
  onlyCategories: ["performance"],
});

const lhr = result.lhr;
console.log(lhr.categories.performance.score * 100);
console.log(lhr.audits["largest-contentful-paint"].displayValue);

await chrome.kill();
```

## 22: What is the lhr object?

The `lhr` object, short for Lighthouse result, is the JSON report that Lighthouse returns. It holds the categories with their scores, every audit with its score and details, the timing information, and the environment in which the run happened. Most tools that read Lighthouse output read this object.

## 23: What is a Lighthouse audit?

An audit is one check that Lighthouse runs against the page. Each audit has an ID, such as `largest-contentful-paint` or `unused-javascript`, and a score. Some audits contribute to a category score, and some are shown only as information. Audits have a score from 0 to 1, or are marked as informative or not applicable.

## 24: What is the difference between an opportunity and a diagnostic?

An opportunity is an audit that suggests a change which could reduce load time, and it usually includes an estimated saving. A diagnostic is an audit that gives more detail about a part of the page, such as the number of DOM nodes or the main thread work breakdown, without a direct saving estimate.

## 25: What is the difference between a navigation run and a snapshot run?

A navigation run loads the page from scratch and measures the load. Most performance audits need this mode. A snapshot run inspects the page in its current state, which is useful for audits such as accessibility checks on a page that needs user action first. Snapshot runs don't measure loading metrics.

## 26: What is a performance budget?

A performance budget is a limit on a measurable part of a page, such as the total JavaScript size, the number of requests, or the time to Largest Contentful Paint. The team agrees on the limit in advance and checks it on every change. When a change goes over the limit, the build or review flags it.

## 27: Why do teams use performance budgets?

Performance tends to slip a little with each release, and nobody notices until users complain. A budget turns performance into a rule that the team can check automatically. It also gives everyone a shared number to talk about when a new library or feature is proposed.

## 28: What kinds of budgets can you set?

You can set budgets for timing metrics, such as Largest Contentful Paint or Total Blocking Time. You can also set budgets for resource sizes, such as the size of scripts, stylesheets, images and fonts, and for resource counts, such as the number of requests. Budgets can be total or per resource type.

## 29: What is the budget.json file?

The budget.json file is a Lighthouse budget format. It is a JSON array where each object sets budgets for one path of the site. Each object can include `resourceSizes`, `resourceCounts` and `timings`. Lighthouse reads the file with the `--budget-path` flag, and Lighthouse CI can read it too.

## 30: What does a budget.json file look like?

The example below sets a total size limit of 300 KB for all resources, a 200 KB limit on scripts, and a 2.5 second limit on Largest Contentful Paint for the home page.

```json
[
  {
    "path": "/*",
    "resourceSizes": [
      { "resourceType": "total", "budget": 300 },
      { "resourceType": "script", "budget": 200 }
    ],
    "resourceCounts": [{ "resourceType": "third-party", "budget": 10 }],
    "timings": [{ "metric": "largest-contentful-paint", "budget": 2500 }]
  }
]
```

## 31: What units does budget.json use?

Resource sizes are in kilobytes, and timings are in milliseconds. Resource counts are plain numbers. Lighthouse compares the budget with the measured value from the run, so a mistake in units, such as entering bytes where kilobytes are expected, gives a budget that never passes or never fails.

## 32: How do you run Lighthouse with a budget file from the command line?

Pass the file path with `--budget-path`. Lighthouse then shows a budget table in the report and reports any budget that was exceeded.

```bash
lighthouse https://example.com --budget-path=./budget.json --output json --output-path=./report.json
```

## 33: What is Lighthouse CI?

Lighthouse CI is a set of tools, published as the `@lhci/cli` package, that runs Lighthouse in continuous integration. It can run several times, collect the results, check assertions, store reports and compare runs over time. It is maintained by the Chrome team and works with most CI services.

## 34: How do you install and run Lighthouse CI?

Install the CLI as a dev dependency, then run the autorun command. It reads a config file, starts the server if you set a start command, runs Lighthouse, and checks the assertions.

```bash
npm install --save-dev @lhci/cli
npx lhci autorun
```

## 35: What is a lighthouserc file?

The lighthouserc file is the configuration file for Lighthouse CI. It has three main sections: `ci.collect` says what to run, `ci.assert` sets the assertions, and `ci.upload` says where to store the results. It can be a JSON file, or a JavaScript file that exports an object.

## 36: What does a basic lighthouserc.js file look like?

The example below runs Lighthouse three times against a local server, asserts a minimum Performance score, and asserts a maximum Largest Contentful Paint.

```js
module.exports = {
  ci: {
    collect: {
      startServerCommand: "npm run start",
      url: ["http://localhost:3000/"],
      numberOfRuns: 3,
    },
    assert: {
      assertions: {
        "categories:performance": ["error", { minScore: 0.9 }],
        "largest-contentful-paint": ["error", { maxNumericValue: 2500 }],
      },
    },
    upload: {
      target: "filesystem",
      outputDir: "./lhci-reports",
    },
  },
};
```

## 37: What are the assertion levels in Lighthouse CI?

Each assertion has a level. `error` fails the CI run, `warn` reports the problem but lets the run pass, and `off` turns the assertion off. Use `warn` while a team is getting used to a new budget, and switch to `error` once the page meets it.

## 38: What is the difference between minScore and maxNumericValue?

`minScore` applies to a category score or an audit score, and the value is between 0 and 1. `maxNumericValue` applies to the numeric value of an audit, such as the Largest Contentful Paint in milliseconds or the total bytes of a resource. Use `minScore` for categories and `maxNumericValue` for metrics.

## 39: What is an assertion preset in Lighthouse CI?

A preset is a ready-made set of assertions. The `lighthouse:recommended` preset checks a group of common category scores and audits. The `lighthouse:no-pwa` preset does the same without PWA checks. You can use a preset as a starting point and then override single assertions.

```js
module.exports = {
  ci: {
    assert: {
      preset: "lighthouse:recommended",
      assertions: {
        "first-contentful-paint": ["warn", { maxNumericValue: 2000 }],
      },
    },
  },
};
```

## 40: How do you assert a budget from a budget file in Lighthouse CI?

Set the `budgetsFile` option under `assert` in the lighthouserc file. Lighthouse CI then checks the budget file for each URL and fails the run if a limit is passed.

```js
module.exports = {
  ci: {
    assert: {
      budgetsFile: "./budget.json",
    },
  },
};
```

## 41: Can you put budgets directly in the lighthouserc file?

Yes. Budgets can be written as assertions using the `resource-summary` form, such as `resource-summary:script:size`, with a `maxNumericValue` in bytes. The newer Lighthouse CI documentation treats this as an alternative to a budget file. Pick one style for each project so the limits are in one place.

## 42: What is the upload step in Lighthouse CI?

The upload step stores the Lighthouse reports. Common targets are `temporary-public-storage`, which gives a public link for a few days and is meant for testing, `filesystem`, which saves reports to a folder, and a Lighthouse CI server, which keeps history and shows trends over time.

## 43: How do you run Lighthouse CI on GitHub Actions?

Use the `treosh/lighthouse-ci-action` action, or run `lhci autorun` in a normal job step. The action accepts inputs such as `urls`, `budgetPath` and `uploadArtifacts`, so you can use a budget file without writing a separate script.

```yaml
name: Lighthouse
on: [pull_request]
jobs:
  lhci:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
      - run: npm ci && npm run build
      - run: npx @lhci/cli autorun
```

## 44: What is the Lighthouse preset setting?

The preset setting chooses the device and throttling profile. The `desktop` preset uses a large screen and fast network settings. The default is the mobile profile, which uses a slower simulated network and a 4x CPU slowdown. Mobile runs usually show lower scores, and they match how most real users reach a site.

## 45: What is the default mobile test profile in Lighthouse?

The default mobile profile emulates a mid-range Android phone with a 4x CPU slowdown. The simulated network uses a download speed of about 1.6 Mbps and a 150 millisecond round trip time. These values are the defaults in the Lighthouse configuration, and they can be changed with a custom config.

## 46: How do you set a custom screen size in Lighthouse?

Use the `screenEmulation` setting or the `--preset=desktop` flag. You can also pass a custom config object in Node.js. Keep the same settings on every run, because a change in screen size alone can change the score a lot.

## 47: What is the Lighthouse only categories flag?

The `--only-categories` flag limits the run to the categories you name, such as `performance` or `accessibility`. A run that only needs the performance score is faster, and it avoids audit noise from other categories when you are only checking budgets.

## 48: What does the output format flag do?

The `--output` flag chooses the report format. Common values are `html`, `json` and `csv`. You can pass more than one value. JSON is the best choice for scripts because it holds the full `lhr` object, while HTML is best for people to read.

## 49: What is the Lighthouse extension in Chrome?

The Lighthouse extension lets you run Lighthouse from the Chrome toolbar. It has the same options as the DevTools panel. It is useful for quick checks on pages behind a login, because the extension runs in your own browser profile with your cookies.

## 50: What is the Performance panel in Chrome DevTools used for compared with Lighthouse?

The Performance panel records a trace of everything the browser does while the page runs. It shows the main thread, network activity, frames and long tasks in detail. Lighthouse gives a short list of audits and a score. Use Lighthouse first to find the problem area, then use the Performance panel to find the exact cause.

# Moderate Questions (51-100)

## 51: What are the three throttling methods in Lighthouse?

Lighthouse supports `simulate`, `devtools` and `provided`. In simulate mode, which is the default, Lighthouse runs the page without network or CPU throttling, then models the timings on a slower device and network. In devtools mode, it applies real throttling through the DevTools protocol. In provided mode, it does no throttling and uses the network and CPU as they are on the machine.

## 52: Why is simulated throttling the default?

Simulated throttling is repeatable. The page loads at full speed, so the run is quick, and the timings are computed from the recorded dependency graph. It also avoids the variation that comes from applying throttling in real time on a busy machine. The trade-off is that the numbers are estimates.

## 53: When would you choose devtools throttling?

Choose devtools throttling when you want the measured timings to reflect real throttling, for example when the simulated numbers look wrong for a page that depends heavily on the CPU or on certain network patterns. It takes longer and can be less stable on shared CI machines.

## 54: What is the provided throttling method used for?

Provided mode is for environments where the network and CPU are already set up to match the target device, such as a physical test phone on a controlled network. Lighthouse reports what it sees without changing anything. It is the right choice when you trust the environment more than the simulation.

## 55: How do you set the throttling method in Lighthouse CI or the CLI?

Use the `--throttling-method` flag on the CLI, or set `throttlingMethod` in the settings object of a Node config. In Lighthouse CI, put it under `collect.settings`.

```js
module.exports = {
  ci: {
    collect: {
      url: ["http://localhost:3000/"],
      settings: {
        throttlingMethod: "devtools",
      },
    },
  },
};
```

## 56: Why do Lighthouse scores vary between runs?

Lab runs depend on the machine load, the network, the server response time, third-party scripts, the cache state and random ordering in the browser. Even with simulated throttling, the input timings and the server response can change. Two runs on the same URL can produce scores that differ by several points.

## 57: How do you reduce score variability in Lighthouse CI?

Run Lighthouse several times with `numberOfRuns`, then compare the median result. Lighthouse CI uses the median run by default when it chooses which report to assert against. Run on a stable machine or container, and keep the network and the server the same across runs.

## 58: Why should you run Lighthouse more than once?

One run can be an outlier, for example because a third-party script was slow that time or the CPU was busy. Several runs give a spread of values, and the median is more stable than a single result. Teams often use three to five runs for budget checks.

## 59: What does the Lighthouse Clear storage option do?

By default, Lighthouse clears the browser storage, such as cookies, localStorage and the service worker cache, before a navigation run. This gives a cold, first-visit view of the page. If you want to test a returning visitor, you disable the reset and start with the storage you need, which is a separate test scenario.

## 60: What is the difference between a cold and a warm cache test?

A cold test starts with an empty cache, which matches a first visit. A warm test runs with the cache already filled, which matches a returning visitor. Lighthouse defaults to cold runs. Warm runs can be useful for checking caching headers, but their scores will be higher, so budgets should be set against the cold run.

## 61: What are user flows in Lighthouse?

User flows let you measure more than one page load in a single scripted session. A flow can navigate to a page, click a button, fill a form or wait for an update, and Lighthouse reports the metrics for each step. Flows are built with the Lighthouse user flows API, which works with Puppeteer.

## 62: What are the modes of a Lighthouse user flow?

Lighthouse user flows have three main modes. A navigation step loads a page and measures the load. A timespan step records what happens between a start and an end point, such as a click and the update that follows. A snapshot step measures the page at one moment, such as after a modal opens.

## 63: When should you use timespan mode instead of navigation mode?

Use timespan mode when the interesting work happens after the page is loaded, for example after a search request, a filter change or a checkout click. Navigation mode only measures the initial load, so it misses interaction problems. Timespan mode reports metrics such as Interaction to Next Paint for that window.

## 64: How do you write a user flow with Puppeteer?

The example below shows a flow that loads a page, clicks a search button, and records the interaction. The API names come from the Lighthouse user flows documentation. The import path has changed between releases, so check the docs for the version you install before you copy it.

```js
import puppeteer from "puppeteer";
import { startFlow } from "lighthouse";

const browser = await puppeteer.launch({ headless: true });
const page = await browser.newPage();
const flow = await startFlow(page, { name: "search flow" });

await flow.navigate("https://example.com/");
await flow.startTimespan();
await page.click("#search-button");
await page.waitForSelector("#results");
await flow.endTimespan();

await browser.close();
```

## 65: What is the Lighthouse report for a user flow?

A user flow produces a report that lists each step, its metrics and its audits. It also gives an overall summary across steps. You can save the flow report as HTML to read it in a browser. This makes it easier to share the findings with a team.

## 66: What are Lighthouse insights?

Lighthouse 13 added insight audits that group related findings into one check, such as LCP discovery, render blocking resources, third party code and layout shift culprits. They replace many older audits, and each insight has a short explanation and a list of the elements involved. Insights are shown in the report with the existing audits.

## 67: Name some of the new insight audits in Lighthouse 13.

Lighthouse 13 includes insights with IDs such as `lcp-discovery-insight`, `lcp-phases-insight`, `render-blocking-insight`, `third-parties-insight`, `cls-culprits-insight`, `dom-size-insight`, `duplicated-javascript-insight`, `font-display-insight`, `image-delivery-insight`, `interaction-to-next-paint-insight` and `legacy-javascript-insight`. Your tools must read these IDs if they check insights.

## 68: Which older audits were replaced by insights in Lighthouse 13?

Lighthouse 13 removed many older audits from the report and the JSON output. Examples include `layout-shifts`, `server-response-time`, `uses-text-compression`, `dom-size`, `duplicated-javascript`, `font-display`, `uses-responsive-images`, `prioritize-lcp-image` and `render-blocking-resources`. Some older audits, such as `first-meaningful-paint`, were removed with no replacement.

## 69: Why does Lighthouse 13 matter for existing scripts that read audit IDs?

Scripts and dashboards that read the removed audit IDs will find no data, or will break when they read a missing key. Before you upgrade, search your code for old audit IDs and update them to the matching insight, or skip those keys in the assertion list. Check the `lhr` output after the upgrade.

## 70: What Node version does Lighthouse 13 need?

Lighthouse 13 requires Node 22.19 or higher. If your CI image uses an older Node version, the install or the run will fail. Set the Node version in your CI config before you install Lighthouse, as shown in the GitHub Actions example with the setup-node action.

## 71: What is the Lighthouse budget table?

The budget table in the report lists each budget in the budget file, the measured value, the difference and whether the budget passed. It appears when you run Lighthouse with a budget file. It helps people see which limit went over, without reading the whole report.

## 72: How do you set a resource count budget?

Add a `resourceCounts` array to the budget object. Each entry has a `resourceType` and a `budget`, which is a count of requests. A common use is to limit the number of third party requests, because each one adds DNS, connection and script work.

## 73: What resource types can you use in budgets?

Common resource types are `total`, `document`, `script`, `stylesheet`, `image`, `font`, `media`, `third-party` and `other`. The `total` type sums all resources. The `third-party` type counts resources from other domains. Use the types that match the way you want to limit the page.

## 74: What is the difference between a total size budget and a script size budget?

A total size budget limits the bytes of all resources together, so it catches large images and fonts too. A script size budget limits only JavaScript, which often has the biggest effect on main thread work. Teams usually set both, because a page can pass a total budget and still have too much script.

## 75: How does Lighthouse measure resource sizes in a budget?

Lighthouse measures the transferred size of each resource, which is the size on the wire after compression, not the size of the decoded file. A gzip or Brotli compressed script will count at its compressed size. This matters when you compare a budget with the file size on disk.

## 76: What is the difference between bundle size and transfer size?

Bundle size is the size of the built file on disk, usually before compression. Transfer size is the number of bytes sent over the network, which is usually smaller because of gzip or Brotli. Budgets for performance should use transfer size, while build tools often check the size before compression.

## 77: How do you set a timing budget in budget.json?

Add an entry to the `timings` array with a `metric` and a `budget` in milliseconds. The `metric` is a Lighthouse audit ID, such as `first-contentful-paint`, `interactive` or `total-blocking-time`. The timing is compared with the measured value from the same run.

## 78: What metrics are good to use in a timing budget?

Good choices are Largest Contentful Paint, Total Blocking Time and Cumulative Layout Shift, because they match the Core Web Vitals and the Performance score. First Contentful Paint and Speed Index are useful too. Use lab budgets as early warnings, and check field data to confirm real users are affected.

## 79: Why should lab budgets be set below the Core Web Vitals thresholds?

A lab run is a single controlled case that usually looks better or worse than real users. Setting the lab budget a little under the field threshold gives a margin, so a small drift in the lab will still be caught before it turns into a field problem. The exact margin depends on how stable your lab runs are.

## 80: What is the Lighthouse Performance score threshold most teams use?

Many teams start with a Performance score of 90 in the mobile profile, and some use 80 when the site is older. The number is less important than using the same setting for every run. Change the threshold only when you can explain the reason, and keep a trend graph so a drop is visible.

## 81: How do you compare two Lighthouse runs?

Use the Lighthouse CI server or a tool that reads the saved JSON reports. Compare the metric values and the category scores for the same URL, device and throttling settings. A comparison that uses different settings tells you nothing about the code change.

## 82: What does the Lighthouse CI server do?

The Lighthouse CI server stores reports from many runs and shows them as trends for each URL. It can also show the budget status over time and compare two builds. You run the server yourself, and the CLI uploads the reports to it with the upload target set to `lhci`.

## 83: How do you set a Lighthouse CI assertion for an accessibility score?

Use the category key in the assertions object, such as `categories:accessibility`, and set a `minScore`. The example below asserts that the accessibility score is at least 0.95.

```js
module.exports = {
  ci: {
    assert: {
      assertions: {
        "categories:accessibility": ["error", { minScore: 0.95 }],
      },
    },
  },
};
```

## 84: How do you assert that a specific audit passes in Lighthouse CI?

Use the audit ID as the key and set `minScore` to 1, or use `maxNumericValue` for numeric audits. For example, `unused-javascript` can be asserted with a maximum value in bytes. Use `warn` for audits that are still being fixed, so the run reports them without blocking merges.

## 85: What is the difference between the assertion aggregation method pessimistic and optimistic?

Lighthouse CI can pick the best or the worst value across runs. Optimistic checks against the best run, and pessimistic checks against the worst run. The default is median, which is the usual choice because it avoids both an unusually good run and an unusually bad run.

## 86: How do you run Lighthouse CI on many URLs?

List the URLs in the `collect.url` array, or use `collect.staticDistDir` to serve a built folder and list the paths. Each URL gets its own result, and assertions apply to every URL. For larger sites, choose a set of representative templates, such as the home page, a product page and a checkout page.

## 87: What is staticDistDir in Lighthouse CI?

The `staticDistDir` option tells Lighthouse CI to serve a folder of static files, such as the output of a build. You don't need to start a separate server. It is useful for static site builds in CI, because the test runs on the same files that you deploy.

## 88: How do you test a page behind a login in Lighthouse CI?

Use a `puppeteerScript` in the collect settings to log in before Lighthouse runs. The script receives a Puppeteer browser, so it can fill in a form, set a cookie or call an API to get a session. Keep the test account credentials in CI secrets, not in the config file.

## 89: What is the difference between Lighthouse and bundle analysis tools?

Lighthouse measures a running page in a browser, so it shows the timing and the user experience. Bundle analysis tools, such as webpack bundle analyzer or source-map-explorer, show what is inside the built files. Use bundle analysis to find the cause of a large script and Lighthouse to measure the impact.

## 90: What is size-limit?

Size-limit is a tool that checks the size of built JavaScript in CI and fails when a file goes over a limit. It can measure the gzip or Brotli size and the time to run the code. You define the limits in a config file or in the package.json file, and you run it with npx.

## 91: How do you set up size-limit in package.json?

Add a `size-limit` array, where each entry has a `name`, a `path` and a `limit`. The `limit` is a string, such as `"80 kB"`. Install `size-limit` together with the `@size-limit/preset-app` package, then run `npx size-limit` in the build step. The command exits with an error when a file is over its limit.

```json
{
  "size-limit": [
    {
      "name": "Main bundle",
      "path": "dist/main.js",
      "limit": "80 kB",
      "gzip": true
    }
  ],
  "scripts": {
    "size": "size-limit"
  }
}
```

## 92: What is bundlesize?

Bundlesize is a tool that checks file sizes for files in a build and fails the CI run when they are too large. It reads a `bundlesize` section from the package.json file. The project is no longer actively maintained, so many teams now choose size-limit or a built-in tool in the bundler.

## 93: What does a bundlesize config look like?

You list files with a path and a maxSize. The example below limits the main bundle to 80 kB after gzip compression.

```json
{
  "bundlesize": [
    {
      "path": "./dist/main.*.js",
      "maxSize": "80 kB",
      "compression": "gzip"
    }
  ]
}
```

## 94: What are webpack performance hints?

Webpack has a `performance` option that warns or fails when an asset or an entry point is too large. The `hints` setting can be `warning`, `error` or `false`. The `maxAssetSize` and `maxEntrypointSize` settings are in bytes, and the default is 250000 bytes.

## 95: How do you set webpack performance hints?

Set the `performance` key in the webpack config. The example below makes the build fail when the entry point is larger than about 250 KB, and it sets a separate limit for each asset.

```js
module.exports = {
  mode: "production",
  entry: "./src/index.js",
  performance: {
    hints: "error",
    maxEntrypointSize: 250000,
    maxAssetSize: 250000,
  },
};
```

## 96: Why do webpack hints measure the output before compression?

Webpack reports sizes of the emitted files on disk, which are not compressed. Those numbers are bigger than the transfer size that users download. A limit of 250 KB in webpack is therefore stricter than a 250 KB limit on compressed transfer. Keep this in mind when you compare the two checks.

## 97: How do bundle size budgets connect to Lighthouse budgets?

Bundle budgets run at build time and stop a large file before it is deployed. Lighthouse budgets run against the real page and catch problems that are caused by the load order, the server, third-party code or the way assets are loaded. Use both: the bundle check is fast, and the Lighthouse check is closer to what users see.

## 98: What is code splitting, and how does it help a budget?

Code splitting divides a bundle into smaller chunks that load when they are needed. Each route or feature can load only its own code. This lowers the script size on the first load and keeps the main bundle under the budget, although the total size may stay the same.

## 99: What is a third-party budget?

A third-party budget limits the number of requests or the size of scripts that come from other domains, such as analytics, ads, chat widgets and tag managers. Lighthouse reports third-party code in the `third-parties-insight` audit. A budget on this group helps the team review each new tag before it goes live.

## 100: How do you stop a budget from failing on a known and accepted change?

Raise the budget in the same pull request as the change, and explain the reason in the description. Don't turn off the check to make the build pass. Reviewers can then see the cost of the change, and the new limit becomes the baseline for future work.

# Advanced Questions (101-150)

## 101: How does Lighthouse compute a metric score from a raw value?

Lighthouse maps each raw metric value to a score from 0 to 1 with a log-normal curve. The curve was fitted to HTTP Archive data, so a value at the 25th percentile of that data gets a score of about 0.5, and a value at the 8th percentile gets about 0.9. The curve changes between versions, so the same raw value can get a different score after an upgrade.

## 102: Why can the same page get a different score after a Lighthouse upgrade?

A new Lighthouse version can change the scoring curve, the metric weights, the simulated throttling model, or the audits that feed into a metric. Any of these can move the score without a change in the page. Pin the Lighthouse version in your project and upgrade on purpose, then re-run the baseline and reset the budgets if needed.

## 103: How does the simulator estimate timings in simulate mode?

Lighthouse records the requests and the main thread tasks on a run without throttling. It builds a dependency graph of the network requests and the tasks, then replays that graph with the target network and CPU settings. The result is an estimate of when each metric would happen on the slower device.

## 104: What are the limits of simulated throttling?

The simulator can miss effects that depend on real timing, such as a race between a script and a network response, or a CPU cost that is not captured in the trace. Pages with heavy streaming, many small requests or unusual preloading can get estimates that differ from real throttling. Compare simulate and devtools runs on a few key pages when you adopt a new budget.

## 105: What is the default CPU slowdown multiplier for mobile in Lighthouse?

The default mobile profile uses a 4x CPU slowdown. The multiplier scales how long the main thread takes to run the same work. Changing the multiplier changes Total Blocking Time and the input delay metrics a lot, so keep it fixed when you compare runs.

## 106: How do Lighthouse runs handle the service worker?

Lighthouse can see a service worker during a navigation run, and the cache behavior depends on the storage reset setting. If a service worker serves cached responses, the timings may look better than a first visit. Test the cold path and the warm path separately when the site relies on a service worker.

## 107: How do you keep Lighthouse budgets reliable in a noisy CI environment?

Use a dedicated runner with fixed CPU and memory, pin the Chrome version, and run three to five times. Use the median value for assertions, and track the spread between runs. Put lab budgets on the metrics that move less, and avoid setting a limit that is within the normal spread of the runs.

## 108: What is a good way to measure budget noise?

Run the same test many times on the same commit and look at the spread, such as the standard deviation or the range of the metric values. If the spread of one metric is larger than your budget margin, the budget will fail at random. Either widen the margin, increase the number of runs or fix the source of the noise.

## 109: How do third-party scripts affect Lighthouse results?

Third-party scripts run on the main thread and make network requests. Their load time depends on the remote server, which the team does not control, so results can change from run to run. Lighthouse flags this in the third-party insight. You can block some third-party domains in a test run to isolate your own code's cost.

## 110: How do you block third-party requests during a Lighthouse run?

Use the `blockedUrlPatterns` setting in the Lighthouse config, or a Puppeteer request interception in a user flow. Blocking gives a result for your own code, which is useful for a first-party budget. Report the results with and without the third-party code, so readers know what the number includes.

## 111: How does the Lighthouse scoring of Total Blocking Time work?

Total Blocking Time adds up the time of each long task between First Contentful Paint and Time to Interactive, where the blocking part of each task is the time beyond 50 milliseconds. The sum is the metric value. A few large tasks can cause a bigger blocking time than many small ones, so break up long JavaScript tasks.

## 112: How is Cumulative Layout Shift calculated in a lab run?

Lighthouse computes the layout shift score from the shifts it sees during the page load. A lab run has no real user input, so the result counts every unexpected shift that happens during the load. The value is the largest session window of those shifts. Field CLS uses the same idea but is measured over real visits.

## 113: How does Lighthouse handle the page after load for interaction metrics?

Navigation runs only measure the load, so they don't include interaction timings. Lighthouse reports Total Blocking Time as a proxy for input delay during load. For real interaction timings, use a user flow with a timespan step, or use field data from CrUX or from your own real user monitoring.

## 114: What is the difference between a lab proxy and a field metric?

A lab proxy, such as Total Blocking Time, tries to predict a real user metric, such as Interaction to Next Paint. A field metric is the real user measurement. Proxies are good for CI because they are repeatable, but they can miss the real cause of a slow interaction. Check a proxy against field data before you rely on it for a decision.

## 115: How do you combine field data with lab budgets?

Use CrUX or your own RUM data to set the target for the 75th percentile of each Core Web Vital. Then use Lighthouse budgets with a stricter value, so the lab check catches a regression before field data shows it. Review the field data on a schedule, because a field change can come from a traffic mix change and not a code change.

## 116: Why is field data sometimes missing for a URL in PageSpeed Insights?

CrUX only includes URLs and origins that have enough real visitors from Chrome users who opted in. A new page or a low traffic page may have no field data. In that case PageSpeed Insights shows only lab data, and you should use the origin-level data if it exists.

## 117: How does the CrUX API differ from the PageSpeed Insights API?

The CrUX API returns field data for an origin or a URL pattern as the 75th percentile and the distribution of values. The PageSpeed Insights API runs Lighthouse for a URL and returns lab data together with field data when it exists. Use the CrUX API for field reports, and the PageSpeed Insights API for lab runs with the field data attached.

## 118: How do you call the PageSpeed Insights API?

Send a GET request to the `runPagespeed` endpoint with the URL, the strategy and an API key. The response contains the `lighthouseResult` object and the `loadingExperience` object for field data. Use an API key for regular use, because unauthenticated calls have a low quota.

```js
const params = new URLSearchParams({
  url: "https://example.com/",
  strategy: "mobile",
  key: process.env.PSI_API_KEY,
});

const response = await fetch(
  `https://www.googleapis.com/pagespeedonline/v5/runPagespeed?${params}`,
);
const data = await response.json();

console.log(data.lighthouseResult.categories.performance.score);
console.log(data.loadingExperience?.metrics?.LARGEST_CONTENTFUL_PAINT_MS);
```

## 119: What is the difference between origin and URL level field data?

Origin level field data aggregates all pages on a site, and URL level data covers one page. URL level data is more specific, but many pages do not have enough traffic for it. When PageSpeed Insights has URL data, it shows that. Otherwise it falls back to the origin data.

## 120: How do you enforce budgets for a monorepo with several apps?

Keep one Lighthouse CI config per app, and run each app's config in its own job. Use a budget file per app, so the limits match each app's pages. Run the jobs only when files change under that app's folder, using path filters in the CI system. This keeps the feedback fast and the limits meaningful.

## 121: How do you enforce budgets on pull requests without blocking every change?

Run Lighthouse CI as a pull request check, and set most assertions to `warn`. Make a small set of key budgets into `error`, such as the Largest Contentful Paint on the home page and the script size on the main route. Post the report as a comment or a link, so reviewers see the change without digging through logs.

## 122: How do you compare budgets between a pull request and the main branch?

Run Lighthouse on the base branch and on the pull request branch with the same settings. Save both results, then compare the metric values and the budget status. Some teams keep a baseline result on the main branch, so each pull request only runs one new test.

## 123: How do you keep a budget in sync when the site changes?

Review the budget values at a set point, such as each quarter or after a major release. Raise a budget only when the team agrees the cost is worth it, and tighten it when the page has improved. Keep the reason for each budget change in the commit or in the budget file's comments.

## 124: What are the risks of setting a budget too tight?

A tight budget causes many false failures from noise, so developers start to ignore the check or disable it. It also pushes the team to remove features just to pass the lab test, even when the real users are fine. Set the budgets from field data and the measured spread, not from a number that looks good.

## 125: What are the risks of setting a budget too loose?

A loose budget lets the page slowly get worse. Each change stays under the limit, and the total drift is only found later in field data. Review the trend graph and the field data regularly, because the budget can hide a long-term regression.

## 126: How would you design a performance budget for a new product?

Start by measuring the current baseline on the key pages with field data and several lab runs. Pick a small set of metrics that match the Core Web Vitals, then set the lab budgets with a margin above the baseline. Put the budgets into CI from day one, and review them each quarter. Keep the number of budgets small enough that each one has an owner.

## 127: How do you handle a budget failure on a deploy to production?

First confirm that the failure is real and not noise by re-running the test. If it is real, decide whether to roll back or to accept the cost. Record the decision in the team log, and open a ticket to fix the cause. A failing check on production should lead to a clear action, not an ignored alert.

## 128: How would you set up a Lighthouse CI pipeline for a site with a staging and a production environment?

Run the budget checks against staging on each pull request, with the same settings used for the baseline. After deploy to production, run a scheduled Lighthouse job on the key URLs and store the results in the Lighthouse CI server. Use the staging check to block merges and the production job to catch drift from outside changes, such as a third-party tag.

## 129: How do you test a page that renders differently for each user?

Use a fixed test account and a fixed set of data, so the page renders the same way on each run. Mock or block personalized widgets that change the layout or the content. Test the logged-out and the logged-in version as separate URLs, with their own budgets.

## 130: How does server rendering affect Lighthouse results?

Server-rendered pages send HTML that the browser can show before JavaScript loads, so First Contentful Paint and Largest Contentful Paint are often better. Hydration can still block the main thread, so Total Blocking Time can be high. Measure both the initial HTML and the hydration cost, and set budgets for each.

## 131: How do you find which resource is the Largest Contentful Paint element?

Open the `lcp-discovery-insight` or the `lcp-phases-insight` in the report. The insight names the LCP element and splits the time into phases, such as time to first byte, resource load delay, resource load duration and render delay. Use the phase breakdown to decide whether the fix belongs on the server, in the HTML or in the image.

## 132: What are the phases of Largest Contentful Paint?

The four phases are time to first byte, resource load delay, resource load duration and element render delay. Time to first byte covers the server and network. Resource load delay is the time before the browser starts to fetch the LCP resource. Resource load duration is the download time. Element render delay is the time between the download and the paint.

## 133: How do you fix a slow LCP caused by a late image discovery?

Add a `fetchpriority="high"` attribute to the LCP image, and make sure the image is in the HTML and not set in CSS or in JavaScript. Use a preload link when the image is only found late in the page. Don't lazy load the LCP image, because lazy loading delays the fetch.

```html
<link rel="preload" as="image" href="/hero.webp" fetchpriority="high" />
<img
  src="/hero.webp"
  alt="Product hero"
  width="1200"
  height="600"
  fetchpriority="high"
/>
```

## 134: How do you find the source of Cumulative Layout Shift?

Use the `cls-culprits-insight` in the report, or record a trace in the Performance panel and look at the layout shift markers. The culprits are usually images, ads, embeds or fonts that load late and push content down. Fix them by setting width and height attributes or CSS aspect ratio boxes, and by reserving space for late content.

## 135: How do font loading choices affect Lighthouse budgets?

Web fonts can cause layout shifts when the fallback font and the web font have different sizes. They can also delay text rendering while the browser waits for the font. The `font-display` insight shows these problems. Use `font-display: swap` or `optional`, preload the main font, and check the font size budget.

## 136: What does the render-blocking insight measure?

The render-blocking insight lists scripts and stylesheets that block the first paint. A stylesheet in the head blocks rendering until it loads. A synchronous script in the head blocks parsing too. Fix them by inlining critical CSS, moving scripts to the end of the body or marking them as `defer`, and loading non-critical CSS later.

## 137: Why does the duplicated JavaScript insight matter?

The duplicated JavaScript insight finds modules that appear in more than one bundle or more than once in the same bundle. Each copy adds parse and compile time and extra bytes. The fix is usually a shared chunk, a deduplication step in the bundler, or removing an extra version of a library.

## 138: What does the legacy JavaScript insight check?

The legacy JavaScript insight finds code that has polyfills or transpiled syntax for browsers that the site does not need to support. Those extra bytes add download and parse time for every visitor. Change the browserslist settings or the build target, so the output matches the browsers you support.

## 139: What is the use cache insight in Lighthouse 13?

The use cache insight checks whether the page's resources are served with cache lifetimes that let the browser reuse them on later visits. It points to resources with short or missing lifetimes. A good fix is to set long cache lifetimes on fingerprinted static files and short lifetimes on the HTML.

## 140: How do you set a budget for the document latency?

The document latency insight reports how long the main HTML document took to arrive. Read that insight in each run and treat large values as a server or CDN problem. Confirm the result with server-side monitoring, because a lab run only sees one request from one location.

## 141: How do you use Lighthouse with a custom audit or a custom config?

You can create a custom config that lists the audits and categories you need, and pass it to Lighthouse in Node.js or in the CLI with `--config-path`. Custom audits are JavaScript classes that extend the Lighthouse audit base class. Use them for checks that your team needs and that the default audits don't cover.

## 142: How do you keep Lighthouse runs fast in CI?

Run only the categories you need, use the `performance` category for budgets, and use a fixed number of runs. Reuse a browser and a built server across runs. Skip the upload step on every pull request if the reports are not needed. Keep the pipeline short, so developers still wait for the result.

## 143: What is the security concern with Lighthouse CI on public URLs?

The temporary public storage target uploads reports to a public URL. Those reports can include request headers, page content and the names of internal URLs. Use a private server or the filesystem target for private sites, and never send credentials to a public upload target.

## 144: How do you protect secrets in a Lighthouse CI run that uses a login script?

Read the credentials from CI secrets into environment variables, and use them only in the `puppeteerScript`. Don't print the values in the logs, and don't write them into the report. Use a test account with limited access, and rotate the password on a schedule.

## 145: How would you explain a score drop to a product manager?

Show the metric that dropped, the cause from the insight audit, and the change that caused it. Use the field data to show whether real users are affected. Say what the fix will cost in time and what the expected gain is. Keep the explanation in terms of user experience, such as how long the user waits before they can click.

## 146: How do you handle a budget that fails only in one region?

Run the same test from the regions that matter, using a CI service or a remote runner in each region. Compare the server latency and the CDN behavior, because those causes differ by region. Adjust the budget for the slow region only if the traffic justifies it, and fix the cause if the traffic is large.

## 147: What is the role of a CDN in Lighthouse results?

A CDN reduces the round trip time and the server response time for static files. A test from a region with no edge node can show slow results that real users don't see. Check the caching headers and the edge hit ratio, because a cache miss in a test run can make the score look much worse than normal.

## 148: How do you avoid false positives from browser extensions?

Run Lighthouse in a clean profile, with no extensions. The Chrome driver that Lighthouse uses starts a fresh profile by default, but a custom Chrome setup can load extensions. Check the flags in your launcher and remove anything that adds scripts or styles to the page.

## 149: How would you choose the right budgets for a page with a long list of items?

Use the same list size in each test, or use a fixed fixture with a known number of items. Set the budget for the DOM size and the script size, because long lists grow the DOM and add work. Test a second run with a larger list, so you see how the metrics scale before users find the limit.

## 150: What is your approach to adding Lighthouse budgets to an existing project with many problems?

Don't fail the build on day one. Measure the current state on the key pages, then set each budget at or slightly above the current value, so the check passes but any new regression fails. Tighten the budgets one step at a time as the team fixes the known problems. Track the trend so the progress is visible to the whole team.
