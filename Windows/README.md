# Windows Privilege Escalation

<div align="center">
  <img src="assets/Windows Privilege Escalation Stairway.png"
       width="100%"
       alt="CTF Writeups - Cybersecurity Portfolio">
</div>


A practical reference covering Windows host enumeration, common privilege-escalation vectors, and supporting tools. This guide is intended for learning and authorized security assessments.

## Document

| Detail | Information |
|---|---|
| Platform | Windows |
| Length | 108 pages |
| Format | PDF |
| Download | [`Windows-Privilege-Escalation.pdf`](./Windows-Privilege-Escalation.pdf) |

## What this guide covers

### 1. Enumeration Techniques for Windows
Discover system information, users, groups, privileges, running processes, services, installed software, scheduled tasks, and other host details relevant to local security assessment.

### 2. Automating Enumeration with Recognized Tools and Scripts
Use established enumeration tools and scripts to collect system information efficiently. Treat automated output as leads that require manual verification.

### 3. Privilege Escalation via Kernel Exploitation
Understand how vulnerable Windows kernel versions or components may expose an elevation-of-privilege path. Validate operating-system and patch applicability before drawing conclusions.

### 4. Privilege Escalation via Meterpreter
Review privilege-escalation assessment workflows available in Meterpreter during an authorized penetration test, including the need to validate the session context and module results.

### 5. Privilege Escalation via Scheduled Tasks
Assess scheduled tasks for weak permissions, unsafe executable paths, and configurations that may allow an unprivileged user to influence an elevated task.

### 6. Privilege Escalation via Startup Folder
Review Startup-folder contents, file and directory permissions, and execution context for opportunities caused by unsafe configuration.

### 7. Privilege Escalation via Registry
Inspect relevant registry keys and permissions for insecure settings that could allow modification of values or execution paths used by privileged processes.

### 8. Privilege Escalation via Vulnerable Software
Identify outdated or vulnerable applications and components, determine whether a known issue is applicable, and verify the security impact.

### 9. Privilege Escalation via Credential Discovery
Assess common locations and mechanisms where credentials may be exposed, including configuration files and other accessible artifacts. Handle any discovered secrets securely.

### 10. Privilege Escalation via Misconfigured Services
Review service configuration, service permissions, executable paths, and related file-system permissions for weaknesses that could allow an unprivileged user to affect a privileged service.

### 11. Privilege Escalation via Insecure GUI Applications
Examine GUI applications and their execution context for insecure permissions, unsafe configuration, or other conditions that could cross a privilege boundary.

### 12. Privilege Escalation via User Privileges
Review assigned user rights and token privileges to identify potentially dangerous permissions and determine whether they create a viable elevation path.

## Suggested assessment workflow

1. Establish the host context: Windows version, build, architecture, hostname, and domain/workgroup status.
2. Identify the current security context: user, group memberships, integrity level, and token privileges.
3. Perform manual and automated enumeration.
4. Map observations to the relevant techniques in this guide.
5. Validate prerequisites and permissions before treating a lead as exploitable.
6. Record evidence, impact, and remediation recommendations.

## Reporting notes

For each potential finding, document:

- Host and operating-system details
- Current user and security context
- The affected task, startup entry, registry key, service, application, credential location, or privilege
- The exact insecure permission or configuration
- Validation steps and observed result
- Impact, prerequisites, and remediation

Do not include passwords, tokens, private keys, or other secrets in screenshots or published notes. Redact environment-specific information where appropriate.

## Responsible use

Use these techniques only on systems you own or have explicit permission to assess. Kernel exploitation and privilege-escalation testing can affect system stability. Work in isolated labs where possible, follow the rules of engagement, and avoid destructive testing on production systems.
