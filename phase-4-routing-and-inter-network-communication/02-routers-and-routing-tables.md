# Lesson 2 — Routers and Routing Tables

## Learning objectives
Understand what a routing table contains, recognize common Cisco route codes, and inspect a router's IPv4 routes.

## 1. What is a routing table?
A routing table is a collection of route entries a router uses to decide how to forward packets. A route generally identifies:
- Destination network and prefix/mask.
- Next-hop address, if one is required.
- Outgoing interface.
- Route source.
- Metric or preference information.

The exact displayed fields vary by platform and route type.

## 2. Common route sources
Cisco IOS commonly displays these route codes:
- `C` — directly connected network.
- `L` — local address assigned to a router interface, normally represented as a /32 host route.
- `S` — static route.
- `R` — RIP-learned route.
- `O` — OSPF-learned route.
- `S*` — static candidate default route.

A route code tells you how the route was learned or installed; it is not a measure of physical cable quality.

## 3. Connected routes
Suppose a router has:
- G0/0: `192.168.10.1/24`
- G0/1: `192.168.20.1/24`

When the interfaces are configured and operational, the router can install connected routes for:
- `192.168.10.0/24`
- `192.168.20.0/24`

It also normally installs local /32 routes for its own interface IP addresses.

## 4. Inspect the table
On Cisco IOS:
```cisco
enable
show ip route
```
`enable` enters privileged EXEC mode. `show ip route` displays the IPv4 routing table.

Other useful commands:
```cisco
show ip interface brief
show running-config
```
The first summarizes interface addresses and states. The second displays the active configuration.

## 5. Routing table versus MAC address table
A switch's MAC address table associates MAC addresses with switch ports. A router's routing table associates IP destination networks with paths or next hops. These tables answer different questions at different layers.

## 6. Key points
- A router forwards using IP routes.
- A connected route depends on an operational interface.
- A local route represents the router's own interface address.
- Static and dynamic routes provide information about remote networks.

## Knowledge check
1. What does `C` mean in a Cisco routing table?
2. What does `L` normally represent?
3. Which command displays the IPv4 routing table?
4. What is the difference between a routing table and a MAC address table?
5. Name two ways a router can learn a remote route.

## Recap
The routing table is the router's map of reachable IP networks. Learn to read its route codes and use `show ip route` when checking forwarding decisions.
