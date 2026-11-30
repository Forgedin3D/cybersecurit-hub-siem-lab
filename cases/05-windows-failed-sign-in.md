# Case 05 · Investigating a failed Windows sign-in

**Question.** Did Wazuh detect the exact sign-in attempt I generated on the Windows workstation, and could I determine why Windows rejected it?

**Finding.** PowerShell and the Wazuh alert both identified Security event `4625`, record `1607331`, for `SIEMLab-NoUser` on `WIN-LAB`. Windows reported that the account did not exist. Wazuh classified the event under rule `60122`, level `5`.

## The controlled attempt

On November 28, 2026, I checked that the Windows Logon audit policy included `Success and Failure` and that the local account list did not contain `SIEMLab-NoUser`. I used `runas.exe` to try to start `whoami.exe` once under that test name. Windows rejected the request with error `1326`. I queried the Security log for the test name and opened the single matching alert in Wazuh Threat Hunting.

| Evidence | Observed value |
| --- | --- |
| Windows Security log in PowerShell | Event `4625`, record `1607331`, created at `10:29:14` Phoenix time |
| Windows record carried in the Wazuh alert | Agent `001` (`WIN-LAB`), channel `Security`, event `4625`, record `1607331`, target `SIEMLab-NoUser` |
| Source event time in the alert | `2026-11-28T17:29:14.1507109Z` |
| Wazuh alert timestamp | `2026-11-28T17:29:20.036Z` |
| Requested logon | Type `2` (interactive), source address `::1` (local IPv6 loopback) |
| Windows failure | Status `0xC000006D` (logon failure), substatus `0xC0000064` (account does not exist) |
| Wazuh result | Rule `60122`, level `5`, one alert under the agent, event ID and test username filters |

## Did the test account sign in successfully?

I searched for both successful logons (`4624`) and failed logons (`4625`) for `SIEMLab-NoUser` on `WIN-LAB`. In Wazuh Threat Hunting, I removed the **Authentication failure** filter so either event type could appear.

| Evidence source | Interval searched (Phoenix time) | Matching failures | Matching successes |
| --- | --- | --- | --- |
| Windows Security log | November 28, 2026, 10:25–10:40 AM | 1 | 0 |
| Wazuh alert index | November 22–29, 2026 (Last 7 days) | 1 | 0 |

The sole Wazuh result was the known failed sign-in, rule `60122`. Its underlying Windows record was `1607331`. The seven-day Wazuh range covered the 15-minute endpoint check. Neither search returned a successful sign-in for the test name during that interval.

## Analyst disposition

The shared record number in the same workstation’s Security channel ties the alert to the local event. The Wazuh rule description allows for either an unknown user or a bad password. Windows’ more specific substatus identifies the unknown user, which agrees with the local account check. I documented the sign-in as an expected authentication failure from the controlled lab test.

## ATT&CK and HIPAA audit evidence

Wazuh attached MITRE ATT&CK technique `T1531` (Account Access Removal, tactic Impact) to rule `60122`. The Windows account check showed that the test name did not exist before the attempt. The record documents a failed sign-in. To substantiate access removal, I would look for a change that interrupted a legitimate user’s access, such as an existing account being disabled. [MITRE technique T1531](https://attack.mitre.org/techniques/T1531/)

The same alert carries the Wazuh rule tag `164.312.b`. The HIPAA Security Rule’s audit-controls provision addresses recording and examining activity in systems that contain or use electronic protected health information. In this lab, the timestamp, target test account, outcome and shared Windows record ID let a reviewer repeat the investigation. This is a synthetic example of audit evidence. An assessment of a healthcare organization would also need its system scope and evidence of how staff review activity. [45 CFR § 164.312(b)](https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-164/subpart-C/section-164.312#p-164.312(b))

[Test procedure](../RUNBOOK.md#investigate-one-failed-windows-sign-in) · [Build log](../BUILD-LOG.md#2026-11-28--failed-windows-sign-in-verified) · [Microsoft event 4625 reference](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4625)
