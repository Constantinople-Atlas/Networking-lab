# Lesson 3 — Unicast, Broadcast, and Multicast

## Learning objectives
- Distinguish unicast, broadcast, and multicast.
- Explain the scope of an Ethernet broadcast.
- Recognize common IPv4 and IPv6 multicast Ethernet address prefixes.
- Understand why routers normally separate Layer 2 broadcast domains.

## 1. Unicast
Unicast is one-to-one communication: one sender sends traffic to one intended receiver. Most ordinary client-server traffic is unicast.

At Ethernet Layer 2, a unicast frame has an individual destination MAC address. A switch forwards it to the learned destination port when known; otherwise, it may perform unknown-unicast flooding within the VLAN.

## 2. Broadcast
Broadcast is one-to-all communication within a broadcast domain. The Ethernet broadcast destination MAC is:
```text
FF:FF:FF:FF:FF:FF
```
A Layer 2 switch forwards a broadcast to eligible ports in the same VLAN, except the port on which it arrived. A VLAN therefore defines a separate Layer 2 broadcast domain.

Routers normally do not forward ordinary Layer 2 Ethernet broadcasts from one interface/network to another. Some specific IP broadcast-related services have special handling, but that does not mean Ethernet broadcasts cross routers by default.

## 3. Multicast
Multicast is one-to-many communication directed to a group of receivers that have an interest in the traffic. It is useful for applications such as streaming, conferencing, and routing protocols.

Common Ethernet multicast prefixes:
- IPv4 multicast mapping: `01:00:5E`
- IPv6 multicast mapping: `33:33`

Multicast forwarding behavior can depend on switch features and configuration, such as IGMP snooping for IPv4 multicast.

## 4. Comparison
| Type | Communication pattern | Typical scope |
|---|---|---|
| Unicast | One-to-one | Specific destination |
| Broadcast | One-to-all | One broadcast domain |
| Multicast | One-to-group | Members of a multicast group |

## 5. Practical implications
Broadcasts are useful for discovery and address resolution, but excessive broadcast traffic can consume network resources. Dividing a LAN into VLANs can limit the scope of Layer 2 broadcasts. Multicast is not the same as broadcast: it is intended for a group rather than every device in the broadcast domain.

## Knowledge check — questions and answers
1. **What does unicast mean?**  
   **Answer:** One-to-one communication.
2. **What is the Ethernet broadcast destination MAC?**  
   **Answer:** `FF:FF:FF:FF:FF:FF`.
3. **What does multicast mean?**  
   **Answer:** One-to-group communication.
4. **What is the common Ethernet multicast prefix for IPv4 multicast mapping?**  
   **Answer:** `01:00:5E`.
5. **Do routers normally forward ordinary Layer 2 broadcasts between interfaces?**  
   **Answer:** No. Routers normally separate Layer 2 broadcast domains.

## Summary
Unicast targets one receiver, broadcast reaches the local broadcast domain, and multicast targets a group. VLANs constrain Layer 2 broadcast scope, while routers separate broadcast domains.
