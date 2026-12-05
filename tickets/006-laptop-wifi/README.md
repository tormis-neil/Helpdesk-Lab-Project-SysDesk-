# Ticket 006: Laptop Won't Connect to Office Wi-Fi After Desk Move (Stale Auto-Connect Profile)

![Ticket Status](https://img.shields.io/badge/Status-Solved%20(Permanently)-2ea44f?style=for-the-badge)
![Priority](https://img.shields.io/badge/Priority-P3%20Moderate-yellow?style=for-the-badge)
![Category](https://img.shields.io/badge/Category-Network%20%3E%20Wi--Fi-blue?style=for-the-badge)
![Discipline](https://img.shields.io/badge/Discipline-Deskside%20Wireless%20Support-purple?style=for-the-badge)
![Tier](https://img.shields.io/badge/Tier-Service%20Desk%20Tier%201-blue?style=for-the-badge)

---

## 📌 Executive Summary

This case study documents the troubleshooting and resolution of a workstation wireless connectivity issue in the **SysDesk** simulation environment. A Facilities Coordinator reported that his corporate laptop (`NL-LPT-0410`) had lost network access for a week after moving to a desk on the third floor, repeatedly failing to connect in an endless retry loop. Because the machine showed **`0.0.0.0`** and **`no_connectivity`** in the console, remote access was impossible—requiring a direct **deskside visit**.

Upon inspecting the device on-site, I verified via `ipconfig` and `ping` that the wireless adapter was in a `Media disconnected` state and that no Ethernet dock was attached. Checking **Settings > Network & internet > Wi-Fi** revealed the root cause: a legacy Wi-Fi profile (**`Northline-ENG`**) remained configured as **`Saved · Connect automatically`**, locking the laptop in a failed connection loop instead of joining **`Northline-Corp`** (`WPA2-Enterprise`). Removing the stale profile, connecting to `Northline-Corp` with auto-connect enabled, and verifying connectivity via CLI and end-user testing permanently resolved the issue.

---

## 📋 Ticket Metadata

| Field | Value |
| :--- | :--- |
| **Ticket ID** | `INC8903714` |
| **Category** | `Network > Wi-Fi` |
| **Service Affected** | `Windows Workstation` |
| **Priority** | `P3 Moderate` |
| **SLA Response** | Dec 10, 2026, 7:22 PM \| **SLA Resolve:** Dec 11, 2026, 7:22 PM |
| **Tier** | Service Desk Tier 1 |
| **Date Worked** | Dec 5, 2026 |
| **Requester** | **Tyler Brooks**, Facilities Coordinator (Facilities, Austin HQ) · `tyler.brooks@northline.corp` |
| **Device** | Hostname: `NL-LPT-0410` · Asset: `NL-L0410` · Model: HelixPrint ProNote 450 |
| **Initial Network State** | IP: `0.0.0.0` · Connectivity: `no_connectivity` (`Media disconnected`) |
| **Resolved Network State** | IP: `10.20.32.87` · Subnet: `255.255.252.0` · Gateway: `10.20.32.1` · DNS Suffix: `northline.corp` · Connectivity: `connected` |
| **Tools Used** | SysDesk Incident Console, Deskside Support Session (`Go to the desk`), Windows Settings (`Network & internet`), Command Prompt (`ipconfig`, `ping`), NorthMail |
| **Final Status** | **Solved (Permanently)** |

---

## 🚨 Problem Reported & Initial Clues

### User Description
> *"Hi, this is Tyler. I moved to a desk on the third floor last week and since then my laptop won't get on the network. It keeps saying it can't connect and then tries again, over and over. I think it's still going for my old team's network — I never had to pick one before, it just connected. I'm not plugged into a dock, it's just the laptop on the desk."*

![Step 1 - Ticket Intake](screenshots/01-ticket-intake.png)

### Key Clues from Initial Triage
1. **Device Completely Offline (`0.0.0.0` / `no_connectivity`):** Because the laptop had no IP address and no active network path, the SysDesk console offered **`Go to the desk`** rather than a remote session.
2. **Repeated Retry Loop After Moving Floors:** Constantly attempting to connect and failing points to a saved Wi-Fi profile with **Connect automatically** enabled that is no longer valid or reachable on the third floor.
3. **No Ethernet Dock Attached:** The laptop was operating strictly on Wi-Fi without a wired fallback.
4. **User Hint Regarding Old Network:** Tyler suspected it was still attempting to reach his previous team's SSID—a strong lead to verify directly in Windows Wi-Fi settings.

---

## 🧪 Differential Diagnosis (Hypotheses Evaluated)

| Hypothesis | Likelihood | Investigation / Test | Result |
| :--- | :---: | :--- | :---: |
| **1. Saved legacy Wi-Fi profile (`Northline-ENG`) stuck in auto-connect loop** | **High** | Checked `Settings > Network & internet > Wi-Fi`. `Northline-ENG` was marked `Saved · Connect automatically` while `Northline-Corp` was unjoined. | **CONFIRMED** |
| **2. Wi-Fi adapter disabled or Airplane mode enabled** | Medium | Inspected Wi-Fi settings; toggle was **On** and 5 nearby SSIDs appeared with strong signal. | **RULED OUT** |
| **3. Third-floor Access Point outage / weak signal** | Medium | `Northline-Corp` (`WPA2-Enterprise`) displayed full 4-bar signal strength. | **RULED OUT** |
| **4. Ethernet / dock cable issue** | Low | Requester stated he had no dock; `Settings > Ethernet` confirmed no Ethernet adapter attached. | **RULED OUT** |

```mermaid
flowchart TD
    A["Ticket INC8903714: IP 0.0.0.0 / no_connectivity"] --> B["Deskside Visit ('Go to the desk')"]
    B --> C["CLI Baseline: ipconfig ('Media disconnected') & ping 8.8.8.8 (100% loss)"]
    C --> D["Inspect Wi-Fi Settings"]
    D --> E["Found: 'Northline-ENG' set to 'Saved · Connect automatically'"]
    D --> F["Found: 'Northline-Corp' (WPA2-Enterprise, full signal) not joined"]
    E & F --> G["Action: Forget 'Northline-ENG' & Connect to 'Northline-Corp'"]
    G --> H["Verified: IP 10.20.32.87, ping 0% loss, user confirmed sites load"]
```

---

## 🛠️ Step-by-Step Incident Lifecycle

### Phase 1: Initial Triage & Direct Scoping Email
Rather than asking the user to read off settings from an offline machine, I kept questions focused on facts only the user could confirm—whether neighbors on the third floor were also affected, when the issue started, and permission to access the device.

![Step 2 - Initial Triage Email](screenshots/02-initial-triage-email.png)

#### Communication Sent:
> **Subject:** INC8903714 - Laptop Won't Connect to the Office WiFi  
> *"Hi, Tyler. Thank you for reporting the issue. Can you answer the following?*  
> *1. Is anyone else nearby affected?*  
> *2. When did it start and if this issue persists more than one time?*  
>  
> *It would be a great help if you respond to my questions or provide additional details. At the same time, I would like to ask for your permission to connect to your device remotely. That way, I can diagnose and solve the issue much better. Thank you!"*

---

### Phase 2: User Reply & Permission Granted
Tyler confirmed he was at his desk, that the issue had happened every day since moving to the third floor the previous week, and that he hadn't asked nearby coworkers yet.

![Step 3 - User Reply and Consent](screenshots/03-user-reply-and-consent.png)

#### User Reply:
> *"Yes, you can go ahead and connect — I'm at my desk. It started last week when I moved to the third floor, and it's been happening every day since, not just once. I haven't asked anyone nearby, sorry — I've been keeping to myself, so I don't know if they're affected too."*

---

### Phase 3: Deskside Baseline Check (`ipconfig` & `ping`)
Using **`Go to the desk`** on `NL-LPT-0410`, I established a technical baseline before making changes:
- **Ethernet Settings:** Confirmed `No Ethernet adapter is connected on this device`.
- **`ipconfig`:** `Wireless LAN adapter Wi-Fi` showed **`Media State . . . : Media disconnected`** with no DNS suffix or IP.
- **`ping 8.8.8.8`:** All 4 packets timed out (`100% loss`).

![Step 4 - Deskside Baseline Offline](screenshots/04-deskside-ipconfig-ping-offline.png)

---

### Phase 4: Root Cause Discovery in Wi-Fi Settings
Navigating to **Settings > Network & internet > Wi-Fi** confirmed the Wi-Fi radio was turned **On** (`Not connected`) with strong wireless coverage available:
- **`Northline-ENG`:** Listed as **`Saved · Connect automatically`** (3 bars) — the legacy profile causing the reconnect loop.
- **`Northline-Corp`:** Listed as **`Secured · WPA2-Enterprise`** (full 4 bars), but not joined.

![Step 5 - Stale Wi-Fi Profile Found](screenshots/05-wifi-settings-stale-profile-found.png)

---

### Phase 5: Forgetting Stale Profile & Joining `Northline-Corp`
To prevent the laptop from falling back into the reconnect loop on future restarts:
1. Removed/forgot **`Northline-ENG`** from saved networks (confirmed it reverted to showing `Secured · WPA2-Enterprise` without `Saved · Connect automatically`).
2. Connected to **`Northline-Corp`** with **Connect automatically** enabled.
3. Confirmed the Wi-Fi status updated to **`Connected to Northline-Corp`** (`Connected, secured`).

![Step 6 - Forgot Old Profile & Connected to Northline-Corp](screenshots/06-forgot-old-profile-connected-corp.png)

---

### Phase 6: Command-Line Connectivity Verification
Returning to Command Prompt, I verified full network and internet reachability beyond the UI icon:
- **`ping 8.8.8.8`:** 4 packets sent, 4 received, **0% loss** (`3ms–4ms` RTT).
- **`ipconfig`:** `Wireless LAN adapter Wi-Fi (Northline-Corp)`:
  - **Connection-specific DNS Suffix:** `northline.corp`
  - **IPv4 Address:** `10.20.32.87`
  - **Subnet Mask:** `255.255.252.0`
  - **Default Gateway:** `10.20.32.1`

![Step 7 - CLI Connectivity Verified](screenshots/07-ipconfig-ping-verified-online.png)

---

### Phase 7: Notifying the Requester to Test
Sent an update to Tyler via NorthMail confirming his laptop was connected to the corporate network and asking him to verify real-world browsing.

![Step 8 - Notify User to Test](screenshots/08-notify-user-to-test.png)

#### Communication Sent:
> *"Hi, Tyler. I just connected your laptop to your corporate's office network. You can try it out if the internet works. If there's still an issue, just report it to me and I'll be happy to help you. Thank you!"*

---

### Phase 8: End-User Validation
Tyler confirmed he was connected to `Northline-Corp` and that both public internet and internal company sites loaded properly.

![Step 9 - User Confirms Working](screenshots/09-user-confirms-working.png)

#### User Reply:
> *"Thanks for jumping on it. I just checked and I'm connected to Northline-Corp and the internet and company sites are loading fine for me now, so it looks good on my end. Appreciate the help — I was getting worried I'd be stuck offline all week."*

---

### Phase 9: Ticket Documentation & Formal Closure
In the SysDesk console, the Device card reflected the restored network state (`IP: 10.20.32.87`, `Connectivity: connected`). I saved the resolution notes, set the resolution code to **`Solved (Permanently)`**, and closed ticket `INC8903714`.

![Step 10 - Ticket Closure Notes](screenshots/10-ticket-closure-notes.png)

#### Exact Notes Documented in Console:
```text
Issue: A new user who had just been moved to the third floor can't connect his laptop to the internet. That's because his laptop his laptop is still connected to the WiFi from his old office.

Solution: Forgot his old WiFi and removed it from the saved networks. Then I connected his laptop to the corporate WiFi with connect automatically enabled.

Verification: Requested confirmed that he is connected to the internet and the internal sites load normally.
```

---

## 🎯 Key Competencies Demonstrated

### 1. Wireless & Deskside Troubleshooting
- **Offline Endpoint Handling:** Recognized immediately from `0.0.0.0` / `no_connectivity` that remote control wasn't possible and pivoted to a deskside visit.
- **Wi-Fi Profile Management:** Identified and removed a stale auto-connect SSID (`Northline-ENG`) rather than just switching networks temporarily, preventing recurrence after reboot.
- **CLI Verification:** Validated connectivity with `ipconfig` (DHCP lease, subnet mask, gateway, DNS suffix) and `ping` rather than relying solely on the taskbar Wi-Fi icon.

### 2. Efficient, Direct Triage
- **Targeted Questioning:** Asked only for context not visible on the device (timeline, persistence, and whether nearby users were affected) before inspecting settings directly.
- **End-to-End Verification:** Combined technical CLI checks with real-world end-user confirmation across both internet and internal corporate sites.

---

## 💡 Lessons Learned & Technician Reflections

1. **Offline Machines Require Deskside Support:** Always check IP and connectivity status in the ticket console before promising a remote session—an offline device (`0.0.0.0`) cannot be reached remotely.
2. **Clean Up Stale Auto-Connect Profiles:** Simply clicking "Connect" on the right network can leave an old broken profile set to auto-connect. Forgetting the stale SSID makes the fix permanent.
3. **Verify Beyond the UI Icon:** Confirming a DHCP IP (`10.20.32.87`), default gateway, DNS suffix, `ping` response, and real browser/company site loading ensures the connection actually works end to end.
4. **Ask Focused Questions:** Keep user emails brief and ask only what the machine itself can't tell you.
