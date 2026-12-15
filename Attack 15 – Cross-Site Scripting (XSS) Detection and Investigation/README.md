# Attack 15 – Cross-Site Scripting (XSS) Detection and Investigation

## 1. Overview

Cross-Site Scripting (XSS) is a web application vulnerability that allows an attacker to inject malicious JavaScript into a website. When another user visits the affected page or interacts with the vulnerable application, the injected script may execute in their browser.

XSS can affect users, expose session information, manipulate webpage content, and perform actions within a user's authenticated session.

In this project, I studied the main types of XSS, how they affect users, how SOC analysts can investigate suspicious activity, and how developers can reduce the risk.

## 2. Project Objectives

- Understand Cross-Site Scripting and its impact.
- Learn the three main types of XSS.
- Identify suspicious activity in web server and WAF logs.
- Understand how SOC analysts investigate suspected XSS.
- Learn basic XSS prevention methods.
- Understand why an alert alone does not confirm successful exploitation.

## 3. Types of Cross-Site Scripting

### 3.1 Stored XSS

Stored XSS occurs when malicious content is saved by a vulnerable website.

For example, an attacker submits malicious content through a comment or profile field. When another user opens the affected page, the browser may execute the injected script.

**Potential impact:**
- Affect multiple visitors.
- Manipulate webpage content.
- Attempt to access session information available to the script.
- Perform actions within a victim's authenticated session.

### 3.2 Reflected XSS

Reflected XSS occurs when malicious input is included in a request and immediately reflected in the website's response.

For example, an attacker sends a specially crafted link to a victim. If the application handles the input unsafely, the browser may execute the injected script.

### 3.3 DOM-Based XSS

DOM-Based XSS occurs when client-side JavaScript processes untrusted input unsafely and causes malicious script execution in the browser.

It can involve URL parameters or other user-controlled data being handled through unsafe DOM operations.

## 4. Potential Impact of XSS

Depending on the vulnerability and application design, XSS may allow an attacker to:

- Access session information that is exposed to browser scripts.
- Perform actions as the authenticated user.
- Modify webpage content.
- Redirect users to malicious websites.
- Display fake login forms to collect credentials.

XSS does not automatically provide access to the victim's entire computer or the application's database.

## 5. XSS Detection Indicators

A SOC analyst may investigate the following indicators:

| Evidence source | Suspicious activity |
|---|---|
| Web server logs | Unusual input in URL parameters and requests |
| WAF logs | Alerts for suspected script injection |
| Application logs | Suspicious submitted content |
| Browser / EDR telemetry | Unexpected browser activity or redirects |
| Network logs | Unexpected connections to unfamiliar domains |

A suspicious request or WAF alert does not automatically confirm successful XSS.

## 6. SOC Investigation Workflow

When investigating a suspected XSS incident:

1. Review the WAF alert and identify the affected application.
2. Examine the web request, URL parameters and submitted content.
3. Determine whether the request was blocked or reached the application.
4. Check whether the suspicious content was stored or reflected.
5. Investigate whether a user's browser loaded the affected content and executed the script.
6. Review unexpected redirects, network activity and browser behaviour.
7. Check for possible session misuse or suspicious account activity.
8. Document findings and escalate according to organizational procedures.

## 7. XSS Prevention Methods

Developers can reduce XSS risk through several security practices.

### 7.1 Output Encoding

Display user-provided input as text rather than allowing it to be interpreted as executable HTML or JavaScript.

### 7.2 Input Validation

Validate user input against the expected format and reject unexpected or invalid data.

Input validation is useful, but it is not sufficient by itself to prevent XSS.

### 7.3 Safe DOM Handling

Avoid unsafe DOM operations that interpret untrusted input as HTML or executable content. Prefer safe methods that treat user input as text.

### 7.4 Content Security Policy (CSP)

Use a properly configured Content Security Policy to restrict which scripts a browser is allowed to execute. CSP provides an additional layer of protection rather than replacing secure coding practices.

## 8. Investigation Scenarios

### Scenario 1: Stored XSS

A WAF generates an alert involving suspicious content submitted to an employee profile page.

**Investigation:**
- Check whether the content was stored.
- Identify which users accessed the affected page.
- Determine whether a browser executed the content.
- Check for suspicious activity involving affected sessions.

### Scenario 2: Reflected XSS

An employee receives a suspicious link containing unusual URL parameters.

**Investigation:**
- Review the URL and web server logs.
- Determine whether the application reflected the submitted input.
- Check whether the employee opened the link.
- Investigate possible browser execution and subsequent activity.

### Scenario 3: DOM-Based XSS

An application processes URL input through client-side JavaScript.

**Investigation:**
- Review the relevant application behaviour.
- Identify unsafe handling of user-controlled input.
- Determine whether the browser executed unexpected script content.
- Document the affected page and potential impact.

## 9. Key SOC Lessons

- Stored, Reflected and DOM-Based XSS work differently.
- A WAF alert does not prove successful exploitation.
- Web server, application, browser and network evidence should be correlated.
- Investigators should determine whether the script actually executed.
- Output encoding and safe DOM handling are important prevention measures.
- Findings should be documented before concluding that an incident occurred.

## 10. Project Scope and Limitations

This project was completed as a cybersecurity learning and detection-documentation exercise.

It covered:
- XSS concepts and attack types.
- Potential impact on website visitors.
- SOC detection indicators and investigation workflow.
- Basic developer prevention methods.
- Scenario-based investigation exercises.

**Limitations:**
- No live XSS attack simulation was performed.
- No vulnerable web application was exploited.
- No real user session or account compromise was observed.
- No confirmed XSS incident was investigated.
- No live SIEM detection was validated.

## 11. Conclusion

This project helped me understand how Cross-Site Scripting can affect web application users and how a SOC analyst can investigate suspected XSS activity.

One important lesson is that detecting suspicious input is only the beginning. An analyst must investigate whether the application was vulnerable, whether the browser executed the script, and whether any user or session was affected.

The focus was on understanding the attack, identifying useful evidence, and following a structured investigation process.
