# Scenario 2 — New Administrator Account Created

## 1. Scenario Overview

This scenario simulates the creation of a new local Windows account followed by adding it to the local Administrators group.

The objective is to evaluate Wazuh's built-in detection capabilities for account creation and administrative group modifications.

**Scenario Objectives:**
- Detect the creation of a new local user account.
- Detect the addition of that account to the Administrators group.
- Correlate Windows Security events with Wazuh alerts.
- Investigate the account creation and privilege assignment activity.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Target Endpoint | Windows 10 |
| Hostname | Windows-Victim |
| IP Address | 192.168.216.131 |
| Wazuh Manager | 192.168.216.130 |
| Wazuh Agent | Windows-Victim |
| New Account | lab_admin_test |
| Target Group | Administrators |

## 3. Attack Simulation

The simulation was performed locally on Windows 10 using an elevated PowerShell session.

**Step 1 — Create a Local User**

```powershell
New-LocalUser -Name "lab_admin_test" -NoPassword -Description "SOC Lab Test Account"
```

**Step 2 — Add the User to Administrators**

```powershell
Add-LocalGroupMember -Group "Administrators" -Member "lab_admin_test"
```

The second operation completed successfully, and membership was verified using `Get-LocalGroupMember`.

## 4. Detection Results

Wazuh successfully detected both operations using its built-in Windows Security rules.

### 4.1 Account Creation

| Field | Value |
|---|---|
| Windows Event ID | 4720 |
| Wazuh Rule ID | 60109 |
| Rule Level | 8 |
| Description | User account enabled or created |
| Target Account | lab_admin_test |
| Subject Account | Hmedy |
| Event Result | AUDIT_SUCCESS |

Windows Event ID 4720 recorded the creation of the new local account.

Wazuh generated a Level 8 alert using built-in rule 60109.

![Target account](../screenshots/WazuhAccountCreationDetection.png)

### 4.2 Administrator Group Modification

| Field | Value |
|---|---|
| Windows Event ID | 4732 |
| Wazuh Rule ID | 60154 |
| Rule Level | 12 |
| Description | Administrators Group Changed |
| Target Group | Administrators |
| Subject Account | Hmedy |
| Event Result | AUDIT_SUCCESS |

Windows Event ID 4732 recorded the addition of a member to a security-enabled local group.

Wazuh generated a Level 12 alert using built-in rule 60154.
![Target account](../screenshots/WazuhPrivilegeAssignmentDetection.png)

## 5. Investigation & Analysis

The two events were examined to establish the relationship between account creation and administrative privilege assignment.

**Key findings:**

- The account `lab_admin_test` was successfully created.
- The account was subsequently added to the local Administrators group.
- The same account SID appeared in both events:
  - Event 4720: `S-1-5-21-637002889-1521823347-2763692688-1003`
  - Event 4732: `S-1-5-21-637002889-1521823347-2763692688-1003`
- The activity was performed by the account `Hmedy`.
- The target group SID was `S-1-5-32-544`, identifying the built-in Administrators group.

![Target account](../screenshots/abAdminCreation.png)

![Target account](../screenshots/AdministratorGroupModification.png)

**Account State:**

The account creation event indicated that the new account was disabled and had the `Password Not Required` attribute enabled.

Therefore, the investigation confirms successful account creation and administrative group membership assignment, but does not establish that the account was enabled or used for an interactive login.

## 6. MITRE ATT&CK Mapping

| Technique | ID | Description |
|---|---|---|
| Create Account: Local Account | T1136.001 | Creation of a local account |
| Additional Local or Domain Groups | T1098.007 | Addition of an account to an additional local or domain group |

These techniques describe the two observed activities: account creation and subsequent administrative group membership modification.

## 7. Analyst Verdict

**Verdict: True Positive — Simulated Activity**

Both activities were successfully executed and detected by Wazuh.

The investigation confirmed that the newly created local account was added to the Administrators group, demonstrating successful detection of account creation and privilege assignment.

This verdict applies to the controlled lab simulation. In a production environment, the legitimacy of similar activity must be evaluated against authorized administrative operations and organizational context.

## 8. Response & Recommendations

**Recommended Response:**

- Verify whether the account creation was authorized.
- Identify the administrator responsible for the activity.
- Review the new account's group memberships and account status.
- Disable or remove unauthorized accounts.
- Remove unauthorized administrative group memberships.
- Investigate subsequent authentication and activity associated with the account.

**Conclusion:**

This scenario demonstrated Wazuh's ability to detect two important Windows security events: local account creation and modification of the local Administrators group.

The successful detection of both operations provides visibility into account manipulation and potential privilege escalation activity.
