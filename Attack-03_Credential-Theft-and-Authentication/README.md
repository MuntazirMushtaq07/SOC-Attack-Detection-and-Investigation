# Attack 03 — Credential Theft and Authentication

## 1. Introduction

In this section, I studied credential theft and Windows authentication attacks.

I wanted to understand how attackers can misuse credentials to access systems without necessarily knowing the user's actual password.

I focused on NTLM, Kerberos, Pass-the-Hash, Pass-the-Ticket, LSASS, Windows authentication events, and how a SOC analyst can identify suspicious authentication activity.

The main thing I learned is that detecting suspicious authentication is not just about looking for failed logins. We also need to understand how Windows handles authentication and what happens after an account is accessed.

## 2. What Is Credential Theft?

Credential theft happens when an attacker obtains or gains access to authentication information belonging to a user or system.

This information can include:

- Usernames and passwords
- Password hashes
- Authentication tokens
- Kerberos tickets
- Stored credentials

Attackers may use stolen credentials to access other systems, impersonate users, or move further inside an organization's network.

One important thing I learned is that an attacker does not always need the original password. Depending on the authentication mechanism, a stolen hash or ticket may also be abused.

## 3. Passwords vs. Hashes vs. Tokens vs. Tickets

I spent time understanding the difference between these because they are easy to confuse.

| Term | What it means |
|---|---|
| Password | A secret used by a user to authenticate |
| Password hash | A cryptographic representation of a password |
| Authentication token | Information used to represent an authenticated identity or session |
| Kerberos ticket | A ticket used in the Kerberos authentication process |

A hash is not the same as a password, and a Kerberos ticket is not the same as a password hash.

Understanding these differences helped me understand why different credential attacks work differently.

## 4. Understanding NTLM

NTLM is a Windows authentication protocol.

It uses a challenge-response process to verify authentication without sending the user's plain-text password over the network.

During my study, I focused on:

- How NTLM authentication works at a basic level.
- Why Windows may use NTLM in certain environments.
- How NTLM authentication appears in Windows Security logs.
- Why attackers may target NTLM-related credentials.

An important Windows event for investigating NTLM authentication is:

**Event ID 4776 — The computer attempted to validate the credentials for an account.**

For domain accounts, this event is generally recorded on the domain controller responsible for credential validation. For local accounts, it can be recorded on the local computer.

## 5. Understanding Kerberos

Kerberos is an authentication protocol commonly used in Windows Active Directory environments.

It uses tickets to authenticate users and provide access to network services.

The basic process involves:

1. A user requests authentication from the Key Distribution Center (KDC).
2. The KDC issues a Ticket Granting Ticket (TGT) after successful authentication.
3. The user requests a service ticket.
4. The service ticket is used to access the requested service.

Important Windows Event IDs:

| Event ID | Meaning |
|---|---|
| 4768 | Kerberos TGT requested |
| 4769 | Kerberos service ticket requested |
| 4771 | Kerberos pre-authentication failed |

I learned that these events are also generated during normal authentication. Their presence alone does not prove an attack.

## 6. Pass-the-Hash (PtH)

Pass-the-Hash is an authentication technique where an attacker uses a stolen password hash instead of knowing the original plain-text password.

The important point is that the attacker may be able to authenticate using the hash, depending on the protocol and environment.

From a SOC perspective, I would investigate:

- Unexpected NTLM authentication.
- Unusual logons from one system to another.
- Accounts authenticating to systems they do not normally access.
- Suspicious access to sensitive processes such as LSASS.
- Unexpected network logons and remote access activity.

**Important:** An NTLM authentication event does not automatically prove Pass-the-Hash. More evidence and correlation are required.

## 7. Pass-the-Ticket (PtT)

Pass-the-Ticket involves the misuse of Kerberos tickets to authenticate or access services.

Instead of stealing a password hash, an attacker targets an existing Kerberos ticket.

I learned that Kerberos tickets are important because they can allow access to services without repeatedly entering the user's password.

As a SOC analyst, I would look for:

- Unusual Kerberos ticket activity.
- Unexpected service ticket requests.
- Authentication from unfamiliar systems.
- Unusual account access patterns.
- Suspicious activity occurring after authentication.

**Important:** Events 4768 and 4769 are normal parts of Kerberos authentication. They do not independently confirm Pass-the-Ticket.

## 8. What Is LSASS?

LSASS stands for Local Security Authority Subsystem Service.

It is a Windows process responsible for important local security and authentication functions.

I learned that LSASS is an important target because sensitive authentication-related information may be present in its process memory, depending on Windows configuration and security protections.

From a defensive perspective, suspicious access to LSASS deserves investigation.

One useful Sysmon event is:

**Sysmon Event ID 10 — Process Access**

It can help identify processes accessing other processes, including LSASS.

However, not every LSASS access is malicious. The process, user, access details and surrounding activity must be investigated.

## 9. Windows Events I Learned to Investigate

| Event ID | What it tells me |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4648 | Explicit credentials were used |
| 4672 | Special privileges assigned to a new logon |
| 4688 | A new process was created |
| 4776 | NTLM credential validation |
| 4771 | Kerberos pre-authentication failed |
| 4768 | Kerberos TGT request |
| 4769 | Kerberos service ticket request |
| 5140 | Network share accessed |
| 5145 | Network share access check |
| Sysmon 1 | Process creation |
| Sysmon 3 | Network connection |
| Sysmon 10 | Process access |
| Sysmon 11 | File created |
| PowerShell 4104 | Script block logging, when enabled |

I also learned that Event ID 4648 means explicit credentials were used in a logon attempt. It does not automatically mean that the credentials were stolen.

Similarly, Event ID 4672 indicates special privileges were assigned. It does not prove token theft.

## 10. Splunk Investigation Examples

These are example SPL searches I studied to understand how a SOC analyst can investigate authentication activity. The actual field names depend on the data source and field extractions.

### A. Find successful logons

```spl
index=main EventCode=4624
| stats count by TargetUserName, IpAddress, LogonType
| sort - count
```

This helps review successful logons and identify accounts or source addresses that need attention.

### B. Investigate failed logons

```spl
index=main EventCode=4625
| stats count by TargetUserName, IpAddress, LogonType
| sort - count
```

This helps identify repeated failed authentication attempts.

### C. Review NTLM authentication

```spl
index=main EventCode=4624 AuthenticationPackageName=NTLM
| stats count by TargetUserName, IpAddress, Computer
```

This helps review successful logons recorded with NTLM authentication.

NTLM usage is not automatically malicious.

### D. Review Kerberos activity

```spl
index=main (EventCode=4768 OR EventCode=4769 OR EventCode=4771)
| stats count by EventCode, TargetUserName
| sort - count
```

This helps review Kerberos authentication activity and identify patterns that may require further investigation.

### E. Investigate explicit credential usage

```spl
index=main EventCode=4648
| table _time, SubjectUserName, TargetUserName, ProcessName, Computer
| sort - _time
```

This helps review where explicit credentials were used and which process was associated with the event.

### F. Investigate process access

```spl
index=main EventCode=10 TargetImage="*lsass.exe"
| table _time, SourceImage, TargetImage, GrantedAccess, Computer
| sort - _time
```

This is an example for investigating Sysmon process-access events involving LSASS. It depends on Sysmon data being collected and the relevant fields being extracted.

## 11. How I Would Investigate a Credential Theft Alert

Suppose a SIEM alert indicates suspicious authentication activity involving an employee account.

My investigation would follow these steps:

1. Identify the affected user account and the computer involved.
2. Check the authentication events and determine whether NTLM or Kerberos was used.
3. Review successful and failed logons around the alert time.
4. Check the source IP address and determine whether the system is familiar.
5. Review process creation and suspicious process-access activity.
6. Check for unusual network connections and remote access.
7. Look for access to network shares or other systems.
8. Build a timeline to understand what happened before and after authentication.
9. Determine whether the activity is legitimate or suspicious.
10. Escalate and follow the organization's incident response process if compromise is suspected.

I learned that one event is rarely enough to confirm credential theft. Correlation between authentication, endpoint and network activity is important.

## 12. Example Investigation Scenario

An employee account shows an unusual successful network logon from an unfamiliar computer.

The authentication event shows NTLM.

A SOC analyst should not immediately label this as Pass-the-Hash.

I would investigate:

- Whether the source computer is known.
- Whether the user normally accesses that system.
- Whether there were earlier failed logons.
- Whether suspicious processes were created.
- Whether LSASS access was unusual.
- Whether the account accessed network shares or other systems afterward.

If the activity is suspicious, I would collect the relevant evidence and escalate it for further investigation.

This helped me understand the difference between identifying a suspicious indicator and actually proving an attack.

## 13. Important Lessons Learned

The main things I learned from this topic:

- How Windows authentication works at a basic level.
- The difference between passwords, hashes, tokens and Kerberos tickets.
- How NTLM and Kerberos differ.
- How Pass-the-Hash and Pass-the-Ticket work conceptually.
- Why attackers may target LSASS.
- How to interpret important Windows Security Event IDs.
- How to use Sysmon events as additional investigation evidence.
- How to write Splunk searches for authentication investigations.
- Why suspicious authentication should be correlated with endpoint and network activity.
- Why a single event does not automatically confirm credential theft.

## 14. Conclusion

Credential theft is an important topic for SOC analysts because stolen authentication material can allow attackers to access systems and move further inside an organization.

This study helped me understand Windows authentication, common credential abuse techniques, important Windows Event IDs, and how to investigate suspicious authentication activity using SIEM data.

My main takeaway is that a SOC analyst should understand what happened before authentication, during authentication, and after authentication rather than relying on one alert or event.

---

**Project:** SOC Attack Detection and Investigation  
**Attack Number:** 03  
**Category:** Credential Theft and Authentication  
**Focus:** Windows Authentication, Detection and Investigation
