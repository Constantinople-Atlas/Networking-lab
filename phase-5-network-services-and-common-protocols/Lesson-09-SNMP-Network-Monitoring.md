# Lesson 9 — SNMP: Network Monitoring

## Purpose
Introduce SNMP management concepts and configure a basic read-only community on the Packet Tracer switch.

## Learning objectives
- Explain manager and agent roles.
- Distinguish polling, traps, and informs.
- Identify common SNMP ports.
- Compare SNMPv1, SNMPv2c, and SNMPv3.
- Configure and verify a basic community string.

## Concepts
SNMP (Simple Network Management Protocol) is used to monitor and manage network devices.

- **Manager:** monitoring system that requests information.
- **Agent:** software on the managed device that responds to requests and may send notifications.
- **Polling:** manager periodically queries an agent.
- **Trap:** agent sends an event notification without waiting for a poll.
- **Inform:** notification that expects acknowledgement.

Common ports:
- UDP 161 — queries and responses.
- UDP 162 — traps and informs.

Version overview:
- SNMPv1: basic community-based management.
- SNMPv2c: adds improvements but community strings are not encrypted.
- SNMPv3: supports authentication and privacy (encryption).

## Lab environment
- Switch: SW1 (Cisco 2960 Packet Tracer device)
- Management address: `192.168.10.2/24`
- Server0: `192.168.10.100`

## Configuration
The user approved this configuration:
```text
configure terminal
snmp-server community ATLASMON RO
end
```

`show running-config` confirmed:
```text
snmp-server community ATLASMON RO
```

`RO` means read-only access.

## Observed limitations
Packet Tracer Server0's Services interface did not provide an SNMP manager/service option for this lab. The switch's `show snmp` command returned to the prompt without useful displayed details. `snmp-server ?` showed only the `community` option.

Therefore:
- The community configuration was verified in the running configuration.
- External manager polling was **not** verified.
- Trap delivery was **not** verified.
- Do not describe this exercise as a complete end-to-end SNMP monitoring test.

A harmless command-entry mistake occurred when `snmp-server end` was entered in configuration mode. The switch rejected it with an invalid-input marker. The user then entered `end` directly; no configuration damage occurred.

## Troubleshooting and verification
Use:
```text
show running-config
```
and locate:
```text
snmp-server community ATLASMON RO
```

A real manager test would require a compatible SNMP manager and agent support. Packet Tracer's limited implementation prevented that test in this exercise.

## Security implications
SNMPv1 and SNMPv2c community strings are not encrypted. Treat them like shared credentials and restrict access. Prefer SNMPv3 with authentication and privacy in production.

## Cleanup
The read-only community configuration was retained for the lab. The community string is documented here as a lab example; do not reuse it as a production secret.
