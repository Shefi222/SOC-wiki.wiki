# Web Server Attack Detection - Standard Operating Procedure

## Overview
This wiki document outlines the standard procedure for detecting various attacks targeting web servers using network security monitoring systems.

## Key Definitions

| Term | Definition |
|------|------------|
| **Web Server Attack** | An attempt to compromise, damage, or gain unauthorized access to a web server, its applications, or the data it hosts |
| **IPS (Intrusion Prevention System)** | A network security and threat prevention technology that examines network traffic flows to detect and prevent vulnerability exploits |
| **DDoS (Distributed Denial of Service)** | An attack where multiple compromised systems are used to target a single system, causing denial of service for users of the targeted system |
| **Privilege Escalation** | A technique used by attackers to gain elevated access to resources that are normally protected from an application or user |

## Detection Mechanism

### Use Case: Web Server Attack from External Host

#### Trigger Conditions
The system identifies a potential web server attack when any of the following events are detected against web servers or web services:

- Reconnaissance activity
- Privilege escalation attempts
- DDoS-related activity
- Security policy violations
- Traffic threshold breaches
- IPS permitted or blocked actions
- IP filter-related activity
- Denial of service attacks
- Traffic and application anomalous activity
- Vulnerability exploitation attempts
- Malicious code activity
- Other exploit attempts

#### Target Assets
The detection specifically focuses on systems categorized as:
- Web services
- Web servers

#### Alert Threshold
An alert is triggered when the system detects:
- 1 matching event within a 2-minute timeframe

#### Purpose
This detection rule provides early warning of potential web-based attacks by monitoring for a wide range of suspicious activities targeting web infrastructure.

## Implementation Reference

### Rule Location
The detection rule is located at:
```
/All Rules/Real-time Rules/MSSP/ENC/Use cases/Network protection/Web server attack/Web Server Suspicious Events
```

## Response Procedures

When a web server attack is detected:

1. Verify the attack type and target system details
2. Assess the potential impact and severity
3. Implement appropriate countermeasures based on attack type
4. Monitor affected systems for signs of compromise
5. Document the incident and response activities

