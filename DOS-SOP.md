




<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Denial of Service Attack Detection - Standard Operating Procedure</h1>
<h2>Overview</h2>
<p>This wiki document outlines the standard procedure for detecting Denial of Service (DoS) attacks on network infrastructure using TippingPoint IPS.</p>
<h2>Key Definitions</h2>

Term | Definition
-- | --
Denial of Service (DoS) Attack | An attack designed to overwhelm a system's resources, making it unavailable to legitimate users by flooding it with traffic or requests
TippingPoint IPS | Intrusion Prevention System that detects and blocks network-based threats, including DoS attacks
Attacker Address | The IP address from which the DoS attack is originating
Device Custom String | Custom fields in the security event logs that contain additional information about the attack


<h2>Implementation Reference</h2>
<h3>Rule Location</h3>
<p>The detection rule is located at:</p>
<pre><code>/All Rules/Real-time Rules/MSSP/ENC/Use cases/Network protection/Detecting Denial of service attack/TippingPoint IPS DoS Attacks
</code></pre>
<h2>Response Procedures</h2>
<p>When a DoS attack is detected:</p>
<ol>
<li>Review all captured data elements to understand the attack scope</li>
<li>Identify the source and target of the attack</li>
<li>Assess the potential impact on network resources</li>
<li>Follow the organization's incident response plan for DoS attacks</li>
</ol>
<hr>
<p><strong>Last Updated:</strong> April 29, 2025</p></body></html><!--EndFragment-->
</body>
</html>