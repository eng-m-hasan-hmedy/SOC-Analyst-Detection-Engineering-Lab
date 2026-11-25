# Virtual Machines

## VM Summary

| VM | OS | Role | RAM | Storage | IP |
|---|---|---|---|---|---|
| Kali Linux | Kali Rolling | Attack simulation | 1.5 GB | 80 GB | 192.168.216.133 |
| Windows Target | Windows 10/11 | Target endpoint | 1.5 GB | 60 GB | 192.168.216.131 |
| Wazuh Manager | Ubuntu 22.04 LTS | SIEM / HIDS | 6 GB | 50 GB | 192.168.216.130 |


## Hypervisor

VMWare

## Snapshot Strategy

Snapshots are taken at the following points:
- Clean OS install (before any tools)
- Post-tool installation (before any attack simulation)
- After each scenario (for rollback)
