## 📱 Zebra Handheld Devices
The mobile client (`inletpass-scanner`) is deployed to state-owned Zebra enterprise Android hardware to facilitate zero-latency ticket scanning, offline validation, and local database synchronization.

* **Zero-Touch Provisioning:** Native mobile binaries (APK packages) are managed and deployed exclusively via Meraki Systems Manager (MDM). During initial provisioning, Meraki securely injects the Device API Key and the AES-256 SQLCipher database key directly into the hardware-backed Android Keystore.
* **Kiosk Lockdown & Hardening:** Devices are locked into a dedicated single-app Kiosk mode to prevent OS-level navigation or accidental application exits during boarding. Meraki MDM policies enforce strict enterprise hardening by explicitly disabling USB Debugging (ADB), USB Mass Storage (MTP), and Safe Mode boot.
* **Native Scan Capture (DataWedge):** Hardware trigger presses activate the integrated laser scanner via Zebra DataWedge. Scans are captured natively using Android Broadcast Intents (`com.symbol.datawedge.api.RESULT_ACTION`) and passed directly into the React Native runtime, completely bypassing web browser text-input focus dependencies.

---

## 🖨️ Terminal & Vessel Printing (Manifest & Compliance)
Regulatory ticket and manifest printing is strictly decoupled from payment processing hardware to ensure USCG compliance and boarding operations function 100% offline regardless of WAN or merchant gateway availability.

* **Payment Hardware Isolation:** Standalone, Elavon-compatible EMV/NFC smart payment terminals operate on isolated payment channels. They are strictly dedicated to financial transactions and are completely decoupled from manifest generation and local print spooling.
* **Offline Manifest & Receipt Deltas:** Pursers can trigger offline boarding passes, vehicle staging passes, and USCG soul-count manifest reports directly from the `inletpass-scanner` UI during active Peplink WAN or satellite outages.
* **Native ZPL Thermal Output:** The application generates native Zebra Programming Language (ZPL) byte-streams dispatched directly via TCP/IP or Bluetooth to state-owned thermal printers:
  * **Boca Lemur Ticket Printers:** Stationed at terminal ticket counters and passenger kiosks for high-speed ticket stock printing.
  * **Zebra Mobile Thermal Printers:** Carried by deck pursers for real-time receipt and vehicle staging pass printing on the car deck.

---

## 🚗 Dynamic Deck Space Engine (MVP Scope)
A dedicated local module automates vehicle deck capacity and linear footprint tracking during dockside staging.

* **Linear Utilization Calculation:** Real-time linear deck space utilization is calculated locally within WatermelonDB based on scanned vehicle attributes (e.g., standard passenger car, RV, commercial tractor-trailer) combined with vehicle height, width, and attached equipment (kayak racks, extended bumpers, trailers).
* **Purser Staging Workflow:** Standby queues and remaining linear footage update visually on the purser's handheld UI to facilitate manual vehicle deck loading directives.
* **Offline Scope Lockdown:** Automated event-driven SMS alerts for standby queue roll-overs require active WAN access and are strictly locked in the Post-MVP backlog to preserve the core offline-first mandate.
