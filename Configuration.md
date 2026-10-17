# Configuration

Start from `config.example.yaml` (copy to `config.yaml`).

## Core keys (from config.example.yaml)

`vcenter_url`, `username`, `password`, `insecure`, `timeout`, `download_workers`, `chunk_size`, `retry_attempts`, `retry_delay`, `log_level`, `progress_style`, `daemon_addr` (example `0.0.0.0:8080`), `connection_pool`, `webhooks`, `database_path`. The example file also contains `aws`, `azure` and `gcp` sections; the README states CE covers vSphere and Nutanix AHV only, so treat those as not part of the supported CE scope.

## Nutanix (docs/nutanix.md)

```yaml
nutanix:
  host: "prism-central.example.com"
  port: 9440
  username: "admin"
  password: "..."
  verify_ssl: false
  cluster: ""
  output_dir: "/var/lib/transiva/nutanix"
  export_format: "qcow2"
  mounts:
    default-container-12345: "/mnt/nutanix/default"
  resolve_containers: true
  enable_pipeline: false
  enabled: true
```

Environment: `NUTANIX_HOST`, `NUTANIX_USERNAME`, `NUTANIX_PASSWORD`, `NUTANIX_CLUSTER`, `NUTANIX_VERIFY_SSL` (`1` to verify), `NUTANIX_ENABLED`. Needs NFS mounts of the storage containers and `qemu-img` on PATH.

## Daemon and auth (docs/authentication.md)

| Setting | Meaning |
|---|---|
| `TRANSIVA_API_KEY` | Key accepted as `X-API-Key` |
| `TRANSIVA_PAM_SERVICE` | PAM service; else `/etc/pam.d/transiva`, else `login` |
| `TRANSIVA_SESSION_FILE` | Session store, default `/var/lib/transiva/sessions.json` (0600) |
| `TRANSIVA_DISABLE_AUTH=1` / `--no-auth` | Development only: no sign-in or key |
| `TRANSIVA_ALLOW_INSECURE_AUTH=1` | Development only: accept any password of an existing account, in a non-PAM build |
| `TRANSIVA_PORT` | Port used by `scripts/deploy-remote.sh` (default 5080) |

Sessions last 24 h idle, 7 days max. Five failed sign-ins in five minutes lock the account for five minutes (HTTP 429). Credentials live in the config file in CE; do not commit it.
