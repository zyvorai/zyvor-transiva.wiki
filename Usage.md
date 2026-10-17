# Usage

## vSphere (interactive)

```bash
./bin/hyperexport --config config.yaml
```

## Daemon and job control

```bash
./bin/hypervisord --config config.yaml     # flags: --config --addr --log-level --disable-web --no-auth --version
hyperctl status
hyperctl list   --provider nutanix
hyperctl info   --provider nutanix --vm web-prod-01
hyperctl export --provider nutanix --vm web-prod-01 \
  --output /var/lib/transiva/nutanix --mounts 'default-container-12345:/mnt/nutanix/default' --resolve-containers
hyperctl submit --provider nutanix --vm web-prod-01 --output ... --mounts ... --resolve-containers --pipeline
hyperctl query -status running
hyperctl watch <job-id>
```

The daemon address in the example config is `0.0.0.0:8080`. Because the API requires sign-in or an API key, scripted calls need `X-API-Key` (set `TRANSIVA_API_KEY`) or a development daemon with `--no-auth`.

## Nutanix standalone

```bash
hyperexport --provider nutanix -vm web-prod-01 -output /var/lib/transiva/nutanix \
  -mounts 'default-container-12345:/mnt/nutanix/default'
hyperexport --provider nutanix --batch vms.txt -mounts ... -output ...   # one VM per line
go run ./cmd/nutanix-pickup --prism prism.example.com --user admin --pass 'xxx' \
  --format pickup-plan --resolve-containers --out plan.json
```

## REST

Described in `openapi.yaml`. Nutanix-related routes from `docs/nutanix.md`: `GET /vms/list`, `GET|POST /vms/info`, `POST /vms/export`, `GET /providers/list`, `GET /providers/capabilities`, `POST /jobs/submit` (use `provider: nutanix`, `export_method: nutanix`). `/health` is unauthenticated.

## Dashboard

Open the dashboard (docs reference `/web/dashboard/`), sign in, use **New export** (Nutanix listed first, vSphere second), and follow progress on the **Jobs** page, which shows h2kvm stages and conversion progress for Nutanix jobs (commits #43, #46).

## Nutanix exit, end to end

`scripts/e2e-nutanix-exit.sh user@host` runs export, h2kvm conversion and boot on libvirt (optionally KubeVirt) against Chimera's Nutanix simulator. See [[Architecture]] and [[Troubleshooting]].
