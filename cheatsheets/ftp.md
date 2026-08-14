# FTP Cheatsheet

> [!NOTE]
> FTP was not present on the target in this engagement (see [04-FTP](../docs/04-FTP/README.md)). This is a general reference sheet for future use.

## Overview

FTP (File Transfer Protocol) is a legacy protocol for transferring files, typically running on TCP port 21 (control channel) with a separate data channel (active or passive mode).

## Common Syntax

```bash
ftp <target>
```

## Useful Commands

| Command | Purpose |
|---|---|
| `ftp <target>` | Connect to an FTP server interactively |
| `nmap -p 21 -sV <target>` | Identify FTP service/version |
| `nmap --script ftp-anon -p 21 <target>` | Check for anonymous login support |
| `wget -m ftp://user:pass@target/` | Mirror/download an entire FTP directory |
| `lftp <target>` | Feature-rich FTP client with scripting support |

## Important Options

| Command (inside `ftp` session) | Description |
|---|---|
| `ls` | List files in current remote directory |
| `get <file>` | Download a file |
| `put <file>` | Upload a file |
| `binary` | Switch transfer mode to binary (important for non-text files) |
| `passive` | Toggle passive mode |
| `bye` / `quit` | Close the session |

## Examples

```bash
# Check version and anonymous login support
nmap -p 21 -sV --script ftp-anon 21.tcp.target.com

# Manual anonymous login attempt
ftp target.com
# Username: anonymous
# Password: anonymous (or any email-like string)

# Recursive download of an anonymous FTP share
wget -m --no-passive ftp://anonymous:anonymous@target.com/
```

## Common Mistakes

- Forgetting to switch to `binary` mode before transferring non-text files, which can corrupt them.
- Not testing anonymous login, which is still common on misconfigured servers.
- Overlooking that FTP transmits credentials in cleartext — never reuse sensitive credentials over plain FTP.

## References

- [`man ftp`](https://man7.org/linux/man-pages/man1/ftp.1.html)

## Key Takeaways

- Always test anonymous login (`anonymous`/`anonymous` or blank password) before attempting credential guessing.
- FTP is unencrypted by default — treat any captured credentials as compromised for cleartext transmission risk.
- `nmap --script ftp-anon` is a fast way to check anonymous access without a manual session.
