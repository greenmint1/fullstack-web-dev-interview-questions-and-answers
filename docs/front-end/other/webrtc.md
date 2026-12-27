# WebRTC Interview Questions and Answers

_Last updated: December 9, 2026_

150 WebRTC interview questions with answers, split into three levels: 50 easy, 50 moderate and 50 advanced. The answers target current browser APIs: the Unified Plan SDP model, transceivers, `setLocalDescription()` with no arguments, and the `getStats()` report. Node.js is used for the signaling server examples. Legacy options such as `offerToReceiveAudio` and Plan B are mentioned only where you still meet them in real projects.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is WebRTC?](#1-what-is-webrtc)
- [2: What are the main JavaScript objects in the WebRTC API?](#2-what-are-the-main-javascript-objects-in-the-webrtc-api)
- [3: What does RTCPeerConnection do?](#3-what-does-rtcpeerconnection-do)
- [4: Does WebRTC define how peers find each other?](#4-does-webrtc-define-how-peers-find-each-other)
- [5: What is SDP?](#5-what-is-sdp)
- [6: What is the difference between an offer and an answer?](#6-what-is-the-difference-between-an-offer-and-an-answer)
- [7: What is ICE?](#7-what-is-ice)
- [8: What are host, srflx and relay candidates?](#8-what-are-host-srflx-and-relay-candidates)
- [9: What is STUN?](#9-what-is-stun)
- [10: What is TURN?](#10-what-is-turn)
- [11: How do you ask for camera and microphone access?](#11-how-do-you-ask-for-camera-and-microphone-access)
- [12: How do you send your local media to the other peer?](#12-how-do-you-send-your-local-media-to-the-other-peer)
- [13: How do you receive the remote media?](#13-how-do-you-receive-the-remote-media)
- [14: What is the difference between a MediaStream and a MediaStreamTrack?](#14-what-is-the-difference-between-a-mediastream-and-a-mediastreamtrack)
- [15: What is an RTCDataChannel?](#15-what-is-an-rtcdatachannel)
- [16: How do you create a data channel?](#16-how-do-you-create-a-data-channel)
- [17: Is a data channel reliable?](#17-is-a-data-channel-reliable)
- [18: What does getDisplayMedia do?](#18-what-does-getdisplaymedia-do)
- [19: What are connectionState and iceConnectionState?](#19-what-are-connectionstate-and-iceconnectionstate)
- [20: What is trickle ICE?](#20-what-is-trickle-ice)
- [21: What are DTLS and SRTP used for in WebRTC?](#21-what-are-dtls-and-srtp-used-for-in-webrtc)
- [22: What are RTP and RTCP?](#22-what-are-rtp-and-rtcp)
- [23: Why does WebRTC require a secure context?](#23-why-does-webrtc-require-a-secure-context)
- [24: What is the difference between disabling and stopping a track?](#24-what-is-the-difference-between-disabling-and-stopping-a-track)
- [25: What is a mesh topology?](#25-what-is-a-mesh-topology)
- [26: What is the difference between a 1:1 call and a group call?](#26-what-is-the-difference-between-a-11-call-and-a-group-call)
- [27: How do you close a connection and release resources?](#27-how-do-you-close-a-connection-and-release-resources)
- [28: What is the offer/answer exchange used for?](#28-what-is-the-offeranswer-exchange-used-for)
- [29: What does setLocalDescription do?](#29-what-does-setlocaldescription-do)
- [30: What are the signaling states?](#30-what-are-the-signaling-states)
- [31: What do the stun, stuns, turn and turns URL schemes mean?](#31-what-do-the-stun-stuns-turn-and-turns-url-schemes-mean)
- [32: What is the difference between audio and video constraints?](#32-what-is-the-difference-between-audio-and-video-constraints)
- [33: How do you list the cameras and microphones?](#33-how-do-you-list-the-cameras-and-microphones)
- [34: How do you switch to a different camera during a call?](#34-how-do-you-switch-to-a-different-camera-during-a-call)
- [35: What is the difference between a peer connection and a signaling server?](#35-what-is-the-difference-between-a-peer-connection-and-a-signaling-server)
- [36: What is a STUN server used for in production?](#36-what-is-a-stun-server-used-for-in-production)
- [37: What is the default ICE gathering behaviour?](#37-what-is-the-default-ice-gathering-behaviour)
- [38: Can you send media without a server?](#38-can-you-send-media-without-a-server)
- [39: What is a media server?](#39-what-is-a-media-server)
- [40: What is an SFU?](#40-what-is-an-sfu)
- [41: What is an MCU?](#41-what-is-an-mcu)
- [42: What is the difference between a sender and a receiver?](#42-what-is-the-difference-between-a-sender-and-a-receiver)
- [43: What does getSenders return?](#43-what-does-getsenders-return)
- [44: What is a MediaStream ID used for?](#44-what-is-a-mediastream-id-used-for)
- [45: Can a TURN server read the media it relays?](#45-can-a-turn-server-read-the-media-it-relays)
- [46: Why do many calls fail behind a corporate firewall?](#46-why-do-many-calls-fail-behind-a-corporate-firewall)
- [47: What does chrome://webrtc-internals show?](#47-what-does-chromewebrtc-internals-show)
- [48: Is a WebRTC call end-to-end encrypted by default?](#48-is-a-webrtc-call-end-to-end-encrypted-by-default)
- [49: What is the difference between a WebRTC connection and a WebSocket?](#49-what-is-the-difference-between-a-webrtc-connection-and-a-websocket)
- [50: Why do WebRTC apps usually use both a signaling server and STUN and TURN servers?](#50-why-do-webrtc-apps-usually-use-both-a-signaling-server-and-stun-and-turn-servers)

### Moderate Questions (51-100)

- [51: How do you build signaling with WebSockets on Node.js?](#51-how-do-you-build-signaling-with-websockets-on-nodejs)
- [52: What is the perfect negotiation pattern?](#52-what-is-the-perfect-negotiation-pattern)
- [53: Show the core of the perfect negotiation pattern.](#53-show-the-core-of-the-perfect-negotiation-pattern)
- [54: What is glare?](#54-what-is-glare)
- [55: Why must you buffer ICE candidates?](#55-why-must-you-buffer-ice-candidates)
- [56: What does setLocalDescription() with no arguments do?](#56-what-does-setlocaldescription-with-no-arguments-do)
- [57: When does negotiationneeded fire?](#57-when-does-negotiationneeded-fire)
- [58: What is the difference between addTrack and addTransceiver?](#58-what-is-the-difference-between-addtrack-and-addtransceiver)
- [59: How do you add a receive-only video transceiver?](#59-how-do-you-add-a-receive-only-video-transceiver)
- [60: What do the transceiver direction values mean?](#60-what-do-the-transceiver-direction-values-mean)
- [61: How do you change the bitrate of a sender?](#61-how-do-you-change-the-bitrate-of-a-sender)
- [62: Why does getParameters return a transactionId?](#62-why-does-getparameters-return-a-transactionid)
- [63: What is simulcast?](#63-what-is-simulcast)
- [64: How do you set up simulcast?](#64-how-do-you-set-up-simulcast)
- [65: How do you choose codecs for a transceiver?](#65-how-do-you-choose-codecs-for-a-transceiver)
- [66: What is the difference between VP8, VP9 and H.264 for WebRTC?](#66-what-is-the-difference-between-vp8-vp9-and-h264-for-webrtc)
- [67: What is degradationPreference?](#67-what-is-degradationpreference)
- [68: How do you limit the frame rate or resolution of a sender?](#68-how-do-you-limit-the-frame-rate-or-resolution-of-a-sender)
- [69: What is replaceTrack and when do you use it?](#69-what-is-replacetrack-and-when-do-you-use-it)
- [70: What is the difference between removeTrack and replaceTrack(null)?](#70-what-is-the-difference-between-removetrack-and-replacetracknull)
- [71: How do you read connection statistics?](#71-how-do-you-read-connection-statistics)
- [72: How do you find the round-trip time of a call?](#72-how-do-you-find-the-round-trip-time-of-a-call)
- [73: How do you compute bitrate from stats?](#73-how-do-you-compute-bitrate-from-stats)
- [74: What does packetsLost mean and how do you read it?](#74-what-does-packetslost-mean-and-how-do-you-read-it)
- [75: What is jitter?](#75-what-is-jitter)
- [76: How do you restart ICE?](#76-how-do-you-restart-ice)
- [77: What is iceTransportPolicy and when should you use relay?](#77-what-is-icetransportpolicy-and-when-should-you-use-relay)
- [78: How do time-limited TURN credentials work?](#78-how-do-time-limited-turn-credentials-work)
- [79: What are the main ICE server options in the configuration?](#79-what-are-the-main-ice-server-options-in-the-configuration)
- [80: How do you create an unordered data channel?](#80-how-do-you-create-an-unordered-data-channel)
- [81: What is a negotiated data channel?](#81-what-is-a-negotiated-data-channel)
- [82: How do you send binary data over a data channel?](#82-how-do-you-send-binary-data-over-a-data-channel)
- [83: What is bufferedAmount and why does it matter?](#83-what-is-bufferedamount-and-why-does-it-matter)
- [84: What is the maximum message size for a data channel?](#84-what-is-the-maximum-message-size-for-a-data-channel)
- [85: How do you handle audio echo?](#85-how-do-you-handle-audio-echo)
- [86: What do noiseSuppression and autoGainControl do?](#86-what-do-noisesuppression-and-autogaincontrol-do)
- [87: How do you change the audio output device?](#87-how-do-you-change-the-audio-output-device)
- [88: How do you pause a video element for a remote track?](#88-how-do-you-pause-a-video-element-for-a-remote-track)
- [89: Why does remote video sometimes not play automatically?](#89-why-does-remote-video-sometimes-not-play-automatically)
- [90: How do you handle getUserMedia errors?](#90-how-do-you-handle-getusermedia-errors)
- [91: What is the difference between a mesh, an SFU and an MCU for cost?](#91-what-is-the-difference-between-a-mesh-an-sfu-and-an-mcu-for-cost)
- [92: What is contentHint and when should you set it?](#92-what-is-contenthint-and-when-should-you-set-it)
- [93: How do you check which codecs the browser can send?](#93-how-do-you-check-which-codecs-the-browser-can-send)
- [94: How do you record a remote stream in the browser?](#94-how-do-you-record-a-remote-stream-in-the-browser)
- [95: How do you test WebRTC on one machine?](#95-how-do-you-test-webrtc-on-one-machine)
- [96: How do you handle a peer leaving without a clean hang-up?](#96-how-do-you-handle-a-peer-leaving-without-a-clean-hang-up)
- [97: What do mDNS candidates mean?](#97-what-do-mdns-candidates-mean)
- [98: How do you reject an SDP that you do not trust?](#98-how-do-you-reject-an-sdp-that-you-do-not-trust)
- [99: How do you release camera and microphone when the React component unmounts?](#99-how-do-you-release-camera-and-microphone-when-the-react-component-unmounts)
- [100: What is the most common mistake when a call works on one side and not the other?](#100-what-is-the-most-common-mistake-when-a-call-works-on-one-side-and-not-the-other)

### Advanced Questions (101-150)

- [101: How does an SFU scale compared to a mesh?](#101-how-does-an-sfu-scale-compared-to-a-mesh)
- [102: What does an SFU do for each packet?](#102-what-does-an-sfu-do-for-each-packet)
- [103: What are the costs of an MCU compared to an SFU?](#103-what-are-the-costs-of-an-mcu-compared-to-an-sfu)
- [104: Compare simulcast and SVC.](#104-compare-simulcast-and-svc)
- [105: What is the scalabilityMode setting?](#105-what-is-the-scalabilitymode-setting)
- [106: How does congestion control work in WebRTC?](#106-how-does-congestion-control-work-in-webrtc)
- [107: What is REMB and how does it differ from TWCC?](#107-what-is-remb-and-how-does-it-differ-from-twcc)
- [108: What are NACK, PLI and FIR?](#108-what-are-nack-pli-and-fir)
- [109: How does the jitter buffer affect quality?](#109-how-does-the-jitter-buffer-affect-quality)
- [110: What is FEC and RED?](#110-what-is-fec-and-red)
- [111: What do the Opus settings in SDP do?](#111-what-do-the-opus-settings-in-sdp-do)
- [112: How do VP8, VP9, H.264 and AV1 differ in practice?](#112-how-do-vp8-vp9-h264-and-av1-differ-in-practice)
- [113: What is an encoded transform?](#113-what-is-an-encoded-transform)
- [114: How do you build end-to-end encryption on top of WebRTC?](#114-how-do-you-build-end-to-end-encryption-on-top-of-webrtc)
- [115: How would you design key exchange for an E2EE call?](#115-how-would-you-design-key-exchange-for-an-e2ee-call)
- [116: What are the main security risks in WebRTC?](#116-what-are-the-main-security-risks-in-webrtc)
- [117: Why is TURN abuse a risk, and how do you prevent it?](#117-why-is-turn-abuse-a-risk-and-how-do-you-prevent-it)
- [118: How does DTLS fingerprint verification help?](#118-how-does-dtls-fingerprint-verification-help)
- [119: What does the Permissions-Policy header do for WebRTC?](#119-what-does-the-permissions-policy-header-do-for-webrtc)
- [120: How do you scale signaling for many rooms?](#120-how-do-you-scale-signaling-for-many-rooms)
- [121: How do you scale TURN?](#121-how-do-you-scale-turn)
- [122: How do SFUs scale across regions?](#122-how-do-sfus-scale-across-regions)
- [123: How do you choose which simulcast layer to send to each receiver?](#123-how-do-you-choose-which-simulcast-layer-to-send-to-each-receiver)
- [124: What is an ICE restart strategy for a network change?](#124-what-is-an-ice-restart-strategy-for-a-network-change)
- [125: What is symmetric NAT and why is it a problem?](#125-what-is-symmetric-nat-and-why-is-it-a-problem)
- [126: How do firewalls affect WebRTC?](#126-how-do-firewalls-affect-webrtc)
- [127: How does lip sync work between audio and video?](#127-how-does-lip-sync-work-between-audio-and-video)
- [128: What is the difference between inbound-rtp and remote-inbound-rtp?](#128-what-is-the-difference-between-inbound-rtp-and-remote-inbound-rtp)
- [129: What does qualityLimitationReason tell you?](#129-what-does-qualitylimitationreason-tell-you)
- [130: How do you handle screen sharing with bandwidth limits?](#130-how-do-you-handle-screen-sharing-with-bandwidth-limits)
- [131: How do you pause layers you do not need?](#131-how-do-you-pause-layers-you-do-not-need)
- [132: How do you handle multiple peers with one peer connection per remote user?](#132-how-do-you-handle-multiple-peers-with-one-peer-connection-per-remote-user)
- [133: What happens when the same track is added to two connections?](#133-what-happens-when-the-same-track-is-added-to-two-connections)
- [134: How does glare show up in a multi-party call?](#134-how-does-glare-show-up-in-a-multi-party-call)
- [135: What is a data channel used for in a call with an SFU?](#135-what-is-a-data-channel-used-for-in-a-call-with-an-sfu)
- [136: What is the main difference between WebRTC data channels and WebTransport?](#136-what-is-the-main-difference-between-webrtc-data-channels-and-webtransport)
- [137: How do you transfer a large file over a data channel?](#137-how-do-you-transfer-a-large-file-over-a-data-channel)
- [138: How do you handle a data channel that closes unexpectedly?](#138-how-do-you-handle-a-data-channel-that-closes-unexpectedly)
- [139: How do you handle a large group call on mobile?](#139-how-do-you-handle-a-large-group-call-on-mobile)
- [140: What are the iOS and Safari issues to plan for?](#140-what-are-the-ios-and-safari-issues-to-plan-for)
- [141: Compare WebRTC and HLS for live streaming.](#141-compare-webrtc-and-hls-for-live-streaming)
- [142: Design a video room for a thousand viewers with a few presenters.](#142-design-a-video-room-for-a-thousand-viewers-with-a-few-presenters)
- [143: A call works on the office network but fails at home. How do you debug it?](#143-a-call-works-on-the-office-network-but-fails-at-home-how-do-you-debug-it)
- [144: Video freezes after the user switches from Wi-Fi to mobile data. What do you check?](#144-video-freezes-after-the-user-switches-from-wi-fi-to-mobile-data-what-do-you-check)
- [145: How do you record a multi-party call?](#145-how-do-you-record-a-multi-party-call)
- [146: Audio sounds thin on a mobile device. What do you check?](#146-audio-sounds-thin-on-a-mobile-device-what-do-you-check)
- [147: Why should you compare stats over an interval instead of a single read?](#147-why-should-you-compare-stats-over-an-interval-instead-of-a-single-read)
- [148: How do you process video frames before sending, such as blurring the background?](#148-how-do-you-process-video-frames-before-sending-such-as-blurring-the-background)
- [149: Why did Unified Plan replace Plan B?](#149-why-did-unified-plan-replace-plan-b)
- [150: What should you check first when designing a production WebRTC system?](#150-what-should-you-check-first-when-designing-a-production-webrtc-system)

---

# Easy Questions (1-50)

## 1: What is WebRTC?

WebRTC (Web Real-Time Communication) is a set of browser APIs and protocols for sending audio, video and arbitrary data directly between peers in real time. The media travels peer to peer when the network allows it, so the server only helps with setup. It is an open standard from the W3C and the IETF, and it is built into Chrome, Edge, Firefox and Safari.

## 2: What are the main JavaScript objects in the WebRTC API?

The main objects are `RTCPeerConnection` (the connection between two peers), `MediaStream` and `MediaStreamTrack` (the media), `RTCDataChannel` (arbitrary data), `RTCRtpSender` and `RTCRtpReceiver` (the media senders and receivers), `RTCRtpTransceiver` (a sender and receiver pair), and `RTCIceCandidate` (a network address the peers can try). Media capture comes from `navigator.mediaDevices`.

## 3: What does RTCPeerConnection do?

`RTCPeerConnection` manages one connection between two peers. It creates and applies session descriptions (offers and answers), gathers and checks ICE candidates, encrypts media with DTLS and SRTP, and exposes events such as `ontrack`, `ondatachannel` and `onconnectionstatechange`.

```js
const pc = new RTCPeerConnection({
  iceServers: [{ urls: "stun:stun.example.com:3478" }],
});
```

## 4: Does WebRTC define how peers find each other?

No. WebRTC does not define signaling. Peers must exchange session descriptions and ICE candidates through some other channel, usually a WebSocket server or an HTTP API. This is why every WebRTC app needs its own signaling server or service, even though the media itself goes peer to peer.

## 5: What is SDP?

SDP (Session Description Protocol) is a text format that describes a media session. It lists the media sections (audio, video, application for data channels), the codecs and their settings, the ICE username fragment and password, the DTLS fingerprint, and the streams (SSRCs) each side will send. Each peer sends its SDP to the other side during negotiation.

## 6: What is the difference between an offer and an answer?

An offer is the session description the peer that starts the call creates first. It lists what the peer can send and receive. The other peer reads the offer, picks the parts it supports, and replies with an answer. Both sides must end up in agreement before media flows.

```js
const offer = await pc.createOffer();
await pc.setLocalDescription(offer);
// send offer to the remote peer through signaling
```

## 7: What is ICE?

ICE (Interactive Connectivity Establishment) is the process that finds a network path between two peers. Each peer gathers a list of candidate addresses, exchanges them with the other peer, and runs connectivity checks on every pair. It picks the best working pair, which can be a direct connection, a connection through a reflexive address, or a relay through a TURN server.

## 8: What are host, srflx and relay candidates?

A host candidate is a local IP address and port of the device. A server reflexive (srflx) candidate is the public address and port that a STUN server sees for the device, which is useful behind a NAT. A relay candidate is an address allocated on a TURN server, used when a direct path cannot be found. A peer-reflexive (prflx) candidate is learned during connectivity checks.

## 9: What is STUN?

STUN (Session Traversal Utilities for NAT) is a small protocol where a client asks a public server what its address looks like from the internet. The client then shares that address as a candidate. STUN is cheap because it only handles small requests and does not carry media.

## 10: What is TURN?

TURN (Traversal Using Relays around NAT) is a relay server. When a direct or STUN-based path fails, for example behind a strict firewall or a symmetric NAT, both peers send their media through the TURN server. TURN uses bandwidth on the server, so it is the fallback, not the default.

## 11: How do you ask for camera and microphone access?

Call `navigator.mediaDevices.getUserMedia()` with constraints. It returns a promise that resolves to a `MediaStream`. The browser asks the user for permission the first time. The page must be served over a secure context (HTTPS or localhost).

```js
const stream = await navigator.mediaDevices.getUserMedia({
  audio: true,
  video: true,
});
localVideo.srcObject = stream;
```

## 12: How do you send your local media to the other peer?

Add each track to the peer connection with `addTrack()`. The method takes the track and the stream it belongs to, and it returns an `RTCRtpSender`. Adding a track changes the session, so the connection must be renegotiated before the remote side sees it.

```js
for (const track of stream.getTracks()) {
  pc.addTrack(track, stream);
}
```

## 13: How do you receive the remote media?

Listen for the `track` event. The event gives you the remote `MediaStreamTrack`, the receiver, and the streams it belongs to. Attach the stream to a `<video>` element to play it.

```js
pc.ontrack = (event) => {
  remoteVideo.srcObject = event.streams[0];
};
```

## 14: What is the difference between a MediaStream and a MediaStreamTrack?

A `MediaStreamTrack` is a single source of media, such as one audio track from a microphone or one video track from a camera. A `MediaStream` is a group of tracks that are meant to play together. A stream can hold any number of audio and video tracks, and the same track can appear in more than one stream.

## 15: What is an RTCDataChannel?

An `RTCDataChannel` sends arbitrary text or binary messages between peers over the same connection. It runs on SCTP over DTLS, so the data is encrypted. It is useful for chat, game state, file transfer and control messages next to the audio and video.

## 16: How do you create a data channel?

Call `createDataChannel()` on the peer connection before you create the offer. The other peer gets it through the `ondatachannel` event.

```js
const dc = pc.createDataChannel("chat");

dc.onopen = () => dc.send("hello");
dc.onmessage = (event) => console.log(event.data);

pc.ondatachannel = (event) => {
  const remoteChannel = event.channel;
  remoteChannel.onmessage = (e) => console.log(e.data);
};
```

## 17: Is a data channel reliable?

By default, yes. A data channel is ordered and reliable, which works like TCP. You can change this with the `ordered`, `maxPacketLifeTime` and `maxRetransmits` options. Setting `maxRetransmits: 0` gives unreliable delivery, which suits position updates in a game where old data is useless.

## 18: What does getDisplayMedia do?

`navigator.mediaDevices.getDisplayMedia()` asks the user to pick a screen, a window or a browser tab and returns a stream with its video track. It is the standard way to build screen sharing. Like `getUserMedia`, it needs a secure context and user approval.

## 19: What are connectionState and iceConnectionState?

`connectionState` is the overall state of the peer connection. Its values are `new`, `connecting`, `connected`, `disconnected`, `failed` and `closed`. `iceConnectionState` only tracks the ICE part, with values such as `checking`, `connected`, `completed` and `failed`. Most apps watch `connectionState` for the UI and use `iceConnectionState` for ICE-specific logic.

```js
pc.onconnectionstatechange = () => {
  console.log("state:", pc.connectionState);
};
```

## 20: What is trickle ICE?

Trickle ICE means each ICE candidate is sent to the other peer as soon as it is found, instead of waiting until all candidates are gathered. Calls start faster because the connection checks begin before gathering finishes. Peers send an end-of-candidates signal when gathering is done.

```js
pc.onicecandidate = ({ candidate }) => {
  if (candidate) signaling.send({ candidate });
};
```

## 21: What are DTLS and SRTP used for in WebRTC?

DTLS (Datagram Transport Layer Security) performs a handshake that sets up keys and checks the certificate fingerprint that is listed in the SDP. SRTP (Secure RTP) uses those keys to encrypt the audio and video packets. Together they make media encrypted by default. Data channels use SCTP over DTLS.

## 22: What are RTP and RTCP?

RTP (Real-time Transport Protocol) carries the audio and video packets, with sequence numbers and timestamps. RTCP (RTP Control Protocol) carries feedback about the stream, such as packet loss reports, round-trip time and keyframe requests. WebRTC multiplexes RTP and RTCP on one port, which is called RTCP mux.

## 23: Why does WebRTC require a secure context?

Camera, microphone and screen access are powerful features, so browsers only allow them in a secure context: HTTPS, or `localhost` during development. Without that, `getUserMedia` and `getDisplayMedia` reject with an error. The peer connection itself also depends on secure transport through DTLS.

## 24: What is the difference between disabling and stopping a track?

Setting `track.enabled = false` mutes the track but keeps it attached and the connection open. The remote side gets silence or black frames. Calling `track.stop()` ends the track for good and releases the device, so the camera light turns off. A stopped track cannot be restarted, so you need to call `getUserMedia` again.

## 25: What is a mesh topology?

In a mesh call, every participant opens a direct peer connection to every other participant. It is simple and has low latency, but each device must encode and send one stream per peer and decode one stream per peer. Mesh works well for two to four people and becomes expensive beyond that.

## 26: What is the difference between a 1:1 call and a group call?

A 1:1 call has one peer connection between two devices. A group call needs a topology such as mesh, an SFU or an MCU, because each device would otherwise send its media to every other participant. Group calls also need more signaling to track who joined, who left and which tracks belong to whom.

## 27: How do you close a connection and release resources?

Call `pc.close()` to end the connection and free its sockets and codecs. Also stop the local tracks with `track.stop()` so the camera and microphone are released. Remove the event handlers and the data channels as well if the page keeps going. Forgetting to stop tracks is a common cause of a camera light staying on after a call ends.

```js
function hangUp() {
  pc.close();
  localStream.getTracks().forEach((track) => track.stop());
}
```

## 28: What is the offer/answer exchange used for?

The exchange sets up the session: which media types are included, which codecs each side accepts, which ICE credentials to use and which encryption fingerprint to trust. Until both sides have set a local and a remote description, no media is sent. Every change to the set of tracks or data channels requires another exchange.

## 29: What does setLocalDescription do?

`setLocalDescription()` applies a session description to the local side of the connection. For an offer, it moves the connection to the `have-local-offer` state. It also starts ICE gathering. You must call `setRemoteDescription()` with the other peer's description to complete the exchange.

## 30: What are the signaling states?

The `signalingState` property shows where the offer/answer exchange is. The main values are `stable` (no exchange in progress), `have-local-offer`, `have-remote-offer`, `have-local-pranswer`, `have-remote-pranswer` and `closed`. Apps check it before creating a new offer so they do not collide with an exchange that is still running.

## 31: What do the stun, stuns, turn and turns URL schemes mean?

`stun:` points to a STUN server over UDP, and `stuns:` uses TLS. `turn:` points to a TURN server, and `turns:` uses TLS. A URL can add a transport, such as `?transport=tcp`. Only `turn:` and `turns:` entries need a `username` and `credential`, and those values are visible to the browser, so use short-lived ones.

```js
const pc = new RTCPeerConnection({
  iceServers: [
    { urls: "stun:stun.example.com:3478" },
    {
      urls: "turns:turn.example.com:443?transport=tcp",
      username: "u",
      credential: "c",
    },
  ],
});
```

## 32: What is the difference between audio and video constraints?

Constraints tell the browser which devices and settings you want. For audio, you can ask for `echoCancellation`, `noiseSuppression` and `autoGainControl`. For video, you can ask for `width`, `height`, `frameRate` and `facingMode`. Each constraint can be a plain value, `ideal`, `exact`, `min` or `max`. The browser picks the closest match it can deliver.

```js
const stream = await navigator.mediaDevices.getUserMedia({
  audio: { echoCancellation: true, noiseSuppression: true },
  video: { width: { ideal: 1280 }, frameRate: { ideal: 30 } },
});
```

## 33: How do you list the cameras and microphones?

Call `navigator.mediaDevices.enumerateDevices()`. It returns an array of `MediaDeviceInfo` objects with a `kind` such as `videoinput`, `audioinput` or `audiooutput`, a `deviceId`, and a `label`. Labels are empty until the user has granted camera or microphone permission.

```js
const devices = await navigator.mediaDevices.enumerateDevices();
const cameras = devices.filter((d) => d.kind === "videoinput");
```

## 34: How do you switch to a different camera during a call?

Get a new stream with `getUserMedia()` using the new `deviceId`, then call `replaceTrack()` on the video sender. This swaps the track without renegotiating the connection. Stop the old track after the swap so the old camera is released.

```js
const newStream = await navigator.mediaDevices.getUserMedia({
  video: { deviceId: { exact: newCameraId } },
});
const sender = pc.getSenders().find((s) => s.track?.kind === "video");
await sender.replaceTrack(newStream.getVideoTracks()[0]);
```

## 35: What is the difference between a peer connection and a signaling server?

A peer connection is the WebRTC object in the browser. It handles media, ICE and encryption. A signaling server is your own service that relays offers, answers and ICE candidates between peers so they can find each other. The signaling server never sees the media when peers connect directly.

## 36: What is a STUN server used for in production?

In production, STUN is used to find the public address of each device. Many public STUN servers exist, but production apps usually run their own, or use a managed TURN service that also provides STUN. STUN alone does not relay media, so it cannot help when both peers sit behind symmetric NATs.

## 37: What is the default ICE gathering behaviour?

After `setLocalDescription()`, the browser starts gathering candidates. The `icegatheringstate` property moves from `new` to `gathering` and then to `complete`. The `onicecandidate` event fires for each candidate, and a final event with a null candidate marks the end of gathering.

## 38: Can you send media without a server?

Two browser tabs on the same machine can connect without an external server if you pass the offer and answer by hand, for example by copying text, or by using the same page to hold both connections. This is useful for learning and tests. Real apps still need a signaling path, because two devices on different networks cannot find each other by themselves.

## 39: What is a media server?

A media server is a server that receives media from clients and forwards or mixes it. It can be an SFU (Selective Forwarding Unit), which forwards streams without decoding them, or an MCU (Multipoint Control Unit), which decodes and mixes the streams into one. Media servers are needed for large calls, recording and broadcasting.

## 40: What is an SFU?

An SFU (Selective Forwarding Unit) receives one stream from each participant and forwards it to the others. It does not decode the video, so the server uses little CPU. Each client sends one upload and downloads one stream per remote participant. Janus, mediasoup, LiveKit and Jitsi Videobridge are common SFUs.

## 41: What is an MCU?

An MCU (Multipoint Control Unit) receives each participant's stream, decodes them, mixes them into one composite video, and sends a single stream to each client. Clients need only one download, which helps weak devices. The cost is high CPU use on the server and added latency from decoding and encoding.

## 42: What is the difference between a sender and a receiver?

An `RTCRtpSender` controls outgoing media. It holds the track being sent and its encoding settings, and you use it to replace tracks or change bitrate. An `RTCRtpReceiver` handles incoming media, and it exposes the incoming track and stats. Each transceiver has one sender and one receiver.

## 43: What does getSenders return?

`pc.getSenders()` returns an array of all `RTCRtpSender` objects on the connection, including ones with no track. Use it to find the sender for a kind of media, for example the video sender, when you need to replace a track or change its parameters.

## 44: What is a MediaStream ID used for?

Each stream has an `id` that the remote side sees in `ontrack`. Apps use it to match a remote track to a participant, for example by sending a mapping message through signaling or the data channel. The stream ID is not a user identity, so apps should not rely on it for security.

## 45: Can a TURN server read the media it relays?

No, not when the call uses WebRTC's normal encryption. The media is encrypted with DTLS-SRTP between the two peers, so the TURN server only forwards encrypted packets. It can see metadata such as the IP addresses, ports and the amount of traffic, and it can drop or slow the packets.

## 46: Why do many calls fail behind a corporate firewall?

Strict firewalls block UDP, or only allow outgoing web traffic on ports 80 and 443. Without a path, ICE has no candidate pair that works. A TURN server reachable over TCP or TLS on port 443 is the usual fix. Testing with the browser's `chrome://webrtc-internals` page helps find which candidate types were tried.

## 47: What does chrome://webrtc-internals show?

It is a Chromium debugging page that lists every peer connection in the browser. It shows the SDP, ICE candidates and the nominated candidate pair, the stats over time, and the events that happened. It is the first tool to open when a call fails in Chrome or Edge.

## 48: Is a WebRTC call end-to-end encrypted by default?

WebRTC encrypts media between each peer and the next hop, using DTLS-SRTP. A media server that forwards or mixes the streams can still read the media, because it terminates the encryption. True end-to-end encryption needs an extra layer, such as SFrame or insertable streams, where the keys are known only to the participants.

## 49: What is the difference between a WebRTC connection and a WebSocket?

A WebSocket is a single client-to-server connection over TCP, and the server sees all messages. A WebRTC peer connection goes directly between peers, uses UDP by default, is built for real-time media, and carries audio, video and data channels with congestion control. WebSockets are commonly used for signaling in WebRTC apps.

## 50: Why do WebRTC apps usually use both a signaling server and STUN and TURN servers?

The signaling server lets peers find each other and exchange session descriptions. STUN gives each peer its public address for a direct path. TURN gives a relay when no direct path works. Each piece has a different job, and a call needs all three to work reliably across the internet.

# Moderate Questions (51-100)

## 51: How do you build signaling with WebSockets on Node.js?

Run a WebSocket server, keep track of the peers in each room, and relay each message to the other peers in that room. The server does not need to understand SDP or ICE. It only passes JSON messages along. The `ws` package is a common choice.

```js
import { WebSocketServer, WebSocket } from "ws";

const wss = new WebSocketServer({ port: 8080 });
const rooms = new Map(); // roomId -> Set of sockets

wss.on("connection", (socket) => {
  let roomId = null;

  socket.on("message", (data) => {
    const msg = JSON.parse(data.toString());

    if (msg.type === "join") {
      roomId = msg.room;
      if (!rooms.has(roomId)) rooms.set(roomId, new Set());
      rooms.get(roomId).add(socket);
      return;
    }

    for (const peer of rooms.get(roomId) ?? []) {
      if (peer !== socket && peer.readyState === WebSocket.OPEN) {
        peer.send(JSON.stringify(msg));
      }
    }
  });

  socket.on("close", () => rooms.get(roomId)?.delete(socket));
});
```

## 52: What is the perfect negotiation pattern?

Perfect negotiation is a pattern from the W3C WebRTC spec that handles offer collisions without special cases. Both peers run the same code. One peer is marked polite and the other impolite. When both send an offer at the same time (a glare), the impolite peer ignores the incoming offer and the polite peer rolls back its own offer and accepts the remote one.

## 53: Show the core of the perfect negotiation pattern.

The code below uses a `signal` object that wraps your signaling channel with `send()` and an `onmessage` handler. The flags track collisions. Both peers use the same code, and only the `polite` value differs.

```js
const polite = true; // the other peer uses false
let makingOffer = false;
let ignoreOffer = false;
let isSettingRemoteAnswerPending = false;

pc.onnegotiationneeded = async () => {
  try {
    makingOffer = true;
    await pc.setLocalDescription(); // creates an offer or answer as needed
    signal.send({ description: pc.localDescription });
  } catch (err) {
    console.error(err);
  } finally {
    makingOffer = false;
  }
};

pc.onicecandidate = ({ candidate }) => signal.send({ candidate });

signal.onmessage = async ({ description, candidate }) => {
  try {
    if (description) {
      const offerCollision =
        description.type === "offer" &&
        (makingOffer || pc.signalingState !== "stable");
      ignoreOffer = !polite && offerCollision;
      if (ignoreOffer) return;

      isSettingRemoteAnswerPending = description.type === "answer";
      await pc.setRemoteDescription(description); // rolls back if needed
      isSettingRemoteAnswerPending = false;

      if (description.type === "offer") {
        await pc.setLocalDescription();
        signal.send({ description: pc.localDescription });
      }
    } else if (candidate) {
      try {
        await pc.addIceCandidate(candidate);
      } catch (err) {
        if (!ignoreOffer) throw err;
      }
    }
  } catch (err) {
    console.error(err);
  }
};
```

## 54: What is glare?

Glare happens when both peers create an offer at the same time, so each receives an offer while it is in the `have-local-offer` state. Without handling, `setRemoteDescription()` fails. The perfect negotiation pattern resolves it by letting one peer roll back its own offer, or by letting one peer ignore the other's offer.

## 55: Why must you buffer ICE candidates?

A candidate can arrive before the remote description is set. Calling `addIceCandidate()` at that point throws an error. Apps can hold early candidates in a queue, then add them after `setRemoteDescription()` completes. The perfect negotiation pattern avoids the queue by ignoring the error for ignored offers.

## 56: What does setLocalDescription() with no arguments do?

It creates an offer when the connection is stable, or an answer when there is a pending remote offer, and then applies it. The browser picks the right type for you. It is the modern replacement for the older pattern of calling `createOffer()` or `createAnswer()` and then passing the result to `setLocalDescription()`.

## 57: When does negotiationneeded fire?

The `negotiationneeded` event fires when the connection needs a new offer, for example after `addTrack()`, `addTransceiver()`, `createDataChannel()` or `restartIce()`. It fires only when the state is `stable`. If your handler creates and sends an offer every time, a single change can cause extra offers, so keep the handler idempotent and guard it with the flags from perfect negotiation.

## 58: What is the difference between addTrack and addTransceiver?

`addTrack()` is the simpler API. It reuses an existing transceiver when one is free, or creates a new one. `addTransceiver()` lets you create a transceiver before any track exists, with a `direction` and optional `sendEncodings`. Use `addTransceiver()` when you need a receive-only track, simulcast layers, or precise control of the negotiation.

## 59: How do you add a receive-only video transceiver?

Create a transceiver with the `kind` and set `direction` to `recvonly`. This tells the remote side to send video even though you have no camera. It replaces the old `offerToReceiveVideo` option.

```js
pc.addTransceiver("video", { direction: "recvonly" });
pc.addTransceiver("audio", { direction: "recvonly" });
```

## 60: What do the transceiver direction values mean?

The values are `sendrecv`, `sendonly`, `recvonly` and `inactive`. The `direction` property is what you want, and `currentDirection` is what was agreed in the last negotiation. A sender that is paused can use `inactive` or the `active` flag on its encodings, depending on what you need.

## 61: How do you change the bitrate of a sender?

Read the sender parameters with `getParameters()`, change the `maxBitrate` of an encoding, and write them back with `setParameters()`. The `transactionId` is handled for you if you pass the same object back, so always use the object that `getParameters()` returned.

```js
const sender = pc.getSenders().find((s) => s.track?.kind === "video");
const params = sender.getParameters();
if (!params.encodings.length) params.encodings.push({});
params.encodings[0].maxBitrate = 800_000; // 800 kbps
await sender.setParameters(params);
```

## 62: Why does getParameters return a transactionId?

`setParameters()` must be called with the same parameters object from the last `getParameters()`. The `transactionId` ties the two calls together, so changes made by another part of the app are not silently overwritten. Calling `setParameters()` with a new object without first reading the current one throws an error.

## 63: What is simulcast?

Simulcast means the sender encodes the same video at several resolutions and bitrates at once, and sends all of them. The SFU then chooses which layer to forward to each receiver based on that receiver's bandwidth and screen size. Each layer is identified by a `rid`.

## 64: How do you set up simulcast?

Pass `sendEncodings` to `addTransceiver()`. Each entry has a `rid`, an optional `scaleResolutionDownBy` and a `maxBitrate`. Order the layers from lowest to highest, and keep the total bitrate within what the device can upload.

```js
const transceiver = pc.addTransceiver(videoTrack, {
  direction: "sendonly",
  sendEncodings: [
    { rid: "q", scaleResolutionDownBy: 4, maxBitrate: 150_000 },
    { rid: "h", scaleResolutionDownBy: 2, maxBitrate: 500_000 },
    { rid: "f", maxBitrate: 1_500_000 },
  ],
});
```

## 65: How do you choose codecs for a transceiver?

Read the supported codecs with `RTCRtpSender.getCapabilities('video')`, then pass a reordered list to `setCodecPreferences()` on the transceiver. The first codec in the list is preferred. Call this before creating the offer, because the codec list goes into the SDP.

```js
const { codecs } = RTCRtpSender.getCapabilities("video");
const vp8First = [
  ...codecs.filter((c) => c.mimeType === "video/VP8"),
  ...codecs.filter((c) => c.mimeType !== "video/VP8"),
];
transceiver.setCodecPreferences(vp8First);
```

## 66: What is the difference between VP8, VP9 and H.264 for WebRTC?

VP8 is the default codec in WebRTC and it is supported everywhere. VP9 compresses better but costs more CPU, and it has a scalable mode for SVC. H.264 uses hardware encoders on most phones and laptops, which helps battery life. Pick the codec based on the devices in your user base, and test with real hardware.

## 67: What is degradationPreference?

It tells the encoder what to sacrifice when bandwidth or CPU is short. `maintain-framerate` keeps motion smooth and lowers resolution. `maintain-resolution` keeps the sharpness and lowers frame rate, which suits screen sharing. `balanced` is the default compromise. Set it through `setParameters()`.

```js
const params = sender.getParameters();
params.degradationPreference = "maintain-resolution";
await sender.setParameters(params);
```

## 68: How do you limit the frame rate or resolution of a sender?

Use `maxFramerate` and `scaleResolutionDownBy` on an encoding. `scaleResolutionDownBy: 2` halves the width and the height. `maxFramerate` caps the frames per second. You can also use `applyConstraints()` on the track to limit the capture, which lowers the work at the source.

## 69: What is replaceTrack and when do you use it?

`replaceTrack()` swaps the track on a sender without renegotiating the connection. It is useful when a user switches the camera, starts screen sharing, or mutes the microphone by removing the track. Passing `null` stops sending the media but keeps the transceiver. It does not change the SDP, so it is cheap.

```js
const screen = await navigator.mediaDevices.getDisplayMedia({ video: true });
const videoSender = pc.getSenders().find((s) => s.track?.kind === "video");
await videoSender.replaceTrack(screen.getVideoTracks()[0]);
```

## 70: What is the difference between removeTrack and replaceTrack(null)?

`removeTrack()` removes the sender from the connection and needs renegotiation. The remote side gets an event that the track ended. `replaceTrack(null)` keeps the sender and the transceiver, and only stops sending media. Use `replaceTrack(null)` for a quick mute, and `removeTrack()` when you really want the track gone from the session.

## 71: How do you read connection statistics?

Call `pc.getStats()`. It returns a promise that resolves to an `RTCStatsReport`, a map of stat objects. Each object has a `type`, such as `inbound-rtp`, `outbound-rtp`, `candidate-pair`, `codec` or `media-source`. Read the values you need, and compare two reports over time to compute rates.

```js
const report = await pc.getStats();
report.forEach((stat) => {
  if (stat.type === "inbound-rtp" && stat.kind === "video") {
    console.log("packets lost:", stat.packetsLost, "jitter:", stat.jitter);
  }
});
```

## 72: How do you find the round-trip time of a call?

Look for the `candidate-pair` stat that has `nominated` set to true and a `state` of `succeeded`. Its `currentRoundTripTime` gives the RTT in seconds. Multiply by 1000 to show milliseconds. Other fields such as `availableOutgoingBitrate` help with bandwidth decisions.

## 73: How do you compute bitrate from stats?

Store `bytesSent` or `bytesReceived` with its `timestamp` from one report. On the next report, divide the difference in bytes by the difference in time, then multiply by 8 to get bits per second. Stats counters only go up, so always use the difference between two reads.

## 74: What does packetsLost mean and how do you read it?

`packetsLost` counts RTP packets that never arrived. It is cumulative, so take the difference between two reports to get the current loss rate. A small loss rate is normal. A sustained loss above a few percent usually hurts audio and video noticeably, and the sender will lower the bitrate after reading RTCP feedback.

## 75: What is jitter?

Jitter is the variation in packet arrival time. The `jitter` value in `inbound-rtp` reports it in seconds. High jitter makes playback stutter unless the jitter buffer holds the packets longer, which adds delay. Compare jitter with round-trip time when you choose whether to adjust buffering.

## 76: How do you restart ICE?

Call `pc.restartIce()`. This generates new ICE credentials and gathers candidates again. It fires `negotiationneeded`, so your handler sends a new offer. ICE restarts are useful after a network change, for example when a laptop switches from Wi-Fi to a mobile network.

```js
pc.onconnectionstatechange = () => {
  if (pc.connectionState === "failed") pc.restartIce();
};
```

## 77: What is iceTransportPolicy and when should you use relay?

`iceTransportPolicy` controls which candidates ICE may use. `all` is the default. `relay` allows only TURN candidates, which hides the IP addresses of both peers from each other. Use `relay` when privacy is more important than latency, or to test that your TURN server works.

```js
const pc = new RTCPeerConnection({
  iceTransportPolicy: "relay",
  iceServers: [
    { urls: "turn:turn.example.com:443?transport=tcp", username, credential },
  ],
});
```

## 78: How do time-limited TURN credentials work?

Many TURN servers, including coturn, support the REST API scheme. The backend builds a username of the form `expiryTimestamp:userId` and a credential that is the HMAC of that username with a shared secret, encoded in base64. The client gets both values from your API and uses them until they expire. The TURN server checks the same HMAC, so no per-user password is stored in the browser.

```js
import crypto from "node:crypto";

export function turnCredentials(userId, secret, ttlSeconds = 3600) {
  const expiry = Math.floor(Date.now() / 1000) + ttlSeconds;
  const username = `${expiry}:${userId}`;
  const credential = crypto
    .createHmac("sha1", secret)
    .update(username)
    .digest("base64");
  return { username, credential };
}
```

## 79: What are the main ICE server options in the configuration?

The `iceServers` array takes objects with `urls`, and `username` and `credential` for TURN URLs. The `iceCandidatePoolSize` value asks the browser to pre-gather candidates before the offer is created. `bundlePolicy` and `rtcpMuxPolicy` control how many transports are used, and the default `max-bundle` with `require` is the modern choice.

## 80: How do you create an unordered data channel?

Set `ordered: false` in the options, and optionally `maxRetransmits` or `maxPacketLifeTime`. The data is delivered as it arrives, which helps real-time state such as cursor positions. Use reliable, ordered channels for chat and file transfer.

```js
const cursor = pc.createDataChannel("cursor", {
  ordered: false,
  maxRetransmits: 0,
});
```

## 81: What is a negotiated data channel?

A negotiated data channel is created on both sides with the same `id` and `negotiated: true`. Neither side waits for the `ondatachannel` event, and no in-band signal is needed for it. It is useful when both sides agree on the channel ahead of time, such as a fixed control channel.

```js
const a = pc1.createDataChannel("control", { negotiated: true, id: 1 });
const b = pc2.createDataChannel("control", { negotiated: true, id: 1 });
```

## 82: How do you send binary data over a data channel?

Set `binaryType` to `arraybuffer` or `blob` and send an `ArrayBuffer`, a typed array or a `Blob`. On the receiving side, the `message` event gives an `ArrayBuffer` when `binaryType` is `arraybuffer`. Large files should be split into chunks with a header that carries the index.

```js
dc.binaryType = "arraybuffer";
dc.onmessage = (event) => {
  if (typeof event.data !== "string") {
    const view = new Uint8Array(event.data);
    console.log("received bytes:", view.byteLength);
  }
};
```

## 83: What is bufferedAmount and why does it matter?

`dc.bufferedAmount` is the number of bytes waiting to be sent. If your app keeps calling `send()` faster than the network can deliver, the buffer grows without limit and memory use climbs. Watch the value and pause sending above a threshold, then resume when the `bufferedamountlow` event fires.

```js
dc.bufferedAmountLowThreshold = 256 * 1024;
dc.onbufferedamountlow = () => sendNextChunks();

function trySend(chunk) {
  if (dc.bufferedAmount > 4 * 1024 * 1024) return false;
  dc.send(chunk);
  return true;
}
```

## 84: What is the maximum message size for a data channel?

The `RTCSctpTransport` object exposes `maxMessageSize`, which is the largest message the connection can send. The limit differs between browsers, so read `pc.sctp.maxMessageSize` at runtime instead of hard-coding a value. Split large payloads into chunks that are well below that limit.

## 85: How do you handle audio echo?

Ask for `echoCancellation: true` in the audio constraints. The browser removes the sound that comes out of the speakers from the microphone signal. Echo cancellation works best with headphones on. If a device has poor hardware, the echo may still appear, so offer a mute button and a headphone hint.

## 86: What do noiseSuppression and autoGainControl do?

`noiseSuppression` reduces background noise such as fans and keyboards. `autoGainControl` raises quiet speech and lowers loud sounds to a steady level. Both run in the browser. They are on by default in most browsers, but explicit constraints make the behaviour predictable across devices.

## 87: How do you change the audio output device?

Call `setSinkId()` on an `HTMLMediaElement` with the `deviceId` of an `audiooutput` device. Chromium browsers support it. Check MDN for the current support in other browsers before you rely on it, and keep a fallback to the default output.

```js
const speakers = devices.find((d) => d.kind === "audiooutput");
await remoteAudio.setSinkId(speakers.deviceId);
```

## 88: How do you pause a video element for a remote track?

Set `track.enabled` on the remote track to false. The receiver keeps the connection open and stops rendering new frames. For a clean stop, you can also remove the element's `srcObject`. Avoid stopping remote tracks, because the browser does not let you restart them.

## 89: Why does remote video sometimes not play automatically?

Browsers block autoplay with sound until the user interacts with the page. Set `muted` on the element to allow autoplay, or call `play()` after a click. Also add the `playsinline` attribute on iOS so the video does not take over the full screen.

```html
<video autoplay playsinline muted></video>
```

## 90: How do you handle getUserMedia errors?

Catch the error and check `error.name`. `NotAllowedError` means the user denied permission or the page is blocked by policy. `NotFoundError` means no matching device exists. `NotReadableError` means another app holds the device. `OverconstrainedError` means the constraints cannot be met. Show a helpful message for each case.

```js
try {
  await navigator.mediaDevices.getUserMedia({ video: true, audio: true });
} catch (error) {
  if (error.name === "NotAllowedError") showPermissionHelp();
  else if (error.name === "NotFoundError") showNoDeviceMessage();
  else console.error(error);
}
```

## 91: What is the difference between a mesh, an SFU and an MCU for cost?

In a mesh, each client uploads one stream per peer, so upload bandwidth grows with the number of participants. An SFU keeps each client's upload at one or a few simulcast streams, and the server bandwidth grows with the number of downloads. An MCU keeps client bandwidth low but needs a lot of server CPU to decode and mix streams.

## 92: What is contentHint and when should you set it?

`contentHint` is a property on a `MediaStreamTrack`. Values include `motion` for video that changes a lot, `detail` for slides or documents where sharpness matters, and `speech` or `music` for audio. The encoder uses the hint to choose between frame rate and resolution. Set it right after you get the track.

```js
const screenTrack = screen.getVideoTracks()[0];
screenTrack.contentHint = "detail";
```

## 93: How do you check which codecs the browser can send?

Call the static method `RTCRtpSender.getCapabilities()` with `'audio'` or `'video'`. It returns the `codecs` and `headerExtensions` the browser supports. This does not depend on a connection, so you can use it to decide on codec preferences before the call starts.

## 94: How do you record a remote stream in the browser?

Create a `MediaRecorder` with the remote stream, then start it. Collect the `dataavailable` chunks and build a `Blob` when you stop. Only record with consent, and note that the recording is only what this peer receives, not the full call.

```js
const recorder = new MediaRecorder(remoteStream, { mimeType: "video/webm" });
const chunks = [];
recorder.ondataavailable = (e) => chunks.push(e.data);
recorder.onstop = () => {
  const blob = new Blob(chunks, { type: "video/webm" });
  saveFile(blob);
};
recorder.start(1000); // emit a chunk every second
```

## 95: How do you test WebRTC on one machine?

Create two `RTCPeerConnection` objects in one page and connect them by passing the offer, answer and candidates between them in memory. This tests negotiation and data channels without a network. For media, Chrome offers command-line flags such as `--use-fake-device-for-media-stream` and `--use-fake-ui-for-media-stream`, which skip the real camera and permission prompt.

## 96: How do you handle a peer leaving without a clean hang-up?

Watch `connectionState`. A `disconnected` state can recover on its own, so wait a few seconds. A `failed` state means ICE gave up, so try `restartIce()` once or tear the connection down. Also send a leave message through signaling, because a browser tab that closes may never fire a clean event.

## 97: What do mDNS candidates mean?

Browsers hide local IP addresses from web pages by replacing them with a random `.local` hostname, called an mDNS candidate. The browser resolves the name only on the local network, so two peers on the same LAN can still connect. This protects privacy. Peers on a LAN where mDNS is blocked may fail to connect, and a TURN relay is the usual fallback.

## 98: How do you reject an SDP that you do not trust?

Check the SDP before you call `setRemoteDescription()`. Confirm the media types match what you expect, the fingerprint is set, and the codecs are in your allow list. Reject SDP that adds unexpected media sections. Never run the SDP through string replacement without a clear reason, because the change can break the DTLS fingerprint or the codec negotiation.

## 99: How do you release camera and microphone when the React component unmounts?

Put the setup and cleanup in one effect. Close the peer connection, stop every local track and remove the event handlers in the cleanup function. Otherwise, a page that re-renders can leave a second peer connection running, and the camera light stays on.

```js
useEffect(() => {
  const pc = new RTCPeerConnection(config);
  // ...set up tracks and handlers
  return () => {
    pc.close();
    localStream?.getTracks().forEach((t) => t.stop());
  };
}, []);
```

## 100: What is the most common mistake when a call works on one side and not the other?

A common cause is that only one side adds media or sets a codec list that the other side cannot match. Another is a missing `setRemoteDescription()` on one side, or ICE candidates that never reached the other peer. Check `chrome://webrtc-internals` on both sides, compare the offer and answer SDP, and make sure every ICE candidate arrives at the other peer.

# Advanced Questions (101-150)

## 101: How does an SFU scale compared to a mesh?

In a mesh, every client uploads one stream per peer, so upload bandwidth and CPU grow with the number of participants. An SFU keeps each client at one upload, and the server only forwards packets. The server load grows with the number of downloads, which is cheap, because forwarding does not decode video. This is why SFUs handle rooms of dozens of participants.

## 102: What does an SFU do for each packet?

An SFU reads the RTP header, checks the SSRC and payload type, and forwards the packet to the subscribed receivers. For simulcast, it picks one layer per receiver by `rid` and drops packets from the other layers. It rewrites sequence numbers and SSRCs so each receiver sees a continuous stream. It also relays RTCP feedback such as NACK and PLI back to the sender.

## 103: What are the costs of an MCU compared to an SFU?

An MCU decodes every input, mixes the output and encodes one stream per participant, so CPU cost grows with both the number of inputs and outputs. It adds latency from decode and encode. Its benefit is that clients only need one downloaded stream and the layout is fixed on the server, which is useful for recording, broadcasting to large audiences and older devices.

## 104: Compare simulcast and SVC.

Simulcast sends several separate encoded streams, one per layer, so the upload cost grows with the number of layers. SVC (scalable video coding) sends one stream with layers that depend on each other, for example a base layer and enhancement layers, so it uses less upload bandwidth. The VP9 and AV1 codecs support SVC, which is set with a `scalabilityMode` such as `L3T3`. SVC is harder for the SFU to handle, because it must drop dependent frames correctly.

## 105: What is the scalabilityMode setting?

`scalabilityMode` is an encoding parameter that describes the layers of an SVC stream, using a name like `L1T3` (one spatial layer, three temporal layers) or `L3T3_KEY` (three spatial and three temporal layers, with key frames at every layer). Set it in `sendEncodings`. Support differs by codec and browser, so check the capabilities at runtime.

## 106: How does congestion control work in WebRTC?

WebRTC runs a bandwidth estimator on the receiver, historically Google Congestion Control (GCC). It uses delay changes and packet loss to estimate what the path can carry. Transport-wide congestion control (TWCC) lets the receiver report arrival times of each packet, so the sender can estimate the path more precisely. The encoder then adjusts the bitrate to match the estimate.

## 107: What is REMB and how does it differ from TWCC?

REMB (Receiver Estimated Maximum Bitrate) is an RTCP message where the receiver tells the sender the maximum bitrate it estimates. TWCC is a newer approach where the receiver reports per-packet arrival times, and the sender runs the estimate. TWCC works across many packets on one transport, and most browsers use it today. REMB is still seen in older SFU and Plan B setups.

## 108: What are NACK, PLI and FIR?

NACK (negative acknowledgement) is an RTCP message that asks the sender to resend specific lost packets, which is cheap when the round-trip time is short. PLI (Picture Loss Indication) asks the sender for a new keyframe when the decoder has lost the reference picture. FIR (Full Intra Request) is an older keyframe request with a sequence number. Heavy use of PLI costs bandwidth, so an SFU often rate-limits it.

## 109: How does the jitter buffer affect quality?

The jitter buffer holds packets for a short time so they play in order at a steady pace. A bigger buffer hides more jitter but adds delay. The browser adjusts the buffer on its own based on network conditions. For video, a late packet can freeze the picture, and for audio, a late packet can cause a gap, so buffer behaviour explains many stutter reports.

## 110: What is FEC and RED?

Forward error correction (FEC) sends extra packets so the receiver can rebuild lost packets without asking for a resend. RED (Redundant Encoding) is an RTP payload that carries older audio frames inside newer packets. Opus can also use in-band FEC, which is set with `useinbandfec=1` in the SDP. These tools trade bandwidth for loss resilience, which suits lossy mobile networks.

## 111: What do the Opus settings in SDP do?

Opus is the audio codec for WebRTC. The `fmtp` line can include `minptime`, `useinbandfec` for in-band FEC, `usedtx` for discontinuous transmission (silence is not sent), `stereo` and `maxaveragebitrate`. These settings change the audio bitrate, bandwidth use and how the codec behaves when packets are lost. Changing them by editing the SDP is risky, so test each change on real networks.

## 112: How do VP8, VP9, H.264 and AV1 differ in practice?

VP8 is the baseline, with broad support and modest CPU use. VP9 compresses better, supports SVC and is common in SFUs, but it uses more CPU when software encodes. H.264 has hardware encoders on most devices and is a good fit for mobile battery use. AV1 offers the best compression, but its encoding is expensive in software and support is still uneven across devices. The codec that the connection finally uses depends on both sides' support.

## 113: What is an encoded transform?

An encoded transform lets your code access the encoded frames before they are sent, or after they are received. In current browsers this is done with `RTCRtpScriptTransform` assigned to a sender's or receiver's `transform` property, and the work runs in a worker. It is the basis for end-to-end encryption, custom encryption and some media processing. Check MDN for the current browser support before you depend on it.

## 114: How do you build end-to-end encryption on top of WebRTC?

Use an encoded transform to encrypt each frame with a key shared only by the participants. SFrame is a standard that describes frame-level encryption for SFUs, and it adds a small header with a key ID. The SFU forwards the frames without the key, so it cannot read the media. The hard part is key distribution, which needs a secure exchange and rotation when participants leave.

## 115: How would you design key exchange for an E2EE call?

Use a leader, usually the first participant, who generates a random key and sends it to others through the signaling channel, encrypted with each participant's public key. When someone joins or leaves, a new key is generated and distributed so the leaver cannot decrypt new media. Include a key ID in each frame so receivers can select the right key during the change.

## 116: What are the main security risks in WebRTC?

Main risks include IP address leakage through host and reflexive candidates, abuse of TURN servers as open relays, unauthenticated signaling that lets anyone join a room, and malicious SDP or ICE candidates that point to internal addresses. Each one needs a control: `iceTransportPolicy: 'relay'` when privacy matters, time-limited TURN credentials, authenticated room joins and validation of incoming signaling messages.

## 117: Why is TURN abuse a risk, and how do you prevent it?

An open TURN server can relay traffic for anyone, so attackers can use it for bandwidth theft or to reach internal services. Require time-limited credentials that are tied to a user ID, set quotas per user, deny relays to private IP ranges, and log allocations. coturn supports these controls with its configuration options.

## 118: How does DTLS fingerprint verification help?

The SDP of each peer carries a fingerprint of its certificate. The DTLS handshake checks that the certificate matches the fingerprint, so an attacker in the middle cannot swap in another certificate without the SDP being changed. The signaling channel must be protected too, because an attacker who can edit the SDP can change the fingerprint. Use TLS for signaling.

## 119: What does the Permissions-Policy header do for WebRTC?

Permissions-Policy controls which features a page or iframe may use. The `camera`, `microphone` and `display-capture` policies decide whether embedded content can ask for media. In an iframe, the `allow` attribute must list the features, for example `allow="camera; microphone"`. Without it, the iframe cannot use the devices even if the parent page can.

## 120: How do you scale signaling for many rooms?

Keep signaling stateless where possible. Store the room membership in a shared store such as Redis, and use a pub/sub channel to deliver messages between servers. Sticky sessions or a routing layer can send each room to one server. Keep the messages small, and rate-limit joins and offers to stop abuse.

## 121: How do you scale TURN?

TURN is bandwidth-heavy, so scale it by region and by capacity. Run several coturn servers in the regions where your users are, and pick one with a DNS or an API response that considers the user's location. Each TURN server needs enough bandwidth, open UDP and TCP ports, and a fallback on TCP or TLS over port 443 for strict networks.

## 122: How do SFUs scale across regions?

A common pattern is cascading. Each region runs its own SFU, and the SFUs forward streams to each other over server-to-server links. A user connects to the closest SFU, and the media from other regions is relayed once per region instead of once per user. This keeps latency low and cuts cross-region bandwidth.

## 123: How do you choose which simulcast layer to send to each receiver?

The SFU reads the receiver's bandwidth estimate and the size of the video element or the requested resolution. It picks the highest layer that fits the bandwidth and the requested size. It can switch layers at a keyframe, because the decoder needs a keyframe to switch safely. Frequent switching causes visible blinks, so switches need hysteresis.

## 124: What is an ICE restart strategy for a network change?

When the network changes, the old candidates may no longer work. Watch `connectionState` for `disconnected` or `failed`, and call `restartIce()` after a short delay. Limit the restarts, for example to one per 10 seconds, and back off on repeated failures. Keep a TURN server in the configuration as well, because the new network may not allow a direct path.

## 125: What is symmetric NAT and why is it a problem?

A symmetric NAT gives a different public port for each destination. STUN returns an address that works only for the STUN server, so the peers cannot use it to reach each other. The only working path is a TURN relay. Most home routers use a less strict NAT, but many corporate and mobile carrier networks use symmetric NAT.

## 126: How do firewalls affect WebRTC?

Firewalls that block UDP force ICE to use TCP or TLS. Browsers can use TCP candidates, but this adds latency and can hurt quality. Some networks block all but web ports. Running TURN over TLS on port 443 is the most reliable fallback. Test the path from networks that your users really use.

## 127: How does lip sync work between audio and video?

Each RTP stream has its own clock. RTCP Sender Reports map the RTP timestamps to the NTP wall clock time of the sender. The receiver uses these mappings to align the audio and video playout. If the mapping is missing or wrong, the video drifts ahead or behind the audio, and the browser has to correct it.

## 128: What is the difference between inbound-rtp and remote-inbound-rtp?

`inbound-rtp` is the receiver's own count of the packets it got, including `packetsLost`, `jitter` and `framesDecoded`. `remote-inbound-rtp` is what the sender knows about the far side, built from the receiver reports (RTCP). It includes the remote loss and round-trip time as the receiver measured them. Read both on each side to tell whether the loss happened on the way out or the way in.

## 129: What does qualityLimitationReason tell you?

It tells you why the sender lowered its quality. A value of `cpu` means the device cannot encode fast enough, so reduce the resolution or use a lighter codec. A value of `bandwidth` means the path is limited, and simulcast or SVC can help. A value of `none` means the encoder is not limited. Use it to choose between a server-side change and a client-side change.

## 130: How do you handle screen sharing with bandwidth limits?

Set `contentHint` to `detail` or `text` and use `degradationPreference: 'maintain-resolution'` so text stays readable. Cap the frame rate at 5 to 15 frames per second for slides, and use a higher rate for video playback. Use the screen share as its own track with its own encoding, so it does not compete with the camera for the same bitrate budget.

## 131: How do you pause layers you do not need?

Set the `active` flag to `false` on an encoding in `setParameters()`. The sender stops encoding that layer, which saves CPU and bandwidth. An SFU can request this by a signaling message from the receiver's side, or the sender can use the stats to decide. Turn the layer back on when the receiver needs it.

## 132: How do you handle multiple peers with one peer connection per remote user?

Use one `RTCPeerConnection` per remote participant. Each connection has its own ICE state, its own transceivers and its own failure handling. Keep a map of participant IDs to connections. When someone leaves, close only that connection and remove its tracks from the UI, so the other calls are not affected.

## 133: What happens when the same track is added to two connections?

The same `MediaStreamTrack` can be added to multiple `RTCPeerConnection` objects, each with its own sender. Each connection encodes the track separately, so CPU cost grows with the number of connections. Track stops and `enabled` changes apply to all of them at once. Use this for mesh, but avoid it for large rooms.

## 134: How does glare show up in a multi-party call?

When the SFU or the clients renegotiate at the same time, offers can collide. Clients use the perfect negotiation pattern on each connection. Some SFUs require strict ordering of offers, so they queue renegotiations and send them one at a time. Track the signaling state and queue any pending change until the connection is stable again.

## 135: What is a data channel used for in a call with an SFU?

Data channels between a client and an SFU are often used for control messages, such as who is speaking, mute states or chat. Large data channels to the SFU can add load, so keep the messages small and throttle updates. A data channel from peer to peer is not always forwarded by the SFU, so check how your SFU handles data messages.

## 136: What is the main difference between WebRTC data channels and WebTransport?

WebRTC data channels run over SCTP on DTLS and are set up through the peer connection's SDP negotiation, which fits peer-to-peer use. WebTransport runs over HTTP/3 (QUIC) and connects a client to a server, with streams and datagrams. WebTransport needs no ICE and no SDP. Choose WebRTC for peer-to-peer data, and WebTransport for client to server, low-latency data.

## 137: How do you transfer a large file over a data channel?

Split the file into chunks of a safe size, such as 16 KB. Send a header with the file name, size and a count of chunks, then the chunks with an index. Respect `bufferedAmount` for backpressure, and let the receiver ask for missing chunks at the end. Use a hash of the whole file to check that the copy is correct.

## 138: How do you handle a data channel that closes unexpectedly?

Listen for the `close` and `error` events. The channel closes when the connection fails or closes, so check `pc.connectionState` before you try to reconnect. Keep the app state outside the channel, so a reconnect can resume the work from the last acknowledged message. Do not assume the messages were received after a close.

## 139: How do you handle a large group call on mobile?

Limit the number of video tiles and subscribe only to the layers that are visible. Use a lower simulcast layer for tiles that are small, and pause the video of tiles that are off screen. Watch the CPU and battery with stats, and lower the frame rate when the device is hot. Test on real phones, because emulators hide the real limits.

## 140: What are the iOS and Safari issues to plan for?

Safari needs `playsinline` for video, and autoplay with sound is blocked unless the user interacts with the page. Background tabs and apps may stop audio or video, and the OS may end the capture. Test codecs and simulcast on Safari, because support for some features lags behind Chromium. Use the feature checks in the code, not the browser name.

## 141: Compare WebRTC and HLS for live streaming.

WebRTC gives sub-second latency, which suits interactive calls and small rooms. HLS and DASH use HTTP segments and a CDN, so they scale to huge audiences, but latency is several seconds, or a few seconds with low-latency modes. For a webinar, a common design is WebRTC for the presenters and an HLS or DASH output for viewers, produced by a media server.

## 142: Design a video room for a thousand viewers with a few presenters.

Presenters publish with simulcast to an SFU. Viewers can join the SFU as receive-only clients, but a thousand WebRTC connections is hard for one server, so use a cascade of SFUs for the viewers. For a huge audience, run an MCU or a media pipeline that produces HLS or DASH for the viewers, and let them use the CDN. Keep the chat on a separate system, such as WebSockets.

## 143: A call works on the office network but fails at home. How do you debug it?

Compare the ICE candidates in `chrome://webrtc-internals` on both networks. If the office path used host candidates and the home path has no candidate pair that succeeded, check whether the home router has symmetric NAT, or whether UDP is blocked. Test with a relay-only policy to confirm TURN works. Often the fix is a TURN server reachable over TLS on port 443.

## 144: Video freezes after the user switches from Wi-Fi to mobile data. What do you check?

The old ICE candidates no longer work, so the connection moves through `disconnected` and maybe `failed`. Check whether the app restarts ICE after the change, and whether it limits the number of restarts. Check the stats for packet loss and the nominated pair. A TURN relay may be needed on the new network. Also check the jitter buffer for a long freeze, and the keyframe requests.

## 145: How do you record a multi-party call?

Use either composite or per-track recording. A composite recording is made by an MCU or a headless browser that renders the room layout into one file. It is simple to play, but the server pays CPU for the rendering. Per-track recording saves each participant's stream separately, which is cheaper and flexible, but the files must be synced and combined later. Get consent from all participants first.

## 146: Audio sounds thin on a mobile device. What do you check?

Check that echo cancellation and noise suppression are not too aggressive, and that the Opus bitrate is high enough. Look at `maxaveragebitrate` and the sender's `maxBitrate`. Check for DTX, which can clip the start of speech if the detector is slow. Check `qualityLimitationReason` and the packet loss on the audio stream, and test with the device's own mic on a quiet room.

## 147: Why should you compare stats over an interval instead of a single read?

Most stats are running counters, such as `bytesSent`, `packetsLost` and `framesDecoded`. A single read gives a total since the start of the call, which hides recent problems. Take a read every few seconds, and compare each value with the previous one to get rates and recent loss. Store the timestamp with each read, because the time between reads is not fixed.

## 148: How do you process video frames before sending, such as blurring the background?

Get the camera track, draw each frame to a canvas, apply the effect, and capture the canvas with `canvas.captureStream()`. Send the new track with `replaceTrack()`. For higher performance, use `MediaStreamTrackProcessor` and `MediaStreamTrackGenerator` where the browser supports them, or use encoded transforms. Watch CPU use, because the processing runs on each frame.

## 149: Why did Unified Plan replace Plan B?

Plan B put all tracks of one kind into a single media section, which made the SDP hard to use for multiple streams and for simulcast. Unified Plan gives one media section per track, which matches the spec and makes transceivers, simulcast and per-track control consistent. Modern browsers use Unified Plan by default, and you should not use the old `sdpSemantics` option.

## 150: What should you check first when designing a production WebRTC system?

Start with the network. Plan TURN capacity and regions, and test calls from strict networks. Choose the topology based on the group size, from mesh to SFU to MCU or a media pipeline. Add simulcast or SVC for mixed devices, and add metrics from getStats to a backend for each call. Plan the signaling security, the TLS setup and the consent rules for recording before you scale.
