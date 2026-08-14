# Nmap Cheatsheet

> [!NOTE]
> This is a general reference sheet. Only the command marked in [02-Enumeration](../docs/02-Enumeration/README.md) reflects actual output from this engagement — everything else here is standard tool reference.

## Overview

`nmap` (Network Mapper) is used for host discovery, port scanning, service/version detection, OS fingerprinting, and scripted enumeration via the Nmap Scripting Engine (NSE).

## Common Syntax

```bash
nmap [scan type] [options] <target>
```

## Useful Commands

| Command | Purpose |
|---|---|
| `nmap -sn <target>` | Ping scan / host discovery only, no port scan |
| `nmap <target>` | Default scan of top 1000 TCP ports |
| `nmap -p- <target>` | Scan all 65535 TCP ports |
| `nmap -sV <target>` | Service/version detection |
| `nmap -sC <target>` | Run default NSE scripts |
| `nmap -A <target>` | Aggressive scan: OS detection + version detection + scripts + traceroute |
| `nmap -O <target>` | OS detection only |
| `nmap -sU <target>` | UDP scan |
| `nmap -Pn <target>` | Skip host discovery (treat host as online) |
| `nmap -T4 <target>` | Set timing template (0=slowest/stealthiest, 5=fastest) |
| `nmap --script=<script-name> <target>` | Run a specific NSE script |
| `nmap -oN out.txt <target>` | Save output in normal format |
| `nmap -oA out <target>` | Save output in all formats (normal, XML, grepable) |

## Important Options

| Option | Description |
|---|---|
| `-A` | Aggressive scan |
| `-Pn` | Skip host discovery |
| `-p-` | Scan all ports |
| `-p <ports>` | Scan specific ports, e.g. `-p 80,443` |
| `-sV` | Version detection |
| `-sC` | Default script scan |
| `-O` | OS detection |
| `-T<0-5>` | Timing template |
| `-oA <basename>` | Output in all formats |

## Examples

```bash
# Full port + service/version + script + OS scan
sudo nmap -A -p- 10.10.10.10

# Fast top-1000 scan
nmap -T4 10.10.10.10

# UDP scan of common ports
sudo nmap -sU --top-ports 20 10.10.10.10

# Scan with output saved
sudo nmap -A -p- -oA scan-results 10.10.10.10
```

## Common Mistakes

- Forgetting `-p-` and missing services on non-standard ports.
- Running `-A` without `sudo`, which limits OS detection and some scan types.
- Not saving output (`-oA`/`-oN`) for later reference.
- Treating a host as "down" just because ICMP is blocked — use `-Pn` to force scanning anyway.

## References

- [Nmap Official Reference Guide](https://nmap.org/book/man.html)

## Key Takeaways

- `-A -p-` is a strong starting point for full enumeration but can be slow on all 65535 ports.
- Always save scan output for documentation and later comparison.
- NSE script output (from `-sC`/`-A`) frequently surfaces useful findings (e.g., cookie flags, default pages) without extra manual effort.
