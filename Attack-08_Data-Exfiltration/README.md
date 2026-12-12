# Attack 08 – Data Exfiltration Detection and Investigation

## 1. Overview

Data exfiltration is the unauthorized transfer of sensitive information from an organization's systems to an external destination.


Attackers may steal confidential documents, employee information, credentials, financial records, or other business data after gaining access to a system.

In this project, I studied how data exfiltration can happen and how a SOC Analyst can identify and investigate suspicious outbound data transfers.

## 2. Common Data Exfiltration Techniques

Some common methods include:

- **HTTPS:** Uploading sensitive files to external servers.
- **DNS Tunneling:** Hiding data inside DNS queries and responses.
- **FTP/SFTP:** Transferring files to external systems.
- **Email:** Sending confidential files as attachments.
- **Cloud Storage:** Uploading company data to unauthorized cloud services.
- **Removable Media:** Copying information to USB storage devices.

## 3. Possible Indicators of Data Exfiltration

During an investigation, a SOC Analyst should look for:

- Unusually large outbound data transfers.
- Connections to unfamiliar external IP addresses or domains.
- Unexpected uploads outside normal working hours.
- Large numbers of files accessed before an outbound transfer.
- Archive files created shortly before uploading.
- Unusual DNS requests or suspicious network activity.
- Applications making unexpected external connections.

**Important:** A large upload or unfamiliar IP address does not automatically indicate data theft. These indicators require further investigation and correlation.

## 4. Windows and Sysmon Event Logs

The following events can help during an investigation:

| Event ID | Description |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4663 | Object access attempt (when auditing is configured) |
| 4688 | Process creation |
| 4656 | Handle to an object requested |
| Sysmon 1 | Process creation |
| Sysmon 3 | Network connection |
| Sysmon 11 | File creation |

Additional sources:

- Firewall logs
- Proxy logs
- DNS logs
- EDR alerts
- Network traffic captures

Log availability depends on system configuration and enabled auditing.

## 5. Investigation Process

When investigating suspected data exfiltration, I would follow these steps:

1. **Identify the user:** Determine which account was associated with the activity.
2. **Check the timeline:** Identify when the transfer started and how long it continued.
3. **Review authentication:** Look for unusual successful or failed login activity.
4. **Identify accessed files:** Determine which files were accessed before the transfer.
5. **Identify the source:** Find the internal device or system sending the data.
6. **Identify the destination:** Check the external IP address, domain, or service.
7. **Investigate the process:** Determine which application or executable performed the transfer.
8. **Analyze network activity:** Review protocols, connections, and transferred data volume.
9. **Check authorization:** Determine whether the transfer was expected and approved.
10. **Correlate evidence:** Connect endpoint, authentication, and network events before deciding whether the activity is malicious.

## 6. Example Splunk SPL Searches

The following are example detection queries for learning and investigation. They have not been validated in a live Splunk environment.

### Identify large outbound transfers

```spl
index=network
| stats sum(bytes_out) AS total_bytes by src_ip dest_ip
| sort - total_bytes
```

### Identify unusual external destinations

```spl
index=network
| stats count sum(bytes_out) AS total_bytes by src_ip dest_ip
| sort - total_bytes
```

### Review process creation events

```spl
index=windows EventCode=4688
| table _time Computer User NewProcessName ParentProcessName Process_Command_Line
```

### Investigate file access

```spl
index=windows EventCode=4663
| stats count by SubjectUserName ObjectName
| sort - count
```

**Note:** Field names and index names depend on the data source and Splunk configuration. These queries are examples, not confirmed detections.

## 7. Tools Used for Investigation

- **Wireshark:** Network traffic analysis.
- **Splunk:** SIEM searches and log correlation.
- **Windows Event Viewer:** Windows security event investigation.
- **Sysmon:** Process, file, and network activity monitoring.
- **EDR:** Endpoint investigation and suspicious activity detection.

## 8. MITRE ATT&CK Mapping

Relevant MITRE ATT&CK techniques include:

- **T1041 – Exfiltration Over C2 Channel**
- **T1048 – Exfiltration Over Alternative Protocol**
- **T1567 – Exfiltration Over Web Service**
- **T1052 – Exfiltration Over Physical Medium**
- **T1020 – Automated Exfiltration**

## 9. Key Learning

Through this topic, I learned that identifying data exfiltration requires more than noticing a large network transfer.

A SOC Analyst needs to correlate user activity, file access, process execution, authentication events, and network connections to understand what happened.

One important lesson is that legitimate applications and authorized users can also generate large transfers. Context and correlation are essential before classifying an incident as malicious.

## 10. Project Scope and Limitations

This project is a detection and investigation documentation exercise based on cybersecurity learning.

- Studied common data exfiltration techniques.
- Reviewed relevant Windows and Sysmon event IDs.
- Documented a SOC investigation workflow.
- Prepared example Splunk SPL queries.
- Reviewed relevant MITRE ATT&CK techniques.

The SPL queries are examples and have not been validated in a live Splunk environment. No live data exfiltration attack simulation or confirmed data theft detection is claimed.
