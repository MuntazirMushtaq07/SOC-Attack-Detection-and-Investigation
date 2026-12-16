# Attack 21 – Insider Threat Detection and Investigation

## 1. Overview

An insider threat occurs when someone with legitimate access to an organisation's systems, applications or data misuses that access, either intentionally or unintentionally.

Insider threats can involve employees, administrators, contractors or third-party users.

Unlike external attacks, insider threats may involve legitimate accounts and authorised access, which can make detection more challenging.

This project covers insider threat types, suspicious activity indicators, relevant Windows logs and the SOC investigation process.

## 2. Objectives

- Understand different types of insider threats.
- Identify suspicious user and account activity.
- Understand relevant Windows Security Event IDs.
- Investigate unusual file access and data transfers.
- Correlate authentication, endpoint and network activity.
- Understand how SOC analysts document and escalate suspected insider threats.

## 3. Types of Insider Threats

### 3.1 Malicious Insider

A person intentionally misuses their authorised access to steal information, damage systems or expose confidential data.

Example: An employee intentionally downloads confidential company files before leaving the organisation.

### 3.2 Negligent Insider

A person unintentionally exposes organisational information through careless behaviour or failure to follow security procedures.

Example: An employee accidentally shares a confidential document with an unauthorised recipient.

### 3.3 Compromised Insider

An attacker takes control of a legitimate employee's account and uses its access to perform malicious activities.

Example: An attacker obtains an employee's credentials and accesses internal company resources.

## 4. Common Insider Threat Indicators

SOC analysts should investigate unusual activity such as:

- Accessing files outside normal job responsibilities.
- Downloading unusually large amounts of data.
- Uploading company files to personal cloud storage.
- Unexpected USB device usage.
- Accessing sensitive information outside normal working hours.
- Repeated access to confidential databases.
- Unexpected email forwarding or external sharing.
- Unusual login locations or access patterns.
- Activity involving accounts that have recently changed roles or employment status.

These indicators do not automatically confirm an insider threat. They require investigation and context.

## 5. Relevant Windows Security Events

| Event ID | Description |
|---|---|
| 4624 | Successful logon. |
| 4625 | Failed logon. |
| 4663 | Object access attempt, when auditing is configured. |
| 4672 | Special privileges assigned to a new logon. |
| 4688 | Process creation. |
| 4720 | User account created. |

Additional evidence sources may include:

- Windows Security logs.
- Sysmon telemetry.
- Endpoint Detection and Response (EDR).
- Firewall and proxy logs.
- File server audit logs.
- Email and cloud activity logs.
- USB and removable storage records.

## 6. SOC Investigation Workflow

1. Identify the account and affected user.
2. Review successful and failed login activity.
3. Check source IP addresses, login times and locations.
4. Identify files and resources accessed.
5. Review unusual downloads, uploads and file transfers.
6. Investigate USB usage, email forwarding and cloud activity where relevant.
7. Correlate endpoint, authentication and network evidence.
8. Determine whether the activity was authorised or suspicious.
9. Preserve relevant evidence and escalate according to organisational procedures.

## 7. Example Investigation Scenario

An employee account generates an alert after accessing an unusually large number of confidential files.

Further investigation identifies:

- Successful authentication using the employee's account.
- Access to files outside the user's usual work pattern.
- A large volume of file downloads.
- An unexpected connection to a personal cloud storage service.

The SOC analyst should investigate the account activity, verify whether the access was authorised, identify what information was transferred and preserve relevant evidence.

The activity may indicate a malicious insider, a compromised account or legitimate business activity. More evidence is required before reaching a conclusion.

## 8. Prevention and Mitigation

Organisations can reduce insider threat risks through:

- Least-privilege access controls.
- Role-based access control.
- Multi-factor authentication.
- Data Loss Prevention (DLP).
- Monitoring sensitive file access.
- Regular access reviews.
- Employee security awareness training.
- Proper account deactivation during employee offboarding.
- Monitoring unusual data transfers and external sharing.

## 9. Key SOC Lessons

- Insider threats can be intentional, accidental or caused by compromised accounts.
- Legitimate account activity can still be suspicious.
- Unusual file access does not automatically prove data theft.
- Authentication, file access and network logs should be correlated.
- Analysts should preserve evidence and follow authorised escalation procedures.
- Investigation findings should be documented clearly and objectively.

## 10. Project Scope and Limitations

This project documents insider threat concepts, detection indicators and SOC investigation methodology.

It is a learning and investigation-documentation exercise. No real employee account was monitored, no confidential company data was accessed or transferred, and no actual insider incident was investigated.

The event references and investigation workflow are provided for learning purposes. No live Splunk searches or validated SIEM detections are claimed.

## 11. Conclusion

Insider threats are challenging because suspicious activity may originate from legitimate accounts and authorised systems.

SOC analysts must understand normal user behaviour, identify unusual activity and correlate multiple sources of evidence before determining whether an incident has occurred.
