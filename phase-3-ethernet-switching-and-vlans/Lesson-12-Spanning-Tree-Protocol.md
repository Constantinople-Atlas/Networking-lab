# Lesson 12 — Spanning Tree Protocol (STP): Why Loops Are Dangerous

## Learning objectives
- Explain how redundant switch links can create Layer 2 loops.
- Describe broadcast storms and MAC address flapping.
- Explain the purpose of Spanning Tree Protocol.
- Understand how STP maintains a loop-free logical topology.

## 1. Redundant links
Network administrators may connect switches using multiple physical paths so that an alternative path exists if a link fails. Redundancy improves availability, but interconnected Layer 2 switches can form loops.

For example, three switches connected in a triangle have more than one Layer 2 path between switches. Without loop prevention, frames may circulate repeatedly.

## 2. Why Layer 2 loops are dangerous
Ethernet frames do not have an IP-style Time To Live (TTL) field that is decremented at each switch. A Layer 2 loop can therefore allow frames to circulate repeatedly.

Possible consequences include:
- **Broadcast storm:** broadcasts are repeatedly replicated and can overwhelm links and switch resources.
- **MAC address instability:** a switch may see the same source MAC arriving on different ports and repeatedly update its table.
- **MAC flapping:** repeated movement of a MAC address between ports can be logged and may indicate a loop or topology issue.
- **Loss of connectivity:** congestion and unstable forwarding can make the network unusable.

## 3. What is STP?
Spanning Tree Protocol is a Layer 2 loop-prevention protocol. It calculates a loop-free logical topology from the physical switched topology.

STP does not necessarily remove redundant cables. It can place selected ports into a non-forwarding state so that not every physical path forwards data at the same time. If the topology changes, STP can recalculate and may allow a previously non-forwarding path to carry traffic.

## 4. High-level STP process
At a high level, STP:
1. Elects a root bridge.
2. Determines the best paths toward the root bridge.
3. Selects port roles and states to create a loop-free topology.
4. Keeps redundant paths from forwarding in a way that would create a loop.
5. Responds to topology changes.

The detailed election process uses Bridge IDs and path costs. Those topics can be studied in a deeper STP lesson.

## 5. Important distinction
A port in a non-forwarding STP state may still have a physically connected cable. STP controls forwarding behavior; it does not have to physically disconnect the link.

STP terminology and port states differ between classic STP and faster variants such as Rapid STP (RSTP). Do not assume all versions use identical state names or convergence behavior.

## 6. Verification
On many Cisco switches, useful commands include:
```text
Switch# show spanning-tree
Switch# show spanning-tree vlan 10
```
Exact syntax and output vary by platform and STP mode. These commands help inspect the spanning-tree topology, root information, and port roles/states.

## Knowledge check — questions and answers
1. **Why are Layer 2 loops dangerous?**  
   **Answer:** Frames can circulate repeatedly and cause broadcast storms and unstable forwarding.
2. **What is the primary purpose of STP?**  
   **Answer:** To prevent Layer 2 switching loops.
3. **What can happen when the same source MAC repeatedly appears on different ports due to a loop?**  
   **Answer:** MAC address table instability, often called MAC flapping.
4. **What can STP do with a redundant port to prevent a loop?**  
   **Answer:** Place it into a non-forwarding state.
5. **Why do networks use redundant links?**  
   **Answer:** To provide alternative paths and improve availability if a link fails.

## Summary
Redundant Layer 2 links can create loops. STP maintains a loop-free logical topology by controlling which ports forward traffic, allowing physical redundancy without uncontrolled Layer 2 loops.
