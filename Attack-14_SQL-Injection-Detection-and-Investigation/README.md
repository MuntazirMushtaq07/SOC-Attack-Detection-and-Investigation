# Attack 14 – SQL Injection Detection and Investigation

## 1. Overview

SQL Injection (SQLi) is a web application attack in which an attacker manipulates SQL queries through improperly handled user input.

Depending on the vulnerability, an attacker may bypass authentication, access sensitive database information, or modify and delete records.

This project documents my understanding of SQL injection and how a SOC analyst can investigate suspicious activity.

## 2. Objectives

- Understand SQL injection and its potential impact.
- Learn the difference between In-band and Blind SQL Injection.
- Identify suspicious HTTP requests and parameters.
- Understand the role of Web Application Firewalls (WAFs).
- Investigate application and database logs.
- Determine whether suspicious activity resulted in unauthorized access.

## 3. Types of SQL Injection

### In-band SQL Injection

The attacker sends an injection through an application and receives the results through the same communication channel.

### Blind SQL Injection

The application does not directly display database results. An attacker attempts to infer information through differences in application responses or behaviour.

## 4. Potential Impact

SQL injection may allow an attacker to:

- Bypass application authentication.
- Access confidential database records.
- Modify or delete database information.
- Compromise application data confidentiality and integrity.

## 5. SOC Detection Indicators

| Log Source | Indicators |
|---|---|
| Web server logs | Unusual HTTP requests and parameters |
| WAF logs | SQL injection detection or blocking alerts |
| Application logs | Unexpected database errors |
| Database logs | Unusual queries or unauthorized access |
| Network logs | Unexpected connections to database services |

A suspicious request or database error alone does not confirm a successful SQL injection attack.

## 6. Investigation Workflow

1. Review the WAF alert and identify the suspicious request.
2. Examine the HTTP method, URL, parameters and source IP.
3. Identify the affected application and user session.
4. Review application logs for errors or unexpected behaviour.
5. Correlate the activity with database logs.
6. Determine whether sensitive information was accessed or modified.
7. Assess the impact and escalate according to incident response procedures.

## 7. Important Investigation Scenarios

### Scenario 1: Suspicious Request

A web application receives repeated requests containing unusual SQL syntax.

**Investigation:** Examine the request details, source, affected endpoint and corresponding application logs.

### Scenario 2: WAF Alert

A WAF generates an SQL injection alert and reports that some requests were blocked.

**Investigation:** Review the WAF action and correlate the activity with application and database logs. Do not assume that every request was successfully blocked.

### Scenario 3: Unusual Database Queries

Database logs show unexpected queries from the application's database account.

**Investigation:** Determine which application activity generated the queries and whether sensitive data was accessed or modified.

## 8. Key SOC Lessons

- A suspicious SQL pattern does not automatically confirm a successful attack.
- A WAF alert must be investigated and correlated with other logs.
- Database activity is important when determining the actual impact.
- Analysts should distinguish attempted attacks from confirmed exploitation.

## 9. Project Scope and Limitations

This project documents SQL injection concepts, detection indicators and SOC investigation workflows.

It is a learning and investigation-documentation exercise. It does not claim a live SQL injection simulation, exploitation of a vulnerable application, confirmed database compromise or validated SIEM detection.

## 10. Conclusion

This topic helped me understand how SQL injection can affect web applications and databases, and why SOC analysts need to correlate WAF, web server, application and database logs before determining whether an attack was successful.
