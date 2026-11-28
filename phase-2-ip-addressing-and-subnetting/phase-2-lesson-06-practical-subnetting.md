# Phase 2 --- Lesson 6: Practical Subnetting

## Purpose

Apply subnetting calculations to determine the correct network for a
given IP address and prefix.

## Learning objectives

-   Find the block size.
-   Locate the subnet range containing an IP address.
-   Calculate the network and broadcast addresses.

## Worked example

Given: - IP address: `192.168.10.70` - Prefix: `/26` - Mask:
`255.255.255.192`

The block size is `256 − 192 = 64`. The last-octet subnet boundaries are
0, 64, 128, and 192.

The address 70 falls in the 64--127 block: - Network: `192.168.10.64` -
Usable range: `192.168.10.65–192.168.10.126` - Broadcast:
`192.168.10.127`

This calculation was also used in the Phase 2 final assessment, where
the network-address question was answered correctly.

## Practical method

1.  Identify the prefix and mask.
2.  Find the relevant octet.
3.  Calculate the block size.
4.  Find the boundary at or below the address.
5.  Determine the next boundary.
6.  Derive network, broadcast, and usable range.

## Recap

Subnetting becomes repeatable when the prefix, block size, and address
boundaries are handled in a consistent order.
