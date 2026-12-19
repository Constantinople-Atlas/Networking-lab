# Lesson 7 — SSH and Telnet: Remote Device Access

## Purpose
Configure secure remote CLI access to a Cisco switch and compare SSH with Telnet.

## Learning objectives
- Explain the security difference between SSH and Telnet.
- Configure a management SVI and local user.
- Generate RSA keys and enable SSH version 2.
- Restrict VTY access to SSH.
- Verify remote login and privileged EXEC access.

## Lab environment
- PC0 connected to Switch0 (Cisco 2960)
- Switch hostname: `SW1`
- PC0 DHCP address: `192.168.10.110/24`
- SW1 management SVI: `192.168.10.2/24`
- No router was present; both devices were on the same LAN.

## Concepts
Telnet provides remote terminal access over TCP 23 but does not encrypt the session. SSH provides encrypted remote access, typically over TCP 22.

Cisco VTY (virtual terminal) lines control remote CLI access. A local username/password database can authenticate users. An enable secret separately controls entry to privileged EXEC mode.

## Configuration performed

Switch identity, domain, and local account:
```text
hostname SW1
ip domain-name atlaslab.local
username atlas_admin secret <user-selected-secret>
```

Management SVI:
```text
interface vlan 1
ip address 192.168.10.2 255.255.255.0
no shutdown
```

SSH key generation:
```text
crypto key generate rsa
```
Selected modulus: 1024 bits. Observed output confirmed RSA key generation completed.

SSH version:
```text
ip ssh version 2
```
`show ip ssh` later confirmed SSH enabled, version 2.0.

VTY configuration:
```text
line vty 0 4
login local
transport input ssh
```

`show running-config` confirmed:
```text
line vty 0 4
 login local
 transport input ssh
line vty 5 15
 login
```

The user chose not to change VTY lines 5–15. This was left unchanged and is a documented limitation of the lab configuration.

Privileged EXEC secret was added with the user's approval:
```text
enable secret <user-selected-enable-secret>
```

Actual secret values are not repeated in this document. They were entered interactively in the lab.

## Observed verification
- Before SVI configuration, PC0's ping to `192.168.10.2` timed out.
- After SVI configuration, an initial ping had one timeout; a repeat ping succeeded 4/4.
- `show interfaces vlan 1` reported Vlan1 up/up with `192.168.10.2/24`.
- PC0 connected with:
```text
ssh -l atlas_admin 192.168.10.2
```
The switch prompt appeared as `SW1>`.
- An initial attempt to enter `enable` returned `% No password set.` The enable secret was then configured with approval.
- On a subsequent SSH connection, `enable` succeeded and the prompt became `SW1#`.
- `show ip interface brief` was run remotely. Fa0/1–Fa0/3 and VLAN1 were up/up; the other access ports were down/down.
- Telnet test:
```text
telnet 192.168.10.2
```
The client reported that the connection opened and then closed by the foreign host. This is consistent with the VTY transport restriction; a Telnet CLI session was not granted.

## Troubleshooting notes
- Verify the SVI has an IP address and is up/up.
- Verify PC and switch management addresses share a subnet.
- Confirm domain name and RSA keys exist.
- Check `show ip ssh`.
- Check VTY `login local` and `transport input ssh`.
- SSH user authentication and enable authentication are separate steps.

## Security implications
SSH is preferred over Telnet because it encrypts remote sessions. Use strong secrets, restrict management access to trusted networks, and configure all applicable VTY lines consistently in production. The 1024-bit RSA key was used because of Packet Tracer support; production environments should follow current organizational cryptographic standards.

## Cleanup
No cleanup was performed. SSH-only transport was retained on VTY 0–4. VTY 5–15 were deliberately left unchanged at the user's direction.
