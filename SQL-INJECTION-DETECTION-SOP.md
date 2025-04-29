# SQL Injection Detection - Standard Operating Procedure

## Overview

This wiki document outlines the standard procedure for detecting SQL injection attacks targeting database systems.

### Attack Category
SQL Injection, Code Injection Attack

### Description
An SQL injection attack occurs when malicious SQL code is inserted into an application's input fields to manipulate the backend database. This can lead to unauthorized access, data leakage, or modification of sensitive information. 

Attackers often exploit weak input validation or improperly handled queries. Implementing input sanitization, using parameterized queries, and monitoring database activity are essential to detect and prevent SQL injection attempts.

## Detection Mechanism

### Use Case: SQL Injection Event Detection

#### Trigger Conditions
The system identifies potential SQL injection attacks when:
- Events match the "SQL Injection" filter pattern
- The target system is categorized as a database asset

#### Specific Detection Filters
The system looks for TippingPoint device events with the following class IDs:
- 17115389
- 17107965
- 17113677
- 17107789
- 17106940
- 17107787

#### Alert Threshold
An alert is triggered when:
- 1 matching event occurs within 2 minutes

#### Data Correlation
The system correlates events based on numerous fields including:
- Attacker hostname and address
- Target zone information
- Target port and address
- Custom string fields
- Network resource information

#### Purpose
This detection rule identifies potential SQL injection attacks targeting database systems by monitoring network traffic for known SQL injection signatures and patterns.

#### Rule Location
```
/All Rules/MSSP/ENC/Use cases/Web portal monitoring/SQL injections/SQL Injection Events
```

## Common SQL Injection Techniques

The detection system is configured to identify various SQL injection techniques including:

1. **Boolean-based blind SQL injection**
2. **Time-based blind SQL injection**
3. **Error-based SQL injection**
4. **UNION query-based SQL injection**
5. **Stacked queries SQL injection**

## Response Procedures

When a potential SQL injection attack is detected:

1. Verify the alert details and context
2. Examine the application logs for evidence of successful exploitation
3. Check database logs for suspicious queries or unauthorized access
4. Isolate affected systems if active exploitation is confirmed
5. Apply emergency patches or configuration changes to prevent further exploitation
6. Investigate the source of the attack and potential data compromise

## Risk Mitigation Strategies

To reduce the risk of SQL injection vulnerabilities:

1. Implement input validation and sanitization on all user inputs
2. Use parameterized queries or prepared statements
3. Apply the principle of least privilege to database accounts
4. Regularly patch applications and databases
5. Deploy a web application firewall (WAF)
6. Conduct regular security testing focused on injection vulnerabilities

## Detection Limitations

It's important to note that:

1. Some sophisticated SQL injection attacks might evade signature-based detection
2. Zero-day SQL injection techniques may not trigger alerts
3. Encrypted traffic may limit visibility into potential attacks
4. Custom applications might require specific detection rules

