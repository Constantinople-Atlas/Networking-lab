# Lesson 9 — VLAN Trunking and 802.1Q

## Learning objectives
- Explain why trunk links are used.
- Distinguish access ports from trunk ports.
- Describe IEEE 802.1Q VLAN tagging.
- Explain the native VLAN.
- Recognize the basic trunk configuration command.

## 1. Why trunking is needed
When multiple VLANs span multiple switches, a separate physical link for each VLAN is often unnecessary. A trunk allows traffic for multiple VLANs to travel over one physical connection while keeping the VLANs logically separate.

Common trunk connections include switch-to-switch and switch-to-router links, as well as connections to VLAN-aware devices.

## 2. Access port versus trunk port
| Access port | Trunk port |
|---|---|
| Typically carries one data VLAN | Carries traffic for multiple VLANs |
| Commonly connects end devices | Commonly connects network infrastructure |
| Frames to ordinary end devices are normally untagged | Uses VLAN identification, commonly 802.1Q tags |

## 3. IEEE 802.1Q
IEEE 802.1Q is the common standard for VLAN tagging on Ethernet trunks. The tag identifies the VLAN associated with the frame so the receiving switch can keep traffic in the correct VLAN.

When a frame leaves a typical access port toward an end device, the trunk VLAN tag is normally absent. Tagging behavior can vary for specialized devices and configurations.

## 4. Native VLAN
On an 802.1Q trunk, one VLAN is designated as the native VLAN. Frames belonging to the native VLAN are typically transmitted untagged. On many Cisco switches, VLAN 1 is the default native VLAN unless changed.

Both ends of a trunk should agree on the native VLAN. A mismatch can cause traffic to be classified into different VLANs at opposite ends and may create security or operational issues. Network designs often use a dedicated, otherwise unused native VLAN, according to policy.

## 5. Basic Cisco IOS trunk command
A common configuration on supported Cisco switch platforms:
```text
Switch(config)# interface gigabitEthernet 0/1
Switch(config-if)# switchport mode trunk
```
The exact configuration requirements depend on the switch model and IOS version. Some older platforms have configurable trunk encapsulation; many modern Catalyst models support only 802.1Q.

## 6. Verify
```text
Switch# show interfaces trunk
```
This command can display trunk status, encapsulation, native VLAN, and VLANs allowed or active on the trunk.

## Knowledge check — questions and answers
1. **What is the primary purpose of a trunk port?**  
   **Answer:** To carry traffic for multiple VLANs over one physical link.
2. **Which standard commonly tags VLAN traffic on Ethernet trunks?**  
   **Answer:** IEEE 802.1Q.
3. **What does an 802.1Q tag identify?**  
   **Answer:** The VLAN membership of the frame.
4. **What is the default native VLAN on many Cisco switches?**  
   **Answer:** VLAN 1, unless changed.
5. **Which command configures a supported switch interface as a trunk?**  
   **Answer:** `switchport mode trunk`.

## Summary
Trunking carries multiple VLANs across a shared physical link. 802.1Q tags identify VLAN membership, and both ends should have consistent native VLAN settings.
