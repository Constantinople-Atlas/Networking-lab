# Lesson 6 — Dynamic Routing Fundamentals

## Learning objectives
Explain dynamic routing, describe how routers learn routes, and compare dynamic routing with static routing.

## 1. What is dynamic routing?
Dynamic routing uses routing protocols to exchange reachability information between routers. Routers can learn remote networks, compare available paths, and install suitable routes without an administrator manually entering every destination route.

## 2. General process
1. A routing protocol is enabled and configured on participating routers.
2. Routers discover or communicate with protocol neighbors, depending on the protocol.
3. They exchange routing or topology information.
4. Each router evaluates available paths using the protocol's metric and rules.
5. Suitable routes are installed in the routing table.
6. If the topology changes, routers exchange updated information and may select a different path.

## 3. Metrics and convergence
A **metric** is a value a routing protocol uses to compare paths. Different protocols use different metrics. **Convergence** is the process by which routers reach a consistent view of routing information after a change.

A network may temporarily experience loss or suboptimal routing while it converges after a failure.

## 4. RIP and OSPF overview
- RIP is a distance-vector protocol that uses hop count. Its maximum usable hop count is 15; 16 means unreachable.
- OSPF is a link-state protocol. It builds a topology database and uses the Shortest Path First algorithm. OSPF uses cost as its metric.

## 5. Static versus dynamic routing
Static routing:
- Manually configured.
- Predictable and low protocol overhead.
- Requires manual updates when paths change.

Dynamic routing:
- Learns routes through a protocol.
- Can adapt to topology changes when an alternate path is available.
- Requires protocol planning, configuration, and resources.

Networks can use both static and dynamic routing together.

## 6. Operational caution
Dynamic routing should be configured deliberately. Incorrect advertisements, overly broad network statements, or untrusted neighbors can expose routes or disrupt forwarding. Use authentication and routing policy where supported and appropriate.

## Knowledge check
1. What does a dynamic routing protocol allow routers to do?
2. What is a routing metric?
3. What does convergence mean?
4. Which protocol uses hop count?
5. Name one advantage and one disadvantage of dynamic routing.

## Recap
Dynamic routing automates route exchange and can respond to topology changes. Protocols differ in how they discover routes and compare paths.
