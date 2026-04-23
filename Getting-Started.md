# Getting Started

Once Joro is built (see [[Installation]]), you need to route your browser traffic through Joro and install its CA certificate so that HTTPS traffic can be decrypted for inspection.

## 1. Start Joro

```bash
./joro
```

The UI becomes available at [http://localhost:9090](http://localhost:9090). The proxy listens on port 8080.

## 2. Point your browser at the proxy

Configure your browser (or operating system) to use an HTTP proxy at:

```
Host: localhost
Port: 8080
```

Both HTTP and HTTPS traffic should go through this proxy. If your browser has a "use this proxy for all protocols" option, enable it.

## 3. Install the CA certificate

HTTPS inspection requires that your browser trust the certificate Joro generates on the fly for each site. The CA certificate is created on first run and saved to `~/.joro/ca.crt`. It is an ECDSA P-256 certificate valid for 10 years and is reused across restarts.

Alternatively:
1. In the Joro UI, open the **Settings** tab.
2. Click **Download CA Cert**. This saves `joro-ca.crt`.
3. Import that file into your browser's or operating system's trust store as a trusted root certificate authority.

## 4. Verify the setup

Browse any HTTPS site. The request should appear in the **History** tab within seconds. If it does not, recheck the proxy configuration and that the CA certificate is fully trusted (restart the browser if needed).

## Where to next

- [[History]] to inspect captured traffic
- [[Intercept]] to pause and modify requests mid-flight
- [[Settings]] to narrow what gets captured with scope and the noise filter
- [[Configuration]] for the full list of command-line flags
