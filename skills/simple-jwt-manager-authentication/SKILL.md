---
name: simple-jwt-manager-authentication
description: Add email and password authentication with JWT to a Flutter app using the simple_jwt_manager package. Use when implementing sign-in, sign-out, registration, account deletion, access token refresh, token persistence, or auth-based redirects with ROPCClient, or the server endpoints it calls.
---

# Authentication with simple_jwt_manager

`ROPCClient` implements the Resource Owner Password Credentials Grant
(RFC 6749) and token revocation (RFC 7009). The app handles the password
directly, so use it only with your own backend, not for third-party login.

`ServerResponse` and its enums come from `simple_https_service`. Add both
packages:

```yaml
dependencies:
  simple_jwt_manager: ^4.0.0
  simple_https_service: ^3.0.0
```

## Create one client

The client holds the tokens, so share one instance across the app.

```dart
import 'package:simple_jwt_manager/simple_jwt_manager.dart';

/// [savedData] is the map previously passed to [save], or null.
ROPCClient createClient(
  Map<String, dynamic>? savedData,
  void Function(Map<String, dynamic> data) save,
) {
  return ROPCClient(
    registerURL: 'https://api.example.com/register',
    signInURL: 'https://api.example.com/sign-in',
    refreshURL: 'https://api.example.com/refresh',
    signOutURL: 'https://api.example.com/sign-out',
    deleteUserURL: 'https://api.example.com/delete-user',
    savedData: savedData,
    // Called whenever the tokens change, including when they are cleared.
    updateJwtCallback: save,
  );
}
```

- All five URLs are required and must be `https`, or the constructor throws.
- `savedData` contains the tokens. Store it in secure storage and do not log it.
- `updateJwtCallback` is not awaited.
- Set `clientId` if the server requires `client_id`.

## Sign in and sign out

```dart
import 'package:simple_https_service/simple_https_service.dart';
import 'package:simple_jwt_manager/simple_jwt_manager.dart';

/// Returns an error message, or null on success.
Future<String?> signIn(ROPCClient client, String email, String password) async {
  final ServerResponse res = await client.signIn(email, password);
  switch (res.resultStatus) {
    case EnumServerResponseStatus.success:
      return null;
    case EnumServerResponseStatus.signInRequired:
      return 'The email or password is incorrect.';
    case EnumServerResponseStatus.timeout:
    case EnumServerResponseStatus.serverError:
    case EnumServerResponseStatus.otherError:
    case EnumServerResponseStatus.cancelled:
      return 'Could not sign in. Please try again.';
  }
}

Future<void> signOut(ROPCClient client) async {
  final ServerResponse res = await client.signOut();
  if (res.resultStatus != EnumServerResponseStatus.success) {
    // Revocation failed (e.g. offline), so tokens are still held.
    // This signs out locally. The server-side tokens stay valid.
    client.clearToken();
  }
}
```

`register(email, password)` signs the user in only if the server returns tokens.
`deleteUser(email, password)` clears the tokens on success.

## Authenticated requests

Always get the token with `getToken()`. It refreshes the access token when it
expires within 30 seconds (`refreshMarginMs`).

```dart
import 'package:simple_https_service/simple_https_service.dart';
import 'package:simple_jwt_manager/simple_jwt_manager.dart';

/// Returns null if no token is available.
Future<ServerResponse?> postWithAuth(
    ROPCClient client, String url, Map<String, dynamic> body) async {
  final String? jwt = await client.getToken();
  if (jwt == null) {
    // If client.isSignedIn() is still true, the refresh failed temporarily
    // (e.g. offline): show an error. Otherwise, go to the sign-in page.
    return null;
  }
  return HttpsService.post(url, body, EnumPostEncodeType.json, jwt: jwt);
}
```

- Do not treat a null token as signed out. Check `isSignedIn()`.
- `getToken()` can be called in parallel. If a refresh is needed, calls on the
  same client share one refresh request.
- If the user signs out or signs in again during a refresh, its result is
  discarded and the waiting `getToken()` returns null.
- If the server omits `expires_in`, the token is assumed valid. When a request
  returns `signInRequired`, call `refreshAndGetNewToken()` and retry once.

## Auth state stream

`ROPCAuthStream` does not follow the client automatically. Call `updateStream`
after sign-in, sign-out, account deletion, and a failed refresh.

```dart
import 'dart:async';
import 'package:simple_jwt_manager/simple_jwt_manager.dart';

StreamSubscription<EnumAuthStatus> watchAuth(
  ROPCClient client,
  ROPCAuthStream authStream,
  void Function(EnumAuthStatus status) onChanged,
) {
  final subscription = authStream.getStream().listen(onChanged);
  // Listen first. Events sent before listening are lost.
  client.updateStream(authStream);
  return subscription;
}
```

## Retry

Requests are sent once by default. To retry, set both
`ROPCConfig().maxRetries` and `ROPCConfig().retryCondition`. The global
`RetryConfig` of `simple_https_service` is not used.

## Server requirements

| Endpoint | Request | Response |
|---|---|---|
| Sign-in | Form: `grant_type=password`, `username` (the email), `password`, optional `scope` | Token response |
| Refresh | Form: `grant_type=refresh_token`, `refresh_token` | Token response |
| Sign-out | Form: `token`, `token_type_hint`. Sent once per held token, refresh token first | Any 2xx. The body is ignored |
| Register | JSON: `username`, `password`, `scope`, `name`, `nickname`, `option` | JSON object, optionally a token response |
| Delete user | JSON: `username`, `password`, `option` | JSON object |

- Sign-in, refresh, and sign-out also send `client_id` if `clientId` is set.
- A token response is a JSON object. `access_token` and `token_type` are
  required, or the result is `otherError`. `expires_in` (seconds),
  `refresh_token`, and `scope` are optional.
- Return HTTP 400 with `{"error": "invalid_grant"}` for wrong credentials or an
  invalid refresh token. It becomes `signInRequired`. On refresh, it also clears
  the tokens.
- Register and delete user must not return an empty body, or the result is
  `otherError` even though the server succeeded.

## Self-signed certificates

Use `ROPCClientForNative` (not available on web) with `securityContext`.
See the `simple-https-service-self-signed-certificates` skill of
`simple_https_service`.
