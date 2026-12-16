# Retries and network speed

*Retry a flaky call with backoff, and see how a request behaves on a slow or offline network.*

**In this chapter**
- [The Settings tab](#the-settings-tab)
- [Retries](#retries)
- [Network speed](#network-speed)
- [Collection defaults](#collection-defaults)
- [Seeing every attempt](#seeing-every-attempt)
- [Where the settings apply](#where-the-settings-apply)

## The Settings tab

Every request has a **Settings** tab next to Scripts. It has two sections, **Retries** and **Network speed**. A green dot on the tab means the request has its own settings instead of following its collection's.

## Retries

"Try up to **N** times when the answer is" sets the total number of tries, the first one included, from 1 to 10. 1 means no retries. Pick which answers count as worth another try:

- **5xx**: any server error.
- **429 Too Many Requests**: rate limiting.
- **Network error**: the connection was refused or reset, or the host did not resolve.
- **Timeout**: the request ran past the timeout in Settings.

A cancelled request and a certificate error are never retried.

**Wait Fixed / Doubling, starting at N ms** sets the pause between tries. Fixed waits the same time each time. Doubling waits twice as long each time (500 ms, 1 s, 2 s, …), up to 60 s.

**Follow the server's Retry-After header** waits as long as the server asks instead, when its answer carries `Retry-After`. If it asks for more than 60 s, Beacon stops retrying and shows that answer.

Retries send the request again exactly as it was, POST bodies included. Only turn them on for calls that are safe to repeat.

## Network speed

Simulate a slower network for this request:

| Profile | Latency | Download | Upload |
|---|---|---|---|
| Full speed | none | no cap | no cap |
| Fast 4G | 60 ms | 9 Mbps | 1.5 Mbps |
| Slow 3G | 400 ms | 400 kbps | 400 kbps |
| Offline | — | — | — |
| Custom | your value | your value | your value |

Latency is added before every round trip, redirects included. The download and upload are paced to the cap on the connection itself. A Custom cap of 0 kbps means no cap. **Offline** fails the send at once without connecting, as a network error, so a retry policy that retries network errors tries it again.

## Collection defaults

Open a collection and choose its **Settings** tab to set retries and a network speed for every request in it. Click **Save** to keep them.

In a request's Settings tab, each section has **Use the collection default**. While it is ticked, the section shows the collection's setting greyed out. Untick it to give the request its own. Tick it again to go back to the collection's. Requests that are not in a collection have no default: retries are off and the network runs at full speed.

## Seeing every attempt

The response you see is always the **last** try. Tests, Vars extraction and the contract check run once, on it.

- The response header and the status strip say how many tries it took, for example **200 after 3 tries**. Click the header text to jump to the Timeline.
- The response **Timeline** tab lists every attempt, with its status and how long Beacon waited after it. With a network profile on, it also says "Network: Slow 3G (simulated)".
- The request's Settings tab shows the same list under **Last send · Timeline**.
- When every try fails, the error card says **Failed after N tries** and lists them.

**Cancel** stops at once, even while Beacon is waiting between tries.

## Where the settings apply

The same settings are used wherever the request is sent: Send, the [Collection runner](12-collection-runner.md), [Flows](13-flows.md), [Run with data](23-run-with-data.md), monitors, the [`beacon` CLI](20-cli.md) and [AI access](21-mcp-ai-access.md). [Load tests](14-load-testing.md) use the network speed but never retry, because a load test measures the server's first answer to every request.

Stopping a collection run, a flow, a data run, a `beacon` CLI run (interrupted in the terminal) or an AI-started send cancels the request in flight at once, even while it is waiting between tries: no further try is sent, and the stopped request runs no tests.
