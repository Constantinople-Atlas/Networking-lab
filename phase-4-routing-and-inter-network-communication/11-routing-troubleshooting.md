# Lesson 11 — Routing Troubleshooting

## Learning objectives
Use a systematic process to troubleshoot failed connectivity and identify common IP addressing, interface, and routing problems.

## 1. Common causes
- Incorrect host IP address.
- Incorrect subnet mask.
- Incorrect default gateway.
- Router interface administratively disabled.
- Physical link or peer interface down.
- Missing route to the destination network.
- Missing return route.
- Incorrect next-hop address.
- VLAN or trunk misconfiguration.
- Host firewall or policy blocking ICMP.

A failed ping does not automatically prove that routing is broken. The destination may be offline or configured not to answer ICMP.

## 2. Troubleshoot from the nearest point outward
Use this sequence:
1. Check the source PC's IP address, subnet mask, and default gateway.
2. Ping another device in the same LAN if available.
3. Ping the local default gateway.
4. On the router, inspect interface status.
5. Inspect the routing table for a route to the destination.
6. Check the next hop and transit link.
7. Confirm that the destination side has a return route.
8. Check destination host settings and firewall policy.
9. Repeat the test and compare results.

## 3. Useful commands
On a Windows PC:
```cmd
ipconfig
ping <destination-ip>
tracert <destination-ip>
```

On Cisco IOS:
```cisco
show ip interface brief
show ip route
show running-config
show interfaces
ping <destination-ip>
traceroute <destination-ip>
```

`tracert` is the Windows command; `traceroute` is commonly used on Cisco IOS and many Unix-like systems.

## 4. Interpret ping results carefully
- Four replies out of four: no packet loss in that small test.
- First ping times out and later replies succeed: may be initial ARP resolution or another transient event.
- All pings fail: investigate addressing, gateway, routes, link state, host availability, and filtering.
- Successful ping proves ICMP reachability at that moment; it does not prove every application or port works.

## 5. Safe troubleshooting practice
Collect evidence before changing configuration. Identify the suspected fault, explain the proposed change, and make one controlled change at a time. Keep a record of original settings so you can restore them if needed.

## Knowledge check
1. Name three common causes of failed routing connectivity.
2. Which command on Windows displays IP configuration?
3. Which command on Cisco IOS shows interface status?
4. Why should the return route be checked?
5. Does a failed ping always mean the routing table is wrong?

## Recap
Troubleshoot systematically from the source host toward the destination. Verify addressing, interfaces, routes in both directions, and filtering before changing configuration.
