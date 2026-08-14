\# CASE-003 — Suspicious Network Activity Investigation



\## Alert



Network communication from the Windows endpoint to the Kali

investigation system was identified and investigated using endpoint

telemetry, Wazuh, and packet capture.



\## Severity



Low



\## Affected Asset



\- Host: WIN11-CLIENT

\- IP: 192.168.56.20



\## Network Indicators



\- Source IP: 192.168.56.20

\- Destination IP: 192.168.56.101

\- Destination Port: 8080

\- Protocol: TCP

\- Application Protocol: HTTP



Note: These indicators belong to the controlled SOC laboratory

environment and are not inherently malicious.



\## Analysis



A network connection was intentionally generated from the Windows

endpoint to the Kali Linux investigation host.



Sysmon Event ID 3 recorded the network connection:



&#x20;   192.168.56.20 → 192.168.56.101:8080



The same network activity was successfully received and archived

by Wazuh.



Wireshark was used to independently capture and inspect the traffic,

confirming TCP communication between the Windows endpoint and the

Kali host over port 8080.



The traffic was generated using a controlled HTTP test server and

therefore does not represent actual command-and-control activity.



\## Evidence



\### Evidence 1 — Sysmon Event ID 3



\- Event ID: 3

\- Source IP: 192.168.56.20

\- Destination IP: 192.168.56.101

\- Destination Port: 8080

\- Protocol: TCP



\### Evidence 2 — Wazuh



Wazuh successfully received and archived the Sysmon network telemetry.



The event was present in the Wazuh manager archive but did not

generate a dedicated Wazuh alert because no matching detection rule

was configured for this specific network activity.



\### Evidence 3 — Wireshark



Wireshark independently confirmed the TCP/HTTP traffic between:



&#x20;   192.168.56.20

&#x20;          ↓

&#x20;   192.168.56.101:8080



\## Correlation



The same network activity was observed across multiple telemetry

sources:



&#x20;   Windows network activity

&#x20;          ↓

&#x20;   Sysmon Event ID 3

&#x20;          ↓

&#x20;   Wazuh archive

&#x20;          ↓

&#x20;   Wireshark packet capture



This provides independent corroboration of the network connection.



\## MITRE ATT\&CK



No malicious MITRE ATT\&CK technique is assigned because the observed

traffic was generated as a controlled laboratory test and no

malicious behavior was identified.



\## Verdict



Benign — Controlled Network Activity.



The connection was intentionally generated for SOC investigation

practice. No evidence of command-and-control, data exfiltration,

malware communication, or other malicious network behavior was

identified.



\## Impact



No security impact.



The activity was confined to the isolated SOC laboratory network.



\## Recommendation



1\. Investigate unexpected connections using source, destination,

&#x20;  port, protocol, process, and user context.

2\. Correlate endpoint network telemetry with SIEM data.

3\. Use packet capture when additional network-level evidence is

&#x20;  required.

4\. Investigate unknown external destinations and unusual ports

&#x20;  in a real environment.

5\. Create targeted detection rules for genuinely suspicious

&#x20;  network patterns while avoiding excessive false positives.

