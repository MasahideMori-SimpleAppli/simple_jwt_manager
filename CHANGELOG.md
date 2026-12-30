## 4.0.1 (2026-12-30)

* Fixed an issue where concurrent `getToken` calls each sent a refresh request.
  If the server rotates refresh tokens, the second request could fail and clear the tokens, signing the user out.
  `getToken` and `refreshAndGetNewToken` now share a refresh that is already in progress on the same client.
* Fixed an issue where the result of a token refresh was applied even if the user signed out or signed in again before it completed.
  This could undo the sign-out, or replace or clear the tokens of the new user.
  The result is now discarded: `getToken` returns `null`, and `refreshAndGetNewToken` returns `cancelled`.
* Added an AI agent skill in `skills/`: `simple-jwt-manager-authentication`.
  Run `dart run skills@ get` in your project to install.

## 4.0.0 (2026-11-03)

This release aligns the behavior more strictly with RFC 6749 (OAuth 2.0) and RFC 7009 (Token Revocation).
Before upgrading, check the following:
* Server: the revocation endpoint must read the token from the `token` parameter.
* Server / App: a token endpoint that returns HTTP 400 `invalid_grant` is now treated as `signInRequired`.
* App: if your server does not return `expires_in`, call `refreshAndGetNewToken` when a resource server rejects the token.

* **Breaking (server side):** Fixed the revocation request parameters to follow RFC 7009.
  `revokeAccessToken`, `revokeRefreshToken`, and `signOut` of `ROPCClient` and `ROPCClientForNative`
  now send the token as `token` (previously `access_token` / `refresh_token`), together with `token_type_hint`.
  Servers that read the old parameter names must be updated to read `token`.
* Revocation of a token that the client does not hold no longer sends a request.
  It is treated as successfully revoked, and a success `ServerResponse` with null `response` and `resBody` is returned.
  This prevents `signOut` from failing when the server does not issue a refresh token.
* The revocation response body is no longer parsed as JSON (RFC 7009 Section 2.2: the client ignores the body).
  Previously, an RFC-compliant `200` response with an empty body was treated as `otherError`, and the tokens were not cleared.
  `resBody` of the revocation result is now `{"r": <body text>}` instead of the decoded JSON.
* Added an optional `clientId` parameter to `ROPCClient` and `ROPCClientForNative`.
  If set, it is sent as `client_id` with sign-in, refresh, and revocation requests (RFC 6749 / RFC 7009).
  If null (default), `client_id` is not sent.
* **Breaking:** An HTTP 400 `invalid_grant` error (RFC 6749 Section 5.2) from the token endpoint is now treated as `signInRequired`.
  Previously only HTTP 401 was, so wrong credentials in `signIn` returned `serverError`,
  and an expired or revoked refresh token in `refreshAndGetNewToken` returned `serverError` without clearing the tokens,
  leaving the client in a signed-in state. The refresh case now clears the tokens. HTTP 401 is still treated as before.
* **Breaking:** If the server does not return `expires_in` (it is optional in RFC 6749 Section 5.1), the access token is now treated as valid.
  Previously it was treated as always expired, so every `getToken` call triggered a refresh,
  and without a refresh token the client was signed out right after signing in.
  In this case, call `refreshAndGetNewToken` when a resource server rejects the token.
* `signIn` no longer sends an empty `scope` parameter when `scope` is null.
* If the token response omits `scope`, the requested scope (sign-in) or the previous scope (refresh) is now held,
  as specified in RFC 6749 Sections 5.1 and 6. Previously `getAccessTokenScopeBuff` returned null in this case.
* `signIn` now returns `otherError` instead of throwing when the token response cannot be parsed.
  `expires_in` is now also accepted as a decimal number or a numeric string,
  and a parse failure no longer leaves the tokens partially updated.
* Fixed the doc comment of `register`: `expires_in` is in seconds, not milliseconds.
* Fixed `ROPCConfig` so that no retries occur when `retryCondition` is null, as documented.
  Previously, if `retryCondition` was null and `maxRetries` was greater than 0,
  `RetryConfig().defaultCondition` of `simple_https_service` was used instead.
* Internal refactoring: the common logic of `ROPCClient` and `ROPCClientForNative` has been moved to an internal base class,
  and each class now only implements how requests are sent. The public API and the `toDict` format are unchanged.

## 3.0.0 (2026-10-23)

* Bumped `simple_https_service` constraint to `^3.0.0`. No API changes in this package.
  Note that `simple_https_service` 3.0.0 includes a breaking change:
  `CertificatePinner` now rejects certificates outside their validity period by default
  (pass `checkValidity: false` to keep the previous behavior).
  It also added DER support with automatic format detection (PEM / DER).

## 2.1.0 (2026-10-23)

* Bumped `simple_https_service` constraint to `^2.1.0`.
* Added `securityContext` parameter to `ROPCClientForNative`. It is passed to every request of `HttpsServiceForNative`.
  Use `UtilSecurityContext` of `simple_https_service` to trust a self-signed certificate while keeping normal TLS verification (recommended).
  If the certificate's SAN cannot be fixed (e.g. the server's IP changes), `CertificatePinner` can be used with `badCertificateCallback`.
* Improved the doc comment of `badCertificateCallback` in `ROPCClientForNative` with a security warning, following `simple_https_service`.
* Updated README and `example/main.dart`: added a section on self-signed certificates, and updated the example to use the newly available `securityContext`.
* Fixed the dependency versions in the README installation example.

## 2.0.2 (2026-05-15)

* Bumped `simple_https_service` constraint to `^2.0.0` to follow the
  upstream package's 2.0.0 release, which added the
  `EnumServerResponseStatus.cancelled` value.
* Added `case EnumServerResponseStatus.cancelled` to every internal
  `switch` on the response status in `ROPCClient` and
  `ROPCClientForNative`. A cancelled response is returned through as-is
  without mutating token state (`clearToken` is not called), since
  cancellation is a caller-initiated event rather than a server outcome.
* Updated `example/main.dart` to cover the new `cancelled` case.

## 2.0.1 (2026-05-04)

* Redeploy to fix pub.dev scores affected by a static analysis outage.

## 2.0.0 (2026-05-03)
### Breaking Changes

* Network-related classes (`HttpsService`, `HttpsServiceForNative`, `TimingManager`, `ServerResponse`, `RetryConfig`, and related enums/utilities) have been moved to the `simple_https_service` package.
* Error reporting classes (`ErrorReporter`, `ErrorReporterForNative`, `ErrorReportObj`) have been moved to the `simple_error_reporter` package and are no longer a dependency of this package.
  Add `simple_error_reporter` to your `pubspec.yaml` separately if needed.
* Update your `pubspec.yaml` to add `simple_https_service` as a dependency, and add
  `import 'package:simple_https_service/simple_https_service.dart';` where needed.

### New Features

* Added `ROPCConfig` singleton for independent retry control.
  Set `maxRetries`, `baseDelay`, `maxJitter`, and `retryCondition` to configure
  retry behavior without affecting the global `RetryConfig` in `simple_https_service`.

### Refactoring

* `ropc_client.dart` and `ropc_client_for_native.dart` now import internal dependencies
  directly instead of through the barrel file.

## 1.0.0
### Breaking Changes

* Renamed `UtilHttps` → `HttpsService`
* Renamed `UtilHttpsForNative` → `HttpsServiceForNative`
* Renamed:
  * `util_https_stub.dart` → `https_service_stub.dart`
  * `util_https_web.dart` → `https_service_web.dart`

Public API stabilized.

## 0.0.34

* ErrorReporter and ErrorReporterForNative have been improved so that if the user tries to use it before init has been run, a special message will be printed to debugPrint.

## 0.0.33

* To make the sign-out process for ROPCClient and ROPCClientForNative clearer, signOutAllTokens has been removed and signOut now has the same effect. The old signOut methods are now implemented as revokeAccessToken and revokeRefreshToken.
* The updateStream method for ROPCClient and ROPCClientForNative has a forceSignOut option added.
* The clearToken method for ROPCClient and ROPCClientForNative has been made public again for programmatic flexibility.
* The example has been updated.

## 0.0.32

* The example has been updated.
* Removed some unnecessary text about streams.

## 0.0.31

* The automatic stream management introduced in version 0.0.30 has been canceled because it was less effective than expected.
* From this version onwards, the stream-related classes will be kept, but they will be removed from the arguments of ROPCClient and ROPCClientForNative, and will now be updated manually from the ServerResponse value.
* An updateStream function has been added to ROPClient and ROPCClientForNative that determines the sign-in state and updates the stream.
* The clearToken method has been made private again. The clearToken method call is now managed automatically and there is no need to call it manually.
* The example has been updated.

## 0.0.30

* Added ROPCAuthStream and EnumAuthStatus class. By setting stream on an ROPCClient or ROPCClientForNative, user can now use stream management.
* Fixed an issue where getToken was always null if refresh token was null.
* The signOut method for ROPClient and ROPCClientForNative now requires a parameter.
* The isSignedIn method of ROPCClient and ROPCClientForNative has been enhanced to take into account not only the presence or absence of a refresh token, but also the access token and its expiration time.
* The getToken and refreshAndGetNewToken methods of ROPCClient and ROPCClientForNative no longer automatically clear the cache of tokens and other information if the token has expired (token is null). With this change, users must now explicitly call the clearToken method.
* Updated example.

## 0.0.29

* The reportError method of the ErrorReporter and ErrorReporterForNative classes no longer throws an error in any case.
* The internal processing of the reportError method of the ErrorReporter and ErrorReporterForNative classes has been improved and changed to a processing order that is less likely to cause problems.
* The avoidDuplicate flag has been added to the options argument of the init method of the ErrorReporter and ErrorReporterForNative classes. It is enabled by default and will prevent duplicate errors from being sent.
* Users can now set callbacks when Flutter errors occur in the init method of the ErrorReporter and ErrorReporterForNative classes, allowing this package to coexist with other error handling packages.

## 0.0.28

* Removed unnecessary Future from the init of ErrorReporter and ErrorReporterForNative.

## 0.0.27

* Added allowReporting flag to ErrorReporter and ErrorReporterForNative. Added examples showing how to use this flag.

## 0.0.26

* To facilitate server-side development, the ErrorReportObj class has been added, which stores basic error information used by ErrorReporter and ErrorReporterForNative, and the content sent has been changed. Please note that this is not compatible with version 0.0.25.

## 0.0.25

* Added ErrorReporter and ErrorReporterForNative classes.
* The usage of the new class has been added to the Example.
* In UtilHttps and UtilHttpsForNative, the timing of checking whether the URL is https has been changed. Now, if the URL is not https, an exception will be thrown.
* The debugPrints are now only printed in debug mode.

## 0.0.24

* The default timeout for UtilHttps has been changed to 30 seconds.
* The default connectionTimeout for UtilHttpsForNative has been changed to 30 seconds.

## 0.0.23

* When communicating use UtilHttps and UtilHttpsForNative, if charset is null, utf-8 is now forcibly applied. From now on, if you do not want to specify charset explicitly, you will need to enter an empty string.
* The doc has been changed due to the change in charset handling.

## 0.0.22

* The classification of server responses has been made a bit stricter in UtilHttps and UtilHttpsForNative.
* This change makes EnumServerResponseStatus more intuitive and easier to use outside of this library.
* Both ROPCClient and ROPCClientForNative are affected by this change.
* See the new examples for code that conforms to this change.

## 0.0.21

* UtilHttps and UtilHttpsForNative have been improved to make it easier to specify the charset of HTTP headers.
* ROPCClient and ROPCClientForNative now allow you to specify the charset of HTTP headers in the communication.
* Enhanced UtilHttpsForNative to add byte and text server response types.

## 0.0.20

* Added an optional argument called updateJwtCallback to ROPCClient and ROPCClientForNative.
  By setting updateJwtCallback, you can automate the process of saving JWTs to the local device when obtaining, updating, or deleting tokens.

## 0.0.19

* Enhanced UtilHttps to add byte and text server response types.
* Fixed a spelling mistake in the EnumServerResponseStatus class.
* Improved the example.

## 0.0.18

* Updated minimum SDK version.
* Platform-specific conditional export has been updated to the latest method.

## 0.0.17

* UtilHttps and UtilHttpsForNative now allow you to adjust the timing when POSTing to the backend. Optional arguments adjustTiming and intervalMSec have been added.
* Added TimingManager class.
* Added an optional refreshMarginMs argument to ROPCClient and ROPCClientForNative, which causes the actual expiration time minus refreshMarginMs to be used in the calculation, reducing errors caused by throwing tokens that are too close to the expiration time.
* Updated doc text.

## 0.0.16

* Updated doc text.

## 0.0.15

* The way to refer to the Apache License has changed. This change does not affect the contents of the license.

## 0.0.14

* Fixed export misconfiguration in v0.0.13.

## 0.0.13

* Conditional export now automatically changes which classes are available for web or native.

## 0.0.12

* I've improved the example to make it easier to understand.

## 0.0.11

* The UtilServerResponse class is now public.

## 0.0.10

* Removed unused argument in UtilHttps.post.

## 0.0.9

* The sample code has been improved.
* Added ROPCClientForNative and UtilHttpsForNative classes. These are classes with more powerful options that work Non Flutter Web app. This is a modified version of the previous implementation.

## 0.0.8

* The sample code has been improved.

## 0.0.7

* Fixed a bug with posting using urlEncoded.
* Regarding self-signed certificates, the package does not appear to be able to work around the issue, so support for this has been removed.

## 0.0.6

* Some features have been removed to resolve issues with not working on Flutter web.

## 0.0.5

* Added support for local servers using self-signed certificates.
* It is now possible to specify more precise timeouts.

## 0.0.4

* The referenced library has been changed from Cupertino to Material.

## 0.0.3

* Added tokenType params to ROPCClient. Please note that this will result in incompatibility when restoring compared to version 0.0.2.
* Improved performance of error handling.
* When receiving a return value that does not comply with the OAuth2.0 spec, the otherError flag is now returned in problematic cases.

## 0.0.2

* Added example.

## 0.0.1

* Initial release.
