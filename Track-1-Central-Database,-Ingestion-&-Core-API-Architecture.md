## 1. Hybrid Data Ingestion & Seeding Strategy

To establish AWS RDS PostgreSQL as the central source of truth, data ingestion is structured to separate historical data migration from live transition scheduling.

### A. Historical Database Seeding (Carus Section 5.03 Contract Export)
Historical passenger, booking, and transaction data is ingested using **Section 5.03 (Data Ownership / Transfer)** of legacy Contract #2515S018[cite: 14].
* **The Mechanism:** The legacy contract mandates that Carus must provide an encrypted XML download / Oracle Export Dump (10g+ compatible) of all state data upon contract transition[cite: 14].
* **PostgreSQL Ingestion:** An automated ETL pipeline ingests this raw XML/Oracle schema export, normalizes legacy records, and seeds the central AWS RDS PostgreSQL instance prior to launch, avoiding the need to execute scraping for historical datasets.

### B. Live Schedule Ingestion (The Python Scraper)
To handle dynamic schedule updates during the transition phase, schedule outputs are continuously parsed via a containerized Python scraping utility (`scraper/`)[cite: 13].
* **The Process:** The scraper crawls live schedule outputs, parsing raw text into an intermediate flat CSV format before normalizing and inserting records into AWS RDS PostgreSQL[cite: 13].
* **Audit Trail:** The intermediate CSV step is required to maintain an auditable flat-file backup of raw schedule feeds prior to relational database insertion[cite: 13].

---

## 2. The Core Sync API (`/v1/sync`)

The AWS Backend API acts as the central ledger for all manifests, schedules, and financial transactions[cite: 13]. Because `inletpass-scanner` operates under an **offline-first** paradigm on Zebra mobile hardware during vessel boarding, devices do not execute real-time cloud queries during scanning operations[cite: 13].

The `/v1/sync` endpoint serves as the bidirectional bridge between AWS RDS PostgreSQL and the local SQLite databases whenever Peplink WAN or LTE connectivity is active[cite: 13].

### A. Manifest Distribution (`/v1/sync/pull`)
* **Mechanism:** The mobile client passes a `lastPulledAt` timestamp to `/v1/sync/pull` to fetch newly created or updated bookings published since the last sync cycle[cite: 13].
* **Data Minimization:** The endpoint strictly limits returns to a **24 to 48-hour rolling window** of active sailings to optimize local SQLite storage and minimize data exposure if a physical scanner is compromised[cite: 13].
* **Target:** Returned JSON payloads populate the read-heavy local `passengers` and `voyages` tables in WatermelonDB/SQLite, enabling sub-millisecond offline scan validation[cite: 13].

### B. Scan Reconciliation (`/v1/sync/push`)
* **Mechanism:** When network connectivity is established, `inletpass-scanner` transmits lightweight JSON arrays of offline scan events logged in its write-heavy local `scan_events` ledger to `/v1/sync/push`[cite: 13].
* **Confirmation & Settlement:** Upon successful database writes to AWS RDS, the API returns an `HTTP 200 OK` response, prompting the client engine to flip local record flags to `sync_status: SYNCED`[cite: 13].

---

## 3. Enterprise Identity & Authorization (Microsoft Entra ID)

All administrative web portals, API routes, and purser management operations enforce centralized enterprise access control.
* **Authentication Handshake:** API endpoints validate Microsoft Entra ID (State Active Directory) JWT bearer tokens[cite: 13].
* **RBAC Enforcement:** Role-Based Access Control determines permissions across purser, terminal agent, and system administrator roles[cite: 13].
* **Security Guardrail:** Managing employee access through State Active Directory ensures that terminated employees lose access to sensitive passenger Personally Identifiable Information (PII) across all interfaces upon offboarding[cite: 13].

---

## 4. USCG Departure Lock & Automated NVMC/SANS Reporting (`/v1/manifest/lock`)

To satisfy federal maritime safety regulations (46 CFR) and state operational requirements, the backend executes a multi-stage departure sequence upon vessel cast-off[cite: 13, 15].

### A. Database Manifest Lock
When the Captain/Master triggers a departure from the Next.js dashboard, the API calls `POST /v1/manifest/lock`[cite: 13]. This sets the target `voyages` record in AWS RDS to `LOCKED`, freezing capacity adjustments and preventing further ticket validation or manifest edits for that sailing[cite: 13].

### B. S3 Compliance Artifact Generation
Upon lock execution, the backend compiles the finalized passenger, vehicle, and crew manifest into an immutable PDF/CSV compliance package and writes it to an encrypted AWS S3 compliance bucket[cite: 13].

### C. Automated USCG NVMC SANS Integration
In compliance with USCG reporting rules (Contract #2514S016 Sec 5.04.3.10.4), locking the manifest automatically initiates a background worker to format and dispatch departure/arrival notification payloads[cite: 15]:
* **Target API:** United States Coast Guard National Vessel Movement Center (NVMC) – Ship Arrival Notification System (SANS) API[cite: 15].
* **Payload Structure:** Formatted XML/JSON payload containing vessel metrics, passenger counts, vehicle breakdowns, and total souls on board[cite: 15].
* **Audit Confirmation:** The API captures and logs the NVMC acknowledgement token into the AWS RDS database for regulatory audit tracking[cite: 15].