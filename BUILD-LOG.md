# Living build log

This is the project record. At each milestone, append the result while the evidence is available, update its status below, and commit and push both together. An unexpected result belongs in the same day's entry. Record the fix and retest when they happen.

| Milestone | Status | Completion evidence |
| --- | --- | --- |
| M0 · Scope and repository | Documented · 2026-11-18 | Separate repository, architecture, test procedures and this log |
| M1 · SIEM and endpoint | In progress · VM hardware reviewed before first boot | Dashboard accessible, Windows agent active, UTC observation time and installed versions recorded |
| M2 · Windows file change | Pending | One alert tied to the test file, with its rule ID and independently checked before/after hashes |
| M3 · Network investigation and portfolio summary | Pending | TCP stream matched to the agent log, evidence of fresh alert delivery, and two short case conclusions linked from the README |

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
- Next checks are the one-processor, four-core layout, the 64 GB virtual disk on the wizard summary, and the first boot into the Ubuntu installer.

## Entry format

Copy these lines under a new dated milestone heading. Use UTC for event and packet times so evidence from both systems can be compared.

- **Question and setup** — State what you tested, the relevant versions and the change made.
- **Expected and observed** — Record actual times, rule or frame numbers, hashes, and discrepancies where relevant.
- **Evidence** — Link a sanitized note, table or image. Use roles such as `WIN-LAB` and `SIEM-01` for device names.
- **Conclusion and next action** — Record the analyst's disposition, what remains uncertain and the next check.

When working from a local clone, stage the named milestone files, review `git diff --cached`, commit the result and run `git push origin main`. The commit history provides the revision for each entry.
