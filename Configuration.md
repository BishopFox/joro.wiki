# Configuration

Joro is configured via command-line flags at startup. Most runtime behavior (intercept on/off, match-and-replace rules, scope, listener URL, team server credentials) is then managed from the web UI.

## Flags

| Flag | Default | Description |
|------|---------|-------------|
| `--proxy-port` | `8080` | Intercepting proxy listen port |
| `--ui-port` | `9090` | Web UI and API listen port |
| `--data-dir` | `~/.joro` | Directory for CA cert, key, and databases |
| `--dev` | `false` | Proxy UI requests to the Vite dev server (frontend development only) |
| `--vite-url` | `http://localhost:5173` | Vite dev server URL, used with `--dev` |
| `--listener` | `false` | Run in listener mode (callback server, no proxy) |
| `--domain` |  | Callback domain for listener mode (e.g. `callback.example.com`) |
| `--dns-port` | `53` | DNS listener port (listener mode) |
| `--http-port` | `80` | HTTP callback listener port (listener mode) |
| `--https-port` | `443` | HTTPS callback listener port (listener mode, `0` to disable) |
| `--response-ip` | `127.0.0.1` | IP address returned in DNS A responses (listener mode) |
| `--teamserver` | `false` | Enable team server mode (requires `--listener`) |
| `--version` |  | Print version and exit |
| `--build-plugin` |  | Build a plugin from the given source directory and exit |
| `--install` | `false` | Copy the built plugin to `~/.joro/plugins/` (use with `--build-plugin`) |

## Common invocations

**Default proxy mode:**

```bash
./joro
```

**Custom ports:**

```bash
./joro --proxy-port 9000 --ui-port 9100
```

**Listener mode on a remote host:**

```bash
./joro --listener --domain callback.example.com --response-ip <remote-host-ip>
```

See [[Listener-Mode]] for DNS delegation and firewall requirements.

**Team server:**

```bash
./joro --listener --teamserver --domain callback.example.com --response-ip <remote-host-ip>
```

See [[Team-Server]] for operator onboarding.

**Build and install a plugin:**

```bash
./joro --build-plugin examples/plugins/hello-feature --install
```

See [[Plugins]] for details.

## Modes are mutually exclusive

Listener and proxy modes do not run in the same process. The typical setup is listener on a remote host plus proxy on your local workstation, with the proxy pointing at the listener's API over the network.
