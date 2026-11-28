# Phase 2 --- Lesson 7: Variable Length Subnet Masking (VLSM)

## Purpose

Allocate subnet sizes according to different host requirements while
conserving address space.

## Learning objectives

-   Explain VLSM.
-   Select a prefix that satisfies a host requirement.
-   Allocate larger subnets before smaller ones.
-   Identify unused address space after allocation.

## Core concepts

VLSM allows subnets within the same address block to use different
prefix lengths. This avoids assigning every department an unnecessarily
large subnet.

The standard planning approach is: 1. List host requirements. 2. Sort
requirements from largest to smallest. 3. Select the smallest prefix
that accommodates each requirement. 4. Allocate each subnet on a valid
boundary. 5. Record network, usable range, and broadcast.

## Completed assessment allocation

Base network: `192.168.50.0/24`

  Department         Hosts needed Subnet                Usable range   Broadcast
  ---------------- -------------- --------------------- -------------- -----------
  Administration              100 `192.168.50.0/25`     `.1–.126`      `.127`
  Finance                      50 `192.168.50.128/26`   `.129–.190`    `.191`
  HR                           25 `192.168.50.192/27`   `.193–.222`    `.223`
  IT                           10 `192.168.50.224/28`   `.225–.238`    `.239`
  Management                    5 `192.168.50.240/29`   `.241–.246`    `.247`

The allocation consumes addresses through `.247`. The remaining range
`.248–.255` contains eight addresses and can be represented as
`192.168.50.248/29`.

## Recap

VLSM combines careful host-capacity calculation with boundary-aware
allocation. The largest requirement is allocated first, and every subnet
is documented to prevent overlap.
