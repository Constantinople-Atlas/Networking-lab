# Lesson 2 — DHCP: Automatic IP Address Assignment

## Purpose
Configure a Packet Tracer server to assign IPv4 configuration automatically to clients.

## Learning objectives
- Explain DHCP and the DORA exchange.
- Identify the configuration DHCP can provide.
- Configure a DHCP pool.
- Verify a client lease.

## Lab environment
Reused Lesson 1 topology: PC0, PC1, Server0, and Switch0 (2960), connected to the same LAN.

Server0 remained statically configured:
- IPv4: `192.168.10.100`
- Mask: `255.255.255.0`

The DHCP pool used:
| Setting | Value |
|---|---|
| Pool name | `LAN_POOL` |
| Default gateway | `0.0.0.0` |
| DNS server initially | `0.0.0.0` |
| Start address | `192.168.10.110` |
| Subnet mask | `255.255.255.0` |
| Maximum users | `50` |

There was also a default `serverPool`. Packet Tracer did not allow that pool to be removed in the UI; its fields were editable.

## Concepts
DHCP (Dynamic Host Configuration Protocol) automatically supplies network settings such as an IPv4 address, subnet mask, default gateway, and DNS server.

The common DHCP sequence is **DORA**:
1. Discover — client searches for DHCP servers.
2. Offer — server offers an address.
3. Request — client requests the offered address.
4. Acknowledge — server confirms the lease.

DHCP commonly uses UDP port 67 on the server side and UDP port 68 on the client side.

## Practical work and observed results

1. Opened Server0 > Services > DHCP.
2. Created and enabled `LAN_POOL` with the values above.
3. Changed PC0 and PC1 from static addressing to DHCP.
4. Initial PC0 lease unexpectedly became `192.168.10.1`, even though the custom pool began at `.110`.
5. In Simulation Mode, the observed DHCP Offer showed:
   - Client address: `0.0.0.0`
   - Your client address: `192.168.10.1`
   - Server address: `192.168.10.100`
   - Relay agent: `0.0.0.0`
   - Client MAC: `0050.0F39.76B8`
   - DNS: `0.0.0.0`
6. The packet confirmed that Server0 offered `.1`; it did not identify which configured pool generated the offer.
7. With the user's approval, the default `serverPool` start address was changed from `192.168.10.0` to `192.168.10.200`.
8. After renewing the lease, PC0 received `192.168.10.110` and PC1 received `192.168.10.111`.

Observed client settings after DHCP:
| Client | Address | Mask | Gateway at this stage | DNS at this stage |
|---|---|---|---|---|
| PC0 | 192.168.10.110 | 255.255.255.0 | 0.0.0.0 | 0.0.0.0 |
| PC1 | 192.168.10.111 | 255.255.255.0 | 0.0.0.0 | 0.0.0.0 |

The gateway was `0.0.0.0` because this isolated LAN had no router. DNS was configured in Lesson 3.

Connectivity tests:
- PC0 to Server0: 4/4 replies, 0% loss, TTL 128.
- PC1 to Server0: 4/4 replies, 0% loss, TTL 128.

## Troubleshooting notes
The initial `.1` offer showed that the server was not behaving as expected relative to the custom pool. Changing the default pool start address was followed by the expected `.110` and `.111` leases. The exact pool responsible for the initial offer was not proven by the captured packet, so it should not be stated as a packet-level certainty.

The default pool's maximum-user value was 512, which is excessive for a `/24` subnet. It was not adjusted during this lesson. In a carefully managed real network, define a pool range that fits the subnet and excludes static addresses.

## Security implications
A rogue DHCP server can provide clients with malicious gateway or DNS settings. Use trusted switching controls such as DHCP snooping where supported, and restrict who can connect DHCP servers to the network.

## Verification
The clients received distinct addresses from the intended custom pool and could reach Server0.

## Cleanup and continuation
The DHCP configuration was retained for DNS, email, and later service tests. No cleanup was performed.
