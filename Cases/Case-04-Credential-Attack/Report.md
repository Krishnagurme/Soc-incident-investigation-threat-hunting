\# CASE-004 — Credential Access Behavior Investigation



\## Alert



Suspicious credential-access behavior was identified through

Windows Sysmon process-creation telemetry.



A PowerShell process launched `cmdkey.exe` with the `/list` parameter,

which enumerates entries stored in Windows Credential Manager.



\## Severity



Medium



\## Affected Asset



\- Host: WIN11-CLIENT

\- Host IP: 192.168.56.20

\- Observed User: WIN11-CLIENT\\SOC-WIN11

\- Target Credential Store: Windows Credential Manager



\## Investigation Indicators



\- Process: `cmdkey.exe`

\- Command Line: `"C:\\WINDOWS\\system32\\cmdkey.exe" /list`

\- Parent Process: `powershell.exe`

\- Process ID: `532`

\- Parent Process ID: `4060`

\- Integrity Level: High

\- Sysmon Event ID: `1`

\- Process GUID: `{ab0fc8cd-447b-6a7e-4b02-000000002400}`



\## Analysis



Sysmon Event ID 1 recorded the creation of `cmdkey.exe` on

WIN11-CLIENT.



The process was executed with the following command:



&#x20;   "C:\\WINDOWS\\system32\\cmdkey.exe" /list



The command was launched by:



&#x20;   C:\\Windows\\System32\\WindowsPowerShell\\v1.0\\powershell.exe



The observed process chain was:



&#x20;   PowerShell

&#x20;       ↓

&#x20;   cmdkey.exe

&#x20;       ↓

&#x20;   cmdkey /list

&#x20;       ↓

&#x20;   Windows Credential Manager enumeration



The `/list` parameter requests a listing of stored Windows credential

entries. This represents credential-related discovery behavior and

can be relevant during credential-access investigations.



The observed telemetry does not establish that a password or credential

secret was successfully extracted.



The activity was executed under:



&#x20;   WIN11-CLIENT\\SOC-WIN11



Therefore, the evidence does not support attributing this activity

to the `soc-test` account.



\## Evidence



\### Evidence 1 — Sysmon Event ID 1



\- Event ID: `1`

\- Event Type: Process Create

\- Image: `C:\\Windows\\System32\\cmdkey.exe`

\- Command Line: `"C:\\WINDOWS\\system32\\cmdkey.exe" /list`

\- User: `WIN11-CLIENT\\SOC-WIN11`

\- Integrity Level: `High`

\- Parent Image:

&#x20; `C:\\Windows\\System32\\WindowsPowerShell\\v1.0\\powershell.exe`

\- Parent Command Line:

&#x20; `C:\\Windows\\System32\\WindowsPowerShell\\v1.0\\powershell.exe`

\- Process ID: `532`

\- Parent Process ID: `4060`

\- Timestamp: `2026-08-13 22:26:03.604 UTC`



\## Wazuh Visibility



The specific Sysmon Event ID 1 generated during this investigation

was not visible in the Wazuh dashboard.



The Wazuh agent configuration contains the Sysmon EventChannel

collection configuration, but the specific `cmdkey.exe` event was not

observed in the Wazuh view used during the investigation.



Therefore, the Sysmon event is the primary evidence for this case.



\## MITRE ATT\&CK



\### T1555.004 — Credentials from Password Stores:

\### Windows Credential Manager



The observed behavior involved enumeration of Windows Credential

Manager entries using `cmdkey.exe /list`.



The technique is mapped to the observed credential-related behavior;

however, the evidence does not demonstrate successful credential

extraction.



\## Verdict



\*\*Suspicious Credential-Access Behavior — Credential Theft Not Confirmed\*\*



The investigation confirmed that `cmdkey.exe /list` was executed

through PowerShell to enumerate Windows Credential Manager entries.



However, no evidence was identified showing that:



\- A password was extracted

\- A credential secret was disclosed

\- Credentials were dumped

\- Credentials were transmitted externally

\- The `soc-test` account performed the activity



Therefore, the case is classified as suspicious credential-access

behavior rather than confirmed credential theft.



\## Impact



No confirmed credential compromise was established.



The activity demonstrates that credential-related information was

queried on the endpoint, which could represent an early stage of

credential-access activity if unauthorized.



\## Recommendation



1\. Validate whether the PowerShell execution was authorized.

2\. Investigate the parent PowerShell process and its originating

&#x20;  activity.

3\. Review additional Sysmon process events around the timestamp.

4\. Monitor for subsequent credential-access behavior.

5\. Review account activity if unauthorized access is suspected.

6\. Investigate any subsequent network connections or suspicious

&#x20;  processes originating from the same user context.

7\. Improve Wazuh visibility for relevant Sysmon process-creation

&#x20;  events if required.

8\. Continue monitoring for credential-access techniques and

&#x20;  abnormal PowerShell execution.



\## Investigation Conclusion



The investigation successfully identified credential-related discovery

behavior through Sysmon process telemetry.



The evidence demonstrates:



&#x20;   PowerShell

&#x20;       ↓

&#x20;   cmdkey.exe

&#x20;       ↓

&#x20;   Credential Manager enumeration



The evidence does not demonstrate successful credential theft or

compromise.



Case status: \*\*Closed — Suspicious Activity, No Confirmed Credential Theft\*\*

