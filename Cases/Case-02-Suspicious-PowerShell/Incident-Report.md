\# CASE-002 — Suspicious PowerShell Execution



\## Alert



PowerShell execution was observed on the Windows endpoint through

Sysmon process-creation telemetry.



\## Severity



Low to Medium



\## Affected User



\- Host: WIN11-CLIENT

\- User: \[user shown in Sysmon event]



\## IOC / Investigation Indicators



\- Process: powershell.exe

\- Execution characteristic: -ExecutionPolicy Bypass

\- Test marker: SOC-CASE-02-SUSPICIOUS-TEST



No malicious IP, domain, hash, or file IOC was identified.



\## Analysis



Sysmon Event ID 1 recorded the execution of powershell.exe.



The command line included:



&#x20;   -NoProfile -ExecutionPolicy Bypass



The use of ExecutionPolicy Bypass is a security-relevant execution

characteristic because it can be observed in malicious PowerShell

activity. However, the command executed in this case was:



&#x20;   Write-Output 'SOC-CASE-02-SUSPICIOUS-TEST'



The command did not download a payload, execute malicious code,

establish persistence, access credentials, or perform other observed

malicious actions.



Process lineage and surrounding telemetry were reviewed to determine

whether additional suspicious activity followed the PowerShell

execution.



\## Evidence



\### Evidence 1 — Sysmon Event ID 1



\- Event ID: 1

\- Process: powershell.exe

\- Command Line: \[actual command from event]

\- Parent Process: \[actual parent]

\- User: \[actual user]

\- Timestamp: \[actual timestamp]



\### Evidence 2 — Wazuh



Wazuh received the Sysmon process-creation telemetry from WIN11-CLIENT.



\## MITRE ATT\&CK



\- T1059.001 — PowerShell



The technique represents the observed use of PowerShell. The presence

of PowerShell alone does not establish malicious activity.



\## Verdict



Suspicious PowerShell execution, but not confirmed malicious.



The execution contained a security-relevant characteristic

(ExecutionPolicy Bypass), but the observed command was benign and

no malicious follow-on activity was identified.



\## Impact



No confirmed security impact.



No evidence was identified showing:



\- Credential theft

\- Persistence

\- Privilege escalation

\- Malware execution

\- Data exfiltration

\- Command-and-control communication



\## Recommendation



1\. Validate whether the PowerShell execution was authorized.

2\. Review the parent process and command line when similar alerts occur.

3\. Monitor PowerShell activity for encoded commands, downloads,

&#x20;  suspicious child processes, or external network connections.

4\. Continue collecting Sysmon process-creation telemetry.

5\. Apply PowerShell logging and appropriate endpoint monitoring.

