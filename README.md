# libp2p

TPM-anchored libp2p identity initialization and the `libp2p-init` bootstrap
service for Sovereignite nodes. Extracted from
[`github.com/sovereignite/sovereignite`](https://github.com/sovereignite/sovereignite)
(`internal/libp2p` + `cmd/libp2p-init`).

The root package `libp2p` derives a lifetime-stable peer identity from a
non-exportable TPM 2.0 signing key (P-256), persists only the public identity
metadata (peer ID, canonical base36 IPNS name, TPM handle) to disk with strict
directory-permission checks, and publishes a boot-scoped readiness endpoint
record. The `cmd/libp2p-init` binary runs it as a long-lived service and
exposes the identity over gRPC (`GetIdentity`, `GetTrustDomain`).

Sibling modules
[`github.com/sovereignite/galley`](https://github.com/sovereignite/galley),
[`github.com/sovereignite/anchor`](https://github.com/sovereignite/anchor), and
[`github.com/sovereignite/signal`](https://github.com/sovereignite/signal) are
resolved via local `replace` directives until they are published.

## Build & test

```sh
go build ./...
go test ./...
```

Note: the test suite's directory-permission checks assume a standard umask
(`0022`). With a group-writable umask (e.g. `0007`), Go 1.26's `t.TempDir()`
creates group-writable temp directories and the security checks reject them.

## Deploy

- `kubernetes/sovereignite.io/libp2p-init/` — kustomize manifests (DaemonSet,
  namespace, service account).
- `.ko.yaml` — ko build entry (`main: ./cmd/libp2p-init`, static,
  `CGO_ENABLED=0`).
- `os/systemd/sovereignite-libp2p-init.service` — systemd unit.

## License

GPL-2.0-only. See [LICENSE.md](LICENSE.md).
