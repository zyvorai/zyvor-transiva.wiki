# Related Projects

```mermaid
flowchart LR
  C[Chimera simulator] -.-> T
  N[Nutanix AHV] --> T
  V[vSphere] --> T
  T[Transiva: exports, dashboard] --> H[h2kvm: fix and convert]
  H --> G[guestkit: inspection engine]
  H --> L[libvirt / KubeVirt]
```

| Repo | Role |
|---|---|
| [zyvor-transiva](https://github.com/zyvorai/zyvor-transiva) | This repo: discover, export, dashboard, jobs |
| [chimera](https://github.com/zyvorai/chimera) | Simulator; its Nutanix persona served the e2e test and CI |
| [h2kvm](https://github.com/zyvorai/h2kvm) | Takes Transiva's artifact manifest, fixes and converts guests to qcow2, emits libvirt domain XML |
| [guestkit](https://github.com/zyvorai/guestkit) | Offline inspection and repair engine used by h2kvm |
| [zyvor-kryton](https://github.com/zyvorai/zyvor-kryton) and [zyvor-machina](https://github.com/zyvorai/zyvor-machina) | Machines/platform side; the repo docs mention Machina as bare-metal KVM/libvirt host. Kryton is not described in this repo. |
| [zyvor-zorvia](https://github.com/zyvorai/zyvor-zorvia) and [zyvor-kairon](https://github.com/zyvorai/zyvor-kairon) | Kubernetes side. Zorvia is the open-source KubeVirt platform; Kairon appears in the repo only as a deploy target (`--deploy-kairon`). |

Repo docs also mention Scout (readiness scoring), Zeus OS and netevd. Link names differ in places in the repo docs (for example `zyvor-h2kvm`); verify the URLs above before publishing.
