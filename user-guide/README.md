# Beacon User Guide

Beacon is a keyboard-first, local-first desktop API client — a Postman alternative for composing, sending, and testing HTTP and WebSocket requests. Everything you create lives in a local SQLite database on your machine, and none of your work leaves your computer unless you turn on Cloud Sync. (Beacon does report anonymous usage data about the app itself — counts, versions, scrubbed error messages, never your requests. It is on by default, can be switched off, and is fully described in [Settings → Privacy](18-settings.md#privacy).) This guide covers the app end to end, from your first request to advanced flows, load tests, and cloud accounts.

## Feature map

### Getting oriented
| Chapter | What it covers |
|---|---|
| [Getting started](01-getting-started.md) | Installing Beacon, first launch, and your first request |
| [Interface tour](02-interface-tour.md) | The window anatomy: Toolbar, Omnibox, Activity Rail, Peek panel, tabs, and Status strip |
| [Command palette](25-command-palette.md) | `⌘K`: find any request, collection, flow, environment or setting, and run any action |
| [Activity](26-activity.md) | One list of everything that ran: requests, collection runs, flows, monitor checks and load tests, with verdicts and filters |

### Building requests
| Chapter | What it covers |
|---|---|
| [Sending requests](03-sending-requests.md) | The Omnibox, methods, and sending a request |
| [Request body](04-request-body.md) | JSON, form-data, urlencoded, and raw bodies |
| [Params and headers](05-params-and-headers.md) | Query parameters and request headers |
| [Authorization](06-authorization.md) | Bearer, Basic, API Key, and other auth types |
| [Variables and environments](07-variables-and-environments.md) | `{{variables}}`, environments, and globals |
| [Scripts and tests](08-scripts-and-tests.md) | Pre-request scripts, test scripts, and the `pm` object |
| [Retries and network speed](29-retries-and-throttling.md) | Retrying flaky calls with backoff, simulating a slow or offline network, and collection defaults |

### Working with responses
| Chapter | What it covers |
|---|---|
| [Responses](09-responses.md) | Reading status, body, headers, cookies, and tests |
| [Living Response](10-living-response.md) | The live, evolving response view |
| [Streaming responses](30-streaming-responses.md) | Watching Server-Sent Events and NDJSON arrive live, Stop, and the assembled text |
| [Split view](28-split-view.md) | Two requests side by side, or one request compared across two environments |

### Organizing
| Chapter | What it covers |
|---|---|
| [Collections](11-collections.md) | Grouping saved requests into collections and folders |
| [History and cookies](17-history-and-cookies.md) | Request history and the cookie jar |

### Advanced
| Chapter | What it covers |
|---|---|
| [Collection runner](12-collection-runner.md) | Running a whole collection in sequence |
| [Flows](13-flows.md) | Chaining requests visually on a canvas |
| [Load testing](14-load-testing.md) | Firing a request concurrently to measure latency and throughput — load profiles, thresholds, stopping early, exporting reports |
| [Mock, WebSocket, and monitors](15-mock-websocket-monitors.md) | Local mock server, WebSocket client, and scheduled monitors |
| [gRPC requests](31-grpc.md) | Calling unary and server-streaming gRPC methods from `.proto` files or server reflection, with metadata, auth, tests and saved requests |
| [Command line and CI](20-cli.md) | The `beacon` command: running a bundle's collections, flows and load tests headlessly, with reports and exit codes |
| [MCP / AI access](21-mcp-ai-access.md) | Letting an AI assistant read your collections and send requests through Beacon — what it can do, the redaction promise, and headless use |
| [Record traffic](27-record-traffic.md) | Capturing your app's requests through a local listener or a HAR file and saving them as a collection, with credentials turned into secret variables |
| [Importing OpenAPI specs](22-openapi-import.md) | Turning a spec into a collection, re-syncing it without losing your edits, and the badges |
| [Run with data](23-run-with-data.md) | Running one request once per row of a CSV or JSON file, re-running failed rows, and exporting results |

### Cloud
| Chapter | What it covers |
|---|---|
| [Cloud accounts](16-cloud-accounts.md) | Signing in, Cloud Sync, and encryption passphrases |
| [Sync with GitHub](24-sync-with-github.md) | Keeping collections in your own GitHub repo, sharing with a team, resolving clashes, and moving off Beacon Cloud |

### Reference
| Chapter | What it covers |
|---|---|
| [Settings](18-settings.md) | Every setting across all eight tabs, the privacy disclosure, sending feedback, and the in-app updater |
| [Keyboard shortcuts](19-keyboard-shortcuts.md) | The complete shortcut reference |

## Find it fast

| I want to… | Go to |
|---|---|
| Install Beacon and send my first request | [Getting started](01-getting-started.md) |
| Learn what every part of the window does | [Interface tour](02-interface-tour.md) |
| Send a POST request with a JSON body | [Request body](04-request-body.md) |
| Add an auth token to a request | [Authorization](06-authorization.md) |
| Reuse a base URL or token across requests | [Variables and environments](07-variables-and-environments.md) |
| Write a test that checks the response | [Scripts and tests](08-scripts-and-tests.md) |
| Find a request I sent earlier | [History and cookies](17-history-and-cookies.md) |
| Run every request in a collection at once | [Collection runner](12-collection-runner.md) |
| Get a run's results into CI, or onto a ticket | [Collection runner → Exporting a run report](12-collection-runner.md#exporting-a-run-report) |
| Run my collections from a terminal or a build | [Command line and CI](20-cli.md) |
| Fail a build when a load test regresses | [Command line and CI → Running a load test](20-cli.md#running-a-load-test) |
| Stop a load test as soon as it fails | [Load testing → Stopping a run early](14-load-testing.md#stopping-a-run-early) |
| Let an AI run one of my load tests | [MCP / AI access → Load tests](21-mcp-ai-access.md#load-tests) |
| Let an AI assistant read my collections and send requests | [MCP / AI access](21-mcp-ai-access.md) |
| See exactly what an AI client can and can't do in Beacon | [MCP / AI access → What an AI client can and cannot do](21-mcp-ai-access.md#what-an-ai-client-can-and-cannot-do) |
| Use Beacon's AI tools in CI without the app running | [MCP / AI access → Headless and CI use](21-mcp-ai-access.md#headless-and-ci-use) |
| Import an OpenAPI spec and keep it in sync | [Importing OpenAPI specs](22-openapi-import.md) |
| Run one request for every row of a CSV or JSON file | [Run with data](23-run-with-data.md) |
| Let an AI run a request over many rows | [MCP / AI access → beacon_call with data](21-mcp-ai-access.md#beacon_call-with-data) |
| Stop an AI from changing data in production | [MCP / AI access → Read-only environments](21-mcp-ai-access.md#read-only-environments) |
| Compare a response across two environments | [Split view → Compare in two environments](28-split-view.md#compare-in-two-environments) |
| See two requests side by side | [Split view](28-split-view.md) |
| Chain one request's output into the next | [Flows](13-flows.md) |
| Sync my work across machines | [Cloud accounts](16-cloud-accounts.md) |
| Keep my collections in my own GitHub repo, or share them with a team | [Sync with GitHub](24-sync-with-github.md) |
| Move my data off Beacon Cloud to GitHub | [Sync with GitHub → Copy or move from Beacon Cloud](24-sync-with-github.md#copy-or-move-from-beacon-cloud) |
| Change the timeout, proxy, or theme | [Settings](18-settings.md) |
| Know what Beacon reports about itself | [Settings → Privacy](18-settings.md#privacy) |
| Send feedback or report a problem | [Settings → Sending feedback](18-settings.md#sending-feedback) |
| See every keyboard shortcut | [Keyboard shortcuts](19-keyboard-shortcuts.md) |

## Conventions used in this guide

- Keyboard shortcuts are written with `⌘` (for example `⌘↵`).
- Exact UI labels — button text, tooltips, menu items, field placeholders, and setting names — are shown in `code font`.
- This guide is text-only. The UI evolves, so layouts are described in words rather than screenshots.
