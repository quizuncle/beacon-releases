# Load testing

*Firing a request many times concurrently to measure latency and throughput, with load profiles, pass/fail thresholds that can stop a run early, baselines, live charts, run comparison and exportable reports — from the app, the command line or an AI client.*

**In this chapter**
- [What load testing does](#what-load-testing-does)
- [Creating a load test](#creating-a-load-test)
- [The load-test workbench](#the-load-test-workbench)
- [Load shape: constant or stages](#load-shape-constant-or-stages)
- [Thresholds and verdicts](#thresholds-and-verdicts)
- [Stopping a run early](#stopping-a-run-early)
- [Running and charts](#running-and-charts)
- [Runs, baselines and comparison](#runs-baselines-and-comparison)
- [Captured samples](#captured-samples)
- [Exporting a run report](#exporting-a-run-report)
- [Running load tests outside the app](#running-load-tests-outside-the-app)

## What load testing does

A load test fires one request repeatedly across many parallel virtual users and measures how the target responds under load. Open the **Load Tests** panel from the Activity Rail.

> **Note:** Load tests send only the request's URL, headers, and body. Pre-request and test scripts do **not** run, and OAuth tokens are **not** refreshed. If the body is binary or has a file field, the body is not sent.

## Creating a load test

Click the **+** in the Load Tests panel to open **New Load Test**:

| Setting | What it does |
|---|---|
| **Request** | The current tab, or any saved request. |
| **Name** | Optional; defaults to the request name. |
| **Environment** | The active environment or a specific one. |
| **Concurrency (VUs)** | Virtual users firing in parallel (`1`–`500`). |
| **Mode** | `Duration` (run for N seconds) or `Request count` (stop after N requests). |
| **Duration (seconds)** / **Total requests** | The stop condition for the chosen mode. |
| **Ramp-up (seconds)** | Stagger the virtual users' starts over this many seconds instead of all at once. |
| **Capture request/response** | `All requests`, `Errors only`, or `Off` — how many samples to store (locally, never synced). |
| **Max captured** | Cap on stored samples per run (`0` = unlimited); errors are kept preferentially, and each body is capped at 64 KB. |

Click **Create load test**. Thresholds are added afterwards, in the workbench. Each config row in the list shows a summary (`<target> · <N> VUs · <duration or count>`) and a green or red dot for its latest run's verdict; **Play** (open) and **Delete** appear on hover.

## The load-test workbench

Opening a config opens it as a **workbench** tab, laid out like a request tab:

- **Config panel** (left) — every setting from the create form, editable in place under three tabs: **Profile** (request, environment, and the load shape — VUs, mode, duration or count and ramp-up, or a list of stages), **Thresholds** (including **Stop early**), and **Capture**. Edits save automatically; there is no Save button. The panel is locked while a run is live (`Stop the run to edit.`). On a narrow window it folds behind the sliders button next to the title.
- **Run bar** (top) — the method and resolved URL that will be fired (query values shown as `…`), chips summarising the load shape (VUs, duration or count and ramp-up, or for stages `3 stages · 1m 30s · peak 50 VUs`) and the number of thresholds, and one **Run** button that becomes **Stop** while the run is live.
- **Verdict banner** — PASS or FAIL for the run being shown (see below).
- **Results tabs** — **Charts**, **Requests** (captured samples) and **Compare**, with an **Export…** menu at the right for the finished run shown.
- **Runs drawer** (bottom) — every kept run of this config, with a trend ribbon; collapse it with **Collapse**.

If you change the config after opening a past run, a note says **Edited since this run** — the results on screen used the earlier settings. Rotating a token or a secret variable does not count as an edit: the comparison ignores auth credential values and secret variable values, but not a change of auth type or of which variable is used.

## Load shape: constant or stages

**Load shape** on the Profile tab chooses how many virtual users run over time:

- **Constant** — the settings from the create form: a fixed number of VUs, for a duration or a request count, with an optional ramp-up.
- **Stages** — a profile you define, for ramps, holds, spikes and cool-downs. Each stage has a **duration** (seconds) and a **target** (VUs). Within a stage the number of VUs moves in a straight line from the previous stage's target (0 before the first stage) to this stage's target; a stage with a 0-second duration jumps straight to its target. The run lasts the sum of the stage durations.

Switching to Stages starts you with a ramp up / hold / ramp down profile based on your current settings. **Add stage** adds a row (up to 10), and the **×** on a row removes it (the last one stays). A small chart under the rows previews the profile. Targets are capped at 500 VUs. A profile cannot run if its stages add up to 0 seconds or every target is 0; the editor says why, and **Run** shows the same message.

When stages are on, the Constant settings are ignored but kept, so switching back restores them.

With stages, Beacon starts as many virtual users as the highest target and lets only as many fire as the current stage asks for. When a stage lowers the target, requests already in flight are allowed to finish rather than being cut off, so **Active VUs** can trail the target for a moment.

## Thresholds and verdicts

On the **Thresholds** tab, **Add threshold** adds a rule such as `p95 latency < 300 ms`. Each rule is a metric, an operator (`<`, `<=`, `>`, `>=`) and a value:

| Metric | Unit | Default when chosen |
|---|---|---|
| **p50 / p95 / p99 latency**, **Average latency**, **Max latency** | ms | `300` |
| **Network error rate** — requests that got no HTTP response (connection failures, timeouts) | % | `1` |
| **HTTP error rate (≥ 400)** — responses with a 4xx or 5xx status | % | `1` |
| **Throughput (RPS)** | req/s | `100` |

Choosing a different metric for a row resets its value to that metric's default. A row with no value is flagged **Enter a value** and is ignored until you fill it in.

When a run **completes** (or is stopped early — see below), it is judged against the thresholds as they were when it started: every rule must hold for **PASS**, and any broken rule makes it **FAIL**. The banner lists each failing rule with the measured value (for example `p95 latency 412ms — needs < 300ms`) and how many rules passed. A run that sent no requests fails every rule (`no requests`). Cancelled or errored runs, and runs with no thresholds, are **Not judged**, with the reason. If you have changed the thresholds since, the banner adds **Judged against the thresholds at run time** — a verdict never changes after the run.

## Stopping a run early

Tick **Stop early** on a threshold to stop the run as soon as that rule fails, instead of hammering a broken service to the end. The rule is checked every half second against the run so far — after a warm-up, so a cold start cannot stop the run. Set the warm-up in **Warm-up before stopping early (seconds)**, which appears under the rules once any of them has Stop early ticked; leave it empty for the default of `10`.

A check is skipped while no requests have completed yet, and whenever no new request has completed since the previous check, so a target that has not answered yet is not judged on stale numbers. Pressing **Stop** yourself is never treated as an early stop: the run is simply cancelled and not judged.

A run stopped this way is always a **FAIL**. The banner leads with `Stopped early:` and the rule that stopped it, and the Runs drawer shows **FAIL stopped early**. Because it ran only part of its profile, it cannot be compared with other runs or set as the baseline, and it is not plotted on the trend ribbon.

A warm-up other than the default 10 seconds counts as a setting while at least one rule has Stop early ticked: changing it, or clearing the last Stop early on such a test, makes later runs "different settings" from earlier ones. With Stop early off everywhere, or with the default warm-up, the warm-up never affects comparisons.

## Running and charts

Press **Run** (or **Stop** to cancel mid-run). Only one run can be live at a time. While it runs, the Charts tab shows `Running… N active VUs · Xs elapsed`.

**Stat tiles** show `Total`, `RPS`, `Net errors` (network error rate), `Avg`, `p50`, `p95`, `p99`, `Min`, and `Max` (Min/Max fill in when the run finishes). A **status codes** bar breaks down responses by code — HTTP errors (4xx/5xx) show up here and in the HTTP error rate threshold. The charts track **latency over time** (avg/p50/p95/p99, with each latency threshold drawn as a dashed line — a past run shows the thresholds it was judged against), **throughput (RPS)**, **concurrency (active VUs)**, **errors per second** (network errors), and a **latency distribution** histogram. A finished run also shows **captured request latency** (one dot per captured request, errors in red) and the **slowest captured requests** — click one to open it in the Requests tab.

## Runs, baselines and comparison

The **Runs** drawer lists every kept run (the newest 50, plus the baseline) with its start time, verdict or state, RPS, p95, network errors and a **vs baseline** column. **Open** shows a finished run; it is disabled while a run is live and for runs with no results.

**Set as baseline** pins one completed run that later runs are measured against (a run that was stopped early cannot be the baseline). The vs baseline column shows each run's p95, RPS and network-error change from it — but only when both runs used the same settings (request, environment, VUs, mode, duration or count, ramp-up, stages, and the early-stop warm-up). Otherwise it reads **different settings**; hover it to see which. Threshold changes do not count.

The **trend ribbon** above the table plots one dot per completed run, oldest to newest, for **p95**, **RPS** or **Network error %**: green for PASS, red for FAIL, the baseline ringed, runs with different settings hollow, and the matching threshold as a line. Click a dot to open that run.

Tick the **Compare** box on exactly two completed runs to open the **Compare** tab: delta tiles — **RPS**, **p95**, **Avg**, and **Network error rate** — each flagged improved or regressed, plus an overlaid A-vs-B latency chart. Use it to confirm a change actually made the endpoint faster.

A global **Run history** entry (the clock icon in the list panel) shows a table of every run across all configs, each with its verdict dot.

## Captured samples

If capture was on, the **Requests** tab lists individual captured requests with `#`, status, method, URL, latency, size, and error, filterable to `All` or `Errors only` and paginated with **Load more**. Click a row for full request and response detail (bodies over 64 KB show a `truncated` badge).

Capture semantics: `Off` stores nothing; `Errors only` keeps just failures up to the cap; `All` keeps every request in completion order up to the cap, then stops. On a long run, use `Errors only` to be sure failures are captured.

> **Note:** Everything about load tests — configs, runs, and captured samples — is stored locally on this device and is never synced.

## Exporting a run report

Click **Export…** in the results header (or **Export** on a row of the Runs drawer) and choose **JSON report**, **JUnit XML** or **HTML report** to save a report of that run — the same three formats the [Collection runner](12-collection-runner.md#exporting-a-run-report) exports. A running run cannot be exported yet.

The report has one entry for the run (the load profile, latency figures, status codes, method and URL) and one test per threshold, with the measured value against the rule. A failed threshold is a failed test in JUnit, so a CI dashboard shows it as one. A run stopped early always exports as failing, naming the rule that stopped it; a cancelled run exports as skipped.

The report carries only the redacted URL (query values as `…`, no `user:password@`), the method, the figures and the threshold results — never headers, bodies or captured samples.

## Running load tests outside the app

**In a bundle.** When you export a bundle (Collections header → **Export**), tick **Load tests** to include the load tests whose request is a saved request in one of the collections you selected. A load test built on a copied request (the current tab) is left out, and the dialog says how many — that copy was never checked for secrets. Runs, samples and the baseline never travel. When someone imports the bundle, each load test is linked to the imported copy of its request and to the environment of the same name; if that environment is not in the bundle, the load test imports without one and the import summary says so.

**From the command line.** `beacon loadtest <bundle.json> --name <name>` runs one of the bundle's load tests headlessly and exits `0` (passed or not judged), `1` (failed or stopped early) or `2` (could not run). See [Command line and CI → Running a load test](20-cli.md#running-a-load-test).

**From an AI client.** With [MCP / AI access](21-mcp-ai-access.md#load-tests) on, an AI client can list your saved load tests and run one, for at most five minutes. It runs through the same path as pressing **Run** — the run is stored, judged and listed in the Runs drawer like one of yours (the live charts show only runs you start here).

Only one run of a load test can be live at a time, wherever it was started. If an AI client is already running it, **Run** shows `This load test is already running.`

---

**See also:** [Collection runner](12-collection-runner.md) · [Flows](13-flows.md) · [Sending requests](03-sending-requests.md)
