# Lesson 10 — VLAN Trunk Troubleshooting and Verification

## Learning objectives
- Follow a structured trunk troubleshooting process.
- Verify physical interface status.
- Confirm that a port is operationally trunking.
- Check allowed VLANs and VLAN existence.
- Recognize native VLAN mismatches.

## 1. Troubleshoot from the bottom up
If VLAN traffic cannot cross between switches, do not immediately change the configuration. Gather evidence in a logical order:
1. Check the physical interface.
2. Verify operational trunk status.
3. Check the allowed VLAN list.
4. Confirm the VLAN exists and is active.
5. Check the native VLAN on both ends.
6. Compare configurations and test again.

## 2. Check physical status
```text
Switch# show interfaces status
```
Illustrative status values:
- `connected`: active physical link detected.
- `notconnect`: no active link detected; not proof by itself that the port is faulty.
- `disabled`: administratively disabled.
- `err-disabled`: placed into an error-disabled state.

If the link is not physically up, investigate cable, transceiver, remote interface, and administrative state before focusing on VLAN tags.

## 3. Verify operational trunking
```text
Switch# show interfaces trunk
```
This can show trunking interfaces, encapsulation, native VLAN, and allowed/active VLAN information. A port configured with trunk mode is not necessarily operationally trunking; verify its operational state.

Illustrative excerpt:
```text
Port      Mode       Encapsulation  Status     Native vlan
Gi0/1     on         802.1q         trunking   1
```
This is an example only, not an actual lab output.

## 4. Check allowed VLANs
A trunk can be up while a particular VLAN is excluded from its allowed list. If VLAN 30 traffic cannot cross, confirm VLAN 30 is allowed on every relevant trunk along the path.

The allowed VLAN list and the VLAN database are different checks: a VLAN may be allowed on the trunk but absent or inactive on a switch.

## 5. Verify VLAN existence
```text
Switch# show vlan brief
```
Use this to check whether the required VLAN exists and is active. Check both switches and confirm the VLAN ID is correct. The VLAN name does not have to match for VLAN tagging to work; the VLAN ID is what identifies the VLAN on the trunk.

## 6. Native VLAN mismatch
If one end uses native VLAN 1 and the other uses native VLAN 99, the trunk has a native VLAN mismatch. Untagged frames may be assigned to different VLANs at the two ends. Configure both ends consistently according to the network design.

## 7. Additional checks
Compare the relevant running configuration on both ends. Check interface errors and logs if necessary. Make one controlled change at a time, then verify. Do not make changes on a production network without authorization and a rollback plan.

## Knowledge check — questions and answers
1. **Which command checks a summary of physical port status?**  
   **Answer:** `show interfaces status`.
2. **Which command verifies operational trunk interfaces?**  
   **Answer:** `show interfaces trunk`.
3. **A trunk is up but VLAN 30 cannot cross. What should be checked?**  
   **Answer:** Whether VLAN 30 is allowed on the trunk and exists/ is active on the switches.
4. **What is a native VLAN mismatch?**  
   **Answer:** The two ends of a trunk use different native VLAN IDs.
5. **Which command checks VLAN existence and access-port membership?**  
   **Answer:** `show vlan brief`.

## Summary
A working physical link does not guarantee that every VLAN can cross a trunk. Verify the link, operational trunk state, allowed VLANs, VLAN database, and native VLAN consistency.
