# Phase 2 --- Lesson 2: Binary Numbering

## Purpose

Learn the binary number system used to represent IPv4 addresses and
subnet masks.

## Learning objectives

-   Recognize binary as a base-2 number system.
-   Understand the eight-bit IPv4 octet.
-   Relate binary bits to decimal values.

## Core concepts

Binary uses only two digits: `0` and `1`. Each position represents a
power of two. An IPv4 address contains 32 bits divided into four 8-bit
octets.

The place values in an octet, from left to right, are:

`128, 64, 32, 16, 8, 4, 2, 1`

For example, the binary octet `11000000` equals 128 + 64 = 192. This is
why the subnet mask octet `11000000` is written as decimal `192`.

## Why this matters for subnetting

Subnet masks use contiguous network bits followed by host bits.
Understanding binary makes it possible to determine network boundaries,
prefix lengths, and address block sizes.

## Recap

IPv4 is a 32-bit address. Each octet is eight bits, and binary place
values explain how the decimal address and subnet mask are formed.
