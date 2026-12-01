# Deployment and investigation guide

This guide covers [seven investigations and one ruleset test](README.md#investigations) using one Windows endpoint and one Ubuntu Wazuh server. The first three sessions cover deployment, file monitoring and packet capture. The [build log](BUILD-LOG.md) records the evidence for each milestone.

## Session 1 · Bring the endpoint online

1. On the main PC, open **Task Manager → Performance → CPU** and read **Virtualization**. In **File Explorer → This PC**, check the free space on the SSD that will hold the VM. Check whether VMware Workstation Pro is already installed. About 80 GiB free is a comfortable starting target for the proposed 64 GiB growable virtual disk, the ISO and working room. Record the actual figures.
2. Open Workstation Pro on Windows, or install it from Broadcom. Create one Ubuntu Server **24.04 LTS, AMD64** VM named `SIEM-01`. Use one processor with four cores, 8 GiB RAM, a 64 GiB growable virtual disk and one **NAT** adapter. Keep port forwarding empty. Use the VM's virtual disk for Ubuntu and aim for at least 50 GiB on its root filesystem, where the Wazuh data will live. This standard Ubuntu install avoids a documented AMD startup issue specific to importing the Wazuh appliance in VMware. [VMware Workstation](https://knowledge.broadcom.com/external/article/368667/download-and-license-vmware-desktop-hyper.html) · [Ubuntu 24.04 server images](https://releases.ubuntu.com/noble/) · [Wazuh appliance note](https://documentation.wazuh.com/current/deployment-options/virtual-machine/virtual-machine.html)

   - In **Create a New Virtual Machine**, choose **Typical** and **I will install the operating system later**. This gives you the interactive Ubuntu installer at first boot. Select **Linux → Ubuntu 64-bit**. A suggested VM folder on the chosen SSD is `C:\VMs\SIEM-01`.
   - On the 64 GB disk screen, choose **Store virtual disk as a single file**. In **Customize Hardware**, set the memory, processors and NAT adapter as above. Under **CD/DVD**, select **Use ISO image file**, browse to the downloaded server ISO and enable **Connect at power on**. Finish the wizard and power on the VM. [VMware wizard](https://knowledge.broadcom.com/external/article/315434/create-virtual-machines-in-vmware-workst.html)
   - In the Ubuntu installer, keep the wired DHCP configuration. At **Guided storage**, select the new 64 GB virtual disk and clear **Set up this disk as an LVM group** for a simple layout. Check that `/` uses most of the disk before confirming. Use `siem-01` for the Ubuntu server name. [Ubuntu installation](https://ubuntu.com/server/docs/installation/) · [Guided storage](https://canonical-subiquity.readthedocs-hosted.com/en/latest/howto/configure-storage.html)
   - Skip Ubuntu Pro. Select **Install OpenSSH server** and leave password authentication enabled for the first login from the Windows host over VMware NAT. Leave the optional server snaps unselected. When installation and updates finish, select **Reboot Now**. If Ubuntu prompts for the installation medium to be removed, keep the VM running. In Workstation choose **VM → Removable Devices → CD/DVD (SATA) → Disconnect**. If the menu already offers **Connect**, the drive is disconnected. Click in the guest console and press **Enter**, then sign in when the login prompt appears. [Ubuntu installer screens](https://canonical-subiquity.readthedocs-hosted.com/en/latest/tutorial/screen-by-screen.html)

3. On Windows, choose **Stable Release → Windows x64 Installer** on the Wireshark download page. Keep **Wireshark**, **TShark** and **Etwdump** selected. TShark can extract the DNS transaction IDs and timestamps from a saved capture for a repeatable comparison. Optionally select the bundled **Sshdump, Ciscodump, and Wifidump** entry to make guest-side capture available from Windows once a capture program on `SIEM-01` has permission to read `ens33`. Leave **Androiddump**, **Randpktdump** and **UDPdump** unchecked for the wired and VMnet8 exercises. Keep the bundled Npcap driver selected. On the daily-use Windows host, the recommended option is **Restrict Npcap driver's access to Administrators only**. Windows can then request elevation for live capture. Leave both **Support raw 802.11 traffic** and **WinPcap API-compatible Mode** unchecked for the Ethernet and VMnet8 captures. Leave USBPcap unchecked if offered. Open Wireshark and verify that the physical **Ethernet** adapter and the VMware NAT adapter (usually **VMware Network Adapter VMnet8**) appear in the capture list. Record the Wireshark version from **Help → About Wireshark**. [Windows download](https://www.wireshark.org/download.html) · [Wireshark installation](https://www.wireshark.org/docs/wsug_html_chunked/ChBuildInstallWinInstall.html) · [Npcap options](https://npcap.com/guide/npcap-users-guide.html) · [VMware network modes](https://knowledge.broadcom.com/external/article/339371/using-the-virtual-network-editor-in-vmwa.html)

4. In the Ubuntu console, check `/` with `df -h /`, then run `sudo apt update && sudo apt upgrade`. If `/run/reboot-required` exists afterward, run `sudo reboot` and wait for the login prompt. Use `ip -brief -4 address show ens33` to read the current VMware NAT address. [Ubuntu package management](https://ubuntu.com/server/docs/how-to/software/package-management/)

   Open Windows PowerShell and run `ssh USER@GUEST_IP`, replacing `USER` with the Ubuntu login and `GUEST_IP` with that address. Leave the first ED25519 host-key prompt open in PowerShell. In the VMware guest console, run `ssh-keygen -l -E sha256 -f /etc/ssh/ssh_host_ed25519_key.pub` to print the server fingerprint on a fresh line. Compare the entire case-sensitive `SHA256:…` value from each window, excluding the sentence-ending period in PowerShell. If they match, type `yes` in PowerShell and sign in with the Ubuntu account. If they differ, type `no` and recheck the guest address and key in the console. [OpenSSH fingerprint options](https://man.openbsd.org/ssh-keygen.1)

   If the client saves the verified host key and then disconnects before the password prompt, retry `ssh USER@GUEST_IP`. A delay while checking the fingerprint can exceed the server's login grace period. If it disconnects again, check the Ubuntu console with `sudo journalctl -u ssh.service --since '10 minutes ago' --no-pager` for the server's account of the attempt. [Ubuntu OpenSSH logs](https://ubuntu.com/server/docs/how-to/security/openssh-server/) · [OpenSSH login grace period](https://manpages.ubuntu.com/manpages/noble/man5/sshd_config.5.html)

5. In the resulting Ubuntu shell, install the Wazuh manager, indexer and dashboard together. The November 2026 quickstart uses the `4.14` installation assistant. Run the command from your Ubuntu home directory. [Wazuh Quickstart and sizing](https://documentation.wazuh.com/current/quickstart.html)

   ```bash
   cd ~
   curl -fsSLO https://packages.wazuh.com/4.14/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
   ```

   The installer prints a generated password for the Wazuh dashboard account `admin`. Keep that password and the credential archive `wazuh-install-files.tar` on the lab systems. Record installed package versions with `dpkg-query -W wazuh-manager wazuh-indexer wazuh-dashboard`.

6. In a browser on Windows, open `https://GUEST_IP` using the same guest address. The fresh Wazuh dashboard uses a locally issued certificate. Sign in as `admin`, open **Agents management → Summary → Deploy new agent**, choose the Windows MSI and enter the guest address as the manager and `WIN-LAB` as the agent name. In a new Windows PowerShell window opened **as Administrator**, run the dashboard-generated command to download and install the agent matching the manager. When installation finishes, run `Start-Service WazuhSvc`. [Agent deployment wizard](https://documentation.wazuh.com/current/installation-guide/wazuh-agent/index.html) · [Windows agent](https://documentation.wazuh.com/current/installation-guide/wazuh-agent/wazuh-agent-package-windows.html)

   Verify **WIN-LAB → Active** in **Agents management → Summary**. The default Windows sources include the Security, System and Application event channels. If the dashboard opens but the agent cannot enroll or connect, use `Test-NetConnection` from Windows to check TCP 1515 (enrollment) and TCP 1514 (agent traffic) on the guest address. [Agent status](https://documentation.wazuh.com/current/user-manual/agent/agent-management/agent-connection.html) · [Windows event sources](https://documentation.wazuh.com/current/user-manual/capabilities/log-data-collection/configuration.html) · [Wazuh port reference](https://documentation.wazuh.com/current/getting-started/architecture.html)

To finish **M1**, record the installed versions and a UTC observation of the agent's connection state. In the Ubuntu SSH session, run the following commands. `001` is the ID assigned to `WIN-LAB` in this installation. Use the ID from the dashboard if repeating the exercise with a different agent.

```bash
date -u '+%Y-%m-%d %H:%M:%S UTC'
dpkg-query -W wazuh-manager wazuh-indexer wazuh-dashboard
systemctl is-active wazuh-manager wazuh-indexer wazuh-dashboard
sudo /var/ossec/bin/agent_control -i 001 |
  grep -E '^[[:space:]]*(Agent ID|Agent Name|Status|Client version|Last keep alive):'
```

The three service states appear in the order requested. The agent details show whether the manager sees `WIN-LAB` as `Active` and when the agent last checked in. Record the actual output in the build log. Keep raw logs and credentials on the PC. If a check fails, record its result. [Wazuh agent status command](https://documentation.wazuh.com/current/user-manual/reference/tools/agent-control.html)

## Session 2 · Investigate a controlled Windows file change

Does Wazuh identify the file that changed and report the same content hashes as Windows?

1. In elevated Windows PowerShell, create the lab folder with `New-Item -ItemType Directory -Force -Path 'C:\CyberSecuritLab\Watched'`. In `C:\Program Files (x86)\ossec-agent\ossec.conf`, add the following line inside the existing enabled `<syscheck>` section. This entry can sit directly above `<disabled>no</disabled>` in the same section as the other monitored paths. [File integrity monitoring](https://documentation.wazuh.com/current/user-manual/capabilities/file-integrity/basic-settings.html)

   ```xml
   <directories check_all="yes" realtime="yes">C:\CyberSecuritLab\Watched</directories>
   ```

   Save `ossec.conf`. In the local **Administrator Windows PowerShell** window on `WIN-LAB`, restart the agent and check for `Running`.

   ```powershell
   Restart-Service -Name WazuhSvc
   Get-Service -Name WazuhSvc
   ```

   Read the matching entries in the Windows agent log.

   ```powershell
   $agentLog = 'C:\Program Files (x86)\ossec-agent\ossec.log'
   Select-String -Path $agentLog -SimpleMatch -Pattern 'CyberSecuritLab\Watched','(6009)','(6012)' |
       Select-Object -Last 8 -ExpandProperty Line
   ```

   Use the timestamps from this restart. Look for the `Monitoring path` entry for `C:\CyberSecuritLab\Watched` with the `realtime` option, followed by the end of the initial scan `(6009)` and the start of real-time monitoring `(6012)`. If the scan is still running, repeat the log check before creating the sample. [Windows agent log location](https://documentation.wazuh.com/current/user-manual/agent/agent-enrollment/troubleshooting.html)

2. In the same local Windows PowerShell session, enter the lines in order, one at a time, to create a uniquely named sample. Record its UTC creation time from the file metadata and the full SHA-256 of its first contents. [PowerShell file hashing](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-filehash?view=powershell-5.1)

   ```powershell
   $runId = [guid]::NewGuid().ToString('N').Substring(0, 8)
   $sample = "C:\CyberSecuritLab\Watched\policy-$runId.txt"
   Set-Content -LiteralPath $sample -Value 'revision=1' -Encoding ascii
   (Get-Item -LiteralPath $sample).CreationTimeUtc.ToString('o')
   Get-FileHash -LiteralPath $sample -Algorithm SHA256 | Format-List Path, Hash
   ```

3. In **Endpoint security → File Integrity Monitoring → Events**, filter to agent `WIN-LAB` and find the `added` event with the sample's filename in `syscheck.path`. Record the event time and rule ID. Once this evidence is captured, use the same PowerShell window to edit the file. Record its UTC last-write time and new hash. [Wazuh dashboard events](https://documentation.wazuh.com/current/user-manual/capabilities/file-integrity/advanced-settings.html)

   ```powershell
   Add-Content -LiteralPath $sample -Value 'revision=2' -Encoding ascii
   (Get-Item -LiteralPath $sample).LastWriteTimeUtc.ToString('o')
   Get-FileHash -LiteralPath $sample -Algorithm SHA256 | Format-List Path, Hash
   ```

4. Open the **modified** event for that exact filename. Compare its `syscheck.sha256_before` and `syscheck.sha256_after` with the two local values, ignoring letter case. Record the actual rule ID, agent, time, hash comparison and disposition. If an event is missing, check the agent's status, watched path, initial scan and dashboard time range, then retest with a fresh file.

To finish **M2**, make a short table with the action, local observation, alert observation and conclusion. The operator's recorded edit supplies the reason for classifying the change as authorized.

## Session 3 · Investigate a monitoring agent reconnect

After a controlled service restart, when does the network connection return and when can the analyst verify delivery of a new event?

1. Confirm `WIN-LAB` is active. On the Wireshark welcome screen, select **VMware Network Adapter VMnet8** with one click. In the box beside **…using this filter**, enter `host MANAGER_IPV4 and tcp port 1514`, substituting the manager’s IPv4 address. A port-only capture uses `tcp port 1514`. Choose **Capture → Start** and display packet times in UTC. If the status bar says **No interfaces selected**, open **Capture → Options** (`Ctrl+K`). On the **Input** tab, select only **VMnet8**, enter the expression in **Capture filter for selected interfaces**, then click **Start**. [Wireshark capture filter syntax](https://www.wireshark.org/docs/wsug_html_chunked/ChCapCaptureFilterSection.html) · [Capture Options](https://www.wireshark.org/docs/wsug_html_chunked/ChCapCaptureOptions.html) · [Wazuh connection service](https://documentation.wazuh.com/current/user-manual/manager/wazuh-manager.html)
2. In elevated Windows PowerShell, record the time with `[DateTimeOffset]::UtcNow.ToString('o')`, then run `Restart-Service WazuhSvc` once. This briefly interrupts the lab agent. Check its recent connection messages with `Get-Content 'C:\Program Files (x86)\ossec-agent\ossec.log' -Tail 60`. Record the reconnection time and convert the log's time zone to UTC when needed. [Windows agent log path](https://documentation.wazuh.com/current/user-manual/agent/agent-enrollment/troubleshooting.html)
3. To narrow the packet list during a capture or when reviewing a saved capture, enter `ip.addr == MANAGER_IPV4 && tcp.port == 1514` in the top **Apply a display filter** bar, substitute the manager’s IPv4 address and press **Enter**. For the port alone, use `tcp.port == 1514`. These fields match both directions, including the client’s opening SYN and the manager’s SYN/ACK. Find the final ACK in the same `tcp.stream`, then record the three frame numbers and handshake time. Use the endpoint roles and port to match the stream to the Windows agent log. A brief restart may fit inside the dashboard’s heartbeat interval. [Wireshark display filters](https://www.wireshark.org/docs/wsug_html_chunked/ChWorkBuildDisplayFilterSection.html)
4. After reconnection and the agent's initial scan, repeat the file-change test with a fresh sample. Record the first alert for that unique filename and stop the capture. The handshake establishes TCP reachability. The agent log and new dashboard alert establish that the monitoring path recovered. The transport is encrypted, so frame contents alone cannot identify the alert.

   Press **Ctrl+S**. In **Save Capture File As**, type a new filename such as `C:\CyberSecuritLab\wazuh-reconnect-YYYYMMDD-HHMMSS.pcapng` in **File name**. Use the run’s date and time. This stores the packet capture one level above `Watched`, where saving it avoids creating an extra file alert. Keep **pcapng** and **Uncompressed** selected and click **Save**. The `.txt` in `Watched` is the marker Wazuh detected. [Saving captured packets](https://www.wireshark.org/docs/wsug_html_chunked/ChIOSaveSection.html)

   To locate the handshake in this capture, enter `tcp.port == 1514 && tcp.flags.syn == 1` in the display filter. Right-click the client’s opening `[SYN]`, choose **Follow → TCP Stream**, then click **Close**. Wireshark now shows the entire stream, including the final ACK. The **Frame** details contain the **UTC Arrival Time** if the Time column is showing relative seconds. [Following streams](https://www.wireshark.org/docs/wsug_html_chunked/ChAdvFollowStreamSection.html)
5. For the wired exercise, start a separate short capture on **Ethernet** using the capture filter `port 53 and host RESOLVER_IP`, substituting the DNS resolver routed over that adapter. In Windows run `nslookup -type=A example.com. RESOLVER_IP` with the same substitution. Stop after the response. Use the display filter `dns.qry.name == "example.com"` and match the query and reply by transaction ID. Record the response code and elapsed time. A VPN or local DNS proxy may use another interface. Record the route you actually observed. The physical NIC generally sees the host's own unicast traffic plus applicable broadcast and multicast traffic on a switched LAN. [Wireshark Ethernet capture](https://wiki.wireshark.org/CaptureSetup/Ethernet)

To finish **M3**, write a timeline with UTC, source, frame or alert ID, and interpretation. Record the result of the wired exercise if run. Link the two case conclusions from the README. Save a short statement of what the evidence establishes and where the capture was taken.

## Follow a DNS answer through HTTPS

**Question.** Can Windows establish TCP and TLS with one IPv4 address from a fresh DNS answer and obtain an HTTP response for `example.com`? This is a controlled direct-address test. Supplying the IP with `--resolve` preserves the hostname for TLS certificate verification and the HTTP request.

1. In Wireshark, select **Ethernet**. Enter `ip and (port 53 or tcp port 443)` in the **capture filter** beside the interface list and start the capture. This selects IPv4 for both parts of the test.
2. Paste the following single command into **local Windows PowerShell**. It asks the first IPv4 resolver configured on Ethernet for the A records. Read the addresses under the `example.com` answer.

   ```powershell
   nslookup -type=A example.com. ((Get-DnsClientServerAddress -InterfaceAlias 'Ethernet' -AddressFamily IPv4).ServerAddresses | Select-Object -First 1)
   ```

3. Paste the curl command into the same window. The example uses `172.66.147.243`, one address returned on November 28. If it is absent from the fresh answer, replace just that numeric IP in the `--resolve` argument with one the resolver returned. The last argument is the URL. The command prints the HTTP status, peer IP and a Wireshark display filter.

   ```powershell
   curl.exe -4 --http1.1 --resolve 'example.com:443:172.66.147.243' --max-time 20 -sS -o NUL -w 'HTTP %{http_code}\nPeer %{remote_ip}\nDisplay filter: ip.addr == %{remote_ip} && tcp.port == %{local_port} && tcp.port == 443\n' https://example.com/
   ```

4. Stop the capture. In **Save Capture File As**, enter a new name such as `C:\CyberSecuritLab\dns-https-02.pcapng`.
5. First use `dns.qry.name == "example.com"` in the top **display-filter bar** to record the query and reply frames. If curl printed a peer IP and a valid local port, paste the expression following `Display filter:` into that bar. Confirm the peer IP matches the chosen DNS answer before recording the HTTPS frames.

| Observation | Where to find it |
| --- | --- |
| DNS answer | Record the DNS response frame and the A record chosen for the test. |
| TCP connection | Record the frame numbers for the client SYN, server SYN/ACK and client ACK. |
| TLS negotiation | Record the Client Hello and Server Hello frame numbers on that connection. |
| HTTP result | Record the status from curl. The packet list shows encrypted application data. A 4xx or 5xx is still a server response. |

If curl reports `000`, keep its accompanying error and identify the last stage visible in the trace. If curl's peer differs from the selected address, check whether a proxy handled the request before attributing the packets to the origin. Save selected fields from the short capture for the case notes.

[curl command reference](https://curl.se/docs/manpage.html) · [Wireshark TLS fields](https://www.wireshark.org/docs/dfref/t/tls.html)

## Investigate one failed Windows sign-in

**Case 05 objective.** Generate one known failed local sign-in on `WIN-LAB` and determine whether the Wazuh manager receives the same Windows Security event. Use the local 64-bit **Administrator: Windows PowerShell** window on the Windows 11 host, with `SIEM-01` running and agent `001` active. The dashboard in the Windows browser is the second evidence source.

### Generate one local audit event

1. Check the effective Logon audit policy. The setting for `Logon` should include `Failure`.

   ```powershell
   auditpol.exe /get /subcategory:"Logon"
   ```

   If failure auditing is off, record the original setting. To enable failed-logon auditing on the lab workstation, run the command below and repeat the check above. Record the policy change in the case notes if used.

   ```powershell
   auditpol.exe /set /subcategory:"Logon" /failure:enable
   ```

2. Check that the test name is unused. The expected result is `False`. If it returns `True`, choose another unused test name and substitute it in the remaining commands and dashboard filter.

   ```powershell
   (Get-LocalUser).Name -contains 'SIEMLab-NoUser'
   ```

3. Run the command below once. At its password prompt, type a made-up password once and press Enter. The prompt hides the characters. A logon failure such as `1326` is the intended result.

   ```powershell
   runas.exe /noprofile "/user:$env:COMPUTERNAME\SIEMLab-NoUser" whoami.exe
   ```

### Match the Windows record to Wazuh

1. In the same local PowerShell window, read the newest Security event `4625` for the test name. Check that its time matches the attempt just made and record its `RecordId`.

   ```powershell
   Get-WinEvent -LogName Security -FilterXPath "*[System[EventID=4625] and EventData[Data[@Name='TargetUserName']='SIEMLab-NoUser']]" -MaxEvents 1 | Format-List TimeCreated,Id,RecordId
   ```

2. In the Wazuh dashboard, open **Threat Hunting → Events** for `WIN-LAB`. Choose **Last 30 minutes** and apply the following display query in the **DQL** search bar.

   ```text
   agent.id:"001" AND data.win.system.eventID:"4625" AND data.win.eventdata.targetUserName:"SIEMLab-NoUser"
   ```

3. On **Events**, open the alert with the details control at the far left of the row. **Document Details → Table** lists the fields, and **JSON** presents the same alert as a document. The optional dashboard inspector shows statistics about the visualization query. If the rolling time window has moved past the test, choose an absolute interval around the Windows event time. Compare the Windows `RecordId` with `data.win.system.eventRecordID` from the `Security` channel on agent `001`. Read `data.win.eventdata.targetUserName`, `logonType`, `status` and `subStatus` from the event. Save the Wazuh `rule.id` and `rule.level` as displayed. The Windows event ID describes the event type, and the record ID identifies this instance in the workstation’s Security log.

4. Write a one-sentence disposition explaining which tested action caused the alert and which fields establish the match. If Windows reports an unknown user, `0xC0000064` may appear in `status` or `subStatus`. Record the actual values the host emitted.

If the local query is empty, check the `Logon` audit result, the command’s error and the target name in Event Viewer → Windows Logs → Security at the test time. If the local record exists and the dashboard is empty, refresh **Events** with a wider time window. Start with the agent ID and Windows event ID filters and inspect the target account and record number. Then check agent status and Security channel collection if the record still does not appear. The handoff for review is the occurrence time, both record IDs, the target alias, logon type, failure code and Wazuh rule details.

[Microsoft event 4625](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4625) · [Wazuh Windows event channel collection](https://documentation.wazuh.com/current/user-manual/capabilities/log-data-collection/configuration.html)

### Check for a successful logon after the failure

The original dashboard query selected event `4625`, which excluded successful logons from the result. To investigate what followed, search the Windows Security log and the Wazuh alert index for both outcomes. Use the original test account and the same workstation throughout.

1. Open **Threat Hunting → Events** for `WIN-LAB`. Set both ends of the time picker to **Absolute**, November 28, 2026, **10:25:00 AM to 10:40:00 AM Phoenix time** (`17:25:00–17:40:00 UTC`). If the rule or **Document Details** panel is open, dismiss it using the × in its upper-right corner. In the filter row directly below the search bar, click the small × on **Authentication failure**. Also remove any filter restricted to rule `60122` or event `4625`. Keep the agent filter. Replace the search text with the following DQL query and press Enter.

   ```text
   agent.id:"001" AND data.win.eventdata.targetUserName:"SIEMLab-NoUser" AND (data.win.system.eventID:"4624" OR data.win.system.eventID:"4625")
   ```

2. In the matching rows, open **Document Details → Table**. Record the Windows event ID and record ID from `data.win.system.eventID` and `data.win.system.eventRecordID`. Use `data.win.system.systemTime` to order Windows activity. The dashboard time picker applies to the Wazuh alert timestamp. If a wider Wazuh search contains the entire endpoint interval and its only result is the known failure, that also answers the question for the shorter interval. Record the actual time range used in each source.

3. In **Administrator Windows PowerShell on WIN-LAB**, paste the following single command to search the local Security log for the same username, event IDs and UTC interval. The `TimeCreated` column displays local time. This is a read-only check of the original attempt.

   ```powershell
   Get-WinEvent -LogName Security -FilterXPath "*[System[(EventID=4624 or EventID=4625) and TimeCreated[@SystemTime >= '2026-11-28T17:25:00.000Z' and @SystemTime <= '2026-11-28T17:40:00.000Z']] and EventData[Data[@Name='TargetUserName']='SIEMLab-NoUser']]" | Sort-Object TimeCreated | Format-Table TimeCreated,Id,RecordId -AutoSize
   ```

4. Look for the known `4625`, record `1607331`, in each source. Record how many matching `4625` and `4624` records each source returned. For any `4624` after that failure, check the target domain, logon type and event time before attributing the session to the same account. If Windows has the original failure and no later matching `4624`, the finding is limited to that account, workstation and interval. If the known record is missing, check the dates, active filters and Security log retention. Preserve errors or differences between sources as observations. Record the investigation outcome in the case note. The indexed event is the evidence for that decision.

Windows records `4624` when it creates a logon session. Wazuh’s alert index includes events that meet its alerting rules and threshold. A Windows record can therefore have no corresponding Wazuh alert.

[Microsoft event 4624](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4624) · [PowerShell event queries](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.diagnostics/get-winevent?view=powershell-5.1) · [Wazuh alert thresholds](https://documentation.wazuh.com/current/user-manual/manager/alert-management.html)

### Review the ATT&CK and HIPAA fields

1. In **Threat intelligence → MITRE ATT&CK → Events**, select `WIN-LAB`. Set an absolute time range of **November 28, 2026, 10:25–10:40 AM** in the Phoenix time zone (17:25–17:40 UTC).
2. Enter the following query. Open the matching document and compare its rule labels with the Windows record.

   ```text
   agent.id:"001" AND rule.id:"60122" AND data.win.system.eventRecordID:"1607331"
   ```

3. Read `rule.mitre.id`, `rule.mitre.technique`, `data.win.eventdata.targetUserName` and `data.win.eventdata.subStatus`. Write one sentence about what Windows recorded and one about the evidence needed to substantiate the mapped technique.
4. Read `rule.hipaa` in the same document. To see it through the compliance view, open **Security operations → HIPAA**, keep the same agent and time range, and use **Controls** to locate the audit-controls entry. The original event remains available in Threat Hunting. Record the source, account, outcome and review decision using only the lab’s synthetic identity.

[Case 05 interpretation](cases/05-windows-failed-sign-in.md#attck-and-hipaa-audit-evidence) · [Wazuh ATT&CK views](https://documentation.wazuh.com/current/user-manual/ruleset/mitre.html)

## Triage one Windows vulnerability finding

Determine whether an inventory finding applies to the software installed on `WIN-LAB` and how to verify the vendor’s recommended fix.

1. With `WIN-LAB` (agent `001`) selected, open **Threat intelligence → Vulnerability Detection → Inventory**. Use **Add filter** and set `vulnerability.severity` **is** `Critical`. If the current inventory has no Critical entry, switch the value to `High` and pick one. Open the row and record the CVE ID (`vulnerability.id`), severity, package name (`package.name`) and version Wazuh detected (`package.version`). Record the detection time and the scanner’s version condition if shown.
2. On the Windows workstation, confirm the exact product and installed version independently. For an application, check its About screen or **Settings → Apps → Installed apps**. For a Windows operating system finding, record the edition and OS build from `winver`. Include the architecture if the advisory distinguishes builds. Record a discrepancy if the local and inventory versions differ.
3. Read the product vendor’s advisory for that CVE. Compare the affected product and versions with the workstation evidence. Record the vendor link, your assessment of whether the finding applies, the reason for its priority on this workstation and the recommended update or mitigation. If the advisory leaves applicability open, record the specific detail needed to decide.
4. If a fix is applied, record the new installed version or Windows build. After Wazuh receives a fresh software or OS inventory, look up the same agent, CVE and package with the severity filter cleared. Record whether the finding is still present. The vendor’s fixed version and the refreshed inventory provide the two pieces of evidence for a verified remediation.

For a Windows application update, check the selected agent under **Security operations → IT Hygiene → Software → Packages**. If it still shows the old version, keep the agent connected through its next scheduled Syscollector scan. The default interval between scans is one hour. If the scan picks up the package change, a **Solved** event can provide additional evidence. [Syscollector interval and startup scan](https://documentation.wazuh.com/current/user-manual/reference/ossec-conf/wodle-syscollector.html#interval) · [Vulnerability alert generation](https://documentation.wazuh.com/current/user-manual/capabilities/vulnerability-detection/how-it-works.html#alert-generation)

For an immediate inventory check on the lab workstation, `Restart-Service -Name WazuhSvc` in an elevated local Windows PowerShell session starts a scan when `scan_on_start` is enabled (the default). If Wazuh first detects the package change at startup, the inventory can clear without a **Solved** event. Use the refreshed package version and the exact CVE search to verify the outcome. [Wazuh vulnerability inventory and events](https://documentation.wazuh.com/current/user-manual/capabilities/vulnerability-detection/how-it-works.html#viewing-vulnerability-data)

## Test a simulated ClamAV detection

This exercise tests how the manager interprets two lines of synthetic antivirus telemetry. It can be run from the existing dashboard without installing ClamAV. The two lines below are inputs for **Server management → Ruleset Test**. Paste one line into the test box, run the test, and record the output before trying the next line.

**Positive sample**

```text
Nov 30 09:01:01 lab-endpoint clamd[4242]: /tmp/portfolio-test.txt: Lab.Test(00000000000000000000000000000000:1) FOUND
```

**Clean control**

```text
Nov 30 09:01:02 lab-endpoint clamd[4242]: /tmp/portfolio-test.txt: OK
```

| Record for each test | Expected from Wazuh 4.14.10’s stock rules |
| --- | --- |
| Phase 2 decoder and any extracted fields | Both inputs identify the `clamd` program. The positive sample also provides the test path and signature name. |
| Phase 3 rule ID, level and description, if shown | The positive sample should match rule `52502`, level `8`. The clean sample should produce zero matches for that detection rule. Record any grouping rule or empty result as displayed. |

Compare the results side by side. If the installed rules differ, keep the actual output and investigate the difference. The test covers decoding and rule selection. Demonstrating live antivirus detection would also require an endpoint scanner event and the matching event received by the manager.

[Wazuh rules testing](https://documentation.wazuh.com/current/user-manual/ruleset/testing.html) · [Version 4.14.10 ClamAV rules](https://github.com/wazuh/wazuh/blob/v4.14.10/ruleset/rules/0320-clam_av_rules.xml)

The [observed results from November 30](cases/07-clamav-ruleset-test.md) show the fields Wazuh displayed for each input.

## Trace a Remote ID loss alert

In **Threat Hunting → Events**, select the capture window and search `agent.id:"001" AND rule.id:"100810"`. Match the alert’s `data.rid_event_id` to `rid_event_id` in the Windows bridge’s JSONL file. Check the packet count of the other slot around the loss, then look for `slot_returned` after power was restored. The Windows file also records `rescan` and `scan_end` for the control runs. [Case 08 results](cases/08-rid01-wazuh-source-continuity.md)

## Evidence for GitHub

Put raw PCAPs, event-log exports, unedited screenshots, agent keys and installer archives outside the checkout, or in the ignored `private/` directory. Use real observations in the case notes with device aliases. Manually transcribe the few relevant fields or redact a copy of a screenshot before adding it. Commit the case note and [build log](BUILD-LOG.md) in the same milestone update.
