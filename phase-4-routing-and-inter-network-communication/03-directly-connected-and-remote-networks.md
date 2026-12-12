# Lesson 3 — Directly Connected and Remote Networks

## Learning objectives
Distinguish directly connected networks from remote networks and explain what is required for routers to communicate across a topology.

## 1. Directly connected networks
A network is directly connected when it is attached to one of a router's Layer 3 interfaces. For example, if R1 G0/0 is `192.168.10.1/24`, the network `192.168.10.0/24` is directly connected to R1 through G0/0, provided the interface is operational.

## 2. Remote networks
A remote network is not attached directly to the router. The router needs routing information telling it where to send packets for that network. The information can be configured manually with a static route or learned using a dynamic routing protocol.

## 3. Example with two routers
Consider:
- R1 LAN: `192.168.10.0/24`
- Transit link: `10.0.0.0/30`
- R2 LAN: `192.168.20.0/24`

From R1's perspective, its LAN and the transit network are directly connected. R2's LAN is remote. From R2's perspective, its LAN and the transit network are directly connected, while R1's LAN is remote.

## 4. Must routers be directly connected to each other?
Two routers do not have to share one direct cable if a working network path exists through one or more intermediate routers. For example, R1 may reach R2 through R3. However, if there is no physical or logical path between them, they cannot exchange packets.

Every router along the path must have suitable forwarding information. The destination network must also have a return path for replies.

## 5. Conditions for successful communication
Check all of the following:
1. Physical links and interfaces are operational.
2. IP addresses and subnet masks are correct.
3. End devices have correct default gateways.
4. Routers know how to reach the destination network.
5. Routers know how to reach the source network for return traffic.
6. Host firewalls or other policies are not blocking the test traffic.

## 6. Useful commands
```cisco
show ip interface brief
show ip route
ping <destination-ip>
```
A connected route should appear when the interface is correctly addressed and operational.

## Knowledge check
1. What makes a network directly connected?
2. What is a remote network?
3. How can a router learn a remote network?
4. Can two routers communicate without a direct cable between them?
5. Why must the destination have a return path?

## Recap
Directly connected routes describe networks attached to a router. Remote routes require additional routing information. End-to-end communication needs a usable path in both directions.
