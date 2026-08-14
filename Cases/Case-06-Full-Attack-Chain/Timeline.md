\# CASE-006 — Full Attack Chain Investigation



\## Master Timeline



| Time | Host | User | Event | Source | Investigation Stage |

|---|---|---|---|---|---|

| 2026-08-13 08:09:18 UTC | WIN11-CLIENT | soc-test | Failed logon — 4625 | Windows/Wazuh | Authentication |

| 2026-08-13 08:10:35 UTC | WIN11-CLIENT | soc-test | Successful logon — 4624 | Windows/Wazuh | Authentication |

| 2026-08-13 22:26:03 UTC | WIN11-CLIENT | SOC-WIN11 | `cmdkey.exe /list` | Sysmon | Credential Access |

| 2026-08-13 22:50+ UTC | WIN11-CLIENT | SOC-WIN11 | Scheduled task activity | Sysmon/Windows | Persistence |

| 2026-08-13 22:59:01 UTC | WIN11-CLIENT | SOC-WIN11 | `cmd.exe` launched by Task Scheduler | Sysmon/Wazuh | Persistence Execution |

| \[network event time] | WIN11-CLIENT | \[observed context] | TCP connection to 192.168.56.101:8080 | Sysmon/Wireshark/Wazuh archive | Network |











\## Correlation Analysis



The investigation identified multiple security-relevant activities

on WIN11-CLIENT.



The authentication investigation showed failed network logons for

the `soc-test` account originating from the Kali laboratory host,

followed by a successful network logon.



A separate credential-access investigation identified execution of:



&#x20;   cmdkey.exe /list



The process was launched by PowerShell under the

`WIN11-CLIENT\\SOC-WIN11` account.



A scheduled task named:



&#x20;   SOC-CASE-05-Persistence



was then configured to execute a command at logon. Sysmon and Wazuh

confirmed execution through the Windows Task Scheduler service.



Network telemetry also demonstrated communication between the

Windows endpoint and the Kali laboratory host over TCP port 8080.

The traffic was intentionally generated and confirmed through

Wireshark.



Although these activities represent multiple attack-relevant

techniques, they cannot automatically be treated as one confirmed

attack chain because the cases were generated at different times and

some activities occurred under different user contexts.



The evidence therefore supports correlation at the host level, but

does not by itself prove that one attacker performed every activity.











&#x20;                CASE 06

&#x20;            FULL CORRELATION

&#x20;                   │

&#x20;       ┌───────────┴───────────┐

&#x20;       ↓                       ↓

&#x20;Authentication            Endpoint Activity

&#x20;4625 → 4624                    │

&#x20;       │              ┌───────┴────────┐

&#x20;       │              ↓                ↓

&#x20;       │        cmdkey /list      Scheduled Task

&#x20;       │              │                │

&#x20;       └──────────────┴────────────────┘

&#x20;                      ↓

&#x20;                Network Activity

&#x20;                      ↓

&#x20;                 Investigation

&#x20;                      ↓

&#x20;            Evidence Correlation

&#x20;                      ↓

&#x20;                 Final Verdict











\## Preliminary Verdict



The investigation identified several attack-relevant behaviors across

the Windows endpoint, including authentication failures followed by a

successful network logon, credential-related discovery, scheduled-task

persistence, and network communication.



However, the available evidence does not establish that these events

formed one continuous malicious attack performed by a single threat

actor.



The activity was generated as controlled SOC laboratory scenarios.



Therefore:



\*\*Final Classification: Controlled Multi-Stage SOC Simulation\*\*



No real compromise is established.

