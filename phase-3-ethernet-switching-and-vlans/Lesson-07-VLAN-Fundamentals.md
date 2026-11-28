# Lesson 7 — VLAN Fundamentals: Why VLANs Exist

## Learning objectives
- Define a VLAN.
- Explain how VLANs divide broadcast domains.
- Describe common reasons to use VLANs.
- Understand VLAN IDs and the relationship between VLANs and IP subnets.
- Recognize that VLANs alone do not provide complete security.

## 1. What is a VLAN?
A Virtual Local Area Network (VLAN) is a logical Layer 2 grouping of switch ports and connected devices. VLANs allow one physical switching infrastructure to support multiple separate broadcast domains.

For example:
| VLAN | Department | Example subnet |
|---|---|---|
| 10 | Administration | `192.168.10.0/24` |
| 20 | Finance | `192.168.20.0/24` |
| 30 | IT | `192.168.30.0/24` |

The subnets are an example of a common design practice, not an absolute protocol requirement.

## 2. Broadcast-domain separation
A broadcast sent in VLAN 10 is forwarded within VLAN 10's Layer 2 broadcast domain. It is not automatically forwarded into VLAN 20 or VLAN 30.

This can reduce unnecessary broadcast reach and make network organization clearer.

## 3. Why organizations use VLANs
- **Organization:** group devices by department, role, or function.
- **Broadcast control:** limit the scope of Layer 2 broadcasts.
- **Flexibility:** group devices logically without requiring them to be connected to the same physical switch.
- **Segmentation:** create boundaries that can be combined with Layer 3 access controls and security policies.

## 4. VLAN IDs
IEEE 802.1Q uses a 12-bit VLAN identifier field. VLAN IDs 1–4094 are commonly usable, subject to reserved values, platform behavior, and configuration constraints. On many Cisco switches, VLAN 1 is the default VLAN and default native VLAN unless changed.

Do not assume every ID is available on every switch or in every operating mode.

## 5. VLANs and IP subnets
A common enterprise design assigns a separate IP subnet to each VLAN. Devices in different IP subnets need a Layer 3 routing function to communicate.

VLANs operate at Layer 2; IP subnets and routing operate at Layer 3. They are related in network design but are not the same thing.

## 6. VLANs are not complete security
VLANs provide logical separation, but a router or Layer 3 switch may route traffic between them. Access control lists (ACLs), firewalls, identity controls, and secure switch configuration may be required to enforce security policy.

## Knowledge check — questions and answers
1. **What is the primary purpose of a VLAN?**  
   **Answer:** To logically divide a switched network into separate broadcast domains.
2. **Where does a VLAN 10 Layer 2 broadcast normally remain?**  
   **Answer:** Within VLAN 10's broadcast domain.
3. **What is a common IP addressing design for VLANs?**  
   **Answer:** Assign a separate IP subnet to each VLAN.
4. **What is the default VLAN on many Cisco switches?**  
   **Answer:** VLAN 1.
5. **Do VLANs alone guarantee complete security between departments?**  
   **Answer:** No. Routing controls and other security measures may still be needed.

## Summary
VLANs create logical Layer 2 broadcast domains on switched infrastructure. They improve organization and segmentation, but must be combined with appropriate Layer 3 and security controls.
