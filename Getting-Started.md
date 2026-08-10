# Getting Started

Once Joro is installed (see [[Installation]]), you need traffic flowing through it. The fastest way is the managed testing browser, which handles the proxy configuration and certificate trust for you.

## 1. Start Joro

```bash
./joro
```

The UI becomes available at [http://localhost:9090](http://localhost:9090). The proxy listens on port 8080.

## 2. Launch the testing browser

Click the window icon in the top-right of the app header, or run the **Connection Check** wizard from the first-run setup flow.

Joro launches Chrome, Chromium, Edge, or Brave — whichever it finds first — already pointed at the proxy with Joro's CA trusted for that session. Nothing is installed into your operating system's trust store, and your everyday browser is unaffected.

## 3. Verify the setup

Browse any HTTPS site in the launched browser. The request should appear in the **History** tab within seconds. The Connection Check wizard watches for this and confirms when the first request lands.

If no supported browser is detected, the launch button disables itself and tells you — use the manual setup below instead.

See [[Testing-Browser]] for per-project browser profiles, the landing URL, and clearing cookies.

## Using your own browser

You will need this for Firefox and Safari, for mobile devices, and for anything that is not a browser at all — a CLI tool, a thick client, or a mobile app.

### Point the client at the proxy

Configure it to use an HTTP proxy at:

```
Host: localhost
Port: 8080
```

Both HTTP and HTTPS traffic should go through this proxy. If there is a "use this proxy for all protocols" option, enable it. For a device on another machine, start Joro with `--bind 0.0.0.0` and use your workstation's address instead of `localhost`.

### Install the CA certificate

HTTPS inspection requires that the client trust the certificate Joro generates on the fly for each site. The CA certificate is created on first run and saved to `~/.joro/ca.crt`. It is an ECDSA P-256 certificate valid for 10 years and is reused across restarts.

1. In the Joro UI, open the **Settings** tab.
2. Under **Testing Browser**, click **Download CA**. This saves `joro-ca.crt`.
3. Import that file into the client's or operating system's trust store as a trusted root certificate authority.

Then browse, and confirm the request appears in **History**. If it does not, recheck the proxy configuration and that the CA certificate is fully trusted, restarting the client if needed.

## Where to next

- [[History]] to inspect captured traffic
- [[Detect]] for passive findings in the traffic you have already captured
- [[Intercept]] to pause and modify requests and responses mid-flight
- [[Settings]] to narrow what gets captured with scope and the noise filter
- [[Projects]] to save the engagement to a file
- [[Configuration]] for the full list of command-line flags
