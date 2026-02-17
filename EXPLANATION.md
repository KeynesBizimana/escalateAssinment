## What was the bug?

In `HttpClient.request()`, the condition that decides whether to refresh the OAuth2 token
failed to handle the case where `oauth2Token` is a plain object
(e.g. `{ accessToken: "stale", expiresAt: 0 }`).

## Why did it happen?

The original check was:
```
!this.oauth2Token || (this.oauth2Token instanceof OAuth2Token && this.oauth2Token.expired)
```
A plain object is truthy, so `!this.oauth2Token` is false. It also fails the
`instanceof OAuth2Token` check, so the expired branch never runs either.
The result: no refresh, no Authorization header set.

## Why does the fix solve it?

The updated condition is:
```
!this.oauth2Token || !(this.oauth2Token instanceof OAuth2Token) || this.oauth2Token.expired
```
Now any token that is not a proper `OAuth2Token` instance — whether null, undefined,
or a plain object — triggers a refresh. Only a valid, non-expired `OAuth2Token` skips it.

## One edge case the tests still don't cover

A race condition where `refreshOAuth2()` is called concurrently (e.g. two parallel `request()`
calls with `api: true` when the token is null). Both see no valid token, both call
`refreshOAuth2()`, potentially causing a double-refresh and wasted network calls.