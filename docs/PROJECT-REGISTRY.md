# Project registry

Checked 2026-12-14 9:58 PM Pacific. GitHub is the source of truth. This file is the place to confirm what production is running before a change.

## Gateway Pulse

| | |
| --- | --- |
| GitHub | https://github.com/ReaperGhost187/GatewayPulse |
| Production host | RMS_GATEWAY (`100.80.251.54`), service `GatewayPulse` |
| Production binary | `C:\Program Files (x86)\Gateway Pulse\Service\GatewayPulse.exe` |
| Production baseline | **v1.2.28** |
| Production commit | `f5e501ea2a6801506dc5d9edcab264ba253e542d` |
| Binary | 47,437,436 bytes, SHA-256 `0294CE47C1C3FF028DAB2AA66036449162D5EAA045A9FDC24B1F407147A0982E`, written 2026-09-25 23:47 UTC |
| Product version string | `1.0.0+f5e501ea2a6801506dc5d9edcab264ba253e542d` |
| Installer version | `GatewayPulse.iss` on that commit says 1.2.28 |

Do not replace this binary with the v1.2.26 release. GitHub `main` and the latest GitHub release are still v1.2.26 (`eb1cf67e48738eca7ee1e72dcd01f82c47fcbf1e`, tag `v1.2.26`). The matching production history is on `feature/station-history` at `f5e501ea`.

### Source trees

| Tree | Role |
| --- | --- |
| `C:\Users\e_hop\source\GatewayPulse-rc-6dff73c` | Gateway checkout at `f5e501ea` (detached). Original v1.2.28 source. |
| `E:\DEV\GatewayPulse-v129` | Local branch `release/v1.2.29` for the CPU and ARDOP-Burst work. |
| `E:\DEV\GatewayPulse_v2_Multi_Device_Power` | Older v1.2.26 checkout. Not the production source. It has unrelated local edits; leave them. |
| `E:\DEV\GatewayPulse_v1_Simple_Operator_Dashboard` | Historical v1 tree. Not production. |

### Backups of the running v1.2.28 install

- `C:\Users\e_hop\GatewayBackups\v1.2.28-running-20261214` (full `Gateway Pulse` program folder)
- `C:\Users\e_hop\GatewayBackups\ARDOP-Burst_20261215_031020\GatewayPulse-preupdate` (`GatewayPulse.exe` and `index.html`)

Rollback of a bad service update: stop only the `GatewayPulse` service, restore `GatewayPulse.exe` and `wwwroot\index.html` from the full backup, leave `appsettings.json` and the radio applications alone, then start `GatewayPulse`.

### v1.2.29 (not production)

Local commit `1202372faa464e3262557e3c916bc1a56352edfc` on `release/v1.2.29`. Tests: 329 passed. Not deployed, not tagged `v1.2.29`, not pushed, no GitHub release. It becomes production only after gateway verification.

## Related repositories

| Project | GitHub | Notes |
| --- | --- | --- |
| Gateway Pulse Companion | https://github.com/ReaperGhost187/GatewayPulse-Companion | Private iOS app. Not this service release. |
| Gateway Pulse site | https://github.com/ReaperGhost187/Gatewaypulse.net-page- | Private site. Not this service release. |

## Release rule

Commit, tag, and push only a release that has been verified in production. Update this registry when that happens: version, commit, tag, release URL, and rollback path.
