# ARDOP-Burst monitoring (shipped in v1.2.29)

v1.2.29 adds ARDOP configured/running state, scan-channel mode text, and ARDOP connection summaries to the existing status API. v1.2.28 remains the baseline that was running in production; its status parser labeled every scan channel PACTOR.

Assessment recorded 2026-12-15 UTC, before this release was installed: Trimode's mode mask for those channels is 268435466 (PACTOR and ARDOP), and its ARDOP TNC is enabled. Trimode launched one ARDOP-WIN 1.9.1.606 process and reported the ARDOP channels to Winlink.

The staged change adds ARDOP modem configured/running status and scan mode display to the existing `/api/status` and `/api/live-radio` payloads without removing any field. The dashboard adds ARDOP and scan mode rows and shows the protocol on every scan channel. It also parses Trimode ARDOP connection and disconnect events and the latest ARDOP connection summary for display. The existing API routes, WebSocket handling, mobile alert code, power/RF monitoring, and settings are untouched.

Observed log evidence: an ARDOP 2000 connection on 4883.500 kHz completed at 04:49:15 UTC; the summary identifies `ARDOP20`, 228 bytes sent, 88 bytes to CMS, and 0.5 min. This verifies an ARDOP session, not Burst negotiation, throughput accuracy, RF output, SWR, or ALC. The dashboard does not infer Burst mode or calculate throughput from the rounded duration. Live ARDOP session classification is coded from the observed Trimode log strings but has not yet been verified during a connection after deployment.

Staged files: `Publish/Service-ARDOP-Staged/GatewayPulse.exe` and `Publish/Service-ARDOP-Staged/wwwroot/index.html`. Current installed files are backed up at `C:\Users\e_hop\GatewayBackups\ARDOP-Burst_20261215_031020\GatewayPulse-preupdate`. Their hashes match the still-installed files. Deployment requires a brief GatewayPulse-only stop/start and is pending operator approval. Restore the two backed-up files with the service stopped, then start the service to roll back; leave `appsettings.json` and the other monitor services untouched.

Validation: the staged service published successfully; focused scanner/mode tests passed 14/14. The full test suite passed 324/326; two APNs client tests failed in this environment and are unrelated to the ARDOP code. No live Gateway Pulse files or service settings have been changed.
