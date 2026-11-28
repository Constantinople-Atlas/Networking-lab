# Phase 2 --- Lesson 11: Introduction to IPv6

## Purpose

Understand why IPv6 was developed and recognize its address format and
important address types.

## IPv4 and IPv6

  Feature          IPv4              IPv6
  ---------------- ----------------- -----------------------------
  Address length   32 bits           128 bits
  Notation         Dotted decimal    Colon-separated hexadecimal
  Example          `192.168.10.10`   `2001:DB8::10`
  Broadcast        Supported         Not used

IPv6 provides a very large address space: `2^128` possible addresses.

## IPv6 structure

An IPv6 address is written as eight groups called hextets. Each hextet
contains four hexadecimal digits and represents 16 bits. Eight hextets
total 128 bits.

Hexadecimal uses digits `0–9` and letters `A–F`.

## Compression rules

1.  Leading zeros within a hextet may be omitted. For example, `00A1`
    becomes `A1`.
2.  One consecutive sequence of zero hextets may be replaced by `::`.
3.  `::` may appear only once in an address, because using it multiple
    times would make the omitted group count ambiguous.

Example:

`2001:0DB8:0000:0000:0000:0000:0000:0010`

Compressed:

`2001:DB8::10`

## Address types and ranges

-   **Unicast:** identifies one interface.
-   **Multicast:** identifies a group of interfaces; IPv6 multicast
    begins with `FF`.
-   **Anycast:** the same address is assigned to multiple interfaces,
    and routing delivers traffic to an appropriate/nearest instance.
-   `2000::/3`: global unicast address space.
-   `FE80::/10`: link-local addresses; not routed beyond the local link.
-   `FC00::/7`: unique local address space.
-   `FF00::/8`: multicast.
-   `::1`: loopback.
-   `::`: unspecified address.

IPv6 does not use broadcast. Multicast is used for group communication.

## IPv6 host configuration

IPv6 hosts may obtain addressing information through: - **SLAAC:**
Stateless Address Autoconfiguration, using router advertisements. -
**DHCPv6:** DHCP services for IPv6 configuration.

IPv6 Neighbor Discovery supports local-link functions, including address
resolution and router discovery.

## Knowledge check result

The lesson knowledge check was completed with **5/5 correct answers**.

## Recap

IPv6 uses 128-bit hexadecimal addresses, supports compression, defines
several address types, and replaces IPv4 broadcast with multicast-based
group communication.
