# Illegal Account Creation Detection Guidelines

## Overview

This document outlines the detection criteria and response procedures for unauthorized account creation on Windows systems. These detections help identify potential security breaches, insider threats, or policy violations.

## Key Definitions

| Term | Definition |
|------|------------|
| **Illegal Account Creation** | The unauthorized creation of user accounts on systems or networks, often for malicious purposes |
| **Local Account** | A user account that exists only on a specific computer or device, rather than on a domain |
| **Domain Account** | A user account that exists on a domain controller and can be used to access resources throughout the domain |
| **Privileged Account** | An account with elevated permissions that allow it to perform administrative or system-level functions |

## Detection Rules

### 1. Local Account Creation Detection

**Description:**  
Detects when a local user account is created on a Windows system outside of normal provisioning processes.

**Detection Criteria:**
- A local Windows user account is created
- The account is not associated with a domain (ValidDomain.Domain Is NULL)
- Account creation is matched against "Windows User Account Created" filters

**Alert Threshold:**
- Single event within a 2-minute window

**Correlation Parameters:**
- Multiple system identifiers are tracked to correlate related activities
- Full source, destination, and target details are preserved

**Implementation Location:**  
Rule Path: `/All Rules/MSSP/ENC/Use cases/Windows server protection/Illegal account creation/Local Account Created`

---

### 2. Privileged Account Creation Detection

**Description:**  
Identifies when privileged accounts are created on Windows systems, which could indicate unauthorized administrative access attempts.

**Detection Criteria:**
- Windows account creation event occurs (Event IDs 624 or 4720)
- The new account matches entries in privileged account lists:
  - "All Default Privileged Accounts" list
  - "All Privileged User Accounts" list
- Not a correlation event type

**Alert Threshold:**
- Immediate (within 1 second)

**Correlation Parameters:**
- Tracks attacker details, target system information, and account properties
- Preserves Windows-specific information like group names

**Implementation Location:**  
Rule Path: `/All Rules/MSSP/ENC/Use cases/Windows server protection/Illegal account creation/Windows Illegal Account Creation`

## Response Procedures

### Initial Assessment

1. **Verify Account Creation Context:**
   - Was this account created as part of an approved change?
   - Is the administrator who created the account authorized?
   - Does the timing align with maintenance windows?

2. **Examine Account Properties:**
   - Check account group memberships
   - Review permission levels
   - Examine account restrictions and settings

### Investigation Steps

1. **Account Analysis:**
   - Determine if the account name follows naming conventions
   - Check if the account has been added to sensitive groups
   - Review what actions were taken after account creation

2. **System Context Review:**
   - Look for other suspicious activities on the system
   - Review recent login attempts
   - Check for configuration changes

### Remediation Actions

| Scenario | Action Steps |
|----------|-------------|
| **Unauthorized Local Account** | 1. Disable account immediately<br>2. Document findings<br>3. Review local admin activity |
| **Unauthorized Privileged Account** | 1. Disable account immediately<br>2. Reset admin credentials<br>3. Preserve forensic evidence<br>4. Escalate to security team |
| **Policy Violation** | 1. Disable account if needed<br>2. Document incident<br>3. Notify management<br>4. Follow up with account creator |

## Monitoring and Maintenance

### Account Lists Management

- Regularly update privileged account lists
- Review and validate detection filters quarterly
- Synchronize with identity management systems

### False Positive Reduction

- Document legitimate account creation patterns
- Create exceptions for authorized service accounts
- Update detection rules after system changes

