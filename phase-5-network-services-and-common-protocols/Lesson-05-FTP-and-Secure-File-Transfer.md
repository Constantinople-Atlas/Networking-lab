# Lesson 5 — FTP and Secure File Transfer

## Purpose
Connect to an FTP server, inspect its directory, and perform basic file operations.

## Learning objectives
- Explain FTP client-server operation.
- Identify FTP control and data channels.
- Distinguish FTP, FTPS, and SFTP.
- Test login, listing, download, upload, and deletion.

## Lab environment
- Server0: `192.168.10.100`
- PC0: `192.168.10.110`
- FTP service: Server0 > Services > FTP
- FTP username used: `cisco` (the configured account was displayed as `Cisco`; the client accepted lowercase).

## Concepts
FTP (File Transfer Protocol) transfers files between an FTP client and server.

Traditional FTP:
- TCP 21 is the control connection.
- In active mode, the server commonly uses TCP 20 for the data connection.
- In passive mode, the server negotiates a data port.
- Traditional FTP does not encrypt credentials or file contents.

Secure alternatives:
- **FTPS** adds TLS protection to FTP.
- **SFTP** is SSH File Transfer Protocol, a distinct protocol carried over SSH, typically TCP 22.
- SFTP is not simply another name for FTPS.

Packet Tracer's FTP permission letters:
- R — Read
- W — Write
- D — Delete
- N — Rename
- L — List

The lab account had R, W, D, N, and L enabled.

## Practical work and observed results

Connected from PC0:
```text
C:\>ftp 192.168.10.100
Trying to connect...192.168.10.100
Connected to 192.168.10.100
220- Welcome to PT Ftp server
Username:cisco
331- Username ok, need password
Password:*****
230- Logged in
(passive mode On)
ftp>
```

The password was entered interactively and is intentionally not reproduced here.

The `dir` command listed 35 existing files in the server's `/ftp` directory, including Cisco software image files.

The FTP help output listed commands including:
`?`, `cd`, `delete`, `dir`, `get`, `help`, `passive`, `put`, `pwd`, `quit`, and `rename`.

Download:
```text
get asa842-k8.bin
```
Observed transfer:
- File size: 5,571,584 bytes.
- Client reported: `5571584 bytes copied in 41.162 secs (31014 bytes/sec)`.
- PC0 local `dir` showed `asa842-k8.bin` at 5,571,584 bytes.

Upload:
```text
put sampleFile.txt
```
Observed transfer completed for 26 bytes. Server `dir` showed `sampleFile.txt` at 26 bytes.

Deletion:
```text
delete sampleFile.txt
```
Observed output:
```text
[Deleted file sampleFile.txt successfully]
```
A subsequent server directory listing no longer contained `sampleFile.txt`; the original 35 files remained.

The Rename permission was enabled but was not separately tested.

## Troubleshooting notes
- Confirm the FTP service is On.
- Confirm the server IP address and network reachability.
- Check username, password, and permissions.
- A successful connection does not guarantee permission to perform every file operation.
- Passive mode was reported as On in this lab.

## Security implications
Traditional FTP sends credentials and data without encryption. Do not use it to transfer sensitive information over untrusted networks. Prefer SFTP or properly configured FTPS in real environments.

## Assessment result
Lesson knowledge check: **4/5 (80%)**. The missed question concerned the distinction between FTPS and SFTP. The correct fact is that SFTP transfers files over SSH, typically TCP 22.

## Cleanup
The temporary `sampleFile.txt` was deleted from the server. The downloaded `asa842-k8.bin` remained on PC0. The lab's original server files were not deleted.
