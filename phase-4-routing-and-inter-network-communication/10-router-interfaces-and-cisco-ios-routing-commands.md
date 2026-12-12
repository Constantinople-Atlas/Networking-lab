# Lesson 10 — Router Interfaces and Cisco IOS Routing Commands

## Learning objectives
Configure and inspect router interfaces, interpret common interface states, and distinguish running and startup configurations.

## 1. What is a router interface?
A router interface is a physical or logical connection through which the router sends and receives traffic. An interface used for an IP network needs an appropriate IP address and subnet mask and must be operational.

## 2. Basic interface configuration
Example:
```cisco
enable
configure terminal
interface gigabitEthernet 0/0
ip address 192.168.10.1 255.255.255.0
no shutdown
end
show ip interface brief
```
- `enable`: enter privileged EXEC mode.
- `configure terminal`: enter global configuration mode.
- `interface gigabitEthernet 0/0`: select the interface.
- `ip address`: assign the IPv4 address and mask.
- `no shutdown`: administratively enable the interface.
- `end`: return to privileged EXEC mode.
- `show ip interface brief`: summarize interface IP addresses and states.

## 3. Interface states
- `up/up`: interface and line protocol are operational.
- `administratively down/down`: interface has been disabled by configuration, commonly with `shutdown`.
- `down/down`: interface is not operational; investigate cable, peer interface, module, or physical/link conditions.
- `up/down`: physical layer appears up but line protocol is down; investigate encapsulation, keepalives, or peer/link-layer conditions as relevant.

Interpret the status in context. Exact causes depend on platform and interface type.

## 4. Useful Cisco IOS commands
```cisco
show ip interface brief
show ip route
show running-config
show startup-config
show interfaces
show version
show cdp neighbors
ping <destination-ip>
traceroute <destination-ip>
```
- `show ip interface brief`: quick interface status and address summary.
- `show ip route`: IPv4 routing table.
- `show running-config`: active configuration in RAM.
- `show startup-config`: saved configuration used at startup.
- `show interfaces`: detailed interface information and counters.
- `show version`: platform, software, and system information.
- `show cdp neighbors`: directly connected Cisco neighbor information when CDP is enabled and supported.
- `ping`: tests IP reachability.
- `traceroute`: helps identify Layer 3 hops toward a destination.

## 5. Running and startup configuration
The running configuration is the active configuration in RAM. The startup configuration is saved in nonvolatile memory and is loaded during boot.

To save the current configuration:
```cisco
copy running-config startup-config
```
Do not assume changes are saved until the command completes successfully.

## Knowledge check
1. What does `no shutdown` do?
2. What does `up/up` indicate?
3. What does `administratively down/down` usually mean?
4. Which command displays the routing table?
5. What is the difference between running-config and startup-config?

## Recap
Configure the correct IP address and enable interfaces. Use show commands to verify actual states, and save configuration changes when appropriate.
