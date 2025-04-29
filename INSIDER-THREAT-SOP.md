INSIDER THREAT SOP DOCUMENT
1.	Definitions

•	Port Scan: A technique used to identify open ports and services on a network host by systematically sending packets to each port and analysing responses.

•	Reconnaissance: Information gathering activities conducted to identify potential targets and vulnerabilities before launching an attack.


•	Insider Threat: A security risk that originates from within the organization, typically from employees, contractors, or other trusted individuals who have legitimate access to systems.

•	Internal Network Ranges: Private IP address ranges (10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16) typically used within an organization's network.



2.	  USE CASE PROCEDURE 
    
2.1 Reconnaissance Scan Detected from Internal Host (Portscan)
Trigger Condition:
Host_Port_Scan : ( Category Significance = /Recon [ignore case] AND Category Technique = /Scan/Port [ignore case] AND NotInActiveList("Trusted List") AND ( Attacker Address InSubnet 10.0.0.0/8 OR Attacker Address InSubnet 172.16.0.0/12 OR Attacker Address InSubnet 192.168.0.0/16 ) )
Aggregation (Time-Based): 3 matches in 5 minutes
Comments (Rule Description): This rule detects a single source that scans multiple targets on the same port or service. This rule triggers when three events occur within five minutes with the same target port and attacker address, but with a different target host name each time.

Rule Path:
/All Rules/Real-time Rules/MSSP/ENC/Use cases/Network protection/Insider Threats/Reconnaissance Scan Detected from Internal Host

2.2 System Log Deletion Attempt Windows Server
Trigger Condition:
event1 : ( ( MatchesFilter("Windows Audit Log was Cleared") OR MatchesFilter("Audit Log was Cleared") OR MatchesFilter("Windows Event Log was Cleared")) AND Destination Asset ID InGroup("High") )
Aggregation (Time-Based): 5 matches in 30 seconds
Comments (Rule Description): This rule will trigger whenever there is an attempt to delete the audit logs in the Windows server.
Rule Path:
/All Rules/Real-time Rules/MSSP/ENC/Use cases/Network protection/Insider Threats/System Log Deletion Attempt

2.3 System Log Deletion Attempt Unix Server
Trigger Condition:
event1 : ( ("Unix Log Deletion") ) AND Destination Asset ID InGroup("High") )
Aggregation (Time-Based): 5 matches in 30 seconds
Comments (Rule Description): This rule will trigger whenever there is an attempt to delete the audit logs in the Unix server.
Rule Path:
/All Rules/Real-time Rules/MSSP/ENC/Use cases/Network protection/Insider Threats/System Log Deletion Attempt



2.4 Windows System Time Changed
Trigger Condition:
event1 : Device Event Class ID = Security:520 AND Device Event Class ID = Microsoft-Windows-Security-Auditing:4616
Aggregation (Time-Based): 1 match in 1 second
Comments (Rule Description): This rule will trigger whenever the Windows server time is changed.
Rule Path:
/All Rules/Real-time Rules/MSSP/ENC/Use cases/Network protection/Insider Threats/Windows System Time Changed

2.5  Unix System Time Changed
Trigger Condition:
event1 : ( MatchesFilter("Write Activity to Identity Files") OR MatchesFilter("Unix Time change") OR MatchesFilter("System Time has Changed") )
Aggregation (Time-Based): 1 match in 2 minutes
Comments (Rule Description): This rule will trigger whenever the Unix server time is changed. Time changes may indicate an attempt to manipulate logs or timestamps to hide malicious activity.
Rule Path: /All Rules/Real-time Rules/MSSP/ENC/Use cases/Network protection/Insider Threats/Unix System Time Changed

2.6  Unsuccessful Login Attempt to Critical Asset
Trigger Condition:
event1 : ( ( MatchesFilter("Failed Local Password Attempts") OR MatchesFilter("Windows User Logon Failure - Account locked out") OR MatchesFilter("Failed Password Attempt via SSH") OR MatchesFilter("Windows User Logon Failure") OR MatchesFilter("Windows User Logon Failure - Account currently disabled") OR MatchesFilter("Windows User Logon Failure - The specified user account has expired") OR MatchesFilter("Invalid User") OR MatchesFilter("Failed Login due to Location") OR MatchesFilter("Failed Login ") ) AND Destination Asset ID InGroup("High") )
Aggregation (Time-Based): 5 matches in 30 seconds
Comments (Rule Description): This rule will trigger when there are 5 login failed events within 30 seconds attempted towards a critical server.
Rule Path: /All Rules/Real-time Rules/MSSP/ENC/Use cases/Network protection/Insider Threats/Unsuccessful Login Attempt to Critical Asset

