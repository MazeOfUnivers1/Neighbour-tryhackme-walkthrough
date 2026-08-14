# Linux Enumeration Cheatsheet

> [!NOTE]
> No local/SSH access to the target's Linux host was obtained in this engagement — access was limited to the web application layer via IDOR (see [07-Privilege-Escalation](../docs/07-Privilege-Escalation/README.md)). This is a general reference sheet for future use once shell access is obtained.

## Overview

Once shell access to a Linux host is obtained, systematic enumeration of the system is used to identify privilege escalation paths, misconfigurations, and sensitive data.

## Common Syntax

```bash
<command> [options]
```

## Useful Commands

| Command | Purpose |
|---|---|
| `whoami && id` | Confirm current user and group memberships |
| `uname -a` | Kernel version and architecture |
| `cat /etc/os-release` | OS/distribution details |
| `sudo -l` | List commands the current user can run with `sudo` |
| `find / -perm -4000 -type f 2>/dev/null` | Find SUID binaries |
| `find / -writable -type d 2>/dev/null` | Find world-writable directories |
| `crontab -l` | List current user's scheduled cron jobs |
| `cat /etc/crontab` | View system-wide cron jobs |
| `netstat -tulpn` / `ss -tulpn` | List listening ports/services |
| `ps aux` | List running processes |
| `env` | Show environment variables |
| `history` | Review command history for leaked credentials |

## Important Options

| Option | Description |
|---|---|
| `-perm -4000` | Match files with the SUID bit set |
| `-writable` | Match writable files/directories for current user |
| `2>/dev/null` | Suppress permission-denied error noise |
| `-l` (sudo) | List allowed sudo commands |
| `-l` (crontab) | List cron jobs for current user |

## Examples

```bash
# Quick triage
whoami; id; uname -a; sudo -l

# Look for SUID binaries
find / -perm -4000 -type f 2>/dev/null

# Search for readable sensitive files
find / -name "*.conf" -readable 2>/dev/null

# Search for credentials in config/history files
grep -ri "password" /etc/*.conf ~/.bash_history 2>/dev/null
```

## Common Mistakes

- Not redirecting `stderr` (`2>/dev/null`), producing noisy output that hides real findings.
- Skipping `sudo -l` — one of the fastest, highest-yield escalation checks.
- Overlooking cron jobs run by root that call world-writable scripts.

## References

- [GTFOBins](https://gtfobins.github.io/) — reference for abusing binaries with special permissions
- [HackTricks — Linux Privilege Escalation](https://book.hacktricks.xyz/linux-hardening/privilege-escalation)

## Key Takeaways

- Start enumeration with cheap, high-signal checks: `id`, `sudo -l`, SUID binaries, and cron jobs.
- Automated enumeration scripts (e.g., LinPEAS) can speed this up, but manual understanding of *why* a finding matters is essential.
- Always cross-reference SUID/sudo findings against GTFOBins before attempting exploitation.
