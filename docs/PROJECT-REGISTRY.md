# Project registry

Checked 2026-12-14 10:20 PM Pacific. GitHub is the source of truth. This file is the place to confirm what production is running before a change.

## Gateway Pulse

| | |
| --- | --- |
| GitHub | https://github.com/ReaperGhost187/GatewayPulse |
| Production host | RMS_GATEWAY (`100.80.251.54`), service `GatewayPulse` |
| Production binary | `C:\Program Files (x86)\Gateway Pulse\Service\GatewayPulse.exe` |
| Production version | **v1.2.29** |
| Production commit | `50668e90a54e5dabaee65322182ef2bddbc4b276` (tag `v1.2.29`) |
| GitHub release | https://github.com/ReaperGhost187/GatewayPulse/releases/tag/v1.2.29 |
| Binary | 47,571,748 bytes, SHA-256 `E7AAA3693173B246BB9C21398873DDB4A6C0BD0D591A4DF7CE91C83C53AB50DD` |
| Product version string | `1.0.0+50668e90a54e5dabaee65322182ef2bddbc4b276` |
| Deployed | 2026-12-14 10:11 PM Pacific, in place. `appsettings.json` was not changed. |

Do not replace this binary with v1.2.26 or v1.2.28. GitHub `main` is still v1.2.26 (`eb1cf67e48738eca7ee1e72dcd01f82c47fcbf1e`). The release branch is `release/v1.2.29`. The previous production commit remains tag `v1.2.28` at `f5e501ea2a6801506dc5d9edcab264ba253e542d`.

### Source trees

| Tree | Role |
| --- | --- |
| `C:\Users\e_hop\source\GatewayPulse-rc-6dff73c` | Gateway checkout at `f5e501ea` (detached). Original v1.2.28 source. |
| `E:\DEV\GatewayPulse-v129` | Local branch `release/v1.2.29` for the CPU and ARDOP-Burst work. |
| `E:\DEV\GatewayPulse_v2_Multi_Device_Power` | Older v1.2.26 checkout. Not the production source. It has unrelated local edits; leave them. |
| `E:\DEV\GatewayPulse_v1_Simple_Operator_Dashboard` | Historical v1 tree. Not production. |

### Backups

- `C:\Users\e_hop\GatewayBackups\v1.2.29-predeploy-20261215-061127` (the v1.2.28 exe and wwwroot taken immediately before this deploy)
- `C:\Users\e_hop\GatewayBackups\v1.2.28-running-20261214` (full `Gateway Pulse` program folder)
- `C:\Users\e_hop\GatewayBackups\ARDOP-Burst_20261215_031020\GatewayPulse-preupdate` (`GatewayPulse.exe` and `index.html`)

Rollback of this deploy: stop only the `GatewayPulse` service, restore `GatewayPulse.exe` and `wwwroot` from `C:\Users\e_hop\GatewayBackups\v1.2.29-predeploy-20261215-061127`, leave `appsettings.json` and the radio applications alone, then start `GatewayPulse`. The full v1.2.28 folder backup is still the fallback behind that.

### v1.2.29 verification

Deployed by copying the published service executable and `wwwroot` over the running install. The Inno installer was not used, because it targets `C:\Program Files\Gateway Pulse` and this host runs from `Program Files (x86)`.

RMS Trimode (pid 13184), RMS Relay (pid 11592), and ARDOP (pid 4688) stayed running. Victron and LP-100 collectors came back under new process ids. `/api/status` reported relay, Trimode, and ARDOP running, and answered in 213 ms at five minutes.

CPU on the 2-core Celeron, before the swap: 85–100% total, processor queue 30–40, Gateway Pulse holding about a full core, working set about 903 MB. Five minutes after: queue 0, total CPU 48%, Gateway Pulse about 6% of one core. A later sample was 43% total and about 5% of one core for Gateway Pulse. The rest was ARDOP and RustDesk. The log-parse peg is gone. Total CPU stays above 5% while those other programs are active.

CI-V on COM9 logged `UnauthorizedAccess` for about three minutes after startup, then stopped.

## Related repositories

| Project | GitHub | Notes |
| --- | --- | --- |
| Gateway Pulse Companion | https://github.com/ReaperGhost187/GatewayPulse-Companion | Private iOS app. Not this service release. |
| Gateway Pulse site | https://github.com/ReaperGhost187/Gatewaypulse.net-page- | Private site. Not this service release. |

## Release rule

Commit, tag, and push only a release that has been verified in production. Update this registry when that happens: version, commit, tag, release URL, and rollback path.
