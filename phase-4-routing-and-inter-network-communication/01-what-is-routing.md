# Lesson 1 — What Is Routing?

## Learning objectives
By the end of this lesson, you should be able to explain routing, distinguish a router from a switch, describe how a PC sends traffic to a remote network, and identify the basic routing terms.

## 1. What routing means
Routing is the process of moving IP packets from one IP network to another. A router examines the destination IP address in a packet and consults its routing table to decide where to send the packet next.

A router does not need to know every end device on the internet. It needs a suitable route toward the destination network, either directly connected, statically configured, or learned through a routing protocol.

## 2. Switches and routers
- A typical Layer 2 switch forwards Ethernet frames within a local network using destination MAC addresses and its MAC address table.
- A router forwards IP packets between networks using destination IP addresses and its routing table.

A switch can connect PCs in one LAN. A router is needed when traffic must travel between different IP networks, unless a Layer 3 switch or another Layer 3 device performs the routing.

## 3. Example: two networks
Imagine:
- LAN A: `192.168.10.0/24`
- LAN B: `192.168.20.0/24`
- PC-A: `192.168.10.10/24`
- PC-B: `192.168.20.10/24`

If PC-A wants to reach PC-B, it compares the destination address with its own subnet. Because `192.168.20.10` is outside `192.168.10.0/24`, PC-A sends the packet to its configured default gateway, for example `192.168.10.1`.

The router then checks its routing table and forwards the packet toward LAN B. The router may need to forward it through another router if LAN B is remote.

## 4. Important terms
- **Router:** Layer 3 device that forwards packets between IP networks.
- **Routing table:** The router's list of known destination networks and paths.
- **Destination network:** The IP network the packet is trying to reach.
- **Next hop:** The next router address to which a packet should be forwarded.
- **Outgoing interface:** The router interface used to send the packet.
- **Default gateway:** The router address an end device uses to reach destinations outside its local subnet.

## 5. Key points
1. Routing is based on Layer 3 IP addressing.
2. A host normally sends off-subnet traffic to its default gateway.
3. A router uses its routing table to choose a path.
4. Communication requires a working forward path and a return path.

## Knowledge check
1. What is the primary purpose of routing?
2. Which address type does a Layer 2 switch use for ordinary frame forwarding?
3. What does a PC normally use to reach a different IP network?
4. What information helps a router choose where to forward a packet?
5. Why is a return path important?

## Recap
Routing connects IP networks. End devices send remote traffic to a gateway, and routers use routing tables to forward packets toward their destinations.
