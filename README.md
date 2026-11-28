# Windows SIEM and Network Analysis Lab

**Christopher Estrada · CyberSecurit Hub**

I deployed Wazuh on Ubuntu Server and enrolled a Windows 11 workstation. I used PowerShell, Wazuh alerts and Wireshark captures to investigate a file change, verify that monitoring recovered after an agent restart, and trace a DNS lookup on the workstation’s wired interface.

## Investigations

| Case | Evidence | Finding |
| --- | --- | --- |
| [Windows file integrity](cases/01-windows-file-integrity.md) | PowerShell SHA-256 digests before and after an edit, compared with Wazuh rule `550` | Both digests matched the alert. The file grew from 12 to 24 bytes after the authorized append. |
| [Agent reconnection](cases/02-agent-reconnection.md) | TCP frames `113–115`, Windows agent message `4102` and Wazuh rule `554` for a new test file | The agent reconnected and delivered a fresh event after the restart. |
| [Wired DNS resolution](cases/03-wired-dns.md) | A query and reply in frames `49–50`, compared with Windows `nslookup` | The resolver answered in 12.6247 ms. Both returned IPv4 addresses matched the command output. |

## Lab environment

| Component | Role |
| --- | --- |
| Windows 11 host (`WIN-LAB`) | Runs Wazuh agent 4.14.10, PowerShell and Wireshark 4.6.9 with Npcap. |
| Ubuntu Server 24.04 LTS guest (`SIEM-01`) | Runs the Wazuh manager, indexer and dashboard in VMware Workstation Pro. All three reported version `4.14.10-1` and active services. |
| Capture interfaces | VMware `VMnet8` carried the agent’s connection to the manager on TCP 1514. Physical Ethernet carried the Windows DNS lookup. |

The [runbook](RUNBOOK.md) contains the setup and repeatable test procedures. The [build log](BUILD-LOG.md) records observations, timestamps and discrepancies for each milestone.
