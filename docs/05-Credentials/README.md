# Credentials

## Overview

This phase documents the credential pair discovered during the [Web Application Analysis](../03-Web/README.md) phase and how it was obtained.

## Objectives

- Record the source and method of credential discovery.
- Confirm the credential's validity in the next phase (Initial Access).

## Important Terminology

| Term | Definition |
|---|---|
| Credential Disclosure | Sensitive login information unintentionally exposed to a user |
| Source Code Review | Manually inspecting client-delivered code (HTML/JS/CSS) for hidden information |

## Concepts Explained

No cracking, brute-forcing, or guessing was involved. The credential pair was disclosed directly in an HTML comment left in the page source of the login page.

## Commands and Syntax

No commands were used to obtain these credentials — they were found via browser **View Page Source**, documented in [03-Web](../03-Web/README.md).

## Command Breakdown

Not applicable.

## Examples

**Purpose:** Document the discovered credential pair and its source.

**Source:** HTML comment in `view-source:http://10.114.172.197/`

**Disclosed text:**

```text
<!-- use guest:guest credentials until registration is fixed.  "admin" user account is off limits!!!!! -->
```

**Why it matters:** This single comment provides a working credential pair (`guest` / `guest`) and also names a second, higher-privilege account (`admin`) whose existence would otherwise be unknown.

## Screenshots

![Login Page Source — Guest Credentials Comment](../../images/login-page-source-guest-creds.png)

## Observations

| Field | Value |
|---|---|
| Username | `guest` |
| Password | `guest` |
| Source | HTML comment in page source of `/` (login page) |
| Referenced privileged account | `admin` (credentials not disclosed) |

## Common Mistakes

- Overlooking credentials embedded in comments because they don't appear in the rendered UI.
- Not testing "obvious"/weak-looking credentials like `guest:guest` — trivial credentials are still valid attack paths.

## Notes

- No credentials for the `admin` account were disclosed anywhere in the source. Access to `admin`-level data was later obtained through an access control flaw rather than a leaked password — see [07-Privilege-Escalation](../07-Privilege-Escalation/README.md).

## Additional Context

> [!NOTE]
> This section contains supplementary information not directly derived from the lab session.

> [!TIP]
> Credential discovery via source review costs nothing and should be a standard early step before attempting any brute-force or guessing approach, which is noisier and slower.

## References

- [03-Web](../03-Web/README.md)

## Key Takeaways

- Not all credential discovery requires cracking — reviewing exposed source code is often faster and quieter.
- A single disclosed low-privilege credential can be enough to unlock further exploitation (e.g., IDOR) even without ever obtaining admin credentials directly.
