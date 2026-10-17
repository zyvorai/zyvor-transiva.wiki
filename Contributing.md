# Contributing

```bash
make test        # race detector and coverage
make test-quick  # no race detector
make lint
make check       # fmt-check, vet, lint, test
make ci          # check + gosec
make pre-commit
```

Other targets: `fmt`, `vet`, `staticcheck`, `security`, `vuln-check`, `bench`, `docker-build`. `scripts/run-tests.sh` is a test runner (its README still says HyperSDK, an older name).

Go 1.27+. The daemon needs CGO (go-sqlite3). CI workflows are in `.github/workflows/` (ci, docker, helm, kind/k3d tests, rpm, release, pages). Work on a branch and open a PR; main is the target. Security reports: `SECURITY.md`. Not verified here: whether the test suite passes on your platform.
