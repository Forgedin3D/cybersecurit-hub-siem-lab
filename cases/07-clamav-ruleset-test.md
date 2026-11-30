# Case 07 · Testing a ClamAV detection rule

**Question.** Can Wazuh recognize a clean ClamAV log and distinguish it from a log reporting a detection?

**Finding.** On November 30, 2026, I submitted two synthetic log lines separately in **Server management → Ruleset Test** on the lab manager. Wazuh decoded both as `clamd`. Only the positive sample matched rule `52502` at level `8`.

## Test inputs and observed results

Both lines identified `lab-endpoint`, process `clamd[4242]` and `/tmp/portfolio-test.txt`. The positive input reported the synthetic signature `Lab.Test` and ended in `FOUND`. I replaced it with a clean control ending in `OK` and ran the test again. Both input lines are available in the [runbook](../RUNBOOK.md#test-a-simulated-clamav-detection).

| Wazuh output | Positive sample (`FOUND`) | Clean control (`OK`) |
| --- | --- | --- |
| Phase 2 decoder | `clamd` | `clamd` |
| Other Phase 2 fields | `extra_data` = `Lab.Test` and `url` = `/tmp/portfolio-test.txt` | Only the decoder name appeared |
| Phase 3 rule and level | `52502`, level `8` | Output ended after Phase 2 |
| Rule description | `ClamAV: Virus detected` | None displayed |
| Tester message | `Alert to be generated.` | None displayed |

## Interpretation

The clean control reached the same decoder as the positive sample. Seeing `clamd` for the `OK` line showed that Wazuh recognized its format. Only the sample reporting a detection produced the virus rule match. The observed behavior agrees with the [Wazuh 4.14.10 ClamAV rule](https://github.com/wazuh/wazuh/blob/v4.14.10/ruleset/rules/0320-clam_av_rules.xml).

This test verified how the manager handled two supplied records. To verify end-to-end antivirus detection, I would need a scanner-generated endpoint event and its corresponding Wazuh alert. [Wazuh rules testing](https://documentation.wazuh.com/current/user-manual/ruleset/testing.html)
