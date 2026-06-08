# IR-003 — FTP Anonymous Login (Misconfiguration Exploit)

| Field | Value |
|-------|-------|
| **Incident ID** | IR-003 |
| **Date** | June 2026 |
| **Analyst** | Harish Goud |
| **Severity** | 🔴 HIGH |
| **Status** | CLOSED |
| **Wazuh Rules** | 11201, 11203 |
| **MITRE Technique** | T1078.001 — Valid Accounts: Default Accounts |
| **Root Cause** | Misconfiguration — Anonymous FTP enabled by default |
| **Login Result** | ✅ SUCCESS — 230 Anonymous access granted |

---

## Attack Description

The FTP service on Metasploitable 3 allowed anonymous authentication — any user could
connect without valid credentials. Unlike brute force, this attack required **zero prior
knowledge** and succeeded purely due to a configuration failure. This is a common
misconfiguration found in real enterprise environments.

## Commands Executed

```bash
# Step 1 — Connect
ftp 192.168.56.108

# Step 2 — Login with anonymous credentials
Username: anonymous
Password: anonymous

# Step 3 — List files
ls -la
```

## Observed Behaviour

| Step | Expected (Secure) | Observed (Actual) | Risk |
|------|------------------|-------------------|------|
| FTP connection | Auth required | Connected + version exposed | LOW |
| Anonymous login | Rejected | **GRANTED — 230 Anonymous access** | CRITICAL |
| Directory access | Unavailable | File listing visible | HIGH |
| Version exposure | Hidden | ProFTPD 1.3.5 in banner | MEDIUM |

## Wazuh Detection

Wazuh detected the anonymous FTP login through ProFTPD service log monitoring:

| Rule ID | Description |
|---------|-------------|
| 11201 | ProFTPD: FTP session opened |
| 11203 | ProFTPD: Attempt to login using a non-existent user |

**Full log sample:**
```
proftpd[152]: localhost (192.168.56.101[192.168.56.101]) - FTP session opened
```

## Impact

Anonymous FTP access allows any attacker to:
- Browse all files in the FTP directory
- Download sensitive or configuration files
- Upload malicious files (webshells, malware)
- Use the server as a staging ground for further attacks

## Recommendations

- **Disable anonymous FTP immediately** — no legitimate business justification
- Replace FTP with SFTP — FTP transmits credentials and data in plaintext
- Conduct regular config audits using Lynis to detect misconfigurations
- Implement least-privilege file permissions for all FTP users
- Monitor all FTP authentications in Wazuh — alert on any anonymous access
