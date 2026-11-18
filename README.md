# Windows SIEM and Network Analysis Lab

**CyberSecurit Hub** · Wazuh, Wireshark and Windows PowerShell

This lab investigates two questions a security analyst can answer on a single workstation. Did a monitored Windows file change as reported? After its monitoring agent restarted, did it reconnect and deliver a fresh alert?

**Status as of November 18, 2026** — The Wazuh manager, indexer and dashboard are running on `SIEM-01`, an Ubuntu Server 24.04.5 LTS VM. The dashboard shows one active Windows 11 endpoint, `WIN-LAB`, running agent `v4.14.10`. Wireshark `4.6.9` lists both `VMnet8` and the wired Ethernet adapter on Windows. The first investigation will verify a file-change alert against hashes calculated on the endpoint. [Build log](BUILD-LOG.md)

| Component | Role in the lab |
| --- | --- |
| Windows 11 host | Acts as the monitored endpoint. The Wazuh agent sends telemetry. PowerShell and Event Viewer provide local evidence. |
| Ubuntu Server 24.04 LTS guest | Runs the Wazuh manager, indexer and dashboard together in VMware Workstation Pro. Windows reaches the guest on the VMware NAT network. |
| Wireshark with Npcap on Windows | Captures the agent connection on the VMware virtual adapter. A short physical Ethernet exercise covers DNS on the host's wired connection. |

## Planned investigations

| Case | Evidence to collect | Analyst decision |
| --- | --- | --- |
| Windows file change | The local SHA-256 before and after a controlled edit, the Wazuh alert, its rule ID and its UTC time | Decide whether the alert describes the authorized edit to the correct file. |
| Agent reconnection | The TCP handshake, a timestamped agent log entry and a fresh file-change alert after the restart | Distinguish a working network connection from successful event delivery. |

Start with the [deployment and investigation guide](RUNBOOK.md). Each milestone adds its observed result and a sanitized evidence reference to the [living build log](BUILD-LOG.md). The first release is ready for review when one endpoint is reporting and a reader can follow both investigations from observation to conclusion.
