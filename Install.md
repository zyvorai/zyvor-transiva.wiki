# Install

## From source

Go 1.27+ is required (`go.mod` says `go 1.27.2`).

```bash
./scripts/build.sh
# or
make build            # transivad + transivaexport (and the hypervisord / hyperexport compat names)
make install          # make target exists; see the Makefile
```

Binaries: `transivaexport` (compat `hyperexport`), `transivad` (compat `hypervisord`), `transivactl` (compat `hyperctl`), `nutanix-pickup`. Legacy `hyper*` names remain aliases for at least one major release (README).

## Dashboard sign-in needs a PAM build

The default `go build` cannot check passwords, so every sign-in is refused (fails closed). Build the daemon with PAM on Linux with cgo and PAM headers:

```bash
CGO_ENABLED=1 go build -tags pam ./cmd/hypervisord
# or
make build-daemon GO_TAGS=pam
```

Details in `docs/authentication.md`; see [[Configuration]].

## Remote Linux host (systemd)

`scripts/deploy-remote.sh <host> [user] [password] [--uninstall|--dry-run|--rebuild-web]` builds natively on the target (needs Go and gcc, no npm), installs `transivad.service`, and verifies health and the dashboard. Default port 5080 (`TRANSIVA_PORT`).

## Other packaging

The repo has Docker (`deployments/docker`), Podman, Kubernetes and Helm material under `deployments/` and `deploy/helm`, plus an RPM job and release tarball (`.github/workflows/`). The README notes that RPM and container images are built without the `pam` tag today, so dashboard sign-in is refused in them. Not verified here: installing from any of these.
