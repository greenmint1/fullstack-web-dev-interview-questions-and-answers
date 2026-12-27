# Web Push Notifications Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions on web push notifications: 50 easy, 50 moderate and 50 advanced. The answers cover the Push API, the Notifications API, service workers, VAPID and payload encryption, as they work in current Chrome, Edge, Firefox and Safari. Server code is written for Node.js with the `web-push` library, and Apple's Declarative Web Push is covered at a high level.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is web push?](#1-what-is-web-push)
- [2: What is the difference between the Push API and the Notifications API?](#2-what-is-the-difference-between-the-push-api-and-the-notifications-api)
- [3: Why do web push notifications need a service worker?](#3-why-do-web-push-notifications-need-a-service-worker)
- [4: Which protocol must the site use for push notifications?](#4-which-protocol-must-the-site-use-for-push-notifications)
- [5: What are the three main parts of a web push system?](#5-what-are-the-three-main-parts-of-a-web-push-system)
- [6: What is a push service?](#6-what-is-a-push-service)
- [7: What is a service worker?](#7-what-is-a-service-worker)
- [8: How do you register a service worker?](#8-how-do-you-register-a-service-worker)
- [9: What does the scope of a service worker mean?](#9-what-does-the-scope-of-a-service-worker-mean)
- [10: How do you check whether the browser supports web push?](#10-how-do-you-check-whether-the-browser-supports-web-push)
- [11: What does Notification.permission return?](#11-what-does-notificationpermission-return)
- [12: How do you ask the user for notification permission?](#12-how-do-you-ask-the-user-for-notification-permission)
- [13: Why should you not ask for notification permission as soon as the page loads?](#13-why-should-you-not-ask-for-notification-permission-as-soon-as-the-page-loads)
- [14: What does PushManager.subscribe() do?](#14-what-does-pushmanagersubscribe-do)
- [15: How do you get access to PushManager?](#15-how-do-you-get-access-to-pushmanager)
- [16: What does the userVisibleOnly option mean in subscribe()?](#16-what-does-the-uservisibleonly-option-mean-in-subscribe)
- [17: What is applicationServerKey?](#17-what-is-applicationserverkey)
- [18: What fields does a PushSubscription object have?](#18-what-fields-does-a-pushsubscription-object-have)
- [19: What is the endpoint of a push subscription?](#19-what-is-the-endpoint-of-a-push-subscription)
- [20: How do you turn a PushSubscription into JSON?](#20-how-do-you-turn-a-pushsubscription-into-json)
- [21: How do you check if a user already has a push subscription?](#21-how-do-you-check-if-a-user-already-has-a-push-subscription)
- [22: How do you cancel a push subscription?](#22-how-do-you-cancel-a-push-subscription)
- [23: What does the push event do in a service worker?](#23-what-does-the-push-event-do-in-a-service-worker)
- [24: How do you read the payload of a push message?](#24-how-do-you-read-the-payload-of-a-push-message)
- [25: What is event.waitUntil() used for in a push event handler?](#25-what-is-eventwaituntil-used-for-in-a-push-event-handler)
- [26: How do you show a notification from a service worker?](#26-how-do-you-show-a-notification-from-a-service-worker)
- [27: What does the tag option do in a notification?](#27-what-does-the-tag-option-do-in-a-notification)
- [28: What is the data option in showNotification()?](#28-what-is-the-data-option-in-shownotification)
- [29: How do you handle a click on a notification?](#29-how-do-you-handle-a-click-on-a-notification)
- [30: How do you open or focus a window from a notification click?](#30-how-do-you-open-or-focus-a-window-from-a-notification-click)
- [31: What does the body option of a notification do?](#31-what-does-the-body-option-of-a-notification-do)
- [32: What is the icon option, and what is the badge option?](#32-what-is-the-icon-option-and-what-is-the-badge-option)
- [33: What does the silent option do?](#33-what-does-the-silent-option-do)
- [34: What does requireInteraction do?](#34-what-does-requireinteraction-do)
- [35: What is the vibrate option?](#35-what-is-the-vibrate-option)
- [36: What are notification actions?](#36-what-are-notification-actions)
- [37: How do you get a list of open notifications in a service worker?](#37-how-do-you-get-a-list-of-open-notifications-in-a-service-worker)
- [38: How do you close a notification from code?](#38-how-do-you-close-a-notification-from-code)
- [39: What is Notification.maxActions?](#39-what-is-notificationmaxactions)
- [40: What is a push message payload?](#40-what-is-a-push-message-payload)
- [41: What is the maximum size of a push payload?](#41-what-is-the-maximum-size-of-a-push-payload)
- [42: Do you have to encrypt push message payloads?](#42-do-you-have-to-encrypt-push-message-payloads)
- [43: What happens to a push message if the device is offline?](#43-what-happens-to-a-push-message-if-the-device-is-offline)
- [44: What is the pushsubscriptionchange event?](#44-what-is-the-pushsubscriptionchange-event)
- [45: Can a push subscription expire on its own?](#45-can-a-push-subscription-expire-on-its-own)
- [46: How does a web page know that a notification was shown?](#46-how-does-a-web-page-know-that-a-notification-was-shown)
- [47: What is the difference between a web push notification and a local notification?](#47-what-is-the-difference-between-a-web-push-notification-and-a-local-notification)
- [48: What does the navigator.setAppBadge() method do?](#48-what-does-the-navigatorsetappbadge-method-do)
- [49: Why does Chrome sometimes show "This site has been updated in the background"?](#49-why-does-chrome-sometimes-show-this-site-has-been-updated-in-the-background)
- [50: What is the main difference between a notification and a push message?](#50-what-is-the-main-difference-between-a-notification-and-a-push-message)

### Moderate Questions (51-100)

- [51: What are VAPID keys?](#51-what-are-vapid-keys)
- [52: How do you generate VAPID keys with the web-push library?](#52-how-do-you-generate-vapid-keys-with-the-web-push-library)
- [53: Can you generate VAPID keys without a library?](#53-can-you-generate-vapid-keys-without-a-library)
- [54: What does webpush.setVapidDetails() do?](#54-what-does-webpushsetvapiddetails-do)
- [55: How do you send a push message with the web-push library?](#55-how-do-you-send-a-push-message-with-the-web-push-library)
- [56: What does the TTL option mean?](#56-what-does-the-ttl-option-mean)
- [57: What does the Urgency header do?](#57-what-does-the-urgency-header-do)
- [58: What does the Topic header do?](#58-what-does-the-topic-header-do)
- [59: What status codes does the push service return when a send fails?](#59-what-status-codes-does-the-push-service-return-when-a-send-fails)
- [60: How do you handle an expired subscription when sending?](#60-how-do-you-handle-an-expired-subscription-when-sending)
- [61: How do you store push subscriptions on the server?](#61-how-do-you-store-push-subscriptions-on-the-server)
- [62: Why should one user be able to have several push subscriptions?](#62-why-should-one-user-be-able-to-have-several-push-subscriptions)
- [63: How do you send one notification to many subscriptions?](#63-how-do-you-send-one-notification-to-many-subscriptions)
- [64: How does an Express route receive a new subscription?](#64-how-does-an-express-route-receive-a-new-subscription)
- [65: How do you convert the VAPID public key for the browser?](#65-how-do-you-convert-the-vapid-public-key-for-the-browser)
- [66: What does the client-side subscribe flow look like from start to finish?](#66-what-does-the-client-side-subscribe-flow-look-like-from-start-to-finish)
- [67: What happens if you call subscribe() with a different VAPID key than before?](#67-what-happens-if-you-call-subscribe-with-a-different-vapid-key-than-before)
- [68: Why should a web app ask for permission with a custom prompt first?](#68-why-should-a-web-app-ask-for-permission-with-a-custom-prompt-first)
- [69: What should a permission UX include?](#69-what-should-a-permission-ux-include)
- [70: How do you read the current permission state without showing a prompt?](#70-how-do-you-read-the-current-permission-state-without-showing-a-prompt)
- [71: Why does iOS web push only work for installed web apps?](#71-why-does-ios-web-push-only-work-for-installed-web-apps)
- [72: How do you detect that a page is running as an installed web app?](#72-how-do-you-detect-that-a-page-is-running-as-an-installed-web-app)
- [73: Does Safari require a user gesture to request notification permission?](#73-does-safari-require-a-user-gesture-to-request-notification-permission)
- [74: How does Chrome on Android differ from desktop Chrome for web push?](#74-how-does-chrome-on-android-differ-from-desktop-chrome-for-web-push)
- [75: What is the purpose of the "tag" option when a user has many notifications?](#75-what-is-the-purpose-of-the-tag-option-when-a-user-has-many-notifications)
- [76: How do you implement quiet hours for push notifications?](#76-how-do-you-implement-quiet-hours-for-push-notifications)
- [77: How do you avoid sending the same notification twice?](#77-how-do-you-avoid-sending-the-same-notification-twice)
- [78: How do you update the app badge from a push message?](#78-how-do-you-update-the-app-badge-from-a-push-message)
- [79: How do you test a push notification without a real server?](#79-how-do-you-test-a-push-notification-without-a-real-server)
- [80: Why do push messages sometimes not appear while the browser is running?](#80-why-do-push-messages-sometimes-not-appear-while-the-browser-is-running)
- [81: How do you handle a push message that arrives while the user is already on the page?](#81-how-do-you-handle-a-push-message-that-arrives-while-the-user-is-already-on-the-page)
- [82: How do you update the page when a service worker sends it a message?](#82-how-do-you-update-the-page-when-a-service-worker-sends-it-a-message)
- [83: Should the push payload contain private information?](#83-should-the-push-payload-contain-private-information)
- [84: What is the Background Sync API used for alongside push?](#84-what-is-the-background-sync-api-used-for-alongside-push)
- [85: How do you show a notification when a push arrives and the data needs a network fetch?](#85-how-do-you-show-a-notification-when-a-push-arrives-and-the-data-needs-a-network-fetch)
- [86: What is a silent push, and why is it not allowed on the web?](#86-what-is-a-silent-push-and-why-is-it-not-allowed-on-the-web)
- [87: How should an app handle a 429 response from the push service?](#87-how-should-an-app-handle-a-429-response-from-the-push-service)
- [88: How do you send a batch of messages without overloading the push service?](#88-how-do-you-send-a-batch-of-messages-without-overloading-the-push-service)
- [89: What happens to push subscriptions when a user clears browser data?](#89-what-happens-to-push-subscriptions-when-a-user-clears-browser-data)
- [90: How do you let users unsubscribe from one device only?](#90-how-do-you-let-users-unsubscribe-from-one-device-only)
- [91: How should the app handle logout?](#91-how-should-the-app-handle-logout)
- [92: How do you show the right notification for different languages?](#92-how-do-you-show-the-right-notification-for-different-languages)
- [93: What is the Notification Triggers API?](#93-what-is-the-notification-triggers-api)
- [94: How do you handle notifications on a site that uses service worker updates?](#94-how-do-you-handle-notifications-on-a-site-that-uses-service-worker-updates)
- [95: Why does a service worker need to stay small?](#95-why-does-a-service-worker-need-to-stay-small)
- [96: How do you use the notification data object to route a click to the right page?](#96-how-do-you-use-the-notification-data-object-to-route-a-click-to-the-right-page)
- [97: How do you add a "Reply" action that works without opening the app?](#97-how-do-you-add-a-reply-action-that-works-without-opening-the-app)
- [98: How can you see whether a push subscription is still valid from the server side?](#98-how-can-you-see-whether-a-push-subscription-is-still-valid-from-the-server-side)
- [99: Which parts of a push integration should you log?](#99-which-parts-of-a-push-integration-should-you-log)
- [100: What is a common mistake when moving push from a test to production?](#100-what-is-a-common-mistake-when-moving-push-from-a-test-to-production)

### Advanced Questions (101-150)

- [101: How does the browser's push subscription keep the message private from the push service?](#101-how-does-the-browsers-push-subscription-keep-the-message-private-from-the-push-service)
- [102: Which standards define web push payload encryption?](#102-which-standards-define-web-push-payload-encryption)
- [103: Walk through the key agreement in RFC 8291.](#103-walk-through-the-key-agreement-in-rfc-8291)
- [104: What goes in the aes128gcm record header?](#104-what-goes-in-the-aes128gcm-record-header)
- [105: Why is a padding delimiter added to the plaintext?](#105-why-is-a-padding-delimiter-added-to-the-plaintext)
- [106: Does the web-push library encrypt the payload for you?](#106-does-the-web-push-library-encrypt-the-payload-for-you)
- [107: What is the VAPID authorization header?](#107-what-is-the-vapid-authorization-header)
- [108: What claims does the VAPID JWT contain?](#108-what-claims-does-the-vapid-jwt-contain)
- [109: Which signature algorithm does the VAPID JWT use?](#109-which-signature-algorithm-does-the-vapid-jwt-use)
- [110: How would you build a VAPID JWT by hand in Node.js?](#110-how-would-you-build-a-vapid-jwt-by-hand-in-nodejs)
- [111: What is the difference between the VAPID private key and the application server key?](#111-what-is-the-difference-between-the-vapid-private-key-and-the-application-server-key)
- [112: What does a 403 response from a push service usually mean?](#112-what-does-a-403-response-from-a-push-service-usually-mean)
- [113: What is the purpose of the TTL header from the server's point of view?](#113-what-is-the-purpose-of-the-ttl-header-from-the-servers-point-of-view)
- [114: How does Urgency change the delivery behavior?](#114-how-does-urgency-change-the-delivery-behavior)
- [115: How do topics interact with TTL and offline devices?](#115-how-do-topics-interact-with-ttl-and-offline-devices)
- [116: Are web push messages guaranteed to be delivered?](#116-are-web-push-messages-guaranteed-to-be-delivered)
- [117: How should the server treat a 201 response from the push service?](#117-how-should-the-server-treat-a-201-response-from-the-push-service)
- [118: How do you handle retries safely for push messages?](#118-how-do-you-handle-retries-safely-for-push-messages)
- [119: What are the security risks of the push endpoint URL?](#119-what-are-the-security-risks-of-the-push-endpoint-url)
- [120: How should you protect the route that saves subscriptions?](#120-how-should-you-protect-the-route-that-saves-subscriptions)
- [121: Why should the server validate the endpoint host?](#121-why-should-the-server-validate-the-endpoint-host)
- [122: How does the service worker stay alive while it handles a push event?](#122-how-does-the-service-worker-stay-alive-while-it-handles-a-push-event)
- [123: Why can a push event handler be slow to show a notification?](#123-why-can-a-push-event-handler-be-slow-to-show-a-notification)
- [124: How do you coordinate notifications across multiple open tabs?](#124-how-do-you-coordinate-notifications-across-multiple-open-tabs)
- [125: How does a service worker update affect push subscriptions?](#125-how-does-a-service-worker-update-affect-push-subscriptions)
- [126: What is Declarative Web Push?](#126-what-is-declarative-web-push)
- [127: Why would a team choose Declarative Web Push over a normal service worker?](#127-why-would-a-team-choose-declarative-web-push-over-a-normal-service-worker)
- [128: How did Safari web push work before the standard protocol?](#128-how-did-safari-web-push-work-before-the-standard-protocol)
- [129: What is the legacy GCM sender ID and why should you avoid it?](#129-what-is-the-legacy-gcm-sender-id-and-why-should-you-avoid-it)
- [130: How do you choose between raw Web Push and Firebase Cloud Messaging for a web app?](#130-how-do-you-choose-between-raw-web-push-and-firebase-cloud-messaging-for-a-web-app)
- [131: How do you test push delivery under load?](#131-how-do-you-test-push-delivery-under-load)
- [132: What does a scalable web push system look like?](#132-what-does-a-scalable-web-push-system-look-like)
- [133: How do you prevent duplicate sends across several server instances?](#133-how-do-you-prevent-duplicate-sends-across-several-server-instances)
- [134: What happens when a push service throttles one of your senders?](#134-what-happens-when-a-push-service-throttles-one-of-your-senders)
- [135: How do you measure the success of a notification campaign without delivery receipts?](#135-how-do-you-measure-the-success-of-a-notification-campaign-without-delivery-receipts)
- [136: What privacy rules apply to web push?](#136-what-privacy-rules-apply-to-web-push)
- [137: How does the Permissions Policy affect notifications in iframes?](#137-how-does-the-permissions-policy-affect-notifications-in-iframes)
- [138: Why should you not rely on Notification.requestPermission callback syntax?](#138-why-should-you-not-rely-on-notificationrequestpermission-callback-syntax)
- [139: What is the best way to handle a 410 Gone response when many subscriptions fail at once?](#139-what-is-the-best-way-to-handle-a-410-gone-response-when-many-subscriptions-fail-at-once)
- [140: How do you run an end-to-end test for a push flow?](#140-how-do-you-run-an-end-to-end-test-for-a-push-flow)
- [141: How should you design the server API for push?](#141-how-should-you-design-the-server-api-for-push)
- [142: Why should the payload format be versioned?](#142-why-should-the-payload-format-be-versioned)
- [143: How do you safely roll out a new VAPID key pair?](#143-how-do-you-safely-roll-out-a-new-vapid-key-pair)
- [144: What is the difference between a push subscription and a user's notification preference?](#144-what-is-the-difference-between-a-push-subscription-and-a-users-notification-preference)
- [145: How do you handle a user who revokes permission in the browser while your app is running?](#145-how-do-you-handle-a-user-who-revokes-permission-in-the-browser-while-your-app-is-running)
- [146: How does the Badging API differ from a notification count?](#146-how-does-the-badging-api-differ-from-a-notification-count)
- [147: What should a production checklist for web push include?](#147-what-should-a-production-checklist-for-web-push-include)
- [148: How do you debug a push message that never reaches the service worker?](#148-how-do-you-debug-a-push-message-that-never-reaches-the-service-worker)
- [149: What is the role of the push service in a multi-browser environment?](#149-what-is-the-role-of-the-push-service-in-a-multi-browser-environment)
- [150: What design trade-offs matter most in a web push system?](#150-what-design-trade-offs-matter-most-in-a-web-push-system)

---

# Easy Questions (1-50)

## 1: What is web push?

Web push is a way for a server to send a message to a user's browser, even when the site is not open. The browser shows the message as a system notification. It is built from several browser APIs: the Push API, the Notifications API and service workers. The server sends the message to a push service run by the browser vendor, and that service delivers it to the device.

## 2: What is the difference between the Push API and the Notifications API?

The Push API receives messages from a server, even when the page is closed. The Notifications API shows the notification on screen and manages the permission. The two work together. A service worker gets the push event from the Push API, then calls `registration.showNotification()` from the Notifications API to display it.

## 3: Why do web push notifications need a service worker?

A push message can arrive when no tab is open, so the browser needs a script that can run in the background. A service worker is that script. The browser starts it when a push message arrives, the `push` event fires, and the worker can show a notification before it goes back to sleep.

## 4: Which protocol must the site use for push notifications?

The site must be served over HTTPS. Service workers and the Push API only work in a secure context. The exception is `localhost`, which browsers treat as secure during development.

## 5: What are the three main parts of a web push system?

There are three parts. The first is the client, which is the web app running in the browser. It registers a service worker and creates a subscription. The second is the application server, which stores subscriptions and sends messages. The third is the push service, run by the browser vendor, which receives messages from the application server and delivers them to the browser.

## 6: What is a push service?

A push service is a server run by the browser vendor that holds messages for a browser and delivers them when the device is online. Chrome and Edge use Firebase Cloud Messaging. Firefox uses Mozilla's autopush service. Safari uses Apple's push service. The application server never talks to the device directly.

## 7: What is a service worker?

A service worker is a JavaScript file that runs in the background, separate from the web page. It can handle network requests, cache files, receive push messages and show notifications. It has no access to the DOM, and it stops running when it is idle.

## 8: How do you register a service worker?

Call `navigator.serviceWorker.register()` from the page. The browser downloads the file and installs it.

```js
if ("serviceWorker" in navigator) {
  const registration = await navigator.serviceWorker.register("/sw.js");
  console.log("Scope:", registration.scope);
}
```

## 9: What does the scope of a service worker mean?

The scope is the set of URLs a service worker controls. By default, the scope is the folder where the script file lives. A worker at `/sw.js` controls the whole site. A worker at `/app/sw.js` only controls pages under `/app/`.

## 10: How do you check whether the browser supports web push?

Check for the service worker, the Push API and the Notifications API. Each one is available as a property on the global object.

```js
const pushSupported =
  "serviceWorker" in navigator &&
  "PushManager" in window &&
  "Notification" in window;
```

## 11: What does Notification.permission return?

It returns a string with one of three values. `'default'` means the user has not made a choice yet. `'granted'` means the user allowed notifications. `'denied'` means the user blocked them. Once a user denies permission, the site cannot ask again from code. The user has to change it in the browser settings.

## 12: How do you ask the user for notification permission?

Call `Notification.requestPermission()`. It returns a promise that resolves to `'granted'`, `'denied'` or `'default'`. Browsers show the prompt only when the call happens in response to a user action, such as a click.

```js
button.addEventListener("click", async () => {
  const permission = await Notification.requestPermission();
  console.log("Permission:", permission);
});
```

## 13: Why should you not ask for notification permission as soon as the page loads?

Users often deny a permission prompt that appears with no context. Browsers may also ignore a prompt that is not triggered by a user action. A better approach is to explain the value first, with a button or a banner, and then ask. This is often called a soft prompt.

## 14: What does PushManager.subscribe() do?

It creates a push subscription for the current browser and service worker. The browser contacts its push service and returns a `PushSubscription` object. The application server saves that object and uses it later to send messages.

## 15: How do you get access to PushManager?

Call `registration.pushManager` on the service worker registration. Do not use `window.PushManager` to subscribe. The `PushManager` class exists on the window for feature checks, but the subscribe calls belong on the registration's `pushManager`.

```js
const registration = await navigator.serviceWorker.ready;
const subscription = await registration.pushManager.getSubscription();
```

## 16: What does the userVisibleOnly option mean in subscribe()?

It tells the browser that every push message will show a visible notification. Chrome requires this option to be `true`, and silent background pushes are not allowed for web push, so you should always set it to `true`.

```js
const subscription = await registration.pushManager.subscribe({
  userVisibleOnly: true,
});
```

## 17: What is applicationServerKey?

It is the VAPID public key of your server. The browser uses it to tie the subscription to your server, so only your server can send messages to it. It is passed to `subscribe()` as a `Uint8Array` or as a base64url string.

```js
const subscription = await registration.pushManager.subscribe({
  userVisibleOnly: true,
  applicationServerKey: urlBase64ToUint8Array(VAPID_PUBLIC_KEY),
});
```

## 18: What fields does a PushSubscription object have?

The main fields are `endpoint`, `expirationTime` and `options`. The `endpoint` is a URL on the push service that is unique to this browser and subscription. The `expirationTime` is a timestamp or `null`. The `getKey()` method returns the encryption keys, named `p256dh` and `auth`.

## 19: What is the endpoint of a push subscription?

The endpoint is the URL that your server sends a push message to. It identifies one browser and one subscription. Treat it as a secret, because anyone who has the endpoint can send a message to that device. Use the endpoint as a unique key when you save subscriptions.

## 20: How do you turn a PushSubscription into JSON?

Call `toJSON()`. It returns an object with `endpoint`, `expirationTime` and `keys`, where `keys` contains `p256dh` and `auth`. This is the format you send to your server, because `JSON.stringify()` on the object itself does not include the keys.

```js
const json = subscription.toJSON();
await fetch("/api/push/subscriptions", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify(json),
});
```

## 21: How do you check if a user already has a push subscription?

Call `registration.pushManager.getSubscription()`. It resolves to the existing `PushSubscription`, or to `null` if there is none.

## 22: How do you cancel a push subscription?

Call `unsubscribe()` on the subscription object. It returns a promise that resolves to `true` if the subscription was removed. You should also remove the subscription from your server.

```js
const subscription = await registration.pushManager.getSubscription();
if (subscription) {
  await subscription.unsubscribe();
}
```

## 23: What does the push event do in a service worker?

The `push` event fires in the service worker when a push message arrives. Its `event.data` property holds the payload. Use it to show a notification, update a cache or fetch fresh data.

```js
self.addEventListener("push", (event) => {
  const data = event.data ? event.data.json() : {};
  event.waitUntil(
    self.registration.showNotification(data.title ?? "New update", {
      body: data.body,
    }),
  );
});
```

## 24: How do you read the payload of a push message?

The `PushMessageData` object has several methods. Use `json()` for JSON, `text()` for plain text, `arrayBuffer()` for binary data and `blob()` for a blob. You can call only one of them, and you can call it only once.

## 25: What is event.waitUntil() used for in a push event handler?

It tells the browser that the work is not finished yet, so the service worker must stay alive until the promise settles. Without it, the worker can stop before `showNotification()` completes. Chrome also expects a notification every time a push event fires, so always wrap the async work in `waitUntil()`.

## 26: How do you show a notification from a service worker?

Call `self.registration.showNotification(title, options)`. Use this method instead of `new Notification()`. Only the service worker method works when the page is closed.

```js
await self.registration.showNotification("Order shipped", {
  body: "Your order is on the way.",
  icon: "/icons/icon-192.png",
  badge: "/icons/badge-72.png",
  tag: "order-42",
  data: { url: "/orders/42" },
});
```

## 27: What does the tag option do in a notification?

A notification with the same `tag` replaces the existing one with that tag. Use it to avoid a stack of duplicate messages, such as several updates about the same chat thread. Set `renotify: true` if you want the device to alert again when a replacement arrives.

## 28: What is the data option in showNotification()?

The `data` option stores any structured data with the notification, such as a URL to open. You can read it later in the `notificationclick` event through `event.notification.data`. The data is not shown to the user.

## 29: How do you handle a click on a notification?

Listen for the `notificationclick` event in the service worker. Close the notification and open a page or focus an existing tab.

```js
self.addEventListener("notificationclick", (event) => {
  event.notification.close();
  const url = event.notification.data?.url ?? "/";
  event.waitUntil(clients.openWindow(url));
});
```

## 30: How do you open or focus a window from a notification click?

Use `clients.matchAll()` to find open windows of your app. If one matches, call `focus()` on it. If none matches, call `clients.openWindow()`. This avoids opening the same page many times.

```js
event.waitUntil(
  (async () => {
    const windows = await clients.matchAll({
      type: "window",
      includeUncontrolled: true,
    });
    for (const client of windows) {
      if (new URL(client.url).pathname === url) {
        return client.focus();
      }
    }
    return clients.openWindow(url);
  })(),
);
```

## 31: What does the body option of a notification do?

It is the main text line under the notification title. Keep it short. Most platforms cut long text, and the user may only see the first line or two.

## 32: What is the icon option, and what is the badge option?

The `icon` option is the large image shown with the notification, usually the app logo. The `badge` option is a small monochrome image used in the status bar or the notification tray on some platforms. Android uses the badge as the small icon in the status bar.

## 33: What does the silent option do?

Setting `silent: true` asks the device not to play a sound or vibrate for the notification. The notification still appears on screen. Use it for low-priority updates.

## 34: What does requireInteraction do?

When it is `true`, the notification stays on screen until the user closes it or clicks it. Some platforms ignore this option, so do not depend on it for important alerts.

## 35: What is the vibrate option?

It is a pattern, given as an array of milliseconds, that tells the device to vibrate. It is mostly used on Android. Desktop browsers and some other platforms may ignore it.

```js
await self.registration.showNotification("Alarm", {
  body: "Time to stretch.",
  vibrate: [200, 100, 200],
});
```

## 36: What are notification actions?

Actions are buttons shown in the notification, such as "Reply" or "Mark as read". Each action has an `action` name and a `title`. You can read the clicked action in `notificationclick` through `event.action`. The number of actions a platform shows is limited, so check `Notification.maxActions` first.

```js
await self.registration.showNotification("New message", {
  body: "Ana: Are you free later?",
  actions: [
    { action: "reply", title: "Reply" },
    { action: "mark-read", title: "Mark as read" },
  ],
});
```

## 37: How do you get a list of open notifications in a service worker?

Call `self.registration.getNotifications()`. It returns a promise that resolves to an array of the notifications from this service worker that are still visible. You can filter them by `tag` to close old ones.

## 38: How do you close a notification from code?

Call `notification.close()` on the `Notification` object. In a service worker, get the list with `registration.getNotifications()`, then close each one that you do not need.

## 39: What is Notification.maxActions?

It is a static number that tells you how many actions the current browser can show. You can read it with `Notification.maxActions`. Check it before adding actions, because the browser may drop the extra ones. Some browsers report `0`, which means they do not show actions at all.

## 40: What is a push message payload?

The payload is the data sent with a push message. It is usually a small JSON object with a title, a body and a URL. Browsers limit the size, so keep the payload small. For larger data, send a short message and let the app fetch the rest.

## 41: What is the maximum size of a push payload?

A payload can be up to about 4 KB, or 4096 bytes. That limit includes the encryption overhead, so the real limit for your text is a bit smaller. Leave room to spare in your code. If you send more, the push service rejects the request with a 413 status.

## 42: Do you have to encrypt push message payloads?

Yes. Every payload must be encrypted with the subscription keys before it leaves your server. The push service cannot read it. Libraries such as `web-push` do the encryption for you. You can also send an empty payload with no body, but then the service worker has no data to show.

## 43: What happens to a push message if the device is offline?

The push service stores the message for a time and delivers it when the device comes back online. How long it stores the message depends on the TTL value you send. If the time runs out, the message is dropped.

## 44: What is the pushsubscriptionchange event?

It fires in the service worker when the browser changes or expires a subscription. The app should subscribe again and send the new subscription to the server. Without this, messages stop arriving without any error on the page.

```js
// The VAPID public key bytes, stored in the service worker code or a cache.
const VAPID_PUBLIC_KEY_BYTES = new Uint8Array([/* 65 bytes */]);

self.addEventListener("pushsubscriptionchange", (event) => {
  event.waitUntil(
    (async () => {
      const subscription = await self.registration.pushManager.subscribe({
        userVisibleOnly: true,
        applicationServerKey: VAPID_PUBLIC_KEY_BYTES,
      });
      await fetch("/api/push/subscriptions", {
        method: "POST",
        headers: { "Content-Type": "application/json" },
        body: JSON.stringify(subscription.toJSON()),
      });
    })(),
  );
});
```

## 45: Can a push subscription expire on its own?

Yes. Some subscriptions have an `expirationTime`, and the browser can also remove a subscription when the user clears site data or resets the browser. Your server should handle a missing subscription gracefully and remove it from the list.

## 46: How does a web page know that a notification was shown?

The page does not get a delivery receipt from the push service. The Push API has no delivery report, and the Notifications API does not tell the server that the user saw the message. You can track clicks by sending a request from the `notificationclick` handler, but only for users who clicked.

## 47: What is the difference between a web push notification and a local notification?

A local notification is created by code that already runs in the browser, such as a timer on the page. It needs the page or service worker to be running. A web push notification comes from a server through the push service and can arrive when no page is open.

## 48: What does the navigator.setAppBadge() method do?

It sets a number on the app icon, such as an unread count. It is part of the Badging API. Call `navigator.clearAppBadge()` to remove it. Browsers support the badge mainly for installed web apps, not for regular tabs.

```js
await navigator.setAppBadge(3);
await navigator.clearAppBadge();
```

## 49: Why does Chrome sometimes show "This site has been updated in the background"?

Chrome requires each push event to show a notification. If the service worker does not call `showNotification()` inside `event.waitUntil()`, Chrome shows a generic notification in its place. Fix the code so the push handler always shows a real notification.

## 50: What is the main difference between a notification and a push message?

A push message is the transport. It carries data from a server to the browser through the push service. A notification is what the user sees. The service worker turns a push message into a notification with `showNotification()`.

# Moderate Questions (51-100)

## 51: What are VAPID keys?

VAPID stands for Voluntary Application Server Identification (RFC 8292). A VAPID key pair is an elliptic curve key pair on the P-256 curve. The public key is shared with the browser when subscribing, and the private key stays on your server. The push service uses the public key to check that messages come from the server that created the subscription.

## 52: How do you generate VAPID keys with the web-push library?

Run `generateVAPIDKeys()` once, then store the two keys as secrets. Do not generate new keys on every start, because existing subscriptions would stop working.

```js
import webpush from "web-push";

const { publicKey, privateKey } = webpush.generateVAPIDKeys();
console.log({ publicKey, privateKey });
```

## 53: Can you generate VAPID keys without a library?

Yes. Any tool that can create a P-256 key pair and encode it as base64url will work. The web-push command line tool can also do it with `npx web-push generate-vapid-keys`. Whatever tool you use, keep the private key out of the client code and the repository.

## 54: What does webpush.setVapidDetails() do?

It sets the subject and the VAPID keys that the library uses when it sends messages. The subject is a contact URL, either `mailto:` or `https:`, that the push service can use to reach you if your messages cause problems.

```js
webpush.setVapidDetails(
  "mailto:ops@example.com",
  process.env.VAPID_PUBLIC_KEY,
  process.env.VAPID_PRIVATE_KEY,
);
```

## 55: How do you send a push message with the web-push library?

Call `webpush.sendNotification()` with the subscription object, a payload string and optional settings. The library encrypts the payload, signs the request with VAPID and sends it to the endpoint. The payload must be a string or a buffer, so use `JSON.stringify()` for objects.

```js
import webpush from "web-push";

const subscription = await db.getSubscription(userId);

await webpush.sendNotification(
  subscription,
  JSON.stringify({ title: "New reply", body: "Ana replied to you." }),
  { TTL: 60 * 60 },
);
```

## 56: What does the TTL option mean?

TTL stands for time to live, in seconds. It tells the push service how long to keep the message if the device is offline. If the device does not come online in time, the message is dropped. A TTL of `0` means the push service delivers it only if the device is online right now.

## 57: What does the Urgency header do?

The `urgency` option sets the priority of a message: `very-low`, `low`, `normal` or `high`. Higher priority messages can wake a device that is in a power-saving state. Use `high` only for messages that users need right away, such as a security alert. Use `low` or `very-low` for background updates.

```js
await webpush.sendNotification(subscription, payload, {
  TTL: 3600,
  urgency: "high",
});
```

## 58: What does the Topic header do?

A topic is a short name, up to 32 URL-safe characters, that replaces any pending message with the same topic. If the device is offline and the server sends three messages with the same topic, the device receives only the latest one. Use topics for things like "unread count" updates.

```js
await webpush.sendNotification(subscription, payload, {
  TTL: 3600,
  topic: "inbox-count",
});
```

## 59: What status codes does the push service return when a send fails?

A `201` status means the push service accepted the message. A `404` or `410` status means the subscription is gone, and you should delete it on your side. A `413` status means the payload is too large. A `429` status means you are sending too fast. A `5xx` status means a temporary server problem, so you can retry later.

## 60: How do you handle an expired subscription when sending?

The library throws an error with a `statusCode` property. When the code is `404` or `410`, delete the subscription from your database. Keep other errors for logs and retries.

```js
try {
  await webpush.sendNotification(subscription, payload);
} catch (err) {
  if (err.statusCode === 404 || err.statusCode === 410) {
    await db.deleteSubscriptionByEndpoint(subscription.endpoint);
    return;
  }
  console.error("Push failed", err.statusCode, err.body);
  throw err;
}
```

## 61: How do you store push subscriptions on the server?

Save each subscription as a row or document with the endpoint, the two keys, the user ID and timestamps. Use the endpoint as a unique index, because the same browser can send the same subscription more than once. Upsert on the endpoint so a repeated subscribe does not create duplicates.

## 62: Why should one user be able to have several push subscriptions?

One user can use several browsers or devices. Each one has its own subscription and endpoint. When you send a notification, send it to every subscription the user has, and remove the ones that fail with `404` or `410`.

## 63: How do you send one notification to many subscriptions?

Run the sends in parallel with a limit, and use `Promise.allSettled()` so one failure does not stop the others. Sending many requests at once can hit rate limits, so use a small concurrency limit.

```js
const results = await Promise.allSettled(
  subscriptions.map((sub) =>
    webpush.sendNotification(sub, payload, { TTL: 3600 }),
  ),
);

const failed = results.filter((r) => r.status === "rejected");
console.log(`Sent ${results.length - failed.length}, failed ${failed.length}`);
```

## 64: How does an Express route receive a new subscription?

Expose a `POST` route that reads the JSON body and saves the subscription. Check that the user is logged in first, because anyone who can post to this route can attach an endpoint to any account.

```js
import express from "express";

const app = express();
app.use(express.json());

app.post("/api/push/subscriptions", requireUser, async (req, res) => {
  const { endpoint, keys } = req.body;
  if (!endpoint || !keys?.p256dh || !keys?.auth) {
    return res.status(400).json({ error: "Invalid subscription" });
  }
  await db.upsertSubscription({ userId: req.user.id, endpoint, keys });
  res.status(201).end();
});
```

## 65: How do you convert the VAPID public key for the browser?

The key is a base64url string, but `subscribe()` accepts a `Uint8Array`. Browsers also accept the string form in recent versions, but a `Uint8Array` works everywhere. Use a small helper to convert it.

```js
export function urlBase64ToUint8Array(base64String) {
  const padding = "=".repeat((4 - (base64String.length % 4)) % 4);
  const base64 = (base64String + padding).replace(/-/g, "+").replace(/_/g, "/");
  const raw = atob(base64);
  return Uint8Array.from(raw, (char) => char.charCodeAt(0));
}
```

## 66: What does the client-side subscribe flow look like from start to finish?

Register the service worker, ask for permission, subscribe with the VAPID public key and send the subscription to the server. Ask for permission only after a user action, and check the result before subscribing.

```js
const VAPID_PUBLIC_KEY = "BNc..."; // your public key, from the server config

async function enablePush() {
  const registration = await navigator.serviceWorker.register("/sw.js");
  const permission = await Notification.requestPermission();
  if (permission !== "granted") return false;

  const subscription = await registration.pushManager.subscribe({
    userVisibleOnly: true,
    applicationServerKey: urlBase64ToUint8Array(VAPID_PUBLIC_KEY),
  });

  await fetch("/api/push/subscriptions", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify(subscription.toJSON()),
  });
  return true;
}
```

## 67: What happens if you call subscribe() with a different VAPID key than before?

The browser refuses to replace an existing subscription that uses a different key. It throws an error. To change the key, call `unsubscribe()` on the old subscription first, then subscribe again with the new key.

## 68: Why should a web app ask for permission with a custom prompt first?

The browser prompt is shown once, and a denial is permanent for that site. A custom prompt in your own UI lets you explain the benefit, and only show the browser prompt after the user says yes. Users who decline your prompt keep their browser permission untouched.

## 69: What should a permission UX include?

Explain what notifications will contain and how often they arrive. Let users choose the categories they want. Show the current status, such as "enabled" or "blocked". Give an easy way to turn notifications off. When the state is `denied`, explain how to change it in the browser settings, because the site cannot ask again.

## 70: How do you read the current permission state without showing a prompt?

Read `Notification.permission` for a synchronous check. For the push permission on the registration, use `registration.pushManager.permissionState({ userVisibleOnly: true })`, which returns `'granted'`, `'denied'` or `'prompt'`. Check this on page load to update your UI.

```js
const registration = await navigator.serviceWorker.ready;
const state = await registration.pushManager.permissionState({
  userVisibleOnly: true,
});
console.log(state); // 'granted', 'denied' or 'prompt'
```

## 71: Why does iOS web push only work for installed web apps?

On iOS and iPadOS, Safari only allows web push for websites that the user added to the Home Screen. The app then runs in its own window. Before that, the Notification and PushManager APIs are not available for normal Safari tabs. Add a short "Add to Home Screen" guide to your UI, because most iOS users will not know this step.

## 72: How do you detect that a page is running as an installed web app?

Check the `display-mode` media query. Use `window.matchMedia('(display-mode: standalone)').matches` for most installed apps. On iOS, Safari also sets `navigator.standalone` to `true` when the app runs from the Home Screen.

```js
const isStandalone =
  window.matchMedia("(display-mode: standalone)").matches ||
  navigator.standalone === true;
```

## 73: Does Safari require a user gesture to request notification permission?

Yes. Safari only shows the permission prompt from a user action, such as a click or a tap. Calling `Notification.requestPermission()` from a timer or on page load is ignored or fails.

## 74: How does Chrome on Android differ from desktop Chrome for web push?

The notification shows in the Android notification tray, with the icon and badge you set. Android supports vibration and more actions, but the layout is set by the OS. On desktop, the notification appears in the operating system's notification center and looks different. Test on both.

## 75: What is the purpose of the "tag" option when a user has many notifications?

It groups related notifications so the newest one replaces the old one. Without a tag, a chat app with 20 messages in a few minutes would fill the screen with 20 separate alerts. With a tag per conversation, the user sees one alert for each conversation.

## 76: How do you implement quiet hours for push notifications?

Store the user's quiet hours and time zone on the server. Check them before sending. If the user is in quiet hours, delay the send until the window ends or skip the message if it is not urgent. Do not rely on the client to hide messages, because the notification has already been delivered by then.

## 77: How do you avoid sending the same notification twice?

Give each notification a unique event ID and store the IDs you have sent. Before sending, check the store. Also use the `tag` option on the client side so that a repeated message replaces the first one instead of adding a second alert.

## 78: How do you update the app badge from a push message?

Send the new count in the payload, then call `navigator.setAppBadge(count)` in the service worker. Service workers can call the Badging API in supported browsers.

```js
self.addEventListener("push", (event) => {
  const data = event.data?.json() ?? {};
  event.waitUntil(
    Promise.all([
      self.registration.showNotification(data.title, { body: data.body }),
      typeof data.unread === "number"
        ? navigator.setAppBadge(data.unread)
        : Promise.resolve(),
    ]),
  );
});
```

## 79: How do you test a push notification without a real server?

Use the Application panel in Chrome DevTools, under Service Workers, and the Push field to send a test payload to the active worker. Firefox and Safari have their own debugging tools. You can also send a request with curl to your own endpoint if you set the headers and encryption yourself.

## 80: Why do push messages sometimes not appear while the browser is running?

Common causes are a missing `waitUntil()`, a permission that changed to `denied`, a subscription that expired, an operating system "Do Not Disturb" setting, or a Chrome setting that limits notifications for sites the user rarely visits. Check the browser's notification settings and the DevTools console for errors.

## 81: How do you handle a push message that arrives while the user is already on the page?

Check whether the page is visible first. If the user is looking at the app, you can update the UI in place and skip the system notification. Use `clients.matchAll()` in the service worker to find visible windows, and send a message with `client.postMessage()`.

```js
self.addEventListener("push", (event) => {
  const data = event.data?.json() ?? {};
  event.waitUntil(
    (async () => {
      const windows = await clients.matchAll({
        type: "window",
        includeUncontrolled: true,
      });
      const visible = windows.find((c) => c.visibilityState === "visible");
      if (visible) {
        visible.postMessage({ type: "push", data });
        return;
      }
      await self.registration.showNotification(data.title, { body: data.body });
    })(),
  );
});
```

## 82: How do you update the page when a service worker sends it a message?

Listen for the `message` event on `navigator.serviceWorker` in the page. The event data holds the object the worker sent with `postMessage()`.

```js
navigator.serviceWorker.addEventListener("message", (event) => {
  if (event.data?.type === "push") {
    refreshInbox(event.data.data);
  }
});
```

## 83: Should the push payload contain private information?

Avoid it where you can. The payload is encrypted in transit, but it sits on the device and may show on a lock screen. Send a generic title such as "New message" and a short ID, then let the app fetch the details after the user opens it.

## 84: What is the Background Sync API used for alongside push?

Background Sync lets a service worker retry a failed request, such as a send that failed while the device was offline. Push delivers messages from the server to the device, while Background Sync sends data from the device back to the server. They solve different problems, and you can use both in one app.

## 85: How do you show a notification when a push arrives and the data needs a network fetch?

Fetch inside the push handler, and call `waitUntil()` around the whole chain. Fetch a small payload or ID from the server, then build the notification. If the fetch fails, show a generic notification so the user still sees that something happened.

```js
self.addEventListener("push", (event) => {
  event.waitUntil(
    (async () => {
      let title = "You have an update";
      let body = "";
      try {
        const res = await fetch("/api/notifications/latest", {
          credentials: "include",
        });
        const item = await res.json();
        title = item.title;
        body = item.body;
      } catch {
        // Keep the generic text if the fetch fails.
      }
      await self.registration.showNotification(title, { body });
    })(),
  );
});
```

## 86: What is a silent push, and why is it not allowed on the web?

A silent push is a message that runs code in the background without showing anything to the user. Mobile apps use it for background refresh. The web does not allow it: Chrome and other browsers require every push to show a notification, and `userVisibleOnly: true` makes that promise explicit.

## 87: How should an app handle a 429 response from the push service?

Slow down. Read the `Retry-After` header if the service sends one, and retry later with exponential backoff and a little random jitter. Do not retry a `404` or `410`. Keep a queue so messages are not lost during a burst.

## 88: How do you send a batch of messages without overloading the push service?

Put the messages in a queue and process them with a worker pool. Set a maximum number of parallel requests, and use retries for `5xx` and `429` responses. A library like `p-limit` or `p-queue` can handle the limit for you.

## 89: What happens to push subscriptions when a user clears browser data?

The browser removes the service worker and the subscription. The server still has the old endpoint. The next send returns `404` or `410`, and the server removes the row. Some apps also check on login and ask the user to enable notifications again.

## 90: How do you let users unsubscribe from one device only?

Store the subscription per device. When the user chooses to turn off notifications on one device, call `unsubscribe()` in that browser and delete only that endpoint on the server. Other devices keep their subscriptions.

```js
async function disablePushOnThisDevice() {
  const registration = await navigator.serviceWorker.ready;
  const subscription = await registration.pushManager.getSubscription();
  if (!subscription) return;

  await fetch("/api/push/subscriptions", {
    method: "DELETE",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ endpoint: subscription.endpoint }),
  });
  await subscription.unsubscribe();
}
```

## 91: How should the app handle logout?

Remove the current device's subscription from the server, then call `unsubscribe()` in the browser. Otherwise the next user who logs in on the same browser may receive messages meant for the first user.

## 92: How do you show the right notification for different languages?

Send a message key and its parameters in the payload, or send the text in the user's preferred language when you build the message on the server. The service worker can also read `navigator.language`, but the server usually knows the user's language from their profile.

## 93: What is the Notification Triggers API?

It lets a notification be scheduled to show at a later time, even when the page is closed. Its status depends on the browser, and support has been limited. Do not depend on it in production without checking current browser support, and use server-side push for reliable timing.

## 94: How do you handle notifications on a site that uses service worker updates?

When a new service worker version is waiting, the old one may still handle push events. Make sure the push handler stays compatible across versions. Use `skipWaiting()` and `clients.claim()` only when you are sure the change is safe, because the new version then starts handling events right away.

## 95: Why does a service worker need to stay small?

The browser may stop the worker when it is idle, and a large script takes longer to start. A slow start delays the `push` event. Keep the push handler small, and move heavy work to the server or to a separate module that loads only when needed.

## 96: How do you use the notification data object to route a click to the right page?

Put the target path in `data` when you call `showNotification()`. In `notificationclick`, read it back and open the page. Validate the path first, so a malicious payload cannot send the user to another site.

```js
function safeUrl(path) {
  const url = new URL(path, self.location.origin);
  return url.origin === self.location.origin ? url.pathname + url.search : "/";
}

self.addEventListener("notificationclick", (event) => {
  event.notification.close();
  const target = safeUrl(event.notification.data?.url ?? "/");
  event.waitUntil(clients.openWindow(target));
});
```

## 97: How do you add a "Reply" action that works without opening the app?

Use a notification action with an input-free button, or open the app with a query parameter that tells the page what to do. Browsers do not provide inline text input in notifications, so an action can only send a click result. Handle the reply in the app or with a background request from the service worker.

## 98: How can you see whether a push subscription is still valid from the server side?

You cannot check it without sending a message, and a silent check is not allowed on the web. A common approach is to send a real, low-priority message and remove the subscription if the push service returns `404` or `410`.

## 99: Which parts of a push integration should you log?

Log the subscription ID, the user ID, the status code and the time for each send. Do not log the full endpoint or the keys, because they are secrets. Track failures by status code, so you can spot a bad key or a broken service worker.

## 100: What is a common mistake when moving push from a test to production?

Teams often reuse the test VAPID keys, forget to set the production contact subject, or leave `localhost` URLs in the service worker. Another frequent problem is storing the subscriptions in memory, which loses them on every restart. Store VAPID keys and subscriptions in durable storage, and check the production config before launch.

# Advanced Questions (101-150)

## 101: How does the browser's push subscription keep the message private from the push service?

Each subscription has its own key pair, `p256dh` (a P-256 public key) and `auth` (a 16-byte secret), generated by the browser. The application server encrypts each message with these values before it sends it. The push service only sees ciphertext, so it cannot read the content, even though it relays the message.

## 102: Which standards define web push payload encryption?

RFC 8291 defines Message Encryption for Web Push, which covers the key agreement and how the keys are derived. It uses the record format from RFC 8188 (Encrypted Content-Coding for HTTP), with the `aes128gcm` content coding. Older browsers used the `aesgcm` draft, which has been replaced, so new code should use `aes128gcm`.

## 103: Walk through the key agreement in RFC 8291.

The server creates a new ephemeral P-256 key pair for each message. It computes an ECDH shared secret between that private key and the client's `p256dh` public key. It then runs HKDF with the client's `auth` secret as salt, and derives a pseudo random key from the shared secret. From that key, HKDF produces the content encryption key (16 bytes) and the nonce (12 bytes). The info strings include both public keys, so each message gets fresh keys.

## 104: What goes in the aes128gcm record header?

The header has a 16-byte random salt, a 4-byte record size in network byte order, a 1-byte key ID length, and the key ID. For web push, the key ID is the server's ephemeral public key, which is 65 bytes in uncompressed form. The client needs this header to decrypt the message, so it is sent with the body.

## 105: Why is a padding delimiter added to the plaintext?

RFC 8188 adds a delimiter byte after the plaintext before encryption. The last record uses `0x02`, and earlier records use `0x01`. The receiver uses the delimiter to find where the real data ends. The padding also makes it harder to guess the length of the message.

## 106: Does the web-push library encrypt the payload for you?

Yes. `sendNotification()` runs the RFC 8291 steps, builds the aes128gcm body, adds the `Content-Encoding: aes128gcm` header and sends the request. You only pass the subscription keys and the plaintext. Writing your own encryption is possible but rarely worth the risk.

## 107: What is the VAPID authorization header?

The request includes an `Authorization` header with the scheme `vapid`, a `t` parameter holding a signed JWT, and a `k` parameter holding the base64url public key. Older deployments used the `WebPush` scheme, and some push services still accept it, but new code should send `vapid`.

```text
Authorization: vapid t=<JWT>, k=<public key in base64url>
```

## 108: What claims does the VAPID JWT contain?

The JWT has three claims. The `aud` claim is the origin of the push endpoint, such as `https://fcm.googleapis.com`. The `exp` claim is an expiry time in seconds since the epoch, and it must be no more than 24 hours after the time the token is created. The `sub` claim is a contact URI, either `mailto:` or `https:`.

## 109: Which signature algorithm does the VAPID JWT use?

It uses ES256, which is ECDSA with P-256 and SHA-256. A JWT signature for ES256 is a raw 64-byte value made of `r` and `s`, not the DER encoding that many libraries output by default. Node.js can produce this format with `dsaEncoding: 'ieee-p1363'`.

## 110: How would you build a VAPID JWT by hand in Node.js?

It is possible, but it is easy to get wrong. This sketch shows the structure. Use `web-push` in production, because it handles the details.

```js
import crypto from "node:crypto";

const b64url = (value) => Buffer.from(value).toString("base64url");

export function buildVapidJwt(audience, subject, privateKeyPem) {
  const header = b64url(JSON.stringify({ typ: "JWT", alg: "ES256" }));
  const claims = b64url(
    JSON.stringify({
      aud: audience,
      exp: Math.floor(Date.now() / 1000) + 12 * 60 * 60,
      sub: subject,
    }),
  );
  const signature = crypto.sign("sha256", Buffer.from(`${header}.${claims}`), {
    key: privateKeyPem,
    dsaEncoding: "ieee-p1363",
  });
  return `${header}.${claims}.${signature.toString("base64url")}`;
}
```

## 111: What is the difference between the VAPID private key and the application server key?

The VAPID private key stays on your server and signs the JWT. The application server key is the public half, which the browser stores with the subscription. The push service checks the JWT signature against the public key. If the keys do not match, the push service rejects the request with `403`.

## 112: What does a 403 response from a push service usually mean?

It usually means the VAPID header is wrong. Common causes are a subscription created with a different public key, a JWT that has expired, a wrong `aud` claim, or a private key that does not match the public key. Check that the keys come from the same generation run.

## 113: What is the purpose of the TTL header from the server's point of view?

The TTL tells the push service how long the message is valid. Set it to the time after which the message is no longer useful, not a large default. A message about a live event should have a short TTL. A message that can wait for a few days can have a longer one.

## 114: How does Urgency change the delivery behavior?

It affects how the push service schedules delivery, especially for devices that are in a low power state. `high` asks for faster delivery and may wake the device sooner. Lower values let the push service batch messages and wait for a better moment. Browsers and platforms apply their own limits, so the exact effect varies.

## 115: How do topics interact with TTL and offline devices?

A topic lets the push service keep only the newest message with that topic for an offline device. Messages with different topics or no topic are stored separately, up to the push service's limits. Topics are useful for state updates, but they do not guarantee that every event is delivered.

## 116: Are web push messages guaranteed to be delivered?

No. The push service makes a best effort to deliver. A message can be dropped if the TTL expires, if the device stays offline too long, or if the push service is overloaded. The protocol gives the sender a status for the request, not a receipt that the user saw the message.

## 117: How should the server treat a 201 response from the push service?

A `201` means the push service accepted the message for delivery. It does not mean the user saw it or the browser showed it. Record the send as accepted, and do not treat it as a delivered notification in analytics.

## 118: How do you handle retries safely for push messages?

Retry only on `5xx`, `429` and network errors, and use exponential backoff with jitter. Include an event ID in your own store so a retried job does not send a second notification to the same user. Be careful with retries after a timeout, because the push service may have accepted the first attempt.

## 119: What are the security risks of the push endpoint URL?

The endpoint is a capability URL. Anyone who learns it can send a push message to that browser. It is not a secret in the same sense as a password, but it should still be protected. Do not log it in plain text, do not expose it in public APIs and delete it when it is no longer valid.

## 120: How should you protect the route that saves subscriptions?

Require authentication, and check that the user is allowed to save for the account. Validate the JSON shape and the endpoint host. Add rate limits so a bad client cannot fill your database. Protect the route against cross-site request forgery if the request uses cookies, by checking an origin header or using a token.

## 121: Why should the server validate the endpoint host?

Your server sends requests to the endpoint URL. If you accept any URL, an attacker could make your server send requests to internal addresses, which is a server-side request forgery risk. Allow only the known push service hosts, such as the Firebase, Mozilla and Apple push hosts, and reject private IP ranges.

## 122: How does the service worker stay alive while it handles a push event?

The browser keeps the worker running while a promise passed to `event.waitUntil()` is pending. Once the promise settles, the browser may stop the worker. If you do async work without `waitUntil()`, the worker can stop in the middle of the job.

## 123: Why can a push event handler be slow to show a notification?

The browser may need to start the service worker from scratch. That includes loading the script, running the top-level code and handling the event. Large top-level code, many imports or slow storage access all add delay. Keep the handler lean.

## 124: How do you coordinate notifications across multiple open tabs?

Use a `BroadcastChannel` or the service worker's `clients` list to send one message to every window. Decide in one place whether a push should show a system notification or only update the UI. Otherwise each tab may show its own alert for the same event.

## 125: How does a service worker update affect push subscriptions?

A new service worker version does not remove existing push subscriptions. The subscription belongs to the origin and the registration scope, not to a single version of the script. However, if your update changes the VAPID public key, existing subscriptions will not match, and you need to subscribe again.

## 126: What is Declarative Web Push?

Declarative Web Push is a newer Apple approach that lets Safari show a push notification from a structured JSON payload, without running JavaScript in a service worker to build the notification. The page still runs JavaScript to get the push subscription. Apple introduced it in 2025, and it changes how the payload is interpreted, so check Apple's current documentation for the exact format before you rely on it.

## 127: Why would a team choose Declarative Web Push over a normal service worker?

It can reduce the work the browser does when a push arrives, because the notification is built from the payload itself. It also limits what the page code can do in the background. The trade-off is that you lose the custom logic in the `push` handler, and you must support the normal path too for other browsers.

## 128: How did Safari web push work before the standard protocol?

Apple's older Safari push used a Website Push ID, a push package with a manifest and signature, and a certificate. The server sent messages to Apple's push service in a different format. Current Safari supports the standard Web Push protocol with VAPID, so new projects should use the standard path.

## 129: What is the legacy GCM sender ID and why should you avoid it?

Older Chrome setups used a `gcm_sender_id` in the web app manifest and a separate Firebase Cloud Messaging sender API. That approach is legacy. The standard Web Push flow uses VAPID keys with the browser's push endpoint. New projects should use VAPID, even if they also use Firebase for mobile apps.

## 130: How do you choose between raw Web Push and Firebase Cloud Messaging for a web app?

Raw Web Push works across Chrome, Edge, Firefox and Safari with the standard protocol and needs only your server and VAPID keys. Firebase Cloud Messaging adds an SDK, a shared project and a delivery layer across Android, iOS and web. Choose raw Web Push if you want fewer vendor dependencies, and FCM if you already use it for mobile apps and want one pipeline.

## 131: How do you test push delivery under load?

Use a staging environment with a fake set of subscriptions that point to a test endpoint you control. Measure the time from enqueue to send, the response codes and the retry rate. Do not flood the real push services with test traffic, because they may rate limit or block your sender.

## 132: What does a scalable web push system look like?

A job queue sits between the event source and the sender. Workers pull jobs, fetch subscriptions in batches and send with a concurrency limit. Failed sends go to a retry queue with backoff. Subscriptions are stored in a database with indexes on user ID and endpoint. Metrics track accepted, failed and removed subscriptions.

## 133: How do you prevent duplicate sends across several server instances?

Use a shared store, such as a database unique constraint or a Redis lock, keyed by the event ID and the subscription ID. Each instance checks the key before sending. Without this, a rolling restart or a retry can send the same message more than once.

## 134: What happens when a push service throttles one of your senders?

The push service returns `429` or a similar error for some requests. Your sender should slow down that origin, not the whole system. Use per-host limits, because one push service may throttle while the others work. Back off for that host, and keep the rest of the queue moving.

## 135: How do you measure the success of a notification campaign without delivery receipts?

Track clicks in the `notificationclick` handler by sending a small request to your analytics endpoint. Use a unique ID in the notification data. Compare the number of sends, accepted responses and clicks. Expect the numbers to be lower than the true views, because many users see a notification and never click.

## 136: What privacy rules apply to web push?

Push is often tied to user data, so you must follow the rules that apply to your users, such as consent under GDPR. Ask for permission only for clear purposes, let users turn it off, and delete subscriptions when a user leaves. Do not put sensitive data in the payload, because it can show on a lock screen or be read on the device.

## 137: How does the Permissions Policy affect notifications in iframes?

Embedded content can be restricted with a `Permissions-Policy` header or the `allow` attribute on an iframe. If the policy blocks the notification or push features, the embedded page cannot ask for permission or subscribe. Check the policy when your app runs inside a third-party frame, and test the flow there, since policy support differs by browser.

## 138: Why should you not rely on Notification.requestPermission callback syntax?

The older callback form of `Notification.requestPermission()` still works in some browsers, but the promise form is the current standard. Use the promise form for new code, and handle all three return values.

## 139: What is the best way to handle a 410 Gone response when many subscriptions fail at once?

Do not remove the whole user record. Remove only the failing subscription row. A burst of `410` responses can happen after a browser update or after a push service change, so log the count and watch for a sudden spike. If the spike covers all subscriptions for one push host, check the host status before you clean up.

## 140: How do you run an end-to-end test for a push flow?

Use a browser automation tool such as Playwright, and grant the notification permission in the test context. Subscribe in the page, read the subscription, send a message from your server, and check that the service worker shows a notification. Use a mock push service for tests that cannot depend on a real network.

## 141: How should you design the server API for push?

Keep the API small. Use `POST` to save a subscription, `DELETE` to remove one by endpoint, and an internal job API to send messages. Keep send logic out of public routes, and version the payload format so the client and server can change without breaking each other.

## 142: Why should the payload format be versioned?

Older service workers stay installed for a long time, and they may receive payloads from a newer server. A version field lets the worker handle the old shape and ignore fields it does not know. Without it, a server change can break notifications for users who have not updated the app.

## 143: How do you safely roll out a new VAPID key pair?

Keep the old key pair active for a period, and send the new public key to clients as they reload. New subscriptions use the new key. Existing subscriptions created with the old key stay valid for their own sends, so you need to keep the old private key until those subscriptions expire or are replaced.

## 144: What is the difference between a push subscription and a user's notification preference?

A subscription is a technical link between one browser and your server. A preference is what the user wants to receive, such as messages from a specific project. Keep them separate. A user may have a valid subscription but turn off all categories, so your send logic must check the preferences before it sends.

## 145: How do you handle a user who revokes permission in the browser while your app is running?

The push subscription may stop working, and the next send returns `404` or `410`. The page can also check `Notification.permission` or `permissionState()` on load and update the UI. Do not show a broken "enabled" state, and offer a path to fix the browser setting.

## 146: How does the Badging API differ from a notification count?

A badge count is a number on the app icon, and it usually shows on the home screen or dock. A notification is a separate alert with text. The app can set the badge without showing an alert, and it has to clear the badge when the user reads the items. The badge is also limited to installed apps on many platforms.

## 147: What should a production checklist for web push include?

Check that the service worker is served over HTTPS and has the right scope. Store VAPID keys in a secret manager and the subscriptions in a durable database. Handle `404`, `410`, `413`, `429` and `5xx` responses. Make every push handler call `waitUntil()` and show a notification. Test on each target browser, including an installed iOS web app.

## 148: How do you debug a push message that never reaches the service worker?

Check the subscription endpoint and the HTTP response from your server. A `201` means the push service accepted it. If the device never gets it, check the TTL, the urgency, the browser's notification settings and whether the subscription still exists. In DevTools, check the Push and Service Worker panels and the console for errors.

## 149: What is the role of the push service in a multi-browser environment?

Each browser vendor runs its own push service, so the same message reaches different hosts depending on the browser. Your sender must handle the different hosts, status codes and rate limits. Use the same encryption and VAPID code for all of them, because the standard protocol is shared across vendors.

## 150: What design trade-offs matter most in a web push system?

The main trade-off is reliability against cost and user annoyance. Frequent pushes increase engagement for some users and cause opt-outs for others. Short TTLs save storage but drop messages more often. Strict permission prompts reduce early denials but lower the number of subscribers. Design the system to send fewer, more useful messages and to make it easy to turn them off.
