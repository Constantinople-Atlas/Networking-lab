# Phase 2 --- Lesson 8: Special IPv4 Addresses

## Purpose

Recognize important IPv4 ranges and understand their common roles.

## Key ranges

  Range/address       Purpose
  ------------------- --------------------
  `10.0.0.0/8`        Private IPv4
  `172.16.0.0/12`     Private IPv4
  `192.168.0.0/16`    Private IPv4
  `127.0.0.0/8`       Loopback
  `169.254.0.0/16`    Link-local / APIPA
  `255.255.255.255`   Limited broadcast

## Important distinctions

Private addresses are intended for use within private networks and are
not directly routed across the public internet.

Loopback addresses let a host test its own IP stack. The commonly used
IPv4 loopback address is `127.0.0.1`.

APIPA/link-local addressing may be used when a host cannot obtain an
IPv4 address through DHCP. It supports limited local-link communication
and does not provide normal routed internet access.

A directed broadcast targets all hosts in a particular subnet. The
limited broadcast `255.255.255.255` is confined to the local network
segment.

## Special prefix conventions

-   `/31` is used on point-to-point links under RFC 3021; both addresses
    can be used as endpoints.
-   `/32` represents a single IPv4 address, often used as a host route.

## Recap

Recognizing special ranges helps troubleshoot host configuration and
distinguish private, local, loopback, and broadcast behavior.
