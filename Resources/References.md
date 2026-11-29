# References & Further Reading

A curated reading list for studying Windows and Linux privilege escalation, operating-system security boundaries, and defensive hardening.

> **Use and attribution:** These links point to third-party documentation and learning resources. This repository does not claim ownership of them. Review each source's license and terms before reproducing its text, screenshots, diagrams, or course material in your own documentation. Add an access date and a short note when you rely on a source.

---

## Windows

| Resource | What it is useful for | Link |
|---|---|---|
| Microsoft Learn: Windows security | Windows security architecture, accounts, authentication, authorization, and security controls | https://learn.microsoft.com/en-us/windows/security/ |
| Microsoft Learn: User Account Control | Understanding elevation prompts and administrative-token behavior | https://learn.microsoft.com/en-us/windows/security/application-security/application-control/user-account-control/ |
| Microsoft Learn: Access control | Security identifiers, access tokens, security descriptors, and access-control concepts | https://learn.microsoft.com/en-us/windows/win32/secauthz/access-control |
| Microsoft Sysinternals | Official utilities for inspecting processes, autoruns, handles, and system activity | https://learn.microsoft.com/en-us/sysinternals/ |
| MITRE ATT&CK: Windows | Adversary techniques relevant to Windows environments | https://attack.mitre.org/matrices/enterprise/windows/ |
| LOLBAS | Research catalog of legitimate Windows binaries, scripts, and libraries that may be abused | https://lolbas-project.github.io/ |
| Windows Exploit Suggester - NG | Compares Windows system information with known vulnerability data; validate findings independently | https://github.com/bitsadmin/wesng |

## Linux

| Resource | What it is useful for | Link |
|---|---|---|
| Linux man-pages | Reference for Linux system calls and user-space interfaces | https://man7.org/linux/man-pages/ |
| sudo documentation | Sudo configuration, policy, and command behavior | https://www.sudo.ws/docs/ |
| Linux kernel documentation | Kernel architecture, security features, and configuration | https://docs.kernel.org/ |
| GTFOBins | Research catalog of Unix binaries that may be abused in misconfigured environments | https://gtfobins.github.io/ |
| MITRE ATT&CK: Linux | Adversary techniques relevant to Linux environments | https://attack.mitre.org/matrices/enterprise/linux/ |
| Linux capabilities | Background on the Linux capability model | https://man7.org/linux/man-pages/man7/capabilities.7.html |
| Lynis | Linux/Unix security auditing and hardening checks | https://cisofy.com/lynis/ |

## Cross-platform security references

| Resource | What it is useful for | Link |
|---|---|---|
| MITRE ATT&CK | Knowledge base of adversary tactics and techniques | https://attack.mitre.org/ |
| MITRE CVE | Identifiers and descriptions for publicly disclosed vulnerabilities | https://www.cve.org/ |
| NIST National Vulnerability Database | CVE enrichment, severity information, and vulnerability references | https://nvd.nist.gov/ |
| CVSS | Vulnerability severity scoring specifications and guidance | https://www.first.org/cvss/ |
| OWASP Cheat Sheet Series | Practical application-security guidance | https://cheatsheetseries.owasp.org/ |

---

## Source tracking template

When a source informs your documentation, record it here:

| Field | Details |
|---|---|
| Title | Resource title |
| Author / organization | Author or publisher |
| URL | Direct source URL |
| Accessed | YYYY-MM-DD |
| Used for | Topic, section, or page numbers |
| Notes | Your own summary |

## Maintenance guidelines

- Prefer vendor documentation, project documentation, standards bodies, and original research.
- Verify that a resource is maintained before relying on it.
- Record the source used for commands, claims, screenshots, and diagrams.
- Distinguish your own analysis from material summarized from another author.
- Do not include sources you have not reviewed.
