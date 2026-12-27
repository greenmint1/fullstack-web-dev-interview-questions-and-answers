# Socket.IO Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers about Socket.IO: 50 easy, 50 moderate and 50 advanced. The answers target Socket.IO 4.8 (the 4.8.x line, with 4.8.4 as the newest release at the time of writing) and the JavaScript and Node.js APIs. Server code uses the `socket.io` package and browser code uses `socket.io-client`.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Socket.IO?](#1-what-is-socketio)
- [2: How is Socket.IO different from the WebSocket API?](#2-how-is-socketio-different-from-the-websocket-api)
- [3: How do you install Socket.IO?](#3-how-do-you-install-socketio)
- [4: How do you start a basic Socket.IO server?](#4-how-do-you-start-a-basic-socketio-server)
- [5: How do you connect a browser client to the server?](#5-how-do-you-connect-a-browser-client-to-the-server)
- [6: What is the difference between socket.emit and io.emit on the server?](#6-what-is-the-difference-between-socketemit-and-ioemit-on-the-server)
- [7: How do you listen for events?](#7-how-do-you-listen-for-events)
- [8: Which built-in events does a server socket fire?](#8-which-built-in-events-does-a-server-socket-fire)
- [9: Which built-in events does the client socket fire?](#9-which-built-in-events-does-the-client-socket-fire)
- [10: What is a room?](#10-what-is-a-room)
- [11: How do you join and leave a room?](#11-how-do-you-join-and-leave-a-room)
- [12: How do you send an event to everyone in a room?](#12-how-do-you-send-an-event-to-everyone-in-a-room)
- [13: What is socket.broadcast?](#13-what-is-socketbroadcast)
- [14: What is socket.id and does it change?](#14-what-is-socketid-and-does-it-change)
- [15: What is an acknowledgement?](#15-what-is-an-acknowledgement)
- [16: How does a connection start?](#16-how-does-a-connection-start)
- [17: What is the default path for Socket.IO requests?](#17-what-is-the-default-path-for-socketio-requests)
- [18: How do you allow requests from another origin?](#18-how-do-you-allow-requests-from-another-origin)
- [19: How does reconnection work on the client by default?](#19-how-does-reconnection-work-on-the-client-by-default)
- [20: What is the difference between disconnect and disconnecting?](#20-what-is-the-difference-between-disconnect-and-disconnecting)
- [21: How do you send an event to one specific socket?](#21-how-do-you-send-an-event-to-one-specific-socket)
- [22: How do you send data during the handshake?](#22-how-do-you-send-data-during-the-handshake)
- [23: How do you reject a connection?](#23-how-do-you-reject-a-connection)
- [24: How do you disconnect a client from the server?](#24-how-do-you-disconnect-a-client-from-the-server)
- [25: What are reserved event names?](#25-what-are-reserved-event-names)
- [26: Can Socket.IO send binary data?](#26-can-socketio-send-binary-data)
- [27: Does Socket.IO guarantee that every message is delivered?](#27-does-socketio-guarantee-that-every-message-is-delivered)
- [28: How do you check whether a socket is connected?](#28-how-do-you-check-whether-a-socket-is-connected)
- [29: What does the autoConnect option do?](#29-what-does-the-autoconnect-option-do)
- [30: What is a namespace?](#30-what-is-a-namespace)
- [31: How does a client connect to a namespace?](#31-how-does-a-client-connect-to-a-namespace)
- [32: How do you add a listener that catches all incoming events?](#32-how-do-you-add-a-listener-that-catches-all-incoming-events)
- [33: How do you send an event to several rooms at once?](#33-how-do-you-send-an-event-to-several-rooms-at-once)
- [34: What does socket.volatile do?](#34-what-does-socketvolatile-do)
- [35: What does socket.compress do?](#35-what-does-socketcompress-do)
- [36: How do you send an event with no data?](#36-how-do-you-send-an-event-with-no-data)
- [37: What does the transports option do?](#37-what-does-the-transports-option-do)
- [38: What is socket.handshake?](#38-what-is-sockethandshake)
- [39: What is the difference between io.close and socket.disconnect?](#39-what-is-the-difference-between-ioclose-and-socketdisconnect)
- [40: How do you use Socket.IO with Express?](#40-how-do-you-use-socketio-with-express)
- [41: What is socket.data?](#41-what-is-socketdata)
- [42: How do you send an event with several arguments?](#42-how-do-you-send-an-event-with-several-arguments)
- [43: How do you stop the client from reconnecting?](#43-how-do-you-stop-the-client-from-reconnecting)
- [44: What is socket.active?](#44-what-is-socketactive)
- [45: Does Socket.IO send JavaScript objects as JSON?](#45-does-socketio-send-javascript-objects-as-json)
- [46: How do you remove a listener?](#46-how-do-you-remove-a-listener)
- [47: How do you listen for an event only once?](#47-how-do-you-listen-for-an-event-only-once)
- [48: What is the default port for Socket.IO?](#48-what-is-the-default-port-for-socketio)
- [49: How do you use Socket.IO on the same page as a non-Node server?](#49-how-do-you-use-socketio-on-the-same-page-as-a-non-node-server)
- [50: What is the difference between socket.emit on the server and socket.emit on the client?](#50-what-is-the-difference-between-socketemit-on-the-server-and-socketemit-on-the-client)

### Moderate Questions (51-100)

- [51: How do you split a large app into namespaces?](#51-how-do-you-split-a-large-app-into-namespaces)
- [52: How do you run a middleware only for one namespace?](#52-how-do-you-run-a-middleware-only-for-one-namespace)
- [53: How do you match namespaces with a pattern?](#53-how-do-you-match-namespaces-with-a-pattern)
- [54: How do acknowledgements work with a timeout?](#54-how-do-acknowledgements-work-with-a-timeout)
- [55: What is emitWithAck?](#55-what-is-emitwithack)
- [56: How do you use timeouts with emitWithAck on the server?](#56-how-do-you-use-timeouts-with-emitwithack-on-the-server)
- [57: How do you return an error from an acknowledgement?](#57-how-do-you-return-an-error-from-an-acknowledgement)
- [58: How do you read the list of sockets in a room?](#58-how-do-you-read-the-list-of-sockets-in-a-room)
- [59: How do you count the users in a room?](#59-how-do-you-count-the-users-in-a-room)
- [60: How does socket.rooms look for a new socket?](#60-how-does-socketrooms-look-for-a-new-socket)
- [61: How do you authenticate users with a JWT in middleware?](#61-how-do-you-authenticate-users-with-a-jwt-in-middleware)
- [62: What happens when a token expires during a connection?](#62-what-happens-when-a-token-expires-during-a-connection)
- [63: How do you send a message to all devices of one user?](#63-how-do-you-send-a-message-to-all-devices-of-one-user)
- [64: Why does a Node.js server need an adapter when it runs on more than one process?](#64-why-does-a-nodejs-server-need-an-adapter-when-it-runs-on-more-than-one-process)
- [65: What is the Redis adapter?](#65-what-is-the-redis-adapter)
- [66: How do you set up the Redis adapter?](#66-how-do-you-set-up-the-redis-adapter)
- [67: Why are sticky sessions needed when you scale Socket.IO?](#67-why-are-sticky-sessions-needed-when-you-scale-socketio)
- [68: How do you emit from a worker that does not run Socket.IO?](#68-how-do-you-emit-from-a-worker-that-does-not-run-socketio)
- [69: What happens when a client reconnects after a drop?](#69-what-happens-when-a-client-reconnects-after-a-drop)
- [70: How do you handle reconnection in the UI?](#70-how-do-you-handle-reconnection-in-the-ui)
- [71: Which client options control reconnection?](#71-which-client-options-control-reconnection)
- [72: How do you show a connection error to the user?](#72-how-do-you-show-a-connection-error-to-the-user)
- [73: How do you send a file from the browser to the server?](#73-how-do-you-send-a-file-from-the-browser-to-the-server)
- [74: How do you send a large file in chunks?](#74-how-do-you-send-a-large-file-in-chunks)
- [75: What does volatile help with?](#75-what-does-volatile-help-with)
- [76: How do you limit how often one client can send events?](#76-how-do-you-limit-how-often-one-client-can-send-events)
- [77: What does socket.use do?](#77-what-does-socketuse-do)
- [78: How do you validate event payloads?](#78-how-do-you-validate-event-payloads)
- [79: How do you send the same message to many users without many emits?](#79-how-do-you-send-the-same-message-to-many-users-without-many-emits)
- [80: What is the pingInterval option?](#80-what-is-the-pinginterval-option)
- [81: What is pingTimeout?](#81-what-is-pingtimeout)
- [82: Why does the connection drop behind an nginx proxy?](#82-why-does-the-connection-drop-behind-an-nginx-proxy)
- [83: How do you configure nginx for WebSocket traffic?](#83-how-do-you-configure-nginx-for-websocket-traffic)
- [84: What is socket.data and how is it different from socket.handshake?](#84-what-is-socketdata-and-how-is-it-different-from-sockethandshake)
- [85: How do you move sockets between rooms on every node?](#85-how-do-you-move-sockets-between-rooms-on-every-node)
- [86: What is the difference between io.to and socket.to?](#86-what-is-the-difference-between-ioto-and-socketto)
- [87: What is io.except?](#87-what-is-ioexcept)
- [88: How do you send an event to all nodes in a cluster?](#88-how-do-you-send-an-event-to-all-nodes-in-a-cluster)
- [89: How do you list all sockets in the cluster?](#89-how-do-you-list-all-sockets-in-the-cluster)
- [90: How do you use the Socket.IO server in tests?](#90-how-do-you-use-the-socketio-server-in-tests)
- [91: How do you close the server without dropping clients by surprise?](#91-how-do-you-close-the-server-without-dropping-clients-by-surprise)
- [92: How do you debug Socket.IO traffic?](#92-how-do-you-debug-socketio-traffic)
- [93: How do you send a notification to users who are offline?](#93-how-do-you-send-a-notification-to-users-who-are-offline)
- [94: How do you keep a chat history?](#94-how-do-you-keep-a-chat-history)
- [95: How do you show who is online?](#95-how-do-you-show-who-is-online)
- [96: How do you keep message order?](#96-how-do-you-keep-message-order)
- [97: How do you use Socket.IO with React?](#97-how-do-you-use-socketio-with-react)
- [98: How do you connect to Socket.IO from a Node.js script?](#98-how-do-you-connect-to-socketio-from-a-nodejs-script)
- [99: How do you send a message from a server to a client that only sent an HTTP request?](#99-how-do-you-send-a-message-from-a-server-to-a-client-that-only-sent-an-http-request)
- [100: How do you handle the upload progress of a large message?](#100-how-do-you-handle-the-upload-progress-of-a-large-message)

### Advanced Questions (101-150)

- [101: How is the Socket.IO protocol layered on Engine.IO?](#101-how-is-the-socketio-protocol-layered-on-engineio)
- [102: What does the upgrade from polling to WebSocket involve?](#102-what-does-the-upgrade-from-polling-to-websocket-involve)
- [103: Why is polling the first transport by default?](#103-why-is-polling-the-first-transport-by-default)
- [104: How does the in-memory adapter store rooms?](#104-how-does-the-in-memory-adapter-store-rooms)
- [105: How does the Redis adapter broadcast an event?](#105-how-does-the-redis-adapter-broadcast-an-event)
- [106: How does fetchSockets work across nodes with the Redis adapter?](#106-how-does-fetchsockets-work-across-nodes-with-the-redis-adapter)
- [107: What is the main weakness of Redis Pub/Sub for the adapter?](#107-what-is-the-main-weakness-of-redis-pubsub-for-the-adapter)
- [108: What is the Redis Streams adapter?](#108-what-is-the-redis-streams-adapter)
- [109: How do you use the Redis Streams adapter?](#109-how-do-you-use-the-redis-streams-adapter)
- [110: How do you choose between Redis Pub/Sub and Redis Streams?](#110-how-do-you-choose-between-redis-pubsub-and-redis-streams)
- [111: How does connection state recovery work on the server?](#111-how-does-connection-state-recovery-work-on-the-server)
- [112: How do you turn on connection state recovery?](#112-how-do-you-turn-on-connection-state-recovery)
- [113: How does the client know that recovery worked?](#113-how-does-the-client-know-that-recovery-worked)
- [114: What does connection state recovery not restore?](#114-what-does-connection-state-recovery-not-restore)
- [115: What does skipMiddlewares do during recovery?](#115-what-does-skipmiddlewares-do-during-recovery)
- [116: Which adapters support connection state recovery?](#116-which-adapters-support-connection-state-recovery)
- [117: How does connection state recovery behave across several nodes?](#117-how-does-connection-state-recovery-behave-across-several-nodes)
- [118: What is the ping heartbeat and why does it matter at scale?](#118-what-is-the-ping-heartbeat-and-why-does-it-matter-at-scale)
- [119: What is maxHttpBufferSize?](#119-what-is-maxhttpbuffersize)
- [120: What are perMessageDeflate and httpCompression?](#120-what-are-permessagedeflate-and-httpcompression)
- [121: What happens when many clients reconnect at once?](#121-what-happens-when-many-clients-reconnect-at-once)
- [122: How do you handle a slow client?](#122-how-do-you-handle-a-slow-client)
- [123: How do you avoid memory leaks in long-running servers?](#123-how-do-you-avoid-memory-leaks-in-long-running-servers)
- [124: Why is authentication in the connection middleware not enough?](#124-why-is-authentication-in-the-connection-middleware-not-enough)
- [125: What is cross-site WebSocket hijacking and how do you prevent it?](#125-what-is-cross-site-websocket-hijacking-and-how-do-you-prevent-it)
- [126: How do you check the Origin header in Socket.IO?](#126-how-do-you-check-the-origin-header-in-socketio)
- [127: What is the trade-off between namespaces and rooms for multi-tenant apps?](#127-what-is-the-trade-off-between-namespaces-and-rooms-for-multi-tenant-apps)
- [128: How do you design event names for a large app?](#128-how-do-you-design-event-names-for-a-large-app)
- [129: How do you version a Socket.IO protocol?](#129-how-do-you-version-a-socketio-protocol)
- [130: How do you make a retry safe when an ack is lost?](#130-how-do-you-make-a-retry-safe-when-an-ack-is-lost)
- [131: Does Socket.IO give exactly-once delivery?](#131-does-socketio-give-exactly-once-delivery)
- [132: How do you handle acknowledgement timeouts at scale?](#132-how-do-you-handle-acknowledgement-timeouts-at-scale)
- [133: What metrics should you track for a Socket.IO server?](#133-what-metrics-should-you-track-for-a-socketio-server)
- [134: What does io.engine.clientsCount show?](#134-what-does-ioengineclientscount-show)
- [135: How do you upgrade from Socket.IO 3 to 4?](#135-how-do-you-upgrade-from-socketio-3-to-4)
- [136: What is sticky session support in the Node.js cluster module?](#136-what-is-sticky-session-support-in-the-nodejs-cluster-module)
- [137: Scenario: How would you scale a chat app to 100,000 users on Kubernetes?](#137-scenario-how-would-you-scale-a-chat-app-to-100000-users-on-kubernetes)
- [138: Scenario: How would you build a live dashboard with many viewers?](#138-scenario-how-would-you-build-a-live-dashboard-with-many-viewers)
- [139: Scenario: How would you build a multiplayer game server?](#139-scenario-how-would-you-build-a-multiplayer-game-server)
- [140: Scenario: How would you sync data for a mobile app that goes offline?](#140-scenario-how-would-you-sync-data-for-a-mobile-app-that-goes-offline)
- [141: Scenario: How would you handle two devices that share one account?](#141-scenario-how-would-you-handle-two-devices-that-share-one-account)
- [142: Scenario: How would you handle a token that expires in the middle of a long upload?](#142-scenario-how-would-you-handle-a-token-that-expires-in-the-middle-of-a-long-upload)
- [143: Scenario: What do you do when a server node crashes during a deploy?](#143-scenario-what-do-you-do-when-a-server-node-crashes-during-a-deploy)
- [144: What happens if an event handler throws an error?](#144-what-happens-if-an-event-handler-throws-an-error)
- [145: Are large acknowledgement responses a problem?](#145-are-large-acknowledgement-responses-a-problem)
- [146: When should you choose Socket.IO over a raw WebSocket library like ws?](#146-when-should-you-choose-socketio-over-a-raw-websocket-library-like-ws)
- [147: When is Server-Sent Events a better choice than Socket.IO?](#147-when-is-server-sent-events-a-better-choice-than-socketio)
- [148: How do Socket.IO adapters work internally?](#148-how-do-socketio-adapters-work-internally)
- [149: How do you keep Socket.IO clients from overloading the server after a proxy timeout?](#149-how-do-you-keep-socketio-clients-from-overloading-the-server-after-a-proxy-timeout)
- [150: How would you debug a production incident where events are not reaching users?](#150-how-would-you-debug-a-production-incident-where-events-are-not-reaching-users)

---

# Easy Questions (1-50)

## 1: What is Socket.IO?

Socket.IO is a JavaScript library for real-time, two-way communication between a client and a server. It has a server package (`socket.io`) for Node.js and a client package (`socket.io-client`) for browsers and Node.js. It adds features on top of plain WebSockets, such as automatic reconnection, rooms, acknowledgements and fallback transports.

## 2: How is Socket.IO different from the WebSocket API?

The WebSocket API is a low-level browser API that only sends raw frames. Socket.IO is a protocol built on top of a transport (WebSocket or HTTP long polling). Both sides must use Socket.IO, so a plain WebSocket client cannot talk to a Socket.IO server. Socket.IO also handles reconnection, event names, and sending JSON or binary data for you.

## 3: How do you install Socket.IO?

Install the server package on the Node.js side and the client package in the app that runs in the browser.

```bash
npm install socket.io
npm install socket.io-client
```

## 4: How do you start a basic Socket.IO server?

Create an HTTP server and pass it to the `Server` constructor. Then listen for new connections.

```js
import { createServer } from "node:http";
import { Server } from "socket.io";

const httpServer = createServer();
const io = new Server(httpServer);

io.on("connection", (socket) => {
  console.log("connected", socket.id);
});

httpServer.listen(3000);
```

## 5: How do you connect a browser client to the server?

Import `io` from `socket.io-client` and call it with the server URL. Calling `io()` with no URL connects to the page's own origin.

```js
import { io } from "socket.io-client";

const socket = io("http://localhost:3000");

socket.on("connect", () => {
  console.log("connected with id", socket.id);
});
```

## 6: What is the difference between socket.emit and io.emit on the server?

`socket.emit` sends an event only to the one client linked to that socket. `io.emit` sends the event to every connected client in the default namespace. Use `socket.emit` for replies and `io.emit` for announcements that go to everyone.

## 7: How do you listen for events?

Use `on` to add a listener. The first argument is the event name and the second is a function that receives the data sent with the event. Both the server and the client use the same method.

```js
socket.on("chat message", (msg) => {
  console.log("received", msg);
});
```

## 8: Which built-in events does a server socket fire?

A server socket fires `disconnect` after the connection closes and `disconnecting` just before the socket leaves its rooms. The `connection` event is fired on the `io` server object when a new client connects, and it gives you the new `socket`.

## 9: Which built-in events does the client socket fire?

The client fires `connect` when the connection opens, `disconnect` when it closes, and `connect_error` when a connection attempt fails. The `connect_error` event receives an error object, which is useful for showing login or network problems.

## 10: What is a room?

A room is a named group of sockets on the server. A socket can join any number of rooms, and the server can send an event to all sockets in a room with one call. Rooms exist only on the server. The client never sees the room list unless you send it yourself.

## 11: How do you join and leave a room?

Call `socket.join` and `socket.leave` on the server with the room name. Both can take a string or an array of strings.

```js
io.on("connection", (socket) => {
  socket.on("join room", (roomName) => {
    socket.join(roomName);
  });

  socket.on("leave room", (roomName) => {
    socket.leave(roomName);
  });
});
```

## 12: How do you send an event to everyone in a room?

Use `io.to(room).emit(...)`. The `to` method returns a broadcast object, and `emit` sends the event to every socket in that room.

```js
io.to("room-42").emit("chat message", { text: "hello" });
```

## 13: What is socket.broadcast?

`socket.broadcast.emit` sends an event to every connected socket except the sender. It is handy for "user typing" or "user joined" notices that should not go back to the user who caused them.

## 14: What is socket.id and does it change?

`socket.id` is a string that identifies one connection. It is set when the connection is made. If the client reconnects after a network drop, it gets a new `socket.id` unless connection state recovery restores the old session. Do not use `socket.id` as a permanent user ID.

## 15: What is an acknowledgement?

An acknowledgement is a reply from the receiver to a sent event. The sender passes a callback as the last argument, and the receiver calls it with a response. This lets the sender know the message was handled.

```js
// client
socket.emit("save note", { text: "milk" }, (response) => {
  console.log(response.status); // "ok"
});

// server
socket.on("save note", (note, ack) => {
  // save the note here
  ack({ status: "ok" });
});
```

## 16: How does a connection start?

By default, the client first connects with HTTP long polling, which always works through proxies. It then tries to upgrade to a WebSocket. If the upgrade works, the connection continues over WebSocket. If it does not work, the connection stays on polling.

## 17: What is the default path for Socket.IO requests?

The default path is `/socket.io/`. The server and client must use the same path. If you change it, set the `path` option on the server and the client to the same value. Load balancers and reverse proxies also need to route this path to the Socket.IO server.

## 18: How do you allow requests from another origin?

Set the `cors` option when you create the server. Pass the allowed origins in the `origin` field.

```js
const io = new Server(httpServer, {
  cors: {
    origin: "https://app.example.com",
  },
});
```

## 19: How does reconnection work on the client by default?

When the connection drops, the client tries to reconnect on its own. By default it keeps trying forever (`reconnectionAttempts` is `Infinity`). The wait time starts at about 1 second (`reconnectionDelay`) and grows up to 5 seconds (`reconnectionDelayMax`), with some random jitter (`randomizationFactor`, 0.5 by default).

## 20: What is the difference between disconnect and disconnecting?

The `disconnect` event fires after the socket has left all its rooms and the connection is closed. The `disconnecting` event fires before that, while the socket still belongs to its rooms. Use `disconnecting` if you need to tell other members that the user is leaving.

## 21: How do you send an event to one specific socket?

Every socket joins a room named after its own `socket.id`. You can send to that room to reach only that socket. Store the id when the user connects, then use it later.

```js
io.to(targetSocketId).emit("private message", { text: "hi" });
```

## 22: How do you send data during the handshake?

On the client, pass an `auth` object to `io()`. On the server, read it from `socket.handshake.auth`. This is the usual place to send a token, since the data is not sent as a normal event.

```js
// client
const socket = io("http://localhost:3000", {
  auth: { token: "abc123" },
});

// server
io.on("connection", (socket) => {
  console.log(socket.handshake.auth.token);
});
```

## 23: How do you reject a connection?

Add a middleware with `io.use`. Call `next` with an error to reject the connection. The client gets a `connect_error` event with that message.

```js
io.use((socket, next) => {
  if (socket.handshake.auth.token) {
    return next();
  }
  next(new Error("missing token"));
});
```

## 24: How do you disconnect a client from the server?

Call `socket.disconnect()` on the server. Pass `true` to close the underlying connection too. Without `true`, the socket is removed but the low-level connection can stay open for a while.

```js
socket.disconnect(true);
```

## 25: What are reserved event names?

Some event names are used by Socket.IO itself. You should not use them for your own events. The list includes `connect`, `connect_error`, `disconnect`, `disconnecting`, `newListener` and `removeListener`. Pick names like `chat:message` or `order:updated` instead.

## 26: Can Socket.IO send binary data?

Yes. You can send a Node.js `Buffer`, an `ArrayBuffer` or a `Blob` in the browser as part of an event's arguments. Socket.IO sends binary data in a separate packet, so it is not converted to text. Binary data is still limited by the `maxHttpBufferSize` option on the server.

```js
// server
const image = await readFile("logo.png");
socket.emit("image", image);
```

## 27: Does Socket.IO guarantee that every message is delivered?

No. Socket.IO does not guarantee delivery by default. If a socket is disconnected when you emit, that event is lost unless you use connection state recovery or your own acknowledgement and retry logic. Use acknowledgements when you need to know that the other side got the message.

## 28: How do you check whether a socket is connected?

Read the `connected` property. It is `true` while the socket has an open connection and `false` otherwise. Check it before you send a message that must not be lost, or show the user an offline state based on it.

```js
if (socket.connected) {
  socket.emit("ping server");
}
```

## 29: What does the autoConnect option do?

By default, `io()` connects right away. Set `autoConnect: false` to create the socket without connecting. Then call `socket.connect()` when you are ready, for example after the user logs in.

```js
const socket = io("http://localhost:3000", { autoConnect: false });

// later
socket.connect();
```

## 30: What is a namespace?

A namespace is a separate communication channel on the same server. Each namespace has its own event listeners, rooms and middleware. The default namespace is `/`. Use namespaces to split features such as `/chat` and `/admin`.

## 31: How does a client connect to a namespace?

Put the namespace path in the URL you pass to `io()`. The client then joins that namespace instead of the default one.

```js
const adminSocket = io("http://localhost:3000/admin");
```

## 32: How do you add a listener that catches all incoming events?

Use `socket.onAny` on the receiving side. The listener gets the event name first, then the data. It is useful for logging or debugging. Use `socket.offAny` to remove it.

```js
socket.onAny((eventName, ...args) => {
  console.log("event", eventName, args);
});
```

## 33: How do you send an event to several rooms at once?

Pass an array of room names to `io.to`. Every socket in any of the rooms gets the event. A socket that is in more than one of those rooms still gets the event only once.

```js
io.to(["room-a", "room-b"]).emit("maintenance", { at: "22:00" });
```

## 34: What does socket.volatile do?

`socket.volatile.emit` sends an event only if the connection is open at that moment. If the client is not connected, the event is dropped and not buffered. Use it for data that gets stale quickly, such as a cursor position or a sensor reading.

```js
socket.volatile.emit("cursor", { x: 10, y: 40 });
```

## 35: What does socket.compress do?

`socket.compress(false).emit(...)` turns off per-message compression for one event. The default setting is to compress messages above a size threshold. Turn it off when the data is already compressed, such as an image.

## 36: How do you send an event with no data?

Pass only the event name to `emit`. The listener on the other side is called with no arguments.

```js
socket.emit("refresh");
```

## 37: What does the transports option do?

It sets which transport types the client may use and in what order. The default is `["polling", "websocket", "webtransport"]`. Set it to `["websocket"]` to skip long polling when you know WebSocket works, which avoids the upgrade step. Each transport still needs server support.

```js
const socket = io("http://localhost:3000", {
  transports: ["websocket"],
});
```

## 38: What is socket.handshake?

`socket.handshake` is an object with the data from the first request that opened the connection. It has fields such as `headers`, `query`, `auth`, `address` and `time`. Use it to read the client IP address, cookies, or the auth data sent by the client.

## 39: What is the difference between io.close and socket.disconnect?

`socket.disconnect` closes one client connection. `io.close` closes all connections in every namespace and also closes the HTTP server that the Socket.IO server is attached to. Use `io.close` when you shut down the whole server.

## 40: How do you use Socket.IO with Express?

Create the Express app, then pass the HTTP server created from it to Socket.IO. Express handles normal HTTP routes, and Socket.IO handles the real-time traffic on the same port.

```js
import express from "express";
import { createServer } from "node:http";
import { Server } from "socket.io";

const app = express();
const httpServer = createServer(app);
const io = new Server(httpServer);

httpServer.listen(3000);
```

## 41: What is socket.data?

`socket.data` is an object you can use to store values for one connection, such as the user ID or username. It is not sent to the client. Set it after you verify a user, then read it in other event handlers.

```js
socket.data.userId = "user-7";
```

## 42: How do you send an event with several arguments?

Pass each value after the event name. The listener gets the same values in the same order.

```js
socket.emit("move", "player-1", 10, 20);

socket.on("move", (playerId, x, y) => {
  console.log(playerId, x, y);
});
```

## 43: How do you stop the client from reconnecting?

Call `socket.disconnect()` on the client. This closes the connection and also stops automatic reconnection, because you closed it on purpose. You can also set the `reconnection` option to `false` when you create the socket.

## 44: What is socket.active?

`socket.active` is a boolean on the client. It is `true` when the socket will try to reconnect after a drop. It is `false` when the server or the client closed the connection on purpose, because then Socket.IO does not reconnect. Use it to decide whether to show a "reconnecting" message.

## 45: Does Socket.IO send JavaScript objects as JSON?

Yes. Socket.IO encodes the arguments of an event as JSON when it sends them. Plain objects, arrays, strings, numbers, booleans and `null` work. Values like `Date` become strings, and functions and class instances lose their methods. Send plain data that can be parsed on the other end.

## 46: How do you remove a listener?

Use `socket.off` with the same event name and the same function reference. Calling `socket.off` with only the event name removes all listeners for that event. Removing listeners is important in React or other UIs where the code may run more than once.

```js
function onMessage(msg) {
  console.log(msg);
}

socket.on("chat message", onMessage);
socket.off("chat message", onMessage);
```

## 47: How do you listen for an event only once?

Use `socket.once` on the client or the server. The listener runs for the next event with that name and is then removed automatically.

```js
socket.once("welcome", (data) => {
  console.log(data);
});
```

## 48: What is the default port for Socket.IO?

Socket.IO has no default port of its own. It uses the port of the HTTP server it is attached to. In the examples, port 3000 is used by convention. Set the port with the `listen` call on your HTTP server.

## 49: How do you use Socket.IO on the same page as a non-Node server?

Socket.IO needs a Socket.IO server, so you cannot connect to a plain WebSocket server from the Socket.IO client. Run a Socket.IO server (Node.js) and let the other backend send events through a shared channel such as Redis. Use the Redis emitter for that.

## 50: What is the difference between socket.emit on the server and socket.emit on the client?

Both send an event over the same connection. On the server, the event goes to the one client linked to that socket. On the client, the event goes to the server, and the server sees it on the socket that represents that client. Events flow in both directions, so each side can emit and listen.

# Moderate Questions (51-100)

## 51: How do you split a large app into namespaces?

Create one namespace per feature area and attach listeners to each. Each namespace keeps its own rooms, middleware and listeners, so events from one feature do not reach another. This also makes it easier to give each namespace its own access rules.

```js
const chat = io.of("/chat");
const admin = io.of("/admin");

chat.on("connection", (socket) => {
  socket.on("message", (text) => {
    chat.emit("message", text);
  });
});
```

## 52: How do you run a middleware only for one namespace?

Call `use` on that namespace instead of on `io`. The middleware runs only for connections to that namespace. Calling `io.use` affects only the default namespace, so use `io.of("/name").use` for other namespaces.

```js
io.of("/admin").use((socket, next) => {
  if (socket.data.role === "admin") {
    return next();
  }
  next(new Error("not allowed"));
});
```

## 53: How do you match namespaces with a pattern?

Pass a RegExp or a function to `io.of`. This lets one handler serve many namespaces, such as `/tenant-1`, `/tenant-2`. The `socket.nsp` property tells you which namespace the socket belongs to.

```js
io.of(/^\/tenant-\d+$/).on("connection", (socket) => {
  console.log("tenant namespace", socket.nsp.name);
});
```

## 54: How do acknowledgements work with a timeout?

Use `socket.timeout(ms)` before `emit`. If the receiver does not call the callback in time, the callback gets an error as its first argument. This stops your code from waiting forever for a client that is gone.

```js
socket.timeout(5000).emit("get report", { id: 9 }, (err, response) => {
  if (err) {
    console.log("no answer in time");
    return;
  }
  console.log(response);
});
```

## 55: What is emitWithAck?

`emitWithAck` is the promise version of an acknowledgement. It returns a promise that resolves with the response. Combine it with `timeout` so the promise rejects when the other side does not answer.

```js
try {
  const response = await socket
    .timeout(5000)
    .emitWithAck("get report", { id: 9 });
  console.log(response);
} catch (err) {
  console.log("timed out or failed");
}
```

## 56: How do you use timeouts with emitWithAck on the server?

The same pattern works on the server. Call `timeout` on a server socket before `emitWithAck` to send an event to one client and wait for its answer. Put the call in a `try` block because a missed answer rejects the promise.

## 57: How do you return an error from an acknowledgement?

There is no fixed format built into Socket.IO. A common pattern is to call the callback with an object that has a status or an error field. The sender checks that field and decides what to do.

```js
socket.on("rename", (newName, ack) => {
  if (!newName) {
    return ack({ ok: false, error: "name is required" });
  }
  ack({ ok: true });
});
```

## 58: How do you read the list of sockets in a room?

Use `fetchSockets` on a broadcast object, such as `io.in(room).fetchSockets()`. It returns a promise with a list of socket objects for that room. The list works across all server nodes when you use an adapter. Each item has `id`, `data` and `rooms`.

```js
const sockets = await io.in("room-42").fetchSockets();
console.log(sockets.map((s) => s.id));
```

## 59: How do you count the users in a room?

Call `fetchSockets` and read the length of the array. This is simple but it sends data for every socket. For large rooms, keep your own counter that is updated when sockets join and leave.

## 60: How does socket.rooms look for a new socket?

`socket.rooms` is a `Set` that contains the socket's own `id`, because each socket joins a room with its own id. Count only the other rooms if you want rooms that the app created.

```js
const appRooms = [...socket.rooms].filter((room) => room !== socket.id);
```

## 61: How do you authenticate users with a JWT in middleware?

Read the token from `socket.handshake.auth.token`, verify it, and store the user data on `socket.data`. If verification fails, call `next` with an error. Verify once in the middleware so each event handler can trust `socket.data`.

```js
import jwt from "jsonwebtoken";

io.use((socket, next) => {
  try {
    const payload = jwt.verify(
      socket.handshake.auth.token,
      process.env.JWT_SECRET,
    );
    socket.data.userId = payload.sub;
    next();
  } catch (err) {
    next(new Error("unauthorized"));
  }
});
```

## 62: What happens when a token expires during a connection?

The middleware only runs when the connection opens. An expired token does not disconnect the socket by itself. You can check the expiry time in your event handlers or send a `refresh` event from the client with a new token and update `socket.data`. For strict control, disconnect the socket when the token expires.

## 63: How do you send a message to all devices of one user?

Put every socket of the same user in a room named after the user ID, for example `user:42`. When you need to message that user, send to that room. This reaches all of the user's open tabs and phones at once.

```js
io.use((socket, next) => {
  socket.join(`user:${socket.data.userId}`);
  next();
});

io.to("user:42").emit("notification", { text: "new reply" });
```

## 64: Why does a Node.js server need an adapter when it runs on more than one process?

Each process has its own memory, so a room on one process does not know about sockets on another process. An adapter shares events between processes. Without one, `io.emit` only reaches the clients connected to the same process.

## 65: What is the Redis adapter?

The Redis adapter, `@socket.io/redis-adapter`, sends events between Socket.IO server processes through Redis. Each server publishes the event to Redis and the other servers forward it to their own clients. Use it to scale Socket.IO horizontally.

## 66: How do you set up the Redis adapter?

Create two Redis clients, one for publishing and one for subscribing. Pass them to `createAdapter` and set the adapter on the server. The package has to match the Socket.IO version.

```js
import { createClient } from "redis";
import { createAdapter } from "@socket.io/redis-adapter";
import { Server } from "socket.io";

const pubClient = createClient({ url: "redis://localhost:6379" });
const subClient = pubClient.duplicate();

await Promise.all([pubClient.connect(), subClient.connect()]);

const io = new Server(httpServer, {
  adapter: createAdapter(pubClient, subClient),
});
```

## 67: Why are sticky sessions needed when you scale Socket.IO?

HTTP long polling sends several requests during one connection. Each request must reach the same server process that holds the session. A load balancer with sticky sessions sends a client's requests to the same process. Without this, polling connections fail with "session ID unknown" errors.

## 68: How do you emit from a worker that does not run Socket.IO?

Use `@socket.io/redis-emitter`. It sends events to the Redis channel that the Socket.IO servers listen to. Background jobs can then notify clients without a Socket.IO server in the job process.

```js
import { createClient } from "redis";
import { Emitter } from "@socket.io/redis-emitter";

const redis = createClient({ url: "redis://localhost:6379" });
await redis.connect();

const emitter = new Emitter(redis);
emitter.to("room-42").emit("job done", { id: 7 });
```

## 69: What happens when a client reconnects after a drop?

The client gets a new `socket.id` and joins the namespace again. Its rooms are gone unless you add them again, and any events sent while it was offline are lost unless you use connection state recovery. Your app should re-join rooms and fetch missed data in the `connect` handler.

## 70: How do you handle reconnection in the UI?

Listen for `connect` and `disconnect` to update the status shown to the user. When `connect` fires after a reconnect, re-join rooms and request any data that changed while the client was offline.

```js
socket.on("connect", () => {
  socket.emit("join room", currentRoom);
  socket.emit("sync since", lastSeenId);
});
```

## 71: Which client options control reconnection?

The main options are `reconnection` (true or false), `reconnectionAttempts`, `reconnectionDelay`, `reconnectionDelayMax` and `randomizationFactor`. The `timeout` option sets how long one connection attempt can wait. Tune these for mobile apps where networks drop often.

## 72: How do you show a connection error to the user?

Listen to `connect_error`. The error object has a `message` field, and for middleware rejections it contains the message you passed to `next`. Use it to show "session expired" or "server unavailable" and send the user to a login page when needed.

```js
socket.on("connect_error", (err) => {
  if (err.message === "unauthorized") {
    window.location.href = "/login";
  }
});
```

## 73: How do you send a file from the browser to the server?

Read the file as an `ArrayBuffer` or send the `File` object directly, since Socket.IO supports binary data. Keep the file size under `maxHttpBufferSize`, or split the file into chunks and send each chunk with an acknowledgement. For large uploads, a normal HTTP upload is often a better choice.

## 74: How do you send a large file in chunks?

Split the file into pieces of a fixed size, send each piece with an acknowledgement, and wait for the reply before you send the next one. The receiver stores the pieces and checks the final size or a hash. This gives you a simple form of flow control.

## 75: What does volatile help with?

Volatile events are useful when newer data replaces older data, such as player positions in a game. If the connection is down, the old position is not worth sending later, so volatile drops it. Do not use volatile for chat messages or orders, because those must not be lost.

## 76: How do you limit how often one client can send events?

Use a per-socket counter or token bucket in a middleware for incoming packets. `socket.use` runs before each event handler, so you can drop or reject packets above a limit. Store the counter on `socket.data` or in a closure tied to the socket.

```js
io.on("connection", (socket) => {
  let count = 0;
  const timer = setInterval(() => (count = 0), 1000);

  socket.use((packet, next) => {
    count += 1;
    if (count > 20) {
      return next(new Error("rate limit"));
    }
    next();
  });

  socket.on("disconnect", () => clearInterval(timer));
});
```

## 77: What does socket.use do?

`socket.use` adds a middleware that runs for every incoming event on that socket, before the event listener. It gets the packet as an array, where the first item is the event name and the rest are the arguments. Call `next` to continue or pass an error to stop the event.

## 78: How do you validate event payloads?

Check the data at the start of each handler, or use a schema library such as Zod or Joi. Never trust the client. Reject payloads with a wrong shape or size and return an error through the acknowledgement. Validation in one place, such as `socket.use`, keeps handlers short.

## 79: How do you send the same message to many users without many emits?

Send once to a room and let the server handle delivery. Use `io.to(room).emit` for a group instead of looping over sockets and calling `emit` on each one. One call is faster and uses less server work.

## 80: What is the pingInterval option?

`pingInterval` is the time the server waits between heartbeat packets. The default is 25 seconds. Together with `pingTimeout`, it lets the server find dead connections, such as phones that went offline without a clean close.

```js
const io = new Server(httpServer, {
  pingInterval: 25000,
  pingTimeout: 20000,
});
```

## 81: What is pingTimeout?

`pingTimeout` is how long the server waits for a reply to a heartbeat before it closes the connection. The default is 20 seconds. If a client does not answer in time, the server marks the connection as dead and fires `disconnect`.

## 82: Why does the connection drop behind an nginx proxy?

Nginx closes idle connections after its own timeout, often 60 seconds. Socket.IO keeps the connection alive with pings, so the timeout should not trigger often. If you see drops, check `proxy_read_timeout` and the `Upgrade` and `Connection` headers, and make sure the proxy forwards WebSocket traffic.

## 83: How do you configure nginx for WebSocket traffic?

Set the `Upgrade` and `Connection` headers and use HTTP 1.1 for the upstream. Without these, the upgrade request fails and the client stays on long polling.

```nginx
location /socket.io/ {
  proxy_pass http://127.0.0.1:3000;
  proxy_http_version 1.1;
  proxy_set_header Upgrade $http_upgrade;
  proxy_set_header Connection "upgrade";
  proxy_set_header Host $host;
  proxy_read_timeout 120s;
}
```

## 84: What is socket.data and how is it different from socket.handshake?

`socket.handshake` is read-only data from the first HTTP request, such as headers and the auth payload. `socket.data` is an object you own, and you write to it when you verify a user or set state. Use `handshake` to read what the client sent, and `data` to keep what your server decided.

## 85: How do you move sockets between rooms on every node?

Use `io.in(room).socketsJoin(newRoom)` and `io.in(room).socketsLeave(room)`. These run on all nodes when the adapter is in use, so you can move a whole group of users with one call. Use them for things like "move everyone in the lobby to the game room".

```js
io.in("lobby").socketsLeave("lobby");
io.in("game-1").socketsJoin("game-1-players");
```

## 86: What is the difference between io.to and socket.to?

`io.to(room)` sends to every socket in the room, including the sender if it is in that room. `socket.to(room)` sends to every socket in the room except the sender. Use `socket.to` for "someone is typing" events that should not go back to the sender.

## 87: What is io.except?

`io.except(room)` sends an event to every socket that is not in the given room. It is handy for "send to everyone except the moderators" messages. It works with broadcast objects, so you can chain it with `emit`.

```js
io.except("moderators").emit("announcement", "maintenance at 22:00");
```

## 88: How do you send an event to all nodes in a cluster?

Use `io.serverSideEmit`. It sends an event to the other server processes without going to clients. Each process listens with `io.on` for that event name. Use it for internal messages, such as clearing a cache on every node.

```js
io.on("clear cache", (key) => {
  cache.delete(key);
});

io.serverSideEmit("clear cache", "user:42");
```

## 89: How do you list all sockets in the cluster?

Use `io.fetchSockets()`, which returns a promise with the sockets from every node when the adapter is set. It reads each socket's `id`, `data` and `rooms`. Avoid calling it often on large deployments because it asks each node for its data.

## 90: How do you use the Socket.IO server in tests?

Start the server on a random port in the test, connect one or more `socket.io-client` sockets to it, run the scenario and close everything at the end. Use `io.close` to stop the server after each test so ports are freed.

```js
import { io as ioClient } from "socket.io-client";

const port = 4000 + Math.floor(Math.random() * 1000);
httpServer.listen(port);
const socket = ioClient(`http://localhost:${port}`);
// test, then:
socket.disconnect();
io.close();
```

## 91: How do you close the server without dropping clients by surprise?

Stop accepting new connections first, for example by returning an error from a health check, then notify clients with an event such as `server:restarting`. Let clients reconnect to another node, and call `io.close` after a short delay. This is how you do rolling deploys without a flood of errors.

## 92: How do you debug Socket.IO traffic?

Set the `DEBUG` environment variable to `socket.io*` before you start the process. The library then logs packets, namespaces, and connection events. This is the first step when you cannot tell why an event is not reaching a client.

```bash
DEBUG=socket.io* node server.js
```

## 93: How do you send a notification to users who are offline?

Socket.IO only reaches open connections. Save the notification in a database, then send it through Socket.IO when the user connects. In the `connect` handler, query unread items for the user and send them to the new socket. Don't rely on events being buffered.

## 94: How do you keep a chat history?

Save each message to a database with an ID and a timestamp. When a client joins a room, send the last messages, or the messages after the last ID the client saw. Use acknowledgements to confirm the server saved the message before it shows as sent.

## 95: How do you show who is online?

Track connected users in a set or in Redis with a key per user that expires. Update it on `connect` and `disconnect`. With several nodes, use Redis rather than memory so all nodes see the same list.

## 96: How do you keep message order?

Socket.IO keeps events in order on one connection. Across reconnections or multiple nodes, the order is not guaranteed. Add a sequence number or timestamp to each message and sort on the client when it matters.

## 97: How do you use Socket.IO with React?

Create the socket outside the component or in a shared module, so it is not created again on each render. In `useEffect`, add listeners and return a cleanup that calls `socket.off` for each listener. This prevents duplicate handlers when the component mounts twice in development.

```js
useEffect(() => {
  const onMessage = (msg) => setMessages((prev) => [...prev, msg]);
  socket.on("chat message", onMessage);
  return () => socket.off("chat message", onMessage);
}, []);
```

## 98: How do you connect to Socket.IO from a Node.js script?

Use `socket.io-client` the same way as in the browser. Pass the server URL to `io()` and listen for events. It is useful for load tests, bots and integration tests.

```js
import { io } from "socket.io-client";

const socket = io("http://localhost:3000");
socket.on("connect", () => socket.emit("hello"));
```

## 99: How do you send a message from a server to a client that only sent an HTTP request?

Use the user's ID to find their open sockets and emit to their room. For example, an HTTP endpoint that finishes a background task can call `io.to("user:42").emit(...)`. This is a common way to push the result of a long job to the browser.

## 100: How do you handle the upload progress of a large message?

Send the file in chunks and let the client compute the progress from the chunks it sent and the acknowledgements it received. The server does not need to report progress unless the app needs it. Chunks also make it easy to resume after a drop.

# Advanced Questions (101-150)

## 101: How is the Socket.IO protocol layered on Engine.IO?

Socket.IO sits on top of Engine.IO, which manages the transport. Engine.IO handles HTTP polling, the WebSocket connection, upgrades and heartbeats. Socket.IO adds packet types such as CONNECT, EVENT, ACK and DISCONNECT, plus namespaces and IDs on top of that. Knowing the split helps when you debug transport problems versus application problems.

## 102: What does the upgrade from polling to WebSocket involve?

The client opens a polling connection and receives a session ID. It then opens a WebSocket with the same session ID and sends a probe packet. When the server answers with the probe reply, the client pauses polling and switches to WebSocket. If the probe fails, the client stays on polling.

## 103: Why is polling the first transport by default?

Polling works through almost every proxy and firewall, so the first request always succeeds. The upgrade then gives low latency where WebSocket is allowed. The cost is a few extra requests at connect time. If your network is known to allow WebSocket, use `transports: ["websocket"]` to skip the upgrade.

## 104: How does the in-memory adapter store rooms?

The default adapter keeps two maps in memory. One maps each room name to a set of socket IDs. The other maps each socket ID to the rooms it has joined. Broadcasts look up the room set and write to each socket. Everything is local to one process, so it is fast but not shared.

## 105: How does the Redis adapter broadcast an event?

When a node calls `io.to(room).emit`, the adapter sends a message to Redis on a channel. Every node subscribed to that channel receives the message and delivers it to its local sockets in the room. The sending node also delivers to its own sockets. Each node decides locally who gets the message.

## 106: How does fetchSockets work across nodes with the Redis adapter?

The node that calls `fetchSockets` sends a request on a Redis channel. Each other node replies with the data for its local sockets, and the calling node combines the replies. If a node does not answer before the timeout, its sockets are missing from the result. Plan for partial results during a node failure.

## 107: What is the main weakness of Redis Pub/Sub for the adapter?

Pub/Sub does not store messages. If a node is disconnected when a message is published, it never receives it. This means the Redis Pub/Sub adapter cannot support connection state recovery, because there is no stored log to replay from.

## 108: What is the Redis Streams adapter?

`@socket.io/redis-streams-adapter` uses Redis Streams instead of Pub/Sub. Messages are stored in a stream, and each node reads from its last position. That lets a node that was briefly disconnected catch up on missed messages. It also works with Valkey, a Redis-compatible server.

## 109: How do you use the Redis Streams adapter?

Create a Redis client with the `redis` or `ioredis` package and pass it to `createAdapter` from the streams adapter package. Set the adapter option on the `Server` object. The rest of your code stays the same.

```js
import { createClient } from "redis";
import { createAdapter } from "@socket.io/redis-streams-adapter";
import { Server } from "socket.io";

const redisClient = createClient({ url: "redis://localhost:6379" });
await redisClient.connect();

const io = new Server(httpServer, {
  adapter: createAdapter(redisClient),
});
```

## 110: How do you choose between Redis Pub/Sub and Redis Streams?

Pub/Sub is simple and has low latency, which fits most chat and presence apps. Streams keep a log, so they suit apps that need connection state recovery or want missed messages after a short outage. Streams need more Redis memory and cleanup of old entries, so measure before you switch.

## 111: How does connection state recovery work on the server?

When a client disconnects unexpectedly, the server keeps its session for a while. The session holds the socket ID, its rooms, its `data`, and the packets sent after the last one the client received. When the client reconnects with its old session, the server restores the session and sends the missed packets.

## 112: How do you turn on connection state recovery?

Pass the `connectionStateRecovery` option to the `Server` constructor. Set `maxDisconnectionDuration` to the longest gap you want to cover, in milliseconds. Use a finite value. A value of `Infinity` makes the server keep sessions forever.

```js
const io = new Server(httpServer, {
  connectionStateRecovery: {
    maxDisconnectionDuration: 2 * 60 * 1000,
    skipMiddlewares: false,
  },
});
```

## 113: How does the client know that recovery worked?

Check `socket.recovered` in the `connect` handler. It is `true` when the server restored the session and replayed missed events, and `false` when it created a new session. If it is `false`, your app should reload its state from the database.

```js
socket.on("connect", () => {
  if (!socket.recovered) {
    loadFullState();
  }
});
```

## 114: What does connection state recovery not restore?

Sessions are not stored for sockets that the server or client closed on purpose with `disconnect`. Recovery is not guaranteed in every case, so your code must still handle a missing session. The stored data is in server memory or in the adapter, so a restarted node may lose it.

## 115: What does skipMiddlewares do during recovery?

When recovery succeeds, the server can skip the connection middlewares for that reconnect. This makes recovery faster. The risk is that a user who was blocked during the outage can reconnect, because the auth check no longer runs. Use `skipMiddlewares: true` only when the checks are not needed for a restored session.

## 116: Which adapters support connection state recovery?

The in-memory adapter and the Redis Streams adapter support it. The MongoDB adapter also supports it. The Redis Pub/Sub adapter does not support it, because Pub/Sub does not store messages. Check the current recovery docs before you pick an adapter for this feature.

## 117: How does connection state recovery behave across several nodes?

The session must be found by the node that receives the reconnect. With the in-memory adapter on several nodes, a session on one node is not visible to another node, so recovery fails unless the reconnect reaches the same node. Use an adapter that stores sessions in a shared place, and keep sticky sessions in place for polling.

## 118: What is the ping heartbeat and why does it matter at scale?

The server sends a ping every `pingInterval` ms and expects a pong within `pingTimeout` ms. At scale, each connection sends regular heartbeats, so the total traffic grows with the number of clients. Raising the interval cuts load but makes dead connections take longer to detect.

## 119: What is maxHttpBufferSize?

It is the largest message the server accepts from a client, measured in bytes. The default is 1 MB. Larger messages cause the connection to close. Keep it small to protect memory, and send large data through chunks or HTTP.

## 120: What are perMessageDeflate and httpCompression?

`perMessageDeflate` controls WebSocket compression of each message, and `httpCompression` controls compression of polling responses. Both save bandwidth but cost CPU. Measure your payloads first: compression helps large JSON messages and does little for small, frequent ones.

## 121: What happens when many clients reconnect at once?

This is a thundering herd problem. Thousands of clients retry at the same time after a server restart and overload it. Use the default random jitter (`randomizationFactor`), set a higher `reconnectionDelayMax` for large fleets, and do rolling restarts so not all clients drop together.

## 122: How do you handle a slow client?

Socket.IO does not give you backpressure. If a client reads slowly, the server keeps buffering messages for it in memory. Use `volatile` for data that can be dropped, send less data, or disconnect clients whose buffers grow too large.

## 123: How do you avoid memory leaks in long-running servers?

Remove listeners when a socket disconnects, and do not add a new listener for each event without removing it. Clear timers in the `disconnect` handler. Do not store socket objects in global arrays without removing them. Empty rooms are cleaned up by the adapter, but your own maps are your job.

## 124: Why is authentication in the connection middleware not enough?

The middleware runs once, at connect time. A user's permissions can change while the socket stays open. Check permissions again in sensitive event handlers, for example before a delete or a payment, so a revoked user cannot keep acting on an old connection.

## 125: What is cross-site WebSocket hijacking and how do you prevent it?

A malicious site can open a WebSocket to your server, and the browser sends your cookies with it. Socket.IO's polling requests follow CORS rules, but a WebSocket handshake is not blocked by CORS in the same way. Check the `Origin` header in middleware and accept only your own origins. Combine this with token-based auth instead of cookies when possible.

## 126: How do you check the Origin header in Socket.IO?

Read `socket.handshake.headers.origin` in a middleware and compare it with a list of allowed origins. Reject unknown origins by calling `next` with an error. The `origin` option in `cors` only handles polling and CORS headers, so the check is still needed.

```js
const allowed = new Set(["https://app.example.com"]);

io.use((socket, next) => {
  if (allowed.has(socket.handshake.headers.origin)) {
    return next();
  }
  next(new Error("origin not allowed"));
});
```

## 127: What is the trade-off between namespaces and rooms for multi-tenant apps?

Namespaces separate tenants strongly, with their own middleware and listeners, but each namespace adds overhead. Rooms are cheap, so one namespace with a room per tenant is simpler to run. Use namespaces when tenants need different code or access rules, and rooms when they share the same logic.

## 128: How do you design event names for a large app?

Use a consistent pattern such as `resource:action`, for example `order:updated`. Keep payloads small and include an ID and a version field. Document each event with its payload shape. Changing a payload later breaks old clients, so add new fields instead of renaming old ones.

## 129: How do you version a Socket.IO protocol?

Send a protocol version in the handshake `auth` or query, and check it in middleware. Keep the server able to handle the previous version for a while. Stop old versions after clients have updated, and send a clear error through `connect_error`.

## 130: How do you make a retry safe when an ack is lost?

The sender can't tell if the receiver handled the event before the ack was lost. Add a unique ID to each request and have the receiver keep a record of IDs it has handled. If the same ID comes in again, return the saved result and do not repeat the side effect.

## 131: Does Socket.IO give exactly-once delivery?

No. Delivery is at most once for events that are lost, and it can repeat after a retry. Treat Socket.IO as at-least-once when you add retries, and make your handlers idempotent. Exactly-once behavior has to come from your own IDs and storage.

## 132: How do you handle acknowledgement timeouts at scale?

Pick timeouts that match real latency, and do not wait too long because each waiting promise holds memory. Use `timeout` with `emitWithAck` and handle the error by retrying with backoff or by saving the work for later. Track timeouts as a metric so you can see when a node is slow.

## 133: What metrics should you track for a Socket.IO server?

Track the number of connected clients with `io.engine.clientsCount`, events per second per namespace, reconnect rate, ack timeouts, and event handler latency. Also track memory and the number of rooms. A rise in reconnects often shows a network or deploy problem before users report it.

## 134: What does io.engine.clientsCount show?

It returns the number of open Engine.IO clients on that node. It counts the connections for this process only, not the whole cluster. Sum it across nodes, or export it to your metrics system from each process.

```js
setInterval(() => {
  metrics.gauge("socket_clients", io.engine.clientsCount);
}, 10000);
```

## 135: How do you upgrade from Socket.IO 3 to 4?

The protocol changed, so a 3.x client cannot connect to a 4.x server by default. Upgrade the server and the client together. If you have old clients, set `allowEIO3: true` on the server for the Engine.IO 3 protocol, which is used by Socket.IO 2.x clients. Test the upgrade on a staging server first.

## 136: What is sticky session support in the Node.js cluster module?

The Node.js `cluster` module forks several processes that share one port. The OS distributes connections between them, and a polling session can land on the wrong process. The `@socket.io/sticky` package routes each connection to the same worker by IP or session, so the polling requests hit the right process.

## 137: Scenario: How would you scale a chat app to 100,000 users on Kubernetes?

Run several Socket.IO pods behind a load balancer with sticky sessions and set the Redis adapter or the Redis Streams adapter. Store messages in a database and keep recent history in Redis. Use rolling deploys with a drain step, watch reconnect rates, and set resource limits for memory per pod.

## 138: Scenario: How would you build a live dashboard with many viewers?

Group viewers by the dashboard they watch and send updates to a room per dashboard. Batch updates on the server into one event every few hundred ms instead of one event per data point. Use `volatile` for values that are replaced by the next update, and send deltas rather than full data when possible.

## 139: Scenario: How would you build a multiplayer game server?

Run the game loop on the server with a fixed tick, and send only the state that changed. Use `volatile` for player positions, and reliable events for actions like a shot or a purchase. Keep one room per match, and use the Redis adapter if matches run on several nodes.

## 140: Scenario: How would you sync data for a mobile app that goes offline?

Store changes in a local queue on the device, and send them with IDs and versions when the socket connects. The server applies each change once, using the ID to skip repeats, and returns the latest state. Use connection state recovery for short drops and a full sync for long ones.

## 141: Scenario: How would you handle two devices that share one account?

Put each device in the user's room, so both get every event. Track devices with a unique ID per socket, and decide if an action should go to all devices or only to the one that caused it. Use `socket.to` for updates that the acting device does not need.

## 142: Scenario: How would you handle a token that expires in the middle of a long upload?

Check the token when the upload starts, then accept chunks for the upload's ID without checking the token each time. Set a time limit for the whole upload. If the token expires, ask the client to refresh it and continue with the same upload ID.

## 143: Scenario: What do you do when a server node crashes during a deploy?

Clients reconnect to another node. With connection state recovery, the sessions may come back. Without it, the app reloads state on `connect`. Check the logs for the crash, make sure the load balancer stopped sending traffic to the bad node, and review whether any events were lost.

## 144: What happens if an event handler throws an error?

In Node.js, an exception thrown in a listener can crash the process if nothing catches it. Wrap the body of async handlers in `try`/`catch`, and send the error back through the ack callback when the client is waiting. Log the error and keep the process running.

```js
socket.on("save", async (data, ack) => {
  try {
    await saveData(data);
    ack({ ok: true });
  } catch (err) {
    ack({ ok: false, error: "save failed" });
  }
});
```

## 145: Are large acknowledgement responses a problem?

They are, for the same reasons large events are. The response uses memory on both sides and counts against `maxHttpBufferSize`. Return only the fields the client needs, and send big results as links or in chunks.

## 146: When should you choose Socket.IO over a raw WebSocket library like ws?

Choose Socket.IO when you need rooms, namespaces, acknowledgements, reconnection and fallbacks, and you control both client and server. Choose `ws` when you need the plain WebSocket protocol for a client you do not control, such as a device or a third-party service. Socket.IO clients cannot talk to plain WebSocket servers.

## 147: When is Server-Sent Events a better choice than Socket.IO?

Server-Sent Events work well when data flows one way, from the server to the browser, such as a live feed. They use plain HTTP and reconnect on their own. Socket.IO is better when clients also send events often or need rooms and acknowledgements.

## 148: How do Socket.IO adapters work internally?

An adapter manages which sockets are in which rooms and sends broadcasts to them. The base class lives in the `socket.io-adapter` package. A custom adapter can store rooms and send broadcasts through any shared system. Write one only when the built-in adapters do not fit, since the contract is detailed and easy to get wrong.

## 149: How do you keep Socket.IO clients from overloading the server after a proxy timeout?

Set the proxy idle timeout longer than `pingInterval` plus `pingTimeout`, so heartbeats keep the connection open. Add jitter to the client reconnect delay. Monitor the reconnect rate, and roll out proxy changes during a quiet period.

## 150: How would you debug a production incident where events are not reaching users?

Start by checking whether the client is connected and in the right room. Look at the server logs with `DEBUG=socket.io*`, check the adapter connection to Redis, and compare `io.engine.clientsCount` on each node. Check the proxy logs for upgrade failures. Then reproduce the issue with a test client in the same room.
