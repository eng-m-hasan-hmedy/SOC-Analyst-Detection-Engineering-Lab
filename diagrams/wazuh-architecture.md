# Wazuh Architecture:

<img width="6334" height="506" alt="mermaid-diagram" src="https://github.com/user-attachments/assets/91539276-a5f7-417f-b99e-de9d01393e8d" />


## Notes

- **Single Windows Endpoint:** This lab currently uses one Windows 10 endpoint monitored by the Wazuh Agent. No additional endpoints are included in the current architecture.

- **Windows Event Collection:** The Wazuh Agent collects events from two Windows Event Channels:
  - `Windows Security`
  - `Microsoft-Windows-Sysmon/Operational`

- **Attack Simulation:** Kali Linux is used to perform controlled attack simulations against the Windows 10 target. These activities generate endpoint events that can be collected and investigated through Wazuh.

- **Wazuh Manager:** The manager receives events from the Windows agent, processes them through its analysis engine, applies detection rules, and generates alerts when matching conditions are met.

- **Wazuh Indexer:** The Indexer stores and indexes security data, making it available for searching and analysis through the Wazuh Dashboard.

- **Wazuh Dashboard:** The Dashboard provides the central interface for monitoring agents, reviewing security alerts, and investigating collected security events.

- **Event Archiving:** The use of `archives.json` and the `logall_json` setting has not yet been verified in this deployment. Therefore, archive-based event storage and searching are not considered part of the confirmed architecture at this stage.

- **Custom Detection Rules:** Custom detection rules may be added to the Wazuh Manager's local ruleset as the lab evolves. Their behavior will be documented and validated through individual detection scenarios.
