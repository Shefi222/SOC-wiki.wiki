# Windows Server Unauthorized Account Creation Detection

## Overview

| Item | Description |
|------|------------|
| **Attack Category** | Account Misuse, Unauthorized Account Creation |
| **Risk Level** | High |
| **Systems Affected** | Windows Servers |

This detection mechanism identifies when new user accounts are created outside of approved provisioning processes on Windows servers. Unauthorized account creation may indicate:

- A compromised administrative account
- An insider threat attempting to establish persistent access
- Violation of account management policies
- Potential preparation for lateral movement within the environment

## Detection Details

### Detection Criteria

The system will alert when **all** of the following conditions are met:

- A Windows account creation event (Event ID 4720) is detected
- The newly created account has a valid username
- The account name does not appear in the pre-approved users list

### Specific Parameters

- **Alert Threshold**: Immediate (single event)
- **Monitoring Timeframe**: 5-minute window
- **Correlation Fields**:
  - **Unique Value**: Target Username (the created account)
  - **Matching Value**: Host Name (the server where the account was created)
  - **Matching Value**: Creator Username (who created the account)

## Response Procedures

### 1. Initial Assessment

- Verify if the account creation is part of an approved change
- Check if the administrator who created the account was authorized to do so
- Confirm if the timing is consistent with scheduled maintenance windows

### 2. Investigation Steps

- Examine the properties of the newly created account:
  - Group memberships (especially privileged groups)
  - Password policy settings
  - Account restrictions
- Review additional actions by the administrator who created the account
- Check for other suspicious activities from the host where the account was created

### 3. Remediation Actions

| Severity | Action |
|----------|--------|
| **False Positive** | Update approved users list if appropriate |
| **Policy Violation** | Disable account and notify management |
| **Suspicious Activity** | Disable account, reset admin credentials, preserve evidence |
| **Confirmed Attack** | Isolate affected systems, disable all related accounts, initiate incident response |

## Maintenance Guidelines

### Approved Users List Management

The approved users list should be maintained through:

1. Regular review of service accounts (monthly)
2. Integration with the change management system
3. Synchronization with HR onboarding processes
4. Periodic validation against Active Directory

### False Positive Reduction

To minimize false positives:

- Update the approved users list before scheduled provisioning activities
- Implement exemptions for automated system accounts within specific criteria
- Regularly review and refine detection thresholds

## Technical Implementation

- **Rule Path**: `/All Rules/Real-time Rules/MSSP/ENC/Use cases/Account monitoring/Illegal Account Creation`
- **Required Log Sources**: Windows Security Event Logs
- **Integration Points**: Active Directory, HR systems, Change Management platform

## References

- Microsoft Documentation: [Security Event ID 4720](https://docs.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4720)
- MITRE ATT&CK: [Account Creation (T1136)](https://attack.mitre.org/techniques/T1136/)
- CIS Controls: Control 5 - Account Management