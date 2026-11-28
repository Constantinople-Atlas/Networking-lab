# Phase 2 --- Lesson 10: Packet Tracer Two-LAN Routing Lab

## Objective

Build and verify a small routed network with two separate IPv4 LANs.

## Topology and devices

-   Router: Cisco 2911, named `R1`
-   Switches: Cisco 2960, named `SW1` and `SW2`
-   Hosts: `PC1`, `PC2`, `PC3`, `PC4`

Connections used Copper Straight-Through cables: - PC1 Fa0 → SW1 Fa0/1 -
PC2 Fa0 → SW1 Fa0/2 - SW1 Gi0/1 → R1 Gi0/0 - PC3 Fa0 → SW2 Fa0/1 - PC4
Fa0 → SW2 Fa0/2 - SW2 Gi0/1 → R1 Gi0/1

## Addressing plan

  Device/interface   Address              Gateway
  ------------------ -------------------- ----------------
  PC1                `192.168.10.10/24`   `192.168.10.1`
  PC2                `192.168.10.11/24`   `192.168.10.1`
  R1 Gi0/0           `192.168.10.1/24`    ---
  PC3                `192.168.20.10/24`   `192.168.20.1`
  PC4                `192.168.20.11/24`   `192.168.20.1`
  R1 Gi0/1           `192.168.20.1/24`    ---

The router interfaces were configured with their respective IP addresses
and enabled using `no shutdown`. The observed `show ip interface brief`
output reported both Gi0/0 (`192.168.10.1`) and Gi0/1 (`192.168.20.1`)
as **up/up**.

## Verification record

The following tests were performed in Packet Tracer:

  -----------------------------------------------------------------------
  Test                                Result
  ----------------------------------- -----------------------------------
  PC1 → PC2 (`192.168.10.11`)         4/4 received, 0% loss

  PC3 → PC4 (`192.168.20.11`)         4/4 received, 0% loss

  PC1 → R1 gateway (`192.168.10.1`)   4/4 received, 0% loss

  PC1 → PC3 (`192.168.20.10`), first  3/4 received; first request timed
  attempt                             out

  PC1 → PC3, repeat                   4/4 received, 0% loss

  PC3 → PC1 (`192.168.10.10`)         4/4 received, 0% loss
  -----------------------------------------------------------------------

The first inter-LAN ping showed one timeout, then the repeated test
succeeded. Initial ARP resolution can cause a first-packet delay in a
simulated or real network. The successful repeated and reverse-direction
tests confirmed bidirectional routed connectivity.

The reply TTL of 127 was observed for cross-router pings, consistent
with a packet being forwarded by one router from an initial TTL of 128.

## What the lab demonstrated

-   Switches forward frames within their LAN.
-   The router connects two different IP networks.
-   Hosts use their default gateway to reach remote subnets.
-   Router interfaces must be correctly addressed and operational.
-   Ping provides practical evidence of reachability.

## Saved project

The Packet Tracer file was saved as:

`Phase-2-Two-LAN-Routing.pkt`

## Lab conclusion

The two LANs communicated locally and across R1 in both directions. The
practical routing objective was achieved.
