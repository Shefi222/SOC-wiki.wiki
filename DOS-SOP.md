# Denial of Service Attack Detection - Standard Operating Procedure

## Overview
This wiki document outlines the standard procedure for detecting Denial of Service (DoS) attacks on network infrastructure using TippingPoint IPS.

## Key Definitions

| Term | Definition |
|------|------------|
| **Denial of Service (DoS) Attack** | An attack designed to overwhelm a system's resources, making it unavailable to legitimate users by flooding it with traffic or requests |
| **TippingPoint IPS** | Intrusion Prevention System that detects and blocks network-based threats, including DoS attacks |
| **Attacker Address** | The IP address from which the DoS attack is originating |
| **Device Custom String** | Custom fields in the security event logs that contain additional information about the attack |

## Detection Mechanism

### Use Case: Detecting Denial of Service Attack on Network Infrastructure

#### Trigger Condition
The system identifies a potential DoS attack when:
- A security event matches the "TippingPoint SMS Denial of Service Attacks" filter
- AND the event does not match any "All Network Based Suppression Lists"

#### Alert Threshold
An alert is triggered when the system detects:
- 1 matching event within a 2-minute timeframe

#### Purpose
This detection rule is specifically designed to identify potential DoS attack attempts against network infrastructure based on TippingPoint IPS logs. Note that this rule focuses on detection only, not mitigation.

## Data Collection

### Key Data Elements Captured During Detection

When a DoS attack is detected, the following data points are collected for analysis:

| Data Element | Description |
|--------------|-------------|
| Attacker Host Name | Name of the host initiating the attack |
| Attacker User Name | Username associated with the attacking system (if available) |
| Target User Name | Username of the targeted system (if applicable) |
| Target Network Zone | Network segment being targeted |
| Attacker Zone Resource | Network resources being used by the attacker |
| Attacker Address | Source IP address of the attack |
| Device Custom String5 | Additional custom information about the attack |
| Target Host Name | Name of the targeted host |
| Target Service Port | Port number being targeted |
| Target Address | Destination IP address of the attack |
| Target Zone Resource | Network resources being targeted |
| Device Custom String1 | Additional custom information about the attack |
| Customer Resource | Customer-specific resource information |

## Implementation Reference

### Rule Location
The detection rule is located at:
```
/All Rules/Real-time Rules/MSSP/ENC/Use cases/Network protection/Detecting Denial of service attack/TippingPoint IPS DoS Attacks
```

## Response Procedures

When a DoS attack is detected:

1. Review all captured data elements to understand the attack scope
2. Identify the source and target of the attack
3. Assess the potential impact on network resources
4. Follow the organization's incident response plan for DoS attacks

---

**Last Updated:** April 29, 2025