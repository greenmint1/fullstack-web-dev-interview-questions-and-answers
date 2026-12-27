# System Design with Authentication and Authorization Interview Questions and Answers

_Last updated: December 13, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The easy questions cover the core ideas, the moderate ones cover practical patterns and trade-offs, and the advanced ones cover scale, failure modes and security. The answers target OAuth 2.0 with the OAuth 2.1 draft and the OAuth 2.0 Security Best Current Practice (RFC 9700), OpenID Connect Core 1.0, WebAuthn Level 3, and Node.js with the `jose` and Express libraries.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is the difference between authentication and authorization?](#1-what-is-the-difference-between-authentication-and-authorization)
- [2: What is OAuth 2.0 and what problem does it solve?](#2-what-is-oauth-20-and-what-problem-does-it-solve)
- [3: What is OpenID Connect and how does it differ from OAuth 2.0?](#3-what-is-openid-connect-and-how-does-it-differ-from-oauth-20)
- [4: What are the roles in an OAuth 2.0 flow?](#4-what-are-the-roles-in-an-oauth-20-flow)
- [5: What is the difference between an access token and a refresh token?](#5-what-is-the-difference-between-an-access-token-and-a-refresh-token)
- [6: How does session-based authentication work?](#6-how-does-session-based-authentication-work)
- [7: What are the three parts of a JWT?](#7-what-are-the-three-parts-of-a-jwt)
- [8: How do JWTs differ from opaque tokens?](#8-how-do-jwts-differ-from-opaque-tokens)
- [9: Why should access tokens be short-lived?](#9-why-should-access-tokens-be-short-lived)
- [10: What is PKCE and why do public clients need it?](#10-what-is-pkce-and-why-do-public-clients-need-it)
- [11: What is single sign-on?](#11-what-is-single-sign-on)
- [12: What is multi-factor authentication?](#12-what-is-multi-factor-authentication)
- [13: What are passkeys?](#13-what-are-passkeys)
- [14: What is role-based access control?](#14-what-is-role-based-access-control)
- [15: What is attribute-based access control?](#15-what-is-attribute-based-access-control)
- [16: What is the difference between an identity provider and a service provider?](#16-what-is-the-difference-between-an-identity-provider-and-a-service-provider)
- [17: What does the scope parameter do?](#17-what-does-the-scope-parameter-do)
- [18: What is a JWKS endpoint?](#18-what-is-a-jwks-endpoint)
- [19: Where should tokens be stored in a browser app?](#19-where-should-tokens-be-stored-in-a-browser-app)
- [20: What are the steps of the OAuth 2.0 authorization code flow?](#20-what-are-the-steps-of-the-oauth-20-authorization-code-flow)
- [21: When is the client credentials grant used?](#21-when-is-the-client-credentials-grant-used)
- [22: What do the sub, iss and aud claims mean?](#22-what-do-the-sub-iss-and-aud-claims-mean)
- [23: What are the exp, iat and nbf claims for?](#23-what-are-the-exp-iat-and-nbf-claims-for)
- [24: How does a server verify a JWT signature?](#24-how-does-a-server-verify-a-jwt-signature)
- [25: What is the difference between symmetric and asymmetric signing for JWTs?](#25-what-is-the-difference-between-symmetric-and-asymmetric-signing-for-jwts)
- [26: Why should a server reject the alg none value?](#26-why-should-a-server-reject-the-alg-none-value)
- [27: What is the purpose of the state parameter in OAuth?](#27-what-is-the-purpose-of-the-state-parameter-in-oauth)
- [28: What are the HttpOnly, Secure and SameSite cookie attributes?](#28-what-are-the-httponly-secure-and-samesite-cookie-attributes)
- [29: What is a CSRF attack and how does SameSite help?](#29-what-is-a-csrf-attack-and-how-does-samesite-help)
- [30: What is the difference between a confidential client and a public client?](#30-what-is-the-difference-between-a-confidential-client-and-a-public-client)
- [31: Why is the implicit grant no longer recommended?](#31-why-is-the-implicit-grant-no-longer-recommended)
- [32: Why is the resource owner password grant discouraged?](#32-why-is-the-resource-owner-password-grant-discouraged)
- [33: Why must a redirect URI match exactly?](#33-why-must-a-redirect-uri-match-exactly)
- [34: What is the difference between a 401 and a 403 response?](#34-what-is-the-difference-between-a-401-and-a-403-response)
- [35: How should passwords be stored?](#35-how-should-passwords-be-stored)
- [36: How do you protect a login endpoint against brute force attacks?](#36-how-do-you-protect-a-login-endpoint-against-brute-force-attacks)
- [37: What is an API key and when is it appropriate?](#37-what-is-an-api-key-and-when-is-it-appropriate)
- [38: What is a bearer token?](#38-what-is-a-bearer-token)
- [39: What is the principle of least privilege in access design?](#39-what-is-the-principle-of-least-privilege-in-access-design)
- [40: What is an access control list?](#40-what-is-an-access-control-list)
- [41: Why is logging out a stateless JWT system hard?](#41-why-is-logging-out-a-stateless-jwt-system-hard)
- [42: What is the difference between SAML and OpenID Connect at a high level?](#42-what-is-the-difference-between-saml-and-openid-connect-at-a-high-level)
- [43: What is a tenant in a multi-tenant application?](#43-what-is-a-tenant-in-a-multi-tenant-application)
- [44: What is the discovery document in OpenID Connect?](#44-what-is-the-discovery-document-in-openid-connect)
- [45: What is the userinfo endpoint?](#45-what-is-the-userinfo-endpoint)
- [46: What is SCIM and what is it used for?](#46-what-is-scim-and-what-is-it-used-for)
- [47: What is a policy decision point and a policy enforcement point?](#47-what-is-a-policy-decision-point-and-a-policy-enforcement-point)
- [48: What is the difference between an ID token and an access token?](#48-what-is-the-difference-between-an-id-token-and-an-access-token)
- [49: What is the token endpoint and what does it return?](#49-what-is-the-token-endpoint-and-what-does-it-return)
- [50: What is the difference between a session cookie and a persistent cookie?](#50-what-is-the-difference-between-a-session-cookie-and-a-persistent-cookie)

### Moderate Questions (51-100)

- [51: How do you implement refresh token rotation with reuse detection?](#51-how-do-you-implement-refresh-token-rotation-with-reuse-detection)
- [52: How do you design the Backend for Frontend pattern for a SPA?](#52-how-do-you-design-the-backend-for-frontend-pattern-for-a-spa)
- [53: How do you design the login flow for a single-page app that calls several APIs?](#53-how-do-you-design-the-login-flow-for-a-single-page-app-that-calls-several-apis)
- [54: How do you implement the authorization code flow with PKCE in a Node.js app?](#54-how-do-you-implement-the-authorization-code-flow-with-pkce-in-a-nodejs-app)
- [55: How do you verify a JWT in Express middleware?](#55-how-do-you-verify-a-jwt-in-express-middleware)
- [56: How do you rotate signing keys using JWKS without breaking clients?](#56-how-do-you-rotate-signing-keys-using-jwks-without-breaking-clients)
- [57: How do you design token revocation for JWT access tokens?](#57-how-do-you-design-token-revocation-for-jwt-access-tokens)
- [58: When would you pick a JWT over a server-side session?](#58-when-would-you-pick-a-jwt-over-a-server-side-session)
- [59: How do you choose the lifetime of access and refresh tokens?](#59-how-do-you-choose-the-lifetime-of-access-and-refresh-tokens)
- [60: How does the API gateway validate tokens for downstream microservices?](#60-how-does-the-api-gateway-validate-tokens-for-downstream-microservices)
- [61: What is token exchange (RFC 8693) and when do you use it?](#61-what-is-token-exchange-rfc-8693-and-when-do-you-use-it)
- [62: How do you propagate user identity across services without forwarding the user's token everywhere?](#62-how-do-you-propagate-user-identity-across-services-without-forwarding-the-users-token-everywhere)
- [63: How do you use mTLS between services for service-to-service authentication?](#63-how-do-you-use-mtls-between-services-for-service-to-service-authentication)
- [64: How do you implement SSO with OIDC for multiple applications?](#64-how-do-you-implement-sso-with-oidc-for-multiple-applications)
- [65: How does SP-initiated SAML SSO differ from IdP-initiated SSO?](#65-how-does-sp-initiated-saml-sso-differ-from-idp-initiated-sso)
- [66: How do you handle single logout across multiple apps?](#66-how-do-you-handle-single-logout-across-multiple-apps)
- [67: How do you implement TOTP-based MFA?](#67-how-do-you-implement-totp-based-mfa)
- [68: How do you add WebAuthn passkeys to a Node.js app?](#68-how-do-you-add-webauthn-passkeys-to-a-nodejs-app)
- [69: How do you implement account recovery safely?](#69-how-do-you-implement-account-recovery-safely)
- [70: What is step-up authentication and when do you use it?](#70-what-is-step-up-authentication-and-when-do-you-use-it)
- [71: How do you model RBAC for a multi-tenant SaaS?](#71-how-do-you-model-rbac-for-a-multi-tenant-saas)
- [72: How do you avoid role explosion in RBAC?](#72-how-do-you-avoid-role-explosion-in-rbac)
- [73: What is ReBAC and how does it differ from RBAC?](#73-what-is-rebac-and-how-does-it-differ-from-rbac)
- [74: How does Google Zanzibar work at a high level?](#74-how-does-google-zanzibar-work-at-a-high-level)
- [75: How do you check permissions with OpenFGA?](#75-how-do-you-check-permissions-with-openfga)
- [76: How do you write and evaluate a policy with Cedar?](#76-how-do-you-write-and-evaluate-a-policy-with-cedar)
- [77: How do you call OPA from a Node.js service?](#77-how-do-you-call-opa-from-a-nodejs-service)
- [78: How do you cache authorization decisions safely?](#78-how-do-you-cache-authorization-decisions-safely)
- [79: How do you design identity for multi-tenant SaaS with per-tenant IdPs?](#79-how-do-you-design-identity-for-multi-tenant-saas-with-per-tenant-idps)
- [80: How does JIT provisioning work for enterprise SSO?](#80-how-does-jit-provisioning-work-for-enterprise-sso)
- [81: How do you validate the nonce, state and ID token claims in an OIDC callback?](#81-how-do-you-validate-the-nonce-state-and-id-token-claims-in-an-oidc-callback)
- [82: How do you implement the device authorization grant for CLI tools?](#82-how-do-you-implement-the-device-authorization-grant-for-cli-tools)
- [83: How do you protect cookie-based APIs from CSRF in a SPA?](#83-how-do-you-protect-cookie-based-apis-from-csrf-in-a-spa)
- [84: How do you configure CORS for credentialed API requests?](#84-how-do-you-configure-cors-for-credentialed-api-requests)
- [85: How do you debug intermittent 401 errors after a token is issued?](#85-how-do-you-debug-intermittent-401-errors-after-a-token-is-issued)
- [86: How do you rate limit the token endpoint?](#86-how-do-you-rate-limit-the-token-endpoint)
- [87: How do you implement admin impersonation safely?](#87-how-do-you-implement-admin-impersonation-safely)
- [88: How do you audit permission changes?](#88-how-do-you-audit-permission-changes)
- [89: How do you migrate users between identity providers?](#89-how-do-you-migrate-users-between-identity-providers)
- [90: How do you handle workload identity for CI pipelines and cloud services?](#90-how-do-you-handle-workload-identity-for-ci-pipelines-and-cloud-services)
- [91: What is DPoP and how do you use it?](#91-what-is-dpop-and-how-do-you-use-it)
- [92: How do you test authorization rules?](#92-how-do-you-test-authorization-rules)
- [93: How do you log authentication events without leaking secrets?](#93-how-do-you-log-authentication-events-without-leaking-secrets)
- [94: How do you let users see and revoke their active sessions and devices?](#94-how-do-you-let-users-see-and-revoke-their-active-sessions-and-devices)
- [95: How do you implement password reset tokens safely?](#95-how-do-you-implement-password-reset-tokens-safely)
- [96: How do you implement a magic link login securely?](#96-how-do-you-implement-a-magic-link-login-securely)
- [97: How do you implement social login with account linking?](#97-how-do-you-implement-social-login-with-account-linking)
- [98: How do you handle tokens in a mobile app?](#98-how-do-you-handle-tokens-in-a-mobile-app)
- [99: How do you check permissions in a GraphQL resolver without N+1 queries?](#99-how-do-you-check-permissions-in-a-graphql-resolver-without-n1-queries)
- [100: How do you apply permission filters to paginated lists without breaking pages?](#100-how-do-you-apply-permission-filters-to-paginated-lists-without-breaking-pages)

### Advanced Questions (101-150)

- [101: How would you design an authentication service for millions of users?](#101-how-would-you-design-an-authentication-service-for-millions-of-users)
- [102: How do you manage signing keys with KMS or an HSM?](#102-how-do-you-manage-signing-keys-with-kms-or-an-hsm)
- [103: What failure modes does JWKS caching create during key rollover?](#103-what-failure-modes-does-jwks-caching-create-during-key-rollover)
- [104: How do you size and shard a session store for global login traffic?](#104-how-do-you-size-and-shard-a-session-store-for-global-login-traffic)
- [105: How do you design multi-region authentication with low latency and failover?](#105-how-do-you-design-multi-region-authentication-with-low-latency-and-failover)
- [106: What should happen when the identity provider is down?](#106-what-should-happen-when-the-identity-provider-is-down)
- [107: How does refresh token family detection limit the blast radius of a theft?](#107-how-does-refresh-token-family-detection-limit-the-blast-radius-of-a-theft)
- [108: What does the OAuth 2.0 Security Best Current Practice (RFC 9700) require?](#108-what-does-the-oauth-20-security-best-current-practice-rfc-9700-require)
- [109: What changed in OAuth 2.1 compared with OAuth 2.0?](#109-what-changed-in-oauth-21-compared-with-oauth-20)
- [110: How do sender-constrained tokens defeat token theft?](#110-how-do-sender-constrained-tokens-defeat-token-theft)
- [111: What are the main attacks against OAuth flows?](#111-what-are-the-main-attacks-against-oauth-flows)
- [112: How does a mix-up attack work and how do you defend against it?](#112-how-does-a-mix-up-attack-work-and-how-do-you-defend-against-it)
- [113: How do you defend against JWT algorithm confusion attacks?](#113-how-do-you-defend-against-jwt-algorithm-confusion-attacks)
- [114: What is the confused deputy problem in OAuth and how do you prevent it?](#114-what-is-the-confused-deputy-problem-in-oauth-and-how-do-you-prevent-it)
- [115: How would you scale a ReBAC check across billions of relationships?](#115-how-would-you-scale-a-rebac-check-across-billions-of-relationships)
- [116: What is a zookie in Zanzibar and why does it matter?](#116-what-is-a-zookie-in-zanzibar-and-why-does-it-matter)
- [117: What is the new enemy problem in authorization caching?](#117-what-is-the-new-enemy-problem-in-authorization-caching)
- [118: How do you keep ABAC decisions fast under high request rates?](#118-how-do-you-keep-abac-decisions-fast-under-high-request-rates)
- [119: How do you run a policy engine without adding latency to every request?](#119-how-do-you-run-a-policy-engine-without-adding-latency-to-every-request)
- [120: How do you roll out a policy change safely?](#120-how-do-you-roll-out-a-policy-change-safely)
- [121: How do you handle passkey recovery when a device is lost?](#121-how-do-you-handle-passkey-recovery-when-a-device-is-lost)
- [122: How do you design WebAuthn attestation and credential storage?](#122-how-do-you-design-webauthn-attestation-and-credential-storage)
- [123: How do you defend against MFA fatigue and phishing?](#123-how-do-you-defend-against-mfa-fatigue-and-phishing)
- [124: How do you design SCIM deprovisioning with a latency guarantee?](#124-how-do-you-design-scim-deprovisioning-with-a-latency-guarantee)
- [125: How do you defend SAML against signature wrapping attacks?](#125-how-do-you-defend-saml-against-signature-wrapping-attacks)
- [126: How do token exchange chains handle delegation and the act claim?](#126-how-do-token-exchange-chains-handle-delegation-and-the-act-claim)
- [127: How does SPIFFE and SPIRE give workloads identity?](#127-how-does-spiffe-and-spire-give-workloads-identity)
- [128: How do you revoke stateless tokens across 100 services?](#128-how-do-you-revoke-stateless-tokens-across-100-services)
- [129: How do you design a session store that survives a region failure?](#129-how-do-you-design-a-session-store-that-survives-a-region-failure)
- [130: How do you detect credential stuffing across distributed login endpoints?](#130-how-do-you-detect-credential-stuffing-across-distributed-login-endpoints)
- [131: How do you design audit logging for authorization decisions at scale?](#131-how-do-you-design-audit-logging-for-authorization-decisions-at-scale)
- [132: How do you handle clock skew and time-based validation at scale?](#132-how-do-you-handle-clock-skew-and-time-based-validation-at-scale)
- [133: How do you invalidate a permission cache from change events?](#133-how-do-you-invalidate-a-permission-cache-from-change-events)
- [134: How do you run a BFF and an API on different domains with cookies?](#134-how-do-you-run-a-bff-and-an-api-on-different-domains-with-cookies)
- [135: Scenario: design the login system for a banking app.](#135-scenario-design-the-login-system-for-a-banking-app)
- [136: Scenario: design authorization for a SaaS with org roles and document sharing.](#136-scenario-design-authorization-for-a-saas-with-org-roles-and-document-sharing)
- [137: Scenario: design SSO for 500 enterprise tenants with their own IdPs.](#137-scenario-design-sso-for-500-enterprise-tenants-with-their-own-idps)
- [138: Scenario: design OAuth scopes and rate limits for a public API.](#138-scenario-design-oauth-scopes-and-rate-limits-for-a-public-api)
- [139: Scenario: a token leak was found in logs. What is the response plan?](#139-scenario-a-token-leak-was-found-in-logs-what-is-the-response-plan)
- [140: Scenario: design identity for a mobile app with offline access.](#140-scenario-design-identity-for-a-mobile-app-with-offline-access)
- [141: Scenario: design auth for a CLI and a background worker acting for users.](#141-scenario-design-auth-for-a-cli-and-a-background-worker-acting-for-users)
- [142: How do you handle user deletion across an identity system?](#142-how-do-you-handle-user-deletion-across-an-identity-system)
- [143: What are the trade-offs of building auth in-house versus a managed provider?](#143-what-are-the-trade-offs-of-building-auth-in-house-versus-a-managed-provider)
- [144: How do you design just-in-time privileged access for admins?](#144-how-do-you-design-just-in-time-privileged-access-for-admins)
- [145: How do you test an identity system against an IdP outage?](#145-how-do-you-test-an-identity-system-against-an-idp-outage)
- [146: How do you model AI agents as principals acting on behalf of users?](#146-how-do-you-model-ai-agents-as-principals-acting-on-behalf-of-users)
- [147: How does JWT size affect performance, and how do you reduce it?](#147-how-does-jwt-size-affect-performance-and-how-do-you-reduce-it)
- [148: How do you set SLOs and error budgets for an auth system?](#148-how-do-you-set-slos-and-error-budgets-for-an-auth-system)
- [149: Scenario: migrate 50 million users from sessions to tokens with zero downtime.](#149-scenario-migrate-50-million-users-from-sessions-to-tokens-with-zero-downtime)
- [150: Scenario: design break-glass access for a healthcare app.](#150-scenario-design-break-glass-access-for-a-healthcare-app)

---

# Easy Questions (1-50)

## 1: What is the difference between authentication and authorization?

Authentication answers "who are you?" The system checks a credential such as a password, a passkey or a signed token and establishes an identity. Authorization answers "what are you allowed to do?" It decides, for that identity and a given action on a given resource, whether the request is permitted.

In system design the two should be separate components. Authentication is usually handled once at the edge by an identity provider, and authorization happens close to each resource, because the rules depend on the data being touched. A user can be authenticated perfectly and still get a 403 on someone else's invoice.

## 2: What is OAuth 2.0 and what problem does it solve?

OAuth 2.0 (RFC 6749) is a delegation framework. It lets a user grant a third-party application limited access to resources held by another service, without giving that application the user's password. The application receives an access token that is scoped to specific permissions and can expire or be revoked.

OAuth 2.0 by itself is about authorization. It does not define who the user is. That gap is filled by OpenID Connect, which adds an identity layer on top.

## 3: What is OpenID Connect and how does it differ from OAuth 2.0?

OpenID Connect (OIDC) is an identity layer built on OAuth 2.0. It adds an ID token, which is a signed JWT that tells the client who logged in (through claims such as `sub`, `email` and `name`), and a standard `userinfo` endpoint. The client uses OIDC when it needs to know the user's identity. It uses plain OAuth 2.0 when it only needs to call an API on the user's behalf.

A common mistake is sending an access token to a client as proof of login. Access tokens are meant for resource servers, while the ID token is meant for the client.

## 4: What are the roles in an OAuth 2.0 flow?

There are four roles. The resource owner is usually the end user who grants access. The client is the application that wants access. The authorization server issues tokens after authenticating the user and getting consent. The resource server hosts the protected API and accepts access tokens.

In a typical web setup, the client might be a single-page app, the authorization server an identity provider such as Keycloak, Auth0 or Okta, and the resource server an orders API. Keeping these roles separate makes it easier to swap providers or add new APIs without touching the client.

## 5: What is the difference between an access token and a refresh token?

An access token is a short-lived credential that the client presents to a resource server, typically as a bearer token in the `Authorization` header. A refresh token is a longer-lived credential that only goes to the authorization server, and it is used to get a new access token when the old one expires.

Keeping the refresh token away from APIs limits its exposure. If an access token leaks, the damage is bounded by its lifetime. If a refresh token leaks, the attacker can keep minting access tokens, which is why refresh tokens need rotation and tighter storage rules.

## 6: How does session-based authentication work?

After a successful login, the server creates a session record, stores it in a session store such as Redis, and gives the browser an opaque session ID in a cookie. On each request, the server looks up that ID to load the user's state. Logging out deletes the record, so revocation is immediate.

The trade-off is that every request needs a lookup in the session store. That store becomes a shared dependency, which matters when many services or regions need to validate the same session.

## 7: What are the three parts of a JWT?

A JSON Web Token (RFC 7519) has three base64url-encoded parts separated by dots: the header, the payload and the signature. The header names the signing algorithm and usually a `kid` (key ID). The payload holds claims such as `sub`, `iss`, `aud`, `exp` and any custom claims. The signature covers the header and payload, so a receiver can check that the content was not changed.

The payload is encoded, not encrypted. Anyone holding the token can read its claims, so sensitive data should not go in it unless the token is encrypted as a JWE.

## 8: How do JWTs differ from opaque tokens?

A JWT is self-contained: the resource server can validate it by checking the signature and claims, without calling the authorization server. An opaque token is a random string with no meaning on its own. The resource server must ask the authorization server what it means, usually through token introspection (RFC 7662).

Self-contained tokens scale well and keep latency low, but they are hard to revoke before they expire. Opaque tokens are easy to revoke and reveal nothing to someone who reads them, but each validation adds a network hop, which can become a bottleneck.

## 9: Why should access tokens be short-lived?

A stolen access token is valid until it expires, and in most JWT setups nothing can stop it earlier. Short lifetimes, often 5 to 15 minutes, cap the window in which a stolen token works. The client gets a fresh access token through the refresh flow, so users rarely notice.

Short lifetimes also reduce the need for revocation lists. If a token lives for five minutes, a blocked user loses access within five minutes even without a revocation check, which is a useful property for systems that cannot check revocation on every request.

## 10: What is PKCE and why do public clients need it?

PKCE (Proof Key for Code Exchange, RFC 7636) protects the authorization code flow. The client creates a random `code_verifier`, sends its SHA-256 hash as a `code_challenge` when starting the flow, and then sends the original verifier when exchanging the code for tokens. An attacker who intercepts the authorization code cannot redeem it, because they do not know the verifier.

Public clients, such as single-page apps and mobile or desktop apps, cannot keep a client secret, so anyone can read their configuration. PKCE gives them a per-login secret instead. OAuth 2.1 requires PKCE for all clients, including confidential ones.

## 11: What is single sign-on?

Single sign-on (SSO) lets a user log in once with a central identity provider and then access several applications without logging in again. Each application trusts the identity provider's assertions, using OIDC or SAML, instead of keeping its own password store.

SSO improves user experience and centralizes policies such as MFA and password rules. It also creates a single point of failure and a high-value target, so the identity provider needs strong availability and monitoring.

## 12: What is multi-factor authentication?

Multi-factor authentication (MFA) requires two or more different kinds of proof: something you know (a password), something you have (a phone or hardware key), or something you are (a biometric). Requiring a second factor stops most attacks that rely only on a stolen password.

Not every second factor is equal. SMS codes can be intercepted or phished, while FIDO2 and passkeys resist phishing because the browser binds the credential to the site's origin.

## 13: What are passkeys?

Passkeys are FIDO2 credentials built on WebAuthn. The device creates a public and private key pair for a site, keeps the private key protected by a biometric or PIN, and syncs it through a password manager or the operating system when the platform supports it. The server stores only the public key.

Because the signature covers the origin, a phishing site cannot reuse the credential. Users no longer type a secret that can be stolen, which makes passkeys the strongest option for everyday login.

## 14: What is role-based access control?

Role-based access control (RBAC) assigns permissions to roles, such as `admin`, `editor` or `viewer`, and assigns roles to users. When a request arrives, the system checks whether the user holds a role that grants the action. It is simple to understand and audit, which is why it is the default in most applications.

RBAC works well when access depends on job function. It becomes hard to manage when rules depend on the specific resource, the time of day or the user's location, and that is where ABAC or ReBAC fit better.

## 15: What is attribute-based access control?

Attribute-based access control (ABAC) makes decisions from attributes of the user, the resource, the action and the environment. A policy might say that a doctor can read a patient record only if the doctor's department matches the patient's ward and the request comes from the hospital network.

ABAC avoids role explosion because one policy replaces many roles. The cost is that policies are harder to write, test and explain, so teams usually store them in a policy engine such as OPA or Cedar.

## 16: What is the difference between an identity provider and a service provider?

In federated identity, the identity provider (IdP) authenticates users and issues assertions or tokens about them. The service provider (SP), also called the relying party, trusts those assertions to log the user into its application. Okta, Microsoft Entra ID and Google are common IdPs, and the applications that use them are SPs.

The terms come from SAML, but they are used in OIDC too, where the IdP is the OpenID Provider and the SP is the relying party.

## 17: What does the scope parameter do?

The `scope` parameter is a space-separated list of permissions the client asks for, such as `openid profile orders:read`. The authorization server shows the user the requested permissions on the consent screen and records what was granted. The issued access token carries the granted scopes, and the resource server checks them before running the operation.

Scopes describe what a client may do with an API. They are not the same as roles, which describe what a user is. A user with the `admin` role may still get an access token with only `orders:read` if the client asked for that.

## 18: What is a JWKS endpoint?

A JSON Web Key Set (JWKS, RFC 7517) is a JSON document that lists the public keys an authorization server uses to sign tokens. Each key has a `kid`, and the JWT header names the `kid` that signed it. Resource servers fetch the JWKS, match the key by `kid`, and verify the signature.

The usual location is `/.well-known/jwks.json`, and the URL is published in the discovery document. Because the keys are public, anyone can read them, and the endpoint can be served through a CDN.

## 19: Where should tokens be stored in a browser app?

The most secure option for a browser app is to avoid putting tokens in JavaScript at all. A backend-for-frontend keeps the tokens on the server and gives the browser an `HttpOnly`, `Secure` session cookie. If tokens must live in the browser, keep them in memory and rely on a refresh flow that uses a cookie.

Storing tokens in `localStorage` is risky because any script that runs on the page, including one injected through XSS, can read them. Session storage has the same problem, and it is also lost when the tab closes.

## 20: What are the steps of the OAuth 2.0 authorization code flow?

The client first redirects the user to the authorization endpoint with `response_type=code`, the client ID, the redirect URI, the scopes, a `state` value and, for PKCE, a `code_challenge`. The user logs in and consents. The authorization server redirects back to the redirect URI with a short-lived `code` and the `state`.

The client checks `state`, then calls the token endpoint with the code, the redirect URI, the client ID and the `code_verifier`. The server returns an access token and, if requested, a refresh token and an ID token. Tokens are never passed through the browser's address bar, which keeps them out of history and logs.

## 21: When is the client credentials grant used?

The client credentials grant (RFC 6749, section 4.4) is for machine-to-machine access where no user is involved. The client authenticates with its own credentials, such as a client secret or a signed JWT, and gets an access token that represents the client itself.

A typical example is a nightly batch job that reads from an internal reporting API. The token should carry only the scopes the job needs, and the job should never be given a user's refresh token.

## 22: What do the sub, iss and aud claims mean?

The `iss` (issuer) claim names the authorization server that created the token, such as `https://auth.example.com/`. The `aud` (audience) claim names the resource servers the token is meant for, such as `https://api.example.com`. The `sub` (subject) claim identifies the principal, usually a stable user ID.

Resource servers must check `iss` and `aud` as well as the signature. Without an audience check, a token issued for one API can be replayed against another.

## 23: What are the exp, iat and nbf claims for?

The `exp` (expiration time) claim is a Unix timestamp after which the token must be rejected. The `iat` (issued at) claim records when the token was created, which helps with age checks and debugging. The `nbf` (not before) claim is a timestamp before which the token must not be accepted.

Validators allow a small clock skew, often 30 to 60 seconds, when comparing these values. Without that allowance, a server whose clock runs a few seconds fast rejects valid tokens.

## 24: How does a server verify a JWT signature?

The server reads the `alg` and `kid` from the header, gets the matching public key (from a cache or a JWKS endpoint), and checks the signature with that key. It then checks the claims: `iss`, `aud`, `exp` and `nbf`. Only after both steps should the claims be trusted.

Using the `jose` library, this takes a few lines:

```javascript
import { jwtVerify, createRemoteJWKSet } from "jose";

const JWKS = createRemoteJWKSet(
  new URL("https://auth.example.com/.well-known/jwks.json"),
);

export async function verifyAccessToken(token) {
  const { payload } = await jwtVerify(token, JWKS, {
    issuer: "https://auth.example.com/",
    audience: "https://api.example.com",
    algorithms: ["RS256"],
  });
  return payload;
}
```

Pinning `algorithms` stops the verifier from accepting a weaker algorithm than the one it expects.

## 25: What is the difference between symmetric and asymmetric signing for JWTs?

Symmetric signing (HS256) uses one shared secret for both signing and verifying. Any service that can verify tokens can also forge them, so the secret has to be shared carefully and kept out of every service that does not issue tokens.

Asymmetric signing (RS256, ES256, EdDSA) uses a private key to sign and a public key to verify. Only the authorization server holds the private key, and resource servers can verify tokens with the public key from the JWKS. For systems with many services, asymmetric signing is the usual choice.

## 26: Why should a server reject the alg none value?

The JWT spec allows an `alg` of `none` for unsecured tokens, which have no signature. If a verifier trusts the header's `alg`, an attacker can remove the signature, set `alg` to `none`, change the claims and send the token. Verifiers that accept it will accept forged tokens.

The fix is to never let the token choose the algorithm. The verifier should hold an allow-list of expected algorithms, such as `['RS256']`, and reject anything else. Libraries such as `jose` enforce this when you pass `algorithms`.

## 27: What is the purpose of the state parameter in OAuth?

The `state` parameter is a random, unguessable value that the client generates before redirecting to the authorization server. The server echoes it back on the redirect. The client compares the two values, and if they differ it rejects the callback. This stops cross-site request forgery against the redirect endpoint, where an attacker tricks the victim's browser into completing an authorization that the attacker started.

Store the `state` in the user's session or in a short-lived cookie, and make it single-use.

## 28: What are the HttpOnly, Secure and SameSite cookie attributes?

`HttpOnly` hides the cookie from JavaScript, so an XSS payload cannot read a session ID. `Secure` makes the browser send the cookie only over HTTPS. `SameSite` controls whether the browser sends the cookie on cross-site requests: `Strict` never sends it across sites, `Lax` sends it only on top-level navigations with safe methods, and `None` sends it everywhere but requires `Secure`.

A session cookie for a login should set all three, and `Lax` is a sensible default for most apps.

## 29: What is a CSRF attack and how does SameSite help?

Cross-site request forgery happens when a malicious site makes the victim's browser send a request to another site where the victim is logged in. If the session cookie goes along with it, the action runs with the victim's rights, such as changing an email address. The attacker cannot read the response, but the state change already happened.

`SameSite=Lax` or `Strict` blocks most of these requests because the browser omits the cookie on cross-site POSTs. Apps should still use CSRF tokens or check the `Origin` header on state-changing requests, because older browsers and some same-site attacks get past cookie rules alone.

## 30: What is the difference between a confidential client and a public client?

A confidential client can keep a secret. It is usually a server-side web app that stores a client secret or a private key in its configuration and authenticates to the token endpoint with it. A public client cannot keep a secret because its code runs on a device or in a browser, where users can inspect it. Single-page apps, mobile apps and desktop apps are public clients.

Public clients must use PKCE, and they should not hold long-lived refresh tokens without rotation or sender constraints. Confidential clients still use PKCE under OAuth 2.1, but the client secret or a signed client assertion adds a second check.

## 31: Why is the implicit grant no longer recommended?

The implicit grant (`response_type=token`) returned the access token directly in the redirect URL fragment, with no code exchange and no client authentication. Tokens could leak through browser history, referrer headers and logs, and a token issued for one client could be injected into another. There was no way to bind the token to the client that asked for it.

OAuth 2.1 removes the implicit grant. Single-page apps should use the authorization code flow with PKCE instead.

## 32: Why is the resource owner password grant discouraged?

The resource owner password credentials grant has the client collect the user's username and password and send them to the token endpoint. That breaks the core idea of OAuth, because the user gives the password to the app, which makes phishing and credential theft easier. It also skips MFA and other checks that the identity provider would normally run.

OAuth 2.1 removes it. Migrating away usually means moving the login screen to the identity provider and using the authorization code flow.

## 33: Why must a redirect URI match exactly?

The authorization server sends the code or the tokens to the redirect URI. If the server accepts any URI with a matching prefix or a wildcard, an attacker can register a URI on a domain they control, or find an open redirect on the client, and receive the code. Exact string matching closes this gap, and RFC 9700 requires it.

Use one registered redirect URI per environment, such as `https://app.example.com/callback`, and avoid wildcards and open redirects on the client.

## 34: What is the difference between a 401 and a 403 response?

A 401 Unauthorized means the request has no valid authentication. The response should include a `WWW-Authenticate` header that says how to authenticate. A 403 Forbidden means the server knows who the caller is, but the caller is not allowed to perform the action.

Clients handle these differently. A 401 usually means "refresh the token or log in again", while a 403 means "show an access denied message". Returning 404 for resources the user cannot see is a common way to avoid leaking that the resource exists.

## 35: How should passwords be stored?

Passwords should never be stored in plain text or with a fast hash such as SHA-256. Use a slow, memory-hard password hashing function such as Argon2id, or bcrypt when Argon2 is not available. Each password gets its own random salt, which the library stores with the hash, so identical passwords produce different hashes.

Tune the cost factor so one hash takes a fraction of a second on your servers. Plan a rehash on login when the cost settings change, so the stored hashes improve over time.

## 36: How do you protect a login endpoint against brute force attacks?

Combine several controls. Rate limit by IP and by account, so one IP cannot try many accounts and one account cannot receive unlimited guesses. Add increasing delays or a temporary lock after repeated failures, and return the same error message for unknown users and wrong passwords. Log failures and alert on spikes.

Limits should be enforced in a shared store such as Redis, not in process memory, because a load balancer can spread the attempts across many instances.

## 37: What is an API key and when is it appropriate?

An API key is a long random string that identifies a client application, and sometimes its owner. The server looks it up and checks the associated permissions. It works well for identifying projects or partners that call an API from a trusted server, and for simple rate limiting.

API keys do not identify an end user and are usually long-lived, so they are a weak choice for user authentication. For user-facing access, use OAuth 2.0 tokens. Keys should be stored hashed on the server, scoped, rotatable and never shipped inside browser code.

## 38: What is a bearer token?

A bearer token is a credential that grants access to whoever holds it, with no extra proof of possession. The `Bearer` scheme in the `Authorization` header is the usual way to send an access token. Anyone who captures a bearer token can use it until it expires, which is why bearer tokens must travel over TLS and have short lifetimes.

Sender-constrained tokens, such as DPoP or mTLS-bound tokens, add a proof that the caller holds a key, so a stolen token alone is not enough.

## 39: What is the principle of least privilege in access design?

Least privilege means every user, service and token gets only the permissions it needs for its job, for as long as it needs them. In practice this means narrow scopes on tokens, small roles, separate service accounts per workload and short-lived credentials instead of shared secrets.

It also applies to data. An API that returns a user profile should send only the fields the caller is allowed to see, not the whole database row.

## 40: What is an access control list?

An access control list (ACL) attaches a list of principals and their permissions directly to a resource. A file might have an entry that says user Anna can read and group Finance can write. ACLs are simple and fit file systems, cloud buckets and documents, but they grow hard to manage when many resources share the same rules.

Modern systems often combine ACLs with roles or relationship graphs, so that a permission on a folder flows down to the files inside it.

## 41: Why is logging out a stateless JWT system hard?

A stateless JWT has no server-side record to delete. Until the token expires, any service that accepts the signature will accept it, even after the user clicks logout. The client can drop the token, but a copy taken earlier still works.

The usual answers are short access token lifetimes, deleting the refresh token on the server, and a small revocation list checked by the services that need an immediate cutoff. Each option trades a little of the stateless benefit for control.

## 42: What is the difference between SAML and OpenID Connect at a high level?

SAML 2.0 is an XML-based standard from 2005 that exchanges signed assertions through browser redirects and POST bindings. It is common in large enterprises and older SaaS products. OpenID Connect is a JSON-based protocol built on OAuth 2.0. It uses JWTs, works well with mobile and single-page apps, and is easier to implement with modern libraries.

Both give single sign-on. New projects usually choose OIDC, but many enterprise customers still require SAML, so a product often supports both.

## 43: What is a tenant in a multi-tenant application?

A tenant is a customer account or organization whose data is isolated from other tenants in the same system. Users belong to one or more tenants, and every request must be checked against the tenant it is working in. Identity systems need to know the tenant, because one user may have different roles in two organizations.

Tenant context often comes from a subdomain, a path or a claim in the token, such as `org_id`. Trust the tenant from the token or the verified host, never from a request body that the user can change.

## 44: What is the discovery document in OpenID Connect?

The discovery document is a JSON file served at `/.well-known/openid-configuration`. It lists the issuer, the authorization, token, userinfo and JWKS endpoints, the supported scopes and signing algorithms, and other metadata. Clients read it once and configure themselves from it, so switching keys or endpoints does not require a code change.

Libraries use it to fill in their settings. Always check that the `issuer` value in the document matches the issuer you expect, to prevent an attacker from pointing your client at a different server.

## 45: What is the userinfo endpoint?

The userinfo endpoint is an OIDC endpoint that returns claims about the user when the client presents a valid access token with the `openid` scope. Typical claims include `sub`, `name`, `email` and `picture`, subject to the scopes granted. The client can call it to fetch profile data without parsing the ID token.

Because it is a network call, many apps read the claims from the ID token instead, and call userinfo only for data that is missing or changes often.

## 46: What is SCIM and what is it used for?

System for Cross-domain Identity Management (SCIM, RFC 7643 and RFC 7644) is a standard REST API for creating, updating and deleting users and groups in another system. An enterprise identity provider uses SCIM to provision a user into a SaaS app when they join a company and to deprovision them when they leave.

SCIM is the part of enterprise identity that handles lifecycle, while SSO handles login. Without deprovisioning through SCIM, a former employee can keep access to apps that still hold their account.

## 47: What is a policy decision point and a policy enforcement point?

A policy enforcement point (PEP) is the code that sits in the request path and blocks or allows a request, such as an API gateway filter or a middleware function. A policy decision point (PDP) evaluates the policy and returns allow or deny. The PEP asks the PDP with the subject, action, resource and context, then enforces the answer.

Separating the two lets teams change access rules without redeploying every service. The PDP can be a library, a sidecar or a central service such as OPA.

## 48: What is the difference between an ID token and an access token?

An ID token is for the client. It is an OIDC JWT that says who logged in, with claims such as `sub`, `aud` (the client ID), `nonce` and `auth_time`. An access token is for a resource server. It says what the caller may access, and its `aud` names the API.

Clients should never send ID tokens to APIs as credentials, and APIs should not accept ID tokens. Mixing them up is a common source of confused-deputy bugs.

## 49: What is the token endpoint and what does it return?

The token endpoint is where the client exchanges an authorization code, a refresh token or client credentials for tokens. A successful call returns a JSON body with `access_token`, `token_type` (usually `Bearer`), `expires_in`, and optionally `refresh_token` and `id_token`. The endpoint must only be called over TLS and from the server side for confidential clients.

Errors come back as an OAuth error object with codes such as `invalid_grant` when a code was used twice or has expired.

## 50: What is the difference between a session cookie and a persistent cookie?

A session cookie has no `Expires` or `Max-Age` attribute, so the browser discards it when the browser closes. A persistent cookie has an expiry date and survives restarts. Login systems often use a session cookie for the main session and a separate, longer-lived "remember me" token for returning users.

Persistent cookies are more useful for convenience and riskier for security, because they stay on shared devices. Both kinds should use `HttpOnly`, `Secure` and an appropriate `SameSite` value.

# Moderate Questions (51-100)

## 51: How do you implement refresh token rotation with reuse detection?

Each refresh token is single-use. When the client exchanges it, the server issues a new access token and a new refresh token, and marks the old one as used. All refresh tokens created from the same login belong to one family, identified by a `family_id` stored on the server.

If a token that was already used shows up again, that signals a leak, because either the attacker or the legitimate client is replaying an old token. The server then revokes the whole family and forces a new login. Store only hashes of refresh tokens in the database, so a database leak does not reveal usable tokens.

```javascript
import { createHash, randomBytes } from "node:crypto";

const hash = (t) => createHash("sha256").update(t).digest("hex");

export async function rotate(db, presented) {
  const row = await db.refreshTokens.findOne({ hash: hash(presented) });
  if (!row) throw new Error("invalid_grant");

  if (row.usedAt) {
    // Reuse detected: kill every token in the family.
    await db.refreshTokens.updateMany(
      { familyId: row.familyId },
      { $set: { revokedAt: new Date() } },
    );
    throw new Error("invalid_grant");
  }
  await db.refreshTokens.updateOne(
    { _id: row._id },
    { $set: { usedAt: new Date() } },
  );

  const next = randomBytes(32).toString("base64url");
  await db.refreshTokens.insertOne({
    hash: hash(next),
    familyId: row.familyId,
    userId: row.userId,
  });
  return next;
}
```

The check and the update should run in a single transaction or with a conditional update, so two concurrent refreshes cannot both succeed.

## 52: How do you design the Backend for Frontend pattern for a SPA?

A backend for frontend (BFF) is a small server that sits between the single-page app and the APIs. It runs the OAuth flow as a confidential client, keeps the access and refresh tokens in server-side storage, and gives the browser only an `HttpOnly` session cookie. For each API call, the BFF attaches the access token and forwards the request.

This keeps tokens out of JavaScript, so XSS cannot steal them, and it simplifies refresh because the browser never sees the token endpoint. The cost is an extra hop and a service to run. Put the BFF on the same site as the SPA, so the cookie can use `SameSite=Lax` or `Strict`, and keep the BFF's API surface limited to what the front end needs.

## 53: How do you design the login flow for a single-page app that calls several APIs?

Use the authorization code flow with PKCE against the identity provider, with one login per user and one token per API audience. The SPA requests the scopes for each API it needs, and the identity provider issues tokens with a matching `aud` for each. Many identity providers let the SPA get new tokens silently through a hidden iframe or a refresh token, depending on policy.

If the SPA calls many APIs, a gateway or BFF that holds the tokens and exposes one origin is simpler to secure than a set of tokens in the browser, and it avoids CORS setup for each API.

## 54: How do you implement the authorization code flow with PKCE in a Node.js app?

The client creates a random verifier, derives the S256 challenge, stores the verifier and a `state` value in the user's session, and redirects to the authorization endpoint. The callback checks `state`, then posts the code and verifier to the token endpoint.

```javascript
import { randomBytes, createHash } from "node:crypto";

export function startLogin(req, res) {
  const verifier = randomBytes(32).toString("base64url");
  const challenge = createHash("sha256").update(verifier).digest("base64url");
  const state = randomBytes(16).toString("base64url");
  req.session.pkce = { verifier, state };

  const url = new URL("https://auth.example.com/authorize");
  url.search = new URLSearchParams({
    response_type: "code",
    client_id: process.env.CLIENT_ID,
    redirect_uri: "https://app.example.com/callback",
    scope: "openid profile orders:read",
    state,
    code_challenge: challenge,
    code_challenge_method: "S256",
  }).toString();
  res.redirect(url);
}

export async function finishLogin(req, res) {
  const { verifier, state } = req.session.pkce ?? {};
  if (!state || req.query.state !== state) return res.status(400).end();
  delete req.session.pkce;

  const body = new URLSearchParams({
    grant_type: "authorization_code",
    code: req.query.code,
    redirect_uri: "https://app.example.com/callback",
    client_id: process.env.CLIENT_ID,
    client_secret: process.env.CLIENT_SECRET,
    code_verifier: verifier,
  });
  const r = await fetch("https://auth.example.com/token", {
    method: "POST",
    body,
  });
  if (!r.ok) return res.status(401).end();
  const tokens = await r.json();
  req.session.tokens = tokens;
  res.redirect("/");
}
```

This example is a confidential web app, so it sends a client secret. A public client would omit `client_secret` and rely on PKCE alone.

## 55: How do you verify a JWT in Express middleware?

Write a middleware that reads the bearer token, verifies it with a cached JWKS, and attaches the claims to the request. Return 401 for missing or invalid tokens and let the route handler check authorization.

```javascript
import express from "express";
import { jwtVerify, createRemoteJWKSet } from "jose";

const JWKS = createRemoteJWKSet(
  new URL("https://auth.example.com/.well-known/jwks.json"),
);

export async function requireAuth(req, res, next) {
  const header = req.headers.authorization ?? "";
  const token = header.startsWith("Bearer ") ? header.slice(7) : null;
  if (!token) return res.status(401).set("WWW-Authenticate", "Bearer").end();
  try {
    const { payload } = await jwtVerify(token, JWKS, {
      issuer: "https://auth.example.com/",
      audience: "https://api.example.com",
      algorithms: ["RS256"],
    });
    req.user = {
      id: payload.sub,
      scopes: String(payload.scope ?? "").split(" "),
    };
    next();
  } catch {
    res
      .status(401)
      .set("WWW-Authenticate", 'Bearer error="invalid_token"')
      .end();
  }
}

const app = express();
app.get("/orders", requireAuth, (req, res) => {
  if (!req.user.scopes.includes("orders:read")) return res.status(403).end();
  res.json([]);
});
```

`createRemoteJWKSet` caches keys and refetches only when it meets an unknown `kid`, so the middleware does not call the identity provider on every request.

## 56: How do you rotate signing keys using JWKS without breaking clients?

Publish the new key in the JWKS before you start signing with it. Resource servers cache the JWKS, so they need time to pick up the new `kid`. Once the new key has been served long enough for every cache to refresh, switch the signer to the new key. Keep the old public key in the JWKS until all tokens signed with it have expired.

Keys should carry a `kid` so verifiers can match them, and the signer should set the `kid` in the header. Schedule rotation regularly and keep an emergency path that removes a compromised key from the JWKS and revokes the tokens it signed.

## 57: How do you design token revocation for JWT access tokens?

Keep access tokens short, such as five minutes, and revoke at the refresh token and the session. For the window in between, publish a revocation list of token IDs (`jti`) or user IDs with a revoke-after timestamp. Resource servers check the list for sensitive routes or on a short cache interval.

A `revoked_before` timestamp per user is cheap: any token whose `iat` is earlier is rejected. It needs only one lookup per user, and it covers every token from before a password change or a logout-everywhere action. The list must be replicated quickly to every region, which is often done with a cache or event stream.

## 58: When would you pick a JWT over a server-side session?

Choose JWTs when many independent services need to verify identity without a shared session store, such as a platform with dozens of APIs, or when the client is a mobile app or a third-party API consumer. The verifier needs only the public key, and latency stays low.

Choose server-side sessions when the app is a single web product, when instant logout matters, or when the team wants to store rich server-side state for each login. Sessions are simpler to revoke and to change. Many systems use both: sessions at the browser edge and JWTs between internal services.

## 59: How do you choose the lifetime of access and refresh tokens?

Access tokens are typically 5 to 15 minutes. Shorter values reduce the damage from a stolen token but increase refresh traffic and the chance of a failed refresh during an outage. Refresh tokens often last from days to a few weeks for consumer apps and less for banking or admin tools. Use an idle timeout and an absolute timeout together, so an active user stays signed in but a session still ends after a fixed period.

Base the choice on the risk: a read-only dashboard can tolerate longer tokens than an app that moves money. Shorter access tokens also make revocation faster, which is worth more than a small reduction in refresh calls.

## 60: How does the API gateway validate tokens for downstream microservices?

The gateway verifies the token once at the edge: signature, `iss`, `aud`, `exp`, and any coarse scopes. It rejects bad requests early, and then forwards the request to services with the verified identity in a trusted form. Services inside the network can then trust the gateway's header or token.

Two caveats matter. Internal services must not accept traffic that skips the gateway, so the network should block direct access, or the services should verify the token too. Forwarding the original token keeps the audit trail intact, while replacing it with an internal token limits what each service can call.

## 61: What is token exchange (RFC 8693) and when do you use it?

Token exchange lets a client trade one security token for another, usually with a different audience or narrower scope. The client calls the token endpoint with `grant_type=urn:ietf:params:oauth:grant-type:token-exchange`, the subject token, and the requested audience or resource. The authorization server checks the trust rules and issues a new token.

A common use is an edge service that receives a user token for the web app and exchanges it for a token that only the billing API accepts. It also supports delegation: the `act` claim records which service acts on behalf of the user, which keeps the chain visible in logs.

## 62: How do you propagate user identity across services without forwarding the user's token everywhere?

Give each hop a token that fits its audience, rather than sending one broad token to every service. The gateway or the calling service can use token exchange to obtain a narrower token for the next service. Services that call each other directly can use a signed internal token with the user's ID and a short list of scopes.

The point is to limit the blast radius. A token that works on every service is worth far more to an attacker than one that works on a single API, so exchanging at each boundary keeps the user's permissions narrow.

## 63: How do you use mTLS between services for service-to-service authentication?

With mutual TLS, both sides present X.509 certificates issued by a trusted internal certificate authority. The server verifies the client certificate, and the certificate's subject or SAN identifies the calling service. This authenticates the workload without any shared secret and encrypts the traffic.

In practice a service mesh such as Istio or Linkerd issues and rotates the certificates. Use mTLS for service identity and a token for user identity, because mTLS says which service is calling, not which user is behind the call. Certificate rotation should be automatic, with short lifetimes such as a day.

## 64: How do you implement SSO with OIDC for multiple applications?

Register each application as a separate OIDC client with the same identity provider. Each app runs the authorization code flow with its own client ID, redirect URI and scopes. When the user has an active session at the identity provider, the next app's login redirects straight back without a password prompt.

Each app should validate the ID token and keep its own session. Do not share cookies across apps, and do not reuse one client ID for several apps, because each client needs its own redirect URI and consent record.

## 65: How does SP-initiated SAML SSO differ from IdP-initiated SSO?

In SP-initiated SSO, the user opens the app first. The app sends a SAML AuthnRequest to the identity provider, the user authenticates there, and the identity provider posts a signed SAMLResponse back to the app's assertion consumer service. The request ID ties the response to the original request, so the app can reject unsolicited responses.

In IdP-initiated SSO, the user starts from the identity provider's portal and clicks an app tile. The identity provider sends the response without a request, so the app cannot bind it to a request ID. That makes replay and injection checks harder, so many teams prefer SP-initiated flows.

## 66: How do you handle single logout across multiple apps?

Single logout (SLO) is hard because each app holds its own session. With SAML, the identity provider sends a LogoutRequest to every app that has an active session, and each app replies with a LogoutResponse. With OIDC, the options are front-channel logout, where the browser loads a logout URL from each app, and back-channel logout, where the identity provider posts a signed logout token to each app's endpoint.

Back-channel logout is more reliable because it does not depend on the browser. Apps should still expire their own sessions on a timer, since some apps may be offline when the logout event arrives.

## 67: How do you implement TOTP-based MFA?

Generate a random secret per user, encode it in base32 and show it as a QR code in an `otpauth://` URI. The user adds it to an authenticator app. On each login, the server computes the expected six-digit code for the current 30-second window and accepts a small window of neighboring steps to allow for clock drift.

Store the secret encrypted, not in plain text. Record the last accepted time step per user to stop replay of the same code. Provide recovery codes, which are one-time and stored hashed, and rate limit the verification endpoint.

## 68: How do you add WebAuthn passkeys to a Node.js app?

Use a maintained library such as `@simplewebauthn/server` for the protocol details. The server generates registration options with a random challenge, the browser calls `navigator.credentials.create`, and the server verifies the attestation and stores the credential ID and public key. For sign-in, the server issues a new challenge, the browser calls `navigator.credentials.get`, and the server verifies the signature against the stored public key and increments the signature counter.

Bind the challenge to the session, check the expected origin and relying party ID, and keep the user verification flag set. Allow more than one passkey per account so losing a device does not lock the user out.

## 69: How do you implement account recovery safely?

Recovery is often the weakest link, because an attacker who can reset the account can bypass every other control. Use recovery methods that match the account's assurance level, such as recovery codes, a verified second device or identity checks through support for high-value accounts. Avoid relying only on email when the email account itself may be compromised.

Make recovery slow and visible. Require a waiting period for high-risk changes, notify all registered contacts, and invalidate existing sessions and tokens after a recovery. Log every recovery event and limit how many attempts a user can make.

## 70: What is step-up authentication and when do you use it?

Step-up authentication asks the user for a stronger proof of identity before a sensitive action, even if the user is already logged in. A bank might allow viewing balances with a normal session but require a fresh passkey check before a transfer. The token can carry an `acr` (authentication context class) or `amr` claim that shows which methods were used and when.

The resource server checks the claim and returns an error that tells the client to re-authenticate, often with a `max_age` parameter or an `acr_values` request. This keeps everyday use smooth while protecting the riskiest actions.

## 71: How do you model RBAC for a multi-tenant SaaS?

Scope roles to the tenant. A user has a membership in each organization, and each membership holds roles such as `owner`, `admin` or `member`. Roles are stored as tenant-scoped rows, so the same user can be an admin in one tenant and a viewer in another. System-wide roles, such as staff support, are kept separate from tenant roles.

Make the tenant a required part of every permission check, and load roles from the membership for the tenant in the request, not from the global user record. Forgetting that step is a common cross-tenant data leak.

## 72: How do you avoid role explosion in RBAC?

Role explosion happens when teams create a new role for every combination of permissions, such as `editor-finance-eu-readonly`. Avoid it by building roles from a small set of permissions, grouping permissions into reusable bundles, and moving dimensions such as region or department into attributes or relationships instead of roles.

Review roles on a schedule and remove the ones nobody uses. If the number of roles keeps growing, it is a sign that the model needs ABAC or ReBAC for the resource-specific rules.

## 73: What is ReBAC and how does it differ from RBAC?

Relationship-based access control (ReBAC) grants access based on relationships in a graph between users and objects. A user can view a document because they are an editor of the folder that contains it, and the folder is in a team that the user belongs to. Permissions are derived by walking those relationships.

RBAC asks what role the user has. ReBAC asks how the user is connected to the resource. ReBAC fits document sharing, org charts and collaboration tools, where permissions follow the structure of the data, and it avoids creating roles for every object.

## 74: How does Google Zanzibar work at a high level?

Zanzibar is Google's authorization system, described in a 2019 paper. It stores relationship tuples such as `document:readme#viewer@user:anna` in a single global consistency model. A check asks whether a user has a relation to an object, and the system evaluates userset rewrites, such as "an editor of a folder is a viewer of its documents", by walking the graph.

The design uses a consistency token called a zookie, so a check can be made at least as fresh as a given write. Caching and per-namespace configuration keep checks fast across billions of tuples.

## 75: How do you check permissions with OpenFGA?

OpenFGA is an open-source implementation of the Zanzibar model. You define an authorization model with types and relations, then write tuples when data changes and call check at request time. The Node.js SDK exposes a `check` method that returns whether the user has the relation on the object.

```javascript
import { OpenFgaClient } from "@openfga/sdk";

const fga = new OpenFgaClient({
  apiUrl: process.env.FGA_API_URL,
  storeId: process.env.FGA_STORE_ID,
});

export async function canView(userId, docId) {
  const { allowed } = await fga.check({
    user: `user:${userId}`,
    relation: "viewer",
    object: `document:${docId}`,
  });
  return allowed;
}
```

Write tuples in the same transaction as the business change when possible, or outbox them, so the permission graph does not drift from the data.

## 76: How do you write and evaluate a policy with Cedar?

Cedar is a policy language from AWS, built for authorization decisions based on the principal, action, resource and context. Each policy is a `permit` or `forbid` statement, and forbid wins over permit. Policies are kept in text files under version control, validated against a schema, and evaluated by the Cedar engine, which runs in Rust and is also available as WebAssembly for Node.js.

```text
permit (
  principal in Group::"editors",
  action == Action::"edit",
  resource in Folder::"reports"
) when {
  principal.department == resource.department
};
```

The application builds a request from the caller, the action and the resource with their attributes, and passes it with the policy set to the engine. The engine returns allow or deny and the reasons, which are useful in audit logs. Cedar is designed to be analyzable, so teams can check policies with tools before they ship.

## 77: How do you call OPA from a Node.js service?

Open Policy Agent (OPA) runs Rego policies. Run OPA as a sidecar or a local service, and call its REST data API with the input for each decision. Keep the policy in a bundle that OPA loads from a server, so rules change without redeploying the service.

```javascript
const OPA_URL = process.env.OPA_URL ?? "http://localhost:8181";

export async function allowed(user, action, resource) {
  const res = await fetch(`${OPA_URL}/v1/data/app/authz/allow`, {
    method: "POST",
    headers: { "content-type": "application/json" },
    body: JSON.stringify({ input: { user, action, resource } }),
  });
  if (!res.ok) return false; // fail closed
  const { result } = await res.json();
  return result === true;
}
```

```text
package app.authz

default allow := false

allow if {
  input.user.role == "admin"
}

allow if {
  input.action == "read"
  input.user.id == input.resource.owner
}
```

The call should fail closed: if OPA is unreachable, the service should deny the request, not allow it.

## 78: How do you cache authorization decisions safely?

Cache the decision with a key that includes everything the decision depends on: the subject, the action, the resource, the tenant and the policy version. Keep the TTL short, often a few seconds to a minute, and invalidate the entries when roles, memberships or relationships change. Caches that span a lot of users should be keyed by tenant so that one tenant's changes do not affect others.

The risk is stale allows. A user removed from a group can still act until the cache entry expires, so for sensitive actions, skip the cache or check against the source of truth. Track the policy and data version in the key, so a policy rollout does not serve decisions made under the old rules.

## 79: How do you design identity for multi-tenant SaaS with per-tenant IdPs?

Each tenant can bring its own identity provider, such as Okta or Entra ID, with SAML or OIDC. Store the connection settings per tenant: the issuer, client ID, certificate or JWKS, and allowed domains. When a user signs in, route them to the right connection by their email domain or by a tenant slug in the URL.

Treat the issuer and tenant as one pair. A token from an IdP that is configured for tenant A must never be accepted for tenant B, so validate the `iss` against the tenant's stored configuration. Map external groups to internal roles inside each tenant, and keep your own user record so that the product works even when the IdP changes.

## 80: How does JIT provisioning work for enterprise SSO?

Just-in-time (JIT) provisioning creates or updates the user record on their first successful SSO login, using the attributes in the assertion or ID token. There is no separate sync job, so new hires can log in right away. The app reads the email, name and group claims, creates the user in the tenant, and assigns roles based on the mapped groups.

JIT alone does not remove users. Users who leave stay in the app until someone deactivates them, so pair JIT with SCIM deprovisioning or a periodic check. Decide whether group changes should downgrade roles on the next login, and log each change.

## 81: How do you validate the nonce, state and ID token claims in an OIDC callback?

The callback needs several checks. `state` must match the value sent in the redirect, which protects against CSRF. The ID token signature must verify against the issuer's JWKS, and `iss` must equal the expected issuer. `aud` must contain the client ID, and when there are several audiences, `azp` must be the client ID. `exp` and `iat` must be in range, and `nonce` must equal the value stored for this login, which stops replay of an old ID token.

Skipping any of these checks lets an attacker replay a token or swap in one from another client. Use a library such as `jose` for the signature and claims, and write the `state` and `nonce` checks yourself because they depend on the session.

## 82: How do you implement the device authorization grant for CLI tools?

The device authorization grant (RFC 8628) suits devices that have no browser or a poor keyboard. The CLI posts to the device authorization endpoint and receives a `device_code`, a short `user_code` and a verification URL. It shows the user the code and URL, then polls the token endpoint with the device code at the interval the server gives.

The user opens the URL on another device, enters the code, and approves the request. The poll returns tokens once approval happens. Handle `authorization_pending` and `slow_down` responses by waiting longer, and let the device code expire after a few minutes.

## 83: How do you protect cookie-based APIs from CSRF in a SPA?

Use `SameSite=Lax` or `Strict` on the session cookie, so cross-site POSTs do not include it. Add a second check for state-changing requests: either a CSRF token that the SPA reads from a non-HttpOnly cookie or a response header and sends back in a custom header, or a check that the `Origin` header matches an allowed origin. Reject requests where neither check passes.

Custom headers help because browsers block cross-origin requests with custom headers unless CORS allows them. Keep the list of allowed origins tight and avoid GET requests that change state.

## 84: How do you configure CORS for credentialed API requests?

When a SPA on `https://app.example.com` calls `https://api.example.com` with cookies, both sides must agree. The API must respond with `Access-Control-Allow-Origin` set to the exact origin, never `*`, plus `Access-Control-Allow-Credentials: true`. The SPA must send requests with `credentials: 'include'`. Preflight requests need the allowed methods and headers.

Keep the allow-list short and compare origins exactly, because a suffix check such as `endsWith('example.com')` lets attacker domains through. In Express, the `cors` package can take a function that returns the origin when it is on the list.

## 85: How do you debug intermittent 401 errors after a token is issued?

Start by logging the failure reason without logging the token: the `kid`, the issuer, the audience and the error message from the verifier. Common causes are clock skew between the issuer and the service, a stale JWKS cache after key rotation, a proxy that strips or rewrites the `Authorization` header, and a token issued for one audience used against another.

Compare the `iat` and `exp` values with the server's clock, check whether failures cluster around key rotation time, and confirm that load balancers pass the header through. A 401 that appears only for some instances often means those instances have different JWKS caches or clocks.

## 86: How do you rate limit the token endpoint?

Limit requests by client ID, by IP address and by user account, since attackers can rotate any one of these. Apply stricter limits to the password grant and to code exchange, and return `429` with a `Retry-After` header. Keep the counters in a shared store such as Redis, so limits hold across instances.

Do not let rate limiting block legitimate refresh traffic. Refresh calls from a healthy client should have their own, higher allowance, and a burst of refresh failures from one user should trigger a review of the account rather than only a block.

## 87: How do you implement admin impersonation safely?

Impersonation lets a support engineer act as a user to reproduce a problem, so it is a high-risk feature. Require a strong, recent authentication for the admin, a documented reason, and approval for sensitive accounts. Issue a separate token that carries both the admin's identity (the `act` claim) and the user's identity, and limit its scope and lifetime, often to 15 minutes.

Show a visible banner to the user if the product allows it, block risky actions such as changing passwords or MFA during impersonation, and log every request made under the impersonation token with both identities.

## 88: How do you audit permission changes?

Record every change to roles, memberships, relationships and policies as an event with the actor, the target, the before and after values, the time and the request ID. Store the events in an append-only store or a log with retention rules, and keep them separate from the application database, so an admin cannot edit them through the normal path.

Make the audit event part of the same transaction as the change, or write it through an outbox. A change that is not logged is a gap that auditors will ask about. Build a query that answers "who can access this resource today" and "what changed for this user last week".

## 89: How do you migrate users between identity providers?

Plan the migration in stages. Run both providers in parallel and route users to the new one at login, with the old provider as a fallback. Import users in bulk where the providers allow password hash import, and use just-in-time migration for the rest: on a login to the new provider, check the old provider's credentials once, then create the user there.

Map identifiers carefully. The `sub` values differ between providers, so store a link between the old and new IDs and keep your own internal user ID stable. Plan for users who never log in again and for tokens that were issued by the old provider during the cutover.

## 90: How do you handle workload identity for CI pipelines and cloud services?

Avoid long-lived cloud keys in CI. Configure the cloud provider to trust the CI system's OIDC issuer, such as GitHub Actions, and allow only specific repositories and branches to assume a role. The CI job requests a short-lived OIDC token, exchanges it for cloud credentials, and the credentials expire when the job ends.

Apply least privilege per pipeline, and add conditions on the subject claim, such as the repository and environment. Rotate or remove any stored static keys, and audit which roles are assumed.

## 91: What is DPoP and how do you use it?

DPoP (demonstrating proof of possession, RFC 9449) binds an access token to a key the client holds. The client creates a key pair, sends the token request with a DPoP proof JWT signed by the private key, and the server issues a token bound to the public key's thumbprint. For each API call, the client sends the token and a new DPoP proof that includes the HTTP method, URL and a timestamp.

A stolen token is then useless without the private key. The resource server checks the proof signature, the method and URL, and the key binding. DPoP works without mutual TLS, which makes it practical for browsers and mobile apps.

## 92: How do you test authorization rules?

Treat authorization as code with its own test suite. Write table-driven tests with a list of users, actions and resources, and assert the expected allow or deny for each row, including the negative cases. Test tenant isolation explicitly, because most leaks are cross-tenant mistakes.

For policy engines, keep a set of golden inputs and run them against each policy change in CI. Replay recent production decisions against a candidate policy in a shadow mode to see what would change before rollout.

## 93: How do you log authentication events without leaking secrets?

Log the event type, the user ID, the tenant, the client ID, the IP address, the user agent, the result and a request ID. Never log passwords, access or refresh tokens, authorization codes, session IDs or the full `Authorization` header. If a token must be referenced, log a short hash or its `jti`.

Redact at the logging layer as well as in code, because stack traces and request dumps can carry headers. Send the logs to a restricted store, since login events reveal account activity.

## 94: How do you let users see and revoke their active sessions and devices?

Store one record per session or refresh token family, with the device name, the last used time, the approximate location and the creation time. Show the list in the account settings and let the user revoke any entry, which marks the session and its refresh token family as revoked. Revoking the current session should behave like a logout.

Keep the list small and useful. Update the last-used time at a coarse interval to avoid a write on every request, and send an email or notification when a new device signs in.

## 95: How do you implement password reset tokens safely?

Generate a random token with at least 128 bits of entropy, store only its hash, and set an expiry of about 15 to 60 minutes. Make the token single-use, and delete all other reset tokens for the account when one is used. Respond the same way whether the email exists or not, so the endpoint does not reveal accounts.

After a successful reset, revoke existing sessions and refresh tokens, and send a notice to the account email. Rate limit the request endpoint per account and per IP address.

## 96: How do you implement a magic link login securely?

A magic link is a single-use login token sent by email. Generate a random token, store its hash with an expiry of about 10 minutes, and make the link open a page that asks for a click before consuming the token. Email link scanners fetch URLs automatically, so a GET that logs in directly can be used up before the user sees it.

Tie the login to the browser that asked for it, for example by setting a short-lived cookie during the request and requiring it at consumption. Otherwise an attacker who gets the email can log in on their own device.

## 97: How do you implement social login with account linking?

Use OIDC with each provider, and key the external identity by the issuer and `sub` pair, never by email alone. When a user signs in with a provider for the first time, check whether a local account already has the same verified email. Link only when the email is verified by the provider, and ask the user to confirm the link while they are logged in, since email addresses can be recycled or unverified on some providers.

Keep the provider's `sub` as the lasting link, and let users unlink an identity only if they still have another way to sign in.

## 98: How do you handle tokens in a mobile app?

Use the authorization code flow with PKCE through the system browser, following RFC 8252 for native apps. Store refresh tokens in the platform's secure storage, such as the iOS Keychain or Android Keystore with hardware backing. Do not put tokens in plain preferences files or in the app bundle.

Use the access token in memory and refresh it when it expires. Consider sender-constrained tokens for high-value apps, and wipe tokens on logout or when the device reports a compromise.

## 99: How do you check permissions in a GraphQL resolver without N+1 queries?

A naive resolver checks permission for each item in a list, which causes one permission lookup per row. Batch the checks: collect the resource IDs in a DataLoader, then run one bulk check for the whole set, such as a list-objects query or a batch policy call, and resolve each field from the result.

Put the check on the data layer where possible, so a query returns only the rows the user can see. Authorize the root field and each nested object that carries sensitive data, because a valid parent does not mean every child is allowed.

## 100: How do you apply permission filters to paginated lists without breaking pages?

Filtering after pagination returns short or empty pages, and the cursor drifts. If a page of 20 rows contains 3 visible items, the user sees 3 results and a misleading "no more" state. Push the permission filter into the query, using the tenant ID, the membership table or a relationship lookup, so the database paginates only visible rows.

For relationship-based rules that are hard to express in SQL, fetch candidate IDs from the permission service in chunks and keep fetching until the page is full. Keep the cursor based on a stable sort key, not an offset, so new inserts do not shift results.

# Advanced Questions (101-150)

## 101: How would you design an authentication service for millions of users?

Split the system into parts with different scaling needs. The login and token endpoints are read-heavy and bursty, so they sit behind a CDN for static assets and a regional load balancer. The credential store (password hashes, passkey public keys, MFA secrets) is small but critical, so it lives in a strongly consistent database with backups and audit. Sessions and refresh token state are high-churn, so they go to a sharded key-value store. Signing keys live in a KMS or HSM.

Stateless verification means most API calls never touch the auth service. Login spikes, such as a morning rush or a marketing event, are absorbed by autoscaling the token service and by queueing non-critical work like email. Set SLOs for login latency and token issuance, and plan for password hashing as the main CPU cost, since Argon2 with a tuned cost takes real CPU per login.

## 102: How do you manage signing keys with KMS or an HSM?

Keep the private signing key inside a KMS or HSM and never export it. The token service sends the digest to the KMS for signing, or it uses a key handle that the HSM protects. Access to sign is granted to the token service's identity only, and every signing call is logged. Keys have a `kid`, a defined rotation schedule, and a documented emergency rotation.

Latency matters: a KMS call per token adds milliseconds and cost. Issue tokens in batches where possible, or cache a short-lived signing key in memory with a strict lifetime, and treat the HSM as the root of trust for those keys.

## 103: What failure modes does JWKS caching create during key rollover?

Verifiers cache public keys. If a service caches an old JWKS and the issuer has already switched to a new key, every token signed with the new key fails verification until the cache refreshes. The reverse is also dangerous: removing the old key too early rejects tokens that are still valid.

Mitigate by publishing new keys early, keeping old keys until all tokens signed with them have expired, and having verifiers refresh on an unknown `kid` with rate limits. Monitor verification failures per `kid`, so a bad rollout shows up in minutes.

## 104: How do you size and shard a session store for global login traffic?

Estimate the number of active sessions, the size of each record, and the read and write rates. A record of 1 KB with 10 million active users needs about 10 GB, which is small, but the write rate from "last seen" updates can be large. Reduce writes by updating last-seen at a coarse interval, such as once every few minutes.

Shard by session ID using consistent hashing, so adding nodes moves only part of the keyspace. Replicate within a region for failover, and keep the session data local to the region that created it unless the product needs global sessions. Set a TTL on every key so expired sessions are removed without a cleanup job.

## 105: How do you design multi-region authentication with low latency and failover?

Run the verification path in every region, since it needs only public keys and can run locally. For login, choose between an active-active design and a primary region with fast failover. Active-active requires that credentials and sessions replicate across regions with conflict rules, while primary-with-failover is simpler but adds latency for users far from the primary.

Route users by geography and keep the identity data in a region that meets data residency rules. Test failover regularly, and be explicit about what happens to in-flight logins during a region switch, because users will retry and create duplicate sessions.

## 106: What should happen when the identity provider is down?

Decide per resource. Requests that carry a valid access token should keep working, because stateless verification does not need the provider. New logins and refreshes will fail, so the app should show a clear message and keep the user's local state rather than logging them out. Refresh tokens should be retained, so the session resumes when the provider returns.

Plan for longer outages with a break-glass path for administrators, and make sure the monitoring can tell that the provider is down rather than the user's network. Do not fall back to accepting unverified tokens, because that turns an outage into a security hole.

## 107: How does refresh token family detection limit the blast radius of a theft?

When a stolen refresh token is used after the legitimate client has rotated it, the server sees a reused token and revokes the family. The attacker and the user are both logged out, and the user must log in again with MFA. Without families, the attacker could keep a session alive by taking each new token as it appears.

The limit is that the detection works only after the first reuse. If the attacker uses the token before the legitimate client does, the legitimate client gets the reuse error and triggers the revocation. Either way the attacker's access ends at the next rotation, which is why short access tokens and fast rotation matter together.

## 108: What does the OAuth 2.0 Security Best Current Practice (RFC 9700) require?

RFC 9700 consolidates lessons from real attacks into concrete requirements. It requires PKCE for authorization code flows, exact matching of redirect URIs, and the `state` parameter for CSRF protection. It removes the implicit grant and the resource owner password grant, and it requires sender-constrained tokens or refresh token rotation for public clients. It also calls for the `iss` parameter in authorization responses to defend against mix-up attacks, and for short-lived authorization codes that can be used once.

Treat RFC 9700 as the baseline for new designs, and check each client and authorization server against it during reviews.

## 109: What changed in OAuth 2.1 compared with OAuth 2.0?

OAuth 2.1 is an IETF draft that folds the current best practices into one spec, so readers do not have to track many extensions. It requires PKCE for all clients, removes the implicit grant and the password grant, requires exact redirect URI matching, and requires refresh tokens for public clients to be rotated or sender-constrained. It also drops some allowances that made OAuth 2.0 easy to misuse.

Because it is a draft, check its current status before citing it as a standard. The practical advice is the same either way: implement the OAuth 2.1 rules now, since they match RFC 9700.

## 110: How do sender-constrained tokens defeat token theft?

A bearer token works for anyone who holds it. A sender-constrained token is bound to a key or a certificate that the client holds, so a stolen token fails unless the attacker also has the key. With mTLS-bound tokens (RFC 8705), the access token carries a hash of the client certificate, and the resource server checks that the TLS client certificate matches. With DPoP (RFC 9449), each request carries a fresh signed proof.

The trade-off is complexity. mTLS works well between servers, and DPoP suits browsers and mobile apps. Both still need short lifetimes and monitoring, since a compromised client can still make requests with its own key.

## 111: What are the main attacks against OAuth flows?

The most common are authorization code interception (fixed by PKCE), redirect URI manipulation (fixed by exact matching), CSRF on the callback (fixed by `state`), mix-up attacks where a client sends a code to the wrong authorization server, token leakage through referrers, logs or browser history, and token replay from a stolen bearer token. Open redirects on the client can also turn a valid redirect URI into an attack path.

A good review checks each flow against each attack class and asks what happens if a token or code leaks.

## 112: How does a mix-up attack work and how do you defend against it?

In a mix-up attack, a client supports two authorization servers, one honest and one controlled by the attacker. The attacker tricks the user into starting the flow at the attacker's server, then sends the response to the client's redirect URI. The client may send the authorization code it received from the attacker to the honest server, or the other way round, which leaks codes or tokens.

Defend by checking the `iss` parameter in the authorization response against the issuer the client started with, which RFC 9700 requires, and by using a separate redirect URI per authorization server. Clients should also store the issuer with the `state` for each login.

## 113: How do you defend against JWT algorithm confusion attacks?

In an algorithm confusion attack, the attacker changes `alg` from RS256 to HS256 and signs the token with the server's public key, treated as an HMAC secret. A verifier that picks the algorithm from the token accepts it. The defense is to pin the algorithm on the verifier, and to use key types that match the algorithm.

```javascript
import { jwtVerify, importSPKI } from "jose";

const publicKey = await importSPKI(process.env.AUTH_PUBLIC_KEY_PEM, "RS256");

export function verify(token) {
  // Only RS256 is accepted. An HS256 token signed with the public key is rejected.
  return jwtVerify(token, publicKey, {
    algorithms: ["RS256"],
    issuer: "https://auth.example.com/",
    audience: "https://api.example.com",
  });
}
```

Never accept `none`, do not mix symmetric and asymmetric keys in one verifier, and keep the verifier's configuration out of the token.

## 114: What is the confused deputy problem in OAuth and how do you prevent it?

A confused deputy is a service that holds privileges and uses them for a request it should not serve, because it cannot tell who is really asking. In OAuth, a service that accepts an access token meant for another API, or forwards the user's token to a third-party API, can be tricked into acting for the wrong party.

Prevent it with audience checks on every resource server, tokens issued for one audience only, token exchange for downstream calls, and never forwarding a user's token to services that did not earn it. Bind consent to the client ID, so one app cannot reuse another app's grant.

## 115: How would you scale a ReBAC check across billions of relationships?

Store relationship tuples in a sharded store keyed by object and by user, with indexes for both directions, since checks walk from a user to objects and from objects to users. Precompute common paths when the cost of walking is high, such as flattening nested folder membership, and cache results with the consistency token from the last write.

Limit the depth of rewrites and the fan-out of each check, and add timeouts, so a deep org chart cannot make one check touch millions of tuples. Batch checks for lists, and keep write amplification in mind when a group with a huge membership changes.

## 116: What is a zookie in Zanzibar and why does it matter?

A zookie is an opaque consistency token that Zanzibar returns after a write. A client sends it with a later check to ask for a result at least as new as that write. Without it, a user could remove someone from a group and still see that person allowed to read a document, because a cache served an older state.

Zookies let the system use caches aggressively for reads that do not need the latest state, and enforce freshness only where a user just changed something. The client passes the token along with the request flow, so the freshness guarantee follows the user's actions.

## 117: What is the new enemy problem in authorization caching?

The new enemy problem happens when a cache serves a stale decision that lets a user see content added after they were removed from the group. Alice removes Bob from a shared folder, then adds a new document to the folder. If Bob's cached permission is still valid and the new document's entry is computed from an older view, Bob can read the document he should not see.

The fix is ordering: a check after a write must see that write, which zookies or snapshot reads provide. Caches keyed by a consistency token or a write timestamp avoid the problem without giving up all caching.

## 118: How do you keep ABAC decisions fast under high request rates?

Keep the policy input small and local. Load the attributes the decision needs into the request, or into a fast local cache, rather than querying several services per check. Compile the policies into an efficient form, and index rules by the action and resource type, so the engine evaluates only the relevant ones.

Partial evaluation helps: the engine can precompute the parts of a policy that depend only on static data, leaving a small residual check per request. Measure p99 latency per policy, and move expensive attribute lookups to the data layer by filtering queries directly.

## 119: How do you run a policy engine without adding latency to every request?

Run the engine as a library or a sidecar in the same pod or host, so a decision is an in-process or local call rather than a network hop. Push policy bundles to the engine on a schedule or on change, and let the engine keep the bundle in memory. Use a short timeout on the local call and a defined fail-closed behavior.

For data-heavy decisions, the engine should receive the data it needs rather than fetching it, because a fetch inside the policy engine adds latency and a dependency. Monitor the bundle version each instance runs, so a stuck sidecar is visible.

## 120: How do you roll out a policy change safely?

Test the change against the existing test suite, then run it in shadow mode: evaluate the new policy alongside the current one for real requests, log the differences, and do not enforce the new result. Review the differences, which often reveal rules that were never written down. Roll out gradually by tenant or by percentage, with a fast revert path.

Version every policy, keep the version in the decision log, and tie each deployment to a change record. The rollback should be a configuration change, not a code deploy.

## 121: How do you handle passkey recovery when a device is lost?

Passkeys are bound to devices, but many platforms sync them through a cloud account, so losing a phone does not always lose the passkey. Design for the cases where it does. Allow users to register more than one passkey, including a hardware key, and keep an account recovery path that does not depend on a single device.

Recovery options include recovery codes stored offline, a verified email or phone combined with a waiting period, and support-assisted checks for high-value accounts. Every recovery should revoke sessions and notify the user. Passkeys are phishing-resistant, but recovery is still a password-like path, so it needs the same care.

## 122: How do you design WebAuthn attestation and credential storage?

Attestation lets the relying party learn what kind of authenticator created a credential. Most consumer apps use `none` attestation, which avoids collecting device identifiers and keeps onboarding simple. Enterprises that require hardware-backed keys can request direct attestation and check the authenticator's certificate chain against a list of allowed vendors.

Store the credential ID, the public key, the signature counter, the transports and the backup-eligibility flags. Key the lookup by credential ID, and never trust the counter alone, because synced passkeys often keep it at zero. Encrypt any stored personal data, and let users remove credentials individually.

## 123: How do you defend against MFA fatigue and phishing?

MFA fatigue happens when an attacker with a password floods the user with push prompts until one is approved by mistake. Defend by using number matching, where the login screen shows a code the user must type into the app, and by rate limiting push prompts with a lockout after a few denials. Show the location and app name in the prompt.

For phishing, prefer phishing-resistant factors such as passkeys or FIDO2 keys, because they check the origin. Watch for proxy attacks that relay codes in real time, and detect logins from new devices or impossible travel, then step up the requirement for them.

## 124: How do you design SCIM deprovisioning with a latency guarantee?

Deprovisioning should happen within a stated time, such as five minutes for high-risk apps, not "eventually". Process SCIM events as they arrive, with a queue, retries and dead-letter handling. Treat a `active: false` update as an immediate revocation: disable the user, revoke sessions and refresh tokens, and remove direct grants.

Run a reconciliation job that compares the directory with the app's users, since missed events happen. Measure the time from the directory change to the app change, and alert when it exceeds the guarantee.

## 125: How do you defend SAML against signature wrapping attacks?

A signature wrapping attack moves the signed assertion somewhere the signature check does not look, and inserts a forged assertion where the application reads claims. The defense is to validate the signature on the exact element you use, by ID, and to reject responses with more than one assertion or with unexpected structure. Use a maintained SAML library, keep it updated, and reject XML that contains DOCTYPE declarations to block XML tricks.

Check the issuer, the audience, the recipient, the `InResponseTo` value for SP-initiated flows, and the validity window. Store used assertion IDs for the validity period to block replay.

## 126: How do token exchange chains handle delegation and the act claim?

When a service acts for a user, the exchanged token can carry an `act` claim that names the acting party, and that claim can nest when one service calls another on behalf of the same user. The chain then shows who did what: the user, the first service and the second service. Each exchange should narrow the scope and the audience, and the issuer should cap how deep the chain can go.

Resource servers must read the whole chain, not only the subject. An allow rule that checks only `sub` will accept a call made by a compromised service acting for a user, so policies should also check which services are in the chain.

## 127: How does SPIFFE and SPIRE give workloads identity?

SPIFFE defines a standard identity for workloads: an ID in the form `spiffe://trust-domain/path`, delivered as an X.509 SVID certificate or a JWT SVID. SPIRE is the reference implementation that attests a workload (for example by its Kubernetes service account or its node) and issues short-lived SVIDs that rotate automatically.

This gives every service a verifiable identity without static secrets. Services use mTLS with the SVID for service-to-service calls, and user identity is still carried in tokens. Trust bundles are distributed so that services in one trust domain can verify another's identity when federation is set up.

## 128: How do you revoke stateless tokens across 100 services?

Revocation in a stateless design has three layers. Keep access tokens short, so most revocations expire within minutes. Publish revocation events on a message bus, such as a `user.revoked` event with a `revoked_before` timestamp, and have each service keep a small local cache of revoked subjects. For high-risk actions, call the introspection endpoint, with the cache in front of it.

The cache must be bounded and must expire entries, since a permanent cache of revoked users grows without limit. Track the event lag, because a service that misses the bus keeps accepting tokens. A fail-closed rule for stale caches reduces that risk at the cost of some availability.

## 129: How do you design a session store that survives a region failure?

Replicate session records to a second region asynchronously, and accept that the last few writes may be lost in a failover. Users whose session is lost are asked to log in again, and their refresh tokens, if stored in a durable replicated store, keep the login quick. Use a store with cross-region replication built in, and test the failover path under load.

Avoid sticky routing that depends on one region's memory. Make the session ID globally routable, so a failover can send the request to another region. Keep the cost of a lost session low by making re-login fast.

## 130: How do you detect credential stuffing across distributed login endpoints?

Credential stuffing uses leaked username and password pairs at scale, with many IP addresses and low attempts per account, so per-IP limits alone miss it. Track signals across the whole fleet: the rate of failures per account, the share of logins from new devices, the failure ratio per password hash and the use of known breached passwords.

Check passwords against a breach list, such as a k-anonymity API, and require MFA or a challenge when the signals spike. Keep the detection in a shared data pipeline so that a burst across regions is seen as one event.

## 131: How do you design audit logging for authorization decisions at scale?

Log decisions as structured events with the subject, action, resource, tenant, the decision, the policy version, the request ID and the reason. Sampling every decision is expensive, so log all denials and sensitive allows, and sample routine allows at a stated rate. Send events through a queue to an append-only store that is partitioned by tenant and time.

Make the logs queryable for the questions auditors ask, such as "who accessed this document in the last 90 days". Protect the log store with separate access, and set retention rules that meet the regulation without keeping personal data longer than needed.

## 132: How do you handle clock skew and time-based validation at scale?

Token validation depends on `exp`, `nbf` and `iat`, so clock drift causes false failures. Sync servers with NTP or the cloud time service, monitor drift, and allow a small leeway such as 30 to 60 seconds. Do not allow large leeways to paper over a bad clock, because they widen the replay window.

At scale, clock issues look like random 401s on a subset of hosts. Alert on drift, and make the verifier log the skew it observed, which points directly at the bad host.

## 133: How do you invalidate a permission cache from change events?

Emit an event whenever a role, membership or relationship changes, and include the affected subjects and objects. Consumers delete or update the cache entries for those keys, and they also bump a per-tenant version, so that entries built from older versions are ignored. A version bump is cheaper than enumerating entries when a group with many members changes.

Use at-least-once delivery and make the handlers idempotent. Add a periodic full refresh for caches that drift, and track the lag between the change and the cache update.

## 134: How do you run a BFF and an API on different domains with cookies?

Cookies are scoped by domain, so a cookie set by `auth.example.com` is not sent to `api.example.com` unless it is set for the parent domain. The clean design keeps the BFF and the SPA on one site, such as `app.example.com` for both, so `SameSite=Lax` works and the cookie goes only to that site. The BFF then calls the API server to server with the token.

If the API must be called directly from the browser on another site, the cookie needs `SameSite=None; Secure`, CORS with credentials, and CSRF protection, and the app loses some of the protection that `Lax` gives. Prefer the same-site BFF.

## 135: Scenario: design the login system for a banking app.

Start with the threat model: account takeover, phishing, SIM swap and insider misuse. Use passkeys or FIDO2 keys as the primary factor for returning users, with the app bound to the device. Use the authorization code flow with PKCE through a BFF for the web, and the system browser with secure storage for mobile. Keep the access token short, and do not let refresh tokens leave the server for web clients.

Add step-up authentication for transfers, payee changes and profile changes, with a waiting period for new payees and a notice to the customer. Use device binding and risk scoring to trigger challenges, log every login and decision, and keep the auth service in a separate, tightly controlled account. Plan for IdP outages with a documented break-glass process for staff, and run regular red-team exercises on the login flow.

## 136: Scenario: design authorization for a SaaS with org roles and document sharing.

Model three things: tenant membership with roles (owner, admin, member), resource ownership, and shares. Tenant roles are checked first and bound to the tenant. Documents belong to a folder or workspace, and shares are relationship tuples, such as a user being a viewer of a document or a group being an editor of a folder. A check combines the tenant role with the relationship graph.

Store the tuples in a ReBAC engine like OpenFGA or a Zanzibar-style store. Enforce tenant isolation in every query, and filter lists in the database. Audit every share and permission change, add expiring links with clear scopes, and make sure that removing a user from the tenant immediately revokes their shares.

## 137: Scenario: design SSO for 500 enterprise tenants with their own IdPs.

Create a tenant connection record for each customer with the protocol (SAML or OIDC), the issuer, the metadata or JWKS, the allowed domains and the group mappings. Route logins by domain or tenant slug, and validate the issuer against the tenant's record on every callback. Keep the connection configuration in a database with change control, and make the admin setup flow self-service with test logins.

Support JIT provisioning for quick onboarding and SCIM for deprovisioning. Monitor per-tenant login success rates, certificate expiry and metadata changes, because certificate rotation at a customer is a frequent cause of outages. Give each tenant a fallback admin login for emergencies.

## 138: Scenario: design OAuth scopes and rate limits for a public API.

Design scopes around resources and actions, such as `orders:read` and `orders:write`, and keep them coarse enough to understand on a consent screen. Issue tokens through the authorization code flow with PKCE for apps and client credentials for server integrations. Each app registers and receives its own client ID, with a secret that can be rotated.

Rate limits apply per client and per customer, with a token bucket in a shared store and headers that show the remaining quota. Tier the limits by plan, and let customers see their usage. Log scope use, so you can remove scopes that no client uses, and version the API so that scope changes do not break existing consent.

## 139: Scenario: a token leak was found in logs. What is the response plan?

First, contain. Revoke the affected tokens and refresh token families if the leak exposes the tokens themselves, rotate any signing or client secret that may be exposed, and block the log source until it is fixed. Find every place the token could have gone: log storage, backups, error trackers and analytics. Purge them where the tooling allows and record what could not be removed.

Then investigate. Search the audit logs for use of the leaked tokens, since the `jti` or the hash helps match them, and check for unusual access patterns. Notify affected users and any customer that needs notice under contract or regulation. Finally, fix the cause: remove the logging code, add redaction at the logging layer, add a secret scanner in CI, and write the lessons into the runbook.

## 140: Scenario: design identity for a mobile app with offline access.

Use the authorization code flow with PKCE through the system browser, and store the refresh token in the platform's secure storage. For offline use, keep a local cache of the user's data and a signed, time-limited local session that says the user was authenticated recently. Do not treat an expired local session as a reason to delete data, because the user may be offline for days.

When the device reconnects, refresh the access token and reconcile the queued actions with the server, rejecting any that the current permissions no longer allow. For sensitive offline actions, require a biometric unlock to open the local data. Revoke the device's tokens from the server when the user reports a lost phone.

## 141: Scenario: design auth for a CLI and a background worker acting for users.

The CLI should use the device authorization grant so the user approves on a browser, and then store a refresh token in the OS keychain with a narrow scope. The background worker should not hold a user's refresh token for long. Instead, it should use token exchange or a delegated grant to obtain short-lived access for each job, with the job ID in the token's context and a narrow audience.

Track the worker's acts in the audit log with both the job and the user, and let the user revoke the delegated grant from the account page. If the worker is only server-owned, use client credentials and give it its own permissions rather than borrowing a user's.

## 142: How do you handle user deletion across an identity system?

Deleting a user means more than removing the row. Revoke all sessions and refresh tokens, remove passkeys, MFA secrets and recovery codes, and disable the account at each IdP and federated app through SCIM or a deletion event. Remove the user from roles and relationships, and purge or pseudonymize their identity data according to the retention policy.

Keep an audit trail that proves the deletion happened, without keeping the personal data. Handle backups with a documented retention window, because restoring a backup could bring back a deleted user unless a deletion list is applied after restore.

## 143: What are the trade-offs of building auth in-house versus a managed provider?

A managed provider saves time on the hard parts: standards compliance, MFA, passkeys, SSO connectors, breach detection, audit logs and certified security practices. It also brings per-user costs that grow with scale, limits on customization, and a dependency that can fail or change terms. Migration out of a provider takes planning, because password hashes and MFA secrets are often hard to export.

Building in-house gives control over data residency, the token model and the cost per user at very high scale. It also means owning the security patches, the key management, the incident response and the compliance work. Most products should start with a managed provider, keep their authorization model in their own code or in a dedicated engine, and revisit the decision when scale or constraints demand it.

## 144: How do you design just-in-time privileged access for admins?

Standing admin rights are a risk, so grant them only when needed. An admin requests elevated access for a stated reason and a duration, a second person or an automated policy approves it, and the system issues a short-lived role or token. The grant expires automatically, and every action under it is logged with the request ID.

Require strong authentication for each elevation, such as a fresh passkey check, and limit which systems can be elevated together. Review the grants on a schedule, and alert on any elevation that was not requested through the workflow.

## 145: How do you test an identity system against an IdP outage?

Run failure drills where the IdP is made unreachable in a test environment, and observe what the apps do. Check that existing sessions keep working, that new logins show a clear message, that refresh failures do not log out users with valid sessions for longer than intended, and that the break-glass path works. Measure how long it takes to recover once the IdP returns.

Also inject slow responses, not just failures, since timeouts often cause more damage than hard errors. Include JWKS fetch failures and expired cache entries in the drill, and record the findings as tickets with owners.

## 146: How do you model AI agents as principals acting on behalf of users?

An agent should be a distinct principal, not a copy of the user. Give it its own client identity and an access token that carries the user's subject and the agent's identity, usually with token exchange and the `act` claim. Grant only the scopes the task needs, and make the agent ask the user for consent for sensitive actions, such as sending messages or spending money.

Because an agent can be steered by content it reads, treat tool outputs as untrusted and check each tool call against the user's permissions at the resource server, not in the prompt. Log every call with the user, the agent and the tool, and let users see and revoke what their agents can do.

## 147: How does JWT size affect performance, and how do you reduce it?

Each request carries the token, so a large token adds bytes to every call and can exceed header size limits at proxies and gateways. Groups, roles and permissions often grow the payload over time, and a user with hundreds of groups can produce a token larger than 8 KB, which some servers reject.

Reduce size by keeping only the claims the API needs, using role names rather than full group lists, and moving detailed permissions to a lookup in the authorization service. For users with many groups, return a reference, not the list, and fetch the permissions on demand with caching.

## 148: How do you set SLOs and error budgets for an auth system?

Set separate objectives for the parts users notice. Login availability and latency are one, such as 99.95 percent of logins succeeding in under two seconds. Token issuance and refresh are another. Token verification at the APIs is often the most critical, since it affects every request, so its objective should be the highest.

Measure success carefully. A 401 for a wrong password is correct behavior, not an error, so exclude expected failures from the error budget. Track the error budget by region, and set policies, such as freezing risky changes to the login flow when the budget runs out.

## 149: Scenario: migrate 50 million users from sessions to tokens with zero downtime.

Run both systems side by side. First put a token validator in front of the existing session check, so the APIs accept either a session cookie or a token, and roll it out behind a flag. Next, issue tokens to new logins and to users on refresh, with the session still valid, so both paths work. Migrate the web client to the BFF pattern, then move mobile and third-party clients.

Track the share of traffic on each path, and keep the session store available until the last user has moved or until a sunset date is announced. Plan for users who are offline for months by making the old session path accept them until the cutoff, and tell them in advance. Test rollback at each step.

## 150: Scenario: design break-glass access for a healthcare app.

Break-glass access lets a clinician reach a patient record outside their normal permissions in an emergency. Design it as a deliberate, logged override: the clinician confirms the emergency, enters a reason, and receives a short-lived grant that covers only that patient. The grant is reviewed later, and the access is flagged to the privacy team with the record and the reason.

Make the path fast enough for real emergencies, so it should not require a second approver in the moment. Set alerts for unusual volume, such as one user opening many records, and block break-glass for accounts that are suspended. Review break-glass use each week, and keep the policy and its decisions in the audit trail that regulators can read.
