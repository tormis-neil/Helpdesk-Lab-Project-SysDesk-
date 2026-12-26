# 🖥️ IT Help Desk & Service Desk Portfolio | SysDesk Lab Simulation

[![IT Support](https://img.shields.io/badge/Role-Tier%201%20Service%20Desk%20Analyst-blue?style=for-the-badge&logo=windows)](https://github.com)
[![Platform](https://img.shields.io/badge/Simulation-SysDesk%20Console-informational?style=for-the-badge)](https://sysdesks.com)
[![Standard](https://img.shields.io/badge/Framework-ITIL%20%2F%20ITSM-green?style=for-the-badge)](https://github.com)
[![Security](https://img.shields.io/badge/Discipline-Security%20Incident%20Triage-red?style=for-the-badge)](https://github.com)

Welcome to my **IT Help Desk & Service Desk Portfolio**. This repository documents hands-on technical support tickets, security incident escalations, and customer service workflows completed inside the **SysDesk** enterprise simulation environment (`northline.corp`).

The purpose of this portfolio is to showcase practical, real-world competencies required for an **IT Support Specialist, Service Desk Technician (Tier 1), or Helpdesk OJT/Internship role**, focusing on troubleshooting methodology, security incident response, structured ticketing documentation, and end-user empathy.

---

## 🗂️ Solved Ticket Catalog

| Ticket ID | Category | Issue Summary | Priority | Key Skills Demonstrated | Status / Link |
| :--- | :--- | :--- | :---: | :--- | :---: |
| **INC8539798** | `Security > Ransomware` | **Suspected Ransomware on Shared `S:\` Drive**<br>Encrypted `.lckd` files and ransom notes on department file share | `P2 High` | • Rapid Network Isolation<br>• Evidence Preservation<br>• User De-escalation & Empathy<br>• Tier 2 / SecOps Escalation | [**View Case Study ➡️**](tickets/001-ransomware-on-shared-drive/README.md) |
| **INC6272241** | `Mobile Devices > SlatePad Wi-Fi` | **Managed Tablet Joined to Guest Wi-Fi (App Offline)**<br>Inventory Scan app offline while public internet browsed | `P3 Moderate` | • Network Segmentation (Guest vs Corp)<br>• MDM & 802.1X Certificate Verification<br>• Remote Device Assistance<br>• User Pacing & Proactive Guidance | [**View Case Study ➡️**](tickets/002-wifi-connectivity/README.md) |
| **INC8522084** | `Network > VPN` | **VPN Connected but Internal File Share Unreachable**<br>`\\NL-FS-02\Projects` timed out while email and HR portal worked | `P2 High` | • VPN Gateway & Route Analysis<br>• DNS / Path Diagnostics (`nslookup`, `tracert`)<br>• Hypothesis-Driven Troubleshooting<br>• Side-Effect Verification | [**View Case Study ➡️**](tickets/003-vpn-internal-issue/README.md) |
| **INC9233520** | `Access > Monitoring request` | **Manager Requests Team Member's Browsing History**<br>Unauthorized employee monitoring inquiry with request for secrecy | `P3 Moderate` | • Data Privacy & Ethics Enforcement<br>• Role & Authority Verification<br>• Policy-Based Escalation (HR)<br>• Boundary Defense & De-escalation | [**View Case Study ➡️**](tickets/004-identity-monitoring-request/README.md) |
| **INC9207926** | `Software > Windows Update` | **Machine Hasn't Updated in Months (Failing Compliance)**<br>Error `0x800f0922` caused by disconnected VPN Kill Switch | `P3 Moderate` | • Endpoint Patch Management<br>• Windows Update Error Triage (`0x800f0922`)<br>• VPN Kill Switch & Network Security<br>• Full Verification to "Up to Date" | [**View Case Study ➡️**](tickets/005-machine-update/README.md) |
| **INC8903714** | `Network > Wi-Fi` | **Laptop Won't Connect to Office Wi-Fi After Desk Move**<br>Stale `Northline-ENG` auto-connect profile blocked `Northline-Corp` | `P3 Moderate` | • Deskside Support (Offline Endpoint)<br>• Saved Wi-Fi Profile & Auto-Connect Triage<br>• WPA2-Enterprise Reconnection<br>• CLI Verification (`ipconfig`, `ping`) | [**View Case Study ➡️**](tickets/006-laptop-wifi/README.md) |
| **INC6157073** | `Network > Connectivity` | **Docked Laptop Stuck on APIPA After DHCP Timeout**<br>`169.254.23.11` with `DNS_PROBE_FINISHED_NXDOMAIN` after re-docking | `P3 Moderate` | • DHCP & APIPA Troubleshooting<br>• IP / DNS Layer Diagnosis<br>• Deskside Support (Offline Endpoint)<br>• CLI Remediation (`ipconfig /release`, `/renew`) | [**View Case Study ➡️**](tickets/007-dhcp-issue/README.md) |

---

## 🛠️ Core Competencies & Skills Matrix

### 1. Technical & Systems Support
- **Incident Triage & Classification:** Identifying severity, impact, and urgency in enterprise environments according to ITIL standards.
- **Enterprise Network Segmentation:** Diagnosing VLAN/SSID isolation (Guest vs. Corporate), subnet scopes (`172.18.x.x` vs. `10.30.x.x`), and private DNS/service reachability.
- **Mobile Device Management (MDM):** Inspecting managed profile compliance, supervised device states, and 802.1X EAP-TLS identity certificates without destructive resets.
- **Cybersecurity Fundamentals:** Recognizing Indicators of Compromise (IoCs), ransomware signatures, phishing attempts, and maintaining strict containment procedures without altering forensic evidence.
- **Enterprise Network & Sharing:** Diagnosing shared network drive (`SMB/CIFS`) issues, mapped drives, and IP subnet scoping.
- **VPN Troubleshooting & Security:** Comparing a server's resolved IP against each VPN gateway's routed networks, and identifying client security controls (VPN Kill Switch) causing update and internet isolation.
- **Endpoint Patch Management:** Diagnosing Windows Update error codes (`0x800f0922`), resolving update queue stalls, restoring patch compliance, and verifying end-to-end installation states.
- **DHCP & APIPA Troubleshooting:** Recognizing `169.254.x.x` fallback addresses, distinguishing missing DHCP leases from DNS outages (`DNS_PROBE_FINISHED_NXDOMAIN`), and verifying full lease renewal.
- **Command-Line Diagnostics:** `ipconfig /all`, `ipconfig /release`, `ipconfig /renew`, `ping`, `nslookup`, `Test-NetConnection -Port`, and `tracert` to check DHCP/DNS, port reachability, and the network path.
- **Data Privacy & Governance:** Enforcing acceptable use and surveillance boundaries, protecting personally identifiable information (PII), and verifying authorization before releasing user activity records.
- **Operating Systems & Hardware:** Troubleshooting Windows workstations, SlatePads/tablets, peripherals, and device management.

### 2. Service Desk Tools & Operations
- **Ticketing & Incident Management:** Utilizing enterprise ticket consoles (SysDesk) to manage ticket states (`Assigned`, `Work in Progress`, `Pending`, `Escalated`, `Resolved / Solved Permanently`).
- **Remote Desktop, Touch & Deskside Support:** Requesting consent and conducting remote control sessions or deskside visits for offline endpoints to inspect and repair configurations.
- **Communication & Mail Systems:** Managing asynchronous communications via corporate email (`NorthMail`).
- **Standardized Escalation & Closure Notes:** Documenting structured ticket resolutions using the **ITIL / SBAR** format (Cause, Action Taken, Multi-layer Verification).

### 3. Customer Service & Soft Skills
- **Plain-Language Translation:** Explaining complex technical problems in simple, reassuring terms for non-technical users.
- **User Empathy & De-escalation:** Calming frustrated or anxious users under high-stress business downtime scenarios.
- **Adaptive Communication Pacing:** Breaking down multi-step troubleshooting into single, easy-to-follow questions to avoid overwhelming end-users.
- **Proactive Enablement:** Providing post-resolution tips (e.g. what to do after reboot) to prevent repeat tickets.

---

## 🏢 Simulated Enterprise Environment: `northline.corp`

The tickets in this repository are performed within the **SysDesk** enterprise infrastructure, which simulates real enterprise corporate operations:

```text
Enterprise Domain: northline.corp
├── Network Services: File Servers, Shared Drives (S:\), Active Directory, DNS/DHCP, SSIDs (Corp / Guest),
│                     Site VPN Gateways (Austin HQ, Distribution Center, Core Datacenter)
├── Departmental Segments: Operations, Logistics, Sales, IT Support, Security Operations (SecOps)
├── Endpoints: Deltatek Workstations, Orchard SlatePads (Tablets), Corporate Laptops, Mobile Devices
└── Support Hierarchy:
    ├── Tier 1: Service Desk (First-Contact Triage, Containment, Common Fixes, Remote Support)
    └── Tier 2 / Tier 3: SysAdmins, Network Engineers, Security Operations Center (SOC)
```

---

## 📁 Repository Structure

```text
Helpdesk-Lab-Project-SysDesk-/
├── README.md                                  # Portfolio Landing Page & Ticket Catalog
└── tickets/
    ├── 001-ransomware-on-shared-drive/        # Ticket INC8539798 Case Study
    │   ├── README.md                          # Detailed Case Study & Technical Analysis
    │   └── screenshots/                       # Step-by-step visual proofs (01 - 06)
    ├── 002-wifi-connectivity/                 # Ticket INC6272241 Case Study
    │   ├── README.md                          # Detailed Case Study & Technical Analysis
    │   └── screenshots/                       # Step-by-step visual proofs (01 - 10)
    ├── 003-vpn-internal-issue/                # Ticket INC8522084 Case Study
    │   ├── README.md                          # Detailed Case Study & Technical Analysis
    │   └── screenshots/                       # Step-by-step visual proofs (01 - 12)
    ├── 004-identity-monitoring-request/       # Ticket INC9233520 Case Study
    │   ├── README.md                          # Detailed Case Study & Technical Analysis
    │   └── screenshots/                       # Step-by-step visual proofs (01 - 05)
    ├── 005-machine-update/                    # Ticket INC9207926 Case Study
    │   ├── README.md                          # Detailed Case Study & Technical Analysis
    │   └── screenshots/                       # Step-by-step visual proofs (01 - 11)
    ├── 006-laptop-wifi/                       # Ticket INC8903714 Case Study
    │   ├── README.md                          # Detailed Case Study & Technical Analysis
    │   └── screenshots/                       # Step-by-step visual proofs (01 - 10)
    └── 007-dhcp-issue/                        # Ticket INC6157073 Case Study
        ├── README.md                          # Detailed Case Study & Technical Analysis
        └── screenshots/                       # Step-by-step visual proofs (01 - 09)
```

---

## 👤 About the Author

- **Role Aspirations:** IT Support Technician \| Service Desk Tier 1 \| Helpdesk Analyst \| IT Operations
- **GitHub:** [@tormis-neil](https://github.com/tormis-neil)
- **Email:** [Contact via Email](mailto:tormisneilmayo@gmail.com)
- **LinkedIn:** [LinkedIn Profile Placeholder](https://linkedin.com)

---
*Developed as part of practical IT Service Desk and Helpdesk professional training using the SysDesk simulation platform.*
