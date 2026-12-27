# OAuth 2.0 and OpenID Connect Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers on OAuth 2.0 and OpenID Connect: 50 easy, 50 moderate and 50 advanced. The answers follow the OAuth 2.1 draft, the OAuth 2.0 Security Best Current Practice (RFC 9700), OpenID Connect Core 1.0 and the current JavaScript libraries `openid-client` (v6) and `jose` (v6). Code examples use Node.js with ES modules.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is OAuth 2.0?](#1-what-is-oauth-20)
- [2: What is OpenID Connect and how does it differ from OAuth 2.0?](#2-what-is-openid-connect-and-how-does-it-differ-from-oauth-20)
- [3: What are the four roles in OAuth 2.0?](#3-what-are-the-four-roles-in-oauth-20)
- [4: What is the difference between an authorization server and a resource server?](#4-what-is-the-difference-between-an-authorization-server-and-a-resource-server)
- [5: What is a confidential client and what is a public client?](#5-what-is-a-confidential-client-and-what-is-a-public-client)
- [6: What is an access token?](#6-what-is-an-access-token)
- [7: What is a refresh token?](#7-what-is-a-refresh-token)
- [8: What is an ID token?](#8-what-is-an-id-token)
- [9: What is a scope?](#9-what-is-a-scope)
- [10: What is the authorization code grant?](#10-what-is-the-authorization-code-grant)
- [11: What is the client credentials grant?](#11-what-is-the-client-credentials-grant)
- [12: What is the implicit grant and why is it no longer recommended?](#12-what-is-the-implicit-grant-and-why-is-it-no-longer-recommended)
- [13: What is the resource owner password credentials grant?](#13-what-is-the-resource-owner-password-credentials-grant)
- [14: What is the device authorization grant?](#14-what-is-the-device-authorization-grant)
- [15: What is a redirect URI and why must it match exactly?](#15-what-is-a-redirect-uri-and-why-must-it-match-exactly)
- [16: What is the state parameter?](#16-what-is-the-state-parameter)
- [17: What is the nonce parameter?](#17-what-is-the-nonce-parameter)
- [18: What is PKCE?](#18-what-is-pkce)
- [19: What is a bearer token?](#19-what-is-a-bearer-token)
- [20: How does a client send a bearer token to an API?](#20-how-does-a-client-send-a-bearer-token-to-an-api)
- [21: What is a JWT and what are its three parts?](#21-what-is-a-jwt-and-what-are-its-three-parts)
- [22: What are the standard JWT claims iss, sub, aud, exp and iat?](#22-what-are-the-standard-jwt-claims-iss-sub-aud-exp-and-iat)
- [23: What is the OpenID Connect discovery document?](#23-what-is-the-openid-connect-discovery-document)
- [24: What is the JWKS endpoint?](#24-what-is-the-jwks-endpoint)
- [25: What is the userinfo endpoint?](#25-what-is-the-userinfo-endpoint)
- [26: What is the token endpoint?](#26-what-is-the-token-endpoint)
- [27: What is the authorization endpoint?](#27-what-is-the-authorization-endpoint)
- [28: What are the standard OpenID Connect scopes?](#28-what-are-the-standard-openid-connect-scopes)
- [29: What does the openid scope do?](#29-what-does-the-openid-scope-do)
- [30: What is the difference between authentication and authorization?](#30-what-is-the-difference-between-authentication-and-authorization)
- [31: What is consent?](#31-what-is-consent)
- [32: What fields are in a token endpoint response?](#32-what-fields-are-in-a-token-endpoint-response)
- [33: What does expires_in mean?](#33-what-does-expires_in-mean)
- [34: What is token revocation?](#34-what-is-token-revocation)
- [35: What is token introspection?](#35-what-is-token-introspection)
- [36: What is a client secret and should you put it in a browser app?](#36-what-is-a-client-secret-and-should-you-put-it-in-a-browser-app)
- [37: What is a grant type?](#37-what-is-a-grant-type)
- [38: What is a response type?](#38-what-is-a-response-type)
- [39: Why should you not use email as the user identifier?](#39-why-should-you-not-use-email-as-the-user-identifier)
- [40: What is a relying party?](#40-what-is-a-relying-party)
- [41: What is the difference between front-channel and back-channel communication?](#41-what-is-the-difference-between-front-channel-and-back-channel-communication)
- [42: What is single sign-on?](#42-what-is-single-sign-on)
- [43: What happens behind a Sign in with Google button?](#43-what-happens-behind-a-sign-in-with-google-button)
- [44: What is a client ID?](#44-what-is-a-client-id)
- [45: Why must OAuth traffic use HTTPS?](#45-why-must-oauth-traffic-use-https)
- [46: What does the offline_access scope do?](#46-what-does-the-offline_access-scope-do)
- [47: What is a service account in OAuth?](#47-what-is-a-service-account-in-oauth)
- [48: Why should access tokens be short-lived?](#48-why-should-access-tokens-be-short-lived)
- [49: What is the token type field?](#49-what-is-the-token-type-field)
- [50: What is a claim?](#50-what-is-a-claim)

### Moderate Questions (51-100)

- [51: How does the authorization code flow with PKCE work, step by step?](#51-how-does-the-authorization-code-flow-with-pkce-work-step-by-step)
- [52: How do you build the login redirect with openid-client v6?](#52-how-do-you-build-the-login-redirect-with-openid-client-v6)
- [53: How do you exchange the code for tokens with openid-client v6?](#53-how-do-you-exchange-the-code-for-tokens-with-openid-client-v6)
- [54: How do you load the provider settings with openid-client v6?](#54-how-do-you-load-the-provider-settings-with-openid-client-v6)
- [55: How do you verify an ID token signature and claims with jose?](#55-how-do-you-verify-an-id-token-signature-and-claims-with-jose)
- [56: How does a resource server validate a JWT access token with jose?](#56-how-does-a-resource-server-validate-a-jwt-access-token-with-jose)
- [57: How do you get a machine token with the client credentials grant in openid-client v6?](#57-how-do-you-get-a-machine-token-with-the-client-credentials-grant-in-openid-client-v6)
- [58: How do you refresh an access token with openid-client v6?](#58-how-do-you-refresh-an-access-token-with-openid-client-v6)
- [59: What is refresh token rotation and reuse detection?](#59-what-is-refresh-token-rotation-and-reuse-detection)
- [60: How do you handle an expired access token in an API client?](#60-how-do-you-handle-an-expired-access-token-in-an-api-client)
- [61: How do you run the device flow with openid-client v6?](#61-how-do-you-run-the-device-flow-with-openid-client-v6)
- [62: How do you call the userinfo endpoint with openid-client v6?](#62-how-do-you-call-the-userinfo-endpoint-with-openid-client-v6)
- [63: Why should an ID token not be sent to an API?](#63-why-should-an-id-token-not-be-sent-to-an-api)
- [64: Why must a resource server check the aud claim?](#64-why-must-a-resource-server-check-the-aud-claim)
- [65: What does checking the iss claim protect against?](#65-what-does-checking-the-iss-claim-protect-against)
- [66: How does clock skew affect JWT validation?](#66-how-does-clock-skew-affect-jwt-validation)
- [67: Why must you list the allowed algorithms when you verify a JWT?](#67-why-must-you-list-the-allowed-algorithms-when-you-verify-a-jwt)
- [68: How do key IDs and key rotation work?](#68-how-do-key-ids-and-key-rotation-work)
- [69: How should you design scopes for an API?](#69-how-should-you-design-scopes-for-an-api)
- [70: What is the resource parameter (RFC 8707)?](#70-what-is-the-resource-parameter-rfc-8707)
- [71: How do you request a token for a specific API with client credentials?](#71-how-do-you-request-a-token-for-a-specific-api-with-client-credentials)
- [72: Where should the state value be stored, and how do you check it?](#72-where-should-the-state-value-be-stored-and-how-do-you-check-it)
- [73: Why is the nonce check useful when the code flow is used?](#73-why-is-the-nonce-check-useful-when-the-code-flow-is-used)
- [74: How does OIDC RP-initiated logout work?](#74-how-does-oidc-rp-initiated-logout-work)
- [75: What are front-channel and back-channel logout?](#75-what-are-front-channel-and-back-channel-logout)
- [76: Where should a single-page app store tokens?](#76-where-should-a-single-page-app-store-tokens)
- [77: What is the backend-for-frontend (BFF) pattern?](#77-what-is-the-backend-for-frontend-bff-pattern)
- [78: How do you protect a route with a session cookie in a BFF?](#78-how-do-you-protect-a-route-with-a-session-cookie-in-a-bff)
- [79: What is the difference between 401 and 403 for API errors?](#79-what-is-the-difference-between-401-and-403-for-api-errors)
- [80: How do you compare local JWT validation with token introspection?](#80-how-do-you-compare-local-jwt-validation-with-token-introspection)
- [81: What is pushed authorization request (PAR)?](#81-what-is-pushed-authorization-request-par)
- [82: What is the difference between PAR and the JAR request object?](#82-what-is-the-difference-between-par-and-the-jar-request-object)
- [83: How do you handle several identity providers or tenants in one app?](#83-how-do-you-handle-several-identity-providers-or-tenants-in-one-app)
- [84: What is max_age and why does it matter?](#84-what-is-max_age-and-why-does-it-matter)
- [85: How do you identify a user safely from an ID token?](#85-how-do-you-identify-a-user-safely-from-an-id-token)
- [86: Why are session cookies set with HttpOnly, Secure and SameSite?](#86-why-are-session-cookies-set-with-httponly-secure-and-samesite)
- [87: What is the difference between client_secret_basic and private_key_jwt?](#87-what-is-the-difference-between-client_secret_basic-and-private_key_jwt)
- [88: Why is the S256 PKCE method used instead of plain?](#88-why-is-the-s256-pkce-method-used-instead-of-plain)
- [89: How do you test JWT validation without a real provider?](#89-how-do-you-test-jwt-validation-without-a-real-provider)
- [90: What happens when a user revokes consent for an app?](#90-what-happens-when-a-user-revokes-consent-for-an-app)
- [91: How should a client handle OAuth error responses?](#91-how-should-a-client-handle-oauth-error-responses)
- [92: What are the token endpoint auth methods?](#92-what-are-the-token-endpoint-auth-methods)
- [93: How should you cache JWKS keys and handle fetch failures?](#93-how-should-you-cache-jwks-keys-and-handle-fetch-failures)
- [94: Is decoding a JWT the same as validating it?](#94-is-decoding-a-jwt-the-same-as-validating-it)
- [95: Where should roles and permissions go, in scopes or claims?](#95-where-should-roles-and-permissions-go-in-scopes-or-claims)
- [96: What is the difference between an OAuth scope and an RBAC role?](#96-what-is-the-difference-between-an-oauth-scope-and-an-rbac-role)
- [97: How do you handle step-up authentication?](#97-how-do-you-handle-step-up-authentication)
- [98: What is the difference between a refresh token lifetime and a session lifetime?](#98-what-is-the-difference-between-a-refresh-token-lifetime-and-a-session-lifetime)
- [99: How do you sign a user out of your app when the provider session is still active?](#99-how-do-you-sign-a-user-out-of-your-app-when-the-provider-session-is-still-active)
- [100: How do you cache client credentials tokens in a service?](#100-how-do-you-cache-client-credentials-tokens-in-a-service)

### Advanced Questions (101-150)

- [101: How does an authorization code injection attack work, and how does PKCE stop it?](#101-how-does-an-authorization-code-injection-attack-work-and-how-does-pkce-stop-it)
- [102: How does an authorization code interception attack work?](#102-how-does-an-authorization-code-interception-attack-work)
- [103: What is a mix-up attack, and how does the iss parameter help?](#103-what-is-a-mix-up-attack-and-how-does-the-iss-parameter-help)
- [104: How does state stop a CSRF attack on the callback?](#104-how-does-state-stop-a-csrf-attack-on-the-callback)
- [105: What is an open redirect in OAuth, and how do you prevent it?](#105-what-is-an-open-redirect-in-oauth-and-how-do-you-prevent-it)
- [106: What is the confused deputy problem in OAuth?](#106-what-is-the-confused-deputy-problem-in-oauth)
- [107: What is the alg none attack?](#107-what-is-the-alg-none-attack)
- [108: What is the RS256 to HS256 key confusion attack?](#108-what-is-the-rs256-to-hs256-key-confusion-attack)
- [109: What are the risks of the jku and x5u headers?](#109-what-are-the-risks-of-the-jku-and-x5u-headers)
- [110: Why should tokens stay out of URLs?](#110-why-should-tokens-stay-out-of-urls)
- [111: What does OAuth 2.1 change compared with OAuth 2.0?](#111-what-does-oauth-21-change-compared-with-oauth-20)
- [112: What does RFC 9700 recommend?](#112-what-does-rfc-9700-recommend)
- [113: How does refresh token rotation with reuse detection work in practice?](#113-how-does-refresh-token-rotation-with-reuse-detection-work-in-practice)
- [114: What is a sender-constrained token, and why do bearer tokens carry more risk?](#114-what-is-a-sender-constrained-token-and-why-do-bearer-tokens-carry-more-risk)
- [115: How does DPoP work?](#115-how-does-dpop-work)
- [116: How do you check a DPoP proof in a Node.js API with jose?](#116-how-do-you-check-a-dpop-proof-in-a-nodejs-api-with-jose)
- [117: What is mutual TLS for OAuth (RFC 8705)?](#117-what-is-mutual-tls-for-oauth-rfc-8705)
- [118: What are the trade-offs between a SPA with PKCE and a BFF?](#118-what-are-the-trade-offs-between-a-spa-with-pkce-and-a-bff)
- [119: What is token exchange (RFC 8693)?](#119-what-is-token-exchange-rfc-8693)
- [120: How do you carry user identity through a chain of service calls?](#120-how-do-you-carry-user-identity-through-a-chain-of-service-calls)
- [121: How do opaque tokens differ from JWTs for revocation?](#121-how-do-opaque-tokens-differ-from-jwts-for-revocation)
- [122: How do you revoke a JWT access token before it expires?](#122-how-do-you-revoke-a-jwt-access-token-before-it-expires)
- [123: How do you choose token lifetimes?](#123-how-do-you-choose-token-lifetimes)
- [124: How do you handle JWKS rotation safely at scale?](#124-how-do-you-handle-jwks-rotation-safely-at-scale)
- [125: What does the ID token validation checklist say?](#125-what-does-the-id-token-validation-checklist-say)
- [126: How does the PKCE downgrade attack work, and how do servers stop it?](#126-how-does-the-pkce-downgrade-attack-work-and-how-do-servers-stop-it)
- [127: What is the difference between the aud claim and the resource parameter in practice?](#127-what-is-the-difference-between-the-aud-claim-and-the-resource-parameter-in-practice)
- [128: How do you prevent token leakage through logs and error reporting?](#128-how-do-you-prevent-token-leakage-through-logs-and-error-reporting)
- [129: What is an authorization server mix-up in a multi-tenant SaaS app?](#129-what-is-an-authorization-server-mix-up-in-a-multi-tenant-saas-app)
- [130: What is the risk of SSRF through discovery and dynamic metadata?](#130-what-is-the-risk-of-ssrf-through-discovery-and-dynamic-metadata)
- [131: How does dynamic client registration work, and what are the risks?](#131-how-does-dynamic-client-registration-work-and-what-are-the-risks)
- [132: How do you validate a back-channel logout token?](#132-how-do-you-validate-a-back-channel-logout-token)
- [133: What is the risk of an open token endpoint and how do you protect it?](#133-what-is-the-risk-of-an-open-token-endpoint-and-how-do-you-protect-it)
- [134: How do you model OAuth threats for a new app?](#134-how-do-you-model-oauth-threats-for-a-new-app)
- [135: How do you test an OIDC integration end to end?](#135-how-do-you-test-an-oidc-integration-end-to-end)
- [136: How does a service mesh change the way you use OAuth?](#136-how-does-a-service-mesh-change-the-way-you-use-oauth)
- [137: How do you handle a token that is valid but was issued before a password change or a permission change?](#137-how-do-you-handle-a-token-that-is-valid-but-was-issued-before-a-password-change-or-a-permission-change)
- [138: What is the risk of putting too many claims into a JWT?](#138-what-is-the-risk-of-putting-too-many-claims-into-a-jwt)
- [139: How does FAPI (Financial-grade API) change OAuth?](#139-how-does-fapi-financial-grade-api-change-oauth)
- [140: How do you protect a token endpoint call from replay on the client side?](#140-how-do-you-protect-a-token-endpoint-call-from-replay-on-the-client-side)
- [141: What is the difference between a JWT access token and a JWT used as a session token in your own app?](#141-what-is-the-difference-between-a-jwt-access-token-and-a-jwt-used-as-a-session-token-in-your-own-app)
- [142: How do you handle timeouts and retries when the token endpoint is slow?](#142-how-do-you-handle-timeouts-and-retries-when-the-token-endpoint-is-slow)
- [143: How does the OAuth authorization server handle consent and scope downgrade?](#143-how-does-the-oauth-authorization-server-handle-consent-and-scope-downgrade)
- [144: What are the security trade-offs of storing tokens in a database for a server app?](#144-what-are-the-security-trade-offs-of-storing-tokens-in-a-database-for-a-server-app)
- [145: How do you design a login flow for a mobile app?](#145-how-do-you-design-a-login-flow-for-a-mobile-app)
- [146: Why is the OAuth 2.0 security BCP important for a company with many apps?](#146-why-is-the-oauth-20-security-bcp-important-for-a-company-with-many-apps)
- [147: How does a gateway help with OAuth at scale?](#147-how-does-a-gateway-help-with-oauth-at-scale)
- [148: What is the risk of trusting identity headers from the network?](#148-what-is-the-risk-of-trusting-identity-headers-from-the-network)
- [149: How do you monitor OAuth in production?](#149-how-do-you-monitor-oauth-in-production)
- [150: What is the most important thing to get right when you design an OAuth and OIDC system?](#150-what-is-the-most-important-thing-to-get-right-when-you-design-an-oauth-and-oidc-system)

---

# Easy Questions (1-50)

## 1: What is OAuth 2.0?

OAuth 2.0 is an authorization framework. It lets a user give a third-party app limited access to their data on another service, without giving that app their password. The app gets an access token from an authorization server and uses it to call an API. OAuth 2.0 is defined in RFC 6749.

## 2: What is OpenID Connect and how does it differ from OAuth 2.0?

OpenID Connect (OIDC) is a layer on top of OAuth 2.0 for authentication. OAuth 2.0 tells you what an app can access. OIDC tells you who the user is. OIDC adds the ID token, the `openid` scope, the userinfo endpoint and the discovery document. OAuth 2.0 alone does not define a standard way to read the user's identity.

## 3: What are the four roles in OAuth 2.0?

The four roles are the resource owner (usually the end user), the client (the app that wants access), the authorization server (issues tokens after the user agrees) and the resource server (the API that accepts the access token and returns data). Sometimes the authorization server and the resource server are run by the same company, but they are still separate roles.

## 4: What is the difference between an authorization server and a resource server?

The authorization server handles login, consent and token issuance. It has the `/authorize` and `/token` endpoints. The resource server hosts the protected data and checks every access token before it returns anything. A resource server should not issue tokens, and an authorization server should not serve business data.

## 5: What is a confidential client and what is a public client?

A confidential client can keep a secret, so it has a client ID and a client secret. A server-side web app is a typical example. A public client cannot keep a secret, such as a single-page app or a mobile app, because anyone can read the code or the app package. Public clients must use PKCE and should not carry a client secret.

## 6: What is an access token?

An access token is a credential that the client sends to a resource server to call an API. It usually has a short lifetime, such as 5 to 15 minutes. It can be a JWT or an opaque random string. The resource server decides whether to accept it based on its signature, its claims and its scopes.

## 7: What is a refresh token?

A refresh token is a longer-lived credential that the client uses to get a new access token when the old one expires. It is only sent to the authorization server's token endpoint, never to a resource server. Because it lasts longer, it must be stored carefully and often rotated.

## 8: What is an ID token?

An ID token is a JWT defined by OpenID Connect. It tells the client who the user is and how they logged in. The client reads it, and it must not be sent to an API as a credential. Its audience is the client ID, not the API.

## 9: What is a scope?

A scope is a name for a permission, such as `orders:read` or `profile`. The client asks for scopes in the authorization request, the user approves them on the consent screen, and the access token records what was granted. Resource servers check scopes before they allow an action.

## 10: What is the authorization code grant?

The authorization code grant is the most common flow for web apps. The browser is sent to the authorization server. After the user logs in and agrees, the server redirects back to the client with a short-lived code. The client's back end then trades that code for tokens at the token endpoint. The tokens never pass through the browser URL.

## 11: What is the client credentials grant?

The client credentials grant is used when no user is involved, such as a background job or service calling another service. The client authenticates with its own ID and secret, and the authorization server returns an access token for that client. It is machine-to-machine access.

## 12: What is the implicit grant and why is it no longer recommended?

The implicit grant returned the access token straight in the redirect URL fragment, with no code exchange. It was made for browser apps before PKCE existed. Tokens in URLs can leak through browser history, logs and referrer headers, and there is no client authentication. OAuth 2.1 removes the implicit grant. Single-page apps should use the authorization code flow with PKCE.

## 13: What is the resource owner password credentials grant?

In this grant, the client collects the user's username and password and sends them to the token endpoint. It breaks the main idea of OAuth, because the app sees the password and the user cannot use MFA or consent screens properly. It is removed in OAuth 2.1. Modern apps should use the authorization code flow instead.

## 14: What is the device authorization grant?

The device authorization grant (RFC 8628) is for devices with no browser or a poor keyboard, such as smart TVs and CLI tools. The device asks the authorization server for a device code and a user code. The user opens a verification URL on another device, types the user code and approves the request. Meanwhile the device polls the token endpoint until the user finishes.

## 15: What is a redirect URI and why must it match exactly?

The redirect URI is the URL on the client where the authorization server sends the user after login. The authorization server must only send codes to URIs registered for that client. If it allows partial matches or wildcards, an attacker can send the code to a URL they control. OAuth 2.1 requires exact string matching.

## 16: What is the state parameter?

The `state` parameter is a random value the client creates before it redirects the user. It is sent to the authorization server, which returns it unchanged on the redirect. The client checks that the returned value matches the one it stored in the user's session. This stops cross-site request forgery on the callback.

## 17: What is the nonce parameter?

The `nonce` is a random value sent in the authorization request. The authorization server puts the same value in the ID token's `nonce` claim. The client checks that they match, which stops an attacker from replaying an old ID token into a new login. It is required for OpenID Connect flows that return an ID token from the browser.

## 18: What is PKCE?

PKCE (Proof Key for Code Exchange, RFC 7636) is a way to protect the authorization code. The client creates a random `code_verifier`, sends a hash of it as the `code_challenge` in the authorization request, and sends the raw verifier when it exchanges the code. An attacker who steals the code cannot use it without the verifier. OAuth 2.1 requires PKCE for all clients.

## 19: What is a bearer token?

A bearer token can be used by anyone who holds it. The resource server does not check who is presenting it, only that it is valid. That is why bearer tokens must be sent only over HTTPS and kept short-lived. Sender-constrained tokens such as DPoP are a way to reduce this risk.

## 20: How does a client send a bearer token to an API?

The client adds an `Authorization` header with the scheme `Bearer`, followed by one space and the token:

```http
GET /orders HTTP/1.1
Host: api.example.com
Authorization: Bearer eyJhbGciOiJSUzI1NiIsImtpZCI6IjEifQ.eyJzdWIiOiIxMjMifQ.signature
```

The token must never be placed in the URL query string, because URLs end up in logs and browser history.

## 21: What is a JWT and what are its three parts?

A JSON Web Token (JWT, RFC 7519) is a string with three base64url parts separated by dots: a header, a payload (the claims) and a signature. The header says which algorithm and key were used. The payload holds claims such as the issuer and expiry time. The signature lets the receiver check that the token was not changed. A JWT is signed, not encrypted, so anyone can read its payload.

## 22: What are the standard JWT claims iss, sub, aud, exp and iat?

`iss` is the issuer, the server that created the token. `sub` is the subject, usually the user ID. `aud` is the audience, the intended recipient such as an API identifier or a client ID. `exp` is the expiry time as a Unix timestamp in seconds. `iat` is the time the token was issued. A resource server should check `iss`, `aud` and `exp` at least.

## 23: What is the OpenID Connect discovery document?

The discovery document is a JSON file at `/.well-known/openid-configuration` under the issuer URL. It lists the endpoints and supported features of the provider, such as `authorization_endpoint`, `token_endpoint`, `jwks_uri` and `userinfo_endpoint`. Clients read it once and use it, so they do not need to hardcode URLs.

## 24: What is the JWKS endpoint?

The JWKS endpoint (the `jwks_uri` in the discovery document) publishes the public keys that the authorization server uses to sign tokens. It returns a JSON Web Key Set. Each key has a `kid` (key ID) so the verifier can pick the right key. Resource servers fetch these keys to verify signatures without calling the server for every request.

## 25: What is the userinfo endpoint?

The userinfo endpoint returns claims about the user, such as name, email and picture. The client calls it with an access token that has the `openid` scope, and the response depends on the other scopes granted, such as `profile` or `email`. It is an OIDC feature, and it is useful when you do not want to put every claim into the ID token.

## 26: What is the token endpoint?

The token endpoint is where the client sends a code, refresh token or client credentials and gets tokens back. It is called from the server side in confidential flows. It is the only place where the authorization code is exchanged, and it is also used to refresh tokens.

## 27: What is the authorization endpoint?

The authorization endpoint is where the browser is sent to start a login. The client passes parameters such as `client_id`, `redirect_uri`, `response_type`, `scope`, `state` and the PKCE challenge. The user logs in and approves the request there. The client never sees the user's password.

## 28: What are the standard OpenID Connect scopes?

The standard scopes are `openid`, `profile`, `email`, `address` and `phone`. The `openid` scope is required to get an ID token. `profile` adds claims such as name and picture, `email` adds `email` and `email_verified`, and `address` and `phone` add their own claims. Each one maps to a set of claims the provider may return.

## 29: What does the openid scope do?

The `openid` scope turns an OAuth 2.0 request into an OpenID Connect request. Without it, the authorization server does not return an ID token, and the userinfo endpoint is not available. It is the switch that makes the flow an authentication flow.

## 30: What is the difference between authentication and authorization?

Authentication answers "who are you?" and is handled by logging the user in, usually through OIDC. Authorization answers "what are you allowed to do?" and is handled by scopes, roles and policies. OAuth 2.0 is mainly about authorization, and OIDC adds authentication on top of it.

## 31: What is consent?

Consent is the step where the user sees which app is asking for access and which scopes it wants, and then agrees or refuses. The authorization server records the consent so the user does not have to agree again next time, unless the scopes change or the app forces a new prompt.

## 32: What fields are in a token endpoint response?

A typical successful response is a JSON object with `access_token`, `token_type` (usually `Bearer`), `expires_in` (lifetime in seconds), and often `refresh_token`, `scope` and `id_token`. Errors come back as JSON with an `error` code, such as `invalid_grant`, and an optional `error_description`.

## 33: What does expires_in mean?

`expires_in` is the number of seconds until the access token expires, counted from when the response was sent. The client should store the expiry time, for example as an absolute timestamp, and refresh a little before it runs out. Waiting for a 401 response from the API is a worse way to find out.

## 34: What is token revocation?

Token revocation (RFC 7009) lets a client tell the authorization server to invalidate a refresh token or access token. The client sends a POST request to the revocation endpoint. Revoking a refresh token usually also invalidates access tokens made from it, depending on the server. Revocation is common at logout.

## 35: What is token introspection?

Token introspection (RFC 7662) lets a resource server ask the authorization server whether a token is active. The resource server sends the token to the introspection endpoint and gets back a JSON object with `active`, `scope`, `exp` and other fields. It is useful for opaque tokens, because the resource server cannot read them on its own.

## 36: What is a client secret and should you put it in a browser app?

A client secret is a password that a confidential client uses to authenticate to the token endpoint. It must stay on the server. If you put it in a browser app, anyone can read it from the JavaScript bundle. Browser and mobile apps should be public clients with PKCE instead.

## 37: What is a grant type?

A grant type is the name of the flow used to get tokens, such as `authorization_code`, `client_credentials`, `refresh_token` or `urn:ietf:params:oauth:grant-type:device_code`. The client sends it as the `grant_type` parameter to the token endpoint. Each grant type has its own rules for which other parameters are needed.

## 38: What is a response type?

A response type is the value of the `response_type` parameter in the authorization request. `code` asks for an authorization code, which is the modern choice. `token` and `id_token token` are implicit or hybrid types. Under OAuth 2.1, you should use `code` with PKCE.

## 39: Why should you not use email as the user identifier?

Emails can change, can be reused by other people, and are not always verified. The `sub` claim is stable for a user at a given issuer. The stable identifier for a user is the pair of `iss` and `sub`. Store that pair, and use email only as a display value or for matching during account linking with care.

## 40: What is a relying party?

A relying party (RP) is the OIDC term for a client that relies on the provider to authenticate users. In OIDC documents, the RP is the app that starts login and receives the ID token. The OpenID Provider (OP) is the authorization server that performs the login.

## 41: What is the difference between front-channel and back-channel communication?

Front-channel communication goes through the user's browser, for example redirects that carry the authorization code or the ID token in the URL. Back-channel communication goes directly from one server to another, for example the token exchange. Back-channel messages are safer for secrets because the browser never sees them.

## 42: What is single sign-on?

Single sign-on (SSO) means a user logs in once at an identity provider and then gets into several apps without logging in again. Each app uses OIDC or SAML to check the user's identity with the same provider. The provider keeps its own session that makes this work.

## 43: What happens behind a Sign in with Google button?

The app redirects the browser to Google's authorization endpoint with a client ID, a redirect URI, scopes such as `openid email`, a state value and a PKCE challenge. After the user logs in and consents, Google redirects back with a code. The app exchanges the code at Google's token endpoint, checks the ID token and creates its own session for the user.

## 44: What is a client ID?

A client ID is a public identifier that the authorization server gives to a registered app. It is sent in every authorization request and token request. It is not a secret. Its main jobs are to tell the server which app is asking and to set the audience of the ID token.

## 45: Why must OAuth traffic use HTTPS?

Authorization codes, access tokens and refresh tokens are all bearer secrets in transit. Over plain HTTP, a network attacker can read them and reuse them. All endpoints, including redirect URIs, should use HTTPS. Only localhost redirects are commonly allowed for development.

## 46: What does the offline_access scope do?

The `offline_access` scope asks the authorization server to issue a refresh token along with the access token. Without it, many servers return only an access token and the client must send the user through login again when the access token expires. Some providers use other ways to request refresh tokens.

## 47: What is a service account in OAuth?

A service account is an identity for a non-human client, such as a batch job or an internal service. It is registered like any other client and uses the client credentials grant. It has its own permissions, which keeps machine access separate from user access.

## 48: Why should access tokens be short-lived?

A stolen access token can be used until it expires, and most systems cannot revoke JWTs before then. A short lifetime keeps the window small. Refresh tokens handle the longer session, so the client can get a fresh access token without asking the user to log in again.

## 49: What is the token type field?

The `token_type` field tells the client how to use the access token. For bearer tokens it is `Bearer`. For DPoP-bound tokens it is `DPoP`, and the client must also send a DPoP proof header. Clients should check this field rather than assume `Bearer`.

## 50: What is a claim?

A claim is a piece of information in a token, written as a name and value pair in the JWT payload. Examples are `sub`, `email`, `scope` and `roles`. Standard claims are defined by the JWT and OIDC specs. Custom claims are added by the provider and need a clear naming scheme, such as a URL-style name, to avoid clashes.

# Moderate Questions (51-100)

## 51: How does the authorization code flow with PKCE work, step by step?

The client creates a random verifier and a state value, and derives the challenge from the verifier with SHA-256. It sends the user to the authorization endpoint with the challenge and state. After login, the server redirects back with a code and the same state. The client checks the state, then sends the code and the original verifier to the token endpoint. The server hashes the verifier and compares it with the stored challenge before it returns tokens.

## 52: How do you build the login redirect with openid-client v6?

Use the helper functions to create the random values and the authorization URL. Store the values in the user's session, not in a shared store:

```js
import * as client from "openid-client";

// config is the Configuration object from client.discovery()
export async function startLogin(req, res, config) {
  const codeVerifier = client.randomPKCECodeVerifier();
  const codeChallenge = await client.calculatePKCECodeChallenge(codeVerifier);
  const state = client.randomState();
  const nonce = client.randomNonce();

  req.session.oauth = { codeVerifier, state, nonce };

  const url = client.buildAuthorizationUrl(config, {
    redirect_uri: "https://app.example.com/callback",
    scope: "openid profile email",
    code_challenge: codeChallenge,
    code_challenge_method: "S256",
    state,
    nonce,
  });
  res.redirect(url.href);
}
```

Store the values in the server session, since the browser must not be trusted to hold the verifier.

## 53: How do you exchange the code for tokens with openid-client v6?

Call `authorizationCodeGrant` with the configuration, the full callback URL and a checks object. The checks hold the PKCE verifier, the expected state and the expected nonce, so the library can verify them for you:

```js
import * as client from "openid-client";

export async function finishLogin(req, config) {
  const { codeVerifier, state, nonce } = req.session.oauth;
  delete req.session.oauth; // one-time use

  const currentUrl = new URL(req.originalUrl, "https://app.example.com");
  const tokens = await client.authorizationCodeGrant(config, currentUrl, {
    pkceCodeVerifier: codeVerifier,
    expectedState: state,
    expectedNonce: nonce,
    idTokenExpected: true,
  });

  const claims = tokens.claims(); // parsed and checked ID token claims
  return {
    accessToken: tokens.access_token,
    refreshToken: tokens.refresh_token,
    claims,
  };
}
```

The library checks the ID token signature and claims as part of the call. Your app should still decide what the `sub` means for its own user table.

## 54: How do you load the provider settings with openid-client v6?

Call `discovery` once at startup with the issuer URL, the client ID and the client secret. It fetches the discovery document and returns a `Configuration` object that the other functions use. Cache that object, since discovery makes network calls:

```js
import * as client from "openid-client";

export const config = await client.discovery(
  new URL("https://auth.example.com"),
  process.env.OIDC_CLIENT_ID,
  process.env.OIDC_CLIENT_SECRET,
);
```

Confidential clients use this form. A public client, such as a CLI, passes no secret and uses its own auth method.

## 55: How do you verify an ID token signature and claims with jose?

Use `createRemoteJWKSet` for the keys and `jwtVerify` with the issuer, audience and allowed algorithms. The remote set caches keys and refetches them when a new `kid` shows up:

```js
import { createRemoteJWKSet, jwtVerify } from "jose";

const JWKS = createRemoteJWKSet(
  new URL("https://auth.example.com/.well-known/jwks.json"),
);

export async function verifyIdToken(idToken, clientId) {
  const { payload } = await jwtVerify(idToken, JWKS, {
    issuer: "https://auth.example.com",
    audience: clientId,
    algorithms: ["RS256"],
    clockTolerance: 30,
  });
  return payload;
}
```

The `jwks_uri` should come from the discovery document, so you do not have to hardcode it.

## 56: How does a resource server validate a JWT access token with jose?

The API uses the same `jwtVerify` call, but the audience is the API identifier, not the client ID. It rejects tokens for other audiences even if the signature is valid:

```js
import express from "express";
import { createRemoteJWKSet, jwtVerify } from "jose";

const JWKS = createRemoteJWKSet(
  new URL("https://auth.example.com/.well-known/jwks.json"),
);

async function requireToken(req, res, next) {
  const header = req.get("authorization") ?? "";
  const [scheme, token] = header.split(" ");
  if (scheme !== "Bearer" || !token) {
    return res.status(401).set("WWW-Authenticate", "Bearer").end();
  }
  try {
    const { payload } = await jwtVerify(token, JWKS, {
      issuer: "https://auth.example.com",
      audience: "https://api.example.com",
      algorithms: ["RS256"],
    });
    req.auth = payload;
    next();
  } catch (err) {
    res
      .status(401)
      .set("WWW-Authenticate", 'Bearer error="invalid_token"')
      .end();
  }
}

const app = express();
app.get("/orders", requireToken, (req, res) => {
  res.json({ user: req.auth.sub });
});
```

## 57: How do you get a machine token with the client credentials grant in openid-client v6?

Call `clientCredentialsGrant` with the configuration and the scopes you need. The result is an access token for the client itself, with no user attached:

```js
import * as client from "openid-client";

const tokens = await client.clientCredentialsGrant(config, {
  scope: "orders:read",
});
console.log(tokens.access_token, tokens.expires_in);
```

Cache the token until shortly before it expires, instead of asking for a new one on every call.

## 58: How do you refresh an access token with openid-client v6?

Call `refreshTokenGrant` with the configuration and the stored refresh token. If the server rotates refresh tokens, it returns a new one, and you must save it and discard the old one:

```js
import * as client from "openid-client";

export async function refreshSession(session, config) {
  const tokens = await client.refreshTokenGrant(config, session.refreshToken);
  session.accessToken = tokens.access_token;
  session.expiresAt = Date.now() + tokens.expires_in * 1000;
  if (tokens.refresh_token) {
    session.refreshToken = tokens.refresh_token;
  }
  return session;
}
```

If the server returns `invalid_grant`, the session is over and the user has to log in again.

## 59: What is refresh token rotation and reuse detection?

Rotation means every refresh issues a new refresh token and invalidates the old one. Reuse detection means that if an old refresh token is used again, the server assumes it was stolen. It then revokes the whole token family, which is every token issued from that login. This limits the damage from a stolen refresh token, because the attacker's copy stops working once the real client has used it.

## 60: How do you handle an expired access token in an API client?

Check the expiry time before each call, and refresh early, for example 30 seconds before it runs out. If an API still returns 401 with `invalid_token`, refresh once and retry the request. Do not retry forever, and do not refresh on every request, because that hammers the token endpoint and may trigger rate limits.

## 61: How do you run the device flow with openid-client v6?

Start the flow with `initiateDeviceAuthorization`, show the user the verification URI and user code, then poll the token endpoint with `pollDeviceAuthorizationGrant` until the user finishes:

```js
import * as client from "openid-client";

const deviceResponse = await client.initiateDeviceAuthorization(config, {
  scope: "openid profile",
});
console.log(
  `Open ${deviceResponse.verification_uri} and enter ${deviceResponse.user_code}`,
);

const tokens = await client.pollDeviceAuthorizationGrant(
  config,
  deviceResponse,
);
console.log(tokens.access_token);
```

The polling loop must respect the `interval` the server gives. If it gets `slow_down`, it must wait longer.

## 62: How do you call the userinfo endpoint with openid-client v6?

Use `fetchUserInfo` with the configuration, the access token and the expected subject. Passing the ID token's `sub` makes the library check that the user info belongs to the same person:

```js
import * as client from "openid-client";

const userInfo = await client.fetchUserInfo(
  config,
  tokens.access_token,
  tokens.claims().sub,
);
console.log(userInfo.email, userInfo.name);
```

Use the userinfo response for profile data, but keep the `sub` check. A mismatch means something is wrong.

## 63: Why should an ID token not be sent to an API?

The ID token is meant for the client. Its audience is the client ID, so an API should reject it. If an API accepts ID tokens as access tokens, a token issued for one app can be used against another API that trusts the same provider. Always send the access token to APIs and keep the ID token inside the app.

## 64: Why must a resource server check the aud claim?

The audience claim says which service the token is for. A valid token issued for another API still has a valid signature. If the API does not check `aud`, a token meant for a different service can be used here. Each API should require its own identifier in `aud`, and it should reject anything else.

## 65: What does checking the iss claim protect against?

The issuer check makes sure the token came from the authorization server you trust. Without it, a token signed by another server with keys the API also trusts could be accepted. The check must match the issuer string exactly, including the trailing slash if the provider uses one.

## 66: How does clock skew affect JWT validation?

`exp`, `nbf` and `iat` depend on the clocks of the issuer and the verifier. If the clocks differ, valid tokens can look expired or not yet valid. `jwtVerify` accepts a `clockTolerance` option in seconds to allow a small difference. Keep the value small, such as 30 to 60 seconds, and fix the clocks with NTP instead of raising the tolerance.

## 67: Why must you list the allowed algorithms when you verify a JWT?

The header of a JWT says which algorithm was used, and that header is controlled by whoever sent the token. If the verifier trusts the header, an attacker can pick a weak or unexpected algorithm. Passing an `algorithms` allowlist, such as `['RS256']`, makes the library reject everything else. This is the main defense against the `none` and key confusion attacks.

## 68: How do key IDs and key rotation work?

The `kid` header names the key that signed the token. When the provider rotates keys, it publishes the new key in the JWKS and signs new tokens with it. Verifiers look up the `kid` in the JWKS. If the `kid` is unknown, the verifier should refetch the JWKS once, with rate limits, and then fail if the key is still missing.

## 69: How should you design scopes for an API?

Use scopes that match the actions a client needs, such as `orders:read` and `orders:write`. Keep them coarse enough to be understood by users and fine enough to limit access. Give clients the smallest set they need, and check the scope on each endpoint. Avoid one broad scope that grants everything, and avoid putting user data into scope names.

## 70: What is the resource parameter (RFC 8707)?

The `resource` parameter names the API that the token is for, using its URI. The authorization server uses it to set the `aud` claim and to choose which API the token is valid for. It is useful when one client calls several APIs and each should get its own token. It is safer than using scopes alone to pick the audience.

## 71: How do you request a token for a specific API with client credentials?

Send the `resource` (or the provider's audience parameter) with the token request, so the token's `aud` is the API you call. Providers differ on the name, so read the provider's docs. The point is that each API gets a token with its own audience, so a token for one API cannot be replayed against another.

## 72: Where should the state value be stored, and how do you check it?

Store the state in the user's server-side session or in a short-lived signed cookie that is tied to the login attempt. On the callback, compare the returned `state` with the stored one and reject the request if they differ or if it is missing. Delete the stored value after one use so it cannot be replayed.

## 73: Why is the nonce check useful when the code flow is used?

With the code flow, the ID token is returned from the token endpoint over a direct server call, so the nonce is less critical than with the implicit flow. Still, the check costs nothing and protects you if the app ever returns an ID token from the browser. Many OIDC clients check it on every login to keep one code path for all flows.

## 74: How does OIDC RP-initiated logout work?

The app redirects the browser to the provider's `end_session_endpoint`. It can add `id_token_hint` so the provider knows which session to end, and `post_logout_redirect_uri` to send the user back to a registered page. The provider then clears its session. The app should also clear its own session cookie, because the provider does not control that.

## 75: What are front-channel and back-channel logout?

Front-channel logout loads a logout URL in the user's browser for each app, usually in hidden iframes. It can fail when browsers block third-party cookies. Back-channel logout has the provider send a signed logout token by server-to-server request to each app's endpoint. Back-channel is more reliable, because it does not depend on the browser.

## 76: Where should a single-page app store tokens?

Keep tokens in memory when you can, so they are lost on page reload and the app gets new ones with a silent flow or a refresh. Avoid `localStorage` and `sessionStorage`, because any script on the page, including injected third-party code, can read them. The safest choice for long sessions is a backend-for-frontend, where tokens never reach the browser.

## 77: What is the backend-for-frontend (BFF) pattern?

A BFF is a small server that sits between the browser and the APIs. The browser talks to the BFF with an HttpOnly, Secure, SameSite cookie. The BFF runs the OAuth flow as a confidential client, stores the tokens on the server and calls the APIs with the access token. The browser never sees a token, which removes a large part of the token theft risk.

## 78: How do you protect a route with a session cookie in a BFF?

The BFF checks the cookie on each request and looks up the session. If the session is missing, it returns 401. If the access token is close to expiry, it refreshes it on the server before calling the API. This is a sketch and not a full library, but the idea holds:

```js
import express from "express";

function requireSession(req, res, next) {
  const session = req.session;
  if (!session?.accessToken) {
    return res.status(401).end();
  }
  req.accessToken = session.accessToken;
  next();
}

const app = express();
app.get("/api/orders", requireSession, async (req, res) => {
  const upstream = await fetch("https://api.example.com/orders", {
    headers: { Authorization: `Bearer ${req.accessToken}` },
  });
  res.status(upstream.status).json(await upstream.json());
});
```

## 79: What is the difference between 401 and 403 for API errors?

401 means the request has no valid credentials, such as a missing or expired token. The response should include a `WWW-Authenticate` header. 403 means the client is known but is not allowed to do this action, such as a missing scope. For a scope problem, the RFC 6750 error is `insufficient_scope`, sent with 403.

## 80: How do you compare local JWT validation with token introspection?

Local validation checks the signature and claims in the API process, so it is fast and does not depend on the authorization server for each request. Introspection asks the server on every call, so it sees revocations right away but adds latency and load. A common mix is short-lived JWTs checked locally, with introspection only for high-risk actions or opaque tokens.

## 81: What is pushed authorization request (PAR)?

PAR (RFC 9126) lets the client send the authorization request parameters to the server over a back-channel POST first. The server returns a `request_uri`, and the client sends the browser there. The parameters never appear in the browser URL, and the client authenticates before the user starts. PAR is part of the FAPI profile and is recommended for high-security apps.

## 82: What is the difference between PAR and the JAR request object?

PAR sends the parameters to the server with a POST, and the browser only sends a short `request_uri`. JAR (RFC 9101) signs the parameters inside a JWT called a request object. PAR protects the parameters from tampering in the browser, and JAR also proves who signed them. Many providers support PAR, and some support both.

## 83: How do you handle several identity providers or tenants in one app?

Keep a list of issuers, each with its own client ID and secret, and pick the right configuration from the user's choice or from the email domain. Store the `iss` with every user identity. Never trust a token from an issuer you do not have in your list, even if its signature checks out.

## 84: What is max_age and why does it matter?

`max_age` is an authorization request parameter that asks the provider to re-authenticate the user if their last login is older than the given number of seconds. The ID token then includes an `auth_time` claim. The client can check it for sensitive actions. The `maxAge` check in openid-client makes sure `auth_time` is present and recent.

## 85: How do you identify a user safely from an ID token?

Use the pair of `iss` and `sub`. Verify the signature, the issuer, the audience and the expiry first. Then store the pair in your user table as the stable key. Do not use a name or an email as the key, since those can change or be set by the user.

## 86: Why are session cookies set with HttpOnly, Secure and SameSite?

HttpOnly keeps the cookie away from JavaScript, so an XSS bug cannot read it. Secure sends it only over HTTPS. SameSite limits when the browser sends the cookie on cross-site requests, which reduces CSRF risk. Using `SameSite=Lax` or `Strict` is a strong default for session cookies.

## 87: What is the difference between client_secret_basic and private_key_jwt?

`client_secret_basic` sends the client ID and secret in an HTTP Basic Authorization header to the token endpoint. `private_key_jwt` has the client sign a JWT with its private key, and the server checks it with the public key. The second method means no shared secret is sent over the network, so it is stronger, and many high-security setups prefer it.

## 88: Why is the S256 PKCE method used instead of plain?

With `plain`, the challenge is the verifier itself. Anyone who sees the authorization request can read the verifier, so PKCE gives no protection. With `S256`, the challenge is the SHA-256 hash of the verifier, encoded in base64url. Only the hash is sent in the front channel, so an attacker cannot recover the verifier from it.

## 89: How do you test JWT validation without a real provider?

Generate a key pair in the test, sign a token with `SignJWT`, and verify it with the matching public key. Test both good and bad cases: wrong issuer, wrong audience, expired token, wrong algorithm and an unknown `kid`. Use `jwtVerify` with a local key set for these tests:

```js
import { generateKeyPair, SignJWT, jwtVerify } from "jose";

const { publicKey, privateKey } = await generateKeyPair("RS256");

const token = await new SignJWT({ scope: "orders:read" })
  .setProtectedHeader({ alg: "RS256", kid: "test-1" })
  .setIssuer("https://auth.example.com")
  .setAudience("https://api.example.com")
  .setSubject("user-42")
  .setExpirationTime("5m")
  .sign(privateKey);

const { payload } = await jwtVerify(token, publicKey, {
  issuer: "https://auth.example.com",
  audience: "https://api.example.com",
});
console.log(payload.sub); // user-42
```

## 90: What happens when a user revokes consent for an app?

The provider removes the app's grant, and it usually revokes the refresh tokens for that user and client. Access tokens still work until they expire, unless the provider checks grants on each call. The app should handle `invalid_grant` on refresh by ending the local session and asking the user to log in again.

## 91: How should a client handle OAuth error responses?

Read the `error` field and the optional `error_description`, and log the error code, not the full response with tokens. Common codes are `invalid_request`, `invalid_client`, `invalid_grant`, `unauthorized_client` and `access_denied`. Show the user a simple message, and do not show the raw description, which may include details that help an attacker.

## 92: What are the token endpoint auth methods?

The main ones are `client_secret_basic` (secret in the Basic header), `client_secret_post` (secret in the form body), `private_key_jwt` (signed JWT) and `none` (for public clients). The provider lists the methods it supports in the discovery document as `token_endpoint_auth_methods_supported`. openid-client uses `client_secret_basic` by default.

## 93: How should you cache JWKS keys and handle fetch failures?

Cache the keys in memory, since they change rarely. Refetch when a token has an unknown `kid`, but limit how often you refetch so an attacker cannot make you hammer the JWKS endpoint. If the fetch fails, keep using the cached keys for a while, and fail closed if there are no cached keys at all. `createRemoteJWKSet` already handles caching and cooldowns.

## 94: Is decoding a JWT the same as validating it?

No. Decoding only reads the header and payload, and anyone can create a JWT that decodes fine. Validation checks the signature, the issuer, the audience, the algorithm and the expiry. jose has `decodeJwt` and `decodeProtectedHeader` for reading a token, and `jwtVerify` for checking one. Only use the payload after `jwtVerify` has passed.

## 95: Where should roles and permissions go, in scopes or claims?

Scopes are good for coarse access to an API, such as which operations a client can call. Roles and fine-grained permissions can go in custom claims, for example a `roles` array. Long lists of groups make tokens large, so keep claims short, or fetch the details from the API when you need them. Document what each claim means, and treat the resource server as the place where the final decision is made.

## 96: What is the difference between an OAuth scope and an RBAC role?

A scope is part of what the user agreed to give the client. A role is a set of permissions the user has in your system. Scopes limit what the client can do on behalf of the user, while roles limit what the user can do in the app. A request is allowed only if both allow it, so a user with an admin role still needs the admin scope when the client is limited.

## 97: How do you handle step-up authentication?

When an action needs a stronger login, such as a payment, the API returns an error that asks for a higher level, for example `insufficient_user_authentication` with an `acr_values` hint. The client then starts a new authorization request with `acr_values` or `max_age=0`, so the user logs in again with MFA. The new token then has the claim that shows the higher level.

## 98: What is the difference between a refresh token lifetime and a session lifetime?

The refresh token lifetime is set by the authorization server and decides how long the client can get new access tokens without a login. The session lifetime is the time your app keeps the user signed in, which can be set by your own cookie rules. Keep them aligned on purpose. A session that outlives its refresh token will fail the next time it refreshes.

## 99: How do you sign a user out of your app when the provider session is still active?

Clear your own session first, so your app stops trusting the user. Then, if you also want to end the provider session, redirect to the provider's logout endpoint. If you skip the provider step, the user can log back in to your app with one click, since the provider still has them logged in. Both steps are needed when the user expects a full sign-out.

## 100: How do you cache client credentials tokens in a service?

Keep the token and its expiry in memory, and refresh it when it has less than a minute left. Use one shared promise for in-flight requests, so ten parallel calls do not cause ten token requests at once. Never store the client secret in the token cache, and never write the access token to logs.

# Advanced Questions (101-150)

## 101: How does an authorization code injection attack work, and how does PKCE stop it?

In this attack, the attacker gets a valid authorization code for their own account and tricks the victim's client into using it. If the client does not bind the code to its own login attempt, the victim's session can end up linked to the attacker's account. PKCE stops this because the code can only be exchanged by the client that holds the verifier for its own challenge. The attacker's code fails at the token endpoint.

## 102: How does an authorization code interception attack work?

A malicious app on the same device, or a network observer, can see the redirect that carries the code. With a public client, it could exchange the code for tokens if nothing else is required. PKCE fixes this because the verifier is never sent in the redirect, so a stolen code is useless without it.

## 103: What is a mix-up attack, and how does the iss parameter help?

In a mix-up attack, a client talks to two authorization servers at once, and an attacker makes it send a code from one server to the other. The client then sends the victim's credentials or code to the wrong place. RFC 9207 adds an `iss` parameter to the authorization response, so the client can check that the code came from the server it started with. OIDC clients also check the `iss` in the ID token.

## 104: How does state stop a CSRF attack on the callback?

Without `state`, an attacker can start a login in their own account and send the victim a callback URL with the attacker's code. The victim's browser then links the attacker's account to the victim's session, which is a login CSRF. The `state` value is bound to the victim's session, so a callback without the correct value is rejected.

## 105: What is an open redirect in OAuth, and how do you prevent it?

An open redirect happens when the app sends the user to any URL given in a parameter after login, such as `return_to`. Attackers use this to send victims to phishing pages, sometimes with a token attached. Fix it by only allowing relative paths on your own site, or a fixed list of return URLs, and by never redirecting to a URL from the request without a check.

## 106: What is the confused deputy problem in OAuth?

A confused deputy is a service that uses its own authority to act for a request it should not trust. For example, an API accepts any valid token from the same provider, so an attacker's app can use its own token to make the API act on another user's data. Audience checks, scope checks and per-user authorization in the API reduce this risk.

## 107: What is the alg none attack?

Early JWT libraries accepted a token with `"alg": "none"` in the header and no signature. An attacker could then craft any payload and it would be accepted. Good libraries refuse `none` unless the app asks for it. Passing an explicit `algorithms` list, as `jwtVerify` allows, rules it out.

## 108: What is the RS256 to HS256 key confusion attack?

The API expects RS256 tokens and has the RSA public key. An attacker signs a token with HS256 and uses the public key bytes as the HMAC secret. If the verifier picks the algorithm from the header and treats the public key as an HMAC key, the forged token passes. The fix is to pin the algorithm for each key and never accept HMAC with an asymmetric key.

## 109: What are the risks of the jku and x5u headers?

The `jku` header gives a URL for the key set, and `x5u` gives a URL for a certificate. If the verifier fetches whatever URL the token gives, an attacker can point it at their own keys, or make the server fetch internal URLs (SSRF). Verifiers should ignore these headers and use only the trusted JWKS URL from configuration or discovery.

## 110: Why should tokens stay out of URLs?

URLs are written to server logs, proxy logs, browser history and the Referer header sent to third-party sites. A token in a URL can leak to any of these places. This is why the implicit flow fragment is discouraged and why the authorization code, not the token, goes in the redirect. Even the code is short-lived, so it is less risky there.

## 111: What does OAuth 2.1 change compared with OAuth 2.0?

OAuth 2.1 gathers current best practices into one spec. It requires PKCE for all authorization code clients, removes the implicit and password grants, requires exact redirect URI matching, and says refresh tokens for public clients must be sender-constrained or rotated. It also drops bearer tokens in query strings, so tokens must go in the header.

## 112: What does RFC 9700 recommend?

RFC 9700, the OAuth 2.0 Security Best Current Practice, lists the attacks that matter and what to do about them. It recommends PKCE for all clients, exact redirect URI matching, no implicit or password grants, short-lived access tokens and refresh token rotation for public clients. It also recommends sender-constrained tokens and tells providers to check the `iss` and `aud` claims.

## 113: How does refresh token rotation with reuse detection work in practice?

Each refresh token is linked to a token family, which is one login session. When a refresh happens, the server issues a new refresh token and marks the old one as used. If a used token comes back, the server treats it as theft and revokes the whole family. The real client then has to log in again, and the attacker is locked out too.

## 114: What is a sender-constrained token, and why do bearer tokens carry more risk?

A sender-constrained token is bound to a key the client holds, so a stolen token cannot be used by another party. Bearer tokens have no such binding, so whoever holds the token can use it. The two main options are DPoP (RFC 9449) and mutual TLS (RFC 8705). Both let the resource server check that the caller also holds a private key or certificate.

## 115: How does DPoP work?

With DPoP, the client makes a key pair and sends a DPoP proof with each request. The proof is a JWT signed with the private key. It has the `htm` (HTTP method), `htu` (URL), `iat`, a unique `jti`, and an `ath` claim that is the hash of the access token. The access token includes a `cnf.jkt` claim with the thumbprint of the public key, so the server can check that the proof came from the same key.

## 116: How do you check a DPoP proof in a Node.js API with jose?

Read the header to get the public key, import it, verify the signature, then check the claims that tie the proof to this request and this token. Keep a store of recent `jti` values to block replay:

```js
import { createHash } from "node:crypto";
import {
  calculateJwkThumbprint,
  decodeProtectedHeader,
  importJWK,
  jwtVerify,
} from "jose";

export async function verifyDpopProof({
  proof,
  method,
  url,
  accessToken,
  tokenPayload,
  seenJti,
}) {
  const header = decodeProtectedHeader(proof);
  if (header.typ !== "dpop+jwt" || !header.jwk || header.jwk.d) {
    throw new Error("invalid DPoP header");
  }

  const key = await importJWK(header.jwk, header.alg);
  const { payload } = await jwtVerify(proof, key, { algorithms: [header.alg] });

  if (payload.htm !== method || payload.htu !== url)
    throw new Error("wrong request");
  if (Math.abs(Date.now() / 1000 - payload.iat) > 60)
    throw new Error("proof too old");
  if (await seenJti(payload.jti)) throw new Error("proof replayed");

  const ath = createHash("sha256").update(accessToken).digest("base64url");
  if (payload.ath !== ath) throw new Error("proof is for another token");

  const thumbprint = await calculateJwkThumbprint(header.jwk);
  if (tokenPayload.cnf?.jkt !== thumbprint) throw new Error("key mismatch");
  return thumbprint;
}
```

The `seenJti` function should store the value for a short time, longer than the allowed clock window.

## 117: What is mutual TLS for OAuth (RFC 8705)?

With mutual TLS, the client presents a certificate during the TLS handshake. The authorization server binds the access token to the certificate's thumbprint, which goes into the `cnf` claim as `x5t#S256`. The resource server then checks that the certificate on the request matches. It is strong, but it needs certificate management on every client, so it is common in banking and in service meshes.

## 118: What are the trade-offs between a SPA with PKCE and a BFF?

A SPA with PKCE is simple to deploy and has no server for auth. But tokens end up in the browser, where any XSS bug can read them, and refresh tokens are hard to protect. A BFF keeps tokens on the server behind an HttpOnly cookie, which is safer. The costs are an extra server to run, cookie and CSRF handling, and the BFF becoming a single point of failure.

## 119: What is token exchange (RFC 8693)?

Token exchange lets a service trade one token for another, for example a user token for a token that works on a downstream API. The request has `grant_type` set to the token exchange URN, a `subject_token` with the incoming token and its type, and an `audience` or `resource`. The new token can be narrower in scope. Services use it so that the user's identity flows through a chain of calls without passing the original token around.

## 120: How do you carry user identity through a chain of service calls?

Use token exchange at each hop, so each service gets a token with its own audience and only the scopes it needs. Keep the `sub` as the user, and add an `act` claim (actor) when a service acts for the user, so the audit log can show both parties. Do not forward the original user token to every service, because a leak then exposes the whole chain.

## 121: How do opaque tokens differ from JWTs for revocation?

An opaque token is a random string that means nothing on its own. The resource server must call introspection to learn anything, so revocation takes effect right away. A JWT can be checked without a network call, but the server cannot revoke it until it expires, unless the resource server checks a revocation list. The choice is a trade-off between speed and instant control.

## 122: How do you revoke a JWT access token before it expires?

Keep the lifetime short, so the window is small. For the rest, keep a deny list of `jti` values or user IDs with the time of the revocation, and check it on each request. The list only needs to hold entries until the longest token lifetime has passed. This adds a lookup to each request, but it is much cheaper than introspection for every call.

## 123: How do you choose token lifetimes?

Access tokens should be short, often 5 to 15 minutes, because they cannot be revoked easily. Refresh tokens can last days or weeks, with rotation and reuse detection. Idle timeouts for the user session are usually shorter than the absolute session timeout. The right values depend on how sensitive the data is and how often users would have to log in again.

## 124: How do you handle JWKS rotation safely at scale?

Publish the new key before you start signing with it, and keep the old key in the set until the last token signed with it has expired. Verifiers cache the set and refetch on an unknown `kid`, with a cooldown so a flood of bad tokens cannot cause a flood of fetches. Monitor the rate of unknown `kid` errors, since a spike means a bad rollout.

## 125: What does the ID token validation checklist say?

OIDC Core section 3.1.3.7 lists the checks. The client must check that the `iss` matches the expected issuer, the `aud` contains its client ID, the `azp` is the client when there are several audiences, the signature is valid for the algorithm it expects, the `exp` is in the future, the `iat` is recent, and the `nonce` matches if one was sent. If `max_age` was sent, `auth_time` must be present and recent. The `at_hash` must match the access token if it is present.

## 126: How does the PKCE downgrade attack work, and how do servers stop it?

In a downgrade attack, an attacker removes the `code_challenge` from the authorization request, so the server skips the PKCE check and the attacker can use a stolen code without a verifier. RFC 9700 recommends that servers require PKCE for every client, and that they reject a token request with a verifier when the code was issued without a challenge. Clients should also check the server's discovery document for `code_challenge_methods_supported` and fail if `S256` is missing.

## 127: What is the difference between the aud claim and the resource parameter in practice?

The `resource` parameter is sent by the client in the token request (RFC 8707). The authorization server uses it to pick the audience and to decide which API the token can call. The `aud` claim is what the resource server checks. If the server issues a token with the wrong `aud`, the API should reject it. A common mistake is to check only the signature and forget that the `aud` must match the API identifier.

## 128: How do you prevent token leakage through logs and error reporting?

Do not log request bodies for the token endpoint, the Authorization header or cookies. Set up your logger to redact keys such as `access_token`, `refresh_token`, `id_token`, `code` and `client_secret`. Error tracking tools also capture request data, so check their scrubbing rules. A leaked refresh token in a log is as bad as a leaked password, because it gives long-term access.

## 129: What is an authorization server mix-up in a multi-tenant SaaS app?

If your app supports many identity providers, an attacker who controls one provider can try to get your app to send a code or token for another provider to the wrong place. Fix it by using the `iss` value from the authorization response (RFC 9207), keeping a per-provider state and redirect URI, and never choosing the provider from a value the attacker can change in the callback.

## 130: What is the risk of SSRF through discovery and dynamic metadata?

Some apps let an admin enter an issuer URL, and the server then fetches `/.well-known/openid-configuration` from it. An attacker can enter an internal address such as a cloud metadata endpoint. Limit the allowed hosts, block private IP ranges after DNS resolution, disable redirects to other hosts, and set a short timeout. Also check that the `issuer` in the discovery document exactly matches the URL you asked for.

## 131: How does dynamic client registration work, and what are the risks?

Dynamic client registration (RFC 7591) lets a client register itself with a POST to the registration endpoint and get a client ID and secret back. It is common for developer tools and AI agent clients. The risk is that anyone can register an app with a name that looks like a trusted one, so the provider should limit redirect URIs, require approval for new clients or show a clear warning on the consent screen.

## 132: How do you validate a back-channel logout token?

A back-channel logout token is a JWT sent to a logout endpoint. Check that it is signed by the provider, that `iss` and `aud` match, and that `iat` is recent. It must contain the `events` claim with the key `http://schemas.openid.net/event/backchannel-logout`. It must not contain a `nonce`. Then end all local sessions that match the `sid` or `sub` in the token. Reject the token if any check fails.

## 133: What is the risk of an open token endpoint and how do you protect it?

The token endpoint accepts client secrets, so it is a target for brute force and credential stuffing. Rate limit by client ID and by IP, lock out or slow down after repeated failures, and use strong random secrets. Reject unknown or unused client IDs early. Log failures with enough detail to spot attacks, but never log the secret itself.

## 134: How do you model OAuth threats for a new app?

Start with a data flow diagram that shows the browser, the app, the authorization server and each API, and mark the trust boundaries between them. For each flow, ask what an attacker could steal, replay, or change, and which party could be wrong about the user. Then match each threat to a control, such as PKCE, exact redirect URIs, short tokens, audience checks or a BFF. Review the list again when you add a new client or API.

## 135: How do you test an OIDC integration end to end?

Run a local OpenID Provider in tests, such as a mock server or a container of an open-source provider, and point the discovery URL at it. Test the happy path, a wrong state, a wrong nonce, an expired ID token, a missing `openid` scope, a token for another audience, and a revoked refresh token. Keep the provider's signing keys in the test setup, so you can test key rotation and unknown `kid` values.

## 136: How does a service mesh change the way you use OAuth?

Inside a mesh, mutual TLS between services can prove which workload is calling. That is a workload identity, not a user identity. You can still send the user's access token in the header, but the mesh should not replace the audience and scope checks in each service. Use the mesh for transport security and identity of the caller, and use OAuth tokens for user and client authorization.

## 137: How do you handle a token that is valid but was issued before a password change or a permission change?

A JWT keeps its claims until it expires, so a role change may not show up for up to the token lifetime. For sensitive changes, such as a password reset, revoke the refresh tokens and add the user to a deny list for access tokens issued before the change. You can compare the `iat` claim with a stored "not before" time per user. Accept the cost of an extra check for those users.

## 138: What is the risk of putting too many claims into a JWT?

Each claim makes the token bigger, and large tokens can break proxies, cookie limits (about 4 KB per cookie) and header size limits. Claims also stay in the token until it expires, so old permissions can linger. Keep the access token small, put only the data an API needs in it, and look up the rest from a database or the userinfo endpoint.

## 139: How does FAPI (Financial-grade API) change OAuth?

FAPI is a profile from the OpenID Foundation for high-risk APIs, such as open banking. It requires PKCE with `S256`, PAR, signed request objects or PAR with JAR, sender-constrained tokens (DPoP or mTLS), `private_key_jwt` or mTLS client authentication, and the `iss` parameter in responses. It also sets rules for how ID tokens are signed. Use FAPI when a regulator or a partner requires it.

## 140: How do you protect a token endpoint call from replay on the client side?

Client assertions (`private_key_jwt`) include a `jti` and an expiry, and the server should reject a reused `jti`. Client code should create a new assertion for each request and keep it short-lived. Do not cache and reuse a client assertion, because that makes replay easy for anyone who sees it.

## 141: What is the difference between a JWT access token and a JWT used as a session token in your own app?

An access token is for an API and has an `aud` for that API. A session token in your own app is for your own front end and back end, so it should have your app as the audience. Mixing them is a problem, because a session token might be accepted by the API. Use separate keys or at least separate audiences, and never use the same token for both.

## 142: How do you handle timeouts and retries when the token endpoint is slow?

Use a timeout on every call to the token endpoint, such as 5 to 10 seconds, and do not retry automatically for `authorization_code` requests, because the code can only be used once and a retry may fail with `invalid_grant`. Refresh token requests can be retried with backoff if the server did not return a response, but watch for rotation. If a rotated refresh token was saved after a lost response, the next retry can cause reuse detection.

## 143: How does the OAuth authorization server handle consent and scope downgrade?

The server can grant fewer scopes than requested, and the token response `scope` field shows what was actually issued. The client must read that field and not assume it got what it asked for. An app that needs a scope should check for it and show a clear error or ask the user to consent again. Ignoring this leads to 403 errors that are hard to debug.

## 144: What are the security trade-offs of storing tokens in a database for a server app?

Storing refresh tokens in the database lets you revoke them and audit use. Hash them before saving, the same as passwords, so a database leak does not give the attacker working tokens. Encrypt the access tokens if you store them, and keep the keys in a secrets manager. Limit who can read the table and log every access.

## 145: How do you design a login flow for a mobile app?

Use the authorization code flow with PKCE, and open the login page in the system browser, not an embedded web view, so the user can use their saved passwords and the OS can protect the session. Use a custom or claimed HTTPS redirect URI that only the app can receive. Store tokens in the platform keychain or keystore, not in plain files or shared preferences.

## 146: Why is the OAuth 2.0 security BCP important for a company with many apps?

Many apps copy old examples, and the old examples use the implicit or password grants, or skip PKCE and state. The BCP gives one list of rules to check every app against. Good practice is to write a short internal standard based on it, use a shared library or gateway for the common flows, and review new apps against the standard.

## 147: How does a gateway help with OAuth at scale?

An API gateway can validate tokens once, check the audience and scopes, and pass a simple identity header to the services behind it. This removes the JWT library and the JWKS cache from every service. The cost is that the services must trust the gateway, so the internal network needs strong controls and the gateway must strip any identity header that comes from outside.

## 148: What is the risk of trusting identity headers from the network?

If a service reads a header such as `X-User-Id` without checking where it came from, anyone who can send a request to it can fake the user. Services should only accept identity headers from the gateway, which means network isolation, mutual TLS, or a signed token. Otherwise, the service should verify the OAuth token itself.

## 149: How do you monitor OAuth in production?

Track the number of logins, failed logins, `invalid_grant` errors on refresh, the rate of token requests, the number of unknown `kid` errors, and the number of 401 and 403 responses from each API. A spike in `invalid_grant` may mean reuse detection is firing. Alert on changes to clients, redirect URIs and scopes, and keep audit logs of token issuance and revocation.

## 150: What is the most important thing to get right when you design an OAuth and OIDC system?

The main rule is to keep each token for its own purpose. The browser or app gets an ID token for the client and an access token for the API, and no service should accept a token that was not meant for it. Use PKCE, exact redirect URIs, `state` and `nonce`, verify signatures with a fixed algorithm list, check `iss` and `aud`, keep access tokens short, and use a BFF or sender-constrained tokens when the risk is high. Most real OAuth bugs come from skipping one of these checks.
