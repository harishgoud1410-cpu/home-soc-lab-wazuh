# IR-001 — Network Port Scan (Reconnaissance)

| Field | Value |
|-------|-------|
| **Incident ID** | IR-001 |
| **Date** | June 2026 |
| **Analyst** | Harish Goud |
| **Severity** | 🟡 MEDIUM |
| **Status** | CLOSED |
| **MITRE Technique** | T1046 — Network Service Discovery |

---

## Attack Description

A network port scan was conducted against Metasploitable 3 using Nmap. The attacker
enumerated all open TCP ports and identified running services with version information.
Port scanning is the **reconnaissance phase** of the MITRE ATT&CK kill chain — it maps
exposed services before the attacker selects an exploitation method.

## Commands Executed

```bash
# Quick scan
nmap 192.168.56.108

# Full version + script scan
nmap -sV -sC -A 192.168.56.108
```

## Open Ports Discovered

| Port | State | Service | Version |
|------|-------|---------|---------|
| 21/tcp | OPEN | FTP | ProFTPD 1.3.5 |
| 22/tcp | OPEN | SSH | OpenSSH 6.6.1p1 Ubuntu |
| 80/tcp | OPEN | HTTP | Apache httpd 2.4.7 |
| 139/tcp | OPEN | NetBIOS | Samba smbd 3.X–4.X |
| 445/tcp | OPEN | SMB | Samba smbd 3.6.25 |
| 3306/tcp | OPEN | MySQL | MySQL 5.5.47 |
| 8080/tcp | OPEN | HTTP-Proxy | Apache 2.4.7 Tomcat |
| 8181/tcp | OPEN | HTTP | WEBrick 1.3.1 |

## Wazuh Detection

Wazuh detected connection anomalies during the scan window through its log monitoring
engine. Multiple simultaneous connection events from a single source IP triggered
host-based detection alerts.

> Note: Network-level port scan detection requires Suricata IDS integration with Wazuh.
> Without Suricata, Wazuh detects scan activity indirectly through connection anomalies.

## Recommendations

- Deploy Suricata IDS alongside Wazuh for dedicated network-level scan detection
- Implement firewall rules to block all non-essential ports
- Disable or patch unused services (WEBrick, old Samba versions)
- Enable network segmentation to restrict scan reach to critical systems
