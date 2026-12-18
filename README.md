# Task 5: Capture and Analyze Network Traffic Using Wireshark

**Internship:** Elevate Labs - Cyber Security Internship
**Author:** Suraj Simson S

## Objective
Capture live network packets and identify basic protocols and traffic types.

## Tools Used
- Wireshark (free)
- Kali Linux (VirtualBox VM, NAT network, interface `eth0`)
- Terminal utilities: `ping`, `nslookup`, `curl`

## Steps Performed
1. Verified internet connectivity with `ping -c 2 google.com`.
2. Started Wireshark (`sudo wireshark`) and began capturing on `eth0`.
3. Generated traffic from a second terminal:
   ```
   ping -c 5 google.com
   nslookup github.com
   curl http://neverssl.com
   curl https://example.com
   ```
4. Stopped the capture after about a minute.
5. Saved the capture as `task5_capture.pcap` (Wireshark/tcpdump - pcap format).
6. Applied display filters (`dns`, `icmp`, `tcp`, `http`, `tls`) and inspected packet details.
7. Documented the findings in [report.md](report.md).

## Protocols Identified
| Protocol | Filter | Purpose in this capture |
|----------|--------|-------------------------|
| DNS | `dns` | Resolved domain names (google.com, github.com, neverssl.com, example.com) |
| ICMP | `icmp` | Ping echo requests and replies to google.com |
| TCP | `tcp` | Connections for HTTP and HTTPS (3-way handshake, FIN) |
| HTTP | `http` | Unencrypted `GET /` and `200 OK` response |
| TLS 1.3 | `tls` | Encrypted HTTPS session to example.com |

## Repository Contents
```
.
├── README.md
├── report.md
├── task5_capture.pcap
└── screenshots/
    ├── wireshark_capture.png
    ├── dns.png
    ├── icmp.png
    ├── tcp.png
    ├── http.png
    ├── tls.png
    └── tls_packet.png
```

## Key Learnings
- Wireshark captures packets live and display filters isolate each protocol.
- HTTP traffic is readable in plain text, while TLS traffic is encrypted.
- DNS resolution happens before a connection is made.
- TCP connections begin with a SYN, SYN-ACK, ACK handshake.
