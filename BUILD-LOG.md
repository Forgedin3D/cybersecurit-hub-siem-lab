# Living build log

This is the project record. At each milestone, append the result while the evidence is available, update its status below, and commit and push both together. An unexpected result belongs in the same day's entry. Record the fix and retest when they happen.

| Milestone | Status | Completion evidence |
| --- | --- | --- |
| M0 · Scope and repository | Documented · 2026-11-18 | Separate repository, architecture, test procedures and this log |
| M1 · SIEM and endpoint | Verified · 2026-11-19 | Dashboard accessible, Windows agent active, UTC observation time and installed versions recorded |
| M2 · Windows file change | Verified · 2026-11-19 | Rule `550` reported the authorized edit. Both alert SHA-256 values matched PowerShell. [Case note](cases/01-windows-file-integrity.md) |
| M3 · Network investigation and portfolio summary | Verified · 2026-11-19 | Stream `1`, frames `113`–`115`, agent message `4102` and fresh file alert `554`. Both cases are linked from the README. [Reconnect case](cases/02-agent-reconnection.md) |
| M3 follow-up · Wired Ethernet DNS | Verified · 2026-11-23 | Frames `49` and `50` matched by transaction ID `0x0002`. Both returned IPv4 addresses matched `nslookup`. [Case note](cases/03-wired-dns.md) |
| M3 follow-up · DNS to HTTPS | Verified · 2026-11-28 | DNS frames `800–801`, TCP handshake `1041–1043`, TLS 1.3 in frame `1046` and HTTP `200` at the client. [Case note](cases/04-dns-to-https.md) |
| Case 05 · Windows sign-in investigation | Verified · 2026-11-28 | Windows Security record `1607331` matched the Wazuh alert for agent `001`. The target was an unused account and the alert reported substatus `0xC0000064`. [Case note](cases/05-windows-failed-sign-in.md) |
| Case 05 follow-up · Subsequent logon search | Verified · 2026-11-29 | The [two searches](RUNBOOK.md#check-for-a-successful-logon-after-the-failure) returned the same failed sign-in and zero successes for the test name. Windows covered 15 minutes and Wazuh covered the surrounding seven days. |
| Case 06 · Windows vulnerability triage | Verified · 2026-11-29 | Chrome updated from `158.0.8127.37` to `158.0.8127.89`. After a scheduled scan, Wazuh showed the patched package version and zero hits for the Critical finding. [Case note](cases/06-chrome-vulnerability-triage.md) |
| Case 07 · ClamAV ruleset test | Verified · [2026-11-30](#2026-11-30--positive-and-clean-clamav-samples-verified) | Both synthetic logs decoded as `clamd`. `FOUND` matched rule `52502`, level `8`. The `OK` control ended after Phase 2. [Test results](cases/07-clamav-ruleset-test.md#test-inputs-and-observed-results) |
| Case 08 · RID-01 source continuity | Verified · 2026-12-01 | An ESP32 power interruption produced one loss alert under rule `100810` while the Ruko remained active. [Case note](cases/08-rid01-wazuh-source-continuity.md) |

## 2026-11-18 · M0 · Project kickoff

- Selected the Windows 11 desktop as the analyst workstation and monitored endpoint. The planned guest is Ubuntu Server 24.04 LTS with the Wazuh all-in-one deployment on VMware NAT.
- Selected Wireshark on the host so an analyst can choose the VMware interface for agent traffic or the wired interface for a DNS lookup.
- The first release covers two investigations. The repository starts private. Raw captures, host identifiers and installation credentials stay on the lab PC. Sanitized observations can support a later portfolio release.
- Completed the architecture and [runbook](RUNBOOK.md). Next observation is the desktop's virtualization status and available SSD space. Software versions and measurements will come from the deployed systems.

## 2026-11-18 · M1 · Windows host readiness

- Windows Task Manager showed an AMD Ryzen 9 9950X3D with 16 cores and 32 logical processors, virtualization enabled, and 31.1 GB of memory visible to Windows.
- The operator selected the NVMe `C:` volume for the VM. File Explorer showed 1.17 TB free of 1.81 TB. The planned allocation is 4 vCPUs, 8 GiB RAM and a 64 GiB growable virtual disk.
- Installer selections are VMware Workstation Pro 26H1 Update 1 for the Windows host (build `25688693`) and Ubuntu Server 24.04.5 LTS AMD64 (`ubuntu-24.04.5-live-server-amd64.iso`) for the guest. [Broadcom release reference](https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/38288) · [Ubuntu release files](https://releases.ubuntu.com/24.04.5/)
- The operator reported opening the terms link and resetting browser cookies, then successfully downloading and launching the Windows installer.
- The expected Workstation application folder is `C:\Program Files\VMware\VMware Workstation\`.

## 2026-11-18 · M1 · Workstation first launch and Ubuntu installation media

- The About window on the Windows 11 Home 64-bit host showed VMware Workstation Pro 26H1u1, version `26.0.1.25688693`.
- The operator confirmed the Ubuntu Server ISO was in Downloads. File Explorer showed `ubuntu-24.04.5-live-server-amd64` with a displayed size of 3.79 GB.
- The operator confirmed creating `C:\VMs\SIEM-01`. Before the wizard was finished, Customize Hardware showed 8 GB of memory, four total vCPUs and one NAT network adapter. The SATA CD/DVD settings showed the Ubuntu Server image selected in Downloads and **Connect at power on** checked.

## 2026-11-18 · M1 · First installer boot and guest networking

- The VMware Processors pane showed one processor with four cores, for a total of four vCPUs.
- `SIEM-01` booted the Ubuntu Server 24.04.5 installer. The operator selected English for the language and keyboard layout. The installation-type screen showed the standard Ubuntu Server option selected and the third-party driver search unchecked.
- On the Network configuration screen, the operator observed a DHCPv4 address on the Ethernet interface `ens33` with the VM set to NAT.
- The installer's mirror test passed for `http://us.archive.ubuntu.com/ubuntu/`. It fetched 252 kB of repository metadata, confirming that the guest could reach the package mirror over its NAT connection.

## 2026-11-18 · M1 · Guest storage review

- At Guided storage configuration, the Ubuntu installer showed `/dev/sda` at `64.000G` as the selected disk. LVM was checked and LUKS encryption was unchecked when the screen was reviewed.
- In the first storage preview, `/boot` had `2.000G` and the root filesystem `/` had `30.996G` on the ext4 logical volume `ubuntu-lv`. The installer listed another `31.000G` as free in the `ubuntu-vg` volume group. That space was still outside the root filesystem.
- After the operator cleared the LVM checkbox, the revised preview showed two partitions on the `64.000G` virtual disk `/dev/sda`. Partition 1 was a `1.000M` BIOS GRUB spacer. Partition 2 allocated `63.997G` directly to an ext4 filesystem mounted at `/`, matching the planned root allocation.
- The installer advanced to Profile configuration, where the server name was set to `siem-01`.

## 2026-11-18 · M1 · Installer SSH configuration

- The operator skipped Ubuntu Pro. On the SSH screen, **Install OpenSSH server** and **Allow password authentication over SSH** were selected, and the installer listed no authorized keys.
- On the installer reboot, the console reported a failed unmount of `/cdrom` and prompted for removal of the installation medium. The runbook documents how to disconnect the virtual CD/DVD while the VM is running.

## 2026-11-18 · M1 · First login to the installed guest

- The Ubuntu Server 24.04.5 LTS console accepted a local login. `hostnamectl --static` returned `siem-01`.
- `df -h /` showed `/dev/sda2` mounted at `/` with `63G` total and `53G` available. This verifies that the installed system boots from the planned root partition on the virtual disk.
- The first-boot banner identified kernel `6.8.0-149-generic` on `x86_64` and reported 29 available package updates. The runbook records the update and deployment commands.

## 2026-11-18 · M1 · Windows capture tools

- The **Choose Components** screen identified the Windows installer as Wireshark `4.6.9 x64`. Wireshark, TShark and Etwdump were selected in the screenshot. The runbook also describes optional SSH capture from the Ubuntu guest.
- The Windows installer then launched the bundled Npcap `1.88` setup. Its options screen initially showed all three boxes unchecked. The final driver selections and capture interface list await verification.

## 2026-11-18 · M1 · First SSH host-key verification

- The operator confirmed the ED25519 fingerprint from the Ubuntu VM console matched the value shown by the Windows SSH client. After the operator accepted it, the client reported that the host key had been saved. It then reported `Connection aborted` on port 22 and returned to PowerShell before displaying a password prompt.
- The next check is an authenticated SSH retry. If the problem recurs, the Ubuntu SSH service journal can provide evidence of the cause. Wazuh service state and Windows agent enrollment are still pending.

## 2026-11-18 · M1 · SSH retry and Wazuh service checks

- A second SSH connection from Windows PowerShell reached the shell on `siem-01` after password authentication. The Ubuntu 24.04.5 LTS login banner displayed `2026-11-18 18:16:43 UTC` and reported zero immediately available package updates.
- In a separate guest shell screenshot, `systemctl is-active wazuh-manager wazuh-indexer wazuh-dashboard` returned three `active` lines, one for each named service.
- The operator confirmed that Wireshark and Npcap finished installing on Windows. Visibility of the wired Ethernet and VMware NAT adapters in Wireshark still needs verification.
- The next check is to sign in to the dashboard from Windows, enroll `WIN-LAB`, and record its connection status, the installed manager and agent versions, and the UTC observation time.

## 2026-11-18 · M1 · Windows agent enrollment and capture interfaces

- In elevated Windows PowerShell 5.1, the operator ran the dashboard's deployment command for `wazuh-agent-4.14.10-1.msi` with the agent name `WIN-LAB`. `NET START Wazuh` reported a successful service start. `Start-Service WazuhSvc` then returned to the prompt without an error.
- The operator opened the HTTPS dashboard from Windows after acknowledging the certificate warning on first access. The Endpoints page showed one active agent. The row contained the following fields.

| Agent ID | Name | Operating system | Group | Agent version | Status |
| --- | --- | --- | --- | --- | --- |
| `001` | `WIN-LAB` | Windows 11 Home | `default` | `v4.14.10` | Active |

- Wireshark `4.6.9` listed both `VMware Network Adapter VMnet8` and `Ethernet`. The status bar displayed `No Packets` on the welcome screen. The planned reconnect capture will use `VMnet8` and the wired DNS exercise will use `Ethernet`.
- At the next session, record the installed Wazuh server package versions and a UTC observation of the agent's active status. The first investigation will compare a controlled file edit on Windows with its Wazuh alert.

## 2026-11-19 · M1 · SIEM deployment verified

The UTC clock on `siem-01` read `2026-11-19 14:45:14 UTC` at the start of the SSH checks. `dpkg-query` reported the installed packages below, and `systemctl is-active` returned `active` for each service.

| Ubuntu package | Installed version | Service state |
| --- | --- | --- |
| `wazuh-manager` | `4.14.10-1` | `active` |
| `wazuh-indexer` | `4.14.10-1` | `active` |
| `wazuh-dashboard` | `4.14.10-1` | `active` |

The manager's `agent_control -i 001` output identified `WIN-LAB`, status `Active`, client `Wazuh v4.14.10`. Its last keepalive was `1795099515` (`2026-11-19 14:45:15 UTC`). This confirms the manager saw the enrolled endpoint during the check and completes the deployment milestone.

## 2026-11-19 · M2 · Windows test directory

Elevated Windows PowerShell returned `C:\CyberSecuritLab\Watched` as the directory's `FullName`. The operator's Notepad screenshot showed the lab path as a `<directories>` entry directly inside `<syscheck>`, immediately above `<disabled>no</disabled>`, with `check_all="yes"` and `realtime="yes"`. The next observation is the agent log after saving and restarting the service. The first file-change alert and its independent SHA-256 comparison are pending.

## 2026-11-19 · M2 · Real-time monitoring on WIN-LAB

The operator restarted `WazuhSvc` and reported that `Get-Service` returned `Running`. Three entries in the Windows agent log verified the monitoring configuration. Times are as displayed by the endpoint.

| Windows log time | Message | Observation |
| --- | --- | --- |
| `08:09:37` | `6003` | The agent loaded `c:\cybersecuritlab\watched` with `hash_sha256` and `realtime` among its options. |
| `08:09:44` | `6009` | The file integrity monitoring scan finished. |
| `08:09:44` | `6012` | Real-time file integrity monitoring started. |

On the first paste of the log query, the variable assignment appeared after a pipe and PowerShell returned `ExpressionsMustBeFirstInPipeline`. Typing the query in order returned the entries above. The next observation is the creation alert for a new sample and the independent SHA-256 of its first contents.

## 2026-11-19 · M2 · File creation baseline

On `WIN-LAB`, PowerShell generated the run ID `3a84367d` and wrote one ASCII line, `revision=1`, to a new file in the monitored directory. The operator recorded the file's UTC creation time and SHA-256. Both the dashboard's Events table and the endpoint's recent events showed the same file addition.

| Evidence | Observed value |
| --- | --- |
| Windows file | `C:\CyberSecuritLab\Watched\policy-3a84367d.txt` |
| Windows creation time | `2026-11-19T15:29:35.5017477Z` |
| PowerShell SHA-256 before the edit | `D6B3708B0FC20638C19988464564709A63F7B0CBB9C5DE660B7126C96BF97D58` |
| Wazuh endpoint | `WIN-LAB` (agent `001`), active |
| Wazuh path and event | `c:\cybersecuritlab\watched\policy-3a84367d.txt`, `added` |
| Wazuh alert | Rule `554`, level `5`, “File added to the system.” |
| Dashboard event time as displayed | `2026-11-19 08:29:23.756` |

Recomputing SHA-256 over the ASCII bytes `revision=1\r\n` reproduced the PowerShell digest. The agent and path tie the dashboard alert to the authorized creation. If the dashboard used Phoenix time (UTC−07:00), its displayed event time falls about 11.75 seconds before the Windows creation timestamp. The timing difference is unresolved, so delivery latency remains unmeasured.

The controlled edit is next. Compare `syscheck.sha256_before` on the modified alert with the baseline above, and `syscheck.sha256_after` with a new PowerShell hash from the same path.

## 2026-11-19 · M2 · Controlled Windows file edit

On `WIN-LAB` (agent `001`), `Add-Content` appended `revision=2` to `C:\CyberSecuritLab\Watched\policy-3a84367d.txt`. The file now held two ASCII lines. The endpoint dashboard showed the earlier `added` event and a new `modified` event for that same path.

| Observation | Recorded value |
| --- | --- |
| Windows last write in UTC | `2026-11-19T15:46:59.9419058Z` |
| PowerShell SHA-256 after the edit | `D39E26B39E22CBEC9DEB54210C23033EF7673ED1B4BDE7B2EE102E06BC86B79A` |
| Wazuh file inventory after the edit | 24 bytes, SHA-256 `d39e26b39e22cbec9deb54210c23033ef7673ed1b4bde7b2ee102e06bc86b79a` |
| Wazuh inventory last modified, as displayed | `2026-11-19 08:46:59.000` |
| Wazuh modified alert, as displayed | `2026-11-19 08:46:46.230` · rule `550` · level `7` · “Integrity checksum changed.” |

The 24 bytes in `revision=1\r\nrevision=2\r\n` reproduced the SHA-256 shown by both PowerShell and Wazuh inventory. The operator's append accounts for the content change. If the dashboard used Phoenix time (UTC−07:00), the modified alert appears about 13.71 seconds before Windows' last-write time. Delivery latency remains unmeasured.

The remaining check is to expand the `08:46:46.230` modified event and compare its `syscheck.sha256_before` and `syscheck.sha256_after` with the two PowerShell digests. The screenshots show the current inventory digest and the event list.

## 2026-11-19 · M2 · File integrity alert verified

The expanded rule `550` alert identified `WIN-LAB` (`001`), the exact test path and real-time monitoring. Its `syscheck.sha256_before` matched the PowerShell baseline, and its `syscheck.sha256_after` matched the PowerShell hash taken after the append. The alert recorded the size increasing from 12 to 24 bytes. The operator’s `revision=2` append accounts for the change. M2 is closed as a verified, authorized lab edit.

The Unix file modification times in the alert confirm that the dashboard displayed those fields at UTC−07:00. The alert time and the Windows last-write time differ by about 13.71 seconds. The case note preserves both timestamps and both SHA-256 values. [Windows file integrity case](cases/01-windows-file-integrity.md)

The next investigation will correlate a controlled agent restart with a TCP handshake, a Windows agent log entry and a fresh file alert.

## 2026-11-19 · M3 · Existing agent connection on VMnet8

A Windows capture on `VMware Network Adapter VMnet8` showed traffic in both directions between `WIN-LAB` and `SIEM-01`. Frame `23` went from the Windows client’s temporary port `53634` to the manager’s TCP port `1514`. Frame `24` returned from `1514` to `53634`. Both carried data with `PSH, ACK` set.

These frames establish that the adapter can see the existing connection. The next capture will start before the controlled restart to record the new handshake, the agent’s reconnection log entry and delivery of a fresh file alert. [Capture and display filter instructions](RUNBOOK.md#session-3--investigate-a-monitoring-agent-reconnect)

## 2026-11-19 · M3 · Agent reconnect and fresh alert

With Wireshark recording on `VMnet8`, the operator recorded a UTC time in Windows PowerShell, restarted `WazuhSvc` once and created a new file after real-time monitoring resumed.

| Source | Observation on November 19 |
| --- | --- |
| PowerShell | Pre-restart time `19:04:04.6262196Z`. The service restart command followed this timestamp. |
| Windows agent log | At `12:04:24` Phoenix time (`19:04:24Z`), message `4102` confirmed a connection to `SIEM-01` over TCP `1514`. At `12:04:35` (`19:04:35Z`), message `6012` reported that real-time file integrity monitoring had started. |
| Windows file | `New-Item` created `C:\CyberSecuritLab\Watched\reconnect-20261119-120456.txt` with a size of 13 bytes. |
| Wazuh dashboard | `WIN-LAB` (`001`) reported that exact path as `added` in `realtime` mode under rule `554`, level `5`. The event showed 13 bytes. |

The unique filename and size link the local write to the dashboard alert and confirm fresh event delivery after reconnection. The dashboard displayed `12:04:20.221` for the alert and `12:04:56.000` for the file’s last write. The alert time appears about 36 seconds earlier, so delivery latency remains undetermined.

The operator stopped the capture and opened Wireshark’s Save dialog. The remaining packet evidence is the new stream’s SYN, SYN/ACK and ACK frame numbers and times.

## 2026-11-19 · M3 · TCP handshake verified

The operator saved `wazuh-reconnect-20261119-120456.pcapng` in `C:\CyberSecuritLab`, one level above `Watched`. The matching test marker remained in the watched directory. On `VMnet8`, following the opening SYN isolated TCP stream `1` between the Windows agent’s new client port `51998` and the manager’s port `1514`.

Frame `113` was the SYN at `261.745224700` seconds from capture start. Frame `114` was the SYN/ACK at `261.745415300` seconds, and frame `115` completed the handshake with an ACK at `261.745613000` seconds. The measured SYN-to-final-ACK interval was `0.3883 ms`.

The three packets, the logged connection to the manager and the fresh `reconnect-20261119-120456.txt` alert verify recovery following the controlled restart. Both investigations are now documented. The separate wired Ethernet DNS exercise is still available in the runbook. [Agent reconnection case](cases/02-agent-reconnection.md)

## 2026-11-23 · M3 · Wired Ethernet DNS lookup

`WIN-LAB` used its configured Ethernet DNS resolver for `nslookup -type=A example.com. $resolver`. Wireshark captured on the physical Ethernet adapter with `port 53 and host <resolver-IP>`. The display filter `dns.qry.name == "example.com"` isolated the lookup.

| Frame | Seconds from capture start | UDP direction | Observation |
| --- | --- | --- | --- |
| `49` | `36.203921200` | `WIN-LAB:64843` → `resolver:53` | A query for `example.com`, transaction ID `0x0002`. |
| `50` | `36.216545900` | `resolver:53` → `WIN-LAB:64843` | Same transaction ID. Response flags `0x8180`, reply code `0` (`NOERROR`), two A records. |

The reply arrived **12.6247 ms** after the query. Its two IPv4 addresses, `104.20.23.154` and `172.66.147.243`, matched the non-authoritative answer printed by `nslookup`. DNS resolution succeeded for this hostname during the test.

Windows Explorer listed `dns-example` as a 12 KB Wireshark capture alongside `Watched` and the earlier reconnect capture.

## 2026-11-28 · Portfolio case notes and HTTPS procedure

The README now links a third case note for the November 23 wired DNS test. The case records the two captured frames, the elapsed time and the matching Windows lookup. The [DNS-to-HTTPS procedure](RUNBOOK.md#follow-a-dns-answer-through-https) describes the next test. Verifying HTTPS will require the Windows capture and curl result from that run.

## 2026-11-28 · HTTPS retry after a curl argument error

Both Ethernet captures contained a successful IPv4 lookup for `example.com`. All three replies below had transaction ID `0x0002`, reply code `0` and A records `172.66.147.243` and `104.20.23.154`. The Windows `nslookup` output agreed.

| Local capture label | DNS query → reply frames | Elapsed at the workstation |
| --- | --- | ---: |
| `port 443` | 230 → 231 | 10.5968 ms |
| `port 443` | 1179 → 1180 | 13.0507 ms |
| `Maybe right` | 492 → 493 | 14.5611 ms |

The PowerShell transcript showed the lines in reverse execution order, with curl first and the variable assignments later. Its `--resolve` argument contained a repeated host and port plus a URL where a numeric IP belonged. At the later interactive prompt the operator entered a hostname. Curl returned error `49`, status `000`, a blank peer and local port `-1`. Both captures had zero TCP packets involving port 443 and either returned IPv4 address.

Frame 615 in `Maybe right` was an IPv6 SYN/ACK from port 443. The Client Hello carried in frames 617–618 named the resolver’s DNS-over-HTTPS hostname. Together the address family and TLS server name identify a separate connection. The [revised procedure](RUNBOOK.md#follow-a-dns-answer-through-https) uses two independent commands and a literal numeric address. TCP, TLS and the HTTP response for `example.com` still await a successful retry.

## 2026-11-28 · DNS-to-HTTPS retry verified

The Windows operator ran the lookup first and passed the returned IPv4 address `172.66.147.243` to curl’s `--resolve` option. Frames `800` and `801` show the query and successful answer for `example.com` (12.9329 ms). Both A records matched Windows `nslookup`.

Curl printed peer `172.66.147.243` and local TCP port `54762`. Its display filter selected 21 of 1,199 packets in the saved Ethernet capture. Frames `1041–1043` established the TCP connection to port `443`. Frame `1044` named `example.com` in the Client Hello, and frame `1046` selected TLS 1.3. Curl reported HTTP `200`. This completes the retry recorded above. [DNS-to-HTTPS case](cases/04-dns-to-https.md)

## 2026-11-28 · Windows sign-in investigation queued

The [lab procedure](RUNBOOK.md#investigate-one-failed-windows-sign-in) is ready. Verification requires a fresh `4625` for an unused local test name and a Wazuh alert with the same Security event record number on `WIN-LAB`. At this planning stage, the endpoint test was pending.

## 2026-11-28 · Windows sign-in alert observed

The Windows operator ran one controlled local sign-in attempt on `WIN-LAB` with the unused name `SIEMLab-NoUser`. Logon auditing already showed `Success and Failure`. The local user check returned `False`, and `runas.exe` returned error `1326`.

| Evidence source | Observation |
| --- | --- |
| Windows Security log | The query for event `4625` and target `SIEMLab-NoUser` returned record `1607331`, created November 28 at `10:29:14` Phoenix time (`17:29:14Z`). |
| Wazuh Threat Hunting dashboard | The 30-minute filter on agent `001`, Windows event `4625` and target `SIEMLab-NoUser` showed one authentication failure. |
| Wazuh Threat hunting report, page 4 | Rule `60122`, “Logon Failure - Unknown user or bad password”, level `5`, count `1`. |

The observed alert is consistent with the controlled sign-in. The dashboard request inspector shows query statistics, and the PDF summarizes the matching alerts. At this stage, the record number, logon type and failure codes from the individual Wazuh alert were still pending. [Lab procedure](RUNBOOK.md#investigate-one-failed-windows-sign-in)

## 2026-11-28 · Failed Windows sign-in verified

In **Threat Hunting → Events → Document Details**, the Wazuh alert for `WIN-LAB` (`001`) carried Windows Security event `4625`, target `SIEMLab-NoUser` and `data.win.system.eventRecordID` `1607331`. PowerShell returned the same record number for the same target on that workstation. The Windows event time was `2026-11-28T17:29:14.1507109Z`. The alert timestamp was `2026-11-28T17:29:20.036Z`.

The event recorded an interactive logon attempt (type `2`) with source `::1`. Windows reported status `0xC000006D` and substatus `0xC0000064`, identifying a nonexistent account. Wazuh rule `60122`, level `5`, matched once in the filtered view. The operator’s one deliberate attempt accounts for the alert.

[Verified case note](cases/05-windows-failed-sign-in.md)

## 2026-11-29 · Windows sign-in follow-up prepared

The original dashboard search selected only failed logons. The [follow-up procedure](RUNBOOK.md#check-for-a-successful-logon-after-the-failure) searches both Windows event `4624` and `4625` for the test name on `WIN-LAB`. It uses record `1607331` to check that each source includes the original failure and compares any subsequent activity during the November 28 interval. The five case findings remain verified. At the time this procedure was prepared, both searches were pending.

## 2026-11-29 · Windows and Wazuh follow-up results

The workstation’s Security log returned one failed sign-in (`4625`, record `1607331`, 10:29:14 AM Phoenix time) and zero successful sign-ins (`4624`) for `SIEMLab-NoUser` between 10:25 and 10:40 AM Phoenix time on November 28. The first Wazuh view still had its **Authentication failure** filter. After removing it, the operator searched for both event IDs with the same agent and target name. The November 22–29 view returned one alert, rule `60122`, for the verified failure. The search returned zero successful-logon alerts. The seven-day Wazuh interval included the entire endpoint check.

## 2026-11-29 · Windows vulnerability triage prepared

At this stage, the vulnerability dashboard for `WIN-LAB` showed one Critical finding. The CVE, package and local version were still to be checked.

## 2026-11-29 · Chrome vulnerability confirmed on the workstation

Wazuh identified `CVE-2026-134401` in Google Chrome on `WIN-LAB`. The agent’s inventory and the local `chrome://version` check both showed build `158.0.8127.37`. Google’s November 23 advisory lists the fix in Windows Stable builds `158.0.8127.88` and `158.0.8127.89`. After the update and relaunch, About Chrome reported `158.0.8127.89` (64-bit) and up to date. The first dashboard refresh still showed one Critical finding for `CVE-2026-134401` against the old `.37` package. A separate lookup under **IT Hygiene → Software → Packages** also returned one Chrome row at `158.0.8127.37` for `WIN-LAB`. The agent stayed running and logged a completed Syscollector scan at `12:12:04` workstation time. The dashboard then showed zero Critical findings for `WIN-LAB` (previously one), 119 High and 31 Medium. After the scan, the Windows operator confirmed `158.0.8127.89` in **IT Hygiene → Software → Packages** and reported zero hits for the Critical Chrome finding. These checks verified the remediation on this workstation.

## 2026-11-30 · Rule tags reviewed against the Windows sign-in

Reviewed the saved document for [Case 05](cases/05-windows-failed-sign-in.md#attck-and-hipaa-audit-evidence). Rule `60122` carries both ATT&CK `T1531` and the HIPAA audit-controls tag. Record `1607331` supports an expected failed sign-in to a nonexistent test account. The case now states what evidence would be needed to conclude that a legitimate user lost access. Added a separate [manager ruleset exercise](RUNBOOK.md#test-a-simulated-clamav-detection) with positive and clean synthetic inputs. Its expected results come from the versioned ruleset. At this stage, the expected results had been recorded.

## 2026-11-30 · Positive and clean ClamAV samples verified

I ran each synthetic log separately in Wazuh Ruleset Test. Both decoded as `clamd`. The `FOUND` sample returned `Lab.Test` and `/tmp/portfolio-test.txt`, then matched rule `52502` at level `8` with description `ClamAV: Virus detected`. The clean `OK` sample ended after Phase 2. This completes the manager ruleset exercise. [Side-by-side test results](cases/07-clamav-ruleset-test.md)

## 2026-12-01 · RID-01 source continuity verified

The Windows bridge recorded T02 as LOST at 21:34:05.153 UTC. Wazuh timestamped the matching level 5 alert at 21:34:07.206 UTC. The bridge event ID, scan session, slot and packet count agreed in both records. After power was restored, T02 returned to ACTIVE at 341 packets. Two rescans and the final stop produced zero additional loss alerts. [Bench evidence](cases/08-rid01-wazuh-source-continuity.md#bench-evidence)

## Entry format

Copy these lines under a new dated milestone heading. Use UTC for event and packet times so evidence from both systems can be compared.

- **Question and setup** — State what you tested, the relevant versions and the change made.
- **Expected and observed** — Record actual times, rule or frame numbers, hashes, and discrepancies where relevant.
- **Evidence** — Link a sanitized note, table or image. Use roles such as `WIN-LAB` and `SIEM-01` for device names.
- **Conclusion and next action** — Record the analyst's disposition, what remains uncertain and the next check.

Commit milestone evidence to the private portfolio draft branch and update its review pull request. Before publication, review the verified case notes, links and PDF together and sanitize any identifying material in the proposed public changes and their history. The owner decides when to make the project public.
