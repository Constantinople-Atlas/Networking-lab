# Lesson 8 — NTP: Network Time Synchronization

## Purpose
Configure SW1 to synchronize its clock with the Packet Tracer server and verify synchronization.

## Learning objectives
- Explain why consistent time matters.
- Explain the NTP client/server model and stratum.
- Configure an NTP server on a Cisco switch.
- Verify synchronization and peer details.

## Lab environment
- Server0: `192.168.10.100`
- SW1 management SVI: `192.168.10.2/24`
- PC0 and PC1 remained DHCP clients on the same LAN.
- Server0 Services > NTP was On.

## Concepts
NTP (Network Time Protocol) synchronizes clocks across networked systems. Accurate time supports:
- Correlation of logs.
- Troubleshooting and incident investigation.
- Security monitoring.
- Consistent timestamps across devices.

NTP uses UDP port 123.

Stratum describes distance from a reference clock:
- Stratum 0: reference clock source.
- Stratum 1: server directly connected to a reference source.
- Stratum 2: synchronized to a Stratum 1 source.
- Stratum 3: synchronized to a Stratum 2 source.

A lower stratum is generally closer to the reference source; stratum is not a simple quality score.

## Practical work
Server0's NTP service was already On. Its date/time was set in the Packet Tracer interface as a lab reference. The selected example time was December 19, 2026, 11:45 AM local Nigeria time. This was a lab setting, not evidence that the server was synchronized to an external authoritative source.

Initial SW1 clock:
```text
SW1#show clock
*4:41:25.605 UTC Mon Mar 1 1993
```

Configured SW1:
```text
configure terminal
ntp server 192.168.10.100
end
```

The first status check showed the switch was not yet synchronized (stratum 16). Connectivity to Server0 was then tested successfully with 5/5 ping replies. The NTP association table showed Server0 at `192.168.10.100` selected as the peer, with reference `127.127.1.1` and stratum 1.

After synchronization, `show clock` displayed:
```text
11:49:46.316 UTC Sat Dec 19 2026
```

Final observed status:
```text
Clock is synchronized, stratum 2, reference is 192.168.10.100
nominal freq is 250.0000 Hz, actual freq is 249.9990 Hz, precision is 2**24
reference time is EEA2C97F.000003AA (11:50:23.938 UTC Sat Dec 19 2026)
clock offset is 1.00 msec, root delay is 0.00  msec
root dispersion is 10.18 msec, peer dispersion is 0.12 msec.
loopfilter state is 'CTRL' (Normal Controlled Loop), drift is - 0.000001193 s/s system poll interval is 4, last update was 1 sec ago.
```

## Verification
The clock was synchronized, stratum 2, with Server0 as the reference. The reported clock offset was 1.00 ms.

## Troubleshooting notes
If NTP does not synchronize:
- Verify reachability to the NTP server.
- Verify the server service is On.
- Check the configured server address.
- Allow time for the initial association and synchronization.
- Inspect `show ntp status` and `show ntp associations`.

Useful commands:
```text
show clock
show ntp status
show ntp associations
```

## Security implications
Time integrity matters for reliable logs and investigations. In production, use trusted time sources, restrict NTP access, and monitor unexpected time changes.

## Cleanup
The NTP server configuration was retained:
```text
ntp server 192.168.10.100
```
