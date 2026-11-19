# Case 02 · Wazuh agent reconnection

**Verified recovery.** After a controlled restart of `WazuhSvc` on November 19, 2026, `WIN-LAB` opened a new TCP connection to `SIEM-01`. The agent log confirmed the connection, and the dashboard reported a file created after real-time monitoring resumed.

## TCP handshake

Wireshark on the Windows host captured the connection on `VMware Network Adapter VMnet8`. In the saved capture `wazuh-reconnect-20261119-120456.pcapng`, display filter `tcp.stream eq 1` isolates the connection. The previous connection used Windows port `53634`. The new connection used `51998`, while the manager continued to listen on `1514`.

| Frame | Seconds from capture start | Direction | Flags | Interpretation |
| --- | ---: | --- | --- | --- |
| 113 | `261.745224700` | `WIN-LAB:51998` → `SIEM-01:1514` | `SYN` | The Windows agent opens a new connection. |
| 114 | `261.745415300` | `SIEM-01:1514` → `WIN-LAB:51998` | `SYN, ACK` | The manager acknowledges the client’s SYN and sends its own. |
| 115 | `261.745613000` | `WIN-LAB:51998` → `SIEM-01:1514` | `ACK` | The client acknowledges the manager’s SYN and completes the handshake. |

The opening SYN and final ACK were 0.3883 ms apart at the Windows capture point. Frame `116` then carried 126 bytes of client TCP payload. The packet view gives relative times. The agent log provides the wall-clock observation of reconnection.

## Endpoint and dashboard evidence

| Source | UTC on November 19 | Observation |
| --- | --- | --- |
| Windows PowerShell | `19:04:04.6262196Z` | The operator recorded this time and then ran `Restart-Service -Name WazuhSvc`. |
| Windows agent log | `19:04:24Z` | Message `4102` confirmed connection to the manager over TCP `1514`. The startup log also reported AES encryption. |
| Windows agent log | `19:04:35Z` | Message `6012` confirmed that real-time file integrity monitoring had started. |
| Windows and Wazuh file details | `19:04:56Z` file modification time | The operator created `reconnect-20261119-120456.txt` under `C:\CyberSecuritLab\Watched`. PowerShell and Wazuh showed 13 bytes. |
| Wazuh dashboard | `19:04:20.221Z` alert timestamp | Agent `001` (`WIN-LAB`) reported the same path as `added` in real-time mode under rule `554`, level `5`. |

**Analyst conclusion.** The three packets establish TCP connectivity. Agent message `4102` identifies the application connection, and the unique filename in rule `554` confirms fresh event delivery. The dashboard alert timestamp precedes the file’s reported modification time by 35.779 seconds. The operator’s action and matching file identify the event, while the timing difference leaves delivery latency undetermined.

[Lab setup and dated observations](../BUILD-LOG.md)
