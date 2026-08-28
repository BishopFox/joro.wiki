# Interact

The **Interact** tab is home to Joro's out-of-band detection tooling: callback **tokens** for catching blind vulnerabilities such as blind SSRF, blind XXE, blind SQLi, and JNDI/Log4Shell injection via DNS, HTTP/HTTPS, SMTP, FTP, or LDAP callbacks, and XSS Hunter **probes** for catching blind cross-site scripting.

## Callback source

Interact needs somewhere to receive out-of-band traffic from targets. You have two options, and they can be used together:

- **Joro's own listener** running on a host you control. See [[Listener-Mode]] for deployment, then point your proxy at it via **Listener URL** on [[Settings]]. Tokens, XSS probes, and interactions all flow through this listener.
- **Interactsh**, provided by the `interactsh` example plugin. Build and install it from **Settings** → **Plugins** first (see [[Plugins]]); once loaded, its section appears in the Interact tab alongside the native tokens and probes. See the **Interactsh plugin** section below.

Without either source configured, you can look at the tab but nothing will fire.

Neither is configured from this tab. The **Listener URL** is set on [[Settings]] → **Project** → **Team Server**, and the **callback domain** is fixed when the listener starts, by `--domain` — the tab only shows you which domain it is building payloads against, printing `<token>.<not configured>` when there is none.

## Tokens and interactions

A token is a short hex identifier (48 bits of entropy) that doubles as a subdomain label. Place that subdomain inside any payload whose goal is to make the target reach back out to your infrastructure.

1. Click **New Token** and give it a name you will recognize.
2. Copy the generated token and build your payload around it, for example `abc123def456.callback.example.com`.
3. Drop the payload into the target (request parameter, form field, XML entity, SQL concat, etc.).
4. When the target resolves or fetches the domain, an **interaction** appears in the list, correlated back to the token by its leftmost subdomain label.

Each interaction records:

- Protocol (DNS, HTTP, SMTP, FTP, or LDAP)
- Source IP
- Timestamp
- For DNS: the query name and type
- For HTTP: the full method, path, headers, and body
- For SMTP: the envelope and message headers
- For FTP: the submitted username, password, and requested path
- For LDAP: the bind DN and search base object (where JNDI/Log4Shell payloads land)
- Any response Joro returned

Token hex, probe IDs, payload URLs and domains, and an interaction's source IP and detail line are barred while streamer mode is on — a callback domain read off a stream is a working handle on your listener. See [[Settings]].

## XSS Hunter probes

A probe is a small JavaScript payload pointed at your callback domain. Paste or inject it into any field that might be rendered unescaped in a victim browser: support tickets, feedback forms, admin panels, user profiles.

1. Click **New Probe** and configure options (see below).
2. Copy the generated payload and embed it in the target.
3. When the probe executes in a browser, a **fire** appears on the Interact tab.

### What a fire captures

- URL the payload ran on
- Document origin and referrer
- User agent
- Document cookies (subject to `HttpOnly` restrictions)
- Page title
- Full DOM snapshot
- Screenshot of the page
- Plain text content
- Source IP of the browser that triggered the fire
- Whether the page was framed, and any injection key you set

### Optional probe features

- **Page collection**: specify URL paths the probe should fetch when it fires. Useful for pulling authenticated pages the victim has access to and you do not.
- **Chainload URI**: specify a secondary script URL to load after the probe fires. Keeps the initial payload small while enabling richer post-exploitation.

## Interactsh plugin

Interactsh support ships as an example plugin at `examples/plugins/interactsh/` in the [Joro repository](https://github.com/BishopFox/joro). The plugin reimplements the [Interactsh](https://github.com/projectdiscovery/interactsh) wire protocol using only the Go standard library, so the main Joro binary pulls in no `projectdiscovery/*` dependencies. Build and install it like any other plugin (see [Building a plugin](Plugins#building-a-plugin)); its configuration row appears in the Interact tab after the next restart.

Useful if you do not want to stand up a host and delegate DNS yourself, or if you want a second channel for cross-checking interactions.

### Adding a server

In the Interactsh row of the Interact tab:

1. Enter the **Server URL** (for example `https://oast.pro`, `https://oast.live`, or your own self-hosted Interactsh instance).
2. Optionally paste an **Auth token** if the server requires one.
3. Optionally tick **Skip TLS verify** when pointing at a self-hosted server with a self-signed certificate.
4. Click add. Joro registers a client, receives a unique payload URL (domain), and starts polling.

Each server shows its status (`connected`, `connecting`, `error`, or `disabled`) and the generated payload URL to embed in payloads. You can register multiple servers at once; each gets its own distinct payload URL.

### How it differs from tokens

With Joro's own listener, you create tokens and assemble your own subdomain payloads under your callback domain. With Interactsh, the server hands out a single correlation domain per client and tags inbound interactions with a per-request unique ID automatically. You embed the Interactsh payload URL (or an extension of it) in your test input and watch for matching interactions to come back.

### What gets captured

Interactsh interactions appear in the same unified list as native callbacks, tagged with a **via interactsh** badge on each row. Protocols covered include DNS, HTTP, SMTP, FTP, LDAP, and SMB (anything Interactsh itself detects). DNS and HTTP fields (query type, method, path, raw request) are populated the same way as native interactions.

Joro polls each enabled Interactsh client every five seconds, so new interactions arrive with a small delay.

### Managing servers

- **Enable/disable** pauses or resumes polling without deleting the server.
- **Delete** removes the server and its registered client.

### State persistence

Interactsh servers — including their RSA keypairs, correlation IDs, auth tokens, and enabled state — are saved inside [Project Configs](Settings#configurations). Saving a project and reloading it later resumes polling against the same correlation IDs without re-registering on the remote, so in-flight interactions still decrypt. Correlation IDs only remain useful as long as the remote server retains them (typically around 24 hours on `oast.live`).

## Managing data

Clear buttons empty the tokens, probes, interactions, and fires either globally or per token, probe, or Interactsh server. Native interactions and fires are stored in the callback server's SQLite database, so clearing here removes them on the listener as well. Interactsh interactions are stored locally by Joro and cleared only on your side.

## Related

- [[Listener-Mode]] covers the listener deployment and DNS delegation that make Interact work.
- [[Team-Server]] sits on top of Listener Mode and shares Interact data across all connected operators.
