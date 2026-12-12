# Attack 07 – Living Off the Land Binaries (LOLBins)

## 1. Overview

Living Off the Land Binaries (LOLBins) are legitimate operating system tools that attackers may misuse to perform malicious activities.

Instead of introducing new software, attackers can abuse tools already available on a Windows system.

This can make suspicious activity harder to distinguish from normal administrative operations.

## 2. Common Windows LOLBins

| Tool | Legitimate Purpose | Potential Malicious Use |
|---|---|---|
| powershell.exe | Execute administrative scripts | Execute suspicious or obfuscated commands |
| certutil.exe | Manage certificates | Download or decode files |
| mshta.exe | Run HTML Applications | Execute malicious scripts |
| rundll32.exe | Run DLL functions | Abuse DLL execution |
| regsvr32.exe | Register DLL components | Execute suspicious script content |
| schtasks.exe | Manage scheduled tasks | Establish persistence through unexpected tasks |
| wmic.exe | Manage Windows systems | Perform suspicious remote system operations |
| bitsadmin.exe | Manage background transfers | Download suspicious files |

## 3. Important Detection Indicators

A SOC analyst should investigate:

- Unexpected PowerShell execution.
- Encoded or obfuscated command lines.
- Hidden PowerShell windows.
- Office applications launching scripting utilities.
- Unexpected DLL execution.
- Suspicious scheduled task creation.
- Connections to unfamiliar domains or IP addresses.
- Unusual files created by legitimate Windows utilities.

**Important:** The presence of a LOLBin does not automatically indicate malicious activity. Context and correlation are essential.

## 4. Windows Event IDs and Sysmon

### Windows Security Logs

| Event ID | Description |
|---|---|
| 4688 | Process creation |
| 4698 | Scheduled task created |
| 4702 | Scheduled task updated |

### Sysmon Events

| Event ID | Description |
|---|---|
| 1 | Process creation |
| 3 | Network connection |
| 7 | Image loaded |
| 10 | Process access |
| 11 | File created |

### PowerShell Logging

| Event ID | Description |
|---|---|
| 4104 | PowerShell script block logging |

Logging configuration determines which events and fields are available.

## 5. Process Parent-Child Investigation

One important detection method is examining parent-child process relationships.

Example:

`WINWORD.EXE → powershell.exe → certutil.exe`

This process chain deserves investigation because a Microsoft Word document launching PowerShell, followed by Certutil, may indicate suspicious script execution or file activity.

A SOC analyst should examine:

1. Parent process.
2. Child process.
3. Complete command line.
4. User account.
5. Process ID and timestamp.
6. Network connections.
7. Files created or modified.

A suspicious process chain is an investigation lead, not proof of compromise.

## 6. Example Splunk SPL Queries

The following searches are example detection logic. They have not been validated in a live Splunk environment for this project.

### Identify common LOLBins

```spl
index=windows
(EventCode=4688 OR EventID=1)
| search NewProcessName="*\\powershell.exe"
    OR NewProcessName="*\\certutil.exe"
    OR NewProcessName="*\\mshta.exe"
    OR NewProcessName="*\\rundll32.exe"
    OR NewProcessName="*\\regsvr32.exe"
| table _time Computer User NewProcessName ParentProcessName CommandLine
```

### Identify suspicious PowerShell indicators

```spl
index=windows EventCode=4688
| search CommandLine="*EncodedCommand*"
    OR CommandLine="*WindowStyle Hidden*"
    OR CommandLine="*ExecutionPolicy Bypass*"
| table _time Computer User ParentProcessName NewProcessName CommandLine
```

### Identify scheduled task creation

```spl
index=windows EventCode=4698
| table _time Computer SubjectUserName TaskName
```

Field names depend on the Windows event collection and field extraction configuration.

## 7. SOC Investigation Workflow

1. Identify the suspicious executable.
2. Examine its parent-child relationship.
3. Review the complete command line.
4. Identify the user account.
5. Check process creation timestamps.
6. Investigate network connections.
7. Review related file activity.
8. Correlate evidence and determine whether the activity is legitimate or malicious.
9. Escalate or contain the incident when justified.

## 8. MITRE ATT&CK Mapping

| Technique | Description |
|---|---|
| T1218 | System Binary Proxy Execution |
| T1059.001 | PowerShell |
| T1218.005 | Mshta |
| T1218.011 | Rundll32 |
| T1053.005 | Scheduled Task |

## 9. Project Scope and Limitations

This project documents my study of LOLBins, common Windows utilities, suspicious execution patterns, Windows logging, and SOC investigation methods.

The work focuses on understanding detection indicators and investigation workflows.

No live LOLBin attack simulation or validated Splunk detection is claimed in this project.

## 10. Key Learning

- Legitimate Windows tools can be misused by attackers.
- Process parent-child relationships provide valuable investigation context.
- Command-line arguments can reveal suspicious execution.
- Windows Security logs and Sysmon help investigate process activity.
- One suspicious event is not enough to confirm an attack.
- Correlation between process, network, user, and file activity is important for SOC investigations.

**Project:** SOC Attack Detection and Investigation  
**Topic:** Attack 07 – Living Off the Land Binaries (LOLBins)
