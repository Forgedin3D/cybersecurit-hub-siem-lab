# Case 08 · Detecting the loss of one Remote ID source in Wazuh

**Finding.** On December 1, 2026, I unplugged an ESP32 beacon while a Ruko R111S kept broadcasting on the same bench. The receiver reported the beacon as lost and continued receiving the Ruko. I traced that loss to one level 5 Wazuh alert. The beacon returned to its original slot after power was restored. Two rescans and the final stop produced zero additional loss alerts.

## How the alert reached Wazuh

The Waveshare RID-01 receiver ran R7 firmware in PRIVATE mode. A Python bridge on Windows read its BLE Remote ID summaries over USB and wrote one JSON record per line. The Wazuh agent on `WIN-LAB` forwarded the records to the Ubuntu manager. The bridge emitted `source_lost` once when a previously active slot explicitly reported `LOST` while a peer remained `ACTIVE`. Custom rule `100810` matched that live USB event. In a separate Wazuh rule test, a simulated loss matched the rule and a healthy sample decoded without a loss alert.

## Bench evidence

I powered on the Ruko first (T01), then ESP32 Beacon #1 (T02). In the first scan, both packet counters advanced during a shared baseline.

| Baseline observation (UTC) | T01 packets | T02 packets | Receiver state |
| --- | ---: | ---: | --- |
| 21:19:50.280 | 138 | 1 | Both ACTIVE |
| 21:21:00.960 | 583 | 73 | Both ACTIVE |

In scan session 2, I marked the unplug at 21:33:56.473 UTC. T02 went from ACTIVE to STALE to LOST and held at 335 packets. Across the three snapshots around the loss, T01 stayed ACTIVE and advanced from 567 to 574 to 582 packets.

I matched the full event ID in the Windows file to the one in Wazuh Threat Hunting. The table uses the same alias for the private run ID in both records and preserves the event sequence number.

| Field | Windows JSONL | Indexed Wazuh alert |
| --- | --- | --- |
| Bridge event ID | `run-A-294` | `run-A-294` |
| Observed UTC | 21:34:05.153 | 21:34:05.153 |
| Scan session / snapshot | 2 / 133 | 2 / 133 |
| Slot / state | T02 / LOST | T02 / LOST |
| Packets / active peers | 335 / 1 | 335 / 1 |

Wazuh timestamped the alert at 21:34:07.206 UTC. T02 appeared as LOST in 11 successive complete snapshots, with one loss event and one matching alert. On power restoration, the bridge recorded `slot_returned` at 21:34:23.491 UTC. T02 was ACTIVE at 341 packets and reached 430 before STOP.

## Rescan and stop controls

I kept both transmitters powered and pressed RESCAN twice. Each pair below is T01 / T02. Both slots were ACTIVE in every complete paired snapshot across these three sessions.

| Scan session | First complete pair | Last complete pair | Action recorded by the bridge (UTC) |
| --- | ---: | ---: | --- |
| 3 | 2 / 1 | 192 / 40 | RESCAN at 22:21:48.350 |
| 4 | 8 / 1 | 198 / 61 | RESCAN at 22:22:20.626 |
| 5 | 1 / 1 | 252 / 90 | STOP at 22:23:07.299 |

At the final stop I saw roughly 100 T02 packets on the handheld. The last complete pair in the file captured 90. Six incomplete reports followed before STOP. The bridge recorded incomplete reports separately, so they generated no loss events.

**Interpretation.** The active Ruko showed the shared receiver and collection path could still receive updates during the beacon outage. The power change explained the silence in this controlled test. On another bench or in the field, the same alert would call for checking the transmitter and reception conditions. Slot labels are local to each scan. This exercise measured continuity of received updates without a GNSS position.

[RID-01 R7 receiver validation](https://github.com/Forgedin3D/cybersecurit-hub-rid01/blob/38c318f829bffd9d7af4cb426030deb863fa36a3/docs/waveshare/R7_VALIDATION.md)
