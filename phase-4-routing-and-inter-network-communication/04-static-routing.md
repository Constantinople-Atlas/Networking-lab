# Lesson 4 — Static Routing

## Learning objectives
Explain static routing, configure a basic IPv4 static route, interpret the route entry, and understand why a return route is also needed.

## 1. What is a static route?
A static route is manually entered by an administrator. It tells a router how to reach a destination network. Static routes are predictable and useful in small or stable topologies, but administrators must update them when the topology changes.

## 2. Example topology and addressing
- R1 LAN interface G0/0: `192.168.10.1/24`
- R1 transit G0/1: `10.0.0.1/30`
- R2 transit G0/0 (or G0/1 depending on cabling): `10.0.0.2/30`
- R2 LAN interface: `192.168.20.1/24`

The transit network is `10.0.0.0/30`. The usable host addresses are `10.0.0.1` and `10.0.0.2`.

## 3. Configure the route on R1
```cisco
enable
configure terminal
ip route 192.168.20.0 255.255.255.0 10.0.0.2
end
show ip route
```
The command components are:
- `192.168.20.0` — destination network.
- `255.255.255.0` — destination subnet mask.
- `10.0.0.2` — next-hop address, R2's transit IP.

A typical route-table entry resembles:
```text
S 192.168.20.0/24 [1/0] via 10.0.0.2
```
`S` identifies a static route. The values in brackets are administrative distance and metric for this route format.

## 4. Configure the return route on R2
```cisco
enable
configure terminal
ip route 192.168.10.0 255.255.255.0 10.0.0.1
end
show ip route
```
R2 needs this route to send replies back to R1's LAN. Configuring a route in one direction does not automatically create the reverse route.

## 5. Verify
```cisco
show ip route
ping 10.0.0.2
```
Run the transit ping from R1 to verify that the next-hop router is reachable. Then test host-to-host connectivity after both routes and host gateways are configured.

An initial ping can lose its first packet while devices resolve a next-hop MAC address using ARP. Repeat the test and inspect the full results before diagnosing a fault.

## 6. Advantages and disadvantages
Advantages:
- Simple to understand in small networks.
- Gives the administrator explicit control.
- Does not require routing-protocol update traffic.

Disadvantages:
- Requires manual configuration and maintenance.
- Does not automatically discover topology changes.
- Large networks can become difficult to maintain.

## Knowledge check
1. Who configures a static route?
2. What does the next-hop address identify?
3. What does route code `S` mean?
4. Why did R2 need a return route?
5. Give one advantage and one disadvantage of static routing.

## Recap
A static route explicitly points toward a destination network. Configure routes in both directions where required, and verify the next hop and routing table.
