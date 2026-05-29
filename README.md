# Username-Enumeration-via-Subtly-Different-Responses
This repository documents the methodology used to identify a Username Enumeration vulnerability caused by inconsistent authentication responses during a controlled security assessment environment.  The assessment demonstrates how subtle variations in application responses can disclose the existence of valid user accounts,
Vulnerability Classification
Category	Value
Vulnerability Type	Username Enumeration
OWASP Category        	Broken Authentication
Severity	              Medium
CWE	CWE-204:            Observable Response Discrepancy
Impact                	User Account Discovery


Objective

The objective of this assessment was to determine whether the target application's authentication mechanism exposed information about valid usernames through inconsistent error responses

Testing Methodology
1. Authentication Request Capture

An invalid login attempt was submitted while intercepting traffic using Burp Suite.

Example request:

POST /login HTTP/1.1

username=testuser

password=invalidpassword

The request was forwarded to Burp Intruder for automated analysis.
2. Username Enumeration Testing

A list of candidate usernames was supplied as payloads within Burp Intruder.

The application responses were analyzed using:

Burp Intruder
Grep Extract
Response Comparison

The assessment focused on identifying subtle differences in authentication error messages.

3. Response Analysis

Most authentication attempts returned:

Invalid username or password.

A valid username generated a slightly different response format, revealing an observable discrepancy.

This inconsistency allowed identification of a legitimate account without possessing valid credentials.

4. Password Discovery

After confirming a valid username, password testing was performed against the identified account.

Successful authentication was identified through:

HTTP 302 Redirect Response
Session Creation
Access to Authenticated Resources
Security Impact

Username enumeration enables attackers to:

Identify valid user accounts
Improve password attack efficiency
Reduce brute-force attack complexity
Support credential stuffing attacks
Increase effectiveness of phishing campaigns

Although no direct account compromise occurs during enumeration, it significantly reduces uncertainty for an attacker.

Root Cause

The vulnerability exists because the application generates distinguishable responses depending on whether a username exists within the system.

Examples include:

Different error messages
Typographical variations
Different response lengths
Timing discrepancies
Different HTTP status codes
Remediation Recommendations
Implement Generic Error Messages

Avoid disclosing whether a username exists.

Example:

"Invalid username or password."

The same message should be returned for all authentication failures.

Standardize Response Behavior

Ensure consistency in:

Status Codes
Response Length
Error Messages
Processing Time
Implement Rate Limiting

Protect authentication endpoints against automated enumeration attempts.

Enable Account Monitoring

Detect and investigate abnormal authentication patterns.

Tools Used
Burp Suite Community Edition
Burp Intruder
HTTP Response Analysis
Authentication Testing Techniques
Key Learning Outcomes
Authentication responses must be carefully reviewed for information leakage.
Small response variations can create exploitable attack paths.
Burp Suite Intruder can effectively identify subtle response anomalies.
Secure authentication design requires consistent failure handling.
Disclaimer

This repository is intended solely for educational purposes and authorized security testing environments. All testing was conducted within a legal training platform designed for cybersecurity education.
