# Failed Login / Brute Force Detection
## 1. Scenario Overview:
In this scenario, a brute-force attack was simulated by repeatedly attempting to authenticate to a Windows desktop through the Remote Desktop Protocol (RDP).

The attack was launched from a Kali Linux machine using THC Hydra, a tool designed to perform automated login attempts. The objective was to generate multiple failed authentication events and evaluate how Wazuh detects and reports this activity.

This scenario documents the detection process, the events and alerts generated, the evidence collected, and the investigation workflow used to assess the activity.

---

## 2. Objective

- Simulate a brute-force attack against a Windows endpoint using RDP and THC Hydra from Kali Linux.

- Verify that failed logon attempts (Windows Event ID 4625) are successfully captured and detected by Wazuh.

- Investigate the generated alerts and verify that no successful logon (Event ID 4624) occurred following the failed attempts.

- Document the complete detection, alert triage, and investigation process.
  

## 3. Lab Environment

| Component | Detail |
|---|---|
| Target Endpoint | Windows 10 — `192.168.216.131` |
| Target Account | `victem` (local account created specifically for this scenario) |
| Attack Machine | Kali Linux |
| Attack Method | RDP brute-force attack using THC Hydra |
| Detection Platform | Wazuh (agent active and reporting to `192.168.216.130`) |
| Network Configuration | Host-only network (isolated from external networks) |

**Telemetry Scope:** Sysmon was installed on the Windows endpoint as part of the lab setup. However, the detection and investigation documented in this scenario are based on Windows Security Event ID `4625` and Wazuh built-in rules. No Sysmon event is presented as detection evidence in this scenario.

## 4. Pre-Attack Validation

Before launching the brute-force simulation, a series of validation checks were performed to ensure that the target Windows endpoint was properly configured to receive Remote Desktop Protocol (RDP) authentication attempts.

### 4.1 Verify the Target Account
A dedicated local test account named `victem` was created on the Windows 10 target specifically for this scenario.

```Windows 10 Powershell:

net user victem <password> /add

```
![image](../screenshots/CreateNewUserorTest.png)

The local account `victem` was verified using the Windows `net user` command to confirm that it exists and is active.

**Command:**
```powershell
net user victem
```

**Result:** The account was found and confirmed to be active.

![image](../screenshots/VerifyTargetAccount.png)

### 4.2 Verify RDP Configuration

The Windows Registry was checked to confirm that Remote Desktop connections are enabled.

**Command:**
```powershell
Get-ItemProperty "HKLM:\System\CurrentControlSet\Control\Terminal Server" -Name fDenyTSConnections
```

**Result:** The value was `0`, confirming that RDP connections are enabled.

![image](../screenshots/VerifyRDPConfiguration.png)

### 4.3 Verify RDP Network Accessibility

The RDP service port was tested remotely from the Kali Linux attack machine to confirm that the Windows endpoint was reachable over the lab network.

**Command (Kali Linux):**
```bash
nmap -Pn -p 3389 192.168.216.131
```

**Result:** TCP port `3389` was reported as `open`, confirming that the RDP port is accessible from Kali Linux.

![image](../screenshots/VerifyRDPNetwork.png)

### 4.4 Verify RDP User Permissions

The local group memberships were inspected to determine whether the test account had permission to access the target through Remote Desktop.

**Commands:**
```powershell
Get-LocalGroupMember "Remote Desktop Users"
Get-LocalGroupMember "Administrators"
```

**Result:** The `victem` account was not initially a member of either group. It was therefore added to the `Remote Desktop Users` group without granting administrative privileges.

**Command:**
```powershell
Add-LocalGroupMember -Group "Remote Desktop Users" -Member "victem"
```

The group membership was then verified to confirm that the account had been added successfully.

![image](../screenshots/VerifyRDPUserPermissions.png)

### 4.5 Verify Hydra Installation

Before executing the attack, the Hydra installation on the Kali Linux machine was verified to ensure that the tool was available and ready for use.

**Command:**
```bash
hydra -V
```

**Result:** THC Hydra version `9.6` was successfully identified.

![image](../screenshots/VerifyHydraInstallation.png)


### 4.6 Baseline Detection Verification

Before launching the full brute-force simulation, a single failed RDP authentication attempt was performed to establish a detection baseline.

The purpose of this test was to verify that:

- Windows Security successfully records the failed authentication attempt as Event ID `4625`.
- The event is collected and forwarded by the Wazuh agent.
- Wazuh processes the event and determines whether it generates an alert.
- Any successful logon events (Event ID `4624`) can be identified during the investigation.

The collected Windows events were compared with the alerts generated by Wazuh to evaluate the actual detection coverage.

**Note:** A Windows Security event does not necessarily result in a separate Wazuh alert. Event collection and alert generation were therefore evaluated independently.

#### 4.6.1 Generate a Failed RDP Login Attempt

A single failed RDP authentication attempt was initiated from the Kali Linux attack machine against the Windows 10 target using THC Hydra.

**Command:**

```bash
hydra -l victem -p 'WrongTestPassword!' -t 1 -V rdp://192.168.216.131
```

**Result:**

Hydra executed one RDP authentication attempt using the test account `victem` and an intentionally incorrect password. The attempt did not identify valid credentials, as indicated by the result:

`1 of 1 target completed, 0 valid password found`

**Evidence:**

![image](../screenshots/RDPAuthenticationAttempt.png)

#### 4.6.2 Verify the Windows Security Event

The Windows Security event log was inspected to verify whether the failed RDP authentication attempt was recorded successfully.

**Event ID:** 4625 — An account failed to log on.

**Evidence:**

![image](../screenshots/WindowsSecurityEvent.png)

#### 4.6.3 Verify Event Collection in Wazuh

After confirming that Windows recorded the failed authentication attempt as Event ID `4625`, the Wazuh Dashboard was inspected to verify that the corresponding event was successfully collected and indexed.

The event was located using the following search query:

**Search Query:**

```text
data.win.system.eventID: 4625
```

**Result:**

The failed logon event (Event ID `4625`) was successfully located in the Wazuh Dashboard. This confirms that the Windows Security event was collected and made available for investigation in Wazuh.

**Evidence:**

![image](../screenshots/WindowsSecurityEvent2.png)

![image](../screenshots/WindowsSecurityEvent1.png)

In addition to verifying event collection, the Wazuh alert index
(`wazuh-alerts-*`) was inspected to determine whether the failed
authentication event generated a security alert.

**Result:**

The Event ID `4625` record was successfully located in
`wazuh-alerts-*`, confirming that Wazuh processed the failed
authentication event and generated an alert.

The alert contained the following information:

- Target Account: `victem`
- Source IP: `192.168.216.133`
- Source Workstation: `kali`
- Authentication Package: `NTLM`
- Event ID: `4625`
- Failure SubStatus: `0xc000006a`

This confirms that Wazuh can generate an alert for an individual
failed authentication attempt. Detection of repeated failed
authentication patterns will be evaluated in the simulated attack.

**Evidence:**

![image](../screenshots/wazuhAlerts.png)

### 4.7 Verify Account Lockout Policy

The Windows account lockout policy was inspected to determine whether repeated failed authentication attempts could result in the test account being locked during the brute-force simulation.

**Command:**

```powershell
auditpol /get /subcategory:"Logon"
```

**Result:**

The account lockout threshold was set to `Never`, indicating that the local account policy does not enforce automatic account lockout after repeated failed login attempts.

This configuration allows the controlled brute-force simulation to proceed without triggering an automatic account lockout under the current local policy.

**Evidence:**

![image](../screenshots/VerifyAccountLockoutPolicy.png)

## 5. Simulated Activity

### Attack Execution

A controlled RDP brute-force simulation was launched from Kali Linux against the Windows target using THC Hydra.

The attack targeted the dedicated local test account `victem` using a predefined list of intentionally incorrect passwords.

**Attack Configuration:**

| Parameter | Value |
|---|---|
| Source | Kali Linux |
| Target | Windows 10 |
| Target IP | `192.168.216.131` |
| Target Account | `victem` |
| Protocol | RDP |
| Attack Tool | THC Hydra |
| Concurrent Tasks | 1 |
| Password Attempts | 10 |

**Execution Command:**

```bash
hydra -l victem -P passwords.txt -t 1 -V rdp://192.168.216.131
```

**Expected Outcome:**

The simulation is expected to generate multiple failed authentication attempts, which should be recorded by Windows Security as Event ID `4625` and forwarded to Wazuh for detection and investigation.

**Evidence:**

![image](../screenshots/simulation.png)


## 6. Logs and Alerts Generated

- **Windows Security Events:** 10 Event ID `4625` records for failed logons targeting `victem`.
![image](../screenshots/eventviewer.png)

- **Wazuh Alerts:** 10 alerts were generated in total: 9 individual failed-logon alerts from Rule `60122` and 1 multiple-logon-failures alert from Rule `60204`.
![image](../screenshots/wazuhDashboard.png)

- **Wazuh Dashboard:** The authentication failure counter showed 10 events.
![image](../screenshots/wazuhalerts11.png)

  
## 7. Detection Logic

The detection relied on **Wazuh built-in rules**; no custom detection rule was created for this scenario.

| Rule ID | Description | Level | Detection Role |
|---|---|---:|---|
| `60122` | Logon Failure - Unknown user or bad password | 5 | Identifies an individual failed logon. |
| `60204` | Multiple Windows Logon Failures | 10 | Identifies repeated Windows logon failures. |

Both rules processed Windows Security Event ID `4625`. In this simulation, Rule `60122` generated 9 individual failed-logon alerts. The 10th failed-logon event also satisfied the correlation conditions for Rule `60204`, which generated one higher-severity multiple-logon-failures alert and included the MITRE ATT&CK mapping `T1110 - Brute Force`.

Rule `60204` correlates repeated failed logon events using the source IP address. Therefore, the repeated activity from `192.168.216.133` was the basis for the correlation, while `victem` was the targeted account identified during the investigation.

The relevant events were reviewed in the Wazuh Dashboard using the following query:

```text
data.win.system.eventID: 4625
```

## 8. Investigation Steps

### 8.1 Alert Validation

Reviewed the alerts generated in Wazuh Dashboard using the `wazuh-alerts-*` index and filtered Windows Security Event ID `4625`.

The investigation identified 10 failed logon events associated with the simulated attack: 9 generated individual alerts through Rule `60122`, while the 10th event also triggered the correlated alert from Rule `60204`.

The events were collected from the monitored endpoint:

- **Agent:** `Windows-Victim`
- **Agent IP:** `192.168.216.131`
- **Target Account:** `victem`
- **Source IP:** `192.168.216.133`

### 8.2 Source Attribution

Analyzed the authentication event fields to identify the origin of the failed logon attempts.

The collected events consistently showed:

- **Source IP:** `192.168.216.133`
- **Workstation Name:** `kali`
- **Authentication Package:** `NTLM`
- **Logon Type:** `3` (Network Logon)

These indicators matched the Kali Linux attack machine used during the simulation.

### 8.3 Failure Analysis

Reviewed the Windows authentication failure details:

- **Event ID:** `4625`
- **Status:** `0xC000006D`
- **SubStatus:** `0xC000006A`
- **Failure Reason:** Unknown user name or bad password.

The SubStatus value `0xC000006A` indicates an incorrect password.

### 8.4 Brute Force Detection Verification

During the investigation, Wazuh generated two relevant detection types:

| Rule ID | Description | Level |
|---|---|---|
| `60122` | Logon Failure - Unknown user or bad password | 5 |
| `60204` | Multiple Windows Logon Failures | 10 |

Rule `60122` generated 9 individual alerts for failed authentication events. The 10th event also met the correlation conditions for Rule `60204`, which generated one higher-severity alert for multiple Windows logon failures.

Rule `60204` correlates repeated failed logon events using the source IP address. In this simulation, the repeated events originated from `192.168.216.133`, while the investigation identified `victem` as the targeted account.

The Rule `60204` alert included:

- **Frequency:** `8`
- **MITRE ATT&CK Technique:** `T1110 - Brute Force`
- **MITRE Tactic:** `Credential Access`

This confirms that Wazuh successfully detected the simulated brute-force activity.

### 8.5 Successful Logon Verification

Searched for Windows Security Event ID `4624` associated with the target account `victem` within the attack timeframe.

No matching successful logon events were found during the investigated period.

### 8.6 Timeline Analysis

The 10 failed authentication events occurred within the following timeframe:

- **First observed attempt:** `Nov 26, 2026 @ 20:16:57`
- **Last observed attempt:** `Nov 26, 2026 @ 20:17:16`
- **Total observed events:** `10`
- **Approximate duration:** `19 seconds`

The repeated attempts originated from the same source IP and targeted the same account.

### 8.7 Analyst Verdict

**Classification:** True Positive - Brute Force Activity

The investigation confirmed that the simulated attack generated repeated failed network authentication attempts against the `victem` account.

Wazuh successfully collected the Windows Security events, identified individual authentication failures, and generated a Level 10 alert through Rule `60204`, mapped to MITRE ATT&CK technique `T1110 - Brute Force`.

No matching successful logon event was identified within the investigated timeframe.

**Investigation Result:** The simulated brute-force activity was successfully detected and investigated.

## 9. Evidence / Screenshots

This section presents the key evidence collected during the investigation to support the detection findings and analyst verdict.

### 9.1 Failed Logon Events Overview

The Wazuh Dashboard was used to review the failed authentication events generated during the simulation.

The search results show 10 Windows Security Event ID `4625` events associated with the target account `victem`.

**Evidence:**

![image](../screenshots/evidence1.png)

### 9.2 Detailed Authentication Failure Event

A representative Event ID `4625` alert was inspected to examine the authentication failure details and identify the source of the activity.

The event contained the following indicators:

- **Target Account:** `victem`
- **Source IP:** `192.168.216.133`
- **Source Workstation:** `kali`
- **Logon Type:** `3` (Network Logon)
- **Authentication Package:** `NTLM`
- **Status:** `0xC000006D`
- **SubStatus:** `0xC000006A` (Incorrect Password)

**Evidence:**

![image](../screenshots/evidence2.png)

### 9.3 Brute Force Detection Alert

Wazuh generated a Level 10 alert through built-in Rule `60204`, identifying multiple Windows logon failures.

The alert was mapped to MITRE ATT&CK technique `T1110` (Brute Force), under the Credential Access tactic.

**Alert Details:**

| Field | Value |
|---|---|
| Rule ID | `60204` |
| Rule Description | Multiple Windows Logon Failures |
| Rule Level | `10` |
| Frequency | `8` |
| MITRE ATT&CK Technique | `T1110 - Brute Force` |
| MITRE ATT&CK Tactic | Credential Access |
| Windows Event ID | `4625` |
| Target Account | `victem` |
| Source IP Address | `192.168.216.133` |
| Source Workstation | `kali` |
| Target Agent | `Windows-Victim` |
| Target Agent IP | `192.168.216.131` |
| Logon Type | `3` (Network Logon) |
| Authentication Package | `NTLM` |
| Status | `0xC000006D` |
| SubStatus | `0xC000006A` (Incorrect Password) |

**Alert Analysis:**

The alert was generated after repeated failed Windows logon events originating from the Kali Linux machine. The source IP address `192.168.216.133` was used by Wazuh's correlation logic to identify the repeated activity. The investigation identified `victem` as the targeted account.

The frequency value `8` is the frequency reported in the Rule `60204` alert; it should not be interpreted as the total number of failed attempts in the complete simulation. Across the scenario, 10 failed authentication events were observed: 9 individual alerts from Rule `60122` and one correlated alert from Rule `60204`.

The Windows status and substatus values indicate a failed authentication caused by an incorrect password. No successful logon was identified within the investigated timeframe.

### 9.4 Successful Logon Verification

To check whether the simulated activity resulted in a successful authentication, the Wazuh Dashboard was queried for Windows Security Event ID `4624` associated with the target account `victem` during the investigation timeframe.

No matching successful logon events were found within the investigated period.

**Evidence:**

![image](../screenshots/evidence4.png)

## 10. MITRE ATT&CK Mapping

The simulated activity was mapped to the following MITRE ATT&CK technique based on the detection generated by Wazuh.

| Tactic | Technique ID | Technique Name | Description |
|---|---|---|---|
| Credential Access | `T1110` | Brute Force | Repeated authentication attempts were performed against the target account using different passwords. |

### Detection Evidence

- **Detection Platform:** Wazuh
- **Rule ID:** `60204`
- **Rule Description:** Multiple Windows Logon Failures
- **Rule Level:** `10`
- **MITRE ATT&CK Technique:** `T1110 - Brute Force`

The technique mapping was present in the Wazuh alert generated during the investigation.

**Reference:** [MITRE ATT&CK - T1110: Brute Force](https://attack.mitre.org/techniques/T1110/)

**Mapping Result:** The simulated activity is consistent with the MITRE ATT&CK Brute Force technique under the Credential Access tactic.
## 11. Response / Remediation

Based on the investigation results, the activity was classified as a **True Positive - Brute Force Attempt**.

The following response actions are recommended for handling this type of incident in a production environment.

### 11.1 Recommended Response Actions

1. **Validate the Alert:** Confirm the source IP, target account, affected endpoint, and authentication failure pattern.
2. **Investigate the Source:** Identify the device responsible for the repeated authentication attempts and determine whether the activity is authorized.
3. **Contain the Threat:** If the source is unauthorized or compromised, isolate the affected source endpoint according to the organization's incident response procedures.
4. **Protect the Target Account:** Review the account for suspicious activity. Consider temporarily disabling or locking the account if the investigation justifies it.
5. **Strengthen RDP Security:** Restrict Remote Desktop access to trusted sources and enforce appropriate firewall rules.
6. **Apply Preventive Controls:** Enforce strong passwords, account lockout policies, and Multi-Factor Authentication (MFA) where supported.
7. **Monitor Follow-up Activity:** Continue monitoring failed logons (Event ID `4625`), successful logons (Event ID `4624`), and account lockouts (Event ID `4740`).
8. **Document and Escalate:** Record the investigation findings and escalate the incident according to SOC procedures when necessary.

### 11.2 Actions Taken in This Lab

The activity was performed in a controlled, isolated lab environment for detection and investigation purposes.

- Confirmed the Wazuh alert and correlated it with Windows Security Event Logs.
- Identified the source IP address and targeted account.
- Verified that 10 failed authentication events were generated.
- Confirmed that no matching successful logon event (Event ID `4624`) was found within the investigation time window.
- Classified the activity as a True Positive brute-force attempt.

No production containment or account remediation actions were performed because this was a controlled simulation.

### 11.3 Remediation Outcome

The investigation successfully demonstrated the detection and analysis of repeated RDP authentication failures using Wazuh and Windows Security Event Logs.

The recommended response actions provide a practical starting point for handling similar incidents in a production SOC environment.
## 12. Lessons Learned

This scenario provided practical experience in detecting and investigating brute-force authentication attempts against a Windows endpoint.

### 12.1 Key Findings

- **Log Visibility:** Windows Security Event ID `4625` provided the authentication failure details required for investigation.
- **Centralized Monitoring:** Wazuh successfully collected and displayed the Windows authentication events.
- **Detection Correlation:** Wazuh Rule `60204` identified the repeated authentication failures and generated a higher-severity alert.
- **Source Attribution:** The investigation identified the source IP address (`192.168.216.133`) and workstation name (`kali`).
- **Evidence-Based Analysis:** Correlating Wazuh alerts with Windows Security Event Logs helped validate the detection and distinguish individual failures from a broader attack pattern.
- **MITRE ATT&CK Mapping:** The activity was mapped to `T1110 - Brute Force` under the Credential Access tactic.

### 12.2 Improvement Opportunities

The lab can be further improved by:

- Developing custom Wazuh detection rules for specific authentication patterns.
- Testing different brute-force scenarios and detection thresholds.
- Adding automated alert enrichment and incident response workflows.
- Integrating a SOAR platform to automate selected response actions.
- Expanding detection coverage to include additional Windows security events.

### 12.3 Overall Learning Outcome

This exercise demonstrated the importance of combining SIEM alerts, endpoint logs, event correlation, and analyst investigation to identify and validate suspicious authentication activity.

It also highlighted that an alert alone is not sufficient to confirm an incident; proper investigation and supporting evidence are essential.

## 13. Status

<badge color="success">Completed</badge>

**Scenario:** Failed Login / Brute Force Detection

**Status:** Successfully Tested and Documented

### Validation Results

| Validation Item | Result |
|---|---|
| Hydra brute-force simulation | Successful |
| Windows Security Event Generation | Confirmed |
| Wazuh Log Collection | Confirmed |
| Individual Failed Login Detection | Confirmed |
| Multiple Failed Login Detection | Confirmed |
| Source IP Identification | Confirmed |
| Event Correlation and Investigation | Completed |
| Successful Logon Verification | Completed |
| MITRE ATT&CK Mapping | Completed |
| Analyst Verdict | True Positive |

### Final Outcome

The lab successfully demonstrated the end-to-end detection and investigation of a simulated RDP brute-force attempt against a Windows endpoint using Wazuh and Windows Security Event Logs.

The scenario is completed and documented, with evidence supporting the detection, investigation, and analyst verdict.
