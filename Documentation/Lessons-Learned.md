\# Lessons Learned



\## Overview



This project provided hands-on practice investigating Windows security

events and correlating endpoint, SIEM, and network telemetry.



The investigations demonstrated that effective SOC analysis requires

more than identifying a suspicious event. The analyst must establish

context, correlate evidence, construct a timeline, and avoid making

conclusions that are not supported by the evidence.



\---



\## 1. Authentication Investigation



The authentication investigation demonstrated how Event ID 4625 and

Event ID 4624 can be correlated to identify repeated failed logons

followed by successful authentication.



\### Key Lesson



A successful login after failed attempts requires investigation, but

it does not automatically prove account compromise.



\---



\## 2. PowerShell Investigation



The PowerShell investigation demonstrated the importance of examining

command-line arguments and process context.



\### Key Lesson



PowerShell is commonly used for legitimate administration as well as

malicious activity. The presence of PowerShell alone is insufficient

to classify an event as malicious.



\---



\## 3. Network Investigation



The network investigation demonstrated how Sysmon Event ID 3,

Wazuh telemetry, and Wireshark can be correlated.



\### Key Lesson



Network traffic should be investigated using source, destination,

port, protocol, process, and context.



A network connection alone does not establish command-and-control

activity.



\---



\## 4. Credential-Access Investigation



The credential-access investigation demonstrated how:



&#x20;   PowerShell

&#x20;       ↓

&#x20;   cmdkey.exe

&#x20;       ↓

&#x20;   cmdkey /list



can indicate credential-related discovery behavior.



\### Key Lesson



Credential-access behavior and confirmed credential theft are different

findings.



The available evidence must establish whether credentials were

actually extracted before declaring credential compromise.



\---



\## 5. Persistence Investigation



The scheduled-task investigation demonstrated how Windows scheduled

tasks can provide automatic execution.



The investigation correlated:



&#x20;   Scheduled Task

&#x20;       ↓

&#x20;   Task Scheduler

&#x20;       ↓

&#x20;   svchost.exe

&#x20;       ↓

&#x20;   cmd.exe

&#x20;       ↓

&#x20;   Sysmon

&#x20;       ↓

&#x20;   Wazuh



\### Key Lesson



Scheduled tasks should be investigated for:



\- Task name

\- Trigger

\- Action

\- Run-as account

\- Author

\- Parent process

\- Command line



\---



\## 6. Cross-Source Correlation



One of the most important lessons from the project was the value of

multiple telemetry sources.



The project used:



\- Windows Event Logs

\- Sysmon

\- Wazuh

\- Wireshark



\### Key Lesson



A single event often provides incomplete context.



Correlating multiple sources can provide stronger evidence and reduce

incorrect conclusions.



\---



\## 7. Evidence-Based Classification



The investigations reinforced the importance of distinguishing:



&#x20;   Observed

&#x20;       ↓

&#x20;   Suspicious

&#x20;       ↓

&#x20;   Confirmed Malicious

&#x20;       ↓

&#x20;   Confirmed Compromise



Not every suspicious event represents an actual attack.



\---



\## 8. Wazuh Visibility



The project also demonstrated an important SIEM limitation.



Some Sysmon events were successfully generated and archived by Wazuh

without producing a dedicated dashboard alert.



\### Key Lesson



SIEM visibility and SIEM detection are not the same thing.



An event may exist in telemetry without triggering a detection rule.



\---



\## 9. Threat Hunting



Threat hunting requires targeted queries followed by investigation.



A query result should be treated as an investigation starting point,

not as proof of malicious activity.



\---



\## 10. Overall SOC Workflow



The project reinforced the following investigation process:



&#x20;   Alert

&#x20;     ↓

&#x20;   Triage

&#x20;     ↓

&#x20;   Evidence Collection

&#x20;     ↓

&#x20;   IOC Extraction

&#x20;     ↓

&#x20;   Timeline

&#x20;     ↓

&#x20;   Correlation

&#x20;     ↓

&#x20;   Investigation

&#x20;     ↓

&#x20;   MITRE Mapping

&#x20;     ↓

&#x20;   Classification

&#x20;     ↓

&#x20;   Recommendation

&#x20;     ↓

&#x20;   Closure



\---



\## Final Takeaway



The primary lesson from this project is that a SOC analyst should

remain evidence-driven.



The objective is not simply to find suspicious activity.



The objective is to determine:



\- What happened?

\- When did it happen?

\- Which host was involved?

\- Which user was involved?

\- What process performed the activity?

\- What evidence supports the finding?

\- What cannot be established?

\- What should happen next?



This approach produces more accurate investigations and reduces

false-positive escalation.

