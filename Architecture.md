# Architecture

```mermaid
flowchart LR
  V[vSphere] --> T
  N[Nutanix AHV] --> T
  T["Transiva: transivad + dashboard + CLI"] -->|artifact-manifest.json| H[h2kvmctl --manifest]
  H --> K[KVM / libvirt / KubeVirt]
```

## Components (cmd/)

- `hypervisord` (transivad): REST API, job queue, WebSocket progress, web dashboard, PAM sign-in.
- `hyperexport` (transivaexport): CLI exporter.
- `hyperctl` (transivactl): job control client.
- `nutanix-pickup`: standalone Nutanix discovery/pickup plan.
- Also in `cmd/`: `hyperconvert`, `hypersdk-dashboard`, `hypersdk-operator`, `network-monitor-demo`, `completion`. Not described here; see their source.
- Providers live under `providers/` (`vsphere`, `nutanix`, `common`).

## Nutanix flow (docs/nutanix.md)

1. Prism Central v4 API returns VM and disk metadata (disk UUIDs, container IDs).
2. Storage containers are NFS-mounted on the export host; disks are found under `.acropolis/vmdisk/<uuid>/`. It is not a live API pull of disk bytes.
3. `qemu-img convert` writes qcow2/raw per disk and `artifact-manifest.json`. Phases: connecting, locating, converting, manifest, completed.
4. With the pipeline enabled, the manifest is passed to `h2kvmctl --manifest`, and the VM can be landed on libvirt. A failed h2kvm pipeline fails the job (v0.2.0 era fix #46).

## Auth

Every API route except `/health`, dashboard files and `/api/login` needs a session token or API key (#38).
