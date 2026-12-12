# Lesson 5 — Default Routes

## Learning objectives
Explain a default route, identify its IPv4 notation, and distinguish a router's default route from an end device's default gateway.

## 1. What is a default route?
A default route is used when a router has no more-specific matching route for a packet's destination. It is a fallback path, often pointing toward an upstream router or internet service provider.

The IPv4 default route is:
```text
0.0.0.0 0.0.0.0
```
This is also written as `0.0.0.0/0`. A /0 prefix has zero network bits, so it can match any IPv4 destination.

## 2. Cisco IOS example
```cisco
enable
configure terminal
ip route 0.0.0.0 0.0.0.0 203.0.113.1
end
show ip route
```
`203.0.113.1` is an example address from a documentation-only range; do not assume it is a real ISP gateway.

A typical table entry may look like:
```text
S* 0.0.0.0/0 [1/0] via 203.0.113.1
```
`S` means static and `*` marks it as a candidate default route.

## 3. Specific routes take precedence
Routers use Longest Prefix Match. If a router has a route for `192.168.20.0/24` and a default route `/0`, traffic for `192.168.20.10` uses the /24 route because it is more specific. A destination such as `8.8.8.8` may use the default route if no more-specific route matches.

## 4. Default gateway versus default route
- An end device's **default gateway** is the router IP the device sends off-subnet traffic to.
- A router's **default route** is a route-table entry used when no more-specific route matches.

They are related concepts but are configured on different devices and serve different roles.

## 5. Verification and caution
Use `show ip route` to verify the route. Before adding a default route, identify the correct upstream next hop. An incorrect default route can send traffic to the wrong place or create a routing loop.

## Knowledge check
1. What does `0.0.0.0/0` represent?
2. When does a router use its default route?
3. Which route wins: a matching /24 or a default /0?
4. What does `S*` indicate in Cisco IOS?
5. How does a host's default gateway differ from a router's default route?

## Recap
A default route is a fallback for destinations without a more-specific match. Specific routes still win through Longest Prefix Match.
