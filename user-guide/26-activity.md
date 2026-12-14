# Activity

*Everything that ran, newest first, in one list.*

- [Opening it](#opening-it)
- [What it shows](#what-it-shows)
- [Filtering](#filtering)
- [Opening a run](#opening-a-run)

## Opening it

Click **Activity** in the Test group of the left rail, or press `⌘K` and choose **Open Activity**. It opens as a tab.

## What it shows

One row for every stored run:

| Kind | Where it comes from |
|---|---|
| Requests | Requests you, or an AI client through MCP, sent (your History) |
| Collection runs | Collection Runner runs of the collections in the current workspace |
| Flows | Flow runs |
| Monitors | Every monitor check |
| Load tests | Load-test runs |

Rows are grouped by day (Today, Yesterday, then dates). Each shows the name, a verdict, how long it took, its start time and a one-line summary such as `3/4 tests · 4 requests · median 120ms` or `Down · 503 · 80ms`. Runs started by an AI client are marked **AI**, and monitor checks **Scheduled**.

Verdicts:
- **PASS / FAIL**: collection runs and flows by their tests, monitors by whether the check was down, load tests by their thresholds, and a single request by its status (an error or a 4xx/5xx is a FAIL).
- **Not judged**: a run with no tests or thresholds, or one that stopped with an error before it could be judged — as on the run's own screen.
- **Cancelled** and **Running**.

Above the list, the tiles count the runs in the selected range and give the pass rate: passed runs as a share of passed and failed ones.

## Filtering

- **Range**: Today, 7 days (the default), 30 days or All time.
- **Kind chips**: turn a kind on or off.
- **Failures only**: just the FAILs. The tiles keep counting everything, so the pass rate does not change.
- **Started by**: Anyone, You, AI or Scheduled.

Up to 100 rows load at a time; **Load more** fetches the next ones. The reload button picks up runs that finished since.

## Opening a run

Click a row, or move to it with the arrow keys (`Home` and `End` jump to the ends) and press `Enter`. It opens where that run lives:

- a request reopens as a request tab, as it does from History;
- a collection run opens the Collection Runner on that run;
- a flow run opens the flow on its Run view, showing that run;
- a monitor check opens the monitor on that check;
- a load test opens its results on that run.

If the flow, monitor or collection was deleted, or the collection is in another workspace, Activity says so instead.

Nothing new is stored for Activity: it reads the runs each feature already keeps, which follow those features' own limits (for example the newest 200 History entries and 1,000 checks per monitor).
