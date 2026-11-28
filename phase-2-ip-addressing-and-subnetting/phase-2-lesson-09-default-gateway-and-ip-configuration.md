# Phase 2 --- Lesson 9: Default Gateway and Basic IP Configuration

## Purpose

Understand the essential settings a host needs for IPv4 communication
and how to inspect them.

## Core configuration fields

-   **IPv4 address:** identifies the host interface.
-   **Subnet mask/prefix:** defines the local subnet.
-   **Default gateway:** router address used to reach destinations
    outside the local subnet.
-   **DNS server:** resolves names to IP addresses.
-   **DHCP:** automatically supplies network configuration when enabled.

## Default gateway behavior

A host compares a destination address with its own subnet. If the
destination is local, the host sends directly on the local network. If
the destination is remote, it sends the frame to the default gateway's
MAC address while retaining the remote IP as the packet destination.

## DHCP

DHCP can automatically assign an address, mask, gateway, and DNS
information. The familiar DHCPv4 process is often summarized as DORA: -
Discover - Offer - Request - Acknowledge

## Practical Windows inspection

The read-only command `ipconfig /all` displays interface configuration,
including IPv4 address, mask, gateway, DHCP status, DHCP server, and DNS
servers.

The user's Windows output examined during the lesson included a Wi-Fi
address `192.168.0.126/24`, gateway and DHCP/DNS server `192.168.0.1`,
and a Tailscale interface with a separate virtual address. These were
observed interface details, not a configuration change.

## Recap

A correct IP address and subnet mask support local communication. The
default gateway enables communication with remote networks, and DNS
supports name resolution.
