# FFUF Cheatsheet

> [!NOTE]
> `ffuf` was not used in this engagement. This is a general reference sheet for future use.

## Overview

`ffuf` (Fuzz Faster U Fool) is a fast web fuzzer used for content/directory discovery, virtual host discovery, and parameter fuzzing.

## Common Syntax

```bash
ffuf -w <wordlist> -u <url-with-FUZZ-keyword> [options]
```

## Useful Commands

| Command | Purpose |
|---|---|
| `ffuf -w wordlist.txt -u http://target/FUZZ` | Directory/file discovery |
| `ffuf -w wordlist.txt -u http://FUZZ.target.com` | Virtual host / subdomain discovery |
| `ffuf -w wordlist.txt -u http://target/page?param=FUZZ` | Parameter value fuzzing |
| `ffuf -w wordlist.txt -u http://target/FUZZ -e .php,.html,.txt` | Extension fuzzing |
| `ffuf -w wordlist.txt -u http://target/FUZZ -fc 404` | Filter out responses by status code |
| `ffuf -w wordlist.txt -u http://target/FUZZ -fs 1234` | Filter out responses by response size |

## Important Options

| Option | Description |
|---|---|
| `-w` | Wordlist path (`path:FUZZ` syntax to name the keyword) |
| `-u` | Target URL, must contain `FUZZ` keyword |
| `-e` | Extensions to append during fuzzing |
| `-fc` | Filter/hide responses with given status code(s) |
| `-fs` | Filter/hide responses with given size |
| `-mc` | Match only responses with given status code(s) |
| `-t` | Number of concurrent threads |
| `-H` | Add a custom header (e.g., cookies, auth tokens) |
| `-recursion` | Recurse into discovered directories |

## Examples

```bash
# Basic directory brute force
ffuf -w /usr/share/wordlists/dirb/common.txt -u http://target.local/FUZZ

# Include common extensions
ffuf -w wordlist.txt -u http://target.local/FUZZ -e .php,.txt,.bak

# Filter noisy 404s
ffuf -w wordlist.txt -u http://target.local/FUZZ -fc 404

# Authenticated fuzzing with a session cookie
ffuf -w wordlist.txt -u http://target.local/FUZZ -H "Cookie: PHPSESSID=abc123"
```

## Common Mistakes

- Not filtering out false-positive responses (soft 404s that return HTTP 200).
- Using a wordlist that doesn't match the target's tech stack (e.g., generic wordlist against a known CMS).
- Fuzzing without rate limiting on production or sensitive targets.

## References

- [ffuf GitHub Repository](https://github.com/ffuf/ffuf)

## Key Takeaways

- Always baseline normal 404 behavior first, then use `-fc`/`-fs` to filter noise.
- `ffuf` is not limited to directories — it's equally useful for vhost and parameter fuzzing.
- Combine with `-H` to fuzz authenticated areas of an application.
