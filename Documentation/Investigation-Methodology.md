\# SOC Investigation Methodology



\## Purpose



This document defines the investigation methodology used throughout

the SOC Incident Investigation \& Threat Hunting Lab.



The methodology provides a repeatable process for investigating

security alerts, collecting evidence, correlating telemetry, and

determining the final incident classification.



\---



\## 1. Alert Triage



The investigation begins by identifying the initial alert and

establishing the basic context.



The following information is collected:



\- Alert source

\- Alert description

\- Alert severity

\- Affected host

\- Host IP address

\- Affected user

\- Timestamp

\- Initial indicator



The objective is to determine whether the alert requires further

investigation.



\---



\## 2. Evidence Collection



Relevant evidence is collected from multiple telemetry sources.



\### Windows



\- Windows Security Event Logs

\- Windows Event Viewer

\- Task Scheduler logs



\### Sysmon



\- Process creation

\- Network connections

\- Process relationships

\- Command-line information



\### Wazuh



\- Security event telemetry

\- Sysmon telemetry

\- Detection alerts

\- Archived events



\### Wireshark



\- Network packets

\- Source and destination IP addresses

\- Ports

\- Protocols

\- Network communication patterns



\---



\## 3. IOC Extraction



Indicators are extracted from the available evidence.



Potential indicators include:



\- IP addresses

\- User accounts

\- Hostnames

\- Processes

\- Command lines

\- Ports

\- Domains

\- File hashes

\- Process IDs

\- Process GUIDs



Only indicators directly supported by evidence are recorded.



\---



\## 4. Timeline Construction



Events are organized chronologically to understand the sequence of

activity.



Example:



&#x20;   Event A

&#x20;      ↓

&#x20;   Event B

&#x20;      ↓

&#x20;   Event C

&#x20;      ↓

&#x20;   Event D



Important timestamps are normalized where possible so that events from

different telemetry sources can be correlated accurately.



\---



\## 5. Telemetry Correlation



Evidence from multiple sources is compared to determine whether the

events represent the same activity.



Example:



&#x20;   Windows Event

&#x20;        ↓

&#x20;   Sysmon Telemetry

&#x20;        ↓

&#x20;   Wazuh

&#x20;        ↓

&#x20;   Wireshark

&#x20;        ↓

&#x20;   Correlated Activity



Correlation considers:



\- Timestamp

\- Host

\- User

\- Source IP

\- Destination IP

\- Process

\- Process ID

\- Parent process

\- Command line

\- Event ID



Events are not automatically considered part of the same attack simply

because they occurred on the same host.



\---



\## 6. Process Analysis



For suspicious process activity, the following information is

reviewed:



\- Process name

\- Process path

\- Command line

\- User

\- Integrity level

\- Parent process

\- Parent command line

\- Process ID

\- Parent process ID

\- Process hash where available



The process tree is used to determine how the activity originated.



Example:



&#x20;   PowerShell

&#x20;       ↓

&#x20;   cmd.exe

&#x20;       ↓

&#x20;   Suspicious command



\---



\## 7. Network Analysis



For network-related investigations, the following information is

examined:



\- Source IP

\- Destination IP

\- Source port

\- Destination port

\- Protocol

\- Application protocol

\- Process responsible for the connection

\- Packet-level evidence



Network activity is correlated with endpoint telemetry whenever

possible.



\---



\## 8. MITRE ATT\&CK Mapping



Observed behaviors are mapped to relevant MITRE ATT\&CK techniques

when sufficient evidence exists.



MITRE mappings are based on observed behavior rather than assumptions.



A technique is not assigned solely because an alert appears similar to

a known attack pattern.



\---



\## 9. Investigation Classification



Each investigation is classified according to the available evidence.



Possible classifications include:



\### Benign



The activity is legitimate or intentionally generated for the lab.



\### Suspicious



The activity contains characteristics associated with malicious

behavior but malicious intent or impact is not confirmed.



\### False Positive



The alert was triggered but the activity does not represent a

security concern.



\### True Positive



The activity is confirmed to represent malicious or unauthorized

behavior.



\### Confirmed Compromise



Evidence demonstrates that the attacker successfully compromised an

account, endpoint, or resource.



\---



\## 10. Impact Assessment



The investigation determines whether there is evidence of:



\- Account compromise

\- Credential exposure

\- Privilege escalation

\- Persistence

\- Malware execution

\- Command and control

\- Data access

\- Data exfiltration

\- System modification



Impact is not assumed when evidence is unavailable.



\---



\## 11. Response Recommendations



Recommendations are based on the investigation findings.



Potential actions include:



\- Validate activity with the user

\- Investigate additional telemetry

\- Isolate an affected endpoint

\- Disable or reset a compromised account

\- Remove malicious persistence

\- Block malicious infrastructure

\- Eradicate malicious artifacts

\- Continue monitoring

\- Improve detection coverage



Containment or remediation is recommended only when supported by the

investigation evidence.



\---



\## 12. Investigation Closure



Each case is closed with:



\- Alert

\- Severity

\- Affected asset

\- User

\- IOC

\- Analysis

\- Evidence

\- Timeline

\- MITRE ATT\&CK mapping

\- Verdict

\- Impact

\- Recommendation



The final report must clearly distinguish between:



1\. What was observed

2\. What was confirmed

3\. What was not established

4\. What actions are recommended



\---



\## Investigation Workflow



The overall investigation workflow used in this project is:



&#x20;   ALERT

&#x20;     ↓

&#x20;   TRIAGE

&#x20;     ↓

&#x20;   EVIDENCE COLLECTION

&#x20;     ↓

&#x20;   IOC EXTRACTION

&#x20;     ↓

&#x20;   TIMELINE

&#x20;     ↓

&#x20;   TELEMETRY CORRELATION

&#x20;     ↓

&#x20;   INVESTIGATION

&#x20;     ↓

&#x20;   MITRE MAPPING

&#x20;     ↓

&#x20;   CLASSIFICATION

&#x20;     ↓

&#x20;   IMPACT ASSESSMENT

&#x20;     ↓

&#x20;   RECOMMENDATION

&#x20;     ↓

&#x20;   CLOSURE

