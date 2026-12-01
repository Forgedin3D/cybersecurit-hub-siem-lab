# Windows SIEM and Network Analysis Lab

**Christopher Estrada · CyberSecurit Hub**

I deployed Wazuh on Ubuntu Server and enrolled a Windows 11 workstation. I compared Windows records with Wazuh alerts to investigate a file change, agent reconnection and failed sign-in. I also traced a Windows web request in Wireshark and verified a Chrome security update against Wazuh’s package inventory.

## Investigations

For alert triage, start with the [failed Windows sign-in](cases/05-windows-failed-sign-in.md). For vulnerability management, the [Chrome case](cases/06-chrome-vulnerability-triage.md) shows how I verified the update on the workstation and in Wazuh.

| Case | Evidence | Finding |
| --- | --- | --- |
| [Windows file integrity](cases/01-windows-file-integrity.md) | PowerShell SHA-256 digests before and after an edit, compared with Wazuh rule `550` | Both digests matched the alert. The file grew from 12 to 24 bytes after the authorized append. |
| [Agent reconnection](cases/02-agent-reconnection.md) | TCP frames `113–115`, Windows agent message `4102` and Wazuh rule `554` for a new test file | The agent reconnected and delivered a fresh event after the restart. |
| [Wired DNS resolution](cases/03-wired-dns.md) | A query and reply in frames `49–50`, compared with Windows `nslookup` | The resolver answered in 12.6247 ms. Both returned IPv4 addresses matched the command output. |
| [DNS to HTTPS](cases/04-dns-to-https.md) | DNS frames `800–801`, TCP handshake `1041–1043`, TLS hellos `1044` and `1046`, and curl output | The workstation reached a returned IPv4 address, negotiated TLS 1.3 for `example.com` and received HTTP `200`. |
| [Failed Windows sign-in](cases/05-windows-failed-sign-in.md) | Windows Security event `4625` and the Wazuh alert both carry record ID `1607331` | Rule `60122` detected the attempt. Windows substatus `0xC0000064` identified the nonexistent account. A follow-up search in both sources found the same failure and no successful sign-in for the test name in the 15-minute window. |
| [Critical Chrome update](cases/06-chrome-vulnerability-triage.md) | Before-and-after Chrome versions, a scheduled Syscollector scan and a follow-up vulnerability lookup | Wazuh picked up build `158.0.8127.89` after the update from `158.0.8127.37`. The Critical finding for `CVE-2026-134401` cleared on the workstation. |
| [ClamAV detection rule test](cases/07-clamav-ruleset-test.md) | Two synthetic records from the same `clamd` process, tested separately in Wazuh | Both inputs decoded. The `FOUND` line matched rule `52502` at level `8`. The clean `OK` control ended after Phase 2. |
| [RID-01 source continuity](cases/08-rid01-wazuh-source-continuity.md) | RID-01 receiver records and a Wazuh alert matched by event ID | Disconnecting the ESP32 beacon produced one level 5 alert while the Ruko kept updating. The beacon returned to its original slot, and two rescans produced zero additional loss alerts. |

## Lab environment

| Component | Role |
| --- | --- |
| Windows 11 host (`WIN-LAB`) | Runs Wazuh agent 4.14.10, PowerShell and Wireshark 4.6.9 with Npcap. |
| Ubuntu Server 24.04 LTS guest (`SIEM-01`) | Runs the Wazuh manager, indexer and dashboard in VMware Workstation Pro. All three reported version `4.14.10-1` and active services. |
| Capture interfaces | VMware `VMnet8` carried the agent’s connection to the manager on TCP 1514. Physical Ethernet carried the DNS queries and the follow-up HTTPS connection. |

The [runbook](RUNBOOK.md) contains the setup and repeatable test procedures. The [build log](BUILD-LOG.md) records observations, timestamps and discrepancies for each milestone.
