# Windows SIEM and Network Analysis Lab

**CyberSecurit Hub** · Wazuh, Wireshark and Windows PowerShell

This lab investigates two questions a security analyst can answer on a single workstation. Did a monitored Windows file change as reported? After its monitoring agent restarted, did it reconnect and deliver a fresh alert?

**Status as of November 19, 2026** — The deployment checks passed. On `SIEM-01`, the Wazuh manager, indexer and dashboard each reported Ubuntu package version `4.14.10-1` and an active service. The manager saw Windows agent `WIN-LAB` (`001`, `v4.14.10`) check in at `14:45:15 UTC`. Wireshark `4.6.9` lists both `VMnet8` and Ethernet. Wazuh recorded the Windows test file’s creation (rule `554`, level `5`) and its controlled edit (rule `550`, level `7`). Both SHA-256 values in the modified alert matched the independent PowerShell measurements. The Windows file change case is closed as an authorized edit. After a controlled restart, Wireshark captured the Windows agent’s three-way TCP handshake to the manager. The agent logged its reconnection, and Wazuh alerted on the new test file. [Build log](BUILD-LOG.md)

| Component | Role in the lab |
| --- | --- |
| Windows 11 host | Acts as the monitored endpoint. The Wazuh agent sends telemetry. PowerShell and Event Viewer provide local evidence. |
| Ubuntu Server 24.04 LTS guest | Runs the Wazuh manager, indexer and dashboard together in VMware Workstation Pro. Windows reaches the guest on the VMware NAT network. |
| Wireshark with Npcap on Windows | Captures the agent connection on the VMware virtual adapter. The runbook also describes an optional DNS capture on the host’s wired Ethernet adapter. |

## Investigations

| Case | Evidence | Analyst decision |
| --- | --- | --- |
| [Windows file integrity](cases/01-windows-file-integrity.md) | PowerShell hashes before and after the edit, Wazuh rule `550`, file sizes and timestamps | Verified that Wazuh detected the operator’s authorized edit to the monitored file. |
| [Agent reconnection](cases/02-agent-reconnection.md) | Wireshark stream `1`, frames `113`–`115`, Windows agent message `4102` and a fresh rule `554` alert | Verified that the agent reconnected and delivered an event for a file created after the restart. |

Start with the [deployment and investigation guide](RUNBOOK.md). Each milestone adds its observed result and a sanitized evidence reference to the [living build log](BUILD-LOG.md). Both case notes are ready for portfolio review.
