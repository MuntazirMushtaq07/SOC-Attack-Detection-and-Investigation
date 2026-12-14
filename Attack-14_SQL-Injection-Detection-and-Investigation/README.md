# Attack 14 – SQL Injection Detection and Investigation

## 1. Overview

SQL Injection (SQLi) is a web application vulnerability that occurs when an application handles user input unsafely while building database queries.

An attacker may manipulate the application's SQL query to bypass authentication, access confidential information, modify database records or delete data.

This project covers SQL injection from both an attack-understanding and SOC investigation perspective.

## 2. Objectives

- Understand how SQL Injection works.
- Learn the difference between In-Band and Blind SQL Injection.
- Understand authentication bypass.
- Learn how confidential database information can be exposed.
- Understand unauthorized modification and deletion of records.
- Identify suspicious web application activity.
- Understand how developers prevent SQL Injection.
- Learn how SOC analysts investigate suspected SQL injection.

## 3. Types of SQL Injection

### 3.1 In-Band SQL Injection

In-Band SQL Injection occurs when an attacker uses the same communication channel to send an injection and receive the results.

For example, an application may display database information directly in its response.

### 3.2 Blind SQL Injection

Blind SQL Injection occurs when an application does not directly display database query results.

Instead, an attacker attempts to infer information from differences in application behaviour, such as response content or response time.

**Key difference:** In-Band SQLi may expose results directly, while Blind SQLi requires the attacker to infer information indirectly.

## 4. Potential Impact of SQL Injection

SQL Injection can affect authentication, confidentiality, integrity and availability.

### 4.1 Authentication Bypass

A vulnerable login page may construct a query using username and password input.

Example of a normal login query:

```sql
SELECT * FROM users
WHERE username = 'USER_INPUT'
AND password = 'PASSWORD_INPUT';
```

If user input is handled unsafely, an attacker may manipulate the query's logic and potentially bypass authentication.

**Potential impact:**
- Unauthorized access to user accounts.
- Access to application features without valid authentication.
- Exposure of information available to the compromised account.

### 4.2 Unauthorized Reading of Confidential Information

An application may retrieve customer information using a database query.

Example:

```sql
SELECT name, email
FROM customers
WHERE customer_id = 101;
```

If the application is vulnerable, manipulated input may cause the query to return information beyond the intended customer's records.

**Potential impact:**
- Exposure of customer names and email addresses.
- Access to private addresses and order history.
- Exposure of confidential business information.

### 4.3 Unauthorized Modification of Database Records

An application may update a customer's delivery address using a query such as:

```sql
UPDATE customers
SET address = 'New Address'
WHERE customer_id = 101;
```

If an application constructs SQL queries unsafely, an attacker may manipulate the intended operation and cause unauthorized changes to database records.

**Potential impact:**
- Changes to customer details.
- Modification of orders or product information.
- Unauthorized changes to account-related records.

### 4.4 Unauthorized Deletion of Database Records

An application may delete a specific customer record using:

```sql
DELETE FROM customers
WHERE customer_id = 103;
```

If an application is vulnerable and its database account has sufficient permissions, manipulated input may cause unintended deletion of records.

**Potential impact:**
- Loss of customer information.
- Deletion of order records.
- Disruption of application services.
- Damage to business data.

**Important:** SQL Injection does not automatically provide unlimited database access. Its actual impact depends on the vulnerable query, database permissions and application configuration.

## 5. SQL Injection Detection Indicators

A SOC analyst may investigate the following suspicious activities:

| Source | Possible indicators |
|---|---|
| Web server logs | Unusual requests and suspicious URL parameters |
| WAF logs | SQL injection detection or blocking alerts |
| Application logs | Unexpected database errors |
| Database logs | Unusual queries or access to sensitive tables |
| Network logs | Unexpected connections between application and database systems |

These indicators require investigation and correlation. A single suspicious request does not confirm a successful attack.

## 6. How Developers Prevent SQL Injection

The primary defence against SQL Injection is using **parameterized queries (prepared statements)**.

Instead of joining user input directly into an SQL command, the application sends the query and its input values separately.

The database treats the supplied input as data rather than executable SQL instructions.

### 6.1 Unsafe Example – Directly Joining User Input

Python with SQLite:

```python
query = "SELECT * FROM users WHERE username = '" + username + "'"
cursor.execute(query)
```

This is unsafe because user input is directly added to the SQL query.

### 6.2 Safer Example – Parameterized Query

```python
query = "SELECT * FROM users WHERE username = ?"
cursor.execute(query, (username,))
```

Here, `?` is a parameter placeholder.

The username is passed separately, so it is treated as a value rather than part of the SQL command.

### 6.3 Other Prevention Measures

- Use parameterized queries throughout the application.
- Apply input validation where appropriate.
- Follow the principle of least privilege for database accounts.
- Avoid exposing detailed database errors to users.
- Keep application frameworks and database software updated.
- Use a Web Application Firewall (WAF) as an additional security layer.

**Important:** A WAF is an additional protection mechanism, not a replacement for secure application coding.

## 7. SOC Investigation Workflow

When a suspected SQL injection alert is generated, a SOC analyst should:

1. Review the alert and identify the affected application.
2. Examine the HTTP request, URL and submitted parameters.
3. Check WAF logs to determine whether the request was blocked or allowed.
4. Review web server and application logs for unusual behaviour and errors.
5. Check database logs for unexpected queries or access.
6. Determine whether sensitive information was accessed or records were modified or deleted.
7. Identify the source IP, affected user or session and relevant timestamps.
8. Correlate available evidence and escalate confirmed or high-risk activity according to organizational procedures.

## 8. Investigation Scenarios

### Scenario 1 – Suspicious Login Request

A WAF generates an SQL injection alert against a website's login page.

**SOC approach:** Review the HTTP request, WAF action and authentication logs. Determine whether an unauthorized login actually occurred.

### Scenario 2 – Possible Data Exposure

Web server logs show suspicious database-related requests, while database logs show unusual access to customer records.

**SOC approach:** Investigate which records were accessed, identify the application account and determine whether sensitive information may have been exposed.

### Scenario 3 – Possible Database Modification

An application reports suspicious SQL activity, and database audit logs show unexpected changes to customer records.

**SOC approach:** Identify the affected records, timestamps, database account and related application requests. Escalate for further investigation.

### Scenario 4 – WAF Alert but Unusual Database Activity

A WAF blocks some suspicious requests, but database logs also show unusual queries from the application account.

**SOC approach:** Do not assume the WAF blocked everything. Investigate whether other requests succeeded and whether the database was affected.

## 9. Key SOC Lessons

- SQL Injection can affect authentication, confidentiality, integrity and availability.
- In-Band and Blind SQL Injection work differently.
- Suspicious HTTP requests do not automatically confirm successful exploitation.
- WAF alerts must be correlated with application and database evidence.
- Database permissions can limit the potential impact.
- Parameterized queries are the primary developer defence.

## 10. Project Scope and Limitations

This project is a learning and investigation-documentation exercise.

It covers SQL Injection concepts, common impacts, detection indicators, SOC investigation workflows and prevention methods.

No live SQL injection simulation, vulnerable application exploitation, confirmed database compromise or validated Splunk detection was performed as part of this documentation.

## 11. Conclusion

Through this topic, I learned that SQL Injection is not limited to bypassing website login pages. Depending on the vulnerability and database permissions, it can also expose confidential information, modify records or delete data.

I also learned how SOC analysts investigate these activities by correlating web server, WAF, application and database logs, and how developers reduce the risk through parameterized queries and secure coding practices.
