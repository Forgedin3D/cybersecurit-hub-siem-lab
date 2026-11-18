# Deployment and investigation guide

**First release** — One Windows endpoint, one Wazuh server and two investigated cases. Budget three working sessions, roughly 4–7 hands-on hours as a planning estimate. Use the [build log](BUILD-LOG.md) at the end of each milestone.

## Session 1 · Bring the endpoint online

1. On the main PC, open **Task Manager → Performance → CPU** and read **Virtualization**. In **File Explorer → This PC**, check the free space on the SSD that will hold the VM. Check whether VMware Workstation Pro is already installed. About 80 GiB free is a comfortable starting target for the proposed 64 GiB growable virtual disk, the ISO and working room. Record the actual figures.
2. Open Workstation Pro on Windows, or install it from Broadcom. Create one Ubuntu Server **24.04 LTS, AMD64** VM named `SIEM-01`. Use one processor with four cores, 8 GiB RAM, a 64 GiB growable virtual disk and one **NAT** adapter. Keep port forwarding empty. Use the VM's virtual disk for Ubuntu and aim for at least 50 GiB on its root filesystem, where the Wazuh data will live. This standard Ubuntu install avoids a documented AMD startup issue specific to importing the Wazuh appliance in VMware. [VMware Workstation](https://knowledge.broadcom.com/external/article/368667/download-and-license-vmware-desktop-hyper.html) · [Ubuntu 24.04 server images](https://releases.ubuntu.com/noble/) · [Wazuh appliance note](https://documentation.wazuh.com/current/deployment-options/virtual-machine/virtual-machine.html)

   - In **Create a New Virtual Machine**, choose **Typical** and **I will install the operating system later**. This gives you the interactive Ubuntu installer at first boot. Select **Linux → Ubuntu 64-bit**. A suggested VM folder on the chosen SSD is `C:\VMs\SIEM-01`.
   - On the 64 GB disk screen, choose **Store virtual disk as a single file**. In **Customize Hardware**, set the memory, processors and NAT adapter as above. Under **CD/DVD**, select **Use ISO image file**, browse to the downloaded server ISO and enable **Connect at power on**. Finish the wizard and power on the VM. [VMware wizard](https://knowledge.broadcom.com/external/article/315434/create-virtual-machines-in-vmware-workst.html)
   - In the Ubuntu installer, keep the wired DHCP configuration. At **Guided storage**, select the new 64 GB virtual disk and clear **Set up this disk as an LVM group** for a simple layout. Check that `/` uses most of the disk before confirming. Use `siem-01` for the Ubuntu server name. [Ubuntu installation](https://ubuntu.com/server/docs/installation/) · [Guided storage](https://canonical-subiquity.readthedocs-hosted.com/en/latest/howto/configure-storage.html)
   - Skip Ubuntu Pro. Select **Install OpenSSH server** and leave password authentication enabled for the first login from the Windows host over VMware NAT. Leave the optional server snaps unselected. When installation and updates finish, select **Reboot Now**. If Ubuntu prompts for the installation medium to be removed, keep the VM running. In Workstation choose **VM → Removable Devices → CD/DVD (SATA) → Disconnect**. If the menu already offers **Connect**, the drive is disconnected. Click in the guest console and press **Enter**, then sign in when the login prompt appears. [Ubuntu installer screens](https://canonical-subiquity.readthedocs-hosted.com/en/latest/tutorial/screen-by-screen.html)

3. In the Ubuntu guest, use `df -h /` to check the filesystem and `ip -brief -4 address` to identify the address on the NAT adapter. Follow the official Wazuh Quickstart's **all-in-one** installation assistant for the current supported release. Store its generated credentials locally. Open the dashboard on Windows at `https://<guest-IP>`. The dashboard uses a locally issued certificate on a fresh installation. [Wazuh Quickstart and sizing](https://documentation.wazuh.com/current/quickstart.html)
4. In the dashboard, choose **Deploy new agent**, select the Windows MSI, enter the guest's NAT address and give the agent the name `WIN-LAB`. Run its generated command in an elevated Windows PowerShell window and start `WazuhSvc`. Use an agent version matching the manager. Record the manager and agent versions, the endpoint's **Active** state and observation time. The agent's default Windows event sources include Security, System and Application. [Windows agent](https://documentation.wazuh.com/current/installation-guide/wazuh-agent/wazuh-agent-package-windows.html) · [Windows event sources](https://documentation.wazuh.com/current/user-manual/capabilities/log-data-collection/configuration.html)
5. Install the Windows x64 Wireshark package and its included Npcap driver. Find the VMware NAT adapter (usually `VMnet8`) and the physical Ethernet adapter in the capture list. If the dashboard opens but the agent cannot enroll, test TCP 1515 to the guest for enrollment and TCP 1514 for ongoing agent traffic with `Test-NetConnection`. Check the guest address and host virtual adapter first. [Wireshark for Windows](https://www.wireshark.org/download.html) · [VMware network modes](https://knowledge.broadcom.com/external/article/339371/using-the-virtual-network-editor-in-vmwa.html) · [Wazuh port reference](https://documentation.wazuh.com/current/getting-started/architecture.html)

To finish **M1**, record the real versions, connection state and UTC time. Keep raw logs and credentials on the PC. If enrollment is blocked, enter the first failed check and its result.

## Session 2 · Investigate a controlled Windows file change

Does Wazuh identify the file that changed and report the same content hashes as Windows?

1. In elevated Windows PowerShell, create the lab folder with `New-Item -ItemType Directory -Force -Path 'C:\CyberSecuritLab\Watched'`. In `C:\Program Files (x86)\ossec-agent\ossec.conf`, add the following line inside the existing enabled `<syscheck>` section. Leave the other monitored paths in place. Restart the agent with `Restart-Service WazuhSvc` in elevated PowerShell and allow its initial scan to finish. [File integrity monitoring](https://documentation.wazuh.com/current/proof-of-concept-guide/poc-file-integrity-monitoring.html)

   ```xml
   <directories check_all="yes" realtime="yes">C:\CyberSecuritLab\Watched</directories>
   ```

2. In PowerShell on Windows, create a disposable file and record its first hash. Each run uses a new name.

   ```powershell
   $runId = [guid]::NewGuid().ToString('N').Substring(0, 8)
   $sample = "C:\CyberSecuritLab\Watched\policy-$runId.txt"
   Set-Content -LiteralPath $sample -Value 'revision=1' -Encoding ascii
   [DateTimeOffset]::UtcNow.ToString('o')
   Get-FileHash -LiteralPath $sample -Algorithm SHA256
   ```

3. In the dashboard's File Integrity Monitoring events, filter to `WIN-LAB` and the unique sample filename. Once its creation is visible, run the next block in the same PowerShell session.

   ```powershell
   Add-Content -LiteralPath $sample -Value 'revision=2' -Encoding ascii
   [DateTimeOffset]::UtcNow.ToString('o')
   Get-FileHash -LiteralPath $sample -Algorithm SHA256
   ```

4. Open the **modified** event for that exact filename. Compare its `syscheck.sha256_before` and `syscheck.sha256_after` with the two local values, ignoring letter case. Record the actual rule ID, agent, time, hash comparison and disposition. If an event is missing, check the agent's status, watched path, initial scan and dashboard time range, then retest with a fresh file.

To finish **M2**, make a short table with the action, local observation, alert observation and conclusion. The operator's recorded edit supplies the reason for classifying the change as authorized.

## Session 3 · Investigate a monitoring agent reconnect

After a controlled service restart, when does the network connection return and when can the analyst verify delivery of a new event?

1. Confirm `WIN-LAB` is active. Open Wireshark on the VMware host adapter that reaches the guest. Start a capture with `host MANAGER_IPV4 and tcp port 1514`, replacing `MANAGER_IPV4` with the guest's actual NAT address. Display packet times in UTC. [Capture interfaces](https://wiki.wireshark.org/CaptureSetup/Ethernet) · [Wazuh connection service](https://documentation.wazuh.com/current/user-manual/manager/wazuh-manager.html)
2. In elevated Windows PowerShell, record the time with `[DateTimeOffset]::UtcNow.ToString('o')`, then run `Restart-Service WazuhSvc` once. This briefly interrupts the lab agent. Check its recent connection messages with `Get-Content 'C:\Program Files (x86)\ossec-agent\ossec.log' -Tail 60`. Record the reconnection time and convert the log's time zone to UTC when needed. [Windows agent log path](https://documentation.wazuh.com/current/user-manual/agent/agent-enrollment/troubleshooting.html)
3. In Wireshark, use the **display filter** `tcp.port == 1514`. Identify the new connection's SYN, SYN/ACK and ACK, then isolate its `tcp.stream`. Record the three frame numbers and handshake time. Use the endpoint roles and port to match it to the local connection record. A brief restart may fit inside the dashboard's heartbeat interval.
4. After reconnection and the agent's initial scan, repeat the file-change test with a fresh sample. Record the first alert for that unique filename and stop the capture. The handshake establishes TCP reachability. The agent log and new dashboard alert establish that the monitoring path recovered. The transport is encrypted, so frame contents alone cannot identify the alert.
5. For the wired exercise, start a separate short capture on **Ethernet** using the capture filter `port 53 and host RESOLVER_IP`, substituting the DNS resolver routed over that adapter. In Windows run `nslookup -type=A example.com. RESOLVER_IP` with the same substitution. Stop after the response. Use the display filter `dns.qry.name == "example.com"` and match the query and reply by transaction ID. Record the response code and elapsed time. A VPN or local DNS proxy may use another interface. Record the route you actually observed. The physical NIC generally sees the host's own unicast traffic plus applicable broadcast and multicast traffic on a switched LAN. [Wireshark Ethernet capture](https://wiki.wireshark.org/CaptureSetup/Ethernet)

To finish **M3**, write a timeline with UTC, source, frame or alert ID, and interpretation. Record the result of the wired exercise if run. Link the two case conclusions from the README. Save a short statement of what the evidence establishes and where the capture was taken.

## Evidence for GitHub

Put raw PCAPs, event-log exports, unedited screenshots, agent keys and installer archives outside the checkout, or in the ignored `private/` directory. Use real observations in the case notes with device aliases. Manually transcribe the few relevant fields or redact a copy of a screenshot before adding it. Commit the case note and [build log](BUILD-LOG.md) in the same milestone update.
