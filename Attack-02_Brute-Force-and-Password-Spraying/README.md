# Attack 02 — Brute Force and Password Spraying

## 1. Project Overview

This project documents the investigation of two common authentication attacks: **Brute Force** and **Password Spraying**.

The focus is on understanding how these attacks work, recognizing suspicious authentication patterns, investigating Windows Security events, identifying potentially compromised accounts, and developing detection logic using Splunk SPL.

The investigation follows a SOC analyst's workflow: identify suspicious login activity, examine authentication logs, correlate failed and successful logins, assess the affected accounts, and determine the appropriate response.

## 2. Understanding the Attacks

### Brute Force Attack

A brute force attack involves repeatedly attempting to authenticate to an account using different password combinations until the correct password is found.

**Typical attacker behaviour:**
- Targets one account or a small number of accounts.
- Generates repeated authentication failures.
- May use automated tools to perform login attempts.
- May eventually produce a successful login if the correct password is guessed.

**Example scenario:**

An attacker repeatedly attempts to access an employee account using different passwords. The system records multiple failed authentication attempts. Eventually, one attempt succeeds.

### Password Spraying

Password spraying is an authentication attack in which an attacker tries a small number of commonly used or guessed passwords against many different accounts.

Instead of trying many passwords against one account, the attacker tries one or a few passwords across multiple accounts.

**Typical attacker behaviour:**
- Targets multiple user accounts.
- Uses a limited number of password attempts per account.
- May spread attempts over time.
- Attempts to avoid account lockout policies and detection.

**Example scenario:**

An attacker attempts the same password against several employee accounts. Most attempts fail, but one account may be successfully accessed.

## 3. Brute Force vs. Password Spraying

| Characteristic | Brute Force | Password Spraying |
|---|---|---|
| Target pattern | Often one account | Many accounts |
| Password attempts | Many passwords | Few passwords |
| Failed logins | Repeated failures against a target | Failures distributed across accounts |
| Main objective | Guess an account's password | Find accounts using a guessed password |
| Detection focus | Repeated failures for one account | Similar failures across multiple accounts |

## 4. Windows Security Event Investigation

Windows Security logs provide important information for investigating authentication activity.

| Event ID | Meaning | Investigation use |
|---|---|---|
| 4625 | Failed logon | Identify unsuccessful login attempts |
| 4624 | Successful logon | Identify successful authentication |
| 4776 | NTLM credential validation | Investigate NTLM authentication |
| 4771 | Kerberos pre-authentication failed | Investigate Kerberos authentication failures |
| 4768 | Kerberos TGT requested | Review Kerberos authentication activity |
| 4769 | Kerberos service ticket requested | Review access to Kerberos services |

### Important Logon Types

| Logon Type | Meaning |
|---|---|
| 2 | Interactive logon |
| 3 | Network logon |
| 10 | RemoteInteractive logon, commonly RDP |

A network logon (Type 3) is not automatically malicious. Its meaning depends on the system, service, source address, account and surrounding activity.

## 5. What I Investigate as a SOC Analyst

When investigating suspected brute force or password spraying activity, I examine:

1. **Source IP address:** Where are the authentication attempts originating?
2. **Target account:** Is one account being targeted or are multiple accounts involved?
3. **Failure frequency:** How many failed attempts occurred?
4. **Time pattern:** Are attempts happening rapidly or being distributed over time?
5. **Authentication protocol:** Is the activity associated with NTLM or Kerberos?
6. **Logon type:** Is the activity interactive, network-based or remote interactive?
7. **Successful authentication:** Did a failed-login sequence eventually lead to a successful login?
8. **Account activity:** Was the account used to access unexpected systems or resources afterward?

## 6. Splunk Detection and Investigation

The following are example SPL searches designed to demonstrate detection logic. Field names and index names may need adjustment depending on the Windows event data and field extractions available in Splunk.

### A. Identify failed logons

```spl
index=main EventCode=4625
| stats count by TargetUserName, IpAddress, LogonType
| sort - count
```

Purpose: Identify accounts and source addresses associated with failed authentication attempts.

### B. Identify repeated failures against individual accounts

```spl
index=main EventCode=4625
| stats count by TargetUserName, IpAddress
| where count >= 5
| sort - count
```

Purpose: Highlight repeated failures that may indicate brute force activity. The threshold is an example and should be tuned to the environment.

### C. Identify password spraying patterns

```spl
index=main EventCode=4625
| stats dc(TargetUserName) as affected_accounts count by IpAddress
| where affected_accounts >= 5
| sort - affected_accounts
```

Purpose: Identify a source address associated with failed logons against multiple accounts.

### D. Review successful logons

```spl
index=main EventCode=4624
| stats count by TargetUserName, IpAddress, LogonType
| sort - count
```

Purpose: Review successful authentication activity and identify logins that require further investigation.

### E. Investigate failed and successful authentication together

```spl
index=main (EventCode=4625 OR EventCode=4624)
| stats count by EventCode, TargetUserName, IpAddress
| sort TargetUserName
```

Purpose: Compare failed and successful authentication activity. Further time-based correlation is required to establish whether a successful login followed suspicious failures.

## 7. Investigating a Potentially Successful Attack

A successful login after repeated failures deserves attention, but it does not automatically prove an account was compromised.

My investigation process:

1. Identify the affected account.
2. Review the source IP address and location context.
3. Compare failed and successful login timestamps.
4. Check whether the successful login came from an unfamiliar source.
5. Examine the logon type and authentication package.
6. Review subsequent process and network activity.
7. Check for access to sensitive resources or unusual remote connections.
8. Determine whether the activity is legitimate or suspicious.

If compromise is reasonably suspected, I would follow the organization's incident response procedures, escalate the incident, and recommend appropriate containment actions.

## 8. Common Detection Challenges

- Legitimate users can generate repeated failed logins because of forgotten passwords.
- Applications and services can generate repeated authentication failures.
- VPNs and shared infrastructure can make source IP attribution difficult.
- Password spraying may be distributed across multiple IP addresses.
- Attackers may slow down attempts to avoid simple threshold-based detection.
- A successful login alone does not prove malicious access.

A good investigation considers the full authentication context instead of relying on a single event.

## 9. MITRE ATT&CK Mapping

| Technique | ID | Description |
|---|---|---|
| Brute Force | T1110 | Repeated password guessing |
| Password Guessing | T1110.001 | Guessing passwords against accounts |
| Password Cracking | T1110.002 | Recovering passwords from password hashes |
| Password Spraying | T1110.003 | Trying a limited number of passwords across multiple accounts |
| Credential Stuffing | T1110.004 | Using previously exposed username and password combinations |

## 10. Key Lessons Learned

Through studying and investigating these authentication attack patterns, I learned:

- How brute force and password spraying differ.
- How attackers generate suspicious authentication patterns.
- How Windows records failed and successful authentication attempts.
- How to interpret Event IDs 4625 and 4624.
- How logon types help provide authentication context.
- How to identify suspicious source IP addresses and targeted accounts.
- How to think about detection logic using Splunk SPL.
- How to investigate a successful login following repeated failures.
- Why authentication events must be correlated with endpoint and network activity.
- Why false positives and legitimate authentication failures must be considered.
- How to approach an authentication incident using a structured SOC investigation process.

## 11. Conclusion

Brute force and password spraying are common techniques used to gain unauthorized access to accounts.

Understanding their behaviour, recognizing authentication patterns, and correlating Windows Security events are important skills for a SOC analyst.

This project strengthened my understanding of authentication attack detection, Windows event investigation, Splunk detection logic, and incident response.

---

**Project:** SOC Attack Detection and Investigation  
**Attack Number:** 02  
**Category:** Authentication Attacks  
**Focus:** Detection, Investigation and Incident Response
