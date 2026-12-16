# Mock, WebSocket, and monitors

*Three connection tools — a local mock server, a WebSocket client, and scheduled health monitors.*

**In this chapter**
- [Mock server](#mock-server)
- [WebSocket client](#websocket-client)
- [Socket.IO](#socketio)
- [Monitors](#monitors)

The mock server, WebSocket client and Socket.IO client live under **Connections** on the Activity Rail (`⌘5`); **Monitors** has its own rail entry. gRPC calls have their own tab: see [gRPC requests](31-grpc.md).

## Mock server

The mock server serves canned responses from routes you define, so you can develop against endpoints that don't exist yet or exercise error states.

**Starting it.** Set a **Port** (default `3001`) and click **▶ Start**. The header then shows `Running on http://localhost:<port>`; click **■ Stop** to stop it. The server binds to `127.0.0.1` only. If the port is taken, you'll see `Port <port> is already in use`.

**Routes.** Click **Add Route** to add one. Each route row shows an enable checkbox, the method badge, the path, the status code (color-coded), and a delay if set. Hover for **Edit** and **Delete**. Edit a route in the **Edit Mock Route** modal:

| Field | Notes |
|---|---|
| **Method** | `GET`, `POST`, `PUT`, `PATCH`, or `DELETE`. |
| **Path** | The path to match, e.g. `/users/:id`. |
| **Status Code** | The response status (defaults to `200`). |
| **Delay (ms)** | Artificial latency before responding — useful for testing loading states. |
| **Response Body** | The body to return. |

**How matching works.** The first enabled route whose method and path match wins. A path segment starting with `:` (like `/users/:id`) matches any single segment, but the number of segments must be equal — there's no wildcard, prefix, or query-string matching. A request that matches nothing gets a `404` with `{"error":"No matching mock route found"}`. Every mock response includes an `X-Mock-Server: postman-desktop` header.

> **Note:** Response headers aren't editable in the route modal. To give a route custom headers, generate it from a saved example (below), which copies the example's headers.

### Generating a route from an example

From a saved request's **Examples** submenu (see [Collections](11-collections.md#examples)), **Generate mock** creates a route that returns that example — deriving the path from the request URL and copying the example's status, body, and headers. Because the running server reads routes live, a generated route is served immediately.

## WebSocket client

A simple client for connecting to a WebSocket server and exchanging messages.

**Connecting.** Type a URL (default `ws://`, e.g. `ws://localhost:8080/ws`) and click **Connect**; a status dot shows connected (green), connecting (yellow), error (red), or disconnected (gray). Click **Disconnect** to close.

**Messages.** The log shows each message as a directional bubble — `↑ Sent` (blue, right) or `↓ Received` (gray, left) — with a timestamp. Type into the box at the bottom and press **Enter** to send (`Shift+Enter` inserts a newline); messages are sent as raw text, so you type JSON yourself. **Clear** empties the log without disconnecting.

> **Note:** The WebSocket client takes only a URL — there's no UI for custom headers, subprotocols, or auth, and connections aren't saved. Switching away from the WebSocket tab closes the connection.

## Socket.IO

For servers that speak Socket.IO (named events, namespaces, acknowledgements) rather than raw WebSocket.

1. Open **Connections** (`⌘5`) and choose **Socket.IO**, or run **New Socket.IO connection** from the command palette (`⌘K`).
2. Enter the server URL, for example `http://localhost:3000`, and the **Namespace** at the bottom left (`/` for the main one).
3. **Settings** holds the connection headers, query parameters, the handshake auth payload (a JSON object such as `{"token": "{{token}}"}`) and the engine path, if the server does not use `/socket.io`.
4. Under **Listening to**, add the event names you want to see, or tick **All events**. You can change the list while connected.
5. Click **Connect**. The status shows **Connected · v4** when the connection is up.

To emit, type an event name and a JSON payload (sent as one argument) and click **Emit** (or `⌘↩` in the payload box). With **Wait for acknowledgement** on, the log shows how long the server took to acknowledge (**ack 42 ms**); click the row to see what it answered. If no answer arrives within the timeout, the row says so. **Save message** keeps the current event and payload; **Saved messages** loads one back.

`{{variables}}` work in the URL, namespace, headers, query, auth and payload, resolved from the active environment, the connection's collection and globals when you connect or emit.

The connection stays open while you work in other tabs, and closes when you close its tab. If the network drops, Beacon reconnects up to five times; if the server ends the connection, the status says **Disconnected by the server**.

**Save** files the connection, its listened events and saved messages under a collection; saved connections are listed under **Connections**. They travel with their collection: they sync through Beacon Cloud and GitHub, are included in share links and exported bundles, and these values are protected: the handshake auth, credential headers (such as `Authorization` or `X-API-Key`), any `user:password@` in the URL, and query parameters with a credential name, both as query rows and in the URL's query string. The credential names are `token`, `access_token`, `accesstoken`, `id_token`, `refresh_token`, `auth`, `auth_token`, `authtoken`, `authorization`, `bearer`, `jwt`, `api_key`, `apikey`, `api-key`, `x-api-key`, `key`, `password`, `passwd`, `pwd`, `secret`, `client_secret`, `session`, `sessionid`, `session_id`, `session_token` and `signature`, matched exactly (any capitalisation). Beacon Cloud encrypts them; share links, exports without secret values and GitHub sync with secrets off blank the value and keep the name. Everything else travels as written: other headers and query parameters (a token under a name such as `room_key` is not recognised), listened events, and saved message payloads. Put a credential in a `{{variable}}` marked secret if its name is not on the list.

> **Note:** Beacon speaks Socket.IO protocol 5, which Socket.IO v3 and v4 servers understand. Socket.IO v2 servers are not supported. Beacon does not answer acknowledgements the server asks for, and the log keeps the latest 500 messages.

## Monitors

A monitor runs a **saved request** on a fixed interval and tracks its health and latency over time. Open **Monitors** from the Activity Rail.

> **Note:** Monitors run only while Beacon is open — there is no cloud or background execution.

**Creating a monitor.** Click **New** for the **New Monitor** modal:

| Field | Notes |
|---|---|
| **Request** | Any saved request (`<collection> / <request>`). |
| **Name** | Defaults to the request's name. |
| **Interval (seconds)** | How often to run (minimum 1, default 60). |
| **Slow threshold (ms)** | Optional; above this latency the run is `degraded`. |
| **Environment** | `None` or any environment (defaults to the active one). |
| **Up only if all tests pass** | When on, a failing test assertion marks the run `down`. |
| **Desktop notification on state change** | On by default. |

**The monitor list** shows each monitor's status dot (up / degraded / down / paused), name, interval, uptime, and last status. Hover to **Pause/Resume** or **Delete**. Click a monitor to open its detail tab.

**Monitor detail** is a results view, laid out like the Collection Runner's and Load Tests':

- **Verdict banner** for the latest check: **PASS** when it was up, or slow (over your latency threshold); **FAIL** when it was down — the request errored, the status was outside 2xx, or the monitor requires tests and one failed. A failed test on a monitor that does not require tests is listed, but does not fail the run. Each check is judged with the monitor's settings at the time it ran, and the banner says so when they have changed since.
- **Stat tiles** over every check Beacon keeps for the monitor (the newest 1,000): **Uptime** (up or slow), **p95 latency**, **Failures** and **Checks**.
- **Run** shows the check's request line, status, time, size and environment, and each test with its outcome. Bodies, headers and console output are not kept.
- **Runs** drawer: a trend ribbon (Latency or Tests passed), and a table of checks with their verdict, status, latency and tests. 100 checks are listed at first; **Load older runs** pages back. Per row you can **Open** a past check (the view shows it until you click **Show the latest run**), flag it as the **baseline**, tick two to **Compare** them, or **Export** it. With a baseline set, each check shows new test failures and the latency change against it, or "different settings" when the request, environment, threshold or test setting changed.

**Exporting.** **Export…** in the header saves every check Beacon keeps as one report — **JSON**, **JUnit XML** or a standalone **HTML** page — the same report format the Collection Runner and Flows use. Each check is one entry led by a **Health check** test that fails when the check was down, so a CI dashboard reading the JUnit file sees outages as failures. A drawer row's **Export** saves just that check. The button is disabled until the monitor has run at least once.

> **Secrets.** Each check is stored with secret values already blanked: anything marked **secret** in the monitor's environment, your globals or the request's collection, the credential in the request's own (or inherited) auth, and any value a script wrote to a secret variable during the check. Exports blank again with every secret in the workspace as it is now. Checks recorded by an older version of Beacon kept their error text as it was; those are blanked on export, but shown as recorded on screen. Monitor history stays in Beacon's local database on this machine: it is not part of cloud sync, and it is not included when you export or share a collection.

**Notifications.** When enabled, a native `Beacon monitor` notification fires only on a **state change** — `<name> is down`, `<name> recovered`, or `<name> is degraded (slow)` — never on every run.

> **Tip:** A monitor tracks health over time. To simply re-run the request in front of you and see what changed, use [Watch](09-responses.md#watch-re-send-on-an-interval) in the response viewer instead.

---

**See also:** [Collections](11-collections.md) · [Responses](09-responses.md) · [Load testing](14-load-testing.md)
