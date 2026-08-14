# Privilege Escalation Cheatsheet

> [!NOTE]
> This engagement's actual privilege escalation finding was an **application-layer IDOR**, documented in [07-Privilege-Escalation](../docs/07-Privilege-Escalation/README.md). This cheatsheet is a general reference covering both application-layer and OS-layer escalation concepts for future use.

## Overview

Privilege escalation is the process of gaining a higher level of access than initially granted — either **horizontally** (another account at the same level) or **vertically** (a higher-privileged account/role).

## Common Syntax

Varies by escalation vector — see categories below.

## Useful Commands

| Category | Check | Purpose |
|---|---|---|
| Application (IDOR) | Modify object identifiers in URLs/parameters (e.g., `user=`, `id=`) | Test if server-side authorization is enforced |
| OS (Linux) | `sudo -l` | List sudo permissions |
| OS (Linux) | `find / -perm -4000 2>/dev/null` | Find SUID binaries |
| OS (Linux) | `crontab -l`, `cat /etc/crontab` | Review scheduled tasks for exploitable scripts |
| OS (Windows) | `whoami /priv` | List current user privileges |
| OS (Windows) | `systeminfo` | Identify missing patches for known exploits |

## Important Concepts

| Term | Description |
|---|---|
| Horizontal Privilege Escalation | Accessing another user's data/account at the same permission level |
| Vertical Privilege Escalation | Gaining access to a higher-privileged role (e.g., guest → admin) |
| IDOR | Direct reference to an object without proper authorization checks |
| SUID Binary | Executable that runs with the file owner's permissions rather than the executing user's |
| Kernel Exploit | Exploiting a vulnerability in the OS kernel to gain elevated privileges |

## Examples

```text
# Application-layer (IDOR) — this engagement's actual vector
http://target/profile.php?user=guest   →  http://target/profile.php?user=admin

# OS-layer (Linux) — general reference
sudo -l
find / -perm -4000 -type f 2>/dev/null
```

## Common Mistakes

- Focusing only on OS-level escalation techniques while overlooking application-layer authorization flaws like IDOR.
- Not testing whether a low-privileged, authenticated session can simply be pointed at a different object/user identifier.
- Assuming informal warnings (e.g., a comment saying an account is "off limits") represent actual enforced access control.

## References

- [OWASP Top 10 — A01:2021 Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/)
- [GTFOBins](https://gtfobins.github.io/)
- [HackTricks — Privilege Escalation](https://book.hacktricks.xyz/)

## Key Takeaways

- Privilege escalation isn't limited to the OS layer — application logic flaws like IDOR are a common and often simpler escalation path.
- Always test the boundary between "authenticated" and "authorized" at the application layer before assuming deeper OS access is required.
- Document exactly which parameter/identifier was manipulated and what authorization check (if any) was bypassed.
