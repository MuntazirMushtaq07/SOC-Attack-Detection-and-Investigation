# Attack 04 – Privilege Escalation Detection and Investigation

## 1. Overview

Privilege escalation occurs when an attacker gains permissions beyond those originally assigned to their account.

Attackers may begin with access to a standard user account and attempt to obtain administrator or root-level privileges.

The objective may be to access restricted information, execute privileged commands, disable security controls, or gain greater control over a compromised system.

This project documents privilege escalation concepts, common techniques, Windows and Linux detection sources, and a SOC investigation workflow.

**Project type:** Security study and detection documentation  
**Focus:** Windows, Linux, SIEM detection, and incident investigation

## 2. Types of Privilege Escalation

### Vertical Privilege Escalation

An attacker moves from a lower privilege level to a higher privilege level.

Example:

Standard User → Administrator

Linux example:

Standard User → Root

### Horizontal Privilege Escalation

An attacker gains access to another user's account or resources at a similar privilege level.

Example:

User A → User B

The attacker may access information or resources that were not available to the original account.

## 3. Windows Privilege Escalation Techniques

### 3.1 Misconfigured Windows Services

Windows services run in the background and may operate under privileged accounts such as SYSTEM.

If an ordinary user can modify a service executable or an associated file, an attacker may abuse that weakness to execute malicious code with elevated privileges.

**Detection clues:**
- Unexpected service configuration changes.
- Suspicious executable paths.
- Unauthorized modifications to service files.
- Unusual processes launched by services.exe.

### 3.2 Weak File and Folder Permissions

Files and folders may have permissions that allow users to read, modify, or execute them.

If a standard user can modify a file used by a privileged application, an attacker may abuse that weakness.

**Detection clues:**
- Unexpected file modifications.
- Changes to sensitive file permissions.
- Suspicious executable replacement.
- Unexpected privileged process execution.

### 3.3 Unquoted Service Paths

Windows service paths containing spaces should be properly quoted.

Incorrectly configured paths can create opportunities for unintended executable resolution.

If an attacker can write to a suitable location, they may be able to exploit this behavior.

**Detection clues:**
- Service executable paths containing spaces without quotation marks.
- Unexpected executables in relevant directories.
- Suspicious service execution.

### 3.4 UAC Bypass

User Account Control (UAC) helps prevent unauthorized administrative changes.

Attackers may attempt to bypass UAC to execute code with elevated privileges without the normal approval process.

**Detection clues:**
- Unexpected elevated processes.
- Suspicious parent-child process relationships.
- Unusual administrative activity.
- Unexpected system configuration changes.

### 3.5 Scheduled Task Abuse

Windows Task Scheduler allows programs and scripts to execute automatically.

An attacker may abuse a privileged scheduled task if its executable, script, or configuration can be modified without authorization.

**Detection clues:**
- Unexpected scheduled task creation.
- Unauthorized task modifications.
- Suspicious scripts executed by scheduled tasks.
- Unexpected SYSTEM-level processes.

## 4. Linux Privilege Escalation Techniques

### 4.1 Sudo Misconfiguration

The sudo mechanism allows authorized users to execute commands with elevated privileges.

Overly permissive or unsafe sudo configurations may allow users to execute commands beyond their intended permissions.

**Detection clues:**
- Unexpected sudo usage.
- Changes to /etc/sudoers.
- Unauthorized sudo permission changes.
- Unusual commands executed with elevated privileges.

### 4.2 SUID Binaries

SUID is a Linux permission mechanism that allows an executable to run with the privileges of its file owner.

Misconfigured or vulnerable SUID programs may create privilege escalation opportunities.

**Detection clues:**
- Unexpected SUID files.
- Changes to sensitive executable permissions.
- Unusual execution of privileged binaries.

### 4.3 Cron Job Abuse

Cron allows Linux systems to execute scheduled tasks.

If a task runs as root and an ordinary user can modify its script or related files, an attacker may abuse the configuration.

**Detection clues:**
- Unexpected cron jobs.
- Unauthorized changes to scheduled scripts.
- Suspicious root-level scheduled execution.

### 4.4 Kernel Exploitation

Attackers may exploit vulnerabilities in the operating system kernel to obtain higher privileges.

**Detection clues:**
- Unusual system behavior.
- Suspicious process activity.
- Unexpected privilege changes.
- Known vulnerable kernel versions requiring investigation.

## 5. Windows Security Event IDs

| Event ID | Description |
|---|---|
| 4720 | User account created |
| 4728 | Member added to a global security group |
| 4732 | Member added to a local security group |
| 4756 | Member added to a universal security group |
| 4672 | Special privileges assigned to a new logon |
| 4688 | New process created |
| 4697 | Service installed |
| 7045 | New service installed (System log) |
| 7040 | Service start type changed |
| 4698 | Scheduled task created |
| 4702 | Scheduled task updated |
| 4699 | Scheduled task deleted |

**Important investigation notes:**

- Event ID 4672 does not automatically indicate malicious privilege escalation.
- Event ID 4732 may represent legitimate or unauthorized group membership changes.
- Event ID 4688 provides process creation information, depending on audit configuration.
- Event ID 7045 is recorded in the Windows System log, not the Security log.
- Group membership changes and privileged logons should be correlated with surrounding activity.

## 6. Linux Log Sources

Linux does not use one universal Windows-style Event ID system.

Relevant sources include:

| Log source | Investigation purpose |
|---|---|
| /var/log/auth.log | Authentication and sudo activity on Debian/Ubuntu systems |
| /var/log/secure | Authentication and sudo activity on many RHEL-based systems |
| auditd | Audited system activity |
| journald | System and service logs |
| Syslog | System and application messages |

Useful investigation commands:

```bash
whoami
id
sudo -l
```

These commands help identify the current user, group memberships, and permitted sudo commands.

## 7. Example Splunk Detection Queries

The following SPL searches are examples of detection logic. They have not been validated in a live Splunk environment for this project.

### 7.1 Detect Group Membership Changes

```spl
index=main (EventCode=4728 OR EventCode=4732 OR EventCode=4756)
| stats count by host EventCode SubjectUserName MemberName
```

Purpose:
Identify changes to Windows security group membership.

### 7.2 Detect Special Privilege Assignments

```spl
index=main EventCode=4672
| stats count by host SubjectUserName
```

Purpose:
Identify accounts receiving special privileges during logon.

### 7.3 Detect Suspicious Service Installation

```spl
index=main (EventCode=4697 OR EventCode=7045)
| table _time host EventCode ServiceName ImagePath
| sort - _time
```

Purpose:
Review newly installed Windows services.

Note: Event ID 4697 and Event ID 7045 originate from different Windows logs. Field availability depends on data collection and field extraction.

### 7.4 Detect Scheduled Task Changes

```spl
index=main (EventCode=4698 OR EventCode=4702 OR EventCode=4699)
| stats count by host EventCode SubjectUserName
```

Purpose:
Identify scheduled task creation, updates, and deletion.

### 7.5 Investigate Process Creation

```spl
index=main EventCode=4688
| table _time host SubjectUserName NewProcessName ParentProcessName ProcessCommandLine
| sort - _time
```

Purpose:
Investigate newly created processes and their parent processes.

Note: Command-line information requires appropriate Windows auditing and event collection.

## 8. SOC Investigation Workflow

When a privilege escalation alert is generated, an analyst should:

1. Identify the affected user account and hostname.
2. Identify the account that performed the privilege change.
3. Review the relevant Windows events or Linux logs.
4. Determine whether the action was authorized.
5. Investigate suspicious services, scheduled tasks, files, and processes.
6. Review process execution and parent-child relationships.
7. Correlate authentication activity with endpoint and network telemetry.
8. Build a timeline of activity before and after the privilege change.
9. Assess whether the attacker gained additional privileges.
10. Escalate and contain the affected endpoint according to incident response procedures when malicious activity is confirmed or strongly suspected.

## 9. MITRE ATT&CK Mapping

| Technique | MITRE ATT&CK ID |
|---|---|
| Abuse Elevation Control Mechanism | T1548 |
| Setuid and Setgid | T1548.001 |
| Sudo and Sudo Caching | T1548.003 |
| Valid Accounts | T1078 |
| Scheduled Task/Job | T1053 |
| Exploitation for Privilege Escalation | T1068 |
| Hijack Execution Flow | T1574 |

## 10. Important Lessons

- Privilege escalation is not limited to administrator account creation.
- Misconfigured services and weak permissions can create serious security risks.
- Windows and Linux use different mechanisms for managing privileges.
- A single event does not automatically prove malicious activity.
- Group membership changes should be correlated with authentication and process activity.
- Process execution, account activity, and system changes help establish the investigation timeline.
- Context and correlation are essential for accurate SOC investigations.

## 11. Project Scope and Limitations

This project is a study and detection-documentation exercise.

It covers privilege escalation concepts, Windows and Linux techniques, relevant event IDs, log sources, example SPL searches, MITRE ATT&CK mapping, and SOC investigation methodology.

No live privilege escalation attack simulation or validated Splunk detection is claimed in this project.

The SPL searches are example detection logic and require validation in a functioning SIEM environment.

---

**Project:** SOC Attack Detection and Investigation  
**Attack 04:** Privilege Escalation Detection and Investigation
