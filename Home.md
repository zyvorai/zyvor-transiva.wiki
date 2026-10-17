# Transiva

Transiva Community Edition is a Go control plane that discovers VMs on VMware vSphere and Nutanix AHV, exports their disks as jobs, and hands the artifacts to [h2kvm](https://github.com/zyvorai/h2kvm) for conversion. It is Apache-2.0, needs no guest agent, and leaves the source VM untouched.

Latest version: **v0.2.0**. Repository: https://github.com/zyvorai/zyvor-transiva

## Who it is for

Teams moving VMs off vSphere or Nutanix AHV onto KVM/libvirt or KubeVirt, from a lab or single host. Fleet-scale features (CBT, waves, SSO, more providers) are in the commercial Transiva Platform, not this repo (see the README edition table).

## Quickstart

```bash
git clone https://github.com/zyvorai/zyvor-transiva.git && cd zyvor-transiva
./scripts/build.sh
cp config.example.yaml config.yaml     # edit for your endpoint
./bin/hyperexport --config config.yaml # vSphere, interactive
```

Requires Go 1.27+. For Nutanix and the daemon see [[Usage]].

## Pages

[[Install]] · [[Usage]] · [[Configuration]] · [[Architecture]] · [[Releases]] · [[Troubleshooting]] · [[Contributing]] · [[Related-Projects]]

This wiki was drafted from the repository contents; the README and `docs/` remain the source of truth.
