# SOC169 – Possible IDOR Attack Detected

## Alert Overview
- **Rule:** SOC169 – Possible IDOR Attack Detected
- **Severity:** Medium
- **Attack Type:** IDOR (Insecure Direct Object Reference)
- **Decision:** True Positive
- **Escalation:** Tier 2

---

## What is IDOR?
IDOR occurs when an application allows direct access to objects (such as user IDs)
without proper authorization checks, enabling attackers to access other users' data
by manipulating object identifiers.

---

## Initial Investigation
During log analysis, multiple HTTP requests were observed from a single source IP.
The requests contained **sequential object ID enumeration**, such as:

- id=1
- id=2
- id=3
- …

Requests were sent to **multiple endpoints**, and several responses returned
HTTP **200 OK**, indicating successful access.

---

## Source IP Reputation Check
The source IP was checked using **VirusTotal** and returned **clean reputation**.

> ⚠️ Note:
> A clean IP reputation does **not** indicate benign activity.
> IDOR attacks often originate from legitimate infrastructure and trusted IPs.

---

## Log Analysis & Evidence
Using the SIEM log management interface:

- Logs were filtered by **source IP**
- Requests showed **incremental object ID manipulation**
- Different **response sizes** were observed per request
- HTTP **200 responses** confirmed unauthorized access

These findings confirm that the attacker successfully accessed
resources belonging to multiple users.

---

## Determining Attack Success
The attack was considered **successful** based on:
- Absence of authentication errors
- Consistent HTTP 200 responses
- Data size variation across object IDs
- Access across multiple endpoints

---

## Impact Assessment
- Unauthorized data access
- Potential exposure of user information
- Increased risk due to multi-endpoint exploitation

---

## Analyst Conclusion
- **Classification:** True Positive
- **Traffic:** Malicious
- **Attack Successful:** Yes
- **Action Taken:** Escalated to Tier 2

---

## Notes
This walkthrough focuses on investigation methodology.
Sensitive payloads and personal data are intentionally excluded.
