# Attack 11 – Incident Response Lifecycle

## Overview

This project documents my learning of the Incident Response Lifecycle and how a SOC team responds to cybersecurity incidents.

Incident Response is a structured process used by organizations to identify, contain, remove, and recover from security incidents while reducing damage and preventing future incidents.

## Objectives

- Understand the six phases of Incident Response.
- Learn the responsibilities of a SOC Analyst during an incident.
- Understand containment, eradication, and recovery.
- Practice making response decisions through security scenarios.
- Understand incident documentation and lessons learned.

## 1. Preparation

Preparation happens before an incident occurs.

It includes:
- Configuring security monitoring tools.
- Preparing incident response procedures.
- Maintaining system and network logs.
- Defining escalation procedures.
- Training security teams.

## 2. Identification

Identification involves detecting and validating suspicious activity.

A SOC Analyst may investigate:
- SIEM alerts.
- Endpoint Detection and Response (EDR) alerts.
- Windows Event Logs.
- Sysmon events.
- Suspicious network connections.
- Unusual user authentication activity.

An alert does not automatically confirm an incident. Evidence must be investigated and correlated.

## 3. Containment

Containment limits the impact of an incident and prevents further spread.

Examples:
- Isolating an infected endpoint from the network.
- Disabling or restricting a compromised account.
- Blocking confirmed malicious IP addresses or domains.
- Preventing access to affected systems.

Containment actions should follow organizational procedures and authorization requirements.

## 4. Eradication

Eradication removes the threat from the affected environment.

Examples:
- Removing malware.
- Removing malicious scheduled tasks.
- Identifying and removing persistence mechanisms.
- Addressing compromised accounts.
- Patching exploited vulnerabilities.

Removing one suspicious file does not necessarily mean the entire compromise has been eliminated.

## 5. Recovery

Recovery safely restores affected systems and services.

Examples:
- Restoring systems from clean backups.
- Applying security patches.
- Resetting compromised credentials.
- Reconnecting systems after security checks.
- Monitoring for signs of reinfection.

## 6. Lessons Learned

After the incident is resolved, the organization reviews the incident and identifies improvements.

This includes:
- Documenting the incident timeline.
- Recording the root cause and impact.
- Identifying gaps in security controls.
- Improving detection rules.
- Updating incident response procedures.
- Sharing relevant lessons with the security team.

## Practical Scenario

### Scenario: Suspicious PowerShell Activity

A user opens a suspicious email attachment. Shortly afterward:

- Sysmon records unusual PowerShell execution.
- The endpoint connects to an unfamiliar external IP address.
- EDR generates a suspicious activity alert.

### SOC Response

1. Identify the affected endpoint and user.
2. Review the PowerShell command line and parent process.
3. Investigate the external IP address.
4. Check for suspicious file activity and other related events.
5. If compromise is confirmed, follow the organization's containment procedures.
6. Remove the malware and malicious persistence mechanisms.
7. Restore the system safely.
8. Document the incident and identify improvements.

## Key Difference: Containment vs Eradication

| Containment | Eradication |
|---|---|
| Stops the threat from spreading. | Removes the threat completely. |
| Isolating an infected endpoint. | Removing malware and persistence. |

## My Key Learnings

- Incident Response follows a structured lifecycle.
- Detection alerts need investigation and validation.
- Containment helps limit damage.
- Eradication removes the threat.
- Recovery restores systems safely.
- Lessons learned improve future security response.

## Scope and Limitations

This project is a learning and scenario-based documentation exercise.

It demonstrates my understanding of the Incident Response Lifecycle and SOC response decisions. It does not represent a live organizational incident, a real ransomware response, or a production incident response engagement.

## Conclusion

Understanding the Incident Response Lifecycle helps a SOC Analyst respond to security incidents in a structured and responsible way. Each phase has an important role in limiting damage, restoring operations, and improving an organization's security.
