# Listener Mode

Listener mode turns Joro into an out-of-band callback server for detecting blind vulnerabilities such as blind SSRF, blind XXE, blind SQL injection, blind XSS, and JNDI/Log4Shell injection. It runs DNS, HTTP/HTTPS, SMTP/SMTPS, FTP/FTPS, and LDAP/LDAPS listeners on a domain you control and records every interaction that targets make when they phone home. SMTPS, FTPS, and LDAPS use implicit TLS; FTPS and LDAPS are disabled by default.

Listener mode does not serve the web UI. It exposes only a REST API. Your local proxy instance connects to the listener over the network and presents captured interactions on the [[Interact]] tab.

## Prerequisites

- A host with an IP address that is routable from the target network.
- A domain you control with access to its DNS settings.
- The callback ports you intend to use reachable from the internet. By default that is 53 (UDP and TCP), 80, 443, 25 (SMTP), 465 (SMTPS), 21 (FTP), and 389 (LDAP). FTPS (990) and LDAPS (636) are enabled only when you set their port flags.
- Port 9090 (TCP) reachable from wherever your proxy runs, for the listener API.

## Starting the listener

```bash
./joro --listener --domain callback.example.com --response-ip <listener-ip>
```

`--response-ip` is the IP address that will be returned in DNS A record responses, which must be your listener's public IP so that targets resolve the callback domain to the correct host. It defaults to `127.0.0.1`, which is only useful for local testing. It is settled at startup, like `--domain` — there is no runtime override, so getting it wrong means restarting the listener.

On startup you will see:

```
DNS callback listener on 0.0.0.0:53
HTTP callback listener on 0.0.0.0:80
HTTPS callback listener on 0.0.0.0:443
SMTP callback listener on 0.0.0.0:25
SMTPS callback listener on 0.0.0.0:465
FTP callback listener on 0.0.0.0:21
LDAP callback listener on 0.0.0.0:389
Callback API available at http://0.0.0.0:9090
```

In listener mode Joro binds to `0.0.0.0` automatically so callbacks from the internet can reach it. Override the bind address with `--bind`. Each protocol listener can be moved with its own port flag (`--smtp-port`, `--ftp-port`, `--ldap-port`, and so on) or disabled by setting that flag to `0`. FTPS (`--ftps-port`) and LDAPS (`--ldaps-port`) are off until you assign them a port.

## HTTPS callbacks

Joro also listens for HTTPS callbacks on port 443 by default. It serves a leaf certificate generated from Joro's CA covering `<domain>` and `*.<domain>`. Targets will see an untrusted certificate, which is fine for most blind-vulnerability payloads since they do not validate TLS. Disable the HTTPS listener with `--https-port=0`, or move it with `--https-port <n>`.

### Supplying your own TLS certificate

To present a trusted (or otherwise specific) certificate instead of the auto-generated self-signed leaf, pass `--tls-cert` and `--tls-key` (both PEM-encoded, and both required together):

```bash
./joro --listener --domain callback.example.com --response-ip <listener-ip> \
  --tls-cert /path/to/fullchain.pem --tls-key /path/to/privkey.pem
```

The supplied certificate replaces the self-signed leaf across every TLS listener — HTTPS, SMTPS, FTPS, LDAPS, and STARTTLS upgrades. This is useful when a target validates TLS before sending its callback.

## SMTP, FTP, and LDAP callbacks

Beyond DNS and HTTP, Joro captures callbacks over additional protocols that blind-vulnerability and deserialization payloads commonly reach out on:

- **SMTP / SMTPS** (`:25` / `:465`): captures the envelope and message headers from mail-based exfil. STARTTLS is supported on the SMTP port.
- **FTP / FTPS** (`:21` / `:990`): a capture-only server that records the `USER`/`PASS` and requested path, then refuses the data channel. It never opens a second socket or completes a transfer.
- **LDAP / LDAPS** (`:389` / `:636`): records the bind DN and search base object — where JNDI/Log4Shell payloads land — then returns a canned success response. This is the channel to watch for Log4Shell-style callbacks.

All of these record into the same interaction store as DNS and HTTP and appear together on the [[Interact]] tab.

## Privileged ports (Linux)

The default callback ports — 53, 80, 443, 25, 465, 21, and 389 (plus 990/636 if you enable FTPS/LDAPS) — are all below 1024 and require elevated privileges on Linux. Either:

```bash
# Option 1: run as root
sudo ./joro --listener --domain callback.example.com --response-ip <listener-ip>

# Option 2: grant the capability once (preferred)
sudo setcap cap_net_bind_service=+ep ./joro
./joro --listener --domain callback.example.com --response-ip <listener-ip>
```

Alternatively, give each protocol an unprivileged port with its `--{dns,http,https,smtp,smtps,ftp,ftps,ldap,ldaps}-port` flag and redirect with iptables.

## Firewall rules

Open these inbound ports on the listener host:

- **DNS** (default 53, UDP **and** TCP): for DNS callbacks from targets.
- **HTTP** (default 80, TCP): for HTTP callbacks from targets.
- **HTTPS** (default 443, TCP): for HTTPS callbacks from targets. Disable with `--https-port=0` if not needed.
- **SMTP / SMTPS** (default 25 / 465, TCP): for mail-based callbacks. Disable either with its `--smtp-port=0` / `--smtps-port=0`.
- **FTP** (default 21, TCP): for FTP callbacks. Disable with `--ftp-port=0`. FTPS (990) only when `--ftps-port` is set.
- **LDAP** (default 389, TCP): for LDAP / JNDI callbacks. Disable with `--ldap-port=0`. LDAPS (636) only when `--ldaps-port` is set.
- **API** (default 9090, TCP): for your proxy to reach the listener. You can restrict this to the IP of your workstation.

Open only the protocols you intend to test against — every listener is one more port exposed on the host.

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

Each interaction records the source IP, timestamp, protocol (DNS, HTTP, SMTP, FTP, or LDAP), the full query or request, and any response Joro sent. Joro correlates non-DNS protocols by scanning the captured fields (mail local-part, FTP path/credentials, LDAP bind DN and search base) for the token's hex identifier. A token that appears only in a resolved hostname and not in the protocol payload itself is still recorded under the `dns` type.

## Updating the listener

A listener does not check for or apply updates — only proxy-mode instances do. When you upgrade Joro, update the listener host manually: stop the process, replace the binary (see [[Installation]] for cross-compiling for a remote host), and restart it.

## Related

- [[Interact]] is the proxy-side UI for callback tokens and XSS Hunter probes powered by this listener.
- [[Team-Server]] extends listener mode with authenticated multi-operator collaboration.
