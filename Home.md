# 🚢 InletPass Platform: Engineering & Architecture Wiki

Welcome to the InletPass Engineering Wiki. InletPass is an offline-first manifest, ticketing, and route validation platform engineered specifically for maritime operations[cite: 19]. It replaces legacy vendor dependencies with a modern Next.js and React Native software stack, consolidated network architecture, state-native authentication, and highly secure payment processing[cite: 19]. 

This wiki serves as the central repository for system architecture, hardware operations, security protocols, and deployment playbooks. 

---

## 🏗️ High-Level System Architecture
The platform utilizes a distributed, multi-client architecture to ensure strict separation of concerns and maximum resilience during network outages[cite: 27].

*   **Web Administration & Booking Portal (`inletpass-app`):** A Next.js application delivering the public passenger booking portal, terminal dashboards, and master watchkeeper controls[cite: 27].
*   **Native Mobile Scanner (`inletpass-scanner`):** A React Native/Expo Android application deployed on state-owned Zebra handhelds, utilizing an offline-first design paradigm for dockside and vessel boarding[cite: 27].
*   **Central Database & API:** An AWS RDS PostgreSQL instance serving as the central source of truth, accessed via secure Core and Sync APIs[cite: 27].
*   **Compliance & Regulatory Archive:** Automated systems generating immutable PDF compliance artifacts in AWS S3 and formatting electronic data transmissions for USCG NVMC/SANS reporting[cite: 27].

---

## 📚 Documentation Directory

### [Track 1: Central Database, Ingestion & Core API Architecture]
Defines the cloud-based source of truth and the synchronization bridge powering the platform.
*   **Data Ingestion:** Automated Python scraping utility (`scraper/`) for continuous schedule normalization and historical database seeding[cite: 22].
*   **Core Sync API (`/v1/sync`):** The bidirectional bridge managing manifest distribution (`/v1/sync/pull`) and physical scan reconciliation (`/v1/sync/push`) for offline mobile clients[cite: 22].
*   **Enterprise Identity:** Microsoft Entra ID (State Active Directory) integration for centralized Role-Based Access Control (RBAC) and security guardrails[cite: 22].
*   **USCG Departure Lock:** The `/v1/manifest/lock` endpoint that freezes manifests, generates AWS S3 compliance artifacts, and dispatches automated NVMC/SANS regulatory payloads[cite: 22].

### [Track 2: Mobile Offline-First & Security Architecture]
Details the resilience layer guaranteeing zero data loss and continuous dockside operations during Peplink WAN, satellite, or LTE connectivity drops.
*   **Local Encrypted Schema:** WatermelonDB implementation utilizing a native JSI C++ bridge for AES-256 SQLCipher encryption of the `voyages`, `passengers`, and `scan_events` local tables[cite: 23].
*   **Background Sync Engine:** Orchestrates data minimization pull strategies (24 to 48-hour rolling windows) and reconciliation push strategies upon network detection[cite: 23].
*   **Hardware Decoupling:** Integration with Zebra DataWedge for hardware-level barcode scanning, standalone Elavon-compatible smart terminals for payments, and native ZPL byte-streams for offline thermal printing[cite: 23].

### [Track 3: Web Portal, Financial Routing & Identity]
Outlines the public-facing booking engine, operational dashboards, and strict financial security perimeters.
*   **Identity & Entitlements:** Native `myAlaska` OpenID Connect (OIDC) integration for automated resident identity verification and tariff discounts[cite: 24].
*   **Dynamic Route Validation:** Automated evaluation of complex leg combinations and operating calendars to eliminate non-viable booking submissions[cite: 24].
*   **PCI-DSS Scope Minimization:** Segregation of Card-Not-Present transactions via Elavon Converge Hosted Fields and Card-Present transactions via isolated smart payment terminals[cite: 24].
*   **Command Visibility:** Master/Captain single-pane-of-glass dashboards for real-time vessel monitoring and remote device revocation (Kill Switch)[cite: 24].

### [Track 4: Deployment Playbook & CI/CD]
The strategic release process designed to validate systems without disrupting active maritime schedules.
*   **Environment Tiers:** A strict three-tier code promotion model spanning Dev/Test, Beta/Staging (Terminal Pilot), and Standard/Production environments[cite: 25].
*   **MDM Provisioning:** Zero-touch deployment of native APK binaries via Meraki Systems Manager, featuring cryptographic key injection, single-app Kiosk lockdown, and port restriction hardening[cite: 25].
*   **Shadow Pilot Execution:** A parallel rollout strategy running Zebra handhelds alongside incumbent hardware to validate offline synchronization and local ZPL print streams with zero operational risk[cite: 25].

---

## 🔒 Hardware Operations & Vulnerability Management

*   **Zebra Scanner Mitigations:** Protection against physical theft via SQLCipher local encryption, automated data purging, and hardened Meraki MDM OS-level port lockdowns[cite: 26].
*   **Server-Side Revocation:** Administrative capability to instantly flag devices as compromised, pausing local sync queues and triggering automated Over-The-Air (OTA) factory resets[cite: 26].
*   **Thermal Printing Fleet:** Management of native TCP/IP and Bluetooth print routing to state-owned Boca Lemur ticket printers and Zebra mobile thermal printers[cite: 20].
*   **Dynamic Deck Space Engine:** Real-time, localized calculation of linear vehicle deck utilization based on scanned vehicle attributes to facilitate manual purser staging workflows[cite: 20].