# Phase 2 --- Lesson 5: Subnetting Fundamentals

## Purpose

Understand why networks are divided into smaller subnets and how to
identify subnet ranges.

## Learning objectives

-   Explain subnetting's purpose.
-   Calculate subnet size from host bits.
-   Identify network, usable host, and broadcast addresses.

## Core concepts

Subnetting divides a larger address block into smaller logical networks.
It supports organized addressing, limits broadcast domains at the
network layer, and allows routing between subnets.

For a conventional IPv4 subnet: - Total addresses = `2^host_bits` -
Usable host addresses = `2^host_bits − 2`

The network address is the first address in the subnet. The broadcast
address is the last address. The usable host range lies between them.

## Example: /27

A `/27` leaves five host bits: - Total: `2^5 = 32` addresses - Usable:
`32 − 2 = 30` hosts - Block size in the final octet: 32

## Recap

Subnetting is based on the network/host boundary. Once the prefix is
known, host capacity and subnet boundaries can be calculated
systematically.
