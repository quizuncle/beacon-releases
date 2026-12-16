# Streaming responses

*Watch a Server-Sent Events or NDJSON response arrive event by event, stop it when you have seen enough, and read the text it assembles.*

**In this chapter**
- [What counts as a stream](#what-counts-as-a-stream)
- [The live view](#the-live-view)
- [Stopping a stream](#stopping-a-stream)
- [Assembled text](#assembled-text)
- [Tests and scripts](#tests-and-scripts)
- [Runner, Flows and the CLI](#runner-flows-and-the-cli)
- [Limits](#limits)

## What counts as a stream

A successful (2xx) response whose `Content-Type` is `text/event-stream` is shown as a stream. So are NDJSON responses (`application/x-ndjson`, `application/ndjson`, `application/jsonl`), one event per line. Any other response, and a stream that answers with an error status, shows as usual.

## The live view

As soon as the headers arrive, the response pane shows the stream instead of a loading skeleton:

- The status line reads, for example, `200 · Streaming  3.4 s  142 events  first byte 310 ms`.
- **Events** lists each event with the time since you pressed Send, its name (`message` when the server names none) and its data. **Headers** shows the response headers.
- **Filter events** keeps only events whose name or data contains what you type.
- **Hide pings** hides keep-alive events: those named `ping`, `heartbeat` or `keepalive`, and those whose data is empty or `{}`. SSE comment lines (`: ...`) are never events.
- **Auto-scroll** keeps the newest event in view. Scrolling up turns it off.

When the stream ends, the reply opens on the **Events** tab. The other tabs work as usual: **Body** shows the raw text that arrived, and **Headers** and **Timeline** behave as for any response.

## Stopping a stream

While a stream is live, the **Send** button reads **Stop**. Stop closes the connection and keeps every event that already arrived; tests then run on them and the reply is saved to History. Closing the tab also closes the connection.

The status line says how the stream ended: **Ended** (the server finished it), **Stopped**, **Connection closed** (the server dropped the connection), **Timed out** (nothing arrived within the request timeout), **Time limit reached** or **Size limit reached**.

## Assembled text

Chat-style APIs send their answer a few characters at a time. The **Assembled text** panel joins one field across all events into the full text.

Beacon picks the field on its own from common APIs (`$.choices[0].delta.content`, `$.delta.text`, `$.text`, `$.content`, `$.message.content`, `$.response`) and shows **Auto**. To pick another, type a JSONPath in **Field to join**. The path is saved with the request when you save it. Events whose data is not JSON, such as `[DONE]`, are skipped.

## Tests and scripts

Tests run once, on the finished (or stopped) stream:

```js
pm.test('the stream sent a final event', () => {
  const last = pm.response.events[pm.response.events.length - 1];
  pm.expect(last.event).to.equal('message_stop');
});
```

Each item of `pm.response.events` has `t` (ms since the send), `event`, `data`, and `id` / `retry` when the server sent them. `pm.response.text()` is the raw body. For a reply that is not a stream, `pm.response.events` is empty.

## Runner, Flows and the CLI

The Collection Runner, Flows, monitors, the `beacon` CLI and AI tools have no live view. They read a stream until it ends, and stop it at the request timeout (30 s unless you changed it in Settings), keeping what arrived. Scripts see the same `pm.response.events`.

## Limits

- Beacon keeps the first 10,000 events of a stream. Later events are counted, and the view says how many were not kept. The raw body keeps everything up to the **Max Response Size** in Settings; at that size the stream is stopped.
- Beacon does not reconnect a stream that ends. `retry:` and `id:` values are recorded on each event in `pm.response.events`, not acted on.
- Retries (see [Retries and network speed](29-retries-and-throttling.md)) apply to the answer before a stream starts. A stream that has started is never retried. A simulated network speed slows events down like any other download.
