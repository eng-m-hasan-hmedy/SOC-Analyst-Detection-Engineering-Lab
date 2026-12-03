# Scenario 4 — Malicious Scheduled Task Persistence (Custom Detection Rule)

## 1. Scenario Overview

This scenario simulates an attacker establishing persistence on a compromised Windows endpoint by creating a masqueraded scheduled task (`\WindowsSystemUpdater`) that executes a payload from a world-writable directory (`C:\Users\Public\updater.exe`) with `SYSTEM` privileges (`S-1-5-18`) at user logon.

Because legitimate administrative tools and software installers routinely create scheduled tasks, relying solely on default logs can result in missed detections. The objective of this lab is to enable Windows Scheduled Task auditing, engineer a custom Wazuh detection rule targeting Windows Security Event ID `4698`, and validate real-time alert generation across both the endpoint and the Wazuh SIEM.

**Scenario Objectives:**
- Enable `Other Object Access Events` auditing on the Windows endpoint to capture Event ID `4698`.
- Simulate scheduled task persistence using `schtasks.exe` with `SYSTEM` execution context.
- Engineer a custom Wazuh XML rule (`100111`) in `local_rules.xml` mapped to MITRE ATT&CK `T1053.005`.
- Correlate endpoint telemetry from Windows Event Viewer with the Wazuh JSON alert document.

---

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Target Endpoint | Windows 10 (`Windows-Victim` / `DESKTOP-I0N5RK3`) |
| Target IP | `192.168.216.131` |
| Wazuh Manager | `192.168.216.130` (`wazuh-srv-01`) |
| Wazuh Agent | `Windows-Victim` (ID: `001`) |
| Log Source | Windows Security Event Log (`Security`) |
| Windows Event ID | `4698` (A scheduled task was created) |
| Custom Rule ID | `100111` |
| MITRE ATT&CK | `T1053.005` — Scheduled Task/Job: Scheduled Task |

---

## 3. Detection Engineering (Custom Rule)

By default, Windows does not audit scheduled task creation unless `Other Object Access Events` is enabled. After enabling auditing via `auditpol`, the following custom rule was engineered in `/var/ossec/etc/rules/local_rules.xml` on `wazuh-srv-01` to escalate Event ID `4698` to a Level 12 high-severity alert:

```xml
<group name="windows,sysmon,persistence,">

  <rule id="100111" level="12">
    <if_sid>60103, 60009</if_sid>
    <field name="win.system.eventID">^4698\$</field>
    <description>Custom Detection: Scheduled Task Created (Event ID 4698)</description>
    <mitre>
      <id>T1053.005</id>
    </mitre>
  </rule>

</group>
```

**Rule Logic Breakdown:**
- **`<if_sid>60103, 60009</if_sid>`**: Evaluates events decoded from the Windows Security EventChannel.
- **`<field name="win.system.eventID">^4698$</field>`**: Triggers specifically when a new scheduled task is registered.
- **`level="12"`**: Elevates visibility to a high-severity alert and enables SOC dashboard prioritization.

---

## 4. Attack Simulation

First, scheduled task auditing was enabled on `Windows-Victim`, followed by executing `schtasks.exe` from an elevated Command Prompt session to register the persistence mechanism.

**Audit Policy & Execution Commands:**

```cmd
auditpol /set /subcategory:"Other Object Access Events" /success:enable /failure:enable
schtasks /create /tn "WindowsSystemUpdater" /tr "C:\Users\Public\updater.exe" /sc onlogon /ru SYSTEM
```

**Command Breakdown:**
- `/create`: Registers a new scheduled task on the local machine.
- `/tn "WindowsSystemUpdater"`: Uses a masqueraded task name mimicking a legitimate Windows update service.
- `/tr "C:\Users\Public\updater.exe"`: Points execution to a binary staged in a world-writable public folder.
- `/sc onlogon`: Configures the task to trigger automatically whenever any user logs on.
- `/ru SYSTEM`: Escalates execution context to `NT AUTHORITY\SYSTEM` (`S-1-5-18`).

---

## 5. Detection Results

Immediately upon task registration, Windows generated Security Event ID `4698` (`EventRecordID: 10191`), triggering custom Wazuh rule `100111`.

| Field | Observed Value |
|---|---|
| Wazuh Rule ID | `100111` |
| Rule Level | `12` (High Severity) |
| Agent Name | `Windows-Victim` (`001`) |
| Hostname | `DESKTOP-I0N5RK3` |
| Timestamp (UTC) | `2026-12-03T12:34:09.202+0000` |
| Timestamp (Local) | `Dec 3, 2026 @ 15:34:09.202` |
| Windows Event ID | `4698` |
| Task Name | `\WindowsSystemUpdater` |
| Subject Account | `DESKTOP-I0N5RK3\Hmedy` (`Logon ID: 0x78BCA`) |
| Client Process ID (PID) | `8184` |
| Parent Process ID (PID) | `4136` |
| Run-As Principal SID | `S-1-5-18` (`NT AUTHORITY\SYSTEM`) |

### Evidence 1 — Wazuh Dashboard Alert (`Rule 100111`)
![Wazuh Dashboard Alert Rule 100111](../screenshots/Wazuh_Dashboard_Alert_Rule_100111.png)

### Evidence 2 — Windows Event Viewer (`Security Event ID 4698`)
![Windows Event Viewer Event ID 4698](../images/04-schtasks-event-viewer.png)

---

## 6. Investigation & Telemetry Analysis

Inspecting the raw JSON event (`data.win.eventdata.taskContent`) in Wazuh Threat Hunting exposed the full XML configuration of the newly registered task:

- **Malicious Binary Path (`<Command>`):** Confirmed execution of `C:\Users\Public\updater.exe`, a non-standard directory frequently abused by threat actors for payload staging.
- **Trigger Mechanism (`<LogonTrigger>`):** Confirmed persistence across user sessions via logon trigger (`StartBoundary: 2026-12-03T14:34:00`).
- **Privilege Context (`<UserId>`):** Identified SID `S-1-5-18`, confirming the task executes under `LOCAL SYSTEM` privileges rather than the creating user (`DESKTOP-I0N5RK3\Hmedy`).
- **Process Correlation:** Windows Security telemetry linked the registration to `ClientProcessId: 8184` (`schtasks.exe`) spawned by `ParentProcessId: 4136` (`cmd.exe`).

### Evidence 3 — Wazuh Threat Hunting JSON Telemetry
![Wazuh JSON Event Telemetry](../images/04-schtasks-json-details.png)

---

## 7. MITRE ATT&CK Mapping

| Technique ID | Technique | Tactic |
|---|---|---|
| `T1053.005` | Scheduled Task/Job: Scheduled Task | Execution, Persistence, Privilege Escalation |
| `T1036.005` | Masquerading: Match Legitimate Name or Location | Defense Evasion |

---

## 8. Analyst Verdict

**Verdict: True Positive — Simulated Persistence via Scheduled Task**

Custom rule `100111` successfully detected the creation of `\WindowsSystemUpdater` in real time. Correlating Windows Event Viewer (`Event ID 4698`) with the parsed XML `taskContent` field inside the Wazuh alert provided complete visibility into the payload path (`C:\Users\Public\updater.exe`), trigger type (`LogonTrigger`), and execution privileges (`S-1-5-18`).

---

## 9. Response & Remediation

**Containment & Eradication Steps:**
1. **Remove Unauthorized Task:** Delete the malicious scheduled task immediately (`schtasks /delete /tn "WindowsSystemUpdater" /f`).
2. **Quarantine Staged Binary:** Inspect `C:\Users\Public\` for `updater.exe`, compute its SHA256 hash, and quarantine or remove the file.
3. **Host Isolation:** Isolate `Windows-Victim` (`192.168.216.131`) from the network if outbound C2 connections or additional persistence artifacts are discovered.
4. **Account & Logon Review:** Audit activity associated with `DESKTOP-I0N5RK3\Hmedy` (`Logon ID: 0x78BCA`) to identify the initial access vector.
