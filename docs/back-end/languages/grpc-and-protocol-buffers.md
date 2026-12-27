# gRPC and Protocol Buffers Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions on gRPC and Protocol Buffers: 50 easy, 50 moderate and 50 advanced. The answers cover proto3 syntax and the editions model, with Node.js client and server code using `@grpc/grpc-js` (1.14 line) and `@grpc/proto-loader` (0.8 line). Where the protobuf editions model changes the picture, the answer says so.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is gRPC?](#1-what-is-grpc)
- [2: What are Protocol Buffers?](#2-what-are-protocol-buffers)
- [3: What is a .proto file?](#3-what-is-a-proto-file)
- [4: What does the package statement do in a .proto file?](#4-what-does-the-package-statement-do-in-a-proto-file)
- [5: What is a service in a .proto file?](#5-what-is-a-service-in-a-proto-file)
- [6: What is a message in Protocol Buffers?](#6-what-is-a-message-in-protocol-buffers)
- [7: What is a field number and why does it matter?](#7-what-is-a-field-number-and-why-does-it-matter)
- [8: What does the syntax line do?](#8-what-does-the-syntax-line-do)
- [9: Which scalar types does proto3 provide?](#9-which-scalar-types-does-proto3-provide)
- [10: What is the default value of a field in proto3?](#10-what-is-the-default-value-of-a-field-in-proto3)
- [11: How do you declare a list field?](#11-how-do-you-declare-a-list-field)
- [12: What is an enum in Protocol Buffers?](#12-what-is-an-enum-in-protocol-buffers)
- [13: What is a map field?](#13-what-is-a-map-field)
- [14: Which kinds of RPC methods does gRPC support?](#14-which-kinds-of-rpc-methods-does-grpc-support)
- [15: How is gRPC different from REST?](#15-how-is-grpc-different-from-rest)
- [16: Why does gRPC use HTTP/2?](#16-why-does-grpc-use-http2)
- [17: Is a protobuf message smaller than the same data in JSON?](#17-is-a-protobuf-message-smaller-than-the-same-data-in-json)
- [18: What is protoc?](#18-what-is-protoc)
- [19: What does @grpc/grpc-js do?](#19-what-does-grpcgrpc-js-do)
- [20: What does @grpc/proto-loader do?](#20-what-does-grpcproto-loader-do)
- [21: What is the difference between loadSync and load in proto-loader?](#21-what-is-the-difference-between-loadsync-and-load-in-proto-loader)
- [22: How do you load a .proto file in Node.js?](#22-how-do-you-load-a-proto-file-in-nodejs)
- [23: How do you create a gRPC server with @grpc/grpc-js?](#23-how-do-you-create-a-grpc-server-with-grpcgrpc-js)
- [24: How do you create a gRPC client with @grpc/grpc-js?](#24-how-do-you-create-a-grpc-client-with-grpcgrpc-js)
- [25: What do createInsecure credentials mean?](#25-what-do-createinsecure-credentials-mean)
- [26: What is a unary call?](#26-what-is-a-unary-call)
- [27: What is a server streaming call?](#27-what-is-a-server-streaming-call)
- [28: What is a client streaming call?](#28-what-is-a-client-streaming-call)
- [29: What is a bidirectional streaming call?](#29-what-is-a-bidirectional-streaming-call)
- [30: How do you read a response from a server streaming call in Node.js?](#30-how-do-you-read-a-response-from-a-server-streaming-call-in-nodejs)
- [31: What are gRPC status codes?](#31-what-are-grpc-status-codes)
- [32: How do you return an error from a grpc-js server method?](#32-how-do-you-return-an-error-from-a-grpc-js-server-method)
- [33: What is a deadline?](#33-what-is-a-deadline)
- [34: What is metadata in gRPC?](#34-what-is-metadata-in-grpc)
- [35: What does the import statement do in a .proto file?](#35-what-does-the-import-statement-do-in-a-proto-file)
- [36: What are well-known types?](#36-what-are-well-known-types)
- [37: What is a service stub?](#37-what-is-a-service-stub)
- [38: Can a browser call a gRPC server directly?](#38-can-a-browser-call-a-grpc-server-directly)
- [39: What is gRPC-Web?](#39-what-is-grpc-web)
- [40: What is Connect?](#40-what-is-connect)
- [41: What is buf?](#41-what-is-buf)
- [42: What is the difference between a message and a JavaScript object in grpc-js?](#42-what-is-the-difference-between-a-message-and-a-javascript-object-in-grpc-js)
- [43: How do you respond with no data in a grpc-js handler?](#43-how-do-you-respond-with-no-data-in-a-grpc-js-handler)
- [44: How do you shut down a grpc-js server?](#44-how-do-you-shut-down-a-grpc-js-server)
- [45: What does keepCase do in proto-loader?](#45-what-does-keepcase-do-in-proto-loader)
- [46: What do the longs and enums options do in proto-loader?](#46-what-do-the-longs-and-enums-options-do-in-proto-loader)
- [47: Why can't you tell an unset scalar field from a field set to zero in proto3?](#47-why-cant-you-tell-an-unset-scalar-field-from-a-field-set-to-zero-in-proto3)
- [48: What is the difference between a request and a response message?](#48-what-is-the-difference-between-a-request-and-a-response-message)
- [49: What is the wire format?](#49-what-is-the-wire-format)
- [50: What does error.details contain in a grpc-js error?](#50-what-does-errordetails-contain-in-a-grpc-js-error)

### Moderate Questions (51-100)

- [51: How do you add a field to a message without breaking existing clients?](#51-how-do-you-add-a-field-to-a-message-without-breaking-existing-clients)
- [52: What does the reserved keyword do?](#52-what-does-the-reserved-keyword-do)
- [53: What is a oneof and how do you read it in Node.js?](#53-what-is-a-oneof-and-how-do-you-read-it-in-nodejs)
- [54: Do message fields have presence in proto3?](#54-do-message-fields-have-presence-in-proto3)
- [55: What is the difference between optional and a plain scalar field in proto3?](#55-what-is-the-difference-between-optional-and-a-plain-scalar-field-in-proto3)
- [56: How do you handle 64-bit integers in JavaScript?](#56-how-do-you-handle-64-bit-integers-in-javascript)
- [57: How are bytes fields represented in grpc-js?](#57-how-are-bytes-fields-represented-in-grpc-js)
- [58: How do you use google.protobuf.Timestamp in Node.js?](#58-how-do-you-use-googleprotobuftimestamp-in-nodejs)
- [59: Which changes to a .proto file are breaking?](#59-which-changes-to-a-proto-file-are-breaking)
- [60: Why are enum values safe to add but risky to remove?](#60-why-are-enum-values-safe-to-add-but-risky-to-remove)
- [61: How do you version a gRPC API?](#61-how-do-you-version-a-grpc-api)
- [62: What is a channel in gRPC?](#62-what-is-a-channel-in-grpc)
- [63: What is the default maximum message size in grpc-js?](#63-what-is-the-default-maximum-message-size-in-grpc-js)
- [64: How do you enable keepalive pings?](#64-how-do-you-enable-keepalive-pings)
- [65: How do you set up mutual TLS in grpc-js?](#65-how-do-you-set-up-mutual-tls-in-grpc-js)
- [66: How do you cancel an in-flight unary call?](#66-how-do-you-cancel-an-in-flight-unary-call)
- [67: How do you read a streaming response with async iteration?](#67-how-do-you-read-a-streaming-response-with-async-iteration)
- [68: How do you send a stream of requests from a client in grpc-js?](#68-how-do-you-send-a-stream-of-requests-from-a-client-in-grpc-js)
- [69: What is backpressure in a gRPC stream?](#69-what-is-backpressure-in-a-grpc-stream)
- [70: How do you know when the server has finished sending in a bidirectional call?](#70-how-do-you-know-when-the-server-has-finished-sending-in-a-bidirectional-call)
- [71: How do you pass multiple .proto files that import each other?](#71-how-do-you-pass-multiple-proto-files-that-import-each-other)
- [72: What is gRPC server reflection?](#72-what-is-grpc-server-reflection)
- [73: How do you write an integration test for a grpc-js server?](#73-how-do-you-write-an-integration-test-for-a-grpc-js-server)
- [74: What are the common status codes and when should a client retry?](#74-what-are-the-common-status-codes-and-when-should-a-client-retry)
- [75: Are gRPC retries automatic?](#75-are-grpc-retries-automatic)
- [76: How does client side load balancing work?](#76-how-does-client-side-load-balancing-work)
- [77: How do you set a default deadline for all calls?](#77-how-do-you-set-a-default-deadline-for-all-calls)
- [78: How does a deadline travel across services?](#78-how-does-a-deadline-travel-across-services)
- [79: What is an open enum in proto3?](#79-what-is-an-open-enum-in-proto3)
- [80: How do you convert a proto-loader enum value back to a number?](#80-how-do-you-convert-a-proto-loader-enum-value-back-to-a-number)
- [81: What does defaults: true do in proto-loader?](#81-what-does-defaults-true-do-in-proto-loader)
- [82: How do you write pagination in a gRPC API?](#82-how-do-you-write-pagination-in-a-grpc-api)
- [83: How do you make a create call safe to retry?](#83-how-do-you-make-a-create-call-safe-to-retry)
- [84: What does google.protobuf.Any do?](#84-what-does-googleprotobufany-do)
- [85: How do you use google.protobuf.Struct?](#85-how-do-you-use-googleprotobufstruct)
- [86: What is grpc-gateway or JSON transcoding?](#86-what-is-grpc-gateway-or-json-transcoding)
- [87: What is buf breaking used for?](#87-what-is-buf-breaking-used-for)
- [88: What naming style does the protobuf style guide recommend?](#88-what-naming-style-does-the-protobuf-style-guide-recommend)
- [89: What is the JSON name of a field?](#89-what-is-the-json-name-of-a-field)
- [90: How do you generate TypeScript types for a grpc-js project?](#90-how-do-you-generate-typescript-types-for-a-grpc-js-project)
- [91: Why should one gRPC client be shared across a process?](#91-why-should-one-grpc-client-be-shared-across-a-process)
- [92: How do you close a client connection?](#92-how-do-you-close-a-client-connection)
- [93: What happens when a client sends a field the server does not know?](#93-what-happens-when-a-client-sends-a-field-the-server-does-not-know)
- [94: What is the difference between a status error and a normal error in a handler?](#94-what-is-the-difference-between-a-status-error-and-a-normal-error-in-a-handler)
- [95: How do you send extra information with an error?](#95-how-do-you-send-extra-information-with-an-error)
- [96: What is the rich error model in gRPC?](#96-what-is-the-rich-error-model-in-grpc)
- [97: How would you validate input in a grpc-js handler?](#97-how-would-you-validate-input-in-a-grpc-js-handler)
- [98: What is the difference between a request timeout and a server processing timeout?](#98-what-is-the-difference-between-a-request-timeout-and-a-server-processing-timeout)
- [99: How do you run a gRPC service behind a load balancer?](#99-how-do-you-run-a-grpc-service-behind-a-load-balancer)
- [100: What are the main benefits and costs of choosing gRPC for a public API?](#100-what-are-the-main-benefits-and-costs-of-choosing-grpc-for-a-public-api)

### Advanced Questions (101-150)

- [101: How does a gRPC call map onto HTTP/2 frames?](#101-how-does-a-grpc-call-map-onto-http2-frames)
- [102: What is the length prefix on each gRPC message?](#102-what-is-the-length-prefix-on-each-grpc-message)
- [103: Why does gRPC put the status in trailers instead of the first headers?](#103-why-does-grpc-put-the-status-in-trailers-instead-of-the-first-headers)
- [104: How does varint encoding work in protobuf?](#104-how-does-varint-encoding-work-in-protobuf)
- [105: Why are negative int32 values expensive in protobuf?](#105-why-are-negative-int32-values-expensive-in-protobuf)
- [106: What is packed encoding for repeated scalar fields?](#106-what-is-packed-encoding-for-repeated-scalar-fields)
- [107: How does protobuf handle unknown fields?](#107-how-does-protobuf-handle-unknown-fields)
- [108: What goes wrong when code depends on implicit default values in proto3?](#108-what-goes-wrong-when-code-depends-on-implicit-default-values-in-proto3)
- [109: How do editions change field presence?](#109-how-do-editions-change-field-presence)
- [110: What rules apply to map fields when the same key appears twice?](#110-what-rules-apply-to-map-fields-when-the-same-key-appears-twice)
- [111: How does HTTP/2 flow control affect gRPC throughput?](#111-how-does-http2-flow-control-affect-grpc-throughput)
- [112: What is head-of-line blocking and how does HTTP/2 change it?](#112-what-is-head-of-line-blocking-and-how-does-http2-change-it)
- [113: What limits the number of concurrent streams on a connection?](#113-what-limits-the-number-of-concurrent-streams-on-a-connection)
- [114: How does protobuf decoding affect the Node.js event loop?](#114-how-does-protobuf-decoding-affect-the-nodejs-event-loop)
- [115: How should a server handle a slow client in a server streaming call?](#115-how-should-a-server-handle-a-slow-client-in-a-server-streaming-call)
- [116: How do you avoid memory spikes from very large messages?](#116-how-do-you-avoid-memory-spikes-from-very-large-messages)
- [117: What is GOAWAY and why does it matter for long-lived streams?](#117-what-is-goaway-and-why-does-it-matter-for-long-lived-streams)
- [118: How do idle timeouts on proxies break gRPC streams?](#118-how-do-idle-timeouts-on-proxies-break-grpc-streams)
- [119: How do you do a graceful shutdown of a grpc-js server?](#119-how-do-you-do-a-graceful-shutdown-of-a-grpc-js-server)
- [120: How do you carry request context such as user ID or trace ID through a grpc-js server?](#120-how-do-you-carry-request-context-such-as-user-id-or-trace-id-through-a-grpc-js-server)
- [121: How do you handle an error in the middle of a server streaming call?](#121-how-do-you-handle-an-error-in-the-middle-of-a-server-streaming-call)
- [122: Why should you limit recursion depth and message size for untrusted input?](#122-why-should-you-limit-recursion-depth-and-message-size-for-untrusted-input)
- [123: Should you load .proto files from user input?](#123-should-you-load-proto-files-from-user-input)
- [124: Where should authentication live in a gRPC service?](#124-where-should-authentication-live-in-a-grpc-service)
- [125: How do you handle client IP addresses behind a load balancer?](#125-how-do-you-handle-client-ip-addresses-behind-a-load-balancer)
- [126: How do you evolve a field's type without breaking consumers?](#126-how-do-you-evolve-a-fields-type-without-breaking-consumers)
- [127: Is changing a singular field to repeated safe?](#127-is-changing-a-singular-field-to-repeated-safe)
- [128: How do you catch breaking .proto changes before release?](#128-how-do-you-catch-breaking-proto-changes-before-release)
- [129: How should teams share .proto files across many services?](#129-how-should-teams-share-proto-files-across-many-services)
- [130: How do protobuf and JSON canonical forms differ?](#130-how-do-protobuf-and-json-canonical-forms-differ)
- [131: How do you compare serialization speed for two protobuf options?](#131-how-do-you-compare-serialization-speed-for-two-protobuf-options)
- [132: When should you batch small messages instead of sending each one?](#132-when-should-you-batch-small-messages-instead-of-sending-each-one)
- [133: How do you add tracing and metrics to gRPC calls?](#133-how-do-you-add-tracing-and-metrics-to-grpc-calls)
- [134: How does gRPC health checking work?](#134-how-does-grpc-health-checking-work)
- [135: How do you protect a server from being overloaded by gRPC calls?](#135-how-do-you-protect-a-server-from-being-overloaded-by-grpc-calls)
- [136: What is a retry budget and why does it matter?](#136-what-is-a-retry-budget-and-why-does-it-matter)
- [137: What is hedging in gRPC?](#137-what-is-hedging-in-grpc)
- [138: Why are bidirectional streams harder to scale than unary calls?](#138-why-are-bidirectional-streams-harder-to-scale-than-unary-calls)
- [139: How do oneof and enum changes interact in an evolving schema?](#139-how-do-oneof-and-enum-changes-interact-in-an-evolving-schema)
- [140: How would you design an upload API for a file of several gigabytes?](#140-how-would-you-design-an-upload-api-for-a-file-of-several-gigabytes)
- [141: What is the best way to write a test that catches wire incompatibility?](#141-what-is-the-best-way-to-write-a-test-that-catches-wire-incompatibility)
- [142: How do you migrate a REST API to gRPC without a big bang?](#142-how-do-you-migrate-a-rest-api-to-grpc-without-a-big-bang)
- [143: A grpc-js client sees UNAVAILABLE for a few seconds every few minutes. What do you check?](#143-a-grpc-js-client-sees-unavailable-for-a-few-seconds-every-few-minutes-what-do-you-check)
- [144: Your Node.js gRPC service's memory keeps growing under streaming load. Where do you look?](#144-your-nodejs-grpc-services-memory-keeps-growing-under-streaming-load-where-do-you-look)
- [145: P99 latency spikes after a deploy, and the CPU is high. How do you narrow it down?](#145-p99-latency-spikes-after-a-deploy-and-the-cpu-is-high-how-do-you-narrow-it-down)
- [146: Clients open a new channel for every request and latency is poor. Why?](#146-clients-open-a-new-channel-for-every-request-and-latency-is-poor-why)
- [147: How would you decide between gRPC and a message queue for service-to-service events?](#147-how-would-you-decide-between-grpc-and-a-message-queue-for-service-to-service-events)
- [148: How do you design a streaming API that clients can resume after a disconnect?](#148-how-do-you-design-a-streaming-api-that-clients-can-resume-after-a-disconnect)
- [149: What should a code review check in a new .proto file?](#149-what-should-a-code-review-check-in-a-new-proto-file)
- [150: What trade-offs would you explain to a team choosing between gRPC, REST and GraphQL for a new internal platform?](#150-what-trade-offs-would-you-explain-to-a-team-choosing-between-grpc-rest-and-graphql-for-a-new-internal-platform)

---

# Easy Questions (1-50)

## 1: What is gRPC?

gRPC is an open source remote procedure call (RPC) framework. It lets a client call a function on a server as if the function were local. The client and server share a service contract written in a `.proto` file, and gRPC generates or loads the code that turns each call into a network request.

gRPC runs over HTTP/2 and usually uses Protocol Buffers as its message format.

## 2: What are Protocol Buffers?

Protocol Buffers (often called protobuf) is a language neutral format for describing structured data and serializing it into a compact binary form. You define your messages and services in a `.proto` file, then compile that file into code for each language you use.

Protobuf is used on its own for storage and messaging, and it is also the default message format for gRPC.

## 3: What is a .proto file?

A `.proto` file is a plain text schema. It holds the `syntax` line, an optional `package` name, `message` definitions that describe data, and `service` definitions that describe the remote methods.

```proto
syntax = "proto3";

package users.v1;

message User {
  string id = 1;
  string name = 2;
  string email = 3;
}
```

## 4: What does the package statement do in a .proto file?

The `package` statement sets a namespace for the messages and services in the file. It keeps names from clashing when two schemas define a type with the same name. It also becomes part of the full method path that gRPC uses on the wire, such as `/users.v1.UserService/GetUser`.

## 5: What is a service in a .proto file?

A service groups a set of remote methods under one name. Each method has a request message and a response message.

```proto
service UserService {
  rpc GetUser (GetUserRequest) returns (User);
}
```

## 6: What is a message in Protocol Buffers?

A message is a typed record made of named fields. Each field has a type, a name and a field number. Messages are the data that travels between the client and the server, and they are also the input and output types of RPC methods.

## 7: What is a field number and why does it matter?

Each field has a unique number, such as `= 1` or `= 2`. Protobuf writes the number into the binary output instead of the field name, so it identifies the field on the wire. Once a message is in use, you should not change the number of a field, because old data and old clients would read it as a different field.

## 8: What does the syntax line do?

The `syntax` line tells the compiler which language rules to use. In the proto3 style it looks like this:

```proto
syntax = "proto3";
```

Newer protobuf releases also support editions, which use an `edition` line such as `edition = "2023";` instead. The proto3 syntax is still the most common choice in existing projects.

## 9: Which scalar types does proto3 provide?

The common scalar types are `double`, `float`, `int32`, `int64`, `uint32`, `uint64`, `sint32`, `sint64`, `fixed32`, `fixed64`, `sfixed32`, `sfixed64`, `bool`, `string` and `bytes`. Strings must be valid UTF-8. Use `bytes` for raw binary data.

## 10: What is the default value of a field in proto3?

In proto3, a scalar field that is not set has its zero value. That is `0` for numbers, `false` for booleans, an empty string for `string` and empty bytes for `bytes`. Because of this, the encoder skips these values and does not write them to the output.

## 11: How do you declare a list field?

Use the `repeated` label. The field becomes an ordered list.

```proto
message Order {
  string id = 1;
  repeated string itemIds = 2;
}
```

In Node.js, the field is an array, so `order.itemIds` is `[]` when nothing was set.

## 12: What is an enum in Protocol Buffers?

An enum is a named set of integer constants. In proto3, the first value of every enum must be `0`, and that value is used as the default. Name the zero value something like `STATUS_UNSPECIFIED` so it is clear that nothing was chosen.

```proto
enum OrderStatus {
  ORDER_STATUS_UNSPECIFIED = 0;
  ORDER_STATUS_PENDING = 1;
  ORDER_STATUS_SHIPPED = 2;
}
```

## 13: What is a map field?

A map field stores key and value pairs. The key can be most integer types or `string`, and the value can be any type except another map.

```proto
message Inventory {
  map<string, int32> stockBySku = 1;
}
```

Map fields cannot be `repeated`, and their order is not guaranteed.

## 14: Which kinds of RPC methods does gRPC support?

gRPC supports four kinds of methods:

- Unary: one request, one response.
- Server streaming: one request, a stream of responses.
- Client streaming: a stream of requests, one response.
- Bidirectional streaming: streams in both directions at once.

The kind is set in the `.proto` file with the `stream` keyword on the request or response.

## 15: How is gRPC different from REST?

REST usually maps resources to URLs and uses JSON over HTTP/1.1 or HTTP/2. gRPC maps methods to service calls, uses binary Protocol Buffers messages, and runs on HTTP/2. gRPC has a schema and generated code by default, supports streaming in all directions and is usually faster on the wire. REST is easier to call from a browser, a shell or a plain HTTP tool.

## 16: Why does gRPC use HTTP/2?

HTTP/2 allows many requests to share one connection, and it can send multiple streams at once without waiting for each one to finish. It also supports binary framing, header compression and bidirectional streams. gRPC needs these features for streaming calls and for efficient use of connections.

## 17: Is a protobuf message smaller than the same data in JSON?

Usually, yes. Protobuf writes field numbers and typed values in a compact binary format, and it does not repeat field names in every message. Sizes depend on the data, so you should measure your own payloads before you claim a specific saving.

## 18: What is protoc?

`protoc` is the Protocol Buffers compiler. It reads `.proto` files and generates code for a target language. For example, `protoc --js_out=... --grpc_out=...` is used in older setups. Many teams now use `buf` or language-specific loaders instead.

## 19: What does @grpc/grpc-js do?

`@grpc/grpc-js` is the pure JavaScript gRPC implementation for Node.js. It creates channels, clients and servers, sends and receives calls over HTTP/2, and handles status codes, metadata and deadlines. It does not need a native addon.

```bash
npm install @grpc/grpc-js @grpc/proto-loader
```

## 20: What does @grpc/proto-loader do?

`@grpc/proto-loader` reads a `.proto` file at runtime and turns it into a package definition object. `@grpc/grpc-js` then uses that object to build clients and servers. You do not need to run a code generator to use it.

## 21: What is the difference between loadSync and load in proto-loader?

`protoLoader.loadSync(path, options)` reads and parses the file on the current thread and returns the definition right away. `protoLoader.load(path, options)` is asynchronous and returns a promise. Both return the same kind of object, so pick the one that fits your startup code.

## 22: How do you load a .proto file in Node.js?

```js
const grpc = require("@grpc/grpc-js");
const protoLoader = require("@grpc/proto-loader");

const packageDefinition = protoLoader.loadSync("./proto/users.proto", {
  keepCase: true,
  longs: String,
  enums: String,
  defaults: true,
  oneofs: true,
});

const usersProto = grpc.loadPackageDefinition(packageDefinition);
```

## 23: How do you create a gRPC server with @grpc/grpc-js?

Create a `Server`, add the service with its implementation, and bind it to an address.

```js
const server = new grpc.Server();

server.addService(usersProto.users.v1.UserService.service, {
  getUser(call, callback) {
    callback(null, {
      id: call.request.id,
      name: "Ada",
      email: "ada@example.com",
    });
  },
});

server.bindAsync(
  "0.0.0.0:50051",
  grpc.ServerCredentials.createInsecure(),
  (err, port) => {
    if (err) throw err;
    console.log(`Listening on ${port}`);
  },
);
```

## 24: How do you create a gRPC client with @grpc/grpc-js?

Create a client from the service constructor and a set of channel credentials. Then call the methods as functions that take a request and a callback.

```js
const client = new usersProto.users.v1.UserService(
  "localhost:50051",
  grpc.credentials.createInsecure(),
);

client.getUser({ id: "42" }, (err, response) => {
  if (err) return console.error(err);
  console.log(response.name);
});
```

## 25: What do createInsecure credentials mean?

`createInsecure()` turns off TLS, so traffic is sent in plain text. It is fine for local development and tests. In production, use TLS credentials with `grpc.credentials.createSsl(...)` on the client and `grpc.ServerCredentials.createSsl(...)` on the server.

## 26: What is a unary call?

A unary call sends one request and gets one response. It is the closest match to a normal function call. In grpc-js, the client passes a callback to receive the response, and the server handler calls `callback(err, response)` once.

## 27: What is a server streaming call?

In a server streaming call, the client sends one request and the server sends back many responses over time. On the server, the handler gets a call object that you write to with `call.write(...)` and close with `call.end()`.

```proto
rpc ListOrders (ListOrdersRequest) returns (stream Order);
```

## 28: What is a client streaming call?

The client sends many requests and the server replies once when the stream ends. On the server, you read requests from the call object with `call.on('data', ...)` and send one reply when `call.on('end', ...)` fires.

```proto
rpc UploadLogs (stream LogLine) returns (UploadSummary);
```

## 29: What is a bidirectional streaming call?

Both sides send messages independently over one open stream. The client and server can read and write at their own pace. Chat and live telemetry are common examples.

```proto
rpc Chat (stream ChatMessage) returns (stream ChatMessage);
```

## 30: How do you read a response from a server streaming call in Node.js?

Call the method without a callback. It returns a readable stream that emits `data`, `end` and `error` events.

```js
const stream = client.listOrders({ customerId: "42" });

stream.on("data", (order) => console.log(order.id));
stream.on("end", () => console.log("done"));
stream.on("error", (err) => console.error(err));
```

## 31: What are gRPC status codes?

Each call ends with a status code that says whether it worked. Some common codes are `OK`, `INVALID_ARGUMENT`, `NOT_FOUND`, `DEADLINE_EXCEEDED`, `UNAVAILABLE` and `INTERNAL`. In grpc-js, they are available as `grpc.status`, such as `grpc.status.NOT_FOUND`, which is the number `5`.

## 32: How do you return an error from a grpc-js server method?

Pass an error object with a `code` and a `details` message to the callback. The code comes from `grpc.status`.

```js
getUser(call, callback) {
  callback({
    code: grpc.status.NOT_FOUND,
    details: `No user with id ${call.request.id}`,
  });
}
```

## 33: What is a deadline?

A deadline is the time by which a call must finish. If the server has not replied by then, the call fails with `DEADLINE_EXCEEDED`. In grpc-js, you pass a `deadline` in the call options.

```js
client.getUser({ id: "42" }, { deadline: Date.now() + 2000 }, (err, res) => {
  if (err && err.code === grpc.status.DEADLINE_EXCEEDED) {
    console.log("Timed out");
  }
});
```

## 34: What is metadata in gRPC?

Metadata is a set of key and value pairs sent with a call, similar to HTTP headers. You use it for things like auth tokens, request IDs and tracing data. In grpc-js, it is a `grpc.Metadata` object.

```js
const metadata = new grpc.Metadata();
metadata.set("authorization", "Bearer abc123");

client.getUser({ id: "42" }, metadata, (err, res) => {});
```

## 35: What does the import statement do in a .proto file?

`import` loads another `.proto` file so you can use its messages and enums. The Google-provided types are the most common example.

```proto
import "google/protobuf/timestamp.proto";

message Event {
  string id = 1;
  google.protobuf.Timestamp createdAt = 2;
}
```

## 36: What are well-known types?

Well-known types are standard message types shipped with protobuf, under the `google.protobuf` package. Examples are `Timestamp`, `Duration`, `Empty`, `Struct`, `Any` and the wrapper types such as `Int32Value`. Use them instead of inventing your own versions of the same ideas.

## 37: What is a service stub?

A stub is the client-side object that exposes the remote methods of a service as local functions. In grpc-js, the constructor from `loadPackageDefinition` creates the stub. Calling `client.getUser(...)` sends the request to the server.

## 38: Can a browser call a gRPC server directly?

Not with the standard gRPC protocol. Browsers do not give JavaScript enough control over HTTP/2 frames and trailers that gRPC needs. Browser apps use gRPC-Web or Connect instead, usually through a proxy or a server that speaks those protocols.

## 39: What is gRPC-Web?

gRPC-Web is a variant of gRPC that works from browsers. It is sent over HTTP/1.1 or HTTP/2 with a slightly changed framing. A proxy, such as Envoy, usually translates between gRPC-Web and standard gRPC on the server side.

## 40: What is Connect?

Connect is an RPC framework from Buf that uses the same `.proto` files. It speaks a protocol that works with plain HTTP, so you can call a Connect server with `fetch` from a browser and also use gRPC and gRPC-Web clients. Its JavaScript libraries are `@connectrpc/connect` and `@bufbuild/protobuf`.

## 41: What is buf?

`buf` is a command line tool for Protocol Buffers. It lints `.proto` files, checks them for breaking changes, and generates code using a `buf.gen.yaml` file. It is an alternative to running `protoc` by hand.

```bash
buf lint
buf breaking --against '.git#branch=main'
buf generate
```

## 42: What is the difference between a message and a JavaScript object in grpc-js?

On the wire, a message is protobuf binary. In your code, grpc-js and proto-loader turn it into a plain JavaScript object with the field names as keys. Your handlers work with these plain objects, not with a special message class.

## 43: How do you respond with no data in a grpc-js handler?

Use the well-known `Empty` type in the `.proto` file, then pass an empty object to the callback.

```js
callback(null, {});
```

## 44: How do you shut down a grpc-js server?

Use `server.tryShutdown(callback)` for a graceful stop, which waits for in-flight calls to finish. Use `server.forceShutdown()` to close everything at once.

```js
server.tryShutdown((err) => {
  if (err) console.error(err);
  console.log("Server stopped");
});
```

## 45: What does keepCase do in proto-loader?

`keepCase: true` keeps field names exactly as written in the `.proto` file, such as `createdAt`. With `keepCase: false`, proto-loader converts names to camel case, such as `created_at` to `createdAt`. Pick one and use it everywhere so your code matches the schema.

## 46: What do the longs and enums options do in proto-loader?

`longs: String` turns 64-bit integers into strings, because JavaScript numbers cannot hold every 64-bit value safely. `enums: String` turns enum values into their names, such as `'ORDER_STATUS_SHIPPED'`, instead of numbers. Both options make the output easier to read and safer to handle.

## 47: Why can't you tell an unset scalar field from a field set to zero in proto3?

By default, proto3 scalar fields have no presence tracking. A field set to `0` and a field that was never set both look like `0` when read, and the encoder skips both. If you need to know whether a value was sent, use the `optional` keyword on the field, which adds presence tracking.

```proto
message Filter {
  optional int32 minStock = 1;
}
```

## 48: What is the difference between a request and a response message?

The request message holds the input to a method, and the response message holds its output. Each RPC method has exactly one request type and one response type, possibly with `stream` on either side. Keep them as separate messages even when they look alike, because you can then add fields to one without affecting the other.

## 49: What is the wire format?

The wire format is the binary encoding that protobuf writes to the network or to disk. Each field is written as a tag made of its field number and a wire type, followed by its value. Numbers use variable length encoding, called varints. Because the format depends on field numbers and not names, the schema must match on both ends.

## 50: What does error.details contain in a grpc-js error?

`error.details` is a string with a short human readable message. `error.code` is the numeric status code, and `error.metadata` holds any metadata the server sent back with the error. Check `error.code` for logic and show `error.details` to people or logs.

# Moderate Questions (51-100)

## 51: How do you add a field to a message without breaking existing clients?

Add a new field with a new, unused field number. Old clients ignore unknown field numbers, and new clients read missing fields as their default value. Do not reuse a number that was ever used, and do not change the type or meaning of an existing field.

```proto
message User {
  string id = 1;
  string name = 2;
  string phone = 3; // added later, old clients skip it
}
```

## 52: What does the reserved keyword do?

`reserved` blocks a field number or name from being used again. Use it when you remove a field, so nobody accidentally reuses the number with a different type and corrupts old data.

```proto
message User {
  reserved 4, 5;
  reserved "legacyEmail";
  string id = 1;
}
```

## 53: What is a oneof and how do you read it in Node.js?

A `oneof` groups fields where only one can be set at a time. Setting one clears the others.

```proto
message Payment {
  oneof method {
    string cardToken = 1;
    string bankAccount = 2;
  }
}
```

When proto-loader is run with `oneofs: true`, the object gets a property named after the oneof (`method`) that tells you which field is set. Check that property rather than testing each field.

## 54: Do message fields have presence in proto3?

Yes. Message-typed fields (and fields marked `optional`) track whether they were set, so a missing message is `null` or `undefined` in JavaScript, not an empty object. Scalar fields without `optional` do not track presence.

## 55: What is the difference between optional and a plain scalar field in proto3?

A plain scalar has no presence: the zero value means "not set". An `optional` scalar tracks whether it was set, so you can tell `0` apart from "missing". Use `optional` when zero is a real value that you need to distinguish.

## 56: How do you handle 64-bit integers in JavaScript?

JavaScript numbers are safe only up to `Number.MAX_SAFE_INTEGER` (2^53 - 1). For `int64` and `uint64`, use `longs: String` in proto-loader so the values arrive as strings. You can then convert them with `BigInt(value)` when you need arithmetic.

```js
const total = BigInt(order.totalCents); // totalCents came in as a string
```

## 57: How are bytes fields represented in grpc-js?

A `bytes` field arrives as a Node.js `Buffer`. When you send one, you can pass a `Buffer` or a `Uint8Array`. Do not put raw binary data in a `string` field, because `string` fields must be valid UTF-8.

## 58: How do you use google.protobuf.Timestamp in Node.js?

Import `google/protobuf/timestamp.proto` and add a field of that type. proto-loader gives you a plain object with `seconds` and `nanos`. To convert it to a `Date`, use `new Date(Number(ts.seconds) * 1000 + Math.floor(ts.nanos / 1e6))`. To send one, build the same object from `Date.now()`.

## 59: Which changes to a .proto file are breaking?

Breaking changes include changing a field number, changing a field's type to an incompatible type, renaming a field in JSON mapping, removing a field without `reserved`, changing a `repeated` field to a single value and moving a field into or out of a `oneof`. Adding new fields, new messages, new methods and new enum values is usually safe.

## 60: Why are enum values safe to add but risky to remove?

Proto3 enums are open. An old client that gets an unknown enum number keeps it as a number instead of failing. Removing a value means old data that uses it becomes unknown to new code. Keep removed values in the enum or handle the unknown case explicitly.

## 61: How do you version a gRPC API?

Put a version in the package name, such as `users.v1` and `users.v2`, and in the file path. Keep the old version running until clients have moved. Adding fields to an existing version is usually enough, so create a new version only for incompatible changes.

## 62: What is a channel in gRPC?

A channel is the logical connection between a client and a server, managed by grpc-js. It can hold several HTTP/2 connections, reconnects when needed and balances calls across addresses. In grpc-js, each client object owns one channel. Create one client per service per address and reuse it, instead of making a new client for each request.

## 63: What is the default maximum message size in grpc-js?

Incoming messages are limited to about 4 MB by default. To change the limit, pass channel options when you create the client or server, such as `'grpc.max_receive_message_length'` and `'grpc.max_send_message_length'`. Keep these limits small for public APIs and use streaming for large payloads.

```js
const server = new grpc.Server({
  "grpc.max_receive_message_length": 16 * 1024 * 1024,
});
```

## 64: How do you enable keepalive pings?

Set keepalive channel options such as `'grpc.keepalive_time_ms'` and `'grpc.keepalive_timeout_ms'`. They make the client send HTTP/2 pings so dead connections are noticed sooner, which matters behind load balancers that drop idle connections. Use values that the server allows, or the server may close the connection.

## 65: How do you set up mutual TLS in grpc-js?

Give the client a root certificate, a private key and a client certificate chain. The server needs its own key and certificate and the CA that signed the client certificates. You also ask the server to require a client certificate.

```js
const creds = grpc.credentials.createSsl(caCert, clientKey, clientCert);
const client = new UserService("users.internal:443", creds);
```

The server side uses `grpc.ServerCredentials.createSsl(caCert, [{ private_key, cert_chain }], true)`, where the last argument requires client certificates.

## 66: How do you cancel an in-flight unary call?

A unary call returns an object with a `cancel()` method in grpc-js. Calling it ends the call with a `CANCELLED` status, and the callback receives an error with that code.

```js
const call = client.getUser({ id: "42" }, (err, res) => {
  if (err && err.code === grpc.status.CANCELLED) return;
});

call.cancel();
```

## 67: How do you read a streaming response with async iteration?

grpc-js returns Node.js readable streams, so you can use `for await` to read them. The loop ends when the server closes the stream, and an error is thrown if the call fails.

```js
async function printOrders(client) {
  for await (const order of client.listOrders({ customerId: "42" })) {
    console.log(order.id);
  }
}
```

## 68: How do you send a stream of requests from a client in grpc-js?

For a client streaming method, call the method with a callback to receive the single response. Then write requests to the returned stream and call `end()` when you are done.

```js
const call = client.uploadLogs((err, summary) => {
  if (err) return console.error(err);
  console.log(summary.accepted);
});

for (const line of lines) {
  call.write({ text: line });
}
call.end();
```

## 69: What is backpressure in a gRPC stream?

Backpressure means the sender waits when the receiver is slow. In Node.js, `call.write()` returns `false` when the internal buffer is full. Stop writing and wait for the `'drain'` event before you continue. Ignoring the return value can use a lot of memory on large streams.

## 70: How do you know when the server has finished sending in a bidirectional call?

The server closes its side with `call.end()`, and the client sees the `'end'` event. The client closes its side with its own `end()` call. A bidirectional call is finished when both sides have ended, and either side can end its half first.

## 71: How do you pass multiple .proto files that import each other?

Use the `includeDirs` option in proto-loader to tell it where to resolve `import` paths. The path in each `import` must be relative to one of those directories.

```js
const def = protoLoader.loadSync(["common/types.proto", "users/user.proto"], {
  includeDirs: [path.join(__dirname, "proto")],
  keepCase: true,
});
```

## 72: What is gRPC server reflection?

Reflection lets a server describe its services at runtime. Tools like `grpcurl` use it to list services and call methods without the `.proto` file. Enable it only where you want the schema to be visible, because it reveals your API surface.

```bash
grpcurl -plaintext localhost:50051 list
```

## 73: How do you write an integration test for a grpc-js server?

Start the server on a random port, call the client, and shut the server down after each test. Passing port `0` to `bindAsync` lets the OS pick a free port, and the callback gives you the chosen port number.

```js
server.bindAsync(
  "127.0.0.1:0",
  grpc.ServerCredentials.createInsecure(),
  (err, port) => {
    // create a client on 127.0.0.1:port and run the test
  },
);
```

## 74: What are the common status codes and when should a client retry?

`UNAVAILABLE` usually means a temporary problem, and retrying with backoff is safe for calls that do not change state. `DEADLINE_EXCEEDED` can also be retried if the call is idempotent. `INVALID_ARGUMENT`, `NOT_FOUND` and `PERMISSION_DENIED` describe the request, so retrying with the same input will not help.

## 75: Are gRPC retries automatic?

Not for every call. You can configure retries with a service config that sets a `retryPolicy`, and grpc-js accepts it through the `grpc.service_config` channel option. Only enable retries for methods that are safe to repeat, and limit the number of attempts so you do not overload the server.

## 76: How does client side load balancing work?

The client resolves a name to several addresses and spreads calls across them. Name resolution and the load balancing policy, such as `round_robin`, are set in the channel's service config. Use a DNS name or an external load balancer to add or remove server instances.

## 77: How do you set a default deadline for all calls?

grpc-js has no global deadline setting, so set one on each call. A small wrapper keeps this consistent across your code.

```js
function withDeadline(ms) {
  return { deadline: Date.now() + ms };
}

client.getUser({ id: "42" }, withDeadline(3000), (err, res) => {});
```

## 78: How does a deadline travel across services?

A client sends its deadline to the server in HTTP/2 headers. When the server calls another gRPC service, it should pass the remaining time as the new deadline. This keeps the whole request chain from running past the original limit.

## 79: What is an open enum in proto3?

In proto3, an enum field can hold any integer, including values that are not listed in the `.proto` file. Code must handle unknown values, usually with a default branch. This is why the zero value should be a safe "unspecified" choice.

## 80: How do you convert a proto-loader enum value back to a number?

With `enums: String`, the value is the name, such as `'ORDER_STATUS_SHIPPED'`. With the default `enums` setting, the value is a number. Pick one setting for the whole project so you do not mix the two shapes in the same code.

## 81: What does defaults: true do in proto-loader?

With `defaults: true`, missing scalar fields are filled with their default values in the objects you receive. Without it, missing fields are absent. Use it when your code expects every field to exist.

## 82: How do you write pagination in a gRPC API?

Use a request field such as `page_size` and a response field such as `next_page_token`. The client sends back the token to get the next page, and an empty token means there is no more data. Token-based pagination handles new rows better than page numbers.

```proto
message ListUsersRequest {
  int32 pageSize = 1;
  string pageToken = 2;
}

message ListUsersResponse {
  repeated User users = 1;
  string nextPageToken = 2;
}
```

## 83: How do you make a create call safe to retry?

Put a client-generated request ID in the request, and have the server store it with the result. If the same ID arrives again, the server returns the stored result instead of creating a second record. This is the usual approach for idempotent writes.

## 84: What does google.protobuf.Any do?

`Any` holds a message of any type along with a type URL. It is useful for generic envelopes, but it makes the schema harder to read and check. Prefer a `oneof` with known types when the set of types is fixed.

## 85: How do you use google.protobuf.Struct?

`Struct` holds JSON-like data with no fixed schema. In grpc-js, it arrives as a plain JavaScript object. Use it for loose data such as metadata from a third party, and use typed messages for anything your code depends on.

## 86: What is grpc-gateway or JSON transcoding?

JSON transcoding exposes a gRPC method as a REST endpoint. You add `google.api.http` annotations to the `.proto` file, and a gateway such as grpc-gateway converts HTTP JSON requests into gRPC calls. This lets one schema serve both gRPC clients and REST clients.

## 87: What is buf breaking used for?

`buf breaking` compares your current `.proto` files with an earlier version, such as the `main` branch, and reports changes that would break clients. Run it in CI so a breaking change fails the build before it is merged.

## 88: What naming style does the protobuf style guide recommend?

Use `PascalCase` for message, enum and service names, `snake_case` for field names, and `UPPER_SNAKE_CASE` for enum values. The JSON mapping converts field names to `lowerCamelCase` on its own. Many JavaScript teams write `camelCase` field names anyway and set `keepCase: true`, which is fine as long as the whole project does the same.

## 89: What is the JSON name of a field?

The JSON name is the name a field has in the JSON mapping. By default it is the `lowerCamelCase` version of the field name. You can set it with the `json_name` option, though it is rarely needed.

## 90: How do you generate TypeScript types for a grpc-js project?

You can use a generator plugin such as `ts-proto` with `buf generate` or `protoc`, which produces typed interfaces and stubs. proto-loader on its own gives you untyped objects at runtime, so the generated types are the only compile-time check on message shapes.

## 91: Why should one gRPC client be shared across a process?

The client holds a channel with open HTTP/2 connections. Creating a new client for each request opens new connections, adds latency and can exhaust sockets. A module-level client that you reuse is the usual pattern.

## 92: How do you close a client connection?

Call `client.close()` when the process no longer needs the client. This closes the channel and its connections. Do it during shutdown so the process can exit.

## 93: What happens when a client sends a field the server does not know?

Protobuf keeps unknown fields when it can and otherwise skips them, so the call still works. This is what lets older servers accept requests from newer clients. Do not rely on unknown fields being kept through every proxy or re-encoding step.

## 94: What is the difference between a status error and a normal error in a handler?

A normal JavaScript `Error` is turned into an `UNKNOWN` status with a generic message. A status object with `code` and `details` lets you set the exact status the client receives. Return the status object for expected failures, and log unexpected exceptions.

## 95: How do you send extra information with an error?

Put it in the error's metadata. Create a `grpc.Metadata` object, set your keys, and pass it along with the error in the callback. The client reads it from `err.metadata`.

```js
const metadata = new grpc.Metadata();
metadata.set("retry-after", "5");

callback({
  code: grpc.status.RESOURCE_EXHAUSTED,
  details: "Too many requests",
  metadata,
});
```

## 96: What is the rich error model in gRPC?

The rich error model attaches typed detail messages, such as `google.rpc.BadRequest`, to a status. It lets clients read field level validation errors without parsing text. The details are sent in the status trailer as protobuf messages.

## 97: How would you validate input in a grpc-js handler?

Check the request fields in the handler before doing work, and return `INVALID_ARGUMENT` with a clear message if something is wrong. Protobuf guarantees the types, but it does not check ranges, formats or required business rules. A validation library or a small helper function can keep these checks in one place.

## 98: What is the difference between a request timeout and a server processing timeout?

A deadline is set by the client and covers the whole call, including network time. A timeout inside the server is code you write, such as a database query limit. The server should stop work when the call's deadline passes, so use the call's deadline to cancel downstream work.

## 99: How do you run a gRPC service behind a load balancer?

Use an HTTP/2 aware load balancer, such as Envoy or a cloud load balancer that supports gRPC. A plain HTTP/1.1 load balancer may break streams. Balance per call rather than per connection when you can, because a few long-lived connections can otherwise send all the traffic to one backend.

## 100: What are the main benefits and costs of choosing gRPC for a public API?

Benefits include a strict schema, generated clients in many languages, compact messages, streaming and good performance. Costs include weaker browser support without a proxy, harder manual debugging than JSON, less familiar tooling for many developers and a need to manage `.proto` files across teams. For public APIs many teams offer REST or JSON transcoding alongside gRPC.

# Advanced Questions (101-150)

## 101: How does a gRPC call map onto HTTP/2 frames?

Each call uses one HTTP/2 stream. The client sends headers that include the method path, such as `/users.v1.UserService/GetUser`, a content type of `application/grpc`, and any metadata and deadline. Request messages go in DATA frames, and the server finishes with trailers that carry the status code and message. Because the status is in the trailers, a failure can come after some messages have already been sent.

## 102: What is the length prefix on each gRPC message?

Every message in the body is preceded by five bytes. The first byte is a compressed flag (0 or 1), and the next four bytes are the message length as a big endian integer. The receiver reads the prefix first, so it knows how many bytes to wait for before it can decode the message. This framing is what lets one stream carry many messages.

## 103: Why does gRPC put the status in trailers instead of the first headers?

The server does not know the final status when it sends the headers, because a streaming call may send many messages before it fails or finishes. Trailers are HTTP/2 headers sent after the body, so the status comes last and is always accurate. Proxies must support trailers for gRPC to work, which is one reason gRPC-Web needs a special encoding.

## 104: How does varint encoding work in protobuf?

A varint stores an integer in groups of seven bits per byte. The top bit of each byte is a continuation flag, so small numbers take fewer bytes. The value 1 takes one byte, and 300 takes two. Each field's key is a varint built from the field number and a wire type.

## 105: Why are negative int32 values expensive in protobuf?

The `int32` encoding sign-extends negative values to 64 bits, so any negative number takes the full ten bytes. If a field is often negative, use `sint32` or `sint64`, which use ZigZag encoding so small negative numbers stay short.

## 106: What is packed encoding for repeated scalar fields?

Packed encoding writes all values of a repeated scalar field in one length-delimited block, instead of writing a separate tag for each value. It saves space for lists of numbers. In proto3, repeated scalar fields are packed by default. Parsers must accept both packed and unpacked input, which matters when you change a field's packing.

## 107: How does protobuf handle unknown fields?

When a parser reads a field number it does not know, it keeps the bytes as unknown fields and writes them back if the message is re-encoded. This lets an older service pass a message through to a newer one without losing data. Some language libraries and JSON conversions drop unknown fields, so do not assume they survive every path.

## 108: What goes wrong when code depends on implicit default values in proto3?

A missing scalar and a zero value look the same. If a PATCH style update sends `0` to mean "no change", a real `0` cannot be written. The fix is `optional` on the field, or a wrapper message such as `google.protobuf.Int32Value`, so the presence of the value is explicit.

## 109: How do editions change field presence?

In editions, presence is controlled by the `field_presence` feature. The `2023` edition makes singular fields explicit by default, which means they track whether they were set, similar to `optional` in proto3. Repeated and map fields have no presence. Code that moves between proto3 and editions should test default values carefully, because the generated code can differ.

```proto
edition = "2023";

message Filter {
  int32 minStock = 1; // tracks presence under the 2023 edition defaults
}
```

## 110: What rules apply to map fields when the same key appears twice?

When a map is parsed from the wire, the last entry for a key wins. Map entries are encoded as repeated key and value messages, so the order on the wire is not part of the meaning. Do not rely on iteration order, and do not use a map for data where duplicates must be detected.

## 111: How does HTTP/2 flow control affect gRPC throughput?

Each stream and each connection has a flow control window. The receiver sends WINDOW_UPDATE frames to allow more data, and the sender stops when its window is used up. A slow reader can therefore slow the whole connection if the connection window is small. Tuning window sizes matters for large transfers over high latency links.

## 112: What is head-of-line blocking and how does HTTP/2 change it?

HTTP/1.1 sends one response at a time per connection, so a slow response blocks the ones behind it. HTTP/2 multiplexes many streams over one TCP connection, so streams do not wait for each other at the HTTP level. TCP still delivers bytes in order, so one lost packet can stall every stream on that connection. HTTP/3 uses QUIC to avoid this at the transport level.

## 113: What limits the number of concurrent streams on a connection?

The server sets `SETTINGS_MAX_CONCURRENT_STREAMS`, which caps how many streams can be open at once on one connection. When the limit is reached, new calls wait for a free slot or open another connection, depending on the client. A high call rate on one channel can therefore look like latency, even when the server is idle.

## 114: How does protobuf decoding affect the Node.js event loop?

Decoding runs on the main thread, synchronously. A large message or a deeply nested one blocks the event loop while it is parsed, and every other request waits. Keep messages small, stream big payloads in chunks, and move CPU heavy work to worker threads.

## 115: How should a server handle a slow client in a server streaming call?

Respect backpressure. Check the return value of `call.write()`, and wait for `'drain'` before writing more. If the client is too slow for too long, end the call with `RESOURCE_EXHAUSTED` or `DEADLINE_EXCEEDED` instead of buffering without limit. Unbounded buffers turn one slow client into a memory problem for the whole process.

## 116: How do you avoid memory spikes from very large messages?

Protobuf messages are decoded whole, so one 100 MB message needs that much memory plus copies. Split large data into a stream of chunks, with a sequence number and a checksum in each chunk. Keep the per-message limit small so a single request cannot exhaust memory.

## 117: What is GOAWAY and why does it matter for long-lived streams?

GOAWAY is an HTTP/2 frame a server sends to tell the client to stop opening new streams on a connection, and to finish the existing ones. Servers send it during shutdown or when a connection reaches a configured age. Clients must open a new connection and retry calls that were not started, so the caller should handle `UNAVAILABLE` for those cases.

## 118: How do idle timeouts on proxies break gRPC streams?

A proxy or load balancer may close a connection with no traffic for a few minutes, even if a stream is still open in your code. The stream then fails with `UNAVAILABLE` or stops silently. Keepalive pings on both sides, or a stream heartbeat message, keep the connection active and let both ends detect a dead peer.

## 119: How do you do a graceful shutdown of a grpc-js server?

Stop accepting new work, then let in-flight calls finish. `server.tryShutdown(cb)` waits for active calls to complete before it closes. Use `server.forceShutdown()` only after a timeout, since it closes active calls immediately. In a container, handle `SIGTERM`, remove the instance from the load balancer first, then shut down.

```js
process.on("SIGTERM", () => {
  const timer = setTimeout(() => server.forceShutdown(), 10000);
  server.tryShutdown(() => {
    clearTimeout(timer);
    process.exit(0);
  });
});
```

## 120: How do you carry request context such as user ID or trace ID through a grpc-js server?

Read the values from metadata at the start of each handler, then pass them to your own code explicitly or through `AsyncLocalStorage`. grpc-js does not add per-request context for you, so an interceptor or a wrapper should set it up for every method. Do not store request data in module-level variables, because concurrent calls would overwrite each other.

## 121: How do you handle an error in the middle of a server streaming call?

Once the server has sent some messages, it can still end the call with an error status. The client gets the messages it already received, then an `'error'` event with the status. Make the client handle partial results, and include a resume token if the stream is large, so the client can restart from where it stopped.

## 122: Why should you limit recursion depth and message size for untrusted input?

Deeply nested messages cost stack space and CPU to parse, and oversized messages cost memory. Parsers have limits, and grpc-js has a receive size limit, but you should also cap list lengths, string lengths and nesting in your validation layer. A small request that expands into a large object graph is a common denial of service vector.

## 123: Should you load .proto files from user input?

No. `protoLoader.loadSync` reads and compiles the schema at runtime, so a malicious schema could consume resources or read files you did not intend to expose. Load schemas from files shipped with the app or from a trusted registry, and never build a file path from request data.

## 124: Where should authentication live in a gRPC service?

Authenticate at the edge with TLS and a proxy when you can, and check the caller's identity and permissions inside the service for each method. An interceptor-style wrapper reads the token from metadata once and attaches the user to the call. Authorization rules belong with the method, because the same token may have different rights on different methods.

## 125: How do you handle client IP addresses behind a load balancer?

The server sees the proxy's address as the peer. The proxy should pass the real client address in metadata, such as `x-forwarded-for`, and the service should read it only from trusted proxies. Never let clients set those headers directly and treat them as trusted.

## 126: How do you evolve a field's type without breaking consumers?

Use expand and contract. Add a new field with a new number and the new type, write both fields for a while, move readers to the new field, then remove the old one and reserve its number and name. This avoids a flag day where old and new services disagree.

## 127: Is changing a singular field to repeated safe?

On the wire it is often compatible for scalar types, because parsers accept packed and unpacked input. In code it is a breaking change, because consumers that read a single value now receive an array. Treat it as a new field instead of changing the existing one.

## 128: How do you catch breaking .proto changes before release?

Run `buf breaking` against the last released version in CI, and fail the build on errors. Keep the committed schema in a single place, such as a buf module, and generate client code from it in CI so generated files cannot drift from the schema. Golden binary fixtures, which are encoded messages saved from an older version and decoded by the new code, are a useful extra check for wire compatibility.

## 129: How should teams share .proto files across many services?

Put them in one repository or a versioned module with clear owners. Each consumer pins a version and regenerates its code when it upgrades. Avoid copying `.proto` files between repositories, because the copies drift and nobody knows which one is current.

## 130: How do protobuf and JSON canonical forms differ?

Protobuf binary and the JSON mapping carry the same data but differ in names and types. In JSON, field names are `lowerCamelCase`, 64-bit integers are strings, bytes are base64, enums are names and default values can be omitted. Be explicit about which form an API uses in its docs, and test both if you expose both.

## 131: How do you compare serialization speed for two protobuf options?

Benchmark with your real message shapes, sizes and value distributions, and measure both encode and decode on the same Node.js version. Run the benchmark on the target hardware and watch GC pauses, not only averages. Microbenchmarks with tiny messages often hide the costs that matter in production.

## 132: When should you batch small messages instead of sending each one?

Each message has framing and handler overhead, so thousands of tiny messages per second can cost more than the data itself. Batch messages into a single request or a streamed chunk when latency allows. Batching trades a little delay for much better throughput.

## 133: How do you add tracing and metrics to gRPC calls?

Use interceptor-style wrappers on the client and server to record the method name, status code, latency and message counts. OpenTelemetry has instrumentation for gRPC that records spans and propagates trace context through metadata. Record the status code as a label, not the request data, to avoid high cardinality and leaking private values.

## 134: How does gRPC health checking work?

The standard health service `grpc.health.v1.Health` exposes a `Check` method that returns `SERVING` or `NOT_SERVING`, and an optional `Watch` stream. Load balancers and Kubernetes gRPC probes can call it. Report the status of each dependency you rely on, not just whether the process is alive.

## 135: How do you protect a server from being overloaded by gRPC calls?

Set a limit on concurrent calls in the server code, and return `RESOURCE_EXHAUSTED` when the limit is reached. Combine this with per-client quotas and deadlines so slow calls do not hold resources forever. Clients should back off when they see this status rather than retry immediately.

## 136: What is a retry budget and why does it matter?

A retry budget limits retries to a fraction of normal traffic, such as 10 percent of recent requests. Without a budget, retries multiply load during an outage and make it worse. Pair retries with backoff and jitter, and only retry calls that are safe to repeat.

## 137: What is hedging in gRPC?

Hedging sends a second copy of a slow request to another backend after a short delay, and uses whichever response arrives first. gRPC supports hedging policies in service config. It cuts tail latency for idempotent reads but adds load, so use it carefully and cap the number of hedged attempts.

## 138: Why are bidirectional streams harder to scale than unary calls?

A stream stays on one connection and often one server instance, so a long stream ties up that instance. State lives on the server while the stream is open, which makes failover and rebalancing harder. Keep streams short where possible, store state outside the process and plan for reconnects with resume tokens.

## 139: How do oneof and enum changes interact in an evolving schema?

Adding a new member to a `oneof` is safe for new readers, but an old reader sees the case as unset. Adding an enum value means old readers see an unknown number. Both cases need code that handles "unknown" as a normal branch, not as an error.

## 140: How would you design an upload API for a file of several gigabytes?

Use a client streaming call that sends chunks of a fixed size, such as 256 KB, each with an offset. Add a checksum per chunk or for the whole file, and an upload ID so the client can resume from the last acknowledged offset. The server writes chunks to storage as they arrive instead of holding the whole file in memory.

## 141: What is the best way to write a test that catches wire incompatibility?

Save encoded messages from the current version as binary fixtures, then decode them with the new code and check the fields. Also encode messages with the new code and decode them with the old generated code, if you still run it. Unit tests on JavaScript objects miss problems in field numbers and types.

## 142: How do you migrate a REST API to gRPC without a big bang?

Use the strangler pattern. Put a gateway in front of the old API, add new gRPC services for new features, and move one resource at a time. Keep the REST contract stable for existing clients, and generate the REST routes from the same schema when possible.

## 143: A grpc-js client sees UNAVAILABLE for a few seconds every few minutes. What do you check?

Check whether the server is restarting, such as during deployments or autoscaling, and whether shutdown drains connections. Check proxy and load balancer idle timeouts and keepalive settings. Look for GOAWAY frames in logs or a packet capture, and confirm the client retries calls that were not started.

## 144: Your Node.js gRPC service's memory keeps growing under streaming load. Where do you look?

Look for streams that never end or get no `'error'` handler, because they keep references alive. Check for places that buffer all messages before writing, and for backpressure that is ignored. Take heap snapshots over time and confirm that per-call objects are released after each call.

## 145: P99 latency spikes after a deploy, and the CPU is high. How do you narrow it down?

Compare CPU profiles before and after the deploy. Check whether the new code uses a larger message size, a new deep nesting pattern or a new validation step that runs on every call. Measure event loop delay with `perf_hooks` to see whether decoding or application code is blocking it.

## 146: Clients open a new channel for every request and latency is poor. Why?

Each new channel performs name resolution, connects over TCP and TLS, and negotiates HTTP/2 before the first call. That cost repeats on every request and can exhaust ephemeral ports. Create one client per service at startup and reuse it for the life of the process.

## 147: How would you decide between gRPC and a message queue for service-to-service events?

gRPC fits request and response work, where the caller needs an answer or a stream while it waits. A queue fits events that can be handled later, where producers and consumers scale on their own and retries happen inside the broker. You can use both, with gRPC for commands and queues for facts other services react to.

## 148: How do you design a streaming API that clients can resume after a disconnect?

Give each stream an ID and a sequence number on every message. The server keeps a short window of recent messages keyed by that sequence. The client sends the last sequence it processed when it reconnects, and the server replays from there or tells the client the data is gone.

## 149: What should a code review check in a new .proto file?

Check that field numbers are new and not reserved, that names follow the style guide, and that removed fields are reserved. Confirm that enums have an unspecified zero value and that lists are bounded where the server must protect itself. Look for fields that will need presence later, and make sure `buf breaking` passes.

## 150: What trade-offs would you explain to a team choosing between gRPC, REST and GraphQL for a new internal platform?

gRPC gives a strict schema, compact messages, streaming and generated clients, but it needs more tooling and is harder to call from a browser without a proxy. REST is simple to call and cache, and fits resource-style APIs with many public consumers. GraphQL suits clients that need flexible queries over many resources, but it needs careful limits on query cost. Choose by who calls the API, whether they need streams, and how much tooling the team can own.
