# Authorization

*The nine auth types, the full OAuth 2.0 flow, AWS Signature V4, Digest and NTLM, and how auth is inherited from folders and collections.*

**In this chapter**
- [Choosing an auth type](#choosing-an-auth-type)
- [Authentication profiles](#authentication-profiles)
- [No Auth](#no-auth)
- [Bearer Token](#bearer-token)
- [Basic Auth](#basic-auth)
- [API Key](#api-key)
- [OAuth 2.0](#oauth-20)
- [AWS Signature V4](#aws-signature-v4)
- [Digest](#digest)
- [NTLM](#ntlm)
- [Inherited auth](#inherited-auth)

## Choosing an auth type

The **Auth** tab lists the types on the left: `Inherit`, `No Auth`, `Bearer Token`, `Basic Auth`, `API Key`, `OAuth 2.0`, `AWS Signature V4`, `Digest` and `NTLM`. The selected type's fields are on the right (in a narrow window, such as the folder settings modal, the list sits above them). When auth is active, the **Auth** tab shows a green dot. The same editor is reused for collection-level and folder-level auth (see [Collections](11-collections.md)); the `Inherit` option appears for requests and folders but not for collections (a collection has no parent to inherit from).

## Authentication profiles

Use **Auth → Authentication profiles** to manage shared credentials in the current workspace. A profile works with desktop HTTP requests, including inherited folder and collection auth, the collection runner, flows and monitors.

1. Choose **+ New profile**. Give it a name and enter the API origin, for example `https://api.example.com`. Include the port if needed. Leave out paths and query parameters.
2. Choose a bearer token, OAuth client credentials or an OAuth refresh token. For OAuth, supply the token URL and client details. The token endpoint can belong to a different host. Both URLs require HTTPS unless they use loopback HTTP.
3. Choose **Create profile**, then **Use profile**. Save the request, folder or collection. Repeat **Use profile** anywhere else that should share those credentials.

Beacon fetches an OAuth token on first use and refreshes it within a minute of known expiry before sending. Simultaneous requests share a refresh. **Refresh now** starts one immediately. The optional **Refresh and retry once on 401** setting applies only to GET, HEAD and OPTIONS without method overrides. Beacon returns the original 401 if the refresh fails. It never automatically repeats a write for authentication.

Open a profile to see **Refresh history**. The last 30 entries show the time, reason and outcome. Use **Save changes** for the name or retry policy. **Replace credentials** updates every link and clears the cached token. Use **Unlink** to remove one link. Deleting the profile stops requests linked to it from sending.

Profiles require OS encryption and stay on this device. Requests store a reference. Set up a local profile on another device before using the request there. Local profiles are unavailable to the standalone CLI and load tests. For a static bearer token, replace it when it expires.

## No Auth

No `Authorization` header is added. Use this to explicitly override an inherited auth.

## Bearer Token

A single **Token** field (supports `{{variables}}`). Sent as `Authorization: Bearer <token>`.

Use **Shared bearer token** to select an enabled secret variable. Beacon inserts a reference like `{{apiToken}}` and resolves it at send time. Use environment or global variables to share a token across collections. An environment variable takes precedence over a collection variable, which takes precedence over a global.

When the token looks like a JWT, Beacon reads its expiry locally. The countdown does not verify the signature or confirm that the server will accept the token.

## Basic Auth

A **Username** field (supports `{{variables}}`) and a masked **Password** field. Sent as `Authorization: Basic <base64(user:pass)>`.

> **Note:** The password field is masked and, unlike other fields, does not highlight `{{variables}}` as pills — showing the highlight overlay would defeat the masking. Variables still resolve normally at send time.

## API Key

A **Key Name** and **Key Value** (both support `{{variables}}`), plus an **Add To** selector: send the key as a `Header` or as a `Query Parameter`.

## OAuth 2.0

The most involved type. Pick a **Grant Type**:

| Grant type | Notes |
|---|---|
| `Authorization Code` | Opens the provider's auth page in a browser window, then exchanges the code. |
| `Authorization Code (PKCE)` | Adds a **PKCE Challenge Method** selector (`SHA-256 (S256)` or `Plain`); Beacon generates the code verifier and challenge. |
| `Client Credentials` | Machine-to-machine; no browser step. |
| `Implicit` | Reads the token straight from the redirect fragment. |
| `Password Credentials` | Uses a username and password; no browser step. |

The fields shown depend on the grant — some combination of **Auth URL**, **Access Token URL**, **Client ID**, **Client Secret** (masked), **Redirect URI**, **Username** / **Password**, **Scope**, and **State**.

**Getting and using a token:**

- **Get New Access Token** runs the selected grant. The status line shows `Requesting…` then `Token received`; errors appear in red.
- The banner shows time remaining, expiry status and whether a refresh token is available. Beacon uses the expiry reported by the provider first, then the unverified JWT expiry if available.
- **Refresh** requests a new token using the refresh token (only enabled when one exists). If the response omits a new refresh token, the old one is kept.
- **Clear** discards the cached token.

At send time, the cached access token is injected as `Authorization: Bearer <accessToken>`.

When sending from the desktop request editor, Beacon attempts to refresh a token within a minute of its known expiry if a refresh token is available. If refresh fails, Beacon can still send the existing token. Use **Refresh** before starting a collection run, flow or load test.

## AWS Signature V4

For AWS APIs (API Gateway, S3, Lambda function URLs, any service that takes SigV4). Fields:

- **Access key ID** and **Region**, **Service** (for example `us-east-1` and `execute-api`, `s3`, `lambda`) — all support `{{variables}}`.
- **Secret access key** and **Session token (optional)** — masked. Use a secret variable such as `{{awsSecret}}`; the field tells you when the variable it references is not marked secret. The session token is only for temporary credentials (STS, SSO, an assumed role).
- **Sign the request body** — hashes the body into the signature. Turn it off to send `UNSIGNED-PAYLOAD`, which S3 accepts and most other services do not. An S3 presigned URL always uses `UNSIGNED-PAYLOAD`, as S3 requires.
- **Send signature as query parameters** — puts the signature in `X-Amz-*` query parameters (a presigned URL, valid for one hour) instead of headers.

Under the fields, **Headers Beacon will add** (or **Query parameters Beacon will add**) shows what goes on the wire, with the signature masked. The request is signed at send time, after variables are resolved and pre-request scripts have run, on the exact bytes sent — and signed again on every send and every retry, in the Collection runner, Flows, monitors and the `beacon` CLI too.

## Digest

**Username** and a masked **Password**. Beacon sends the request, reads the server's `401` Digest challenge and answers it (RFC 7616: MD5 or SHA-256, with `qop=auth`), so a Digest request makes two round trips. The challenge is answered only when it comes from the host you sent the request to.

## NTLM

**Username**, a masked **Password**, and optional **Domain** and **Workstation** (you can also type `DOMAIN\user` as the username). Beacon runs the NTLMv2 handshake on one kept-alive connection, as NTLM requires.

> **Note:** NTLM to an `https://` URL through a proxy is not supported (the proxy tunnel is opened per request). Through a proxy to an `http://` URL it works only when the proxy keeps its connection to the server open between requests. Kerberos/Negotiate is not offered.

Digest and NTLM round trips count as one send: they are not retries and are not counted against a retry policy. Load tests can't use these three types yet; use the Collection runner instead. Generated code snippets print curl's `--aws-sigv4`, `--digest` or `--ntlm` flags with the credentials as shell variables (`$AWS_SECRET_ACCESS_KEY`, `$DIGEST_PASSWORD`, `$NTLM_PASSWORD`), and a comment in other languages — never the credentials themselves.

## Inherited auth

Set a request's (or folder's) auth to `Inherit` and Beacon walks up the tree — nearest folder, then parent folders, then the collection — and uses the first auth it finds. The `Inherit` panel shows a read-only summary of what it resolves to, for example `Inherits Bearer Token from folder "Auth".` or `No parent auth is set — resolves to No Auth.`

This lets you set an auth once on a collection or folder and have every request inside use it automatically. Set collection- and folder-level auth from the [collection settings tab and folder settings modal](11-collections.md).

---

**See also:** [Collections](11-collections.md) · [Variables and environments](07-variables-and-environments.md) · [Sending requests](03-sending-requests.md)
