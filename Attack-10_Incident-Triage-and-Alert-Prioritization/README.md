# Attack 10 – Incident Triage and Alert Prioritization

## Overview

Incident triage is an important responsibility of a SOC analyst. Security tools generate alerts continuously, but not every alert represents a genuine security incident.

The goal of triage is to review alerts, understand their potential impact, assign an appropriate priority, and determine whether further investigation or escalation is required.

In this project, I studied how Tier 1 SOC analysts assess alerts, prioritize incidents, make escalation decisions, and document their findings.

## Objectives

- Understand alert triage and prioritization.
- Differentiate between severity and priority.
- Identify potential false positives.
- Understand initial alert investigation.
- Learn when to escalate incidents.
- Understand containment decisions.
- Practice documenting SOC incidents.

## 1. Alert Triage

Alert triage involves reviewing a security alert to determine whether it requires further investigation.

During initial triage, an analyst should identify:

- Alert name and detection source.
- Affected user and device.
- Detection time.
- Alert severity.
- Relevant security events.
- Potential business impact.

## 2. Severity and Priority

Severity describes how serious the potential security impact is.

Priority describes how urgently the incident needs attention.

Common classifications:

| Level | Description |
|---|---|
| Critical | Immediate threat to critical systems or sensitive data |
| High | Strong indicators of compromise or significant risk |
| Medium | Suspicious activity requiring investigation |
| Low | Limited risk or activity requiring monitoring |

The final priority should consider the affected asset, available evidence, business impact, and urgency.

## 3. False Positive Analysis

Not every security alert represents malicious activity.

For example:
- Multiple failed logins may result from an incorrect password.
- Unusual PowerShell execution may be part of legitimate administration.
- An unfamiliar login location may be caused by legitimate travel.

An analyst should validate the alert and examine supporting evidence before closing it as a false positive.

## 4. Initial Investigation

A Tier 1 analyst may perform the following checks:

1. Review the alert details.
2. Identify the affected device and user.
3. Examine relevant process and authentication activity.
4. Check related network connections.
5. Look for other alerts involving the same device or account.
6. Assess the potential impact.
7. Decide whether escalation is required.

## 5. Incident Escalation

Escalation means transferring an incident to a higher-level analyst or response team when further expertise, authority, or resources are required.

Typical SOC responsibilities:

| Team | Responsibilities |
|---|---|
| Tier 1 SOC | Alert monitoring, initial triage and evidence collection |
| Tier 2 SOC | Deeper investigation and incident analysis |
| Tier 3 / Incident Response | Complex incident handling, threat hunting and response strategy |

Examples requiring urgent escalation:

- Suspected ransomware activity.
- Compromised administrator accounts.
- Suspicious activity on domain controllers.
- Potential data exfiltration.
- Multiple compromised systems.

Urgent incidents should be escalated promptly according to organizational procedures.

## 6. Containment Decisions

Containment helps prevent a security incident from spreading or causing additional damage.

Examples include:
- Isolating an affected endpoint.
- Disabling a compromised account.
- Blocking malicious network communication.

A Tier 1 analyst should follow organizational procedures and authorization requirements. Evidence should be preserved, and urgent threats should not be left uncontained while waiting for a complete investigation.

## 7. SOC Incident Documentation

Proper documentation helps other analysts understand what happened and what actions have already been taken.

Example incident report:

| Field | Example |
|---|---|
| Alert Name | Suspicious PowerShell Execution |
| Affected Device | FIN-PC-04 |
| Affected User | Employee01 |
| Detection Time | 10:30 AM |
| Severity | High |
| Evidence | Microsoft Word launched PowerShell |
| Investigation | Process command line and network activity reviewed |
| Action Taken | Escalated to Tier 2 |
| Status | Under Investigation |

## 8. Practical SOC Scenarios Studied

### Scenario 1 – Suspicious PowerShell

An EDR alert reports suspicious PowerShell execution on an employee workstation. Microsoft Word launched the PowerShell process.

Investigation considerations:
- Examine the parent and child processes.
- Review the PowerShell command line.
- Check for unusual network connections.
- Look for suspicious file creation.
- Assess whether containment is necessary.

### Scenario 2 – Domain Controller Alert

An EDR alert reports suspicious activity on a domain controller. Investigation identifies suspicious PowerShell execution and an unexpected administrator account creation.

Recommended SOC response:
- Treat the incident as potentially critical.
- Preserve available evidence.
- Escalate immediately to Tier 2 or Incident Response.
- Follow authorized containment procedures.
- Document the investigation and actions taken.

## 9. Key Learning

Through this topic, I learned that a SOC analyst must do more than simply acknowledge security alerts.

An analyst needs to understand the context, assess the risk, prioritize incidents, recognize when escalation is necessary, and maintain accurate documentation.

One important lesson is that an alert should not automatically be treated as a confirmed attack. Evidence and context are essential for making the right decision.

## Project Scope and Limitations

This project documents SOC triage concepts, investigation scenarios, prioritization, escalation procedures, and incident reporting.

The scenarios are learning exercises. They are not claims of confirmed real-world incidents or live attack simulations.

Example investigation steps are educational and should be adapted to an organization's incident response policies and available security telemetry.
