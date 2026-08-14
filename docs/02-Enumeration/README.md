# Enumeration

## Overview

With host reachability confirmed, a full TCP port scan with service/version detection was run to identify what was exposed on the target.

## Objectives

- Enumerate all open TCP ports on the target (not just the top 1000).
- Identify running services, their versions, and any immediately visible misconfigurations.
- Gather OS fingerprinting data to support later phases.

## Important Terminology

| Term | Definition |
|---|---|
| `-A` | Nmap aggressive scan: enables OS detection, version detection, script scanning, and traceroute |
| `-p-` | Scan all 65535 TCP ports (instead of the default top 1000) |
| NSE | Nmap Scripting Engine — runs additional detection/enumeration scripts during a scan |
| Service fingerprinting | Identifying the exact software and version listening on a port |

## Concepts Explained

By default, `nmap` only scans the top 1000 most common ports. Using `-p-` forces a scan of the full port range, ensuring services running on non-standard ports are not missed. Combining this with `-A` adds OS detection, default NSE script output, version detection, and traceroute in a single scan.

## Commands and Syntax

```bash
sudo nmap -A -p- 10.114.172.197
```

## Command Breakdown

| Flag | Description |
|---|---|
| `-A` | Aggressive scan: OS detection, version detection, script scanning, traceroute |
| `-p-` | Scan all 65535 TCP ports |
| `10.114.172.197` | Target IP address |

## Examples

**Purpose:** Fully enumerate every open TCP port and the services/versions running on them.

**Syntax:** `sudo nmap -A -p- <target-ip>`

**Arguments:** `-A`, `-p-`

**Explanation:** `sudo` is required because OS detection (`-O`, bundled into `-A`) needs raw socket access.

**Why it was used:** To avoid missing services running outside the default top-1000 port range, and to gather version/OS fingerprint data in one pass.

**Observed result:**

```text
Starting Nmap 7.98 ( https://nmap.org ) at 2026-08-08 02:27 +0300
Nmap scan report for 10.114.172.197
Host is up (0.13s latency).
Not shown: 65533 closed tcp ports (reset)
PORT   STATE SERVICE VERSION
22/tcp open  ssh     OpenSSH 8.2p1 Ubuntu 4ubuntu0.5 (Ubuntu Linux; protocol 2.0)
| ssh-hostkey:
|   3072 d6:2d:f6:2e:12:74:78:2f:51:b4:3b:36:d8:cb:04:aa (RSA)
|   256 1b:d8:d0:b7:e0:16:31:92:d7:73:30:9b:89:69:59:f1 (ECDSA)
|_  256 20:94:28:a6:ea:60:ad:e4:73:13:cd:2d:0c:1f:01:bc (ED25519)
80/tcp open  http    Apache httpd 2.4.53 ((Debian))
| http-cookie-flags:
|   /:
|     PHPSESSID:
|       httponly flag not set
|_http-title: Login
|_http-server-header: Apache/2.4.53 (Debian)
No exact OS matches for host (If you know what OS is running on it, see https://nmap.org/submit/ ).

Network Distance: 3 hops
Service Info: OS: Linux; CPE: cpe:/o:linux:linux_kernel

TRACEROUTE (using port 53/tcp)
HOP RTT       ADDRESS
1   178.24 ms 192.168.128.1
2   ...
```

## Screenshots

![Nmap Full Port Scan](../../images/nmap-full-port-scan.png)

## Observations

- Only **two open TCP ports** out of the full range: `22/tcp` (SSH) and `80/tcp` (HTTP). All other 65,533 ports were closed.
- **SSH:** OpenSSH 8.2p1 on Ubuntu, with RSA, ECDSA, and ED25519 host keys presented.
- **HTTP:** Apache httpd 2.4.53 on Debian. The `http-title` NSE script identified the page title as **"Login"**, indicating an authentication portal is the entry point on port 80.
- The `http-cookie-flags` script flagged that the `PHPSESSID` cookie does **not** have the `HttpOnly` flag set. This is a session-cookie hardening issue — without `HttpOnly`, the cookie is accessible to client-side JavaScript, increasing exposure to XSS-based session theft if an XSS vector is later found.
- Nmap could not find an exact OS match, but `Service Info` explicitly reports **Linux** (`cpe:/o:linux:linux_kernel`), consistent with the TTL observation from the recon phase.
- Traceroute shows the target is **3 hops** away, with the first hop at `192.168.128.1`.

## Common Mistakes

- Only scanning the default top-1000 ports and missing services on non-standard ports.
- Ignoring NSE script output (like `http-cookie-flags`) that surfaces low-effort, high-value findings without any manual testing.
- Not correlating OS fingerprint data with earlier recon observations (e.g., TTL).

## Notes

- Since port 80 exposes a "Login" titled page, the web application on port 80 became the primary focus for the next phase.
- SSH was noted but not targeted directly, as no credentials were available for it at this stage.

## Additional Context

> [!NOTE]
> This section contains supplementary information not directly derived from the lab session.

> [!TIP]
> The missing `HttpOnly` flag on a session cookie is a common finding worth noting even when not directly exploited — it is a relevant point in a findings/report writeup because it lowers the bar for session hijacking if an XSS vulnerability is later identified elsewhere in the application.

## References

- [Nmap Reference Guide](https://nmap.org/book/man.html)
- [OWASP: Testing for Cookies Attributes (HttpOnly)](https://owasp.org/www-project-web-security-testing-guide/)

## Key Takeaways

- Always scan the full port range (`-p-`) — relying on the default top-1000 ports can miss services.
- `-A` is convenient for early-stage enumeration but should be followed up with targeted scans/scripts for confirmation.
- Small NSE-flagged issues (like missing `HttpOnly`) are worth recording even if not the primary vulnerability path.
