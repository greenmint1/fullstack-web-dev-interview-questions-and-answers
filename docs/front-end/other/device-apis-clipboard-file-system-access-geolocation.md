# Device APIs (Clipboard, File System Access, Geolocation) Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions about browser device APIs: 50 easy, 50 moderate and 50 advanced. It covers the Clipboard API, Geolocation, the File API, the File System Access API, Origin Private File System (OPFS), the Permissions API, secure contexts, user activation, and shorter notes on Web Share, Screen Wake Lock and Vibration. The answers describe current browser behavior and use JavaScript for all code examples, and they note where support is limited to Chromium.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is the Clipboard API?](#1-what-is-the-clipboard-api)
- [2: What is a secure context and why do device APIs need one?](#2-what-is-a-secure-context-and-why-do-device-apis-need-one)
- [3: How do you check if a page is a secure context?](#3-how-do-you-check-if-a-page-is-a-secure-context)
- [4: What is the Permissions API?](#4-what-is-the-permissions-api)
- [5: How do you query the state of a permission?](#5-how-do-you-query-the-state-of-a-permission)
- [6: What are the three permission states?](#6-what-are-the-three-permission-states)
- [7: What is user activation?](#7-what-is-user-activation)
- [8: How do you check user activation in code?](#8-how-do-you-check-user-activation-in-code)
- [9: What is the difference between transient and sticky activation?](#9-what-is-the-difference-between-transient-and-sticky-activation)
- [10: How do you copy text with navigator.clipboard.writeText?](#10-how-do-you-copy-text-with-navigatorclipboardwritetext)
- [11: Why does writeText fail when called from a timer?](#11-why-does-writetext-fail-when-called-from-a-timer)
- [12: How do you read text from the clipboard with readText?](#12-how-do-you-read-text-from-the-clipboard-with-readtext)
- [13: Why does readText ask for permission?](#13-why-does-readtext-ask-for-permission)
- [14: What is a ClipboardItem?](#14-what-is-a-clipboarditem)
- [15: How do you copy an image to the clipboard?](#15-how-do-you-copy-an-image-to-the-clipboard)
- [16: What is the old execCommand copy approach and why is it discouraged?](#16-what-is-the-old-execcommand-copy-approach-and-why-is-it-discouraged)
- [17: What is the Geolocation API?](#17-what-is-the-geolocation-api)
- [18: How do you get the current position?](#18-how-do-you-get-the-current-position)
- [19: What properties are in the GeolocationPosition coords?](#19-what-properties-are-in-the-geolocationposition-coords)
- [20: What are the GeolocationPositionError codes?](#20-what-are-the-geolocationpositionerror-codes)
- [21: What does enableHighAccuracy do?](#21-what-does-enablehighaccuracy-do)
- [22: What does maximumAge do?](#22-what-does-maximumage-do)
- [23: What does timeout do?](#23-what-does-timeout-do)
- [24: How does watchPosition differ from getCurrentPosition?](#24-how-does-watchposition-differ-from-getcurrentposition)
- [25: How do you stop watching the position?](#25-how-do-you-stop-watching-the-position)
- [26: Why must a Geolocation call be made from a secure context?](#26-why-must-a-geolocation-call-be-made-from-a-secure-context)
- [27: What is the File API?](#27-what-is-the-file-api)
- [28: What is a File object and how does it relate to Blob?](#28-what-is-a-file-object-and-how-does-it-relate-to-blob)
- [29: How do you read the contents of a File as text?](#29-how-do-you-read-the-contents-of-a-file-as-text)
- [30: How do you read a file as an ArrayBuffer?](#30-how-do-you-read-a-file-as-an-arraybuffer)
- [31: How do you let a user pick files with an input element?](#31-how-do-you-let-a-user-pick-files-with-an-input-element)
- [32: What does the accept attribute do?](#32-what-does-the-accept-attribute-do)
- [33: What does the multiple attribute do?](#33-what-does-the-multiple-attribute-do)
- [34: How do you handle drag and drop of files?](#34-how-do-you-handle-drag-and-drop-of-files)
- [35: What is an object URL and how do you revoke it?](#35-what-is-an-object-url-and-how-do-you-revoke-it)
- [36: What is the File System Access API?](#36-what-is-the-file-system-access-api)
- [37: How do you open a file with showOpenFilePicker?](#37-how-do-you-open-a-file-with-showopenfilepicker)
- [38: Which browsers support the File System Access picker methods?](#38-which-browsers-support-the-file-system-access-picker-methods)
- [39: How do you save a file with showSaveFilePicker?](#39-how-do-you-save-a-file-with-showsavefilepicker)
- [40: What does createWritable do?](#40-what-does-createwritable-do)
- [41: What is OPFS?](#41-what-is-opfs)
- [42: How do you get the OPFS root?](#42-how-do-you-get-the-opfs-root)
- [43: What is the Web Share API?](#43-what-is-the-web-share-api)
- [44: How do you check whether navigator.share is available?](#44-how-do-you-check-whether-navigatorshare-is-available)
- [45: What is the Screen Wake Lock API?](#45-what-is-the-screen-wake-lock-api)
- [46: What is the Vibration API and what are its limits?](#46-what-is-the-vibration-api-and-what-are-its-limits)
- [47: What is navigator.storage.estimate?](#47-what-is-navigatorstorageestimate)
- [48: When does the browser show a permission prompt?](#48-when-does-the-browser-show-a-permission-prompt)
- [49: What does the Permissions-Policy header do for device APIs?](#49-what-does-the-permissions-policy-header-do-for-device-apis)
- [50: How do you handle a browser that does not support a device API?](#50-how-do-you-handle-a-browser-that-does-not-support-a-device-api)

### Moderate Questions (51-100)

- [51: Why should you request geolocation only after a user action?](#51-why-should-you-request-geolocation-only-after-a-user-action)
- [52: How do you handle a denied geolocation permission gracefully?](#52-how-do-you-handle-a-denied-geolocation-permission-gracefully)
- [53: How do you react to permission changes with the Permissions API?](#53-how-do-you-react-to-permission-changes-with-the-permissions-api)
- [54: How do you check notification permission with the Permissions API?](#54-how-do-you-check-notification-permission-with-the-permissions-api)
- [55: Why can Permissions API queries throw in some browsers?](#55-why-can-permissions-api-queries-throw-in-some-browsers)
- [56: How is getUserMedia related to the device permission model?](#56-how-is-getusermedia-related-to-the-device-permission-model)
- [57: How do you build a copy button with visual feedback?](#57-how-do-you-build-a-copy-button-with-visual-feedback)
- [58: How do you paste an image from the clipboard?](#58-how-do-you-paste-an-image-from-the-clipboard)
- [59: How do you read clipboardData in a paste event?](#59-how-do-you-read-clipboarddata-in-a-paste-event)
- [60: How do you set clipboard data during a copy event?](#60-how-do-you-set-clipboard-data-during-a-copy-event)
- [61: How do you use showOpenFilePicker with several types and multiple files?](#61-how-do-you-use-showopenfilepicker-with-several-types-and-multiple-files)
- [62: How do you keep a file handle between page visits?](#62-how-do-you-keep-a-file-handle-between-page-visits)
- [63: How do you check and request permission on a stored handle?](#63-how-do-you-check-and-request-permission-on-a-stored-handle)
- [64: How do you handle a user who cancels a file picker?](#64-how-do-you-handle-a-user-who-cancels-a-file-picker)
- [65: How do you list the files in a directory with showDirectoryPicker?](#65-how-do-you-list-the-files-in-a-directory-with-showdirectorypicker)
- [66: How do you walk a directory recursively?](#66-how-do-you-walk-a-directory-recursively)
- [67: How do you write a file safely with createWritable?](#67-how-do-you-write-a-file-safely-with-createwritable)
- [68: How do you write at a position in a file or truncate it?](#68-how-do-you-write-at-a-position-in-a-file-or-truncate-it)
- [69: What does keepExistingData do in createWritable?](#69-what-does-keepexistingdata-do-in-createwritable)
- [70: How do you create a file in OPFS?](#70-how-do-you-create-a-file-in-opfs)
- [71: How do you use OPFS from the main thread and from a worker?](#71-how-do-you-use-opfs-from-the-main-thread-and-from-a-worker)
- [72: What is createSyncAccessHandle and where can you use it?](#72-what-is-createsyncaccesshandle-and-where-can-you-use-it)
- [73: How do you use OPFS to cache large downloads?](#73-how-do-you-use-opfs-to-cache-large-downloads)
- [74: What does navigator.storage.persist do?](#74-what-does-navigatorstoragepersist-do)
- [75: How do you read a large file in chunks?](#75-how-do-you-read-a-large-file-in-chunks)
- [76: How do you read a File as a stream of text?](#76-how-do-you-read-a-file-as-a-stream-of-text)
- [77: How do you throttle location updates on a map?](#77-how-do-you-throttle-location-updates-on-a-map)
- [78: How do you calculate the distance between two coordinates?](#78-how-do-you-calculate-the-distance-between-two-coordinates)
- [79: How do you use geolocation inside an iframe?](#79-how-do-you-use-geolocation-inside-an-iframe)
- [80: How do you set a Permissions-Policy header for clipboard use?](#80-how-do-you-set-a-permissions-policy-header-for-clipboard-use)
- [81: How do you share a file with the Web Share API?](#81-how-do-you-share-a-file-with-the-web-share-api)
- [82: Why should you call canShare before sharing files?](#82-why-should-you-call-canshare-before-sharing-files)
- [83: How do you handle a cancelled share?](#83-how-do-you-handle-a-cancelled-share)
- [84: How do you keep the screen awake with the Wake Lock API?](#84-how-do-you-keep-the-screen-awake-with-the-wake-lock-api)
- [85: Why must you request the wake lock again after visibilitychange?](#85-why-must-you-request-the-wake-lock-again-after-visibilitychange)
- [86: How do you use Vibration patterns?](#86-how-do-you-use-vibration-patterns)
- [87: Why do device APIs need feature detection?](#87-why-do-device-apis-need-feature-detection)
- [88: How do you test code that uses navigator.clipboard?](#88-how-do-you-test-code-that-uses-navigatorclipboard)
- [89: How do you write a copy fallback for an old browser?](#89-how-do-you-write-a-copy-fallback-for-an-old-browser)
- [90: How do you trigger a file download from a Blob?](#90-how-do-you-trigger-a-file-download-from-a-blob)
- [91: What metadata does a File object give you?](#91-what-metadata-does-a-file-object-give-you)
- [92: How do you compute a file hash in the browser?](#92-how-do-you-compute-a-file-hash-in-the-browser)
- [93: How do you upload a File with fetch and FormData?](#93-how-do-you-upload-a-file-with-fetch-and-formdata)
- [94: What does watchPosition cost in battery use?](#94-what-does-watchposition-cost-in-battery-use)
- [95: How do you clean a file name from user input before you save it?](#95-how-do-you-clean-a-file-name-from-user-input-before-you-save-it)
- [96: How do you validate the type of an uploaded file?](#96-how-do-you-validate-the-type-of-an-uploaded-file)
- [97: How do you show an image preview from a File?](#97-how-do-you-show-an-image-preview-from-a-file)
- [98: How do you request clipboard-read before a paste action?](#98-how-do-you-request-clipboard-read-before-a-paste-action)
- [99: How does the Clipboard API behave inside an iframe?](#99-how-does-the-clipboard-api-behave-inside-an-iframe)
- [100: Should you ask for location when the page first loads?](#100-should-you-ask-for-location-when-the-page-first-loads)

### Advanced Questions (101-150)

- [101: How does user activation limit abusive prompts?](#101-how-does-user-activation-limit-abusive-prompts)
- [102: How are permission grants scoped?](#102-how-are-permission-grants-scoped)
- [103: What is the difference between a dismissed and a blocked permission?](#103-what-is-the-difference-between-a-dismissed-and-a-blocked-permission)
- [104: How do permission policies affect nested iframes?](#104-how-do-permission-policies-affect-nested-iframes)
- [105: How does the File System Access API protect user files?](#105-how-does-the-file-system-access-api-protect-user-files)
- [106: Why must permission be requested again for stored file handles?](#106-why-must-permission-be-requested-again-for-stored-file-handles)
- [107: How do you design a save flow with a download fallback?](#107-how-do-you-design-a-save-flow-with-a-download-fallback)
- [108: How do OPFS and IndexedDB compare for app data?](#108-how-do-opfs-and-indexeddb-compare-for-app-data)
- [109: Why is createSyncAccessHandle limited to workers?](#109-why-is-createsyncaccesshandle-limited-to-workers)
- [110: How do you write a file atomically in OPFS?](#110-how-do-you-write-a-file-atomically-in-opfs)
- [111: How do you handle quota errors when writing files?](#111-how-do-you-handle-quota-errors-when-writing-files)
- [112: How do you keep the clipboard write in a user gesture in Safari?](#112-how-do-you-keep-the-clipboard-write-in-a-user-gesture-in-safari)
- [113: What are the security risks of reading the clipboard?](#113-what-are-the-security-risks-of-reading-the-clipboard)
- [114: What are the risks of pasting HTML from the clipboard?](#114-what-are-the-risks-of-pasting-html-from-the-clipboard)
- [115: How do you think about location privacy?](#115-how-do-you-think-about-location-privacy)
- [116: How do you use maximumAge to balance freshness and battery?](#116-how-do-you-use-maximumage-to-balance-freshness-and-battery)
- [117: How do you test geolocation in Chrome DevTools?](#117-how-do-you-test-geolocation-in-chrome-devtools)
- [118: How do you test geolocation and clipboard flows automatically?](#118-how-do-you-test-geolocation-and-clipboard-flows-automatically)
- [119: How do you test the File System Access API in automated tests?](#119-how-do-you-test-the-file-system-access-api-in-automated-tests)
- [120: Why does the Screen Wake Lock release when the tab is hidden?](#120-why-does-the-screen-wake-lock-release-when-the-tab-is-hidden)
- [121: How does the Web Share Target API differ from Web Share?](#121-how-does-the-web-share-target-api-differ-from-web-share)
- [122: How do you build a simple geofence with watchPosition?](#122-how-do-you-build-a-simple-geofence-with-watchposition)
- [123: How do you use the position timestamp?](#123-how-do-you-use-the-position-timestamp)
- [124: Why not trust clipboard data for paste-based logic?](#124-why-not-trust-clipboard-data-for-paste-based-logic)
- [125: How do you parse large files without blocking the UI?](#125-how-do-you-parse-large-files-without-blocking-the-ui)
- [126: How do transferable objects help with binary data?](#126-how-do-transferable-objects-help-with-binary-data)
- [127: How do you stream a file upload with fetch?](#127-how-do-you-stream-a-file-upload-with-fetch)
- [128: What does abort do on a writable stream?](#128-what-does-abort-do-on-a-writable-stream)
- [129: How do you keep a local folder in sync with an app?](#129-how-do-you-keep-a-local-folder-in-sync-with-an-app)
- [130: How do you use the Permissions API in a cross-browser way?](#130-how-do-you-use-the-permissions-api-in-a-cross-browser-way)
- [131: How do you handle a location request when the OS location service is off?](#131-how-do-you-handle-a-location-request-when-the-os-location-service-is-off)
- [132: How do you use OPFS with a service worker for offline use?](#132-how-do-you-use-opfs-with-a-service-worker-for-offline-use)
- [133: How do you avoid memory spikes with large files?](#133-how-do-you-avoid-memory-spikes-with-large-files)
- [134: How do you request device orientation permission on iOS?](#134-how-do-you-request-device-orientation-permission-on-ios)
- [135: How do you design a location feature that falls back to IP-based location?](#135-how-do-you-design-a-location-feature-that-falls-back-to-ip-based-location)
- [136: What is the best way to use the File System Access API from a React or Vue app?](#136-what-is-the-best-way-to-use-the-file-system-access-api-from-a-react-or-vue-app)
- [137: How does the Clipboard API differ in Electron or Tauri apps?](#137-how-does-the-clipboard-api-differ-in-electron-or-tauri-apps)
- [138: How does the startIn option help with file pickers?](#138-how-does-the-startin-option-help-with-file-pickers)
- [139: How do you ask for device permissions with the least risk?](#139-how-do-you-ask-for-device-permissions-with-the-least-risk)
- [140: What are the trade-offs between OPFS and the File System Access API for app data?](#140-what-are-the-trade-offs-between-opfs-and-the-file-system-access-api-for-app-data)
- [141: How do you tell the user when a permission is blocked at the system level?](#141-how-do-you-tell-the-user-when-a-permission-is-blocked-at-the-system-level)
- [142: Scenario: design an offline-capable note editor that saves to a local file](#142-scenario-design-an-offline-capable-note-editor-that-saves-to-a-local-file)
- [143: Scenario: a delivery app needs location while the courier's screen is off](#143-scenario-a-delivery-app-needs-location-while-the-couriers-screen-is-off)
- [144: Scenario: users report that the save picker does not open](#144-scenario-users-report-that-the-save-picker-does-not-open)
- [145: Scenario: copy works in Chrome but fails for some Safari users](#145-scenario-copy-works-in-chrome-but-fails-for-some-safari-users)
- [146: Scenario: location is wrong on a desktop computer](#146-scenario-location-is-wrong-on-a-desktop-computer)
- [147: Scenario: a 4 GB video must upload with progress and resume](#147-scenario-a-4-gb-video-must-upload-with-progress-and-resume)
- [148: How do you write a feature detection helper for device APIs?](#148-how-do-you-write-a-feature-detection-helper-for-device-apis)
- [149: What does persistent storage protect against, and what does it not?](#149-what-does-persistent-storage-protect-against-and-what-does-it-not)
- [150: How would you test permission-dependent flows end to end?](#150-how-would-you-test-permission-dependent-flows-end-to-end)

---

# Easy Questions (1-50)

## 1: What is the Clipboard API?

The Clipboard API is the modern way for a web page to copy and read data from the operating system clipboard. It lives on `navigator.clipboard` and returns Promises. It replaced the older `document.execCommand('copy')` approach, which is now deprecated. The async API works for text, images and other types, but it needs a secure context and, for some actions, a user gesture or a permission.

## 2: What is a secure context and why do device APIs need one?

A secure context is a page loaded over HTTPS, or from `localhost` and other trusted local origins. Browsers expose powerful APIs such as Clipboard, Geolocation, Web Share and the File System Access API only in secure contexts. This protects users from attackers who could read their location or files over an unencrypted connection. In a page that is not secure, `navigator.clipboard` or `navigator.geolocation` may be `undefined`.

## 3: How do you check if a page is a secure context?

Read the `window.isSecureContext` boolean. It is `true` for HTTPS pages and for `localhost`. Check it before you call a device API, so you can show a clear message instead of a silent failure.

```javascript
if (!window.isSecureContext) {
  console.warn("Device APIs are not available on this page. Use HTTPS.");
}

if ("clipboard" in navigator) {
  // Clipboard API is available here
}
```

## 4: What is the Permissions API?

The Permissions API lets a page ask the browser for the current state of a permission before it calls the feature. You call `navigator.permissions.query({ name })`, and it returns a `PermissionStatus` object. This helps you decide whether to show a button, a hint, or a fallback. It does not grant the permission by itself. Only the actual API call, such as `getCurrentPosition`, can trigger the prompt.

## 5: How do you query the state of a permission?

Pass an object with the `name` of the permission to `navigator.permissions.query()`. Read `state` from the result, and listen to `change` if the state can change while the page is open.

```javascript
const status = await navigator.permissions.query({ name: "geolocation" });
console.log(status.state);

status.addEventListener("change", () => {
  console.log("Geolocation permission is now", status.state);
});
```

## 6: What are the three permission states?

A permission can be `granted`, `denied` or `prompt`. `granted` means the feature can be used without asking. `denied` means the user or the browser blocked it, and the page cannot show a prompt again. `prompt` means the browser will ask the user the next time the page uses the feature. Your code should handle all three.

## 7: What is user activation?

User activation is a browser rule that a page can only do some sensitive things after the user has interacted with it, such as by clicking, tapping or pressing a key. Browsers use it to stop pages from opening pop-ups, starting fullscreen, or showing file dialogs without the user's intent. The browser tracks this state on `navigator.userActivation`.

## 8: How do you check user activation in code?

Read `navigator.userActivation`. The `isActive` property tells you if the page currently has transient activation, and `hasBeenActive` tells you if the user has ever interacted with the page.

```javascript
if (navigator.userActivation.isActive) {
  // Safe to open a file picker or call navigator.share
}

if (!navigator.userActivation.hasBeenActive) {
  // The user has not interacted with this page yet
}
```

## 9: What is the difference between transient and sticky activation?

Transient activation is short-lived. It starts with a user gesture such as a click and expires after a few seconds, so the page can only do the sensitive action right after the interaction. Sticky activation lasts for the whole page life after the user has interacted at least once. Some APIs, such as file pickers and `navigator.share`, need transient activation. Others, such as the Vibration API in Chrome, use sticky activation.

## 10: How do you copy text with navigator.clipboard.writeText?

Call `navigator.clipboard.writeText()` with the string and `await` the Promise. The call must happen while the document has focus, and it is best to call it from a click handler. Wrap it in `try`/`catch`, because it rejects when the browser denies the write.

```javascript
const button = document.querySelector("#copy-btn");

button.addEventListener("click", async () => {
  try {
    await navigator.clipboard.writeText("Hello from the page");
    button.textContent = "Copied";
  } catch (err) {
    console.error("Copy failed:", err);
  }
});
```

## 11: Why does writeText fail when called from a timer?

Browsers protect the clipboard from being changed without the user's intent. A call from `setTimeout` or a background `fetch` callback is not tied to a user gesture, so the browser can reject it. Chrome may allow it when the page is focused and has the clipboard-write permission, but Safari is stricter. The safe pattern is to call `writeText` directly inside a click or key handler. If you need to copy data that is fetched first, see the question on `ClipboardItem` with promises.

## 12: How do you read text from the clipboard with readText?

Call `navigator.clipboard.readText()`. In Chrome it asks for the `clipboard-read` permission the first time. Treat the result as untrusted input. Browser support for reading differs from writing, so check it in each target browser before you depend on it.

```javascript
try {
  const text = await navigator.clipboard.readText();
  document.querySelector("#input").value = text;
} catch (err) {
  // Permission denied or the browser does not allow reads here
  console.warn("Could not read clipboard", err);
}
```

## 13: Why does readText ask for permission?

Clipboard contents can hold passwords, private messages or other sensitive data copied from another app. Reading it without asking would let any website spy on the user. Chrome therefore asks for the `clipboard-read` permission. Writing is easier to allow, because a page writing text is much less risky than a page reading what the user has copied.

## 14: What is a ClipboardItem?

`ClipboardItem` describes one clipboard entry that can hold several MIME types at once. You pass an object that maps each MIME type to a `Blob` or to a Promise that resolves to a `Blob`. Then you give the array of items to `navigator.clipboard.write()`.

## 15: How do you copy an image to the clipboard?

Create a `ClipboardItem` with an `image/png` Blob, then call `navigator.clipboard.write()`. Chrome and Edge accept PNG images. Convert other formats to PNG first with a canvas if you need them.

```javascript
async function copyCanvasImage(canvas) {
  const blob = await new Promise((resolve) =>
    canvas.toBlob(resolve, "image/png"),
  );
  await navigator.clipboard.write([new ClipboardItem({ "image/png": blob })]);
}
```

## 16: What is the old execCommand copy approach and why is it discouraged?

Before the Clipboard API, developers selected text in a hidden textarea and called `document.execCommand('copy')`. The method is deprecated, runs synchronously, and gives no Promise or clear error. You may still see it in old code and as a last-resort fallback in very old browsers. For new code, use `navigator.clipboard.writeText()` and feature-detect it.

## 17: What is the Geolocation API?

The Geolocation API gives the device's location through `navigator.geolocation`. It has two main methods, `getCurrentPosition()` for a single reading and `watchPosition()` for continuous updates. The browser combines GPS, Wi-Fi, cell and IP data to estimate the position. The page must have the geolocation permission, and the API needs a secure context.

## 18: How do you get the current position?

Call `navigator.geolocation.getCurrentPosition(success, error, options)`. The success callback gets a `GeolocationPosition` object. The error callback gets a `GeolocationPositionError`. The browser shows a permission prompt the first time, unless the permission is already set.

```javascript
navigator.geolocation.getCurrentPosition(
  (position) => {
    const { latitude, longitude } = position.coords;
    console.log(latitude, longitude);
  },
  (error) => {
    console.error("Location error", error.code, error.message);
  },
);
```

## 19: What properties are in the GeolocationPosition coords?

`coords` has `latitude` and `longitude` in decimal degrees, plus `accuracy` in meters. It can also have `altitude`, `altitudeAccuracy`, `heading` and `speed`, but these can be `null` when the device cannot measure them. The `timestamp` is on the outer position object, not on `coords`. Always check for `null` before you do math with these values.

## 20: What are the GeolocationPositionError codes?

The error object has a numeric `code` and a `message`. Code `1` is `PERMISSION_DENIED`, code `2` is `POSITION_UNAVAILABLE`, and code `3` is `TIMEOUT`. Use the code, not the message text, to decide what to show the user. Permission denied needs a different message from a timeout, for example.

## 21: What does enableHighAccuracy do?

When `enableHighAccuracy` is `true`, the browser tries to use the most precise sources, such as GPS. This is slower and uses more battery. The default is `false`, which often uses Wi-Fi or cell data and returns faster. Turn it on only for features that need precise location, such as turn-by-turn navigation.

## 22: What does maximumAge do?

`maximumAge` is the number of milliseconds the browser may reuse a cached position. If a fresh enough reading is in the cache, the browser returns it right away. This saves time and battery. Set it to `0` when you always need a new reading.

## 23: What does timeout do?

`timeout` is the maximum number of milliseconds the browser can take to return a position. If it takes longer, the error callback runs with code `3`. Without a timeout, a request can wait for a long time. Pair it with `enableHighAccuracy` because GPS fixes can take a while.

```javascript
navigator.geolocation.getCurrentPosition(onSuccess, onError, {
  enableHighAccuracy: true,
  timeout: 10000,
  maximumAge: 60000,
});
```

## 24: How does watchPosition differ from getCurrentPosition?

`getCurrentPosition` returns one reading and then stops. `watchPosition` calls the success callback each time the device position changes, until you stop it. It returns a watch ID number that you use to stop the watch. Use it for live tracking, and remember that it uses more battery than a single reading.

## 25: How do you stop watching the position?

Pass the ID returned by `watchPosition` to `navigator.geolocation.clearWatch()`. Do this when the component or page no longer needs updates. If you forget, the browser keeps the location hardware active, and your callbacks keep running.

```javascript
const watchId = navigator.geolocation.watchPosition(onUpdate, onError);

// Later, when tracking is no longer needed
navigator.geolocation.clearWatch(watchId);
```

## 26: Why must a Geolocation call be made from a secure context?

Location is sensitive personal data. An attacker on the network could read it or change it if the page loads over plain HTTP. Browsers therefore block Geolocation on insecure origins. In development, `localhost` counts as secure, so you can test without HTTPS. In production, serve the page over HTTPS.

## 27: What is the File API?

The File API lets scripts read files that the user has chosen, without uploading them first. It defines `Blob`, `File`, `FileList` and `FileReader`. A `File` is a `Blob` with a name, a `lastModified` time and a MIME type. Scripts can read the content, slice it, upload it, or turn it into a preview.

## 28: What is a File object and how does it relate to Blob?

`File` extends `Blob`. A `Blob` is raw binary data with a `size` and an optional `type`. A `File` adds `name` and `lastModified`. Any API that takes a `Blob`, such as `fetch` bodies or `URL.createObjectURL`, also accepts a `File`.

## 29: How do you read the contents of a File as text?

Use `await file.text()`. It returns a Promise that resolves to a string. This is the simplest modern method, and it replaces the callback-based `FileReader.readAsText`.

```javascript
const input = document.querySelector('input[type="file"]');

input.addEventListener("change", async () => {
  const file = input.files[0];
  if (!file) return;
  const text = await file.text();
  console.log(text.slice(0, 200));
});
```

## 30: How do you read a file as an ArrayBuffer?

Use `await file.arrayBuffer()` for raw bytes. It is useful for parsing binary formats, computing hashes, or sending data to a Web Worker. Note that a large file becomes a large in-memory buffer, so for very big files read it in parts.

## 31: How do you let a user pick files with an input element?

Add an `<input type="file">` to the page. Read the selected files from `input.files`, which is a `FileList`. A hidden input can be opened by calling `input.click()` from a button click handler. This method works in every browser, so it is the safe default.

```html
<input id="upload" type="file" accept="image/png,image/jpeg" multiple />
```

## 32: What does the accept attribute do?

`accept` tells the browser which file types to show in the picker. You can use MIME types like `image/png` or wildcards like `image/*`, and file extensions like `.pdf`. It is only a hint. The user can often choose other files, so always validate the type in your code too.

## 33: What does the multiple attribute do?

`multiple` lets the user choose more than one file. Without it, `input.files` has at most one entry. Read the list with `Array.from(input.files)` to loop over it.

## 34: How do you handle drag and drop of files?

Listen for `dragover` and `drop` on a drop zone. Call `event.preventDefault()` in `dragover` so the browser allows the drop. In `drop`, read `event.dataTransfer.files`.

```javascript
const zone = document.querySelector("#drop-zone");

zone.addEventListener("dragover", (event) => {
  event.preventDefault();
});

zone.addEventListener("drop", (event) => {
  event.preventDefault();
  for (const file of event.dataTransfer.files) {
    console.log(file.name, file.size);
  }
});
```

## 35: What is an object URL and how do you revoke it?

`URL.createObjectURL(blob)` returns a short `blob:` URL that points to the data in memory. Use it for image previews, video sources and downloads. The URL keeps the Blob in memory until you revoke it. Call `URL.revokeObjectURL(url)` when you no longer need it to avoid memory leaks.

```javascript
const url = URL.createObjectURL(file);
img.src = url;

img.addEventListener("load", () => URL.revokeObjectURL(url), { once: true });
```

## 36: What is the File System Access API?

The File System Access API lets a web app open, edit and save files on the user's device with the user's consent. It adds picker methods such as `showOpenFilePicker()`, `showSaveFilePicker()` and `showDirectoryPicker()`. It also gives file handles that can read and write data in place. Unlike a normal download, a saved file can be updated again later.

## 37: How do you open a file with showOpenFilePicker?

Call `window.showOpenFilePicker()` from a user gesture. It returns an array of `FileSystemFileHandle` objects. Call `getFile()` on a handle to get a `File`. The user cancels the dialog with an `AbortError`, so handle it.

```javascript
async function openTextFile() {
  try {
    const [handle] = await window.showOpenFilePicker({
      types: [{ description: "Text", accept: { "text/plain": [".txt"] } }],
    });
    const file = await handle.getFile();
    return { handle, text: await file.text() };
  } catch (err) {
    if (err.name === "AbortError") return null; // user cancelled
    throw err;
  }
}
```

## 38: Which browsers support the File System Access picker methods?

The picker methods such as `showOpenFilePicker`, `showSaveFilePicker` and `showDirectoryPicker` are Chromium-only as of this writing. Chrome, Edge and Opera support them. Firefox and Safari do not support them, and the vendors have not shipped them. Always feature-detect with `'showOpenFilePicker' in window` and fall back to `<input type="file">` or a regular download.

## 39: How do you save a file with showSaveFilePicker?

Call `window.showSaveFilePicker()` with a `suggestedName` and the allowed types. It returns a `FileSystemFileHandle` for the file the user chose. Then you write to it with `createWritable()`.

```javascript
const handle = await window.showSaveFilePicker({
  suggestedName: "notes.txt",
  types: [{ description: "Text", accept: { "text/plain": [".txt"] } }],
});
const writable = await handle.createWritable();
await writable.write("Saved from the browser");
await writable.close();
```

## 40: What does createWritable do?

`createWritable()` returns a `FileSystemWritableFileStream` for a file handle. You call `write()` to add data, and `close()` to finish. Nothing is saved until you call `close()`. If you call `abort()` instead, the changes are thrown away.

## 41: What is OPFS?

OPFS stands for the Origin Private File System. It is a private file area for each site, kept by the browser, that the user cannot browse in their file manager. It is fast and suited for app data, caches, databases and large downloads. You reach it with `navigator.storage.getDirectory()`, and it does not need a file picker.

## 42: How do you get the OPFS root?

Call `navigator.storage.getDirectory()`. It returns a `FileSystemDirectoryHandle` for the root of the origin's private storage. From there you create files and folders.

```javascript
const root = await navigator.storage.getDirectory();
const fileHandle = await root.getFileHandle("settings.json", { create: true });

const writable = await fileHandle.createWritable();
await writable.write(JSON.stringify({ theme: "dark" }));
await writable.close();
```

## 43: What is the Web Share API?

The Web Share API opens the system share sheet on the user's device, so the user can send a link, text or files to another app. The page calls `navigator.share()` with data. It needs a secure context and a user gesture. It is common on Android and on Apple devices. Desktop Firefox does not support it.

## 44: How do you check whether navigator.share is available?

Check that `navigator.share` is a function before you call it. For sharing files, also call `navigator.canShare({ files })`, because a browser can support sharing links but not files.

```javascript
if (navigator.share) {
  await navigator.share({
    title: "Article",
    url: "https://example.com/article",
  });
} else {
  // Fall back to copying the link
  await navigator.clipboard.writeText("https://example.com/article");
}
```

## 45: What is the Screen Wake Lock API?

The Screen Wake Lock API keeps the device screen from turning off while the page needs it, for example a recipe or a presentation. You call `navigator.wakeLock.request('screen')`, and the browser returns a `WakeLockSentinel`. Call `release()` when you are done. The API is supported in current Chrome, Edge, Safari and Firefox.

## 46: What is the Vibration API and what are its limits?

The Vibration API lets a page call `navigator.vibrate()` to make the device vibrate. You pass a number in milliseconds or an array pattern of vibrate and pause times. It works on many Android browsers. Safari on iOS does not implement it, so do not rely on it for important feedback. Many browsers also need the user to interact with the page first.

```javascript
navigator.vibrate(200); // one short buzz
navigator.vibrate([100, 50, 100]); // buzz, pause, buzz
```

## 47: What is navigator.storage.estimate?

`navigator.storage.estimate()` returns an object with `usage` and `quota` in bytes. It tells you how much of the origin's storage is used and how much is available. Check it before you write large files to OPFS or IndexedDB, and show a message when space is low.

## 48: When does the browser show a permission prompt?

The browser shows a prompt the first time a page calls a feature that needs a permission, while the permission state is `prompt`. The prompt must be tied to a clear user action, so ask at the moment the feature is useful. If the user denies it, many browsers will not show the prompt again, and the page has to show instructions to change the setting. Good apps ask just in time with a short reason.

## 49: What does the Permissions-Policy header do for device APIs?

`Permissions-Policy` is an HTTP response header that controls which features a page and its iframes can use. For example, `Permissions-Policy: geolocation=()` turns Geolocation off for the whole page. An iframe needs an `allow` attribute, such as `allow="geolocation"`, to use the feature. The header is the server's way to limit device access.

## 50: How do you handle a browser that does not support a device API?

Feature-detect before you call the API, and show a clear fallback. For example, use an `<input type="file">` when `showOpenFilePicker` is missing, or copy a link with `writeText` when `navigator.share` is missing. Never assume an API exists just because the page loads. Log the missing feature so you can see which browsers need work.

# Moderate Questions (51-100)

## 51: Why should you request geolocation only after a user action?

A location prompt that appears on page load feels intrusive, and users often deny it. Browsers also see it as a sign of a poor site. Ask in response to a clear action, such as a "Find stores near me" button, and explain why the location is needed. The user is then more likely to allow it, and the prompt makes sense to them.

## 52: How do you handle a denied geolocation permission gracefully?

Check the error code. When the code is `1` (`PERMISSION_DENIED`), stop asking and show a short message with a manual option, such as entering a city or postcode. Do not call `getCurrentPosition` again in a loop, because the browser will block it anyway and the user will see repeated errors.

```javascript
navigator.geolocation.getCurrentPosition(onLocation, (error) => {
  if (error.code === error.PERMISSION_DENIED) {
    showManualLocationForm();
  } else {
    showRetryMessage();
  }
});
```

## 53: How do you react to permission changes with the Permissions API?

Query the permission once, read the `state`, and add a `change` listener. This lets the UI update when the user changes the setting in the browser, for example from `prompt` to `granted`. Remove the listener when the component is unmounted.

```javascript
const status = await navigator.permissions.query({ name: "geolocation" });

function render() {
  document.querySelector("#nearby").hidden = status.state === "denied";
}

render();
status.addEventListener("change", render);
```

## 54: How do you check notification permission with the Permissions API?

Query the `notifications` name to read the state. The notification permission is also available as `Notification.permission`, which is simpler for most code. Call `Notification.requestPermission()` from a user gesture to ask. Use the Permissions API when you need to watch for changes.

## 55: Why can Permissions API queries throw in some browsers?

Browsers support different permission names. If you pass a name that a browser does not know, `query()` rejects with a `TypeError`. Wrap the call in `try`/`catch` and treat the error as "unknown", so the feature can still try the real API call. Firefox in particular does not support every name.

```javascript
async function getPermissionState(name) {
  try {
    const status = await navigator.permissions.query({ name });
    return status.state;
  } catch {
    return "unknown";
  }
}
```

## 56: How is getUserMedia related to the device permission model?

`navigator.mediaDevices.getUserMedia()` asks for camera and microphone access, and the browser uses the same permission model as the other device APIs. It also needs a secure context. The first call shows a prompt, and the returned stream must be stopped when you finish, or the camera light stays on.

```javascript
const stream = await navigator.mediaDevices.getUserMedia({ video: true });
const video = document.querySelector("video");
video.srcObject = stream;

// When done
stream.getTracks().forEach((track) => track.stop());
```

## 57: How do you build a copy button with visual feedback?

Call `writeText` inside the click handler, change the label for a short time, and reset it afterward. Show an error message if the write fails. Keep the text in the button's `aria-live` region so screen reader users also hear the result.

```javascript
button.addEventListener("click", async () => {
  try {
    await navigator.clipboard.writeText(codeBlock.textContent);
    button.textContent = "Copied";
  } catch {
    button.textContent = "Copy failed";
  }
  setTimeout(() => {
    button.textContent = "Copy";
  }, 2000);
});
```

## 58: How do you paste an image from the clipboard?

Listen for the `paste` event on the document or an input area. The image is in `event.clipboardData.items`. Find the item whose `type` starts with `image/`, call `getAsFile()`, and use the returned `File`.

## 59: How do you read clipboardData in a paste event?

In a `paste` handler, `event.clipboardData` gives you the data without asking for a permission. Use `getData('text/plain')` for text, or loop through `items` for files and other types. Call `event.preventDefault()` if you want to replace the default paste behavior.

```javascript
document.addEventListener("paste", (event) => {
  const files = [...event.clipboardData.items]
    .filter((item) => item.kind === "file")
    .map((item) => item.getAsFile());

  if (files.length > 0) {
    handleFiles(files);
    event.preventDefault();
  }
});
```

## 60: How do you set clipboard data during a copy event?

In a `copy` event handler, `event.clipboardData.setData()` lets you change what goes to the clipboard, for example to remove formatting or add a line of attribution. Call `event.preventDefault()` so the browser does not copy its own selection.

```javascript
document.addEventListener("copy", (event) => {
  const selection = document.getSelection().toString();
  event.clipboardData.setData("text/plain", selection.trim());
  event.preventDefault();
});
```

## 61: How do you use showOpenFilePicker with several types and multiple files?

Pass an array of `types` objects, each with a `description` and an `accept` map from MIME type to extensions. Set `multiple: true` to allow several selections. The method returns an array of handles even when only one file is chosen.

```javascript
const handles = await window.showOpenFilePicker({
  multiple: true,
  types: [
    { description: "Images", accept: { "image/*": [".png", ".jpg", ".webp"] } },
    { description: "Documents", accept: { "application/pdf": [".pdf"] } },
  ],
});
```

## 62: How do you keep a file handle between page visits?

File handles can be stored in IndexedDB because they are serializable with the structured clone algorithm. Save the handle with a key, such as the last opened file, and load it on the next visit. The page still needs permission to use the stored handle, so the saved handle is not a standing grant.

## 63: How do you check and request permission on a stored handle?

Call `handle.queryPermission({ mode: 'readwrite' })` to read the current state. If the result is `prompt`, call `handle.requestPermission({ mode: 'readwrite' })` from a user gesture. Only `granted` allows reads and writes.

```javascript
async function ensureWritable(handle) {
  const options = { mode: "readwrite" };
  if ((await handle.queryPermission(options)) === "granted") return true;
  return (await handle.requestPermission(options)) === "granted";
}
```

## 64: How do you handle a user who cancels a file picker?

Browsers reject the picker Promise with an error whose `name` is `AbortError` when the user cancels. This is not a real failure. Check `err.name === 'AbortError'` and return quietly. Rethrow every other error.

## 65: How do you list the files in a directory with showDirectoryPicker?

Call `window.showDirectoryPicker()` from a user gesture. Then iterate the handle with `for await...of`. The `entries()` method yields `[name, handle]` pairs, and each handle is either a file or a directory with a `kind` property.

```javascript
const dir = await window.showDirectoryPicker();

for await (const [name, handle] of dir.entries()) {
  console.log(name, handle.kind); // 'file' or 'directory'
}
```

## 66: How do you walk a directory recursively?

Write a small async function that checks `handle.kind`. For a file, yield its path. For a directory, call `entries()` again and recurse. Keep track of the path yourself, because the handles do not store full paths.

```javascript
async function* walk(dirHandle, prefix = "") {
  for await (const [name, handle] of dirHandle.entries()) {
    const path = prefix + name;
    if (handle.kind === "file") {
      yield { path, handle };
    } else {
      yield* walk(handle, path + "/");
    }
  }
}
```

## 67: How do you write a file safely with createWritable?

Write the whole new content, then call `close()` once. If an error happens before `close()`, call `abort()` so the pending changes are discarded. Browsers typically write to a swap file, so the original file stays intact until `close()` succeeds.

```javascript
async function saveText(handle, text) {
  const writable = await handle.createWritable();
  try {
    await writable.write(text);
    await writable.close();
  } catch (err) {
    await writable.abort();
    throw err;
  }
}
```

## 68: How do you write at a position in a file or truncate it?

Pass an object with `type: 'seek'` and a `position` to `write()`, then write the data. Use `truncate(size)` to set the file length. This lets you update part of a file without rewriting all of it.

```javascript
const writable = await handle.createWritable({ keepExistingData: true });
await writable.write({ type: "seek", position: 10 });
await writable.write("new text");
await writable.truncate(20);
await writable.close();
```

## 69: What does keepExistingData do in createWritable?

By default, `createWritable()` starts with an empty file. Pass `{ keepExistingData: true }` to keep the current content, so you can seek and overwrite part of it. This is useful for binary formats and editing large files.

## 70: How do you create a file in OPFS?

Get the root with `navigator.storage.getDirectory()`, then call `getFileHandle(name, { create: true })`. Use `createWritable()` on that handle to write the data. Folders work the same way with `getDirectoryHandle(name, { create: true })`.

## 71: How do you use OPFS from the main thread and from a worker?

The main thread can use `createWritable()` and `getFile()` on OPFS handles. A dedicated worker can also call `createSyncAccessHandle()` for faster, synchronous reads and writes. Use the main thread for simple save and load, and move heavy file work to a worker.

## 72: What is createSyncAccessHandle and where can you use it?

`createSyncAccessHandle()` returns a `FileSystemSyncAccessHandle` with synchronous `read`, `write`, `flush`, `getSize`, `truncate` and `close` methods. It is only available inside a dedicated Web Worker, and only for OPFS files. It takes an exclusive lock, so only one handle can be open per file at a time. It is the basis for fast SQLite-in-the-browser setups.

```javascript
// worker.js
const root = await navigator.storage.getDirectory();
const fileHandle = await root.getFileHandle("log.bin", { create: true });
const access = await fileHandle.createSyncAccessHandle();

const bytes = new TextEncoder().encode("hello\n");
access.write(bytes, { at: access.getSize() });
access.flush();
access.close();
```

## 73: How do you use OPFS to cache large downloads?

Stream the response body into an OPFS file so the full file never sits in memory. Check the free space first with `navigator.storage.estimate()`. On the next visit, call `getFile()` and use the file as a local source, for example for a video or a model file.

## 74: What does navigator.storage.persist do?

`navigator.storage.persist()` asks the browser to mark the origin's storage as persistent, so the browser does not delete it under storage pressure. It returns a boolean. Browsers may refuse, and the call can depend on user engagement or a prompt. Use `navigator.storage.persisted()` to check the current state.

```javascript
const isPersisted = await navigator.storage.persisted();
if (!isPersisted) {
  const granted = await navigator.storage.persist();
  console.log("Persistent storage granted:", granted);
}
```

## 75: How do you read a large file in chunks?

Use `file.slice(start, end)` to get a smaller Blob, and read each part with `arrayBuffer()` or `text()`. Do not call `arrayBuffer()` on a multi-gigabyte file, because it loads everything into memory at once. For text, combine `file.stream()` with a decoder.

```javascript
async function countLines(file) {
  let lines = 0;
  const chunkSize = 4 * 1024 * 1024;
  for (let offset = 0; offset < file.size; offset += chunkSize) {
    const chunk = await file.slice(offset, offset + chunkSize).text();
    lines += chunk.split("\n").length - 1;
  }
  return lines;
}
```

## 76: How do you read a File as a stream of text?

`file.stream()` returns a `ReadableStream` of bytes. Pipe it through `TextDecoderStream` to get text chunks. This keeps memory use low and lets you process the file while it is read.

```javascript
const reader = file.stream().pipeThrough(new TextDecoderStream()).getReader();

while (true) {
  const { value, done } = await reader.read();
  if (done) break;
  processChunk(value);
}
```

## 77: How do you throttle location updates on a map?

`watchPosition` can fire often. Store the latest position, then update the map on a fixed timer, for example every second, with `requestAnimationFrame` or `setInterval`. This keeps the UI smooth and avoids repeated re-renders on each callback.

## 78: How do you calculate the distance between two coordinates?

Use the haversine formula. It gives the great-circle distance between two latitude and longitude pairs. The result is an approximation because the Earth is not a perfect sphere, but it is accurate enough for most apps.

```javascript
function distanceMeters(a, b) {
  const R = 6371000;
  const toRad = (deg) => (deg * Math.PI) / 180;
  const dLat = toRad(b.latitude - a.latitude);
  const dLon = toRad(b.longitude - a.longitude);
  const lat1 = toRad(a.latitude);
  const lat2 = toRad(b.latitude);
  const h =
    Math.sin(dLat / 2) ** 2 +
    Math.cos(lat1) * Math.cos(lat2) * Math.sin(dLon / 2) ** 2;
  return 2 * R * Math.asin(Math.sqrt(h));
}
```

## 79: How do you use geolocation inside an iframe?

A cross-origin iframe needs the `allow` attribute to use the feature, such as `<iframe src="https://maps.example.com" allow="geolocation"></iframe>`. Without it, calls to `navigator.geolocation` fail with a permission error. The top-level page can also limit this with the `Permissions-Policy` header.

## 80: How do you set a Permissions-Policy header for clipboard use?

Send the header from your server. For example, `Permissions-Policy: clipboard-write=(self "https://editor.example.com")` lets your page and that origin write to the clipboard. Iframes then need `allow="clipboard-write"`. Check the exact policy names in the browser docs, since names and support change over time.

## 81: How do you share a file with the Web Share API?

Create a `File` and check it with `navigator.canShare({ files: [file] })`. If that returns `true`, call `navigator.share({ files: [file], title })` from a click handler. The browser shows the system share sheet.

```javascript
async function shareFile(file) {
  if (navigator.canShare?.({ files: [file] })) {
    await navigator.share({ files: [file], title: file.name });
  } else {
    // Fall back to a download link
  }
}
```

## 82: Why should you call canShare before sharing files?

Some browsers support sharing text and URLs but not files, and some file types are blocked. `navigator.canShare()` tells you ahead of time, so you can show a download button instead of a broken share. Calling `navigator.share` with unsupported files throws a `TypeError`.

## 83: How do you handle a cancelled share?

When the user closes the share sheet, `navigator.share()` rejects with an `AbortError`. Catch it and return without showing an error. Show an error only for other failures.

```javascript
try {
  await navigator.share({ url: location.href });
} catch (err) {
  if (err.name !== "AbortError") {
    console.error("Share failed", err);
  }
}
```

## 84: How do you keep the screen awake with the Wake Lock API?

Request a `screen` wake lock from a user gesture or after the page is visible. Keep the sentinel, and release it when the feature ends. Check that `navigator.wakeLock` exists first.

```javascript
let wakeLock = null;

async function keepAwake() {
  if (!("wakeLock" in navigator)) return;
  wakeLock = await navigator.wakeLock.request("screen");
}

function allowSleep() {
  wakeLock?.release();
  wakeLock = null;
}
```

## 85: Why must you request the wake lock again after visibilitychange?

The browser releases a wake lock when the page goes to the background or the tab is hidden. The sentinel fires a `release` event, and its `released` property becomes `true`. Listen to `visibilitychange` and request the lock again when the page becomes visible, if the feature still needs it.

```javascript
document.addEventListener("visibilitychange", async () => {
  if (document.visibilityState === "visible" && needAwake) {
    wakeLock = await navigator.wakeLock.request("screen");
  }
});
```

## 86: How do you use Vibration patterns?

Pass a number for one vibration, or an array that alternates vibrate and pause durations in milliseconds. Call `navigator.vibrate(0)` or an empty array to stop a running pattern. Use vibration only as extra feedback, never as the only signal, because many devices and browsers do not support it.

## 87: Why do device APIs need feature detection?

Device APIs differ between browsers, operating systems and even versions of the same browser. Some are missing, some are behind a flag, and some only work on certain platforms. Checking with `in` or a typeof test before the call keeps your app running. Pair detection with a real fallback, not just an error message.

## 88: How do you test code that uses navigator.clipboard?

In unit tests, replace `navigator.clipboard` with a mock object that has `writeText` and `readText` as spies. Use `Object.defineProperty` on `navigator` so the mock is set for the test. In end-to-end tests, grant the clipboard permissions in the browser context and read the clipboard back.

## 89: How do you write a copy fallback for an old browser?

Use `navigator.clipboard` when it exists. Otherwise, create a hidden textarea, select it, and call `document.execCommand('copy')`. Remove the textarea afterward. This is only a fallback, because `execCommand` is deprecated.

```javascript
async function copyText(text) {
  if (navigator.clipboard?.writeText) {
    return navigator.clipboard.writeText(text);
  }
  const area = document.createElement("textarea");
  area.value = text;
  area.setAttribute("readonly", "");
  area.style.position = "fixed";
  area.style.opacity = "0";
  document.body.appendChild(area);
  area.select();
  document.execCommand("copy");
  area.remove();
}
```

## 90: How do you trigger a file download from a Blob?

Create an object URL for the Blob, put it on an `<a>` element with the `download` attribute, click the link, and revoke the URL. This works in every browser and does not need the File System Access API. Use it as the fallback when a save picker is not available.

```javascript
function downloadBlob(blob, filename) {
  const url = URL.createObjectURL(blob);
  const link = document.createElement("a");
  link.href = url;
  link.download = filename;
  link.click();
  // Some browsers need the URL to stay alive for a moment after the click
  setTimeout(() => URL.revokeObjectURL(url), 1000);
}
```

## 91: What metadata does a File object give you?

A `File` has `name`, `size` in bytes, `type` as a MIME type string, and `lastModified` as a timestamp in milliseconds. The `type` comes from the operating system or the file extension, so it is not a guarantee of the real content. Use it as a hint and check the content when it matters.

## 92: How do you compute a file hash in the browser?

Read the file with `arrayBuffer()` and pass it to `crypto.subtle.digest('SHA-256', buffer)`. The method returns a Promise with the digest bytes. Convert those bytes to hex for display or comparison. For large files, hash in a worker to keep the page responsive.

```javascript
async function sha256Hex(file) {
  const digest = await crypto.subtle.digest(
    "SHA-256",
    await file.arrayBuffer(),
  );
  return [...new Uint8Array(digest)]
    .map((b) => b.toString(16).padStart(2, "0"))
    .join("");
}
```

## 93: How do you upload a File with fetch and FormData?

Put the file in a `FormData` object with `append()`, then pass it as the `body` of a `POST` request. Do not set the `Content-Type` header yourself, because the browser adds the correct boundary for multipart data.

```javascript
async function upload(file) {
  const form = new FormData();
  form.append("document", file, file.name);
  const response = await fetch("/api/upload", { method: "POST", body: form });
  if (!response.ok) throw new Error(`Upload failed: ${response.status}`);
  return response.json();
}
```

## 94: What does watchPosition cost in battery use?

Continuous location with high accuracy keeps the GPS or radio hardware busy, which drains the battery. Use `maximumAge`, a lower accuracy setting, and a longer interval where you can. Stop the watch as soon as the user leaves the screen or finishes the task.

## 95: How do you clean a file name from user input before you save it?

Remove path separators and control characters, and limit the length. Never trust the name from a file picker or an upload when you build a server path, because it can contain `../` or reserved names on Windows. Keep the original name for display and generate a safe name for storage.

```javascript
function safeFileName(name) {
  return (
    name
      .replace(/[\\/:*?"<>|\x00-\x1f]/g, "_")
      .replace(/^\.+/, "")
      .slice(0, 120) || "file"
  );
}
```

## 96: How do you validate the type of an uploaded file?

The `type` and the extension can be faked, so check the real content for important cases. Read the first few bytes, called magic bytes, and compare them with the expected signature. For example, a PNG starts with the bytes `89 50 4E 47`. Do the real check on the server too.

```javascript
async function isPng(file) {
  const header = new Uint8Array(await file.slice(0, 4).arrayBuffer());
  return (
    header[0] === 0x89 &&
    header[1] === 0x50 &&
    header[2] === 0x4e &&
    header[3] === 0x47
  );
}
```

## 97: How do you show an image preview from a File?

Use `URL.createObjectURL(file)` for the fastest preview, and revoke the URL when the image is removed. `FileReader.readAsDataURL` also works, but it encodes the whole file as a long base64 string, which uses more memory and is slower for large images.

## 98: How do you request clipboard-read before a paste action?

Call `navigator.permissions.query({ name: 'clipboard-read' })` to check the state. If it is `granted` or `prompt`, call `readText()` from a user gesture. Treat a denied state as "use the paste shortcut instead" and show a short hint. Chrome supports this name, but other browsers may not.

## 99: How does the Clipboard API behave inside an iframe?

Clipboard writes from an iframe need the `clipboard-write` permission policy, which is set with the `allow` attribute on the iframe. Without it, `writeText` rejects. Reads also need the matching policy and a user action. Test the feature inside the real iframe setup, not only on the top page.

## 100: Should you ask for location when the page first loads?

No, not unless the page cannot work without it. Ask at the moment the feature is useful, with a short reason shown first. Early prompts lead to more denials, and a denial is hard to undo because the browser will not ask again. Show a manual alternative as well.

# Advanced Questions (101-150)

## 101: How does user activation limit abusive prompts?

User activation makes a page earn the right to do sensitive actions. Without a click or key press, the browser blocks file pickers, share sheets and some fullscreen requests. This stops pages from spamming dialogs on load or from a timer. Developers should treat it as a design rule too: the action should follow a visible control the user chose.

## 102: How are permission grants scoped?

Most grants are stored per origin, which means the scheme, host and port. A grant for `https://app.example.com` does not apply to `https://example.com`. Some browsers store decisions per site instead, which groups subdomains together. Plan for re-prompts when the app moves to a new domain or port, and document this for users.

## 103: What is the difference between a dismissed and a blocked permission?

In Chrome, closing the prompt without a choice counts as dismissed, and the page can ask again later. Choosing Block counts as blocked, and the page can only ask again if the user changes the site setting. The Permissions API reports both as a state, so the UI should explain how to fix it in each case instead of always saying "blocked".

## 104: How do permission policies affect nested iframes?

A top-level page can give a feature to its own iframes with `Permissions-Policy` and the `allow` attribute. An iframe inside another iframe needs the same chain of permission. If a middle frame does not allow the feature, the inner frame cannot use it, even if the inner frame has its own `allow` attribute. Test device features at each level of nesting.

## 105: How does the File System Access API protect user files?

The page never gets a general path to the disk. It only gets handles for files or folders that the user chose in a picker. Each handle is scoped to that item, and read or write access needs a permission check. The browser also blocks some sensitive system folders in the picker. This model lets a web app edit local files without full file system access.

## 106: Why must permission be requested again for stored file handles?

A saved handle is a reference, not a guarantee of access. The user may have moved the file, closed the browser, or revoked access in the browser settings. The page should call `queryPermission()` each session, and if needed, `requestPermission()` from a gesture. Show the file name and a clear button so the user can reconnect.

## 107: How do you design a save flow with a download fallback?

Feature-detect `showSaveFilePicker`. If it exists, use it, so repeat saves can write back to the same handle. If not, create a Blob and trigger a download. Keep the handle in state, and handle `AbortError` so a cancelled dialog does not look like an error. Tell the user where the file went after a download.

## 108: How do OPFS and IndexedDB compare for app data?

OPFS is good for large binary files and for code that needs fast byte-level access, especially with `createSyncAccessHandle()` in a worker. IndexedDB is good for structured records, indexes and queries. Both are origin-private and can be cleared by the browser under storage pressure. Pick OPFS for files and IndexedDB for records, or use a library that sits on top of OPFS.

## 109: Why is createSyncAccessHandle limited to workers?

Synchronous file calls would block the main thread, which runs the UI. Browsers only expose them in dedicated workers, where blocking is acceptable. The handle takes an exclusive lock, so only one worker can open the file at a time. Passing data between the main thread and the worker uses `postMessage`.

## 110: How do you write a file atomically in OPFS?

Write the new content to a temporary file first, then replace the original. If the write fails halfway, the original file is still valid. Some browsers support `move()` on file handles, which makes the swap faster. Where `move()` is not available, write the temporary file and use a single small commit step, such as updating a small index file that points to the new version.

```javascript
async function atomicWrite(dir, name, data) {
  const tmpHandle = await dir.getFileHandle(name + ".tmp", { create: true });
  const writable = await tmpHandle.createWritable();
  await writable.write(data);
  await writable.close();

  const finalHandle = await dir.getFileHandle(name, { create: true });
  const finalWritable = await finalHandle.createWritable();
  await finalWritable.write(await tmpHandle.getFile());
  await finalWritable.close();
  await dir.removeEntry(name + ".tmp");
}
```

## 111: How do you handle quota errors when writing files?

A write can fail with a `QuotaExceededError` when the origin is out of space. Check `navigator.storage.estimate()` before large writes, and catch the error around `write()` and `close()`. Tell the user what happened and offer to clear caches or save elsewhere. Abort the stream so no partial file is left behind.

## 112: How do you keep the clipboard write in a user gesture in Safari?

Safari checks that the clipboard write starts during the user gesture. If you need to fetch data first, pass a Promise into `ClipboardItem`, so the write call happens right away and the data arrives later. This keeps the gesture alive for the browser.

```javascript
button.addEventListener("click", () => {
  const textPromise = fetch("/api/share-text")
    .then((response) => response.text())
    .then((text) => new Blob([text], { type: "text/plain" }));

  navigator.clipboard.write([new ClipboardItem({ "text/plain": textPromise })]);
});
```

## 113: What are the security risks of reading the clipboard?

Clipboard contents can include passwords, tokens and private messages. A page with read access could steal them at any time, so browsers ask for permission and show the user when a read happens in some cases. Never store clipboard data without a reason, and never send it to a server without telling the user. Treat any text read from the clipboard as untrusted input.

## 114: What are the risks of pasting HTML from the clipboard?

Clipboard data can contain HTML from other sites. If you insert it with `innerHTML`, a malicious snippet can run scripts (XSS). Prefer `text/plain`, or sanitize HTML with a library such as DOMPurify before inserting it. Keep rich paste behind an explicit option when you can.

## 115: How do you think about location privacy?

Location is sensitive, so collect only what the feature needs. Use coarse location when a city is enough, and avoid storing a history of positions unless the user asks for it. Explain what is stored and for how long. Remove stored locations on request, and never send precise coordinates to third parties without a clear need.

## 116: How do you use maximumAge to balance freshness and battery?

A cached position costs almost no battery. For features such as showing the nearest store, a reading that is a few minutes old is fine. Set `maximumAge` to the largest age that still makes sense for the feature. Reserve `enableHighAccuracy: true` for the steps where the exact position matters.

## 117: How do you test geolocation in Chrome DevTools?

Open the Command Menu and choose the sensors option, or use the Sensors panel, to set a custom latitude and longitude. You can also choose a preset location. The page receives the fake position on its next call. This lets you test success, error and location-changed flows without moving.

## 118: How do you test geolocation and clipboard flows automatically?

In Playwright, grant the permissions on the browser context and set the location. The clipboard permissions are `clipboard-read` and `clipboard-write`. Then run the real flow and check the result.

```javascript
const context = await browser.newContext({
  permissions: ["geolocation", "clipboard-read", "clipboard-write"],
  geolocation: { latitude: 51.5072, longitude: -0.1276 },
});
const page = await context.newPage();
await page.goto("https://localhost:3000");
```

## 119: How do you test the File System Access API in automated tests?

Automated browsers do not show the native picker, so the test cannot click through it. Wrap the picker calls in a small module, and inject a fake handle in tests. The fake returns a `getFile()` result and a `createWritable()` stub that records the writes. Keep one manual test pass in real Chrome for the picker itself.

## 120: Why does the Screen Wake Lock release when the tab is hidden?

Keeping the screen on while the page is in the background would drain battery and affect privacy. The browser therefore releases the lock when the page is hidden, and the sentinel fires `release`. The page must request the lock again when it becomes visible. Do not assume the lock lasts for the whole session.

## 121: How does the Web Share Target API differ from Web Share?

`navigator.share` sends content from your app to another app. The Web Share Target API does the opposite. It lets your installed web app appear in the system share sheet, so other apps can send it links or files. You declare a `share_target` entry in the web app manifest, and the browser POSTs the shared data to a route you handle, often with a service worker. Support is mainly on Android Chrome.

```json
{
  "name": "Notes",
  "share_target": {
    "action": "/share",
    "method": "POST",
    "enctype": "multipart/form-data",
    "params": {
      "title": "title",
      "text": "text",
      "files": [{ "name": "file", "accept": ["image/*"] }]
    }
  }
}
```

## 122: How do you build a simple geofence with watchPosition?

Compute the distance from the current position to the fence center with the haversine formula. Check the reading's `accuracy` first, because a rough reading can cross the fence edge by mistake. Use a radius larger than the accuracy value, or wait for a better reading before you enter or leave the zone. Emit an event only when the state changes.

## 123: How do you use the position timestamp?

The `timestamp` field on a `GeolocationPosition` is the time the reading was taken, in milliseconds since the Unix epoch. Compare it with `Date.now()` to find out how old the reading is. Ignore readings that are too old for the feature, especially those returned from the cache.

```javascript
function isFresh(position, maxAgeMs = 30000) {
  return Date.now() - position.timestamp <= maxAgeMs;
}
```

## 124: Why not trust clipboard data for paste-based logic?

Any app or web page can write to the clipboard, so the data may not be what the user expects. A paste can contain a fake URL, a command or a malicious payload. Validate pasted values against the rules you need, such as length, format and allowed characters, before you use them.

## 125: How do you parse large files without blocking the UI?

Move the parsing to a dedicated worker. Send the `File` to the worker with `postMessage`, since a File can be cloned cheaply. The worker reads the data, parses it and posts back the results or progress. Keep the UI thread free for input and rendering.

```javascript
// main.js
const worker = new Worker("parser.js", { type: "module" });
worker.postMessage({ file });
worker.onmessage = (event) => console.log("Parsed", event.data);

// parser.js
self.onmessage = async ({ data }) => {
  const text = await data.file.text();
  self.postMessage({ lines: text.split("\n").length });
};
```

## 126: How do transferable objects help with binary data?

An `ArrayBuffer` can be transferred to a worker instead of copied. Pass it in the transfer list: `worker.postMessage(buffer, [buffer])`. After the transfer, the sender's buffer is empty, so you cannot use it anymore. This avoids copying large data and reduces memory spikes.

## 127: How do you stream a file upload with fetch?

Pass `file.stream()` as the `body` of a `fetch` request. Chrome and Edge support streaming request bodies, and they need `duplex: 'half'` for this case. This sends the file in chunks without loading it all into memory. Check support in your target browsers, because streaming uploads are not available everywhere.

```javascript
await fetch("/api/raw-upload", {
  method: "POST",
  body: file.stream(),
  duplex: "half",
  headers: { "Content-Type": file.type || "application/octet-stream" },
});
```

## 128: What does abort do on a writable stream?

`abort()` on a `FileSystemWritableFileStream` discards the changes that were not closed. The original file stays as it was before `createWritable()`. Call it when a write fails, the user cancels, or the page unloads during a save. A simple `close()` commits the changes, so the two methods are the commit and rollback paths.

## 129: How do you keep a local folder in sync with an app?

There is no built-in change watcher for the whole folder in a broadly supported form. Store the last known `lastModified` and `size` for each file, and compare them on a timer or when the user returns to the tab. Re-read only the files that changed. Ask the user before you overwrite a file that changed on disk.

## 130: How do you use the Permissions API in a cross-browser way?

Wrap `permissions.query()` in a helper that returns `unknown` when the name is not supported. Use the state when it is available, and fall back to the API call itself when it is not. Test the helper in every target browser, because support for names like `clipboard-read` varies.

## 131: How do you handle a location request when the OS location service is off?

The browser may report `POSITION_UNAVAILABLE` (code `2`) even when the site has permission. The operating system can have location turned off, or the device may have no fix yet. Show a message that tells the user to check the device location setting, and offer a manual option. Retry only after a user action.

## 132: How do you use OPFS with a service worker for offline use?

Cache the app shell in the service worker, and store user data in OPFS. The service worker can read files from OPFS through the same origin, but it does not get a `createSyncAccessHandle`. Keep heavy writes in a page or a worker, and let the service worker serve cached assets. Check the storage quota before you save large offline data.

## 133: How do you avoid memory spikes with large files?

Avoid calling `arrayBuffer()` or `text()` on very large files. Use `slice()`, `stream()` or a worker with chunked reads. Release object URLs and large buffers as soon as they are not needed. Measure memory in the browser's performance tools, because the spike is often in a copy you did not expect.

## 134: How do you request device orientation permission on iOS?

On iOS Safari, `DeviceOrientationEvent` and `DeviceMotionEvent` need an explicit permission. Call `DeviceOrientationEvent.requestPermission()` from a click handler, and check the result. Other browsers do not need this step, so check for the function first.

```javascript
button.addEventListener("click", async () => {
  if (typeof DeviceOrientationEvent?.requestPermission === "function") {
    const state = await DeviceOrientationEvent.requestPermission();
    if (state !== "granted") return;
  }
  window.addEventListener("deviceorientation", onOrientation);
});
```

## 135: How do you design a location feature that falls back to IP-based location?

Ask the browser for a precise location first. If the user denies it or the error is `POSITION_UNAVAILABLE`, call a server endpoint that estimates the location from the request IP address. Tell the user that the result is approximate, and let them correct it. Never present IP-based results as exact.

## 136: What is the best way to use the File System Access API from a React or Vue app?

Keep the picker calls in a service or composable, not in a component's render code. Store the handle in state, and expose functions such as `openFile` and `saveFile`. The picker must still run from a click handler, so pass the handler in from the UI layer. Test the service separately with a fake handle.

## 137: How does the Clipboard API differ in Electron or Tauri apps?

Desktop wrappers often expose a native clipboard module with richer formats and no permission prompt. In a web page inside a wrapper, the web Clipboard API may behave like Chrome. Check the wrapper's docs for the native module and use it when you need formats the web API does not expose. Keep a web fallback for the same app in a browser.

## 138: How does the startIn option help with file pickers?

`startIn` tells the picker which folder to open first. It can be a known folder name such as `downloads`, `documents` or `desktop`, or a previously used file or folder handle. Use it to continue where the user left off, but do not assume the browser will honor it in every case.

```javascript
const handle = await window.showSaveFilePicker({
  suggestedName: "report.csv",
  startIn: "documents",
});
```

## 139: How do you ask for device permissions with the least risk?

Request each permission only when the feature needs it, and explain why in the UI first. Do not request location, camera and notifications together on load. Ask for the smallest scope you need, such as coarse location where possible. Review the list of device APIs in the app each release, and remove any that are no longer used.

## 140: What are the trade-offs between OPFS and the File System Access API for app data?

OPFS is private to the site, fast and needs no user picker, but the user cannot see or edit the files directly. The File System Access API works on files the user can see and move, and is good for document editors. It needs a picker or a stored handle and is Chromium-only for the picker methods. Use OPFS for app state and caches, and the picker API when the user owns the file.

## 141: How do you tell the user when a permission is blocked at the system level?

Browsers show the blocked state in the address bar, but the page cannot read the system setting directly. When a call fails with a permission error and the state is `denied`, show steps for the browser's site settings and for the operating system's privacy settings. Keep the steps short and match them to the device.

## 142: Scenario: design an offline-capable note editor that saves to a local file

Use OPFS for the working copy so edits survive a reload. Offer a "Save to file" action that uses `showSaveFilePicker` on Chromium, and a download fallback elsewhere. Store the handle in IndexedDB and reconnect it on the next visit with `requestPermission()`. Autosave to OPFS on a debounce, and warn the user if they close the tab with unsaved changes to the linked file.

## 143: Scenario: a delivery app needs location while the courier's screen is off

Browsers stop running the page in the background on many mobile systems, so `watchPosition` callbacks stop too. Web APIs are not enough for this case. Use a native app with background location permission, or a platform service that handles background tracking. Explain the trade-off with the product team, including battery and privacy.

## 144: Scenario: users report that the save picker does not open

Check that the call happens directly in the click handler, with no `await` for another network request first. Any `await` before the picker can cause the user activation to expire. Check `navigator.userActivation.isActive` in the handler to see the state. Also confirm the feature is supported in the user's browser, because Firefox and Safari do not have the picker.

## 145: Scenario: copy works in Chrome but fails for some Safari users

Check the write happens inside the click handler, not after a fetch or a timer. Look for a missing secure context, such as a page served over HTTP or an iframe without the right policy. Log the error name and the browser version. If the write is async, use the `ClipboardItem` Promise pattern. Add a visible fallback message so the user can copy by hand.

## 146: Scenario: location is wrong on a desktop computer

Desktop devices often have no GPS, so the browser uses Wi-Fi networks or the IP address. The result can be several kilometers off, and the `accuracy` value shows this. Show the accuracy to the user, and let them enter the address manually. Do not treat the first reading as final, and wait for a more accurate one when the feature needs it.

## 147: Scenario: a 4 GB video must upload with progress and resume

Use `file.slice()` to split the file into chunks, such as 8 MB each. Upload each chunk with its index and an upload ID, and store which chunks the server has confirmed. On a failed chunk, retry with backoff. On a restart, ask the server which chunks it has, then send only the missing ones. Show progress from the number of confirmed bytes.

## 148: How do you write a feature detection helper for device APIs?

Put the checks in one module, and return a plain object with booleans. Check `isSecureContext`, `navigator.clipboard`, `navigator.geolocation`, `showOpenFilePicker`, `navigator.share`, `navigator.wakeLock` and `navigator.storage`. Use this object to show or hide features in the UI, and to pick the fallback path.

```javascript
export const capabilities = {
  secure: window.isSecureContext,
  clipboard: Boolean(navigator.clipboard?.writeText),
  geolocation: "geolocation" in navigator,
  filePicker: typeof window.showOpenFilePicker === "function",
  share: typeof navigator.share === "function",
  wakeLock: "wakeLock" in navigator,
  opfs: typeof navigator.storage?.getDirectory === "function",
};
```

## 149: What does persistent storage protect against, and what does it not?

Persistent storage protects OPFS and IndexedDB data from automatic eviction when disk space runs low. It does not stop a user from clearing site data by hand, and it does not sync data between devices. It also does not guarantee a backup. Keep an export option for important user data.

## 150: How would you test permission-dependent flows end to end?

Test each state: `granted`, `prompt` and `denied`. Use the browser context to grant or deny permissions, and mock the geolocation or clipboard data. Check that the UI shows the right message in each state, and that the fallback works. Run the same suite in each browser you support, and keep a short manual checklist for the features that automation cannot reach, such as the native pickers.
