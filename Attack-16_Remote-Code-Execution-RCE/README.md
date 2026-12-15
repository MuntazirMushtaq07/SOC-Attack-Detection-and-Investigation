# Attack 16 – Remote Code Execution (RCE) Detection and Investigation

## 1. Overview

Remote Code Execution (RCE) is a vulnerability that allows an attacker to execute commands or code on a remote system through a network-accessible application or service.

RCE can affect web servers, applications, and other network-connected systems. Depending on the permissions of the vulnerable application, successful exploitation may allow an attacker to execute commands, access sensitive files, modify data, or establish further access.

## 2. Objectives

- Understand Remote Code Execution.
- Learn how RCE vulnerabilities can be exploited.
- Identify suspicious process execution on servers.
- Understand relevant Windows and network telemetry.
- Learn how SOC analysts investigate suspected RCE activity.
- Identify prevention and mitigation measures.

## 3. How Remote Code Execution Works

A typical RCE scenario may involve:

1. An attacker identifies a vulnerable application or service.
2. The attacker sends specially crafted input over the network.
3. The application processes the input unsafely.
4. The server executes unintended commands or code.
5. The attacker may attempt to access files, modify data, establish persistence, or move further into the environment.

The actual impact depends on the vulnerability and the permissions available to the application.

## 4. Potential Impact

Successful RCE exploitation may allow an attacker to:

- Read sensitive files and information.
- Create, modify, or delete files.
- Execute operating system commands.
- Install malware.
- Establish persistence.
- Attempt privilege escalation.
- Access other systems when network permissions allow it.

**Important:** RCE does not automatically provide administrator or SYSTEM privileges. Commands may initially execute with the permissions of the vulnerable application or service.

## 5. SOC Detection Indicators

### Process Activity

Unexpected processes launched by web servers or application services can indicate possible exploitation.

Example:

- `w3wp.exe` launching `cmd.exe`
- `cmd.exe` launching `powershell.exe`
- An application process launching an unexpected scripting interpreter

### Network Activity

- Unexpected outbound connections from a web server.
- Connections to unfamiliar external IP addresses.
- Unusual communication following suspicious application requests.
- Unexpected connections to internal systems.

### File Activity

- Unexpected executable or script creation.
- Unusual modifications to application directories.
- Suspicious files appearing after unusual process execution.

### Account Activity

- Unexpected account creation.
- Unusual privilege changes.
- Suspicious authentication activity following possible exploitation.

An individual indicator does not confirm RCE. Analysts should correlate multiple sources of evidence.

## 6. Relevant Logs and Event IDs

| Log source | Event ID / Evidence | Purpose |
|---|---|---|
| Windows Security | 4688 | Process creation |
| Sysmon | Event ID 1 | Process creation and command line |
| Sysmon | Event ID 3 | Network connections |
| Sysmon | Event ID 11 | File creation |
| Windows Security | 4624 | Successful logon |
| Windows Security | 4625 | Failed logon |
| Windows Security | 4672 | Special privileges assigned |
| PowerShell | 4104 | Script block logging, when enabled |
| Firewall / Proxy | Network records | Source, destination and connection details |
| Web Server | Access and error logs | Requests, URLs, parameters and response status |

## 7. SOC Investigation Workflow

1. Identify the affected server and application.
2. Review web server and application logs for suspicious requests.
3. Identify the process responsible for handling the request.
4. Review process creation events and parent-child relationships.
5. Examine command lines and execution details.
6. Review outbound and internal network connections.
7. Check for unexpected file creation or modification.
8. Investigate account activity and possible privilege changes.
9. Determine the scope and potential impact.
10. Escalate and follow the organization's incident response procedures.

## 8. Example Investigation Scenario

A SOC analyst receives an alert involving a web server.

During investigation, the analyst observes:

- The web server process `w3wp.exe` launched `cmd.exe`.
- The command prompt subsequently launched PowerShell.
- The server made an unexpected outbound network connection.
- A new file appeared in an application directory.

### Investigation Approach

The analyst should:

- Review the original web request.
- Examine the process tree and command line.
- Identify the destination of the outbound connection.
- Investigate the newly created file.
- Correlate the timeline across web, endpoint and network logs.
- Determine whether unauthorized commands were executed.

These indicators justify investigation but do not independently prove successful exploitation.

## 9. Prevention and Mitigation

Developers and security teams can reduce RCE risk through:

- Secure application development.
- Avoiding unsafe execution of user-supplied input.
- Input validation and safe handling of application data.
- Regular security updates and patching.
- Least-privilege permissions for application services.
- Web Application Firewall (WAF) protection.
- Endpoint Detection and Response (EDR) monitoring.
- Network segmentation and restricted outbound access.

## 10. MITRE ATT&CK Mapping

Relevant techniques may include:

- **T1190 – Exploit Public-Facing Application**
- **T1059 – Command and Scripting Interpreter**
- **T1203 – Exploitation for Client Execution**
- **T1068 – Exploitation for Privilege Escalation**

The exact mapping depends on the observed activity and attack context.

## 11. Key SOC Lessons

- RCE allows unintended code execution on a remote system.
- Unexpected child processes from web servers can be important investigation leads.
- Network logs help identify suspicious communication.
- Process telemetry helps establish what executed.
- File and account activity can reveal possible follow-on actions.
- Correlation is essential before confirming an incident.

## 12. Project Scope and Limitations

This project documents Remote Code Execution concepts, potential impacts, detection indicators, relevant logs, and SOC investigation methodology.

It is a learning and detection-documentation exercise. It does not claim a live RCE exploitation, successful compromise of a server, or a validated Splunk detection.

Example detection concepts are included for learning purposes and should be tested against actual telemetry before operational use.

## 13. Conclusion

Understanding RCE helps SOC analysts investigate suspicious activity involving web applications, server processes, command execution, and unexpected network communication.

The most important part of an RCE investigation is correlating application, endpoint, and network evidence to determine what happened and how far the activity may have progressed.
