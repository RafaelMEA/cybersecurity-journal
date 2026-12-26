# Network Protocols

**Platform:** LetsDefend | **Path:** Career Switch | **Status:** Completed (7 lessons + quiz)
**Goal:** Know how key protocols behave normally so I can spot abnormal traffic and pull evidence from it.

---

## 1. Introduction
A **protocol** is a set of rules that devices follow to communicate. Each has a typical **port** and behavior, so unusual behavior stands out in captures and logs.

## 2-3. TCP (Transmission Control Protocol)
TCP is **connection-oriented and reliable**: it confirms delivery, orders data, and resends lost packets (web, email, SSH).
- **Header basics:** source/destination port, sequence and acknowledgment numbers, flags, window size
- **Three-way handshake:** `SYN` then `SYN-ACK` then `ACK`
- **Flags:** SYN (start), ACK (acknowledge), FIN (graceful close), RST (abrupt reset), PSH (push data), URG (urgent)

**Security view**
- **Port scan (SYN scan):** many `SYN` packets to different ports, answered by `RST` (closed) or `SYN-ACK` (open)
- **SYN flood:** a huge number of SYNs that never complete the handshake
- Wireshark filter for connection attempts: `tcp.flags.syn == 1 && tcp.flags.ack == 0`

## 4. UDP (User Datagram Protocol)
**Connectionless and fast**, with no handshake or delivery guarantee (DNS, DHCP, NTP, streaming, VoIP).
- Easier to **spoof** because there is no handshake
- Abused in **flood and amplification** attacks
- Closed UDP ports often answer with an ICMP "port unreachable"

## 5-6. DNS (Domain Name System)
DNS translates names (like `example.com`) into IP addresses. It mainly uses **UDP port 53** (TCP for large responses and zone transfers).

**How a lookup works:** the client asks a **recursive resolver**, which checks its cache, then asks the **root servers**, then the **TLD servers** (.com), then the **authoritative server** that holds the answer.

**Common record types**
| Record | Meaning |
|--------|---------|
| A / AAAA | Name to IPv4 / IPv6 |
| CNAME | Alias to another name |
| MX | Mail servers |
| NS | Name servers |
| TXT | Free text (SPF, verification) |
| PTR | IP back to name |

**How attackers abuse DNS (what to look for in logs)**
- **DNS tunneling:** very long or odd subdomains, many TXT queries to one domain
- **DGA (domain generation algorithms):** many random-looking domains, lots of `NXDOMAIN` replies
- **Spoofing / cache poisoning:** forged answers that redirect users
- **Zone transfer (AXFR):** reconnaissance request to copy a domain's records
- Beaconing: the same domain queried at regular intervals

## 7. Telnet
Remote command-line access on **TCP port 23**, but **everything is sent in plain text**, including usernames and passwords.
- In a packet capture, the commands and credentials can be **read directly**
- Replaced by **SSH (port 22)**, which is encrypted
- Seeing Telnet on a modern network is itself a finding, and IoT botnets often scan for open Telnet

---

## Port cheat sheet
| Port | Protocol |
|------|----------|
| 20/21 | FTP |
| 22 | SSH |
| 23 | Telnet |
| 25 | SMTP |
| 53 | DNS |
| 80 / 443 | HTTP / HTTPS |
| 3389 | RDP |

## Course reflections

### Takeaways
- Knowing the **normal** behavior of each protocol is what makes the abnormal obvious.
- TCP flags tell the story of a connection. SYNs with no completed handshake point to scanning or flooding.
- DNS logs are a goldmine, since almost every connection starts with a DNS query. Odd domains show up there early.
- Plain-text protocols (Telnet, FTP, HTTP) expose credentials, so analysts can read them in captures, and so can attackers.
- Regular, repeating connections or queries (beaconing) are a strong sign of malware talking to its controller.

## Related notes
- [Network Fundamentals](../01-network-fundamentals/README.md)
- [Malware Traffic Analysis with Wireshark](../06-malware-traffic-analysis-wireshark/README.md)
