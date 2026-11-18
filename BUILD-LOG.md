# Living build log

This is the project record. At each milestone, append the result while the evidence is available, update its status below, and commit and push both together. An unexpected result belongs in the same day's entry. Record the fix and retest when they happen.

| Milestone | Status | Completion evidence |
| --- | --- | --- |
| M0 · Scope and repository | Documented · 2026-11-18 | Separate repository, architecture, test procedures and this log |
| M1 · SIEM and endpoint | Pending | Dashboard accessible, Windows agent active, UTC observation time and installed versions recorded |
| M2 · Windows file change | Pending | One alert tied to the test file, with its rule ID and independently checked before/after hashes |
| M3 · Network investigation and portfolio summary | Pending | TCP stream matched to the agent log, evidence of fresh alert delivery, and two short case conclusions linked from the README |

## 2026-11-18 · M0 · Project kickoff

- Selected the Windows 11 desktop as the analyst workstation and monitored endpoint. The planned guest is Ubuntu Server 24.04 LTS with the Wazuh all-in-one deployment on VMware NAT.
- Selected Wireshark on the host so an analyst can choose the VMware interface for agent traffic or the wired interface for a DNS lookup.
- The first release covers two investigations. The repository starts private. Raw captures, host identifiers and installation credentials stay on the lab PC. Sanitized observations can support a later portfolio release.
- Completed the architecture and [runbook](RUNBOOK.md). Next observation is the desktop's virtualization status and available SSD space. Software versions and measurements will come from the deployed systems.

## Entry format

Copy these lines under a new dated milestone heading. Use UTC for event and packet times so evidence from both systems can be compared.

- **Question and setup** — State what you tested, the relevant versions and the change made.
- **Expected and observed** — Record actual times, rule or frame numbers, hashes, and discrepancies where relevant.
- **Evidence** — Link a sanitized note, table or image. Use roles such as `WIN-LAB` and `SIEM-01` for device names.
- **Conclusion and next action** — Record the analyst's disposition, what remains uncertain and the next check.

When working from a local clone, stage the named milestone files, review `git diff --cached`, commit the result and run `git push origin main`. The commit history provides the revision for each entry.
