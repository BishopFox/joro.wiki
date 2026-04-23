# Installation

Joro ships as source. Build it once and run the resulting single binary.

## Prerequisites

- Go 1.23 or newer
- Node.js 22 or newer (includes npm)

## Build from source

```bash
git clone https://github.com/BishopFox/joro.git
cd joro
make build
```

This compiles the React frontend and embeds it into the Go binary, producing `./joro` in the current directory. For the canonical build instructions and release information, see the [Joro GitHub repository](https://github.com/BishopFox/joro).

Note: `go install` alone will not produce a working binary. The frontend must be built by npm before being embedded into the Go binary. Always use `make build`.

## Cross-compiling for remote hosts

Listener and team-server deployments usually run on a remote Linux host while you develop on a different OS. Use `make build-all` to produce binaries for all supported targets:

```bash
make build-all
```

This writes to `dist/`:

- `dist/joro-linux-amd64`
- `dist/joro-darwin-arm64`
- `dist/joro-windows-amd64.exe`

Copy the appropriate binary to your listener or team-server host.

## First run

```bash
./joro
```

On startup you will see something like:

```
Proxy listening on :8080
UI available at http://localhost:9090
CA cert: /Users/you/.joro/ca.crt  (import into browser/OS trust store)
```

Open [http://localhost:9090](http://localhost:9090) in your browser. Next, follow [[Getting-Started]] to configure your browser and install the CA certificate.

## Data directory

Joro stores its CA certificate, key, callback database, and plugin data under `~/.joro/` by default. Override with `--data-dir`.
