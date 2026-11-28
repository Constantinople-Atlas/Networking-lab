# Lesson 1 — Ethernet Fundamentals

## Phase
Phase 3 — Ethernet, Switching, and VLANs

## Learning objectives
By the end of this lesson, you should be able to:
- Explain Ethernet's role at the Physical and Data Link layers.
- Describe the purpose of an Ethernet frame.
- Identify the major Ethernet frame fields.
- Explain what a MAC address is.
- Describe how a switch uses source and destination MAC addresses.
- Explain the purpose of the Frame Check Sequence (FCS).

## 1. What is Ethernet?
Ethernet is a family of wired networking technologies commonly used in local area networks (LANs). It defines how devices communicate over Ethernet links, including frame formatting and media-access rules.

Ethernet is associated primarily with:
- **OSI Layer 1 — Physical:** electrical or optical signals, cabling, connectors, and link speed.
- **OSI Layer 2 — Data Link:** Ethernet frames, MAC addressing, and switching.

Ethernet does not replace IP. Ethernet provides local-link delivery, while IP provides logical addressing and routing between networks.

## 2. What is an Ethernet frame?
A frame is the Layer 2 unit of data carried by Ethernet. It includes addressing and control information that helps devices deliver and check the data.

A common Ethernet II frame contains:
1. **Destination MAC address** — identifies the intended Layer 2 recipient.
2. **Source MAC address** — identifies the sender's Layer 2 interface.
3. **EtherType** — identifies the payload protocol, such as IPv4 (`0x0800`) or IPv6 (`0x86DD`).
4. **Payload** — carries the upper-layer packet or data.
5. **Frame Check Sequence (FCS)** — allows the receiver to detect frame corruption using a CRC calculation.

A VLAN tag may be inserted into a tagged Ethernet frame; this is covered in the trunking lesson.

## 3. MAC addresses
A standard Ethernet MAC address is 48 bits (6 bytes), usually written as six hexadecimal pairs.

Example:
```text
00:1A:2B:3C:4D:5E
```
The address identifies a Layer 2 interface on an Ethernet network. MAC addresses are used for local-link delivery. Routers do not use a destination MAC address to make their Layer 3 routing decision; they examine the IP destination.

## 4. How a switch handles a frame
A Layer 2 switch:
- Examines the **source MAC address** and learns which port it arrived on.
- Examines the **destination MAC address** to decide where to forward the frame.
- For a known destination, forwards the frame toward the associated port (subject to VLAN and forwarding rules).
- For an unknown unicast destination, floods the frame out eligible ports in the same VLAN, except the incoming port.
- For a broadcast destination, floods within the same VLAN, except the incoming port.

This is the key distinction: **source MAC for learning; destination MAC for forwarding.**

## 5. FCS and error detection
The FCS contains a cyclic redundancy check (CRC) value. The receiving Ethernet interface calculates a CRC from the received frame and compares it with the received FCS. A mismatch indicates that the frame was corrupted in transit, so the frame is normally discarded.

FCS detects errors; it does not repair the corrupted frame.

## 6. Why this matters
Ethernet is foundational to switched LANs. Understanding frames and MAC addresses makes it easier to understand switching, VLANs, trunking, and troubleshooting.

## Knowledge check — questions and answers
1. **Which OSI layers are most directly associated with Ethernet?**  
   **Answer:** Layer 1 (Physical) and Layer 2 (Data Link).
2. **What is the usual length of an Ethernet MAC address?**  
   **Answer:** 48 bits, or 6 bytes.
3. **Which MAC address does a switch use to learn the source device's location?**  
   **Answer:** The source MAC address.
4. **Which MAC address does a switch examine to decide where to forward a frame?**  
   **Answer:** The destination MAC address.
5. **What is the purpose of the FCS?**  
   **Answer:** To detect frame corruption using a CRC calculation.

## Summary
Ethernet defines wired LAN framing and physical-link behavior. Switches learn from source MAC addresses and forward based on destination MAC addresses. The FCS helps detect corrupted frames.
