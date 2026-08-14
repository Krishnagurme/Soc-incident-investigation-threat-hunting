\# SOC Incident Investigation \& Threat Hunting Lab

&#x20;

Project-2-SOC-Incident-Investigation-Threat-Hunting/

│

├── README.md

│

├── Architecture/

│   └── architecture.png

│

├── Cases/

│   ├── Case-01-Brute-Force/

│   ├── Case-02-Suspicious-PowerShell/

│   ├── Case-03-Suspicious-Network-Activity/

│   ├── Case-04-Credential-Access/

│   ├── Case-05-Scheduled-Task-Persistence/

│   └── Case-06-Full-Attack-Chain/

│

├── Detection/

│

├── Threat-Hunting/

│   └── Queries.md

│

├── MITRE/

│   └── ATTACK-Mapping.md

│

└── Documentation/

&#x20;   └── Investigation-Methodology.md













\## Overview



This project is a hands-on SOC investigation and threat-hunting

laboratory designed to simulate realistic security investigations

using endpoint telemetry, SIEM data, authentication logs, process

activity, network traffic, and MITRE ATT\&CK.



The project focuses on the complete SOC investigation lifecycle:



&#x20;   Alert

&#x20;     ↓

&#x20;   Triage

&#x20;     ↓

&#x20;   Evidence Collection

&#x20;     ↓

&#x20;   IOC Extraction

&#x20;     ↓

&#x20;   Timeline Reconstruction

&#x20;     ↓

&#x20;   Telemetry Correlation

&#x20;     ↓

&#x20;   Investigation

&#x20;     ↓

&#x20;   MITRE ATT\&CK Mapping

&#x20;     ↓

&#x20;   Classification

&#x20;     ↓

&#x20;   Recommendations

&#x20;     ↓

&#x20;   Closure



\---



\# Objectives



The main objectives of this project were to:



\- Investigate Windows security events

\- Analyze authentication failures and successful logons

\- Investigate suspicious PowerShell activity

\- Analyze credential-access behavior

\- Investigate scheduled-task persistence

\- Analyze network connections

\- Correlate Sysmon telemetry with Wazuh

\- Perform packet-level network analysis using Wireshark

\- Extract and analyze IOCs

\- Construct incident timelines

\- Map observed behavior to MITRE ATT\&CK

\- Distinguish suspicious behavior from confirmed compromise

\- Practice SOC incident documentation and reporting



\---



\# Lab Architecture



```text

&#x20;                        SOC Investigation Lab



&#x20;                             ┌─────────────┐

&#x20;                             │ Kali Linux  │

&#x20;                             │192.168.56.101

&#x20;                             └──────┬──────┘

&#x20;                                    │

&#x20;                             Lab Network

&#x20;                                    │

&#x20;                                    ▼

┌─────────────────────┐       ┌──────────────┐

│ Windows 11 Victim   │       │   Wireshark  │

│ 192.168.56.20       │──────▶│ Packet       │

│                     │       │ Analysis     │

│ Windows Event Logs  │       └──────────────┘

│ Sysmon              │

│ PowerShell          │

└──────────┬──────────┘

&#x20;          │

&#x20;          │ Endpoint Telemetry

&#x20;          ▼

&#x20;     ┌──────────┐

&#x20;     │  Wazuh   │

&#x20;     │   SIEM   │

&#x20;     └────┬─────┘

&#x20;          │

&#x20;          ▼

&#x20;   SOC Investigation

&#x20;          │

&#x20;          ├── IOC Analysis

&#x20;          ├── Timeline

&#x20;          ├── MITRE ATT\&CK

&#x20;          └── Incident Report

















