# Explanation

## What was the bug?
`HttpClient.request()` did not handle `oauth2Token` correctly when it was a plain object. In that case, an API request could be sent without refreshing the token and without setting the `Authorization` header.

## Why did it happen?
The refresh logic only handled two cases: a missing token, or an expired token when the token was an `OAuth2Token` instance. A plain object token did not match either condition, so it was skipped. The code that sets the authorization header also only worked for `OAuth2Token` instances.

## Why does the fix actually solve it?
The fix refreshes the token whenever the current value is not an `OAuth2Token`, or when it is an expired `OAuth2Token`. That guarantees the request has a valid `OAuth2Token` before the authorization header is added.

## What’s one realistic case / edge case our tests still don’t cover?
The tests do not cover what happens if token refresh itself fails, such as an invalid refresh response or another runtime error during refresh.