\# SOC Incident Investigation Workflow



\## Objective



Provide a standardized methodology for investigating security alerts,

determining whether activity is malicious, assessing impact, and documenting

the incident.



\## Investigation Flow



ALERT

&#x20; ↓

1\. Alert Triage

&#x20; ↓

2\. Identify Affected Host/User

&#x20; ↓

3\. Collect Evidence

&#x20; ↓

4\. Extract IOCs

&#x20; ↓

5\. Correlate Events

&#x20; ↓

6\. Reconstruct Timeline

&#x20; ↓

7\. Threat Hunt

&#x20; ↓

8\. MITRE ATT\&CK Mapping

&#x20; ↓

9\. Determine Verdict

&#x20; ↓

10\. Assess Impact

&#x20; ↓

11\. Recommend Response

&#x20; ↓

12\. Document Incident



\## Phase 1 — Alert Triage



Determine:



\- What triggered the alert?

\- Which detection rule generated it?

\- When did the activity occur?

\- Which host is affected?

\- Which user is involved?

\- What is the initial severity?



\## Phase 2 — Scope Identification



Identify:



\- Affected endpoint

\- Affected account

\- Source IP

\- Destination IP

\- Related processes

\- Related files

\- Related network connections



\## Phase 3 — Evidence Collection



Collect relevant:



\- Windows Event Logs

\- Sysmon events

\- Wazuh alerts

\- Process information

\- Command-line arguments

\- Authentication events

\- Network logs

\- PCAP when applicable



\## Phase 4 — IOC Extraction



Extract:



\- IP addresses

\- Domains

\- URLs

\- File hashes

\- Filenames

\- Processes

\- Usernames

\- Hostnames

\- Commands



\## Phase 5 — Event Correlation



Correlate multiple events to determine whether they belong

to the same activity or attack chain.



\## Phase 6 — Timeline Reconstruction



Arrange relevant events chronologically to reconstruct what happened.



\## Phase 7 — Threat Hunting



Search for additional activity related to the initial indicator,

host, user, process, or attack technique.



\## Phase 8 — MITRE ATT\&CK Mapping



Map confirmed attacker behavior to applicable MITRE ATT\&CK

tactics and techniques.



\## Phase 9 — Verdict



Classify the incident as:



\- True Positive

\- False Positive

\- Benign

\- Suspicious / Requires Further Investigation



\## Phase 10 — Impact Assessment



Determine:



\- Affected assets

\- Potential data exposure

\- Account compromise

\- Persistence

\- Lateral movement

\- Command and control

\- Business/security impact



\## Phase 11 — Response Recommendation



Recommend appropriate:



\- Containment

\- Eradication

\- Recovery

\- IOC blocking

\- Account protection

\- Additional monitoring



\## Phase 12 — Documentation



Produce a final incident report containing:



\- Alert

\- Severity

\- Affected User

\- Affected Host

\- IOC

\- Analysis

\- Evidence

\- Timeline

\- MITRE ATT\&CK

\- Verdict

\- Impact

\- Recommendation

