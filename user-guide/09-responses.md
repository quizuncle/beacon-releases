# Responses

*Reading what comes back — status, body views, the response tabs, diffing, saving examples, and watching.*

**In this chapter**
- [Response states](#response-states)
- [The status bar](#the-status-bar)
- [Automatic banners](#automatic-banners)
- [The Body tab](#the-body-tab)
- [Other response tabs](#other-response-tabs)
- [Diffing responses](#diffing-responses)
- [Saving an example](#saving-an-example)
- [Watch: re-send on an interval](#watch-re-send-on-an-interval)

## Response states

Before and during a request, the response pane shows a state instead of a body:

- **Waiting** — before the first send: `Waiting for a response`, with a reminder that `⌘↵` sends from anywhere.
- **Loading** — an animated skeleton while the request is in flight.
- **Could not send** — when the request never reached a server: an explanation plus the raw error. Check that the URL is reachable and the server is running.

## The status bar

Once a response returns, a bar across the top shows:

- **Status pill** — a colored dot and `200 OK`. Non-2xx responses add a colored top border to the pane.
- **Time** — the response time, colored by speed. If there was a previous response, a delta chip shows whether this one was faster or slower.
- **Size** — the formatted body size.
- **Tests** — a `passed / total` summary when tests ran.

On the right are action buttons: **Diff** (compare responses), **Pin baseline** (pin this response as the baseline future responses diff against), **Save example**, **Copy** (copies the body), and the **Watch** control.

## Automatic banners

Two banners appear on their own when relevant:

- **Rate limit** — when the response carries rate-limit headers (`x-ratelimit-remaining`, `retry-after`, and similar), a banner shows how many calls remain and when the limit resets. It turns red as you approach the limit.
- **Token detected** — when a JSON response has a top-level token field (`access_token`, `token`, `jwt`, `refresh_token`, and similar) and an environment is active, a blue banner offers to save it: `🔑 <key> detected — Save to environment as {{key}}`. Click **Save** to write it straight into the active environment.

## The Body tab

The body has five view modes in a segmented control:

| Mode | What it shows |
|---|---|
| `Interactive` | An explorable JSON tree — see [Living Response](10-living-response.md). Available for JSON that isn't too large. |
| `Pretty` | Formatted JSON, XML, or HTML. |
| `Raw` | The exact bytes as received. |
| `Preview` | A rendered view — HTML in a sandboxed frame, images, or PDFs. |
| `Visualize` | A table, a bar chart or your own HTML template for a JSON response, saved with the request — see [Visualize](#visualize). |

`Preview` is always auto-selected for images and PDFs. For everything else, the default view is chosen in **Settings → Appearance → Response View** (default: `Interactive`) — but large JSON (over 2000 nodes or 5 MB) always opens in `Pretty` for performance, regardless of the setting. A request with a saved visualization opens its JSON responses in `Visualize`.

**Body tools** (in the Body header, for JSON in Pretty mode unless noted):

- **Filter** — a JSONPath input (for example `$.data[*].id`) that live-filters the body; a bad expression shows `invalid`.
- **Fields** — opens the **Choose Fields** picker, a tri-state checkbox tree for showing only selected JSON paths.
- **Find** — focuses the editor's find (also `⌘F`).
- **Extract** — opens **Extract Values to Environment** (JSON with an active environment), flattening the body into rows you can save as variables.

### Visualize

`Visualize` turns a JSON list (engines, orders, users) into a table or a bar chart, with no code, or renders the response with an HTML template you write. The settings are on the left:

- **Show as** — `Table`, `Bar chart` or `Template` (see [Templates](#templates)).
- **Rows from** — where the list is, as a JSONPath like `$.items[*]`. Beacon fills in the first list it finds.
- **Columns** (table) — one checkbox per field of the rows, all ticked to start. Untick the ones you don't need.
- **Label**, **Value** and **Out of** (bar chart) — the field that names each bar, the number it draws, and optionally a total it is a share of (for example `data_storage_used` out of `data_storage_capacity`). Without **Out of**, bars are scaled to the largest value. A bar at 80 % or more of its total is drawn in amber.

Field paths are relative to one row (`name`, `storage.used`). Instead of typing one, click the crosshair button next to the field: Beacon switches to the `Interactive` tree, and the next field you click fills it in. `Esc` or **Cancel** goes back without changing anything.

The settings are part of the request: they mark the tab as changed, and saving (`⌘S`) stores them, so they travel with the request through sync, share links, bundles, folder exports and GitHub sync, and every later response of that request opens in `Visualize`. **Remove visualization** (under the settings) takes it off the request when you next save. Up to 500 rows are shown. `Table` and `Bar chart` only display values as text; `Visualize` never runs HTML or scripts from the response.

#### Templates

`Template` is for anything the table and chart don't cover. Write HTML with inline `<style>` and `<script>` on the left; the right side renders it. A new template starts as a small table you can edit.

- Your scripts read the parsed response as `data`. `pm.getData((err, data) => { … })` works too, so a script from a Postman visualizer needs only its Handlebars `{{…}}` parts rewritten as script.
- The app's colours are available as CSS variables with the same names Beacon uses, for example `var(--text-1)`, `var(--accent)`, `var(--border-subtle)`.
- The scripts run in order as one program. Use `addEventListener` rather than `onclick="…"` attributes, which don't run.
- A template runs in a sandbox. It cannot fetch or load anything from the network (no `fetch`, WebSockets, WebRTC, workers, images or scripts from a URL; `data:` images work), and it cannot reach Beacon, your variables, cookies or other requests. WebRTC and DNS prefetching are switched off for it too. It only ever sees the response body.
- A template is script, so it follows the same rule as pre-request and test scripts: it runs only in collections you trust. In an imported or shared collection the view says the template did not run, with an **Enable scripts…** button (the same switch as in the collection's menu). Copying a request with a template into one of your own collections with **Save As** marks that collection's scripts as untrusted too, as it does for scripts.
- An error in a template shows under it.

### Long values

In `Pretty`, a JSON string longer than 120 characters (an SSH key, a base64 blob, a token) is shown folded on one line: its first 40 characters, an ellipsis, and a **+ N characters** chip. That keeps one screen line per line number, so the body stays easy to scan.

- **Click the chip**, or put the cursor on the value and press **Enter**, to open it in place. Click **fold** at its end, or press **Enter** again, to fold it back.
- **Expand long values** in the Body header is a toggle: press it to open every long value at once, press it again to fold them all.
- Folding is display only. **Copy** (and **Cut**) give the real text: a selection inside the visible start copies exactly what you selected, and one that covers the `…` copies every hidden character. **Find** opens every value first so it searches the full text. `Raw`, Diff, Extract and Save example are never affected.
- Large numbers under a key that names a size in bytes, memory or storage (`memory_size`, `disk_bytes`, `data_storage_used`) get a muted readable hint such as `8 GiB`.

Turn either off, or change the 120-character threshold, in **Settings → Editor → Response Body**.

Other body cases: a **binary** response shows a card with a **Save File** button that downloads it with an inferred extension; an **empty** body shows `No content`; a body over 5 MB shows a `Large body — formatting skipped` pill.

## Other response tabs

- **Events** — for a streamed reply (Server-Sent Events or NDJSON) only: every event with its time, name and data, and the assembled text. See [Streaming responses](30-streaming-responses.md).
- **Headers** — every response header, with a per-row **Copy value** on hover.
- **Cookies** — cookies parsed from `Set-Cookie`, with their attributes.
- **Tests** — the results of your [test scripts](08-scripts-and-tests.md): each assertion pass/fail, plus any variables extracted by the **Vars** rules.
- **Schema** — the result of validating against an [attached JSON Schema](08-scripts-and-tests.md#schema-validation).
- **Redirects** — one card per redirect hop (only when redirects occurred).
- **Timeline** — shows DNS lookup, TCP connection and TLS setup when measured. **Request and wait** covers the rest of the time to first byte, including upload and server response time. When connection phases are unavailable, the timeline shows the combined wait. Downloading and total time appear separately.

Click the status to inspect headers, the elapsed time to open Timeline or the test count to see test results. Choose **Maximize response** for more space. Press Escape to restore the workspace.

## Diffing responses

Click **Diff** to compare the current response against another. A segmented control picks what to compare against:

- `previous` — the response before this one.
- `baseline` — a response you pinned with **Pin baseline**.
- `environment` — pick another environment from the dropdown; Beacon silently re-sends the request against it and diffs the two.

The diff shows either a **structural JSON diff** (rows labeled `added`, `removed`, `changed` with the path and before → after values) or a **line-based text diff**.

## Saving an example

Click **Save example** (the bookmark) to store the full response as a named example on the saved request. Examples can later be previewed from the request's row in the tree, or turned into a mock route. See [Collections](11-collections.md#examples) and [Mock, WebSocket, and monitors](15-mock-websocket-monitors.md).

> **Note:** **Save example** is disabled until the request itself is saved to a collection.

## Watch: re-send on an interval

The **Watch** control re-sends the current request on a timer and highlights what changed between sends. Click **Watch** to start with the default interval, or open its options (the chevron) to set `Re-send every N s` and choose when to stop automatically — `the response changes` or `a test passes`.

Watch uses live request state on every tick, so refreshed tokens and updated variables are picked up each time. The Interactive tree stays mounted across polls, so your search, expanded rows, and table state survive each re-send. This pairs naturally with the [Pinboard](10-living-response.md#the-pinboard) to chart a value as it changes.

---

**See also:** [Living Response](10-living-response.md) · [Scripts and tests](08-scripts-and-tests.md) · [Variables and environments](07-variables-and-environments.md)
