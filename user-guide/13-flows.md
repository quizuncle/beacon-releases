# Flows

*Chaining requests visually on a canvas — one response feeds the next, with conditions, extraction, and scripts.*

**In this chapter**
- [What a flow is](#what-a-flow-is)
- [Creating and editing flows](#creating-and-editing-flows)
- [The canvas](#the-canvas)
- [Node types](#node-types)
- [Running a flow](#running-a-flow)
- [Run history](#run-history)
- [Exporting a run report](#exporting-a-run-report)
- [Flow variables](#flow-variables)
- [Loops and safety](#loops-and-safety)

## What a flow is

A flow is a visual pipeline of nodes on a canvas, where one node's output can feed the next. Use flows to model multi-step sequences — authenticate, then create a resource, then verify it — without writing a runner script. Open the **Flows** panel from the Activity Rail (`⌘4`).

## Creating and editing flows

Click the **+** in the Flows panel (`Create a new empty flow`) to make a `New Flow`, which opens as a tab already seeded with a **Start** node. Both the flow's name and its canvas autosave as you edit (no Save button). Hover a flow in the list for a trash button to delete it.

## The canvas

The flow opens on a dotted-grid canvas. Add nodes with the **Add node** button (top-left) or by right-clicking the canvas — both list the six addable node types. You can also **drag a saved request from the Collections tree straight onto the canvas** to create a linked Request node.

**Wiring.** Drag from a node's output port to another node's input handle to connect them. The wiring order sets the execution order: when a node fans out to several targets, the first-wired edge's whole downstream chain runs before the next (depth-first).

**Editing.** Selecting a node opens its config panel on the right. `Delete` / `Backspace` removes the selected node or edge — except the Start node, which can't be deleted. Pan and zoom the canvas freely.

## Node types

| Node | What it does | Ports |
|---|---|---|
| **Start** | The single entry point; no config. Exactly one is required. | one output |
| **Request** | Sends an HTTP request — either **Linked** (a saved request) or **Inline** (method, URL, headers, body, auth defined on the node). A `Treat HTTP 4xx/5xx as failure` checkbox controls which port fires. | Success, Failure |
| **Condition** | Branches on a value. Configure a **Source** (`$.json.path`, `status`, `responseTime`, `header:Name`, or `{{var}}`), an **Operator** (`equals`, `notEquals`, `gt`, `lt`, `contains`, `exists`, `regex`), and a **Value**. | True, False |
| **Extract** | Pulls values from the previous response into flow variables. Each row maps a source (`$.token`, `status`, `header:Name`) to a variable name. | one output |
| **Delay** | Pauses for a number of milliseconds (interpolatable, e.g. `{{retryDelay}}`). | one output |
| **Script** | Runs JavaScript between steps, with `pm.flow.get/set`, `pm.flow.lastResponse`, `pm.flow.stop(reason)`, plus `pm.environment` / `pm.globals`. | Success, Error |
| **Input** | Pauses the run and shows a form; the submitted values become flow variables. | one output |

### The Input node

An **Input** node pauses the run and prompts you with a small modal form — useful for a value you can't know until run time (an order ID, an OTP, a one-off token), or a value that depends on an earlier response.

Configure it in the node's **Input** panel: give the form a **Form title**, then add fields with **+ Add field**. Each field has a **Label** (shown in the form), a **Variable** (the flow variable its value is written to), an optional **Default value** (pre-fills the field, and is interpolated so it can reference existing variables), and a **Secret (masked)** toggle that renders the field as a password input.

When the run reaches the node, it pauses and shows the form (`The run is paused until you continue.`). Fill it in and click **Continue** to resume — each value is written to its flow variable and is available downstream as `{{variable}}`. **Cancel** (or `Esc`, or clicking the backdrop) aborts the run as `cancelled`. Press `Enter` to submit.

> **Note:** The values are written only as flow variables for the current run — an Input node never changes your saved environments or globals. Fields left with a blank **Variable** are skipped.

## Running a flow

When the flow has a Start node, a **Run** button appears in its header (`Run the flow from its start node, following the wired path.`). While it runs, a **Stop** button lets you abort; switching away from the tab also aborts.

The run visualizes live: each node's border reflects its phase (running, success, failed, cancelled), traversed edges animate, and a re-visited node shows a `×N` visit counter. Selecting a node that produced a response shows its body and headers in a pane below. A collapsible **Run log** at the bottom lists timestamped, color-coded (info / warn / error) lines and the final `Run <status>`.

## Run history

Every finished run is kept on this computer (never synced): the newest 50 per flow, plus the one you pick as the baseline. Switch to **Run view** to see it.

- **The verdict.** A banner reads **PASS** or **FAIL**. A run fails when a step failed with nothing wired to its failure path, or any test (`pm.test` in a request's scripts) failed on that step's last visit. A failure you wired to a path is *handled* — the flow dealt with it — and does not fail the run. A flow with no tests that runs to the end passes. A run you stopped is not judged. Tests written inside a Script node are not judged.
- **Steps.** Each step the run reached is listed in order with its outcome as a word — passed, failed, handled or stopped — and a line of detail (status and time, the branch a condition took). Select one to see its request and response. A stored run keeps no bodies and no response headers; the pane says so.
- **The runs drawer** lists past runs with their verdict, steps, tests, duration and environment, and a trend chart of duration, median request time or pass rate. **Open** shows a past run in place of the latest one (**Back to this run** returns). Flag a run as the **baseline** and every later run shows its new failures and duration change against it — or *different settings* if the flow's graph or environment changed between them (moving nodes around does not count). Tick two runs to **Compare** them: the tests that newly fail and the tests that were fixed.
- **Nothing secret is kept.** A stored run is masked the same way a report is, when it is saved, including values a script set and replaced during the run. Values in flow variables that are not secrets — an id you extracted, say — are kept as they were sent.

## Exporting a run report

When the run finishes, an **Export** menu appears in the header — the same one the [Collection runner](12-collection-runner.md#exporting-a-run-report) offers: **JSON report**, **JUnit XML**, **HTML report**, and **JSON report with bodies**. The file is saved as `<flow>-run.<ext>`. While you are looking at a past run, the header's menu hides and the past run's own **Export** sits above it; each row of the runs drawer has one too. A past run's report has no bodies.

What differs is what an entry is:

- **One entry per Request node the run executed**, tagged with that node and its type — including one that failed outright, which lands in the report as an error. No other node type produces an entry, so Start, Condition, Extract, Delay, Script, and Input nodes are simply absent.
- A node a loop visited more than once contributes **its last visit** — exactly what the run view shows. The report doesn't invent history the run never kept.
- A flow run counts as **one iteration**, however many times a loop went round; a node's visit number is recorded on its entry instead.
- **Flow variables are never written into a report.** Extract nodes, Input nodes, and `pm.flow.set` routinely park a token or a session id there, and none of those carry your `secret` flag, so Beacon has no way to tell which ones would need masking.

Masking works exactly as it does for the runner: credential headers lose their values, and every variable you marked secret — in an environment, in your globals, or in any collection the run's linked requests came from — comes out as `••••••`.

Your API key is masked wherever it is carried, including under a header or query-parameter name you invented (`X-Company-Token`): each step is masked against the auth *that step* resolved, so a request overriding its collection with its own key is covered too.

Values a script rewrites during the run — in an environment, your globals or a collection — are masked too, both the old value and the new one.

## Flow variables

**Extract** nodes, **Input** nodes, and `pm.flow.set` write **flow variables**, referenced downstream as `{{variable}}`. In interpolation, flow variables take the highest precedence, then environment → collection → global. The run works on deep copies of your environment and global variables, so it has no side effects **unless** a script explicitly calls `pm.environment.set` or `pm.globals.set` — whether that is a **Script** node or a script on one of the requests the flow sends. Only the keys it changed are merged back and persisted. Collection variables are the exception: a run can set one and later steps using that same collection see the new value, but the write is dropped when the run ends.

> **Note:** A linked **Request** node sends the saved request through the same path the [Collection runner](12-collection-runner.md) uses, so its collection's and its own pre-request and test scripts **do** run — subject to that collection's [script trust gate](11-collections.md#the-script-trust-gate), exactly as in a collection run. A **Script** node is for logic that belongs *between* steps rather than to one request; note that it runs with no collection in scope, so `pm.collectionVariables.set` inside one writes to nothing.

## Loops and safety

Cyclic wiring is allowed and safe: a node can be visited up to a maximum (100 by default). Exceeding it fails the run with `Loop cap exceeded on "<node>" (N visits)`, so a runaway loop stops on its own. A Script node can end a run cleanly at any point with `pm.flow.stop("reason")`.

---

**See also:** [Collection runner](12-collection-runner.md) · [Scripts and tests](08-scripts-and-tests.md) · [Variables and environments](07-variables-and-environments.md)
