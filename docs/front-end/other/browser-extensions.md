# Browser Extensions Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions about browser extensions: 50 easy, 50 moderate and 50 advanced. The answers target Manifest V3, the only extension format Chrome loads now, and the Chrome extension APIs as they work in current Chrome. Where Firefox or Safari differ, the answer says so. Code examples use JavaScript, JSON manifests and HTML.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is a browser extension?](#1-what-is-a-browser-extension)
- [2: What files does a minimal Manifest V3 extension need?](#2-what-files-does-a-minimal-manifest-v3-extension-need)
- [3: What is the difference between Manifest V2 and Manifest V3?](#3-what-is-the-difference-between-manifest-v2-and-manifest-v3)
- [4: What is the background service worker in Manifest V3?](#4-what-is-the-background-service-worker-in-manifest-v3)
- [5: Why should you not depend on global variables in a Manifest V3 service worker?](#5-why-should-you-not-depend-on-global-variables-in-a-manifest-v3-service-worker)
- [6: What is a content script?](#6-what-is-a-content-script)
- [7: What is an extension page?](#7-what-is-an-extension-page)
- [8: What does the action key do in a Manifest V3 extension?](#8-what-does-the-action-key-do-in-a-manifest-v3-extension)
- [9: What does default_popup do?](#9-what-does-default_popup-do)
- [10: How do the popup, the options page and the side panel differ?](#10-how-do-the-popup-the-options-page-and-the-side-panel-differ)
- [11: What is the permissions field in the manifest for?](#11-what-is-the-permissions-field-in-the-manifest-for)
- [12: What is the difference between permissions and host_permissions?](#12-what-is-the-difference-between-permissions-and-host_permissions)
- [13: What does the activeTab permission do?](#13-what-does-the-activetab-permission-do)
- [14: What is optional_permissions used for?](#14-what-is-optional_permissions-used-for)
- [15: How does a popup send a message to the service worker?](#15-how-does-a-popup-send-a-message-to-the-service-worker)
- [16: What does returning true from an onMessage listener do?](#16-what-does-returning-true-from-an-onmessage-listener-do)
- [17: When do you use chrome.tabs.sendMessage?](#17-when-do-you-use-chrometabssendmessage)
- [18: How is chrome.storage.local different from localStorage?](#18-how-is-chromestoragelocal-different-from-localstorage)
- [19: What is chrome.storage.sync used for, and what are its limits?](#19-what-is-chromestoragesync-used-for-and-what-are-its-limits)
- [20: What is chrome.storage.session?](#20-what-is-chromestoragesession)
- [21: How do you declare a content script in the manifest?](#21-how-do-you-declare-a-content-script-in-the-manifest)
- [22: What does run_at do in a content script?](#22-what-does-run_at-do-in-a-content-script)
- [23: What is chrome.runtime.getURL used for?](#23-what-is-chromeruntimegeturl-used-for)
- [24: What is web_accessible_resources?](#24-what-is-web_accessible_resources)
- [25: How do you reload an unpacked extension during development?](#25-how-do-you-reload-an-unpacked-extension-during-development)
- [26: What is the chrome.runtime.onInstalled event used for?](#26-what-is-the-chromeruntimeoninstalled-event-used-for)
- [27: What is the extension ID and where does it come from?](#27-what-is-the-extension-id-and-where-does-it-come-from)
- [28: What does the chrome.tabs.query method do?](#28-what-does-the-chrometabsquery-method-do)
- [29: How is chrome.scripting.executeScript different from a manifest content script?](#29-how-is-chromescriptingexecutescript-different-from-a-manifest-content-script)
- [30: What permission do you need for context menus?](#30-what-permission-do-you-need-for-context-menus)
- [31: How do keyboard shortcuts work in an extension?](#31-how-do-keyboard-shortcuts-work-in-an-extension)
- [32: What are the icon fields in the manifest?](#32-what-are-the-icon-fields-in-the-manifest)
- [33: What is the difference between a packed and an unpacked extension?](#33-what-is-the-difference-between-a-packed-and-an-unpacked-extension)
- [34: Why does the version field in the manifest matter?](#34-why-does-the-version-field-in-the-manifest-matter)
- [35: What is chrome.runtime.connect, and when is it better than sendMessage?](#35-what-is-chromeruntimeconnect-and-when-is-it-better-than-sendmessage)
- [36: What is the default content security policy for Manifest V3 extension pages?](#36-what-is-the-default-content-security-policy-for-manifest-v3-extension-pages)
- [37: Why can't you use eval or new Function in a Manifest V3 extension page?](#37-why-cant-you-use-eval-or-new-function-in-a-manifest-v3-extension-page)
- [38: What is chrome.alarms used for?](#38-what-is-chromealarms-used-for)
- [39: What are the four storage areas in chrome.storage?](#39-what-are-the-four-storage-areas-in-chromestorage)
- [40: What does chrome.storage.onChanged do?](#40-what-does-chromestorageonchanged-do)
- [41: What is the difference between matches and exclude_matches in a content script?](#41-what-is-the-difference-between-matches-and-exclude_matches-in-a-content-script)
- [42: What does all_frames do in a content script?](#42-what-does-all_frames-do-in-a-content-script)
- [43: What is the format of a match pattern that uses a wildcard host?](#43-what-is-the-format-of-a-match-pattern-that-uses-a-wildcard-host)
- [44: What does chrome.action.setBadgeText do?](#44-what-does-chromeactionsetbadgetext-do)
- [45: What is chrome.runtime.lastError?](#45-what-is-chromeruntimelasterror)
- [46: What is the difference between a popup and a tab opened by chrome.tabs.create?](#46-what-is-the-difference-between-a-popup-and-a-tab-opened-by-chrometabscreate)
- [47: What does chrome.i18n do?](#47-what-does-chromei18n-do)
- [48: Why is the chrome.runtime.sendMessage response sometimes undefined?](#48-why-is-the-chromeruntimesendmessage-response-sometimes-undefined)
- [49: What is a host permission used for in a popup that reads the active tab?](#49-what-is-a-host-permission-used-for-in-a-popup-that-reads-the-active-tab)
- [50: How do you open the options page from the popup?](#50-how-do-you-open-the-options-page-from-the-popup)

### Moderate Questions (51-100)

- [51: How long does a Manifest V3 service worker stay running?](#51-how-long-does-a-manifest-v3-service-worker-stay-running)
- [52: Should you use a keep-alive trick to stop the service worker from sleeping?](#52-should-you-use-a-keep-alive-trick-to-stop-the-service-worker-from-sleeping)
- [53: How do you design the message contract between extension parts?](#53-how-do-you-design-the-message-contract-between-extension-parts)
- [54: Why should a service worker validate the sender of each message?](#54-why-should-a-service-worker-validate-the-sender-of-each-message)
- [55: How does chrome.scripting.executeScript return results?](#55-how-does-chromescriptingexecutescript-return-results)
- [56: How do you inject CSS with the scripting API?](#56-how-do-you-inject-css-with-the-scripting-api)
- [57: What is the difference between registerContentScripts and the manifest content_scripts key?](#57-what-is-the-difference-between-registercontentscripts-and-the-manifest-content_scripts-key)
- [58: How do you add and remove dynamic declarativeNetRequest rules?](#58-how-do-you-add-and-remove-dynamic-declarativenetrequest-rules)
- [59: What are static rulesets in declarativeNetRequest?](#59-what-are-static-rulesets-in-declarativenetrequest)
- [60: What is the difference between dynamic and session declarativeNetRequest rules?](#60-what-is-the-difference-between-dynamic-and-session-declarativenetrequest-rules)
- [61: How do you redirect or change headers with declarativeNetRequest?](#61-how-do-you-redirect-or-change-headers-with-declarativenetrequest)
- [62: What is declarativeNetRequestWithHostAccess?](#62-what-is-declarativenetrequestwithhostaccess)
- [63: How do you debug declarativeNetRequest rules?](#63-how-do-you-debug-declarativenetrequest-rules)
- [64: How do you request a permission at runtime?](#64-how-do-you-request-a-permission-at-runtime)
- [65: How do you check permissions the extension already has?](#65-how-do-you-check-permissions-the-extension-already-has)
- [66: What do chrome.permissions.onAdded and onRemoved do?](#66-what-do-chromepermissionsonadded-and-onremoved-do)
- [67: How do you store data that must survive an extension update?](#67-how-do-you-store-data-that-must-survive-an-extension-update)
- [68: Why can storage writes from two places overwrite each other?](#68-why-can-storage-writes-from-two-places-overwrite-each-other)
- [69: How does the side panel work in a Manifest V3 extension?](#69-how-does-the-side-panel-work-in-a-manifest-v3-extension)
- [70: How do you change the side panel for each tab?](#70-how-do-you-change-the-side-panel-for-each-tab)
- [71: What are the rules for opening the side panel from code?](#71-what-are-the-rules-for-opening-the-side-panel-from-code)
- [72: When do you need an offscreen document in a Manifest V3 extension?](#72-when-do-you-need-an-offscreen-document-in-a-manifest-v3-extension)
- [73: How do you create and use an offscreen document?](#73-how-do-you-create-and-use-an-offscreen-document)
- [74: When should you close an offscreen document?](#74-when-should-you-close-an-offscreen-document)
- [75: What are reasons and justification in the offscreen API?](#75-what-are-reasons-and-justification-in-the-offscreen-api)
- [76: How do you pass data between the page and a content script?](#76-how-do-you-pass-data-between-the-page-and-a-content-script)
- [77: What is the difference between isolated and MAIN worlds?](#77-what-is-the-difference-between-isolated-and-main-worlds)
- [78: What are the risks of running a content script in the MAIN world?](#78-what-are-the-risks-of-running-a-content-script-in-the-main-world)
- [79: Why can a content script's styles fail on a page with a strict CSP?](#79-why-can-a-content-scripts-styles-fail-on-a-page-with-a-strict-csp)
- [80: How do you run a content script after a single page app changes the URL?](#80-how-do-you-run-a-content-script-after-a-single-page-app-changes-the-url)
- [81: What does the webNavigation permission provide?](#81-what-does-the-webnavigation-permission-provide)
- [82: How do you change the toolbar icon for one tab?](#82-how-do-you-change-the-toolbar-icon-for-one-tab)
- [83: How do you update context menu items safely?](#83-how-do-you-update-context-menu-items-safely)
- [84: How do you show a notification with chrome.notifications?](#84-how-do-you-show-a-notification-with-chromenotifications)
- [85: How do you read cookies from an extension?](#85-how-do-you-read-cookies-from-an-extension)
- [86: How do you sign in with OAuth in an extension?](#86-how-do-you-sign-in-with-oauth-in-an-extension)
- [87: Why can a service worker fetch data from another origin without CORS errors?](#87-why-can-a-service-worker-fetch-data-from-another-origin-without-cors-errors)
- [88: How do you open a window or move a tab with the extensions API?](#88-how-do-you-open-a-window-or-move-a-tab-with-the-extensions-api)
- [89: How does the downloads API work?](#89-how-does-the-downloads-api-work)
- [90: How do you connect a content script to the service worker with a port?](#90-how-do-you-connect-a-content-script-to-the-service-worker-with-a-port)
- [91: How do you unit test code that calls the chrome namespace?](#91-how-do-you-unit-test-code-that-calls-the-chrome-namespace)
- [92: How do you run end to end tests for an extension?](#92-how-do-you-run-end-to-end-tests-for-an-extension)
- [93: How do you debug the service worker?](#93-how-do-you-debug-the-service-worker)
- [94: How do you debug a popup?](#94-how-do-you-debug-a-popup)
- [95: Why must content scripts be classic scripts, not ES modules?](#95-why-must-content-scripts-be-classic-scripts-not-es-modules)
- [96: How do you add TypeScript types for the chrome namespace?](#96-how-do-you-add-typescript-types-for-the-chrome-namespace)
- [97: How do you handle errors in production extensions?](#97-how-do-you-handle-errors-in-production-extensions)
- [98: What is the webextension-polyfill library for?](#98-what-is-the-webextension-polyfill-library-for)
- [99: What are the main Firefox differences for a Manifest V3 extension?](#99-what-are-the-main-firefox-differences-for-a-manifest-v3-extension)
- [100: How does Safari support browser extensions?](#100-how-does-safari-support-browser-extensions)

### Advanced Questions (101-150)

- [101: How do you design long running background work in a service worker?](#101-how-do-you-design-long-running-background-work-in-a-service-worker)
- [102: How does the cost of service worker startup affect design?](#102-how-does-the-cost-of-service-worker-startup-affect-design)
- [103: Why must event listeners be added at the top level of the service worker?](#103-why-must-event-listeners-be-added-at-the-top-level-of-the-service-worker)
- [104: What happens to a port when the service worker stops?](#104-what-happens-to-a-port-when-the-service-worker-stops)
- [105: How does declarativeNetRequest differ from the webRequest blocking API?](#105-how-does-declarativenetrequest-differ-from-the-webrequest-blocking-api)
- [106: What features were lost when migrating from webRequest blocking to declarativeNetRequest?](#106-what-features-were-lost-when-migrating-from-webrequest-blocking-to-declarativenetrequest)
- [107: What is the main XSS risk in a content script?](#107-what-is-the-main-xss-risk-in-a-content-script)
- [108: How do you limit which websites can message your extension?](#108-how-do-you-limit-which-websites-can-message-your-extension)
- [109: How do web accessible resources leak information?](#109-how-do-web-accessible-resources-leak-information)
- [110: Where should an extension store access tokens and secrets?](#110-where-should-an-extension-store-access-tokens-and-secrets)
- [111: What does the remote code policy allow and forbid?](#111-what-does-the-remote-code-policy-allow-and-forbid)
- [112: How does least privilege affect review and users?](#112-how-does-least-privilege-affect-review-and-users)
- [113: What do Chrome Web Store reviewers check?](#113-what-do-chrome-web-store-reviewers-check)
- [114: What is the Limited Use policy for user data?](#114-what-is-the-limited-use-policy-for-user-data)
- [115: What steps are needed to publish an extension to the Chrome Web Store?](#115-what-steps-are-needed-to-publish-an-extension-to-the-chrome-web-store)
- [116: How do updates reach users, and what should you watch for?](#116-how-do-updates-reach-users-and-what-should-you-watch-for)
- [117: Why should you avoid sending large payloads between contexts?](#117-why-should-you-avoid-sending-large-payloads-between-contexts)
- [118: How do you keep a content script fast on heavy pages?](#118-how-do-you-keep-a-content-script-fast-on-heavy-pages)
- [119: How do you clean up a content script when the extension reloads?](#119-how-do-you-clean-up-a-content-script-when-the-extension-reloads)
- [120: What does the "Extension context invalidated" error mean?](#120-what-does-the-extension-context-invalidated-error-mean)
- [121: How do you keep a popup, a side panel and the service worker in sync?](#121-how-do-you-keep-a-popup-a-side-panel-and-the-service-worker-in-sync)
- [122: How does incognito access work for an extension?](#122-how-does-incognito-access-work-for-an-extension)
- [123: What edge cases do you handle for offscreen documents?](#123-what-edge-cases-do-you-handle-for-offscreen-documents)
- [124: What are the trade-offs of persistAcrossSessions for dynamic content scripts?](#124-what-are-the-trade-offs-of-persistacrosssessions-for-dynamic-content-scripts)
- [125: How would you design a tracker blocking extension?](#125-how-would-you-design-a-tracker-blocking-extension)
- [126: How would you build a text highlighter that works only when the user asks for it?](#126-how-would-you-build-a-text-highlighter-that-works-only-when-the-user-asks-for-it)
- [127: How would you sync user settings across devices?](#127-how-would-you-sync-user-settings-across-devices)
- [128: How do you read content inside a shadow DOM from a content script?](#128-how-do-you-read-content-inside-a-shadow-dom-from-a-content-script)
- [129: How do you handle OAuth token expiry in an extension?](#129-how-do-you-handle-oauth-token-expiry-in-an-extension)
- [130: How do you handle Chrome API changes and deprecations?](#130-how-do-you-handle-chrome-api-changes-and-deprecations)
- [131: Why is the chrome.management API sensitive?](#131-why-is-the-chromemanagement-api-sensitive)
- [132: What are the limits of chrome.tabs.captureVisibleTab?](#132-what-are-the-limits-of-chrometabscapturevisibletab)
- [133: How do you handle keyboard shortcut conflicts?](#133-how-do-you-handle-keyboard-shortcut-conflicts)
- [134: How do you inject into iframes on other origins?](#134-how-do-you-inject-into-iframes-on-other-origins)
- [135: How do you test and build an extension for Chrome and Firefox from one codebase?](#135-how-do-you-test-and-build-an-extension-for-chrome-and-firefox-from-one-codebase)
- [136: What storage options does a service worker have for large data?](#136-what-storage-options-does-a-service-worker-have-for-large-data)
- [137: How do enterprises deploy and configure extensions?](#137-how-do-enterprises-deploy-and-configure-extensions)
- [138: How do you measure the performance cost of an extension?](#138-how-do-you-measure-the-performance-cost-of-an-extension)
- [139: What is special about BroadcastChannel and Web Locks in extensions?](#139-what-is-special-about-broadcastchannel-and-web-locks-in-extensions)
- [140: How do you keep a popup's draft text when the popup closes?](#140-how-do-you-keep-a-popups-draft-text-when-the-popup-closes)
- [141: Does Chrome guarantee message order between contexts?](#141-does-chrome-guarantee-message-order-between-contexts)
- [142: What is cosmetic filtering, and when should you use CSS instead of JavaScript?](#142-what-is-cosmetic-filtering-and-when-should-you-use-css-instead-of-javascript)
- [143: How do you run code that needs eval in an extension?](#143-how-do-you-run-code-that-needs-eval-in-an-extension)
- [144: How do you handle large file processing in an extension?](#144-how-do-you-handle-large-file-processing-in-an-extension)
- [145: How do you measure feature use without loading third party analytics code?](#145-how-do-you-measure-feature-use-without-loading-third-party-analytics-code)
- [146: How do you change storage formats when old versions may still run?](#146-how-do-you-change-storage-formats-when-old-versions-may-still-run)
- [147: Why can a content script at document_start still see a page before its own scripts run, and what risk does that create?](#147-why-can-a-content-script-at-document_start-still-see-a-page-before-its-own-scripts-run-and-what-risk-does-that-create)
- [148: How does an extension use the user's login session on a website?](#148-how-does-an-extension-use-the-users-login-session-on-a-website)
- [149: What should a release checklist for an extension include?](#149-what-should-a-release-checklist-for-an-extension-include)
- [150: How would you design an extension that auto-fills forms with a user's saved data?](#150-how-would-you-design-an-extension-that-auto-fills-forms-with-a-users-saved-data)

---

# Easy Questions (1-50)

## 1: What is a browser extension?

A browser extension is a small package of HTML, CSS, JavaScript and images that adds features to a browser. It can change how pages look, react to what the user does, add toolbar buttons, store settings, and talk to web servers. Extensions are installed from a store or loaded from a folder during development, and they run with the permissions the user approves.

## 2: What files does a minimal Manifest V3 extension need?

At minimum you need a `manifest.json` file at the root. Everything else is optional and depends on the features you use. A small extension with a toolbar popup usually has `manifest.json`, `popup.html` and `popup.js`, plus icons.

```json
{
  "manifest_version": 3,
  "name": "Hello Popup",
  "version": "1.0.0",
  "action": {
    "default_popup": "popup.html",
    "default_icon": "icon.png"
  }
}
```

## 3: What is the difference between Manifest V2 and Manifest V3?

Manifest V3 replaces persistent background pages with service workers, swaps `browser_action` and `page_action` for a single `action` key, and replaces the blocking `webRequest` API with `declarativeNetRequest` for most blocking use cases. It also tightens the content security policy so that remote code is not allowed. Chrome no longer loads Manifest V2 extensions, so new work should target V3.

## 4: What is the background service worker in Manifest V3?

The background script is declared as a service worker in the manifest. It listens for events such as messages, alarms, tab updates and extension installs, and it handles the logic that does not belong to a page. It has no DOM, so it cannot use `window`, `document` or `localStorage`.

```json
{
  "background": {
    "service_worker": "background.js",
    "type": "module"
  }
}
```

## 5: Why should you not depend on global variables in a Manifest V3 service worker?

Chrome stops an idle service worker after a short period, and it can stop one during long work too. When the next event arrives, the worker starts again with an empty global scope. Variables kept in memory are lost. Store state in `chrome.storage` or another persistent storage area, and register event listeners at the top level of the script so that they are attached every time the worker starts.

## 6: What is a content script?

A content script is JavaScript that runs inside a web page. It can read and change the page DOM, and it can listen to page events. It runs in an isolated world by default, so it does not share JavaScript variables with the page. It can talk to the rest of the extension through messaging, but it cannot call most extension APIs directly.

## 7: What is an extension page?

An extension page is an HTML page that belongs to the extension and runs under the extension origin, such as `chrome-extension://<id>/popup.html`. Popups, options pages, side panels and offscreen documents are all extension pages. They can call most `chrome.*` APIs, and they are not subject to the same restrictions as content scripts.

## 8: What does the action key do in a Manifest V3 extension?

The `action` key replaces `browser_action` and `page_action` from Manifest V2. It controls the toolbar button: its icon, its tooltip through `default_title`, and what happens on click. You can set `default_popup` to open an HTML page, or leave it out and listen to `chrome.action.onClicked` in the service worker.

## 9: What does default_popup do?

`default_popup` is a path to an HTML file that opens when the user clicks the toolbar button. The popup stays open only while it has focus. When the user clicks elsewhere, the popup closes and its JavaScript stops, so the popup should not hold state that it needs later. Keep long-lived state in storage or in the service worker.

## 10: How do the popup, the options page and the side panel differ?

The popup is a small transient window that opens from the toolbar button and closes when focus moves away. The options page is a full tab that the user opens from the extension's settings or from `chrome.runtime.openOptionsPage()`. The side panel is a panel that stays beside the page content until the user closes it. Use the popup for quick actions, the options page for settings, and the side panel for longer tasks that need to stay open.

## 11: What is the permissions field in the manifest for?

The `permissions` field lists the browser APIs the extension needs, such as `storage`, `tabs`, `scripting` or `contextMenus`. Chrome shows these permissions to the user at install time, and the more sensitive ones lead to bigger warnings. Only request what the code uses, because reviewers and users both look at this list.

## 12: What is the difference between permissions and host_permissions?

`permissions` covers API access, while `host_permissions` covers which websites the extension can read from and interact with. For example, `"storage"` goes in `permissions`, and `"https://example.com/*"` goes in `host_permissions`. Host permissions control content script injection on those sites, reading page URLs and cookies, and network requests that the extension needs to make or block.

```json
{
  "permissions": ["storage", "scripting"],
  "host_permissions": ["https://example.com/*"]
}
```

## 13: What does the activeTab permission do?

`activeTab` gives the extension temporary access to the current tab when the user invokes the extension, for example by clicking the toolbar button or using a keyboard shortcut. The access lasts until the tab navigates or closes. It avoids asking for broad host permissions, which makes the install prompt shorter and the review easier.

## 14: What is optional_permissions used for?

`optional_permissions` and `optional_host_permissions` declare permissions the extension can ask for later, after install. The extension calls `chrome.permissions.request()` when a feature needs them, and the user sees a prompt at that point. This is good practice when a feature is not needed right away, because users are more willing to grant access when they know why it is needed.

## 15: How does a popup send a message to the service worker?

The popup calls `chrome.runtime.sendMessage()`, and the service worker listens with `chrome.runtime.onMessage`. The message can be any JSON-serializable value.

```js
// popup.js
const response = await chrome.runtime.sendMessage({ type: "GET_COUNT" });
console.log(response.count);
```

```js
// background.js
chrome.runtime.onMessage.addListener((message, sender, sendResponse) => {
  if (message.type === "GET_COUNT") {
    sendResponse({ count: 42 });
  }
  // Returning true is only needed for async work. This case is synchronous.
});
```

## 16: What does returning true from an onMessage listener do?

When a listener calls `sendResponse` after the listener function has returned, the message port would close first unless the listener returns `true`. Returning `true` tells Chrome to keep the channel open until `sendResponse` is called. If the listener is async and you return a Promise instead, Chrome does not support that directly for `onMessage` in every case, so the safe pattern is to call `sendResponse` from inside the async code and return `true` from the listener.

## 17: When do you use chrome.tabs.sendMessage?

Use `chrome.tabs.sendMessage(tabId, message)` when the service worker or a popup needs to send a message to a content script in a specific tab. The message goes to every content script in that tab's frames, unless you pass `frameId` to target one frame. The content script receives it through its own `chrome.runtime.onMessage` listener.

## 18: How is chrome.storage.local different from localStorage?

`chrome.storage.local` is an extension storage area that the service worker, popups, options pages and content scripts can all reach. It stores values as JSON, it is asynchronous, and it does not follow the origin rules that `localStorage` uses for web pages. Data in `localStorage` belongs to a page's origin, so an extension cannot read it from the service worker at all.

```js
await chrome.storage.local.set({ theme: "dark" });
const { theme } = await chrome.storage.local.get("theme");
```

## 19: What is chrome.storage.sync used for, and what are its limits?

`chrome.storage.sync` stores data that Chrome syncs across the user's signed-in browsers. It is good for small preferences. The total size limit is 102400 bytes, each item can be up to 8192 bytes, and there is a cap of 512 items. Writes that exceed these limits fail. For larger data, use `chrome.storage.local`.

## 20: What is chrome.storage.session?

`chrome.storage.session` is an in-memory storage area that lasts for the browser session. It is cleared when the extension is reloaded, updated or disabled, and when the browser closes. It is useful for temporary state that the service worker needs across restarts. By default, only extension contexts can read it, and content scripts need `setAccessLevel()` to get access.

## 21: How do you declare a content script in the manifest?

Use the `content_scripts` key. Each entry lists URL patterns in `matches`, the files to inject in `js` or `css`, and optionally `run_at`.

```json
{
  "content_scripts": [
    {
      "matches": ["https://example.com/*"],
      "js": ["content.js"],
      "run_at": "document_idle"
    }
  ]
}
```

## 22: What does run_at do in a content script?

`run_at` sets when the script is injected. `document_start` runs before the page builds the DOM, `document_end` runs after the DOM is parsed but before images and subresources finish loading, and `document_idle` (the default) runs after the page has finished loading or after a short wait. Use `document_start` only when you must change the page before its scripts run, because that is the least safe timing.

## 23: What is chrome.runtime.getURL used for?

`chrome.runtime.getURL(path)` returns the full URL of a file inside the extension, such as `chrome-extension://<id>/images/logo.png`. Use it when you need to reference an extension file from a page, an `img` tag, or a `fetch` call. Do not build these URLs by hand, because the extension ID is not fixed in every environment.

## 24: What is web_accessible_resources?

`web_accessible_resources` lists extension files that web pages or other extensions may load directly. Without an entry here, a page cannot load an extension file by URL. In Manifest V3, the entry must name the matching sites or extension IDs, which limits who can reach those files.

```json
{
  "web_accessible_resources": [
    {
      "resources": ["images/banner.png"],
      "matches": ["https://example.com/*"]
    }
  ]
}
```

## 25: How do you reload an unpacked extension during development?

Open `chrome://extensions`, turn on Developer mode, and click the reload icon on the extension card. Then reload the pages that the content scripts touch, because old content scripts stay attached to tabs that were open before the reload. The service worker can also be restarted from the same page with the "service worker" link.

## 26: What is the chrome.runtime.onInstalled event used for?

`chrome.runtime.onInstalled` fires when the extension is installed, updated, or when Chrome itself updates. The event has a `reason` field, so you can run first-time setup only on `install` and migrate data on `update`. A common use is setting default values in `chrome.storage`.

```js
chrome.runtime.onInstalled.addListener(async ({ reason }) => {
  if (reason === "install") {
    await chrome.storage.local.set({ enabled: true });
  }
});
```

## 27: What is the extension ID and where does it come from?

The extension ID is a 32-character string of letters a to p that identifies the extension. For packed extensions published to the Chrome Web Store, Google assigns it. For unpacked extensions, Chrome derives it from the folder path, so it can change when the folder moves. The ID is needed for URLs like `chrome-extension://<id>/` and for `externally_connectable`.

## 28: What does the chrome.tabs.query method do?

`chrome.tabs.query(queryInfo)` returns the tabs that match the filter, such as the active tab in the current window. It needs the `tabs` permission only to read the `url` and `title` fields. Without `tabs`, you still get the tab IDs.

```js
const [tab] = await chrome.tabs.query({ active: true, currentWindow: true });
console.log(tab.id);
```

## 29: How is chrome.scripting.executeScript different from a manifest content script?

A manifest content script is injected automatically on pages that match its patterns, and it is set up when the extension loads. `chrome.scripting.executeScript()` injects code on demand, into a tab the user has chosen, and it needs the `scripting` permission plus access to that tab's host. Use the manifest for always-on behavior and `executeScript` for actions the user triggers.

## 30: What permission do you need for context menus?

Add `contextMenus` to `permissions`, then create items with `chrome.contextMenus.create()`. Listen to `chrome.contextMenus.onClicked` to handle the click. Menu items are usually created inside `onInstalled`, so they are not added again each time the service worker starts.

```js
chrome.runtime.onInstalled.addListener(() => {
  chrome.contextMenus.create({
    id: "save-selection",
    title: "Save selection",
    contexts: ["selection"],
  });
});
```

## 31: How do keyboard shortcuts work in an extension?

Declare a `commands` key in the manifest with a suggested key combination, then listen to `chrome.commands.onCommand` in the service worker. Chrome lets the user change the shortcut at `chrome://extensions/shortcuts`. Chrome limits how many shortcuts an extension can declare, and the `_execute_action` command is reserved to open the popup.

```json
{
  "commands": {
    "toggle-feature": {
      "suggested_key": { "default": "Ctrl+Shift+Y" },
      "description": "Toggle the feature"
    }
  }
}
```

## 32: What are the icon fields in the manifest?

The top-level `icons` key sets the icons used on the extensions page and in the Chrome Web Store. `action.default_icon` sets the toolbar icon. Provide several sizes, such as 16, 32, 48 and 128 pixels, so the browser can pick a good one for the screen density.

## 33: What is the difference between a packed and an unpacked extension?

An unpacked extension is a folder that you load from `chrome://extensions` with "Load unpacked", which is common during development. A packed extension is a `.crx` file produced by packing the folder, and the Chrome Web Store distributes packaged extensions. You upload a zip of the folder to the Web Store, not a `.crx`, so the store can sign it.

## 34: Why does the version field in the manifest matter?

Chrome uses `version` to decide whether an update is newer than the installed copy. It must be one to four dot-separated integers, such as `1.2.3`. If the version does not go up, Chrome does not treat the package as an update, and users stay on the old code.

## 35: What is chrome.runtime.connect, and when is it better than sendMessage?

`chrome.runtime.connect()` opens a long-lived port between two contexts, such as a popup and a service worker. Use it when you send many messages over time, when you need to know when the other side disconnects, or when you need to keep an exchange going. For a single request and response, `sendMessage` is simpler.

```js
const port = chrome.runtime.connect({ name: "live-updates" });
port.postMessage({ type: "SUBSCRIBE" });
port.onMessage.addListener((msg) => console.log(msg));
```

## 36: What is the default content security policy for Manifest V3 extension pages?

Extension pages use a strict default policy of `script-src 'self'; object-src 'self';`. Scripts must come from the extension package, so inline script tags and remote scripts do not run. You can change the policy with `content_security_policy.extension_pages`, but you cannot allow remote code.

## 37: Why can't you use eval or new Function in a Manifest V3 extension page?

The default policy blocks `eval` and `new Function` because they run strings as code. Running code that was not in the package breaks the review process and the security model. If a library needs dynamic code, refactor it to avoid code generation or use a sandboxed page, which has its own policy and can run code that the extension page cannot.

## 38: What is chrome.alarms used for?

`chrome.alarms` schedules code to run at a later time or on a repeating interval. Because a service worker can be stopped, a `setTimeout` or `setInterval` in the service worker is not reliable for long delays. Alarms survive service worker restarts, and the `alarms` event wakes the worker up when they fire.

```js
chrome.alarms.create("sync-data", { periodInMinutes: 15 });
chrome.alarms.onAlarm.addListener((alarm) => {
  if (alarm.name === "sync-data") syncData();
});
```

## 39: What are the four storage areas in chrome.storage?

The four areas are `local`, `sync`, `session` and `managed`. `local` holds data on the device, `sync` holds small data that syncs across browsers, and `session` holds memory-only data for the browser session. `managed` is read-only and holds policy values set by an administrator through enterprise policy.

## 40: What does chrome.storage.onChanged do?

`chrome.storage.onChanged` fires when values in any storage area change, and it reports the old and new values for each key that changed. Popups, options pages and content scripts can listen to it to update their display when another part of the extension writes the value.

```js
chrome.storage.onChanged.addListener((changes, areaName) => {
  if (areaName === "local" && changes.theme) {
    console.log(changes.theme.oldValue, changes.theme.newValue);
  }
});
```

## 41: What is the difference between matches and exclude_matches in a content script?

`matches` lists the URL patterns where the content script runs, and `exclude_matches` removes specific URLs from that list. For example, you could match every page on a domain and exclude its login page. Both use the same match pattern syntax as host permissions.

## 42: What does all_frames do in a content script?

By default, a content script runs only in the top frame of a page. Setting `all_frames` to `true` also injects it into iframes whose URL matches `matches`. Use it when the feature must work inside embedded frames, and keep the matching pattern narrow, because more frames means more code running on more pages.

## 43: What is the format of a match pattern that uses a wildcard host?

A match pattern has three parts: the scheme, the host and the path. The scheme can be `http`, `https`, `file` or `*`. The host can start with `*.` to match subdomains, and the path can use `*` as a wildcard. `<all_urls>` matches every URL the extension can access, but it is broad and draws review attention.

## 44: What does chrome.action.setBadgeText do?

`chrome.action.setBadgeText({ text: '3' })` puts a short label on the toolbar icon. Badge text can be a few characters, and the extension can set a different one per tab by passing `tabId`. A common use is showing a count of matching items on the current page.

```js
chrome.action.setBadgeText({ text: "3", tabId: tab.id });
chrome.action.setBadgeBackgroundColor({ color: "#2a6df4" });
```

## 45: What is chrome.runtime.lastError?

`chrome.runtime.lastError` is set after an asynchronous callback-style call fails, such as when no receiver exists for a message. You must read it inside the callback, or Chrome logs an "Unchecked runtime.lastError" warning. With Promise-based calls, the call rejects instead, so `try` and `catch` is the usual pattern in modern code.

## 46: What is the difference between a popup and a tab opened by chrome.tabs.create?

A popup is part of the toolbar UI, and it closes when the user clicks elsewhere. A tab created with `chrome.tabs.create({ url: chrome.runtime.getURL('page.html') })` is a normal browser tab that stays open until the user closes it. Use a tab for a full screen workflow, such as a setup wizard or a report.

## 47: What does chrome.i18n do?

`chrome.i18n` provides localized strings for the extension. You put translated strings in `_locales/<language>/messages.json`, set `default_locale` in the manifest, and read strings with `chrome.i18n.getMessage()`. Names in the manifest, such as `name` and `description`, can reference these messages using the `MSG` placeholder syntax.

```json
{
  "default_locale": "en",
  "name": "Tab Notes",
  "description": "Take notes on any page"
}
```

## 48: Why is the chrome.runtime.sendMessage response sometimes undefined?

A message reaches no listener if no page or service worker has registered `onMessage`, or if the listener does not call `sendResponse`. In that case the sender gets an error or `undefined`. Check that the receiving context is running, that the listener handles the message type, and that async listeners return `true` before responding.

## 49: What is a host permission used for in a popup that reads the active tab?

With `host_permissions` for the site, the popup can call `chrome.scripting.executeScript` on that site's tabs, read tab URLs, and use the `tabs` API for those URLs. Without host access, `tab.url` can be missing, and script injection fails with a permission error. If the user only clicks the toolbar button, `activeTab` can supply temporary access instead.

## 50: How do you open the options page from the popup?

Call `chrome.runtime.openOptionsPage()`. Declare the page in the manifest with `options_ui`, setting `page` to the HTML file and `open_in_tab` to `true` if you want it to open in a full tab instead of an embedded frame in the extensions page.

```json
{
  "options_ui": {
    "page": "options.html",
    "open_in_tab": true
  }
}
```

# Moderate Questions (51-100)

## 51: How long does a Manifest V3 service worker stay running?

Chrome stops a service worker after roughly 30 seconds without events or extension API calls. Each event or API call resets that timer, and Chrome also limits how long a single event can run before the worker is stopped. Design the worker to finish a task quickly, save its results, and then return, instead of assuming it will stay alive.

## 52: Should you use a keep-alive trick to stop the service worker from sleeping?

Avoid it. Tricks such as sending a message to itself every 20 seconds or holding a port open can break in future Chrome versions, and reviewers may reject them. The supported approach is to store state in `chrome.storage`, use `chrome.alarms` for scheduled work, and let the worker restart when an event arrives.

## 53: How do you design the message contract between extension parts?

Use a small set of typed messages, each with a `type` field and a payload, and keep the list in one shared module. Return a result object with a clear shape, such as `{ ok: true, data }` or `{ ok: false, error }`. This makes it easy to add new messages and to test each handler on its own.

```js
// shared/messages.js
export const MSG = {
  SAVE_NOTE: "SAVE_NOTE",
  GET_NOTES: "GET_NOTES",
};
```

## 54: Why should a service worker validate the sender of each message?

`sender` tells you where a message came from. Messages from your own popup or service worker have `sender.id` equal to `chrome.runtime.id`. Messages from content scripts or other extensions can be sent by any page the content script runs on, so they should be treated as untrusted input. Check `sender.id`, check `sender.url` or `sender.origin` when it matters, and validate the payload shape before using it.

```js
chrome.runtime.onMessage.addListener((message, sender, sendResponse) => {
  if (sender.id !== chrome.runtime.id) return;
  // handle message
});
```

## 55: How does chrome.scripting.executeScript return results?

It returns an array with one entry per injected frame. Each entry has `result`, which is the value the injected function returned, plus `frameId` and `documentId`. The injected function is serialized and run in the page, so it cannot use variables from the service worker. Pass data in with `args`.

```js
const [{ result }] = await chrome.scripting.executeScript({
  target: { tabId: tab.id },
  func: (selector) => document.querySelectorAll(selector).length,
  args: ["img"],
});
console.log(result);
```

## 56: How do you inject CSS with the scripting API?

Use `chrome.scripting.insertCSS()` with a `target` and either `css` text or `files`. Call `chrome.scripting.removeCSS()` with the same arguments to undo it. Keep track of what you injected, because removing CSS needs the exact same text or file list.

```js
await chrome.scripting.insertCSS({
  target: { tabId: tab.id },
  css: ".promo { display: none !important; }",
});
```

## 57: What is the difference between registerContentScripts and the manifest content_scripts key?

The manifest is static, so its scripts are fixed when the extension is installed or updated. `chrome.scripting.registerContentScripts()` adds scripts at runtime, which helps when the match patterns depend on user settings. You can change them later with `updateContentScripts()`, list them with `getRegisteredContentScripts()`, and remove them with `unregisterContentScripts()`. Each dynamic script needs a unique `id`.

## 58: How do you add and remove dynamic declarativeNetRequest rules?

Use `chrome.declarativeNetRequest.updateDynamicRules()`. Each rule has a numeric `id` that must be unique, a `priority`, an `action`, and a `condition`. To change a rule, remove the old ID and add the new rule in the same call, because the update is applied as one change.

```js
await chrome.declarativeNetRequest.updateDynamicRules({
  removeRuleIds: [1001],
  addRules: [
    {
      id: 1001,
      priority: 1,
      action: { type: "block" },
      condition: {
        urlFilter: "||ads.example.com",
        resourceTypes: ["script", "image"],
      },
    },
  ],
});
```

## 59: What are static rulesets in declarativeNetRequest?

A static ruleset is a JSON file of rules that ships with the extension and is listed under `declarative_net_request.rule_resources`. Each ruleset has an `id`, a `path`, and an `enabled` flag. Users can enable or disable rulesets, and the extension can toggle them with `updateEnabledRulesets()`. Static rulesets are good for large lists, such as filter lists, that do not change often.

```json
{
  "declarative_net_request": {
    "rule_resources": [
      {
        "id": "default_rules",
        "enabled": true,
        "path": "rules/default.json"
      }
    ]
  },
  "permissions": ["declarativeNetRequest"],
  "host_permissions": ["<all_urls>"]
}
```

## 60: What is the difference between dynamic and session declarativeNetRequest rules?

Dynamic rules stay across browser restarts and extension updates until they are removed. Session rules last only for the current browser session and are cleared when the browser restarts or the extension reloads. Use session rules for temporary blocks, such as a block that lasts until the user closes the tab. Dynamic rules allow up to 30000 safe rules, and session rules allow up to 5000.

## 61: How do you redirect or change headers with declarativeNetRequest?

Use `redirect` or `modifyHeaders` actions. A redirect can send the request to a file inside the extension with `extensionPath`, to a URL with `url`, or change only part of the URL with a transform. `modifyHeaders` can add, set or remove request or response headers.

```js
const rules = [
  {
    id: 2001,
    priority: 1,
    action: {
      type: "redirect",
      redirect: { extensionPath: "/blocked.html" },
    },
    condition: {
      urlFilter: "||tracker.example",
      resourceTypes: ["main_frame"],
    },
  },
  {
    id: 2002,
    priority: 1,
    action: {
      type: "modifyHeaders",
      requestHeaders: [{ header: "DNT", operation: "set", value: "1" }],
    },
    condition: { urlFilter: "||example.com", resourceTypes: ["main_frame"] },
  },
];
await chrome.declarativeNetRequest.updateDynamicRules({ addRules: rules });
```

## 62: What is declarativeNetRequestWithHostAccess?

It is a permission for extensions that need to block or modify requests on sites they have host access to, without asking for the broader `declarativeNetRequest` permission. It limits the rules to the sites the user has granted access to, through `host_permissions` or `activeTab`. Use it when you need declarativeNetRequest features on a narrow set of sites.

## 63: How do you debug declarativeNetRequest rules?

Use `chrome.declarativeNetRequest.testMatchOutcome()` to check whether a request would match a rule before you rely on it. To see which rules actually matched, use `getMatchedRules()`, which needs the `declarativeNetRequestFeedback` permission. Check the docs for the exact permission each call needs. Also check that the rule IDs are unique, because an invalid update is rejected and no rule changes.

## 64: How do you request a permission at runtime?

Call `chrome.permissions.request()` with the `permissions` or `origins` you need. The request must come from a user gesture, such as a click handler in the popup or options page. The call resolves to `true` if the user accepts. Only permissions declared in `optional_permissions` or `optional_host_permissions` can be requested.

```js
button.addEventListener("click", async () => {
  const granted = await chrome.permissions.request({
    origins: ["https://example.org/*"],
  });
  if (!granted) showMessage("Access was not granted");
});
```

## 65: How do you check permissions the extension already has?

Use `chrome.permissions.contains()` to check a permission or origin, and `chrome.permissions.getAll()` to list everything granted. Check before you call an API that needs the permission, so you can show a clear message or request it instead of letting the call fail.

## 66: What do chrome.permissions.onAdded and onRemoved do?

They fire when the user grants or removes optional permissions, including permissions removed from the extension's settings page. Listen to them to turn features on or off, and to clean up any stored data or rules that depend on the removed access. Without this, the extension can keep running rules for sites it no longer has access to.

## 67: How do you store data that must survive an extension update?

Use `chrome.storage.local` with a schema version key, and run migrations in `chrome.runtime.onInstalled` when `reason` is `update`. Each migration reads the stored version, transforms the data, and writes the new version. Keep old migrations in the code until you are sure all users have moved past them.

```js
const CURRENT_VERSION = 2;

chrome.runtime.onInstalled.addListener(async ({ reason }) => {
  if (reason !== "update") return;
  const { schemaVersion = 1 } = await chrome.storage.local.get("schemaVersion");
  if (schemaVersion < 2) {
    // migrate v1 data to v2
  }
  await chrome.storage.local.set({ schemaVersion: CURRENT_VERSION });
});
```

## 68: Why can storage writes from two places overwrite each other?

`chrome.storage` has no transactions. If the popup and the service worker both read a value, change it and write it back, the second write can erase the first change. Route writes through one place, such as the service worker, or keep the data split into separate keys so that different writers do not touch the same key.

## 69: How does the side panel work in a Manifest V3 extension?

Declare a `side_panel` key in the manifest with a `default_path`, and add the `sidePanel` permission. The side panel is an extension page that stays next to the web page. You can open it from a toolbar click by calling `chrome.sidePanel.setPanelBehavior({ openPanelOnActionClick: true })`, or open it from a context menu or keyboard command.

```json
{
  "permissions": ["sidePanel"],
  "side_panel": {
    "default_path": "panel.html"
  }
}
```

## 70: How do you change the side panel for each tab?

Call `chrome.sidePanel.setOptions()` with a `tabId`, a `path`, and `enabled`. The options apply only to that tab, so you can show different panels on different sites, or turn the panel off for pages that do not need it. Calls without `tabId` set the default for all tabs.

```js
await chrome.sidePanel.setOptions({
  tabId: tab.id,
  path: "panels/shopping.html",
  enabled: true,
});
```

## 71: What are the rules for opening the side panel from code?

`chrome.sidePanel.open()` needs a user gesture, and it needs a `tabId` or `windowId` to know where to show the panel. Calling it from a timer or from a message that did not start from a user action fails. If background work needs to show the panel, tell the user what to click, and open the panel from that click handler.

## 72: When do you need an offscreen document in a Manifest V3 extension?

A service worker has no DOM, no `Audio` element, and no clipboard access for some operations. When you need one of these, create an offscreen document, which is a hidden extension page that runs in the background. It is useful for DOM parsing, audio playback, clipboard writes and similar tasks. Only one offscreen document can exist per extension at a time.

## 73: How do you create and use an offscreen document?

Call `chrome.offscreen.createDocument()` with an HTML file in the extension, one or more `reasons`, and a `justification`. Then send messages to it from the service worker. Check whether it already exists with `chrome.runtime.getContexts()` before creating it again, because a second create call fails.

```js
async function ensureOffscreen() {
  const contexts = await chrome.runtime.getContexts({
    contextTypes: ["OFFSCREEN_DOCUMENT"],
  });
  if (contexts.length > 0) return;
  await chrome.offscreen.createDocument({
    url: "offscreen.html",
    reasons: ["CLIPBOARD"],
    justification: "Copy the generated text to the clipboard",
  });
}
```

## 74: When should you close an offscreen document?

Close it with `chrome.offscreen.closeDocument()` after the task is done. An offscreen document uses memory and CPU, and Chrome may ask for it to close when the reason no longer applies. Close it at the end of each job, and create it again when the next job starts.

## 75: What are reasons and justification in the offscreen API?

`reasons` is a list of allowed purposes, such as `AUDIO_PLAYBACK`, `CLIPBOARD`, `DOM_PARSER`, `DOM_SCRAPING` or `WORKERS`. Chrome uses the reason to decide whether the document is needed. `justification` is a text string that explains the reason in a human-readable way. Reviewers read it, so describe the actual use clearly and pick only the reasons that match the code.

## 76: How do you pass data between the page and a content script?

The page and the content script share the DOM but not JavaScript objects. Use DOM events, such as `CustomEvent` dispatched on `document` or `window`, or `window.postMessage()` with a check on `event.source` and a message tag. Validate every field, because the page can send anything.

```js
// content.js (isolated world)
window.addEventListener("message", (event) => {
  if (event.source !== window || event.data?.source !== "my-page-bridge")
    return;
  chrome.runtime.sendMessage({
    type: "PAGE_DATA",
    payload: event.data.payload,
  });
});
```

## 77: What is the difference between isolated and MAIN worlds?

The isolated world is a private JavaScript environment for the content script. It gets its own global objects, so a change to `Array.prototype` in the content script does not reach the page, and the page's variables are not visible to it. The MAIN world is the page's own JavaScript environment. A script in MAIN can read page variables and call page functions, but it cannot use extension APIs.

## 78: What are the risks of running a content script in the MAIN world?

A script in MAIN runs in the same context as the page, so the page can see it, change its globals, and override the built-in functions it calls. It can also be triggered by the page's own code. Keep MAIN scripts small, do not expose sensitive data to them, and use a bridge to pass messages to an isolated world script that can call extension APIs.

## 79: Why can a content script's styles fail on a page with a strict CSP?

A page's Content Security Policy can block inline `style` elements or `style` attributes that the content script adds. Injected styles from the manifest's `css` key or `chrome.scripting.insertCSS()` are applied by the extension, so the page's CSP does not block them. Prefer those methods over building `<style>` tags in the page.

## 80: How do you run a content script after a single page app changes the URL?

Content scripts run on full page loads. Single page apps change the URL with `history.pushState` and `replaceState`, which does not load the page again. Listen to `chrome.webNavigation.onHistoryStateUpdated` in the service worker and inject or message the content script from there, or watch the DOM with a `MutationObserver` in the content script. The `webNavigation` permission is needed for the first option.

## 81: What does the webNavigation permission provide?

It gives the extension events such as `onCommitted`, `onCompleted`, `onErrorOccurred` and `onHistoryStateUpdated`, which report navigation progress for frames. Each event includes `tabId`, `frameId` and `url`. Use it for work that must happen as a page moves through its loading steps, such as updating a badge or recording a visit.

## 82: How do you change the toolbar icon for one tab?

Use `chrome.action.setIcon()` with a `tabId` and either `path` or `imageData`. This is useful when the icon should reflect a state for the current page, such as "this site is blocked". Pass `tabId` so the change does not affect other tabs, and reset the icon when the tab navigates if the state no longer applies.

```js
chrome.action.setIcon({
  tabId: tab.id,
  path: { 16: "icons/on-16.png", 32: "icons/on-32.png" },
});
```

## 83: How do you update context menu items safely?

Context menu items are stored by the browser, so you should not create the same `id` twice. Either call `chrome.contextMenus.update()` for an existing ID, or remove everything with `chrome.contextMenus.removeAll()` and create the set again, inside `onInstalled` or a callback that has finished. Wait for `removeAll` to finish before creating items, because the operations are asynchronous.

## 84: How do you show a notification with chrome.notifications?

Add the `notifications` permission, then call `chrome.notifications.create()` with an `iconUrl`, a `title`, a `message` and a `type`. The icon is required for the basic type. Use a unique ID or `undefined` to let Chrome create one, and listen to `onClicked` to respond to clicks.

```js
chrome.notifications.create("done-1", {
  type: "basic",
  iconUrl: chrome.runtime.getURL("icons/128.png"),
  title: "Export complete",
  message: "Your file is ready.",
});
```

## 85: How do you read cookies from an extension?

Add the `cookies` permission and the host permission for the site. Then call `chrome.cookies.get({ url, name })` or `chrome.cookies.getAll({ domain })`. Cookies are sensitive data, so do not send them off the device unless the feature requires it, and say so in the privacy disclosure.

## 86: How do you sign in with OAuth in an extension?

Use `chrome.identity.launchWebAuthFlow()` with the provider's auth URL and `interactive: true`. The redirect goes to `chrome.identity.getRedirectURL()`, which gives a URL under the extension's own domain that you register with the provider. Chrome then returns the final redirect URL, and your code reads the token or code from it. For Google sign-in on Chrome, `chrome.identity.getAuthToken()` is an alternative for signed-in Google accounts.

## 87: Why can a service worker fetch data from another origin without CORS errors?

A request made by the extension's own code is allowed to read responses from origins in `host_permissions`, because the extension has been granted access to those origins. The request still needs the server to be reachable, and requests from content scripts follow the page's CORS rules instead. Keep the fetch in the service worker when you need the cross-origin access.

```js
const response = await fetch("https://api.example.com/items");
const items = await response.json();
```

## 88: How do you open a window or move a tab with the extensions API?

Use `chrome.tabs.create()` to open a tab, `chrome.tabs.update()` to change its URL or make it active, and `chrome.tabs.move()` to reorder it. Use `chrome.windows.create()` to open a new window with its own size and position. These calls do not need extra permissions, but reading the `url` of a tab needs `tabs` or host access.

## 89: How does the downloads API work?

Add the `downloads` permission and call `chrome.downloads.download({ url, filename, saveAs })`. The filename is relative to the default download folder, and the browser can rename files if one already exists. Listen to `chrome.downloads.onChanged` to track progress and errors.

## 90: How do you connect a content script to the service worker with a port?

A content script calls `chrome.runtime.connect()` to open a port to the extension. The service worker listens with `chrome.runtime.onConnect` and gets the port. A long-lived port is useful for streams of data, and `onDisconnect` lets either side clean up when the other side goes away.

```js
// content.js
const port = chrome.runtime.connect({ name: "page-stream" });
port.postMessage({ type: "HELLO" });

// background.js
chrome.runtime.onConnect.addListener((port) => {
  if (port.name !== "page-stream") return;
  port.onMessage.addListener((msg) => {
    /* handle */
  });
  port.onDisconnect.addListener(() => {
    /* cleanup */
  });
});
```

## 91: How do you unit test code that calls the chrome namespace?

Mock the `chrome` global before the module under test loads, and provide only the methods the code calls, such as `chrome.storage.local.get` returning a Promise. Tools like Jest can do this in a setup file. Keep the logic in plain functions that take their inputs as arguments, so most tests do not need the mock at all.

## 92: How do you run end to end tests for an extension?

Use Playwright or Puppeteer with a Chromium build that supports extensions. Load the unpacked folder with launch arguments such as `--disable-extensions-except` and `--load-extension`, use a persistent context, and find the extension ID from the service worker URL. Note that Chrome 137 removed `--load-extension` from branded Chrome builds, so use Chrome for Testing or Chromium for these tests.

## 93: How do you debug the service worker?

Open `chrome://extensions`, and under the extension's card click "Inspect views: service worker". That opens DevTools attached to the worker, where you can set breakpoints, view console output and inspect `chrome.storage`. Pages that have not been reloaded keep old content scripts, so check both the worker and the page's own console.

## 94: How do you debug a popup?

Right-click inside the popup and choose "Inspect". The DevTools window stays attached to the popup, but the popup closes when focus moves, which can close DevTools too. For popups, use a `console.log` that writes to the service worker, or open the popup as a tab during development to make debugging easier.

## 95: Why must content scripts be classic scripts, not ES modules?

Manifest V3 content scripts run as classic scripts, so top-level `import` and `export` statements fail in them. Bundle the content script with a tool such as esbuild, Vite or Rollup into a single file, and list the bundle in the manifest. The service worker can use `"type": "module"`, but content scripts still need a single bundled file.

## 96: How do you add TypeScript types for the chrome namespace?

Install the `@types/chrome` package and add it to `tsconfig.json`. This gives typed signatures for `chrome.storage`, `chrome.tabs`, and the other APIs. Then build the extension with a bundler that handles TypeScript, and check that the output files match the paths in the manifest.

## 97: How do you handle errors in production extensions?

Catch errors in the service worker and in each message handler, log them with enough context, and send the errors to your own endpoint only if the user agreed. Use `chrome.runtime.setUninstallURL()` to show a page when the user removes the extension. Avoid logging personal data, because logs may end up in reports that you have to disclose.

## 98: What is the webextension-polyfill library for?

Mozilla's `webextension-polyfill` gives a `browser` namespace in Chrome that uses Promises for every API. Firefox uses `browser` natively, and Chrome uses `chrome`, with callbacks for many calls. Code written against `browser` runs on both, and the polyfill wraps Chrome's callbacks as Promises. Include the polyfill file in each extension page and content script that uses it.

## 99: What are the main Firefox differences for a Manifest V3 extension?

Firefox does not run MV3 service workers for background code. It uses `background.scripts` as a non-persistent event page instead. The extension also needs a Gecko ID under `browser_specific_settings.gecko.id` to publish on addons.mozilla.org. Some APIs are missing or behave differently, so check the MDN compatibility table for each one you use.

```json
{
  "background": {
    "scripts": ["background.js"]
  },
  "browser_specific_settings": {
    "gecko": {
      "id": "tab-notes@example.com"
    }
  }
}
```

## 100: How does Safari support browser extensions?

Safari runs web extensions that are packaged inside a native macOS or iOS app. Developers convert an existing Chrome extension with `xcrun safari-web-extension-converter`, which creates an Xcode project. Safari supports many of the same APIs, but not all of them, and the extension is distributed through the App Store. Test each feature in Safari, because support for APIs like `sidePanel` and `offscreen` differs from Chrome.

# Advanced Questions (101-150)

## 101: How do you design long running background work in a service worker?

Do not keep a job in memory. Put the job queue in `chrome.storage.local`, process a small batch each time the worker wakes up, save progress after each step, and use `chrome.alarms` to schedule the next run. If the worker stops in the middle, the next start reads the queue and continues from the last saved step. Each step should be safe to repeat.

## 102: How does the cost of service worker startup affect design?

Each time the worker starts, its top-level code runs again. Large imports and heavy setup slow down the first event, which can make message handlers look unresponsive. Keep the top-level code small, and load rarely used modules with a dynamic `import()` inside the handler that needs them.

```js
chrome.contextMenus.onClicked.addListener(async (info) => {
  const { exportNotes } = await import("./export.js");
  await exportNotes(info);
});
```

## 103: Why must event listeners be added at the top level of the service worker?

When the worker wakes up for an event, Chrome delivers the event only to listeners that were registered during the initial script run. A listener added later, inside a callback or after an `await`, may miss the event that woke the worker. Register all listeners synchronously when the script loads, and let each listener read its state from storage.

## 104: What happens to a port when the service worker stops?

The port between a popup or content script and the service worker is disconnected when the worker stops. The other side receives `onDisconnect`, and any further `postMessage` calls on the old port fail. Build a reconnect step into long-lived connections, and do not assume the worker has the same in-memory state after the reconnect.

## 105: How does declarativeNetRequest differ from the webRequest blocking API?

With `webRequest` in Manifest V2, the extension's JavaScript ran for each request and decided what to do, which could slow down the browser. `declarativeNetRequest` is different: the extension gives the browser a set of rules, and the browser matches them without running extension code for each request. This is faster and more private, but the extension cannot make decisions in JavaScript at request time.

## 106: What features were lost when migrating from webRequest blocking to declarativeNetRequest?

The extension can no longer read or change response bodies, and it cannot run custom code during the request. Rules have limits on size and on regular expression use, and the rule language cannot express every filter that JavaScript could. For cases that need more, such as filtering page content, use a content script or a different approach, and keep the rules that declarativeNetRequest can express.

## 107: What is the main XSS risk in a content script?

The content script runs on pages that may be hostile, and page data can contain any markup or text. Writing that data into the DOM with `innerHTML` or `insertAdjacentHTML` can run attacker code in the extension's context. Use `textContent`, create elements with `createElement`, and sanitize HTML if it must be inserted.

```js
// Unsafe if text comes from the page
el.innerHTML = pageTitle;

// Safe
el.textContent = pageTitle;
```

## 108: How do you limit which websites can message your extension?

Set `externally_connectable` in the manifest to list the origins allowed to call `chrome.runtime.sendMessage` or `connect` on your extension. Listen to `chrome.runtime.onMessageExternal` in the service worker, and check `sender.origin` or `sender.id` before acting. Keep the list short, because any site in it can use your API.

```json
{
  "externally_connectable": {
    "matches": ["https://app.example.com/*"]
  }
}
```

## 109: How do web accessible resources leak information?

A web accessible file can be requested by any page that matches its rules, so a site can check whether the user has the extension installed by trying to load a known file. This is called fingerprinting. Expose only the files that pages must load, limit `matches`, and use `use_dynamic_url` for resources where possible so the URL changes per session.

## 110: Where should an extension store access tokens and secrets?

`chrome.storage` is not encrypted, and any installed copy of the extension is public, so API keys and client secrets in the code can be read by anyone. Keep long-lived secrets on your server and issue short-lived tokens to the extension. Store tokens in `chrome.storage.session` when the browser session is enough, and keep only what you must in `local`.

## 111: What does the remote code policy allow and forbid?

The Chrome Web Store does not accept packages that download and run new JavaScript. The extension can fetch data from a server, such as a configuration file or a list of rules, and treat it as data. WebAssembly is allowed only with the `wasm-unsafe-eval` entry in `content_security_policy.extension_pages`. Any remote script that changes behavior at run time is a violation.

## 112: How does least privilege affect review and users?

Each permission and host permission increases the warning shown at install and the chance of manual review. Broad patterns such as `<all_urls>` need a clear reason and a clear user benefit. Use `activeTab`, optional host permissions and narrow match patterns where you can, and explain in the store listing why each permission is needed.

## 113: What do Chrome Web Store reviewers check?

The review looks at the single purpose of the extension, the permissions and their use, the store listing text, and the code for policy violations such as remote code and obfuscation. Common rejections are a listing that promises more than the code does, unexplained broad permissions, and features that use user data beyond the stated purpose. Check the developer program policies before submitting.

## 114: What is the Limited Use policy for user data?

It is a rule that governs how an extension may use data it gets from Google user accounts or from Chrome's own APIs when that data counts as user data. The extension may use it only for the feature the user asked for, and it must not sell it or use it for ads. The developer must disclose the data handling in the store's privacy section and provide a privacy policy when required.

## 115: What steps are needed to publish an extension to the Chrome Web Store?

You need a developer account with a one-time registration fee, a zip of the extension folder without development files, a store listing with description, screenshots and icons, and the privacy form filled in. You can also choose visibility options, such as unlisted, which gives a link without a public listing. Test the uploaded package from the store before you tell users about the release.

## 116: How do updates reach users, and what should you watch for?

Chrome checks for updates in the background and installs new versions automatically. Bump the `version` field each time, and keep old storage formats readable, because some users will skip several versions. Watch for errors after the update through your own error reporting, since the older version may still run in some tabs until they reload.

## 117: Why should you avoid sending large payloads between contexts?

Messages are copied and serialized as JSON, so large objects take time and memory on both sides. The message channel does not accept transferable objects such as `ArrayBuffer` ownership transfer. For large data, store it in IndexedDB or `chrome.storage.local`, and send a key or an ID in the message.

## 118: How do you keep a content script fast on heavy pages?

Scope the work to the elements the feature needs, batch DOM reads and writes, and throttle `MutationObserver` callbacks so they do not run for every small change. Avoid reading layout properties after each write, because that forces repeated reflows. Start the observer only when the feature is turned on, and stop it when the user turns the feature off.

## 119: How do you clean up a content script when the extension reloads?

Chrome does not give content scripts a reliable teardown hook when the extension is reloaded or disabled, so the old script keeps its observers and timers until the tab reloads. Keep the number of long-lived hooks small, stop observers when the page is hidden or the feature is off, and guard each callback with a check that the extension is still valid before it calls `chrome.*`. The `chrome.runtime.onSuspend` event is meant for event pages, and it does not run in content scripts or service workers.

## 120: What does the "Extension context invalidated" error mean?

It appears in a content script after the extension was updated, reloaded or removed while the page stayed open. The old script can still run, but any call to `chrome.runtime.sendMessage` or `chrome.storage` fails, because the extension context no longer exists. Catch the error, stop the feature, and tell the user to reload the page if they need it back.

## 121: How do you keep a popup, a side panel and the service worker in sync?

Treat `chrome.storage` as the single source of truth. Each part writes changes there and reads the current state on load, then listens to `chrome.storage.onChanged` to refresh its view. Message passing is still useful for commands, but state should not live in one context and be copied by hand to the others.

## 122: How does incognito access work for an extension?

By default, an extension does not run in incognito windows unless the user allows it. The manifest key `incognito` sets the mode: `spanning` shares one extension process between normal and incognito windows, and `split` keeps separate state for incognito. Storage in incognito is separate for `split` mode, and tabs in incognito are visible only if the extension has the right access.

## 123: What edge cases do you handle for offscreen documents?

The service worker can restart while an offscreen document is still running, so the worker must check whether the document exists before it sends a job. Messages can arrive before the document finishes loading, so the offscreen page should send a "ready" message. Close the document after each job, and handle a failed create call when another part of the extension created the document first.

## 124: What are the trade-offs of persistAcrossSessions for dynamic content scripts?

When `persistAcrossSessions` is true, registered scripts remain after the browser restarts, so the extension does not have to re-register them at startup. When it is false, the scripts are removed at the end of the session and must be registered again. Choose true for settings that always apply, and false for scripts tied to temporary state, and in both cases register them again on startup if the state can change.

## 125: How would you design a tracker blocking extension?

Use static rulesets for the common filter lists, enabled by default and grouped so the user can switch them. Use dynamic rules for the user's own blocks and session rules for temporary allowances, such as turning off blocking for one tab. Store the settings in `chrome.storage.sync`, keep the rule count under the limits, and show the matched rule counts through the feedback API during testing. Add a per-site allowlist in the popup, and make sure no page content or browsing history leaves the device.

## 126: How would you build a text highlighter that works only when the user asks for it?

Use the `activeTab` permission and avoid host permissions for every site. Add a toolbar click or context menu item, and in its handler call `chrome.scripting.executeScript()` on the current tab to inject the highlight function, passing the color through `args`. Store the highlights per URL in `chrome.storage.local` so they can be restored when the user returns, and inject the styles with `insertCSS` so the page's CSP does not block them.

## 127: How would you sync user settings across devices?

Use `chrome.storage.sync` for small settings, such as toggles and colors, because Chrome syncs it automatically. Keep the total under 100 KB and each item under 8 KB. For larger data, store it in `chrome.storage.local` and sync through your own server, with each record carrying a timestamp or version so you can resolve conflicts. Sync can take time to arrive, so the UI should not assume that a change on one device appears at once on another.

## 128: How do you read content inside a shadow DOM from a content script?

Normal `querySelector` calls do not enter a shadow root. For open shadow roots, read `element.shadowRoot` and query inside it. For closed shadow roots, use `chrome.dom.openOrClosedShadowRoot()`, which is available to content scripts and returns the root even when the page closed it. Be careful when you use it, because the page chose to hide that DOM, and you should only do it for a feature the user asked for.

## 129: How do you handle OAuth token expiry in an extension?

Access tokens are short lived, so check the expiry before each call and request a new token when it is near. With `chrome.identity.launchWebAuthFlow`, you get a new token by running the flow again, which may show a prompt. Keep refresh tokens on your server, because an extension's storage is readable by anyone who inspects the installed copy. Handle a 401 response by clearing the cached token and asking the user to sign in again.

## 130: How do you handle Chrome API changes and deprecations?

Check the Chrome extensions "What's new" page and the deprecation notes for each release, and keep a minimum Chrome version in the manifest through `minimum_chrome_version` when you need a newer API. Use feature detection at run time, such as `if (chrome.sidePanel)`, before you call an API that might not exist on older builds. Test with Chrome beta, because changes land there before stable.

## 131: Why is the chrome.management API sensitive?

`chrome.management` lets an extension list, enable and disable other extensions, and it needs the `management` permission. That access shows what other tools a user runs, so reviewers and users see it as a strong signal. Use it only if the extension is a manager or security product and the feature needs it, and describe the reason in the listing.

## 132: What are the limits of chrome.tabs.captureVisibleTab?

`captureVisibleTab` takes a screenshot of the visible area of the active tab in a window. It needs `activeTab` or host access to that tab. Chrome rate limits how often you can call it, so batch captures or wait between calls. It captures only what is on screen, so a full page screenshot needs scrolling or a different method, such as the debugger API with its own warnings.

## 133: How do you handle keyboard shortcut conflicts?

Chrome and the operating system reserve some key combinations, and another extension may use the same shortcut. Chrome will not assign a conflicting shortcut, and the user can change it at `chrome://extensions/shortcuts`. Choose combinations that are unlikely to clash, let users remap them in your options page with their own UI, and show the current shortcut in the popup so users can find it.

## 134: How do you inject into iframes on other origins?

Set `all_frames` in the manifest for static scripts, or pass `allFrames: true` to `executeScript`. Use `frameId` to target one frame. `chrome.webNavigation.getAllFrames()` lists the frames in a tab, and each frame's `url` tells you its origin. Cross-origin frames run their own content scripts only if the extension matches their URL, so check the host permissions for each origin you want to support.

## 135: How do you test and build an extension for Chrome and Firefox from one codebase?

Keep a shared source tree with a small build step that writes a Chrome manifest and a Firefox manifest. The Firefox build uses `background.scripts` and the Gecko ID. Run `web-ext lint` on the Firefox build in CI, and load both builds in end to end tests. Keep a matrix of Chrome stable and beta, and document which APIs differ between the builds.

## 136: What storage options does a service worker have for large data?

The service worker can use IndexedDB, which is available in the extension's origin and can hold more data than `chrome.storage.local` in practice. The extension can request `unlimitedStorage` to lift the default quota for `chrome.storage.local`. Use IndexedDB for records that need indexes or big blobs, and use `chrome.storage` for small settings that many contexts read.

## 137: How do enterprises deploy and configure extensions?

Administrators use Chrome policies, such as `ExtensionInstallForcelist` to install an extension without user action, and `ExtensionSettings` to control which extensions are allowed or blocked. The extension reads administrator values through `chrome.storage.managed`, which is read only. Design the extension so that managed values are optional and defaults still work for users who are not managed.

## 138: How do you measure the performance cost of an extension?

Check Chrome's Task Manager, which lists extension service workers, popups and content script processes with their memory and CPU use. Use the Performance panel while the content script runs on a heavy page, and mark your code with `performance.mark()` so the timing shows up in the trace. Measure both idle cost and the cost of each user action.

## 139: What is special about BroadcastChannel and Web Locks in extensions?

Extension pages, the service worker and offscreen documents share the extension origin, so `BroadcastChannel` and `navigator.locks` work across them. Content scripts run in the page's origin, so they do not share those channels with the extension pages. Use these tools to coordinate one writer among several extension pages, and use messaging for content scripts.

## 140: How do you keep a popup's draft text when the popup closes?

A popup is destroyed when focus leaves it, so unsaved input is lost. Save the draft to `chrome.storage.session` or `local` on each input event, with a short debounce, and restore it when the popup opens. For longer editing, use a side panel or an options page, which stay open while the user works.

## 141: Does Chrome guarantee message order between contexts?

Do not rely on the order of separate `sendMessage` calls. Each call is its own request, and async handlers can finish in any order, so two messages sent one after the other may be handled in reverse. Add a sequence number or timestamp to messages that depend on each other, and have the receiver ignore updates that are older than the state it already has.

## 142: What is cosmetic filtering, and when should you use CSS instead of JavaScript?

Cosmetic filtering hides page elements, such as ad boxes, by applying CSS rules. Using `display: none` through a stylesheet is cheaper than JavaScript that finds and removes each element, because the browser applies the rule as it lays out the page. Use a stylesheet for elements you can select by a stable selector, and use JavaScript only when the element must be changed based on its content.

## 143: How do you run code that needs eval in an extension?

Put that code in a sandboxed page. Declare it under the `sandbox` key in the manifest, and its CSP allows `eval`. A sandboxed page has no access to extension APIs, so the extension page sends it data with `postMessage` and gets results back. Treat the sandboxed code as untrusted, and never give it secrets.

```json
{
  "sandbox": {
    "pages": ["sandbox.html"]
  }
}
```

## 144: How do you handle large file processing in an extension?

Read files in chunks with the Streams API, and process each chunk before reading the next to keep memory flat. Move CPU heavy work to a Web Worker in an offscreen document, because the service worker is not a good place for long computation. Send progress updates to the UI with messages and keep results in IndexedDB, not in the message payload.

## 145: How do you measure feature use without loading third party analytics code?

Send a small event with `fetch` to your own endpoint, after the user agrees to analytics, and include only the feature name and version. Do not load analytics scripts from a CDN into the extension, because that breaks the remote code rule and exposes user data to a third party. Keep the event list short and review it before each release.

## 146: How do you change storage formats when old versions may still run?

Write each new version so it can read the older format, and never remove a field before every supported version has migrated. Store a schema version with the data so a newer build can migrate it, and let an older build ignore fields it does not know. Chrome does not offer a rollback for store installs, so a bad release needs a fixed release on top of the bad one.

## 147: Why can a content script at document_start still see a page before its own scripts run, and what risk does that create?

At `document_start`, the page's own scripts have not run yet, so a content script can run before them. That early window is useful for hooks, such as watching for a script tag or preparing a page element. The risk is that the content script's wrappers around page APIs can be bypassed or broken by page code that runs later, and that a slow early script delays the whole page. Keep early work minimal, and test on heavy pages.

## 148: How does an extension use the user's login session on a website?

A request from the service worker to a site in `host_permissions` can carry the site's cookies, but `fetch` defaults to `credentials: 'same-origin'`, so you must pass `credentials: 'include'` explicitly for a cross-origin call. The site's SameSite cookie rules still apply, so the cookie may not be sent in some cases. Use this for features that act on the user's own account, and do not store the session cookie in extension storage.

```js
const res = await fetch("https://app.example.com/api/me", {
  credentials: "include",
});
```

## 149: What should a release checklist for an extension include?

Check that the version was bumped, the manifest permissions match what the code uses, and the listing describes each permission accurately. Test install, update and uninstall on a clean profile, and test the migration path from the last published version. Run the store's upload check, confirm the privacy form matches the data the code collects, and test on Chrome stable and beta.

## 150: How would you design an extension that auto-fills forms with a user's saved data?

Keep the saved data in `chrome.storage.local`, encrypted with a key that the user unlocks, and fill only the forms the user chooses. Trigger the fill through a user action such as a context menu item or keyboard shortcut, and inject with `activeTab` so the extension does not read every page. Check the form's origin against the saved entry before filling, and never send the data to a server without explicit consent. Explain these choices in the privacy policy and the store listing.
