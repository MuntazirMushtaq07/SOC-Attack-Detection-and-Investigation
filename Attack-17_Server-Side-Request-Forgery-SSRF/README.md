# Attack 17 – Server-Side Request Forgery (SSRF) Detection and Investigation

## 1. Overview

Server-Side Request Forgery (SSRF) is a web application vulnerability in which an attacker tricks a server into sending requests to unintended destinations.

Instead of accessing a destination directly, the attacker abuses the vulnerable application's server to make the request on their behalf.

Depending on the server's network access and permissions, SSRF may expose internal services, sensitive information, or cloud metadata.

## 2. Objectives

- Understand how SSRF works.
- Identify potential SSRF indicators.
- Understand how to investigate suspicious server-side requests.
- Identify relevant web, network, DNS, and endpoint logs.
- Understand the potential impact and prevention methods.

## 3. How SSRF Works

Consider a website that allows users to submit a URL so the application can retrieve an image.

A normal workflow:

1. A user submits an image URL.
2. The application server sends a request to that URL.
3. The server retrieves the image.
4. The website displays the result.

If the application does not properly validate the destination, an attacker may manipulate the submitted URL and cause the server to contact an unintended destination.

This could include internal services that are not directly accessible from the public internet.

## 4. Potential Impact

SSRF may allow an attacker to:

- Access internal services and applications.
- Retrieve sensitive information from internal endpoints.
- Interact with services that trust requests from the application server.
- Access cloud metadata services in vulnerable environments.
- Gather information that could support further attacks.

The actual impact depends on the application's permissions, network configuration, and the destination accessed.

## 5. SSRF Detection Indicators

| Evidence source | Indicators to investigate |
|---|---|
| Web server logs | Unexpected URLs submitted to URL-fetching features |
| Application logs | Unusual server-side URL retrieval requests |
| Firewall logs | Unexpected connections from application servers |
| DNS logs | Unusual DNS lookups initiated by application servers |
| EDR / Sysmon | Unexpected processes or network connections |
| Cloud logs | Unusual requests to cloud metadata services |

### Important Indicators

- Application servers connecting to unexpected internal destinations.
- Repeated requests to unusual URLs.
- Requests involving internal services that users normally cannot access.
- Unexpected outbound connections from web application processes.
- Unusual DNS lookups associated with URL-fetching activity.

A suspicious request or unusual connection alone does not confirm SSRF. The analyst must correlate the evidence.

## 6. SOC Investigation Workflow

### Step 1 – Identify the suspicious request

- Review web server and application logs.
- Identify the submitted URL and requesting user or session.
- Record the request time and affected application.

### Step 2 – Examine the destination

- Determine whether the destination is public or internal.
- Check whether it belongs to an expected application workflow.
- Identify whether the destination is a sensitive internal service.

### Step 3 – Check server-side activity

- Review firewall and network connection logs.
- Identify whether the application server actually connected to the destination.
- Examine DNS activity where relevant.

### Step 4 – Determine the impact

- Check whether the server received sensitive information.
- Review application and cloud logs for evidence of metadata or internal-service access.
- Determine whether further suspicious activity followed.

### Step 5 – Document and escalate

- Record the timeline, source, destination, and affected application.
- Preserve relevant logs.
- Escalate confirmed or suspected exposure according to incident response procedures.

## 7. Example Investigation Scenario

A company website provides a feature that retrieves images from URLs submitted by users.

The SOC team notices unusual requests through this feature. Around the same time, the application server makes unexpected connections to an internal service.

The analyst should:

1. Identify the submitted URL.
2. Review the application logs.
3. Correlate the request with outbound firewall and network logs.
4. Determine whether the internal service was accessed.
5. Check whether sensitive information was returned or exposed.
6. Escalate according to the findings.

The unusual connection is an investigative lead, not automatic proof of successful SSRF.

## 8. Prevention and Mitigation

Developers and security teams can reduce SSRF risk through:

- Allowlisting approved destinations.
- Blocking requests to internal and sensitive network ranges unless explicitly required.
- Validating URLs and destination IP addresses.
- Checking DNS resolution and redirects to prevent validation bypasses.
- Restricting outbound network access from application servers.
- Using appropriate cloud metadata protections.
- Logging and monitoring server-side requests.

Input validation alone may not be sufficient. Application-level controls should be combined with network restrictions.

## 9. MITRE ATT&CK Reference

- **T1190 – Exploit Public-Facing Application:** Relevant when SSRF results from exploitation of a public-facing application vulnerability.

SSRF is a vulnerability class; it does not automatically map to every attacker action or imply that a particular ATT&CK technique was confirmed.

## 10. Key SOC Lessons

- SSRF causes a server to make unintended requests.
- Internal services may be exposed even when they are not publicly accessible.
- Network logs can reveal unexpected server connections.
- Application logs help connect a submitted URL to server activity.
- Analysts must verify whether the destination was reached and whether sensitive information was exposed.
- Correlation is essential before declaring an incident confirmed.

## 11. Project Scope and Limitations

This project documents SSRF concepts, potential impact, detection indicators, and a SOC investigation workflow.

It is a learning and investigation-documentation exercise.

No live SSRF attack was performed, no vulnerable application was exploited, and no successful internal-service or cloud-metadata access was demonstrated. No Splunk detection searches were validated.

## 12. Conclusion

Understanding SSRF helps SOC analysts investigate suspicious server-side requests and identify attempts to access internal resources through vulnerable web applications.

The main lesson is to correlate the original web request with actual server-side network activity and evidence of access or exposure before confirming an SSRF incident.
