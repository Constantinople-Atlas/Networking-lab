# Lesson 2 — MAC Addresses and the MAC Address Table

## Learning objectives
- Explain the purpose and format of a MAC address.
- Describe how a switch builds its MAC address table.
- Distinguish known unicast from unknown unicast forwarding.
- Explain broadcast forwarding and MAC aging.
- Identify useful Cisco IOS verification commands.

## 1. MAC address structure
An Ethernet MAC address is 48 bits (6 bytes), commonly displayed in hexadecimal.

Example:
```text
00:1A:2B:3C:4D:5E
```
The first 24 bits are commonly the Organizationally Unique Identifier (OUI), associated with an address block assigned to a manufacturer or organization. The remaining bits identify an interface within that block. Locally administered addresses and modern virtualization can make vendor identification less straightforward.

## 2. The MAC address table
A Layer 2 switch maintains a forwarding database, often called the MAC address table or CAM table. It maps learned MAC addresses to switch ports and VLANs.

A simplified entry might conceptually represent:
- VLAN: 10
- MAC address: `001A.2B3C.4D5E`
- Port: `Fa0/1`
- Type: dynamic

The VLAN matters because the same MAC address can be learned in different VLAN contexts.

## 3. How a switch learns
When a frame arrives, the switch reads its **source MAC address** and records the source MAC, VLAN, and incoming port. The switch does not learn the destination's location from the destination MAC field.

If the same source MAC later arrives on a different port in the same VLAN, the switch may update the entry. Frequent movement between ports can be a symptom of a loop or another network issue; this is often called MAC flapping.

## 4. Forwarding decisions
- **Known unicast:** the destination MAC is in the table; forward toward the mapped port, subject to VLAN and port state.
- **Unknown unicast:** the destination MAC is not in the table; flood out eligible ports in that VLAN except the incoming port.
- **Broadcast:** the destination is `FF:FF:FF:FF:FF:FF`; flood within the VLAN except the incoming port.
- **Multicast:** forwarding behavior depends on multicast handling and configuration; without appropriate controls, multicast may be flooded within the VLAN.

A switch does not normally flood an unknown unicast or broadcast into every VLAN.

## 5. MAC aging
Dynamic MAC entries are not necessarily permanent. A switch removes an inactive dynamic entry after its aging timer expires. The default timer varies by platform and configuration; 300 seconds is common on many Cisco Catalyst platforms, but should not be assumed universally.

Aging allows the table to adapt when devices disconnect or move.

## 6. Cisco IOS commands
```text
Switch# show mac address-table
Switch# show mac address-table dynamic
```
These display MAC table entries. Exact output and supported command options depend on the switch model and IOS version.

Illustrative output:
```text
Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
  10    001a.2b3c.4d5e    DYNAMIC     Fa0/1
  20    00aa.bbcc.ddee    DYNAMIC     Fa0/4
```
This is an example only, not an observation from the user's Packet Tracer lab.

## Knowledge check — questions and answers
1. **Which field does a switch inspect to learn a MAC-to-port mapping?**  
   **Answer:** The source MAC address.
2. **What does the MAC address table map?**  
   **Answer:** MAC addresses to switch ports, in a VLAN context.
3. **What does a switch normally do with an unknown unicast?**  
   **Answer:** It floods the frame out eligible ports in the same VLAN except the incoming port.
4. **What is the Ethernet broadcast MAC address?**  
   **Answer:** `FF:FF:FF:FF:FF:FF`.
5. **Why are dynamic MAC entries aged out?**  
   **Answer:** To remove stale entries when devices become inactive or move.

## Summary
The MAC address table lets a switch forward known unicast traffic efficiently. Switches learn from source MAC addresses, forward using destination MAC addresses, and keep dynamic entries current through aging.
