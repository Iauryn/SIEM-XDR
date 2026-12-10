Lauryn's SIEM & XDR | Project status: **BETA** 

# Wazuh SIEM & XDR: Centralized Threat Detection & Endpoint Monitoring


![Test](https://github.com/Iauryn/SIEM-XDR/blob/main/Wazuh-Dashboard.png)

## Project Overview
This project documents the deployment, configuration, and operational tuning of a centralized **Security Information and Event Management (SIEM)** and **Extended Detection and Response (XDR)** platform using **Wazuh**. Hosted within an isolated security management VLAN on a bare-metal Proxmox VE hypervisor, the platform ingests, correlates, and analyzes security telemetry across hypervisor nodes, Linux containers, and web application sandboxes.

---

## Architecture & Data Flow
The Wazuh deployment follows a central manager-agent architecture segmented away from general user traffic:

* **Wazuh Central Components (Manager, Indexer, Dashboard):** Deployed on a dedicated Linux virtual machine inside an isolated management network segment to protect log integrity from tampering.
* **Endpoint Telemetry Agents:** Lightweight Wazuh agents deployed across critical infrastructure hosts—including the bare-metal Proxmox VE hypervisor and containerized application hosts—streaming real-time logs over encrypted, authenticated channels.
* **Network Isolation:** Inter-VLAN firewall rules enforce a strict least-privilege policy, allowing agents to initiate outbound telemetry connections to the SIEM manager while blocking unauthorized lateral traffic.

```mermaid
flowchart LR
    subgraph ENDPOINTS ["Monitored Infrastructure"]
        PVE[Proxmox VE Hypervisor<br/>Wazuh Agent]
        LXC[Docker Container Host<br/>Wazuh Agent]
        WEB[OWASP Juice Shop Sandbox<br/>App & Access Logs]
        TPOT[T-Pot Honeypot<br/>Deception & Attack Logs]
    end

    subgraph SIEM ["Isolated Security Plane"]
        MGR[Wazuh Manager<br/>Log Analysis & Rule Engine]
        IDX[Wazuh Indexer<br/>Search & Storage Engine]
        DASH[Wazuh Dashboard<br/>Threat Hunting & Visualization]
    end

    PVE -->|Encrypted Telemetry| MGR
    LXC -->|Encrypted Telemetry| MGR
    WEB -->|Container & HTTP Logs| LXC
    TPOT -->|Unidirectional Log Forwarding| MGR
    MGR --> IDX
    IDX --> DASH

```

---

## Core Security Capabilities Implemented

### 1. File Integrity Monitoring (FIM)
Configured real-time `syscheck` policies on critical system directories (`/etc`, `/usr/bin`, `/boot`, and container configuration paths) to detect unauthorized file modifications, permission changes, or binary replacements. Alerts trigger immediately upon checksum (`SHA-256`) deviations.

### 2. Log Collection & Threat Correlation
* **Authentication & Privilege Escalation:** Ingested `auth.log` and `syslog` streams to monitor SSH logins, `sudo` command execution, and failed authentication bursts across Linux hosts.
* **Web Application Attack Detection:** Configured log forwarding from the isolated **OWASP Juice Shop** sandbox to capture SQL injection (SQLi), Cross-Site Scripting (XSS), and directory traversal payloads, mapping attack patterns directly to **MITRE ATT&CK** tactics and techniques.

### 3. Vulnerability Detection & Configuration Assessment
* **Automated CVE Scanning:** Enabled the Wazuh Vulnerability Detector module to continuously cross-reference installed OS packages against updated NVD and vendor vulnerability feeds.
* **Security Configuration Assessment (SCA):** Audited Linux hosts against **CIS Benchmarks** to identify misconfigurations, weak SSH parameters, and unnecessary system services, systematically remediating findings to harden host baselines.

### 4. Active Response & Automated Containment
Tested and validated automated Active Response workflows to mitigate brute-force attacks by dynamically blocking offending source IPs at the host firewall level (`firewall-drop`) when high-severity authentication failure thresholds are breached.

---

## Key Challenges & Engineering Solutions
* **Dependency & Repository Hardening on Hypervisor Nodes:** Resolved minimal OS package constraints (`lsb-release`) and sanitized third-party APT repository sources on Debian-based hypervisor hosts to ensure clean, reproducible agent deployments without compromising host stability.
* **Cross-Subnet Telemetry Routing:** Engineered unidirectional firewall forward rules across segmented VLANs to enable secure agent registration and heartbeat checks without exposing the SIEM management interface to untrusted network zones.
* **Alert Noise Reduction:** Tuned custom decoder and rule thresholds to filter benign administrative tasks from true anomalies, reducing false positives in the security dashboard.

---

## Future Roadmap
* **Threat Intelligence Enrichment:** Integrate external Indicators of Compromise (IoC) feeds and VirusTotal API lookups for automated hash reputation checks on newly created files.
* ~~**Honeypot Log Correlation:** Ingest attack telemetry from the isolated **T-Pot Honeypot** into Wazuh to correlate external reconnaissance trends with internal detection rules.~~
* **SOAR Integration:** Configure webhook alerts to forward critical severity events (Level 12+) to an automated incident notification channel.

