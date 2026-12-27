# System Design with Real-time UIs (WebSockets, SSE, WebRTC) Interview Questions and Answers

_Last updated: December 13, 2026_

This file covers 150 interview questions and answers about designing real-time user interfaces: 50 easy, 50 moderate and 50 advanced. The focus is on architecture, scaling and trade-offs rather than syntax. Browser APIs are described as they work in current browsers (late 2026), and code examples use JavaScript and Node.js with the `ws`, `socket.io` and `yjs` packages.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is the difference between short polling, long polling, SSE, and WebSockets?](#1-what-is-the-difference-between-short-polling-long-polling-sse-and-websockets)
- [2: When should you choose Server-Sent Events over WebSockets?](#2-when-should-you-choose-server-sent-events-over-websockets)
- [3: How is a WebSocket connection established?](#3-how-is-a-websocket-connection-established)
- [4: What does the HTTP Upgrade handshake look like on the wire?](#4-what-does-the-http-upgrade-handshake-look-like-on-the-wire)
- [5: What does a real-time UI need from the transport layer?](#5-what-does-a-real-time-ui-need-from-the-transport-layer)
- [6: What is the difference between one-way and two-way real-time communication?](#6-what-is-the-difference-between-one-way-and-two-way-real-time-communication)
- [7: Where does long polling still make sense?](#7-where-does-long-polling-still-make-sense)
- [8: How does the browser's EventSource reconnect after a drop?](#8-how-does-the-browsers-eventsource-reconnect-after-a-drop)
- [9: What is the Last-Event-ID header and why does it matter?](#9-what-is-the-last-event-id-header-and-why-does-it-matter)
- [10: Why do real-time connections need heartbeats?](#10-why-do-real-time-connections-need-heartbeats)
- [11: Why do proxies and load balancers drop idle WebSocket and SSE connections?](#11-why-do-proxies-and-load-balancers-drop-idle-websocket-and-sse-connections)
- [12: What is presence in a real-time app?](#12-what-is-presence-in-a-real-time-app)
- [13: Where does message ordering come from in a real-time system?](#13-where-does-message-ordering-come-from-in-a-real-time-system)
- [14: What are at-most-once, at-least-once and exactly-once delivery?](#14-what-are-at-most-once-at-least-once-and-exactly-once-delivery)
- [15: Why does every message need a unique ID on the client?](#15-why-does-every-message-need-a-unique-id-on-the-client)
- [16: What is an RTCPeerConnection and what is it used for?](#16-what-is-an-rtcpeerconnection-and-what-is-it-used-for)
- [17: What is a STUN server?](#17-what-is-a-stun-server)
- [18: What is a TURN server and when is it needed?](#18-what-is-a-turn-server-and-when-is-it-needed)
- [19: What is a signaling server in WebRTC?](#19-what-is-a-signaling-server-in-webrtc)
- [20: What is WebTransport and how does it differ from WebSockets?](#20-what-is-webtransport-and-how-does-it-differ-from-websockets)
- [21: What is a pub/sub channel and why do real-time servers use one?](#21-what-is-a-pubsub-channel-and-why-do-real-time-servers-use-one)
- [22: What is a sticky session and why do WebSocket apps care about it?](#22-what-is-a-sticky-session-and-why-do-websocket-apps-care-about-it)
- [23: What is head-of-line blocking and where does it show up?](#23-what-is-head-of-line-blocking-and-where-does-it-show-up)
- [24: What is the difference between throttling and debouncing?](#24-what-is-the-difference-between-throttling-and-debouncing)
- [25: What is optimistic UI and how does it apply to chat?](#25-what-is-optimistic-ui-and-how-does-it-apply-to-chat)
- [26: How do you send a message to one user out of thousands of connected clients?](#26-how-do-you-send-a-message-to-one-user-out-of-thousands-of-connected-clients)
- [27: Why is it hard to send auth headers during a WebSocket connection?](#27-why-is-it-hard-to-send-auth-headers-during-a-websocket-connection)
- [28: What is a WebSocket subprotocol and when do you negotiate one?](#28-what-is-a-websocket-subprotocol-and-when-do-you-negotiate-one)
- [29: How does HTTP/2 help SSE, and why does HTTP/1.1 limit it?](#29-how-does-http2-help-sse-and-why-does-http11-limit-it)
- [30: What is fan-out in a real-time system?](#30-what-is-fan-out-in-a-real-time-system)
- [31: What is the difference between push and pull in a live data system?](#31-what-is-the-difference-between-push-and-pull-in-a-live-data-system)
- [32: What states should a client connection state machine track?](#32-what-states-should-a-client-connection-state-machine-track)
- [33: Which events does a WebSocket object fire, and in what order?](#33-which-events-does-a-websocket-object-fire-and-in-what-order)
- [34: How do you send binary data over a WebSocket?](#34-how-do-you-send-binary-data-over-a-websocket)
- [35: What is the difference between a WebSocket message and a frame?](#35-what-is-the-difference-between-a-websocket-message-and-a-frame)
- [36: What do WebSocket close codes mean?](#36-what-do-websocket-close-codes-mean)
- [37: Why must real-time messages be idempotent on reconnect?](#37-why-must-real-time-messages-be-idempotent-on-reconnect)
- [38: How do sequence numbers help detect gaps?](#38-how-do-sequence-numbers-help-detect-gaps)
- [39: What is the snapshot plus delta pattern?](#39-what-is-the-snapshot-plus-delta-pattern)
- [40: How is a live stock ticker different from a chat feed?](#40-how-is-a-live-stock-ticker-different-from-a-chat-feed)
- [41: What is the difference between a connection and a session?](#41-what-is-the-difference-between-a-connection-and-a-session)
- [42: How does CORS apply to SSE and fetch streams?](#42-how-does-cors-apply-to-sse-and-fetch-streams)
- [43: What role does a reverse proxy play for real-time traffic?](#43-what-role-does-a-reverse-proxy-play-for-real-time-traffic)
- [44: What is an offline queue and how does it relate to real-time apps?](#44-what-is-an-offline-queue-and-how-does-it-relate-to-real-time-apps)
- [45: What are common reasons WebSocket connections fail in production?](#45-what-are-common-reasons-websocket-connections-fail-in-production)
- [46: Why does the Node.js event loop matter for a WebSocket server?](#46-why-does-the-nodejs-event-loop-matter-for-a-websocket-server)
- [47: What is the role of a message broker in a real-time architecture?](#47-what-is-the-role-of-a-message-broker-in-a-real-time-architecture)
- [48: What is the C10K problem and why do event-driven servers help?](#48-what-is-the-c10k-problem-and-why-do-event-driven-servers-help)
- [49: What is last-write-wins and how does it differ from a merge?](#49-what-is-last-write-wins-and-how-does-it-differ-from-a-merge)
- [50: What is a conflict in a collaborative edit?](#50-what-is-a-conflict-in-a-collaborative-edit)

### Moderate Questions (51-100)

- [51: How do you reconnect with exponential backoff and jitter?](#51-how-do-you-reconnect-with-exponential-backoff-and-jitter)
- [52: How do you implement heartbeats on the server and the client?](#52-how-do-you-implement-heartbeats-on-the-server-and-the-client)
- [53: How do you avoid losing messages when a connection drops?](#53-how-do-you-avoid-losing-messages-when-a-connection-drops)
- [54: How do you deduplicate messages on the client?](#54-how-do-you-deduplicate-messages-on-the-client)
- [55: How do you keep message order when several servers publish to one room?](#55-how-do-you-keep-message-order-when-several-servers-publish-to-one-room)
- [56: How do you scale a WebSocket server horizontally with Redis pub/sub?](#56-how-do-you-scale-a-websocket-server-horizontally-with-redis-pubsub)
- [57: Why is Redis pub/sub not enough for replay, and what do you use instead?](#57-why-is-redis-pubsub-not-enough-for-replay-and-what-do-you-use-instead)
- [58: How do sticky sessions work with WebSockets and load balancers?](#58-how-do-sticky-sessions-work-with-websockets-and-load-balancers)
- [59: How do you implement presence with heartbeats and a TTL?](#59-how-do-you-implement-presence-with-heartbeats-and-a-ttl)
- [60: How do you throttle UI updates for a high-frequency stream?](#60-how-do-you-throttle-ui-updates-for-a-high-frequency-stream)
- [61: When should a client drop, coalesce or queue incoming updates?](#61-when-should-a-client-drop-coalesce-or-queue-incoming-updates)
- [62: How do you implement optimistic UI for sending a chat message?](#62-how-do-you-implement-optimistic-ui-for-sending-a-chat-message)
- [63: How do you roll back an optimistic update when the server rejects it?](#63-how-do-you-roll-back-an-optimistic-update-when-the-server-rejects-it)
- [64: How do you run request and response over a WebSocket?](#64-how-do-you-run-request-and-response-over-a-websocket)
- [65: What should a real-time message envelope contain?](#65-what-should-a-real-time-message-envelope-contain)
- [66: How do you version a real-time protocol?](#66-how-do-you-version-a-real-time-protocol)
- [67: How do you authenticate a WebSocket when the token expires?](#67-how-do-you-authenticate-a-websocket-when-the-token-expires)
- [68: How do you build typing indicators in a chat room?](#68-how-do-you-build-typing-indicators-in-a-chat-room)
- [69: How do you handle read receipts and unread counts?](#69-how-do-you-handle-read-receipts-and-unread-counts)
- [70: How does SSE work over HTTP/2 and what changes in the backend?](#70-how-does-sse-work-over-http2-and-what-changes-in-the-backend)
- [71: When do you use fetch streaming instead of EventSource?](#71-when-do-you-use-fetch-streaming-instead-of-eventsource)
- [72: How do you test real-time code?](#72-how-do-you-test-real-time-code)
- [73: How do you debug a WebSocket in browser DevTools?](#73-how-do-you-debug-a-websocket-in-browser-devtools)
- [74: How do you handle a message that arrives after a component unmounts?](#74-how-do-you-handle-a-message-that-arrives-after-a-component-unmounts)
- [75: How do you connect WebSocket events to a React state store?](#75-how-do-you-connect-websocket-events-to-a-react-state-store)
- [76: What are rooms and namespaces in socket.io?](#76-what-are-rooms-and-namespaces-in-socketio)
- [77: What does socket.io add on top of raw WebSockets, and what does it cost?](#77-what-does-socketio-add-on-top-of-raw-websockets-and-what-does-it-cost)
- [78: How do you resync a client after a reconnect?](#78-how-do-you-resync-a-client-after-a-reconnect)
- [79: How do you keep a live sports scoreboard consistent after a reconnect?](#79-how-do-you-keep-a-live-sports-scoreboard-consistent-after-a-reconnect)
- [80: How do you choose the update rate for a stock ticker in the UI?](#80-how-do-you-choose-the-update-rate-for-a-stock-ticker-in-the-ui)
- [81: How does requestAnimationFrame help batch UI updates?](#81-how-does-requestanimationframe-help-batch-ui-updates)
- [82: How do you handle collaborative cursors without flooding the network?](#82-how-do-you-handle-collaborative-cursors-without-flooding-the-network)
- [83: How does operational transformation work on a text document?](#83-how-does-operational-transformation-work-on-a-text-document)
- [84: What is Yjs and how does it sync a shared document?](#84-what-is-yjs-and-how-does-it-sync-a-shared-document)
- [85: How do you connect Yjs to a WebSocket provider and persist updates?](#85-how-do-you-connect-yjs-to-a-websocket-provider-and-persist-updates)
- [86: What is awareness in Yjs and how is it used?](#86-what-is-awareness-in-yjs-and-how-is-it-used)
- [87: How does a WebRTC call get set up step by step?](#87-how-does-a-webrtc-call-get-set-up-step-by-step)
- [88: How do ICE candidates get exchanged, and why do they arrive late?](#88-how-do-ice-candidates-get-exchanged-and-why-do-they-arrive-late)
- [89: When do you use a mesh, an MCU or an SFU topology?](#89-when-do-you-use-a-mesh-an-mcu-or-an-sfu-topology)
- [90: How does an SFU reduce bandwidth compared with a mesh?](#90-how-does-an-sfu-reduce-bandwidth-compared-with-a-mesh)
- [91: How do you get camera and microphone access, and handle errors?](#91-how-do-you-get-camera-and-microphone-access-and-handle-errors)
- [92: When do you use RTCDataChannel instead of a WebSocket?](#92-when-do-you-use-rtcdatachannel-instead-of-a-websocket)
- [93: How do you choose reliable or unreliable delivery for a data channel?](#93-how-do-you-choose-reliable-or-unreliable-delivery-for-a-data-channel)
- [94: How do you use WebTransport datagrams and streams?](#94-how-do-you-use-webtransport-datagrams-and-streams)
- [95: How should a mobile app manage a real-time connection through the app lifecycle?](#95-how-should-a-mobile-app-manage-a-real-time-connection-through-the-app-lifecycle)
- [96: What happens to a WebSocket in a background tab or a sleeping laptop?](#96-what-happens-to-a-websocket-in-a-background-tab-or-a-sleeping-laptop)
- [97: How do you detect network changes, and why are they unreliable?](#97-how-do-you-detect-network-changes-and-why-are-they-unreliable)
- [98: What are the trade-offs of managed real-time services like Pusher, Ably or API Gateway WebSockets?](#98-what-are-the-trade-offs-of-managed-real-time-services-like-pusher-ably-or-api-gateway-websockets)
- [99: How do Supabase Realtime and Firebase Realtime Database support live UIs?](#99-how-do-supabase-realtime-and-firebase-realtime-database-support-live-uis)
- [100: How do you design chat message storage for history and live delivery?](#100-how-do-you-design-chat-message-storage-for-history-and-live-delivery)

### Advanced Questions (101-150)

- [101: How would you design a chat app for millions of concurrent connections?](#101-how-would-you-design-a-chat-app-for-millions-of-concurrent-connections)
- [102: How do you fan out one message to a million subscribers within a second?](#102-how-do-you-fan-out-one-message-to-a-million-subscribers-within-a-second)
- [103: How would you design a live sports score system end to end?](#103-how-would-you-design-a-live-sports-score-system-end-to-end)
- [104: How would you design a collaborative whiteboard?](#104-how-would-you-design-a-collaborative-whiteboard)
- [105: How would you design a stock ticker for thousands of symbols?](#105-how-would-you-design-a-stock-ticker-for-thousands-of-symbols)
- [106: How do you run a WebSocket service across multiple regions?](#106-how-do-you-run-a-websocket-service-across-multiple-regions)
- [107: How do you prevent a thundering herd after a server restart?](#107-how-do-you-prevent-a-thundering-herd-after-a-server-restart)
- [108: How do you shed load on an overloaded real-time server?](#108-how-do-you-shed-load-on-an-overloaded-real-time-server)
- [109: How do you size a WebSocket server?](#109-how-do-you-size-a-websocket-server)
- [110: What breaks first when a single server reaches 100,000 connections?](#110-what-breaks-first-when-a-single-server-reaches-100000-connections)
- [111: Why separate a gateway tier from the business logic tier?](#111-why-separate-a-gateway-tier-from-the-business-logic-tier)
- [112: How do you guarantee message order within one room when the room spans shards?](#112-how-do-you-guarantee-message-order-within-one-room-when-the-room-spans-shards)
- [113: How do you make a server command safe to retry?](#113-how-do-you-make-a-server-command-safe-to-retry)
- [114: How would you design a presence system for 10 million users?](#114-how-would-you-design-a-presence-system-for-10-million-users)
- [115: How do you stop a noisy client from starving others?](#115-how-do-you-stop-a-noisy-client-from-starving-others)
- [116: How do you use the bufferedAmount property in the ws library and act on it?](#116-how-do-you-use-the-bufferedamount-property-in-the-ws-library-and-act-on-it)
- [117: How do you rate-limit WebSocket messages per connection?](#117-how-do-you-rate-limit-websocket-messages-per-connection)
- [118: How do you authorise subscriptions to a topic?](#118-how-do-you-authorise-subscriptions-to-a-topic)
- [119: What is cross-site WebSocket hijacking and how do you prevent it?](#119-what-is-cross-site-websocket-hijacking-and-how-do-you-prevent-it)
- [120: How do you validate the Origin header on a WebSocket upgrade?](#120-how-do-you-validate-the-origin-header-on-a-websocket-upgrade)
- [121: What security risks come from putting tokens in URLs for WebSocket or SSE?](#121-what-security-risks-come-from-putting-tokens-in-urls-for-websocket-or-sse)
- [122: How do you add authentication middleware in socket.io?](#122-how-do-you-add-authentication-middleware-in-socketio)
- [123: How does TLS termination at a load balancer affect WebSocket and SSE?](#123-how-does-tls-termination-at-a-load-balancer-affect-websocket-and-sse)
- [124: Why do proxies buffer SSE responses, and how do you stop it?](#124-why-do-proxies-buffer-sse-responses-and-how-do-you-stop-it)
- [125: How do you deploy a WebSocket service without dropping connections?](#125-how-do-you-deploy-a-websocket-service-without-dropping-connections)
- [126: How do you drain connections during a rolling deploy?](#126-how-do-you-drain-connections-during-a-rolling-deploy)
- [127: How do you change a client protocol without breaking old clients?](#127-how-do-you-change-a-client-protocol-without-breaking-old-clients)
- [128: How do CRDTs achieve convergence without a central server?](#128-how-do-crdts-achieve-convergence-without-a-central-server)
- [129: What are the trade-offs between OT and CRDTs for a collaborative editor?](#129-what-are-the-trade-offs-between-ot-and-crdts-for-a-collaborative-editor)
- [130: How do you garbage-collect tombstones in a CRDT document?](#130-how-do-you-garbage-collect-tombstones-in-a-crdt-document)
- [131: How do you handle offline edits that sync later?](#131-how-do-you-handle-offline-edits-that-sync-later)
- [132: How do you plan TURN capacity and cost?](#132-how-do-you-plan-turn-capacity-and-cost)
- [133: How does an SFU handle simulcast and layer selection?](#133-how-does-an-sfu-handle-simulcast-and-layer-selection)
- [134: What causes NAT traversal failures in production calls, and how do you handle them?](#134-what-causes-nat-traversal-failures-in-production-calls-and-how-do-you-handle-them)
- [135: How do you record a WebRTC call on the server?](#135-how-do-you-record-a-webrtc-call-on-the-server)
- [136: Which metrics show whether a real-time call or feed is healthy?](#136-which-metrics-show-whether-a-real-time-call-or-feed-is-healthy)
- [137: How does the main thread limit a live UI, and how do Web Workers help?](#137-how-does-the-main-thread-limit-a-live-ui-and-how-do-web-workers-help)
- [138: How do you render 10,000 updates per second in a table without freezing the UI?](#138-how-do-you-render-10000-updates-per-second-in-a-table-without-freezing-the-ui)
- [139: How do you share one socket across several browser tabs?](#139-how-do-you-share-one-socket-across-several-browser-tabs)
- [140: How do you design a live UI for mobile users on flaky networks and limited battery?](#140-how-do-you-design-a-live-ui-for-mobile-users-on-flaky-networks-and-limited-battery)
- [141: What should a push notification fallback do when the socket is not connected?](#141-what-should-a-push-notification-fallback-do-when-the-socket-is-not-connected)
- [142: How do you choose between WebSockets, SSE and WebTransport for a new product?](#142-how-do-you-choose-between-websockets-sse-and-webtransport-for-a-new-product)
- [143: What failure modes does Redis pub/sub have, and how do you handle them?](#143-what-failure-modes-does-redis-pubsub-have-and-how-do-you-handle-them)
- [144: How do you handle a split brain in a multi-node real-time cluster?](#144-how-do-you-handle-a-split-brain-in-a-multi-node-real-time-cluster)
- [145: What should you monitor in a real-time system?](#145-what-should-you-monitor-in-a-real-time-system)
- [146: How do you load test a WebSocket service?](#146-how-do-you-load-test-a-websocket-service)
- [147: How do you assign rooms to servers, and what are the trade-offs of leader-based and leaderless designs?](#147-how-do-you-assign-rooms-to-servers-and-what-are-the-trade-offs-of-leader-based-and-leaderless-designs)
- [148: How do you handle GDPR-style data deletion in a chat history log?](#148-how-do-you-handle-gdpr-style-data-deletion-in-a-chat-history-log)
- [149: Scenario: design a live comments feed for a video platform with one million viewers.](#149-scenario-design-a-live-comments-feed-for-a-video-platform-with-one-million-viewers)
- [150: Scenario: design the real-time layer for a multiplayer game lobby.](#150-scenario-design-the-real-time-layer-for-a-multiplayer-game-lobby)

---

# Easy Questions (1-50)

## 1: What is the difference between short polling, long polling, SSE, and WebSockets?

All four let a browser learn about server changes without a page reload, but they differ in who opens requests and how long they stay open. Short polling has the client ask on a fixed timer, which is simple but wastes requests and adds latency equal to the interval. Long polling holds a request open until the server has data, then the client immediately asks again. Server-Sent Events (SSE) keep one HTTP response open and the server streams events down it, one way only. WebSockets upgrade the connection to a full-duplex channel where both sides send at any time. For a UI that only displays server updates, SSE is often enough. For chat or collaborative editing, where the client sends frequently too, WebSockets fit better.

## 2: When should you choose Server-Sent Events over WebSockets?

Choose SSE when data flows mainly from server to client, such as live scores, notifications, activity feeds or build logs. SSE runs over plain HTTP, so it works with existing auth cookies, HTTP caching rules, and most proxies without special handling. The browser's `EventSource` object reconnects by itself and resends the last event ID, which removes a lot of client code. Client-to-server messages still need a separate request, such as `fetch` with POST, which is fine when the client sends rarely. If the client must send many small messages with low latency, WebSockets are the better choice.

## 3: How is a WebSocket connection established?

A WebSocket starts as an ordinary HTTP GET request with `Upgrade: websocket`, `Connection: Upgrade`, a `Sec-WebSocket-Key` header and a `Sec-WebSocket-Version: 13` header. If the server agrees, it replies with `101 Switching Protocols` and a `Sec-WebSocket-Accept` value derived from the key. After that the same TCP (and TLS) connection carries WebSocket frames instead of HTTP. In the browser you only write `new WebSocket("wss://example.com/ws")`, and the handshake happens for you. The upgrade request goes through the same load balancers and proxies as normal traffic, so those intermediaries must support the upgrade.

## 4: What does the HTTP Upgrade handshake look like on the wire?

A typical client request looks like this:

```text
GET /ws HTTP/1.1
Host: example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13
Origin: https://app.example.com
```

The server answers with `HTTP/1.1 101 Switching Protocols` and `Sec-WebSocket-Accept`. The `Origin` header is set by the browser and cannot be changed by page scripts, which is why servers use it to reject cross-site connections. Any non-101 response, such as a 401 or 403, means the socket never opens, and the browser only reports a generic error event without the status code.

## 5: What does a real-time UI need from the transport layer?

A real-time UI needs low delivery latency, a way for the server to push without polling, and a clear answer about what happens when the network drops. It also needs ordering that matches the user's expectations, so a reply never shows before the message it answers. Throughput matters for feeds with many updates per second, and backpressure matters when a phone on a weak connection cannot keep up. The transport is only one part of this. The message protocol, the client state model and the server's fan-out design decide whether the UI feels correct. In interviews, start from these requirements and then pick the transport, instead of starting with a favourite technology.

## 6: What is the difference between one-way and two-way real-time communication?

One-way (server to client) channels such as SSE or long polling are enough when the client only consumes data. Two-way (full-duplex) channels such as WebSockets or WebRTC data channels let both sides send whenever they want over one connection. Two-way does not automatically mean better. It moves more logic into the client, which must handle sending errors, ordering of its own messages and retries. A common pattern is SSE for the downstream feed plus ordinary HTTP POST for commands, which keeps each path simple and still gives the UI live updates.

## 7: Where does long polling still make sense?

Long polling is still useful when a proxy, firewall or corporate network blocks WebSockets, or when the platform cannot keep long-lived connections open. It also works in older environments and as a fallback in libraries such as socket.io. The cost is one HTTP request and one response per message, plus the overhead of headers on each round trip. For a low-volume update channel that must work everywhere, long polling is a reasonable choice. For high-volume data, the header overhead and reconnect churn make it expensive, so SSE or WebSockets are better.

## 8: How does the browser's EventSource reconnect after a drop?

`EventSource` reconnects automatically when the connection closes unexpectedly. It waits a retry delay, which the server can change by sending a `retry:` field, and then opens a new GET request. The retry delay is a hint for the browser's own timing and does not provide exponential backoff by default. If the server returns a non-200 status or a wrong content type, the browser stops reconnecting and fires an error with `readyState` set to `CLOSED`. Your code must handle that case by creating a new `EventSource` after a delay, or by showing an error to the user.

## 9: What is the Last-Event-ID header and why does it matter?

When the server sends an event with an `id:` field, the browser remembers it. On reconnect, `EventSource` sends the last seen value in the `Last-Event-ID` request header. The server can then replay the events that came after that ID, so the client does not miss updates during the outage. The server is responsible for the replay buffer, because the browser only sends the ID. If the buffer does not go back far enough, the server should send a full snapshot instead of pretending the gap does not exist.

```js
// Node.js SSE endpoint with replay from Last-Event-ID
import http from "node:http";

const events = []; // in production, use a bounded store or Redis stream
let nextId = 1;

http
  .createServer((req, res) => {
    if (req.url !== "/events") {
      res.writeHead(404).end();
      return;
    }
    res.writeHead(200, {
      "Content-Type": "text/event-stream",
      "Cache-Control": "no-cache",
      Connection: "keep-alive",
    });
    const lastId = Number(req.headers["last-event-id"] ?? 0);
    for (const e of events) {
      if (e.id > lastId) res.write(`id: ${e.id}\ndata: ${e.data}\n\n`);
    }
    const send = (data) => {
      const id = nextId++;
      events.push({ id, data });
      res.write(`id: ${id}\ndata: ${data}\n\n`);
    };
    const timer = setInterval(
      () => send(JSON.stringify({ t: Date.now() })),
      1000,
    );
    req.on("close", () => clearInterval(timer));
  })
  .listen(3000);
```

## 10: Why do real-time connections need heartbeats?

A TCP connection can look open for a long time after the other side has disappeared, such as when a phone loses signal or a laptop sleeps. Neither side gets a clean close, so the server keeps the socket and the UI keeps showing "online". A heartbeat is a small message sent on a timer, and the peer must answer within a deadline. If the answer does not come, the side that noticed the silence closes the connection and starts reconnecting. Heartbeats also keep idle connections from being closed by load balancers and proxies that drop quiet connections after a timeout.

## 11: Why do proxies and load balancers drop idle WebSocket and SSE connections?

Many proxies, load balancers and NAT devices close connections that have had no traffic for a fixed time, often 30 to 120 seconds, to free resources. Some cloud load balancers have an idle timeout that you can raise, but the default is often shorter than your expected quiet periods. The fix is an application-level heartbeat that sends data more often than the shortest timeout in the path. Check every hop, including the CDN, ingress controller and the corporate proxy your users may be behind, because the shortest timeout wins.

## 12: What is presence in a real-time app?

Presence is the feature that shows who is online, away, typing or viewing a document right now. It is a live, changing state, not stored data, so it is usually kept in memory or a fast store with an expiry time. Each client refreshes its presence on a heartbeat, and the server marks a user offline when the refresh stops. Presence is different from a user's saved status, because it can be wrong for a few seconds after a crash. Most designs accept that and keep the window short.

## 13: Where does message ordering come from in a real-time system?

Ordering can come from several places, and they do not always agree. A single WebSocket connection keeps the order of messages that one client sends, and TCP keeps the order of bytes within that connection. Ordering across different clients, rooms or servers is not free. Each message usually needs a sequence number or a timestamp assigned by a single writer, such as the server that owns a room. Without that, two servers can deliver the same two events in different orders to different users. The client should decide what to do with events that arrive out of order, instead of assuming the network will fix it.

## 14: What are at-most-once, at-least-once and exactly-once delivery?

At-most-once means a message is sent once and may be lost, which is the cheapest option and is fine for some cursor positions or sensor readings. At-least-once means the sender retries until it gets an acknowledgement, so the receiver may see duplicates. Exactly-once is not a network property. It is usually built as at-least-once delivery plus deduplication on the receiving side, so each change has the same effect once. For a chat or payment UI you need at-least-once with a message ID and a dedupe step, which gives the user a correct result even when packets are repeated.

## 15: Why does every message need a unique ID on the client?

A unique ID lets the client recognise a message it has already applied, which is needed for retries and reconnects. It also lets the client match an acknowledgement or a server response to the message it sent, which is essential for optimistic updates. Use a random ID generated on the client, such as a UUID, for messages the user sends, and a server-assigned ID or sequence number for events the server creates. Mixing them is common, and the protocol should say which ID is authoritative after the server accepts a message.

## 16: What is an RTCPeerConnection and what is it used for?

`RTCPeerConnection` is the browser object that handles a direct or relayed connection between two peers for audio, video and data. It negotiates codecs and network paths using the Session Description Protocol (SDP) and the Interactive Connectivity Establishment (ICE) process. It also provides media tracks and `RTCDataChannel` objects for arbitrary data. The browser does the heavy lifting, but your app still has to exchange SDP offers and answers and ICE candidates through some signaling channel. That channel is usually a WebSocket, which is why WebRTC and WebSockets often appear in the same design.

## 17: What is a STUN server?

A STUN server tells a client its public IP address and port as seen from the internet. Clients need this because most devices sit behind NAT, and the peer must know a public address to connect to. STUN is cheap: it handles a small request and response and does not relay any media. When a direct path works, the call goes peer to peer, and STUN was all the infrastructure that was needed. Public STUN servers exist, but production systems usually run their own or use a managed service so they control reliability and logs.

## 18: What is a TURN server and when is it needed?

TURN is a relay. When two peers cannot connect directly, for example behind strict symmetric NAT or a firewall that blocks UDP, both send their media to the TURN server, which forwards it. TURN works in almost all networks, but it costs bandwidth, because every byte goes through your servers. In practice a noticeable share of calls need TURN, so it must be sized and monitored. Use TURN over TCP or TLS on port 443 as a last resort for restrictive networks.

## 19: What is a signaling server in WebRTC?

WebRTC does not define how peers find each other or exchange their SDP and ICE data. The signaling server is the app's own service that passes those messages between peers. It usually does three jobs: authenticate users, route offers, answers and ICE candidates to the right peer, and track which rooms or calls exist. Signaling carries only small messages, so a WebSocket or SSE with POST is enough. The signaling server never sees the media, which flows peer to peer or through TURN or an SFU.

## 20: What is WebTransport and how does it differ from WebSockets?

WebTransport is a browser API for client-server communication over HTTP/3 and QUIC. It offers both reliable, ordered streams and unreliable datagrams, so a game or live video feed can drop stale data instead of waiting for it. WebSockets run over TCP, which delivers everything in order and can block all data behind one lost packet, a problem called head-of-line blocking. WebTransport avoids that for independent streams. Browser support has improved: Firefox has supported it since version 114, and Safari added it in version 26.4 in March 2026, so it is now close to baseline, but WebSockets remain the safe default for compatibility.

Sources: [MDN WebTransport API](https://developer.mozilla.org/docs/Web/API/WebTransport), [caniuse WebTransport](https://caniuse.com/webtransport)

## 21: What is a pub/sub channel and why do real-time servers use one?

A publish/subscribe channel lets a producer send a message to a named topic without knowing which consumers exist. Subscribers register interest in the topic and receive every message published after they subscribe. Real-time servers use pub/sub to decouple the process that receives an event from the processes that hold client connections. For example, an API server publishes "score updated" to the `match:42` topic, and each WebSocket server that has clients in that match forwards the message to them. This pattern is what makes horizontal scaling possible.

## 22: What is a sticky session and why do WebSocket apps care about it?

A sticky session makes a load balancer send all requests from one client to the same backend server, usually using a cookie or the client IP. For WebSockets, the connection itself is sticky by nature after the upgrade, so the balancer only has to choose the server once. The issue appears with the reconnect, the long-polling fallback and any state kept in the process memory of that server. Sticky sessions reduce that pain, but they make scaling and rolling deploys harder, so good designs keep the real state in Redis or a database and treat stickiness as a performance feature, not a correctness requirement.

## 23: What is head-of-line blocking and where does it show up?

Head-of-line blocking happens when one lost or delayed item stops everything behind it from being delivered. TCP has this problem, so a single lost packet on a WebSocket delays all later messages on that connection until the retransmission arrives. This is acceptable for chat, where every message matters in order. For a video or game feed, it adds latency that the user notices. HTTP/2 and WebSocket over HTTP/2 share the TCP connection, so they can suffer the same effect. QUIC and WebTransport streams avoid it because loss on one stream does not block the others.

## 24: What is the difference between throttling and debouncing?

Throttling runs a function at most once per interval, for example once every 100 ms, and it keeps the most recent or sampled value. Debouncing waits until the input has been quiet for a period and then runs once. For a live UI, throttling is usually right, because the user still sees updates while data streams in. Debouncing suits a search box or a save action that should wait for the user to stop typing. Both reduce the number of DOM updates or network calls, so they are tools for UI cost, not for correctness.

## 25: What is optimistic UI and how does it apply to chat?

Optimistic UI shows the result of an action immediately, before the server confirms it. In chat, when the user presses Send, the message appears in the list as pending right away. When the server acknowledges it, the pending message becomes normal, and if the server rejects it or the network fails, the message shows an error with a retry button. This makes the app feel fast on slow networks. The design must handle the three outcomes clearly, because a message that looks sent but was never stored breaks trust faster than a slow send.

## 26: How do you send a message to one user out of thousands of connected clients?

Each connection needs a stable identity that the server can map to a socket, usually the user ID plus a connection or device ID, because one user may have a phone and a laptop open. The server keeps a registry from user ID to connection IDs, and a targeted message looks up those IDs and writes to each socket. In a multi-server setup, the registry must be shared, for example in Redis, so the server that receives the message knows which other server holds the target socket. Do not broadcast to everyone and filter on the client, because that leaks data and wastes bandwidth.

## 27: Why is it hard to send auth headers during a WebSocket connection?

The browser `WebSocket` constructor does not let you set custom headers, so you cannot send an `Authorization` header on the upgrade request. The usual workarounds are to send the session cookie, which the browser attaches automatically for the same site, or to send a short-lived token in the query string or as the first message after connecting. Query-string tokens can end up in server and proxy logs, so many teams prefer the cookie or a first-message token. Whatever you choose, the server must reject the connection or close it before it subscribes to anything.

## 28: What is a WebSocket subprotocol and when do you negotiate one?

A subprotocol is an application-level name that the client and server agree on during the handshake. The client passes names in `new WebSocket(url, ["chat.v2", "chat.v1"])`, and the server picks one and returns it in `Sec-WebSocket-Protocol`. Use it when you want a versioned wire format or when the same endpoint serves several message formats, such as JSON and a binary protocol. The browser exposes the chosen value as `socket.protocol`. Subprotocols let you change formats later without guessing from the message content.

## 29: How does HTTP/2 help SSE, and why does HTTP/1.1 limit it?

SSE keeps one HTTP response open per stream. Under HTTP/1.1, browsers allow only about six connections per origin, so a page with several SSE streams and normal requests can run out of slots and freeze. HTTP/2 multiplexes many streams over one TCP connection, which removes that limit in practice. Most modern deployments serve SSE over HTTP/2 through a CDN or a load balancer that supports it. If you cannot use HTTP/2, share one SSE connection across tabs or put several topics into one stream.

## 30: What is fan-out in a real-time system?

Fan-out is the step where one incoming event is copied to many recipients. A score update for a popular match might go to a million open screens, so the work of delivering it grows with the number of subscribers, not with the number of published events. The cost is paid in write bandwidth and CPU on the servers that hold connections. Fan-out is the part of the design that decides latency and cost at scale, so interview answers should describe where the copy happens and how many copies each server makes.

## 31: What is the difference between push and pull in a live data system?

Push means the server sends data when it changes, and pull means the client asks for it on its own schedule. Push gives lower latency and less wasted work when updates are rare or unpredictable, but it needs open connections and a way to fan out. Pull is simpler and scales well with caching when many clients ask for the same data, but it adds latency and creates load even when nothing changed. Many systems mix them: push a small "something changed" signal, then pull the full object through a cache.

## 32: What states should a client connection state machine track?

A good client models connecting, open, reconnecting (with an attempt count), closing and closed, and it exposes that state to the UI. It also tracks whether the client is subscribed, which is a separate fact from being connected, because subscriptions must be re-sent after every reconnect. The UI should show a banner for "reconnecting" and a clear "offline" state, and it should not hide a failed send. Keeping this as an explicit state machine, rather than a set of booleans, makes race conditions between close, reconnect and resubscribe much easier to reason about.

## 33: Which events does a WebSocket object fire, and in what order?

A WebSocket fires `open` once when the handshake completes, then `message` for each received frame, `error` when something fails, and `close` once at the end. The `error` event carries no useful details in browsers for security reasons, so the `close` event's `code` and `reason` are the main source of information. A close with code 1006 means the connection ended without a close frame, which usually indicates a network failure. Your handlers should assume that `error` and `close` can both fire, and that `close` always fires last.

## 34: How do you send binary data over a WebSocket?

Set `socket.binaryType = "arraybuffer"` or `"blob"` on the receiving side, and send an `ArrayBuffer`, a typed array or a `Blob`. Binary frames avoid JSON overhead, which matters for audio, image tiles, or dense game state. Define a small header with a message type and a version in the first bytes, so the receiver can route the payload. Keep JSON for control messages and use binary only where size or parsing cost is the real problem, because debugging binary traffic is harder.

## 35: What is the difference between a WebSocket message and a frame?

A frame is the protocol unit on the wire. It has a header that says whether it is text or binary, whether it is the last part of a fragmented message, and a mask bit for client-to-server traffic. A message is the unit your application sees, and it may be split into several frames, which the browser reassembles before firing `message`. Control frames, such as ping, pong and close, are handled by the protocol layer and are not delivered to your code. In practice you deal with messages, but frames explain why a large message can be delayed by a slow network.

## 36: What do WebSocket close codes mean?

When the connection ends, both sides can send a close frame with a numeric code and a short reason. Code 1000 means a normal closure, 1001 means the endpoint is going away (a server shutting down or a page leaving), and 1008 means a policy violation, which a server might use for an auth failure. Code 1006 is reserved and is what the browser reports when no close frame arrived. Using consistent codes lets the client decide whether to reconnect, for example reconnect on 1001 and 1006, but show a login screen on an auth failure.

## 37: Why must real-time messages be idempotent on reconnect?

A client that reconnects may resend a message it was not sure was delivered, or the server may replay events it has already sent. If applying the same event twice changes the state again, such as adding an item to a total twice, the UI shows wrong data. Design events so that applying them twice has the same effect, for example by sending the full new value, or by including a version number and ignoring anything older than what you have. Idempotency is a property of the event design, not something the transport gives you.

## 38: How do sequence numbers help detect gaps?

A sequence number increases by one for each event in a stream. The client remembers the last number it applied, and if the next event is greater than that plus one, it knows events were missed. It can then ask the server for the missing range or request a fresh snapshot. The server must number events per stream or per room, not globally, if it wants simple gap checks. A sequence number does not tell you whether a gap is real after a server restart, so the server should also send a stream ID or epoch, and the client should reset when that changes.

## 39: What is the snapshot plus delta pattern?

The client first receives a full snapshot of the current state, then receives only the changes (deltas) after it. Each delta carries a sequence number, so the client can apply them in order and detect gaps. This is the standard approach for dashboards, order books and collaborative views, because it keeps the stream small and lets a new client catch up quickly. The snapshot must be consistent with the delta sequence, which means the server has to record the last sequence number at the time it made the snapshot, and the client must apply only deltas that come after it.

## 40: How is a live stock ticker different from a chat feed?

A ticker is a state feed: each new value replaces the previous one, so older values are often useless. A chat feed is an event log: every message matters and must be kept in order. This difference changes the design. A ticker can drop intermediate prices, coalesce updates and send only the latest value per symbol, while chat must never drop or reorder messages. Storage also differs. Ticker data is usually a time series kept for analysis, and chat is stored as history that users scroll back through.

## 41: What is the difference between a connection and a session?

A connection is the transport: one socket, with its own lifetime and its own IP and port. A session is the logical relationship between a user and the app, which may last for hours or days and may span several connections, for example after a phone switches from Wi-Fi to mobile data. Good designs keep the session identity separate from the socket, so the server can reattach a new connection to the same user state and replay missed events. If the two are merged, every reconnect looks like a new user to the server.

## 42: How does CORS apply to SSE and fetch streams?

WebSockets are not governed by CORS. The browser sends the `Origin` header, and the server decides whether to accept it. SSE opened with `EventSource` and fetch-based streams follow the normal CORS rules. A cross-origin `EventSource` needs the response to include `Access-Control-Allow-Origin`, and it needs `Access-Control-Allow-Credentials: true` plus an exact origin if you send cookies with `withCredentials: true`. A wildcard origin does not work with credentials. Test cross-origin streams with the exact production origin, because a local test on the same host hides these errors.

## 43: What role does a reverse proxy play for real-time traffic?

A reverse proxy such as Nginx, HAProxy, or a cloud load balancer terminates TLS, forwards the upgrade request, and routes the connection to a backend. For WebSockets, it must pass the `Upgrade` and `Connection` headers through and keep the connection open for the timeout you set. For SSE, it must disable response buffering, or events sit in a buffer and arrive in bursts. The proxy is also where timeouts, request size limits and connection limits are set, so it is part of the real-time design, not just infrastructure.

## 44: What is an offline queue and how does it relate to real-time apps?

An offline queue stores the user's actions while the connection is down and sends them in order once the connection returns. It is the client-side half of reliable messaging. Each queued action needs a client-generated ID so the server can deduplicate it, and the queue must be persisted, for example in IndexedDB, if the user might close the tab. The queue also needs limits, such as a maximum size and an expiry, so a stale action does not run hours later without context.

## 45: What are common reasons WebSocket connections fail in production?

The most common causes are proxies that do not support the upgrade, idle timeouts that close quiet connections, and TLS or certificate problems with `wss://`. Other causes include corporate firewalls that block the port, mobile networks that switch between IP addresses, and a server that rejects the Origin or token during the handshake. Debugging starts with the close code and the HTTP status of the upgrade request in the Network tab. Logging the connection ID, close code and time on both the client and the server makes most of these issues quick to find.

## 46: Why does the Node.js event loop matter for a WebSocket server?

Node.js runs JavaScript on a single thread, and a WebSocket server spends most of its time waiting on I/O, which the event loop handles well. This lets one process hold many thousands of idle connections. The risk is CPU work, such as JSON parsing of huge messages, encryption or compression, which blocks every other connection on that process while it runs. Keep per-message work small, move heavy tasks to worker threads or other services, and watch event loop lag as a key metric.

## 47: What is the role of a message broker in a real-time architecture?

A broker sits between the producers of events and the servers that hold client connections. Producers publish to the broker, and the broker delivers to the subscribed servers, which then fan the events out to their sockets. This keeps producers unaware of how many clients exist. Brokers such as Redis, NATS, Kafka or a managed pub/sub service differ in persistence and replay. Real-time delivery usually needs only a fast, low-latency broker, while audit or replay needs a durable log.

## 48: What is the C10K problem and why do event-driven servers help?

The C10K problem is the challenge of handling 10,000 concurrent connections on one server, which was hard for thread-per-connection designs in the early 2000s. Event-driven servers, such as Node.js, Go or Nginx, use a small number of threads and non-blocking I/O, so an idle connection costs memory but not a thread. Modern servers handle far more than 10,000 connections, but the same principle applies: connections are cheap when idle and expensive when busy. Your design must account for memory per connection and the work done per message.

## 49: What is last-write-wins and how does it differ from a merge?

Last-write-wins (LWW) resolves conflicts by keeping the update with the latest timestamp or version and discarding the others. It is simple and works for fields such as a user's status or a profile name. A merge combines both changes so that neither is lost, for example by combining two sets of added list items. LWW loses data when two users change the same field at nearly the same time, and it depends on clocks that may disagree. Merges need a data structure that knows how to combine values, which is why collaborative editors use CRDTs or OT.

## 50: What is a conflict in a collaborative edit?

A conflict happens when two users change the same part of a shared document at about the same time, each based on an older version. For example, one user deletes a word while another user types inside that word. The system must decide what the final text is and make sure every client ends up with the same result. Good designs avoid asking the user to resolve most conflicts. The choice of algorithm, such as OT or CRDTs, decides how many conflicts can be merged automatically and how predictable the result is.

# Moderate Questions (51-100)

## 51: How do you reconnect with exponential backoff and jitter?

Reconnect after a delay that doubles on each failed attempt, up to a cap, and add random jitter so thousands of clients do not retry at the same moment. A common formula is `delay = min(cap, base * 2 ** attempt)` with full jitter, which picks a random value between zero and that delay. Reset the attempt counter only after a connection has stayed open for a while, not as soon as the handshake succeeds, because a server that accepts and then crashes would otherwise see a retry storm.

```js
// Browser: reconnecting WebSocket client with full jitter
function connect(url, onMessage, attempt = 0) {
  const ws = new WebSocket(url);
  let openedAt = 0;

  ws.onopen = () => {
    openedAt = Date.now();
  };
  ws.onmessage = (e) => onMessage(e.data);
  ws.onclose = () => {
    // Reset the backoff only if the connection lasted at least 10 seconds.
    const stable = openedAt && Date.now() - openedAt > 10_000;
    const next = stable ? 0 : attempt + 1;
    const cap = 30_000;
    const delay = Math.random() * Math.min(cap, 500 * 2 ** next);
    setTimeout(() => connect(url, onMessage, next), delay);
  };
  return ws;
}
```

## 52: How do you implement heartbeats on the server and the client?

The server sends a ping frame on a timer, and any connection that has not answered with a pong by the next check is terminated. With the `ws` package, you mark each socket as alive on pong and clear the flag before each ping. The browser answers protocol-level pings automatically, but it cannot send a ping itself, so the client sends an application-level heartbeat message if it needs to detect a dead server quickly. Choose intervals shorter than the shortest idle timeout in the path, and keep the heartbeat payload small.

```js
// Node.js: ws server heartbeat
import { WebSocketServer } from "ws";

const wss = new WebSocketServer({ port: 8080 });

wss.on("connection", (ws) => {
  ws.isAlive = true;
  ws.on("pong", () => {
    ws.isAlive = true;
  });
});

const timer = setInterval(() => {
  for (const ws of wss.clients) {
    if (!ws.isAlive) {
      ws.terminate(); // no pong since the last check
      continue;
    }
    ws.isAlive = false;
    ws.ping();
  }
}, 25_000);

wss.on("close", () => clearInterval(timer));
```

## 53: How do you avoid losing messages when a connection drops?

Give every message an ID and keep the sent-but-unacknowledged messages on the sender, so they can be resent after a reconnect. On the receiver side, track the last sequence number applied and ask the server for everything after it when the client reconnects. The server keeps a bounded replay log per room or per user, such as a Redis stream with a retention limit. If the requested position is older than the log, the server sends a snapshot. Without a replay log or a snapshot path, a reconnect silently leaves gaps in the UI.

## 54: How do you deduplicate messages on the client?

Keep a set or a bounded map of message IDs that have already been applied, and skip any message whose ID is in it. The bound matters, because a set that grows forever is a memory leak in a long-lived tab. A simple approach keeps the last few thousand IDs in an LRU structure, which covers the window of realistic retries. If events carry sequence numbers instead, comparing the number with the last applied value is cheaper and avoids the set entirely.

## 55: How do you keep message order when several servers publish to one room?

Choose one place to assign order. Common approaches are a single owner per room, which is the server or shard that receives all writes for that room and stamps a sequence number, or a log such as a Kafka partition or a Redis stream with one key per room. Server clocks are a poor source of order because they drift. If order across servers is not needed, state that explicitly, and let the client order by the sequence number it receives. Without a single writer, two events can arrive in different orders on different clients and the views stay different.

## 56: How do you scale a WebSocket server horizontally with Redis pub/sub?

Run several WebSocket servers behind a load balancer, and have each one subscribe to the Redis channels for the rooms its clients are in. When an API process publishes a message, Redis delivers it to every subscribed server, and each server forwards it only to its local sockets. The servers keep no shared memory state for correctness, so you can add or remove them freely. A separate Redis client is needed for subscribing, because a subscribed connection cannot run normal commands.

```js
// Node.js: fan-out through Redis pub/sub across ws servers
import { createClient } from "redis";
import { WebSocketServer } from "ws";

const pub = createClient({ url: process.env.REDIS_URL });
const sub = pub.duplicate(); // a subscribed client cannot run other commands
await pub.connect();
await sub.connect();

const rooms = new Map(); // roomId -> Set of local sockets
const wss = new WebSocketServer({ port: 8080 });

wss.on("connection", (ws, req) => {
  const roomId = new URL(req.url, "http://x").searchParams.get("room");
  if (!rooms.has(roomId)) {
    rooms.set(roomId, new Set());
    // subscribe this process to the room channel the first time it is needed
    sub.subscribe(`room:${roomId}`, (msg) => {
      for (const client of rooms.get(roomId) ?? []) client.send(msg);
    });
  }
  rooms.get(roomId).add(ws);
  ws.on("close", () => rooms.get(roomId)?.delete(ws));
});

// API code (any process) publishes like this:
export const publishToRoom = (roomId, payload) =>
  pub.publish(`room:${roomId}`, JSON.stringify(payload));
```

This sketch skips unsubscribing when a room empties and does not handle Redis reconnects, which production code must add.

## 57: Why is Redis pub/sub not enough for replay, and what do you use instead?

Redis pub/sub is fire and forget. A subscriber that is disconnected for a second misses everything published during that second, and nothing is stored. For replay you need a log. Redis Streams (`XADD` and `XREAD` with an ID) keep entries with a retention limit, so a reconnecting client can ask for everything after its last ID. Kafka and NATS JetStream offer durable logs too. Use plain pub/sub for live fan-out where a short gap is acceptable, and a stream when the client must recover the missing updates.

## 58: How do sticky sessions work with WebSockets and load balancers?

The load balancer uses a cookie or source IP hash to pick a backend for the first request, and it keeps routing that client to the same backend while the target exists. For WebSockets the upgrade request goes to one server and the connection stays there, so stickiness mostly matters for the HTTP fallbacks, such as the polling transport in socket.io, which sends several requests that must reach the same process. Socket.io needs stickiness unless you use only the WebSocket transport. Keep stickiness as a performance tool and make sure no correctness depends on which server a client landed on.

## 59: How do you implement presence with heartbeats and a TTL?

Store each user's presence as a key with an expiry, for example a Redis key set with `SET presence:<userId> <connId> EX 60`. The client or the server refreshes the key on each heartbeat, and when refreshes stop the key expires and the user is offline. Subscribers receive a change notification when a user first appears or disappears, and they use that to update the UI. Expire keys rather than relying on a disconnect event, because a crashed server never sends a disconnect. Debounce the offline notification by a few seconds to avoid flicker when a phone switches networks.

## 60: How do you throttle UI updates for a high-frequency stream?

Keep the latest value in a variable as messages arrive, and render at most once per animation frame or per fixed interval. The socket handler just stores the data, and a single `requestAnimationFrame` loop reads the store and updates the DOM. This caps work at the display refresh rate no matter how many messages arrive. For data such as a price list, render only the rows that changed, and throttle the rest. Throttling the input stream is safe only when the dropped values are not needed for the result, such as price ticks, but not for a chat log.

## 61: When should a client drop, coalesce or queue incoming updates?

Dropping means discarding older values that are superseded, such as price ticks where only the latest matters. Coalescing merges several updates into one, such as combining ten cursor moves into the last position or summing counter increments. Queueing keeps every message in order, which chat and transactions need. Choose per message type, and declare it in the protocol so the client and server agree. A single global rule, such as "drop when slow", will break correctness for the messages that must be kept.

## 62: How do you implement optimistic UI for sending a chat message?

Create the message on the client with a temporary ID and a "pending" status, add it to the list immediately, and send it over the socket with that ID. The server stores the message and replies with an acknowledgement that includes the same temporary ID and the permanent server ID and timestamp. The client then swaps the status to "sent" and replaces the ID. If no acknowledgement arrives within a timeout, mark the message as "failed" and offer a retry, which reuses the same temporary ID so the server can deduplicate it.

## 63: How do you roll back an optimistic update when the server rejects it?

Keep the pre-change state or a record of the change, so the client can undo exactly that change. For a list insert, remove the pending item. For an edit, restore the previous value only if the field still holds the optimistic value, because another update may have arrived in the meantime. Show the reason for the rollback where the user can see it. The rollback logic is easy to get wrong when it overwrites newer server data, so compare versions before writing the old value back.

## 64: How do you run request and response over a WebSocket?

A WebSocket has no built-in response matching, so each request carries a unique ID, and the server includes the same ID in its reply. The client keeps a map from ID to a pending promise, and it resolves or rejects the promise when a matching reply arrives. Add a timeout to every pending request so the map does not grow when a reply is lost. This pattern gives an RPC-like API on top of the socket and keeps most UI code simple.

```js
// Browser: promise-based request over a WebSocket
const pending = new Map();
let seq = 0;

ws.onmessage = (e) => {
  const msg = JSON.parse(e.data);
  const waiter = pending.get(msg.replyTo);
  if (waiter) {
    pending.delete(msg.replyTo);
    waiter.resolve(msg.payload);
  }
};

export function request(type, payload, timeoutMs = 5000) {
  const id = `${Date.now()}-${seq++}`;
  return new Promise((resolve, reject) => {
    const timer = setTimeout(() => {
      pending.delete(id);
      reject(new Error(`timeout: ${type}`));
    }, timeoutMs);
    pending.set(id, {
      resolve: (v) => (clearTimeout(timer), resolve(v)),
      reject,
    });
    ws.send(JSON.stringify({ id, type, payload }));
  });
}
```

## 65: What should a real-time message envelope contain?

A useful envelope has a `type` that routes the message, a `v` (version) field, an `id` for dedupe and replies, a `ts` timestamp for display, and a `payload` that holds the type-specific data. Keeping metadata outside the payload lets the router and the logging code work without knowing each message type. Validate the envelope on arrival, and reject messages with unknown types or versions in a controlled way, so one bad client cannot crash the handlers for everyone.

## 66: How do you version a real-time protocol?

Put a version number in the envelope or in the subprotocol name, and support at least two versions on the server during a rollout. New fields must be optional and ignored by old clients, and removed fields must stay accepted for a deprecation window. Avoid changing the meaning of an existing type. Track which client versions are connected, so you know when an old version can be removed. Browser clients can be stale for days because tabs stay open, which makes protocol versioning more important than in a typical REST API.

## 67: How do you authenticate a WebSocket when the token expires?

Authenticate on the upgrade request with a short-lived token, then give the connection an expiry time that matches the token's lifetime. Before the token expires, the client sends a refresh message over the socket with a new token, or the server closes the socket with a clear code, such as 4401, and the client reconnects with a fresh token. Check authorization again for each subscription, not just at connect time, because permissions can change while a socket stays open. A socket that stays open forever with a stale token is a common security gap.

## 68: How do you build typing indicators in a chat room?

Send a small "typing" event when the user types, but throttle it to one event every few seconds, so the server does not receive a message on every keystroke. The receiving clients show the indicator and hide it after a timeout of several seconds without another event. Typing state is ephemeral, so do not store it in the message database. Keep it out of the same path as chat messages, or make sure it can be dropped without affecting the message order.

## 69: How do you handle read receipts and unread counts?

Store a per-user read pointer, such as the ID or sequence number of the last message read in each room, and update it when the user views the room. The unread count is the number of messages after that pointer, which the server can compute from the room's sequence numbers. Send the read pointer update as a small command, and do not broadcast it to everyone if the room is large, because the event volume grows with the number of readers. Many apps show receipts only for direct chats for this reason.

## 70: How does SSE work over HTTP/2 and what changes in the backend?

Over HTTP/2 each SSE stream becomes one HTTP/2 stream on a shared connection, so the browser can open many streams without hitting the per-origin limit. The server code does not change much: it still writes `text/event-stream` events and flushes them. The changes are in the infrastructure, which must support HTTP/2 end to end, and in the proxy, which must not buffer the response. Test with the real production path, because a CDN in front of the origin often has its own rules for streaming responses.

## 71: When do you use fetch streaming instead of EventSource?

`EventSource` supports only GET requests, no custom headers, and no request body. When you need an `Authorization` header or a POST with a body, use `fetch` and read `response.body` with a `ReadableStream` reader and a text decoder. You then parse the SSE format yourself, which means handling `data:` lines, multi-line events, `id:` and reconnection. Fetch streaming also gives you the abort controller for cancellation. The cost is that reconnect and `Last-Event-ID` handling become your job.

```js
// Browser: streaming SSE-style events with fetch and a bearer token
async function streamEvents(url, token, onEvent, signal) {
  const res = await fetch(url, {
    headers: { Authorization: `Bearer ${token}`, Accept: "text/event-stream" },
    signal,
  });
  if (!res.ok || !res.body) throw new Error(`stream failed: ${res.status}`);

  const reader = res.body.pipeThrough(new TextDecoderStream()).getReader();
  let buffer = "";
  for (;;) {
    const { value, done } = await reader.read();
    if (done) break;
    buffer += value;
    let idx;
    while ((idx = buffer.indexOf("\n\n")) !== -1) {
      const block = buffer.slice(0, idx);
      buffer = buffer.slice(idx + 2);
      const data = block
        .split("\n")
        .filter((l) => l.startsWith("data:"))
        .map((l) => l.slice(5).trimStart())
        .join("\n");
      if (data) onEvent(data);
    }
  }
}
```

## 72: How do you test real-time code?

Test the protocol logic separately from the socket, by feeding messages into the handler and checking the state it produces. Use an integration test that starts a real server, connects two or more clients, and checks ordering, dedupe and fan-out. Add tests that kill the connection in the middle of a message exchange and check that the client reconnects and recovers. Fake timers help with backoff and heartbeats, but also run a few tests with real timers, because bugs often hide in the gap between timers and I/O.

## 73: How do you debug a WebSocket in browser DevTools?

Open the Network tab, filter by WS, and select the socket to see each frame with its direction, payload and time. Check the status of the handshake request, which should be 101, and look at the close event code when the socket ends. For SSE, the Network tab shows the event stream as a pending request, and you can watch events arrive as they come. Add a debug flag in your client that logs connection state changes with timestamps, because the frame list alone does not show your app's reconnect logic.

## 74: How do you handle a message that arrives after a component unmounts?

A socket listener outlives the component that added it, so it can call a setter on an unmounted component or update state that no screen shows. Remove the listener in the cleanup function, or use a subscribe function that returns an unsubscribe callback and call it on unmount. Keep the socket itself in a module-level or context-level store, not inside a component, so that navigation does not open a new connection each time. Check that the handler is idempotent, so a message delivered after unmount does no harm.

## 75: How do you connect WebSocket events to a React state store?

Create the socket once in a module or a context provider, and dispatch each message into the store, such as a Redux slice, a Zustand store or TanStack Query's cache. For frequent updates, write to the store outside React's render cycle, for example with Zustand's `subscribe` or a plain external store read through `useSyncExternalStore`. Components subscribe to only the slices they render. Updating a React state hook on every message in a large list causes unnecessary re-renders, so batch or throttle the updates before they reach components.

## 76: What are rooms and namespaces in socket.io?

A namespace is a separate communication channel on the same server, such as `/chat` and `/admin`, each with its own middleware and event handlers. A room is a named group of sockets inside a namespace that you can join and send to, for example `room:42`. Both are server-side constructs, and the client chooses the namespace when it connects. Rooms are the usual way to implement chat rooms or match channels, and namespaces separate different features that need different auth rules.

```js
// Node.js: socket.io rooms and namespaces
import { Server } from "socket.io";

const io = new Server(3000, { cors: { origin: "https://app.example.com" } });

io.of("/match").on("connection", (socket) => {
  socket.on("join", (matchId) => {
    socket.join(`match:${matchId}`);
  });
});

// Anywhere in the server, including after a Redis adapter is attached:
export const broadcastScore = (matchId, score) =>
  io.of("/match").to(`match:${matchId}`).emit("score", score);
```

## 77: What does socket.io add on top of raw WebSockets, and what does it cost?

Socket.io adds named events, acknowledgements (callbacks with replies), rooms, namespaces, automatic reconnection with buffering, a long-polling fallback and adapters for multi-server fan-out. The cost is a custom protocol, so non-socket.io clients cannot connect, extra bytes per message, and a larger client bundle. It also means you are tied to its server library for scaling. Choose it when you need its features and a fallback for hostile networks. Choose raw `ws` when you want a small, standard protocol and control over every byte.

## 78: How do you resync a client after a reconnect?

After reconnecting, the client sends its last known sequence number or version for each subscribed topic. The server replies with either the missing events, if they are still in the log, or a full snapshot if the gap is too large. The client must not apply events that arrive before the snapshot is loaded, so it should buffer them until the snapshot is applied. Keep the resync protocol explicit in the message design, because reconnect bugs are among the hardest to find in a real-time UI.

## 79: How do you keep a live sports scoreboard consistent after a reconnect?

Use the match's sequence number. When the client reconnects, it asks for the current score snapshot and the last event number, then applies new events in order. The score is a state, so the snapshot is almost always the correct source, and the event log only fills small gaps. Show a "live" indicator only after the resync completes, because a stale score displayed as live is worse than a short loading state. Avoid computing the score from a running sum on the client, since one missed event would make it wrong for the rest of the match.

## 80: How do you choose the update rate for a stock ticker in the UI?

Choose a rate that the eye can read, a few updates per second per visible row is typical, and render only the latest value for each symbol inside each interval. Server feeds may send thousands of ticks per second, so the server or a gateway should coalesce them before sending. Tell the user when the rate is limited, and keep the full-rate data available for charts that need every tick. Test with a realistic feed on a mid-range phone, because the main thread often becomes the bottleneck before the network does.

## 81: How does requestAnimationFrame help batch UI updates?

`requestAnimationFrame` schedules a callback before the next paint, so work done inside it appears on the next frame. If you schedule one callback per incoming message, the browser may run many callbacks in one frame, each updating the DOM. A better pattern sets a flag when data arrives, schedules a single frame callback if none is pending, and renders the latest state inside it. This caps rendering at the display rate and avoids layout thrashing. It also pauses automatically when the tab is hidden, which saves battery.

## 82: How do you handle collaborative cursors without flooding the network?

Cursor positions change constantly, but only the latest one matters. Send cursor updates at a capped rate, such as 10 to 20 per second, and coalesce them on the client before sending. The server can drop cursor updates for users who are not in the same view. Interpolate positions on the receiving side so motion looks smooth even at a low rate. Store cursors as ephemeral presence data, never in the document history, because they would bloat the log without helping anyone.

## 83: How does operational transformation work on a text document?

Operational transformation (OT) represents each edit as an operation, such as insert "x" at position 5 or delete 3 characters at position 10. When two clients edit from the same base version, a transform function rewrites one operation so it applies correctly after the other, for example by shifting an insert position past an earlier delete. A central server usually orders the operations and transforms them against each other before sending them out. OT works well for text with a central server, but the transform functions are hard to get right for every combination of operations.

## 84: What is Yjs and how does it sync a shared document?

Yjs is a JavaScript library that implements a CRDT for shared data such as text, maps and arrays. Each client holds a `Y.Doc`, makes local changes, and produces small binary updates that can be applied to any other copy in any order. Yjs guarantees that after all updates are exchanged, every copy holds the same content, without a central server deciding the order. A provider, such as `y-websocket`, moves the updates between clients, but it does not need to understand the content.

```js
// Browser: two-way text sync with Yjs over a WebSocket provider
import * as Y from "yjs";
import { WebsocketProvider } from "y-websocket";

const doc = new Y.Doc();
const provider = new WebsocketProvider(
  "wss://collab.example.com",
  "doc-42", // room name
  doc,
);
const text = doc.getText("body");

text.observe(() => {
  document.querySelector("#editor").value = text.toString();
});

// Local edit at position 0
text.insert(0, "Hello ");
```

## 85: How do you connect Yjs to a WebSocket provider and persist updates?

The `WebsocketProvider` sends the local updates to a server and applies the updates it receives, and it reconnects on its own. The server side can use the `y-websocket` server or its own handler that stores updates. Persist updates in a database, and periodically merge them into a single snapshot to keep startup fast. Yjs updates can be merged without changing the result, so the server can compact the log safely. Authenticate the connection in the server's upgrade handler, because the provider itself does not check permissions.

## 86: What is awareness in Yjs and how is it used?

Awareness is a separate, ephemeral state channel for things like user names, colours, cursor positions and selections. It is not part of the document, so it is not stored or merged, and each client's entry expires when it stops sending updates. Set your own state with `provider.awareness.setLocalStateField("user", {...})` and listen for changes with `awareness.on("change", ...)`. Use awareness for presence in collaborative editors, and keep the document for content only.

## 87: How does a WebRTC call get set up step by step?

The caller creates an `RTCPeerConnection`, adds its local media tracks, and creates an SDP offer with `createOffer()`. It sets that as its local description and sends it through the signaling server. The callee sets the offer as its remote description, creates an answer, sets it locally and sends it back. Both sides exchange ICE candidates as they are discovered, and once a candidate pair works, media flows directly or through a relay. The signaling channel carries these messages, and the media never passes through it.

## 88: How do ICE candidates get exchanged, and why do they arrive late?

ICE gathers candidates, which are possible addresses for the peer: host addresses, server-reflexive addresses from STUN, and relayed addresses from TURN. Each candidate is sent to the other side as soon as it is found, through the `icecandidate` event, so candidates arrive over several seconds rather than all at once. The connection tests candidate pairs in parallel and picks the best working one. Send candidates through the same signaling path as the offer, and add them on the remote side with `addIceCandidate`, buffering any that arrive before the remote description is set.

## 89: When do you use a mesh, an MCU or an SFU topology?

In a mesh, each participant sends its media to every other participant, which works for two or three people but uses bandwidth that grows with the square of the group size. An MCU (multipoint control unit) receives all streams, mixes them on the server into one stream per client, and sends that back, which saves client bandwidth but costs a lot of server CPU and adds latency. An SFU (selective forwarding unit) receives each stream once and forwards selected streams to each recipient without mixing, which is the common choice for groups of more than a few people.

## 90: How does an SFU reduce bandwidth compared with a mesh?

In a mesh, a client with N peers uploads its stream N-1 times. With an SFU, the client uploads its stream once and the server forwards copies to the others, so upload cost stays constant. Downloads still grow with the number of visible participants, which is why SFUs offer simulcast and layer selection, so each receiver gets the quality that fits its screen and network. The cost moves to the SFU's bandwidth and CPU, which you must size and place close to users.

## 91: How do you get camera and microphone access, and handle errors?

Call `navigator.mediaDevices.getUserMedia({ audio: true, video: true })` from a user action and in a secure context (HTTPS or localhost). The promise rejects with `NotAllowedError` when the user denies permission, `NotFoundError` when no device exists, and `NotReadableError` when another app holds the device. Handle each case with a message the user can act on, and offer a fallback, such as audio only, when video fails. Stop all tracks when the call ends, because the camera indicator stays on otherwise.

## 92: When do you use RTCDataChannel instead of a WebSocket?

An `RTCDataChannel` sends arbitrary data directly between two peers, with the option to skip reliability. It is useful when the data is large or latency-sensitive and both peers are online at the same time, such as file transfer between two browsers, a multiplayer game's peer-to-peer state, or shared controls in a call. It needs signaling and a connected peer, so a server-based WebSocket is still needed for most apps. Use a data channel when you want the traffic to avoid your servers.

## 93: How do you choose reliable or unreliable delivery for a data channel?

Set `ordered` and `maxRetransmits` or `maxPacketLifeTime` when you create the channel. Reliable and ordered mode behaves like TCP, which is right for file chunks or chat. Unreliable mode with `maxRetransmits: 0` drops lost packets, which suits positions in a game where a newer packet replaces the old one. Pick the mode per channel, so one slow message type does not hold up another. Test with simulated packet loss, because the difference only shows under bad networks.

## 94: How do you use WebTransport datagrams and streams?

A `WebTransport` session offers two ways to send data. Datagrams are unreliable and unordered, suitable for frequent state that a newer value replaces. Streams are reliable and ordered, and you can open many of them, so one lost packet only delays its own stream. Use `transport.datagrams.writable` for datagrams, and `transport.createBidirectionalStream()` for streams. The server must support HTTP/3, and you should test a fallback to WebSockets for clients where the API is missing.

## 95: How should a mobile app manage a real-time connection through the app lifecycle?

When the app goes to the background, the OS may suspend it within seconds and close the socket, so the connection cannot be relied on in the background. Save the last sequence number, close the socket cleanly when the app backgrounds, and on return reconnect and resync. Push notifications should carry enough data to show the new state, and the app should avoid keeping a connection just to receive messages that a push could deliver. Mobile web views and native wrappers handle this differently, so test on real devices.

## 96: What happens to a WebSocket in a background tab or a sleeping laptop?

Browsers throttle timers in background tabs, to about once per second and, under intensive throttling, to about once per minute, so heartbeats may be late. A sleeping laptop may keep the TCP connection in a half-open state until a timeout fires. The client's heartbeat timer may not run while the machine sleeps, so on wake the socket looks alive until the next write fails. Detect wake-up with a timestamp gap check, reconnect proactively, and resync. Do not assume that a quiet socket is a healthy one.

## 97: How do you detect network changes, and why are they unreliable?

`navigator.onLine` and the `online` and `offline` events report whether the device has a network interface, not whether your server is reachable. A captive portal or a broken route still reports online. The Network Information API (`navigator.connection`) gives a rough type and speed, but it is not supported in every browser. Use these signals only to trigger a faster reconnect check, and let the heartbeat decide whether the connection works.

## 98: What are the trade-offs of managed real-time services like Pusher, Ably or API Gateway WebSockets?

Managed services handle connection scaling, fan-out, presence and regional routing, so your team does not operate a fleet of socket servers. You pay per message or per connection, and you accept vendor limits on message size, channel counts and features. API Gateway WebSockets is a low-level service, so you still write the routing and state yourself, while Pusher and Ably provide channels, presence and history out of the box. Compare the cost at your expected message rate, the data residency rules and the exit path before you commit.

## 99: How do Supabase Realtime and Firebase Realtime Database support live UIs?

Supabase Realtime streams Postgres changes and broadcast or presence messages over WebSockets, and it applies the row-level security rules to changes that a client subscribes to. Firebase Realtime Database and Firestore sync a document tree or collection to clients with local caching and offline writes, and they resolve conflicts with simple rules. Both suit apps where the database is the source of truth and the UI mirrors it. They are less suited to custom protocols, very high fan-out of ephemeral events, or strict control over ordering, so check those limits early.

## 100: How do you design chat message storage for history and live delivery?

Store messages in a database partitioned by room, with the room ID and a time-ordered message ID as the key, so loading the latest page is a single range read. Publish each saved message to the live channel after it is committed, so live subscribers never see a message that failed to save. Load history through a paginated API, and use the live stream only for messages newer than the newest page. This split keeps history reads cheap and makes the live path small.

# Advanced Questions (101-150)

## 101: How would you design a chat app for millions of concurrent connections?

Split the system into a connection tier and a logic tier. The connection tier is a fleet of stateless-enough gateway servers that hold sockets, authenticate upgrades and forward frames. The logic tier handles message validation, storage, permissions and fan-out decisions, and it talks to gateways through a broker such as Redis Streams or NATS. Each gateway holds a bounded number of sockets, so you add gateways as connections grow. Storage is partitioned by room or conversation, and history is served over HTTP. Capacity planning starts from connections per gateway, messages per second per room and the fan-out ratio, and each of those drives a different part of the design.

## 102: How do you fan out one message to a million subscribers within a second?

A single process cannot write a million frames in a second, so fan-out must be split across many gateways. The broker sends each event to every gateway that has subscribers for the topic, and each gateway writes to its own sockets in parallel. Encode the message once and send the same bytes to every socket, instead of serialising per recipient. Use a tree of brokers or regional relays when one broker cannot push the total bytes. Measure the time from publish to the last socket write, because the slowest gateway sets the latency.

## 103: How would you design a live sports score system end to end?

Ingest official feeds from the data provider into a service that validates each event and assigns a per-match sequence number. The service writes the event to a durable log, updates the current score snapshot in a cache, and publishes the event to a broker topic per match. Gateways push events to subscribed clients and serve the snapshot on connect. Clients use the sequence number to detect gaps and resync. For scale, the bulk of traffic is read-only and tolerant of small delays, so you can run regional fan-out and send scores over SSE to browsers that only display them. Show a clear "delayed" label when the feed is behind.

## 104: How would you design a collaborative whiteboard?

Model the board as a set of objects with IDs, where each object has properties that are edited independently, which maps well to a CRDT or to a per-object version scheme. Clients send small operations, such as move, resize or add, and apply operations from others in any order. Cursors and selections are ephemeral presence data, sent at a capped rate. For persistence, store a snapshot plus recent operations per board, and compact the log periodically. Handle strokes, which can be thousands of points, by sending them in chunks and rendering them incrementally, so the UI stays responsive.

## 105: How would you design a stock ticker for thousands of symbols?

Ingest the exchange feed into a normaliser that keeps the latest value per symbol in memory and writes a time series to a store for charts. The fan-out layer sends each client only the symbols it watches, so a client with a watchlist of 50 symbols receives 50 streams, not the whole market. Coalesce updates per symbol at a fixed interval, such as 100 ms, so the rate per client is bounded. Subscriptions are changed with commands over the socket, and the server keeps a per-client symbol set. Measure both ingestion lag and delivery lag, because a ticker that is seconds behind is wrong even if it is smooth.

## 106: How do you run a WebSocket service across multiple regions?

Place gateways close to users, and keep the authoritative state in one region or in a regional log with replication. A client connects to the nearest gateway, and the gateway subscribes to topics in the home region through a cross-region broker link. Cross-region messages add latency and cost, so route each room to a home region and let only the users in other regions pay the extra hop. Decide what happens during a region failure: whether clients reconnect to another region and resync from a replicated log, or whether the feature degrades. Be explicit about which data may be stale.

## 107: How do you prevent a thundering herd after a server restart?

When a gateway restarts, all its clients reconnect at once, which can overload the remaining gateways and the auth service. Prevent this with jittered exponential backoff on the client, a connection rate limit on the gateway that returns a retry-after value, and a queue that admits connections at a steady rate. Spread the load by running many gateways, so one restart moves only a small share of connections. Cache auth results briefly, so the reconnect path does not hit the database for every socket. Load test the reconnect storm, because it is the failure that takes down the service during recovery.

## 108: How do you shed load on an overloaded real-time server?

Decide in advance which traffic can be dropped. Reject new connections first with a clear close code, then reduce the frequency of optional events such as typing and presence, and finally drop non-critical updates. Chat messages and writes should be the last to go. Use admission control based on a real signal, such as event loop lag, memory use or queue depth, not on a fixed connection count, because the cost per connection varies. Tell clients to back off so shedding does not turn into a retry storm.

## 109: How do you size a WebSocket server?

Estimate memory per connection, which includes the socket buffers, the application state for the user and the subscriptions. A socket costs memory for its buffers and state, but the real number depends on message sizes and the amount of per-user state, so measure it under load. Then check file descriptor limits (`ulimit -n`), ephemeral ports for outbound connections to the broker, and CPU per message at your peak rate. Plan for reconnect storms, which need headroom above the steady-state count. Pick a connections-per-gateway target only after a load test confirms that the gateway holds it with headroom.

## 110: What breaks first when a single server reaches 100,000 connections?

Usually the operating system limits come first: the file descriptor limit, the TCP accept backlog and the kernel's memory for socket buffers. After those are raised, Node.js or the chosen runtime faces event loop lag from per-message JSON parsing and from timers that fire for every connection, such as heartbeats. Garbage collection pauses rise as the heap grows with per-connection state. Fix these by raising OS limits, using one heartbeat timer for all sockets instead of one per socket, keeping per-connection objects small and running multiple processes per machine. Measure each change with the same load test.

## 111: Why separate a gateway tier from the business logic tier?

The gateway is long-lived and holds sockets, so it changes rarely and should be simple. The logic tier is short-lived per request, changes often and needs deploys without dropping connections. Separating them means you can deploy logic changes without reconnecting every user, and you can scale each tier by its own bottleneck. The cost is an extra hop and a protocol between the tiers that must be versioned. Keep the gateway free of business rules so that it needs no redeploy when permissions change.

## 112: How do you guarantee message order within one room when the room spans shards?

Do not split a room across shards if you need strict order. Assign each room to one partition, and make that partition the single writer that assigns sequence numbers. Consumers of that partition see events in order, and gateways forward them in that order. If one room becomes too hot for one partition, you must accept reduced ordering guarantees or split the room into sub-rooms with separate order domains, and say so in the product design. Clock-based ordering across shards cannot be trusted under clock skew.

## 113: How do you make a server command safe to retry?

Give every command a client-generated idempotency key and store the result against that key for a retention period. When a command arrives twice, return the stored result instead of applying it again. Use a unique constraint in the database as the last line of defence, so concurrent duplicates cannot both succeed. Commands such as "like" are naturally idempotent if the state is a set, while "add 1" is not, so change the command to set the state to a value. This matters more in real-time systems because the client retries automatically after a reconnect.

## 114: How would you design a presence system for 10 million users?

Presence needs to answer "who is online in this room" quickly, which is a set-membership problem at very large scale. Shard presence by user or by room, keep each shard in memory with TTL-based expiry, and refresh presence through the gateways rather than the logic tier. Publishing every online and offline change to every follower does not scale, so send presence only to users who are viewing a list, and batch changes into one message every few seconds. Accept approximate answers, and clearly show "about 12,000 online" rather than an exact count that changes every second.

## 115: How do you stop a noisy client from starving others?

Set per-connection and per-user quotas on message rate and bytes, and apply them in the gateway before the message reaches shared logic. A client that exceeds its quota gets a warning and then a disconnect with a clear close code. Fair scheduling matters inside the server too: process messages from each connection in round-robin, not in arrival order, so one chatty socket cannot delay others. Watch per-connection metrics to find the sources of load, because a few clients often cause most of the problems.

## 116: How do you use the bufferedAmount property in the ws library and act on it?

On the server, `ws.bufferedAmount` reports how many bytes are queued for a socket but not yet written to the network. A value that keeps growing means the client is too slow to read. The right action depends on the message: drop or coalesce updates when the amount passes a threshold, and close the socket if it stays high for too long. A slow consumer can otherwise use all the server's memory, since every queued message is held in process memory.

```js
// Node.js: protect against a slow consumer with ws
import { WebSocket } from "ws";
const MAX_BUFFERED = 1_000_000; // 1 MB per socket

function sendLatest(ws, payload, { droppable }) {
  if (ws.readyState !== WebSocket.OPEN) return;
  if (ws.bufferedAmount > MAX_BUFFERED) {
    if (droppable) return; // skip this update, the next one replaces it
    ws.close(4008, "slow consumer"); // critical messages cannot be dropped
    return;
  }
  ws.send(payload);
}
```

## 117: How do you rate-limit WebSocket messages per connection?

Use a token bucket per connection, with a refill rate that matches the normal behaviour of a client and a burst size that allows short spikes. Count the message size as well as the count, because a few large messages can cost more than many small ones. Apply the limit before parsing JSON, where possible, so a flood of malformed frames is cheap to reject. Reply with an error event, and close the connection after repeated violations. Keep the limit values in configuration, so you can tune them without a deploy.

## 118: How do you authorise subscriptions to a topic?

Check permissions every time a client subscribes, and check them again when the permission changes. A client must not receive events for a topic only because it knows the name. Use a server-side lookup from the user to their allowed topics, and reject subscription attempts that fail with a clear error. For broadcast channels, put the authorisation decision in the gateway, and make sure that a removed member stops receiving events within a bounded time, for example by re-checking on a timer or by receiving a revocation event.

## 119: What is cross-site WebSocket hijacking and how do you prevent it?

Cross-site WebSocket hijacking happens when a malicious page opens a WebSocket to your server, and the browser attaches the user's cookies, so the server treats the connection as authenticated. The defence is to check the `Origin` header during the upgrade and reject any origin that is not on your allowlist. Also avoid cookie-only authentication without an origin check, and use short-lived tokens for sensitive channels. Origin checks protect against browsers, but not against non-browser clients, which need their own credentials.

## 120: How do you validate the Origin header on a WebSocket upgrade?

Read the `origin` header from the upgrade request in your `verifyClient` hook or your `upgrade` handler, and compare it to an exact allowlist of your production and staging origins. Reject with a 403 when the header is missing or does not match. Do not use a substring check or a regular expression that matches `example.com.evil.net`. Note that the header can be absent for some non-browser clients, so decide explicitly whether to allow those and under which token rules.

```js
// Node.js: origin allowlist on the ws upgrade
import { WebSocketServer } from "ws";

const ALLOWED = new Set([
  "https://app.example.com",
  "https://staging.example.com",
]);

const wss = new WebSocketServer({
  port: 8080,
  verifyClient: ({ origin }, done) => {
    if (ALLOWED.has(origin)) return done(true);
    done(false, 403, "forbidden origin");
  },
});
```

## 121: What security risks come from putting tokens in URLs for WebSocket or SSE?

A token in the query string appears in server access logs, proxy logs, browser history and possibly in `Referer` headers when a page links out. Logs are often shared widely, so the token leaks beyond the user. Mitigate by using a short-lived, single-use ticket that the client gets from an authenticated HTTP call and exchanges during the upgrade, so the long-lived credential never appears in a URL. Scrub the query string from logs, and bind the ticket to the origin and user. Use cookies or the first-message auth for long-lived sessions.

## 122: How do you add authentication middleware in socket.io?

Socket.io runs middleware for each connection in the namespace before the `connection` event, and it can read the handshake auth object. Verify the token there, attach the user to `socket.data`, and call `next(new Error(...))` to reject the connection. Clients send the token in the `auth` option when they connect. Like any socket auth, the check must happen before the socket can join rooms, and permissions must be checked again per action.

```js
// Node.js: socket.io auth middleware
io.of("/chat").use(async (socket, next) => {
  try {
    const user = await verifyToken(socket.handshake.auth.token);
    socket.data.user = user;
    next();
  } catch {
    next(new Error("unauthorized"));
  }
});
```

## 123: How does TLS termination at a load balancer affect WebSocket and SSE?

When the load balancer terminates TLS, the backend receives plain HTTP or WebSocket traffic, so your code cannot see the client's TLS details without trust headers. The balancer must still forward the upgrade and must keep the TCP connection open for the idle timeout you configured. Client IP addresses come from `X-Forwarded-For`, so rate limits must trust only the balancer's addresses. Make sure the backend connection is also reused correctly, because a balancer that re-opens a connection for each message adds latency and loses state.

## 124: Why do proxies buffer SSE responses, and how do you stop it?

Many proxies and CDNs buffer response bodies to optimise throughput, which delays each event until a buffer fills. The client sees a burst of events late, or none until the stream ends. Disable buffering for the event stream, for example with `X-Accel-Buffering: no` for Nginx, and with the equivalent setting in your CDN. Also flush after each event on the server. Test the exact production path, because a local test without the proxy will never show the problem.

## 125: How do you deploy a WebSocket service without dropping connections?

Use a rolling deploy with a drain phase. The new instance starts and passes health checks, then the old instance stops accepting new connections, sends clients a close code that tells them to reconnect, and waits a grace period before exiting. Clients reconnect to the new instance with jittered backoff and resync. Set a maximum drain time, so one stuck connection does not block the deploy. Some providers support connection draining natively, so check the balancer's behaviour before relying on it.

## 126: How do you drain connections during a rolling deploy?

Mark the instance as draining so the load balancer stops sending it new connections, then send each connected client a close code, such as 1001 or a custom code like 4001, that tells the client to reconnect elsewhere. Clients that do not close within a grace period are terminated. Keep the drain time bounded and measure how long it takes in practice, since large fleets with many slow clients take longer than expected. Log how many connections were moved, so you can see whether the drain is hurting users.

## 127: How do you change a client protocol without breaking old clients?

Run both protocol versions on the server at the same time, and pick the version from the subprotocol name or a version field in the first message. Make new fields optional, and ignore unknown fields on the client. Ship the server change before the client change, so the server accepts the new format first. Track the share of clients on each version, and remove the old path only when that share is near zero. Browser tabs can stay open for weeks, so the deprecation window must be long.

## 128: How do CRDTs achieve convergence without a central server?

A CRDT (conflict-free replicated data type) is designed so that every operation commutes and every update is applied idempotently, so replicas that receive the same set of updates end up in the same state, regardless of order. Text CRDTs give each character a unique ID and a position relative to its neighbours, so concurrent inserts never collide. Deletes leave a tombstone, so later inserts still find their anchor. Because the merge is mathematical, a server only needs to store and relay updates, not decide the order.

## 129: What are the trade-offs between OT and CRDTs for a collaborative editor?

OT needs a central server to order operations and has a long history in products such as Google Docs, so it fits a server-centric model well. The transform rules are hard to prove correct for all operation pairs, and that has produced subtle bugs. CRDTs merge peer to peer and tolerate offline edits and out-of-order delivery, but their state is larger, with per-character IDs and tombstones that must be compacted. For a new product with offline support or a peer-to-peer design, CRDTs are common. For a server-controlled editor with small documents, OT is still a valid choice.

## 130: How do you garbage-collect tombstones in a CRDT document?

Tombstones are kept because a deleted item may still be the anchor for a concurrent insert. A tombstone can be removed only when every replica has seen the delete, which means the server must track the state vector of every client, or accept a rule such as "clients offline longer than 30 days must resync from a snapshot". Yjs keeps deleted content in a compact form and merges updates, so server-side compaction reduces storage. Plan this before launch, because a document that is never compacted grows with its edit history.

## 131: How do you handle offline edits that sync later?

Keep the local document as the source of truth on the client, save every update to local storage, and send the pending updates when the connection returns. CRDT updates merge without conflict dialogs, so the sync is a set union. OT needs the client to rebase its pending operations on the server's newer state, which is more work and more error-prone. Show the user a sync status, and limit how much history a client can buffer. Test with long offline sessions and concurrent edits, because most bugs appear in those cases.

## 132: How do you plan TURN capacity and cost?

Start from the number of calls that fail to connect directly, which you measure from ICE results. Multiply by the bitrate of each stream and the average call length to get peak relay bandwidth, then add headroom for peaks. TURN relays both directions, so a call that needs TURN costs about double the bandwidth of the media itself. Run TURN in several regions near users, and track the share of relayed candidates per network type, since corporate networks often need more relay than home networks. Cloud egress fees can dominate the cost, so compare them with a managed TURN provider.

## 133: How does an SFU handle simulcast and layer selection?

With simulcast, the sender publishes several encodings of the same video, such as high, medium and low resolution, to the SFU. The SFU forwards to each receiver the layer that matches its screen size and bandwidth, and it can switch layers without the sender renegotiating. The receiver can also ask for a different layer as the UI changes, such as when a thumbnail becomes the main view. This is the main reason SFUs scale better than mesh or MCU designs, and it moves the decision about quality to the server.

## 134: What causes NAT traversal failures in production calls, and how do you handle them?

Failures usually come from symmetric NAT, corporate firewalls that block UDP, or networks that allow only HTTP and HTTPS. Diagnose them from the ICE connection state and the selected candidate pair, which shows whether the call used host, server-reflexive or relay candidates. The fix is a TURN server reachable over TCP or TLS on port 443 as a fallback, plus a retry with a different ICE configuration when the first attempt fails. Show the user a clear message when no path works, instead of a call that stays silent.

## 135: How do you record a WebRTC call on the server?

A recording server joins the call as a peer, usually through an SFU, which forwards every track to it. The recorder receives the streams, muxes them, and writes files or pushes them to storage. Recording inside the SFU, or using a headless browser that joins the call, are two common options, and each has different CPU and latency costs. Notify all participants before recording starts, and store consent with the recording, because the legal requirements differ by region.

## 136: Which metrics show whether a real-time call or feed is healthy?

For calls, track round-trip time, jitter, packet loss in each direction, the frame rate and resolution received, and the ICE connection state. For data feeds, track end-to-end latency from the event timestamp to the paint, the reconnect rate, the gap rate detected by sequence numbers and the dropped-message count. The `RTCPeerConnection.getStats()` API gives the WebRTC numbers from the browser, which you can send to your metrics backend. Use percentiles, such as p95 and p99, because averages hide the users who suffer most.

## 137: How does the main thread limit a live UI, and how do Web Workers help?

The main thread runs JavaScript, layout and style, so a flood of messages that each trigger a re-render can make the page stutter. Move parsing, decoding and aggregation into a Web Worker, and send only the data the UI needs, in a compact form, to the main thread. Workers can also hold the socket, so parsing happens off the UI thread. Transferable objects, such as `ArrayBuffer`, move data without copying. Measure long tasks with the Performance API, because a short message handler that runs often can still block the frame.

## 138: How do you render 10,000 updates per second in a table without freezing the UI?

Do not render every update. Store the latest value per row in a typed or plain map, and render at the display rate with `requestAnimationFrame`. Use virtual scrolling so only the visible rows exist in the DOM, and update only the cells that changed, through direct DOM writes or a canvas for very dense views. Canvas or WebGL is better than the DOM when the table has thousands of visible cells that change constantly. Keep the sort order stable by updating the key index only when the ordering field changes.

## 139: How do you share one socket across several browser tabs?

A `SharedWorker` can hold one WebSocket for all tabs of the same origin, and it forwards messages to each tab through its `MessagePort`. This saves connections and keeps state consistent between tabs. Support is good in desktop browsers, but Safari on iOS and some Android WebViews have limited or no support, so keep a fallback that opens one socket per tab. A `BroadcastChannel` can replace the worker when only the messages need sharing, while the leader tab holds the socket. Elect a leader with the Web Locks API when the tab that holds the socket closes.

## 140: How do you design a live UI for mobile users on flaky networks and limited battery?

Assume the connection drops often, so the reconnect path must be fast and quiet. Reduce heartbeat frequency and message size, and batch updates on the server into one frame per interval for the phone. Avoid keeping radios busy for low-value data, and let the app use push notifications for the rare updates that matter when the app is closed. Show the last known state immediately from a local cache, then update it when the socket resyncs. Test with network throttling and with the device in low-power mode.

## 141: What should a push notification fallback do when the socket is not connected?

The socket is best effort while the app is open, and a push notification covers the case where the app is closed or suspended. Send the push when a user needs to know about an event and the socket for that user has no active connection, which the presence system can tell you. Keep the push payload small, and include enough data to render the notification without a fetch, or a pointer that the app uses to resync. Avoid sending a push for every message, because users disable notifications that are noisy.

## 142: How do you choose between WebSockets, SSE and WebTransport for a new product?

Start from the data flow. If the client mostly consumes data, use SSE, which is simple, works with HTTP tooling and reconnects by itself. If the client sends frequent messages and needs one connection for both directions, use WebSockets, which have the widest support and the largest set of libraries. Choose WebTransport when you need unreliable delivery or independent streams, and your users are on browsers and networks that support HTTP/3. Put the choice behind a transport interface so you can change it later, and test the fallback path on real networks.

## 143: What failure modes does Redis pub/sub have, and how do you handle them?

Pub/sub messages are not stored, so a subscriber that disconnects misses them, and a Redis failover can drop messages in flight. A slow subscriber can also build up output buffers on the Redis server, which Redis can disconnect with a client output buffer limit. Handle these by treating pub/sub as a notification, not the source of truth, and by having clients resync after a gap. Watch client output buffer and connection metrics, and set buffer limits deliberately. For durable fan-out, use Redis Streams or a broker with persistence.

## 144: How do you handle a split brain in a multi-node real-time cluster?

A split brain happens when a network partition leaves two groups of nodes, each believing it owns the same rooms, so both accept writes and assign sequence numbers. Prevent it with a consensus mechanism that elects one owner per room, such as a lease in etcd or ZooKeeper, and require a quorum before a node accepts writes. A node that loses its lease must stop assigning sequence numbers and close its clients. When the partition heals, reconcile by taking the log of the owner and resyncing the other side. Decide which operations are safe to accept during a partition, such as reads, and which must wait.

## 145: What should you monitor in a real-time system?

Monitor connections (open, opened per second, closed by code), message rates in and out, fan-out latency from publish to socket write, reconnect rate and the share of reconnects that needed a snapshot. Add event loop lag and memory per process, because those predict failure before errors appear. Track the broker lag and the subscriber count per topic. Alert on the user-visible symptoms, such as end-to-end latency at p99 and the rate of gap or snapshot events, not only on server CPU.

## 146: How do you load test a WebSocket service?

Generate realistic clients with a tool or script that opens connections at a controlled rate, sends realistic message mixes and receives fan-out. Measure connections held, delivery latency from the publish timestamp, error rates and reconnect behaviour when you kill servers in the middle of the test. Run the test from several machines, because a single generator can become the bottleneck and hide the server's limits. Include a reconnect storm scenario and a slow consumer scenario. Compare results with the same test on each release, so regressions show up early.

## 147: How do you assign rooms to servers, and what are the trade-offs of leader-based and leaderless designs?

A leader-based design gives each room one owner, found through a directory or consistent hashing, which makes ordering and sequence numbers simple. The trade-off is failover: when the owner dies, another node must take over and recover the state. A leaderless design, where any node accepts writes and merges them later, survives failures better but needs CRDTs or a merge rule, and it makes strict ordering hard. Consistent hashing reduces the number of rooms that move when nodes join or leave, and the directory must be updated with a lease so stale owners are fenced off.

## 148: How do you handle GDPR-style data deletion in a chat history log?

Append-only logs are hard to edit, so store personal data in a separate table or with encryption keys per user. Deleting the key makes the data unreadable everywhere, including in backups, which is the crypto-shredding approach. Keep the message structure in the log, but replace the content of deleted messages with a tombstone. Make sure the live fan-out path and caches also honour the deletion, because a copy in Redis or a client cache can outlive the database row. Test the deletion path end to end, including the search index.

## 149: Scenario: design a live comments feed for a video platform with one million viewers.

Most viewers only read, so use SSE or long-lived HTTP streams for the feed, served from a CDN edge or a regional fan-out tier. New comments are written to a log, sampled and batched into a feed of about one batch per second, so a million viewers do not each process every comment. Only a small number of viewers post, and their posts go through the write path with rate limits and spam checks. Moderation removes comments from the stream and the store. Show a sample of comments when the rate is extreme, and state the sampling in the UI. Measure both the viewers' perceived delay and the cost of each edge node.

## 150: Scenario: design the real-time layer for a multiplayer game lobby.

The lobby needs presence, chat, invitations and matchmaking status, but not the game loop, which runs on dedicated game servers. Use WebSockets for lobby events, with rooms per lobby and presence stored in a TTL store. Matchmaking runs as a service that writes matches to a queue, and the lobby pushes the result to each player. Once a match starts, clients connect to the game server, usually over WebTransport or WebRTC data channels if they need low latency and unreliable delivery. Keep auth at the lobby, issue a short-lived game ticket, and treat the lobby as a place where latency matters less than correctness.
