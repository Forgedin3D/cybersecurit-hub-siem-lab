# Case 01 · Windows file integrity

**Verified authorized change.** On November 19, 2026, the operator appended `revision=2` to `C:\CyberSecuritLab\Watched\policy-3a84367d.txt` on `WIN-LAB` (Wazuh agent `001`). Rule `550` recorded the same file states that the operator measured independently in PowerShell.

| Action | Windows observation | Wazuh observation | Finding |
| --- | --- | --- | --- |
| Create the file | `Set-Content` wrote `revision=1`. `Get-FileHash` recorded the baseline. | Rule `554`, level `5`, recorded the file addition at `15:29:23.756Z`. | The endpoint and path identify the test file. |
| Edit the file | `Add-Content` appended `revision=2`. A second `Get-FileHash` recorded the new SHA-256. | Rule `550`, level `7`, recorded the modification at `15:46:46.230Z` in `realtime` mode. The size increased from 12 to 24 bytes. | Both SHA-256 fields in the modified alert matched their corresponding local measurements. |

### Hash comparison

| State | Field in rule 550 | SHA-256 measured by both Windows and Wazuh | Size in alert |
| --- | --- | --- | --- |
| Before the append | `syscheck.sha256_before` | `d6b3708b0fc20638c19988464564709a63f7b0cbb9c5de660b7126c96bf97d58` | 12 bytes |
| After the append | `syscheck.sha256_after` | `d39e26b39e22cbec9deb54210c23033ef7673ed1b4bde7b2ee102e06bc86b79a` | 24 bytes |

Each ASCII line was 10 characters followed by a two-byte Windows line ending. The 12-byte increase accounts for the second line. The matching hashes establish the change in contents. The operator’s documented append establishes why the change was expected.

### Reading the timestamps

Wazuh recorded the file’s modification time changing from `15:29:35Z` to `15:46:59Z`. The Unix values `1795102175` and `1795103219` in the event correspond to those UTC times. The dashboard displayed them as `08:29:35` and `08:46:59`, establishing the UTC−07:00 offset used above.

The modified alert displayed `08:46:46.230` (`15:46:46.230Z`). Windows reported its last write at `15:46:59.9419058Z`, about 13.71 seconds later. The cause of this difference and the delivery latency remain undetermined.

[Lab setup and dated observations](../BUILD-LOG.md)
