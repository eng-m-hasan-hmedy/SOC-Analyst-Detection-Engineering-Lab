# SOC Analyst Detection Engineering Lab

![Wazuh](https://img.shields.io/badge/SIEM-Wazuh-blue?style=flat-square)
![Sysmon](https://img.shields.io/badge/Telemetry-Sysmon-orange?style=flat-square)
![MITRE ATT&CK](https://img.shields.io/badge/MITRE-ATT%26CK-red?style=flat-square)
![Status](https://img.shields.io/badge/Status-Active-success?style=flat-square)
![Focus](https://img.shields.io/badge/Focus-SOC%20Analyst%20%7C%20Detection%20Engineering-informational?style=flat-square)

## Executive Summary

This repository documents a fully isolated **SOC home lab** built to simulate real-world Tier-1 and Tier-2 Security Operations Center workflows.

The project focuses on the complete detection and investigation lifecycle:

- Endpoint telemetry collection (Windows Security Events + Sysmon)
- Alert generation, triage, and prioritization
- Structured investigation and evidence correlation
- MITRE ATT&CK mapping
- Custom detection rule engineering

**Key Achievements:**
- Designed and operated an isolated SOC environment using Wazuh SIEM and Sysmon
- Documented **4 complete attack scenarios** with detailed investigation notes and evidence
- Authored a **custom Wazuh detection rule** for Scheduled Task persistence (Event ID 4698)
- Performed advanced triage actions including successful logon verification, SID correlation, and process tree analysis
- Produced structured investigation reports suitable for incident handoff

This lab demonstrates practical analyst skills beyond simply generating alerts — emphasizing evidence-based investigation, detection engineering decisions, and professional documentation.

---

## Lab Architecture

| Component                | Role                              | IP Address          | Notes                              |
|--------------------------|-----------------------------------|---------------------|------------------------------------|
| **Wazuh Manager**        | SIEM & Detection Engine           | 192.168.216.130     | Central log collection & alerting  |
| **Windows 10 (Victim)**  | Target Endpoint                   | 192.168.216.131     | Sysmon + Wazuh Agent installed     |
| **Kali Linux**           | Attack Simulation Machine         | 192.168.216.133     | Used for controlled attacks        |

**Network Design:** Fully isolated **Host-only** network (no external connectivity)

---

## Technologies & Tools

| Category               | Tools / Technologies                       |
|------------------------|--------------------------------------------|
| **SIEM**               | Wazuh                                      |
| **Endpoint Telemetry** | Sysmon (SwiftOnSecurity configuration)     |
| **Operating Systems**  | Windows 10, Kali Linux, Ubuntu (Manager)   |
| **Attack Tools**       | THC Hydra, PowerShell, `schtasks`          |
| **Framework**          | MITRE ATT&CK                               |
| **Documentation**      | Markdown + Screenshots + Diagrams          |

---

## Attack Scenarios

| #  | Scenario                              | MITRE Technique(s)          | Detection Method                                      | Status      |
|----|---------------------------------------|-----------------------------|-------------------------------------------------------|-------------|
| 1  | RDP Brute-Force                       | T1110 (Brute Force)         | Built-in Rules (60122 / 60204) + Event 4625 analysis | Completed   |
| 2  | New Administrator Account Creation    | T1136.001 + T1098.007       | Built-in Rules (60109 / 60154)                        | Completed   |
| 3  | Suspicious PowerShell Execution       | T1059.001                   | Sysmon Event ID 1 + Rule 92057                        | Completed   |
| 4  | Scheduled Task Persistence            | T1053.005                   | **Custom Rule 100111**                                | Completed   |

> Detailed investigation write-ups (including evidence, analysis, verdict, and recommendations) are available in the [`attack-scenarios`](./attack-scenarios) folder.

---

## Project Structure

```text
SOC-Analyst-Detection-Engineering-Lab/
├── Environment-Setup/                  # Lab build & configuration documentation
│   ├── Network_Design.md
│   ├── virtual-machines.md
│   ├── wazuh-setup.md
│   └── Sysmon-configuration.md
├── attack-scenarios/                   # Full investigation reports
│   ├── Scenario-1-bruteforce.md
│   ├── Scenario-2-New_Administrator_Account_Created.md
│   ├── Scenario-3-suspicious-powershell.md
│   └── Scenario-4-scheduled-task-persistence.md
├── diagrams/                           # Architecture, workflow & MITRE diagrams
├── screenshots/                        # Supporting evidence screenshots
└── README.md
```

---

## Skills Demonstrated

| Domain                        | Skills Applied                                                                 |
|-------------------------------|--------------------------------------------------------------------------------|
| **Alert Triage**              | Severity assessment, True Positive / False Positive classification             |
| **Investigation**             | Event correlation, successful logon verification (4624), SID matching, process analysis |
| **Detection Engineering**     | Custom Wazuh rule development (`local_rules.xml`), rule logic design           |
| **Telemetry Analysis**        | Windows Security Events + Sysmon (Event ID 1)                                  |
| **MITRE ATT&CK**              | Technique mapping and coverage documentation                                   |
| **Documentation**             | Structured investigation reports with evidence and response recommendations    |
| **Lab Design**                | Isolated network architecture and controlled attack simulation                 |

---

## Key Investigation Highlights

- Verified the absence of successful logon events (Event ID 4624) after the brute-force simulation
- Correlated account creation (Event ID 4720) with administrative group modification (Event ID 4732) using matching SIDs
- Analyzed encoded PowerShell commands and parent-child process relationships
- Engineered and validated a custom detection rule for scheduled task creation (Event ID 4698)
- Documented clear analyst verdicts and production-oriented response recommendations for each scenario

---

## Future Development Roadmap

- [ ] Integrate **Shuffle SOAR** for automated response workflows
- [ ] Deploy **TheHive** or **DFIR-IRIS** for case management and investigation tracking
- [ ] Expand custom detection rules with false-positive tuning and testing
- [ ] Complete MITRE ATT&CK Navigator coverage layer
- [ ] Add advanced threat hunting queries and custom dashboards
- [ ] Develop formal incident response playbooks

---

## How to Navigate This Repository

1. Start with this **Executive Summary** and the **Lab Architecture** section
2. Review the lab construction details in [`Environment-Setup`](./Environment-Setup)
3. Read the full investigation reports in [`attack-scenarios`](./attack-scenarios)
4. Examine supporting diagrams and evidence in the respective folders

---

## Author

**Mohamad Hasan Hmedy**  
Aspiring SOC Analyst | Detection Engineering | Blue Team

---

> This project was built as a practical demonstration of SOC analyst capabilities, focusing on real investigation methodology rather than simply generating alerts.
