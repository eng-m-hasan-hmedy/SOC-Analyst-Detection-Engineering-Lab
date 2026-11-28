# Scenario 3 — Suspicious PowerShell Execution

## 1. Scenario Overview

This scenario demonstrates the detection and investigation of suspicious PowerShell execution involving a hidden PowerShell child process, execution policy bypass, and a Base64-encoded command.

The objective is to verify whether Wazuh can detect this execution pattern using its built-in detection rules and Sysmon process creation telemetry.

## 2. Lab Environment

| Component | Configuration |
|---|---|
| Target Endpoint | Windows 10 |
| Wazuh Agent | Windows-Victim (001) |
| Agent IP (at the time of the event) | 192.168.152.144 |
| Wazuh Manager | wazuh-srv-01 |
| Log Source | Sysmon – Event ID 1 (Process Create) |
| Detection Rule | 92057 |
| MITRE ATT&CK | T1059.001 – PowerShell |

> **NETWORK CONFIGURATION NOTE**
>
> For this scenario, the Windows agent was temporarily switched to **NAT** because a required service had to be downloaded and installed on the endpoint. The Wazuh event generated during the test reported the agent IP address as **192.168.152.144**.
>
> This is a scenario-specific network configuration change. It should not be interpreted as a change to the lab's standard Host-only network topology.

## 3. Attack Simulation

The simulation was performed by launching a PowerShell child process from an existing PowerShell session with the following options:

- `-NoProfile`: Starts PowerShell without loading the user profile.
- `-ExecutionPolicy Bypass`: Bypasses the configured execution policy for this process.
- `-WindowStyle Hidden`: Starts the child process with a hidden window.
- `-EncodedCommand`: Executes a Base64-encoded command.

The child PowerShell process was launched with the following command:

```powershell
$encoded = "dwBoAG8AYQBtAGkA"
Start-Process powershell.exe -ArgumentList "-NoProfile -ExecutionPolicy Bypass -WindowStyle Hidden -EncodedCommand $encoded"
```

The Base64 string decodes to:

```powershell
whoami
```

This command was used as a harmless payload to test the detection mechanism without downloading or executing external files.

## 4. Detection Results

Sysmon successfully recorded the child process creation through Event ID 1.

Wazuh generated a Level 12 alert using built-in rule **92057**.

**Alert Description:**
`Powershell.exe spawned a powershell process which executed a base64 encoded command`

![Wazuh Alert - Suspicious PowerShell Execution](../screenshots/sysysy.png)

### Key Alert Details

| Field | Observed Value |
|---|---|
| Rule ID | 92057 |
| Severity Level | 12 |
| Event ID | 1 |
| Process ID | 6808 |
| Parent Process ID | 4328 |
| User | DESKTOP-I0N5RK3\\Hmedy |
| Integrity Level | High |
| Detection Source | Sysmon |

## 5. Investigation & Analysis

The Sysmon event was examined to identify the process execution context and validate the detection.

The following evidence was confirmed:

- **Process Image:** `powershell.exe`
- **Parent Image:** `powershell.exe`
- **Command Line:** Contains `-ExecutionPolicy Bypass`, `-WindowStyle Hidden`, and `-EncodedCommand`.
- **User Context:** `DESKTOP-I0N5RK3\\Hmedy`
- **Process ID:** `6808`
- **Parent Process ID:** `4328`

![Sysmon Process Creation Event - Investigation Evidence](../screenshots/ssss.png)

### Investigation Findings

The event confirms that PowerShell launched another PowerShell process under the same user context.

The child process used an encoded command and several execution options commonly associated with suspicious PowerShell activity.

The decoded command was `whoami`, which is a legitimate Windows command. Therefore, the command itself was not malicious; the detection was triggered by the suspicious execution pattern.

## 6. MITRE ATT&CK Mapping

| Technique ID | Technique | Tactic |
|---|---|---|
| T1059.001 | PowerShell | Execution |

The observed activity maps to PowerShell execution under the MITRE ATT&CK framework.

## 7. Analyst Verdict

**True Positive — Simulated Suspicious PowerShell Execution**

The detection was successful because the observed process execution matched the conditions of Wazuh rule 92057.

The alert was supported by Sysmon process creation telemetry, including the parent process, command line, and user context.

This verdict confirms successful detection of the simulated behavior. It does not imply that the `whoami` command itself was malicious.

## 8. Response & Recommendations

If this activity were observed on a production endpoint, the analyst should:

1. Investigate the parent process and determine why it launched another PowerShell instance.
2. Decode and inspect the complete command passed through `-EncodedCommand`.
3. Review surrounding process creation events and the user's recent activity.
4. Check for related file creation, persistence mechanisms, and suspicious network connections.
5. Escalate the incident if additional evidence indicates malicious execution.

No containment or remediation actions were performed during this lab simulation.
