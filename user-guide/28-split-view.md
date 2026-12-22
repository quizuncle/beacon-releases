# Split view

*Two requests side by side, or one request compared across two environments.*

**In this chapter**
- [Opening a split](#opening-a-split)
- [Two requests side by side](#two-requests-side-by-side)
- [Compare in two environments](#compare-in-two-environments)
- [Highlight differences and Scroll together](#highlight-differences-and-scroll-together)
- [Comparison rules and frozen baselines](#comparison-rules-and-frozen-baselines)
- [Moving between panes](#moving-between-panes)
- [Closing a split](#closing-a-split)
- [What split view does not do](#what-split-view-does-not-do)

## Opening a split

Split view shows two request tabs in the workbench at once. Each pane is a full request tab: its own URL bar, Send button, request settings and response. Open it any of these ways:

- **⌘-click a tab**. The tab you click opens to the right of the one you are on. With the tab focused from the keyboard, **⌘↵** does the same.
- **Drag a tab** onto the right third of the workbench. An "Open to the side" outline shows where it will land.
- **Right-click a tab** and choose **Open to the Side** or **Compare in Two Environments**.
- From the [command palette](25-command-palette.md): **Open to the side** pairs the current request with the nearest request tab next to it; **Compare in two environments** splits the current request against itself.

Only request tabs can sit in a pane. Clicking a Flow, Runner, Environment or other non-request tab shows it full width as usual; click either pane's tab again and the split comes back.

## Two requests side by side

Each pane works exactly like a single request tab. Its Params, Headers, Body and other tabs are its own, so opening Headers on the left leaves the right pane where it was. Inside a pane the request sits above its response. A request with no body folds into the summary strip, just as it does in the stacked layout, and dragging the divider in one pane moves it in both.

The pane you last clicked or typed in is the **focused pane**: it has an accent line along its top, and its tab is the highlighted tab in the tab bar. The other pane's tab gets a muted underline.

Opening another request tab while a split is showing puts it in the focused pane.

## Compare in two environments

**Compare in Two Environments** shows the same request in both panes, titled "*name* in two environments". Each pane has an environment picker under its URL bar:

- The left pane starts on the **Active environment** — whatever the top bar's environment picker is set to.
- The right pane starts on the first other environment you have.

Picking an environment in a pane affects only that pane. The global environment in the top bar does not change. The URL preview under each URL bar shows where that pane will send.

In compare mode both panes show the response only, since the request is the same on both sides. Edit the request from the left pane's URL bar, or close the split to edit it in full.

**Send both** sends both panes at once, each with its own environment. **⌘↵** sends only the focused pane. If a script sets an environment variable, the change goes to the environment that pane sent with.

[History](17-history-and-cookies.md) records which environment each send used, and shows its name next to the entry.

## Highlight differences and Scroll together

With **Highlight differences** on and both responses in JSON, each pane shows its response body as lines, and every line whose value differs from the other side is tinted. The bar along the bottom counts them, for example "3 fields differ." A field present on only one side counts as a difference.

Highlighting is on when you open a compare and off for two different requests. Turn it off to get the full response viewer back in both panes, with headers, tests, cookies and the other response tabs.

**Scroll together** keeps the two highlighted bodies at the same scroll position. It is available only while highlighting is on.

## Comparison rules and frozen baselines

With two JSON responses, open **Comparison rules**. Enter comma-separated paths like `timestamp, items[*].id, *.traceId` to ignore a field, a field on every array item or a key anywhere in the response. Set an absolute numeric tolerance to allow small differences. Ignoring array order sorts items for comparison and preserves duplicates.

**Save rules** remembers the settings locally for the saved request on the left. **Freeze left as baseline** holds the current left body for comparison while you resend. Highlighting stays on until you select **Use live left response**. The frozen body lasts only for this split.

When the left request has JSON examples, choose one under **Saved baseline** to compare that body against the right response. **Send both** still sends both requests. Choose **Use live left response** to return to the latest results.

## Moving between panes

| Shortcut | What it does |
|---|---|
| `⌘⌥←` | Focus the left pane and its URL bar |
| `⌘⌥→` | Focus the right pane and its URL bar |
| `⌘↵` | Send the focused pane |
| `⌘S` | Save the focused pane's request |
| `⌘W` | Close the focused pane's tab. In a compare, close the focused pane and keep the tab |

The palette also has **Focus left pane** and **Focus right pane**.

## Closing a split

- The **×** at the right of the split bar closes the split and keeps the focused pane's tab.
- The **×** in a pane's environment row closes that pane and keeps the other one.
- Closing either pane's tab ends the split, and the other pane's tab becomes the active tab.

## What split view does not do

- It shows at most two panes.
- Only request tabs can be split. Flows, the Runner, load tests and other tabs always show full width.
- **Run with data** opens over the whole workbench and uses the global environment, not a pane's environment.
- In a compare, **Watch** and pinned baselines belong to the request, not to a pane. Start Watch from a single pane.
