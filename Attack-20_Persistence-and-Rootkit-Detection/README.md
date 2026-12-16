# Attack 20 – Persistence and Rootkit Detection and Investigation

## 1. Overview

Persistence and rootkits are closely related cybersecurity concepts that attackers may use to maintain access to compromised systems and hide their malicious activities.

Persistence allows attackers to maintain access even after events such as system restarts or user logouts.

Rootkits are malicious tools or components designed to hide an attacker's presence, processes, files or other system activity. Some rootkits can also help maintain privileged access.

This project covers common persistence techniques, rootkit types, detection indicators and SOC investigation methods.

## 2. Objectives

- Understand how attackers maintain access to compromised systems.
- Identify common Windows persistence mechanisms.
- Understand different types of rootkits.
- Identify suspicious system changes and hidden activity.
- Understand relevant Windows and Sysmon event logs.
- Learn how SOC analysts investigate possible persistence and rootkit activity.

## 3. Persistence Techniques

Persistence is an attacker's ability to maintain access to a compromised environment.

Common techniques include:

### 3.1 Registry Run Keys

Attackers may abuse Windows Registry startup entries to execute programs automatically when a user logs in.

### 3.2 Scheduled Tasks

Attackers may create or modify scheduled tasks to execute unwanted programs at specific times or system events.

### 3.3 Windows Services

Attackers may create or modify services to execute malicious programs automatically.

### 3.4 Startup Folder

Programs placed in Windows startup locations may execute when a user signs in.

### 3.5 WMI Event Subscriptions

Attackers may abuse Windows Management Instrumentation event subscriptions to trigger execution when specified events occur.

### 3.6 Unauthorized Account Creation

Attackers may create additional accounts to maintain access to a compromised environment.

## 4. Rootkits

A rootkit is malicious software or a malicious component designed to hide its presence and activity within a system.

Rootkits can interfere with normal operating-system behaviour, making detection more difficult.

### 4.1 Types of Rootkits

| Type | Description |
|---|---|
| User-mode rootkit | Operates at the user application level. |
| Kernel-mode rootkit | Operates within the operating-system kernel. |
| Bootkit | Targets the system boot process. |
| Firmware rootkit | Targets device firmware. |
| Hypervisor rootkit | Operates at or below the virtualization layer. |

## 5. Persistence vs Rootkits

Although these concepts are related, they are not the same.

| Persistence | Rootkit |
|---|---|
| Maintains access to a compromised system. | Hides malicious activity and presence. |
| May use scheduled tasks, services or startup entries. | May manipulate system behaviour to conceal processes or files. |
| Does not necessarily require stealth mechanisms. | Often focuses on stealth. |
| Can exist without a rootkit. | Can support persistence, but does not always establish it. |

An attacker may use a persistence mechanism alongside a rootkit to maintain access while hiding their activity.

## 6. SOC Detection Indicators

### Persistence indicators

- Unexpected scheduled tasks.
- Newly created or modified services.
- Suspicious registry startup entries.
- Unknown programs executing during startup.
- Unexpected user accounts.
- Changes to system configuration without an approved reason.

### Rootkit indicators

- Unexpected kernel drivers.
- Suspicious boot configuration changes.
- Security tools being disabled or manipulated.
- Differences between normal system tools and trusted offline scans.
- Hidden or inconsistent process and file information.
- Unexpected system integrity changes.

These indicators are investigation leads, not automatic proof of a rootkit or malicious persistence.

## 7. Relevant Windows and Sysmon Events

| Event ID | Description |
|---|---|
| 4697 | Service installed, when auditing is configured. |
| 4698 | Scheduled task created. |
| 4702 | Scheduled task updated. |
| 7045 | New service installed in the System log. |
| 4688 | Process creation. |
| Sysmon 1 | Process creation. |
| Sysmon 6 | Driver loaded. |
| Sysmon 11 | File creation. |
| Sysmon 12, 13, 14 | Registry object creation, modification and rename activity. |

Additional investigation sources include Windows Defender logs, EDR telemetry, boot configuration records, driver information and trusted offline security scans.

## 8. SOC Investigation Workflow

1. Identify the affected endpoint and user.
2. Establish when suspicious activity first appeared.
3. Review newly created or modified scheduled tasks.
4. Inspect Windows services and startup entries.
5. Examine process creation and parent-child relationships.
6. Review suspicious drivers and boot configuration changes.
7. Check whether security tools or system integrity have been affected.
8. Compare suspicious activity with trusted system information.
9. Preserve evidence and escalate according to incident response procedures.

## 9. Example Investigation Scenario

A Windows endpoint generates alerts involving an unexpected scheduled task and an unknown driver.

Further investigation identifies:

- A newly created scheduled task.
- An unusual executable associated with the task.
- An unexpected driver.
- Suspicious changes to normal system behaviour.

The SOC analyst should investigate whether these changes are authorised, determine their purpose, examine related processes and preserve evidence.

The presence of an unknown driver alone does not confirm a rootkit infection.

## 10. Prevention and Mitigation

Organisations can reduce these risks through:

- Restricting administrative privileges.
- Monitoring scheduled task and service creation.
- Reviewing startup and registry changes.
- Enforcing driver signing and security policies.
- Keeping operating systems and security tools updated.
- Using EDR and endpoint integrity monitoring.
- Restricting unauthorised software installation.
- Investigating unexpected boot and driver changes.

## 11. MITRE ATT&CK References

Relevant techniques include:

- T1547 – Boot or Logon Autostart Execution.
- T1053 – Scheduled Task/Job.
- T1543 – Create or Modify System Process.
- T1546 – Event Triggered Execution.
- T1014 – Rootkit.
- T1078 – Valid Accounts.

## 12. Key Learning

Persistence and rootkits can work together, but they serve different purposes.

Persistence helps an attacker maintain access, while rootkits help conceal malicious activity.

SOC analysts should investigate unexpected startup entries, scheduled tasks, services, drivers and system changes while correlating multiple sources of evidence.

## 13. Project Scope and Limitations

This project documents persistence techniques, rootkit concepts, detection indicators and SOC investigation methodology.

It is a learning and investigation-documentation exercise. No live rootkit was installed, no persistence mechanism was deployed as part of an attack simulation, and no actual compromised system was investigated.

The detection references are intended for learning and investigation planning. No live Splunk searches or validated SIEM detections are claimed.

## 14. Conclusion

Persistence and rootkits represent important challenges for defenders because attackers may attempt to maintain access while hiding their activities.

Understanding these techniques helps SOC analysts investigate suspicious system changes, identify possible hidden threats and support incident response.
