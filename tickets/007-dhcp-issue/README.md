# Ticket 007: Docked Laptop Stuck on APIPA After DHCP Timeout (No Internet / DNS Failure)

![Ticket Status](https://img.shields.io/badge/Status-Solved%20(Permanently)-2ea44f?style=for-the-badge)
![Priority](https://img.shields.io/badge/Priority-P3%20Moderate-yellow?style=for-the-badge)
![Category](https://img.shields.io/badge/Category-Network%20%3E%20Connectivity-blue?style=for-the-badge)
![Discipline](https://img.shields.io/badge/Discipline-DHCP%20%26%20IP%20Addressing-purple?style=for-the-badge)
![Tier](https://img.shields.io/badge/Tier-Service%20Desk%20Tier%201-blue?style=for-the-badge)

---

## 📌 Executive Summary

This case study documents the diagnosis and resolution of a wired Ethernet connectivity issue in the **SysDesk** simulation environment. A Sales Account Executive returned from a meeting, re-docked his laptop (`NL-LPT-0447`), and lost all internet and email access. Every website failed with `DNS_PROBE_FINISHED_NXDOMAIN`, and the Windows network icon reported **`Unidentified network — No internet access`** despite the Ethernet cable being plugged in.

Because the device was stuck on an **APIPA** (Automatic Private IP Addressing) address (`169.254.23.11`) with **`no_connectivity`**, it could not be reached remotely and required a **deskside visit**. Checking Ethernet settings and `ipconfig /all` confirmed there was no default gateway and no DNS servers—classic symptoms of a **DHCP timeout**. Running `ipconfig /release` followed by `ipconfig /renew` forced a fresh DHCP lease (`10.20.14.88`) with gateway `10.20.14.1` and DNS servers `10.20.14.10` / `10.20.14.11`, immediately restoring full corporate network and internet access.

---

## 📋 Ticket Metadata

| Field | Value |
| :--- | :--- |
| **Ticket ID** | `INC6157073` |
| **Category** | `Network > Connectivity` |
| **Service Affected** | `Corporate Network` |
| **Priority** | `P3 Moderate` |
| **SLA Response** | Dec 7, 2026, 7:22 PM \| **SLA Resolve:** Dec 8, 2026, 7:22 PM |
| **Tier** | Service Desk Tier 1 |
| **Date Worked** | Dec 26, 2026 |
| **Requester** | **Jordan Reyes**, Account Executive (Sales) · `jordan.reyes@northline.corp` · Office: Not set |
| **Device** | Hostname: `NL-LPT-0447` · Asset: `NL-L0447` · Model: Lenova ThinkPro T14 Gen 4 |
| **Adapter / MAC** | `Intel(R) Ethernet Connection (13) I219-LM` · `A4:83:E7:2C:91:44` |
| **Initial Network State** | IP: `169.254.23.11/16` (APIPA) · Gateway: `None` · DNS: `None` · Connectivity: `no_connectivity` |
| **Resolved Network State** | IP: `10.20.14.88/24` · Gateway: `10.20.14.1` · DNS: `10.20.14.10`, `10.20.14.11` · Connectivity: `connected` |
| **Tools Used** | SysDesk Incident Console, Deskside Support Session (`Go to the desk`), Windows Settings (`Network & internet > Ethernet`), Command Prompt (`ipconfig /all`, `ipconfig /release`, `ipconfig /renew`), NorthMail |
| **Resolution Code** | **Solved (Permanently)** *(resolution notes saved; pending final button click at screenshot time)* |

---

## 🚨 Problem Reported & Initial Clues

### User Description
> *"Hi, this is Jordan Reyes from Sales. I came back from a meeting, put my laptop back on the dock, and now nothing online will load — every website fails with DNS_PROBE_FINISHED_NXDOMAIN and email won't connect either. The network icon says I'm connected on the cable, but when I hover over it, it says "Unidentified network — No internet access". I've unplugged the cable and plugged it back in and it's exactly the same. I have a client call coming up. Could you help me get NL-LPT-0447 back online?"*

![Step 1 - Ticket Intake](screenshots/01-ticket-intake.png)

### Key Clues from Initial Triage
1. **APIPA Address (`169.254.23.11`) in Console:** Any IP in `169.254.0.0/16` immediately indicates that Windows failed to obtain a lease from the DHCP server and fell back to a self-assigned link-local address.
2. **Offline Endpoint (`no_connectivity`):** Because an APIPA address is non-routable, remote support tools cannot reach the machine—the console correctly offered **`Go to the desk`**.
3. **Misleading Browser Error (`DNS_PROBE_FINISHED_NXDOMAIN`):** Websites failed with a DNS error not because the DNS server was down, but because the adapter had **no DNS servers** (and no default gateway) assigned due to the missing DHCP lease.
4. **Triggered by Re-docking:** Unplugging and re-plugging the Ethernet cable didn't resolve it, pointing to a DHCP discovery timeout when the dock's network interface woke up.
5. **Time Pressure:** Requester had an upcoming client call, making fast, direct troubleshooting important.

---

## 🧪 Differential Diagnosis (Hypotheses Evaluated)

| Hypothesis | Likelihood | Investigation / Test | Result |
| :--- | :---: | :--- | :---: |
| **1. DHCP timeout / APIPA fallback on Ethernet** | **High** | Settings & `ipconfig /all` showed `DHCP Enabled: Yes`, `Autoconfiguration IPv4: 169.254.23.11`, blank gateway and DNS. | **CONFIRMED** |
| **2. Physical cable disconnected / dead dock port** | Low | Ethernet status showed `Connected` with active MAC `A4:83:E7:2C:91:44`. | **RULED OUT** |
| **3. Widespread DHCP or DNS server outage** | Medium | Requester confirmed nobody else nearby reported issues; `ipconfig /renew` received a valid lease immediately. | **RULED OUT** |
| **4. Multi-user office outage** | Low | Isolated to Jordan's laptop (`NL-LPT-0447`). | **RULED OUT** |

```mermaid
flowchart TD
    A["Ticket INC6157073: Re-docked Laptop Offline"] --> B["Console Clue: IP 169.254.23.11 (APIPA) / no_connectivity"]
    B --> C["Deskside Visit ('Go to the desk')"]
    C --> D["Settings & ipconfig /all: DHCP Enabled, No Gateway, No DNS"]
    D --> E["Run: ipconfig /release"]
    E --> F["Run: ipconfig /renew"]
    F --> G["Fresh Lease: IP 10.20.14.88/24, GW 10.20.14.1, DNS 10.20.14.10 / .11"]
    G --> H["Verified: northline.corp · Internet access"]
```

---

## 🛠️ Step-by-Step Incident Lifecycle

### Phase 1: Initial Triage & Scoping Email
Before visiting the desk, I sent Jordan a brief NorthMail message to confirm whether the issue was isolated to his laptop, whether it had happened before, if he could test corporate Wi-Fi, and to request permission to connect.

![Step 2 - Initial Triage Email](screenshots/02-initial-triage-email.png)

#### Communication Sent:
> **Subject:** Website Issue - IT Department  
> *"Hi, Jordan! Thank you for reaching out. I have a few questions that needs your response.*  
> *1. Is it only you or your laptop experience this kind of issue?*  
> *2. Has this issue occurred already from the same scenario?*  
> *3. Would you try connecting your laptop to the corporate WiFi?"*

---

### Phase 2: User Reply & Consent
Jordan replied within a minute, confirming the issue was isolated to his laptop, hadn't happened before, and giving permission to connect.

![Step 3 - User Reply and Consent](screenshots/03-user-reply-and-consent.png)

#### User Reply (`Dec 26, 2026, 8:01 PM`):
> *"It's just my laptop — nobody else around me has said anything, and I haven't had this happen before, so no, not from the same scenario. I can try the WiFi if you want, but go ahead and connect remotely whenever you're ready — I'm at my desk."*

---

### Phase 3: Deskside Ethernet Settings Check
Using **`Go to the desk`** on `NL-LPT-0447`, I checked **Settings > Network & internet > Ethernet**:
- **Status:** `Connected` (physical link was fine)
- **IPv4 address:** `169.254.23.11` (APIPA fallback)
- **IPv4 assignment:** `Automatic (DHCP)`
- **Subnet mask:** `255.255.0.0`
- **Default gateway:** `None`
- **DNS servers:** `None`
- **Physical address (MAC):** `A4:83:E7:2C:91:44`
- **Connectivity:** `Unidentified network · No internet`

![Step 4 - Ethernet Settings Showing APIPA](screenshots/04-ethernet-settings-apipa.png)

---

### Phase 4: Command-Line Baseline (`ipconfig /all`)
Opened Command Prompt and ran `ipconfig /all` to confirm the adapter configuration:
- **Adapter:** `Intel(R) Ethernet Connection (13) I219-LM`
- **DHCP Enabled:** `Yes` · **Autoconfiguration Enabled:** `Yes`
- **Autoconfiguration IPv4 Address:** `169.254.23.11(Preferred)`
- **Subnet Mask:** `255.255.0.0`
- **Default Gateway:** *(blank)*

![Step 5 - ipconfig /all Before Fix](screenshots/05-ipconfig-all-before-apipa.png)

---

### Phase 5: Releasing & Renewing the DHCP Lease
To clear the stale APIPA state and force a new DHCP discovery/offer exchange, I ran:
1. **`ipconfig /release`** — cleared the laptop's existing IP configuration.
2. **`ipconfig /renew`** — requested and received a fresh corporate DHCP lease:
   - **Connection-specific DNS Suffix:** `northline.corp`
   - **IPv4 Address:** `10.20.14.88`
   - **Subnet Mask:** `255.255.255.0`
   - **Default Gateway:** `10.20.14.1`

![Step 6 - ipconfig /release and /renew](screenshots/06-ipconfig-release-renew.png)

---

### Phase 6: Verifying Full Network Configuration & Internet Access
Re-ran `ipconfig /all` and checked the Windows taskbar network flyout:
- **IPv4 Address:** `10.20.14.88(Preferred)`
- **Subnet Mask:** `255.255.255.0`
- **Lease Obtained:** `Saturday, December 26, 2026 at 8:10:02 PM`
- **Lease Expires:** `Sunday, December 27, 2026 at 8:10:02 PM`
- **Default Gateway:** `10.20.14.1`
- **DNS Servers:** `10.20.14.10`, `10.20.14.11`
- **Taskbar Network Flyout:** **`northline.corp · Internet access`**

![Step 7 - ipconfig /all Verified Online](screenshots/07-ipconfig-all-verified-online.png)

---

### Phase 7: Follow-Up & Plain-Language Resolution Email
Jordan sent a quick check-in at `8:14 PM` asking for an update on `INC6157073`. I replied at `8:15 PM` explaining the fix in plain language so he could get back to work for his client call.

![Step 8 - User Follow-Up and Resolution Email](screenshots/08-user-followup-and-resolution-email.png)

#### Plain-Language Explanation Sent (`8:15 PM`):
> *"Hi! I just solved the issue. Your laptop was connected physically but it didn't have any valid address to reach the internet. So I just ran two commands on that and it worked. You can now go back to your work normally. Thank you for trusting!"*

---

### Phase 8: Ticket Documentation & Resolution Notes
In the SysDesk console, the Device card updated to **`IP: 10.20.14.88`** and **`Connectivity: connected`**. I set the resolution code to **`Solved (Permanently)`** and saved the structured resolution notes *(note: the screenshot shows the saved notes and `Resolve ticket` button prior to final closure click)*.

![Step 9 - Ticket Closure Notes](screenshots/09-ticket-closure-notes.png)

#### Exact Notes Saved in Console:
```text
Issue: The laptop was physically plugged but it didn't have a valid IP address to reach the internet. Technically, the Ethernet was stuck on APIPA with no default gateway and no DNS servers.

Root Cause: Re-docking triggered a DHCP timeout. When the network adapter woke up and sent a DHCP discovery broadcast through the dock, it didn't receive an offer back in time. So the Windows fell back to APIPA.

Solution: Ran two commands; 1. ipconfig /release - clears out the laptop's current IP configuration. 2. ipconfig /renew - forces the laptop to immediately reach back out to the office DCHP server and ask for fresh, valid network issue.
```

---

## 🎯 Key Competencies Demonstrated

### 1. Network Addressing & DHCP Troubleshooting
- **Instant APIPA Recognition:** Identified `169.254.23.11` as an Automatic Private IP Addressing fallback before even touching the laptop.
- **Root-Cause Over Symptom Reading:** Understood that `DNS_PROBE_FINISHED_NXDOMAIN` was a downstream symptom of missing DHCP configuration (no DNS servers, no gateway), not a DNS server outage.
- **Command-Line Remediation:** Used `ipconfig /all`, `ipconfig /release`, and `ipconfig /renew` to diagnose and resolve the lease failure cleanly without rebooting or disrupting the user.

### 2. Tier 1 Service Desk Discipline
- **Offline Endpoint Handling:** Recognized `no_connectivity` required a deskside visit rather than repeated remote attempts.
- **Scoped Triage:** Confirmed the incident was isolated to one machine before diving into local remediation.
- **Clear Verification:** Checked the full 24-hour DHCP lease, gateway, both DNS servers, Windows network status (`northline.corp · Internet access`), and the console device state (`10.20.14.88` / `connected`).

---

## 💡 Lessons Learned & Technician Reflections

1. **`169.254.x.x` Immediately Tells the Story:** A link-local APIPA address means the physical cable is plugged in, but the DHCP handshake never completed.
2. **Don't Chase DNS Errors Blindly:** Browser errors like `DNS_PROBE_FINISHED_NXDOMAIN` often happen when the machine simply has no IP/DNS lease at all. Always check the IP layer first.
3. **Re-docking Can Cause Transient DHCP Timeouts:** Waking a docked adapter can miss the initial DHCP offer window; `ipconfig /release` and `/renew` is a fast, non-destructive first fix before rebooting or swapping hardware.
4. **Keep Updates Short Under Time Pressure:** When a user has a client call coming up, give them a quick, plain-language confirmation as soon as connectivity is back.
