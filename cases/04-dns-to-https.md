# Case 04 · Following a DNS answer through HTTPS

**Question.** After the Windows workstation resolved `example.com`, could it connect to one of the returned IPv4 addresses and obtain a successful HTTPS response?

**Finding.** On November 28, 2026, curl reached `172.66.147.243` on TCP port `443` and reported HTTP `200`. The saved Ethernet capture connects that address to the DNS reply, the TCP handshake and the TLS 1.3 negotiation for `example.com`.

## From lookup to response

The operator ran `nslookup -type=A` on Windows, then supplied one returned address to `curl.exe -4 --http1.1` using `--resolve`. This kept the hostname in the URL and selected which address curl would contact. Frame times below are relative to the start of this capture.

| Frame or source | Time (seconds) | Observation |
| --- | ---: | --- |
| `800` | `30.2067390` | Windows sent an A query for `example.com` to its Ethernet resolver. |
| `801` | `30.2196719` | Reply with matching ID `0x0002` and code `0`. The two A records were `172.66.147.243` and `104.20.23.154`, matching `nslookup`. |
| `1041–1043` | `40.2830628` to `40.2978364` | Windows port `54762` sent SYN to `172.66.147.243:443`. The server replied SYN/ACK, and Windows acknowledged it. |
| `1044` | `40.3003439` | The TLS Client Hello carried `example.com` in the Server Name Indication extension. |
| `1046` | `40.3195644` | The Server Hello selected TLS 1.3 (`supported_versions` value `0x0304`). Encrypted TLS records followed. |
| Windows curl | | The client printed `Peer 172.66.147.243` and `HTTP 200`. |
| `1062–1065` | `40.4324036` to `40.4470527` | Both endpoints sent FIN/ACK and acknowledged the close. |

The DNS reply arrived **12.9329 ms** after its query. The TCP handshake took **14.7736 ms** from the initial SYN to the final ACK, measured on the workstation’s capture clock.

## How the connection was identified

The capture filter was `port 53 or tcp port 443`. The DNS display filter `dns.qry.name == "example.com"` locates the lookup. Curl’s reported peer and temporary local port give this Wireshark display filter for the HTTPS exchange.

```wireshark
ip.addr == 172.66.147.243 && tcp.port == 54762 && tcp.port == 443
```

It selected 21 of 1,199 captured packets. The Client Hello provided an independent hostname check. HTTPS encrypted the response on the wire. Curl supplied the application-level result after decryption.

## Troubleshooting conclusion

The earlier attempts resolved the name but stopped when curl rejected a malformed `--resolve` value with error `49`. The retry used one numeric address from the fresh DNS answer. Matching the address, local port and TLS hostname distinguished this request from background port 443 traffic.

[Repeat the test](../RUNBOOK.md#follow-a-dns-answer-through-https)
