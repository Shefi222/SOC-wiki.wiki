WEB SERVER ATTACK SOP DOCUMENT


1. Definitions
Web Server Attack: An attempt to compromise, damage, or gain unauthorized access to a web server, its applications, or the data it hosts.
IPS (Intrusion Prevention System): A network security and threat prevention technology that examines network traffic flows to detect and prevent vulnerability exploits.
DDoS (Distributed Denial of Service): An attack where multiple compromised systems are used to target a single system, causing denial of service for users of the targeted system.
Privilege Escalation: A technique used by attackers to gain elevated access to resources that are normally protected from an application or user.
2. Use Case Procedures
2.1 Web Server Attack from External Host
Trigger Condition: 
event1 : ( ( MatchesFilter("TippingPoint Reconnaissance Activity") OR MatchesFilter("TippingPoint Privilege Escalation Attempts") OR MatchesFilter("TippingPoint All DDOS Related Activity") OR MatchesFilter("TippingPoint All Security Policy Related Activity") OR MatchesFilter("TippingPoint All Traffic Threshold Related Activity") OR MatchesFilter("TippingPoint IPS Permitted Action") OR MatchesFilter("TippingPoint IPS Block Action") OR MatchesFilter("TippingPoint All IP Filter Related Activity") OR MatchesFilter("TippingPoint Denial of Service Attacks") OR MatchesFilter("TippingPoint All Traffic and Application Anomalous Activity") OR MatchesFilter("TippingPoint All Vulnerability Related Activity") OR MatchesFilter("TippingPoint All Malicious Code Related Activity") OR MatchesFilter("TippingPoint Exploit Attempts") ) AND ( Target Asset ID InGroup("/All Asset Categories/Site Asset Categories/Business Impact Analysis/Business Role/Service/Web/") OR Target Asset ID InGroup("/All Asset Categories/Site Asset Categories/Business Impact Analysis/Business Role/Service/WebServer/") ) )
Aggregation (Time-Based): 1 match in 2 minutes
Comments (Rule Description): This rule detects various types of attacks targeting web servers, including reconnaissance activities, privilege escalation attempts, DDoS attacks, security policy violations, traffic threshold breaches, and exploit attempts. The rule triggers when any of these activities are detected against assets categorized as web services or web servers, providing early warning of potential web-based attacks.
Rule Path: /All Rules/Real-time Rules/MSSP/ENC/Use cases/Network protection/Web server attack/Web Server Suspicious Events

