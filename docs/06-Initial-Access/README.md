# Initial Access

## Overview

Using the credentials discovered in [05-Credentials](../05-Credentials/README.md), the login form was used to authenticate to the web application as the `guest` user.

## Objectives

- Authenticate to the application using the disclosed `guest:guest` credentials.
- Observe how the application identifies and displays the logged-in user.
- Identify the URL/parameter structure used to reference user profiles.

## Important Terminology

| Term | Definition |
|---|---|
| Session | Server-side state that tracks an authenticated user across requests |
| Query Parameter | Data passed in a URL after `?`, e.g. `?user=guest` |
| Profile Page | An application page that displays data specific to a given user |

## Concepts Explained

After successful authentication, the application redirected to a profile page referencing the logged-in user by name in the URL: `profile.php?user=guest`. This URL structure — a user identifier passed directly as a query parameter — is a pattern worth noting for the next phase, since it determines *how* the application decides which user's data to display.

## Commands and Syntax

No terminal commands were used. Authentication was performed through the browser login form documented in [03-Web](../03-Web/README.md), using:

```text
Username: guest
Password: guest
```

## Command Breakdown

Not applicable — form-based browser login.

## Examples

**Purpose:** Confirm the disclosed credentials are valid and gain authenticated access to the application.

**Explanation:** Submitted `guest` / `guest` into the login form at `http://10.114.172.197/`.

**Why it was used:** These were the only credentials disclosed at this point in the engagement (see [05-Credentials](../05-Credentials/README.md)).

**Observed result:** Successful login, redirected to:

```text
http://10.114.172.197/profile.php?user=guest
```

Page content:

```text
Hi, guest. Welcome to our site. Try not to peep your neighbor's profile.
```

## Screenshots

![Guest Profile — Authenticated as guest](../../images/profile-guest-idor.png)

## Observations

- The `guest:guest` credentials were valid, confirming the information disclosed in the HTML comment.
- The resulting URL, `profile.php?user=guest`, shows the profile page takes a `user` parameter directly reflecting the logged-in username.
- The page's own text — *"Try not to peep your neighbor's profile"* — is a direct, in-application hint that manipulating the `user` parameter to view another profile is both possible and intended to be explored.
- This is a strong signal of a potential **Insecure Direct Object Reference (IDOR)**, since the object (profile data) appears to be selected purely from a client-supplied parameter.

## Common Mistakes

- Not testing simple/obvious credentials because they seem "too easy."
- Ignoring in-application text/hints that point directly at testable behavior.
- Failing to note URL/parameter structure immediately after login, which is often the first clue toward access-control issues.

## Notes

- The `user` parameter and the page's own wording set up the test performed in [07-Privilege-Escalation](../07-Privilege-Escalation/README.md).

## Additional Context

> [!NOTE]
> This section contains supplementary information not directly derived from the lab session.

Applications that expose an internal identifier (username, numeric ID, etc.) directly in a URL parameter — without server-side verification that the requesting user is authorized to view that specific object — are vulnerable to IDOR. This is cataloged under **OWASP Top 10 — A01:2021 Broken Access Control**.

## References

- [OWASP Top 10 — A01:2021 Broken Access Control](https://owasp.org/Top10/A01_2021-Broken_Access_Control/)

## Key Takeaways

- Successful low-privilege authentication is often not the end goal — it's a foothold to explore the application's authorization logic.
- Pay close attention to URL/query parameters immediately after login; they frequently reveal how the application identifies "which user" data belongs to.
- In-application text can be a deliberate (or accidental) hint pointing at exploitable behavior.
