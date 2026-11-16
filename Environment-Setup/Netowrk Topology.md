## 1. Documentation Overview
This documentation details the network topology and architecture of a customized, isolated **Security Operations Center (SOC) Detection Lab**. The primary objective of this project is to simulate adversarial attack scenarios, capture granular system telemetry, and validate centralized detection engineering rules.

> [!CAUTION]
> ### ⚠️ Important Security Note
> All network components and IP addresses detailed below operate within a **strictly isolated virtual environment**. This architecture is designed purely for educational purposes and proof-of-concept (PoC) validation. It is **entirely disconnected** from production infrastructure and external networks.

---

## 2. Core Architectural Components
The lab utilizes a hybrid setup combining a bare-metal physical host with localized hypervisor isolation:

*   **💻 Hypervisor Host / Central Endpoint (Windows 11, 64-bit)**
    *   **Role:** Acts as the primary physical host running the virtualization layer while simultaneously serving as the main target endpoint for standard monitoring.
    *   **Telemetry Agents:** Equipped with **Sysmon** and **Wazuh Agent** to log local behaviors and forward telemetry directly into the SIEM manager.
    *   **LAN Physical IP:** `192.168.50.246`
*   **🐧 Central Management Node (Ubuntu Server 22.04 LTS)**
    *   **Role:** Dedicated SIEM and orchestration server.
    *   **Applications:** Hosts the complete **Wazuh Stack** (*Wazuh Manager, Indexer, and Dashboard*) to collect, parse, and alert on incoming security events.
    *   **IP Address:** `192.168.152.140`
*   **🐉 Adversary Emulation Platform (Kali Linux)**
    *   **Role:** Dedicated offensive security instance simulating multi-stage attacks and exploit delivery.
    *   **Resource Allocation:** 4 GB RAM
    *   **IP Address:** `192.168.152.142`

---

## 3. Windows 10 Decommissioning & Optimization Note

As highlighted in the network diagram, the dedicated **Windows 10 Virtual Machine** (`192.168.152.137`), originally designated as the sole malware execution environment, has been **permanently decommissioned and phased out**.

### Decommissioning Rationale:

1.  **Hardware Resource Constraints:** Standard virtualization of multiple heavy OS instances introduced severe storage and memory bottlenecks, degrading the performance of the SIEM parsing engine.
2.  **Architectural Optimization:** To maximize physical hardware capability without overloading the environment, the **Physical Host (Windows 11)** was strategically repositioned to ingest both everyday activity logs and fast-test attack simulations. This consolidated telemetry pipelines while preserving a light footprint. Advanced malicious binaries are handled selectively to ensure safe, localized containment.

---

## 4. Component Interaction & Telemetry Flow

The ecosystem relies on structured network routing and specific cryptographic ports to ensure continuous monitoring and adversary simulation:

*   **⚔️ Phase 1.1 / 2.1: Adversary Simulation & Exploitation**
    The Kali Linux platform targets the Windows host endpoint through localized attack vectors. This includes crossing the default virtual network interface gateway (`192.168.152.1`) via NAT configuration to test detection rules against real-world techniques.
*   **📦 Phase 1.2 / 2.2: Encrypted Event Forwarding**
    As the attack executes, localized **Sysmon** configurations intercept process creations, network connections, and memory updates. The **Wazuh Agent** immediately packs these Windows Event Logs and securely streams them to the Central Ubuntu Management Server via **Port 1514 (Encrypted Transport)**.
*   **📊 Alert Ingestion**
    The Wazuh Manager parses incoming payloads against active threat intelligence baselines, immediately indexing alerts for real-time visualization on the centralized dashboard.

### 🗺️ System Topology Diagram
<p align="center">
<img width="1199" height="881" alt="Network Topology" src="https://github.com/user-attachments/assets/262dc2f5-fc02-42f4-a1c5-545090dc981d" /></p>

---

## 5. Network Connectivity & Validation Tests (Ping Verification)

To guarantee reliable log pipeline delivery, end-to-end network reachability must be explicitly verified. Below are the structural connectivity tests.

### 🧪 Test 1: Verification from Ubuntu Server (Wazuh Manager) to Windows 11 Target
*   **Command:** `ping -c 4 192.168.152.1` *(or appropriate Host Gateway/Interface IP)*
*   **Purpose:** Confirms that the SIEM management network can communicate directly with its target endpoints for orchestration and connection heartbeats.

<p align="center">
  <img width="813" height="338" alt="Ubuntu to Windows 11 Ping" src="https://github.com/user-attachments/assets/6a2e1b0f-47ae-48d0-b484-9b4875f182cb" />
</p>

---

### 🧪 Test 2: Verification from Windows 11 Host to Ubuntu Server (Wazuh Manager)
*   **Command:** `ping 192.168.152.140`
*   **Purpose:** Ensures the local telemetry agent has an open path to forward Sysmon and application events over port 1514 without dropping packets.

<p align="center">
  <img width="725" height="323" alt="Windows 11 to Ubuntu Ping" src="https://github.com/user-attachments/assets/35d5bedc-960e-467b-8643-70b4d8c5ff1a" />
</p>

---

### 🧪 Test 3: Verification from Kali Linux (Attacker) to Windows 11 Target
*   **Command:** `ping -c 4 192.168.152.1`
*   **Purpose:** Validates that the offensive emulation platform can successfully route malicious traffic to the target environment to generate high-fidelity alerts.

<p align="center">
  <img width="1245" height="759" alt="Kali to Windows 11 Ping" src="https://github.com/user-attachments/assets/cf86ae1b-9db2-42e6-994a-b336c65f7adc" />
</p>

---

### 🧪 Test 4: Verification from Windows 11 to Kali Linux (Attacker)
*   **Command:** `ping -c 4 192.168.152.142`
*   **Purpose:** Validates that the target system maintains responsive bi-directional routing with the emulation host for comprehensive interaction testing.

<p align="center">
  <img width="687" height="281" alt="Windows 11 to Kali Ping" src="https://github.com/user-attachments/assets/837eab07-a9b4-4101-af0c-d06033e36aeb" />
</p>
