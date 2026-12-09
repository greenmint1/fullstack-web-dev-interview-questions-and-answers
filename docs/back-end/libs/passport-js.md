# Passport.js Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions and answers about Passport.js: 50 easy, 50 moderate and 50 advanced. The answers target Passport 0.7 (the latest release on npm at the time of writing), with Express and express-session as the web framework and session setup. Code examples use JavaScript and Node.js.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Passport.js?](#1-what-is-passportjs)
- [2: What is a strategy in Passport?](#2-what-is-a-strategy-in-passport)
- [3: How do you install Passport and a local strategy?](#3-how-do-you-install-passport-and-a-local-strategy)
- [4: What does passport.use() do?](#4-what-does-passportuse-do)
- [5: What does passport.authenticate() return?](#5-what-does-passportauthenticate-return)
- [6: What does the verify function do in passport-local?](#6-what-does-the-verify-function-do-in-passport-local)
- [7: What do the arguments of done mean?](#7-what-do-the-arguments-of-done-mean)
- [8: What is serializeUser?](#8-what-is-serializeuser)
- [9: What is deserializeUser?](#9-what-is-deserializeuser)
- [10: Why does session-based Passport need express-session?](#10-why-does-session-based-passport-need-express-session)
- [11: What does passport.session() do?](#11-what-does-passportsession-do)
- [12: What is req.user?](#12-what-is-requser)
- [13: What does req.isAuthenticated() return?](#13-what-does-reqisauthenticated-return)
- [14: What does req.login() do?](#14-what-does-reqlogin-do)
- [15: How do you log out in Passport 0.7?](#15-how-do-you-log-out-in-passport-07)
- [16: What is the difference between successRedirect and failureRedirect?](#16-what-is-the-difference-between-successredirect-and-failureredirect)
- [17: What does the failureFlash option do?](#17-what-does-the-failureflash-option-do)
- [18: What is passport-local used for?](#18-what-is-passport-local-used-for)
- [19: What do usernameField and passwordField do?](#19-what-do-usernamefield-and-passwordfield-do)
- [20: What is passport-jwt?](#20-what-is-passport-jwt)
- [21: What is ExtractJwt?](#21-what-is-extractjwt)
- [22: How do you set up a JWT strategy?](#22-how-do-you-set-up-a-jwt-strategy)
- [23: How do you turn off sessions for one route?](#23-how-do-you-turn-off-sessions-for-one-route)
- [24: What is req.authInfo?](#24-what-is-reqauthinfo)
- [25: What does passport.initialize() do?](#25-what-does-passportinitialize-do)
- [26: What is OAuth 2.0 in simple terms?](#26-what-is-oauth-20-in-simple-terms)
- [27: Which strategy would you use for Google login?](#27-which-strategy-would-you-use-for-google-login)
- [28: What is callbackURL in an OAuth strategy?](#28-what-is-callbackurl-in-an-oauth-strategy)
- [29: What does the scope option do for Google login?](#29-what-does-the-scope-option-do-for-google-login)
- [30: What is OpenID Connect?](#30-what-is-openid-connect)
- [31: How do you protect a route with Passport?](#31-how-do-you-protect-a-route-with-passport)
- [32: What is a custom callback in passport.authenticate?](#32-what-is-a-custom-callback-in-passportauthenticate)
- [33: What should you store for a local password login?](#33-what-should-you-store-for-a-local-password-login)
- [34: Why does the order of middleware matter?](#34-why-does-the-order-of-middleware-matter)
- [35: What happens when the login fails and there is no failure option?](#35-what-happens-when-the-login-fails-and-there-is-no-failure-option)
- [36: What is the difference between authentication and authorization?](#36-what-is-the-difference-between-authentication-and-authorization)
- [37: What is a session in a web app?](#37-what-is-a-session-in-a-web-app)
- [38: How does a session cookie work with Passport?](#38-how-does-a-session-cookie-work-with-passport)
- [39: Where does Passport keep the user ID in the session?](#39-where-does-passport-keep-the-user-id-in-the-session)
- [40: What is the difference between req.login and passport.authenticate?](#40-what-is-the-difference-between-reqlogin-and-passportauthenticate)
- [41: What is passport-github2?](#41-what-is-passport-github2)
- [42: What is a client ID and client secret?](#42-what-is-a-client-id-and-client-secret)
- [43: How do you read a user's email from a Google profile?](#43-how-do-you-read-a-users-email-from-a-google-profile)
- [44: What does passport.authenticate with a strategy name do if the strategy is not registered?](#44-what-does-passportauthenticate-with-a-strategy-name-do-if-the-strategy-is-not-registered)
- [45: Can you use more than one strategy on one app?](#45-can-you-use-more-than-one-strategy-on-one-app)
- [46: What is the default failure response for passport-jwt?](#46-what-is-the-default-failure-response-for-passport-jwt)
- [47: How do you get the logged-in user in a route?](#47-how-do-you-get-the-logged-in-user-in-a-route)
- [48: What does done(null, false) do in a verify function?](#48-what-does-donenull-false-do-in-a-verify-function)
- [49: What does done(err) do in a verify function?](#49-what-does-doneerr-do-in-a-verify-function)
- [50: How do you protect an API route that should not use cookies?](#50-how-do-you-protect-an-api-route-that-should-not-use-cookies)

### Moderate Questions (51-100)

- [51: How do you store login error messages in the session?](#51-how-do-you-store-login-error-messages-in-the-session)
- [52: What does failWithError do?](#52-what-does-failwitherror-do)
- [53: What is successReturnToOrRedirect?](#53-what-is-successreturntoorredirect)
- [54: What does the assignProperty option do?](#54-what-does-the-assignproperty-option-do)
- [55: Can you pass more than one strategy name to passport.authenticate?](#55-can-you-pass-more-than-one-strategy-name-to-passportauthenticate)
- [56: What changed about session handling at login in Passport 0.6 and 0.7?](#56-what-changed-about-session-handling-at-login-in-passport-06-and-07)
- [57: What is session fixation?](#57-what-is-session-fixation)
- [58: What does keepSessionInfo do?](#58-what-does-keepsessioninfo-do)
- [59: Why does req.logout need a callback in 0.7?](#59-why-does-reqlogout-need-a-callback-in-07)
- [60: What does express-session's resave option do?](#60-what-does-express-sessions-resave-option-do)
- [61: What does saveUninitialized do?](#61-what-does-saveuninitialized-do)
- [62: How do you set safe cookie options for a login session?](#62-how-do-you-set-safe-cookie-options-for-a-login-session)
- [63: Why do secure cookies fail behind a load balancer?](#63-why-do-secure-cookies-fail-behind-a-load-balancer)
- [64: Why should you not use the default MemoryStore in production?](#64-why-should-you-not-use-the-default-memorystore-in-production)
- [65: How do you store sessions in Redis?](#65-how-do-you-store-sessions-in-redis)
- [66: How do you add a remember me option?](#66-how-do-you-add-a-remember-me-option)
- [67: How do you check roles after Passport has loaded the user?](#67-how-do-you-check-roles-after-passport-has-loaded-the-user)
- [68: What does the 401 and 403 difference mean here?](#68-what-does-the-401-and-403-difference-mean-here)
- [69: How do you handle a disabled account in a verify function?](#69-how-do-you-handle-a-disabled-account-in-a-verify-function)
- [70: Should login errors say whether the email or the password was wrong?](#70-should-login-errors-say-whether-the-email-or-the-password-was-wrong)
- [71: How do you link a Google account to an existing local account?](#71-how-do-you-link-a-google-account-to-an-existing-local-account)
- [72: What is the state parameter in OAuth?](#72-what-is-the-state-parameter-in-oauth)
- [73: What does passReqToCallback do?](#73-what-does-passreqtocallback-do)
- [74: How does passport-jwt read the token from a cookie?](#74-how-does-passport-jwt-read-the-token-from-a-cookie)
- [75: What does ignoreExpiration do in passport-jwt?](#75-what-does-ignoreexpiration-do-in-passport-jwt)
- [76: How do you limit a JWT to one audience and issuer?](#76-how-do-you-limit-a-jwt-to-one-audience-and-issuer)
- [77: What is secretOrKeyProvider?](#77-what-is-secretorkeyprovider)
- [78: How do you pin the signing algorithm for JWT?](#78-how-do-you-pin-the-signing-algorithm-for-jwt)
- [79: What does req.isAuthenticated return for a route with session false?](#79-what-does-reqisauthenticated-return-for-a-route-with-session-false)
- [80: How do you write a custom strategy?](#80-how-do-you-write-a-custom-strategy)
- [81: What does this.pass() do in a custom strategy?](#81-what-does-thispass-do-in-a-custom-strategy)
- [82: How do you test a route that needs a login?](#82-how-do-you-test-a-route-that-needs-a-login)
- [83: How do you unit test a verify function?](#83-how-do-you-unit-test-a-verify-function)
- [84: How do you limit login attempts?](#84-how-do-you-limit-login-attempts)
- [85: What is the default name of the session cookie in express-session?](#85-what-is-the-default-name-of-the-session-cookie-in-express-session)
- [86: What is the difference between logging out and destroying the session?](#86-what-is-the-difference-between-logging-out-and-destroying-the-session)
- [87: Why use POST for the logout route?](#87-why-use-post-for-the-logout-route)
- [88: What is a CSRF attack and does Passport stop it?](#88-what-is-a-csrf-attack-and-does-passport-stop-it)
- [89: How do you get user data into an API response safely?](#89-how-do-you-get-user-data-into-an-api-response-safely)
- [90: How do you combine Passport with Express Router?](#90-how-do-you-combine-passport-with-express-router)
- [91: How do you keep a user logged in across two subdomains?](#91-how-do-you-keep-a-user-logged-in-across-two-subdomains)
- [92: Why must both apps share the same session store and secret?](#92-why-must-both-apps-share-the-same-session-store-and-secret)
- [93: What does passport.authenticate do if the verify function never calls done?](#93-what-does-passportauthenticate-do-if-the-verify-function-never-calls-done)
- [94: How do you handle the OAuth callback when the user clicks cancel?](#94-how-do-you-handle-the-oauth-callback-when-the-user-clicks-cancel)
- [95: What is the difference between passport.authenticate and passport.authorize?](#95-what-is-the-difference-between-passportauthenticate-and-passportauthorize)
- [96: Should you store the access token from an OAuth provider?](#96-should-you-store-the-access-token-from-an-oauth-provider)
- [97: How do you handle a Google login for a user who has no email?](#97-how-do-you-handle-a-google-login-for-a-user-who-has-no-email)
- [98: How can you show a login page only to logged-out users?](#98-how-can-you-show-a-login-page-only-to-logged-out-users)
- [99: How do you log out a user from every device?](#99-how-do-you-log-out-a-user-from-every-device)
- [100: What does the user object look like after deserializeUser if the user was deleted?](#100-what-does-the-user-object-look-like-after-deserializeuser-if-the-user-was-deleted)

### Advanced Questions (101-150)

- [101: What happens inside passport.authenticate when a request arrives?](#101-what-happens-inside-passportauthenticate-when-a-request-arrives)
- [102: What does req.login do step by step in Passport 0.7?](#102-what-does-reqlogin-do-step-by-step-in-passport-07)
- [103: Why should the redirect after login go inside the callback?](#103-why-should-the-redirect-after-login-go-inside-the-callback)
- [104: Why does express-session need req.session.save in some flows?](#104-why-does-express-session-need-reqsessionsave-in-some-flows)
- [105: How does session regeneration relate to the cookie?](#105-how-does-session-regeneration-relate-to-the-cookie)
- [106: What changed in Passport 0.7 for custom code that calls req.logout synchronously?](#106-what-changed-in-passport-07-for-custom-code-that-calls-reqlogout-synchronously)
- [107: How would you migrate a 0.6 app to 0.7 safely?](#107-how-would-you-migrate-a-06-app-to-07-safely)
- [108: Why is a plain username lookup in verify unsafe with some databases?](#108-why-is-a-plain-username-lookup-in-verify-unsafe-with-some-databases)
- [109: How does password comparison avoid timing attacks?](#109-how-does-password-comparison-avoid-timing-attacks)
- [110: What hash settings should you pick for passwords?](#110-what-hash-settings-should-you-pick-for-passwords)
- [111: How do you handle a returnTo value safely?](#111-how-do-you-handle-a-returnto-value-safely)
- [112: What is a mix-up attack in OAuth, and how do you guard against it?](#112-what-is-a-mix-up-attack-in-oauth-and-how-do-you-guard-against-it)
- [113: Why do public clients need PKCE?](#113-why-do-public-clients-need-pkce)
- [114: How do OpenID Connect ID tokens differ from access tokens?](#114-how-do-openid-connect-id-tokens-differ-from-access-tokens)
- [115: What checks does passport-openidconnect rely on?](#115-what-checks-does-passport-openidconnect-rely-on)
- [116: How do you rotate signing keys for passport-jwt?](#116-how-do-you-rotate-signing-keys-for-passport-jwt)
- [117: How do you revoke a JWT before it expires?](#117-how-do-you-revoke-a-jwt-before-it-expires)
- [118: What is the trade-off between a JWT and a server session with Passport?](#118-what-is-the-trade-off-between-a-jwt-and-a-server-session-with-passport)
- [119: Where should you store a JWT in a browser?](#119-where-should-you-store-a-jwt-in-a-browser)
- [120: How do you design refresh tokens with Passport?](#120-how-do-you-design-refresh-tokens-with-passport)
- [121: Why keep the Passport layer thin in a microservice setup?](#121-why-keep-the-passport-layer-thin-in-a-microservice-setup)
- [122: How does Passport behave across many server instances?](#122-how-does-passport-behave-across-many-server-instances)
- [123: What happens if the session store goes down?](#123-what-happens-if-the-session-store-goes-down)
- [124: What is a session race condition, and how does it show up?](#124-what-is-a-session-race-condition-and-how-does-it-show-up)
- [125: How do you handle concurrent logins from one user?](#125-how-do-you-handle-concurrent-logins-from-one-user)
- [126: What does the __Host- cookie prefix do?](#126-what-does-the-__host--cookie-prefix-do)
- [127: Why does SameSite=None need Secure?](#127-why-does-samesitenone-need-secure)
- [128: How do you add multi-factor authentication to a Passport login?](#128-how-do-you-add-multi-factor-authentication-to-a-passport-login)
- [129: What is step-up authentication?](#129-what-is-step-up-authentication)
- [130: How do you avoid account takeover through email linking?](#130-how-do-you-avoid-account-takeover-through-email-linking)
- [131: How do you design a login that supports both local and Google accounts for the same person?](#131-how-do-you-design-a-login-that-supports-both-local-and-google-accounts-for-the-same-person)
- [132: What is a sensible way to handle a deserializeUser database failure?](#132-what-is-a-sensible-way-to-handle-a-deserializeuser-database-failure)
- [133: How do you prevent deserializeUser from loading too much data on every request?](#133-how-do-you-prevent-deserializeuser-from-loading-too-much-data-on-every-request)
- [134: How do you handle a user whose roles change while they are logged in?](#134-how-do-you-handle-a-user-whose-roles-change-while-they-are-logged-in)
- [135: How do you stop a strategy from throwing an unhandled error?](#135-how-do-you-stop-a-strategy-from-throwing-an-unhandled-error)
- [136: What does a custom strategy's error path look like?](#136-what-does-a-custom-strategys-error-path-look-like)
- [137: How would you design authentication for a multi-tenant app?](#137-how-would-you-design-authentication-for-a-multi-tenant-app)
- [138: How do you audit logins with Passport?](#138-how-do-you-audit-logins-with-passport)
- [139: What are the security risks of putting a long-lived token in a URL?](#139-what-are-the-security-risks-of-putting-a-long-lived-token-in-a-url)
- [140: How do you run a login flow for a single-page app with Passport?](#140-how-do-you-run-a-login-flow-for-a-single-page-app-with-passport)
- [141: How does Passport interact with HTTP caching for protected pages?](#141-how-does-passport-interact-with-http-caching-for-protected-pages)
- [142: What is the role of Passport in a zero-trust design?](#142-what-is-the-role-of-passport-in-a-zero-trust-design)
- [143: How do you test the logout flow for session fixation?](#143-how-do-you-test-the-logout-flow-for-session-fixation)
- [144: How do you choose between Passport and a hosted identity provider?](#144-how-do-you-choose-between-passport-and-a-hosted-identity-provider)
- [145: What maintenance risks come with Passport?](#145-what-maintenance-risks-come-with-passport)
- [146: How do you handle secret rotation for session secrets?](#146-how-do-you-handle-secret-rotation-for-session-secrets)
- [147: How do you design a login rate limit that works across instances?](#147-how-do-you-design-a-login-rate-limit-that-works-across-instances)
- [148: What should you do when a strategy callback receives an unexpected profile shape?](#148-what-should-you-do-when-a-strategy-callback-receives-an-unexpected-profile-shape)
- [149: How would you debug a user who keeps getting logged out?](#149-how-would-you-debug-a-user-who-keeps-getting-logged-out)
- [150: How do you explain Passport to a team that knows only Express?](#150-how-do-you-explain-passport-to-a-team-that-knows-only-express)

---

# Easy Questions (1-50)

## 1: What is Passport.js?

Passport.js is an authentication middleware for Node.js. It does not handle login pages or user tables for you. Instead, it gives you one way to plug in many login methods, such as a username and password, a JWT, or a third-party account like Google. Most people use it with Express.

## 2: What is a strategy in Passport?

A strategy is a small module that knows how to check one kind of credential. For example, passport-local checks a username and password, and passport-jwt checks a JSON Web Token. You register each strategy with `passport.use()`, and then Passport calls it when a route asks for that strategy by name.

## 3: How do you install Passport and a local strategy?

Install the core package and the strategy you need from npm.

```bash
npm install passport passport-local
```

## 4: What does passport.use() do?

It registers a strategy with Passport under a name. If you pass only a strategy object, Passport uses the default name the strategy gives itself. For passport-local, that name is `local`.

```js
const passport = require("passport");
const { Strategy: LocalStrategy } = require("passport-local");

passport.use(new LocalStrategy(verify));
```

## 5: What does passport.authenticate() return?

It returns an Express middleware function. You put it in a route, and it runs the named strategy against the incoming request. If the check passes, Passport sets `req.user` and calls the next handler. If it fails, Passport sends a failure response or follows a failure redirect.

```js
app.post("/login", passport.authenticate("local"), (req, res) => {
  res.json({ user: req.user });
});
```

## 6: What does the verify function do in passport-local?

The verify function receives the username and password from the request. It checks them against your database and then calls `done`. It is the place where you put your own business logic.

```js
const { Strategy: LocalStrategy } = require("passport-local");

const verify = async (username, password, done) => {
  try {
    const user = await findUserByName(username);
    if (!user || !(await checkPassword(user, password))) {
      return done(null, false, { message: "Wrong username or password." });
    }
    return done(null, user);
  } catch (err) {
    return done(err);
  }
};
```

`findUserByName` and `checkPassword` are placeholders for your own code.

## 7: What do the arguments of done mean?

The first argument is an error, or `null` when there is no error. The second argument is the user, or `false` when the login failed. The third argument is an optional info object, which Passport makes available as `info` in some callbacks. So `done(null, false, info)` means "no error, but the login did not work", and `done(null, user)` means success.

## 8: What is serializeUser?

`serializeUser` decides what part of the user object goes into the session. Most apps store only the user ID, so the session stays small. It is called once after a successful login.

```js
passport.serializeUser((user, done) => {
  done(null, user.id);
});
```

## 9: What is deserializeUser?

`deserializeUser` runs on each later request that has a session. It takes the value stored by `serializeUser`, usually an ID, and loads the full user from the database. The result is set on `req.user`.

```js
passport.deserializeUser(async (id, done) => {
  try {
    const user = await findUserById(id);
    done(null, user);
  } catch (err) {
    done(err);
  }
});
```

## 10: Why does session-based Passport need express-session?

Passport does not store sessions by itself. The `serializeUser` and `deserializeUser` functions need a session to store the user ID between requests. You add `express-session` to Express, and Passport then uses `req.session` through `passport.session()`.

## 11: What does passport.session() do?

It is middleware that reads the user ID from the session on each request and calls `deserializeUser` with it. Put it after `express-session` and before your routes. Without it, `req.user` is never set from a session.

```js
const session = require("express-session");

app.use(
  session({
    secret: process.env.SESSION_SECRET,
    resave: false,
    saveUninitialized: false,
  }),
);
app.use(passport.initialize());
app.use(passport.session());
```

## 12: What is req.user?

It is the user object for the current request. Passport sets it after a successful `authenticate` call, or after `deserializeUser` finds the user in a session. If nobody is logged in, `req.user` is `undefined`.

## 13: What does req.isAuthenticated() return?

It returns `true` when the request has an authenticated user, and `false` when it does not. It checks whether `req.user` is set. You often use it in a small middleware to guard routes.

```js
const ensureLoggedIn = (req, res, next) => {
  if (req.isAuthenticated()) {
    return next();
  }
  res.redirect("/login");
};
```

## 14: What does req.login() do?

It logs a user in for the current request and session. You call it yourself when you need to log in after something other than `passport.authenticate`, for example after a sign-up form. It calls `serializeUser` behind the scenes.

```js
app.post("/signup", async (req, res, next) => {
  const user = await createUser(req.body);
  req.login(user, (err) => {
    if (err) return next(err);
    res.redirect("/dashboard");
  });
});
```

## 15: How do you log out in Passport 0.7?

Call `req.logout()` with a callback. In Passport 0.7, `req.logout` is asynchronous and requires the callback. Calling it without one throws an error. The callback runs after the session has been cleared.

```js
app.post("/logout", (req, res, next) => {
  req.logout((err) => {
    if (err) return next(err);
    res.redirect("/");
  });
});
```

## 16: What is the difference between successRedirect and failureRedirect?

They are options for `passport.authenticate`. `successRedirect` is the page the user goes to after a successful login. `failureRedirect` is the page the user goes to when the login fails. They save you from writing your own redirect logic in the callback.

```js
app.post(
  "/login",
  passport.authenticate("local", {
    successRedirect: "/dashboard",
    failureRedirect: "/login",
  }),
);
```

## 17: What does the failureFlash option do?

When you set `failureFlash: true`, Passport stores the message from the info object in the flash storage. This needs a flash package such as `connect-flash` and a session. Your login page can then show the message to the user after the redirect.

## 18: What is passport-local used for?

passport-local is the strategy for login forms that send a username and a password. It reads the values from `req.body` by default. You write the verify function that checks them against your data.

## 19: What do usernameField and passwordField do?

They tell passport-local which form field names to read. The defaults are `username` and `password`. If your form uses `email` and `pass`, set those names in the strategy options.

```js
const strategy = new LocalStrategy(
  { usernameField: "email", passwordField: "pass" },
  verify,
);
```

## 20: What is passport-jwt?

passport-jwt is a strategy that checks a JSON Web Token on each request. It is common in APIs that do not use sessions. The strategy reads the token from a request header or another place you choose, checks its signature, and passes the token payload to your verify function.

## 21: What is ExtractJwt?

`ExtractJwt` is a helper from passport-jwt. It has functions that tell the strategy where to find the token. The most common one is `ExtractJwt.fromAuthHeaderAsBearerToken()`, which reads the `Authorization: Bearer <token>` header.

## 22: How do you set up a JWT strategy?

Pass the extractor and the secret key in the options, and write a verify function that gets the payload.

```js
const { Strategy: JwtStrategy, ExtractJwt } = require("passport-jwt");

passport.use(
  new JwtStrategy(
    {
      jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),
      secretOrKey: process.env.JWT_SECRET,
    },
    async (payload, done) => {
      try {
        const user = await findUserById(payload.sub);
        return done(null, user || false);
      } catch (err) {
        return done(err, false);
      }
    },
  ),
);
```

## 23: How do you turn off sessions for one route?

Pass `session: false` in the options of `passport.authenticate`. This is common for token-based API routes, because Passport then does not call `req.login` or store anything in the session.

```js
app.get(
  "/api/profile",
  passport.authenticate("jwt", { session: false }),
  (req, res) => {
    res.json(req.user);
  },
);
```

## 24: What is req.authInfo?

It holds the extra information that a strategy passes as the third argument of `done` in its verify step. For example, a JWT strategy can put the token claims or a scope list there. Passport sets it on the request after a successful authentication.

## 25: What does passport.initialize() do?

It sets up Passport on the request, so `req.login`, `req.logout`, and the other helpers are available. You add it once to your app with `app.use`. Without it, Passport methods are missing on `req`.

## 26: What is OAuth 2.0 in simple terms?

OAuth 2.0 is a standard that lets a user give your app limited access to their account on another service, such as Google, without giving that service's password to your app. Your app sends the user to the provider, the provider asks the user to allow access, and then the provider sends the user back with a code that your app exchanges for tokens.

## 27: Which strategy would you use for Google login?

Use passport-google-oauth20. It is an OAuth 2.0 strategy for Google. You pass a client ID, a client secret, and a callback URL, and then you write a verify function that receives the Google profile.

```js
const { Strategy: GoogleStrategy } = require("passport-google-oauth20");

passport.use(
  new GoogleStrategy(
    {
      clientID: process.env.GOOGLE_CLIENT_ID,
      clientSecret: process.env.GOOGLE_CLIENT_SECRET,
      callbackURL: "/auth/google/callback",
    },
    async (accessToken, refreshToken, profile, done) => {
      try {
        const user = await findOrCreateUser(profile);
        return done(null, user);
      } catch (err) {
        return done(err);
      }
    },
  ),
);
```

## 28: What is callbackURL in an OAuth strategy?

It is the address on your site that the provider sends the user back to after they allow access. It must match a redirect URI you registered with the provider. If the two do not match, the provider rejects the login.

## 29: What does the scope option do for Google login?

The scope option lists the data your app asks for, such as the profile and the email address. You pass it to `passport.authenticate`, not to the strategy.

```js
app.get(
  "/auth/google",
  passport.authenticate("google", { scope: ["profile", "email"] }),
);
```

## 30: What is OpenID Connect?

OpenID Connect is a login layer built on top of OAuth 2.0. It adds an ID token, which says who the user is, so an app can log a user in and not only get access to an API. Passport has strategies for it, such as passport-openidconnect.

## 31: How do you protect a route with Passport?

You can use `passport.authenticate` for a single route, or write a small middleware that checks `req.isAuthenticated()`. The second way lets you reuse the same guard on many routes.

```js
app.get("/account", ensureLoggedIn, (req, res) => {
  res.send(`Hello ${req.user.name}`);
});
```

## 32: What is a custom callback in passport.authenticate?

It is a function you pass as the last argument. It receives `err`, `user`, and `info`, and you decide what to send back. Use it when you need your own response format, for example a JSON error for an API.

```js
app.post("/login", (req, res, next) => {
  passport.authenticate("local", (err, user, info) => {
    if (err) return next(err);
    if (!user) return res.status(401).json({ message: info.message });
    req.login(user, (loginErr) => {
      if (loginErr) return next(loginErr);
      return res.json({ ok: true });
    });
  })(req, res, next);
});
```

## 33: What should you store for a local password login?

Store a hash of the password, never the plain text. A library such as `bcrypt` or `argon2` hashes the password when the user signs up and compares it when they log in. The verify function in passport-local calls the compare function. If someone reads the database, the hashes should not reveal the passwords.

## 34: Why does the order of middleware matter?

Passport needs `express-session` to run first, then `passport.initialize()`, then `passport.session()`. Routes come after these. If `passport.session()` runs before the session middleware, there is no session to read, so `req.user` stays empty.

## 35: What happens when the login fails and there is no failure option?

Passport sends a `401 Unauthorized` response with no body. That is a fine default for an API. For a website, add `failureRedirect` or a custom callback so the user sees a useful page.

## 36: What is the difference between authentication and authorization?

Authentication checks who the user is. Authorization checks what that user is allowed to do. Passport handles authentication. Your code decides authorization, for example whether an admin can delete a post.

## 37: What is a session in a web app?

A session is data the server keeps about one visitor across many requests. The server gives the browser a cookie with a session ID, and it stores the data under that ID. Passport keeps the user ID in the session, so the server knows who is logged in.

## 38: How does a session cookie work with Passport?

After login, express-session sends the browser a cookie that holds the session ID. On each request, the server looks up that ID in its store. The stored data includes the value from `serializeUser`, which Passport uses to load the user.

## 39: Where does Passport keep the user ID in the session?

It stores the value from `serializeUser` under `req.session.passport.user`. You can see it in the session object while debugging, but you should not change it by hand.

## 40: What is the difference between req.login and passport.authenticate?

`passport.authenticate` checks credentials with a strategy first. `req.login` trusts that you already checked the user, and only starts a logged-in session for them. Use `req.login` after sign-up or after a token exchange you have checked yourself.

## 41: What is passport-github2?

It is a Passport strategy for GitHub OAuth 2.0. Its setup is the same as the Google strategy. You give it a client ID, a client secret, and a callback URL, and you read the GitHub profile in your verify function.

## 42: What is a client ID and client secret?

They identify your app to an OAuth provider. The client ID is public and appears in login URLs. The client secret is private and must stay on the server. Store it in an environment variable, not in your source code.

## 43: How do you read a user's email from a Google profile?

The profile object from passport-google-oauth20 has an `emails` array. The first entry usually holds the main email address. Check that the array exists before you read it, because some accounts may not have one.

```js
const email =
  profile.emails && profile.emails[0] ? profile.emails[0].value : null;
```

## 44: What does passport.authenticate with a strategy name do if the strategy is not registered?

Passport passes an error to Express, with a message that says it cannot find the strategy. This usually means you forgot to call `passport.use` for that name, or the name does not match. Check that the names are the same.

## 45: Can you use more than one strategy on one app?

Yes. You can register many strategies with different names, such as `local`, `jwt` and `google`. Each route picks the strategy it needs. Sessions and tokens can live side by side in the same app.

## 46: What is the default failure response for passport-jwt?

If the token is missing or invalid, Passport responds with a `401 Unauthorized` status. It does not call your route. This is why you put the strategy in the route options and not inside the route handler.

## 47: How do you get the logged-in user in a route?

Read `req.user`. Passport sets it after a successful authentication or after the session has been loaded. Use `req.isAuthenticated()` first if you need to know whether it is set.

## 48: What does done(null, false) do in a verify function?

It tells Passport that the credentials are not valid, without an error. Passport then treats the request as failed, and it does not set `req.user`. It is the normal way to reject a wrong password or an unknown token.

## 49: What does done(err) do in a verify function?

It tells Passport that something went wrong on the server side, such as a database error. Passport passes the error to Express, and Express then uses its error handling. It is not the same as a wrong password.

## 50: How do you protect an API route that should not use cookies?

Use a token-based strategy such as passport-jwt, and set `session: false` on that route. The client sends the token in each request, so the server does not need to store a session.

```js
app.get(
  "/api/orders",
  passport.authenticate("jwt", { session: false }),
  (req, res) => {
    res.json({ userId: req.user.id });
  },
);
```

# Moderate Questions (51-100)

## 51: How do you store login error messages in the session?

Set `failureMessage: true` in the options of `passport.authenticate`. Passport then pushes the message from the info object into `req.session.messages`. Your login page can read that array after the redirect and show the text. For a flash-style message, use `failureFlash` with `connect-flash` instead.

```js
app.post(
  "/login",
  passport.authenticate("local", {
    failureRedirect: "/login",
    failureMessage: true,
  }),
);
```

## 52: What does failWithError do?

When you set `failWithError: true`, a failed login calls `next` with an error instead of sending a response. Your error handler then decides what the client gets. This is useful when one error handler covers the whole app.

## 53: What is successReturnToOrRedirect?

It is an option that sends the user back to the page they wanted before the login. Passport reads `req.session.returnTo`, and if that is not set, it uses the fallback you give. Your code must save `returnTo` on the session before the login starts.

```js
app.post(
  "/login",
  passport.authenticate("local", {
    successReturnToOrRedirect: "/",
    failureRedirect: "/login",
  }),
);
```

## 54: What does the assignProperty option do?

It changes the name of the request property that holds the user. By default, the user goes to `req.user`. If you set `assignProperty: 'account'`, the user goes to `req.account` instead. It helps when you want two strategies to store users in different places.

## 55: Can you pass more than one strategy name to passport.authenticate?

Yes. You can pass an array of names, and Passport tries them in order until one succeeds. This lets one route accept a session login or a token.

```js
app.get(
  "/api/me",
  passport.authenticate(["jwt", "local"], { session: false }),
  (req, res) => {
    res.json(req.user);
  },
);
```

## 56: What changed about session handling at login in Passport 0.6 and 0.7?

Starting with Passport 0.6, `req.login` regenerates the session before it stores the user. In 0.7 this is the default for `req.login` and `req.logout`. The session ID changes, which stops an attacker from using an ID they set before the user logged in.

## 57: What is session fixation?

Session fixation is an attack where the attacker sets a known session ID in the victim's browser, then waits for the victim to log in with that ID. If the app keeps the same ID after login, the attacker is now logged in too. Regenerating the session ID at login stops this.

## 58: What does keepSessionInfo do?

Regeneration clears the data in the old session. With `keepSessionInfo: true` in the options of `req.login`, Passport keeps the old session data, such as a shopping cart, and copies it to the new session. Use it only when the data before login is safe to keep.

```js
req.login(user, { keepSessionInfo: true }, (err) => {
  if (err) return next(err);
  res.redirect("/");
});
```

## 59: Why does req.logout need a callback in 0.7?

Logging out now involves a session regeneration, which is asynchronous. The callback tells you when the session is ready. Without it, the redirect or response might run before the old session is cleared. Passport 0.7 throws an error if you skip the callback.

## 60: What does express-session's resave option do?

When `resave` is `true`, express-session saves the session on every request, even when nothing changed. When it is `false`, it saves only when the session changed. Most apps use `false`, because it avoids extra writes to the session store. Some stores need `true`, so check the store docs.

## 61: What does saveUninitialized do?

When `saveUninitialized` is `true`, express-session creates and stores a new session for every visitor, even when nothing was written to it. Use `false` for login sessions. This avoids creating empty sessions for bots and for pages that do not need one, and it helps with consent rules for cookies.

## 62: How do you set safe cookie options for a login session?

Set `httpOnly`, `secure`, `sameSite`, and a `maxAge` on the `cookie` object. `httpOnly` stops JavaScript from reading the cookie. `secure` sends it only over HTTPS. `sameSite` limits when the browser sends it from other sites.

```js
app.use(
  session({
    secret: process.env.SESSION_SECRET,
    resave: false,
    saveUninitialized: false,
    cookie: {
      httpOnly: true,
      secure: true,
      sameSite: "lax",
      maxAge: 1000 * 60 * 60 * 24,
    },
  }),
);
```

## 63: Why do secure cookies fail behind a load balancer?

With `secure: true`, express-session only sets the cookie when Express knows the request is HTTPS. A proxy often terminates TLS and talks to Express over plain HTTP, so Express does not see HTTPS. Call `app.set('trust proxy', 1)` so Express reads the forwarded protocol header from your proxy.

## 64: Why should you not use the default MemoryStore in production?

The default store keeps sessions in the process memory. It leaks memory over time, it loses all sessions on restart, and it does not work when you run more than one server instance. Use a shared store such as Redis, PostgreSQL, or another store that express-session supports.

## 65: How do you store sessions in Redis?

Use a session store package for Redis, such as `connect-redis`, and pass it to express-session as the `store` option. The store reads and writes the session data for you. Keep the Redis connection in one module so the rest of the app can share it.

## 66: How do you add a remember me option?

Set a longer `maxAge` on the session cookie when the user checks the box. Passport does not handle this itself, so you change `req.session.cookie.maxAge` before calling `req.login`, or you set it in the login route.

```js
app.post("/login", (req, res, next) => {
  if (req.body.remember) {
    req.session.cookie.maxAge = 1000 * 60 * 60 * 24 * 30;
  }
  passport.authenticate("local", {
    successRedirect: "/",
    failureRedirect: "/login",
  })(req, res, next);
});
```

## 67: How do you check roles after Passport has loaded the user?

Write a middleware that reads `req.user` and checks its roles. Put it after the authentication middleware. Passport only tells you who the user is, so the role check is your code.

```js
const requireRole = (role) => (req, res, next) => {
  if (!req.isAuthenticated()) return res.status(401).end();
  if (!req.user.roles.includes(role)) return res.status(403).end();
  next();
};

app.delete("/posts/:id", requireRole("admin"), deletePost);
```

## 68: What does the 401 and 403 difference mean here?

401 means the user is not logged in or the credentials failed. 403 means the user is logged in, but the account is not allowed to do the action. The middleware above follows that rule.

## 69: How do you handle a disabled account in a verify function?

Check the account status after you find the user, and return `done(null, false, { message })` when it is disabled. Passport then treats it as a failed login, and the message goes to the failure handler.

```js
if (user.disabled) {
  return done(null, false, { message: "This account is disabled." });
}
```

## 70: Should login errors say whether the email or the password was wrong?

No. Use one message, such as "Wrong email or password." If the message tells the user which part was wrong, an attacker can find out which emails have accounts. This is called user enumeration.

## 71: How do you link a Google account to an existing local account?

In the Google verify function, look up the user by the verified email from the profile. If a user with that email exists, add the Google account ID to that user. Only do this when the provider confirms the email, because otherwise someone could claim an email that is not theirs.

## 72: What is the state parameter in OAuth?

It is a random value that your app sends to the provider and checks when the user comes back. It stops a request forgery attack where another site starts the login for the victim. Strategies based on passport-oauth2 can store the value in the session. Check each strategy's docs for the option that turns this on.

## 73: What does passReqToCallback do?

It makes Passport pass the request object as the first argument of the verify function. You need it when the verify function must read something from the request, such as a tenant name in a header or a query string value.

```js
const strategy = new LocalStrategy(
  { passReqToCallback: true },
  (req, username, password, done) => {
    // req.query, req.headers and req.body are all available here
    done(null, false);
  },
);
```

## 74: How does passport-jwt read the token from a cookie?

Use a custom extractor function. The function receives the request and returns the token string, or `null` when it finds none. You can read `req.cookies` if you use the cookie-parser package.

```js
const fromCookie = (req) => (req && req.cookies ? req.cookies.token : null);

const options = {
  jwtFromRequest: fromCookie,
  secretOrKey: process.env.JWT_SECRET,
};
```

## 75: What does ignoreExpiration do in passport-jwt?

It is an option that turns off the expiry check. The default is `false`, so expired tokens fail. Keep it `false` in normal apps. Setting it to `true` is only useful in very specific cases, such as reading claims from an old token during a migration.

## 76: How do you limit a JWT to one audience and issuer?

Set the `audience` and `issuer` options in the JWT strategy. Passport then rejects tokens that do not match. This stops a token issued for one service from working on another.

```js
const options = {
  jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),
  secretOrKey: process.env.JWT_SECRET,
  issuer: "auth.example.com",
  audience: "api.example.com",
};
```

## 77: What is secretOrKeyProvider?

It is an option in passport-jwt that gives the key for each request, instead of one fixed secret. You use it when tokens come from more than one issuer or when keys rotate. The function gets the request and the token, and it calls a callback with the key.

## 78: How do you pin the signing algorithm for JWT?

Pass the `algorithms` option with the names you accept, such as `['HS256']`. This stops a token from using an algorithm you did not plan for. Always set it, so the server does not depend on the token header.

## 79: What does req.isAuthenticated return for a route with session false?

It returns `true` when the strategy accepted the request, because Passport still sets `req.user` for that request. It does not create a session. The flag only lasts for the current request.

## 80: How do you write a custom strategy?

Create a class that inherits from `passport-strategy` and overrides `authenticate`. Inside it, call `this.success(user, info)`, `this.fail(info)`, or `this.error(err)`. Then register the instance with `passport.use`. The example below checks a fixed API key header.

```js
const { Strategy: BaseStrategy } = require("passport-strategy");

class ApiKeyStrategy extends BaseStrategy {
  constructor(verify) {
    super();
    this.name = "apikey";
    this.verify = verify;
  }

  authenticate(req) {
    const key = req.headers["x-api-key"];
    if (!key) return this.fail(401);
    this.verify(key, (err, user) => {
      if (err) return this.error(err);
      if (!user) return this.fail(401);
      this.success(user);
    });
  }
}

passport.use(new ApiKeyStrategy((key, done) => done(null, findByKey(key))));
```

`findByKey` is a placeholder for your own lookup.

## 81: What does this.pass() do in a custom strategy?

It tells Passport that this strategy does not apply to the request, and it should move on. This is useful when you pass an array of strategies and one of them is not relevant. It is different from `this.fail`, which means the strategy ran and rejected the request.

## 82: How do you test a route that needs a login?

Use supertest with an agent. The agent keeps cookies between requests, so you can log in once and then call protected routes.

```js
const request = require("supertest");

const agent = request.agent(app);
await agent.post("/login").send({ username: "ana", password: "secret" });
const res = await agent.get("/account");
```

## 83: How do you unit test a verify function?

Call the function directly with a fake `done` callback. You do not need Express for this. Use a stub for the database call, then check what `done` received.

```js
const verify = require("./verify");

test("rejects a wrong password", (done) => {
  verify("ana", "wrong", (err, user, info) => {
    expect(user).toBe(false);
    expect(info.message).toBeDefined();
    done();
  });
});
```

## 84: How do you limit login attempts?

Use a rate limiter middleware such as `express-rate-limit` on the login route. Passport does not count failed attempts. The limiter stops a script from trying many passwords in a short time.

## 85: What is the default name of the session cookie in express-session?

It is `connect.sid`. You can change it with the `name` option. Changing the name does not make a session more secure, but some teams use it to avoid revealing the framework.

## 86: What is the difference between logging out and destroying the session?

`req.logout` removes the user from the session, and in 0.7 it also regenerates the session. `req.session.destroy` deletes the whole session in the store. Use `logout` for normal sign-out. Use `destroy` when you also want to remove the other data in the session.

## 87: Why use POST for the logout route?

A GET request can be triggered by a link or an image on another site, so an attacker could log out a user. A POST request is safer, and you can add a CSRF token to it when your forms need one.

## 88: What is a CSRF attack and does Passport stop it?

Cross-site request forgery makes a logged-in browser send a request to your site without the user's intent. Passport does not protect against it. Use `SameSite` cookies and a CSRF token for forms, for example with the `csrf-csrf` package or a similar library.

## 89: How do you get user data into an API response safely?

Pick the fields you want in the deserialize or verify step. Never send the password hash. A common approach is a function that returns only the public fields, which you call before sending `req.user` back.

## 90: How do you combine Passport with Express Router?

Create the router, add the Passport middleware to the app before mounting it, and then use `passport.authenticate` on each route in the router. The strategies are global to the `passport` object, so you do not need to register them again in each router.

## 91: How do you keep a user logged in across two subdomains?

Set the session cookie `domain` option to the parent domain, such as `.example.com`. The browser then sends the cookie to both subdomains. Both apps must use the same session secret and store.

## 92: Why must both apps share the same session store and secret?

The cookie holds only the session ID, and the store holds the data. If the second app does not use the same store, it cannot find the session. The secret signs the cookie, so a different secret makes every session look invalid.

## 93: What does passport.authenticate do if the verify function never calls done?

The request hangs until the server or the client times out. Every path in a verify function must call `done` exactly once. Check the error path and the not-found path, not only the success path.

## 94: How do you handle the OAuth callback when the user clicks cancel?

The provider sends the user back with an error in the query string, such as `error=access_denied`. Passport then fails the login. Use `failureRedirect` on the callback route, so the user lands on the login page with no error page.

```js
app.get(
  "/auth/google/callback",
  passport.authenticate("google", { failureRedirect: "/login" }),
  (req, res) => res.redirect("/"),
);
```

## 95: What is the difference between passport.authenticate and passport.authorize?

`passport.authenticate` logs the user in and sets `req.user`. `passport.authorize` connects an extra account, such as a second social login, to the current user, and it stores the result in `req.account`. Use `authorize` for account linking flows.

## 96: Should you store the access token from an OAuth provider?

Store it only when you need to call that provider later, and store it encrypted or in a secret store. Most login flows only need the profile. Keeping tokens you do not use adds risk if the database leaks.

## 97: How do you handle a Google login for a user who has no email?

Check the profile for an email before you create the account. If there is none, send the user to a page that asks for an email, or refuse the login with a clear message. Do not save an empty email as the account key.

## 98: How can you show a login page only to logged-out users?

Write a middleware that checks `req.isAuthenticated()` and redirects logged-in users to the home page. Put it on the login and sign-up routes.

## 99: How do you log out a user from every device?

Passport works on one session at a time. To end every session, store a session version or token version on the user, and check it on each request. When you want to log out everywhere, change the version. Another way is to query the session store and delete the sessions for that user.

## 100: What does the user object look like after deserializeUser if the user was deleted?

If `deserializeUser` returns `done(null, false)`, Passport treats the user as logged out. `req.user` stays empty, and the request continues as a guest. Returning an error would fail the whole request instead.

# Advanced Questions (101-150)

## 101: What happens inside passport.authenticate when a request arrives?

The middleware looks up the strategy by name and calls its `authenticate` method with the request. The strategy then calls `this.success`, `this.fail`, `this.redirect`, `this.pass`, or `this.error`. Passport's own code turns each of those calls into the right response, such as setting `req.user`, sending a 401, or calling `next(err)`. The strategy never writes to the response directly in the normal case.

## 102: What does req.login do step by step in Passport 0.7?

It calls `serializeUser` with the user to get the stored value. Then it regenerates the express-session object, unless `keepSessionInfo` is set, so the session ID changes. It puts the stored value into the new session, sets `req.user`, and calls your callback. The exact order of these steps is in Passport's source, so check it there if you need the detail.

## 103: Why should the redirect after login go inside the callback?

The callback runs after Passport has finished its session work. If you redirect before that, the browser can send the next request before the new session is ready, and that request may look like a logged-out visit. Putting the redirect inside the callback avoids this, as in the normal examples.

## 104: Why does express-session need req.session.save in some flows?

express-session saves at the end of the response, by default. If you write data to the session and then start a long async task, the store may not yet have the change when another request comes in. Calling `req.session.save(cb)` writes the change right away. Use it sparingly, because it adds a store round trip.

## 105: How does session regeneration relate to the cookie?

Regeneration creates a new session ID and sends it in the `Set-Cookie` header of the response. The old ID stops working because the store no longer holds that session. If a response fails after regeneration, the browser might keep the old cookie, so the error path needs care.

## 106: What changed in Passport 0.7 for custom code that calls req.logout synchronously?

Older code called `req.logout()` and then sent a response on the next line. In 0.7 that call throws, because the callback is required. Move the response into the callback. The change also means any cleanup you do after logout must wait for the callback.

## 107: How would you migrate a 0.6 app to 0.7 safely?

Search for every `req.logout()` call and move the code that follows it into the callback. Then test the login and logout flows, including sessions created before the upgrade. Check that your session store and cookie settings still work, and test with a real browser that the session ID changes after login.

## 108: Why is a plain username lookup in verify unsafe with some databases?

If the request body is parsed as JSON, a client can send an object such as `{ "$ne": null }` as the username. Some database drivers then match any user. Check that `username` and `password` are strings before the query, and use the query builder's escaping or a schema validator.

```js
const verify = async (username, password, done) => {
  if (typeof username !== "string" || typeof password !== "string") {
    return done(null, false);
  }
  // continue with the lookup
};
```

## 109: How does password comparison avoid timing attacks?

A good password hash library compares the stored hash with a constant-time method. You should not compare a hash with `===`. Also, when the user is not found, still run a hash compare against a dummy hash. Otherwise the response is faster for unknown emails, and an attacker can find which accounts exist.

## 110: What hash settings should you pick for passwords?

Pick a slow, memory-hard function such as argon2id, or bcrypt with a high cost. The right cost depends on your server, so measure the time for one hash and aim for a value that your login route can tolerate. Rehash old passwords when a user logs in, so the stored hashes move to the new settings over time.

## 111: How do you handle a returnTo value safely?

A value from the query string can send users to another site, which is an open redirect. Accept only paths that start with a single `/` and do not start with `//`. Reject anything else and send the user to the home page.

```js
const safeReturnTo = (value) => {
  if (
    typeof value === "string" &&
    value.startsWith("/") &&
    !value.startsWith("//")
  ) {
    return value;
  }
  return "/";
};
```

## 112: What is a mix-up attack in OAuth, and how do you guard against it?

In a mix-up attack, an attacker tricks a client into sending the code from one provider to another provider. The defense is to check the `iss` value that the provider sends with the response, when the provider supports it, and to use a separate redirect URI for each provider. Check the strategy docs and the provider's OAuth security notes for the exact setup.

## 113: Why do public clients need PKCE?

A single-page app or a mobile app cannot keep a client secret safe. PKCE adds a code verifier that only the client knows, so a stolen authorization code cannot be exchanged by someone else. Check whether your OAuth strategy supports PKCE and turn it on. If it does not, pick a library that does, because a public client should not skip it.

## 114: How do OpenID Connect ID tokens differ from access tokens?

An ID token says who authenticated and when, and it is meant for your app. An access token is meant for the API that the provider protects. Your app should validate the ID token's issuer, audience, expiry, and nonce. Do not send an ID token to another API as if it were an access token.

## 115: What checks does passport-openidconnect rely on?

The library checks the ID token against the provider's keys and the claims you expect. You still have to set the issuer, client ID, and callback URL correctly, and to check the nonce if your flow uses one. Read the library docs for the exact validation it performs, and keep it updated, because token checks change over time.

## 116: How do you rotate signing keys for passport-jwt?

Use `secretOrKeyProvider` to load the key by the token's `kid` header. Publish the new key alongside the old one, and then stop issuing tokens with the old key. Remove the old key only after all tokens signed with it have expired. For keys served by a JWKS endpoint, a helper such as `jwks-rsa` can fetch and cache them.

## 117: How do you revoke a JWT before it expires?

A JWT is valid until its expiry, so you need extra state to revoke one. Put a `jti` claim in each token and store revoked IDs with an expiry time, then check that list in the verify function. Another way is to keep a token version on the user and compare it on each request. Either way, the check adds a database call to each request.

## 118: What is the trade-off between a JWT and a server session with Passport?

A session is easy to revoke, because you delete it from the store. A JWT needs no store lookup, so it scales well across many services, but revocation needs extra state. Sessions suit one web app with a server, while JWTs suit APIs that many clients and services call. Many systems use sessions for browsers and tokens for APIs.

## 119: Where should you store a JWT in a browser?

An `httpOnly` cookie is safer against script theft than `localStorage`, because page scripts cannot read it. The cookie needs CSRF protection, though, because the browser sends it automatically. A token in `localStorage` is open to any script that runs on the page, so one XSS bug can leak it.

## 120: How do you design refresh tokens with Passport?

Give the client a short-lived access token for the API, and a longer refresh token that only works at a refresh endpoint. Rotate the refresh token on each use, and store only a hash of it on the server. If an old refresh token is used again, revoke the whole family, because someone may have stolen it.

## 121: Why keep the Passport layer thin in a microservice setup?

Each service should check the token it receives, not trust a header from the caller. A gateway can validate the token once, but internal services still need a rule for who may call them. Passport strategies are per process, so each service registers the strategy it needs, and the shared rules live in one library.

## 122: How does Passport behave across many server instances?

Passport itself stores nothing. Each instance runs the same strategies and reads the same session from a shared store. If the store is shared, any instance can serve the request, and you do not need sticky routing. Local state, such as a flash message kept in memory, breaks this.

## 123: What happens if the session store goes down?

express-session cannot read the session, so `req.user` stays empty and users look logged out. Writes can fail too, which can make login fail. Decide whether your app should fail closed with a 503, or continue as a guest. Add monitoring on the store, and set timeouts so requests do not hang.

## 124: What is a session race condition, and how does it show up?

Two requests from the same browser can run at the same time. If both change the session, the last save can overwrite the other one's changes. For example, a cart update and a login can clash. Keep session writes small, avoid parallel writes in one flow, and use `req.session.save` when order matters.

## 125: How do you handle concurrent logins from one user?

Passport lets each browser have its own session, so you may have many active sessions. If your rules allow only one, store the session ID or a version on the user. Then, at login, end the other sessions through the store, or check the version on each request.

## 126: What does the __Host- cookie prefix do?

It is a cookie name prefix that tells the browser to accept the cookie only if it has `Secure`, has `Path=/`, and has no `Domain` attribute. It makes it harder for a subdomain or a plain HTTP page to set or overwrite the session cookie. You can use it for the express-session `name` option with the matching cookie flags.

## 127: Why does SameSite=None need Secure?

Browsers reject `SameSite=None` cookies unless they also have `Secure`. This matters for login inside an iframe or a cross-site widget. Those cases need `SameSite=None; Secure`, but they also raise CSRF risk, so add a CSRF token on the routes that change data.

## 128: How do you add multi-factor authentication to a Passport login?

Run the password strategy first, then store a "pending MFA" flag on the session without setting `req.user` as fully logged in. Ask for the one-time code, check it, and then call `req.login` for the full session. Keep the pending state separate, so a user cannot skip the second step by calling a protected route.

## 129: What is step-up authentication?

It asks the user to log in again, or to pass a stronger check, before a sensitive action such as changing an email address. Store the time of the last strong check on the session, and check that time in a middleware. Passport does not do this by itself, so the check is your code.

## 130: How do you avoid account takeover through email linking?

Only link accounts when the provider confirms the email, and when your own system has verified that email. A user who signs up with an unverified email could claim someone else's account. Use a verification step for new local accounts, and never let an email on a social profile override one on your own account by default.

## 131: How do you design a login that supports both local and Google accounts for the same person?

Use one user table with a row per person, and a separate table for linked identities with the provider name and the provider's user ID. Look up the identity first, then the email if the email is verified. Avoid using the email as the only key, since providers can change it.

## 132: What is a sensible way to handle a deserializeUser database failure?

Pass the error to `done(err)`, so the request fails with a 500 and you see it in logs. Passing `false` would silently log the user out during an outage, which can surprise people. Choose on purpose, and write the choice down in the code.

## 133: How do you prevent deserializeUser from loading too much data on every request?

Load only the fields that the app needs on most requests, such as the ID, name, and roles. Load extra fields inside the routes that need them. Cache the result for a short time if the same user makes many requests, and invalidate that cache when the user changes roles.

## 134: How do you handle a user whose roles change while they are logged in?

The session keeps the old `req.user` until it is loaded again. Because `deserializeUser` runs on each request, the new roles apply on the next request in most setups. If the data is cached, invalidate the cache when roles change, or store a version and reload when it changes.

## 135: How do you stop a strategy from throwing an unhandled error?

Wrap async code in `try` and `catch` inside the verify function, and call `done(err)` in the catch block. If an error is thrown and not passed to `done`, the request may hang or crash the process, depending on the setup. Add a central error handler in Express as well.

## 136: What does a custom strategy's error path look like?

It calls `this.error(err)`, which Passport passes to `next`. Use it for server failures, such as a database that cannot be reached. Use `this.fail` for bad credentials. Mixing the two sends the wrong status to clients and hides real errors in logs.

## 137: How would you design authentication for a multi-tenant app?

Put the tenant in the login flow, for example in the subdomain or the path, and store it in the session. Check that the user belongs to that tenant in the verify function or in a middleware. Passport does not know about tenants, so the check must always run, or one tenant's user could log in to another.

## 138: How do you audit logins with Passport?

Log the success and failure events in the verify function and in the callback routes. Include the user ID, the strategy name, the IP address, and a request ID, but never the password or the token. Make the log write asynchronous or fast, so the login path does not slow down.

## 139: What are the security risks of putting a long-lived token in a URL?

The token can end up in server logs, browser history, and the Referer header. Avoid passing tokens in query strings. Use an authorization header or a cookie instead. If an OAuth flow needs a token in the URL, exchange it on the server and redirect without it.

## 140: How do you run a login flow for a single-page app with Passport?

Let the API handle the login and set a session cookie or return a token. Use `session: false` with JWTs, or use sessions with a CSRF token. The app should call an endpoint that returns the user and check it on load. Avoid redirects in the middle of a JavaScript app, unless the provider needs them for OAuth.

## 141: How does Passport interact with HTTP caching for protected pages?

A protected page must not be cached by shared caches. Set `Cache-Control: private, no-store` on responses that show user data. If a cache stores a page for a logged-in user and serves it to someone else, that leaks data, even though Passport did its job.

## 142: What is the role of Passport in a zero-trust design?

Passport checks identity at the edge, but a zero-trust design checks identity and device and context on each request. Passport can supply the identity, and your policy code makes the decision. Treat Passport as one input, not the whole policy.

## 143: How do you test the logout flow for session fixation?

Log in as a guest, save the session cookie, then log in as a user. Check that the session ID changed. Then log out and check that the old cookie does not work. Automate this in your test suite, so a dependency update does not quietly remove the protection.

## 144: How do you choose between Passport and a hosted identity provider?

Passport is a library, so you run the login code, the session store, and the token rules yourself. A hosted provider runs those parts for you, with features such as MFA, account recovery, and audit logs. Pick Passport when you need full control and have the team to run it, and a hosted provider when security features and support matter more.

## 145: What maintenance risks come with Passport?

Passport has many community strategies, and some have not had releases in a long time. Check the last release, the open security issues, and the number of maintainers before you pick one. Pin versions, watch advisories, and be ready to replace a strategy with a maintained one.

## 146: How do you handle secret rotation for session secrets?

express-session accepts an array of secrets for the signing key. The first one signs new cookies, and the others still verify old ones. Add the new secret first, deploy, and remove the old one after the sessions signed with it have expired.

```js
app.use(
  session({
    secret: [process.env.SESSION_SECRET_NEW, process.env.SESSION_SECRET_OLD],
    resave: false,
    saveUninitialized: false,
  }),
);
```

## 147: How do you design a login rate limit that works across instances?

A rate limiter that keeps counts in memory only sees one instance. Use a shared store, such as Redis, for the counts. Limit by account and by IP address, since an attacker can use either to guess passwords. Return the same response for both limited and normal failures.

## 148: What should you do when a strategy callback receives an unexpected profile shape?

Do not assume that every field exists. Check each field before you use it, and set a default or reject the login if a required field is missing. Providers change their profile formats, so a strict check prevents crashes and bad data in your database.

## 149: How would you debug a user who keeps getting logged out?

Check whether the cookie is sent on each request, and whether the session store has the session. Look at the cookie flags, such as `secure` behind a proxy, `sameSite`, and the domain. Check whether `deserializeUser` returns `false`, and whether a store error is hidden. Log the session ID and the store result for one request, not for all users.

## 150: How do you explain Passport to a team that knows only Express?

Passport is a set of middleware plus strategies. A strategy checks one kind of credential and reports the result. Passport stores the user ID in the session, and loads the user on each request. The team should know three things: the strategies they use, where the session comes from, and which routes need a guard.
