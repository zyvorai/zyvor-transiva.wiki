# Troubleshooting

Only issues evidenced in the repo docs and history.

| Symptom | Cause / fix |
|---|---|
| Every dashboard sign-in refused with 503 | Binary built without the `pam` tag (default build, release binaries, RPM, container images). Rebuild with `-tags pam` on Linux with PAM headers, run as root. |
| 401 from the API | No session token or API key. Send `X-API-Key` (`TRANSIVA_API_KEY`), or use `--no-auth` on a dev daemon. |
| 429 on sign-in | Account locked 5 minutes after 5 failures in 5 minutes. |
| Nutanix export finds no disk | Storage containers must be NFS-mounted and mapped via `mounts`; `qemu-img` must be on PATH. |
| Prism on a non-default port | Fixed in #26 and #42; include the port in the address. |
| Dashboard WebSocket drops in a browser | Fixed in #45 (subprotocol selection); update. |
| Converted Ubuntu guest boots with no network | Per `docs/case-study-nutanix-exit-linux.md`, fixed in h2kvm with a DHCP fallback netplan file. |
| `h2kvmctl` rejects a bare manifest path | The pipeline must call it with `--manifest` (test in `providers/common/pipeline_test.go`). |

Known limit: the end-to-end run used Chimera's Nutanix simulator, not a real cluster. Report bugs at https://github.com/zyvorai/zyvor-transiva/issues.
