# Cryptography Basics (Hashing, Encryption, Signing) Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The code examples use Node.js, with the `node:crypto` module and the Web Crypto API (`globalThis.crypto`) that ship with Node.js 20 and later. The answers focus on what developers need to use cryptography safely, not on the math behind it.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is cryptography?](#1-what-is-cryptography)
- [2: What is the difference between encryption and hashing?](#2-what-is-the-difference-between-encryption-and-hashing)
- [3: What is a hash function?](#3-what-is-a-hash-function)
- [4: What are some common hash algorithms?](#4-what-are-some-common-hash-algorithms)
- [5: Is MD5 safe to use?](#5-is-md5-safe-to-use)
- [6: What is a checksum, and is it the same as a secure hash?](#6-what-is-a-checksum-and-is-it-the-same-as-a-secure-hash)
- [7: What is encryption at rest and encryption in transit?](#7-what-is-encryption-at-rest-and-encryption-in-transit)
- [8: What is a symmetric key?](#8-what-is-a-symmetric-key)
- [9: What is an asymmetric key pair?](#9-what-is-an-asymmetric-key-pair)
- [10: What is AES?](#10-what-is-aes)
- [11: What does AES-GCM give you?](#11-what-does-aes-gcm-give-you)
- [12: What is a digital signature?](#12-what-is-a-digital-signature)
- [13: What is a MAC?](#13-what-is-a-mac)
- [14: What is HMAC?](#14-what-is-hmac)
- [15: Why is a plain hash not enough to check a message?](#15-why-is-a-plain-hash-not-enough-to-check-a-message)
- [16: What is a salt?](#16-what-is-a-salt)
- [17: How do you hash a password?](#17-how-do-you-hash-a-password)
- [18: Why are fast hashes bad for passwords?](#18-why-are-fast-hashes-bad-for-passwords)
- [19: What is Argon2?](#19-what-is-argon2)
- [20: What is bcrypt, and what is its main limit?](#20-what-is-bcrypt-and-what-is-its-main-limit)
- [21: How do you check a password against a stored hash?](#21-how-do-you-check-a-password-against-a-stored-hash)
- [22: What is a key derivation function?](#22-what-is-a-key-derivation-function)
- [23: What is randomness used for in cryptography?](#23-what-is-randomness-used-for-in-cryptography)
- [24: How do you generate secure random bytes in Node.js?](#24-how-do-you-generate-secure-random-bytes-in-nodejs)
- [25: What is an IV or nonce?](#25-what-is-an-iv-or-nonce)
- [26: Is base64 encryption?](#26-is-base64-encryption)
- [27: What is the difference between hex, base64 and base64url?](#27-what-is-the-difference-between-hex-base64-and-base64url)
- [28: What is a signature, compared with a MAC?](#28-what-is-a-signature-compared-with-a-mac)
- [29: What is Ed25519?](#29-what-is-ed25519)
- [30: How do you sign and verify data with Ed25519 in Node.js?](#30-how-do-you-sign-and-verify-data-with-ed25519-in-nodejs)
- [31: What is RSA used for?](#31-what-is-rsa-used-for)
- [32: What is elliptic curve cryptography (ECC)?](#32-what-is-elliptic-curve-cryptography-ecc)
- [33: What is ECDSA?](#33-what-is-ecdsa)
- [34: How do you make an ECDSA P-256 key pair in Node.js?](#34-how-do-you-make-an-ecdsa-p-256-key-pair-in-nodejs)
- [35: What is RSA-OAEP?](#35-what-is-rsa-oaep)
- [36: What is RSA-PSS?](#36-what-is-rsa-pss)
- [37: What is the difference between signing and encrypting?](#37-what-is-the-difference-between-signing-and-encrypting)
- [38: What is a key exchange?](#38-what-is-a-key-exchange)
- [39: What is Diffie-Hellman?](#39-what-is-diffie-hellman)
- [40: What is X25519?](#40-what-is-x25519)
- [41: What is a TLS certificate?](#41-what-is-a-tls-certificate)
- [42: What is TLS and what does it protect?](#42-what-is-tls-and-what-does-it-protect)
- [43: What is a certificate authority?](#43-what-is-a-certificate-authority)
- [44: What is ECB mode and why is it bad?](#44-what-is-ecb-mode-and-why-is-it-bad)
- [45: What is CBC mode and what is the problem with it?](#45-what-is-cbc-mode-and-what-is-the-problem-with-it)
- [46: What is a padding oracle attack?](#46-what-is-a-padding-oracle-attack)
- [47: What is Node.js's built-in way to list available ciphers?](#47-what-is-nodejss-built-in-way-to-list-available-ciphers)
- [48: What is a timing attack?](#48-what-is-a-timing-attack)
- [49: What is a JWT and is it encrypted?](#49-what-is-a-jwt-and-is-it-encrypted)
- [50: Why should you not use Math.random for tokens?](#50-why-should-you-not-use-mathrandom-for-tokens)

### Moderate Questions (51-100)

- [51: What goes wrong if you reuse an IV with AES-GCM?](#51-what-goes-wrong-if-you-reuse-an-iv-with-aes-gcm)
- [52: How do you encrypt and decrypt with AES-256-GCM in Node.js?](#52-how-do-you-encrypt-and-decrypt-with-aes-256-gcm-in-nodejs)
- [53: How do you encrypt with AES-GCM using the Web Crypto API?](#53-how-do-you-encrypt-with-aes-gcm-using-the-web-crypto-api)
- [54: What is additional authenticated data (AAD) in AES-GCM?](#54-what-is-additional-authenticated-data-aad-in-aes-gcm)
- [55: How do you hash a password with scrypt in Node.js?](#55-how-do-you-hash-a-password-with-scrypt-in-nodejs)
- [56: What cost settings should you use for password hashing?](#56-what-cost-settings-should-you-use-for-password-hashing)
- [57: How do you use bcrypt in Node.js?](#57-how-do-you-use-bcrypt-in-nodejs)
- [58: What is a pepper, and how is it different from a salt?](#58-what-is-a-pepper-and-how-is-it-different-from-a-salt)
- [59: How do you upgrade old password hashes when the settings change?](#59-how-do-you-upgrade-old-password-hashes-when-the-settings-change)
- [60: What is HKDF, and when do you use it?](#60-what-is-hkdf-and-when-do-you-use-it)
- [61: How do you sign a request with HMAC using Web Crypto?](#61-how-do-you-sign-a-request-with-hmac-using-web-crypto)
- [62: How do you create and verify an ECDSA signature with Web Crypto?](#62-how-do-you-create-and-verify-an-ecdsa-signature-with-web-crypto)
- [63: How does ECDH key agreement work in Web Crypto?](#63-how-does-ecdh-key-agreement-work-in-web-crypto)
- [64: How do you hash a large file without loading it into memory?](#64-how-do-you-hash-a-large-file-without-loading-it-into-memory)
- [65: What is a non-extractable key in Web Crypto?](#65-what-is-a-non-extractable-key-in-web-crypto)
- [66: What is JWT algorithm confusion, and how do you prevent it?](#66-what-is-jwt-algorithm-confusion-and-how-do-you-prevent-it)
- [67: How do you rotate signing keys?](#67-how-do-you-rotate-signing-keys)
- [68: What is envelope encryption?](#68-what-is-envelope-encryption)
- [69: Where should you keep master keys and secrets?](#69-where-should-you-keep-master-keys-and-secrets)
- [70: How do you verify a webhook signature safely?](#70-how-do-you-verify-a-webhook-signature-safely)
- [71: How do you sign JSON data reliably?](#71-how-do-you-sign-json-data-reliably)
- [72: What is the difference between node:crypto and Web Crypto?](#72-what-is-the-difference-between-nodecrypto-and-web-crypto)
- [73: What is the difference between PEM and DER?](#73-what-is-the-difference-between-pem-and-der)
- [74: How do you load a PEM key in Node.js?](#74-how-do-you-load-a-pem-key-in-nodejs)
- [75: What is mutual TLS (mTLS)?](#75-what-is-mutual-tls-mtls)
- [76: How do you sign data with RSA-PSS in Node.js?](#76-how-do-you-sign-data-with-rsa-pss-in-nodejs)
- [77: How do you encrypt a small secret with RSA-OAEP in Node.js?](#77-how-do-you-encrypt-a-small-secret-with-rsa-oaep-in-nodejs)
- [78: What is ChaCha20-Poly1305, and when do you use it instead of AES-GCM?](#78-what-is-chacha20-poly1305-and-when-do-you-use-it-instead-of-aes-gcm)
- [79: How do you use ChaCha20-Poly1305 in Node.js?](#79-how-do-you-use-chacha20-poly1305-in-nodejs)
- [80: How do you hash a password with Argon2id in Node.js?](#80-how-do-you-hash-a-password-with-argon2id-in-nodejs)
- [81: How should you store encrypted values in a database column?](#81-how-should-you-store-encrypted-values-in-a-database-column)
- [82: Why should encrypted data include a version number?](#82-why-should-encrypted-data-include-a-version-number)
- [83: What is forward secrecy?](#83-what-is-forward-secrecy)
- [84: How does TLS 1.3 set up keys for a connection?](#84-how-does-tls-13-set-up-keys-for-a-connection)
- [85: How do you encrypt a large file with a stream?](#85-how-do-you-encrypt-a-large-file-with-a-stream)
- [86: How does Node.js check a server certificate in a TLS client?](#86-how-does-nodejs-check-a-server-certificate-in-a-tls-client)
- [87: How do you start an HTTPS server in Node.js?](#87-how-do-you-start-an-https-server-in-nodejs)
- [88: Is certificate pinning still recommended?](#88-is-certificate-pinning-still-recommended)
- [89: How do you generate a random API key?](#89-how-do-you-generate-a-random-api-key)
- [90: How do you pick a random integer in a range without bias?](#90-how-do-you-pick-a-random-integer-in-a-range-without-bias)
- [91: What is a hash chain, and where is it used?](#91-what-is-a-hash-chain-and-where-is-it-used)
- [92: How should you store API keys in the database?](#92-how-should-you-store-api-keys-in-the-database)
- [93: How do you protect a cookie from tampering?](#93-how-do-you-protect-a-cookie-from-tampering)
- [94: What is a nonce in a request signing protocol?](#94-what-is-a-nonce-in-a-request-signing-protocol)
- [95: What does createSecretKey do, and why use it instead of a raw Buffer?](#95-what-does-createsecretkey-do-and-why-use-it-instead-of-a-raw-buffer)
- [96: How do you generate a symmetric key in Node.js?](#96-how-do-you-generate-a-symmetric-key-in-nodejs)
- [97: How should you report decryption errors to users?](#97-how-should-you-report-decryption-errors-to-users)
- [98: What is hybrid encryption?](#98-what-is-hybrid-encryption)
- [99: How does a KMS encrypt data keys?](#99-how-does-a-kms-encrypt-data-keys)
- [100: Why is deterministic encryption a risk?](#100-why-is-deterministic-encryption-a-risk)

### Advanced Questions (101-150)

- [101: How does Argon2 make attacks expensive?](#101-how-does-argon2-make-attacks-expensive)
- [102: Why does memory hardness matter more than CPU cost for passwords?](#102-why-does-memory-hardness-matter-more-than-cpu-cost-for-passwords)
- [103: What is a cache timing attack on AES?](#103-what-is-a-cache-timing-attack-on-aes)
- [104: Why are random 96-bit nonces risky in AES-GCM at high volume?](#104-why-are-random-96-bit-nonces-risky-in-aes-gcm-at-high-volume)
- [105: What is a nonce-misuse-resistant AEAD?](#105-what-is-a-nonce-misuse-resistant-aead)
- [106: How does nonce reuse break ECDSA?](#106-how-does-nonce-reuse-break-ecdsa)
- [107: What is signature malleability?](#107-what-is-signature-malleability)
- [108: Why is HMAC not vulnerable to length extension, while plain SHA-256 is?](#108-why-is-hmac-not-vulnerable-to-length-extension-while-plain-sha-256-is)
- [109: How is SHA-3 built differently from SHA-2?](#109-how-is-sha-3-built-differently-from-sha-2)
- [110: What are post-quantum algorithms, and which ones does NIST standardize?](#110-what-are-post-quantum-algorithms-and-which-ones-does-nist-standardize)
- [111: What is hybrid key exchange, and why do TLS deployments use it?](#111-what-is-hybrid-key-exchange-and-why-do-tls-deployments-use-it)
- [112: What does harvest now, decrypt later mean?](#112-what-does-harvest-now-decrypt-later-mean)
- [113: Does Grover's algorithm break AES?](#113-does-grovers-algorithm-break-aes)
- [114: What is crypto agility, and why does it matter?](#114-what-is-crypto-agility-and-why-does-it-matter)
- [115: How do you design a key hierarchy for a multi-tenant SaaS?](#115-how-do-you-design-a-key-hierarchy-for-a-multi-tenant-saas)
- [116: How do HSMs and cloud KMS services differ, and what are the trade-offs?](#116-how-do-hsms-and-cloud-kms-services-differ-and-what-are-the-trade-offs)
- [117: What does it mean to use FIPS mode in Node.js?](#117-what-does-it-mean-to-use-fips-mode-in-nodejs)
- [118: How do you verify that a software release is what the publisher built?](#118-how-do-you-verify-that-a-software-release-is-what-the-publisher-built)
- [119: How does a Merkle tree help certificate transparency?](#119-how-does-a-merkle-tree-help-certificate-transparency)
- [120: How do you encrypt a stream in chunks safely?](#120-how-do-you-encrypt-a-stream-in-chunks-safely)
- [121: What is a compression oracle attack?](#121-what-is-a-compression-oracle-attack)
- [122: How do you hide the length of a secret value?](#122-how-do-you-hide-the-length-of-a-secret-value)
- [123: What is key reuse across protocols, and what is DROWN?](#123-what-is-key-reuse-across-protocols-and-what-is-drown)
- [124: What is a Bleichenbacher attack?](#124-what-is-a-bleichenbacher-attack)
- [125: How do you avoid timing leaks in your own code?](#125-how-do-you-avoid-timing-leaks-in-your-own-code)
- [126: What is the difference between a PRF and a hash function?](#126-what-is-the-difference-between-a-prf-and-a-hash-function)
- [127: What is a PAKE, and why would you use one?](#127-what-is-a-pake-and-why-would-you-use-one)
- [128: How do you design a secure password reset flow?](#128-how-do-you-design-a-secure-password-reset-flow)
- [129: How do you design end-to-end encryption for a chat app?](#129-how-do-you-design-end-to-end-encryption-for-a-chat-app)
- [130: What is the Double Ratchet algorithm?](#130-what-is-the-double-ratchet-algorithm)
- [131: How do you handle a compromised key?](#131-how-do-you-handle-a-compromised-key)
- [132: How do you design an encrypted backup with key recovery?](#132-how-do-you-design-an-encrypted-backup-with-key-recovery)
- [133: What is a commitment scheme?](#133-what-is-a-commitment-scheme)
- [134: What is Shamir secret sharing?](#134-what-is-shamir-secret-sharing)
- [135: What is a zero-knowledge proof?](#135-what-is-a-zero-knowledge-proof)
- [136: How do you hash identifiers such as emails for privacy?](#136-how-do-you-hash-identifiers-such-as-emails-for-privacy)
- [137: What is the risk of using a hash of a user's password as an encryption key?](#137-what-is-the-risk-of-using-a-hash-of-a-users-password-as-an-encryption-key)
- [138: How do you verify that a signature and a key come from the same party?](#138-how-do-you-verify-that-a-signature-and-a-key-come-from-the-same-party)
- [139: What is a downgrade attack?](#139-what-is-a-downgrade-attack)
- [140: Which parts of a system face the most quantum risk?](#140-which-parts-of-a-system-face-the-most-quantum-risk)
- [141: How do you test crypto code in Node.js?](#141-how-do-you-test-crypto-code-in-nodejs)
- [142: What does a review for crypto misuse look for?](#142-what-does-a-review-for-crypto-misuse-look-for)
- [143: How do you handle the migration of MD5 password hashes to Argon2id?](#143-how-do-you-handle-the-migration-of-md5-password-hashes-to-argon2id)
- [144: How would you secure the release signing process for a library?](#144-how-would-you-secure-the-release-signing-process-for-a-library)
- [145: How do you design token signing for an API with key rotation?](#145-how-do-you-design-token-signing-for-an-api-with-key-rotation)
- [146: What is the security trade-off of storing encryption keys in the browser?](#146-what-is-the-security-trade-off-of-storing-encryption-keys-in-the-browser)
- [147: What is a passkey, and how does it relate to these primitives?](#147-what-is-a-passkey-and-how-does-it-relate-to-these-primitives)
- [148: How do you choose between RSA and Ed25519 or ECDSA for a new system?](#148-how-do-you-choose-between-rsa-and-ed25519-or-ecdsa-for-a-new-system)
- [149: Scenario: a legacy service stores passwords as unsalted SHA-1. What do you do?](#149-scenario-a-legacy-service-stores-passwords-as-unsalted-sha-1-what-do-you-do)
- [150: Scenario: you must add encryption to a field that the app searches by equality. How do you design it?](#150-scenario-you-must-add-encryption-to-a-field-that-the-app-searches-by-equality-how-do-you-design-it)

---

# Easy Questions (1-50)

## 1: What is cryptography?

Cryptography is the set of techniques used to keep data secret, make sure it has not been changed, and prove who sent it. Most of the time, developers use cryptography through libraries and do not write the algorithms themselves. The main jobs are hashing, encryption, signing and key exchange.

## 2: What is the difference between encryption and hashing?

Encryption is reversible. You turn plain text into cipher text with a key, and you can turn it back with the same key. Hashing is one way. You turn input into a fixed-size digest, and there is no way to get the input back from the digest. Use encryption when you need the original data later, and hashing when you only need to check that data matches, such as with passwords.

## 3: What is a hash function?

A hash function takes input of any size and returns a fixed-size output called a digest or hash. The same input always gives the same output. A good cryptographic hash is hard to invert, and it is very hard to find two inputs that give the same output (a collision).

```js
import { createHash } from "node:crypto";

const digest = createHash("sha256").update("hello").digest("hex");
console.log(digest);
// 2cf24dba5fb0a30e26e83b2ac5b9e29e1b161e5c1fa7425e73043362938b9824
```

## 4: What are some common hash algorithms?

SHA-256 and SHA-512 from the SHA-2 family are the usual choices for general hashing. SHA-3 is a different design that is also safe. BLAKE2 and BLAKE3 are fast alternatives. MD5 and SHA-1 are broken for collision resistance, so do not use them for security. They are still fine for non-security jobs like cache keys, but even then SHA-256 is the simpler rule.

## 5: Is MD5 safe to use?

Not for security. Researchers have made MD5 collisions cheap to produce for many years, so an attacker can make two different files with the same MD5. Do not use MD5 for signatures, password storage, certificate checks or integrity checks that an attacker might try to fool. For plain checksums of accidental corruption it works, but SHA-256 is the better default.

## 6: What is a checksum, and is it the same as a secure hash?

A checksum, such as CRC32, is made to catch accidental errors like a flipped bit in a download. It is not designed to stop an attacker, who can easily make a different file with the same checksum. A cryptographic hash such as SHA-256 is designed so that an attacker cannot make a matching file on purpose. Use a checksum for transport errors and a secure hash or signature when someone might change the data on purpose.

## 7: What is encryption at rest and encryption in transit?

Encryption at rest protects data stored on disk, in a database or in a backup. Encryption in transit protects data moving over a network, usually with TLS (HTTPS). They solve different problems. Encrypting the database files does not protect data sent over the wire, and TLS does not protect a stolen disk.

## 8: What is a symmetric key?

A symmetric key is one secret key that both encrypts and decrypts. AES is the common symmetric cipher. Both sides must already share the key, which is the hard part. Symmetric encryption is fast, so it is used for bulk data, while asymmetric encryption is used to set up the shared key.

## 9: What is an asymmetric key pair?

An asymmetric key pair has two keys: a public key that anyone can have and a private key that only the owner keeps. Data encrypted with the public key can only be decrypted with the private key. A signature made with the private key can be checked with the public key. RSA, ECDSA and Ed25519 are common examples.

## 10: What is AES?

AES, the Advanced Encryption Standard, is a symmetric block cipher. It works on 128-bit blocks and uses keys of 128, 192 or 256 bits. Using AES alone is not enough. You also need a safe mode of operation, and in modern code that usually means AES-GCM.

## 11: What does AES-GCM give you?

AES-GCM is an authenticated encryption mode. It gives you confidentiality, so an attacker cannot read the data, and integrity, so an attacker cannot change it without detection. When decryption checks the authentication tag and it does not match, decryption fails. That is why you should prefer AES-GCM over plain AES-CBC.

## 12: What is a digital signature?

A digital signature is made with a private key over some data. Anyone with the matching public key can check that the data was signed by the key owner and has not changed since. Signatures give you authenticity and integrity. They do not hide the data, so a signed message can still be read by anyone.

## 13: What is a MAC?

A message authentication code (MAC) is a short tag made from a message and a secret key shared by two parties. Only someone with the key can make or check the tag. HMAC is the most common MAC. A MAC proves integrity and authenticity to people who share the key, but it does not prove who signed the message to a third party, since either side could have made the tag.

## 14: What is HMAC?

HMAC is a MAC built from a hash function, for example HMAC-SHA256. It is used for API request signing, webhook verification and JWT signing with HS256. You create it with `createHmac` in Node.js.

```js
import { createHmac, timingSafeEqual } from "node:crypto";

const secret = "webhook-secret";
const body = '{"event":"order.created"}';

const sig = createHmac("sha256", secret).update(body).digest("hex");

// Later, when a request comes in, compare in constant time
const received = Buffer.from(sig, "hex");
const expected = Buffer.from(
  createHmac("sha256", secret).update(body).digest("hex"),
  "hex",
);
console.log(
  received.length === expected.length && timingSafeEqual(received, expected),
);
```

## 15: Why is a plain hash not enough to check a message?

A plain hash such as SHA-256 of the message can be recalculated by anyone who changes the message. An attacker who changes the data can also change the hash that is sent with it. A keyed hash (HMAC) or a signature stops this, because the attacker does not know the key.

## 16: What is a salt?

A salt is random data added to the input before it is hashed. You store the salt with the hash. A unique salt per password means two users with the same password get different hashes, and attackers cannot use precomputed tables such as rainbow tables. The salt does not need to be secret.

## 17: How do you hash a password?

Do not use a fast hash like SHA-256 for passwords. Use a slow, memory-hard password hash such as Argon2id, scrypt or bcrypt. These take a random salt and a cost setting, and they are built to make guessing expensive. In Node.js, `crypto.scrypt` is built in, and `argon2` and `bcrypt` are common npm packages.

## 18: Why are fast hashes bad for passwords?

A fast hash like SHA-256 can be computed billions of times per second on a GPU. If the database leaks, an attacker can try huge numbers of guesses. Password hashes are slow on purpose, and their cost can be raised over time as hardware gets faster.

## 19: What is Argon2?

Argon2 is a password hashing function that won the Password Hashing Competition in 2015. Argon2id is the variant to use. It is memory-hard, so it needs a lot of RAM per guess, which makes GPU and ASIC attacks expensive. Its settings are memory cost, time cost and parallelism.

## 20: What is bcrypt, and what is its main limit?

bcrypt is an older password hash built on the Blowfish cipher. It has a cost factor that doubles the work each time you raise it by one. Its main limits are that it is not memory-hard, and that it only uses the first 72 bytes of the password. Choose Argon2id for new systems, and keep bcrypt when an existing system already uses it.

## 21: How do you check a password against a stored hash?

You hash the password the user typed with the same salt and settings, then compare the result to the stored hash. Use a constant-time comparison, or use the library's verify function, which does this for you. Never compare hashes with `===` in code you are not sure about, because timing differences can leak information.

## 22: What is a key derivation function?

A key derivation function (KDF) turns a password or some other secret into a key of the right length. Examples are PBKDF2, scrypt, HKDF and Argon2. Password-based KDFs are slow on purpose. HKDF is fast and is used to derive several keys from one shared secret.

## 23: What is randomness used for in cryptography?

Random values are used for keys, salts, IVs and nonces, and session tokens. If the random values are predictable, the rest of the system is broken, even if the algorithms are strong. Always use a cryptographically secure random source.

## 24: How do you generate secure random bytes in Node.js?

Use `randomBytes` from `node:crypto`, or `crypto.getRandomValues` from the Web Crypto API. Do not use `Math.random`, which is predictable and not designed for security.

```js
import { randomBytes, randomUUID } from "node:crypto";

const key = randomBytes(32); // 256 random bits
const salt = randomBytes(16); // 128 random bits
const id = randomUUID(); // version 4 UUID

console.log(key.length, salt.length, id);
```

## 25: What is an IV or nonce?

An IV (initialization vector) or nonce is a value that is used once with a key so that the same plain text does not give the same cipher text each time. For AES-GCM the IV is 12 bytes and must be unique for each encryption with the same key. The IV is not secret and is normally sent along with the cipher text.

## 26: Is base64 encryption?

No. Base64 is an encoding that turns binary data into text characters so it can travel in JSON or URLs. Anyone can decode it with no key. Encoding gives no security at all, so never use base64 to hide a secret.

## 27: What is the difference between hex, base64 and base64url?

They are all ways to write binary data as text. Hex uses 0-9 and a-f and is twice the size of the data. Base64 uses A-Z, a-z, 0-9, + and /, and adds about a third in size. Base64url swaps + and / for - and _ so the text can go in URLs and filenames. In Node.js you pick one with the encoding argument of `digest` or `toString`.

```js
const bytes = Buffer.from("hi there");
console.log(bytes.toString("hex")); // 6869207468657265
console.log(bytes.toString("base64")); // aGkgdGhlcmU=
console.log(bytes.toString("base64url")); // aGkgdGhlcmU
```

## 28: What is a signature, compared with a MAC?

Both prove that data was not changed. A MAC uses a shared secret, so either side could have made it. A signature uses a private key that only one party has, so it proves who signed. Use signatures when a third party needs to verify the sender, such as with software updates or JWTs signed with RS256 or EdDSA.

## 29: What is Ed25519?

Ed25519 is a digital signature algorithm based on the Edwards curve Curve25519. Keys are small (32 bytes) and it is fast and hard to misuse, because it has no choice of hash or curve for the developer to get wrong. It is a good default for new signing systems. Node.js has it built in.

## 30: How do you sign and verify data with Ed25519 in Node.js?

Generate a key pair with `generateKeyPairSync('ed25519')`. Ed25519 takes `null` as the algorithm argument to `sign` and `verify`, because the hash is built into the algorithm.

```js
import { generateKeyPairSync, sign, verify } from "node:crypto";

const { publicKey, privateKey } = generateKeyPairSync("ed25519");

const message = Buffer.from("release-1.4.2.tar.gz");
const signature = sign(null, message, privateKey);

console.log(verify(null, message, publicKey, signature)); // true
console.log(verify(null, Buffer.from("tampered"), publicKey, signature)); // false
```

## 31: What is RSA used for?

RSA is an asymmetric algorithm that can encrypt data and make signatures. It is used in TLS certificates, older JWT setups (RS256) and some key transport systems. It needs big keys: 2048 bits is the minimum today, and 3072 bits is common for longer-lived keys. Its operations are slower than elliptic curve operations.

## 32: What is elliptic curve cryptography (ECC)?

ECC is a family of asymmetric algorithms based on the math of elliptic curves. It gives the same security as RSA with much smaller keys. A P-256 key is 256 bits and is about as strong as a 3072-bit RSA key. Common uses are ECDSA signatures, ECDH key exchange, and Ed25519 and X25519.

## 33: What is ECDSA?

ECDSA is the elliptic curve version of the DSA signature algorithm. The common curve is P-256 (also called prime256v1 or secp256r1). ECDSA needs a fresh random value for every signature, and if that value repeats or leaks, the private key can be recovered. This is one reason Ed25519, which uses a deterministic nonce, is often preferred.

## 34: How do you make an ECDSA P-256 key pair in Node.js?

Use `generateKeyPairSync` with the `ec` type and the `P-256` named curve. Then sign with the SHA-256 hash.

```js
import { generateKeyPairSync, sign, verify } from "node:crypto";

const { publicKey, privateKey } = generateKeyPairSync("ec", {
  namedCurve: "P-256",
});

const data = Buffer.from("invoice-889");
const sig = sign("sha256", data, privateKey);
console.log(verify("sha256", data, publicKey, sig)); // true
```

## 35: What is RSA-OAEP?

RSA-OAEP is the padding scheme to use when you encrypt data with RSA. Raw RSA and PKCS#1 v1.5 padding have known attacks. In Node.js you set `padding: crypto.constants.RSA_PKCS1_OAEP_PADDING` in the options of `publicEncrypt` and `privateDecrypt`. Keep RSA encryption to small values such as keys for AES, not whole files.

## 36: What is RSA-PSS?

RSA-PSS is the modern padding scheme for RSA signatures. It replaces the older PKCS#1 v1.5 signature padding. In Node.js you pass `padding: crypto.constants.RSA_PKCS1_PSS_PADDING` to `sign` and `verify`. Use PSS for any new RSA signature.

## 37: What is the difference between signing and encrypting?

Signing proves who made the data and that it has not changed. The data is still readable by anyone. Encrypting hides the data so that only the intended key holder can read it. Many systems need both: they encrypt the data for the receiver and sign it so the receiver knows who sent it.

## 38: What is a key exchange?

A key exchange lets two parties agree on a shared secret over a channel that an attacker can watch. Each side sends public values, and each computes the same secret from its own private value. The shared secret is then used to derive symmetric keys. Diffie-Hellman and ECDH are the usual methods.

## 39: What is Diffie-Hellman?

Diffie-Hellman is a key exchange method. Each side makes a private value and sends a public value derived from it. Both sides then compute the same shared secret, and an eavesdropper who sees the public values cannot easily compute it. Plain Diffie-Hellman does not prove who you are, so it has to be combined with signatures or certificates to stop man-in-the-middle attacks.

## 40: What is X25519?

X25519 is a key exchange function on Curve25519. It is the Diffie-Hellman method most people use today, through TLS 1.3, Signal and WireGuard. Node.js can generate X25519 keys and derive a shared secret with `crypto.diffieHellman`.

```js
import { generateKeyPairSync, diffieHellman } from "node:crypto";

const alice = generateKeyPairSync("x25519");
const bob = generateKeyPairSync("x25519");

const secretA = diffieHellman({
  privateKey: alice.privateKey,
  publicKey: bob.publicKey,
});
const secretB = diffieHellman({
  privateKey: bob.privateKey,
  publicKey: alice.publicKey,
});

console.log(secretA.equals(secretB)); // true
```

## 41: What is a TLS certificate?

A TLS certificate binds a public key to a name, such as `example.com`. A certificate authority (CA) signs the certificate, and browsers trust a list of CAs. When a client connects, the server proves it has the private key for the certificate. Without a valid chain to a trusted CA, the client should refuse the connection.

## 42: What is TLS and what does it protect?

TLS (Transport Layer Security) is the protocol that secures HTTPS and many other connections. It gives you encryption in transit, integrity and server authentication. TLS 1.3 is the current version, and TLS 1.0 and 1.1 are retired. Use TLS 1.2 or 1.3 and let the platform choose the cipher suites.

## 43: What is a certificate authority?

A certificate authority (CA) is a trusted organization that signs certificates. It checks that the requester controls the domain or identity before signing. Your operating system or runtime holds a list of root CAs that it trusts. Private CAs are used inside companies, for internal services.

## 44: What is ECB mode and why is it bad?

ECB (electronic codebook) mode encrypts each block of data separately with the same key. Equal blocks of plain text give equal blocks of cipher text, so patterns in the data show through. The classic example is the ECB penguin image, which is still visible after encryption. Use AES-GCM instead.

## 45: What is CBC mode and what is the problem with it?

CBC (cipher block chaining) mode links each block to the one before it with an IV. It is safe when used correctly, but it does not check integrity. Attackers can change cipher text, and padding errors can leak data through a padding oracle. If you use CBC, you must add a separate MAC, and most new code should use AES-GCM.

## 46: What is a padding oracle attack?

A padding oracle attack works when a system tells an attacker whether a padding check on a CBC message failed. By trying many changed messages, the attacker can decrypt the message without the key. The fix is to use authenticated encryption like AES-GCM, and to return the same generic error for all decryption failures.

## 47: What is Node.js's built-in way to list available ciphers?

`crypto.getCiphers()` returns the names of the ciphers that OpenSSL in your Node.js build supports. You can also call `crypto.getHashes()` for hash names and `crypto.getCurves()` for elliptic curve names. Look at these lists when you need the exact spelling, such as `aes-256-gcm`.

## 48: What is a timing attack?

A timing attack measures how long an operation takes and uses the differences to learn secret data. A common example is comparing a token with `===`, which stops at the first different byte. Use `crypto.timingSafeEqual` for comparing secrets, and make sure both buffers have the same length first.

## 49: What is a JWT and is it encrypted?

A JSON Web Token (JWT) is a signed token made of a header, a payload and a signature, all encoded in base64url. A normal JWT is signed, not encrypted, so anyone can read the payload. Do not put secrets in it. Encrypted tokens use JWE, which is a separate standard.

## 50: Why should you not use Math.random for tokens?

`Math.random` uses a generator that is fast but predictable. Its internal state can be worked out from a few outputs, which lets an attacker guess the next values. Password reset tokens, session IDs and API keys must come from `crypto.randomBytes` or `crypto.getRandomValues`.

# Moderate Questions (51-100)

## 51: What goes wrong if you reuse an IV with AES-GCM?

Reusing an IV with the same key is one of the worst mistakes in AES-GCM. The cipher uses a keystream based on the IV, so two messages with the same IV and key leak the XOR of their plain text. The authentication key can also be recovered, so an attacker can forge messages. Generate a fresh random 12-byte IV for every encryption, or use a counter that never repeats.

## 52: How do you encrypt and decrypt with AES-256-GCM in Node.js?

Use `createCipheriv` and `createDecipheriv` with the `aes-256-gcm` name. Store the IV and the auth tag next to the cipher text. Decryption throws if the tag does not match, so you never get back modified data.

```js
import { createCipheriv, createDecipheriv, randomBytes } from "node:crypto";

export function encrypt(key, plaintext) {
  const iv = randomBytes(12);
  const cipher = createCipheriv("aes-256-gcm", key, iv);
  const body = Buffer.concat([
    cipher.update(plaintext, "utf8"),
    cipher.final(),
  ]);
  const tag = cipher.getAuthTag();
  return Buffer.concat([iv, tag, body]); // iv (12) | tag (16) | cipher text
}

export function decrypt(key, data) {
  const iv = data.subarray(0, 12);
  const tag = data.subarray(12, 28);
  const body = data.subarray(28);
  const decipher = createDecipheriv("aes-256-gcm", key, iv);
  decipher.setAuthTag(tag);
  // final() throws if the tag is wrong
  return Buffer.concat([decipher.update(body), decipher.final()]).toString(
    "utf8",
  );
}
```

## 53: How do you encrypt with AES-GCM using the Web Crypto API?

Generate or import a key with `crypto.subtle`, make a random IV with `crypto.getRandomValues`, and call `subtle.encrypt`. The returned value includes the auth tag at the end. The same code works in Node.js and in browsers, which is why it is common in front-end and edge code.

```js
export async function encryptWeb(plaintext) {
  const key = await crypto.subtle.generateKey(
    { name: "AES-GCM", length: 256 },
    true,
    ["encrypt", "decrypt"],
  );
  const iv = crypto.getRandomValues(new Uint8Array(12));
  const data = new TextEncoder().encode(plaintext);
  const ciphertext = await crypto.subtle.encrypt(
    { name: "AES-GCM", iv },
    key,
    data,
  );
  return { key, iv, ciphertext: new Uint8Array(ciphertext) };
}
```

## 54: What is additional authenticated data (AAD) in AES-GCM?

AAD is data that is not encrypted but is covered by the auth tag. You can use it for values like a user ID or a record ID that must stay in plain text but must not be swapped. If the AAD at decryption differs from the one used at encryption, decryption fails. In Node.js you call `cipher.setAAD(buffer)` before `update`, and the same on the decipher side. In Web Crypto, pass `additionalData` in the algorithm object.

## 55: How do you hash a password with scrypt in Node.js?

Use `crypto.scrypt` with a random salt and explicit cost values. The default `maxmem` is too small for the recommended `N` values, so set `maxmem` too. Store the salt and the derived key together, and check the password with `timingSafeEqual`.

```js
import { randomBytes, scrypt, timingSafeEqual } from "node:crypto";
import { promisify } from "node:util";

const scryptAsync = promisify(scrypt);
const COST = { N: 131072, r: 8, p: 1, maxmem: 256 * 1024 * 1024 };

export async function hashPassword(password) {
  const salt = randomBytes(16);
  const key = await scryptAsync(password, salt, 64, COST);
  return ["scrypt", salt.toString("base64"), key.toString("base64")].join("$");
}

export async function verifyPassword(password, stored) {
  const [, saltB64, keyB64] = stored.split("$");
  const expected = Buffer.from(keyB64, "base64");
  const actual = await scryptAsync(
    password,
    Buffer.from(saltB64, "base64"),
    expected.length,
    COST,
  );
  return timingSafeEqual(actual, expected);
}
```

## 56: What cost settings should you use for password hashing?

Settings change as hardware gets faster, so check the current OWASP Password Storage Cheat Sheet. At the time of writing, OWASP lists Argon2id with at least 19 MiB of memory, 2 iterations and 1 degree of parallelism as a minimum. For PBKDF2 with SHA-256 it lists 600,000 iterations. For scrypt it lists N of 2^17 with r of 8 and p of 1. Aim for the highest cost your login path can handle, usually around 100 to 500 ms per hash on your servers.

## 57: How do you use bcrypt in Node.js?

Use the `bcrypt` npm package (native) or `bcryptjs` (pure JavaScript). The cost is the number of salt rounds. Each extra round doubles the work. Both functions return promises.

```js
import bcrypt from "bcrypt";

const hash = await bcrypt.hash("correct horse battery staple", 12);
const ok = await bcrypt.compare("correct horse battery staple", hash);
console.log(ok); // true
```

## 58: What is a pepper, and how is it different from a salt?

A salt is random per user, and it is stored next to the hash. A pepper is a secret value shared by the app and kept out of the database, often in an environment variable or a secret manager. An attacker who only has the database cannot check guesses without the pepper. Apply it with an HMAC over the password before hashing, so the password hash function still gets a sensible input.

## 59: How do you upgrade old password hashes when the settings change?

Store the algorithm and cost settings with each hash. When a user logs in, verify with the stored settings. If the password is correct and the settings are older than your current ones, hash the password again with the new settings and save it. This moves users to the new hash over time without a forced reset.

## 60: What is HKDF, and when do you use it?

HKDF (HMAC-based key derivation function) turns one secret into one or more keys for specific purposes. It is fast, so it is for secrets that already have high entropy, such as a key from a Diffie-Hellman exchange. Do not use it for passwords. Node.js has `crypto.hkdfSync`.

```js
import { hkdfSync, randomBytes } from "node:crypto";

const sharedSecret = randomBytes(32); // stands in for an ECDH output
const salt = randomBytes(16);
const info = "app-v1 encryption key";

const key = Buffer.from(hkdfSync("sha256", sharedSecret, salt, info, 32));
console.log(key.length); // 32
```

## 61: How do you sign a request with HMAC using Web Crypto?

Import the secret as an HMAC key with `subtle.importKey`, then use `subtle.sign` and `subtle.verify`. `subtle.verify` compares the values in constant time, so you do not need to write that yourself.

```js
const enc = new TextEncoder();

export async function signRequest(secret, body) {
  const key = await crypto.subtle.importKey(
    "raw",
    enc.encode(secret),
    { name: "HMAC", hash: "SHA-256" },
    false,
    ["sign", "verify"],
  );
  const sig = await crypto.subtle.sign("HMAC", key, enc.encode(body));
  return Buffer.from(sig).toString("hex");
}
```

## 62: How do you create and verify an ECDSA signature with Web Crypto?

Generate a P-256 key pair with `subtle.generateKey`, then call `subtle.sign` with the `ECDSA` name and a hash. The signature is in the raw `r || s` format, which is not the DER format that OpenSSL uses. Verify with `subtle.verify` using the same algorithm object.

```js
const { publicKey, privateKey } = await crypto.subtle.generateKey(
  { name: "ECDSA", namedCurve: "P-256" },
  true,
  ["sign", "verify"],
);

const data = new TextEncoder().encode("release-42");
const alg = { name: "ECDSA", hash: "SHA-256" };
const sig = await crypto.subtle.sign(alg, privateKey, data);
console.log(await crypto.subtle.verify(alg, publicKey, sig, data)); // true
```

## 63: How does ECDH key agreement work in Web Crypto?

Each side generates an ECDH key pair on the same curve. Each side then calls `subtle.deriveBits` (or `deriveKey`) with its own private key and the other side's public key. Both get the same secret. Pass the other side's public key in the `public` field of the algorithm object.

```js
const alice = await crypto.subtle.generateKey(
  { name: "ECDH", namedCurve: "P-256" },
  true,
  ["deriveBits"],
);
const bob = await crypto.subtle.generateKey(
  { name: "ECDH", namedCurve: "P-256" },
  true,
  ["deriveBits"],
);

const aliceSecret = await crypto.subtle.deriveBits(
  { name: "ECDH", public: bob.publicKey },
  alice.privateKey,
  256,
);
const bobSecret = await crypto.subtle.deriveBits(
  { name: "ECDH", public: alice.publicKey },
  bob.privateKey,
  256,
);
// Both secrets are equal. Run them through HKDF before using them as a key.
```

## 64: How do you hash a large file without loading it into memory?

Use `createHash` and feed it chunks from a read stream. The hash object takes data with `update` as it arrives, and `digest` runs once at the end. Memory use stays flat, no matter the file size.

```js
import { createHash } from "node:crypto";
import { createReadStream } from "node:fs";

export async function sha256File(path) {
  const hash = createHash("sha256");
  for await (const chunk of createReadStream(path)) {
    hash.update(chunk);
  }
  return hash.digest("hex");
}
```

## 65: What is a non-extractable key in Web Crypto?

When you create or import a key with `extractable` set to `false`, the raw key bytes cannot be read by JavaScript. The key can still be used for `encrypt`, `sign` or `deriveKey`, but `subtle.exportKey` will fail. This limits what a cross-site script or a bug can steal from the page. Keys stored in IndexedDB can be non-extractable too.

## 66: What is JWT algorithm confusion, and how do you prevent it?

In algorithm confusion, the attacker changes the JWT header from an asymmetric alg such as RS256 to HS256. A library that trusts the header may then use the public RSA key as the HMAC secret, and the forged token passes. Prevent it by allowing only the algorithms you expect on verification, and never let the token header pick the key type. Also reject the `none` algorithm.

## 67: How do you rotate signing keys?

Give every key an ID (`kid`) and put it in the JWT header or in your signed message. Publish the public keys at a JWKS endpoint. Add the new key first, start signing with it, keep the old key for verification until all tokens signed with it have expired, and then remove it. Avoid a single hard-coded key that you cannot change without an outage.

## 68: What is envelope encryption?

Envelope encryption uses two levels of keys. A data key encrypts the data. A key encryption key (KEK), held in a KMS or HSM, encrypts the data key. You store the encrypted data key next to the cipher text. This lets you rotate the KEK without re-encrypting all the data, and it keeps the master key out of your application code.

## 69: Where should you keep master keys and secrets?

Keep master keys in a key management service (KMS), a hardware security module (HSM) or a secrets manager such as AWS Secrets Manager, Google Cloud KMS or HashiCorp Vault. Environment variables are better than files in the repo, but they can leak through logs, crash dumps and child processes. Never commit keys to git, and rotate them when someone with access leaves.

## 70: How do you verify a webhook signature safely?

Compute an HMAC over the raw request body, not over the parsed JSON, because parsing can change the bytes. Compare it with the header value using `timingSafeEqual`. Also check a timestamp in the signed payload to block replays, and reject messages older than a few minutes.

## 71: How do you sign JSON data reliably?

JSON key order and white space can change when the data is parsed and written again, so a signature over `JSON.stringify(obj)` can fail on another system. Either sign the exact bytes you send, or use a canonical form such as JCS (RFC 8785). Keep the signed bytes and the sent bytes identical.

## 72: What is the difference between node:crypto and Web Crypto?

`node:crypto` is the Node.js module. It has sync and callback versions of many functions, plus some features that Web Crypto lacks, such as scrypt, `generateKeyPairSync` and `createCipheriv`. Web Crypto (`globalThis.crypto.subtle`) is the same API that browsers use, and every method is async. Use Web Crypto for code that runs in both places and `node:crypto` for server code.

## 73: What is the difference between PEM and DER?

Both store the same key data. DER is the raw binary encoding (ASN.1). PEM is DER encoded in base64 and wrapped in lines such as `-----BEGIN PUBLIC KEY-----` and `-----END PUBLIC KEY-----`. PEM is text, so you can paste it into config files. Node.js reads both.

## 74: How do you load a PEM key in Node.js?

Pass the PEM string to `createPrivateKey` or `createPublicKey`. They return key objects that you can use with `sign`, `verify`, `publicEncrypt` and other functions. You can also pass a Buffer with the `format` and `type` options for DER.

```js
import { createPrivateKey, createPublicKey, sign } from "node:crypto";
import { readFileSync } from "node:fs";

const pem = readFileSync("/run/secrets/signing-key.pem", "utf8");
const privateKey = createPrivateKey(pem);
const publicKey = createPublicKey(privateKey);

const sig = sign(null, Buffer.from("payload"), privateKey); // Ed25519 key
```

## 75: What is mutual TLS (mTLS)?

With mTLS, both the client and the server show a certificate during the TLS handshake. The server checks the client's certificate against a CA it trusts, so the client is authenticated at the transport layer. It is common for service-to-service calls inside a company. In Node.js, set `requestCert: true` and a `ca` list on the `https` server options.

## 76: How do you sign data with RSA-PSS in Node.js?

Generate an RSA key with at least 2048 bits (3072 for longer-lived keys). Pass the PSS padding and the salt length in the options object. Use the same options on `verify`.

```js
import { constants, generateKeyPairSync, sign, verify } from "node:crypto";

const { publicKey, privateKey } = generateKeyPairSync("rsa", {
  modulusLength: 3072,
});
const data = Buffer.from("payload");
const pss = {
  padding: constants.RSA_PKCS1_PSS_PADDING,
  saltLength: constants.RSA_PSS_SALTLEN_DIGEST,
};

const sig = sign("sha256", data, { key: privateKey, ...pss });
console.log(verify("sha256", data, { key: publicKey, ...pss }, sig)); // true
```

## 77: How do you encrypt a small secret with RSA-OAEP in Node.js?

Use `publicEncrypt` and `privateDecrypt` with the OAEP padding and an explicit `oaepHash`. RSA can only hold a little data (about 190 bytes with a 2048-bit key and SHA-256 OAEP), so use it to wrap an AES key, not a whole file.

```js
import {
  constants,
  generateKeyPairSync,
  privateDecrypt,
  publicEncrypt,
} from "node:crypto";

const { publicKey, privateKey } = generateKeyPairSync("rsa", {
  modulusLength: 2048,
});
const opts = { padding: constants.RSA_PKCS1_OAEP_PADDING, oaepHash: "sha256" };

const secret = Buffer.from("a 32 byte AES key would go here....");
const wrapped = publicEncrypt({ key: publicKey, ...opts }, secret);
const unwrapped = privateDecrypt({ key: privateKey, ...opts }, wrapped);
console.log(unwrapped.equals(secret)); // true
```

## 78: What is ChaCha20-Poly1305, and when do you use it instead of AES-GCM?

ChaCha20-Poly1305 is another authenticated encryption scheme. It is built from a stream cipher and a MAC, and it is fast in software without AES hardware support, such as many phones and some low-power devices. Node.js has it as `chacha20-poly1305`, with a 32-byte key and a 12-byte nonce. Use AES-GCM when AES hardware acceleration is available, which is most servers. Both are safe if the nonce is never reused.

## 79: How do you use ChaCha20-Poly1305 in Node.js?

Call `createCipheriv` with the `chacha20-poly1305` name. Set `authTagLength` to 16, then read and set the tag just as with AES-GCM.

```js
import { createCipheriv, createDecipheriv, randomBytes } from "node:crypto";

const key = randomBytes(32);
const iv = randomBytes(12);

const cipher = createCipheriv("chacha20-poly1305", key, iv, {
  authTagLength: 16,
});
const ct = Buffer.concat([cipher.update("hello"), cipher.final()]);
const tag = cipher.getAuthTag();

const decipher = createDecipheriv("chacha20-poly1305", key, iv, {
  authTagLength: 16,
});
decipher.setAuthTag(tag);
const pt = Buffer.concat([decipher.update(ct), decipher.final()]).toString(
  "utf8",
);
console.log(pt); // hello
```

## 80: How do you hash a password with Argon2id in Node.js?

Use the `argon2` npm package, which wraps the reference C library. Its `hash` function uses Argon2id by default and writes the salt and the settings into the output string, so `verify` needs only the stored hash.

```js
import argon2 from "argon2";

const hash = await argon2.hash("correct horse battery staple", {
  type: argon2.argon2id,
  memoryCost: 19456, // in KiB, so 19 MiB
  timeCost: 2,
  parallelism: 1,
});

console.log(await argon2.verify(hash, "correct horse battery staple")); // true
```

## 81: How should you store encrypted values in a database column?

Store one string that holds everything needed to decrypt: the format version, the IV, the auth tag and the cipher text, usually base64 encoded and joined with a separator. Keep the key ID too, so you can rotate keys later. Keep the column large enough, and never store the key next to the data.

## 82: Why should encrypted data include a version number?

Algorithms, IV sizes and key IDs change over time. A version prefix such as `v2:` tells your code how to parse the value and which key to use. Without it, you cannot migrate old data without guessing the format, and a bug in one format can corrupt the others.

## 83: What is forward secrecy?

Forward secrecy means that if a long-term key leaks later, past sessions still cannot be decrypted. It is done with ephemeral key exchange: each session uses new keys (for example ECDHE in TLS 1.3), and those keys are thrown away after use. Signing keys only authenticate, so they are not used to encrypt the session.

## 84: How does TLS 1.3 set up keys for a connection?

The client sends its ephemeral key share in the ClientHello. The server answers with its own key share, and both sides compute a shared secret with ECDHE. They run that secret through HKDF to derive the traffic keys. The server proves its identity with its certificate and a signature over the handshake. TLS 1.3 only allows AEAD ciphers and forward secrecy.

## 85: How do you encrypt a large file with a stream?

Pipe the file through a `createCipheriv` stream, then store the IV and the auth tag that you get at the end. This keeps memory use flat. Be careful when decrypting a stream: plain text may come out before the tag is checked, so write it to a temp file and only use it after `final()` succeeds.

```js
import { createCipheriv, randomBytes } from "node:crypto";
import { createReadStream, createWriteStream } from "node:fs";
import { pipeline } from "node:stream/promises";

export async function encryptFile(key, src, dst) {
  const iv = randomBytes(12);
  const cipher = createCipheriv("aes-256-gcm", key, iv);
  await pipeline(createReadStream(src), cipher, createWriteStream(dst));
  return { iv, tag: cipher.getAuthTag() }; // store both next to the file
}
```

## 86: How does Node.js check a server certificate in a TLS client?

`tls.connect` and `https.request` verify the server certificate by default. They check that the chain leads to a trusted CA, that the certificate is not expired, and that the name matches the host you connect to. The check is done with `rejectUnauthorized: true`, which is the default. Turning it off makes the connection open to man-in-the-middle attacks, so never do it in production code.

## 87: How do you start an HTTPS server in Node.js?

Use `https.createServer` and pass the private key and the certificate. In production, most teams put a reverse proxy or load balancer in front and handle TLS there, so this is mostly for local testing and simple services.

```js
import { createServer } from "node:https";
import { readFileSync } from "node:fs";

const server = createServer(
  { key: readFileSync("key.pem"), cert: readFileSync("cert.pem") },
  (req, res) => {
    res.writeHead(200, { "content-type": "text/plain" });
    res.end("ok");
  },
);

server.listen(8443);
```

## 88: Is certificate pinning still recommended?

Usually not for web apps. Pinning can lock you out during a certificate renewal, and it breaks when the key changes. It is still used in some mobile apps and internal systems, where you pin the public key hash of a backup certificate and can ship updates. For most teams, short-lived certificates from a managed CA and certificate transparency logs give better protection with less risk.

## 89: How do you generate a random API key?

Use `randomBytes` with at least 32 bytes, then encode it with base64url so it is safe in headers and URLs. Add a short prefix, such as `sk_live_`, so people and secret scanners can spot it.

```js
import { randomBytes } from "node:crypto";

export function newApiKey() {
  return "sk_live_" + randomBytes(32).toString("base64url");
}
```

## 90: How do you pick a random integer in a range without bias?

Use `crypto.randomInt`. It picks a number between a minimum (included) and a maximum (excluded), and it avoids the modulo bias that you get from `randomBytes(n) % max`.

```js
import { randomInt } from "node:crypto";

const dice = randomInt(1, 7); // 1 to 6
console.log(dice);
```

## 91: What is a hash chain, and where is it used?

A hash chain links each record to the hash of the one before it. Each entry stores `hash(previousHash + entry)`. If someone edits an old record, every later hash breaks. Audit logs, some blockchain designs and Git commits all use this idea. A hash chain shows tampering but does not prevent it, so store the latest hash somewhere the attacker cannot reach.

## 92: How should you store API keys in the database?

Store a SHA-256 hash of the key, not the key itself. A random 256-bit key cannot be guessed, so a slow password hash is not needed. Show the key to the user once, and store a short prefix so you can find the row fast. Compare the hashes with a lookup on the hash, or with `timingSafeEqual` if you compare in code.

## 93: How do you protect a cookie from tampering?

Set the value and an HMAC of it in the cookie, and check the HMAC on each request. Also set the `HttpOnly`, `Secure` and `SameSite` flags. If the cookie must hide its content, encrypt it with AES-GCM instead. Do not trust the value until the signature is checked.

## 94: What is a nonce in a request signing protocol?

A nonce is a random value sent with each request. The server keeps a record of recent nonces and rejects a request with a nonce it has already seen. Together with a timestamp, this stops an attacker from replaying a captured request. The nonce here is for replay protection, which is a different job from the IV in encryption.

## 95: What does createSecretKey do, and why use it instead of a raw Buffer?

`crypto.createSecretKey` turns a Buffer into a `KeyObject`. The key bytes are then kept inside the key object, and you pass that object to `createCipheriv`, `createHmac` and other functions. It is clearer to read, and it stops code from accidentally using the key bytes as plain text, such as logging them.

```js
import { createCipheriv, createSecretKey, randomBytes } from "node:crypto";

const keyObject = createSecretKey(randomBytes(32));
const cipher = createCipheriv("aes-256-gcm", keyObject, randomBytes(12));
```

## 96: How do you generate a symmetric key in Node.js?

Use `crypto.generateKeySync` with the `aes` type and a length in bits, or `crypto.generateKey` for the async version. The result is a `KeyObject`. You can export it with `export()` if you need the raw bytes to store in a secret manager.

```js
import { generateKeySync } from "node:crypto";

const key = generateKeySync("aes", { length: 256 });
console.log(key.type, key.symmetricKeySize); // secret 32
```

## 97: How should you report decryption errors to users?

Return the same generic error for every failure: wrong key, bad tag, bad format or bad padding. Log the detail on the server with a request ID, not in the response. Different messages let an attacker learn which part of the check failed, which is the start of a padding oracle or a format probing attack.

## 98: What is hybrid encryption?

Hybrid encryption combines asymmetric and symmetric encryption. The sender makes a random AES key, encrypts the data with AES-GCM, and then encrypts the AES key with the receiver's public key (RSA-OAEP or ECIES). Only the receiver's private key can open the AES key. This is how most real encryption systems work, including PGP and the TLS handshake.

## 99: How does a KMS encrypt data keys?

The application asks the KMS for a new data key. The KMS returns the key in plain text and a copy encrypted under the KEK. The app uses the plain key to encrypt data, then drops it from memory and saves the encrypted copy. Later, it sends the encrypted copy to the KMS to get the plain key back. The KEK never leaves the KMS.

## 100: Why is deterministic encryption a risk?

Deterministic encryption always gives the same cipher text for the same plain text, which lets you search or join on encrypted values. The cost is that equal values are visible to anyone who sees the database, and an attacker can guess low-entropy values such as ages or country codes. Use it only when you need equality lookups, and limit it to fields that have high entropy. Otherwise use random IVs.

# Advanced Questions (101-150)

## 101: How does Argon2 make attacks expensive?

Argon2 fills a large block of memory, and each block depends on blocks computed before it. An attacker who wants to skip the memory and recompute on the fly pays a time penalty for each saved block. Memory-hard functions shrink the gap between a CPU, a GPU and a custom chip, because each guess needs a lot of RAM with fast access. Argon2id mixes a data-independent first pass (safe against side channels) with a data-dependent second pass (harder to attack with GPUs).

## 102: Why does memory hardness matter more than CPU cost for passwords?

A GPU has thousands of cores but only a few gigabytes of memory, and the memory is shared among the cores. If each guess needs 19 MiB, the GPU can only run a small number of guesses at once. Pure CPU-cost functions, such as PBKDF2 or bcrypt, scale well on GPUs and ASICs. That is why new systems prefer Argon2id or scrypt.

## 103: What is a cache timing attack on AES?

Software AES that uses lookup tables makes memory accesses that depend on secret key bytes. A process on the same machine can see which cache lines were loaded and recover key bits. This is a problem on shared hosts. AES-NI hardware instructions avoid the table lookups, and modern libraries (including OpenSSL and Node.js) use them when the CPU has them.

## 104: Why are random 96-bit nonces risky in AES-GCM at high volume?

With random 12-byte nonces, the chance of a repeat grows with the number of messages under one key. NIST SP 800-38D limits random IVs to 2^32 invocations per key, so after about four billion messages the risk is too high. Rotate keys before that, or use a counter-based nonce, which avoids randomness. A repeat is catastrophic, so this limit matters for busy services.

## 105: What is a nonce-misuse-resistant AEAD?

A nonce-misuse-resistant AEAD, such as AES-GCM-SIV (RFC 8452), still stays safe if a nonce repeats. The damage is limited to revealing that two messages were identical. XChaCha20-Poly1305 has a 24-byte nonce, which is large enough to pick at random without worry. Node.js does not ship XChaCha20 in `node:crypto`, so you would use a library such as libsodium for it.

## 106: How does nonce reuse break ECDSA?

ECDSA needs a fresh random value (k) for each signature. If k repeats for two messages, the signatures reveal k, and then the private key can be computed with a little algebra. In 2010, a flaw in the PlayStation 3 signing code reused k, which allowed the signing key to be recovered. Ed25519 avoids this by making the nonce a hash of the private key and the message.

## 107: What is signature malleability?

For ECDSA, if (r, s) is a valid signature then (r, n - s) is also valid, where n is the curve order. This can break systems that use signature values as unique IDs. Bitcoin and other systems require a "low-s" form to fix it. Ed25519 verifiers should check that s is less than the group order L, and strict verifiers also reject some small-order points. Check the behavior of your library, because strict and loose verifiers disagree on edge cases.

## 108: Why is HMAC not vulnerable to length extension, while plain SHA-256 is?

SHA-256 is built with the Merkle-Damgard construction, so its output is its internal state. An attacker who knows H(secret || message) can compute H(secret || message || padding || extra) without knowing the secret. HMAC hashes the key and the message in two nested steps, so the final output is not the internal state, and the attack does not work. Never use `sha256(secret + message)` as a MAC.

## 109: How is SHA-3 built differently from SHA-2?

SHA-2 uses the Merkle-Damgard construction, which has a compression function that is applied block by block. SHA-3 uses the Keccak sponge. The sponge absorbs input into a large state and then squeezes out output. Because of this design, SHA-3 has no length extension problem, and it can give longer output if you need it. Both are considered secure, and SHA-2 is still the most widely supported.

## 110: What are post-quantum algorithms, and which ones does NIST standardize?

Post-quantum cryptography uses problems that a quantum computer is not known to solve quickly. NIST published three standards in August 2024: FIPS 203 (ML-KEM, from CRYSTALS-Kyber) for key encapsulation, FIPS 204 (ML-DSA, from CRYSTALS-Dilithium) for signatures, and FIPS 205 (SLH-DSA, from SPHINCS+) for hash-based signatures. FN-DSA (from Falcon) was planned as another signature standard. Check the NIST site for current status, since drafts and final versions change.

## 111: What is hybrid key exchange, and why do TLS deployments use it?

A hybrid key exchange runs a classic exchange, such as X25519, together with a post-quantum KEM, such as ML-KEM-768, and combines the two shared secrets. The connection stays secure if either algorithm holds. This protects against future quantum attacks and against a weakness in the new algorithms. Many browsers and servers have already switched on hybrid TLS groups that combine X25519 with ML-KEM.

## 112: What does harvest now, decrypt later mean?

An attacker records encrypted traffic today and stores it until a quantum computer can break the key exchange. Data with a long secret life, such as health records or state secrets, is at risk even before quantum computers exist. This is why key exchange is the first place to move to post-quantum, while signatures only matter when a signature has to be trusted for a long time.

## 113: Does Grover's algorithm break AES?

Grover's algorithm gives a square-root speedup for brute force, so AES-128 would have about 64 bits of security against a quantum attacker. AES-256 keeps about 128 bits, which is considered safe. So for symmetric keys, use 256-bit keys and do not worry about changing the cipher. Hash functions also lose some collision resistance, so SHA-256 or SHA-512 is the safe choice.

## 114: What is crypto agility, and why does it matter?

Crypto agility is the ability to switch algorithms without rewriting the whole system. It means the protocol has version or algorithm IDs, the code reads them, and old and new algorithms can run side by side. Without it, a single broken algorithm can take months or years to replace, which is a problem when the migration is to post-quantum algorithms.

## 115: How do you design a key hierarchy for a multi-tenant SaaS?

Use a root key in a KMS or HSM, which encrypts a key for each tenant. Each tenant key encrypts that tenant's data keys, or the data itself. This limits the blast radius of a leaked key to one tenant. Add key IDs and audit logs, so you know who used which key. Make tenant key deletion a way to delete tenant data, which helps with privacy rules.

## 116: How do HSMs and cloud KMS services differ, and what are the trade-offs?

An HSM is a hardware device that keeps keys inside a tamper-resistant boundary. A cloud KMS is a managed service, and in most cases the keys are held in HSMs behind the service. Both can perform operations without exposing the key. The trade-offs are latency, request limits, cost per call, and how well they fit your compliance rules. Caching data keys locally cuts the number of KMS calls, but it also widens the window if a host is compromised.

## 117: What does it mean to use FIPS mode in Node.js?

FIPS 140 is a US government standard for crypto modules. Node.js can run with an OpenSSL build that includes a FIPS provider. You can check the state with `crypto.getFips()`. FIPS mode limits the algorithms available, so code that uses MD5 or some curves may fail. Check your build and your certifications before you rely on it.

## 118: How do you verify that a software release is what the publisher built?

Sign the release artifacts with a key held by the build system, and publish provenance that records the source, the build steps and the builder. Tools like Sigstore (cosign) and SLSA provenance make this easier. In npm, `npm publish --provenance` attaches a build attestation. Verify the signature and the provenance before you deploy, not after.

## 119: How does a Merkle tree help certificate transparency?

Certificate Transparency logs store every issued certificate in an append-only Merkle tree. The log gives a short proof that one certificate is in the tree, and a proof that the tree only grew between two versions. Browsers and monitors check these proofs, so a rogue CA cannot issue a certificate for a site without leaving a visible record.

## 120: How do you encrypt a stream in chunks safely?

Split the data into chunks and encrypt each with AES-GCM. Use a nonce that combines a random prefix, a chunk counter, and a last-chunk flag. The counter stops reordering, and the flag stops an attacker from truncating the stream at a chunk boundary. This is the STREAM construction used by age and Google Tink. Do not use the same nonce for two chunks.

## 121: What is a compression oracle attack?

In CRIME and BREACH, an attacker who can inject text into a response and see the length of the encrypted output can learn secret values. If the input is compressed before encryption, matching guesses compress better and produce shorter output. The fix is to avoid compressing secrets next to attacker-controlled data, or to turn off compression for secret parts of the response.

## 122: How do you hide the length of a secret value?

Encryption does not hide length, so the size of the cipher text reveals the size of the input. Pad values to fixed buckets, such as 64 bytes or 256 bytes, before encryption. This limits what the length can tell an attacker. Pick bucket sizes that match your data, because padding costs storage.

## 123: What is key reuse across protocols, and what is DROWN?

Using the same RSA key in two protocols can let an attack on one protocol break the other. DROWN used an old SSLv2 server to decrypt TLS sessions that shared the same RSA key. Keep keys separate per protocol and per purpose, and disable old protocol versions on every server that holds a key.

## 124: What is a Bleichenbacher attack?

Bleichenbacher's attack uses an oracle that says whether an RSA PKCS#1 v1.5 message has valid padding. With enough queries, the attacker decrypts the message. It is the reason RSA-OAEP is used for encryption, and it is also why TLS 1.3 removed RSA key exchange. Any server that returns different errors for bad padding is at risk.

## 125: How do you avoid timing leaks in your own code?

Compare secrets with `timingSafeEqual`, avoid branching on secret data, and avoid lookups indexed by secret bytes. Prefer libraries that claim constant-time behavior, and test them with tools such as dudect, which measures timing differences. Do not write your own crypto primitives, because timing bugs are easy to introduce and hard to see in normal tests.

## 126: What is the difference between a PRF and a hash function?

A pseudo-random function (PRF) takes a secret key and an input and gives output that looks random to anyone without the key. HMAC is a PRF. A plain hash function has no key, so anyone can compute it. Many security proofs for protocols assume a PRF, and HKDF is built on HMAC for this reason.

## 127: What is a PAKE, and why would you use one?

A password-authenticated key exchange (PAKE) lets a client and server prove they know a shared password and agree on a session key, without the server ever seeing the password. Examples are SRP and OPAQUE. Because the server stores only a value that is useless to an attacker who steals the database, a PAKE gives better protection than sending a password hash over the wire.

## 128: How do you design a secure password reset flow?

Generate a random token with at least 128 bits of entropy and send it by email. Store only a hash of the token, set a short expiry (for example 15 to 60 minutes), and make the token single use. Return the same response whether or not the email exists, so the flow does not reveal accounts. Revoke existing sessions after a successful reset.

## 129: How do you design end-to-end encryption for a chat app?

Each device creates a long-term identity key pair and short-lived prepared keys. A server stores public keys and relays messages, but it cannot read them. Use X3DH or a similar key agreement to start a session, and the Double Ratchet to rotate keys with each message. Give users a way to compare safety numbers, so a key swap by the server can be detected.

## 130: What is the Double Ratchet algorithm?

The Double Ratchet mixes two ratchets. A Diffie-Hellman ratchet gives new keys each time the conversation switches sides, and a symmetric ratchet, made of KDF chains, gives a new key for each message. Old keys are deleted, so a compromised key only exposes a few messages. This is why it gives forward secrecy and post-compromise security. Signal uses it.

## 131: How do you handle a compromised key?

Stop using the key right away, and revoke it in the KMS or certificate authority. Find every object encrypted or signed with it, and rotate those to a new key. Check logs to see whether the key was used by someone else. Tell users if their data may have been exposed. Practice the process before it happens, because it is slow when you do it for the first time.

## 132: How do you design an encrypted backup with key recovery?

Encrypt each backup with a random data key. Wrap that key for several recovery paths: a KMS key for the team, and a passphrase-derived key or a printed recovery code for the user. Keep the recovery key separate from the backups. Test a restore on a regular schedule, because a backup you cannot decrypt is no backup.

## 133: What is a commitment scheme?

A commitment lets you commit to a value now and reveal it later. A simple form is `H(nonce || value)`. The receiver cannot learn the value before the reveal, and you cannot change it after committing. Commit-reveal schemes are used in voting, sealed bids and some blockchain protocols. The nonce must be random, or the commitment can be guessed for small values.

## 134: What is Shamir secret sharing?

Shamir secret sharing splits a secret into n shares so that any k of them (k less than or equal to n) can rebuild it, and fewer than k reveal nothing. It is used to split a master key among several admins or HSM custodians. It protects against loss and against a small group of insiders, but it does not check that the shares are correct, so verifiable versions are used when that matters.

## 135: What is a zero-knowledge proof?

A zero-knowledge proof lets a prover convince a verifier that a statement is true without revealing why. Examples are proving you are over 18 without showing your birth date, or proving you know a password. zk-SNARKs and zk-STARKs are common types. They are complex and slow to build, so use a vetted library rather than writing one.

## 136: How do you hash identifiers such as emails for privacy?

A plain SHA-256 of an email can be reversed by hashing a list of likely emails, so it is not private. Use an HMAC with a secret key that is kept outside the analytics or sharing system. Then an outsider cannot guess the input without the key. Rotate the key only with care, since the output changes.

## 137: What is the risk of using a hash of a user's password as an encryption key?

If the server stores or receives the password hash and uses it as an encryption key, anyone who gets the hash can decrypt the data. Derive the encryption key on the client with a KDF and a salt, and never send it to the server. Note that losing the password then means losing the data, unless you add a recovery path.

## 138: How do you verify that a signature and a key come from the same party?

A signature alone only proves that someone with the private key signed the data. You also need to know that the public key belongs to the party you expect. Use a certificate chain, a trusted key list such as a JWKS endpoint with HTTPS, or a key that was checked out of band. Never trust a public key that arrives in the same message as the data it signs.

## 139: What is a downgrade attack?

A downgrade attack makes both sides fall back to a weaker algorithm or protocol version. The attacker changes the handshake so that a weak option is picked. Defenses include disabling old versions, including the negotiated parameters in the signed transcript (as TLS 1.3 does), and failing closed when the other side offers only weak options.

## 140: Which parts of a system face the most quantum risk?

Asymmetric algorithms used for key exchange and signatures are the most exposed, because Shor's algorithm breaks RSA and elliptic curves. Symmetric keys and hashes only lose some strength to Grover's algorithm, so 256-bit keys and SHA-256 or SHA-512 are enough. Long-lived data, such as backups and archived signatures, should move first.

## 141: How do you test crypto code in Node.js?

Use known answer tests: fixed inputs and the expected output from a standard, such as the NIST CAVP vectors or the Wycheproof test vectors from Google. Write round-trip tests (encrypt then decrypt) and failure tests (changed tag, wrong key, wrong AAD). Use the built-in `node:test` runner. Do not test only that the code runs without errors, because a broken cipher can still round-trip.

```js
import { test } from "node:test";
import assert from "node:assert/strict";
import { createHash } from "node:crypto";

test('SHA-256 of "abc" matches the standard vector', () => {
  const hex = createHash("sha256").update("abc").digest("hex");
  assert.equal(
    hex,
    "ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad",
  );
});
```

## 142: What does a review for crypto misuse look for?

Look for `Math.random` used for tokens, MD5 or SHA-1 used for security, unauthenticated modes such as `aes-256-cbc` with no MAC, ECB mode, fixed or hard-coded IVs and keys, `===` on secrets, JWT verification without an algorithm allow-list, and error messages that differ by failure type. Search the repo for `createCipheriv`, `createHash`, `createHmac`, `jwt.verify` and `Math.random`. Check where keys are loaded from and who can read them.

## 143: How do you handle the migration of MD5 password hashes to Argon2id?

Add a new column for the new hash and a field that says which algorithm it uses. When a user logs in, check the old MD5 hash (with a constant-time comparison). If it matches, hash the password with Argon2id and save it, then clear the old hash. For users who never log in, force a reset after a deadline. Do not keep the MD5 check after the migration is done.

## 144: How would you secure the release signing process for a library?

Keep the signing key in a hardware token or a KMS, and let only the release pipeline use it. Require two people to approve a release. Use short-lived signing certificates where possible, and log every signature. Keep a root key offline, and sign a separate online key with it, so a leak of the online key is limited and can be revoked.

## 145: How do you design token signing for an API with key rotation?

Use asymmetric signing (EdDSA or ES256) so that only the auth service holds the private key. Put a `kid` in the header, and publish the public keys at a JWKS URL with cache headers. Accept the old and new keys for the overlap period. Pin the allowed algorithms on verification. Keep token lifetimes short, so a rotated key does not leave long-lived tokens in use.

## 146: What is the security trade-off of storing encryption keys in the browser?

Keys held in JavaScript can be stolen by cross-site scripting, a bad npm dependency or a browser extension. Non-extractable Web Crypto keys in IndexedDB reduce the risk, because the raw key bytes cannot be read. They do not stop an attacker who can use the page to call encrypt or decrypt. For high-value secrets, keep the key on the server or in a hardware key such as a passkey.

## 147: What is a passkey, and how does it relate to these primitives?

A passkey is a WebAuthn credential. The device makes an asymmetric key pair per site, keeps the private key, and signs a server challenge when you log in. The server stores only the public key. The private key is protected by the device and often synced by the platform. Passkeys replace shared secrets with signatures, so there is no password hash to steal.

## 148: How do you choose between RSA and Ed25519 or ECDSA for a new system?

For a new system that you control, pick Ed25519 for signatures, or ECDSA P-256 when you need compatibility with a platform that does not support Ed25519. Use RSA only when another system requires it, and then choose 3072-bit keys and PSS padding. For key exchange, X25519 is the normal choice. Plan for post-quantum migration by choosing libraries that can add ML-KEM and ML-DSA later.

## 149: Scenario: a legacy service stores passwords as unsalted SHA-1. What do you do?

First, stop the service from making the problem worse. Move new passwords to Argon2id right away. For existing users, use the upgrade-on-login pattern: when the user logs in, check the password against the old SHA-1 value, then store an Argon2id hash of the password and delete the SHA-1 value. Force a reset for inactive users, tell the team to treat the database as leaked, and check whether any reset tokens or API keys use the same weak method.

## 150: Scenario: you must add encryption to a field that the app searches by equality. How do you design it?

Equality search needs deterministic encryption or a blind index. A blind index stores an HMAC of the value with a secret key in a separate column. The app searches on the HMAC and never sees the plain value in the index. Keep the main column encrypted with AES-GCM and a random IV. Accept that equal values are visible in the index, so limit it to high-entropy fields and document the trade-off.
