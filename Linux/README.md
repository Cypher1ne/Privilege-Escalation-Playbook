# Linux Privilege Escalation
<div align="center">
  <img src="assets/Linux Privilege Escalation_ User to Root.png"
       width="100%"
       alt="CTF Writeups - Cybersecurity Portfolio">
</div>

A practical reference covering Linux host enumeration, common privilege-escalation vectors, and supporting tools. This guide is intended for learning and authorized security assessments.

## Document

| Detail | Information |
|---|---|
| Platform | Linux |
| Length | 18 pages |
| Format | PDF |
| Download | [`Linux-Privilege-Escalation.pdf`](./Linux-Privilege-Escalation.pdf) |

## What this guide covers

### 1. Enumeration Techniques for Linux
Gather information about the distribution, kernel, users, groups, running processes, network configuration, mounted filesystems, permissions, and security-relevant settings.

### 2. Automating Enumeration with Recognized Tools and Scripts
Use established Linux enumeration tools and scripts to identify potential weaknesses efficiently. Review the output manually and verify the relevant permissions and execution context.

### 3. Privilege Escalation via Kernel Exploitation
Assess whether the running kernel is affected by a known local privilege-escalation vulnerability. Confirm the exact kernel version, distribution patches, architecture, and exploit prerequisites before considering a finding applicable.

### 4. Privilege Escalation via Stored Passwords
Review accessible files, scripts, configuration artifacts, and other locations for improperly stored credentials. Protect discovered secrets and do not expose them in reports.

### 5. Privilege Escalation via Weak File Permissions
Identify files and directories with unsafe ownership or permissions, particularly those used by privileged processes or trusted execution paths.

### 6. Privilege Escalation via SSH Keys
Assess SSH key storage and permissions for exposed private keys, unsafe authorized-key configurations, or other key-management weaknesses.

### 7. Privilege Escalation via Sudo: Shell Escaping
Review permitted commands for the possibility of escaping to a shell or invoking other commands with elevated privileges. Use command-specific references as leads and validate the actual sudo policy.

### 8. Privilege Escalation via Sudo: Intended Functionality
Determine whether a command that is legitimately allowed through sudo can be misused because of its built-in features, file access, or ability to execute other programs.

### 9. Privilege Escalation via Sudo: LD_PRELOAD
Understand how an unsafe sudo configuration involving the `LD_PRELOAD` environment variable may affect dynamic-library loading and privilege boundaries. Validate the exact environment and policy conditions.

### 10. Privilege Escalation via Vulnerabilities in Sudo
Review the installed sudo version and distribution security advisories for known vulnerabilities. Confirm patch status and applicability rather than relying on version strings alone.

### 11. Privilege Escalation via SUID
Enumerate SUID executables and assess whether their behavior, permissions, or configuration can be abused to cross a privilege boundary.

### 12. Privilege Escalation via Linux Capabilities
Inspect file capabilities and determine whether assigned capabilities provide more authority than required or can be misused in the current execution context.

## Responsible use

Use these techniques only on systems you own or have explicit permission to assess. Kernel exploitation and privilege-escalation testing can affect system stability. Work in isolated labs where possible, follow the rules of engagement, and avoid destructive testing on production systems.
