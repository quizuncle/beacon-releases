# Command palette

*One keyboard-first box that finds anything in Beacon and runs any command.*

- [Opening it](#opening-it)
- [What it searches](#what-it-searches)
- [Typing and picking](#typing-and-picking)
- [Scopes and prefixes](#scopes-and-prefixes)
- [Actions](#actions)

## Opening it

| How | Opens on |
|---|---|
| `⌘K` | Everything. Press `⌘K` again to close it. |
| `⌘P` | **Go to**: requests, folders, collections, flows, environments, monitors, load tests and history, without the actions |
| `⌘E` | **Environments**, as an environment switcher |
| Type `>` into the URL bar | **Actions**, with anything after the `>` as the search |

The palette opens over whatever tab you are on, including environment, flow and collection tabs that have no URL bar. When it closes, the keyboard focus goes back to where it was.

Inside a code editor (a JSON body or a script), `⌘K` stays with the editor, where it starts two-key commands such as `⌘K ⌘C`. Click outside the editor first.

## What it searches

- **Requests**, with their method and their `Collection / Folder` path. A request's URL is searched too (its first 256 characters, as for every field).
- **Folders** (opening one reveals it in the Collections panel) and **collections** (opening one opens its settings tab).
- **Flows**, **monitors** and **load tests**, each opened in its tab.
- **Environments**. Picking one makes it the active environment; the active one is marked `Active`, and **No environment** clears it.
- **History**, newest first, one row per method and URL.
- **Settings sections**, such as `Settings: Appearance`.
- **Actions**: see below.

## Typing and picking

Matching is fuzzy: the letters you type must appear in order, but not next to each other, so `crch` finds *Create charge* (C and r from the first word, c and h from the second). Matches at the start of words and runs of consecutive letters rank higher, and the matched letters are highlighted. Separate words can match different parts of a row: `payments create` finds *Create charge* in the *Payments* collection.

Results are grouped (Actions, Requests, Folders, Collections, …), and the group with the best match comes first. With nothing typed, the palette shows the items you picked most recently, then the list of actions.

| Key | Does |
|---|---|
| `↑` `↓` | Move the highlight (wraps around) |
| `↵` | Open or run the highlighted row |
| `Tab` / `⇧Tab` | Change scope |
| `⌫` on an empty search | Clear the scope |
| `Esc` | Close |

## Scopes and prefixes

A scope narrows the palette to one kind of item and shows as a chip next to the search. Type one of these as the first character to jump to a scope:

| Prefix | Scope |
|---|---|
| `>` | Actions (and Settings sections) |
| `/` | Requests |
| `#` | Collections and folders |
| `@` | Environments |

`Tab` moves through every scope in turn: All, Actions, Requests, Collections, Environments, Flows, Monitors, Load tests, History, Settings. Click the `×` on the chip, or press `⌫` with an empty search, to go back to All.

## Actions

Every action that has a keyboard shortcut shows it on the right.

- **Requests:** New request, Send request, Save request, Focus URL bar, Close tab, Run with data…, Import cURL… (opens a new request and puts the cursor in the URL bar, ready for a paste).
- **Switch environment…**, **Run collection…**, **Generate docs…** and **Check collection health…** narrow the palette to a list to pick from. You can also type `run` and a collection's name to run it directly; the Collection Runner opens for it. Typing `docs` and a collection's name opens [Publish docs](11-collections.md#publishing-api-docs) for it, and `health` and a name opens its [Health check](11-collections.md#checking-a-collections-health).
- **Import:** Import collection…, Import OpenAPI spec…
- **Appearance:** Switch to light/dark theme, Choose theme…, Toggle layout.
- **Panels and tools:** Show Collections, History, Environments, Flows, Connections, Load Tests, Monitors; Open Settings, Cookie Jar, Mock Server, WebSocket, [Activity](26-activity.md), [Record traffic](27-record-traffic.md); Edit global variables; [Compare environments](07-variables-and-environments.md#comparing-two-environments).
- **Other:** Cycle focus, Show keyboard shortcuts, Send feedback, About Beacon.

---

**See also:** [Keyboard shortcuts](19-keyboard-shortcuts.md) · [Interface tour](02-interface-tour.md) · [Sending requests](03-sending-requests.md)
