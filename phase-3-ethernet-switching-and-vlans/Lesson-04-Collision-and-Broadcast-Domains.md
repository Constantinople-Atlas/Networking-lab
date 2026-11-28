# Lesson 4 — Collision Domains and Broadcast Domains

## Learning objectives
- Define collision domains and broadcast domains.
- Explain how hubs, switches, routers, and VLANs affect these domains.
- Distinguish the purpose of collision-domain separation from broadcast-domain separation.

## 1. Collision domain
A collision domain is a network segment in which devices share access to a medium and simultaneous transmissions can collide. This concept is especially relevant to older shared, half-duplex Ethernet.

A hub repeats incoming signals to its other ports. Devices attached to a hub share one collision domain.

A typical switched Ethernet port creates a separate collision domain. With full-duplex switched Ethernet, collisions are not expected because transmission and reception use a dedicated point-to-point link.

## 2. Broadcast domain
A broadcast domain is the set of Layer 2 interfaces that receive a particular Layer 2 broadcast.

A Layer 2 switch forwards broadcasts within a VLAN. Therefore:
- Ports in the same VLAN belong to the same broadcast domain.
- Different VLANs are separate broadcast domains.
- A router separates broadcast domains.

## 3. Example
Consider an eight-port Layer 2 switch with all eight active ports assigned to VLAN 1:
- Broadcast domains: 1.
- Collision domains: typically 8, assuming eight separate active switched links.

If four ports are assigned to VLAN 10 and four to VLAN 20:
- Broadcast domains: 2.
- Collision domains: still typically 8.

Adding VLANs changes broadcast-domain membership; it does not combine the physical switch ports into one collision domain.

## 4. Device comparison
| Device or feature | Collision-domain effect | Broadcast-domain effect |
|---|---|---|
| Hub | All hub ports share one collision domain | Does not divide the broadcast domain |
| Layer 2 switch | Each active port is its own collision domain | One per VLAN |
| Router | Each interface is a separate link/domain | Separates broadcast domains |
| VLAN | No direct change to physical collision domains | Creates separate Layer 2 broadcast domains |

## 5. Why the distinction matters
Collision domains concern access to a shared physical medium. Broadcast domains concern the reach of Layer 2 broadcasts. Modern switched full-duplex Ethernet largely removes practical collision concerns, but broadcast-domain design remains important.

## Knowledge check — questions and answers
1. **What is a collision domain?**  
   **Answer:** A segment where devices share a medium and transmissions can collide.
2. **What happens to collision domains on a typical switch?**  
   **Answer:** Each active switch port forms a separate collision domain.
3. **What determines the broadcast-domain boundary on a Layer 2 switch?**  
   **Answer:** The VLAN.
4. **How many broadcast domains exist when all active ports on a Layer 2 switch belong to VLAN 1?**  
   **Answer:** One.
5. **What device normally separates broadcast domains?**  
   **Answer:** A router (or a Layer 3 routing function).

## Summary
Switches separate collision domains per port, while VLANs divide broadcast domains. Routers provide Layer 3 boundaries between broadcast domains.
