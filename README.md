# 🛡️ Wazuh SIEM & XDR SOC Home Lab (VirtualBox)

## 📌 Project Overview
This project documents the end-to-end deployment, configuration, and operational testing of an open-source **Security Information and Event Management (SIEM)** and **Extended Detection and Response (XDR)** home lab using **Wazuh** on **Oracle VirtualBox**. 

Built to simulate an enterprise Security Operations Center (SOC) environment, this lab focuses on centralized log ingestion, endpoint telemetry (Sysmon), custom detection rule engineering, and live alert triage mapped to the **MITRE ATT&CK** framework.

---

## 🏗️ Lab Architecture & Topology

All virtual machines run inside an isolated VirtualBox **Host-Only Network** (`192.168.56.0/24`) for internal telemetry and attack traffic, paired with a **NAT** adapter for package updates and threat intelligence feeds.

![Lab Network Diagram](architecture/lab-network-diagram.png)

### Virtual Machine Specifications

| Hostname | Role | Operating System | IP Address | vCPU / RAM | Key Services / Agents |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `wazuh-server` | SIEM / XDR Manager | Ubuntu Server 22.04 LTS | `192.168.56.10` | 4 vCPU / 8 GB | Wazuh Indexer, Server, Dashboard |
| `win10-endpoint` | Monitored Workstation | Windows 10 Pro | `192.168.56.20` | 2 vCPU / 4 GB | Wazuh Agent, Sysmon (`sysmonconfig.xml`) |
| `ubuntu-endpoint` | Monitored Linux Server | Ubuntu Desktop/Server | `192.168.56.30` | 2 vCPU / 2 GB | Wazuh Agent, Auditd, SSH |
| `kali-attacker` | Adversary Simulation | Kali Linux | `192.168.56.40` | 2 vCPU / 4 GB | Hydra, Nmap, Metasploit / PowerShell payloads |

---

## 🎯 Key SOC Capabilities Demonstrated
* **SIEM Deployment & Hardening:** Installed and configured the all-in-one Wazuh stack, verified service health (`wazuh-manager`, `wazuh-indexer`, `wazuh-dashboard`), and configured firewall rules (`1514/tcp`, `1515/tcp`, `443/tcp`).
* **Endpoint Telemetry & Sysmon Integration:** Onboarded Windows and Linux agents and integrated **Microsoft Sysmon** to capture deep process creation (`Event ID 1`), network connections (`Event ID 3`), and registry modifications.
* **Custom Detection Engineering:** Authored custom XML rules in [`local_rules.xml`](detections/custom-rules/local_rules.xml) to reduce false positives and flag high-severity behaviors.
* **Adversary Simulation & Alert Triage:** Executed controlled attack scenarios from Kali Linux and documented alert validation, IOC extraction, and remediation steps.

---

## 🚨 Attack Simulations & Detections

| Scenario | Simulated Technique | MITRE ATT&CK | Wazuh Rule ID | Documentation |
| :--- | :--- | :--- | :--- | :--- |
| **SSH Brute Force** | Credential stuffing against Linux endpoint using Hydra | `T1110.001` (Brute Force) | `5712` / Custom | [View Report](attack-simulations/01-ssh-brute-force.md) |
| **Suspicious PowerShell** | Encoded PowerShell command execution on Windows 10 | `T1059.001` (PowerShell) | `91802` / Custom | [View Report](attack-simulations/02-powershell-execution.md) |

---

## 📸 Lab Evidence & Dashboard Screenshots

### 1. Active Agents & Health Overview
*Centralized visibility across monitored Windows and Linux endpoints.*
![Active Agents](screenshots/active-agents.png)

### 2. Alert Triage & MITRE ATT&CK Mapping
*Real-time detection of simulated adversary activity inside the Wazuh Security Events dashboard.*
![Alert Triage Example](screenshots/alert-triage-example.png)

---

## 📂 Repository Structure
```text
wazuh-soc-home-lab/
├── README.md                          # Project overview, architecture, and key findings
├── architecture/
│   └── lab-network-diagram.png        # Visual network topology diagram
├── docs/
│   ├── 01-virtualbox-network-setup.md # Host-Only & NAT adapter configuration
│   ├── 02-wazuh-server-install.md     # Wazuh manager & dashboard deployment steps
│   ├── 03-agent-onboarding.md         # Windows/Linux agent & Sysmon enrollment
│   └── 04-troubleshooting-log.md      # Real issues encountered and fixes applied
├── detections/
│   ├── custom-rules/
│   │   └── local_rules.xml            # Custom Wazuh XML detection rules
│   └── sysmon-config/
│       └── sysmonconfig.xml           # Sysmon configuration for Windows telemetry
├── attack-simulations/
│   ├── 01-ssh-brute-force.md          # SSH brute-force test & alert analysis
│   └── 02-powershell-execution.md     # Encoded PowerShell test & alert analysis
└── screenshots/
    ├── dashboard-overview.png
    ├── active-agents.png
    └── alert-triage-example.png
```

---

## 📚 Build Documentation & Troubleshooting
* **[01 - VirtualBox Network Setup](docs/01-virtualbox-network-setup.md):** Configuring static IPs and isolated adapter modes.
* **[02 - Wazuh Server Installation](docs/02-wazuh-server-install.md):** Hardware sizing, installation commands, and dashboard login.
* **[03 - Agent Onboarding & Sysmon](docs/03-agent-onboarding.md):** Deploying agents and routing Windows Sysmon logs to Wazuh.
* **[04 - Troubleshooting Log](docs/04-troubleshooting-log.md):** Resolving RAM/JVM heap limits, agent enrollment key errors, and firewall blocks.

---

## 👤 Author
**John Reyl Andoy**  
Aspiring SOC Tier 1 Analyst | B.S. Computer Science | Google Cybersecurity Certified  
[LinkedIn] : (https://linkedin.com/in/johnreylandoy/) • [GitHub] : (https://github.com/lancezealot)
