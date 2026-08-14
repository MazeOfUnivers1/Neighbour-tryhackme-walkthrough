# Web Application Pentest Lab Notes — IDOR & Broken Access Control

> A personal cybersecurity knowledge base documenting reconnaissance, enumeration, and exploitation methodology against a lab target, focused on Broken Access Control (IDOR).

![Category](https://img.shields.io/badge/category-Web%20Application%20Security-blue)
![Focus](https://img.shields.io/badge/focus-IDOR%20%2F%20Broken%20Access%20Control-red)
![Status](https://img.shields.io/badge/status-Active-brightgreen)
![License](https://img.shields.io/badge/license-MIT-lightgrey)
![Made with](https://img.shields.io/badge/made%20with-Markdown-informational)

---

## Table of Contents

- [About This Repository](#about-this-repository)
- [Repository Structure](#repository-structure)
- [Learning Objectives](#learning-objectives)
- [Topics Covered](#topics-covered)
- [Navigation](#navigation)
- [Tools Used](#tools-used)
- [Repository Statistics](#repository-statistics)
- [License](#license)
- [Acknowledgements](#acknowledgements)
- [Future Improvements](#future-improvements)

---

## About This Repository

This repository is **not a walkthrough or write-up of a specific challenge**. It is a structured **knowledge base** built from my own lab notes, screenshots, and terminal output while practicing web application penetration testing methodology.

> [!IMPORTANT]
> All commands, output, and screenshots documented here are things I actually ran and observed. Sections that add outside context are explicitly labeled **Additional Context** and are clearly separated from my own findings.

The lab target used throughout this repository is a private-range host (`10.114.172.197`) running a Debian-based Linux system with an Apache/PHP login application. The methodology follows a standard recon → enumeration → web analysis → credential discovery → access → escalation flow.

---

## Repository Structure

```
.
├── README.md
├── LICENSE
├── .gitignore
│
├── docs/
│   ├── 01-Recon/
│   ├── 02-Enumeration/
│   ├── 03-Web/
│   ├── 04-FTP/
│   ├── 05-Credentials/
│   ├── 06-Initial-Access/
│   └── 07-Privilege-Escalation/
│
├── cheatsheets/
│   ├── nmap.md
│   ├── ffuf.md
│   ├── ftp.md
│   ├── hashcat.md
│   ├── netcat.md
│   ├── linux-enumeration.md
│   ├── privilege-escalation.md
│   └── reverse-shells.md
│
├── images/
│
└── resources/
```

---

## Learning Objectives

- Practice a repeatable, methodical recon-to-access workflow against a web application.
- Build fluency reading and interpreting `nmap` service/version scan output.
- Recognize how client-visible source code (HTML comments, hidden fields) can leak sensitive information.
- Understand and identify **Insecure Direct Object Reference (IDOR)** vulnerabilities in real application behavior.
- Document findings in a way that is reproducible and professional.

---

## Topics Covered

| Area | Description |
|---|---|
| Network Reconnaissance | Host discovery and reachability testing |
| Service Enumeration | Full TCP port/service/version scanning with `nmap` |
| Web Application Analysis | Reviewing rendered pages and page source for information disclosure |
| Credential Discovery | Identifying leaked credentials in HTML comments |
| Initial Access | Authenticating to a web application using discovered credentials |
| Broken Access Control | Exploiting an IDOR to access another user's data (privilege escalation at the application layer) |

---

## Navigation

| Section | Description |
|---|---|
| [01 - Recon](docs/01-Recon/README.md) | Host discovery / connectivity testing |
| [02 - Enumeration](docs/02-Enumeration/README.md) | Full port and service/version scanning |
| [03 - Web](docs/03-Web/README.md) | Web application review and source code analysis |
| [04 - FTP](docs/04-FTP/README.md) | FTP-related notes (not encountered in this engagement) |
| [05 - Credentials](docs/05-Credentials/README.md) | Credential discovery |
| [06 - Initial Access](docs/06-Initial-Access/README.md) | Authenticating as a low-privilege user |
| [07 - Privilege Escalation](docs/07-Privilege-Escalation/README.md) | IDOR exploitation to access admin-level data |
| [Cheatsheets](cheatsheets/) | Quick-reference command sheets |

---

## Tools Used

| Tool | Purpose |
|---|---|
| `ping` | Host reachability / connectivity check |
| `nmap` | Port scanning, service and version detection, OS fingerprinting |
| Firefox (View Source) | Client-side source code inspection |
| Browser URL/query manipulation | IDOR testing |

---

## Repository Statistics

| Metric | Count |
|---|---|
| Documented Phases | 7 |
| Cheatsheets | 8 |
| Screenshots | 6 |
| Vulnerability Classes Documented | 1 (IDOR / Broken Access Control) |

---

## License

This repository is licensed under the [MIT License](LICENSE).

---

## Acknowledgements

- Notes and screenshots are from a personal, self-hosted/private lab environment.
- Cheatsheet reference material draws on publicly documented tool usage (see each cheatsheet's **References** section).

---

## Future Improvements

- [ ] Add FTP enumeration notes once encountered in a future lab.
- [ ] Expand privilege escalation docs with OS-level (Linux) escalation notes.
- [ ] Add a cheatsheet for Burp Suite / proxy-based testing.
- [ ] Add automated recon script references once tooling is finalized.
