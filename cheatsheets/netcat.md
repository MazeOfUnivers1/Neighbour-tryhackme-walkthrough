# Netcat Cheatsheet

> [!NOTE]
> Netcat was not used in this engagement. This is a general reference sheet for future use.

## Overview

`netcat` (`nc`) is a versatile networking utility for reading/writing data across TCP or UDP connections. Common uses include banner grabbing, port scanning, file transfer, and setting up listeners for reverse/bind shells.

## Common Syntax

```bash
nc [options] <target> <port>
```

## Useful Commands

| Command | Purpose |
|---|---|
| `nc -nv <target> <port>` | Connect to a port and grab a banner |
| `nc -lvnp <port>` | Start a listener on a port (attacker side) |
| `nc -nv <target> <port> < file` | Send a file to a listening `nc` instance |
| `nc -lvnp <port> > file` | Receive a file into `file` |
| `nc -zv <target> <start-port>-<end-port>` | Simple port scan |

## Important Options

| Option | Description |
|---|---|
| `-l` | Listen mode (act as a server) |
| `-v` | Verbose output |
| `-n` | Skip DNS resolution |
| `-p` | Local port to use |
| `-z` | Zero-I/O mode, used for scanning |
| `-e` | Execute a program on connection (not present in all `nc` builds; security-relevant) |

## Examples

```bash
# Set up a listener to catch a reverse shell
nc -lvnp 4444

# Banner grab a service
nc -nv 10.10.10.10 80
HEAD / HTTP/1.0
(press Enter twice)

# Quick port scan of a range
nc -zv 10.10.10.10 20-100

# Transfer a file (receiver)
nc -lvnp 4444 > received_file.txt
# Transfer a file (sender)
nc -nv 10.10.10.10 4444 < file_to_send.txt
```

## Common Mistakes

- Forgetting `-n` and letting slow DNS resolution stall scans/connections.
- Using `-z` for scanning without realizing it's much slower and less reliable than `nmap` for large ranges.
- Assuming all `nc` builds support `-e` (many modern distros ship a version without it for security reasons).

## References

- [`man nc`](https://man7.org/linux/man-pages/man1/nc.1.html)

## Key Takeaways

- Netcat is a general-purpose "Swiss army knife" for raw TCP/UDP interaction — useful for banner grabbing, listeners, and simple file transfer.
- For serious scanning, prefer `nmap`; use `nc -zv` only for quick ad-hoc checks.
- Always confirm which `nc` variant is installed (traditional vs. OpenBSD) — flag support (like `-e`) varies.
