# Phase 2 --- Lesson 1: Introduction to IP Addressing

## Purpose

Understand why devices use IP addresses and how IP addressing supports
communication across networks.

## Learning objectives

-   Explain the purpose of an IP address.
-   Distinguish an IP address from a MAC address.
-   Recognize that IP addresses identify network-layer endpoints and
    help routers deliver packets.

## Core concepts

An Internet Protocol (IP) address is a logical address assigned to a
network interface. It is used by the network layer to identify the
source and destination of packets.

A MAC address is a link-layer address used for delivery on a local
network segment. IP addressing and MAC addressing work together: the IP
address identifies the routed destination, while the local Ethernet
frame uses a MAC address for the next hop.

An IP address is interpreted together with its prefix or subnet mask.
This tells a device which addresses belong to its local network and
which destinations require a router.

## Example

A host configured as `192.168.10.10/24` belongs to the network
`192.168.10.0/24`. A destination in that same subnet can normally be
reached directly on the LAN. A destination in another subnet is sent
toward the configured default gateway.

## Recap

IP addresses provide logical addressing. Subnet information determines
local versus remote destinations, and routers forward packets between IP
networks.
