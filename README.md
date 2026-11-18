# Windows SIEM and Network Analysis Lab

**CyberSecurit Hub** · Wazuh, Wireshark and Windows PowerShell

This lab investigates two questions a security analyst can answer on a single workstation. Did a monitored Windows file change as reported? After its monitoring agent restarted, did it reconnect and deliver a fresh alert?

**Status as of November 18, 2026** — The Windows host passed the virtualization and storage checks. The Ubuntu Server 24.04.5 installer has booted in `SIEM-01` under Workstation Pro 26H1u1. The guest received an IPv4 address through DHCP and reached the Ubuntu archive mirror. The Ubuntu installer preview now assigns `63.997G` of the 64 GB virtual disk to the ext4 root partition. The next checkpoint is first login after installation. The [build log](BUILD-LOG.md) records milestone results as they occur.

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
