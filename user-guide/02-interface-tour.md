# Interface tour

*A map of the Beacon window — every panel, rail, and bar, and what each one does.*

**In this chapter**
- [Window layout](#window-layout)
- [The Toolbar](#the-toolbar)
- [The Activity Rail](#the-activity-rail)
- [The Peek panel](#the-peek-panel)
- [The Omnibox](#the-omnibox)
- [Tabs and the Workbench](#tabs-and-the-workbench)
- [Workspaces](#workspaces)
- [The Status strip](#the-status-strip)

## Window layout

The toolbar runs across the top. The Activity Rail and Peek panel sit on the left. In the Workbench, request tabs sit above the URL bar. The status strip at the bottom shows request progress and keyboard shortcuts.

New users start with the request above the response. Open **Workspace layout** to put them side by side or focus on one pane. Beacon keeps your saved layout. In **Settings → Appearance**, choose compact or comfortable spacing. **Reset workspace layout** restores the defaults and keeps your favorites.

An update toast may float in the bottom-right corner when a new version is ready, and the keyboard-shortcuts overlay appears on top of everything when you press `⌘/`.

## The Toolbar

Choose **New** to start a request, connection, collection or test. Click **Search or run a command** or press `⌘K` to open the command palette. The plus button on the tab strip creates an HTTP request.

Other toolbar controls include the following.

| Control | What it does |
|---|---|
| **Workspace / environment** | Choose **Edit active variables** to change non-secret values and **Save changes** to apply them. Use the full environment editor for secrets. The picker shows `Default / ● Staging`, or `Default / No environment`. Click it for a popover with a **Workspace** section (switch, rename, delete, or add a workspace) and an **Environment** section (pick the environment that resolves `{{variables}}`, `No environment`, or **Manage environments** to open the Environments panel). `⌘E` opens the [command palette](25-command-palette.md) as an environment switcher. |
| **Sync** | One chip for Beacon Cloud and GitHub together: `Sync` when everything is up to date, `Sync · ↑3 ↓2` when changes are waiting, or `Sync · 2 problems` with a red dot. Click it for one row per sync system with its state, a plain sentence, and the fix. See [Cloud accounts](16-cloud-accounts.md#the-sync-chip) and [Sync with GitHub](24-sync-with-github.md). |
| **Account control** | Your avatar and name, or a `Sign in` button when signed out. See [Cloud accounts](16-cloud-accounts.md). |

The request/response layout toggle and the theme cycle are in the **View** menu (**Toggle Side-by-Side / Stacked Layout**, **Cycle Theme (System / Dark / Light)**) and in the [command palette](25-command-palette.md) (`Toggle layout`, `Cycle theme`).

## The Activity Rail

Open **Customize sidebar** to pin, reorder or hide destinations. Use **All tools** to reach hidden tools. Star a saved request and open it again from **Favorites**, or use **Recent items**.

The narrow icon bar on the far left toggles the Peek panel between views. The active item shows an accent bar on its left edge.

| Icon | Opens | Shortcut |
|---|---|---|
| Folder | **Collections** — saved requests grouped into collections and folders | `⌘1` |
| Clock | **History** — every request you have sent, newest first | `⌘2` |
| Globe | **Environments** — named sets of `{{variables}}` you switch between | `⌘3` |
| Dot in a circle | **Record traffic** — capture your app's requests and save them as a collection; opens as a tab, with a dot while recording ([Record traffic](27-record-traffic.md)) | — |
| Workflow | **Flows** — chain requests visually on a canvas | `⌘4` |
| Plug | **Connections** — the mock server and WebSocket tools | `⌘5` |
| Gauge | **Monitors** — run a request on a schedule and track its health | — |
| Zap | **Load Tests** — fire a request many times concurrently | — |
| Activity | **Activity** — everything that ran, newest first; opens as a tab ([Activity](26-activity.md)) | — |
| Cookie | **Cookies** — the per-domain cookie jar | — |
| Gear (bottom) | **Settings** — SSL, timeouts, proxy, theme, and preferences | `⌘6` |

> **Note:** When an update is available, an accent dot appears on the **Settings** gear and its tooltip changes to `Settings — Beacon <version> available`.

The **Connections** view (`⌘5`) is a small launcher with two rows — `Mock Server` and `WebSocket` — each of which opens its tool in the Workbench. See [Mock, WebSocket, and monitors](15-mock-websocket-monitors.md).

## The Peek panel

The Peek panel is the slide-out sidebar the Activity Rail controls. It can be **pinned (docked)** or **unpinned (floating)**:

- **Pinned** — docked inline; it pushes the Workbench to the right, stays open, and is not dismissed by clicking away or pressing `Esc`.
- **Unpinned** — floats as an overlay over the Workbench; clicking outside it or pressing `Esc` closes it.

Toggle the mode with the **Pin** button in each panel's header (tooltip `Pin panel open` / `Unpin panel`). Drag the panel's right edge to resize it (220–560px). There is no dedicated close button — toggle a panel with its rail icon, `Esc`, or by clicking away when floating.

> **Note:** The **Settings** and **Cookies** views open as full-screen modals rather than as Peek panels.

## The Omnibox

The single bar above the request panes is the URL input and method selector. It changes behavior based on what you type — a URL, a `{{` variable, a pasted `curl` command, or a search. A `>` typed as the first character opens the [command palette](25-command-palette.md) on its actions. Full details are in [Sending requests](03-sending-requests.md).

## Tabs and the Workbench

The Workbench holds your open tabs and the request/response panes.

**Tab kinds.** A request tab shows the first three letters of its method (`GET`, `POS`, `DEL`), colored by method. Other tab kinds — environment, collection, flow, monitor, load test, mock, WebSocket — show an icon instead.

**Opening tabs.** Click the **+** at the end of the strip (or press `⌘T`) for a new empty request. Click a saved request, environment, or flow to open it. Entity tabs reuse an existing tab if the same entity is already open.

**Managing tabs:**

- **Close** — hover and click the **×**, middle-click the tab, or press `⌘W` for the active one. If the request has unsaved changes, Beacon asks first: **Save** (a request that has never been saved opens the Save dialog), **Don't Save**, or **Cancel**. Closing several tabs from the context menu asks about each edited one in turn.
- **Reorder** — drag a tab along the strip.
- **Rename** — double-click a tab's title, type, and press Enter.
- **Pin** — pinned tabs show a pin icon; clicking **×** on a pinned tab unpins it rather than closing it.
- **Context menu** — right-click a tab for `Close Tab`, `Close Tabs to the Right`, `Close Tabs to the Left`, `Close All Other Tabs`, and `Close All Tabs`.

**Reopening Beacon.** Beacon comes back exactly as you left it: the same tabs, in the same order, with the same tab active, and every unsaved edit to a request still in place, even after a crash. Unsaved edits stay drafts: they change the saved request only when you save. Responses aren't kept, so send again to see one. A blank new request opens at launch only when nothing else is open. gRPC and Socket.IO tabs reopen at their last saved state.

> **Note:** A tab with unsaved changes shows a small pulsing accent dot in place of its close button. See [Sending requests](03-sending-requests.md#sending-cancelling-saving) for saving.

**Focus and split.** Press `⌘\` to cycle Workbench focus: both panes → response only → request only → both. Drag the divider between the request and response panes to resize the split (20–80%); Beacon remembers the split separately for the side-by-side and stacked layouts. **View → Toggle Side-by-Side / Stacked Layout** (or `Toggle layout` in the command palette) switches between side-by-side and stacked arrangements.

**Requests with no body.** When a request's body is `none` (most GETs), the request side folds into a slim summary — a narrow column side by side, a short strip when stacked — listing `Params`, `Headers`, `Auth`, `Body none` `Scripts`, `Settings` and `Docs`, so the response gets the room. Click any line to open that tab, or the expand button at the top of the summary. While expanded, the collapse button at the right end of the request tabs folds it back. Dragging the divider on a no-body request keeps your width for that layout, and no-body requests stop folding until you press collapse again. With no tab open, the Workbench shows `No tab open — Press ⌘T for a new request, or open one from the sidebar.`

## Workspaces

A workspace is a named container that scopes its own collections. Switch, create, rename, and delete workspaces from the Workspace section of the Toolbar's workspace / environment pill. Deleting a workspace prompts you to either move its collections to another workspace or delete them; you cannot delete the last remaining workspace.

## The Status strip

The bottom bar shows a status dot on the left — `Sending…` (yellow) while a request is in flight, `Ready` (green) otherwise, and the status code plus duration after a response returns. The right side shows a compact hint row: `⌘↵ Send`, `⌘K Commands`, `⌘P Open`, `⌘\ Focus`, `⌘E Env`, `⌘/ Keys`.

---

**See also:** [Getting started](01-getting-started.md) · [Sending requests](03-sending-requests.md) · [Settings](18-settings.md) · [Keyboard shortcuts](19-keyboard-shortcuts.md)
