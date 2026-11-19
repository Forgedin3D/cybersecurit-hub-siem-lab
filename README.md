# Windows SIEM and Network Analysis Lab

**CyberSecurit Hub** · Wazuh, Wireshark and Windows PowerShell

This lab investigates two questions a security analyst can answer on a single workstation. Did a monitored Windows file change as reported? After its monitoring agent restarted, did it reconnect and deliver a fresh alert?

**Status as of November 19, 2026** — The deployment checks passed. On `SIEM-01`, the Wazuh manager, indexer and dashboard each reported Ubuntu package version `4.14.10-1` and an active service. The manager saw Windows agent `WIN-LAB` (`001`, `v4.14.10`) check in at `14:45:15 UTC`. Wireshark `4.6.9` lists both `VMnet8` and Ethernet. Wazuh recorded the Windows test file’s creation (rule `554`, level `5`) and its controlled edit (rule `550`, level `7`). Both SHA-256 values in the modified alert matched the independent PowerShell measurements. The Windows file change case is closed as an authorized edit. After a controlled restart, the Windows agent logged a successful reconnection and Wazuh received a fresh file alert. The TCP handshake is the next evidence to verify. [Build log](BUILD-LOG.md)

| Component | Role in the lab |
| --- | --- |
| Windows 11 host | Acts as the monitored endpoint. The Wazuh agent sends telemetry. PowerShell and Event Viewer provide local evidence. |
| Ubuntu Server 24.04 LTS guest | Runs the Wazuh manager, indexer and dashboard together in VMware Workstation Pro. Windows reaches the guest on the VMware NAT network. |
| Wireshark with Npcap on Windows | Captures the agent connection on the VMware virtual adapter. A short physical Ethernet exercise covers DNS on the host's wired connection. |

## Investigations

| Case | Evidence | Analyst decision |
| --- | --- | --- |
| [Windows file integrity](cases/01-windows-file-integrity.md) | PowerShell hashes before and after the edit, Wazuh rule `550`, file sizes and timestamps | Verified that Wazuh detected the operator’s authorized edit to the monitored file. |
| Agent reconnection | The TCP handshake, a timestamped agent log entry and a fresh file-change alert after the restart | Distinguish a working network connection from successful event delivery. |

Start with the [deployment and investigation guide](RUNBOOK.md). Each milestone adds its observed result and a sanitized evidence reference to the [living build log](BUILD-LOG.md). The first release is ready for review when one endpoint is reporting and a reader can follow both investigations from observation to conclusion.
