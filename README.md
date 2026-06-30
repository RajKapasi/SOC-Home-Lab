# 🛡️ SOC Home Lab

![Status](https://img.shields.io/badge/Project-Completed-brightgreen)
![Platform](https://img.shields.io/badge/Platform-VirtualBox-blue)
![OS](https://img.shields.io/badge/Operating%20System-Windows%20%7C%20Ubuntu-orange)
![SIEM](https://img.shields.io/badge/SIEM-Wazuh-red)
![Firewall](https://img.shields.io/badge/Firewall-pfSense-blue)

---

# 📌 Project Overview

This project documents the design, implementation, and configuration of a **Home Security Operations Center (SOC) Lab** built in **VirtualBox**.

The objective of this lab is to simulate an enterprise environment where security monitoring, endpoint visibility, centralized authentication, and threat detection can be practiced in a safe environment.

The lab was built from scratch and documented over multiple days, with each phase focusing on a different security technology.

---

# 🎯 Project Objectives

- Build a realistic Home SOC environment
- Configure a perimeter firewall
- Deploy Active Directory
- Manage Windows endpoints
- Collect endpoint telemetry
- Centralize security logs
- Detect suspicious activity
- Learn SIEM deployment and monitoring

---

# 🏗️ SOC Lab Architecture

> **Architecture Diagram**




<img width="1402" height="1122" alt="SOC_Lab_Architecture" src="https://github.com/user-attachments/assets/06d3f3c7-8685-4f0b-b9bb-595101189dc6" />



<img width="1918" height="1078" alt="Virtual Machine" src="https://github.com/user-attachments/assets/084ebf5e-a477-4777-889e-0f6c04ac6196" />


---

# 💻 Lab Environment

| Component | IP Address | Purpose |
|-----------|------------|----------|
| pfSense Firewall | 192.168.10.1 | Firewall, Router, DHCP |
| Windows Server 2022 | 192.168.10.10 | Active Directory & DNS |
| Ubuntu Server | 192.168.10.30 | Wazuh SIEM |
| Windows 10 Workstation | DHCP | Domain Client |
| WAN | 10.0.2.15 | Internet Connectivity |

---

# 🛠️ Technologies Used

- VirtualBox
- pfSense
- Windows Server 2022
- Windows 10
- Ubuntu Server
- Active Directory
- DNS
- DHCP
- Sysmon
- CrowdSec
- Wazuh SIEM

---

# 📂 Project Structure

```
SOC-Home-Lab/
│
├── README.md
│
├── Architecture/
│
├── Day-1-pfSense/
│
├── Day-2-Active-Directory/
│
├── Day-3-Windows-10/
│
├── Day-4-Sysmon/
│
├── Day-5-CrowdSec/
│
└── Day-6-Wazuh/
```

---

# 📖 Documentation

| Day | Topic | Description |
|-----|-------|-------------|
| Day 1 | pfSense | Installation, Firewall, Routing, DHCP |
| Day 2 | Active Directory | Domain Controller, DNS Configuration |
| Day 3 | Windows Workstation | Domain Join & Endpoint Configuration |
| Day 4 | Sysmon | Endpoint Telemetry & Event Monitoring |
| Day 5 | CrowdSec | Threat Detection & Log Analysis |
| Day 6 | Ubuntu + Wazuh | SIEM Deployment & Centralized Logging |

---

# 🔍 Skills Demonstrated

- Network Segmentation
- Firewall Configuration
- Active Directory Administration
- Windows Administration
- DNS Configuration
- DHCP Configuration
- Endpoint Monitoring
- Sysmon Configuration
- CrowdSec Deployment
- Wazuh SIEM Deployment
- Log Analysis
- Threat Detection
- Security Monitoring
- Incident Investigation
- Troubleshooting

---

# 🔄 Log Flow

```
Windows Server
        │
     Sysmon
        │
        ▼
     Wazuh Agent
        │
        ▼
 Ubuntu Wazuh Server
        │
        ▼
 Wazuh Manager
        │
        ▼
 Wazuh Dashboard
```

---

# 🚀 Future Improvements

- Suricata IDS/IPS
- Security Onion
- Velociraptor
- Microsoft Sentinel
- ELK Stack
- Splunk
- Sigma Rules
- YARA Rules
- osquery
- Atomic Red Team
- MITRE ATT&CK Mapping

---

# 📚 Learning Outcome

Through this project, I gained practical experience with:

- Building a SOC Lab
- Firewall Administration
- Windows Server Administration
- Active Directory
- Endpoint Monitoring
- SIEM Deployment
- Threat Detection
- Security Event Analysis
- Log Management
- Network Troubleshooting

---

# 👨‍💻 Author

**Raj Kapasi**

Cybersecurity Student | SOC Analyst | Blue Team Enthusiast

- GitHub: https://github.com/RajKapasi
- LinkedIn: https://linkedin.com/in/rajkapasi

---



