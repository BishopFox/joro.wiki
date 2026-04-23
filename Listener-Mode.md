# Listener Mode

Listener mode turns Joro into an out-of-band callback server for detecting blind vulnerabilities such as blind SSRF, blind XXE, blind SQL injection, and blind XSS. It runs DNS, HTTP, and HTTPS listeners on a domain you control and records every interaction that targets make when they phone home.

Listener mode does not serve the web UI. It exposes only a REST API. Your local proxy instance connects to the listener over the network and presents captured interactions on the [[Interact]] tab.

## Prerequisites

- A host with an IP address that is routable from the target network.
- A domain you control with access to its DNS settings.
- Ports 53 (UDP and TCP), 80 (TCP), 443 (TCP), and 9090 (TCP) reachable from the internet (or at least from wherever your proxy runs, for 9090).

## Starting the listener

```bash
./joro --listener --domain callback.example.com --response-ip <listener-ip>
```

`--response-ip` is the IP address that will be returned in DNS A record responses, which must be your listener's public IP so that targets resolve the callback domain to the correct host. It defaults to `127.0.0.1`, which is only useful for local testing. You can change it at runtime from the [[Interact]] tab in the proxy UI.

On startup you will see:

```
DNS callback listener on :53
HTTP callback listener on :80
HTTPS callback listener on :443
Callback API available at http://localhost:9090
```

## HTTPS callbacks

Joro also listens for HTTPS callbacks on port 443 by default. It serves a leaf certificate generated from Joro's CA covering `<domain>` and `*.<domain>`. Targets will see an untrusted certificate, which is fine for most blind-vulnerability payloads since they do not validate TLS. Disable the HTTPS listener with `--https-port=0`, or move it with `--https-port <n>`.

## Privileged ports (Linux)

Binding ports 53, 80, and 443 requires elevated privileges on Linux. Either:

```bash
# Option 1: run as root
sudo ./joro --listener --domain callback.example.com --response-ip <listener-ip>

# Option 2: grant the capability once (preferred)
sudo setcap cap_net_bind_service=+ep ./joro
./joro --listener --domain callback.example.com --response-ip <listener-ip>
```

## Firewall rules

Open these inbound ports on the listener host:

- **DNS** (default 53, UDP **and** TCP): for DNS callbacks from targets.
- **HTTP** (default 80, TCP): for HTTP callbacks from targets.
- **HTTPS** (default 443, TCP): for HTTPS callbacks from targets. Disable with `--https-port=0` if not needed.
- **API** (default 9090, TCP): for your proxy to reach the listener. You can restrict this to the IP of your workstation.

## DNS delegation

You need to make the Joro listener the authoritative name server for the callback subdomain so that all DNS queries for `*.callback.example.com` reach Joro and are recorded.

1. In your registrar's DNS settings, create an **A record** for a nameserver hostname (for example `ns1.example.com`) pointing to your listener IP.
2. Create an **NS record** for `callback.example.com` pointing to `ns1.example.com`. This delegates the subdomain to your listener host.

Once DNS propagates, any lookup for `foo.callback.example.com` will hit your Joro listener.

## Connecting the proxy

Run `./joro` on your workstation in the usual proxy mode. In [[Settings]], set **Listener URL** to `http://<listener-ip>:9090` and save. The [[Interact]] tab now talks to your remote listener.

## Tokens and interactions

On the [[Interact]] tab:

1. Create one or more tokens. Each token gets a short hex identifier (48 bits of entropy).
2. Use the token as a subdomain in payloads: `abc123def456.callback.example.com`.
3. When a target resolves or fetches that subdomain, the interaction appears in the [[Interact]] tab, correlated back to the token by its leftmost subdomain label.

Each interaction records the source IP, timestamp, protocol (DNS or HTTP), the full query or request, and any response Joro sent.

## Related

- [[Interact]] is the proxy-side UI for callback tokens and XSS Hunter probes powered by this listener.
- [[Team-Server]] extends listener mode with authenticated multi-operator collaboration.
