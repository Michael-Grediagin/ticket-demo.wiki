# Track 2: Mobile Offline-First & Security Architecture (`inletpass-scanner`)

## 🎯 The Goal of Track 2
Track 2 establishes the strict offline-first resilience layer for the `inletpass-scanner` mobile application deployed on state-owned Zebra Android handhelds and terminal workstations. 

Because maritime vessels operate across remote routes with intermittent Peplink WAN, satellite, or LTE connectivity, dockside ticket validation, vehicle deck staging, payment processing, and USCG compliance printing cannot rely on continuous cloud access. Track 2 guarantees zero data loss and uninterrupted dockside operations by shifting the primary transactional source of truth to the local device during active boarding windows.

---

## 🏗️ Core Architecture & Data Flow

### 1. Local Schema, SQLCipher Encryption & Migrations
To ensure zero-latency operations without JavaScript thread locking while enforcing strict PII protection at rest, the application utilizes WatermelonDB backed by SQLCipher via a native JSI C++ bridge for AES-256 encryption.

*   **`voyages` Table:** A read-heavy local ledger of active vessel departures used to track base capacity and dynamically calculate real-time linear vehicle deck space utilization based on scanned vehicle class, height, and length attributes.
*   **`passengers` Table:** A read-heavy local cache of passenger and vehicle reservation records for active sailings.
*   **`scan_events` Table:** A write-heavy offline ledger capturing every physical ticket scan, vehicle check-in, and manual purser override.
*   **Additive-Only Migration Rule:** To protect un-synced offline records (e.g., pending `scan_events` logged during extended WAN loss), all local database schema updates managed via `src/database/migrations.js` must strictly adhere to an additive-only rule—columns and tables are never removed or renamed in production updates.

### 2. The Background Sync Engine & Data Minimization
The application relies on an automated background sync engine to orchestrate bidirectional synchronization whenever Peplink WAN or LTE network connectivity is detected.

*   **Pull Strategy (Data Minimization):** The sync engine transmits a `lastPulledAt` timestamp to the Core API (`/v1/sync/pull`) to fetch newly created or modified booking manifests. To minimize data exposure on lost or stolen handheld devices, the endpoint strictly bounds returns to a 24 to 48-hour rolling window of active vessel sailings.
*   **Push Strategy:** Physical scan events are immediately written to the local SQLCipher ledger with a `sync_status: PENDING` flag. Once an active WAN state is established, the engine dispatches lightweight JSON batches to `/v1/sync/push`.
*   **Reconciliation & Confirmation:** Upon receiving an `HTTP 200 OK` from the cloud backend, the local engine updates records to `sync_status: SYNCED`.
*   **Security & Remote Wipe Protocol:** Standard `HTTP 401 Unauthorized` responses pause the synchronization queue without clearing local data to prevent data loss during captive portal or transient network state changes. Device revocation requires an explicit `HTTP 410 Gone` response with a signed `{ action: 'WIPE_DEVICE' }` payload. Primary full-device remote wipes remain managed via Meraki Systems Manager MDM.

### 3. Hardware Decoupling & Native Peripherals
Track 2 explicitly isolates physical hardware interfaces to bypass browser/web dependencies, ensure offline execution, and minimize PCI-DSS compliance scope.

*   **Zebra Barcode Integration (DataWedge):** Hardware barcode scanning bypasses web text-input focus dependencies by listening directly to Android Broadcast Intents (`com.symbol.datawedge.api.RESULT_ACTION`) in the React Native native layer.
*   **Thermal Printing Engine (Native ZPL Byte-Streams):** Pursers can trigger offline ticket, vehicle staging pass, and USCG emergency soul-count prints directly from the handheld UI. The printing module generates native Zebra Programming Language (ZPL) payloads dispatched directly via TCP/IP or Bluetooth to state-owned thermal printers, including desktop **Boca Lemur ticket printers** and mobile **Zebra thermal printers**. Printing operates 100% offline without cloud print spoolers.
*   **Payment Terminal Decoupling (Elavon-Compatible Smart Terminals):** Onsite credit/debit card transactions are executed by decoupling payment handling to standalone, Elavon-compatible EMV/NFC smart terminals via local LAN/Bluetooth APIs. The scanner application passes transaction amounts and receives authorization tokens without handling cardholder PAN data directly, preserving strict PCI-DSS scope isolation.

---

## 🛠️ Implementation Architecture Diagram

```text
+-------------------------------------------------------------------+
|                        inletpass-scanner                          |
|             (React Native / Expo on Zebra Hardware)               |
+-------------------------------------------------------------------+
|  UI Layer / DataWedge Intent Listener                             |
|  (Captures com.symbol.datawedge.api.RESULT_ACTION)                |
|         |                                                         |
|  WatermelonDB Models (Voyages, Passengers, Scans)                 |
|         |                                                         |
|  SQLCipher Engine (AES-256 / JSI C++ Bridge)                      |
+----+----------------------+---------------------------------------+
     |                      |
     | (Local ZPL Commands) | (Local LAN/Bluetooth API)
     v                      v
+--------------------+  +-------------------------------------------+
| Boca Lemur & Zebra |  | Elavon-Compatible Smart Payment Terminal  |
|  Thermal Printers  |  |   (Isolated Card Processing / EMV / Token)|
+--------------------+  +-------------------------------------------+
     |
     +--- [ Background Sync Engine ]
                 |
         (Peplink WAN / LTE)
                 |
                 v
+-------------------------------------------------------------------+
|                         AWS Backend API                           |
+-------------------------------------------------------------------+
