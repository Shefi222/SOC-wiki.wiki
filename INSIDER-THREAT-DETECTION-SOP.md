# Insider Threat Detection - Standard Operating Procedure

## Overview
This wiki document outlines the standard procedures for detecting various types of insider threats through monitoring of network and system activities.

## Key Definitions

| Term | Definition |
|------|------------|
| **Port Scan** | A technique used to identify open ports and services on a network host by systematically sending packets to each port and analyzing responses |
| **Reconnaissance** | Information gathering activities conducted to identify potential targets and vulnerabilities before launching an attack |
| **Insider Threat** | A security risk that originates from within the organization, typically from employees, contractors, or other trusted individuals who have legitimate access to systems |
| **Internal Network Ranges** | Private IP address ranges (10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16) typically used within an organization's network |

## Detection Mechanisms

### Use Case 1: Reconnaissance Scan from Internal Host (Portscan)

#### Trigger Conditions
The system identifies a potential internal reconnaissance when:
- Activity is categorized as reconnaissance
- Activity technique is identified as port scanning
- The source IP is not in the trusted list
- The source IP belongs to internal network ranges (10.0.0.0/8, 172.16.0.0/12, or 192.168.0.0/16)

#### Alert Threshold
An alert is triggered when:
- 3 matching events with the same target port and attacker address (but different target hosts) occur within 5 minutes

#### Purpose
This detection identifies when an internal user or system is conducting port scans against multiple internal targets, which may indicate reconnaissance activity by an insider or a compromised internal system.

#### Rule Location
```
/All Rules/Real-time Rules/MSSP/ENC/Use cases/Network protection/Insider Threats/Reconnaissance Scan Detected from Internal Host
```

### Use Case 2: System Log Deletion Attempt - Windows Server

#### Trigger Conditions
The system identifies potential log tampering when:
- Windows audit log/event log clearing is detected
- The target is a high-value asset

#### Alert Threshold
An alert is triggered when:
- 5 matching events occur within 30 seconds

#### Purpose
This detection identifies attempts to delete audit logs on Windows servers, which is often done to cover tracks after malicious activity.

#### Rule Location
```
/All Rules/Real-time Rules/MSSP/ENC/Use cases/Network protection/Insider Threats/System Log Deletion Attempt
```

### Use Case 3: System Log Deletion Attempt - Unix Server

#### Trigger Conditions
The system identifies potential log tampering when:
- Unix log deletion is detected
- The target is a high-value asset

#### Alert Threshold
An alert is triggered when:
- 5 matching events occur within 30 seconds

#### Purpose
This detection identifies attempts to delete audit logs on Unix servers, which is often done to cover tracks after malicious activity.

#### Rule Location
```
/All Rules/Real-time Rules/MSSP/ENC/Use cases/Network protection/Insider Threats/System Log Deletion Attempt
```

### Use Case 4: Windows System Time Changed

#### Trigger Conditions
The system identifies time manipulation when:
- Windows security event ID 520 or Microsoft-Windows-Security-Auditing:4616 is detected

#### Alert Threshold
An alert is triggered when:
- 1 matching event occurs within 1 second

#### Purpose
This detection identifies changes to system time on Windows servers, which may indicate attempts to manipulate logs or timestamps.

#### Rule Location
```
/All Rules/Real-time Rules/MSSP/ENC/Use cases/Network protection/Insider Threats/Windows System Time Changed
```

### Use Case 5: Unix System Time Changed

#### Trigger Conditions
The system identifies time manipulation when any of these events are detected:
- Write activity to identity files
- Unix time change
- System time has changed

#### Alert Threshold
An alert is triggered when:
- 1 matching event occurs within 2 minutes

#### Purpose
This detection identifies changes to system time on Unix servers, which may indicate attempts to manipulate logs or timestamps to hide malicious activity.

#### Rule Location
```
/All Rules/Real-time Rules/MSSP/ENC/Use cases/Network protection/Insider Threats/Unix System Time Changed
```

### Use Case 6: Unsuccessful Login Attempt to Critical Asset

#### Trigger Conditions
The system identifies potential unauthorized access attempts when any of these events are detected on high-value assets:
- Failed local password attempts
- Windows user logon failures (various types)
- Failed password attempts via SSH
- Invalid user attempts
- Failed login due to location
- Other failed login events

#### Alert Threshold
An alert is triggered when:
- 5 matching events occur within 30 seconds

#### Purpose
This detection identifies repeated login failures targeting critical systems, which may indicate attempted unauthorized access by insiders.

#### Rule Location
```
/All Rules/Real-time Rules/MSSP/ENC/Use cases/Network protection/Insider Threats/Unsuccessful Login Attempt to Critical Asset
```

## Response Procedures

When a potential insider threat is detected:

1. Verify the alert details and context
2. Determine if the activity is legitimate or authorized
3. If suspicious, monitor the user/system for additional anomalous behavior
4. Escalate according to severity and asset criticality
5. Document findings and actions taken

## Risk Mitigation Strategies

To reduce insider threat risks:

1. Implement the principle of least privilege
2. Monitor privileged user activities
3. Deploy data loss prevention solutions
4. Conduct regular security awareness training
5. Perform periodic access reviews
6. Implement separation of duties for critical functions

