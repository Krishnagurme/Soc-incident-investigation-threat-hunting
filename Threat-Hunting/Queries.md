\# Threat Hunting Queries



\## Purpose



This document contains the queries used during the SOC incident

investigations to identify authentication activity, process execution,

credential-access behavior, persistence, and network activity.



The queries were used for investigation and hunting rather than being

treated as standalone proof of malicious activity.



\---



\# 1. Windows Authentication Hunting



\## Failed Logons — Event ID 4625



PowerShell:



&#x20;   Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625} -MaxEvents 20



Purpose:



Identify failed authentication attempts and investigate:



\- Account

\- Source IP

\- Workstation

\- Logon Type

\- Authentication Package

\- Failure reason



\---



\## Successful Logons — Event ID 4624



PowerShell:



&#x20;   Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4624} -MaxEvents 20



Purpose:



Identify successful authentication events and correlate them with

previous failed authentication attempts.



\---



\## Wazuh Authentication Hunting



DQL:



&#x20;   data.win.system.eventID:"4625"



Purpose:



Find Windows failed-logon telemetry in Wazuh.



\---



\## Correlating Authentication Activity



DQL:



&#x20;   data.win.system.eventID:"4624"



Use the timestamp, account, source IP, workstation, and logon type to

correlate successful authentication with previous failed attempts.



\---



\# 2. Sysmon Process Hunting



\## Process Creation — Event ID 1



PowerShell:



&#x20;   Get-WinEvent -FilterHashtable @{

&#x20;       LogName='Microsoft-Windows-Sysmon/Operational'

&#x20;       Id=1

&#x20;   } -MaxEvents 20 |

&#x20;   Format-List TimeCreated, Id, Message



Purpose:



Identify newly created processes and investigate:



\- Process name

\- Command line

\- User

\- Parent process

\- Parent command line

\- Process ID

\- Parent process ID

\- Integrity level



\---



\## PowerShell Hunting



Search Sysmon Event ID 1 for PowerShell activity.



DQL:



&#x20;   data.win.system.eventID:"1"



Then investigate events containing:



&#x20;   powershell.exe



Relevant investigation fields:



\- Image

\- CommandLine

\- ParentImage

\- ParentCommandLine

\- User



Particular attention should be given to suspicious PowerShell

characteristics such as encoded commands, unusual execution policy

settings, downloads, or suspicious child processes.



\---



\# 3. Credential-Access Hunting



\## cmdkey Enumeration



PowerShell:



&#x20;   cmdkey /list



Purpose:



Identify credential-related discovery activity involving Windows

Credential Manager.



\---



\## Sysmon Search



PowerShell:



&#x20;   Get-WinEvent -FilterHashtable @{

&#x20;       LogName='Microsoft-Windows-Sysmon/Operational'

&#x20;       Id=1

&#x20;   } -MaxEvents 20 |

&#x20;   Format-List TimeCreated, Id, Message



Investigate events containing:



&#x20;   cmdkey.exe



and:



&#x20;   cmdkey /list



\---



\## Wazuh Search



DQL:



&#x20;   data.win.system.eventID:"1"



Where available, narrow the results using:



&#x20;   data.win.eventdata.commandLine:"\*cmdkey\*"



Investigation focus:



\- User

\- Process

\- Parent process

\- Command line

\- Timestamp



\---



\# 4. Scheduled Task Hunting



\## Scheduled Task Enumeration



PowerShell:



&#x20;   schtasks.exe /Query /TN "SOC-CASE-05-Persistence" /V /FO LIST



Purpose:



Investigate:



\- Task name

\- Status

\- Trigger

\- Task action

\- Run-as account

\- Author

\- Last run time



\---



\## Scheduled Task Creation / Execution



Sysmon Event ID 1:



&#x20;   Get-WinEvent -FilterHashtable @{

&#x20;       LogName='Microsoft-Windows-Sysmon/Operational'

&#x20;       Id=1

&#x20;   } -MaxEvents 50 |

&#x20;   Where-Object {

&#x20;       $\_.Message -match 'schtasks.exe|SOC-CASE-05-Persistence'

&#x20;   } |

&#x20;   Format-List TimeCreated, Id, Message



Purpose:



Identify the process responsible for scheduled-task creation or

execution.



\---



\## Task Scheduler Operational Log



PowerShell:



&#x20;   Get-WinEvent -LogName "Microsoft-Windows-TaskScheduler/Operational" -MaxEvents 50 |

&#x20;   Format-List TimeCreated, Id, Message



Purpose:



Correlate scheduled-task activity with Windows Task Scheduler

telemetry.



\---



\# 5. Network Hunting



\## Sysmon Network Connections — Event ID 3



PowerShell:



&#x20;   Get-WinEvent -FilterHashtable @{

&#x20;       LogName='Microsoft-Windows-Sysmon/Operational'

&#x20;       Id=3

&#x20;   } -MaxEvents 20 |

&#x20;   Select-Object TimeCreated, Id, Message



Purpose:



Identify:



\- Source IP

\- Source port

\- Destination IP

\- Destination port

\- Protocol

\- Process

\- User



\---



\## Wazuh Network Hunting



DQL:



&#x20;   data.win.system.eventID:"3"



For the controlled laboratory connection:



&#x20;   data.win.eventdata.destinationIp:"192.168.56.101"



The laboratory test used:



&#x20;   Destination IP: 192.168.56.101

&#x20;   Destination Port: 8080



\---



\## Wireshark Network Filter



Display filter:



&#x20;   ip.addr == 192.168.56.101 \&\& tcp.port == 8080



Purpose:



Confirm the network connection at packet level and correlate:



\- Source

\- Destination

\- TCP communication

\- HTTP traffic

\- Timestamp



\---



\# 6. Cross-Source Correlation



A SOC investigation should correlate multiple telemetry sources

instead of relying on a single event.



Example:



&#x20;   Windows Security Event

&#x20;           ↓

&#x20;   Sysmon Event

&#x20;           ↓

&#x20;   Wazuh

&#x20;           ↓

&#x20;   Wireshark

&#x20;           ↓

&#x20;   Timeline



Useful correlation fields:



\- Timestamp

\- Host

\- User

\- Source IP

\- Destination IP

\- Process

\- Process ID

\- Parent Process

\- Command Line

\- Event ID



\---



\# 7. Case-Based Hunting



\## Case 01 — Authentication



&#x20;   Event ID 4625

&#x20;       ↓

&#x20;   Source IP

&#x20;       ↓

&#x20;   Account

&#x20;       ↓

&#x20;   Event ID 4624

&#x20;       ↓

&#x20;   Successful authentication



\---



\## Case 02 — PowerShell



&#x20;   Sysmon Event ID 1

&#x20;       ↓

&#x20;   powershell.exe

&#x20;       ↓

&#x20;   CommandLine

&#x20;       ↓

&#x20;   Parent Process

&#x20;       ↓

&#x20;   Follow-on Activity



\---



\## Case 03 — Network



&#x20;   Sysmon Event ID 3

&#x20;       ↓

&#x20;   Source IP

&#x20;       ↓

&#x20;   Destination IP

&#x20;       ↓

&#x20;   Destination Port

&#x20;       ↓

&#x20;   Wireshark Correlation



\---



\## Case 04 — Credential Access



&#x20;   Sysmon Event ID 1

&#x20;       ↓

&#x20;   cmdkey.exe

&#x20;       ↓

&#x20;   cmdkey /list

&#x20;       ↓

&#x20;   User + Parent Process

&#x20;       ↓

&#x20;   Credential-access assessment



\---



\## Case 05 — Persistence



&#x20;   Scheduled Task

&#x20;       ↓

&#x20;   Task Configuration

&#x20;       ↓

&#x20;   Task Scheduler

&#x20;       ↓

&#x20;   Sysmon Event ID 1

&#x20;       ↓

&#x20;   Wazuh



\---



\## Case 06 — Full Attack Chain



&#x20;   Authentication

&#x20;       ↓

&#x20;   Endpoint Activity

&#x20;       ↓

&#x20;   Credential Access

&#x20;       ↓

&#x20;   Persistence

&#x20;       ↓

&#x20;   Network Activity

&#x20;       ↓

&#x20;   Timeline Correlation

&#x20;       ↓

&#x20;   Final Classification



\---



\# 8. Hunting Principles



Queries are starting points rather than proof of compromise.



A positive query result must be investigated using additional context.



The investigation should answer:



1\. What happened?

2\. When did it happen?

3\. Which host was involved?

4\. Which user was involved?

5\. Which process performed the activity?

6\. Where did the activity originate?

7\. What happened afterward?

8\. Is the activity authorized?

9\. Is there evidence of compromise?

10\. What is the appropriate response?



\---



\# 9. Evidence Discipline



Only indicators supported by telemetry should be recorded.



Do not automatically classify:



&#x20;   PowerShell = malicious



&#x20;   Network connection = C2



&#x20;   cmdkey = credential theft



&#x20;   Scheduled task = malicious persistence



Instead:



&#x20;   Observed behavior

&#x20;         ↓

&#x20;   Investigate context

&#x20;         ↓

&#x20;   Correlate evidence

&#x20;         ↓

&#x20;   Determine verdict

