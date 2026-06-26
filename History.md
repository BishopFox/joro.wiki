# History

The **History** tab is the searchable, filterable log of every request and response that passes through the proxy. It is the first place to look when you want to see what an application is doing or go back and inspect a specific request.

## Request list

Each captured request shows its method, host, path, status code, response size, and time. New requests stream in as they are captured. The list is sorted newest-first by default; click a column to change the sort, and your choice persists across reloads.

Use the filter controls above the list to narrow results by:

- Host
- HTTP method
- Status code
- A free-text search over URL, headers, and body
- An exclude filter to hide matching requests

## Request and response detail

Click any row to open the full request and response with syntax highlighting. Headers and body are shown separately. Large bodies are rendered with the appropriate formatter (JSON, HTML, XML, form data).

## WebSocket sub-tab

Within the History tab there is a **WebSocket** sub-tab that shows captured WebSocket frames alongside normal HTTP traffic. Each message lists its direction (client-to-server or server-to-client), opcode, payload size, the host and URL of the parent connection, and a preview of the payload. Control frames are forwarded immediately; text and binary data frames are fully accumulated before display. The maximum payload size supported is 16 MB.

## Clearing history

A clear button empties the in-memory history. This does not affect any rules, scope, or other settings.

## Where requests come from

What lands here is governed by the scope and noise filter controls on [[Settings]]. Out-of-scope hosts and noisy background traffic (captive portal, telemetry, OCSP) never appear in the list.

## Related

- [[Intercept]] to pause requests before they leave the proxy.
- [[Manipulate]] to replay any captured request with modifications.
