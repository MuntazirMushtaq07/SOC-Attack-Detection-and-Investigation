# Attack 18 – Cross-Site Request Forgery (CSRF) Detection and Investigation

## 1. Overview

Cross-Site Request Forgery (CSRF) is a web application vulnerability in which an attacker tricks an authenticated user's browser into sending an unwanted request to a website where the user is already logged in.

If the application does not properly validate the request, it may perform an action using the victim's existing authenticated session.

## 2. Objectives

- Understand how CSRF works.
- Identify potential impacts of CSRF.
- Understand the difference between CSRF, XSS and SSRF.
- Identify suspicious activity through web application logs.
- Understand how developers prevent CSRF.

## 3. How CSRF Works

A typical CSRF scenario:

1. A user logs in to a trusted website.
2. The browser maintains an authenticated session.
3. The user visits a malicious website.
4. The malicious website tricks the browser into sending an unwanted request to the trusted website.
5. If proper CSRF protections are missing, the application may process the request using the user's existing session.

## 4. Potential Impact

Depending on the application's functionality and security controls, CSRF may allow unauthorized actions such as:

- Changing account information.
- Changing an email address.
- Modifying account settings.
- Performing unauthorized transactions.
- Triggering other actions available to the authenticated user.

CSRF does not automatically expose the user's password or give the attacker complete access to their computer.

## 5. SOC Detection Indicators

A SOC analyst may investigate:

- Unexpected account or profile changes.
- Unusual transactions or other sensitive actions.
- Requests made through authenticated user sessions.
- Suspicious request patterns in web server logs.
- Failed or missing CSRF-token validation.
- Unexpected changes shortly after a user visits an untrusted website.

**Important:** An unusual authenticated request alone does not prove CSRF. The analyst must establish whether the request was unauthorized and whether the application actually performed the action.

## 6. Logs and Evidence Sources

| Source | What to investigate |
|---|---|
| Web server logs | HTTP requests, endpoints, timestamps and source IPs |
| Application logs | Account changes and sensitive actions |
| Authentication logs | User identity and session activity |
| WAF logs | Suspicious requests and security-rule decisions |
| Application security logs | CSRF-token validation results |

The availability of these records depends on the application's logging configuration.

## 7. SOC Investigation Workflow

1. Identify the affected user and account.
2. Find the suspicious HTTP request and timestamp.
3. Identify the requested endpoint and action.
4. Review the user's authentication and session activity.
5. Check whether CSRF-token validation was performed and whether it failed.
6. Determine whether the application completed the requested action.
7. Check for additional unauthorized account activity.
8. Preserve relevant logs and escalate according to incident-response procedures.

## 8. Example Investigation Scenario

An employee reports that their company portal email address changed without their knowledge.

A SOC analyst should:

- Identify the affected account.
- Review the account-change event.
- Find the corresponding HTTP request.
- Check the session and authentication records.
- Review CSRF protection and validation results.
- Confirm whether the change was unauthorized.
- Escalate and follow the organization's response procedures.

The analyst should not label the incident as CSRF until the available evidence supports that conclusion.

## 9. How Developers Prevent CSRF

Common prevention methods include:

- **CSRF tokens:** Require a valid, unpredictable token with sensitive requests.
- **SameSite cookies:** Restrict when browsers send session cookies with cross-site requests.
- **Origin and Referer validation:** Check the origin of sensitive requests.
- **Re-authentication:** Require additional verification for particularly sensitive actions.
- **Appropriate HTTP methods:** Do not use GET requests for actions that modify important data.

These protections should be implemented together where appropriate.

## 10. Difference Between CSRF, XSS and SSRF

| Attack | Main idea |
|---|---|
| CSRF | Tricks a user's browser into sending an unwanted authenticated request. |
| XSS | Injects malicious JavaScript that executes in a user's browser. |
| SSRF | Tricks a vulnerable server into making unintended requests. |

## 11. Key SOC Lessons

- CSRF abuses an authenticated user's browser session.
- Sensitive account actions should be investigated carefully.
- Web and application logs help reconstruct suspicious requests.
- CSRF-token validation is an important investigation point.
- An unusual request does not automatically confirm a successful attack.
- Analysts should verify whether the requested action was actually completed.

## 12. Project Scope and Limitations

This project documents my learning of CSRF concepts, potential impacts, detection indicators and SOC investigation methods.

It is a learning and investigation-documentation exercise. No live CSRF attack simulation, vulnerable application exploitation or confirmed account compromise was performed.

No live Splunk detection searches were validated as part of this exercise.

## 13. Conclusion

This topic helped me understand how CSRF can abuse an authenticated browser session and why SOC analysts need to investigate suspicious web requests, session activity and application-level security controls before confirming an incident.
