# IR-002 — SSH Brute Force Attack

| Field | Value |
|-------|-------|
| **Incident ID** | IR-002 |
| **Date** | June 2026 |
| **Analyst** | Harish Goud |
| **Severity** | 🔴 HIGH |
| **Status** | CLOSED |
| **Wazuh Rule** | 5710, 5711 |
| **MITRE Technique** | T1110.001 — Brute Force: Password Guessing |
| **Credential Compromised** | vagrant:vagrant |

---

## Attack Description

An automated SSH brute force attack was executed against Metasploitable 3 using Hydra
with the rockyou.txt wordlist (14M+ passwords). The attack targeted the `vagrant` and
`msfadmin` usernames at high speed — simulating a real-world password spraying campaign.

## Commands Executed

```bash
# Primary attack
hydra -l vagrant -P /usr/share/wordlists/rockyou.txt ssh://192.168.56.108 -t 4 -V

# Secondary attack
hydra -l msfadmin -P /usr/share/wordlists/rockyou.txt ssh://192.168.56.108 -t 4 -V -f
```

## Attack Timeline

| Time | Event |
|------|-------|
| T+0:00 | Hydra initiates — SSH auth requests begin |
| T+0:05 | First failures logged — Wazuh begins capturing |
| T+0:10 | Wazuh Rule 5710 triggers — auth failure pattern detected |
| T+0:30 | 50+ failures confirmed — brute force pattern established |
| T+X:XX | Credential discovered: vagrant:vagrant |
| T+X+5 | Attack stopped — investigation begins |
| T+X+10 | Alert triaged — source IP identified |
| T+X+20 | Incident documented |

## Wazuh Alert Evidence

| Field | Value |
|-------|-------|
| Rule ID | **5710** |
| Description | sshd: Authentication failed — possible brute force |
| Level | 10 (High) |
| Agent | metasploitable3 |
| Source IP | 192.168.56.101 |
| Alert Count | 50–500+ |

**Full log sample:**
```
Failed password for invalid user msfadmin from 192.168.56.101 port 41052 ssh2
```

## Impact

Valid SSH credentials were discovered (vagrant:vagrant). In a real enterprise environment
this would constitute a **confirmed initial access event** with potential for lateral
movement, privilege escalation, and data exfiltration.

## Recommendations

- Disable SSH password authentication — enforce key-based auth only
- Deploy fail2ban to block IPs after 5 failed attempts
- Implement account lockout after 3 failures for 30 minutes
- Never use default credentials in any environment
- Move SSH to a non-standard port to reduce automated targeting
- Configure Wazuh active response to auto-block brute force source IPs
