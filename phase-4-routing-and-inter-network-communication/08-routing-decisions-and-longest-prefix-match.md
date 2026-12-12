# Lesson 8 — Routing Decisions and Longest Prefix Match

## Learning objectives
Explain how a router chooses among matching routes and distinguish Longest Prefix Match from Administrative Distance.

## 1. Longest Prefix Match
When multiple routes match a destination IP address, the router generally selects the route with the longest prefix length—the most specific matching network.

Example routing entries:
- `192.168.0.0/16`
- `192.168.10.0/24`
- `192.168.10.128/25`

Destination: `192.168.10.150`

All three prefixes match the destination, but `/25` is the most specific, so it wins.

## 2. Understanding prefix length
A `/24` means that 24 bits identify the network and 8 bits remain for host addressing. Its dotted-decimal subnet mask is `255.255.255.0`.

A `/25` has 25 network bits and is more specific than a /24. A default route `/0` is the least specific IPv4 route.

## 3. Longest Prefix Match versus Administrative Distance
These concepts solve different selection problems:
- **Longest Prefix Match** chooses the most specific matching destination prefix.
- **Administrative Distance (AD)** helps choose between routes to the same destination prefix learned from different routing sources on Cisco devices. Lower AD is preferred.

Do not confuse AD with a routing protocol's metric. The metric compares paths within the protocol's rules; AD compares the trust preference of route sources.

## 4. Specific route versus default route
If a routing table has `192.168.20.0/24` and `0.0.0.0/0`, a packet for `192.168.20.10` uses the /24 route. The default route is used only if no more-specific route matches.

## 5. Key points
1. The longest matching prefix is the most specific.
2. A /25 is more specific than a /24.
3. A /24 is more specific than a /16.
4. A default /0 is a fallback.
5. AD is not the same as Longest Prefix Match.

## Knowledge check
1. What does LPM select?
2. Which is more specific: /16 or /24?
3. Which route wins for `192.168.10.150`: `192.168.0.0/16`, `192.168.10.0/24`, or `192.168.10.128/25`?
4. What does a /24 prefix mean?
5. What does Administrative Distance help compare?

## Recap
Routers select the most specific matching route using Longest Prefix Match. Administrative Distance is a separate preference used when routes to the same destination come from different sources.
