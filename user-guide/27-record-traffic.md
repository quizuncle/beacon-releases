# Record traffic

*Capture the requests your app sends and turn them into a collection.*

- [Opening it](#opening-it)
- [Recording against your API](#recording-against-your-api)
- [Using it as an HTTP proxy](#using-it-as-an-http-proxy)
- [Importing a HAR file](#importing-a-har-file)
- [Reviewing what was recorded](#reviewing-what-was-recorded)
- [Saving as a collection](#saving-as-a-collection)
- [Privacy and limits](#privacy-and-limits)

## Opening it

Click **Record** in the Data group of the left rail, or press `⌘K` and choose **Open Record traffic**. It opens as a tab.

## Recording against your API

1. In **Target base URL**, enter the address your app normally calls, for example `https://api.example.com/v1`. It can be `http://` or `https://`.
2. Leave **Port** empty for any free port, or choose one.
3. Click **Start recording**. Beacon shows the listening address, such as `http://127.0.0.1:53817`, with a button to copy it.
4. Point your app's API base URL at that address and use the app as usual. Beacon forwards every request to the target and lists it as it happens.

While a recording is running, the **Record** item in the rail shows a red dot, even if you close the tab. Click **Stop recording** when you are done.

## Using it as an HTTP proxy

Without a target, the listening address works as an HTTP proxy for `http://` traffic: set your script's or tool's HTTP proxy to it (for example `HTTP_PROXY=http://127.0.0.1:53817`). HTTPS sent through the proxy is passed along encrypted and listed as **HTTPS tunnelled, not recorded**: Beacon never decrypts HTTPS and never asks you to trust a certificate. To record an HTTPS API, use it as the target instead.

## Importing a HAR file

In your browser's developer tools, open the Network panel and save the requests as a HAR file. In Beacon, click **Import HAR…** and choose the file. Its requests join the same list.

## Reviewing what was recorded

Each row shows the method, path, host, status, time and size. Filter by URL, method, status (including **Failed**) and host. **Hide static assets** (on by default) hides scripts, styles, images and fonts.

Click a row to see the request and response headers and bodies. Credential headers such as `Authorization` and `Cookie` are masked; click **Show credentials** to see them.

WebSocket connections, streamed responses and tunnelled HTTPS are listed but not recorded, and cannot be saved.

## Saving as a collection

Tick the rows you want (or **Select all shown**) and click **Save as collection…**:

- **Collection name**: defaults to the host you recorded.
- **Keep only the latest of each method and path**: one request per endpoint (on by default).
- **Save responses as examples**: each request keeps the response you recorded as an example.
- **Captured credentials**: store them as secret environment variables (the default), or leave those variables empty for you to fill in.

The dialog previews how many requests and folders you will get and which variables will be created. Saving creates:

- a collection with requests grouped into folders by path, each URL starting with `{{baseUrl}}`;
- a new environment, made active, with `baseUrl` and the secret variables.

Credentials never stay in the saved requests or examples. `Authorization`, cookies, API keys, and any header, query parameter, form field or JSON field whose name looks like a token, password, key or secret become `{{variables}}`, and so do token-like path segments and any other place the same values appear. For example, `Authorization: Bearer eyJ…` is saved as `Bearer {{bearerToken}}`.

## Privacy and limits

- The listener only accepts connections from your own computer (`127.0.0.1`). It refuses requests from web pages served from other sites.
- What you record stays in memory: it is not saved, synced or shared until you save a collection, and **Clear** or quitting Beacon discards it. The newest 1,000 exchanges are kept.
- Bodies over 1 MB are forwarded in full but not recorded.
- Beacon's **SSL verification** setting and your trusted CA certificates from [Settings › Certificates](18-settings.md#certificates) apply to the target. A matching client certificate is offered to the target you set, but never to hosts reached through the listener used as a proxy. Beacon's own proxy setting is not used for recorded traffic.
