# Releases

There is no CHANGELOG file in the repo; this is taken from `git log` and the `v0.2.0` tag (commit dated 2026-10-17). Release automation is in `.github/workflows/release.yml` (tarball, RPMs).

## v0.2.0 and recent work

- Nutanix: the h2kvm pipeline runs and lands the VM on libvirt; credentials no longer in the URL (#41). Jobs page follows h2kvm stages and conversion progress (#43). Job ends with "Migration complete"; a failed pipeline fails the job (#46). A port in the job's Prism address overrides the default (#42).
- Auth: real PAM password checks, failing closed (#36); sessions survive refresh and restart (#35); API requires sign-in or API key by default (#38).
- Dashboard: New export lists Nutanix first (#39); WebSocket fixes (#44, #45); Zyvor brand mark (#37).
- CI and packaging: data race in h2kvm output fixed, Docker Go 1.27, RPM dependency fixes, spec version 0.2.0 (#47, #48); release RPM jobs fixes (0eae5702, on branch `fix/release-pipeline`, may not be in the tag).
- Docs/test: Exit Nutanix pages and case study (7 of 7 stages, 747 s, against Chimera's simulator).

Full list: https://github.com/zyvorai/zyvor-transiva/commits/main
