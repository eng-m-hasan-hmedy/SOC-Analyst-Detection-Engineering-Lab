# Wazuh Setup

## Overview


## Installation


### Wazuh Agent — Windows Target


Start the agent:
```cmd
NET START WazuhSvc
```

## Verification

Confirmed working:
- Agent status: **Active** — visible in Wazuh dashboard under Agents
- Events flowing into Threat Hunting — Event ID 4625 alerts detected during brute force scenario
