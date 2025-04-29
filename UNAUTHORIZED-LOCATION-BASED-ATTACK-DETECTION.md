# Unauthorized Location-Based Attack Detection - Standard Operating Procedure

## Overview

This wiki document outlines the standard procedures for detecting unauthorized access attempts from suspicious geographic locations.

### Attack Category
Unauthorized Location-Based Attack, Location-Based Attack

### Description
An unauthorized location-based attack occurs when access to an organization's systems is attempted from a geographic location that is not permitted or expected for the user. This may involve the use of stolen credentials or location-masking tools such as VPNs. 

Monitoring IP addresses and geolocation data is essential for identifying unusual access patterns and preventing unauthorized entry into the system.

## Detection Mechanisms

### Use Case 1: Login Attempt Detected from Two Geographic Locations

#### Trigger Conditions
The system identifies suspicious activity when:
- Successful authentication events occur
- A valid target username is present
- The authentication events are not correlation events
- Valid geographic country information is available for the source

#### Alert Threshold
An alert is triggered when:
- 2 matching events occur within 10 minutes
- The events share the same target username
- The events originate from different countries (unique country codes)

#### Purpose
This detection mechanism identifies potential credential theft or account sharing by alerting when a single user account is used to log in from two different countries within a short timeframe, which would be physically impossible for a legitimate user.

#### Rule Location
```
/All Rules/Real-time Rules/MSSP/ENC/Use cases/Remote access monitoring/Unauthorized location-based access/Login Attempt Detected from Two Geo Location
```

### Use Case 2: VPN Access from Suspicious Country

#### Trigger Conditions
The system identifies suspicious VPN access when:
- The device product is Cisco ASA
- The event is not a correlation event
- The device vendor is CISCO
- The event involves VPN activity (Device Event Class IDs: 722032, 722034, 722033, or starts with 611, or equals 716001)
- The source country is not in the "Valid VPN Countries" active list

#### Alert Threshold
An alert is triggered when:
- 1 matching event occurs within 1 minute

#### Data Correlation
The system correlates events based on:
- Unique attacker geographic country name
- Identical target username
- Target geographic country name
- Target address
- Customer resource information

#### Purpose
This detection mechanism identifies VPN connections originating from countries that are not approved for VPN access, which might indicate credential theft or unauthorized access attempts.

#### Rule Location
```
/All Rules/Real-time Rules/MSSP/ENC/Use cases/Remote access monitoring/Unauthorized location based access/VPN Access from Suspicious Country
```

## Response Procedures

When unauthorized location-based access is detected:

### For Multiple Geographic Locations:

1. Verify the legitimacy of both login attempts
2. Contact the user to confirm their location and activities
3. If suspicious, immediately lock the affected account
4. Check for additional compromised credentials
5. Investigate other activities from the suspicious source

### For Suspicious VPN Access:

1. Verify if the access is legitimate (e.g., traveling employee)
2. Block the VPN connection if unauthorized
3. Implement additional authentication for the affected user
4. Review VPN logs for other suspicious connections from the same country
5. Update the geolocation policy if necessary

## Risk Mitigation Strategies

To reduce the risk of unauthorized location-based access:

1. Implement geo-fencing for critical systems
2. Deploy location-based access controls for authentication
3. Require multi-factor authentication for connections from unusual locations
4. Maintain up-to-date lists of approved countries for VPN access
5. Conduct regular user awareness training on secure remote access practices

## Compliance Considerations

Location-based access monitoring supports compliance with various regulatory frameworks including:

- PCI DSS (Requirement 10.6 - Review logs and security events)
- GDPR (Article 32 - Security of processing)
- ISO 27001 (Access control measures)
