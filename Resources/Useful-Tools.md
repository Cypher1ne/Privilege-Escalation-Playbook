# Useful Tools

A categorized index of tools that can support Windows and Linux privilege-escalation assessment, system enumeration, vulnerability research, and defensive validation.

> **Important:** A tool can identify clues, not prove exploitability by itself. Verify findings manually, understand the target environment, and use tools only on systems you own or are explicitly authorized to assess.

---

## Windows

| Tool | Primary use | Assessment context | Official source |
|---|---|---|---|
| Sysinternals Suite | Process, service, autorun, handle, and system inspection | Review running processes, persistence locations, and configuration | https://learn.microsoft.com/en-us/sysinternals/ |
| AccessChk | Inspect effective permissions on files, directories, registry keys, and services | Identify potentially excessive access rights | https://learn.microsoft.com/en-us/sysinternals/downloads/accesschk |
| Autoruns | Review programs and components configured to start automatically | Audit startup and persistence configuration | https://learn.microsoft.com/en-us/sysinternals/downloads/autoruns |
| Process Explorer | Inspect processes, loaded modules, handles, and process context | Investigate process behavior and execution context | https://learn.microsoft.com/en-us/sysinternals/downloads/process-explorer |
| Process Monitor | Capture filesystem, registry, process, and thread activity | Troubleshoot and investigate application behavior | https://learn.microsoft.com/en-us/sysinternals/downloads/procmon |
| Windows Exploit Suggester - NG | Compare collected system information with vulnerability data | Prioritize possible missing-patch exposure for manual validation | https://github.com/bitsadmin/wesng |
| PowerShell | Native Windows administration and system inspection | Query users, groups, services, scheduled tasks, and configuration | https://learn.microsoft.com/en-us/powershell/ |

## Linux

| Tool | Primary use | Assessment context | Official source |
|---|---|---|---|
| LinPEAS | Automated Linux local-enumeration checks | Gather leads about permissions, services, and configuration | https://github.com/peass-ng/PEASS-ng |
| Linux Exploit Suggester | Compare kernel information with known vulnerability references | Identify possible kernel vulnerability leads for validation | https://github.com/mzet-/linux-exploit-suggester |
| pspy | Observe processes without requiring root privileges | Review scheduled or periodically executed processes | https://github.com/DominicBreuker/pspy |
| find | Search filesystems by ownership, permissions, name, and other attributes | Locate files and inspect permission-related exposure | https://man7.org/linux/man-pages/man1/find.1.html |
| getcap | Display file capabilities | Review binaries with assigned Linux capabilities | https://man7.org/linux/man-pages/man8/getcap.8.html |
| sudo | Execute commands according to sudo policy | Review delegated administrative permissions and policy | https://www.sudo.ws/docs/ |
| systemctl | Inspect and manage systemd units | Review service configuration and execution context | https://www.freedesktop.org/software/systemd/man/latest/systemctl.html |

## Cross-platform research and validation

| Tool / resource | Primary use | Official source |
|---|---|---|
| MITRE ATT&CK | Map observed behavior to adversary tactics and techniques | https://attack.mitre.org/ |
| Nmap | Network discovery and service enumeration | https://nmap.org/ |
| Wireshark | Network protocol analysis | https://www.wireshark.org/ |
| NIST NVD | Research publicly disclosed vulnerabilities | https://nvd.nist.gov/ |
| CVE Program | Look up vulnerability identifiers and records | https://www.cve.org/ |

---

## Suggested assessment workflow

1. **Establish scope and authorization.** Confirm permitted hosts, accounts, testing windows, and rules of engagement.
2. **Collect system context.** Record OS version, architecture, current identity, group membership, and security controls.
3. **Enumerate methodically.** Review permissions, services, scheduled tasks, installed software, and relevant configuration.
4. **Validate leads.** Confirm whether a suspected weakness is reachable and exploitable in the authorized test environment.
5. **Assess impact.** Explain the privilege boundary crossed and the access gained without overstating the result.
6. **Document evidence.** Record commands, sanitized output, timestamps, affected configuration, and reproducible steps.
7. **Recommend remediation.** Suggest least-privilege changes, patching, configuration corrections, and monitoring.
8. **Clean up.** Remove test artifacts and restore changes where required by the rules of engagement.

## Tool documentation template

When adding a tool you have personally tested, document it consistently:

- **Tool:** Name and version
- **Platform:** Windows / Linux / Cross-platform
- **Purpose:** What question does it help answer?
- **Usage:** Relevant command or feature, with safe example syntax
- **Output interpretation:** What matters in the result?
- **Limitations:** False positives, prerequisites, and blind spots
- **Reference:** Official documentation or project repository

## Notes

- Keep tool versions and command examples current.
- Prefer official documentation for installation and syntax.
- Do not upload collected credentials, hashes, private keys, tokens, or unredacted sensitive output.
- Treat automated enumeration output as leads for manual analysis, not as final findings.
