## 🎯 The Goal of Track 4
Track 4 defines the strategic release playbook to deploy the InletPass platform to physical dockside terminals and vessel fleets without disrupting active maritime schedules[cite: 12]. By utilizing a zero-CapEx hardware reuse strategy and a low-risk, side-by-side shadow pilot, the deployment validates offline-first data sync, network bonding, and regulatory reporting in real-world operating environments[cite: 11, 12].

---

## 🏗️ Deployment Architecture & Code Promotion

### 1. Three-Tier Staging & Code Promotion (`inletpass-app`)
To safeguard live voyage manifests and financial ledgers, all platform updates follow a strict three-tier promotion pipeline[cite: 12]:

*   **Development Tier:** Local development and unit testing environment[cite: 12]. Peripheral scanning during development utilizes simulated Zebra DataWedge broadcast intents and mock scanner payloads[cite: 12].
*   **Beta/Staging Tier (Terminal Pilot):** Cloud services mirror production in an isolated environment[cite: 12]. This tier is used by project leads to test end-to-end workflows on physical state-owned Zebra handhelds, workstation PCs, Boca Lemur ticket printers, and Elavon-compatible smart payment terminals without affecting live passenger records[cite: 11, 12].
*   **Production Tier:** The live AWS cloud backend and production database[cite: 12]. Deployment to production requires signed acceptance from the Master/Purser testing authority[cite: 10, 12].

### 2. Zero-Touch MDM Provisioning, Key Injection & Device Hardening (`inletpass-scanner`)
Native mobile app binaries (`inletpass-scanner` APKs) and security policies are pushed exclusively via Meraki Systems Manager (MDM)[cite: 12]:

*   **Cryptographic Key Injection:** During initial enrollment, Meraki MDM securely injects the unique Device API Key and the AES-256 SQLCipher encryption key directly into the device's hardware-backed Android Keystore[cite: 12].
*   **Kiosk Lockdown & Operating Profile:** Devices are locked into a dedicated single-app Kiosk Mode to prevent unauthorized navigation, OS settings tampering, or accidental application exits during active boarding windows[cite: 12].
*   **Enterprise Device Hardening:** MDM profiles enforce strict security lockdown by disabling USB Debugging (ADB), USB Mass Storage (MTP), and Safe Mode boot to prevent physical memory extraction or unauthorized firmware flashing on lost/stolen hardware[cite: 12].
*   **Network-Aware Update Scheduling:** Binary and configuration updates are restricted to designated dockside windows when vessels are connected to high-speed Point-to-Point (PtP) terminal microwave links or stable 5G LTE, preventing partial downloads over transient satellite WAN[cite: 12].

### 3. Shadow Pilot Execution (Parallel Rollout)
The initial production launch will operate as a Phase 1 shadow pilot on a single designated vessel route[cite: 11, 12]:

*   **Parallel Workflow Validation:** Handheld units run side-by-side with incumbent terminal hardware to validate real-world offline synchronization, Peplink multi-WAN failover, and local ZPL print streams to Boca Lemur desktop printers and Zebra mobile thermal printers[cite: 11, 12].
*   **Zero Operational Risk:** Operating in parallel guarantees operational continuity, ensuring live vessel departures, passenger manifests, and revenue processing remain 100% operational during validation[cite: 10, 12].

---

## 💰 Operational Budget Alignment
The deployment playbook aligns with the state's budget-neutral **~$800,000/year** operational model[cite: 10]:
*   **Hardware Re-use (Zero CapEx):** Modernization leverages existing, state-owned Boca Lemur ticket printers, Zebra mobile thermal printers, desktop workstations, and terminal kiosks, requiring zero new capital hardware acquisition[cite: 11].
*   **State-Native Integration:** Overhead is minimized by integrating directly with state-standard platforms, including `myAlaska` (OIDC resident verification), Microsoft Entra ID (SSO/RBAC), U.S. Bank/Elavon Converge (card processing), and USCG NVMC/SANS (automated regulatory reporting)[cite: 10, 11, 12].

---

## 🛑 Scope Lockdown (Post-MVP Backlog)
To protect MVP release timelines and enforce the strict offline-first operational mandate, the following features are explicitly backlogged for Post-MVP iterations[cite: 12]:

*   **Automated SMS Queue Dispatch:** Event-driven SMS alerts for standby/waitlisted passengers require persistent cloud connectivity and are deferred to prevent offline workflow bottlenecks[cite: 11, 12].
*   **Passenger Wi-Fi & Starlink Monetization:** Integrated captive portals for passenger bandwidth management, usage capping, and Starlink monetization are isolated from core ticketing/manifesting software[cite: 12].
*   **ETA Intermodal & Taxi Integration:** Automated ETA alerts and third-party intermodal transit dispatch interfaces are deferred to Post-MVP releases[cite: 12].