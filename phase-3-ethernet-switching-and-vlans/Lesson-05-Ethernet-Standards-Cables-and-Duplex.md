# Lesson 5 — Ethernet Standards, Cables, and Duplex

## Learning objectives
- Interpret common Ethernet standard names.
- Recognize common copper Ethernet categories and their typical capabilities.
- Explain straight-through and crossover cabling.
- Distinguish full-duplex from half-duplex operation.

## 1. Ethernet standard names
Ethernet standards use names that describe speed, signaling, and medium. Examples include:
- **10BASE-T:** 10 Mbps over twisted-pair copper.
- **100BASE-TX:** 100 Mbps over twisted-pair copper.
- **1000BASE-T:** 1 Gbps over twisted-pair copper.
- **2.5GBASE-T / 5GBASE-T:** 2.5 or 5 Gbps over twisted-pair copper.
- **10GBASE-T:** 10 Gbps over twisted-pair copper, subject to cable category and installation conditions.
- **10GBASE-SR:** 10 Gbps short-range optical Ethernet, commonly over multimode fiber.

Actual supported distance and cable requirements depend on the standard, cable category, installation quality, and equipment.

## 2. Copper cable categories
Common structured-cabling categories include Cat5e, Cat6, and Cat6a.
- Cat5e commonly supports 1 Gbps to 100 metres for 1000BASE-T.
- Cat6 supports 1 Gbps to 100 metres and can support 10 Gbps over shorter distances (commonly up to 55 metres under specified conditions).
- Cat6a is designed to support 10 Gbps to 100 metres under compliant installation conditions.

Do not assume that a cable's printed category guarantees a link rate; the weakest component and installation quality matter.

## 3. T568A and T568B
T568A and T568B are two recognized pinout arrangements for terminating twisted-pair Ethernet cabling. Both can be used for Ethernet when correctly terminated.

A straight-through cable uses the same pinout at both ends (A-A or B-B). A traditional crossover cable uses T568A at one end and T568B at the other for the relevant pairs. Modern devices commonly support Auto-MDI/MDIX, which can remove the need to choose a crossover cable manually. Support depends on the interface.

## 4. Duplex
- **Half duplex:** a device can transmit or receive at a given time, but not both simultaneously. Collisions can occur on shared Ethernet media.
- **Full duplex:** a device can transmit and receive simultaneously over a point-to-point link. Collisions are not expected.

Both ends of a link should negotiate compatible speed and duplex settings. A duplex mismatch can cause poor performance and errors.

## 5. Useful troubleshooting clues
When a link is slow or unreliable, inspect:
- Interface speed and duplex.
- Cable category and condition.
- Connector termination.
- Negotiation settings at both ends.
- Interface counters and error statistics.

## Knowledge check — questions and answers
1. **What speed does 1000BASE-T provide?**  
   **Answer:** 1 Gbps.
2. **Which cable category is designed for 10GBASE-T to 100 metres under compliant conditions?**  
   **Answer:** Cat6a.
3. **What is a straight-through cable?**  
   **Answer:** A cable with the same pinout at both ends (T568A-A or T568B-B).
4. **What does full duplex allow?**  
   **Answer:** Simultaneous transmission and reception.
5. **Why is Auto-MDI/MDIX useful?**  
   **Answer:** It can automatically accommodate transmit/receive pair differences, reducing the need for crossover cables.

## Summary
Ethernet standards specify link capabilities and media. Cable category, installation, and equipment determine the achievable link. Full duplex supports simultaneous two-way communication and is standard for modern switched Ethernet.
