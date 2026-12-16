# Attack 19 – Supply Chain Attack Detection and Investigation

## 1. Overview

A supply chain attack occurs when attackers compromise a trusted third-party supplier, software provider, software library, or development process to gain access to an organisation.

Instead of directly attacking the target organisation, attackers exploit the trust relationship between the organisation and its suppliers.

A compromised software update, malicious dependency, or stolen developer credential can introduce malicious activity into otherwise trusted environments.

## 2. Objectives

- Understand how supply chain attacks happen.
- Identify common supply chain attack methods.
- Understand how attackers abuse trusted software and vendors.
- Identify suspicious endpoint and network activity.
- Understand how a SOC analyst investigates a possible supply chain compromise.

## 3. Common Types of Supply Chain Attacks

### 3.1 Compromised Software Updates

Attackers compromise a software vendor or its update mechanism and introduce malicious code into a legitimate software update.

### 3.2 Malicious Dependencies

Attackers compromise or introduce malicious third-party software libraries and packages used by applications.

### 3.3 Compromised Vendors

Attackers compromise a supplier or service provider that has access to an organisation's systems.

### 3.4 Stolen Developer Credentials

Attackers steal developer credentials and use legitimate access to modify source code or software releases.

### 3.5 Build Pipeline Compromise

Attackers compromise the software development or build environment to introduce malicious code before software is distributed.

## 4. SOC Detection Indicators

A SOC analyst should investigate:

- Unexpected processes launched after software updates.
- Unusual outbound network connections.
- Unexpected file modifications.
- Suspicious activity involving trusted applications.
- Unusual software installation activity.
- Similar suspicious behaviour across multiple endpoints.
- Unexpected changes to software packages or dependencies.

A valid digital signature does not automatically guarantee that software is safe.

## 5. Relevant Security Logs and Data Sources

| Data source | Investigation purpose |
|---|---|
| Windows Event ID 4688 | Process creation |
| Sysmon Event ID 1 | Process creation and parent-child relationships |
| Sysmon Event ID 3 | Network connections |
| Sysmon Event ID 11 | File creation |
| Windows Event ID 7045 | New service installation |
| EDR telemetry | Suspicious endpoint behaviour |
| Firewall logs | Unexpected outbound connections |
| Application and update logs | Software installation and update activity |

## 6. SOC Investigation Workflow

1. Identify the affected endpoint and user.
2. Determine which software or update was installed.
3. Establish the installation and execution timeline.
4. Review process creation and parent-child relationships.
5. Inspect unusual network connections.
6. Check for unexpected file and service modifications.
7. Determine whether other endpoints received the same software or update.
8. Preserve evidence and escalate according to incident response procedures.

## 7. Example Investigation Scenario

An organisation installs a legitimate software update from a trusted vendor.

Shortly afterwards:

- Multiple endpoints start communicating with an unfamiliar external server.
- Unexpected processes appear.
- Suspicious files are created.
- Similar activity is observed across several systems.

The SOC analyst should investigate whether the software update or its distribution mechanism has been compromised.

The analyst should correlate endpoint, network, software installation and vendor information before confirming a supply chain compromise.

## 8. Prevention and Mitigation

Organisations can reduce supply chain risks through:

- Software and vendor security assessments.
- Verifying software signatures and update integrity.
- Monitoring software installations and updates.
- Restricting unnecessary third-party access.
- Securing developer accounts and credentials.
- Reviewing software dependencies.
- Securing build and deployment pipelines.
- Applying least-privilege access.

## 9. MITRE ATT&CK References

Relevant techniques include:

- T1195 – Supply Chain Compromise
- T1195.001 – Compromise Software Dependencies and Development Tools
- T1195.002 – Compromise Software Supply Chain
- T1195.003 – Compromise Hardware Supply Chain

## 10. Key Learning

A trusted vendor or legitimate software update can become a source of compromise if its supply chain is attacked.

SOC analysts should not rely only on software reputation or digital signatures. They should correlate software installation activity, process behaviour, network connections and endpoint telemetry.

## 11. Project Scope and Limitations

This project documents supply chain attack concepts, detection indicators and SOC investigation methodology.

It is a learning and investigation-documentation exercise. No real software vendor was compromised, no malicious software update was deployed, and no live supply chain attack was simulated.

The detection examples are investigation references, not confirmed or validated SIEM detections.

## 12. Conclusion

Supply chain attacks exploit trust in software, suppliers and development processes.

Understanding how these attacks happen and how to investigate suspicious software behaviour is important for SOC analysts because a compromised trusted product can affect multiple systems across an organisation.
