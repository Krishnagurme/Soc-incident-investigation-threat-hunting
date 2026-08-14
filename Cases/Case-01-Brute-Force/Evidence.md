\# Case 01 — Brute-Force Authentication Investigation



\## Case Metadata



\- Case ID: CASE-001

\- Status: Investigation

\- Date: 2026-08-13



\## Initial Alert



\- Alert Source:  Wazuh Dashboard 

\- Alert Description: multiple failed logon followed by successful login

\- Initial Severity: medium --> AUDIT\_FAILURE



\## Affected Asset



\- Host:WIN11-CLIENT

\- IP:192.168.56.20

\- User: Account Name:soc-test



\## Authentication Evidence



\### Failed Authentication



\- Event ID: 4625

\- Timestamp: 2026-08-13T08:09:18.0713209Z

\- Account:soc-tes

\- Source IP:192.168.56.101

\- Source Port:59956

\- Workstation:KALI

\- Logon Type:3

\- Authentication Package:NTLM

\- Failure Reason: unknown user name or bad password 



\### Successful Authentication



\- Event ID:4624

\- Timestamp:2026-08-13T08:10:35.4200345Z

\- Account:soc-test

\- Source IP:192.168.56.101

\- Source Port:58106

\- Workstation:KALI

\- Logon Type:3

\- Authentication Package:NTLM



\## IOC



\- Source IP:192.168.56.101

\- Username: kali i think i am not able find this specific field

\- Other Indicators:NTLM



\## Timeline



| Time                         | Event   | Evidence            |

|2026-08-13T08:09:18.0713209Z  |FAILED \*5| EVENT ID 4625       |

|2026-08-13T08:10:35.4200345Z  |sucess   | Event ID 4624       |

\## Investigation Notes



\## Verdict

&#x20;        During the investigation i found that multiple failed logon of logon type 3 are followed by successful login if user user is not aware about this then 

&#x20;        escalation needed.

\## Impact

&#x20;       can access user account soc test may use for malicious work.

\## Recommendation



&#x20;    inform the incident to  user take input if the situation like password forgat like this then just aware the user.

&#x20;    if attacker activity this then isolate or contentment the user and try to eradicate the user.

&#x20;    focus on improvement and spread the awareness about  dont leave open port if not required.

