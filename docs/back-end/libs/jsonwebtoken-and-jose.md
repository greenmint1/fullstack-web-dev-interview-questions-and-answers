# jsonwebtoken and jose Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The answers target jose 6.x (6.3.1 at the time of writing), which is the ESM-first library that uses the Web Crypto API, and jsonwebtoken 9.x (9.0.3), the older CommonJS library that uses Node.js crypto. Code examples are in JavaScript for Node.js unless noted.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is a JSON Web Token (JWT)?](#1-what-is-a-json-web-token-jwt)
- [2: What are the three parts of a signed JWT?](#2-what-are-the-three-parts-of-a-signed-jwt)
- [3: Is the payload of a JWT encrypted?](#3-is-the-payload-of-a-jwt-encrypted)
- [4: What is the difference between signing and encrypting a JWT?](#4-what-is-the-difference-between-signing-and-encrypting-a-jwt)
- [5: What is a claim?](#5-what-is-a-claim)
- [6: What does the exp claim mean?](#6-what-does-the-exp-claim-mean)
- [7: What do iat and nbf mean?](#7-what-do-iat-and-nbf-mean)
- [8: What is the sub claim used for?](#8-what-is-the-sub-claim-used-for)
- [9: What is the difference between iss and aud?](#9-what-is-the-difference-between-iss-and-aud)
- [10: How do you install jose and jsonwebtoken?](#10-how-do-you-install-jose-and-jsonwebtoken)
- [11: How do you sign a token with jsonwebtoken?](#11-how-do-you-sign-a-token-with-jsonwebtoken)
- [12: How do you verify a token with jsonwebtoken?](#12-how-do-you-verify-a-token-with-jsonwebtoken)
- [13: How do you sign a token with jose?](#13-how-do-you-sign-a-token-with-jose)
- [14: How do you verify a token with jose?](#14-how-do-you-verify-a-token-with-jose)
- [15: Why does jose ask for a TextEncoder or a KeyObject instead of a plain string secret?](#15-why-does-jose-ask-for-a-textencoder-or-a-keyobject-instead-of-a-plain-string-secret)
- [16: What is the difference between HS256 and RS256?](#16-what-is-the-difference-between-hs256-and-rs256)
- [17: What are the main JWT signing algorithms?](#17-what-are-the-main-jwt-signing-algorithms)
- [18: What is ES256?](#18-what-is-es256)
- [19: What is EdDSA?](#19-what-is-eddsa)
- [20: What is a JWKS?](#20-what-is-a-jwks)
- [21: What is a JWK?](#21-what-is-a-jwk)
- [22: What is the kid header?](#22-what-is-the-kid-header)
- [23: How do you read a token header without verifying it?](#23-how-do-you-read-a-token-header-without-verifying-it)
- [24: Can you read the payload of a token without verifying it?](#24-can-you-read-the-payload-of-a-token-without-verifying-it)
- [25: What does jwt.decode return by default?](#25-what-does-jwtdecode-return-by-default)
- [26: What is a refresh token?](#26-what-is-a-refresh-token)
- [27: What is an access token?](#27-what-is-an-access-token)
- [28: Where should a client store a JWT?](#28-where-should-a-client-store-a-jwt)
- [29: What does expiresIn do in jsonwebtoken?](#29-what-does-expiresin-do-in-jsonwebtoken)
- [30: How do you set an expiration time in jose?](#30-how-do-you-set-an-expiration-time-in-jose)
- [31: What is the difference between setIssuedAt and setting iat manually?](#31-what-is-the-difference-between-setissuedat-and-setting-iat-manually)
- [32: What happens if you sign a token without an expiration time?](#32-what-happens-if-you-sign-a-token-without-an-expiration-time)
- [33: What is the aud option when verifying?](#33-what-is-the-aud-option-when-verifying)
- [34: How do you check the issuer in jsonwebtoken?](#34-how-do-you-check-the-issuer-in-jsonwebtoken)
- [35: What is a shared secret?](#35-what-is-a-shared-secret)
- [36: How do you generate a strong HMAC secret in Node.js?](#36-how-do-you-generate-a-strong-hmac-secret-in-nodejs)
- [37: What does alg in the header mean for security?](#37-what-does-alg-in-the-header-mean-for-security)
- [38: Why should you always pass the algorithms option?](#38-why-should-you-always-pass-the-algorithms-option)
- [39: What does jsonwebtoken do if you do not pass algorithms?](#39-what-does-jsonwebtoken-do-if-you-do-not-pass-algorithms)
- [40: What is the difference between a secret string and a public key in jsonwebtoken?](#40-what-is-the-difference-between-a-secret-string-and-a-public-key-in-jsonwebtoken)
- [41: Why would you pass a PEM key to jsonwebtoken?](#41-why-would-you-pass-a-pem-key-to-jsonwebtoken)
- [42: How do you generate an RSA key pair with jose?](#42-how-do-you-generate-an-rsa-key-pair-with-jose)
- [43: How do you sign with an RSA private key in jsonwebtoken?](#43-how-do-you-sign-with-an-rsa-private-key-in-jsonwebtoken)
- [44: What is the difference between iss and sub in an OAuth context?](#44-what-is-the-difference-between-iss-and-sub-in-an-oauth-context)
- [45: What is the jti claim?](#45-what-is-the-jti-claim)
- [46: What does setNotBefore do in jose?](#46-what-does-setnotbefore-do-in-jose)
- [47: What does clockTolerance do?](#47-what-does-clocktolerance-do)
- [48: How is a JWT different from a session cookie?](#48-how-is-a-jwt-different-from-a-session-cookie)
- [49: What is stateless authentication?](#49-what-is-stateless-authentication)
- [50: What is a common mistake when first using JWTs?](#50-what-is-a-common-mistake-when-first-using-jwts)

### Moderate Questions (51-100)

- [51: How do you put a token in a request to your API?](#51-how-do-you-put-a-token-in-a-request-to-your-api)
- [52: How would you write an Express middleware that verifies a jose token?](#52-how-would-you-write-an-express-middleware-that-verifies-a-jose-token)
- [53: How would you write the same middleware with jsonwebtoken?](#53-how-would-you-write-the-same-middleware-with-jsonwebtoken)
- [54: What does jwtVerify return?](#54-what-does-jwtverify-return)
- [55: What does jwt.verify return?](#55-what-does-jwtverify-return)
- [56: How do you handle an expired token error in jose?](#56-how-do-you-handle-an-expired-token-error-in-jose)
- [57: How do you handle an expired token error in jsonwebtoken?](#57-how-do-you-handle-an-expired-token-error-in-jsonwebtoken)
- [58: How do you set a max token age in jose?](#58-how-do-you-set-a-max-token-age-in-jose)
- [59: How do you set a max token age in jsonwebtoken?](#59-how-do-you-set-a-max-token-age-in-jsonwebtoken)
- [60: How do you require specific claims in jose?](#60-how-do-you-require-specific-claims-in-jose)
- [61: What does the typ option do in jose?](#61-what-does-the-typ-option-do-in-jose)
- [62: How do you verify a token with a key that the JWKS has, using a key ID?](#62-how-do-you-verify-a-token-with-a-key-that-the-jwks-has-using-a-key-id)
- [63: What does createRemoteJWKSet return?](#63-what-does-createremotejwkset-return)
- [64: How do you use createRemoteJWKSet with an issuer?](#64-how-do-you-use-createremotejwkset-with-an-issuer)
- [65: Why should you create the remote JWKS function only once?](#65-why-should-you-create-the-remote-jwks-function-only-once)
- [66: What does the cacheMaxAge option control in createRemoteJWKSet?](#66-what-does-the-cachemaxage-option-control-in-createremotejwkset)
- [67: What is cooldownDuration used for?](#67-what-is-cooldownduration-used-for)
- [68: What does timeoutDuration do?](#68-what-does-timeoutduration-do)
- [69: What is the difference between a JWKS endpoint and a single public key file?](#69-what-is-the-difference-between-a-jwks-endpoint-and-a-single-public-key-file)
- [70: How do you verify a token with a local JWKS in jose?](#70-how-do-you-verify-a-token-with-a-local-jwks-in-jose)
- [71: How do you export a public key as a JWK?](#71-how-do-you-export-a-public-key-as-a-jwk)
- [72: What is a JWK thumbprint?](#72-what-is-a-jwk-thumbprint)
- [73: What is the role of the alg field inside a JWK?](#73-what-is-the-role-of-the-alg-field-inside-a-jwk)
- [74: How do you sign with EdDSA in jose?](#74-how-do-you-sign-with-eddsa-in-jose)
- [75: How do you sign with ES256 in jsonwebtoken?](#75-how-do-you-sign-with-es256-in-jsonwebtoken)
- [76: What key types does jsonwebtoken 9 accept for RS256?](#76-what-key-types-does-jsonwebtoken-9-accept-for-rs256)
- [77: Why does jsonwebtoken reject a 1024-bit RSA key?](#77-why-does-jsonwebtoken-reject-a-1024-bit-rsa-key)
- [78: What does the allowInvalidAsymmetricKeyTypes option do?](#78-what-does-the-allowinvalidasymmetrickeytypes-option-do)
- [79: How do you rotate signing keys without breaking clients?](#79-how-do-you-rotate-signing-keys-without-breaking-clients)
- [80: What is a sensible access token lifetime?](#80-what-is-a-sensible-access-token-lifetime)
- [81: How does a refresh token flow work?](#81-how-does-a-refresh-token-flow-work)
- [82: What is refresh token rotation?](#82-what-is-refresh-token-rotation)
- [83: How do you detect refresh token reuse?](#83-how-do-you-detect-refresh-token-reuse)
- [84: Should a refresh token be a JWT?](#84-should-a-refresh-token-be-a-jwt)
- [85: How do you revoke a JWT before it expires?](#85-how-do-you-revoke-a-jwt-before-it-expires)
- [86: How would you implement a jti denylist?](#86-how-would-you-implement-a-jti-denylist)
- [87: What is a tokenVersion check?](#87-what-is-a-tokenversion-check)
- [88: How do you handle logout with JWT access tokens?](#88-how-do-you-handle-logout-with-jwt-access-tokens)
- [89: What is the difference between a JWE and a JWS in practice?](#89-what-is-the-difference-between-a-jwe-and-a-jws-in-practice)
- [90: How do you encrypt a JWT with jose?](#90-how-do-you-encrypt-a-jwt-with-jose)
- [91: What does the JWE compact format look like?](#91-what-does-the-jwe-compact-format-look-like)
- [92: How do you sign then encrypt a token with jose?](#92-how-do-you-sign-then-encrypt-a-token-with-jose)
- [93: What does the cty header mean in a nested token?](#93-what-does-the-cty-header-mean-in-a-nested-token)
- [94: What is an ID token and how does it differ from an access token?](#94-what-is-an-id-token-and-how-does-it-differ-from-an-access-token)
- [95: What is the OIDC discovery document used for?](#95-what-is-the-oidc-discovery-document-used-for)
- [96: How do you verify a token from an OpenID Connect provider with jose?](#96-how-do-you-verify-a-token-from-an-openid-connect-provider-with-jose)
- [97: What is the azp claim?](#97-what-is-the-azp-claim)
- [98: How do you test code that verifies JWTs?](#98-how-do-you-test-code-that-verifies-jwts)
- [99: How do you check that tokens use the right algorithm in a test?](#99-how-do-you-check-that-tokens-use-the-right-algorithm-in-a-test)
- [100: What is the main reason to use jose in a new project?](#100-what-is-the-main-reason-to-use-jose-in-a-new-project)

### Advanced Questions (101-150)

- [101: What is the alg none attack?](#101-what-is-the-alg-none-attack)
- [102: How does jsonwebtoken 9 handle unsigned tokens?](#102-how-does-jsonwebtoken-9-handle-unsigned-tokens)
- [103: What is the RS256 to HS256 key confusion attack?](#103-what-is-the-rs256-to-hs256-key-confusion-attack)
- [104: Why did jsonwebtoken 9 add key type checks?](#104-why-did-jsonwebtoken-9-add-key-type-checks)
- [105: What is the kid injection attack?](#105-what-is-the-kid-injection-attack)
- [106: What is the jku or x5u header attack?](#106-what-is-the-jku-or-x5u-header-attack)
- [107: What is the embedded jwk header attack?](#107-what-is-the-embedded-jwk-header-attack)
- [108: Why is a weak HMAC secret a risk?](#108-why-is-a-weak-hmac-secret-a-risk)
- [109: Why should you not decode and then trust the payload before verifying?](#109-why-should-you-not-decode-and-then-trust-the-payload-before-verifying)
- [110: What is a timing attack on JWT verification?](#110-what-is-a-timing-attack-on-jwt-verification)
- [111: What is the risk of putting a JWT in a URL?](#111-what-is-the-risk-of-putting-a-jwt-in-a-url)
- [112: How does an HttpOnly cookie help with JWT security?](#112-how-does-an-httponly-cookie-help-with-jwt-security)
- [113: What is a token sidejacking or replay attack?](#113-what-is-a-token-sidejacking-or-replay-attack)
- [114: What is DPoP?](#114-what-is-dpop)
- [115: How do you set the algorithm allow list for many issuers?](#115-how-do-you-set-the-algorithm-allow-list-for-many-issuers)
- [116: Why is the iss claim not enough on its own?](#116-why-is-the-iss-claim-not-enough-on-its-own)
- [117: What is a confused deputy problem with audience?](#117-what-is-a-confused-deputy-problem-with-audience)
- [118: How do you handle clock skew in distributed systems?](#118-how-do-you-handle-clock-skew-in-distributed-systems)
- [119: How does jose handle the crit header?](#119-how-does-jose-handle-the-crit-header)
- [120: What are the security risks of the JWE dir algorithm?](#120-what-are-the-security-risks-of-the-jwe-dir-algorithm)
- [121: How does key rotation work with HS256 secrets?](#121-how-does-key-rotation-work-with-hs256-secrets)
- [122: What is the risk of a long-lived JWT with no revocation?](#122-what-is-the-risk-of-a-long-lived-jwt-with-no-revocation)
- [123: How do you choose between RS256, ES256 and EdDSA for a new API?](#123-how-do-you-choose-between-rs256-es256-and-eddsa-for-a-new-api)
- [124: What is the cost of RS256 in a high traffic API?](#124-what-is-the-cost-of-rs256-in-a-high-traffic-api)
- [125: How do you keep token verification fast under load?](#125-how-do-you-keep-token-verification-fast-under-load)
- [126: When would you pick jose over jsonwebtoken 9?](#126-when-would-you-pick-jose-over-jsonwebtoken-9)
- [127: When is jsonwebtoken 9 still a good choice?](#127-when-is-jsonwebtoken-9-still-a-good-choice)
- [128: What does jsonwebtoken not support that jose does?](#128-what-does-jsonwebtoken-not-support-that-jose-does)
- [129: Why does jsonwebtoken fail on Cloudflare Workers?](#129-why-does-jsonwebtoken-fail-on-cloudflare-workers)
- [130: How does jose's use of Web Crypto change key handling?](#130-how-does-joses-use-of-web-crypto-change-key-handling)
- [131: What is the difference between importJWK and exportJWK?](#131-what-is-the-difference-between-importjwk-and-exportjwk)
- [132: How do you import a PEM public key with jose?](#132-how-do-you-import-a-pem-public-key-with-jose)
- [133: How does jsonwebtoken load a JWK?](#133-how-does-jsonwebtoken-load-a-jwk)
- [134: What is a CryptoKey and why does it matter for security?](#134-what-is-a-cryptokey-and-why-does-it-matter-for-security)
- [135: How does jose's remote JWKS handle an unknown kid?](#135-how-does-joses-remote-jwks-handle-an-unknown-kid)
- [136: What happens when the JWKS endpoint is down?](#136-what-happens-when-the-jwks-endpoint-is-down)
- [137: How would you design key rotation for a JWKS endpoint?](#137-how-would-you-design-key-rotation-for-a-jwks-endpoint)
- [138: What does JWT validation look like in a serverless function?](#138-what-does-jwt-validation-look-like-in-a-serverless-function)
- [139: What is the risk of a shared JWKS cache between tenants?](#139-what-is-the-risk-of-a-shared-jwks-cache-between-tenants)
- [140: How do you make verification errors useful to clients but safe?](#140-how-do-you-make-verification-errors-useful-to-clients-but-safe)
- [141: How do you propagate identity to downstream services?](#141-how-do-you-propagate-identity-to-downstream-services)
- [142: What is token exchange?](#142-what-is-token-exchange)
- [143: What is the trade-off with long-lived JWTs in a microservice system?](#143-what-is-the-trade-off-with-long-lived-jwts-in-a-microservice-system)
- [144: How do you test JWKS rotation without waiting for real expiry?](#144-how-do-you-test-jwks-rotation-without-waiting-for-real-expiry)
- [145: What does the currentDate option do?](#145-what-does-the-currentdate-option-do)
- [146: What is the clockTimestamp option in jsonwebtoken?](#146-what-is-the-clocktimestamp-option-in-jsonwebtoken)
- [147: How do you audit a codebase for JWT mistakes?](#147-how-do-you-audit-a-codebase-for-jwt-mistakes)
- [148: What is the risk of libraries that auto-detect the algorithm?](#148-what-is-the-risk-of-libraries-that-auto-detect-the-algorithm)
- [149: How would you explain the difference between authentication and authorization using JWT claims?](#149-how-would-you-explain-the-difference-between-authentication-and-authorization-using-jwt-claims)
- [150: How would you design token handling for a new web app with an API?](#150-how-would-you-design-token-handling-for-a-new-web-app-with-an-api)

---

# Easy Questions (1-50)

## 1: What is a JSON Web Token (JWT)?

A JSON Web Token is a compact, URL-safe string that carries claims, which are facts about a user or a session, as a JSON object. It has three parts separated by dots: a header, a payload and a signature. The receiver can check the signature to confirm that the token was issued by a party that holds the key and that the content was not changed.

## 2: What are the three parts of a signed JWT?

The header says which algorithm and key were used, for example `{"alg":"HS256","typ":"JWT"}`. The payload holds the claims. The signature is computed over the encoded header and payload. Each part is encoded with base64url, so the token is `header.payload.signature`.

## 3: Is the payload of a JWT encrypted?

No. A signed JWT (a JWS) is only encoded, not encrypted. Anyone who has the token can decode the header and payload and read the claims. Do not put passwords, card numbers or other secrets in the payload. If the content must be hidden, use an encrypted token (a JWE) instead.

## 4: What is the difference between signing and encrypting a JWT?

Signing gives integrity and authenticity: the receiver knows who issued the token and that it was not changed. Encryption gives confidentiality: only the holder of the right key can read the content. A JWS is signed and readable by anyone. A JWE is encrypted and needs a key to read. Both can be combined by signing first and then encrypting.

## 5: What is a claim?

A claim is a name and value pair in the payload. Registered claims are defined by RFC 7519 and include `iss` (issuer), `sub` (subject), `aud` (audience), `exp` (expiration time), `nbf` (not before), `iat` (issued at) and `jti` (JWT ID). Applications can also add their own claims, such as `role` or `email`.

## 6: What does the exp claim mean?

The `exp` claim is the expiration time. Its value is a number of seconds since the Unix epoch. A token whose `exp` is in the past must be rejected. Both jose and jsonwebtoken check this claim when you verify a token.

## 7: What do iat and nbf mean?

`iat` is the time when the token was issued. `nbf` (not before) is the earliest time when the token is valid. A verifier rejects a token that is used before its `nbf` time. Both values are seconds since the Unix epoch.

## 8: What is the sub claim used for?

The `sub` claim identifies the subject of the token, usually the user ID. Your API can read it after verification to know which user made the request. Use a stable ID, not an email address that might change.

## 9: What is the difference between iss and aud?

The `iss` claim names the party that created the token, such as your auth server. The `aud` claim names the party or parties the token is meant for, such as your API. A good API checks both, so a token issued for another service cannot be used on its own API.

## 10: How do you install jose and jsonwebtoken?

Run `npm install jose` for jose and `npm install jsonwebtoken` for jsonwebtoken. Both are published on npm. jose has no dependencies. jsonwebtoken is the older package that many tutorials use.

## 11: How do you sign a token with jsonwebtoken?

Call `jwt.sign(payload, secret, options)`. It returns the token string. Use `expiresIn` to set the expiry.

```js
const jwt = require("jsonwebtoken");

const token = jwt.sign(
  { sub: "user-42", role: "admin" },
  process.env.JWT_SECRET,
  {
    algorithm: "HS256",
    expiresIn: "15m",
  },
);
```

## 12: How do you verify a token with jsonwebtoken?

Call `jwt.verify(token, secret, options)`. It returns the decoded payload when the token is valid. It throws an error when the signature is wrong, the token is expired or a claim check fails. Wrap the call in a try and catch block.

```js
const jwt = require("jsonwebtoken");

function readUser(token) {
  try {
    const payload = jwt.verify(token, process.env.JWT_SECRET, {
      algorithms: ["HS256"],
    });
    return payload.sub;
  } catch (err) {
    return null;
  }
}
```

## 13: How do you sign a token with jose?

Create a `SignJWT` object with the claims, set the protected header, add the time claims and call `sign` with a key. The method returns a promise that resolves to the token string.

```js
import { SignJWT } from "jose";

const secret = new TextEncoder().encode(process.env.JWT_SECRET);

const token = await new SignJWT({ role: "admin" })
  .setProtectedHeader({ alg: "HS256" })
  .setSubject("user-42")
  .setIssuedAt()
  .setExpirationTime("15m")
  .sign(secret);
```

## 14: How do you verify a token with jose?

Call `jwtVerify(token, key, options)`. It returns a promise. The result has a `payload` object and a `protectedHeader` object. If the token is not valid, the promise rejects with an error from the `errors` export, such as `JWTExpired`.

```js
import { jwtVerify } from "jose";

const secret = new TextEncoder().encode(process.env.JWT_SECRET);
const { payload, protectedHeader } = await jwtVerify(token, secret, {
  algorithms: ["HS256"],
});
console.log(payload.sub, protectedHeader.alg);
```

## 15: Why does jose ask for a TextEncoder or a KeyObject instead of a plain string secret?

jose runs on the Web Crypto API, which works with bytes. For HMAC secrets you pass a `Uint8Array`, usually from `new TextEncoder().encode(...)`. For asymmetric keys you pass a `CryptoKey`, a `KeyObject` or a JWK after importing it. This makes the same code run in Node.js, browsers and edge runtimes.

## 16: What is the difference between HS256 and RS256?

HS256 is HMAC with SHA-256. It uses one shared secret for both signing and verifying, so every service that verifies the token can also create one. RS256 is RSA with SHA-256. It uses a private key to sign and a public key to verify. Only the auth server needs the private key, and other services only need the public key.

## 17: What are the main JWT signing algorithms?

The common ones are HS256, HS384 and HS512 (HMAC), RS256, RS384 and RS512 (RSA PKCS#1 v1.5), PS256, PS384 and PS512 (RSA-PSS), ES256, ES384 and ES512 (ECDSA), and EdDSA (Ed25519 or Ed448). The `none` value means no signature and should never be accepted in production.

## 18: What is ES256?

ES256 is ECDSA using the P-256 curve and SHA-256. It gives signatures that are much shorter than RSA signatures of similar strength, and the public keys are small. Many OpenID Connect providers use ES256 or RS256.

## 19: What is EdDSA?

EdDSA is the signature scheme based on Edwards curves. In JWT it usually means Ed25519. Signatures are fast and deterministic, and the keys are small. jose supports it. jsonwebtoken 9 does not support EdDSA, so pick jose if you need it.

## 20: What is a JWKS?

JWKS stands for JSON Web Key Set. It is a JSON document with a `keys` array, where each entry is a public key in JWK format. Auth servers publish their public keys at a URL such as `/.well-known/jwks.json` so that other services can verify tokens without a shared secret.

## 21: What is a JWK?

A JSON Web Key is a JSON object that describes a key. It has fields such as `kty` (key type), `crv` (curve), `n` and `e` (RSA values), `x` and `y` (EC values) and `kid` (key ID). A private key has extra fields such as `d`. Never publish a JWK that contains private fields.

## 22: What is the kid header?

The `kid` (key ID) header tells the verifier which key was used to sign the token. When a server rotates keys, it publishes several keys in its JWKS. The verifier uses `kid` to pick the right public key from the set.

## 23: How do you read a token header without verifying it?

Use `decodeProtectedHeader` from jose or `jwt.decode(token, { complete: true })` from jsonwebtoken. Reading the header is safe as long as you do not trust the values for security decisions before verifying the signature.

```js
import { decodeProtectedHeader } from "jose";

const header = decodeProtectedHeader(token);
console.log(header.alg, header.kid);
```

## 24: Can you read the payload of a token without verifying it?

Yes. `decodeJwt` in jose and `jwt.decode` in jsonwebtoken read the payload without checking the signature. This is useful for logging or for reading a `kid` hint. Never use the result to make an access decision, because anyone can write a payload.

## 25: What does jwt.decode return by default?

By default, `jwt.decode(token)` returns only the payload object. With the option `{ complete: true }` it returns an object with `header`, `payload` and `signature` keys. It returns `null` if the token is not well formed.

## 26: What is a refresh token?

A refresh token is a long-lived credential that a client uses to get a new access token after the old one expires. Refresh tokens are often opaque random strings stored in a database, but they can also be JWTs. They should be sent only to the auth server, never to your APIs.

## 27: What is an access token?

An access token is a short-lived credential that a client sends to an API in the `Authorization: Bearer` header. Because it is short-lived, a leaked access token is useful to an attacker for only a short time. Keep the lifetime to minutes, not days.

## 28: Where should a client store a JWT?

For browser apps, the safest choice is an HttpOnly, Secure, SameSite cookie, because JavaScript cannot read it and it is sent automatically. Storing tokens in localStorage makes them readable by any script that runs on the page, so one cross-site scripting bug can steal them. For mobile or desktop apps, use the platform keychain.

## 29: What does expiresIn do in jsonwebtoken?

The `expiresIn` option sets the `exp` claim relative to the time of signing. It accepts a number of seconds or a string such as `'15m'`, `'2h'` or `'7d'`. The string format comes from the `ms` package.

## 30: How do you set an expiration time in jose?

Use `setExpirationTime`. It accepts a number of seconds since the epoch, a `Date`, or a string duration such as `'2h'` that is counted from the time of signing.

```js
const token = await new SignJWT({ sub: "user-42" })
  .setProtectedHeader({ alg: "HS256" })
  .setIssuedAt()
  .setExpirationTime("2h")
  .sign(secret);
```

## 31: What is the difference between setIssuedAt and setting iat manually?

`setIssuedAt()` with no argument sets `iat` to the current time. You can also pass a number, a `Date` or a duration string. Setting it by hand in the payload object works too, but the setter is clearer and avoids typos in the claim name.

## 32: What happens if you sign a token without an expiration time?

The token has no `exp` claim, so it stays valid until the key changes or the server rejects it by another rule. Most libraries accept such tokens unless you require `exp`. Always set a short expiration time for access tokens.

## 33: What is the aud option when verifying?

The `audience` option tells the verifier which audience values it accepts. The library checks that the token's `aud` claim contains one of those values. Without this option, any audience is accepted.

```js
const { payload } = await jwtVerify(token, secret, {
  audience: "https://api.example.com",
  issuer: "https://auth.example.com",
});
```

## 34: How do you check the issuer in jsonwebtoken?

Pass the `issuer` option to `jwt.verify`. The library compares it with the `iss` claim and throws an error if they do not match.

```js
const payload = jwt.verify(token, publicKey, {
  algorithms: ["RS256"],
  issuer: "https://auth.example.com",
  audience: "https://api.example.com",
});
```

## 35: What is a shared secret?

A shared secret is a single key used for HMAC signing (HS256, HS384, HS512). The same bytes sign and verify the token. The secret must be long and random, for example at least 32 random bytes for HS256. A short or guessable password can be cracked offline from a captured token.

## 36: How do you generate a strong HMAC secret in Node.js?

Use `crypto.randomBytes` from the built-in `crypto` module, or `generateSecret` from jose. Do not write a secret by hand or use a word from a dictionary.

```js
import { randomBytes } from "node:crypto";

const secretHex = randomBytes(32).toString("hex");
```

## 37: What does alg in the header mean for security?

The `alg` header says which algorithm the signer used. A verifier must not trust that value on its own. It should accept only the algorithms the application expects, and pass them through the `algorithms` option. Trusting `alg` from the token is the root of several well known attacks.

## 38: Why should you always pass the algorithms option?

Without it, the verifier may accept any algorithm that fits the key type, or even `none` in some older setups. Passing `algorithms: ['RS256']` makes the verifier reject everything else. This closes the alg none and key confusion attacks.

## 39: What does jsonwebtoken do if you do not pass algorithms?

For a secret, jsonwebtoken 9 accepts HS256, HS384 and HS512. For an RSA public key it accepts RS and PS algorithms. For an EC public key it accepts ES algorithms. This is a default based on key type, but it is still safer to list the algorithms yourself.

## 40: What is the difference between a secret string and a public key in jsonwebtoken?

A secret string is used with HS algorithms. A public key, in PEM or JWK form, is used to verify RS, PS or ES algorithms. jsonwebtoken 9 checks that the key type matches the algorithm, so a public key cannot be used as an HMAC secret.

## 41: Why would you pass a PEM key to jsonwebtoken?

RSA and EC keys are usually stored as PEM text, such as `-----BEGIN PUBLIC KEY-----`. jsonwebtoken reads the PEM text directly, so you can keep the key in a file or an environment variable.

```js
const fs = require("node:fs");
const jwt = require("jsonwebtoken");

const publicKey = fs.readFileSync("./keys/public.pem");
const payload = jwt.verify(token, publicKey, { algorithms: ["RS256"] });
```

## 42: How do you generate an RSA key pair with jose?

Call `generateKeyPair` with the algorithm. It returns a promise that resolves to an object with `publicKey` and `privateKey`. Keys are `CryptoKey` objects. The public key can always be exported. The private key is not extractable unless you pass `extractable: true`.

```js
import { generateKeyPair, exportSPKI, exportPKCS8 } from "jose";

const { publicKey, privateKey } = await generateKeyPair("RS256", {
  extractable: true,
});
const publicPem = await exportSPKI(publicKey);
const privatePem = await exportPKCS8(privateKey);
```

## 43: How do you sign with an RSA private key in jsonwebtoken?

Pass the private key PEM to `jwt.sign` and set `algorithm` to an RS value. The key must be a private key, not the public one.

```js
const token = jwt.sign({ sub: "user-42" }, privatePem, {
  algorithm: "RS256",
  expiresIn: "10m",
});
```

## 44: What is the difference between iss and sub in an OAuth context?

`iss` is who issued the token, such as the auth server URL. `sub` is who the token is about, such as the user ID. A token can have an issuer that is different from the subject, for example when an auth server issues a token for a user.

## 45: What is the jti claim?

The `jti` (JWT ID) claim is a unique ID for one token. Apps use it to track tokens, for example to block one token by its ID. You can set it in jose with `setJti('abc123')`, or in jsonwebtoken with the `jwtid` option.

## 46: What does setNotBefore do in jose?

`setNotBefore` sets the `nbf` claim. The verifier rejects the token until that time. This is useful for tokens that should only work from a future time, such as a token for a scheduled job.

## 47: What does clockTolerance do?

`clockTolerance` allows a number of seconds of difference between the server clock and the clock that issued the token. It helps when two servers are a little out of sync. Keep it small, such as 5 to 60 seconds, because a large value makes expired tokens last longer.

## 48: How is a JWT different from a session cookie?

A session cookie holds an ID that points to data stored on the server, so the server must look it up on every request. A JWT carries the claims itself, so the API can check the token without a database call. The trade-off is that a JWT is hard to revoke before it expires, while a server session can be deleted at once.

## 49: What is stateless authentication?

Stateless authentication means the server does not keep a session record for each login. The client sends a signed token, and the server checks the signature and claims on each request. This makes horizontal scaling simpler, but the server must plan for revocation and short lifetimes.

## 50: What is a common mistake when first using JWTs?

A common mistake is to treat the payload as trusted before verifying the signature, or to store sensitive data in the payload. Another is to set no expiry and to put secrets in source code. Always verify first, keep tokens short-lived and load keys from a secure source such as a secret manager.

# Moderate Questions (51-100)

## 51: How do you put a token in a request to your API?

Send it in the `Authorization` header with the `Bearer` scheme: `Authorization: Bearer <token>`. The server reads the header, strips the prefix and verifies the token. Avoid putting tokens in query strings, because they end up in server logs, browser history and referrer headers.

## 52: How would you write an Express middleware that verifies a jose token?

Read the bearer token, call `jwtVerify` with the key and the expected issuer and audience, then attach the payload to the request. Return 401 when verification fails.

```js
import { jwtVerify } from "jose";

const key = new TextEncoder().encode(process.env.JWT_SECRET);

export async function requireAuth(req, res, next) {
  const header = req.headers.authorization || "";
  const token = header.startsWith("Bearer ") ? header.slice(7) : null;
  if (!token) return res.status(401).json({ error: "missing token" });

  try {
    const { payload } = await jwtVerify(token, key, {
      algorithms: ["HS256"],
      issuer: "https://auth.example.com",
      audience: "https://api.example.com",
    });
    req.user = payload;
    next();
  } catch (err) {
    res.status(401).json({ error: "invalid token" });
  }
}
```

## 53: How would you write the same middleware with jsonwebtoken?

The shape is the same, but `jwt.verify` is synchronous and throws on failure. Keep the try block around the call.

```js
const jwt = require("jsonwebtoken");

function requireAuth(req, res, next) {
  const token = (req.headers.authorization || "").replace(/^Bearer /, "");
  try {
    req.user = jwt.verify(token, process.env.JWT_PUBLIC_KEY, {
      algorithms: ["RS256"],
      issuer: "https://auth.example.com",
      audience: "https://api.example.com",
    });
    next();
  } catch (err) {
    res.status(401).json({ error: "invalid token" });
  }
}
```

## 54: What does jwtVerify return?

It returns a promise that resolves to an object with `payload` (the claims), `protectedHeader` (the decoded JOSE header) and, when you pass a key lookup function, `key` (the key that was used). Read claims from `payload`, not from the raw token string.

## 55: What does jwt.verify return?

It returns the decoded payload object directly and does not return the header. To read the header, use `jwt.decode(token, { complete: true })`. Claims such as `exp` and `iat` are numbers in the returned object.

## 56: How do you handle an expired token error in jose?

jose throws an error object whose `code` is `ERR_JWT_EXPIRED`. You can import the `errors` namespace and check with `instanceof errors.JWTExpired`. The API can then return a 401 with a hint so the client knows to refresh the token.

```js
import { jwtVerify, errors } from "jose";

try {
  await jwtVerify(token, key);
} catch (err) {
  if (err instanceof errors.JWTExpired) {
    // client should call the refresh endpoint
  }
}
```

## 57: How do you handle an expired token error in jsonwebtoken?

jsonwebtoken throws a `TokenExpiredError`. Check the `name` property or use `err instanceof jwt.TokenExpiredError`. Other failures are `JsonWebTokenError` and `NotBeforeError`.

```js
try {
  jwt.verify(token, key, { algorithms: ["HS256"] });
} catch (err) {
  if (err.name === "TokenExpiredError") {
    // expired
  }
}
```

## 58: How do you set a max token age in jose?

Pass `maxTokenAge` to `jwtVerify`. The check uses the `iat` claim, so the token must have `iat`. A token that was issued too long ago is rejected even if its `exp` is still in the future.

```js
await jwtVerify(token, key, { maxTokenAge: "1h" });
```

## 59: How do you set a max token age in jsonwebtoken?

Use the `maxAge` option. It accepts seconds or a string such as `'1h'`. The check uses the `iat` claim.

```js
jwt.verify(token, secret, { algorithms: ["HS256"], maxAge: "1h" });
```

## 60: How do you require specific claims in jose?

Pass `requiredClaims` with the claim names. The verification fails if any listed claim is missing. This is useful for `exp` or a custom `tenant_id` claim that your app depends on.

```js
await jwtVerify(token, key, {
  requiredClaims: ["exp", "sub", "tenant_id"],
});
```

## 61: What does the typ option do in jose?

The `typ` option checks the `typ` value in the protected header. It is useful to stop a token meant for one purpose, such as an access token typed as `at+jwt`, from being used where an ID token is expected. Set the type when signing with `setProtectedHeader({ alg: 'RS256', typ: 'at+jwt' })`.

## 62: How do you verify a token with a key that the JWKS has, using a key ID?

With `createRemoteJWKSet`, jose reads the `kid` header and selects the matching key from the JWKS. You do not need to choose the key yourself. Pass the JWKS function directly as the key argument to `jwtVerify`.

## 63: What does createRemoteJWKSet return?

It returns a function. You pass that function to `jwtVerify` in place of a key. The function fetches the JWKS URL on first use, caches the result, and fetches again when it sees a `kid` it does not have.

## 64: How do you use createRemoteJWKSet with an issuer?

Build the JWKS URL from the issuer, create the key function once at module load, and reuse it on every request. Reusing one instance keeps the cache working.

```js
import { createRemoteJWKSet, jwtVerify } from "jose";

const ISSUER = "https://auth.example.com";
const JWKS = createRemoteJWKSet(new URL(`${ISSUER}/.well-known/jwks.json`));

export async function verifyAccessToken(token) {
  const { payload } = await jwtVerify(token, JWKS, {
    issuer: ISSUER,
    audience: "https://api.example.com",
    algorithms: ["RS256", "ES256"],
  });
  return payload;
}
```

## 65: Why should you create the remote JWKS function only once?

The function keeps an in-memory cache of the keys. If you create a new one per request, every request fetches the JWKS again, which adds latency and load on the auth server. Create it once at module level and reuse it.

## 66: What does the cacheMaxAge option control in createRemoteJWKSet?

`cacheMaxAge` sets how long a successful JWKS response is kept before jose fetches it again. Pick a value that matches how often the auth server rotates keys. A very long cache can keep an old key in use after the server stops trusting it.

## 67: What is cooldownDuration used for?

`cooldownDuration` limits how often jose will fetch the JWKS again after a fetch when it sees an unknown `kid`. It protects the auth server from floods of requests that carry random key IDs.

## 68: What does timeoutDuration do?

`timeoutDuration` sets how long jose waits for the JWKS request before it gives up. Use a short timeout, so a slow auth server does not hang every API request.

## 69: What is the difference between a JWKS endpoint and a single public key file?

A JWKS endpoint lets the auth server rotate keys without breaking verifiers. The verifier learns new keys from the endpoint on its own. A single PEM file requires you to redeploy every verifier when the key changes. Use a JWKS when more than one key may be live at once.

## 70: How do you verify a token with a local JWKS in jose?

Use `createLocalJWKSet` with a JWKS object. It works the same as the remote version but never makes network calls. This is useful for tests and for keys you already have in memory.

```js
import { createLocalJWKSet, jwtVerify } from "jose";

const JWKS = createLocalJWKSet({ keys: [publicJwk] });
const { payload } = await jwtVerify(token, JWKS, { algorithms: ["RS256"] });
```

## 71: How do you export a public key as a JWK?

Use `exportJWK` from jose. It takes a key object and returns a plain JSON object. Add a `kid` and `alg` field, then publish the object as part of your JWKS.

```js
import { exportJWK, generateKeyPair } from "jose";

const { publicKey } = await generateKeyPair("ES256", { extractable: true });
const jwk = await exportJWK(publicKey);
jwk.kid = "key-2026-12";
jwk.alg = "ES256";
jwk.use = "sig";
```

## 72: What is a JWK thumbprint?

A thumbprint is a hash of the required fields of a JWK, defined in RFC 7638. It gives a stable ID for a key that does not depend on the `kid` you chose. jose exports `calculateJwkThumbprint` for this.

## 73: What is the role of the alg field inside a JWK?

The `alg` field in a JWK names the algorithm the key is meant for, such as `RS256` or `ES256`. Verifiers can use it to reject a key used with the wrong algorithm. Set it when you publish keys.

## 74: How do you sign with EdDSA in jose?

Generate an Ed25519 key pair with `generateKeyPair('EdDSA', { crv: 'Ed25519' })`, then sign with `alg: 'EdDSA'` in the protected header. Verify with the same algorithm name.

```js
import { SignJWT, generateKeyPair, jwtVerify } from "jose";

const { publicKey, privateKey } = await generateKeyPair("EdDSA", {
  crv: "Ed25519",
});

const token = await new SignJWT({ sub: "user-42" })
  .setProtectedHeader({ alg: "EdDSA" })
  .setExpirationTime("5m")
  .sign(privateKey);

const { payload } = await jwtVerify(token, publicKey, {
  algorithms: ["EdDSA"],
});
```

## 75: How do you sign with ES256 in jsonwebtoken?

Pass a PEM private key for a P-256 curve and set `algorithm: 'ES256'`. The matching public key PEM verifies the token. The key must be an EC key on the P-256 curve.

```js
const token = jwt.sign({ sub: "user-42" }, ecPrivatePem, {
  algorithm: "ES256",
  expiresIn: "10m",
});
```

## 76: What key types does jsonwebtoken 9 accept for RS256?

It accepts an RSA key as PEM text or as a `KeyObject` made by Node.js `crypto`. The private key signs and the public key verifies. Pass the key in the form the library expects for that algorithm, and check the jsonwebtoken README when you change key formats.

## 77: Why does jsonwebtoken reject a 1024-bit RSA key?

jsonwebtoken 9 enforces a minimum modulus of 2048 bits for RSA signing. Smaller keys are considered too weak. You can set `allowInsecureKeySizes: true` to bypass the check, but the better fix is to generate a 2048-bit or larger key.

## 78: What does the allowInvalidAsymmetricKeyTypes option do?

It lets jsonwebtoken use an asymmetric key with an algorithm that does not match its type. The option exists for backward compatibility and the README says to avoid it. Fix the key or the algorithm instead.

## 79: How do you rotate signing keys without breaking clients?

Publish the new public key in the JWKS first, with a new `kid`. Then switch the signer to the new private key. Keep the old public key in the JWKS until all tokens signed with it have expired. Verifiers pick the right key by `kid`.

## 80: What is a sensible access token lifetime?

Most APIs use between 5 and 60 minutes for access tokens. Shorter lifetimes limit the damage from a leaked token but cause more refresh calls. The right value depends on how sensitive the API is and how hard revocation must be.

## 81: How does a refresh token flow work?

The client sends its refresh token to the auth server. The server checks that the refresh token is valid and not revoked, then returns a new access token and, often, a new refresh token. The client replaces the old refresh token with the new one. The API never sees the refresh token.

## 82: What is refresh token rotation?

Rotation means each refresh call returns a new refresh token and invalidates the old one. If an attacker steals a refresh token and uses it, the legitimate client's next refresh fails and the server can detect the reuse. Many auth providers use this pattern.

## 83: How do you detect refresh token reuse?

Store each refresh token's family ID and current status in the database. When an already used token is presented again, revoke the whole family, because one of the copies has been stolen. Force the user to log in again.

## 84: Should a refresh token be a JWT?

It can be, but a random opaque string is often simpler. An opaque token must be looked up in a database, which makes revocation easy: delete the row. A JWT refresh token needs a record on the server anyway if you want revocation, so the signature adds little value.

## 85: How do you revoke a JWT before it expires?

JWTs are self-contained, so the server must keep a record to block them. Common methods are a denylist of `jti` values until their `exp`, a `tokenVersion` or `sessionVersion` number stored per user that is compared on each request, or very short access tokens combined with revoked refresh tokens.

## 86: How would you implement a jti denylist?

Store each revoked `jti` in a fast store such as Redis with a TTL that equals the remaining token lifetime. On each request, check that the `jti` is not in the store. The store stays small because entries expire with the tokens.

```js
import { jwtVerify } from "jose";

async function verifyNotRevoked(token, key, redis) {
  const { payload } = await jwtVerify(token, key);
  const revoked = await redis.exists(`revoked:${payload.jti}`);
  if (revoked) throw new Error("token revoked");
  return payload;
}
```

## 87: What is a tokenVersion check?

Each user record stores a number, for example `token_version`. The number is copied into the token when it is issued. On each request, the API compares the token value with the stored value. Changing the stored value, such as on password change, revokes all older tokens for that user.

## 88: How do you handle logout with JWT access tokens?

Delete the refresh token on the server and remove the tokens from the client. For immediate effect, add the access token's `jti` to a denylist or bump the user's token version. If the access token is short-lived, many teams accept that it stays valid until it expires.

## 89: What is the difference between a JWE and a JWS in practice?

A JWS is used most of the time for access tokens and ID tokens. A JWE is used when the claims must be hidden from the client or from intermediaries, for example a token that carries personal data to a third-party service. Most APIs do not need a JWE.

## 90: How do you encrypt a JWT with jose?

Use `EncryptJWT` with a payload and a key. Set the protected header with `alg` and `enc`, for example `dir` and `A256GCM` when you share a symmetric key. The key must be the length the algorithm needs, which is 32 bytes for A256GCM. Call `encrypt` with the key.

```js
import { EncryptJWT, jwtDecrypt } from "jose";

const key = new TextEncoder().encode(process.env.JWE_KEY); // 32 bytes

const token = await new EncryptJWT({ tenant: "acme" })
  .setProtectedHeader({ alg: "dir", enc: "A256GCM" })
  .setIssuedAt()
  .setExpirationTime("1h")
  .encrypt(key);

const { payload } = await jwtDecrypt(token, key);
```

## 91: What does the JWE compact format look like?

A compact JWE has five parts separated by dots: the protected header, the encrypted key, the initialization vector, the ciphertext and the authentication tag. A signed JWT has three parts. Counting the dots tells you which kind of token you have.

## 92: How do you sign then encrypt a token with jose?

Sign the claims with `SignJWT` to get a JWS string, then pass that string to `CompactEncrypt` with `alg` and `enc` set in the header and set `cty` to `JWT`. The receiver decrypts first, then verifies the inner JWS.

## 93: What does the cty header mean in a nested token?

`cty` (content type) tells the receiver what the encrypted content is. For a JWT inside a JWE, set `cty` to `JWT`. The receiver then knows to verify the inner token after decrypting.

## 94: What is an ID token and how does it differ from an access token?

An ID token is defined by OpenID Connect. It tells the client who logged in and is meant for the client app, so its `aud` is the client ID. An access token is for an API. Do not send an ID token to an API as an access token, and do not use an access token to read user identity in the client.

## 95: What is the OIDC discovery document used for?

The discovery document at `/.well-known/openid-configuration` lists the issuer, the JWKS URL, the supported signing algorithms and the token endpoint. Libraries can read it to configure verification without hard-coded URLs.

## 96: How do you verify a token from an OpenID Connect provider with jose?

Read the `jwks_uri` from the discovery document, create a remote JWKS function from it, then call `jwtVerify` with the issuer and the client ID as audience. Restrict `algorithms` to the values the provider advertises.

```js
import { createRemoteJWKSet, jwtVerify } from "jose";

const issuer = "https://accounts.example.com";
const config = await (
  await fetch(`${issuer}/.well-known/openid-configuration`)
).json();
const JWKS = createRemoteJWKSet(new URL(config.jwks_uri));

const { payload } = await jwtVerify(idToken, JWKS, {
  issuer,
  audience: CLIENT_ID,
  algorithms: ["RS256"],
});
```

## 97: What is the azp claim?

`azp` means authorized party. It is the client ID that was given the token when the token has more than one audience. Check it when `aud` is a list that includes several clients.

## 98: How do you test code that verifies JWTs?

Sign test tokens with a test key pair, then pass the matching public key or a local JWKS to the code under test. Write cases for an expired token, a wrong issuer, a wrong audience and a wrong algorithm. Do not use the production key in tests.

## 99: How do you check that tokens use the right algorithm in a test?

Create a token with `alg: none` or with HS256 using the public key, then assert that verification fails. These checks guard against the two best known algorithm attacks and should live in the test suite.

## 100: What is the main reason to use jose in a new project?

jose uses standard Web Crypto and Fetch, ships as ESM, runs on Node.js, browsers, Deno, Bun and edge runtimes, has no dependencies and covers JWT, JWS, JWE, JWK and JWKS in one package. jsonwebtoken is still fine for an existing Node.js-only code base, but jose is the better default for new code.

# Advanced Questions (101-150)

## 101: What is the alg none attack?

The `none` algorithm means the token has no signature. An attacker takes a valid token, changes the claims, sets `alg` to `none` and removes the signature. A verifier that accepts whatever `alg` the header says would accept the forged token. The fix is to pass an explicit `algorithms` list that does not contain `none`.

## 102: How does jsonwebtoken 9 handle unsigned tokens?

jsonwebtoken 9 refuses to verify an unsigned token unless `none` is listed in the `algorithms` option. The check is in the verify code, so a missing `algorithms` list is not enough to accept `none`. Keep `none` out of every production verifier.

## 103: What is the RS256 to HS256 key confusion attack?

The verifier has an RSA public key, which is often public by design. The attacker signs a token with HS256 using that public key bytes as the HMAC secret. A verifier that accepts any algorithm from the header uses the public key as the HMAC secret and accepts the forged token. Passing `algorithms: ['RS256']` prevents it, and so does a library that checks the key type against the algorithm.

## 104: Why did jsonwebtoken 9 add key type checks?

The key confusion attack relied on libraries accepting an asymmetric key with an HMAC algorithm. jsonwebtoken 9 checks that a secret is used only with HS algorithms and that a public key is used only with RS, PS and ES algorithms. This check removes that class of mistake, but explicit `algorithms` lists are still required.

## 105: What is the kid injection attack?

The `kid` header is sometimes used to find a key in a file path or a database query. If the code builds that lookup from `kid`, an attacker can try path traversal or SQL injection through the header. Treat `kid` as untrusted input and look it up only in a fixed set of keys, such as a JWKS you control.

## 106: What is the jku or x5u header attack?

The `jku` (JWK Set URL) and `x5u` (X.509 URL) headers tell the verifier where to fetch a key. If the verifier follows them, an attacker can point the header at a server they own and sign with their own key. Ignore `jku` and `x5u` from tokens. Use a JWKS URL that your code sets from configuration.

## 107: What is the embedded jwk header attack?

A token can carry its public key in the `jwk` header. A verifier that trusts that key accepts any signature made with the matching private key, which the attacker holds. Verify against keys you already trust. jose has an `EmbeddedJWK` helper for the rare case where embedded keys are wanted, but it still needs a trust check on the key.

## 108: Why is a weak HMAC secret a risk?

If the attacker captures one token, they can try secrets offline on their own machine. A short or guessable secret is found quickly with a dictionary attack. Use at least 256 bits of random data for HS256 and rotate the secret if it leaks.

## 109: Why should you not decode and then trust the payload before verifying?

Decoding only reads the bytes. Anyone can write any claim. If the code reads `role` or `sub` before calling verify, a bug in the control flow can use the unverified value. Always call `jwtVerify` or `jwt.verify` first, and use the returned payload.

## 110: What is a timing attack on JWT verification?

Timing attacks measure how long a comparison takes to find which bytes match. Modern libraries compare signatures in constant time, so you do not need to write your own comparison. Never compare an HMAC or token by hand with `===` on the full string.

## 111: What is the risk of putting a JWT in a URL?

URLs are written to server logs, proxy logs, analytics tools and browser history. A token in a URL is leaked to anyone who can read those logs. Send tokens in the `Authorization` header or in an HttpOnly cookie. If a link must carry a one-time token, make it short-lived and single use.

## 112: How does an HttpOnly cookie help with JWT security?

An HttpOnly cookie cannot be read by JavaScript, so a cross-site scripting bug cannot copy it. With SameSite set to Lax or Strict, the browser does not send it on most cross-site requests, which reduces CSRF risk. The cookie still needs CSRF protection for state changing requests when SameSite is None.

## 113: What is a token sidejacking or replay attack?

If an attacker gets a valid token, they can replay it from another machine until it expires. Binding a token to something the attacker does not have, such as a hash of a cookie or a DPoP proof key, makes the stolen token useless. DPoP (RFC 9449) is the standard approach for this.

## 114: What is DPoP?

DPoP (Demonstrating Proof of Possession) is defined in RFC 9449. The client holds a key pair and sends a short signed proof JWT with each request. The access token is bound to the public key, so a stolen access token cannot be used without the private key.

## 115: How do you set the algorithm allow list for many issuers?

Keep a map from issuer to allowed algorithms and to JWKS function. Look up the issuer from the token only after you verify it against a known set. Reject tokens whose issuer is not in the map. Do not let the token alone choose both the issuer and the keys.

## 116: Why is the iss claim not enough on its own?

The `iss` value is written by the token, so the verifier must check it against a list of trusted issuers. Then the key must match that issuer. A token signed by an attacker with a valid-looking `iss` must still fail the signature check against the trusted key for that issuer.

## 117: What is a confused deputy problem with audience?

An API that accepts any valid token from the same auth server can be tricked into serving a token issued for a different API. Checking `aud` stops this. Each API should accept only tokens whose audience includes its own identifier.

## 118: How do you handle clock skew in distributed systems?

Use a small `clockTolerance` value, such as 30 seconds, and keep server clocks synchronized with NTP or the cloud provider time service. Large tolerances extend the life of expired tokens. Check the `iat` and `nbf` claims against the same tolerance so tokens are not accepted too early.

## 119: How does jose handle the crit header?

The `crit` header lists extension header names that the receiver must understand. jose rejects a token when `crit` names an extension that the application did not declare. Pass the `crit` option to say which extensions you accept, so unknown critical extensions fail closed.

## 120: What are the security risks of the JWE dir algorithm?

`dir` means the content key is the shared key itself. It is fine when the key is used only for one purpose and is strong enough for the content algorithm. Do not reuse a key that signs tokens for encryption. Key reuse across purposes can break the security of both.

## 121: How does key rotation work with HS256 secrets?

HMAC secrets need a plan for overlap. Give each token a `kid`, keep the old secret in the verifier for the longest token lifetime, then remove it. Without overlap between the old and new secrets, a rotation logs out every user at once. Use asymmetric keys if you want rotation without shared secrets.

## 122: What is the risk of a long-lived JWT with no revocation?

A stolen long-lived token works until expiry with no way to stop it. This is the main reason to keep access tokens short and to use refresh token rotation. If you must keep a long token, add a server side check, such as a token version or a denylist.

## 123: How do you choose between RS256, ES256 and EdDSA for a new API?

RS256 is the most widely supported and works with older clients and HSMs. ES256 gives smaller tokens and faster signing with keys of similar strength. EdDSA with Ed25519 is fast and has no curve choice to get wrong, but some providers and older libraries do not support it. Pick the algorithm your auth provider and all verifiers support.

## 124: What is the cost of RS256 in a high traffic API?

Verifying an RS256 signature is fast, but signing is slow compared with HMAC. Verification cost is small enough for most APIs. The bigger cost is the token size, since RSA signatures are 256 bytes for a 2048-bit key. Large claims add up on every request.

## 125: How do you keep token verification fast under load?

Create the JWKS function once and reuse it so the cache works. Use HS256 or EdDSA where the design allows. Keep claims short, so headers are small. Measure with a load test before you change the algorithm for speed alone.

## 126: When would you pick jose over jsonwebtoken 9?

Pick jose when the code runs on Cloudflare Workers, Vercel Edge, Deno, Bun or in the browser, because jose uses Web Crypto and Fetch instead of Node.js built-ins. Pick it when you need EdDSA, JWE with modern algorithms or a built-in JWKS client. Pick it for any new ESM project.

## 127: When is jsonwebtoken 9 still a good choice?

jsonwebtoken is a good fit for an existing Node.js service that already works, uses CommonJS, and has tests and team knowledge built around it. It is widely used, so code examples and audits are easy to find. Migrating a working service has a cost that may not be worth paying.

## 128: What does jsonwebtoken not support that jose does?

jsonwebtoken does not support EdDSA, JWE, JWKS fetching or the JWK thumbprint helpers. It also depends on Node.js `crypto` and `Buffer`, so it does not run on edge runtimes without a compatibility mode. jose covers those areas in one package.

## 129: Why does jsonwebtoken fail on Cloudflare Workers?

The package needs Node.js built-ins such as `crypto` and `Buffer`. Workers provide Web Crypto and only some Node.js APIs through the `nodejs_compat` flag. Even with that flag, the code path may not match the Workers runtime. Use jose, which only needs Web APIs.

## 130: How does jose's use of Web Crypto change key handling?

Keys are `CryptoKey` objects, which are opaque and not extractable by default. You import keys with `importSPKI`, `importPKCS8` or `importJWK`, or you generate them. The key can be used for sign and verify without exposing the raw bytes. This is more secure than handling PEM strings in memory.

## 131: What is the difference between importJWK and exportJWK?

`importJWK` turns a JWK JSON object into a key object that jose can use. `exportJWK` turns a key object into a JWK JSON object. You use `exportJWK` when publishing keys and `importJWK` when loading keys from a JWKS or a config file.

## 132: How do you import a PEM public key with jose?

Use `importSPKI` with the PEM text and the algorithm name. The result is a key that you can pass to `jwtVerify`.

```js
import { importSPKI, jwtVerify } from "jose";

const publicKey = await importSPKI(process.env.PUBLIC_KEY_PEM, "RS256");
const { payload } = await jwtVerify(token, publicKey, {
  algorithms: ["RS256"],
});
```

## 133: How does jsonwebtoken load a JWK?

jsonwebtoken 9 works with PEM text, Buffers and `KeyObject` values. To use a JWK, convert it once with Node.js `crypto.createPublicKey({ key: jwk, format: 'jwk' })` and pass the resulting `KeyObject`. Do the conversion at startup, not per request.

## 134: What is a CryptoKey and why does it matter for security?

A `CryptoKey` is a handle to key material that the runtime holds. JavaScript code can use it for sign and verify but cannot read the bytes unless the key is extractable. This limits the damage from a bug that dumps variables to logs.

## 135: How does jose's remote JWKS handle an unknown kid?

When the token has a `kid` that is not in the cached set, jose fetches the JWKS again, but only after `cooldownDuration` has passed since the last successful fetch. If the key is still missing, verification fails. This avoids a flood of JWKS requests when an attacker sends random `kid` values.

## 136: What happens when the JWKS endpoint is down?

jose uses the cached keys while they are fresh enough. When the cache has expired and the endpoint cannot be reached, verification fails for keys that are not cached. Keep the cache lifetime long enough to survive short outages, and monitor the JWKS endpoint.

## 137: How would you design key rotation for a JWKS endpoint?

Publish the new key before using it. Keep the old key published while tokens signed with it remain valid. Sign with the new key only after caches have had time to pick it up, which is at least the `cacheMaxAge` of your verifiers. Remove the old key after the longest token lifetime has passed.

## 138: What does JWT validation look like in a serverless function?

Create the JWKS function outside the handler, so it is reused across warm invocations. Each cold start fetches the JWKS once. Keep token checks inside the handler. Avoid writing the cache to disk, because serverless file systems are not persistent.

## 139: What is the risk of a shared JWKS cache between tenants?

If one tenant can publish keys that another tenant's verifier trusts, a token from one tenant may be accepted for another. Keep a separate JWKS function per issuer, and check the issuer before the key lookup. The safest setup is one trusted issuer per verifier.

## 140: How do you make verification errors useful to clients but safe?

Return a generic 401 with a stable error code such as `invalid_token`. Log the detailed reason on the server, such as `ERR_JWT_EXPIRED` or a signature failure. Do not return stack traces, key IDs or the expected audience in the response.

## 141: How do you propagate identity to downstream services?

Option one is to forward the same token, which works when the audience allows it. Option two is token exchange (RFC 8693), where the gateway trades the token for a new one with the downstream audience. Option three is an internal token signed by the gateway with a key the internal services trust. Pick based on how many services need to trust the token.

## 142: What is token exchange?

Token exchange, defined in RFC 8693, lets a client or service trade one token for another with a different audience or scope. The auth server checks the incoming token and issues a new one. This limits the reach of a token that is passed between services.

## 143: What is the trade-off with long-lived JWTs in a microservice system?

A long-lived token passed between services is hard to revoke and can be replayed in many places. Short-lived tokens combined with token exchange at each hop reduce risk but add latency and load on the auth server. Most teams pick short tokens at the edge and a trusted internal path inside.

## 144: How do you test JWKS rotation without waiting for real expiry?

Use a local JWKS in tests and generate two key pairs with different `kid` values. Sign tokens with the old key, switch the JWKS to the new key, and assert that old tokens fail after the window. Use fake timers or the `currentDate` option in jose to move time forward.

## 145: What does the currentDate option do?

`currentDate` replaces the clock that jose uses for `exp`, `nbf`, `iat` and `maxTokenAge` checks. It is useful in tests where you want to check a token at a specific time without changing the system clock.

## 146: What is the clockTimestamp option in jsonwebtoken?

`clockTimestamp` sets the time in seconds that jsonwebtoken uses instead of `Date.now()` for expiry and not before checks. It serves the same purpose as `currentDate` in jose. Use it in tests and do not let user input set it.

## 147: How do you audit a codebase for JWT mistakes?

Search for `jwt.decode`, `decodeJwt` and `decodeProtectedHeader` calls, then check that each one is followed by a verify call or is used only for logs. Check that every verify call passes `algorithms`, `issuer` and `audience`. Check that secrets come from a secret store and that access token lifetimes are short.

## 148: What is the risk of libraries that auto-detect the algorithm?

Auto detection trusts the `alg` header to pick the verifier. This is the path that makes alg none and key confusion attacks possible. An explicit allow list in each verify call removes the risk and makes the code easier to review.

## 149: How would you explain the difference between authentication and authorization using JWT claims?

Authentication is the proof of who the user is, which the token gives through `sub` and the signature. Authorization is what that user may do, which comes from claims such as `scope`, `roles` or `permissions`. The API must check both, because a valid token alone does not say which actions are allowed.

## 150: How would you design token handling for a new web app with an API?

Use an OIDC provider that issues RS256 or ES256 tokens. Keep access tokens for about 10 minutes and refresh tokens rotated and stored on the server. Put tokens in HttpOnly cookies for the browser. Verify with jose using a remote JWKS, with explicit `algorithms`, `issuer` and `audience`. Keep a small denylist or token version check for logout and password changes, and log verification failures without returning details to the client.
