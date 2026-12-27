# Networking Fundamentals (TCP/IP, UDP, OSI) Interview Questions and Answers

_Last updated: December 9, 2026_

50 networking interview questions with answers, split into three levels: 50 easy, 50 moderate and 50 advanced. The topics cover the OSI and TCP/IP models, IP addressing and subnets, NAT, TCP, UDP, QUIC, ARP, routing, MTU and common troubleshooting tools. The answers follow the current RFCs (for example RFC 9293 for TCP, RFC 9000 for QUIC and RFC 791 for IPv4), and the command examples are for Linux and macOS.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is a computer network?](#1-what-is-a-computer-network)
- [2: What are the seven layers of the OSI model?](#2-what-are-the-seven-layers-of-the-osi-model)
- [3: What are the layers of the TCP/IP model, and how do they map to OSI?](#3-what-are-the-layers-of-the-tcpip-model-and-how-do-they-map-to-osi)
- [4: What is encapsulation?](#4-what-is-encapsulation)
- [5: What is the difference between a hub, a switch and a router?](#5-what-is-the-difference-between-a-hub-a-switch-and-a-router)
- [6: What is an IP address?](#6-what-is-an-ip-address)
- [7: What is the difference between IPv4 and IPv6?](#7-what-is-the-difference-between-ipv4-and-ipv6)
- [8: What is a MAC address and how is it different from an IP address?](#8-what-is-a-mac-address-and-how-is-it-different-from-an-ip-address)
- [9: What is a port number?](#9-what-is-a-port-number)
- [10: Which well-known ports should you know?](#10-which-well-known-ports-should-you-know)
- [11: What is a socket?](#11-what-is-a-socket)
- [12: What is the difference between TCP and UDP?](#12-what-is-the-difference-between-tcp-and-udp)
- [13: When should you pick UDP over TCP?](#13-when-should-you-pick-udp-over-tcp)
- [14: What happens in the TCP three-way handshake?](#14-what-happens-in-the-tcp-three-way-handshake)
- [15: What is a subnet?](#15-what-is-a-subnet)
- [16: What does CIDR notation mean?](#16-what-does-cidr-notation-mean)
- [17: What is a subnet mask?](#17-what-is-a-subnet-mask)
- [18: Which IPv4 address ranges are private?](#18-which-ipv4-address-ranges-are-private)
- [19: What is localhost, and what is the loopback address?](#19-what-is-localhost-and-what-is-the-loopback-address)
- [20: What is a default gateway?](#20-what-is-a-default-gateway)
- [21: What role does DNS play in a network request?](#21-what-role-does-dns-play-in-a-network-request)
- [22: What is NAT?](#22-what-is-nat)
- [23: What is a routing table?](#23-what-is-a-routing-table)
- [24: What is ARP?](#24-what-is-arp)
- [25: What is MTU?](#25-what-is-mtu)
- [26: What is ICMP, and what is ping built on?](#26-what-is-icmp-and-what-is-ping-built-on)
- [27: What are a packet, a frame and a segment?](#27-what-are-a-packet-a-frame-and-a-segment)
- [28: What is the difference between bandwidth and latency?](#28-what-is-the-difference-between-bandwidth-and-latency)
- [29: What is round-trip time (RTT)?](#29-what-is-round-trip-time-rtt)
- [30: What are jitter and packet loss?](#30-what-are-jitter-and-packet-loss)
- [31: What are unicast, broadcast and multicast?](#31-what-are-unicast-broadcast-and-multicast)
- [32: What is the TTL field in an IP packet?](#32-what-is-the-ttl-field-in-an-ip-packet)
- [33: What is the difference between connection-oriented and connectionless protocols?](#33-what-is-the-difference-between-connection-oriented-and-connectionless-protocols)
- [34: Which transport does HTTP use?](#34-which-transport-does-http-use)
- [35: What is a LAN and what is a WAN?](#35-what-is-a-lan-and-what-is-a-wan)
- [36: What is a VPN?](#36-what-is-a-vpn)
- [37: What is a firewall in networking terms?](#37-what-is-a-firewall-in-networking-terms)
- [38: What is the difference between full-duplex and half-duplex?](#38-what-is-the-difference-between-full-duplex-and-half-duplex)
- [39: What is a checksum for?](#39-what-is-a-checksum-for)
- [40: What does the TCP header contain?](#40-what-does-the-tcp-header-contain)
- [41: What does traceroute do?](#41-what-does-traceroute-do)
- [42: What do dig and nslookup do?](#42-what-do-dig-and-nslookup-do)
- [43: What is DHCP?](#43-what-is-dhcp)
- [44: What is the difference between a public and a private IP address?](#44-what-is-the-difference-between-a-public-and-a-private-ip-address)
- [45: What is the purpose of sequence numbers in TCP?](#45-what-is-the-purpose-of-sequence-numbers-in-tcp)
- [46: What is a socket address, and how is it written?](#46-what-is-a-socket-address-and-how-is-it-written)
- [47: What is the difference between a stream and a message?](#47-what-is-the-difference-between-a-stream-and-a-message)
- [48: What is a half-open connection?](#48-what-is-a-half-open-connection)
- [49: What is the difference between a switch and a bridge?](#49-what-is-the-difference-between-a-switch-and-a-bridge)
- [50: What is a network interface, and how do you list yours?](#50-what-is-a-network-interface-and-how-do-you-list-yours)

### Moderate Questions (51-100)

- [51: How do you see which ports a process is listening on?](#51-how-do-you-see-which-ports-a-process-is-listening-on)
- [52: How do you check whether a remote TCP port is open from code?](#52-how-do-you-check-whether-a-remote-tcp-port-is-open-from-code)
- [53: What can ping tell you, and why can it mislead?](#53-what-can-ping-tell-you-and-why-can-it-mislead)
- [54: How do you count TCP connections by state on a server?](#54-how-do-you-count-tcp-connections-by-state-on-a-server)
- [55: How do you check the timing of an HTTP request with curl?](#55-how-do-you-check-the-timing-of-an-http-request-with-curl)
- [56: How does the TCP handshake use sequence numbers?](#56-how-does-the-tcp-handshake-use-sequence-numbers)
- [57: How does a TCP connection close?](#57-how-does-a-tcp-connection-close)
- [58: What is TIME_WAIT, and why does it exist?](#58-what-is-time_wait-and-why-does-it-exist)
- [59: What is CLOSE_WAIT, and what causes a lot of it?](#59-what-is-close_wait-and-what-causes-a-lot-of-it)
- [60: What is the difference between socket.end() and socket.destroy() in Node.js?](#60-what-is-the-difference-between-socketend-and-socketdestroy-in-nodejs)
- [61: How does TCP flow control work?](#61-how-does-tcp-flow-control-work)
- [62: How does TCP congestion control work?](#62-how-does-tcp-congestion-control-work)
- [63: What are fast retransmit and fast recovery?](#63-what-are-fast-retransmit-and-fast-recovery)
- [64: What is Nagle's algorithm, and when should you turn it off?](#64-what-is-nagles-algorithm-and-when-should-you-turn-it-off)
- [65: What are TCP keepalives, and how are they different from HTTP keep-alive?](#65-what-are-tcp-keepalives-and-how-are-they-different-from-http-keep-alive)
- [66: How do you set timeouts on a Node.js socket?](#66-how-do-you-set-timeouts-on-a-nodejs-socket)
- [67: What is head-of-line blocking in TCP?](#67-what-is-head-of-line-blocking-in-tcp)
- [68: What is NAT traversal, and what do STUN and TURN do?](#68-what-is-nat-traversal-and-what-do-stun-and-turn-do)
- [69: How does port address translation (PAT) work?](#69-how-does-port-address-translation-pat-work)
- [70: How many usable hosts are in a /26 subnet?](#70-how-many-usable-hosts-are-in-a-26-subnet)
- [71: How do you find the network and broadcast address for 10.0.5.77/20?](#71-how-do-you-find-the-network-and-broadcast-address-for-10057720)
- [72: How does a router pick between overlapping routes?](#72-how-does-a-router-pick-between-overlapping-routes)
- [73: How do static routes differ from dynamic routing protocols?](#73-how-do-static-routes-differ-from-dynamic-routing-protocols)
- [74: How do you view and clear the ARP cache?](#74-how-do-you-view-and-clear-the-arp-cache)
- [75: What is a gratuitous ARP, and what is ARP spoofing?](#75-what-is-a-gratuitous-arp-and-what-is-arp-spoofing)
- [76: How does HTTP/2 use TCP differently from HTTP/1.1?](#76-how-does-http2-use-tcp-differently-from-http11)
- [77: What is QUIC, and why was it built on UDP?](#77-what-is-quic-and-why-was-it-built-on-udp)
- [78: What does a QUIC connection ID do that a TCP connection does not?](#78-what-does-a-quic-connection-id-do-that-a-tcp-connection-does-not)
- [79: How does TLS run on top of TCP, and what does that cost?](#79-how-does-tls-run-on-top-of-tcp-and-what-does-that-cost)
- [80: How does the DNS protocol use UDP and TCP?](#80-how-does-the-dns-protocol-use-udp-and-tcp)
- [81: How would you write a UDP echo server and client in Node.js?](#81-how-would-you-write-a-udp-echo-server-and-client-in-nodejs)
- [82: What is the MSS, and how does it relate to MTU?](#82-what-is-the-mss-and-how-does-it-relate-to-mtu)
- [83: What is path MTU discovery?](#83-what-is-path-mtu-discovery)
- [84: How can you test the path MTU from a Linux machine?](#84-how-can-you-test-the-path-mtu-from-a-linux-machine)
- [85: What is the SYN flood attack, and how do you defend against it?](#85-what-is-the-syn-flood-attack-and-how-do-you-defend-against-it)
- [86: What is the listen backlog, and what happens when it fills up?](#86-what-is-the-listen-backlog-and-what-happens-when-it-fills-up)
- [87: What does the error EADDRINUSE mean, and how do you find the process holding the port?](#87-what-does-the-error-eaddrinuse-mean-and-how-do-you-find-the-process-holding-the-port)
- [88: What do ECONNRESET, EPIPE and ECONNREFUSED mean?](#88-what-do-econnreset-epipe-and-econnrefused-mean)
- [89: Why do some TCP apps see slow responses when Nagle and delayed ACK are both on?](#89-why-do-some-tcp-apps-see-slow-responses-when-nagle-and-delayed-ack-are-both-on)
- [90: How does tcpdump help you debug a connection?](#90-how-does-tcpdump-help-you-debug-a-connection)
- [91: What is mtr, and when is it better than traceroute?](#91-what-is-mtr-and-when-is-it-better-than-traceroute)
- [92: What is the difference between a reverse proxy and a forward proxy?](#92-what-is-the-difference-between-a-reverse-proxy-and-a-forward-proxy)
- [93: How does a load balancer choose a backend?](#93-how-does-a-load-balancer-choose-a-backend)
- [94: What is a VLAN, and how does it relate to subnets?](#94-what-is-a-vlan-and-how-does-it-relate-to-subnets)
- [95: How does a DHCP server handle a device that asks for an address on another subnet?](#95-how-does-a-dhcp-server-handle-a-device-that-asks-for-an-address-on-another-subnet)
- [96: How does IPv6 address autoconfiguration work?](#96-how-does-ipv6-address-autoconfiguration-work)
- [97: What is a link-local address, and why do you need it?](#97-what-is-a-link-local-address-and-why-do-you-need-it)
- [98: What is the difference between a connection timeout and a read timeout?](#98-what-is-the-difference-between-a-connection-timeout-and-a-read-timeout)
- [99: What is a retransmission timeout (RTO), and how does TCP compute it?](#99-what-is-a-retransmission-timeout-rto-and-how-does-tcp-compute-it)
- [100: How would you diagnose a website that loads slowly for some users only?](#100-how-would-you-diagnose-a-website-that-loads-slowly-for-some-users-only)

### Advanced Questions (101-150)

- [101: How does a TCP stack decide the initial congestion window, and why did it change?](#101-how-does-a-tcp-stack-decide-the-initial-congestion-window-and-why-did-it-change)
- [102: Explain how CUBIC and BBR differ in how they control the sending rate.](#102-explain-how-cubic-and-bbr-differ-in-how-they-control-the-sending-rate)
- [103: What is bufferbloat, and how do you fix it?](#103-what-is-bufferbloat-and-how-do-you-fix-it)
- [104: How does ECN change congestion control?](#104-how-does-ecn-change-congestion-control)
- [105: How does TCP window scaling work, and why is it needed?](#105-how-does-tcp-window-scaling-work-and-why-is-it-needed)
- [106: How do you compute the maximum throughput of a TCP connection?](#106-how-do-you-compute-the-maximum-throughput-of-a-tcp-connection)
- [107: How does TCP handle sequence number wraparound?](#107-how-does-tcp-handle-sequence-number-wraparound)
- [108: What are SACK and DSACK, and why do they matter?](#108-what-are-sack-and-dsack-and-why-do-they-matter)
- [109: How does the TCP timestamp option help?](#109-how-does-the-tcp-timestamp-option-help)
- [110: What is TCP Fast Open, and what are its risks?](#110-what-is-tcp-fast-open-and-what-are-its-risks)
- [111: How does QUIC prevent head-of-line blocking, and what does it still share with TCP?](#111-how-does-quic-prevent-head-of-line-blocking-and-what-does-it-still-share-with-tcp)
- [112: How does QUIC handle loss detection without the TCP sequence number?](#112-how-does-quic-handle-loss-detection-without-the-tcp-sequence-number)
- [113: What does the QUIC handshake look like, and what is 0-RTT?](#113-what-does-the-quic-handshake-look-like-and-what-is-0-rtt)
- [114: What is the difference between HTTP/2 flow control and TCP flow control?](#114-what-is-the-difference-between-http2-flow-control-and-tcp-flow-control)
- [115: How does HTTP/2 prioritization work, and why was it changed in HTTP/3?](#115-how-does-http2-prioritization-work-and-why-was-it-changed-in-http3)
- [116: How do you tune a Linux server for a lot of short-lived outbound connections?](#116-how-do-you-tune-a-linux-server-for-a-lot-of-short-lived-outbound-connections)
- [117: How does a NAT device handle UDP mappings, and why do UDP apps send keepalives?](#117-how-does-a-nat-device-handle-udp-mappings-and-why-do-udp-apps-send-keepalives)
- [118: What is endpoint-independent mapping, and why does it matter for NAT traversal?](#118-what-is-endpoint-independent-mapping-and-why-does-it-matter-for-nat-traversal)
- [119: How does the kernel choose the source IP for an outgoing connection?](#119-how-does-the-kernel-choose-the-source-ip-for-an-outgoing-connection)
- [120: What is reverse path filtering, and when does it break things?](#120-what-is-reverse-path-filtering-and-when-does-it-break-things)
- [121: How does ECMP routing affect TCP connections?](#121-how-does-ecmp-routing-affect-tcp-connections)
- [122: What is the difference between a stateful and a stateless firewall, and how does this affect NAT?](#122-what-is-the-difference-between-a-stateful-and-a-stateless-firewall-and-how-does-this-affect-nat)
- [123: How does a SYN proxy or a TCP-terminating load balancer change the handshake?](#123-how-does-a-syn-proxy-or-a-tcp-terminating-load-balancer-change-the-handshake)
- [124: How does direct server return (DSR) work?](#124-how-does-direct-server-return-dsr-work)
- [125: What is anycast, and how does TCP work with it?](#125-what-is-anycast-and-how-does-tcp-work-with-it)
- [126: What is GRO, GSO and TSO, and what do they change for network debugging?](#126-what-is-gro-gso-and-tso-and-what-do-they-change-for-network-debugging)
- [127: How does the Linux networking stack handle a packet from the NIC to a socket?](#127-how-does-the-linux-networking-stack-handle-a-packet-from-the-nic-to-a-socket)
- [128: How do you tell whether packet drops happen in the NIC, the kernel buffers or the app?](#128-how-do-you-tell-whether-packet-drops-happen-in-the-nic-the-kernel-buffers-or-the-app)
- [129: How does socket buffer sizing affect throughput?](#129-how-does-socket-buffer-sizing-affect-throughput)
- [130: What is the difference between the TCP stack's "in-order delivery" and the app's read pattern?](#130-what-is-the-difference-between-the-tcp-stacks-in-order-delivery-and-the-apps-read-pattern)
- [131: How do you design a wire protocol on top of TCP so that it survives partial reads?](#131-how-do-you-design-a-wire-protocol-on-top-of-tcp-so-that-it-survives-partial-reads)
- [132: How do you protect a Node.js TCP server from slow clients and resource exhaustion?](#132-how-do-you-protect-a-nodejs-tcp-server-from-slow-clients-and-resource-exhaustion)
- [133: What is the difference between backpressure and buffering in Node.js sockets?](#133-what-is-the-difference-between-backpressure-and-buffering-in-nodejs-sockets)
- [134: How do you speed up a TCP handshake for many clients?](#134-how-do-you-speed-up-a-tcp-handshake-for-many-clients)
- [135: How does the TLS certificate chain add to connection time?](#135-how-does-the-tls-certificate-chain-add-to-connection-time)
- [136: What is the role of MSS and PMTU in a tunneled network like WireGuard or IPsec?](#136-what-is-the-role-of-mss-and-pmtu-in-a-tunneled-network-like-wireguard-or-ipsec)
- [137: How would you design a service to detect network partitions between its nodes?](#137-how-would-you-design-a-service-to-detect-network-partitions-between-its-nodes)
- [138: How does the SO_REUSEPORT option change how many processes share a port?](#138-how-does-the-so_reuseport-option-change-how-many-processes-share-a-port)
- [139: What is the difference between a SOCK_STREAM and a SOCK_DGRAM socket, and what does SOCK_RAW add?](#139-what-is-the-difference-between-a-sock_stream-and-a-sock_dgram-socket-and-what-does-sock_raw-add)
- [140: How does IPv4 fragmentation work, and why do modern networks avoid it?](#140-how-does-ipv4-fragmentation-work-and-why-do-modern-networks-avoid-it)
- [141: How does the TCP small queues feature or pacing change the way data goes out on the wire?](#141-how-does-the-tcp-small-queues-feature-or-pacing-change-the-way-data-goes-out-on-the-wire)
- [142: How do you measure RTT and loss between two hosts without a special tool?](#142-how-do-you-measure-rtt-and-loss-between-two-hosts-without-a-special-tool)
- [143: What are the TCP and UDP checksum offloads, and what can go wrong?](#143-what-are-the-tcp-and-udp-checksum-offloads-and-what-can-go-wrong)
- [144: What is the difference between a reliable datagram and a reliable stream in application design?](#144-what-is-the-difference-between-a-reliable-datagram-and-a-reliable-stream-in-application-design)
- [145: How would you design a DNS-based service discovery setup that handles TTL and caching?](#145-how-would-you-design-a-dns-based-service-discovery-setup-that-handles-ttl-and-caching)
- [146: How do you troubleshoot a network path that works for IPv4 but fails for IPv6?](#146-how-do-you-troubleshoot-a-network-path-that-works-for-ipv4-but-fails-for-ipv6)
- [147: What is Happy Eyeballs (RFC 8305), and why do clients use it?](#147-what-is-happy-eyeballs-rfc-8305-and-why-do-clients-use-it)
- [148: How do you analyze a packet capture when a TCP connection is slow but no packets are lost?](#148-how-do-you-analyze-a-packet-capture-when-a-tcp-connection-is-slow-but-no-packets-are-lost)
- [149: How do you design a network topology for a service that must survive one data center failure?](#149-how-do-you-design-a-network-topology-for-a-service-that-must-survive-one-data-center-failure)
- [150: A service has high latency and random resets after a load balancer upgrade. What do you check?](#150-a-service-has-high-latency-and-random-resets-after-a-load-balancer-upgrade-what-do-you-check)

---

# Easy Questions (1-50)

## 1: What is a computer network?

A computer network is a group of devices that can send data to each other. The devices can be linked by cables, Wi-Fi, or other links. They follow shared rules called protocols so that each side understands the data it gets. The devices can be computers, phones, routers, servers, or printers.

## 2: What are the seven layers of the OSI model?

The OSI model is a reference model with seven layers. From bottom to top they are Physical, Data Link, Network, Transport, Session, Presentation and Application. Each layer provides a service to the layer above it and uses the service of the layer below. Real networks do not follow OSI exactly, but people still use the layer numbers all the time, for example "a layer 7 load balancer" means one that reads HTTP.

## 3: What are the layers of the TCP/IP model, and how do they map to OSI?

TCP/IP has four layers: Link (network access), Internet, Transport and Application. The Link layer covers OSI layers 1 and 2, the Internet layer maps to OSI layer 3, Transport maps to layer 4, and the Application layer covers OSI layers 5, 6 and 7. TCP/IP is the model the internet really uses, while OSI is often used to talk about problems because it has more named layers.

## 4: What is encapsulation?

Encapsulation means each layer adds its own header around the data it gets from the layer above. An application message becomes a TCP segment, the segment becomes an IP packet, and the packet becomes an Ethernet frame. On the receiving side, each layer strips its header and passes the rest upward. This is why a packet capture shows nested headers.

## 5: What is the difference between a hub, a switch and a router?

A hub repeats every bit it gets out of every port, so all devices share one collision domain. A switch learns which MAC address is on which port and forwards frames only to the right port (layer 2). A router forwards packets between different networks by looking up IP addresses in a routing table (layer 3). A home router often combines all three functions in one box.

## 6: What is an IP address?

An IP address is a number that identifies a device on an IP network. An IPv4 address is 32 bits, written as four decimal numbers from 0 to 255, such as 192.168.1.10. Routers use the IP address to decide where to send each packet. A device can get its address set by hand (static) or from a DHCP server.

## 7: What is the difference between IPv4 and IPv6?

IPv4 uses 32-bit addresses, which gives about 4.3 billion addresses, and the free public blocks have run out. IPv6 uses 128-bit addresses written as groups of hex digits, such as 2001:db8::1. IPv6 has a simpler header, routers never fragment packets, and it uses Neighbor Discovery instead of ARP. Most networks run both protocols side by side, which is called dual stack.

## 8: What is a MAC address and how is it different from an IP address?

A MAC address is a 48-bit hardware address that is set on a network interface, for example 3c:22:fb:12:ab:cd. It is used to deliver frames between devices on the same local link. An IP address is a logical address that routers use to forward packets across many networks, and it can change when a device moves. MAC addresses work at layer 2 and IP addresses at layer 3.

## 9: What is a port number?

A port is a 16-bit number from 0 to 65535. It lets the operating system deliver incoming TCP or UDP data to the right process. One IP address can run many services, each on its own port, such as a web server on 443 and SSH on 22. Ports belong to the transport layer, not the IP layer.

## 10: Which well-known ports should you know?

Common ones are 22 for SSH, 25 for SMTP, 53 for DNS, 80 for HTTP, 143 for IMAP, 443 for HTTPS, 3306 for MySQL, 5432 for PostgreSQL and 6379 for Redis. On Unix-like systems, only root can listen on ports 1 to 1023. The client side of a connection uses a temporary port called an ephemeral port, which is often in the 32768 to 60999 range on Linux.

## 11: What is a socket?

A socket is the interface an app uses to send and receive network data. A TCP socket is identified by a local IP and port and, once connected, a remote IP and port. In Node.js, `net` gives you TCP sockets and `dgram` gives you UDP sockets. Here is a small TCP echo server:

```js
const net = require("node:net");

const server = net.createServer((socket) => {
  socket.on("data", (chunk) => {
    socket.write(chunk); // send the same bytes back
  });
  socket.on("error", (err) => console.error("socket error:", err.message));
});

server.listen(3000, "127.0.0.1", () => {
  console.log("listening on 127.0.0.1:3000");
});
```

## 12: What is the difference between TCP and UDP?

TCP is connection-oriented and reliable. It sets up a connection, numbers the bytes, retransmits lost data and delivers data in order. UDP is connectionless. It sends independent datagrams with no delivery guarantee, no ordering and no retransmission. The UDP header is 8 bytes, while the TCP header is at least 20 bytes.

## 13: When should you pick UDP over TCP?

Pick UDP when a late packet is worse than a lost one, such as in live video calls, online games or sensor readings. It is also used for DNS queries and for VPN tunnels. UDP skips the handshake, so a short request and reply can finish in one round trip. If you need some reliability on top of UDP, you can build it yourself or use QUIC.

## 14: What happens in the TCP three-way handshake?

The client sends a SYN packet with its starting sequence number. The server replies with a SYN-ACK, which carries its own sequence number and acknowledges the client's. The client sends an ACK, and then the connection is open and data can flow. The handshake takes one full round trip before the client can send its first request bytes.

## 15: What is a subnet?

A subnet is a smaller piece of an IP network. Hosts in the same subnet can reach each other directly on the local link, and traffic to any other subnet goes through a router. Splitting a network into subnets cuts down broadcast traffic and makes it easier to write firewall rules.

## 16: What does CIDR notation mean?

CIDR (Classless Inter-Domain Routing) writes an address followed by a slash and a prefix length. In 192.168.1.0/24, the first 24 bits are the network part and the last 8 bits are for hosts. A /24 has 256 addresses, and a /16 has 65,536. CIDR replaced the old class A, B and C rules, so you can pick any prefix length you need.

## 17: What is a subnet mask?

A subnet mask is the same information as the prefix length, written in dotted form. A /24 prefix is the mask 255.255.255.0. To find the network address, do a bitwise AND of the IP address and the mask. For example, 192.168.1.77 AND 255.255.255.0 gives 192.168.1.0.

## 18: Which IPv4 address ranges are private?

RFC 1918 defines three private ranges: 10.0.0.0/8, 172.16.0.0/12 (172.16.0.0 to 172.31.255.255) and 192.168.0.0/16. Private addresses work inside a network but are not routed on the public internet. Other special ranges include 100.64.0.0/10, which is used for carrier-grade NAT, and 169.254.0.0/16, which is used for link-local addresses when DHCP fails.

## 19: What is localhost, and what is the loopback address?

The loopback address is 127.0.0.1 in IPv4 and ::1 in IPv6. Traffic sent to it never leaves the machine. The name localhost normally resolves to one of these addresses. A server bound to 127.0.0.1 can only be reached from the same machine, which is often what you want for a local database.

## 20: What is a default gateway?

The default gateway is the router a host sends traffic to when the destination is outside its own subnet. The host has a route for its local subnet and a default route (0.0.0.0/0) that points at the gateway. On Linux you can see it with `ip route`, and on macOS with `netstat -rn`.

## 21: What role does DNS play in a network request?

DNS turns a name like example.com into IP addresses. Before a client opens a TCP connection, the OS resolver asks a DNS server for the A record (IPv4) or AAAA record (IPv6). The answer is cached for the TTL the server sends back. In Node.js, `dns.lookup` uses the OS resolver, while `dns.resolve4` sends the query to DNS directly.

## 22: What is NAT?

NAT (Network Address Translation) rewrites the IP addresses, and often the ports, in packets as they pass through a router. Home routers use it so many devices with private addresses can share one public IP. The router keeps a translation table so replies go back to the right internal host. NAT is not a firewall by itself, but in most home setups it blocks unsolicited inbound connections.

## 23: What is a routing table?

A routing table is a list of destination prefixes, each with a next hop and an interface. When a packet arrives, the router picks the matching route with the longest prefix. If no specific route matches, it uses the default route. On Linux, run `ip route show` to see the table.

## 24: What is ARP?

ARP (Address Resolution Protocol) maps an IPv4 address to a MAC address on the local network. A host that wants to reach 192.168.1.20 broadcasts the question "who has 192.168.1.20?" and the owner of that address replies with its MAC address. The answer is stored in the ARP cache for a while. IPv6 does the same job with Neighbor Discovery.

## 25: What is MTU?

MTU (Maximum Transmission Unit) is the largest packet, in bytes, that a link can carry without splitting it up. The usual Ethernet MTU is 1500 bytes. If a packet is bigger than the MTU of a link on its path, it is either fragmented or dropped, depending on the DF flag. VPNs and tunnels add headers, so their effective MTU is lower than 1500, and that can cause problems that are hard to find.

## 26: What is ICMP, and what is ping built on?

ICMP (Internet Control Message Protocol) carries control and error messages for IP, such as "destination unreachable" and "time exceeded". Ping sends ICMP Echo Request messages and waits for Echo Reply messages. A ping reply tells you the host is up and reachable, and the round-trip time gives you a rough latency. Many firewalls block ICMP, so a missing reply does not always mean the host is down.

## 27: What are a packet, a frame and a segment?

They are names for the data unit at each layer. A segment is the unit at the transport layer (TCP or UDP), a packet is the unit at the network layer (IP), and a frame is the unit at the link layer (for example Ethernet). Each one wraps the one above it with its own header. People often say "packet" for all of them, but in an interview it helps to be exact.

## 28: What is the difference between bandwidth and latency?

Bandwidth is how much data can move through a link in a given time, such as 100 Mbps. Latency is how long one piece of data takes to get from one end to the other, measured in milliseconds. A link can have high bandwidth and still be slow for small requests if its latency is high. A satellite link is an example of high latency with decent bandwidth.

## 29: What is round-trip time (RTT)?

RTT is the time for a message to go from a sender to a receiver and for the reply to come back. It includes propagation, queuing and processing delay. Many protocols need one or more RTTs before any data arrives. TCP's handshake costs one RTT, and TCP with TLS 1.2 costs about three.

## 30: What are jitter and packet loss?

Jitter is the variation in delay between packets that arrive one after another. Packet loss is the share of packets that never arrive. Video calls and voice traffic suffer most from jitter, because the playback has to wait or skip. TCP handles loss by resending data, but UDP apps must deal with loss on their own.

## 31: What are unicast, broadcast and multicast?

Unicast sends a packet to one specific address. Broadcast sends a packet to every host on a subnet, and in IPv4 it uses the address 255.255.255.255 or the subnet broadcast address. Multicast sends a packet to a group of hosts that have joined the group, and in IPv4 the group addresses are 224.0.0.0 to 239.255.255.255. IPv6 has no broadcast and uses multicast instead.

## 32: What is the TTL field in an IP packet?

TTL (Time to Live) is a counter in the IP header that each router lowers by one when it forwards the packet. When the TTL hits zero, the router drops the packet and sends an ICMP "time exceeded" message back to the sender. This stops packets from looping forever. The `traceroute` tool uses this behavior.

## 33: What is the difference between connection-oriented and connectionless protocols?

A connection-oriented protocol sets up state at both ends before data flows. TCP is an example, and it keeps track of sequence numbers and retransmissions. A connectionless protocol sends each message on its own, with no setup and no shared state. UDP and IP are connectionless. The trade-off is reliability and overhead versus speed and simplicity.

## 34: Which transport does HTTP use?

HTTP/1.1 and HTTP/2 run on TCP, with TLS on top for HTTPS. HTTP/3 runs on QUIC, which is built on UDP. The application still sees the same request and response model, but the transport underneath is different. HTTP/2 was designed to share one TCP connection between many requests, and HTTP/3 fixes the blocking that happens when one TCP packet is lost.

## 35: What is a LAN and what is a WAN?

A LAN (Local Area Network) connects devices in one building or home, usually over Ethernet or Wi-Fi. A WAN (Wide Area Network) connects sites that are far apart, such as offices in two cities. The internet is the largest WAN. A MAN (Metropolitan Area Network) sits between the two and covers a city or campus.

## 36: What is a VPN?

A VPN (Virtual Private Network) creates an encrypted tunnel between two points, so traffic crosses a public network in a private form. The tunnel carries IP packets inside other packets, which adds header overhead and lowers the MTU. Common VPN protocols are WireGuard, IPsec and OpenVPN. A VPN hides traffic from the network in between but does not make the endpoint itself safe.

## 37: What is a firewall in networking terms?

A firewall decides which packets may pass, based on rules that match fields such as source and destination IP, port and protocol. Many firewalls keep track of connections and allow replies to traffic that was started from inside. Typical rules block all inbound ports and allow only 443 for a web server. Firewalls can work at layer 3 and 4, or inspect data at higher layers.

## 38: What is the difference between full-duplex and half-duplex?

A half-duplex link can send in one direction at a time, like a walkie-talkie. A full-duplex link can send and receive at the same time, which is how modern Ethernet and Wi-Fi links work. Old Ethernet over shared hubs used half-duplex with collision detection. Today, switches usually run full duplex, so collisions are rare.

## 39: What is a checksum for?

A checksum is a small value computed from the data so the receiver can detect corruption. IPv4 has a header checksum, and TCP and UDP have a checksum that covers the header and data. If the checksum does not match, the receiver drops the packet. A checksum finds errors but does not fix them, and it does not protect against someone changing the data on purpose.

## 40: What does the TCP header contain?

The main fields are the source port, the destination port, the sequence number, the acknowledgment number, the data offset, flags (SYN, ACK, FIN, RST, PSH, URG), the window size, the checksum and an urgent pointer. Options like the MSS, window scaling and SACK come after the fixed fields. The fixed part is 20 bytes. Sequence and acknowledgment numbers are what make reliable delivery and ordering possible.

## 41: What does traceroute do?

Traceroute shows the path that packets take to a host, listing each router (hop) on the way. It works by sending packets with TTL 1, then 2, then 3, and so on. Each router that drops a packet with an expired TTL sends back an ICMP message, which reveals its address. On Linux, use `traceroute host`, or `tracepath` for MTU hints. On macOS, `traceroute` works the same way.

## 42: What do dig and nslookup do?

Both tools ask DNS servers questions directly, so you can check records without going through an app. `dig example.com A` asks for the IPv4 address, and `dig +short example.com AAAA` prints only the IPv6 records. `dig` shows the TTL and the server that answered, which is useful when you debug stale DNS. `nslookup` works too, but `dig` gives more detail.

## 43: What is DHCP?

DHCP (Dynamic Host Configuration Protocol) gives a device its IP address and other settings automatically. A new device broadcasts a DISCOVER message, the DHCP server sends an OFFER, the device sends a REQUEST and the server sends an ACK. The settings include the IP address, subnet mask, default gateway, DNS servers and lease time. When the lease ends, the device asks to renew it.

## 44: What is the difference between a public and a private IP address?

A public IP address is routable on the internet and is assigned by an ISP or a regional registry. A private IP address comes from the RFC 1918 ranges and is only routable inside a local network. Devices with private addresses reach the internet through NAT. Your home router usually has a public address on its WAN side and private addresses on its LAN side.

## 45: What is the purpose of sequence numbers in TCP?

Sequence numbers let the receiver put data back in order, detect duplicates and know which bytes are missing. TCP numbers each byte, not each segment. The acknowledgment number tells the sender the next byte the receiver expects. Starting sequence numbers are chosen at random, which makes it harder for an attacker to guess them.

## 46: What is a socket address, and how is it written?

A socket address is the pair of an IP address and a port. In IPv4 it is written as 192.168.1.10:8080. For IPv6, the address goes in square brackets, such as [2001:db8::10]:8080. A TCP connection is identified by four values: the local address and port and the remote address and port.

## 47: What is the difference between a stream and a message?

TCP gives you a byte stream. It has no message boundaries, so the reader might get half a message in one read and two messages in another. UDP gives you messages (datagrams), and each read returns one whole datagram. If you use TCP, your protocol needs its own framing, such as a length prefix or a newline delimiter.

## 48: What is a half-open connection?

A half-open connection is one where one side still thinks the connection exists, but the other side has crashed, rebooted or lost its state. Sending data on it usually causes a reset or a timeout. TCP keepalive or application-level heartbeats can detect these connections. The term is also used for a connection where only one side has closed.

## 49: What is the difference between a switch and a bridge?

A bridge connects two network segments and forwards frames based on MAC addresses, which is the same idea as a switch with fewer ports. A modern switch is basically a bridge with many ports, and it usually does the forwarding in hardware. Bridges and switches both work at layer 2, so they do not change IP addresses.

## 50: What is a network interface, and how do you list yours?

A network interface is a software or hardware point where a host connects to a network, such as eth0, en0 or wlan0. Each interface can have one or more IP addresses and a MAC address. On Linux, run `ip addr` to see them. On macOS, run `ifconfig` or `ipconfig getifaddr en0` to read the IP of Wi-Fi interface en0.

# Moderate Questions (51-100)

## 51: How do you see which ports a process is listening on?

On Linux, run `ss -tlnp` to list listening TCP sockets with their process names. Add `-u` to see UDP sockets. On macOS and Linux, `lsof -iTCP -sTCP:LISTEN -n -P` works too. `netstat -an` also shows listening sockets, but `ss` is the newer tool on Linux and is faster on busy hosts.

## 52: How do you check whether a remote TCP port is open from code?

Open a TCP connection and see whether it succeeds within a time limit. A quick check from the shell is `nc -vz example.com 443`. In Node.js, you can use `net.connect` with a timeout:

```js
const net = require("node:net");

function checkPort(host, port, timeoutMs = 3000) {
  return new Promise((resolve) => {
    const socket = net.connect({ host, port });
    socket.setTimeout(timeoutMs);
    socket.once("connect", () => {
      socket.destroy();
      resolve(true);
    });
    socket.once("timeout", () => {
      socket.destroy();
      resolve(false);
    });
    socket.once("error", () => {
      socket.destroy();
      resolve(false);
    });
  });
}

checkPort("example.com", 443).then((open) => {
  console.log(open ? "open" : "closed or filtered");
});
```

A failed check can mean closed, filtered by a firewall, or a wrong address, so the result does not tell you which one.

## 53: What can ping tell you, and why can it mislead?

Ping tells you that a host answered an ICMP echo request, and it gives you the round-trip time and packet loss. It does not tell you that a port is open or that your app works. Many servers and cloud firewalls drop ICMP, so ping can fail even when TCP works fine. Use ping for a quick check of reachability and latency, and use a TCP or HTTP check for the service itself.

## 54: How do you count TCP connections by state on a server?

Run `ss -tan` to list all TCP sockets with their state, then group them. A common shell command is `ss -tan | awk 'NR>1 {print $1}' | sort | uniq -c | sort -rn`. The output shows counts for states such as ESTAB, TIME-WAIT and CLOSE-WAIT. A large number of one state is a sign of a problem, and the state tells you where to look.

## 55: How do you check the timing of an HTTP request with curl?

Use `-w` with a format string to print each phase. For example:

```sh
curl -o /dev/null -s -w 'dns: %{time_namelookup}s\nconnect: %{time_connect}s\ntls: %{time_appconnect}s\nfirst byte: %{time_starttransfer}s\ntotal: %{time_total}s\n' https://example.com
```

The values are cumulative from the start of the request. The gap between `connect` and `tls` is the TLS handshake, and the gap between `tls` and `first byte` is server think time plus one round trip.

## 56: How does the TCP handshake use sequence numbers?

The client picks an initial sequence number (ISN), say x, and sends SYN with seq = x. The server picks its own ISN, say y, and replies with SYN-ACK, seq = y and ack = x + 1. The client sends ACK with seq = x + 1 and ack = y + 1. Each SYN takes up one sequence number even though it carries no data, which is why the acknowledgment is always the other side's number plus one.

## 57: How does a TCP connection close?

Each side closes its own half of the connection with a FIN. A normal close takes four segments: the first side sends FIN, the other side ACKs it, then it sends its own FIN, and the first side ACKs that. The other side can still send data after it gets the first FIN, which is called a half-close. A connection can also end abruptly with an RST, which skips the normal close.

## 58: What is TIME_WAIT, and why does it exist?

TIME_WAIT is the state of the side that sent the first FIN after the final ACK has been sent. It stays for twice the maximum segment lifetime (2MSL), which is 60 seconds on Linux. It exists so that late packets from the old connection cannot be mistaken for a new connection with the same ports, and so that a lost final ACK can be sent again. Busy clients can run out of ports because of many sockets in TIME_WAIT.

## 59: What is CLOSE_WAIT, and what causes a lot of it?

CLOSE_WAIT means the remote side sent a FIN and the local app has not yet closed its socket. The kernel waits for the app to call close. A large number of CLOSE_WAIT sockets almost always means the application is leaking sockets, for example by not closing responses or by ignoring the end event. Fixing the code is the answer, not tuning the kernel.

## 60: What is the difference between socket.end() and socket.destroy() in Node.js?

`socket.end()` sends a FIN and closes the writing side, but the socket can still read data from the other side until that side ends too. `socket.destroy()` closes the socket right away and drops any data still in flight, without the normal FIN exchange. Use `end()` for a clean close after your last write. Use `destroy()` when the connection is broken or you have a timeout to enforce.

## 61: How does TCP flow control work?

The receiver advertises a receive window in every ACK. It tells the sender how many more bytes it can buffer. The sender must not have more unacknowledged bytes in flight than that window. When the app reads slowly, the window shrinks, and when it reaches zero the sender stops and waits. The sender probes with small packets until the window opens again.

## 62: How does TCP congestion control work?

Congestion control limits how fast a sender transmits, based on signs that the network is overloaded, such as lost packets. The sender keeps a congestion window (cwnd). In slow start, cwnd grows by about one segment per ACK, which roughly doubles it every round trip. When cwnd passes the slow start threshold, the sender enters congestion avoidance and grows cwnd by about one segment per round trip. A timeout or loss shrinks cwnd.

## 63: What are fast retransmit and fast recovery?

When the receiver gets a packet out of order, it sends a duplicate ACK for the last in-order byte. After three duplicate ACKs, the sender assumes the next segment was lost and resends it right away, without waiting for the retransmission timer. This is fast retransmit. Fast recovery then halves cwnd instead of dropping it all the way back to one segment, so throughput recovers faster.

## 64: What is Nagle's algorithm, and when should you turn it off?

Nagle's algorithm holds back small writes while earlier data is still unacknowledged, so the sender can combine them into one bigger packet. It cuts the number of tiny packets. It hurts latency for protocols that send many small messages and wait for replies, such as interactive games or some RPC protocols. In Node.js, call `socket.setNoDelay(true)` to turn it off for that socket.

## 65: What are TCP keepalives, and how are they different from HTTP keep-alive?

TCP keepalive is a probe that the OS sends on an idle TCP connection to check that the peer is still there. It finds dead peers, but it does not keep a connection open through a proxy by itself. HTTP keep-alive is the HTTP feature that reuses one TCP connection for many requests. In Node.js, `socket.setKeepAlive(true, 30000)` starts probes after 30 seconds of idle time.

## 66: How do you set timeouts on a Node.js socket?

Call `socket.setTimeout(ms)` to set an idle timeout. The socket emits a `timeout` event when no data moves for that long, and it does not close by itself, so you must decide what to do. Here is a simple pattern:

```js
const net = require("node:net");

const socket = net.connect({ host: "example.com", port: 80 });
socket.setTimeout(5000);

socket.on("timeout", () => {
  console.error("idle for 5 seconds, closing");
  socket.destroy();
});
socket.on("error", (err) => console.error(err.code));
```

Idle timeouts are different from a timeout on the whole request. For a whole request, use a timer in your code and destroy the socket when it fires.

## 67: What is head-of-line blocking in TCP?

TCP delivers bytes in order to the app. If one packet is lost, every later byte waits in the receive buffer until the lost packet is resent, even if those later bytes belong to other streams. With HTTP/2 over one TCP connection, one lost packet can stall every stream on that connection. QUIC solves this because each stream has its own ordering, so loss on one stream does not block the others.

## 68: What is NAT traversal, and what do STUN and TURN do?

NAT traversal is the set of methods that let two hosts behind NAT connect directly, which is needed for peer-to-peer calls and games. STUN is a simple server that tells a client its public address and port as seen from outside the NAT. Both peers can then try to connect to each other's public mappings (hole punching). TURN is a relay server that carries the traffic when a direct path fails, so it works in the worst cases but costs bandwidth.

## 69: How does port address translation (PAT) work?

PAT is the most common form of NAT. Many internal hosts share one public IP, and the router gives each outgoing connection a unique public port. The translation table maps the public port back to the internal host and port. When a reply comes in on that public port, the router rewrites the destination to the right internal address. Without a table entry, unsolicited inbound packets are dropped.

## 70: How many usable hosts are in a /26 subnet?

A /26 has 32 - 26 = 6 host bits, so it has 2^6 = 64 addresses. Two of them are reserved: the network address (the first) and the broadcast address (the last). That leaves 62 usable host addresses. The same rule works for any prefix: usable hosts = 2^(32 - prefix) - 2, except /31 (used for point-to-point links) and /32 (one host).

## 71: How do you find the network and broadcast address for 10.0.5.77/20?

A /20 has 20 network bits. The first two octets use 16 of them, so 4 network bits are left in the third octet. The third octet's host bits are therefore 4, and its blocks are 2^4 = 16 wide. The third octet 5 falls in the block that starts at 0, because 5 is less than 16. So the network address is 10.0.0.0 and the broadcast address is 10.0.15.255. The valid host range is 10.0.0.1 to 10.0.15.254, and 10.0.5.77 is inside it. You can check this in Node.js with `net.BlockList`, though doing the math by hand is more useful in an interview.

## 72: How does a router pick between overlapping routes?

The router uses longest prefix match. If the routing table has 10.0.0.0/8, 10.1.0.0/16 and 10.1.2.0/24, a packet to 10.1.2.9 matches all three, and the router uses 10.1.2.0/24 because it has the longest prefix. If nothing else matches, the default route 0.0.0.0/0 is used. This rule lets you add a more specific route to override a broader one without deleting it.

## 73: How do static routes differ from dynamic routing protocols?

Static routes are set by hand and do not change unless someone changes them. They are simple and predictable, and they fit small networks and default routes. Dynamic routing protocols such as OSPF (inside an organization) and BGP (between autonomous systems on the internet) let routers exchange route information and adapt when links fail. BGP is slower to converge but scales to the whole internet, while OSPF converges quickly inside one network.

## 74: How do you view and clear the ARP cache?

On Linux, `ip neigh show` lists the neighbor table, and `ip neigh flush all` clears it. On macOS, `arp -a` lists the entries, and `sudo arp -d 192.168.1.20` deletes one. Clearing the cache forces the host to send a new ARP request. This is useful when a device changed its MAC address, such as after a network card swap, and the host still sends traffic to the old one.

## 75: What is a gratuitous ARP, and what is ARP spoofing?

A gratuitous ARP is an unsolicited ARP reply that a host sends to announce its own IP-to-MAC mapping. Devices use it after they boot, and failover systems use it to tell the network that a virtual IP moved to a new machine. ARP spoofing abuses the same behavior: an attacker sends fake ARP replies so that traffic meant for a gateway goes to the attacker's machine. Dynamic ARP Inspection on switches is the usual defense.

## 76: How does HTTP/2 use TCP differently from HTTP/1.1?

HTTP/1.1 usually opens several TCP connections per host and sends one request at a time on each connection. HTTP/2 sends many requests at once over one TCP connection, split into frames that belong to numbered streams. This is called multiplexing. It saves handshakes and makes better use of the congestion window, but a single lost TCP packet still stalls all the streams on that connection.

## 77: What is QUIC, and why was it built on UDP?

QUIC is a transport protocol standardized in RFC 9000. It gives reliable, ordered, encrypted streams, and it combines the transport and TLS 1.3 handshakes so a new connection needs one round trip, or zero for resumed connections. It runs on UDP because the internet's middleboxes already pass UDP, and building a new transport on top of IP directly is hard to deploy. QUIC is also implemented in user space, so it can change faster than the OS TCP stack.

## 78: What does a QUIC connection ID do that a TCP connection does not?

A TCP connection is identified by the four-tuple of IPs and ports. When a phone switches from Wi-Fi to mobile data, its IP changes and the TCP connection breaks. QUIC uses connection IDs, which are chosen by the endpoints and do not depend on the IP. The client can move to a new address and keep the same connection, after a path validation check. This is called connection migration.

## 79: How does TLS run on top of TCP, and what does that cost?

TLS runs as a layer above the TCP socket and does its own handshake after the TCP handshake. With TLS 1.3, a new HTTPS connection costs one round trip for TLS on top of the TCP round trip, so the first byte of data takes about two round trips. With TLS 1.2 it was two round trips for TLS. Session resumption and 0-RTT can cut this down, but 0-RTT data can be replayed, so only idempotent requests should use it.

## 80: How does the DNS protocol use UDP and TCP?

DNS sends most queries over UDP port 53 because they are small and need no connection. If a reply does not fit in a UDP message, the server sets the TC (truncated) bit, and the client retries over TCP port 53. Zone transfers (AXFR and IXFR) and very large responses use TCP. DNS over TLS (port 853) and DNS over HTTPS (port 443) carry the same queries inside an encrypted channel.

## 81: How would you write a UDP echo server and client in Node.js?

The `dgram` module gives you UDP sockets. Each incoming message comes with the sender's address and port in `rinfo`, and there is no connection to accept. Here is a server:

```js
const dgram = require("node:dgram");

const server = dgram.createSocket("udp4");

server.on("message", (msg, rinfo) => {
  console.log(`got ${msg} from ${rinfo.address}:${rinfo.port}`);
  server.send(msg, rinfo.port, rinfo.address);
});

server.on("error", (err) => {
  console.error(err);
  server.close();
});

server.bind(41234, "127.0.0.1");
```

And a client that sends one datagram and then closes:

```js
const dgram = require("node:dgram");

const client = dgram.createSocket("udp4");
client.send("hello", 41234, "127.0.0.1", (err) => {
  if (err) console.error(err);
  client.close();
});
```

Remember that UDP can drop, reorder or duplicate datagrams, so a real client needs its own timeout and retry logic.

## 82: What is the MSS, and how does it relate to MTU?

MSS (Maximum Segment Size) is the largest amount of TCP payload that fits in one segment. Each side announces it in a SYN option. For Ethernet with a 1500-byte MTU, the usual MSS is 1460, because 20 bytes go to the IP header and 20 bytes to the TCP header. Over a VPN or a tunnel, the MSS is lower. MSS clamping on a router edits this option in SYN packets so that TCP fits the smaller path MTU.

## 83: What is path MTU discovery?

Path MTU discovery (PMTUD) finds the largest packet that can cross the whole path without fragmentation. The sender sets the DF (Don't Fragment) bit on IPv4 packets. If a router along the way has a smaller MTU, it drops the packet and sends an ICMP "fragmentation needed" message that includes its MTU. The sender then lowers its packet size. The method breaks when a firewall drops all ICMP, which causes a "PMTU black hole": small requests work, but large ones hang.

## 84: How can you test the path MTU from a Linux machine?

Send a ping with the DF bit set and a payload size chosen so the full packet is 1500 bytes. The IPv4 and ICMP headers add 28 bytes, so the payload is 1472 bytes:

```sh
ping -c 3 -M do -s 1472 example.com
```

If you get "message too long" or no reply, lower `-s` until it works. The `tracepath` tool does a similar search automatically. On macOS, use `ping -D -s 1472 example.com` for the same test.

## 85: What is the SYN flood attack, and how do you defend against it?

A SYN flood sends many SYN packets with fake source addresses. The server allocates state for each half-open connection and runs out of backlog space, so real clients cannot connect. Defenses include SYN cookies, which encode the connection state in the SYN-ACK sequence number so no memory is used until the ACK arrives. On Linux, `net.ipv4.tcp_syncookies` turns this on. Rate limiting at the edge and a larger backlog also help.

## 86: What is the listen backlog, and what happens when it fills up?

The backlog is the number of connections the kernel holds in the accept queue after the handshake completes and before the app calls `accept`. In Node.js, `server.listen({ port: 3000, backlog: 511 })` sets it. When the queue is full, Linux drops the final ACK or the SYN, so clients see retransmissions and slow connects, not an immediate error. Slow connects with no error often mean the app is too slow to accept.

## 87: What does the error EADDRINUSE mean, and how do you find the process holding the port?

EADDRINUSE means another socket is already bound to the same address and port. In Node.js the `listen` call emits an `error` event with that code. Find the owner with `lsof -nP -iTCP:3000 -sTCP:LISTEN` on Linux or macOS, or `ss -tlnp 'sport = :3000'` on Linux. Also check that you are not binding to 0.0.0.0 when another process has the specific address, since that also conflicts.

## 88: What do ECONNRESET, EPIPE and ECONNREFUSED mean?

ECONNREFUSED means the TCP SYN reached a host, which replied with a RST because nothing listens on that port. ECONNRESET means the peer sent a RST after the connection was open, often because the peer closed with unread data, crashed or a middlebox dropped the state. EPIPE means the app wrote to a socket whose read side is already closed. In Node.js, handle these with an `error` listener on the socket, or they can crash the process.

## 89: Why do some TCP apps see slow responses when Nagle and delayed ACK are both on?

Delayed ACK makes the receiver wait up to 40 ms (on Linux) before it sends an ACK, hoping to piggyback it on a reply. Nagle makes the sender wait for an ACK before it sends a small segment. When both are active, a sender with two small writes can wait for the receiver's delayed ACK, and both sides sit idle for tens of milliseconds. The fix is to write the whole message in one call, or to set `setNoDelay(true)` on the socket.

## 90: How does tcpdump help you debug a connection?

tcpdump captures packets on an interface so you can see the handshake, retransmissions and resets. A useful filter is:

```sh
sudo tcpdump -i any -nn 'host 203.0.113.5 and tcp port 443'
```

The `-nn` flag stops DNS and port name lookups, which keeps the output fast and clear. Look for repeated SYNs (the server is not answering), RSTs (a port is closed or a middlebox reset the connection) and long gaps between packets. Add `-w capture.pcap` to save the capture and open it in Wireshark.

## 91: What is mtr, and when is it better than traceroute?

mtr combines ping and traceroute into one view that keeps sending probes and shows loss and latency for every hop over time. A single traceroute can be misleading, because routers often deprioritize ICMP replies. With mtr, you see whether loss continues on a hop past the point where it starts, which is what matters. Run `mtr --report --report-cycles 100 example.com` for a summary you can paste into a ticket.

## 92: What is the difference between a reverse proxy and a forward proxy?

A forward proxy sits in front of clients and makes outgoing requests on their behalf, which is used for filtering, caching or hiding client addresses. A reverse proxy sits in front of servers, accepts client connections and forwards them to backend servers, which is used for TLS termination, load balancing and caching. Nginx and HAProxy are common reverse proxies. Both change the source address that the server sees, which is why the X-Forwarded-For header exists.

## 93: How does a load balancer choose a backend?

Common algorithms are round robin, least connections and hashing on a key such as the client IP or a session cookie. A layer 4 load balancer picks the backend from the IP and TCP fields only and forwards the connection. A layer 7 load balancer reads the HTTP request, so it can route by path or host name, but it has to terminate the TCP and TLS connection first. Health checks remove backends that stop answering.

## 94: What is a VLAN, and how does it relate to subnets?

A VLAN (Virtual LAN) splits one physical switch into several separate layer 2 networks. Frames tagged with a VLAN ID (802.1Q tagging) only reach ports in the same VLAN. A common design puts one subnet on each VLAN, so a router or layer 3 switch routes between them. This keeps broadcast traffic inside each VLAN and lets you apply different firewall rules to each one.

## 95: How does a DHCP server handle a device that asks for an address on another subnet?

DHCP discovery uses broadcast, which does not cross routers. A DHCP relay agent on the router takes the broadcast, adds the gateway address (giaddr) to the message, and forwards it as unicast to the DHCP server. The server then picks a pool for that subnet based on giaddr. Without a relay, each subnet needs its own DHCP server.

## 96: How does IPv6 address autoconfiguration work?

With SLAAC (Stateless Address Autoconfiguration), a host gets a prefix from Router Advertisement messages sent by the router. It builds its interface identifier from its MAC address (EUI-64) or from a random value (privacy addresses). Then it checks the address is unique with Duplicate Address Detection. DHCPv6 can add other settings, such as DNS servers, on top of SLAAC.

## 97: What is a link-local address, and why do you need it?

A link-local address is valid only on one network link. IPv6 link-local addresses are in fe80::/10, and every IPv6 interface gets one automatically. Routers use them as next hops in routing tables and send Router Advertisements from them. IPv4 link-local addresses (169.254.0.0/16) are used when DHCP fails, so a host can still talk to others on the same link.

## 98: What is the difference between a connection timeout and a read timeout?

A connection timeout is the time you allow for the TCP handshake (and TLS, if used) to finish. A read timeout is the time you allow between bytes or for a whole response after the connection is open. A slow server can pass a connect timeout and still fail a read timeout. In Node.js, you set these separately: use `socket.setTimeout` for idle time, and your own timer for the total request time.

## 99: What is a retransmission timeout (RTO), and how does TCP compute it?

RTO is how long TCP waits for an ACK before it resends a segment. TCP measures the round trip time for each segment and keeps a smoothed RTT (SRTT) and an RTT variance (RTTVAR). The RTO is SRTT plus a multiple of RTTVAR, with a minimum (1 second in RFC 6298, and about 200 ms on Linux). Karn's algorithm skips RTT samples from retransmitted segments, so it does not mix up which send got the ACK.

## 100: How would you diagnose a website that loads slowly for some users only?

Start by splitting the problem. Check DNS first with `dig` from the affected network, because a bad resolver or a wrong cached record can send users to a far server. Then use `curl -w` timing to see whether the time goes to connect, TLS or the first byte. Run `mtr` from the affected network to look for loss at a particular hop. Finally, check packet loss with `tcpdump` for retransmissions, and check the MTU if large responses hang but small ones work.

# Advanced Questions (101-150)

## 101: How does a TCP stack decide the initial congestion window, and why did it change?

RFC 3390 set the initial window to between 2 and 4 segments, and later RFC 6928 raised it to 10 segments (IW10). A bigger start lets short responses finish in fewer round trips. The change was tested with many flows at once, because a large initial window can cause loss at a bottleneck with a small buffer. Linux lets you set it per route with `ip route change ... initcwnd 10`.

## 102: Explain how CUBIC and BBR differ in how they control the sending rate.

CUBIC is loss-based. It grows the window along a cubic curve after each loss event, and loss is its signal to slow down. It fills the buffers in routers, which adds queueing delay (bufferbloat). BBR is model-based. It measures the bottleneck bandwidth and the minimum RTT, then paces packets near that rate. It does not need loss to find the limit, so it keeps queues short, but on some links it competes unfairly with CUBIC flows.

## 103: What is bufferbloat, and how do you fix it?

Bufferbloat is too much queueing in network buffers. Large buffers hide congestion from loss-based TCP, so packets wait for seconds instead of being dropped. Latency rises under load, and interactive traffic suffers. The fix is active queue management (AQM) such as CoDel or FQ-CoDel, which drops or marks packets early when the queue delay grows, plus a congestion control that does not fill buffers.

## 104: How does ECN change congestion control?

ECN (Explicit Congestion Notification) lets routers mark packets with the CE code point in the IP header instead of dropping them. The receiver echoes the mark back in TCP (ECE flag), and the sender reduces its window as if it had seen a loss. This avoids retransmission delay. ECN needs both ends and the path to support it, and some old middleboxes drop packets with ECN bits set.

## 105: How does TCP window scaling work, and why is it needed?

The TCP window field is 16 bits, so the largest window without scaling is 65,535 bytes. On a long fat network (high bandwidth and high RTT), that caps throughput, because the sender can only have 64 KB in flight per round trip. Window scaling, from RFC 7323, adds a shift count in a SYN option. The window field is then multiplied by 2^shift. The option is negotiated only in the SYN, so both ends must send it.

## 106: How do you compute the maximum throughput of a TCP connection?

Throughput is limited by window divided by RTT. With a 64 KB window and a 100 ms RTT, the limit is about 655 KB/s, roughly 5.2 Mbit/s. For a 1 Gbit/s link at the same RTT, the bandwidth-delay product is 12.5 MB, so the window must be at least that size. Without window scaling or a large enough buffer, the link stays idle most of the time.

## 107: How does TCP handle sequence number wraparound?

The sequence number is 32 bits, so it wraps after about 4 GB of data. TCP compares sequence numbers with modular arithmetic: a is before b if (a - b) as a signed 32-bit value is negative. This works as long as the two numbers are less than 2^31 apart. On fast links, a sequence number can wrap while old packets are still in the network, and PAWS (Protection Against Wrapped Sequences) uses the TCP timestamp option to reject those old packets.

## 108: What are SACK and DSACK, and why do they matter?

SACK (Selective Acknowledgment, RFC 2018) lets the receiver tell the sender exactly which blocks of bytes it has, so the sender resends only the missing ones. Without SACK, a single loss could cause a long recovery. DSACK (RFC 2883) reports duplicate segments the receiver already has, which lets the sender tell spurious retransmissions apart from real loss and undo unnecessary window cuts.

## 109: How does the TCP timestamp option help?

The timestamp option carries a sender clock value and an echoed value. It gives two benefits. It makes RTT measurement possible on every ACK, not just once per window, and it lets PAWS reject old segments after a sequence number wrap. It costs 10 bytes per segment, which lowers the usable payload a little.

## 110: What is TCP Fast Open, and what are its risks?

TCP Fast Open (RFC 7413) lets a client send data in the SYN, after it has a cookie from an earlier connection. The server accepts the data before the handshake finishes, which saves one round trip. The risk is that the SYN data can be replayed, so only idempotent requests should use it. Some middleboxes drop SYNs with data, so clients fall back to a normal handshake.

## 111: How does QUIC prevent head-of-line blocking, and what does it still share with TCP?

QUIC keeps separate ordering for each stream, so a lost packet only stalls the stream whose data was in it. It does not stall the other streams. At the connection level, though, QUIC still has flow control and congestion control that cover all streams together. A packet loss still reduces the sending rate for the whole connection, so QUIC removes the blocking across streams but not the shared rate limit.

## 112: How does QUIC handle loss detection without the TCP sequence number?

Every QUIC packet gets a packet number that is never reused, even when the data is resent. A retransmission is a new packet with new data, so the sender knows exactly which send was acknowledged. This removes the ambiguity in Karn's algorithm. QUIC uses ACK frames with ranges, so loss detection works like SACK but without the old limits on options.

## 113: What does the QUIC handshake look like, and what is 0-RTT?

A new QUIC connection uses TLS 1.3 inside its CRYPTO frames. The client sends its first flight with the key share, and the server responds with its certificate and finished message, so the handshake takes one round trip. For a resumed connection, the client can send application data with its first flight, which is 0-RTT. That data can be replayed, so servers should only accept it for requests that are safe to repeat.

## 114: What is the difference between HTTP/2 flow control and TCP flow control?

TCP flow control works per connection, using one receive window for all bytes. HTTP/2 adds its own flow control with WINDOW_UPDATE frames, both per stream and per connection. This lets a receiver stop one large download without blocking other streams. Both layers are needed, because the HTTP/2 window limits bytes per stream, and the TCP window limits bytes in flight across all of them.

## 115: How does HTTP/2 prioritization work, and why was it changed in HTTP/3?

HTTP/2 lets the client send priority hints for each stream, with weights and dependencies on other streams. Real servers and browsers used it inconsistently, so the RFC 9218 "Extensible Priorities" scheme replaced it with two simple parameters: an urgency from 0 to 7 and an incremental flag. HTTP/3 uses the new scheme. The sender uses the parameters to decide the order of frames on the wire.

## 116: How do you tune a Linux server for a lot of short-lived outbound connections?

Use a wider local port range with `net.ipv4.ip_local_port_range`, and reuse connections with keep-alive so you do not open a new one per request. Setting `net.ipv4.tcp_tw_reuse = 1` lets the kernel reuse TIME_WAIT sockets for new outbound connections, and it is safe with timestamps on. Avoid lowering `tcp_fin_timeout` to hide a problem, since that breaks the TIME_WAIT guarantee. The best fix is usually connection pooling in the app.

## 117: How does a NAT device handle UDP mappings, and why do UDP apps send keepalives?

A NAT keeps a UDP mapping for a short idle time, often 30 seconds to a few minutes, and it has no FIN to tell it the flow is over. When the mapping expires, inbound packets are dropped, so a long-lived UDP session like a game or a VoIP call goes silent. Apps send a small keepalive packet on a regular timer, such as every 15 to 25 seconds, to keep the mapping alive. QUIC clients do the same with PING frames.

## 118: What is endpoint-independent mapping, and why does it matter for NAT traversal?

Endpoint-independent mapping (EIM) means the NAT reuses the same public port for a given internal address and port, no matter which remote server it talks to. Address- and port-dependent mapping (APDM, the symmetric NAT) gives a new public port for each remote destination. STUN works only when the NAT uses EIM. With symmetric NAT, peers need a relay such as TURN.

## 119: How does the kernel choose the source IP for an outgoing connection?

If the socket is not bound to an address, the kernel picks a source address based on the route to the destination. It uses the outgoing interface and the source address that matches the route's preferred source. In Linux, `ip route get 203.0.113.5` shows the chosen interface and source. This matters in multi-homed servers, where replies to a client on one interface must leave through the same interface, which needs policy routing with multiple routing tables.

## 120: What is reverse path filtering, and when does it break things?

Reverse path filtering (rp_filter) checks that the source address of an incoming packet would be routed back out of the same interface it arrived on. It blocks spoofed addresses. It breaks asymmetric routing, where replies leave through a different interface than the one the request came in on. On Linux, `net.ipv4.conf.*.rp_filter` controls it, and loose mode (2) is a common compromise on multi-homed hosts.

## 121: How does ECMP routing affect TCP connections?

Equal-Cost Multi-Path (ECMP) spreads traffic over several equal-cost paths. Routers usually choose the path by hashing the five-tuple (source and destination IP, ports and protocol), so every packet of one TCP connection takes the same path. This keeps packets in order. Flowlet-based or per-packet spraying can reorder packets and trigger false fast retransmits, so it needs careful tuning.

## 122: What is the difference between a stateful and a stateless firewall, and how does this affect NAT?

A stateless firewall checks each packet alone against the rules. A stateful one keeps a connection table and allows replies that match an existing flow. Stateful firewalls need the NAT table, and asymmetric routing can break them, because a reply that enters through a different firewall has no matching state there. Scaling connection tables is a real limit, because each flow uses memory and CPU on a middlebox.

## 123: How does a SYN proxy or a TCP-terminating load balancer change the handshake?

The load balancer answers the client's SYN itself, so the client talks to the balancer, and the balancer opens a second connection to the backend. The client's and backend's sequence numbers are different, so the balancer must track both and rewrite them. Some balancers use a SYN cookie approach to avoid keeping state for half-open flows. The trade-off is that the backend does not see the real TCP options or round-trip time of the client.

## 124: How does direct server return (DSR) work?

In DSR, the load balancer rewrites only the destination MAC address of the incoming packet and sends it to the backend. The backend answers the client directly, without going back through the balancer. The backend must accept traffic for the virtual IP on a loopback interface and must not answer ARP for it. DSR saves bandwidth on the balancer, but it does not work across routers without tunneling or special setup.

## 125: What is anycast, and how does TCP work with it?

Anycast gives the same IP address to servers in several places. Routing (BGP) sends each client to the nearest one. A TCP connection stays on one server only as long as the routing path is stable. If a route changes in the middle of a connection, the packets reach a different server, which has no state, and the connection breaks. DNS resolvers and CDNs use anycast with UDP, where each query is independent, and they handle TCP with care.

## 126: What is GRO, GSO and TSO, and what do they change for network debugging?

TSO (TCP Segmentation Offload) lets the TCP stack hand a large buffer to the NIC, which cuts it into MTU-sized packets. GSO does the same in software when the NIC cannot. GRO (Generic Receive Offload) merges small incoming packets into larger ones before the stack sees them. Packet captures on the host can show packets larger than the MTU, which looks like a bug but is only the offload. Capture on the switch or use `ethtool -K` to turn offloads off when debugging.

## 127: How does the Linux networking stack handle a packet from the NIC to a socket?

The NIC raises an interrupt or the poll loop (NAPI) picks up frames. The driver builds an sk_buff and passes it to the network stack. The IP layer checks the header and chooses local delivery, forwarding or a drop, using netfilter hooks for firewall and NAT rules. For local delivery, the TCP or UDP layer finds the socket by the four-tuple or the port, appends the data to its receive queue, and wakes the process. Each step can drop packets, and `nstat` and `/proc/net/snmp` show the counters.

## 128: How do you tell whether packet drops happen in the NIC, the kernel buffers or the app?

Check the NIC counters with `ethtool -S eth0` for ring buffer overruns or missed frames. Check the kernel counters with `nstat -az` or `netstat -s` for things like UDP receive buffer errors (`UdpRcvbufErrors`) and TCP listen queue overflows (`ListenOverflows`). Check the socket buffers with `ss -ntmi`. If the app is slow to read, the queue in `ss` fills up, and the app is the bottleneck.

## 129: How does socket buffer sizing affect throughput?

Each TCP socket has a send and a receive buffer. The receive buffer limits the window, so it must be at least the bandwidth-delay product for a fast, long path. Linux autotunes the buffers between `net.ipv4.tcp_rmem` and `tcp_wmem` (min, default, max). Setting a fixed `SO_RCVBUF` turns off autotuning, which often hurts performance, so only set it when you have measured a reason.

## 130: What is the difference between the TCP stack's "in-order delivery" and the app's read pattern?

The stack delivers in-order bytes to the socket buffer, but the app decides how many bytes to read at once and how often. If the app reads only small amounts, the window fills up and the sender slows down, even though the network is fine. This is the reason to check the receive queue with `ss` before blaming the network. In Node.js, the `data` event receives chunks as the app reads them from the kernel, so slow handlers can hold back the whole connection.

## 131: How do you design a wire protocol on top of TCP so that it survives partial reads?

Each message needs a frame boundary, such as a fixed-size length prefix (for example a 4-byte big-endian length) followed by the payload. The receiver keeps a buffer and reads until it has the full length and payload, then emits the message. Here is a small Node.js reader:

```js
const net = require("node:net");

function framed(socket, onMessage) {
  let buf = Buffer.alloc(0);
  socket.on("data", (chunk) => {
    buf = Buffer.concat([buf, chunk]);
    while (buf.length >= 4) {
      const len = buf.readUInt32BE(0);
      if (buf.length < 4 + len) break;
      onMessage(buf.subarray(4, 4 + len));
      buf = buf.subarray(4 + len);
    }
  });
}

const server = net.createServer((socket) => {
  framed(socket, (msg) => console.log("message:", msg.toString()));
});
server.listen(4000);
```

A real version should also cap the maximum frame size, so a bad peer cannot make the buffer grow without limit.

## 132: How do you protect a Node.js TCP server from slow clients and resource exhaustion?

Set limits at each level. Use `server.maxConnections` to cap the total number of sockets. Set `socket.setTimeout` to close idle sockets. Cap the frame size in your protocol, as in the reader above. Pause the socket with `socket.pause()` when your own queue is full, and resume it later, so the kernel's window closes and the sender slows down. Track the number of sockets for each client address and reject or drop the extras.

## 133: What is the difference between backpressure and buffering in Node.js sockets?

Buffering stores data in memory until the consumer is ready, which hides the problem until memory runs out. Backpressure means the producer waits for the consumer. For a socket, `socket.write()` returns false when the internal buffer is above the high water mark, and the `drain` event tells you when to continue. Ignoring the return value and writing in a loop leads to unbounded memory use, so pipe streams or check the return value.

## 134: How do you speed up a TCP handshake for many clients?

Keep connections open and reuse them with a pool, so the handshake cost is paid once. Put the server close to the clients or use a CDN with TLS session resumption, so the TLS handshake is short. Enable TCP Fast Open and TLS 1.3 0-RTT where replay is safe. Use HTTP/3 over QUIC, which combines the transport and TLS handshakes. Measure first, because most of the delay is often DNS or the TLS certificate chain, not the TCP handshake.

## 135: How does the TLS certificate chain add to connection time?

The server sends its leaf certificate and the intermediate certificates. The client checks the chain against its trusted roots, which can require extra DNS and network requests if the chain is missing an intermediate. Each certificate adds bytes, which can push the handshake past the initial congestion window and add a round trip. Serving a complete chain, using ECDSA keys (smaller than RSA), and OCSP stapling all reduce the cost.

## 136: What is the role of MSS and PMTU in a tunneled network like WireGuard or IPsec?

Each tunnel adds its own header, such as 60 bytes for WireGuard over IPv4 (IPv4 header, UDP header and WireGuard header with its 16-byte auth tag). The inner packet must be smaller than the outer MTU minus this overhead. If a host sends a 1500-byte packet, it does not fit, and PMTUD must handle it, or MSS clamping on the tunnel must cut the TCP MSS. Many VPN setups set the tunnel interface MTU to 1420 for this reason.

## 137: How would you design a service to detect network partitions between its nodes?

Use heartbeats with timeouts on UDP or TCP, and do not rely on one probe. A single missed heartbeat can be packet loss, so require a number of misses in a window. Use more than one path, such as a second network or a different route, so a bad link is not mistaken for a dead node. Gossip protocols like SWIM check indirectly through other members before they mark a node as failed. Even then, a partition cannot be fully detected, so the design must choose between availability and consistency when it happens.

## 138: How does the SO_REUSEPORT option change how many processes share a port?

SO_REUSEPORT lets several sockets bind to the same port, and the kernel spreads incoming connections or datagrams between them using a hash. This lets a multi-process server scale across cores without a shared accept queue. Each process needs its own listening socket. The kernel hashes by four-tuple, so one connection always goes to the same process. Node.js clustering does not use SO_REUSEPORT by default on Linux, so it uses the primary process to pass handles to workers.

## 139: What is the difference between a SOCK_STREAM and a SOCK_DGRAM socket, and what does SOCK_RAW add?

SOCK_STREAM is a reliable byte stream, which TCP uses. SOCK_DGRAM is a message-based, unreliable service, which UDP uses. SOCK_RAW gives access to the IP layer directly, so the app builds or reads the IP header itself. Raw sockets need root or the CAP_NET_RAW capability on Linux. Tools like ping and traceroute use raw sockets (or ICMP datagram sockets) to send probes.

## 140: How does IPv4 fragmentation work, and why do modern networks avoid it?

When a packet is larger than the next link's MTU and the DF bit is clear, a router splits it into fragments. Each fragment has the same identification value, a fragment offset and a more-fragments flag. The receiver reassembles them, and if any fragment is lost, the whole packet is lost. Fragments also bypass some firewall rules that only inspect the first fragment. IPv6 routers never fragment, so the sender must use PMTUD or a fixed size.

## 141: How does the TCP small queues feature or pacing change the way data goes out on the wire?

TCP small queues (TSQ) limits how much data from one flow can sit in the qdisc and driver queues at once. This keeps the stack from pushing a big burst into a buffer and then waiting. Pacing spreads packets out over time instead of sending them in bursts. Together, they reduce burst loss at small buffers and make the RTT estimate more accurate.

## 142: How do you measure RTT and loss between two hosts without a special tool?

Use `ping` for a quick RTT and loss count, then `mtr` for each hop. For a TCP-level view, use `ss -ti` on Linux, which shows the RTT, RTT variance, congestion window and retransmissions for each connection. A high retransmit count with normal RTT points to loss. A high RTT with few retransmits points to queueing or a long path.

## 143: What are the TCP and UDP checksum offloads, and what can go wrong?

Checksum offload lets the NIC compute the TCP and UDP checksums, which saves CPU. Problems show up in packet captures, where the checksums look wrong because the capture happens before the NIC fills them in. Some virtual NICs and tunnels also have bugs with offloads, such as broken UDP checksums on VXLAN. Turning offloads off with `ethtool -K` helps isolate these cases.

## 144: What is the difference between a reliable datagram and a reliable stream in application design?

A reliable datagram protocol adds acknowledgments, retransmissions and sequence numbers to each message, and it keeps message boundaries. A reliable stream like TCP keeps the bytes in order but drops the message boundaries. For application design, a stream needs framing, and a datagram protocol needs retries and dedupe. QUIC gives reliable streams with message-like framing for each stream, which is a middle ground.

## 145: How would you design a DNS-based service discovery setup that handles TTL and caching?

Use short TTLs for records that change often, such as a load balancer or failover IP, and longer TTLs for stable records. Remember that resolvers and OS caches may ignore very low TTLs, and some apps cache forever, so do not rely on a change being seen right away. Health checks in the DNS service can remove dead answers. For planned moves, lower the TTL a day ahead, make the change, and raise the TTL after it settles.

## 146: How do you troubleshoot a network path that works for IPv4 but fails for IPv6?

Check that the host has a global IPv6 address and a default route (`ip -6 addr` and `ip -6 route`). Test DNS for AAAA records with `dig AAAA host`, because a host with no AAAA record will not use IPv6. Test the path with `ping6` or `ping -6`, then `traceroute -6`. Many failures come from a firewall that allows IPv4 but not ICMPv6, which breaks Path MTU Discovery and Neighbor Discovery. Also check the Happy Eyeballs fallback in your client, which should try IPv4 when IPv6 is slow.

## 147: What is Happy Eyeballs (RFC 8305), and why do clients use it?

Happy Eyeballs is a method that lets a client try IPv6 and IPv4 in parallel without waiting for one to fail. The client starts the IPv6 connection, waits a short time (about 250 ms), then starts IPv4 if IPv6 has not finished. The first one to connect wins. It hides a broken IPv6 path from the user while keeping IPv6 as the preferred family.

## 148: How do you analyze a packet capture when a TCP connection is slow but no packets are lost?

Open the capture in Wireshark and look at the window size fields. A window that stays small or drops to zero means the receiver app is slow to read. Check the time between a data packet and its ACK, which shows the RTT. Look for zero-window probes and window updates. Also check the sender's send gaps, since a sender waiting for application data or a full send buffer is a different problem from a sender waiting for the network.

## 149: How do you design a network topology for a service that must survive one data center failure?

Put the service in at least two data centers or availability zones, with separate power, network and routing. Use anycast or DNS-based routing with health checks to send clients to a live site. Replicate data between sites with a clear choice between synchronous and asynchronous replication, based on the latency you can accept. Keep state out of TCP connections where you can, so a failover does not break every session, and test the failover path often, since it is the part most likely to fail.

## 150: A service has high latency and random resets after a load balancer upgrade. What do you check?

Start by comparing the TCP and TLS timing from the client and from the backend, using `curl -w` and packet captures on both sides. Check whether the resets come from the load balancer or the backend with `tcpdump`, and see which side sends the RST. Look at idle timeouts: a load balancer that closes idle connections sooner than the backend's keep-alive timeout sends RSTs on reused connections, which is a common cause. Check MTU and MSS settings on the new balancer, the NAT table size, and whether the new version changed TCP options such as window scaling or SACK. Roll back or fix the setting that changed, then confirm with the same captures.
