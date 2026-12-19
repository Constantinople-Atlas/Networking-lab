# Lesson 6 — Email Protocols: SMTP, POP3, and IMAP

## Purpose
Configure Packet Tracer email accounts and send a message from one client to another.

## Learning objectives
- Explain SMTP, POP3, and IMAP.
- Identify their common ports.
- Configure a simulated mail domain and client accounts.
- Send and retrieve a message.

## Lab environment
- PC0 and PC1
- Server0: `192.168.10.100`
- Switch0: Cisco 2960
- Server0 Services > EMAIL

## Concepts and ports
- SMTP (Simple Mail Transfer Protocol) sends outgoing email. TCP 25 is commonly used for server-to-server relay. Message submission commonly uses TCP 587 with STARTTLS or TCP 465 with implicit TLS.
- POP3 retrieves mail. TCP 110 is the standard unencrypted port; TCP 995 is commonly used for implicit TLS.
- IMAP accesses and synchronizes mailboxes on the server. TCP 143 is standard; TCP 993 is commonly used for implicit TLS.

POP3 clients may download messages and may retain or remove the server copy depending on client settings. IMAP is designed to keep mailbox state synchronized across clients.

## Practical work and observed results

1. On Server0 > Services > EMAIL, enabled SMTP and POP3.
2. Initially configured domain `atlaslab.local` and created accounts `atlas` and `client`.
3. PC0's email client rejected `atlas@atlaslab.local` when Save was clicked, displaying an invalid email address message.
4. With the user's approval, changed the Packet Tracer email domain to `atlaslab.com`. The two accounts remained.
5. Configured PC0:
   - Display name: Atlas
   - Email: `atlas@atlaslab.com`
   - Incoming server: `192.168.10.100`
   - Outgoing server: `192.168.10.100`
   - Username: `atlas`
   - Password: the private password chosen by the user
6. Configured PC1:
   - Display name: Client
   - Email: `client@atlaslab.com`
   - Incoming server: `192.168.10.100`
   - Outgoing server: `192.168.10.100`
   - Username: `client`
   - Password: the private password chosen by the user
7. From PC0, sent:
   - To: `client@atlaslab.com`
   - Subject: `First Network Email`
   - Message: `Hello Client, this is my first email sent through our Packet Tracer mail server.`
8. Clicked Receive on PC1. The message appeared in its inbox with the expected subject.

## Interpretation and limitations
The successful send and receive demonstrated SMTP sending and POP3 retrieval in the Packet Tracer simulation. IMAP was taught conceptually but was not configured because the Packet Tracer email service used for this lab supported SMTP and POP3, not a full IMAP implementation.

`atlaslab.com` was only the domain configured inside this isolated simulation. This does not establish ownership or registration of the public internet domain.

## Troubleshooting notes
If the client rejects an address:
- Confirm the server's configured email domain.
- Confirm the account exists.
- Match the email username and account name.
- Confirm incoming and outgoing server addresses.
- Save the account configuration before composing a message.

## Security implications
Email protocols require appropriate transport security and account protection in real deployments. Avoid sending credentials over unencrypted connections. Use secure submission and retrieval, strong authentication, and anti-spoofing protections.

## Verification
PC0 successfully sent the message and PC1 successfully received it.

## Cleanup
The accounts and email configuration were retained for the lab. Passwords are deliberately omitted from this documentation.
