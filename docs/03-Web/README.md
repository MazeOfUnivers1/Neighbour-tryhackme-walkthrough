# Web Application Analysis

## Overview

With port 80 identified as hosting a "Login" page, the web application was reviewed manually in-browser, including inspection of the rendered page and its raw HTML source.

## Objectives

- Identify the application's authentication mechanism and available entry points.
- Review client-side source code for information disclosure.
- Determine whether any credentials or hints are exposed to unauthenticated users.

## Important Terminology

| Term | Definition |
|---|---|
| View Source | Browser feature exposing the raw HTML delivered to the client |
| Information Disclosure | Unintentional exposure of sensitive data (credentials, comments, internal notes) to users |
| POST form | An HTML form that submits data via the HTTP POST method |

## Concepts Explained

Reviewing a page's rendered output only shows what is visually presented. The underlying HTML source can contain additional information not rendered on screen — such as HTML comments — which developers sometimes forget to remove before deployment. This is a common and low-effort source of information disclosure.

## Commands and Syntax

No terminal commands were used in this phase. The browser's built-in **View Page Source** feature was used, accessible via:

```text
view-source:http://10.114.172.197/
```

## Command Breakdown

| Component | Description |
|---|---|
| `view-source:` | Browser URI scheme prefix that renders the raw HTML instead of executing/rendering it |
| `http://10.114.172.197/` | Target application URL |

## Examples

**Purpose:** Identify the login mechanism and check for information disclosure in the page source.

**Explanation:** Navigated to the root of the web application, observed a login form, then reviewed the page source directly.

**Why it was used:** The `nmap` scan identified the page title as "Login," making this the logical next step to understand the application's structure before attempting any authentication.

**Observed result (rendered page):** A login form with **Username** and **Password** fields, a **Login** button, and text stating: *"Don't have an account? Use the guest account! (Ctrl+U)"* — a UI hint pointing toward viewing the source (`Ctrl+U` is the browser shortcut for View Source).

**Observed result (page source):**

```html
<form action="/index.php" method="post">
    <div class="form-group">
        <label>Username</label>
        <input type="text" name="username" class="form-control " value="">
        <span class="invalid-feedback"></span>
    </div>
    <div class="form-group">
        <label>Password</label>
        <input type="password" name="password" class="form-control ">
        <span class="invalid-feedback"></span>
    </div>
    <div class="form-group">
        <input type="submit" class="btn btn-primary" value="Login">
    </div>
    <p>Don't have an account? Use the guest account! (<code>Ctrl+U</code>)</p>
    <!-- use guest:guest credentials until registration is fixed.  "admin" user account is off limits!!!!! -->
</form>
```

## Screenshots

![Login Page](../../images/login-page.png)

![Login Page Source — Guest Credentials Comment](../../images/login-page-source-guest-creds.png)

## Observations

- The login form submits via **POST** to `/index.php` with `username` and `password` fields.
- The rendered page explicitly hints at using `Ctrl+U` (View Source) to find a "guest account," which is an unusual and deliberate breadcrumb.
- The page source contains an **HTML comment** left in production: `use guest:guest credentials until registration is fixed. "admin" user account is off limits!!!!!`
- This single comment discloses:
  1. A valid credential pair (`guest:guest`).
  2. The existence of a privileged account named `admin`.
  3. An explicit (informal) statement that `admin` should not be accessed — which becomes directly relevant during the access-control testing phase.

## Common Mistakes

- Only reviewing the rendered page and skipping page source review.
- Dismissing UI text like "use Ctrl+U" as decorative rather than a literal instruction.
- Not documenting comments verbatim — paraphrasing can lose exact credential formatting.

## Notes

- The comment's mention of `admin` being "off limits" is a strong signal to test access control around that username once authenticated, since it implies the account exists and is reachable through the application's logic.

## Additional Context

> [!WARNING]
> This section contains supplementary information not directly derived from the lab session.

Leaving comments like this in production HTML is a well-known real-world issue. Automated content-discovery/source-review is a standard step in most web app testing methodologies (e.g., OWASP WSTG) precisely because developer comments frequently leak credentials, internal endpoint names, or TODOs describing unfinished security controls.

## References

- [OWASP Web Security Testing Guide — Information Gathering](https://owasp.org/www-project-web-security-testing-guide/)

## Key Takeaways

- Always inspect the raw page source, not just the rendered UI — comments are invisible in the browser view but fully present in the HTML.
- In-page hints (like "Ctrl+U") should be taken literally, not dismissed.
- A single leaked comment can hand over both credentials and a target username for further testing.
