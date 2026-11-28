# Phase 2 --- Lesson 3: IPv4 Structure

## Purpose

Understand the structure of an IPv4 address and how its network and host
portions are identified.

## Learning objectives

-   Identify IPv4's 32-bit length.
-   Recognize its four decimal octets.
-   Explain how a prefix separates network bits from host bits.

## Core concepts

IPv4 addresses are 32 bits long and are commonly displayed in
dotted-decimal notation, such as `192.168.10.10`.

The address is divided into four octets, each ranging from 0 to 255. The
subnet mask or CIDR prefix identifies which bits represent the network
and which bits identify a host within that network.

For example, `192.168.10.10/24` means the first 24 bits are the network
portion. The corresponding network is `192.168.10.0/24`.

## Network, host, and broadcast

In a conventional IPv4 subnet: - The network address identifies the
subnet. - Usable host addresses are assigned to interfaces. - The
broadcast address represents the subnet's directed broadcast.

Special cases such as `/31` point-to-point links and `/32` host routes
have different usage conventions and were covered separately.

## Recap

An IPv4 address is not interpreted alone. Its prefix determines the
network boundary and the range of addresses belonging to that subnet.
