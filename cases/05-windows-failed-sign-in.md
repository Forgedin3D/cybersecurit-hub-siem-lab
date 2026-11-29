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

On November 29, I searched the workstation’s Security log for both successful logons (`4624`) and failed logons (`4625`) for `SIEMLab-NoUser` on November 28 from 10:25 to 10:40 AM Phoenix time (17:25–17:40 UTC). The only row was the known failure, record `1607331`. Windows recorded no successful sign-in for that test name on this workstation during the interval.

The Wazuh Events view showed the same failed sign-in. Its **Authentication failure** filter was still active, so the dashboard comparison for successful logons is pending.

## Analyst disposition

The shared record number in the same workstation’s Security channel ties the alert to the local event. The Wazuh rule description allows for either an unknown user or a bad password. Windows’ more specific substatus identifies the unknown user, which agrees with the local account check. I documented the sign-in as an expected authentication failure from the controlled lab test.

[Test procedure](../RUNBOOK.md#investigate-one-failed-windows-sign-in) · [Build log](../BUILD-LOG.md#2026-11-28--failed-windows-sign-in-verified) · [Microsoft event 4625 reference](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4625)
