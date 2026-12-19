# Lesson 10 — Common Ports and Protocol Numbers

## Purpose
Recognize common TCP and UDP ports and understand how client and server ports identify application services.

## Learning objectives
- Explain the port-number range.
- Identify common application ports.
- Compare TCP and UDP.
- Interpret client and server port roles.

## Port-number ranges
- 0–1023: well-known ports.
- 1024–49151: registered ports.
- 49152–65535: dynamic/private ports.

These ranges are the standard IANA classifications. Dynamic/private ports are commonly used for temporary client-side source ports.

## Important ports reviewed

| Service/protocol | Transport and port | Purpose |
|---|---|---|
| FTP data (active mode) | TCP 20 | Traditional active-mode data channel |
| FTP control | TCP 21 | FTP control connection |
| SSH | TCP 22 | Secure remote access and SFTP transport |
| Telnet | TCP 23 | Unencrypted remote terminal |
| SMTP | TCP 25 | Mail transfer/relay |
| DNS | UDP/TCP 53 | Name resolution |
| DHCP server | UDP 67 | Server-side DHCP |
| DHCP client | UDP 68 | Client-side DHCP |
| TFTP | UDP 69 | Trivial File Transfer Protocol |
| HTTP | TCP 80 | Web communication |
| POP3 | TCP 110 | Mail retrieval |
| NTP | UDP 123 | Time synchronization |
| IMAP | TCP 143 | Mailbox access/synchronization |
| SNMP queries | UDP 161 | Monitoring queries |
| SNMP traps/informs | UDP 162 | Monitoring notifications |
| HTTPS | TCP 443 | TLS-protected web communication |
| RDP | TCP/UDP 3389 | Remote Desktop |

Additional secure email ports:
- SMTP submission: TCP 587 (commonly STARTTLS).
- SMTP implicit TLS: TCP 465.
- POP3 implicit TLS: TCP 995.
- IMAP implicit TLS: TCP 993.

## TCP and UDP
TCP is connection-oriented and provides reliable, ordered delivery using mechanisms such as acknowledgements and retransmissions.

UDP is connectionless and has lower protocol overhead. It does not provide built-in delivery or ordering guarantees. UDP is not automatically faster in every situation; application requirements and network conditions matter.

## Client and server ports
A server listens on a known service port. A client usually selects a temporary source port. The destination port helps identify which service should receive the traffic.

## Practical evidence
The user correctly noted that these services had already been configured and tested in earlier lessons. No duplicate configuration was performed. Existing evidence included:
- DHCP address assignment.
- DNS resolution.
- HTTP and HTTPS browser access.
- FTP login and file operations.
- SMTP sending and POP3 receiving.
- SSH remote management.
- NTP synchronization.
- SNMP community configuration.

## Knowledge check
Score: **5/5 (100%)**.
1. HTTPS — TCP 443.
2. DHCP — UDP 67 and 68.
3. SSH — TCP 22.
4. NTP — UDP 123.
5. DNS — TCP and UDP 53.

## Security implications
Knowing ports helps administrators build firewall rules and investigate traffic. Do not assume that a port number alone proves an application is legitimate; services can use nonstandard ports, and traffic should be validated in context.

## Cleanup
No configuration changes were made in this lesson.
