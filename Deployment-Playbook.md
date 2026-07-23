# Deployment Playbook & CI/CD

## 🏢 Environment Tiers
To protect the integrity of active USCG manifests, all code transitions through a strict three-tier promotion model[cite: 42].

*   **Dev/Test (Local & Sandbox):** Used for feature development, hardware API testing (Zebra DataWedge, ZPL printing), and database schema migrations[cite: 42].
*   **Beta/Staging (Terminal Pilot):** A mirror of production used by the internal project champion to validate workflows on physical state-owned Zebra hardware and Elavon-compatible smart payment terminals without impacting live vessel operations[cite: 38, 42].
*   **Standard/Production (Live Vessels):** The immutable live environment[cite: 42]. Manifests locked in this environment generate permanent compliance artifacts in AWS S3[cite: 42, 43].

---

## 🚀 Release Process & CI/CD
Deployments are bifurcated between the AWS/Next.js backend and the Zebra mobile scanners to accommodate hardware dependencies and network volatility[cite: 42].

### 1. Backend CI/CD (`inletpass-app`)
Deployment logic is maintained as code within `.github/workflows/deploy-backend.yml`[cite: 42].

*   **Automated Testing:** All merges to the `main` branch automatically trigger integration tests within a Node 18 `ubuntu-latest` runner[cite: 42]. The pipeline blocks deployment on test failure[cite: 42].
*   **Staging:** Auto-deployed to the Beta environment upon merge[cite: 42].
*   **Production:** Deployed via manual approval within the GitHub UI[cite: 42]. *Note: Backend API deployments must remain backward-compatible with older mobile client versions to prevent offline sync desynchronization[cite: 42].*

### 2. Mobile Client Promotion (`inletpass-scanner`)
*   **OTA (Over-The-Air) Updates:** Minor JavaScript/UI changes are pushed silently to the Zebra devices via Expo EAS Update[cite: 42]. The app fetches the bundle upon the next launch when connected to WAN[cite: 42].
*   **Native Binary Updates:** Updates modifying the JSI bridge, SQLCipher AES-256 encryption integration, native SDKs (Zebra print drivers), or major WatermelonDB schema changes require a new APK[cite: 42, 44]. These are packaged and pushed to the Zebra Kiosks exclusively via Meraki MDM[cite: 39, 42].

---

## 🚢 Network-Aware Deployment Windows
Because vessels operate on intermittent Peplink WAN (bonded Starlink/LTE), mobile updates cannot be pushed arbitrarily without risking mid-boarding outages[cite: 42].

*   **Terminal-Only Updates:** Meraki MDM pushes for native APK binaries are strictly scheduled for operational windows when the vessel is docked and connected to high-speed Point-to-Point (PtP) microwave links or stable 5G LTE[cite: 39, 42].
*   **Mid-Voyage Freeze:** No code updates (OTA or APK) are pushed while a vessel is underway[cite: 42]. This prevents forced restarts from corrupting active WatermelonDB sync queues[cite: 42, 44].
*   **Parallel Execution (Phase 1):** The initial MVP deployment operates as a single-vessel shadow pilot, running in parallel with incumbent systems to validate offline syncing and ZPL printing with zero operational risk before scaling fleet-wide[cite: 39].

---

## 🗄️ Database Migration Strategy
We maintain two distinct database schemas that must stay perfectly aligned: AWS RDS (PostgreSQL) and the local Zebra devices (WatermelonDB SQLite)[cite: 42].

### 1. Strict Additive-Only Rule
To support offline devices that may hold hours of un-synced manifest data, database columns across both RDS and local SQLite can only be added, never removed or renamed[cite: 42, 44].

### 2. Client-Side Migrations (`inletpass-scanner`)
To protect un-synced offline records (e.g., pending `scan_events` records, or updated `voyages` deck space calculations logged during a Peplink WAN failure), all local SQLite structural changes are managed strictly via `src/database/migrations.js`[cite: 42, 44].

*   The local SQLite engine executes the migration sequentially (e.g., `toVersion: 2`) via the `@nozbe/watermelondb/Schema/migrations` wrapper before the purser can resume scanning, ensuring zero data loss of the local queue[cite: 42].

---

## 🛡️ Rollback Procedures
*   **Backend API Failure:** Revert the AWS deployment to the previous Git commit tag[cite: 42]. Because database changes are strictly additive, rolling back the API will not break the database structure or reject legacy mobile sync payloads[cite: 42].
*   **Scanner App Failure (Dockside Emergency):** If a new release breaks the Zebra scanning capability (DataWedge intent failure) immediately prior to boarding, pursers must fall back to the web-based Next.js dashboard via terminal desktop or iPad[cite: 42]. This allows manual passenger boarding while the mobile release is rolled back via Expo EAS or Meraki MDM[cite: 42].