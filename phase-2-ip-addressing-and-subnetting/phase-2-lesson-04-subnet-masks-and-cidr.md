# Phase 2 --- Lesson 4: Subnet Masks and CIDR

## Purpose

Learn how subnet masks and CIDR notation describe the size of an IPv4
network.

## Learning objectives

-   Read a dotted-decimal subnet mask.
-   Convert between a prefix and its network-bit count.
-   Recognize that a longer prefix leaves fewer host bits.

## Core concepts

A subnet mask contains network bits set to `1`, followed by host bits
set to `0`. CIDR notation expresses the number of network bits using a
slash.

Examples: - `/24` corresponds to `255.255.255.0` - `/26` corresponds to
`255.255.255.192` - `/27` corresponds to `255.255.255.224`

The number of host bits is `32 − prefix length`. For ordinary IPv4
subnets, the number of usable host addresses is `2^host_bits − 2`,
accounting for the network and broadcast addresses.

## Block size

For a subnet mask's relevant octet, the block size can be calculated as:

`256 − mask value`

For a `/26`, the last mask octet is 192, so the block size is 64. Subnet
boundaries in that octet occur at 0, 64, 128, and 192.

## Recap

CIDR provides a compact way to express a network boundary. Prefix length
determines how many network bits are present and how many host addresses
fit in the subnet.
