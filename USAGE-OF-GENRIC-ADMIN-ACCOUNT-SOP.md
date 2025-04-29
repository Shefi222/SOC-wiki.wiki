# Generic Admin Account Usage Detection Guidelines

## Overview

This document outlines the detection criteria and response procedures for monitoring the usage of generic administrator accounts across Windows and Unix systems. Such monitoring is essential for security compliance, accountability, and preventing privilege abuse.

## Key Definitions

| Term | Definition |
|------|------------|
| **Generic Account** | A shared account not uniquely associated with a specific individual (e.g., "admin," "root," "guest") |
| **Shared Credentials** | Authentication information (username and password) known and used by multiple individuals |
| **Target User Name** | The username of the account being used for authentication |
| **Login Type** | The method or protocol used for authentication to a system |

## Detection Rules

### Generic Admin Account Login Detection

**Description:**  
Identifies when shared generic administrator accounts are used to log into Windows or Unix systems, which violates security best practices for accountability.

**Detection Criteria:**
- Successful login event occurs on Windows or Unix systems
- The username used for login is found in the "All Generic Accounts" list
- The account name does not contain a "$" character (excludes service accounts)
- Login is captured by one of these filters:
  - "Windows Successful Logon (All)"
  - "Windows Successful Logon"
  - "All Unix Successful Logins"

**Alert Threshold:**
- Single event within a 2-minute window

**Correlation Parameters:**
- System tracks complete details about the login event including:
  - Source user and system information
  - Target system details
  - Login type method
  - User domain information

**Implementation Location:**  
Rule Path: `/All Rules/MSSP/ENC/Use cases/Windows server protection/Usage Of Genric Account/Usage of Generic Account Login Attempt`

## Security Risks

The use of generic admin accounts presents several security risks:

1. **Limited Accountability:**
   - Actions cannot be attributed to specific individuals
   - Complicates forensic investigations and auditing

2. **Credential Management Issues:**
   - Password rotations affect multiple users
   - Increased risk of credential leakage
   - Difficulty in maintaining password secrecy

3. **Privilege Abuse:**
   - Generic accounts often have elevated permissions
   - Can be leveraged for unauthorized activities
   - May bypass normal security controls

## Response Procedures

### Immediate Actions

1. **Verify Login Legitimacy:**
   - Confirm if the login was authorized
   - Check if the timing aligns with maintenance windows
   - Validate the source IP address against known admin locations

2. **Document Usage Details:**
   - Record timestamp, system, and activity performed
   - Note any actions taken after login
   - Document justification if provided

### Investigation Steps

1. **Context Analysis:**
   - Review what actions were performed during the session
   - Check for unusual commands or activities
   - Look for data access patterns or exports

2. **Pattern Detection:**
   - Check for previous logins from the same source
   - Look for time-of-day anomalies
   - Identify any unusual session duration

### Remediation Actions

| Scenario | Action Steps |
|----------|-------------|
| **Unauthorized Usage** | 1. Terminate active sessions<br>2. Reset account credentials<br>3. Document incident<br>4. Escalate to security team |
| **Policy Violation** | 1. Document incident<br>2. Notify management<br>3. Provide education to staff involved |
| **Emergency Usage** | 1. Verify emergency procedures were followed<br>2. Reset credentials after use<br>3. Document justification |

## Best Practices

### Account Management

- Maintain an updated inventory of all generic accounts
- Implement enhanced monitoring for privileged generic accounts
- Establish clear policies for acceptable use cases
- Consider implementing privileged access management tools

### Alternative Approaches

1. **Individual Named Accounts:**
   - Issue personal admin accounts for each administrator
   - Apply appropriate permissions to individual accounts
   - Enable full accountability and auditing

2. **Just-In-Time Access:**
   - Implement temporary privilege elevation
   - Time-limited access to critical systems
   - Automated approval workflows

3. **Emergency Access Procedures:**
   - Create documented processes for emergency situations
   - Implement break-glass procedures with strong auditing
   - Require post-incident documentation
