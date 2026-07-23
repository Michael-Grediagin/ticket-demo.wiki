## 🎯 Architectural Objective
The payment architecture for InletPass is engineered to integrate natively with the State of Alaska’s merchant service provider (MSP), U.S. Bank / Elavon. 

By implementing **Elavon Converge Hosted Fields** for web transactions and isolating card-present hardware, the system enforces a strict security perimeter. This architecture guarantees that raw Cardholder Name, Primary Account Number (PAN), and CVV data never touch or traverse AWS application servers or mobile handheld storage, qualifying the web platform for simplified **PCI-DSS SAQ A** compliance.

---

## 🏗️ Core Payment Channels & Flow

### 1. Card-Not-Present (Web Portal & Mobile Web Checkout)
Online reservation purchases made through the `inletpass-app` web portal process transactions through a tokenized iframe pattern:

*   **Hosted Fields Perimeter:** Payment card inputs (PAN, Expiration, CVV) are rendered inside an isolated cross-domain iFrame served directly by Elavon Converge. Cardholder data is posted directly to Elavon’s PCI-compliant vaults without entering the Next.js runtime environment.
*   **Tokenization Handshake:** Upon successful validation, Elavon Converge returns a temporary, single-use payment token to the client browser.
*   **Server-to-Server Charge Execution:** The Next.js client submits the booking payload along with the payment token to the backend API (`POST /v1/checkout/process`). The AWS backend calls the Elavon Converge Gateway API to finalize authorization and capture using the token.
*   **Ledger Recording:** The API records transaction approval metadata, authorization codes, and token references in AWS RDS PostgreSQL. PAN data is never written to disk or logs.

### 2. Card-Present (Dockside Terminals & Vessel Pursers)
Physical card transactions at terminal ticket counters or vehicle staging lanes operate under an isolated card-present architecture:

*   **Smart Terminal Isolation:** Point-of-Sale (POS) transactions utilize standalone, Elavon-compatible EMV/NFC smart payment terminals. 
*   **Hardware Decoupling:** Hardware terminals communicate transaction amounts and approval tokens over encrypted local interfaces. Payment terminal software operates independently from manifest processing, local WatermelonDB databases, and ticket printing engines (Boca Lemur & Zebra printers).

---

## 📊 Financial Data Integrity & Audit Retention

In accordance with state financial compliance rules, all transaction records must maintain full auditability:

*   **7-Year Data Retention:** Financial transaction logs, authorization tokens, settlement receipts, and general ledger (GL) mapping entries are stored persistently in AWS RDS PostgreSQL and archived to AWS S3 for a minimum of seven (7) years.
*   **General Ledger Mapping:** Every charge, refund, or tariff adjustment is indexed against state-specified GL codes to enable automated daily reconciliation between InletPass and state accounting systems.
*   **Blind Reconciliation:** The system supports purser end-of-shift sales reconciliation reports, allowing agents to balance collected funds against logged system totals.

---

## 🛠️ Payment Gateway Data Flow Diagram

```text
+-------------------------------------------------------------------+
|                        Passenger Web Browser                      |
|  +-------------------------------------------------------------+  |
|  | Next.js Checkout Page (`inletpass-app`)                     |  |
|  |  +-------------------------------------------------------+  |  |
|  |  | Elavon Converge Hosted Fields iFrame (PCI Boundary)  |-------+
|  |  +-------------------------------------------------------+  |  |   | (Raw Card Data)
|  +-------------------------------------------------------------+  |   |
+-------------------------------+-----------------------------------+   v
                                | (Payment Token Only)       [Elavon Converge]
                                v                               (Processor)
+-------------------------------------------------------------------+   ^
|                      AWS Next.js Backend API                      |   |
|  (Receives Token & Booking Payload)                               |   |
|                                                                   |   |
|  [ POST /process to Elavon Gateway API (Using Token) ] -----------+
+-------------------------------+-----------------------------------+
                                | (Write Transaction Token & Approval Metadata)
                                v
                     [ AWS RDS PostgreSQL ]
