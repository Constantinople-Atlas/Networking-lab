# Lesson 12 — Phase 4 Practical Routing Lab and Final Assessment

## Lab objectives
Build a two-router, two-LAN IPv4 topology in Cisco Packet Tracer, configure router interfaces and static routes, and verify connectivity in both directions.

## 1. Devices used
- 2 × Cisco 2911 routers: R1 and R2.
- 2 × Cisco 2960 switches: SW1 and SW2.
- 4 × PCs: PC1, PC2, PC3, PC4.

## 2. Physical connections
| From | To |
|---|---|
| PC1 Fa0 | SW1 Fa0/1 |
| PC2 Fa0 | SW1 Fa0/2 |
| SW1 Gi0/1 | R1 G0/0 |
| PC3 Fa0 | SW2 Fa0/1 |
| PC4 Fa0 | SW2 Fa0/2 |
| SW2 Gi0/1 | R2 G0/0 |
| R1 G0/1 | R2 G0/1 |

Use suitable Ethernet connections in Packet Tracer. Wait for links to become operational before interpreting interface states.

## 3. IP addressing plan
| Device | Interface | IP address | Mask | Default gateway |
|---|---|---|---|---|
| PC1 | FastEthernet0 | `192.168.10.10` | `255.255.255.0` | `192.168.10.1` |
| PC2 | FastEthernet0 | `192.168.10.11` | `255.255.255.0` | `192.168.10.1` |
| R1 | G0/0 | `192.168.10.1` | `255.255.255.0` | — |
| R1 | G0/1 | `10.0.0.1` | `255.255.255.252` | — |
| R2 | G0/1 | `10.0.0.2` | `255.255.255.252` | — |
| R2 | G0/0 | `192.168.20.1` | `255.255.255.0` | — |
| PC3 | FastEthernet0 | `192.168.20.10` | `255.255.255.0` | `192.168.20.1` |
| PC4 | FastEthernet0 | `192.168.20.11` | `255.255.255.0` | `192.168.20.1` |

The transit network is `10.0.0.0/30`. Its usable IPv4 host addresses are `10.0.0.1` and `10.0.0.2`.

## 4. Configure R1
```cisco
enable
configure terminal
interface gigabitEthernet 0/0
ip address 192.168.10.1 255.255.255.0
no shutdown
exit
interface gigabitEthernet 0/1
ip address 10.0.0.1 255.255.255.252
no shutdown
exit
end
show ip interface brief
```

**Observed during this lab (before R2's transit interface was configured):**
```text
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0     192.168.10.1    YES manual up                    up
GigabitEthernet0/1     10.0.0.1        YES manual up                    down
GigabitEthernet0/2     unassigned      YES unset  administratively down down
Vlan1                  unassigned      YES unset  administratively down down
Router#
```
G0/1 was initially `up/down` in the earlier output because the far end had not yet been configured/activated. After R2 was configured, the transit link became operational.

## 5. Configure R2
```cisco
enable
configure terminal
interface gigabitEthernet 0/0
ip address 192.168.20.1 255.255.255.0
no shutdown
exit
interface gigabitEthernet 0/1
ip address 10.0.0.2 255.255.255.252
no shutdown
exit
end
show ip interface brief
```

**Observed after R2 configuration:**
```text
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0     192.168.20.1    YES manual up                    up
GigabitEthernet0/1     10.0.0.2        YES manual up                    up
GigabitEthernet0/2     unassigned      YES unset  administratively down down
Vlan1                  unassigned      YES unset  administratively down down
Router#
```

## 6. Verify the transit link
From R1:
```cisco
ping 10.0.0.2
```

**Actual observed output:**
```text
%SYS-5-CONFIG_I: Configured from console by console
ping 10.0.0.2

Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 10.0.0.2, timeout is 2 seconds:
.!!!!
Success rate is 80 percent (4/5), round-trip min/avg/max = 0/0/0 ms

Router#
```
Four of five probes succeeded. The first probe can fail while ARP resolves the next-hop MAC address. The remaining successful probes demonstrated transit connectivity.

## 7. Configure the static route on R1
```cisco
enable
configure terminal
ip route 192.168.20.0 255.255.255.0 10.0.0.2
end
show ip route
```

**Actual observed route-table entries on R1:**
```text
Gateway of last resort is not set

     10.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C       10.0.0.0/30 is directly connected, GigabitEthernet0/1
L       10.0.0.1/32 is directly connected, GigabitEthernet0/1
     192.168.10.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.10.0/24 is directly connected, GigabitEthernet0/0
L       192.168.10.1/32 is directly connected, GigabitEthernet0/0
S    192.168.20.0/24 [1/0] via 10.0.0.2

Router#
```
The `S` entry confirms that R1 installed the static route to R2's LAN.

## 8. Configure the return route on R2
```cisco
enable
configure terminal
ip route 192.168.10.0 255.255.255.0 10.0.0.1
end
show ip route
```

**Actual observed route-table entries on R2:**
```text
Gateway of last resort is not set

     10.0.0.0/8 is variably subnetted, 2 subnets, 2 masks
C       10.0.0.0/30 is directly connected, GigabitEthernet0/1
L       10.0.0.2/32 is directly connected, GigabitEthernet0/1
S    192.168.10.0/24 [1/0] via 10.0.0.1
     192.168.20.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.20.0/24 is directly connected, GigabitEthernet0/0
L       192.168.20.1/32 is directly connected, GigabitEthernet0/0

Router#
```
The return route is essential: R2 needs to know how to send responses to the `192.168.10.0/24` network.

## 9. End-to-end connectivity tests
The following are the user's actual reported Packet Tracer test results:

### PC1 to PC3 (`192.168.20.10`)
```text
C:\>ping 192.168.20.10

Pinging 192.168.20.10 with 32 bytes of data:

Request timed out.
Reply from 192.168.20.10: bytes=32 time<1ms TTL=126
Reply from 192.168.20.10: bytes=32 time<1ms TTL=126
Reply from 192.168.20.10: bytes=32 time<1ms TTL=126

Ping statistics for 192.168.20.10:
    Packets: Sent = 4, Received = 3, Lost = 1 (25% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms
```

### PC1 to PC4 (`192.168.20.11`)
```text
C:\>ping 192.168.20.11

Pinging 192.168.20.11 with 32 bytes of data:

Request timed out.
Reply from 192.168.20.11: bytes=32 time<1ms TTL=126
Reply from 192.168.20.11: bytes=32 time<1ms TTL=126
Reply from 192.168.20.11: bytes=32 time<1ms TTL=126

Ping statistics for 192.168.20.11:
    Packets: Sent = 4, Received = 3, Lost = 1 (25% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms
```

### PC3 to PC1 (`192.168.10.10`)
```text
C:\>ping 192.168.10.10

Pinging 192.168.10.10 with 32 bytes of data:

Reply from 192.168.10.10: bytes=32 time<1ms TTL=126
Reply from 192.168.10.10: bytes=32 time<1ms TTL=126
Reply from 192.168.10.10: bytes=32 time<1ms TTL=126
Reply from 192.168.10.10: bytes=32 time<1ms TTL=126

Ping statistics for 192.168.10.10:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms
```

### PC1 to PC2 (`192.168.10.11`)
```text
C:\>ping 192.168.10.11

Pinging 192.168.10.11 with 32 bytes of data:

Reply from 192.168.10.11: bytes=32 time<1ms TTL=128
Reply from 192.168.10.11: bytes=32 time<1ms TTL=128
Reply from 192.168.10.11: bytes=32 time<1ms TTL=128
Reply from 192.168.10.11: bytes=32 time<1ms TTL=128

Ping statistics for 192.168.10.11:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms
```

### PC3 to PC4 (`192.168.20.11`)
```text
C:\>ping 192.168.20.11

Pinging 192.168.20.11 with 32 bytes of data:

Reply from 192.168.20.11: bytes=32 time<1ms TTL=128
Reply from 192.168.20.11: bytes=32 time<1ms TTL=128
Reply from 192.168.20.11: bytes=32 time<1ms TTL=128
Reply from 192.168.20.11: bytes=32 time<1ms TTL=128

Ping statistics for 192.168.20.11:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
Approximate round trip times in milli-seconds:
    Minimum = 0ms, Maximum = 0ms, Average = 0ms
```

### Results summary
| Test | Replies | Loss |
|---|---:|---:|
| PC1 → PC3 | 3/4 | 25% |
| PC1 → PC4 | 3/4 | 25% |
| PC3 → PC1 | 4/4 | 0% |
| PC1 → PC2 | 4/4 | 0% |
| PC3 → PC4 | 4/4 | 0% |

The first two tests each lost the initial probe and then received three replies. Initial ARP resolution is a plausible explanation, especially because subsequent tests succeeded, but the ping output alone does not prove the exact cause. The same-LAN tests had TTL 128; inter-LAN tests had TTL 126, consistent with packets crossing two routers when the PC's initial TTL is 128.

## 10. Troubleshooting guide
If a ping fails:
1. On the PC, verify IP address, subnet mask, and default gateway.
2. Ping the local gateway.
3. On each router, run `show ip interface brief`.
4. Confirm transit interfaces are `up/up`.
5. Run `show ip route` on both routers.
6. Confirm R1 has `192.168.20.0/24` via `10.0.0.2`.
7. Confirm R2 has `192.168.10.0/24` via `10.0.0.1`.
8. Confirm switch-to-router and router-to-router cabling.
9. Check that the destination PC is powered on and correctly addressed.
10. Repeat the ping and compare the results.

Do not change multiple settings at once. Record the current configuration, identify the likely fault, make one planned change, and test again.

## 11. Security and operational implications
- Static routes should point only to intended next hops.
- Incorrect routes can black-hole traffic or create loops in more complex topologies.
- Keep device configurations backed up and restrict administrative access.
- Use strong authentication and secure management protocols in real networks.
- A successful ping only demonstrates ICMP reachability; it does not prove application services are available.
- Packet Tracer is a simulator. Results are useful for learning but do not replace validation on production equipment.

## 12. Save the Packet Tracer project
The user confirmed saving the project as:
`Phase-4-Static-Routing-Lab.pkt`

Keep the `.pkt` file alongside the lesson documents in the local lab repository if desired. The ZIP created for these documents does not contain the Packet Tracer file unless it is separately copied into the folder.

## 13. Final Phase 4 assessment
The user completed a 12-question multiple-choice assessment and answered all 12 correctly (12/12, 100%).

1. Primary purpose of a router — **B:** forward packets between different IP networks.
2. Routing table contents — **B:** destination networks and paths.
3. Cisco route code `C` — **C:** directly connected network.
4. IPv4 routing table command — **B:** `show ip route`.
5. Static route — **B:** manually configured by an administrator.
6. Purpose of R2 return route — **B:** send responses back to PC1's network.
7. Meaning of `0.0.0.0 0.0.0.0` — **B:** default route used when no more-specific route matches.
8. RIP metric — **B:** hop count.
9. Longest Prefix Match — **A:** select the most specific matching prefix.
10. `encapsulation dot1Q 10` — **B:** associate subinterface traffic with VLAN 10 tagging.
11. `administratively down/down` — **B:** interface disabled by configuration.
12. R1–R2 transit network — **C:** `10.0.0.0/30`.

## 14. Phase 4 completion
Phase 4 is complete. The user saved the Packet Tracer project and passed the final assessment with 12/12. The standalone Phase 4 lesson documents are intended to be committed and pushed together as one phase.
