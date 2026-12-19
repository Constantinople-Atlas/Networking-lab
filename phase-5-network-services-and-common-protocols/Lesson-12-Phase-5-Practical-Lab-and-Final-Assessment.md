# Lesson 12 — Phase 5 Practical Lab and Final Assessment

## Purpose
Validate the integrated network services built throughout Phase 5 and complete the final knowledge assessment.

## Lab environment
Existing Packet Tracer project; no rebuild was required.

Devices:
- PC0
- PC1
- Server0
- Switch0 (Cisco 2960), configured as SW1 for management

Addresses:
| Device | Address |
|---|---|
| Server0 | `192.168.10.100/24` |
| SW1 VLAN 1 SVI | `192.168.10.2/24` |
| PC0 | DHCP `192.168.10.110/24` |
| PC1 | DHCP `192.168.10.111/24` |

DHCP server and DNS server: `192.168.10.100`.
DNS name: `www.atlaslab.local`.
No router/default gateway was present. The client gateway `0.0.0.0` was expected in this single-subnet lab.

## Practical verification

### Step 1 — PC0 IP configuration
`ipconfig /all` showed:
- IPv4: `192.168.10.110`
- Mask: `255.255.255.0`
- DHCP server: `192.168.10.100`
- DNS server: `192.168.10.100`
- Default gateway: `0.0.0.0`

Result: Passed.

### Step 2 — DNS resolution
Command:
```text
nslookup www.atlaslab.local
```
Observed:
```text
Server: [192.168.10.100]
Address:  192.168.10.100

Non-authoritative answer:
Name:   www.atlaslab.local
Address:   192.168.10.100
```
The hostname resolved to Server0. The “Non-authoritative answer” label does not mean the returned address was wrong; it indicates the response was not presented as authoritative in that query context.

Result: Passed.

### Step 3 — Server connectivity
Command:
```text
ping 192.168.10.100
```
Observed:
```text
Reply from 192.168.10.100: bytes=32 time<1ms TTL=128
Reply from 192.168.10.100: bytes=32 time<1ms TTL=128
Reply from 192.168.10.100: bytes=32 time<1ms TTL=128
Reply from 192.168.10.100: bytes=32 time<1ms TTL=128

Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
Minimum = 0ms, Maximum = 0ms, Average = 0ms
```
Result: Passed.

### Step 4 — HTTP and HTTPS
The user confirmed that both `http://www.atlaslab.local` and `https://www.atlaslab.local` loaded successfully.

Result: Passed.

### Step 5 — FTP
Connected to `192.168.10.100`, authenticated as `cisco`, and reached the `ftp>` prompt. The session reported passive mode On. Earlier lessons had already tested listing, download, upload, and deletion.

Result: Passed.

### Step 6 — Email
Used the successful Lesson 6 evidence: PC0 sent an email to PC1 and PC1 received it. No duplicate send was required.

Result: Passed based on prior practical evidence.

### Step 7 — SSH
Connected from PC0:
```text
ssh -l atlas_admin 192.168.10.2
```
The switch prompt `SW1>` appeared. The user then entered `enable`, supplied the configured enable secret, and reached `SW1#`.

Result: Passed.

### Step 8 — NTP
`show ntp status` returned:
```text
Clock is synchronized, stratum 2, reference is 192.168.10.100
nominal freq is 250.0000 Hz, actual freq is 249.9990 Hz, precision is 2**24
reference time is EEA2E89E.000001B8 (14:3:10.440 UTC Sat Dec 19 2026)
clock offset is 1.00 msec, root delay is 0.00  msec
root dispersion is 10.18 msec, peer dispersion is 0.12 msec.
loopfilter state is 'CTRL' (Normal Controlled Loop), drift is - 0.000001193 s/s system poll interval is 4, last update was 5 sec ago.
```
This confirmed synchronization to Server0 at stratum 2, with a reported 1 ms offset.

Result: Passed.

### Step 9 — SNMP configuration
`show running-config` included:
```text
interface Vlan1
 ip address 192.168.10.2 255.255.255.0
!
snmp-server community ATLASMON RO
!
line vty 0 4
 login local
 transport input ssh
line vty 5 15
 login
!
ntp server 192.168.10.100
```
The SNMP read-only community configuration was present. External manager polling and trap delivery were not tested because of Packet Tracer limitations.

Result: Configuration passed; end-to-end SNMP monitoring not verified.

## Practical summary
| Area | Result |
|---|---|
| DHCP client configuration | Passed |
| DNS resolution | Passed |
| Server IP connectivity | Passed |
| HTTP | Passed |
| HTTPS | Passed |
| FTP authentication | Passed |
| Email delivery | Passed in Lesson 6 |
| SSH login and enable access | Passed |
| NTP synchronization | Passed |
| SNMP community configuration | Passed; polling not tested |

## Final assessment
The user completed 12 questions, one at a time, and answered all correctly.

Final score: **12/12 (100%)**.

Topics assessed:
1. DHCP Discover as the first DORA message.
2. DNS A record for IPv4.
3. HTTPS for encrypted web communication.
4. SFTP over SSH, typically TCP 22.
5. SMTP for outgoing email.
6. SSH for encrypted remote CLI access.
7. NTP over UDP 123.
8. SNMPv3 for authentication and encryption.
9. APIPA `169.254.x.x` indicating DHCP lease failure.
10. `show ntp status` for NTP synchronization status.
11. DNS as the first service to investigate when IP works but hostname fails.
12. HTTPS default TCP port 443.

## Phase 5 completion
Phase 5 — Network Services and Common Protocols — is complete.

The user demonstrated configuration and verification of core network services and achieved 100% on the final assessment. Lesson 5's earlier quiz score remains 4/5 (80%); the final assessment score is separately recorded as 12/12.

## Security and accuracy notes
- Packet Tracer success is evidence within the simulation, not proof of production-grade security or real-world interoperability.
- HTTPS page loading did not independently validate certificate trust.
- SNMP configuration was verified, but external polling and traps were not.
- The simulated mail domain `atlaslab.com` does not establish public domain ownership.
- FTP is unencrypted; use SFTP or FTPS for secure file transfer.
