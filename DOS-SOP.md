Detecting Denial of Service Attack SOP Document

1.	Definitions

Denial of Service (DoS) Attack: An attack designed to overwhelm a system's resources, making it unavailable to legitimate users by flooding it with traffic or requests.
TippingPoint IPS: Intrusion Prevention System that detects and blocks network-based threats, including DoS attacks.
Attacker Address: The IP address from which the DoS attack is originating.
Device Custom String: Custom fields in the security event logs that contain additional information about the attack

2.	Use Case Procedures

2.1	Detecting Denial of Service Attack on Network Infrastructure

Trigger Condition:

event1 : ( MatchesFilter("TippingPoint SMS Denial of Service Attacks") AND NotMatchesFilter("All Network Based Suppression Lists") )
Aggregation (Time-Based): 1 match in 2 minutes
Comments (Rule Description): This rule triggers when TippingPoint IPS detects a DoS attack attempt against network infrastructure. The rule is designed to detect (not mitigate) DoS attacks based on TippingPoint IPS logs.
Data Elements Captured:
•	event1.atkHostName (Attacker Host Name)
•	event1.atkUserName (Attacker User Name)
•	event1.tgtUserName (Target User Name)
•	event1.Target Zone (Target Network Zone)
•	event1.Attacker Zone Resource
•	event1.Attacker Address (Source IP of attack)
•	event1.Device Custom String5
•	event1.tgtHostName (Target Host Name)
•	event1.Target Port (Target Service Port)
•	event1.Target Address (Destination IP of attack)
•	event1.Attacker Host Name
•	event1.Target Zone Resource
•	event1.Device Custom String1
•	event1.Customer Resource
•	event1.Target Host Name
Rule Path:
/All Rules/Real-time Rules/MSSP/ENC/Use cases/Network protection/Detecting Denial of service attack/TippingPoint IPS DoS Attacks




