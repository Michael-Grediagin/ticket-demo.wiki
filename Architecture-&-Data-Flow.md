## 🏗️ High-Level System Design
The platform utilizes a modern, distributed, multi-client architecture ensuring strict separation of concerns between web administration, native mobile scanning operations, and the central database of record[cite: 10, 13, 14]:

1. **Web Administration & Booking Portal (Next.js - `inletpass-app`):** Delivers the administrative interface for terminal dashboards, command oversight, master watchkeeper controls, and the public passenger booking portal[cite: 14]. Integrates natively with `myAlaska` (OIDC) for resident identity verification, Microsoft Entra ID for administrative RBAC, and Elavon Converge Hosted Fields for PCI-scoped online booking payments[cite: 10, 14].
2. **Native Mobile Scanner (Expo/React Native - `inletpass-scanner`):** The dedicated Android application deployed on state-owned Zebra handheld hardware for dockside and vessel boarding operators[cite: 12, 13]. Operates under a strict offline-first design paradigm utilizing WatermelonDB backed by AES-256 SQLCipher encryption via a C++ JSI bridge[cite: 13].
3. **Central Database & API (AWS RDS PostgreSQL & Next.js API):** The central source of truth for voyage schedules, manifests, financial transaction ledgers, and audit logs accessed via secure Core and Sync APIs[cite: 10, 12].
4. **Compliance & Regulatory Archive (AWS S3 & USCG NVMC/SANS):** Automated manifest locking (`/v1/manifest/lock`) generates immutable PDF compliance artifacts in AWS S3 and formats electronic data transmissions for USCG reporting prior to vessel departure[cite: 10].

---

## 📱 Mobile Client (`inletpass-scanner`)

The mobile scanner client provides dockside ticket validation, offline manifest generation, and dynamic vehicle deck reconciliation without requiring persistent cloud access[cite: 13].

    +-------------------------------------------------+
    |                inletpass-scanner                |
    |  (React Native / Expo on Zebra Hardware)        |
    +-------------------------------------------------+
    |  UI Layer / DataWedge Intent Listener           |
    |  (Captures com.symbol.datawedge.api.RESULT_ACTION) 
    |         |                                       |
    |  WatermelonDB Models (Voyage, Passenger, Scan) -+--> [Boca / Zebra Thermal Printer]
    |         |                                       |      (ZPL/SDK Print Manifest)
    |  SQLCipher Engine (AES-256 / JSI C++ Bridge)    |
    +-----------------------+-------------------------+
                            |
                    [ Background Sync Engine ]
                            |
                    (Peplink WAN / LTE)
                            |
                            v
    +-------------------------------------------------+
    |                AWS Backend API                  |
    +-------------------------------------------------+

### Local Data Architecture
The local SQLite database on Zebra devices maintains three isolated models to ensure sub-millisecond write performance without locking the main UI thread[cite: 13]:

| Entity | Role | Key Attributes |
| :--- | :--- | :--- |
| `voyages` | Read-heavy local ledger of active vessel departures used to track base capacity and locally calculate real-time linear deck space utilization based on scanned vehicle classes[cite: 13]. | `voyage_id`, `vessel_id`, `departure_time` |
| `passengers` | Read-heavy local copy of active voyage manifest records synchronized within a rolling 24 to 48-hour window[cite: 13]. | `booking_ref`, `name`, `route_viability`, `status` |
| `scan_events` | Write-heavy ledger capturing every physical ticket scan action[cite: 13]. | `passenger_id`, `scanned_at`, `sync_status` |

* **Relationships:** A `Voyage` record has a 1-to-Many relationship with `Passengers`[cite: 13]. A `Passenger` record has a 1-to-Many relationship with `ScanEvents`[cite: 13]. Every `ScanEvent` belongs to a specific `Passenger`[cite: 13].
* **Migration Rule:** Local schema updates managed in `src/database/migrations.js` follow a strict **additive-only** pattern (never dropping or renaming columns) to prevent data corruption of un-synced offline records[cite: 13].

---

## 🔄 Offline-First Synchronization & Printing Strategy

Due to transient satellite and cellular connectivity during maritime transit, the scanner application guarantees zero data loss through local write-ahead caching and offline print spooling[cite: 13]:

1. **Scan Event:** A ticket barcode is scanned via the integrated Zebra laser and intercepted natively via DataWedge Broadcast Intents (`com.symbol.datawedge.api.RESULT_ACTION`)[cite: 13].
2. **Local Encrypted Write:** The application writes the record to the local SQLCipher `scan_events` table with `sync_status: PENDING` via the native JSI bridge for instant visual feedback[cite: 13].
3. **Pull Strategy (Server -> Client):** When a network connection is detected, the background sync engine transmits a `lastPulledAt` timestamp to `/v1/sync/pull` to fetch newly created or updated manifests within a rolling 24 to 48-hour operational window[cite: 13].
4. **Push Strategy (Client -> Server):** The sync engine posts lightweight JSON payloads of pending scan records to `/v1/sync/push`[cite: 12, 13].
5. **Reconciliation:** Upon receiving an `HTTP 200` response from the AWS API, local records are updated to `sync_status: SYNCED`[cite: 12, 13].
6. **Kill Switch & Security Response:** An `HTTP 401 Unauthorized` response strictly pauses the sync queue to prevent data loss during network drops[cite: 13]. An application data wipe requires an explicit `HTTP 410 Gone` response with a signed `{ action: 'WIPE_DEVICE' }` payload[cite: 13]. Toggling a device as "Compromised" in the Next.js dashboard triggers a Meraki MDM webhook for an immediate over-the-air factory reset[cite: 13].
7. **Compliance Printing (100% Offline):** Pursers can print USCG manifest reports and vehicle staging passes directly from the Zebra handheld[cite: 13]. The app queries the local WatermelonDB model and transmits native ZPL command streams directly to local Boca Lemur desktop printers or Zebra mobile thermal printers via LAN/Bluetooth, completely bypassing cloud infrastructure[cite: 13].

---

## 💳 Payment Processing Architecture

Payment routing is strictly segregated by environment to minimize PCI-DSS compliance scope[cite: 10, 14]:

* **Card-Not-Present (Web Portal):** Online card payments utilize **Elavon Converge Hosted Fields** rendered within cross-domain iFrames[cite: 14]. Cardholder data posts directly to Elavon vaults[cite: 14]. The AWS backend receives a secure token and calls the Elavon Gateway API to finalize the transaction, keeping AWS servers completely out of PCI scope (qualifying for PCI-DSS SAQ A)[cite: 10, 14].
* **Card-Present (Terminal / Vessel):** Point-of-Sale card payments utilize standalone, Elavon-compatible smart EMV/NFC payment terminals[cite: 10, 13]. Payment terminal hardware operates on isolated networks and is strictly decoupled from manifest database logic and ticket printing engines[cite: 13].

---

## 📥 Schedule Data Ingestion

Voyage schedules and route configurations are ingested via a containerized Python scraping service (`scraper/`)[cite: 12]. The utility programmatically crawls schedule sources, outputs flat CSV files as an auditable staging layer, and normalizes the data before inserting it into the central AWS RDS PostgreSQL database[cite: 12].