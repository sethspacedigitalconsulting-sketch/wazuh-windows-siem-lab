# Windows Failed-Logon Detection and Triage with Wazuh

## Overview

Built an isolated SIEM home lab and verified that Wazuh can collect and detect a failed Windows logon.

## Lab environment

- Wazuh 4.14.11 running in a VirtualBox VM
- Windows 11 endpoint with the Wazuh agent `dell-win11-lab`
- VirtualBox host-only network

## Test procedure

1. Enabled auditing for failed Windows logons.
2. Attempted to start Notepad with a deliberately nonexistent local account, `WazuhLabFake`.
3. Searched Wazuh Threat Hunting for the resulting alert.

## Finding

| Field | Value |
|---|---|
| Windows event ID | 4625 — failed logon |
| Target username | `WazuhLabFake` |
| Logon type | 2 — interactive |
| Source address | `::1` — IPv6 loopback |
| Wazuh alert | Logon Failure - Unknown user or bad password |
| Wazuh rule | 60122 |
| Severity | Level 5 |
| Alerts found | 1 |

## Analyst assessment

This was an intentional, local test using a nonexistent account. Wazuh detected the failed authentication. The event does not show a successful login. A single failed attempt does not demonstrate brute-force detection or establish the endpoint’s overall security.

The dashboard also displayed MITRE T1531 metadata. I based my assessment on the event evidence and did not conclude that an account was removed.

## Evidence

Add redacted screenshots of the active agent and expanded alert in a `screenshots` folder.

Before uploading, remove the computer name, Windows username, SID, and private lab IP from the screenshots.

## References

- [Microsoft: Windows Security auditing event 4625](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-4625)
- [Wazuh: Windows security rules](https://github.com/wazuh/wazuh-ruleset/blob/master/rules/0580-win-security_rules.xml)
