# Scenario 1 — RDP Brute-Force Detection

## 1. Scenario Overview

A controlled brute-force simulation was performed against a Windows 10 endpoint over RDP. The attack originated from Kali Linux and used THC Hydra to generate repeated failed authentication attempts.

The objective was to validate the collection of Windows authentication events, assess Wazuh's built-in detection, and investigate whether the activity resulted in a successful logon.

**Scenario verdict:** True Positive — simulated brute-force activity.

## 2. Lab Environment

| Component | Detail |
|---|---|
| Target Endpoint | Windows 10 — `192.168.216.131` |
| Target Account | `victem` (dedicated local test account) |
| Attack Machine | Kali Linux — `192.168.216.133` |
| Attack Tool | THC Hydra 9.6 |
| Protocol | RDP |
| Detection Platform | Wazuh |
| Wazuh Manager | `192.168.216.130` |
| Wazuh Agent | `Windows-Victim` |
| Network | Host-only lab network |

**Telemetry scope:** Sysmon was installed on the Windows endpoint as part of the lab setup. However, this scenario uses Windows Security Event ID `4625` and Wazuh built-in rules as its detection evidence. No Sysmon event is claimed as part of this detection.

## 3. Pre-Attack Validation

The following checks confirmed that the target and attack tool were ready.

| Check | Validation | Result |
|---|---|---|
| Test account | `net user victem` | Account exists and is active. |
| RDP configuration | Checked `fDenyTSConnections` in the Windows registry. | Value `0`; RDP is enabled. |
| RDP connectivity | `nmap -Pn -p 3389 192.168.216.131` from Kali. | TCP port `3389` is open. |
| RDP permissions | Checked local group membership and added `victem` to `Remote Desktop Users`. | Account has RDP access without administrator privileges. |
| Hydra installation | `hydra -V` | THC Hydra 9.6 is available. |

**Evidence**

![Target account](../screenshots/VerifyTargetAccount.png)

![RDP configuration](../screenshots/VerifyRDPConfiguration.png)

![RDP port accessibility](../screenshots/VerifyRDPNetwork.png)

![RDP user permissions](../screenshots/VerifyRDPUserPermissions.png)

![Hydra version](../screenshots/VerifyHydraInstallation.png)

## 4. Detection Pipeline Baseline

Before the full simulation, one failed RDP authentication attempt was generated using an intentionally invalid test credential. Credential values are excluded from this documentation.

The purpose was to verify the complete telemetry path:

1. Windows records the failed authentication as Security Event ID `4625`.
2. The Wazuh agent forwards the event.
3. Wazuh processes the event and generates an alert.

**Result:** The failed attempt appeared in Windows Security logs and in the Wazuh alert index (`wazuh-alerts-*`). The alert identified the target account, source IP, workstation, and authentication failure details.

The event was located in the Wazuh Dashboard using:

```text
data.win.system.eventID: 4625
```

This baseline confirmed that an individual failed logon could generate a Wazuh alert before testing repeated attempts.

**Evidence**

![Failed RDP authentication attempt](../screenshots/RDPAuthenticationAttempt.png)

![Windows Security Event 4625](../screenshots/WindowsSecurityEvent.png)

![Event 4625 in Wazuh](../screenshots/WindowsSecurityEvent2.png)

![Individual failed-logon alert](../screenshots/wazuhAlerts.png)

## 5. Attack Simulation

A controlled RDP brute-force simulation was launched from Kali Linux against the dedicated Windows test account.

| Parameter | Value |
|---|---|
| Source | Kali Linux |
| Source IP | `192.168.216.133` |
| Target | Windows 10 |
| Target IP | `192.168.216.131` |
| Target Account | `victem` |
| Protocol | RDP |
| Tool | THC Hydra 9.6 |
| Concurrent Tasks | 1 |
| Password Attempts | 10 |

**Execution command:**

```bash
hydra -l victem -P passwords.txt -t 1 -V rdp://192.168.216.131
```

The password list contained test values only. No account password or valid credential is included in this documentation.

**Evidence**

![Hydra brute-force simulation](../screenshots/simulation.png)

## 6. Detection Results

The simulation produced the following results:

| Source | Result |
|---|---|
| Windows Security | 10 failed-logon events (Event ID `4625`). |
| Wazuh Rule `60122` | 9 individual failed-logon alerts, Level 5. |
| Wazuh Rule `60204` | 1 correlated multiple-logon-failures alert, Level 10. |
| Wazuh Dashboard | 10 authentication failures displayed. |

### Relevant Wazuh Rules

| Rule ID | Description | Level | Purpose |
|---|---|---:|---|
| `60122` | Logon Failure - Unknown user or bad password | 5 | Detects an individual failed logon. |
| `60204` | Multiple Windows Logon Failures | 10 | Detects repeated Windows logon failures. |

Both rules processed Windows Security Event ID `4625`. The correlated Rule `60204` alert included the MITRE ATT&CK mapping `T1110 - Brute Force` under the Credential Access tactic.

**Important count distinction:** The simulation generated 10 Windows failure events. Wazuh produced 9 individual alerts through Rule `60122` and one correlated alert through Rule `60204`. The `Frequency: 8` field in the Rule `60204` alert is the rule's reported correlation frequency; it is not the total number of attempts in the simulation.

**Evidence**

![Windows failed-logon events](../screenshots/eventviewer.png)

![Wazuh detection overview](../screenshots/wazuhDashboard.png)

![Authentication failure count](../screenshots/wazuhalerts11.png)

## 7. Investigation and Analyst Verdict

The Wazuh alerts were reviewed alongside the underlying Windows Security events to validate the source, target, failure reason, and timeline.

### 7.1 Event Analysis

The investigated Event ID `4625` records contained these values:

| Field | Observed value |
|---|---|
| Target Account | `victem` |
| Source IP | `192.168.216.133` |
| Source Workstation | `kali` |
| Target Agent | `Windows-Victim` |
| Target Agent IP | `192.168.216.131` |
| Authentication Package | `NTLM` |
| Logon Type | `3` (Network Logon) |
| Status | `0xC000006D` |
| SubStatus | `0xC000006A` (Incorrect Password) |

The source IP and workstation name matched the Kali Linux machine used to run the simulation. The SubStatus value indicates an incorrect password.

The recorded Logon Type is reported as observed in the Windows event; it has not been changed or inferred from the fact that the simulation used RDP.

### 7.2 Correlated Alert

Rule `60204` generated a Level 10 alert for repeated Windows logon failures.

| Alert field | Value |
|---|---|
| Rule ID | `60204` |
| Rule Level | `10` |
| Frequency | `8` |
| Event ID | `4625` |
| Source IP | `192.168.216.133` |
| Target Account | `victem` |
| MITRE ATT&CK | `T1110 - Brute Force` |
| MITRE Tactic | Credential Access |

The repeated failures originated from the same source IP. The investigation identified `victem` as the targeted account.

### 7.3 Timeline and Successful-Logon Check

| Item | Result |
|---|---|
| First observed failure | Nov 26, 2026 @ 20:16:57 |
| Last observed failure | Nov 26, 2026 @ 20:17:16 |
| Failed-logon events | 10 |
| Approximate duration | 19 seconds |

A search for Windows Security Event ID `4624` associated with `victem` during the investigation timeframe returned no matching successful logon events.

**Evidence**

![Detailed authentication failure event](../screenshots/evidence2.png)

![Successful-logon verification](../screenshots/evidence4.png)

### 7.4 Analyst Verdict

**Classification: True Positive — Brute Force Activity**

The evidence confirms repeated failed network authentication attempts against the `victem` account from the Kali Linux host. Windows recorded the failures, Wazuh generated individual and correlated alerts, and Rule `60204` raised a Level 10 alert mapped to MITRE ATT&CK `T1110`.

No matching successful logon was identified within the investigated timeframe. The verdict applies to the simulated activity in this lab.

## 8. Response and Recommendations

### Actions performed in the lab

- Correlated Wazuh alerts with Windows Security Event ID `4625`.
- Identified the source IP, source workstation, and targeted account.
- Reviewed the failure status and substatus values.
- Checked for a matching successful logon (Event ID `4624`).
- Classified the simulated activity as a True Positive.

No production containment or account-remediation actions were performed because this was a controlled lab simulation.

### Recommended actions in a production environment

1. Validate the source, target account, endpoint, and authentication pattern.
2. Determine whether the source host is authorized; isolate or block it if compromise is confirmed and policy permits.
3. Restrict RDP access to approved hosts and enforce appropriate firewall rules.
4. Review the target account and consider disabling or locking it when justified by the investigation.
5. Enforce strong passwords, suitable account lockout controls, and MFA where supported.
6. Monitor related authentication activity, including failed logons (Event ID `4625`), successful logons (Event ID `4624`), and account lockouts (Event ID `4740`).
7. Document the findings and escalate according to the organization's incident-response process.

## 9. Outcome

<badge color="success">Completed</badge>

The scenario demonstrated the end-to-end detection and investigation of a simulated RDP brute-force attempt using Windows Security logs and Wazuh built-in rules.

| Validation | Result |
|---|---|
| Attack simulation | Completed |
| Windows Event ID `4625` generation | Confirmed |
| Wazuh event collection | Confirmed |
| Individual failed-logon detection | Confirmed |
| Multiple-failure correlation | Confirmed |
| Source attribution | Confirmed |
| Successful-logon check | Completed |
| MITRE ATT&CK mapping | Confirmed |
| Analyst verdict | True Positive |

**Detection reference:** [MITRE ATT&CK — T1110: Brute Force](https://attack.mitre.org/techniques/T1110/)
