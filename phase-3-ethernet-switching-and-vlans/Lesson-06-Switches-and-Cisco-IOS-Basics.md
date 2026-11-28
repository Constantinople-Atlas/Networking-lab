# Lesson 6 — Switches and Cisco IOS Basics

## Learning objectives
- Explain the basic role of a Layer 2 switch.
- Recognize common Cisco IOS command modes and prompts.
- Distinguish inspection commands from configuration commands.
- Interpret common interface status information.

## 1. What a Layer 2 switch does
A Layer 2 switch connects devices within a LAN and forwards Ethernet frames using MAC addresses. It learns source MAC addresses and uses its MAC address table to forward known unicast traffic. VLAN membership and port state influence forwarding.

## 2. Cisco IOS command modes
Common prompts:
| Prompt | Mode | Purpose |
|---|---|---|
| `Switch>` | User EXEC | Basic, limited commands |
| `Switch#` | Privileged EXEC | Administrative and verification commands |
| `Switch(config)#` | Global configuration | Configure device-wide settings |
| `Switch(config-if)#` | Interface configuration | Configure a selected interface |
| `Switch(config-vlan)#` | VLAN configuration | Configure VLAN properties |

Typical navigation:
```text
Switch> enable
Switch# configure terminal
Switch(config)# interface fastethernet 0/1
Switch(config-if)#
```
`enable` enters Privileged EXEC mode. `configure terminal` enters global configuration mode. Selecting an interface enters interface configuration mode.

## 3. Useful inspection commands
```text
Switch# show version
Switch# show interfaces status
Switch# show mac address-table
Switch# show running-config
Switch# show vlan brief
Switch# show interfaces trunk
```
- `show version`: platform, software, and hardware information.
- `show interfaces status`: port status and related summary information.
- `show mac address-table`: learned MAC forwarding entries.
- `show running-config`: active configuration currently held in memory.
- `show vlan brief`: VLAN summary and access-port membership.
- `show interfaces trunk`: operational trunk information.

These are inspection commands; they do not intentionally change the configuration.

## 4. Interpreting interface status
Common summary states include:
- `connected`: an active physical connection is detected.
- `notconnect`: no active link is detected; this does not by itself prove the port is faulty.
- `disabled`: the interface is administratively disabled.
- `err-disabled`: the switch has placed the port into an error-disabled state due to a detected condition or policy.

Exact labels vary by platform.

## 5. Configuration caution
Commands entered in configuration mode can change device behavior. Before making changes:
1. Identify the device and interface.
2. Inspect the current configuration.
3. Understand the intended change and possible impact.
4. Obtain approval if working in a managed environment.
5. Verify the result after the change.

## Knowledge check — questions and answers
1. **Which prompt indicates User EXEC mode?**  
   **Answer:** `Switch>`.
2. **Which prompt indicates Privileged EXEC mode?**  
   **Answer:** `Switch#`.
3. **Which command displays the current running configuration?**  
   **Answer:** `show running-config`.
4. **What does `notconnect` generally indicate?**  
   **Answer:** No active physical link is detected; it does not necessarily mean the port is faulty.
5. **Which command provides a summary of interface status?**  
   **Answer:** `show interfaces status`.

## Summary
Cisco IOS uses distinct command modes. Learn to recognize prompts and use `show` commands to inspect a switch before making configuration changes.
