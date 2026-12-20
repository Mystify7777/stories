# Chapter 4: A Token With a Fifteen-Minute Life

StockSphere's session is a single signed token. There is no server-side session, no refresh token, and no revocation list, so every property of the session is a property of the token and of what the browser does with it. This chapter follows that token from signing to the moment it stops working.

## Issuing and checking

`JwtService` signs tokens with HMAC using a secret from configuration. Registration and login add two claims, `userId` and `role`, to the standard subject (the user's email), issue time, and expiry. The default lifetime is 900,000 milliseconds, fifteen minutes, from `jwt.expiration-ms`.

The JWT filter extracts the subject from a bearer token and loads the corresponding user. It checks the subject and expiry. The user's authorities come from the database record. The frontend reads the expiry to schedule logout. The reviewed tests do not cover how the client handles invalid tokens.

## The secret that was sometimes Base64

On 2026-04-12 the first end-to-end check of the dashboard failed with a JWT key decoding exception. The engineering log's entry "JWT Decode Fix + Dashboard Verification" records that a fallback for non-Base64 secrets already existed and was "widened" to fix the failure. The commit, `aec764c`, shows what that meant: the key code already tried Base64 and fell back to the secret's raw UTF-8 bytes, but it caught only `IllegalArgumentException`. The decoder throws a different runtime exception for text that is not valid Base64, so the fallback never ran. The fix changed the catch to `RuntimeException`. The same commit made the catch-all exception handler log what it swallows.

The result makes the key's interpretation depend on its content. A secret that happens to be valid Base64 is decoded into fewer bytes than it has characters; any other secret is used as typed. The signing library also refuses keys shorter than 256 bits, which is documented library behavior and was not exercised here. The configuration comments and the `.env.example` file both ask for a long secret, and Chapter 8 covers the startup check that guards the placeholder value.

## Before there was a login screen

The first frontend had no login form. The engineering log records that the public homepage was a "JWT debug restore screen", where a developer pasted a token to get in, and that on 2026-04-13 it was switched to a Login and Register flow backed by the real endpoints. The log lists the exposed developer recovery flow among that day's issues. The audit written the same day notes that there is now no public JWT debug screen. The token design was built and verified for a developer first and for a visitor second.

## The browser's half

The frontend stores the token in `localStorage` under one key. It is readable by any script running on the page, which is the usual trade-off of that choice and one the repository does not discuss.

`AuthContext` decodes the token's payload without verifying it, only to read the expiry. On load, an already-expired token is discarded. While signed in, a timer clears the token at the expiry moment. After login the context fetches `/auth/me` to learn who the user is, and the shared API client treats any 401 or 403 response as the end of the session: it clears the token and shows "Session expired. Please login again."

The audit lists refresh tokens and session management under its fourth phase. With the default settings, the expiry timer can sign someone out fifteen minutes after token issuance, even while they are editing a stock count. The frontend has no mechanism to preserve unsaved modal input across that transition.

## Two expiries, two behaviors

The timer clears the token silently based on the browser clock. A 401 or 403 response triggers cleanup with a visible toast. Either path can end the session.

## Evidence trail

- [JwtService](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/backend/src/main/java/com/stocksphere/config/security/JwtService.java) and [JwtAuthenticationFilter](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/backend/src/main/java/com/stocksphere/config/security/JwtAuthenticationFilter.java)
- [AuthService: claims added at registration and login](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/backend/src/main/java/com/stocksphere/auth/service/AuthService.java)
- [application.yml: default lifetime](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/backend/src/main/resources/application.yml)
- [AuthContext](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/frontend/src/context/AuthContext.jsx), [storage helper](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/frontend/src/utils/storage.js), and [API client](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/frontend/src/services/productApi.js)
- [Commit: non-Base64 JWT secrets](https://github.com/Mystify7777/StockSphere/commit/aec764c0a3ad436866c8fe02fb123ec39034bcc3), a two-line change to the key code plus logging in the exception handler
- [Engineering log: deployment prep and the public auth correction](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/docs/logs.md)
- [Commit: user bootstrap and 401 auto-logout](https://github.com/Mystify7777/StockSphere/commit/12ed6bd0eb5c39dca56cc986e15d6d8351fdd7b0)

## What was not done in this review

No login, token expiry, or logout was exercised. The behavior of the filter on an invalid token is inferred from reading it and from the absence of exception handling around the parse call.
