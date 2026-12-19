# Lesson 3 — DNS: Domain Name Resolution

## Purpose
Configure DNS on Server0 and verify that clients can resolve a hostname to an IPv4 address.

## Learning objectives
- Explain DNS name resolution.
- Distinguish A and AAAA records.
- Configure an A record.
- Distribute the DNS server address through DHCP.

## Lab environment
Reused the Phase 5 LAN:
- Server0: `192.168.10.100/24`
- PC0: DHCP address `192.168.10.110`
- PC1: DHCP address `192.168.10.111`
- Switch0: Cisco 2960

## Concepts
DNS (Domain Name System) translates domain names and hostnames into records such as IP addresses.

- An **A** record maps a name to an IPv4 address.
- An **AAAA** record maps a name to an IPv6 address.
- DHCP can tell clients which DNS resolver to use; DHCP does not itself perform DNS name resolution.

DNS normally uses port 53 over UDP and TCP. UDP is common for ordinary queries; TCP is also used in cases such as larger responses and zone transfers.

## Practical configuration

On Server0:
1. Opened Services > DNS.
2. Enabled DNS.
3. Added this record:

| Field | Value |
|---|---|
| Name | `www.atlaslab.local` |
| Type | A Record |
| Address | `192.168.10.100` |

4. Opened Services > DHCP and edited `LAN_POOL`.
5. Set its DNS Server field to `192.168.10.100` and saved.
6. Renewed PC0's DHCP lease by toggling Static and then DHCP, because the DNS field on the DHCP-configured PC was not directly editable.

## Observed verification

PC0 received DNS server `192.168.10.100`.

Command:
```text
ping www.atlaslab.local
```

Observed result:
- The name resolved to `192.168.10.100`.
- Four replies were received.
- TTL was 128.
- Packet loss was 0%.

The PC0 browser also successfully loaded:
`http://www.atlaslab.local`

## Troubleshooting notes
If a hostname fails but its IP address works:
- Check the client DNS server setting.
- Check that the DNS service is enabled.
- Check the record name, type, and address.
- Renew DHCP if the DNS server option was changed in the pool.

A successful ping to an IP address does not establish that DNS is working; test the hostname separately.

## Security implications
DNS responses can be spoofed or manipulated if clients use untrusted resolvers or the network is compromised. Use trusted DNS infrastructure and appropriate protections for the environment. A `.local` suffix is commonly associated with multicast DNS conventions; this lab used it as a Packet Tracer teaching name, not as a registered public domain.

## Verification
The hostname resolved to Server0's address and the browser loaded the web page by name.

## Cleanup and continuation
The DNS record and DHCP DNS option were retained for subsequent lessons.
