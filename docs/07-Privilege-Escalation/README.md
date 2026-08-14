# Privilege Escalation (Application-Layer — IDOR)

## Overview

Building on the authenticated `guest` session from [06-Initial-Access](../06-Initial-Access/README.md), the `user` query parameter on the profile page was manipulated to reference the `admin` account named in the earlier HTML comment.

## Objectives

- Test whether the application enforces server-side authorization on the `user` parameter of `profile.php`.
- Attempt to access the `admin` profile referenced in the HTML comment found during [03-Web](../03-Web/README.md).

## Important Terminology

| Term | Definition |
|---|---|
| IDOR | Insecure Direct Object Reference — occurs when an application exposes a direct reference to an internal object (like a username or ID) and fails to verify the requesting user is authorized to access it |
| Horizontal Privilege Escalation | Accessing another account's data at the same intended privilege level |
| Vertical Privilege Escalation | Accessing functionality/data intended for a higher-privileged role |
| Broken Access Control | OWASP Top 10 category covering failures to properly enforce what authenticated users are allowed to do |

## Concepts Explained

The application identified which profile to display purely from the `user` query parameter, without verifying that the currently authenticated session (`guest`) was authorized to view the requested profile (`admin`). Since `admin` represents a higher-privileged account, this specific case functions as **vertical privilege escalation via IDOR**: a low-privileged authenticated user gained access to a higher-privileged user's data by directly referencing it.

## Commands and Syntax

No terminal commands were used — the exploitation step was a direct URL edit in the browser address bar while authenticated as `guest`.

```text
http://10.114.172.197/profile.php?user=admin
```

## Command Breakdown

| Component | Description |
|---|---|
| `profile.php` | Application endpoint that renders profile data |
| `?user=admin` | Query parameter manually changed from `guest` to `admin` |

## Examples

**Purpose:** Determine whether the application enforces access control on the `user` parameter or trusts it implicitly.

**Explanation:** While authenticated as `guest`, the URL `profile.php?user=guest` was manually edited to `profile.php?user=admin` and loaded in the browser.

**Why it was used:** The HTML comment from [03-Web](../03-Web/README.md) explicitly named `admin` as an account that was "off limits," and the profile page's own text hinted at not "peeping" other profiles — both signals pointing directly at this parameter as the thing to test.

**Observed result:**

```text
Hi, admin. Welcome to your site. The flag is: flag{66be95c478473d91a5358f2440c7af1f}
```

## Screenshots

![Admin Profile via IDOR](../../images/profile-admin-idor-flag.png)

## Observations

- Changing only the `user` query parameter — with no additional authentication, token, or authorization check — was sufficient to load the `admin` profile while still authenticated as `guest`.
- The application returned admin-specific content, including a flag value, directly in the page response.
- This confirms the application performs **no server-side ownership/authorization check** on the `user` parameter; it trusts the client-supplied value completely.
- This is a textbook **IDOR / Broken Access Control** finding: the only "protection" in place was the social/informal warning left in the HTML comment ("admin is off limits"), which has no actual enforcement value.

## Common Mistakes

- Assuming an application enforces access control just because a user is logged in — authentication and authorization are separate concerns.
- Stopping testing after confirming a parameter exists, instead of testing what happens when its value is changed to something the current user shouldn't see.
- Not testing "off limits" warnings left by developers — informal warnings are not access controls.

## Notes

- No `admin` credentials were ever discovered or used. Access was gained purely through parameter manipulation on an already-authenticated low-privilege session — the core characteristic of an IDOR finding.

## Additional Context

> [!IMPORTANT]
> This section contains supplementary information not directly derived from the lab session.

IDOR vulnerabilities are consistently ranked among the most common web application findings and fall under **OWASP Top 10 — A01:2021 Broken Access Control**. Standard remediation includes:

- Enforcing server-side checks that the authenticated session's user matches (or is authorized for) the requested object/user ID.
- Avoiding the use of predictable, guessable, or directly user-suppliable identifiers for sensitive lookups without an accompanying authorization check.
- Applying the principle of least privilege and denying by default, rather than relying on obscurity or informal warnings.

## References

- [OWASP Top 10 — A01:2021 Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/)
- [OWASP: Insecure Direct Object Reference Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html)

## Key Takeaways

- IDOR findings often require no tooling at all — just methodical parameter manipulation on an already-authenticated session.
- Comments or UI text warning users away from certain values are a strong signal to test those exact values.
- A low-privilege foothold combined with a missing authorization check can be enough to reach fully privileged data — always test the boundary between "authenticated" and "authorized."
