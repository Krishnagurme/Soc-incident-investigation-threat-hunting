\# CASE-005 — Scheduled Task Persistence Investigation



\## Alert



A scheduled task was created on the Windows endpoint that was

configured to execute a command automatically at user logon.



The task was intentionally created as a harmless laboratory

simulation to investigate persistence behavior.



\## Severity



Medium



\## Affected Asset



\- Host: WIN11-CLIENT

\- Host IP: 192.168.56.20

\- User: WIN11-CLIENT\\SOC-WIN11



\## Persistence Indicator



\- Task Name: `SOC-CASE-05-Persistence`

\- Schedule: At logon

\- Status: Ready

\- State: Enabled

\- Run As User: `SOC-WIN11`

\- Task Action:



&#x20;     cmd.exe /c echo SOC-CASE-05 > C:\\SOC-CASE-05.txt



\## Analysis



A scheduled task named `SOC-CASE-05-Persistence` was created on

WIN11-CLIENT.



The task was configured to execute automatically at user logon.



The configured action was:



&#x20;   cmd.exe /c echo SOC-CASE-05 > C:\\SOC-CASE-05.txt



The command was intentionally harmless and was used to simulate the

behavior of a persistence mechanism.



The scheduled task configuration confirmed:



\- Task was enabled.

\- Schedule type was `At logon`.

\- Task was configured to run as `SOC-WIN11`.

\- Task action was `cmd.exe`.

\- Task was ready for execution.



The task was subsequently executed manually for investigation.



Sysmon Event ID 1 recorded the resulting `cmd.exe` process.



\## Evidence



\### Evidence 1 — Scheduled Task Configuration



Task:



&#x20;   \\SOC-CASE-05-Persistence



Configuration:



&#x20;   Schedule: At logon

&#x20;   Status: Ready

&#x20;   Enabled: Yes

&#x20;   Run As User: SOC-WIN11



Action:



&#x20;   cmd.exe /c echo SOC-CASE-05 > C:\\SOC-CASE-05.txt



\### Evidence 2 — Sysmon Event ID 1



Sysmon recorded:



&#x20;   Image:

&#x20;   C:\\Windows\\System32\\cmd.exe



&#x20;   CommandLine:

&#x20;   "cmd.exe" /c echo SOC-CASE-05 > C:\\SOC-CASE-05.txt



&#x20;   User:

&#x20;   WIN11-CLIENT\\SOC-WIN11



&#x20;   ParentImage:

&#x20;   C:\\Windows\\System32\\svchost.exe



&#x20;   ParentCommandLine:

&#x20;   C:\\WINDOWS\\system32\\svchost.exe -k netsvcs -p -s Schedule



The parent process demonstrates that the command was launched through

the Windows Task Scheduler service.



\### Evidence 3 — Wazuh



Wazuh received the Sysmon process-creation event.



Relevant Wazuh detection:



&#x20;   Rule ID: 92052

&#x20;   Severity: Level 4

&#x20;   Description:

&#x20;   Windows command prompt started by an abnormal process



The Wazuh event recorded:



&#x20;   Event ID: 1

&#x20;   Image: cmd.exe

&#x20;   Parent: svchost.exe

&#x20;   Parent Command:

&#x20;   svchost.exe -k netsvcs -p -s Schedule



The event was mapped by Wazuh to:



&#x20;   T1059.003 — Windows Command Shell



\## Process Correlation



The observed execution chain was:



&#x20;   Scheduled Task

&#x20;         ↓

&#x20;   Windows Task Scheduler

&#x20;         ↓

&#x20;   svchost.exe -s Schedule

&#x20;         ↓

&#x20;   cmd.exe

&#x20;         ↓

&#x20;   SOC-CASE-05 command



This demonstrates how a scheduled task can cause a command to execute

through the Windows Task Scheduler service.



\## MITRE ATT\&CK



\### T1053.005 — Scheduled Task/Job: Scheduled Task



The scheduled task mechanism is relevant to persistence because an

attacker can configure a task to execute malicious commands or

programs automatically.



\### T1059.003 — Windows Command Shell



The task executed `cmd.exe`, which was observed by Sysmon and detected

by Wazuh.



\## Verdict



\*\*Confirmed Scheduled Task Persistence Mechanism — Benign Laboratory Activity\*\*



A scheduled task configured for execution at logon was successfully

created and its configured command was executed during the controlled

investigation.



The mechanism represents a valid persistence technique, but the

payload used in this laboratory case was intentionally harmless.



No malicious payload, malware, or unauthorized persistence was

identified.



\## Impact



No security impact.



The scheduled task was intentionally created for SOC investigation

training and used only a harmless command.



\## Recommendation



1\. Investigate unexpected scheduled tasks on Windows endpoints.

2\. Review task name, author, trigger, action, and run-as account.

3\. Correlate scheduled-task creation with Sysmon process telemetry.

4\. Investigate suspicious commands launched through `taskhostw.exe`,

&#x20;  `svchost.exe`, or the Task Scheduler service.

5\. Review newly created tasks for suspicious executables, scripts,

&#x20;  encoded PowerShell, or unusual locations.

6\. Remove unauthorized scheduled tasks after confirming they are

&#x20;  malicious or unnecessary.

7\. Continue monitoring scheduled-task activity through endpoint

&#x20;  telemetry and SIEM correlation.



\## Investigation Conclusion



The investigation demonstrated the complete lifecycle of a scheduled

task persistence mechanism:



&#x20;   Task Creation

&#x20;       ↓

&#x20;   At-Logon Configuration

&#x20;       ↓

&#x20;   Task Scheduler Service

&#x20;       ↓

&#x20;   Command Execution

&#x20;       ↓

&#x20;   Sysmon Event ID 1

&#x20;       ↓

&#x20;   Wazuh Detection



The activity was intentionally generated in the SOC laboratory and

was classified as benign simulated persistence.



Case Status: CLOSED

