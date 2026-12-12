# Lesson 9 — Inter-VLAN Routing

## Learning objectives
Explain why different VLANs need Layer 3 routing to communicate and describe Router-on-a-Stick.

## 1. VLANs create separate Layer 2 domains
A VLAN divides a switch into separate logical Layer 2 broadcast domains. Devices in different VLANs are in different logical networks and normally need a Layer 3 device to route traffic between them.

## 2. Router-on-a-Stick
Router-on-a-Stick uses one physical router interface connected to a switch trunk. The router interface is divided into logical subinterfaces. Each subinterface is associated with a VLAN using 802.1Q tagging and is normally assigned that VLAN's default-gateway IP address.

Example for VLAN 10:
```cisco
enable
configure terminal
interface gigabitEthernet 0/0
no shutdown
exit
interface gigabitEthernet 0/0.10
encapsulation dot1Q 10
ip address 192.168.10.1 255.255.255.0
```

Example for VLAN 20:
```cisco
interface gigabitEthernet 0/0.20
encapsulation dot1Q 20
ip address 192.168.20.1 255.255.255.0
end
```

The physical interface must be enabled, and the switch port connected to it must be configured as an appropriate trunk carrying the required VLANs.

## 3. How traffic flows
A host sending to another IP network forwards the packet to its default gateway. The router receives the VLAN-tagged frame, routes the IP packet, and sends it toward the destination VLAN using the appropriate subinterface and VLAN tag.

## 4. Common mistakes
- Wrong VLAN ID in `encapsulation dot1Q`.
- Incorrect subinterface IP address or mask.
- Router physical interface shut down.
- Switch uplink configured as access rather than trunk.
- Required VLAN missing or not allowed on the trunk.
- Host configured with the wrong default gateway.

## 5. Verification commands
```cisco
show ip interface brief
show running-config
show interfaces trunk
show vlan brief
```
The last two are switch commands on supported Cisco switch platforms.

## Knowledge check
1. What does a VLAN create?
2. Why is routing needed between different VLANs?
3. What does a router subinterface represent?
4. What does `encapsulation dot1Q 10` identify?
5. What switch-port mode is normally needed between the switch and router?

## Recap
Router-on-a-Stick routes between VLANs using subinterfaces and an 802.1Q trunk. Both router and switch configurations must agree on VLAN IDs and trunking.
