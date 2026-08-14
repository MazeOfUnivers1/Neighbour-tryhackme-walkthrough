# Hashcat Cheatsheet

> [!NOTE]
> Hashcat was not used in this engagement (no hashes were captured — access was gained via a disclosed plaintext credential and an IDOR). This is a general reference sheet for future use.

## Overview

`hashcat` is a GPU-accelerated password recovery tool used to crack captured password hashes using dictionary, mask, combinator, and rule-based attacks.

## Common Syntax

```bash
hashcat -m <hash-type> -a <attack-mode> <hashfile> <wordlist-or-mask>
```

## Useful Commands

| Command | Purpose |
|---|---|
| `hashcat -m 0 hash.txt wordlist.txt` | Dictionary attack against MD5 hashes |
| `hashcat -m 1000 hash.txt wordlist.txt` | Dictionary attack against NTLM hashes |
| `hashcat -m 1800 hash.txt wordlist.txt` | Dictionary attack against sha512crypt (Linux `/etc/shadow`) |
| `hashcat -a 3 -m 0 hash.txt ?a?a?a?a?a?a` | Brute-force/mask attack |
| `hashcat -a 0 -r rules/best64.rule hash.txt wordlist.txt` | Dictionary attack with rule mutations |
| `hashcat --show hash.txt` | Show already-cracked results |

## Important Options

| Option | Description |
|---|---|
| `-m` | Hash type (mode number, e.g. 0 = MD5, 1000 = NTLM) |
| `-a` | Attack mode (0 = dictionary, 3 = mask/brute-force, 6/7 = hybrid) |
| `-r` | Rule file to mutate wordlist entries |
| `-o` | Output file for cracked results |
| `--show` | Display cracked hashes from a previous run |
| `--force` | Force execution (bypass warnings, use cautiously) |

## Examples

```bash
# Identify hash type first (manually or with hashid/hash-identifier)
hashid hash.txt

# Dictionary attack against an MD5 hash list
hashcat -m 0 -a 0 hashes.txt rockyou.txt

# Dictionary + rule-based attack
hashcat -m 0 -a 0 -r rules/best64.rule hashes.txt rockyou.txt

# Mask attack for a known 6-digit numeric PIN
hashcat -m 0 -a 3 hashes.txt ?d?d?d?d?d?d
```

## Common Mistakes

- Using the wrong `-m` mode for the hash type, which silently fails to crack anything.
- Not using rule files, missing common password mutations (capitalization, trailing digits).
- Forgetting `--show` to view results from a session that already completed.

## References

- [Hashcat Official Wiki](https://hashcat.net/wiki/)
- [Hashcat Example Hashes (mode reference)](https://hashcat.net/wiki/doku.php?id=example_hashes)

## Key Takeaways

- Correct hash-mode identification is the single most important step before cracking.
- Combine dictionaries with rule files for significantly better results than raw wordlists alone.
- Mask attacks are efficient when the password format/pattern is partially known (e.g., PIN codes).
