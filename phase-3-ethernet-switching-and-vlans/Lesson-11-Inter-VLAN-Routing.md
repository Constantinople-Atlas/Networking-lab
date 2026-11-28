# Lesson 11 — VLANs, Broadcast Domains, and Inter-VLAN Routing

## Learning objectives
- Explain why VLANs form separate broadcast domains.
- Understand the common relationship between VLANs and IP subnets.
- Describe how a host sends traffic to a different subnet.
- Explain the purpose of inter-VLAN routing.
- Recognize the role of routers and Layer 3 switches.

## 1. VLANs and broadcast domains
Each VLAN is a separate Layer 2 broadcast domain. A broadcast generated in VLAN 10 is forwarded within VLAN 10, not automatically into VLAN 20.

Example network plan:
| VLAN | Department | Example subnet |
|---|---|---|
| 10 | Administration | `192.168.10.0/24` |
| 20 | Finance | `192.168.20.0/24` |
| 30 | IT | `192.168.30.0/24` |

## 2. Why use a separate subnet for each VLAN?
In typical network designs, each VLAN is assigned its own IP subnet. This gives each VLAN a clear Layer 3 network identity and allows a router or Layer 3 switch to route between them.

VLANs are Layer 2 constructs; IP subnets are Layer 3 constructs. They are commonly paired but are not the same concept.

## 3. Default gateway
Suppose a PC has:
```text
IP address:      192.168.10.10
Subnet mask:     255.255.255.0
Default gateway: 192.168.10.1
```
If it wants to send traffic to `192.168.20.10`, it recognizes that the destination is outside its local `/24` subnet. It sends the packet toward its default gateway.

The host resolves the gateway's local MAC address (for example, using ARP in IPv4) and places the IP packet inside an Ethernet frame addressed to the gateway's MAC address. The destination IP remains the remote host's IP address.

## 4. What is inter-VLAN routing?
Inter-VLAN routing is Layer 3 forwarding between different VLANs/subnets. It can be performed by:
- A router with separate physical interfaces or logical subinterfaces.
- A Layer 3 switch using switched virtual interfaces (SVIs).

A normal Layer 2 switch does not route between VLANs merely because the VLANs exist.

## 5. Security considerations
VLAN separation is not a complete security policy. If routing is enabled between VLANs, hosts may communicate unless access controls prevent it. ACLs, firewalls, and other controls should enforce which networks and services are permitted.

## 6. Troubleshooting inter-VLAN communication
Check:
- Correct access VLAN on each switch port.
- Correct IP address and subnet mask on each host.
- Correct default gateway.
- VLAN presence and trunk allowance along the path.
- Router/Layer 3 switch interface or SVI status.
- Routing and access-control policy.

## Knowledge check — questions and answers
1. **What happens to a Layer 2 broadcast sent in VLAN 10?**  
   **Answer:** It remains within VLAN 10's broadcast domain.
2. **What is generally required for VLAN 10 to communicate with VLAN 20?**  
   **Answer:** Inter-VLAN routing.
3. **Why does a typical network assign a separate IP subnet to each VLAN?**  
   **Answer:** To provide logical Layer 3 network separation and support routing.
4. **Where does a host normally send a packet destined outside its local subnet?**  
   **Answer:** To its default gateway.
5. **Do VLANs alone guarantee that departments cannot communicate?**  
   **Answer:** No. Layer 3 routing may allow communication unless access controls restrict it.

## Summary
VLANs separate Layer 2 broadcast domains. Inter-VLAN routing provides Layer 3 communication between them, while ACLs and firewalls enforce security policy.
