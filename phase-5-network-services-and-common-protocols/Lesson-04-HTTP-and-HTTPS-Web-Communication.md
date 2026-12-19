# Lesson 4 — HTTP and HTTPS: Web Communication

## Purpose
Understand browser-to-server web communication and test HTTP and HTTPS services in Packet Tracer.

## Learning objectives
- Explain HTTP request-response communication.
- Explain how HTTPS uses TLS.
- Identify default ports.
- Recognize common HTTP methods and status codes.
- Identify the basic structure of an HTML page.

## Concepts
HTTP (Hypertext Transfer Protocol) is an application-layer protocol used by clients such as browsers to request web resources.

HTTPS is HTTP protected using TLS (Transport Layer Security). TLS is designed to provide:
- Confidentiality through encryption.
- Authentication, commonly through certificates.
- Integrity protection against undetected modification.

Default ports:
- HTTP: TCP 80.
- HTTPS: TCP 443.

Common HTTP methods:
- GET — retrieve a resource.
- POST — submit data.
- PUT — create or replace a resource, depending on API semantics.
- DELETE — request deletion of a resource.

Common status codes:
- 200 — OK.
- 301 — Moved Permanently.
- 400 — Bad Request.
- 403 — Forbidden.
- 404 — Not Found.
- 500 — Internal Server Error.
- 503 — Service Unavailable.

HTML defines the structure and content of a webpage. Common elements include `html`, `head`, `title`, `body`, `h1`, and `p`. `index.html` is a common default page filename.

## Lab environment
- Server0: `192.168.10.100`
- PC0: DHCP client; later verified as `192.168.10.110`
- DNS name: `www.atlaslab.local`
- Switch0: Cisco 2960

## Practical work and observed results
1. Opened Server0 > Services > HTTP.
2. Confirmed HTTP was On and HTTPS was On.
3. From PC0's browser, opened `http://www.atlaslab.local`; the page loaded.
4. Opened `https://www.atlaslab.local`; the page also loaded.
5. Inspected the Server0 `index.html` source without modifying it.
6. Reviewed the basic HTML page structure and the purpose of the common tags.

## Important interpretation
Successful loading in Packet Tracer demonstrates that the simulated browser could access the configured service. It does **not** independently prove that a production-grade certificate was validated correctly or that every TLS security property was exercised.

## Troubleshooting notes
If the server responds to ping but the page does not load:
- Check that the relevant HTTP or HTTPS service is On.
- Check the hostname and DNS record.
- Check the correct URL scheme (`http` or `https`).
- Consider port filtering or server-side service configuration.

## Security implications
Prefer HTTPS for real applications. HTTP does not encrypt traffic. In production, certificate validity, hostname matching, TLS versions, and certificate trust must be checked rather than inferred from a page merely loading.

## Verification
Both HTTP and HTTPS webpages loaded successfully from PC0 using the lab hostname.

## Cleanup
No configuration changes were required. The original `index.html` was inspected but not edited.
