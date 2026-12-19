# Lesson 1 — Network Services and Client-Server Communication

## Purpose
Understand how clients request services from servers and verify basic LAN communication in Cisco Packet Tracer.

## Learning objectives
- Explain client-server communication.
- Distinguish a client, server, and switch.
- Use ICMP ping to test IP reachability.
- Access a web service using a browser.

## Lab environment

Devices:
- PC0
- PC1
- Server0
- Switch0 (Cisco 2960)

Connections:
- PC0 FastEthernet0 to Switch0 Fa0/1
- PC1 FastEthernet0 to Switch0 Fa0/2
- Server0 FastEthernet0 to Switch0 Fa0/3

Initial addressing:
| Device | IPv4 address | Mask |
|---|---|---|
| Server0 | 192.168.10.100 | 255.255.255.0 |
| PC0 | 192.168.10.10 | 255.255.255.0 |
| PC1 | 192.168.10.11 | 255.255.255.0 |

The PCs were later changed to DHCP in Lesson 2. No router or default gateway was required for communication within this single subnet.

## Concepts
A **client** requests a service or resource. A **server** provides that service. A switch forwards Ethernet frames between devices on the LAN.

ICMP ping tests whether an IP destination can be reached. A successful ping is useful evidence of connectivity, but does not prove that every application service is working.

HTTP is an application-layer protocol used by browsers to request web resources from web servers.

## Practical work and observed results

1. Configured Server0 with static address `192.168.10.100/24`.
2. Configured PC0 as `192.168.10.10/24` and PC1 as `192.168.10.11/24`.
3. Verified PC0-to-Server0 connectivity: 4 replies received, 0% loss, TTL 128.
4. Verified PC1-to-Server0 connectivity: 4 replies received, 0% loss, TTL 128. The reported response time reached 1 ms.
5. Confirmed Server0 HTTP service was On.
6. Opened `http://192.168.10.100` from PC0 and PC1. Both browsers displayed the default Cisco Packet Tracer webpage.

## Verification
- Both PCs could reach Server0 using ICMP.
- Both PCs could retrieve the default webpage over HTTP.

## Troubleshooting notes
If ping fails:
- Check physical links and link lights.
- Check that addresses are in the same subnet.
- Check subnet masks and interface status.
- Retry after allowing address resolution to complete.

If ping succeeds but the webpage does not load:
- Check that the HTTP service is On.
- Check the URL and server address.
- Remember that ICMP reachability and HTTP availability are separate tests.

## Security implications
HTTP does not encrypt application traffic. Credentials or other sensitive information sent over ordinary HTTP may be exposed to observers on the network. HTTPS should be used for protected web communication.

## Cleanup and continuation
The Packet Tracer project was retained and reused in later Phase 5 lessons. No cleanup was required.
