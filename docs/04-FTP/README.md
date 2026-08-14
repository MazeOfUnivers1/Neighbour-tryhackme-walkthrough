# FTP

## Overview

> [!NOTE]
> No FTP service was found on the target during this engagement. The full port scan (`nmap -A -p-`, see [02-Enumeration](../02-Enumeration/README.md)) identified only `22/tcp` (SSH) and `80/tcp` (HTTP) as open — `21/tcp` was closed.

This section is kept for structural consistency across engagements and will be populated with real commands, output, and screenshots the next time FTP is in scope.

## Objectives

- Confirm whether an FTP service is present on the target before investing further effort.
- Maintain a consistent documentation structure across engagements, regardless of findings.

## Important Terminology

| Term | Definition |
|---|---|
| FTP | File Transfer Protocol, typically running on TCP port 21 (control channel) |
| Anonymous FTP | An FTP configuration allowing login without valid credentials, often using `anonymous` as the username |
| Passive/Active Mode | The two connection modes used for the FTP data transfer channel |

## Concepts Explained

Service presence should always be confirmed through a full port scan before dedicating time to protocol-specific enumeration. In this engagement, that check ruled out FTP entirely.

## Commands and Syntax

No FTP-specific commands were run. Presence was ruled out using the full port scan documented in [02-Enumeration](../02-Enumeration/README.md):

```bash
sudo nmap -A -p- 10.114.172.197
```

## Command Breakdown

See [02-Enumeration — Command Breakdown](../02-Enumeration/README.md#command-breakdown) for the full flag reference.

## Examples

Not applicable to this engagement — see [`cheatsheets/ftp.md`](../../cheatsheets/ftp.md) for general FTP command examples to use once the service is encountered.

## Screenshots

None for this section. See [02-Enumeration](../02-Enumeration/README.md) for the port scan screenshot confirming FTP was not present.

## Observations

- The full TCP port scan confirmed FTP (port 21) was **not open** on the target.

## Common Mistakes

- Assuming FTP is present, or absent, without confirming it via a full port scan.
- Spending time on protocol-specific enumeration before service presence is confirmed.

## Notes

- See [`cheatsheets/ftp.md`](../../cheatsheets/ftp.md) for general-purpose FTP reference commands.

## Additional Context

> [!NOTE]
> This section contains supplementary information not directly derived from the lab session.

FTP remains common on legacy systems, IoT devices, and internal file-sharing services. When present, anonymous login and cleartext credential transmission are typically the first things checked.

## References

- [`cheatsheets/ftp.md`](../../cheatsheets/ftp.md)

## Key Takeaways

- Confirm service presence with a full port scan before committing time to a service-specific phase.
- Keep the folder structure consistent across engagements, even when a phase yields no findings — it documents that the check was performed.
