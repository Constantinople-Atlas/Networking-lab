# Lesson 11 — Network Services Troubleshooting

## Purpose
Apply a repeatable troubleshooting process to common network service failures.

## Learning objectives
- Follow a structured troubleshooting sequence.
- Recognize symptoms of DHCP and DNS problems.
- Separate basic connectivity from application availability.
- Identify service-specific checks.

## Six-step troubleshooting method
1. Identify the problem and scope.
2. Check physical connectivity.
3. Check IP configuration.
4. Test basic connectivity.
5. Check the relevant service and application settings.
6. Verify the fix and document the result.

Change one thing at a time where practical. Record the original symptom and the evidence gathered before changing configuration.

## Common symptoms and checks

### DHCP
A client address in `169.254.0.0/16` is an APIPA address and commonly indicates that the client did not obtain a DHCP lease.

Check:
- Physical link and VLAN.
- DHCP server availability.
- Pool scope and available addresses.
- DHCP relay configuration when clients and server are on different subnets.

Useful client command:
```text
ipconfig /all
```

### DNS
If an IP address works but a hostname fails, investigate name resolution.

Check:
- Client DNS server setting.
- DNS service state.
- Record name, type, and target address.

Useful commands:
```text
nslookup hostname
ping hostname
```

### HTTP/HTTPS
If ping works but the browser fails:
- Check HTTP/HTTPS service state.
- Check URL scheme and hostname.
- Check DNS and service ports.
- Consider access controls or server-side errors.

### FTP
Check:
- FTP service availability.
- Server address and reachability.
- Credentials.
- User permissions for the requested operation.

### Email
Check:
- Mail domain and account names.
- Incoming and outgoing server addresses.
- SMTP and POP3 service states.
- Credentials and client configuration.

### SSH
Check:
- Management interface address and status.
- IP reachability.
- SSH version and RSA key configuration.
- Local username and authentication settings.
- VTY line configuration and permitted transport.
- Enable secret separately from SSH login credentials.

### NTP
Check:
- NTP server address.
- Reachability.
- Server service state.
- Synchronization status and peer association.

Useful commands:
```text
show clock
show ntp status
show ntp associations
```

## Scenario knowledge check
The user correctly answered all five scenarios (5/5):
1. Domain fails while IP and HTTP work: investigate DNS.
2. APIPA address: client did not obtain a DHCP lease.
3. HTTP service disabled: enable the HTTP service.
4. SSH authentication failure from incorrect username: verify credentials.
5. Inspect NTP peers: use `show ntp associations`.

## Practical troubleshooting lessons observed during Phase 5
- DHCP initially offered `192.168.10.1`; after the default pool start was changed with approval, clients received `.110` and `.111`.
- The Packet Tracer email client rejected the initial `atlaslab.local` email address on Save. Changing the simulated mail domain to `atlaslab.com` resolved the configuration issue.
- SSH login succeeded before privileged EXEC access was configured. The enable secret had to be configured separately.
- Telnet opened a TCP connection but the switch closed the session because VTY 0–4 were configured to accept SSH only.
- SNMP community configuration could be verified, but Packet Tracer did not provide a usable external manager test.

## Security implications
Troubleshooting should not involve disabling security controls as a first response. Avoid weakening authentication, opening broad firewall rules, or exposing services just to make a test pass. Identify the failing layer and apply the smallest justified correction.

## Cleanup
No new configuration changes were required in this lesson.
