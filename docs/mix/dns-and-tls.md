# DNS and TLS Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. It covers how DNS names get resolved, the common record types, TTL, DNSSEC and DNS over HTTPS, and how TLS 1.3 handshakes, certificates, chains, SNI, HSTS, mutual TLS and ACME work. The answers target the current state of things as of late 2026, including TLS 1.3 as the default, the CA/Browser Forum certificate lifetime limits that started in March 2026, and Let's Encrypt's current defaults. Code examples use Node.js and shell commands.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is DNS?](#1-what-is-dns)
- [2: What is the difference between a recursive resolver and an authoritative name server?](#2-what-is-the-difference-between-a-recursive-resolver-and-an-authoritative-name-server)
- [3: What does a recursive resolver cache?](#3-what-does-a-recursive-resolver-cache)
- [4: What is the difference between an A record and an AAAA record?](#4-what-is-the-difference-between-an-a-record-and-an-aaaa-record)
- [5: What is a CNAME record and what are its limits?](#5-what-is-a-cname-record-and-what-are-its-limits)
- [6: What does an MX record do?](#6-what-does-an-mx-record-do)
- [7: What are TXT records used for?](#7-what-are-txt-records-used-for)
- [8: What is an NS record?](#8-what-is-an-ns-record)
- [9: What is an SOA record?](#9-what-is-an-soa-record)
- [10: What is a PTR record?](#10-what-is-a-ptr-record)
- [11: What is an SRV record?](#11-what-is-an-srv-record)
- [12: What is a CAA record?](#12-what-is-a-caa-record)
- [13: What does TTL mean in DNS?](#13-what-does-ttl-mean-in-dns)
- [14: What is a zone and how is it different from a domain?](#14-what-is-a-zone-and-how-is-it-different-from-a-domain)
- [15: What are the root servers?](#15-what-are-the-root-servers)
- [16: How do you look up an A record from the command line with dig?](#16-how-do-you-look-up-an-a-record-from-the-command-line-with-dig)
- [17: What is the difference between the apex and a subdomain?](#17-what-is-the-difference-between-the-apex-and-a-subdomain)
- [18: What is a glue record?](#18-what-is-a-glue-record)
- [19: How does a browser turn a URL into an IP address?](#19-how-does-a-browser-turn-a-url-into-an-ip-address)
- [20: What is the stub resolver?](#20-what-is-the-stub-resolver)
- [21: What is the hosts file and when is it checked?](#21-what-is-the-hosts-file-and-when-is-it-checked)
- [22: How do you resolve a name to IPv4 addresses in Node.js?](#22-how-do-you-resolve-a-name-to-ipv4-addresses-in-nodejs)
- [23: What is the difference between dns.lookup and dns.resolve in Node.js?](#23-what-is-the-difference-between-dnslookup-and-dnsresolve-in-nodejs)
- [24: What is negative caching?](#24-what-is-negative-caching)
- [25: When does DNS switch from UDP to TCP?](#25-when-does-dns-switch-from-udp-to-tcp)
- [26: What problem does TLS solve?](#26-what-problem-does-tls-solve)
- [27: What is HTTPS?](#27-what-is-https)
- [28: What is a TLS certificate?](#28-what-is-a-tls-certificate)
- [29: What is a certificate authority?](#29-what-is-a-certificate-authority)
- [30: What is the difference between SSL and TLS?](#30-what-is-the-difference-between-ssl-and-tls)
- [31: What is the Subject Alternative Name field?](#31-what-is-the-subject-alternative-name-field)
- [32: What is a certificate chain?](#32-what-is-a-certificate-chain)
- [33: What is a self-signed certificate?](#33-what-is-a-self-signed-certificate)
- [34: What is the difference between a root CA and an intermediate CA?](#34-what-is-the-difference-between-a-root-ca-and-an-intermediate-ca)
- [35: What is a public key and a private key in TLS?](#35-what-is-a-public-key-and-a-private-key-in-tls)
- [36: What do notBefore and notAfter mean in a certificate?](#36-what-do-notbefore-and-notafter-mean-in-a-certificate)
- [37: What is HSTS?](#37-what-is-hsts)
- [38: What does a browser check when it opens an HTTPS page?](#38-what-does-a-browser-check-when-it-opens-an-https-page)
- [39: What is a cipher suite?](#39-what-is-a-cipher-suite)
- [40: How do you make an HTTPS server in Node.js?](#40-how-do-you-make-an-https-server-in-nodejs)
- [41: How do you look at a remote site's certificate with openssl?](#41-how-do-you-look-at-a-remote-sites-certificate-with-openssl)
- [42: How do you check the expiry date of a certificate with openssl?](#42-how-do-you-check-the-expiry-date-of-a-certificate-with-openssl)
- [43: Why does HTTP redirect to HTTPS?](#43-why-does-http-redirect-to-https)
- [44: What is mixed content?](#44-what-is-mixed-content)
- [45: What is a wildcard certificate and what does it cover?](#45-what-is-a-wildcard-certificate-and-what-does-it-cover)
- [46: What is Let's Encrypt?](#46-what-is-lets-encrypt)
- [47: What is a certificate signing request?](#47-what-is-a-certificate-signing-request)
- [48: What are the three levels of certificate validation?](#48-what-are-the-three-levels-of-certificate-validation)
- [49: Why do we use a port other than 443 for some HTTPS services?](#49-why-do-we-use-a-port-other-than-443-for-some-https-services)
- [50: What happens at a high level during a TLS handshake?](#50-what-happens-at-a-high-level-during-a-tls-handshake)

### Moderate Questions (51-100)

- [51: Walk through a TLS 1.3 full handshake.](#51-walk-through-a-tls-13-full-handshake)
- [52: What does the ClientHello contain?](#52-what-does-the-clienthello-contain)
- [53: What is a key share and why does it matter?](#53-what-is-a-key-share-and-why-does-it-matter)
- [54: What is forward secrecy and why does TLS 1.3 require it?](#54-what-is-forward-secrecy-and-why-does-tls-13-require-it)
- [55: What is 0-RTT in TLS 1.3 and what is the risk?](#55-what-is-0-rtt-in-tls-13-and-what-is-the-risk)
- [56: How does session resumption work in TLS 1.3?](#56-how-does-session-resumption-work-in-tls-13)
- [57: What is SNI and why does a server need it?](#57-what-is-sni-and-why-does-a-server-need-it)
- [58: What is ALPN and how does HTTP/2 use it?](#58-what-is-alpn-and-how-does-http2-use-it)
- [59: How do you enable only TLS 1.3 on a Node.js server?](#59-how-do-you-enable-only-tls-13-on-a-nodejs-server)
- [60: How do you check which TLS version a Node.js connection used?](#60-how-do-you-check-which-tls-version-a-nodejs-connection-used)
- [61: What does rejectUnauthorized do, and why should you not turn it off in production?](#61-what-does-rejectunauthorized-do-and-why-should-you-not-turn-it-off-in-production)
- [62: How do you trust a private CA in Node.js?](#62-how-do-you-trust-a-private-ca-in-nodejs)
- [63: What do the cert and key options in https.createServer hold?](#63-what-do-the-cert-and-key-options-in-httpscreateserver-hold)
- [64: How is a certificate chain verified?](#64-how-is-a-certificate-chain-verified)
- [65: What is a missing intermediate certificate error and how do you fix it?](#65-what-is-a-missing-intermediate-certificate-error-and-how-do-you-fix-it)
- [66: What is certificate pinning and is it still used?](#66-what-is-certificate-pinning-and-is-it-still-used)
- [67: What is OCSP stapling?](#67-what-is-ocsp-stapling)
- [68: What is a certificate revocation list?](#68-what-is-a-certificate-revocation-list)
- [69: What is Certificate Transparency?](#69-what-is-certificate-transparency)
- [70: How do you send HSTS from a Node.js server?](#70-how-do-you-send-hsts-from-a-nodejs-server)
- [71: What is the HSTS preload list and what are the risks?](#71-what-is-the-hsts-preload-list-and-what-are-the-risks)
- [72: What is mutual TLS (mTLS)?](#72-what-is-mutual-tls-mtls)
- [73: How do you require client certificates in Node.js?](#73-how-do-you-require-client-certificates-in-nodejs)
- [74: What is ACME?](#74-what-is-acme)
- [75: How does the HTTP-01 challenge work?](#75-how-does-the-http-01-challenge-work)
- [76: How does the DNS-01 challenge work and when should you use it?](#76-how-does-the-dns-01-challenge-work-and-when-should-you-use-it)
- [77: What is TLS-ALPN-01?](#77-what-is-tls-alpn-01)
- [78: How do you renew certificates automatically?](#78-how-do-you-renew-certificates-automatically)
- [79: What are the current maximum certificate lifetimes for public TLS certificates?](#79-what-are-the-current-maximum-certificate-lifetimes-for-public-tls-certificates)
- [80: Why are certificate lifetimes getting shorter?](#80-why-are-certificate-lifetimes-getting-shorter)
- [81: What TTL should you use before a DNS migration?](#81-what-ttl-should-you-use-before-a-dns-migration)
- [82: What is DNS propagation?](#82-what-is-dns-propagation)
- [83: What does dig +trace show?](#83-what-does-dig-trace-show)
- [84: What is the difference between dig, host and nslookup?](#84-what-is-the-difference-between-dig-host-and-nslookup)
- [85: How do you check a DNS server's answer for a specific record type?](#85-how-do-you-check-a-dns-servers-answer-for-a-specific-record-type)
- [86: How do you check a CAA record?](#86-how-do-you-check-a-caa-record)
- [87: How do you test a site before DNS points to it?](#87-how-do-you-test-a-site-before-dns-points-to-it)
- [88: How do you check a site's HSTS header?](#88-how-do-you-check-a-sites-hsts-header)
- [89: What is a split-horizon DNS setup?](#89-what-is-a-split-horizon-dns-setup)
- [90: What is a CNAME-based CDN setup?](#90-what-is-a-cname-based-cdn-setup)
- [91: How does a reverse proxy affect TLS?](#91-how-does-a-reverse-proxy-affect-tls)
- [92: What does X-Forwarded-Proto do and why must it be trusted carefully?](#92-what-does-x-forwarded-proto-do-and-why-must-it-be-trusted-carefully)
- [93: How does cert-manager fit into Kubernetes?](#93-how-does-cert-manager-fit-into-kubernetes)
- [94: How does connection reuse save TLS handshakes in Node.js?](#94-how-does-connection-reuse-save-tls-handshakes-in-nodejs)
- [95: How do you serve several certificates on one HTTPS server in Node.js?](#95-how-do-you-serve-several-certificates-on-one-https-server-in-nodejs)
- [96: What does ERR_TLS_CERT_ALTNAME_INVALID mean?](#96-what-does-err_tls_cert_altname_invalid-mean)
- [97: How do you check DNS and TLS for a new IP address after a server move?](#97-how-do-you-check-dns-and-tls-for-a-new-ip-address-after-a-server-move)
- [98: What is the difference between a 301 and a 308 redirect for HTTPS?](#98-what-is-the-difference-between-a-301-and-a-308-redirect-for-https)
- [99: How do you test a DNS change safely?](#99-how-do-you-test-a-dns-change-safely)
- [100: How do you check that a TLS server is using a valid chain from outside?](#100-how-do-you-check-that-a-tls-server-is-using-a-valid-chain-from-outside)

### Advanced Questions (101-150)

- [101: Walk through the TLS 1.3 key schedule.](#101-walk-through-the-tls-13-key-schedule)
- [102: What is a HelloRetryRequest?](#102-what-is-a-helloretryrequest)
- [103: What is the downgrade protection in TLS 1.3?](#103-what-is-the-downgrade-protection-in-tls-13)
- [104: What is Encrypted Client Hello and why does it exist?](#104-what-is-encrypted-client-hello-and-why-does-it-exist)
- [105: How does the HTTPS DNS record help connection setup?](#105-how-does-the-https-dns-record-help-connection-setup)
- [106: What is the risk of 0-RTT data in a load balanced setup?](#106-what-is-the-risk-of-0-rtt-data-in-a-load-balanced-setup)
- [107: How should session ticket keys be managed?](#107-how-should-session-ticket-keys-be-managed)
- [108: What does a CAA record with iodef and issuewild do?](#108-what-does-a-caa-record-with-iodef-and-issuewild-do)
- [109: How does DNSSEC create a chain of trust?](#109-how-does-dnssec-create-a-chain-of-trust)
- [110: What do RRSIG, DNSKEY, DS and NSEC records do?](#110-what-do-rrsig-dnskey-ds-and-nsec-records-do)
- [111: What is the difference between NSEC and NSEC3?](#111-what-is-the-difference-between-nsec-and-nsec3)
- [112: How do you check DNSSEC from the command line?](#112-how-do-you-check-dnssec-from-the-command-line)
- [113: What causes a DNSSEC outage and how do you prevent it?](#113-what-causes-a-dnssec-outage-and-how-do-you-prevent-it)
- [114: What is a KSK and ZSK rollover?](#114-what-is-a-ksk-and-zsk-rollover)
- [115: What DNSSEC algorithms are recommended now?](#115-what-dnssec-algorithms-are-recommended-now)
- [116: Why is DNSSEC not used by every site?](#116-why-is-dnssec-not-used-by-every-site)
- [117: How does DNS cache poisoning work and what stops it?](#117-how-does-dns-cache-poisoning-work-and-what-stops-it)
- [118: What are DNS cookies?](#118-what-are-dns-cookies)
- [119: What are DNS over HTTPS, DNS over TLS and DNS over QUIC?](#119-what-are-dns-over-https-dns-over-tls-and-dns-over-quic)
- [120: What are the trade-offs of DoH in a company network?](#120-what-are-the-trade-offs-of-doh-in-a-company-network)
- [121: What is DNS rebinding and how do you defend against it?](#121-what-is-dns-rebinding-and-how-do-you-defend-against-it)
- [122: What is the difference between an anycast IP address and unicast?](#122-what-is-the-difference-between-an-anycast-ip-address-and-unicast)
- [123: How does GeoDNS work and what is EDNS Client Subnet?](#123-how-does-geodns-work-and-what-is-edns-client-subnet)
- [124: What are the risks of an ALIAS or CNAME flattening record at the apex?](#124-what-are-the-risks-of-an-alias-or-cname-flattening-record-at-the-apex)
- [125: What is subdomain takeover through dangling DNS?](#125-what-is-subdomain-takeover-through-dangling-dns)
- [126: How do zone transfers work and when should they be restricted?](#126-how-do-zone-transfers-work-and-when-should-they-be-restricted)
- [127: How does DNS-based load balancing differ from a proper load balancer?](#127-how-does-dns-based-load-balancing-differ-from-a-proper-load-balancer)
- [128: What is Happy Eyeballs?](#128-what-is-happy-eyeballs)
- [129: How does a certificate get revoked and what works best today?](#129-how-does-a-certificate-get-revoked-and-what-works-best-today)
- [130: What is key compromise and what should you do after one?](#130-what-is-key-compromise-and-what-should-you-do-after-one)
- [131: What is the ACME Renewal Information extension?](#131-what-is-the-acme-renewal-information-extension)
- [132: What are the ACME rate limits and how do you avoid hitting them?](#132-what-are-the-acme-rate-limits-and-how-do-you-avoid-hitting-them)
- [133: How should an ACME account key be handled?](#133-how-should-an-acme-account-key-be-handled)
- [134: How do certificate lifetime cuts change operations?](#134-how-do-certificate-lifetime-cuts-change-operations)
- [135: How does a service mesh use mTLS?](#135-how-does-a-service-mesh-use-mtls)
- [136: What is SPIFFE and how does it relate to TLS certificates?](#136-what-is-spiffe-and-how-does-it-relate-to-tls-certificates)
- [137: What is a certificate's Extended Key Usage and why does it matter?](#137-what-is-a-certificates-extended-key-usage-and-why-does-it-matter)
- [138: How do you debug a TLS handshake step by step?](#138-how-do-you-debug-a-tls-handshake-step-by-step)
- [139: How do you check OCSP stapling from the command line?](#139-how-do-you-check-ocsp-stapling-from-the-command-line)
- [140: What is post-quantum key exchange in TLS and how does it show up?](#140-what-is-post-quantum-key-exchange-in-tls-and-how-does-it-show-up)
- [141: How does certificate compression help the handshake?](#141-how-does-certificate-compression-help-the-handshake)
- [142: How do you find out why a certificate check failed in Node.js?](#142-how-do-you-find-out-why-a-certificate-check-failed-in-nodejs)
- [143: What is the risk of turning on TLS session tickets across a CDN and a data center?](#143-what-is-the-risk-of-turning-on-tls-session-tickets-across-a-cdn-and-a-data-center)
- [144: How does certificate pinning interact with short certificate lifetimes?](#144-how-does-certificate-pinning-interact-with-short-certificate-lifetimes)
- [145: What are the main signals in a Certificate Transparency monitor?](#145-what-are-the-main-signals-in-a-certificate-transparency-monitor)
- [146: How do you test DNS and TLS behavior under failure in a staging environment?](#146-how-do-you-test-dns-and-tls-behavior-under-failure-in-a-staging-environment)
- [147: How do you choose between ECDSA and RSA for a TLS server certificate?](#147-how-do-you-choose-between-ecdsa-and-rsa-for-a-tls-server-certificate)
- [148: What should be in the SAN list when a certificate is for an IP address?](#148-what-should-be-in-the-san-list-when-a-certificate-is-for-an-ip-address)
- [149: How do you design a DNS and TLS setup for a zero downtime cutover?](#149-how-do-you-design-a-dns-and-tls-setup-for-a-zero-downtime-cutover)
- [150: How would you investigate a report that some users cannot reach your site over HTTPS?](#150-how-would-you-investigate-a-report-that-some-users-cannot-reach-your-site-over-https)

---

# Easy Questions (1-50)

## 1: What is DNS?

DNS, or the Domain Name System, is the system that turns human-friendly names like `www.example.com` into the IP addresses that computers use to connect. It is a distributed database split into zones, and each zone is served by one or more name servers. Almost every network request a browser makes starts with a DNS lookup, unless the address was already cached.

## 2: What is the difference between a recursive resolver and an authoritative name server?

An authoritative name server holds the real records for a zone and answers questions about it. A recursive resolver does the work of asking other servers on your behalf. It walks down from the root, to the top-level domain, to the authoritative server, and then caches the answer. Your ISP, your office network, and public services like 1.1.1.1 or 8.8.8.8 are usually recursive resolvers.

## 3: What does a recursive resolver cache?

A recursive resolver caches every answer it gets for as long as the record's TTL says to. It also caches the fact that a name does not exist, for a shorter time. Because of this cache, a second lookup for the same name is usually answered in a few milliseconds, without touching the authoritative server again.

## 4: What is the difference between an A record and an AAAA record?

An A record maps a name to an IPv4 address, such as `203.0.113.10`. An AAAA record maps a name to an IPv6 address, such as `2001:db8::10`. A host can have both, and clients that support IPv6 will usually try the IPv6 address first.

## 5: What is a CNAME record and what are its limits?

A CNAME record makes one name an alias for another name. For example, `www.example.com` can be a CNAME for `example.cdn-provider.net`, and the resolver then looks up the target name to get the final address. A CNAME cannot sit next to other record types on the same name, and it cannot be used at the zone apex (the bare domain like `example.com`). This is why many providers offer ALIAS or ANAME records as a workaround for the apex.

## 6: What does an MX record do?

An MX record tells mail servers where to deliver email for a domain. Each MX record has a priority number, and mail servers try the lowest number first. The target must be a host name, not an IP address, and that host name should not be a CNAME.

## 7: What are TXT records used for?

TXT records hold free-form text attached to a name. They are used for many things, including SPF and DKIM for email, proof of domain ownership for services like Google Workspace, and the DNS-01 challenge that ACME clients use to prove control of a domain for a certificate. The record for the challenge is usually a TXT record at a name like `_acme-challenge.example.com`.

## 8: What is an NS record?

An NS record names the authoritative name servers for a zone. The NS records at a parent zone are how resolvers find the child zone's servers. When you change DNS providers, the NS records at your domain registrar are what you actually change.

## 9: What is an SOA record?

The SOA (Start of Authority) record is required at the top of every zone. It holds the primary name server, an admin contact, a serial number that changes when the zone changes, and timing values for refresh, retry and expiry. The last field, called minimum in older docs, is used as the TTL for negative answers, which is why it matters when a new name is created.

## 10: What is a PTR record?

A PTR record maps an IP address back to a name. It is used for reverse DNS. For IPv4 address `203.0.113.10`, the PTR name is `10.113.0.203.in-addr.arpa`. Mail servers often check reverse DNS, and tools like `dig -x` use it.

## 11: What is an SRV record?

An SRV record tells a client which host and port to use for a specific service. The name looks like `_sip._tcp.example.com`, and the record holds a priority, a weight, a port and a target host. Some protocols such as XMPP and SIP use SRV for service discovery, but browsers do not use it for normal web traffic.

## 12: What is a CAA record?

A CAA record says which certificate authorities are allowed to issue certificates for a domain. For example, `0 issue "letsencrypt.org"` allows only Let's Encrypt. Certificate authorities are supposed to check CAA before issuing, so it is a useful guard against mistakes. You can also add `issuewild` rules for wildcard certificates.

## 13: What does TTL mean in DNS?

TTL stands for time to live, and it is measured in seconds. It tells resolvers how long they may keep a record in their cache before asking again. A low TTL, such as 60 seconds, lets you change records quickly but causes more queries. A high TTL, such as 86400 seconds (one day), reduces load but makes changes slow to spread.

## 14: What is a zone and how is it different from a domain?

A domain is a name in the DNS tree, such as `example.com`. A zone is the part of the tree that one set of name servers is responsible for. One zone can hold many domains and subdomains, and a subdomain can be delegated to its own zone with its own NS records. The two words overlap, but the zone is about who answers the questions.

## 15: What are the root servers?

The root zone is the top of the DNS tree, served by root servers that are named with letters A through M. Each root server identity is run by a group of machines spread around the world using anycast, so the nearest one answers. Resolvers know the root server addresses through a built-in hints file, and they start every uncached lookup from there.

## 16: How do you look up an A record from the command line with dig?

Run `dig example.com A`. The answer appears in the ANSWER section, with the TTL shown as the second column. Add `+short` to print only the values, as in `dig example.com A +short`. Use `dig @1.1.1.1 example.com A` to ask a specific resolver.

## 17: What is the difference between the apex and a subdomain?

The apex is the bare domain, such as `example.com`. A subdomain is any name below it, such as `www.example.com`. The apex has special limits: it must have NS and SOA records, and it cannot hold a CNAME. Subdomains can use a CNAME, as long as no other records share that name.

## 18: What is a glue record?

A glue record is an A or AAAA record that sits in a parent zone to give the IP address of a name server that lives inside the zone it serves. For example, if `ns1.example.com` is the name server for `example.com`, the `.com` zone needs a glue record for `ns1.example.com`. Without it, a resolver would need to look up the name server's address before it could look up the name, and that would never finish.

## 19: How does a browser turn a URL into an IP address?

The browser first checks its own DNS cache, then asks the operating system. The OS checks the hosts file and its own cache, then sends the query to the configured recursive resolver. The resolver follows the delegation chain if the answer is not cached. Once the browser has an IP address, it opens a TCP or QUIC connection and, for HTTPS, starts the TLS handshake.

## 20: What is the stub resolver?

The stub resolver is a small piece of the operating system that apps use to ask questions about names. It does not do the full recursive lookup itself. It sends the query to a recursive resolver listed in the system settings, such as the one from DHCP or a manual config. In Node.js, `dns.lookup` goes through the OS stub resolver.

## 21: What is the hosts file and when is it checked?

The hosts file (`/etc/hosts` on Linux and macOS, `C:\Windows\System32\drivers\etc\hosts` on Windows) maps names to IP addresses locally. The OS checks it before it asks any DNS server, in most setups. It is handy for testing a site before a DNS change, but it is easy to forget, and it can hide real DNS problems.

## 22: How do you resolve a name to IPv4 addresses in Node.js?

Use `dns.promises.resolve4`. It sends a real DNS query to the resolver and returns an array of addresses.

```js
const dns = require("node:dns").promises;

async function main() {
  const addresses = await dns.resolve4("example.com");
  console.log(addresses); // e.g. [ '93.184.215.14' ]
}

main().catch(console.error);
```

## 23: What is the difference between dns.lookup and dns.resolve in Node.js?

`dns.lookup` calls the OS function `getaddrinfo`, so it respects the hosts file, the OS cache and the system resolver settings. It returns one address by default, and it is what `http`, `https` and `net` use when you pass a host name. `dns.resolve` and its variants, like `resolve4` and `resolveMx`, send DNS queries directly to the resolver and skip the hosts file.

```js
const dns = require("node:dns");

dns.lookup("example.com", (err, address, family) => {
  if (err) throw err;
  console.log(address, family); // e.g. '93.184.215.14' 4
});
```

## 24: What is negative caching?

Negative caching means a resolver remembers that a name does not exist, for a while. This stops repeated queries for a missing name from hitting the authoritative server. The time is taken from the SOA record's minimum value and the SOA TTL, following RFC 2308. It explains why a newly created record can seem missing for a while after you add it.

## 25: When does DNS switch from UDP to TCP?

Classic DNS uses UDP on port 53 because it is fast and needs no handshake. Responses over 512 bytes were the old limit, and EDNS0 raised that limit for most resolvers. When a response does not fit, the server sets the TC (truncated) flag, and the client retries the query over TCP. Zone transfers and very large answers, such as DNSSEC-signed ones, use TCP too.

## 26: What problem does TLS solve?

TLS (Transport Layer Security) gives a connection three things: encryption so that others on the network cannot read the traffic, integrity so that nobody can change it without being noticed, and authentication so that the client knows it is talking to the right server. The authentication part depends on certificates and the trust store, not on TLS alone.

## 27: What is HTTPS?

HTTPS is HTTP sent over a TLS connection. It uses port 443 by default, while plain HTTP uses port 80. Once the TLS handshake finishes, the browser and server exchange normal HTTP requests and responses inside the encrypted channel.

## 28: What is a TLS certificate?

A TLS certificate is a signed document that binds a public key to an identity, such as a domain name. The server sends it during the handshake, and the client checks that it was signed by a trusted authority, that the name matches, and that the date is valid. The certificate itself is public. The matching private key stays on the server.

## 29: What is a certificate authority?

A certificate authority, or CA, is an organization that signs certificates after checking that the requester controls the name. Browsers and operating systems ship with a list of trusted root CAs. Anything signed by one of those roots, directly or through intermediate CAs, is trusted by default.

## 30: What is the difference between SSL and TLS?

SSL was the original protocol, and SSL 2.0 and 3.0 are broken and no longer used. TLS is the standard that replaced it, starting with TLS 1.0. People still say "SSL certificate" out of habit, but the certificate is used with TLS. Modern systems use TLS 1.2 or TLS 1.3, and TLS 1.0 and 1.1 were formally deprecated in RFC 8996.

## 31: What is the Subject Alternative Name field?

The Subject Alternative Name, or SAN, is a field in a certificate that lists every name the certificate is valid for, such as `example.com` and `www.example.com`. Modern clients check the SAN list for hostname matching and ignore the older Common Name field. If a name is missing from the SAN list, the browser will show a name mismatch error.

## 32: What is a certificate chain?

A certificate chain is the list of certificates from the server's leaf certificate up to a trusted root. Each certificate is signed by the one above it. The server sends the leaf and its intermediate certificates, and the client checks each signature until it reaches a root it already trusts.

## 33: What is a self-signed certificate?

A self-signed certificate is signed with its own private key, not by a CA. Browsers do not trust it by default, so they show a warning. It is fine for local development or for a private internal service that you add to the trust store yourself, but it should not be used on a public website.

## 34: What is the difference between a root CA and an intermediate CA?

A root CA certificate sits at the top of a trust chain, and it is stored in the trust store of each device. Root CAs are kept offline to protect them, so they rarely sign end-entity certificates directly. Intermediate CAs are signed by a root, and they do the day-to-day issuing. Servers should send the intermediate so the client can build the chain.

## 35: What is a public key and a private key in TLS?

A key pair has two parts. The public key goes into the certificate and anyone can see it. The private key stays secret on the server. The server proves it owns the certificate by signing data during the handshake with the private key, and the client checks that signature with the public key.

## 36: What do notBefore and notAfter mean in a certificate?

These two fields are the start and end of the certificate's validity period. A client rejects the certificate if the current time is before notBefore or after notAfter. Expired certificates are one of the most common outages, so monitoring the notAfter date is a basic task.

## 37: What is HSTS?

HSTS, or HTTP Strict Transport Security, is a response header that tells the browser to use HTTPS only for that site. The browser remembers the rule for the time given in `max-age`. After the first HTTPS visit, the browser will turn any plain HTTP request into HTTPS before it leaves the device.

## 38: What does a browser check when it opens an HTTPS page?

The browser checks that the certificate chain leads to a trusted root, that the certificate is not expired, that the name in the URL is in the SAN list, and that the certificate has not been revoked, if revocation can be checked. It also checks Certificate Transparency logs and negotiates the TLS version and cipher suite. If any check fails, the browser shows an interstitial warning.

## 39: What is a cipher suite?

A cipher suite is a named set of algorithms used for a connection. In TLS 1.2, a suite named something like `ECDHE-RSA-AES128-GCM-SHA256` covers the key exchange, the signature, the encryption and the hash. In TLS 1.3, the cipher suite only covers encryption and hashing, such as `TLS_AES_128_GCM_SHA256`. Key exchange and signatures were moved out of the suite name.

## 40: How do you make an HTTPS server in Node.js?

Pass the private key and certificate to `https.createServer`. Set `minVersion` so that old protocols are refused.

```js
const https = require("node:https");
const fs = require("node:fs");

const server = https.createServer(
  {
    key: fs.readFileSync("/etc/ssl/private/example.key"),
    cert: fs.readFileSync("/etc/ssl/certs/example.crt"),
    minVersion: "TLSv1.2",
  },
  (req, res) => {
    res.end("hello over HTTPS");
  },
);

server.listen(443);
```

## 41: How do you look at a remote site's certificate with openssl?

Run `openssl s_client` with the host, port and SNI name. The `</dev/null` part stops the command from waiting for input.

```bash
openssl s_client -connect example.com:443 -servername example.com </dev/null
```

The output shows the certificate chain, the protocol, the cipher and a `Verify return code` line at the end. A code of `0 (ok)` means the chain checked out.

## 42: How do you check the expiry date of a certificate with openssl?

Pipe the server's certificate into `openssl x509` and ask for the dates.

```bash
openssl s_client -connect example.com:443 -servername example.com </dev/null 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates
```

The `notAfter` line shows when the certificate expires.

## 43: Why does HTTP redirect to HTTPS?

Plain HTTP traffic can be read and changed by anyone on the path, so sites should send visitors to HTTPS. A 301 or 308 redirect from port 80 to port 443 is the usual approach. Once the redirect is in place, add HSTS so that browsers skip the plain HTTP step next time.

## 44: What is mixed content?

Mixed content happens when a page loaded over HTTPS also loads resources over HTTP, such as scripts, styles or images. Browsers block active mixed content like scripts and stylesheets. Passive content like images may be upgraded to HTTPS or shown with a warning. Fix it by changing the URLs to HTTPS or using protocol-relative paths.

## 45: What is a wildcard certificate and what does it cover?

A wildcard certificate has a name like `*.example.com` in its SAN list. It covers one label below the wildcard, so `api.example.com` and `www.example.com` match. It does not cover `example.com` itself, and it does not cover `a.b.example.com`. A separate SAN entry is needed for the bare domain.

## 46: What is Let's Encrypt?

Let's Encrypt is a free, automated certificate authority run by the nonprofit Internet Security Research Group. It issues domain-validated certificates over ACME, so clients can get and renew certificates without manual steps. Its default certificates are valid for 90 days, and it also offers an opt-in six-day profile for short-lived certificates.

## 47: What is a certificate signing request?

A certificate signing request, or CSR, is a file that holds a public key and the identity the key should be issued for. It is signed with the private key, which proves the requester holds that key. You send the CSR to a CA, and the CA returns a signed certificate.

```bash
openssl req -new -newkey ec -pkeyopt ec_paramgen_curve:prime256v1 \
  -nodes -keyout example.key -out example.csr -subj "/CN=example.com"
```

## 48: What are the three levels of certificate validation?

Domain validation (DV) only checks that the requester controls the domain. Organization validation (OV) also checks the company behind the domain. Extended validation (EV) adds stricter checks on the legal entity. Browsers now treat DV, OV and EV the same way in the address bar, and most sites use DV certificates from Let's Encrypt or similar CAs.

## 49: Why do we use a port other than 443 for some HTTPS services?

HTTPS runs on any port, but 443 is the default, so the port is left out of the URL. Other ports, such as 8443, are common for admin consoles and internal services. The client must include the port in the URL, and the firewall must allow it. The certificate rules are the same on any port.

## 50: What happens at a high level during a TLS handshake?

The client sends a hello that lists what it supports, and the server replies with its choice of version and key share. Both sides then derive shared keys using Diffie-Hellman key exchange. The server proves its identity with its certificate and a signature. After that, the handshake finishes and application data is encrypted with the shared keys.

# Moderate Questions (51-100)

## 51: Walk through a TLS 1.3 full handshake.

The client sends ClientHello with supported versions, cipher suites, a key share for ECDHE and the SNI name. The server replies with ServerHello and its own key share, and from that point everything is encrypted. The server then sends EncryptedExtensions, its certificate, a CertificateVerify signature and a Finished message. The client checks the certificate and signature, sends its own Finished message, and application data can start. This takes one round trip (1-RTT) before the client can send its request.

## 52: What does the ClientHello contain?

ClientHello holds a random value, a session ID for compatibility, the cipher suites the client accepts, extensions like `supported_versions`, `supported_groups`, `key_share`, `signature_algorithms`, `server_name` (SNI) and `application_layer_protocol_negotiation` (ALPN). The key share is the client's ECDHE public value. Most of the handshake's negotiation happens through these extensions.

## 53: What is a key share and why does it matter?

A key share is the public value a side sends for an ECDHE exchange. Each side keeps its private value, and both sides can compute the same shared secret from the other's public value. TLS 1.3 sends the key share in the first message, which is why a full handshake takes only one round trip.

## 54: What is forward secrecy and why does TLS 1.3 require it?

Forward secrecy means that if the server's long-term private key leaks later, past recorded sessions stay safe. This is achieved by using a fresh ECDHE key pair for each connection and throwing it away after. TLS 1.3 removed static RSA key exchange, so every session has forward secrecy by design.

## 55: What is 0-RTT in TLS 1.3 and what is the risk?

0-RTT, or early data, lets a client send application data in its first flight when it has resumed a session before. It removes a round trip for repeat visits. The risk is replay: the same early data can be sent again by an attacker, and the server cannot tell the difference. Only idempotent requests, like plain GET requests without side effects, should be sent as early data.

## 56: How does session resumption work in TLS 1.3?

After a handshake, the server can send a session ticket that holds a pre-shared key. On the next connection, the client presents the ticket, and both sides skip the certificate check and prove they know the key. This is faster than a full handshake. Resumption does not give the server a new identity check, so it is the server's job to rotate ticket keys often.

## 57: What is SNI and why does a server need it?

Server Name Indication, or SNI, is an extension in ClientHello that tells the server which host name the client wants. A server with many domains on one IP address needs it to pick the right certificate before the handshake finishes. Without SNI, the server would not know which certificate to send. SNI is sent in plain text in TLS 1.2 and TLS 1.3, so it can be seen by network observers.

```js
const tls = require("node:tls");

const socket = tls.connect(
  {
    host: "203.0.113.5",
    port: 443,
    servername: "api.example.com", // sent as SNI
  },
  () => {
    console.log(socket.authorized, socket.authorizationError);
    socket.end();
  },
);
```

## 58: What is ALPN and how does HTTP/2 use it?

ALPN, or Application-Layer Protocol Negotiation, is a TLS extension where the client lists the protocols it speaks, such as `h2` and `http/1.1`. The server picks one, and that choice is confirmed inside the handshake. HTTP/2 is negotiated this way, so no extra round trip is needed to upgrade. HTTP/3 uses `h3` with QUIC.

## 59: How do you enable only TLS 1.3 on a Node.js server?

Set `minVersion` to `TLSv1.3`. The server will then refuse older clients during the handshake.

```js
const https = require("node:https");
const fs = require("node:fs");

https
  .createServer(
    {
      key: fs.readFileSync("/etc/ssl/private/example.key"),
      cert: fs.readFileSync("/etc/ssl/certs/example.crt"),
      minVersion: "TLSv1.3",
    },
    (req, res) => res.end("TLS 1.3 only"),
  )
  .listen(443);
```

Only do this if every client you serve supports TLS 1.3.

## 60: How do you check which TLS version a Node.js connection used?

Call `socket.getProtocol()` on the TLS socket after the connection opens. It returns a string such as `TLSv1.3`. Use `socket.getCipher()` to get the cipher suite name.

```js
const tls = require("node:tls");

const socket = tls.connect(
  { host: "example.com", port: 443, servername: "example.com" },
  () => {
    console.log(socket.getProtocol()); // 'TLSv1.3'
    console.log(socket.getCipher().name); // e.g. 'TLS_AES_128_GCM_SHA256'
    socket.end();
  },
);
```

## 61: What does rejectUnauthorized do, and why should you not turn it off in production?

`rejectUnauthorized` controls whether the client refuses a server whose certificate fails verification. It is true by default for `https` and `tls` in Node.js. Setting it to false turns off the chain and name checks, so the connection can be intercepted by anyone with a fake certificate. People sometimes disable it while debugging and forget to turn it back on.

## 62: How do you trust a private CA in Node.js?

There are two ways. Set the environment variable `NODE_EXTRA_CA_CERTS` to a PEM file, which adds certificates to the default trust list for the whole process. Or pass the `ca` option to the request, which replaces the default list for that connection.

```js
const https = require("node:https");
const fs = require("node:fs");

const req = https.get(
  "https://internal.example.net/health",
  {
    ca: fs.readFileSync("/etc/ssl/internal-ca.pem"),
  },
  (res) => {
    console.log(res.statusCode);
    res.resume();
  },
);

req.on("error", console.error);
```

The `NODE_EXTRA_CA_CERTS` route is safer for most apps because it keeps the public roots too.

## 63: What do the cert and key options in https.createServer hold?

`key` holds the private key in PEM format. `cert` holds the server certificate in PEM format. If you have intermediate certificates, append them to the same `cert` value, with the leaf first and the intermediate after it. Node does not fetch missing intermediates for you.

## 64: How is a certificate chain verified?

The client starts at the leaf and checks that each certificate's signature is valid under the next certificate's public key. It repeats this until it reaches a certificate in its trust store. Along the way it checks validity dates, basic constraints (that intermediates are allowed to sign), key usage and name matching. Revocation checks come next, if enabled.

## 65: What is a missing intermediate certificate error and how do you fix it?

Node.js may show `unable to get local issuer certificate` with the code `UNABLE_TO_GET_ISSUER_CERT_LOCALLY`. Browsers often fill in the missing intermediate on their own, so the site looks fine in Chrome while API clients fail. The fix is to send the full chain from the server, usually by using the bundle file that the CA provides, with the leaf first.

## 66: What is certificate pinning and is it still used?

Certificate pinning means an app accepts only specific keys or certificates for a host, instead of any certificate signed by a trusted CA. HTTP Public Key Pinning (HPKP) was a browser feature for this, but Chrome removed it in 2018 because a bad pin could lock out a site. Pinning is still used in some mobile apps, but it needs backup pins and a plan for rotation.

## 67: What is OCSP stapling?

OCSP stapling lets the server include a signed, time-limited revocation status for its own certificate in the handshake. The client does not have to contact the CA, which speeds things up and protects privacy. Let's Encrypt stopped running OCSP responders in 2025, and its certificates no longer carry OCSP URLs, so stapling is no longer useful for those certificates.

## 68: What is a certificate revocation list?

A CRL is a signed list of certificate serial numbers that a CA has revoked. Clients download it at intervals and check the serial numbers. CRLs can get large and are often stale, so browsers rely on their own short lists or on short certificate lifetimes instead.

## 69: What is Certificate Transparency?

Certificate Transparency (CT) is a system where CAs must publish every certificate they issue to public logs. Logs return signed certificate timestamps (SCTs), and browsers require them before trusting a certificate. Domain owners can monitor the logs to see if a certificate was issued for their name without permission. Services like crt.sh make the logs searchable.

## 70: How do you send HSTS from a Node.js server?

Set the `Strict-Transport-Security` header on HTTPS responses. A common value is `max-age=31536000; includeSubDomains; preload`. The `preload` token is only a request. The site still has to be submitted to the HSTS preload list.

```js
const https = require("node:https");
const fs = require("node:fs");

https
  .createServer(
    {
      key: fs.readFileSync("/etc/ssl/private/example.key"),
      cert: fs.readFileSync("/etc/ssl/certs/example.crt"),
    },
    (req, res) => {
      res.setHeader(
        "Strict-Transport-Security",
        "max-age=31536000; includeSubDomains; preload",
      );
      res.end("ok");
    },
  )
  .listen(443);
```

## 71: What is the HSTS preload list and what are the risks?

The preload list is a list built into major browsers that forces HTTPS for listed domains before the first visit. To be accepted, a site must serve HSTS with a max-age of at least one year, include subdomains, and have the preload token. The risk is that removal takes months, and every subdomain must support HTTPS, so an unused HTTP-only subdomain can break things.

## 72: What is mutual TLS (mTLS)?

Mutual TLS means both the client and the server present certificates during the handshake. The server checks the client's certificate against a trusted CA, and the client checks the server's. It is common for service-to-service traffic, for APIs that need strong client identity, and for zero-trust networks.

## 73: How do you require client certificates in Node.js?

Set `requestCert` to true and provide the CA that signed the client certificates. With `rejectUnauthorized` set to true, the handshake fails for clients without a valid certificate.

```js
const https = require("node:https");
const fs = require("node:fs");

const server = https.createServer(
  {
    key: fs.readFileSync("/etc/ssl/private/example.key"),
    cert: fs.readFileSync("/etc/ssl/certs/example.crt"),
    ca: fs.readFileSync("/etc/ssl/client-ca.pem"),
    requestCert: true,
    rejectUnauthorized: true,
  },
  (req, res) => {
    const peer = req.socket.getPeerCertificate();
    res.end(`hello ${peer.subject.CN}`);
  },
);

server.listen(443);
```

## 74: What is ACME?

ACME (Automatic Certificate Management Environment, RFC 8555) is the protocol that lets a client ask a CA for a certificate and prove control of the names in it. The client creates an account, places an order for names, completes a challenge for each name, and then sends a CSR to get the certificate. Certbot, acme.sh and cert-manager are all ACME clients.

## 75: How does the HTTP-01 challenge work?

The CA gives the client a token, and the client serves a file containing a key authorization at `/.well-known/acme-challenge/<token>` on port 80. The CA then fetches that URL from several network locations. If the response matches, the domain is validated. HTTP-01 does not work for wildcard certificates, and the port must be reachable from the internet.

## 76: How does the DNS-01 challenge work and when should you use it?

The client creates a TXT record at `_acme-challenge.example.com` with a value derived from the challenge. The CA then queries DNS for that record. DNS-01 is the only challenge type that works for wildcard certificates. It is also useful when the server is not reachable from the internet, but it needs API access to the DNS provider.

## 77: What is TLS-ALPN-01?

TLS-ALPN-01 (RFC 8737) is a challenge that uses port 443. The CA connects with the ALPN value `acme-tls/1`, and the server replies with a special self-signed certificate that holds the challenge value. It is useful when port 80 is blocked but 443 is open.

## 78: How do you renew certificates automatically?

Run an ACME client on a timer, such as a systemd timer or cron job, and let it renew when the certificate is close to expiring. Let's Encrypt suggests renewing when 30 days are left on a 90-day certificate. After a renewal, reload the server so it reads the new files. Also alert on failure, because renewal failures often go unnoticed until expiry.

## 79: What are the current maximum certificate lifetimes for public TLS certificates?

The CA/Browser Forum ballot SC-081 reduces the maximum lifetime in steps. Since March 15, 2026, the maximum is 200 days. From March 15, 2027, it drops to 100 days, and from March 15, 2029, it drops to 47 days. Let's Encrypt has said it will reduce its standard lifetimes to 45 days by February 2028.

## 80: Why are certificate lifetimes getting shorter?

Short lifetimes limit the damage from a key leak or misissuance, because a stolen certificate stops being useful sooner. They also make revocation less necessary, since weak revocation checks have been a long-standing problem. Shorter lifetimes only work well with automation, so they push teams to use ACME clients and monitoring instead of manual renewals.

## 81: What TTL should you use before a DNS migration?

Lower the TTL a day or more before the change, so old cached answers expire quickly. Once the migration is done and stable, raise the TTL again. Many teams lower TTL to 300 seconds a few days ahead of the cutover. Keep in mind that some resolvers ignore very low TTL values.

## 82: What is DNS propagation?

DNS propagation is a loose term for the time it takes for a change to be seen everywhere. In practice, the change is live on the authoritative servers as soon as they update, and the rest of the world sees it when old cached answers expire. The delay depends on the old TTL, so "propagation" is really cache expiry.

## 83: What does dig +trace show?

`dig +trace` starts at the root and walks down the delegation chain, printing each step. It shows which servers answered at the root, the TLD and the authoritative level. It is useful for finding a broken delegation or a stale NS record.

```bash
dig +trace example.com
```

## 84: What is the difference between dig, host and nslookup?

`dig` is the most detailed tool and shows full responses, flags and TTLs, so it is the best choice for debugging. `host` gives a shorter answer that is easy to read. `nslookup` is available on Windows and is fine for quick checks, but its output varies across systems. On Linux and macOS, use `dig`.

## 85: How do you check a DNS server's answer for a specific record type?

Give the record type and the server to ask. Then look at the flags and the answer section.

```bash
dig @1.1.1.1 example.com MX
dig @ns1.example.com www.example.com A
```

If the answer is correct from the authoritative server but wrong from your resolver, the problem is probably in the cache.

## 86: How do you check a CAA record?

Ask for the CAA type on the domain. If there are no CAA records, any CA may issue, so an empty answer is not an error.

```bash
dig example.com CAA +short
```

## 87: How do you test a site before DNS points to it?

Use curl with `--resolve` to force the host name to a specific IP address for one request. The SNI and Host header still use the real name, so the certificate and routing are tested exactly as the browser would see them.

```bash
curl -v --resolve example.com:443:203.0.113.10 https://example.com/
```

## 88: How do you check a site's HSTS header?

Request the site with curl and print the response headers. Look for `strict-transport-security` in the output.

```bash
curl -sI https://example.com | grep -i strict-transport-security
```

## 89: What is a split-horizon DNS setup?

Split-horizon DNS gives different answers for the same name depending on who asks. Internal clients get a private IP address, and outside clients get a public one. It is common for internal services that share a domain with a public site. The usual risk is that the internal and external zones drift apart, and then a name works for some users and not others.

## 90: What is a CNAME-based CDN setup?

The site's name, such as `www.example.com`, is a CNAME that points to the CDN's host name. The CDN resolves that name to edge servers close to each user, and the CDN also serves the TLS certificate for the name. For the apex, providers use ALIAS or ANAME records, or CNAME flattening, because a CNAME is not allowed there.

## 91: How does a reverse proxy affect TLS?

With TLS termination, the reverse proxy holds the certificate and decrypts traffic, then sends plain HTTP to the app over a private network. The app must trust the proxy's headers, such as `X-Forwarded-Proto`, to know the original scheme. With TLS passthrough, the proxy forwards the encrypted bytes using SNI and never sees the plaintext.

## 92: What does X-Forwarded-Proto do and why must it be trusted carefully?

`X-Forwarded-Proto` tells the app whether the original request used HTTP or HTTPS, when a proxy has already handled TLS. Apps use it to build absolute URLs and to decide on secure cookies. Only the trusted proxy should set this header, so the app should accept it only from known proxy addresses. Otherwise a client could fake it. In Express, use `app.set('trust proxy', ...)` with the proxy's address.

## 93: How does cert-manager fit into Kubernetes?

cert-manager is a controller that runs ACME clients for you inside a cluster. You define a `Certificate` resource with the names you need, and cert-manager gets the certificate, stores it in a Kubernetes Secret and renews it before expiry. Ingress controllers read the Secret to serve HTTPS.

## 94: How does connection reuse save TLS handshakes in Node.js?

Use an `https.Agent` with `keepAlive: true`, so that connections stay open and get reused for later requests to the same host. Each reused connection skips the TCP and TLS handshake. The default global agent does not keep connections alive in older Node versions, so check which version you run and set the agent explicitly when it matters.

```js
const https = require("node:https");

const agent = new https.Agent({ keepAlive: true, maxSockets: 20 });

https.get("https://example.com/", { agent }, (res) => {
  console.log(res.statusCode);
  res.resume();
});
```

## 95: How do you serve several certificates on one HTTPS server in Node.js?

Use the `SNICallback` option. It is called with the requested host name, and you return the matching secure context. Build each context once with `tls.createSecureContext`, not on every handshake.

```js
const https = require("node:https");
const tls = require("node:tls");
const fs = require("node:fs");

const contexts = {
  "a.example.com": tls.createSecureContext({
    key: fs.readFileSync("/etc/ssl/a.key"),
    cert: fs.readFileSync("/etc/ssl/a.crt"),
  }),
  "b.example.com": tls.createSecureContext({
    key: fs.readFileSync("/etc/ssl/b.key"),
    cert: fs.readFileSync("/etc/ssl/b.crt"),
  }),
};

https
  .createServer(
    {
      SNICallback: (servername, cb) => {
        const ctx = contexts[servername];
        cb(ctx ? null : new Error(`no certificate for ${servername}`), ctx);
      },
    },
    (req, res) => res.end("ok"),
  )
  .listen(443);
```

## 96: What does ERR_TLS_CERT_ALTNAME_INVALID mean?

Node.js uses this code when the host name does not match the certificate's SAN list. Chrome shows a similar problem as `NET::ERR_CERT_COMMON_NAME_INVALID`. The fix is usually to get a certificate with the right names, or to connect to the name the certificate was issued for. Check the SAN list with `openssl x509 -noout -text`.

## 97: How do you check DNS and TLS for a new IP address after a server move?

Resolve the new IP with `curl --resolve`, then check the certificate and the response before changing DNS. Check that the certificate covers the right names, that the chain is complete, and that HSTS and redirects behave the same. Then lower the TTL and change the record.

## 98: What is the difference between a 301 and a 308 redirect for HTTPS?

Both are permanent redirects. A 301 may change a POST into a GET in some clients, while a 308 keeps the method the same. Both work for HTTP to HTTPS redirects. The key point for HTTPS is that the redirect should go to the HTTPS URL, and HSTS should be sent on the HTTPS response, not the redirect.

## 99: How do you test a DNS change safely?

Query the new authoritative servers directly before the change goes live, using `dig @ns1.provider.net`. Check the records, the TTL and any CAA records. Use curl `--resolve` to test the site with the new IP. Then change the public records and watch for old answers using `dig` against public resolvers.

## 100: How do you check that a TLS server is using a valid chain from outside?

Run `openssl s_client` with `-verify_return_error` and `-servername`. A non-zero exit code means verification failed. This is a quick way to test from a jump host or a CI job.

```bash
openssl s_client -connect example.com:443 -servername example.com \
  -verify_return_error </dev/null
echo "exit code: $?"
```

# Advanced Questions (101-150)

## 101: Walk through the TLS 1.3 key schedule.

The key schedule is a chain of HKDF steps. It starts with an early secret made from the pre-shared key, or zeros if there is none. The handshake secret is derived by mixing in the ECDHE shared secret. The master secret comes from the handshake secret. Each stage produces separate traffic secrets for the client and server, for handshake messages and for application data. Mixing in the transcript hash at each step binds the keys to the exact messages both sides saw.

## 102: What is a HelloRetryRequest?

When the client's key share uses a group the server does not accept, or the client sent no key share, the server replies with a HelloRetryRequest. It names a group the server wants, and the client sends a new ClientHello with a key share for that group. This adds one round trip to the handshake. Clients can avoid it by guessing well, but that means sending more key shares, which costs bandwidth.

## 103: What is the downgrade protection in TLS 1.3?

The server puts a fixed sentinel value in the last eight bytes of its random field when it negotiates TLS 1.2 or lower, even if the client supports 1.3. A TLS 1.3 client that sees this sentinel knows someone forced a downgrade and aborts. This stops an attacker from pushing both sides to an older protocol that has known weaknesses.

## 104: What is Encrypted Client Hello and why does it exist?

SNI is sent in plain text, so anyone on the network can see which site a user is visiting, even when the rest of the traffic is encrypted. Encrypted Client Hello (ECH) fixes this by encrypting the inner ClientHello, including the real SNI, with a public key that the server publishes in DNS. The outer ClientHello carries a generic public name. ECH needs support on both client and server, and it is being rolled out in browsers and CDNs.

## 105: How does the HTTPS DNS record help connection setup?

The HTTPS resource record (defined in RFC 9460 as part of SVCB) lets a name publish service parameters in DNS. It can list ALPN protocols, such as h2 or h3, the IP hints for the server, and the ECH configuration. A browser that reads this record can skip the plain HTTP step, start a QUIC connection directly, and save round trips. The record is queried at the same time as the A and AAAA records.

## 106: What is the risk of 0-RTT data in a load balanced setup?

0-RTT tickets are only protected against replay if the server remembers which tickets it has already accepted. Servers spread across many machines do not share that memory by default, so a replayed request may be accepted on a different machine. Teams either turn off early data, limit it to safe methods, or use a shared replay cache with a time window.

## 107: How should session ticket keys be managed?

The server encrypts session tickets with a ticket key. Anyone who gets that key can decrypt the sessions the tickets protect, which undoes forward secrecy for those sessions. Rotate ticket keys on a schedule, such as every day, keep a few old keys to decrypt recent tickets, and share the keys across the fleet only over a secure channel. Keeping a single key for months is a common mistake.

## 108: What does a CAA record with iodef and issuewild do?

The iodef tag names an address or URL where a CA should report a request that breaks the CAA policy. The issuewild tag controls which CAs may issue wildcard certificates, and it overrides the issue tag for wildcards. A record like `0 issuewild ";"` forbids all wildcard issuance. CAs must check CAA at issuance time and at renewal, so changes take effect for the next order.

## 109: How does DNSSEC create a chain of trust?

Each zone signs its records with a zone signing key (ZSK), and the key-signing key (KSK) signs the ZSK. The parent zone holds a DS record that is a hash of the child's KSK. This forms a chain from the root trust anchor, which resolvers ship with, down to the domain. A validating resolver checks each signature and each DS link. If a check fails, it returns SERVFAIL rather than the bad answer.

## 110: What do RRSIG, DNSKEY, DS and NSEC records do?

RRSIG holds a signature over a set of records of one type. DNSKEY publishes the public keys used to check those signatures. DS, in the parent zone, is the hash that links to a child's key. NSEC or NSEC3 proves that a name does not exist. NSEC lists the next name in the zone, which reveals all names. NSEC3 hashes the names to make zone walking harder.

## 111: What is the difference between NSEC and NSEC3?

NSEC proves a name is missing by giving the next existing name in sorted order, so anyone can walk the zone and list every host name. NSEC3 gives hashed names instead, so the attacker can only learn hashes and must guess names offline. NSEC3 uses more CPU and has some extra options, but it is the usual choice for zones that need some privacy. Both work for validation.

## 112: How do you check DNSSEC from the command line?

Ask for the DNSSEC records with `dig +dnssec`, and check the `ad` flag in the response, which means the resolver validated the answer. The `delv` tool validates on its own, starting from the root trust anchor, and is useful when you want to test a zone without trusting a resolver.

```bash
dig +dnssec example.com A
delv @1.1.1.1 example.com A +rtrace
```

## 113: What causes a DNSSEC outage and how do you prevent it?

The most common cause is a DS record in the parent that no longer matches the child's KSK, or signatures that have expired. Both make validating resolvers return SERVFAIL for the whole domain. Prevent it by using the DS record from the provider's tooling, rolling keys with the published timing, and checking signature expiry dates. Before you turn DNSSEC off, remove the DS record at the parent first and wait for it to expire from caches.

## 114: What is a KSK and ZSK rollover?

A ZSK rollover is usually done with a pre-publish step: publish the new key, wait for the old signatures to age out, then switch signing to the new key. A KSK rollover is harder because the DS record in the parent must change too. The double-DS method publishes both old and new DS records for a while. Timing depends on the longest TTL in the chain, so rollovers are planned weeks ahead.

## 115: What DNSSEC algorithms are recommended now?

ECDSA P-256 (algorithm 13) and Ed25519 (algorithm 15) are the common choices. They give smaller signatures and faster checks than RSA. RSA with SHA-1 is deprecated, and RSA-SHA256 still works but is larger. Pick an algorithm that your DNS provider supports and that the registry accepts for DS records.

## 116: Why is DNSSEC not used by every site?

DNSSEC adds key management work, larger responses that can cause fragmentation, and risk of outages from misconfiguration. It also does not encrypt anything, so it does not protect privacy. Many registrars and hosts support it, but adoption has stayed lower than hoped. For most sites, the benefit is real but has to be weighed against the operational risk.

## 117: How does DNS cache poisoning work and what stops it?

An attacker sends forged responses to a resolver and tries to match the transaction ID and the query. In the Kaminsky attack, the attacker asks for random names under a domain, so the resolver cannot cache an answer for them and keeps trying. Source port randomization makes the attack much harder, since the attacker must guess both the 16-bit ID and the port. DNSSEC is the complete fix because it signs the answers.

## 118: What are DNS cookies?

DNS cookies (RFC 7873) add a client-generated value to each query and a server-generated value to the response. A server that sees a valid cookie from a client knows the client is not spoofing its address. This protects against some amplification and spoofing attacks without the cost of DNSSEC. Support is spreading across resolvers and authoritative servers.

## 119: What are DNS over HTTPS, DNS over TLS and DNS over QUIC?

All three send DNS queries over an encrypted channel so that the network cannot read or change them. DNS over TLS (DoT) uses TLS on port 853. DNS over HTTPS (DoH) sends queries as HTTP requests on port 443, so it blends in with web traffic. DNS over QUIC (DoQ) uses QUIC on port 853. They protect privacy against the local network, but the resolver still sees every query.

## 120: What are the trade-offs of DoH in a company network?

DoH from a browser can bypass the company's DNS filtering and logging, since the traffic goes to a public resolver on port 443. IT teams often handle this by blocking known DoH endpoints, by setting a policy in the browser that points it to the internal resolver, or by running their own DoH server. For a web developer, the lesson is that DNS results can differ depending on the client's resolver.

## 121: What is DNS rebinding and how do you defend against it?

DNS rebinding is an attack where a site's name first resolves to a public IP, and then, after a short TTL, resolves to a private address like 127.0.0.1 or 10.0.0.5. The browser then sends requests from the page to the internal network under the attacker's origin. Defenses include checking the Host header on internal servers, refusing private addresses in the resolver for public names, and binding internal services to specific host names.

## 122: What is the difference between an anycast IP address and unicast?

A unicast address is assigned to one host. An anycast address is announced from many places, and routing sends each user to the nearest one. DNS root servers and most CDNs use anycast. The effect on DNS is that the same name can give different results depending on the location of the resolver, and failover happens through routing rather than DNS.

## 123: How does GeoDNS work and what is EDNS Client Subnet?

GeoDNS returns different IP addresses for the same name based on where the query seems to come from. The resolver's IP is usually the only clue, which may be far from the real user. EDNS Client Subnet (ECS) lets the resolver send a prefix of the user's IP to the authoritative server, so the answer is closer to the right location. ECS trades some privacy for accuracy.

## 124: What are the risks of an ALIAS or CNAME flattening record at the apex?

ALIAS records are resolved by the DNS provider and returned as A records, so they behave like apex records without breaking the CNAME rule. The risk is that the provider caches the target's address, and changes at the target may take longer to show up. Also, the provider controls the answer, so a mistake in its setup can break the apex. Check that the TTL and the health of the target match what you expect.

## 125: What is subdomain takeover through dangling DNS?

A dangling DNS record points to a service that the owner has deleted, such as a cloud bucket, a hosting account or a CDN name. An attacker who claims that resource can then serve content under the company's domain. This can lead to phishing, cookie theft and bypassing CSP rules. The fix is to delete DNS records when you delete the service, and to scan for CNAMEs that point to unclaimed names.

## 126: How do zone transfers work and when should they be restricted?

AXFR copies a whole zone from a primary to a secondary server. IXFR copies only the changes since a serial number. Zone transfers run over TCP. Restrict them to known secondary servers using ACLs or TSIG keys, because a full transfer lists every record in the zone, which helps attackers map a network. Public zone transfer on a zone with secrets is a known misconfiguration.

## 127: How does DNS-based load balancing differ from a proper load balancer?

DNS load balancing returns several A records or rotates them, so clients pick among them. It does not know which server is healthy, and clients cache the answer for the TTL, so failover is slow and uneven. A real load balancer sits in front of the servers, checks their health and routes each connection. DNS can still be used for global routing, with health checks in the DNS provider to remove bad records.

## 128: What is Happy Eyeballs?

Happy Eyeballs (RFC 8305) is an algorithm that lets clients try IPv6 and IPv4 at the same time. If IPv6 does not connect within a short delay, around 250 milliseconds, the client starts IPv4 as well and uses whichever connects first. It avoids long waits on broken IPv6 routes. Node.js has this in `net.connect` with the `autoSelectFamily` option.

```js
const net = require("node:net");

const socket = net.connect({
  host: "example.com",
  port: 443,
  autoSelectFamily: true,
});

socket.on("connect", () => {
  console.log("connected to", socket.remoteAddress);
  socket.end();
});
```

## 129: How does a certificate get revoked and what works best today?

A CA can revoke a certificate for key compromise or misissuance, and the reason is recorded in the CRL or the OCSP response. In practice, browsers rarely check revocation online now. Chrome uses its own list of revoked certificates pushed through CRLSets, which covers only a small subset. The strongest approach today is short certificate lifetimes plus automation, so that a key leak becomes a problem for a short time.

## 130: What is key compromise and what should you do after one?

A key compromise means someone other than the owner has the private key. Revoke the certificate through the CA, issue a new key pair, and deploy the new certificate. Then check any systems that used the old key, rotate other secrets that were on the same machine, and review the logs. Monitoring CT logs can show whether anyone has issued certificates for the domain without permission.

## 131: What is the ACME Renewal Information extension?

ACME Renewal Information (ARI) lets the CA tell the client when it suggests renewing a certificate, using a window of time. This helps when the CA must revoke or replace certificates for a security reason, because clients can renew early without guessing. Clients check the ARI endpoint on a schedule and renew when the window opens. Not every CA supports it yet, so keep a normal renewal timer as well.

## 132: What are the ACME rate limits and how do you avoid hitting them?

Let's Encrypt and other CAs limit how many certificates and failed validations a domain can get in a time window. Reusing a valid certificate, renewing only when needed, and testing against the staging environment all help. Use the staging endpoint for all test runs, because its limits are much looser. Failed challenges count against you, so fix DNS and firewall problems before retrying.

## 133: How should an ACME account key be handled?

The ACME account key identifies the client to the CA, and it signs every request. It is not the same as the certificate's private key. Store it with the same care as other secrets, and do not reuse it across unrelated services. If it leaks, an attacker can order certificates for names the account controls, so revoke the account and create a new one.

## 134: How do certificate lifetime cuts change operations?

With a 200-day limit in effect since March 2026, and 100 days from March 2027, manual renewal once or twice a year is no longer enough. Teams need automated issuance, monitoring of expiry dates, and deployment tooling that reloads servers without downtime. Any system that cannot renew automatically, such as a device with a fixed certificate, must be found and fixed before the limit is reached. Plan for 47-day certificates from March 2029.

## 135: How does a service mesh use mTLS?

A mesh such as Istio or Linkerd runs a sidecar proxy next to each service. A certificate authority inside the mesh issues each workload a short-lived identity, often a SPIFFE ID in the SAN field. The proxies do the mTLS handshake, so application code does not need to change. The mesh rotates the certificates automatically, which keeps lifetimes short.

## 136: What is SPIFFE and how does it relate to TLS certificates?

SPIFFE defines a workload identity as a URI, such as `spiffe://example.org/ns/prod/sa/api`, that is placed in the SAN field of an X.509 certificate. Services use these identities to decide who they trust. SPIFFE also defines how workloads get and rotate certificates. Using identity in the certificate, rather than IP addresses, fits well with dynamic cloud networks.

## 137: What is a certificate's Extended Key Usage and why does it matter?

The Extended Key Usage (EKU) field says what the certificate may be used for, such as server authentication or client authentication. A client may reject a certificate whose EKU does not match the use. Let's Encrypt removed the client authentication EKU from its default profile in 2026, so a client that needs client certificates must use a profile that still includes it, or use a different CA. Check the EKU before you rely on a certificate for mTLS.

## 138: How do you debug a TLS handshake step by step?

Start with `openssl s_client` and the `-debug` or `-msg` option to see each handshake message. Use `-tls1_3` or `-tls1_2` to force the version, and `-CAfile` to test the trust store. For captured traffic, set `SSLKEYLOGFILE` so that Wireshark can decrypt TLS 1.3 sessions. Node.js also honors `SSLKEYLOGFILE` for its TLS sockets.

```bash
openssl s_client -connect example.com:443 -servername example.com -tls1_3 -msg </dev/null
SSLKEYLOGFILE=/tmp/keys.log node app.js
```

Keep key log files private, because they let anyone decrypt the captured traffic.

## 139: How do you check OCSP stapling from the command line?

Request a status with the `-status` option of `openssl s_client`. The output includes the OCSP response if the server sent one. The server must be set up to staple, and Let's Encrypt certificates no longer carry an OCSP URL, so the stapled response will be missing on those certificates.

```bash
openssl s_client -connect example.com:443 -servername example.com -status </dev/null 2>/dev/null \
  | grep -A3 "OCSP response"
```

## 140: What is post-quantum key exchange in TLS and how does it show up?

Modern clients offer a hybrid key exchange, such as X25519MLKEM768, that combines classic ECDHE with a post-quantum ML-KEM key. The handshake is secure if either part holds. The key shares are larger, so the ClientHello grows and may need more than one packet. Servers that support it can negotiate it with no change to the certificate, since the signature part is still classic.

## 141: How does certificate compression help the handshake?

Certificates can be large, especially with long chains and post-quantum signatures. RFC 8879 lets the server send its certificate chain compressed, when the client advertises support for an algorithm such as brotli. This cuts the bytes sent in the handshake, which helps when the congestion window is small. Shorter chains and fewer intermediates have the same effect.

## 142: How do you find out why a certificate check failed in Node.js?

Read the `err.code` and `err.message` from the error event. Codes such as `CERT_HAS_EXPIRED`, `SELF_SIGNED_CERT_IN_CHAIN`, `UNABLE_TO_VERIFY_LEAF_SIGNATURE` and `ERR_TLS_CERT_ALTNAME_INVALID` each point to a different problem. Log them, but do not log the private key or the full request. Check the chain with `openssl s_client -showcerts` to compare what the server sends.

## 143: What is the risk of turning on TLS session tickets across a CDN and a data center?

Session tickets let a client resume without a full handshake, and they must be decrypted by any server in the pool that receives the next request. If the ticket keys differ across servers, resumption fails and the client falls back to a full handshake. If the keys are shared, a leaked key affects every server. Teams weigh the speed gain against the key sharing risk and the forward secrecy limit.

## 144: How does certificate pinning interact with short certificate lifetimes?

A pin to a specific certificate breaks when the certificate renews, so it works badly with short lifetimes. Pinning to the public key is more stable, because the key can stay the same across renewals if the CA reuses the key. Even then, plan a backup key and a rotation process. For most web apps, skip pinning and rely on the CA system and CT logs.

## 145: What are the main signals in a Certificate Transparency monitor?

A monitor watches CT logs for new certificates that match your domain name, including wildcards and subdomains. It alerts on unknown issuers, on certificates that were not created by your own tooling, and on certificates for names you do not use. This is a good way to catch misissuance or a stolen account at a CA. Use monitors that read all the major logs, since a certificate may appear in only some of them.

## 146: How do you test DNS and TLS behavior under failure in a staging environment?

Create a staging zone with the same TTLs and record types as production. Use a second resolver to watch how caches behave during a change. Break one authoritative server on purpose to test failover, and expire a certificate in staging to see what the alerts do. Run the same checks as CI, such as `dig` checks, certificate expiry checks and an end-to-end curl with `--resolve`.

## 147: How do you choose between ECDSA and RSA for a TLS server certificate?

ECDSA with P-256 gives small keys, small signatures and fast handshakes, and it is supported by all modern browsers. RSA 2048 keys are older and work with very old clients. Many servers use ECDSA for the main certificate and keep RSA as a fallback. The choice affects the size of the handshake, so measure it when latency matters.

## 148: What should be in the SAN list when a certificate is for an IP address?

Put the IP address in the SAN as an IP address entry, not as a DNS name. Clients match IP addresses against this entry, so a DNS entry for the same digits will not match. Let's Encrypt only issues IP certificates as short-lived ones, and it needs the server to be reachable on the address during validation. Check the SAN type with `openssl x509 -noout -text`.

## 149: How do you design a DNS and TLS setup for a zero downtime cutover?

Lower the TTL in advance, and make sure the new server has a valid certificate for every name before the change. Run both the old and new servers for the time it takes for old caches to expire. Keep the same HSTS and redirect rules on both. After the cutover, watch error rates and certificate logs, then raise the TTL again. Do not remove the old server until the old TTL has passed.

## 150: How would you investigate a report that some users cannot reach your site over HTTPS?

Start by collecting the user's resolver, network, OS and browser details, since failures may depend on them. Check DNS from several public resolvers and with `dig +trace`, looking for stale answers or a broken delegation. Check the certificate chain from outside with `openssl s_client`, and look at the expiry date and the CAA records. Check whether some users use a DoH resolver, a corporate proxy or an old TLS version. Compare the logs from the server with the handshake failures the user sees, and fix the one layer that differs.
