# Case 03 · Wired DNS resolution

**Question.** When the Windows workstation requested an IPv4 address for `example.com`, did its configured resolver answer, and did the answer match what Windows displayed?

**Finding.** On November 23, 2026, the resolver returned two A records with reply code `0` (`NOERROR`). Both IPv4 addresses matched the output of `nslookup` on `WIN-LAB`.

## Packet evidence

Wireshark captured on the physical Ethernet interface. The Windows operator ran `nslookup -type=A example.com. $resolver`, using the first IPv4 DNS server configured on that adapter. The display filter `dns.qry.name == "example.com"` isolated the exchange.

| Frame | Seconds from capture start | UDP direction | DNS fields |
| --- | ---: | --- | --- |
| 49 | `36.203921200` | `WIN-LAB:64843` → `resolver:53` | Standard A query for `example.com`, transaction ID `0x0002`. |
| 50 | `36.216545900` | `resolver:53` → `WIN-LAB:64843` | Same ID and question. Flags `0x8180`, two answers, reply code `0`. |

The resolver returned `104.20.23.154` and `172.66.147.243`. Windows printed both in its non-authoritative answer. The difference between the two frame times was **12.6247 ms**, measured at the workstation.

## Analyst conclusion

DNS resolution worked for this hostname, workstation and resolver during the test. If the user still reported that the site failed to load, the next observation would be the workstation’s connection to one of the returned addresses on TCP 443, followed by the TLS handshake and HTTP result.

[Dated DNS observations](../BUILD-LOG.md#2026-11-23--m3--wired-ethernet-dns-lookup)

[Follow-up investigation with the HTTPS capture](04-dns-to-https.md)
