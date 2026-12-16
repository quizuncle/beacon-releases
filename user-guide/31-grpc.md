# gRPC requests

*Call a gRPC method: get the services from `.proto` files or from the server itself, write the request message as JSON, and read the status, message, metadata and trailers.*

**In this chapter**
- [Opening a gRPC request](#opening-a-grpc-request)
- [Target and TLS](#target-and-tls)
- [Getting the methods](#getting-the-methods)
- [The message](#the-message)
- [Metadata and deadline](#metadata-and-deadline)
- [Auth](#auth)
- [Tests](#tests)
- [Reading the response](#reading-the-response)
- [Server streams](#server-streams)
- [Saving into a collection](#saving-into-a-collection)
- [What is not supported yet](#what-is-not-supported-yet)

## Opening a gRPC request

Run **New gRPC request** from the command palette (`⌘K`), or right-click a collection in the Collections panel and choose **New gRPC request** to start one that already belongs to that collection.

The tab has three columns: the methods on the left, the request (**Message**, **Metadata**, **Auth**, **Tests**) in the middle, and the response on the right. The toolbar shows the target, the **TLS** switch, the chosen `Service / Method` with its kind, **Invoke** and **Save**.

## Target and TLS

Enter the server as `host:port`, for example `localhost:50051` or `[::1]:50051`. `{{variables}}` work here.

Turn on **TLS** for a server that uses TLS; Beacon checks its certificate against the built-in trusted roots (the same ones HTTP requests use) plus any trusted CA certificates from [Settings › Certificates](18-settings.md#certificates), and follows the **SSL Certificate Verification** setting in [Settings](18-settings.md). Client certificates and trusted CA certificates from [Settings › Certificates](18-settings.md#certificates) apply to gRPC too, matched by the target's host and port the same way as for HTTP requests, both for calls and for **Load from server**. If the matching certificate can't be used (a wrong passphrase, a moved file), the call stops with that reason before connecting. Leave it off for a plaintext server. A target that starts with `grpcs://` or `https://` turns TLS on by itself; `grpc://` or `http://` means plaintext. While the target has one of these schemes the **TLS** box shows what the scheme set and cannot be changed. With `https://` or `http://` the port can be left out (443 or 80); the others need one.

## Getting the methods

The **Method source** switch above the method list picks where the service definitions come from:

- **Proto files** — click **Add .proto files…** and pick one or more files. If they `import` other files that are not next to them, click **Add import path…** and pick the directory the imports are relative to (the folder that holds `google/`, say). Each file's own directory is always searched. If you edit a file, or a file it imports, Beacon picks up the change the next time you invoke. Beacon reads only files and folders you chose with these buttons, or that a saved request already uses.
- **Server reflection** — enter the target, then click **Load from server**. The server must have gRPC server reflection turned on. Metadata and auth from the request are sent with the reflection call, for servers that require them.

The list groups methods by service. Each method shows its kind: unary methods show just their name, others say **server stream**, **client stream** or **bidi stream**. Click a method to choose it.

## The message

The **Message** tab holds the request message as JSON. Field names are the proto names in lowerCamelCase (`pageSize` for `page_size`), though the proto names are accepted too. Enums are their names, 64-bit numbers are strings, and `bytes` fields are base64 strings. `//` and `/* */` comments are allowed; they are removed before the message is sent.

Well-known types are plain messages, not their special JSON forms: a `google.protobuf.Timestamp` or `Duration` is `{"seconds": "1700000000", "nanos": 0}`, not an RFC 3339 string or `"1.5s"`; a wrapper such as `StringValue` is `{"value": "x"}`; a `Struct` is its `fields` map of `Value` messages; and an `Any` is `{"typeUrl": "…", "value": "<base64>"}`. Responses show them the same way.

As you type, field names and enum values autocomplete from the method's message type, and fields the message does not have are underlined. **Fill an example** writes a message with every field filled in, to edit from. A misspelt field is refused when you invoke, with the field's name, rather than silently dropped.

`{{variables}}` work anywhere in the message. Click **Invoke**, or press Return in the Target field.

## Metadata and deadline

The **Metadata** tab holds key/value rows sent with the call, like HTTP headers. Keys are lowercase; a key ending in `-bin` takes a base64 value. Untick a row to leave it out. `{{variables}}` work in keys and values.

**Deadline (ms)** is how long the call may take before it fails with `DEADLINE_EXCEEDED`: 30,000 by default, from 100 to 600,000.

## Auth

The **Auth** tab sends credentials as metadata:

- **Bearer token** — `authorization: Bearer <token>`.
- **Basic auth** — `authorization: Basic <base64 of user:password>`.
- **API key** — your key and value as a metadata row (the key is lowercased).
- **No auth**.
- **Inherit from collection** (the default) — uses the auth of the collection the request is saved in. The collection's Bearer, Basic and API key auth apply, and so does OAuth 2.0 once the collection has a token (sent as a bearer token). AWS Signature, Digest and NTLM do not apply to gRPC, and the tab says so. Until the request is in a collection, no auth is sent.

## Tests

The **Tests** tab holds a script that runs when the call ends, with the same `pm` object as an HTTP request's tests (see [Scripts and tests](08-scripts-and-tests.md)). For a gRPC call:

- `pm.response.code` is the gRPC status number (0 is OK) and `pm.response.status` its name;
- `pm.response.json()` is the response message, or the array of messages for a server stream;
- `pm.response.headers.get(key)` reads response metadata, and `pm.response.trailers.get(key)` a trailer;
- `pm.response.responseTime` is the time in milliseconds.

```javascript
pm.test('status is OK', () => pm.expect(pm.response.code).to.equal(0));
```

The result shows under the response as **Tests 1/1 passed**; click it for each test. Scripts can set environment, collection and global variables as usual.

## Reading the response

When the call ends, the response column shows the status as number and name (**0 OK**, **5 NOT_FOUND**, **14 UNAVAILABLE**), the time in milliseconds and, for an error, the details the server sent. Three tabs:

- **Response** — the message as JSON, in the same naming as the request.
- **Metadata** — the metadata the server sent before the message.
- **Trailers** — the metadata the server sent at the end.

While a call runs, **Invoke** becomes **Cancel**; the server sees the call as cancelled and the status is **1 CANCELLED**.

## Server streams

A server-streaming method shows its messages as they arrive, in the same view as [streaming responses](30-streaming-responses.md): one row per message with its time, a filter, and the assembled text. The status and trailers appear when the stream ends, and the Tests script runs then. Beacon keeps the first 10,000 messages of a stream and counts the rest.

The call keeps running while you work in another tab, and is cancelled when you close its tab.

## Saving into a collection

Click **Save**, enter a name and choose a collection. The request is listed under the collection in the Collections panel with a **gRPC** badge; click it to open it again with its target, source, method, message, metadata, auth and tests. Right-click it to rename or delete it. Saving again updates it.

Saved gRPC requests travel with their collection: they sync through Beacon Cloud and GitHub, are included in share links and exported bundles, and come back when the bundle is imported. Credentials in them (Auth, and Metadata rows such as `authorization`) are handled like a request's: blanked in share links and in exports without secret values, and encrypted for Beacon Cloud.

**Proto files are picked once per device.** File locations never leave your computer, only the file names do. On a device that has the request but not the files, the tab shows `Proto files not on this device: engine.proto` with an **Add .proto files…** button; choose the files once and save. Requests that use server reflection need nothing extra.

A request that arrives from a share, bundle, Beacon Cloud or GitHub runs its **Tests** script only after you turn on scripts for its collection (see [the script trust gate](11-collections.md#the-script-trust-gate)); until then the Tests area shows **Tests not run** with the reason (scripts are off for the collection), not a failure, and the call itself still runs. Deleting the collection deletes its saved gRPC requests too, and the delete syncs.

## What is not supported yet

- **Client-streaming and bidirectional methods** are listed, marked **Not yet supported**, and cannot be invoked.
- **Proxy settings** are not used: gRPC calls and server reflection connect to the server directly, whatever the proxy in [Settings](18-settings.md) says.
- gRPC requests do not run in the **Collection Runner**, Flows, monitors, load tests, the `beacon` CLI or the AI (MCP) tools, and calls are not recorded in History.
- A saved gRPC request sits at its collection's top level, not in a folder, and cannot be opened in split view.
