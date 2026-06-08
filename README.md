# 🛡️ Home SOC Lab — Wazuh SIEM Threat Detection

![SIEM](https://img.shields.io/badge/SIEM-Wazuh-0057B8?style=for-the-badge)
![Target](https://img.shields.io/badge/Target-Metasploitable%203-red?style=for-the-badge)
![Attacker](https://img.shields.io/badge/Attacker-Kali%20Linux-557C94?style=for-the-badge)
![Framework](https://img.shields.io/badge/Framework-MITRE%20ATT%26CK-red?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)
![Type](https://img.shields.io/badge/Type-Blue%20Team%20%7C%20SOC-blue?style=for-the-badge)

---

## 📌 Project Overview

This project simulates a **real-world Security Operations Center (SOC)** environment using
Wazuh SIEM to detect, investigate, and document cyberattacks against a vulnerable target
system in an isolated home lab environment.

Built entirely from scratch to develop **hands-on SOC Analyst skills** including:

- ✅ Real-time threat detection using Wazuh SIEM
- ✅ Attack simulation — SSH brute force, port scanning, FTP exploitation
- ✅ Live Wazuh alert investigation and log analysis
- ✅ MITRE ATT&CK framework mapping for all attack techniques
- ✅ Formal SOC-style incident report writing (3 incident reports)

---

## 🏗️ Lab Architecture

```
┌──────────────────────────────────────────────────────────────────────┐
│                        HOME SOC LAB                                  │
│                                                                      │
│  ┌──────────────────┐    attacks     ┌───────────────────────────┐  │
│  │   Kali Linux     │ ─────────────► │     Metasploitable 3      │  │
│  │  192.168.56.101  │                │      192.168.56.108       │  │
│  │   (Attacker)     │                │   (Victim / Target VM)    │  │
│  └──────────────────┘                └─────────────┬─────────────┘  │
│                                                    │ Wazuh Agent    │
│                                                    │ sends logs     │
│                                                    ▼                │
│                                      ┌─────────────────────────┐   │
│                                      │       Wazuh SIEM        │   │
│                                      │     192.168.56.106      │   │
│                                      │  Detection & Monitoring │   │
│                                      └─────────────────────────┘   │
│                                                   ▲                 │
│                                           SOC Analyst               │
│                                         monitors alerts here        │
└──────────────────────────────────────────────────────────────────────┘
```

---

## 🧰 Lab Components

| Component | Purpose | IP Address |
|-----------|---------|-----------|
| **Kali Linux** | Attacker VM — runs Nmap, Hydra, FTP attacks | 192.168.56.101 |
| **Metasploitable 3** (Ubuntu 14.04) | Victim VM — intentionally vulnerable target | 192.168.56.108 |
| **Wazuh SIEM** | Detection, monitoring, and alerting platform | 192.168.56.106 |
| **VirtualBox + Vagrant** | Hypervisor and VM automation | Host machine |

---

## 🎯 Attack Scenarios & Detection Summary

| Incident | Attack Type | Tool Used | MITRE ID | Wazuh Rule | Detected |
|----------|------------|-----------|----------|------------|---------|
| IR-001 | Network Port Scan | Nmap | T1046 | 510, 591 | ✅ YES |
| IR-002 | SSH Brute Force | Hydra + rockyou.txt | T1110.001 | **5710, 5711** | ✅ YES |
| IR-003 | FTP Anonymous Login | FTP Client | T1078.001 | 11201, 11203 | ✅ YES |

**Overall Detection Rate: 3 / 3 — 100%**

---

## 🔴 Attack 1 — Network Port Scan (Reconnaissance)

**MITRE ATT&CK:** `T1046` — Network Service Discovery
**Tool:** Nmap | **Severity:** 🟡 MEDIUM

### Commands Executed
```bash
# Quick scan
nmap 192.168.56.108

# Full version + script scan
nmap -sV -sC -A 192.168.56.108
```

### Open Ports Discovered

| Port | State | Service | Version |
|------|-------|---------|---------|
| 21/tcp | OPEN | FTP | ProFTPD 1.3.5 |
| 22/tcp | OPEN | SSH | OpenSSH 6.6.1p1 Ubuntu |
| 80/tcp | OPEN | HTTP | Apache httpd 2.4.7 |
| 139/tcp | OPEN | NetBIOS | Samba smbd 3.X–4.X |
| 445/tcp | OPEN | SMB | Samba smbd 3.6.25 |
| 3306/tcp | OPEN | MySQL | MySQL 5.5.47 |
| 8080/tcp | OPEN | HTTP-Proxy | Apache 2.4.7 (Tomcat) |
| 8181/tcp | OPEN | HTTP | WEBrick 1.3.1 |

### Evidence Screenshots

**Nmap scan command initiated:**

![Nmap Command](screenshots/attack1-portscan/ss03-nmap-command.png)

**Full Nmap results — all open ports and service versions:**

![Nmap Full Results](screenshots/attack1-portscan/ss04-nmap-full-results.png)

**Wazuh Security Events during scan:**

![Wazuh Port Scan Detection](screenshots/attack1-portscan/ss05-wazuh-portscan-alerts.png)

---

## 🔴 Attack 2 — SSH Brute Force Attack

**MITRE ATT&CK:** `T1110.001` — Brute Force: Password Guessing
**Tool:** Hydra | **Severity:** 🔴 HIGH
**Result:** Credential discovered — `vagrant:vagrant`

### Commands Executed
```bash
# Primary attack — target username: vagrant
hydra -l vagrant -P /usr/share/wordlists/rockyou.txt ssh://192.168.56.108 -t 4 -V

# Secondary attack — target username: msfadmin
hydra -l msfadmin -P /usr/share/wordlists/rockyou.txt ssh://192.168.56.108 -t 4 -V -f
```

### Wazuh Detection Details

| Wazuh Field | Value |
|-------------|-------|
| Rule ID | **5710** |
| Rule Description | sshd: Authentication failed — possible brute force |
| Rule Level | 10 (High) |
| Agent | metasploitable3 |
| Source IP | 192.168.56.101 |
| Destination | Port 22 — SSH |
| Total Alerts | 50–500+ in short time window |

### Evidence Screenshots

**Hydra brute force running — password attempts scrolling:**

![Hydra Running](screenshots/attack2-ssh-bruteforce/ss08-hydra-running.png)

**Hydra final output — session written:**

![Hydra Output](screenshots/attack2-ssh-bruteforce/ss09-hydra-output.png)

**Wazuh Security Events — Rule 5710 SSH alerts flooding in:**

![Wazuh SSH Alerts](screenshots/attack2-ssh-bruteforce/ss10-wazuh-ssh-alerts.png)

**Wazuh alert detail — Rule 5710, source IP, MITRE mapping, full log:**

![Wazuh Rule 5710 Detail](screenshots/attack2-ssh-bruteforce/ss11-wazuh-rule5710-detail.png)

**Wazuh Discover tab — rule.id:5710 search showing all brute force events:**

![Wazuh Discover](screenshots/attack2-ssh-bruteforce/ss12-wazuh-discover-search.png)

---

## 🔴 Attack 3 — FTP Anonymous Login (Misconfiguration Exploit)

**MITRE ATT&CK:** `T1078.001` — Valid Accounts: Default Accounts
**Tool:** FTP Client | **Severity:** 🔴 HIGH
**Result:** Anonymous login SUCCESSFUL — misconfiguration exploited

### Commands Executed
```bash
# Connect to FTP service
ftp 192.168.56.108

# Credentials used
Username: anonymous
Password: anonymous

# List files after login
ls -la
```

### Observed Behaviour

| Step | Expected (Secure) | Observed (Actual) | Risk |
|------|------------------|-------------------|------|
| FTP connection | Auth required | Connected — version banner exposed | LOW |
| Anonymous login | Rejected | **GRANTED — 230 Anonymous access** | CRITICAL |
| Directory access | Unavailable | File listing visible to attacker | HIGH |
| Service version | Hidden | ProFTPD 1.3.5 exposed — CVE searchable | MEDIUM |

### Evidence Screenshots

**FTP connection — banner showing ProFTPD version:**

![FTP Connection](screenshots/attack3-ftp/ss13-ftp-connection.png)

**FTP anonymous login — 230 Anonymous access granted:**

![FTP Anonymous Login](screenshots/attack3-ftp/ss15-ftp-anonymous-granted.png)

**Wazuh ProFTPD alerts — Rules 11201 and 11203:**

![Wazuh FTP Alerts](screenshots/attack3-ftp/ss17-wazuh-ftp-alerts.png)

**Wazuh FTP alert detail — agent, source IP, full log:**

![Wazuh FTP Detail](screenshots/attack3-ftp/ss18-wazuh-ftp-detail.png)

---

## 📊 Wazuh Dashboard — Live Detection Evidence

**Wazuh Agents page — Metasploitable3 showing Active:**

![Wazuh Agents](screenshots/setup/ss02-wazuh-agent-active.png)

**Wazuh Security Events — all 3 attacks visible:**

![Wazuh Overview](screenshots/wazuh-dashboard/ss19-wazuh-overview.png)

**Final Agents page — confirming lab was live throughout:**

![Wazuh Final](screenshots/wazuh-dashboard/ss20-wazuh-agents-final.png)

---

## 🗺️ MITRE ATT&CK Framework Mapping

| Incident | Tactic | Technique ID | Technique Name | Detection Method |
|----------|--------|-------------|----------------|-----------------|
| IR-001 Port Scan | Reconnaissance | T1046 | Network Service Discovery | Wazuh connection alerts |
| IR-002 SSH Brute Force | Credential Access | T1110 | Brute Force | Wazuh Rule 5710, 5711 |
| IR-002 SSH Brute Force | Credential Access | T1110.001 | Password Guessing | Wazuh Rule 5710, 5711 |
| IR-003 FTP Login | Initial Access | T1078 | Valid Accounts | Wazuh FTP auth log |
| IR-003 FTP Login | Initial Access | T1078.001 | Default Accounts | Wazuh ProFTPD rules |

---

## 📈 Overall Lab Results

| Metric | Value |
|--------|-------|
| Total Attacks Simulated | 3 |
| Total Attacks Detected by Wazuh | **3 / 3 — 100%** |
| Highest Severity | HIGH — IR-002, IR-003 |
| Wazuh Rules Triggered | 5710, 5711, 11201, 11203 |
| MITRE Techniques Mapped | T1046, T1110, T1110.001, T1078, T1078.001 |
| Successful Exploits | 1 — FTP Anonymous Login (misconfiguration) |
| Credentials Compromised | vagrant:vagrant (default credentials) |
| Detection Tool | Wazuh SIEM (Open Source) |
| Lab Status | ✅ Fully Functional |

---

## 📄 Full Incident Report

> ➡️ [**Download Full SOC Incident Report PDF**](docs/SOC_Incident_Report_HomeLab.pdf)

The complete report includes:
- Executive summary with key findings table
- Detailed incident analysis for all 3 attacks with evidence
- Attack timelines, Wazuh rule details, and full log samples
- MITRE ATT&CK mapping for every technique
- Security recommendations and remediation steps

---

## 📁 Repository Structure

```
home-soc-lab-wazuh/
│
├── README.md                               ← You are here
│
├── incident-reports/
│   ├── IR-001-port-scan.md                 ← Port scan incident report
│   ├── IR-002-ssh-brute-force.md           ← SSH brute force incident report
│   └── IR-003-ftp-anonymous-login.md       ← FTP login incident report
│
├── screenshots/
│   ├── setup/                              ← VMs and Wazuh agent screenshots
│   ├── attack1-portscan/                   ← Nmap scan evidence
│   ├── attack2-ssh-bruteforce/             ← Hydra + Wazuh Rule 5710 evidence
│   ├── attack3-ftp/                        ← FTP login + ProFTPD alert evidence
│   └── wazuh-dashboard/                    ← Wazuh overview screenshots
│
└── docs/
    └── SOC_Incident_Report_HomeLab.pdf     ← Full professional report
```

---

## 🛠️ Tools & Technologies

| Category | Tools Used |
|----------|-----------|
| SIEM Platform | Wazuh 4.7.5 |
| Virtualization | VirtualBox, Vagrant |
| Target System | Metasploitable 3 — Ubuntu 14.04 |
| Attacker OS | Kali Linux |
| Attack Tools | Nmap, Hydra, FTP Client |
| Wordlist | rockyou.txt (14M+ passwords) |
| Framework | MITRE ATT&CK |
| Protocols Targeted | SSH (22), FTP (21), HTTP (80), MySQL (3306) |

---

## 🎓 Skills Demonstrated

| Skill | Evidence |
|-------|---------|
| SIEM Deployment & Admin | Wazuh server + 2 agents configured |
| Real-Time Threat Detection | All 3 attacks detected live |
| Log Analysis | Wazuh Security Events + Discover tab |
| Alert Investigation | Rule ID, source IP, full log, JSON fields |
| Attack Simulation | Nmap, Hydra, FTP in isolated lab |
| MITRE ATT&CK Mapping | 5 techniques mapped across 3 incidents |
| Incident Reporting | 3 formal SOC-style reports written |
| Linux CLI | Kali + Ubuntu throughout |

---

## 🔗 Related Projects

> 📌 [**Splunk SIEM Threat Detection Lab**](https://github.com/harishgoud1410-cpu/splunk-siem-lab)
> — Splunk Enterprise + Sysmon + Windows Event Logs | 4 detection use cases | SPL queries

---

## 👤 Author

**Harish Goud**
Aspiring SOC Analyst | Blue Team Security | Warangal, Telangana, India

| Contact | Link |
|---------|------|
| 📧 Email | harishgoud1410@gmail.com |
| 🐙 GitHub | [github.com/harishgoud1410-cpu](https://github.com/harishgoud1410-cpu) |
| 🔗 LinkedIn | https://www.linkedin.com/in/harishgoud1410/ |

---

## ⚠️ Disclaimer

All attack simulations were conducted **exclusively within an isolated, self-owned lab environment**
using intentionally vulnerable virtual machines created for security training purposes.
**No external systems were targeted.** This project exists for educational and portfolio purposes only.

---

*⭐ Star this repository if it helped you build your own SOC lab!*
