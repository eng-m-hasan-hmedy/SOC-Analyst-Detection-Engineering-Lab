# SOC Detection Workflow (Light Version)

## Overview

This document illustrates the general workflow of security event detection and investigation within the SOC lab.
It describes how security events generated on the monitored Windows endpoint are collected, processed, and evaluated by Wazuh before reaching the analyst for further investigation.

The workflow provides a high-level overview of the alert lifecycle, from initial event generation to security alert analysis and incident reporting.

<img width="898" height="2310" alt="mermaid-diagram(1)" src="https://github.com/user-attachments/assets/d678b906-44e6-4a8e-b3c2-18b575d9bb70" />

## Workflow Stages 

1. **Event Generation:** Security-related activities on the Windows endpoint generate events recorded in Windows Security Event Logs and Sysmon.

2. **Event Collection:** The Wazuh Agent collects events from the configured Windows Event Channels and forwards them to the Wazuh Manager.

3. **Event Analysis:** The Wazuh Manager processes incoming events using decoders and detection rules to identify potentially suspicious activities.

4. **Alert Generation:** When an event matches a detection rule that generates an alert, Wazuh creates a security alert that becomes available for monitoring and investigation.

5. **Alert Triage:** The analyst reviews the generated alert, examines its details, and determines whether further investigation is required.

6. **Investigation and Assessment:** Relevant evidence, event details, and related activities are analyzed to assess the nature and potential impact of the detected activity.

7. **Incident Reporting:** Investigation findings, assessment decisions, and remediation recommendations are documented in structured incident reports.

## Scope

This workflow represents the general detection and investigation process implemented in the lab. Detailed detection scenarios, investigation procedures, and incident-specific findings will be documented separately as the lab develops.
