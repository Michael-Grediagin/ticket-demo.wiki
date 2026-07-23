## 1. System Context & Architecture
To support continuous maritime boarding operations, the `inletpass-scanner` application operates under a strict offline-first mandate[cite: 13]. 
*   **Decoupled Authentication & Identity:** The architecture separates enterprise user-level authentication (Microsoft Entra ID for web dashboards) from device-level authorization (Zebra handhelds)[cite: 13]. 
*   **Zero-Latency Workflows:** Pursers operate Zebra scanners in a locked-down Kiosk mode, bypassing interactive logins that would stall boarding during transient Peplink WAN, satellite, or LTE outages[cite: 13]. 
*   **Persistent Cryptographic Credentials:** The devices authenticate with the AWS backend via a persistent API key, provisioned via Mobile Device Management (MDM) and injected directly into the hardware-backed Android Keystore[cite: 13].
*   **Local Caching & Hardware Decoupling:** Manifests are synced and cached locally using WatermelonDB (SQLite) via a native JSI bridge to guarantee sub-millisecond offline scan validation[cite: 13]. External workflows, such as native ZPL printing and Elavon smart terminal payments, are strictly decoupled from the local database.

---

## 2. Vulnerabilities in Standard Kiosk Mode
Relying solely on standard Android Kiosk mode provides User Interface (UI) restrictions but fails to secure the device against physical theft or targeted data extraction[cite: 13]. A stolen Zebra scanner introduces three severe threat vectors:

*   **Plaintext Local Storage:** WatermelonDB's default SQLite implementation is unencrypted[cite: 13]. If an attacker bypasses the UI layer (e.g., via USB debugging or Safe Mode), they can extract the `passengers` table and access sensitive passenger Personally Identifiable Information (PII) in plaintext[cite: 13].
*   **API Token Persistence:** Because the device relies on a persistent API token rather than a session-based purser login, a stolen device connected to a public Wi-Fi network could theoretically continue querying the `/v1/sync/pull` endpoint for new passenger manifests indefinitely[cite: 13].
*   **Physical Port Exploitation:** Standard Kiosk mode does not automatically block hardware interfaces[cite: 13]. Attackers can use exposed USB ports to launch Android Debug Bridge (ADB) commands, manipulate the application flow, or extract data directly from the device's flash memory[cite: 13].

---

## 3. Defense Strategy & Mitigations
To maintain the zero-latency offline workflow while rigorously locking down the physical hardware, the deployment implements the following multi-layered defenses[cite: 13].

### A. Database-Level Encryption (SQLCipher)
The default SQLite engine is replaced with SQLCipher to fully encrypt the WatermelonDB local cache[cite: 13].
*   **AES-256 Encryption:** SQLCipher acts as an SQLite extension that provides transparent 256-bit AES encryption of the local database files[cite: 13].
*   **Native JSI Integration:** SQLCipher's native Android libraries (`sqlcipher.jar` and `.so` files) are integrated directly into the React Native JSI bridge for optimal decryption performance[cite: 13].
*   **Zero-Touch Key Management:** A randomized 256-bit encryption key is generated upon initial Meraki MDM deployment, securely stored in the Android Keystore, and passed seamlessly to the SQLCipher hook to decrypt the database in the background without user intervention[cite: 13].

### B. Strict Data Minimization
The blast radius of a compromised device is reduced by aggressively limiting the volume of cached data[cite: 13].
*   **Rolling Sync Window:** The `/v1/sync/pull` API route is configured to serve only passenger manifests for active sailings occurring within a strictly enforced rolling 24 to 48-hour window[cite: 13].
*   **Automated Data Purge:** The background sync engine automatically purges departed and successfully reconciled manifests from the local SQLCipher database once written to the AWS RDS PostgreSQL ledger[cite: 13].

### C. Hardened MDM Profiles (Meraki Systems Manager)
Strict Android Enterprise policies are deployed via Meraki MDM to eliminate physical hardware bypass vectors[cite: 13].
*   **Port Lockdown:** USB Debugging (ADB) and USB File Transfer (MTP/PTP) protocols are explicitly disabled at the OS level[cite: 13].
*   **Boot & Hardware Restrictions:** Safe Mode boot options are disabled, access to the power menu is restricted, and unauthorized hardware key combinations are blocked[cite: 13].
*   **Geofencing & Tracking:** GPS tracking and remote wipe capabilities are enabled, ensuring the device can be tracked or reset the moment it breaches the terminal or vessel perimeter[cite: 13].

### D. Server-Side Revocation (The "Kill Switch")
*   **The Command Dashboard:** System administrators utilize a revocation toggle within the Next.js `inletpass-app` administrative dashboard[cite: 13]. If a scanner is reported missing, administrators instantly flag the device as "Compromised" in the central AWS RDS PostgreSQL database[cite: 13]. 
*   **Sync Queue Pause:** To prevent accidental data loss during standard network drops or captive portal interceptions, standard `HTTP 401 Unauthorized` responses explicitly pause the local sync queue without destroying data[cite: 13]. 
*   **Targeted Application Purge:** A local application-level database wipe is strictly executed only upon receiving an explicit `HTTP 410 Gone` response paired with a cryptographically signed `{ action: 'WIPE_DEVICE' }` payload[cite: 13].
*   **Automated Over-The-Air (OTA) Factory Reset:** Flagging the device as "Compromised" in the Next.js dashboard automatically fires a programmatic webhook to the Meraki Dashboard API, triggering an immediate, full OS-level factory reset without requiring administrators to log into the Meraki portal separately[cite: 13].