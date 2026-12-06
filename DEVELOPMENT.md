# Development Guide

## Build / Run

```bash
make              # build
make test         # run tests
make run          # run locally
```

Nix is the primary build system:
```bash
nix-build                         # build native binary
nix-build -A linux_amd64          # cross-compile for a specific target
nix-shell                         # enter dev shell (or use direnv)
```

## Architecture

The application is a single-file Go program (`main.go`), a MITM proxy that intercepts BitTorrent tracker announce requests and inflates the `uploaded` query parameter to improve the client's reported ratio.
It uses [`elazarl/goproxy`](https://github.com/elazarl/goproxy) for the proxy core.

For TLS, announces first go through a CONNECT handler that rejects literal loopback/private IP targets and recovers the hostname from the SNI when the client resolved DNS itself (see SNI Handling).
`makeRequestHandler` then rewrites the announce (reject non-FQDN and loopback/private hosts, inflate `uploaded` from the delta since the last announce), and `makeResponseHandler` parses the tracker response to store `incomplete` for the next announce.
The same listener also serves the embedded web UI.
A goroutine periodically expires stale torrents, and `makeDialGuard` blocks outbound dials to loopback/private addresses.

Two behaviours are deliberate, not accidental.
Loopback/private blocking is layered, so changing one check has to account for the others.
The ratio math only rewrites `uploaded` when the announce can be reconciled with the previous one, leaving the client's value untouched otherwise.

## Config (`torrent-ratio.yaml`)

YAML mapping tracker hostnames to `Setting` values.
A `"default"` key provides fallback settings.
Presets are defined with YAML anchors.

## SNI Handling

libtorrent 2.x resolves DNS locally for HTTP proxy CONNECT, sending raw IPs regardless of qBittorrent's "Perform hostname lookup via proxy" checkbox.
This is because libtorrent's `proxy_hostnames` setting only applies to SOCKS5.
A separate `proxy_send_host_in_connect` for HTTP was added in [libtorrent#7710](https://github.com/arvidn/libtorrent/pull/7710), but it is disabled by default and qBittorrent never sets it.

The proxy handles this via SNI sniffing: the CONNECT handler mints a cert for the hostname from the ClientHello and passes it to the request handler through `ctx.UserData`.
The two sides must stay in sync.

## Tests

Tests must not need real network access, because `nix-build` runs them in a sandbox without network.
DB-dependent tests are skipped when CGo is unavailable (e.g. cross builds), because go-sqlite3 needs CGo.
