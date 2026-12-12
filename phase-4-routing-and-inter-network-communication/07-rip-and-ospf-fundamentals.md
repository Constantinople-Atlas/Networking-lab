# Lesson 7 — RIP and OSPF Fundamentals

## Learning objectives
Compare RIP and OSPF, explain their routing approaches and metrics, and recognize important protocol terminology.

## 1. RIP
Routing Information Protocol is a distance-vector routing protocol. It uses hop count as its metric:
- 1 through 15 hops are considered reachable.
- 16 hops represents unreachable.

RIP is straightforward for small or teaching networks, but the hop-count limit and slower convergence characteristics make it unsuitable for many larger modern networks.

### RIPv1 and RIPv2
- RIPv1 is classful and does not include subnet-mask information in its routing updates.
- RIPv2 is classless and includes subnet-mask information, supporting VLSM and CIDR. It also supports features such as authentication.

## 2. OSPF
Open Shortest Path First is a link-state routing protocol. Routers exchange link-state information and build a link-state database representing the topology within an area. They use the Shortest Path First (Dijkstra) algorithm to calculate best paths.

OSPF uses cost as its metric. Cost is commonly derived from interface bandwidth and the configured reference bandwidth. Under the same reference bandwidth, a higher-bandwidth interface generally has a lower cost. The path's total cost is considered.

## 3. OSPF areas
Areas organize an OSPF network and help limit the scope of topology information. Area 0 is the backbone area. In a conventional multi-area design, other areas connect to Area 0, directly or through a virtual link in specific designs.

## 4. Comparison
| Feature | RIP | OSPF |
|---|---|---|
| Type | Distance vector | Link state |
| Metric | Hop count | Cost |
| Main algorithm/approach | Distance-vector route calculation | SPF (Dijkstra) |
| Scale | Small/simple networks | Medium to large networks |
| Key limitation/concept | 15-hop maximum | Area design and database complexity |

## 5. Practical note
This lesson covers concepts rather than configuring a live RIP or OSPF domain. Always plan routing-protocol scope, neighbor relationships, authentication, and route advertisement carefully before deployment.

## Knowledge check
1. What metric does RIP use?
2. What is RIP's maximum usable hop count?
3. Is OSPF distance-vector or link-state?
4. Which algorithm does OSPF use?
5. What is the purpose of OSPF Area 0?

## Recap
RIP compares routes by hop count and has a 15-hop limit. OSPF is link-state, calculates paths using SPF, and organizes larger designs with areas.
