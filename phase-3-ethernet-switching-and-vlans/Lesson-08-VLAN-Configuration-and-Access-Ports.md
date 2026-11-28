# Lesson 8 — VLAN Configuration and Access Ports

## Learning objectives
- Create a VLAN on a Cisco switch.
- Assign a descriptive VLAN name.
- Configure an access port.
- Assign an access port to a VLAN.
- Verify VLAN and port membership.

## 1. Create a VLAN
From global configuration mode:
```text
Switch> enable
Switch# configure terminal
Switch(config)# vlan 10
Switch(config-vlan)# name ADMIN
Switch(config-vlan)# exit
Switch(config)# vlan 20
Switch(config-vlan)# name FINANCE
Switch(config-vlan)# exit
```
`vlan 10` creates VLAN 10 or enters its configuration if it already exists. `name ADMIN` assigns a descriptive name. Repeat for VLAN 20.

## 2. Configure an access port
Suppose PC1 is connected to FastEthernet0/1 and should belong to VLAN 10:
```text
Switch(config)# interface fastethernet 0/1
Switch(config-if)# switchport mode access
Switch(config-if)# switchport access vlan 10
Switch(config-if)# exit
```
- `interface fastethernet 0/1`: selects the interface.
- `switchport mode access`: configures it as an access port.
- `switchport access vlan 10`: assigns it to VLAN 10.

Create the VLAN before assigning ports, and verify the platform's supported commands.

## 3. Verify the configuration
```text
Switch# show vlan brief
```
Illustrative output:
```text
VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Fa0/2, Fa0/3
10   ADMIN                            active    Fa0/1
20   FINANCE                          active    Fa0/4
```
This example shows VLAN 10 with Fa0/1 and VLAN 20 with Fa0/4. It is illustrative, not an actual lab capture.

A VLAN being active means it is present and active in the VLAN database; it does not prove an end device is communicating successfully.

## 4. Common mistakes
- Creating the VLAN but forgetting to assign the access port.
- Assigning a port to a VLAN that has not been created or is unavailable.
- Configuring the wrong interface.
- Assuming a VLAN assignment alone gives a PC a correct IP address or default gateway.
- Forgetting to verify the result.

## 5. Safe workflow
1. Inspect the existing VLANs and port configuration.
2. Confirm the intended VLAN ID and interface.
3. Create the VLAN.
4. Configure the access port.
5. Verify with `show vlan brief` and, where useful, `show running-config interface ...`.
6. Test end-to-end connectivity only after IP addressing and routing are correctly configured.

## Knowledge check — questions and answers
1. **Which command creates VLAN 10 from global configuration mode?**  
   **Answer:** `vlan 10`.
2. **Which command assigns an access port to VLAN 20?**  
   **Answer:** `switchport access vlan 20`.
3. **What does `switchport mode access` do?**  
   **Answer:** Configures the selected switch port as an access port.
4. **Which command verifies VLANs and assigned access ports?**  
   **Answer:** `show vlan brief`.
5. **What should be done before assigning an access port to a VLAN?**  
   **Answer:** Ensure the VLAN exists on the switch, then select the correct interface and assign it.

## Summary
VLAN creation and port assignment are separate tasks. Create the VLAN, configure the access port, and verify the result rather than assuming the configuration succeeded.
