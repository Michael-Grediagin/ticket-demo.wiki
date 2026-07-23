# Track 3: Web Portal, Financial Routing & Identity Architecture (`inletpass-app`)

## 🎯 The Goal of Track 3
Track 3 establishes the public passenger booking portal, resident identity verification, and administrative command interfaces within the `inletpass-app` (Next.js) web environment[cite: 9].

It enforces a strict security boundary for financial routing to reduce Payment Card Industry Data Security Standard (PCI-DSS) scope using the state's merchant processing architecture (Elavon Converge)[cite: 8, 9]. Concurrently, it integrates `myAlaska` enterprise identity for resident entitlement validation, automates route schedule validation, and centralizes vessel departure locks for United States Coast Guard (USCG) regulatory reporting[cite: 8, 9].

---

## 🏗️ Core Architecture & Security Boundaries

### 1. Command Dashboard, Identity & USCG Compliance
The Next.js web application provides an administrative portal for pursers, terminal agents, and vessel masters[cite: 9]:

*   **Enterprise Staff Identity (Microsoft Entra ID):** Internal administrative endpoints and RBAC roles (Purser, Terminal Agent, Administrator) are secured via Microsoft Entra ID (State Active Directory) OAuth2/OIDC bearer token validation[cite: 8, 9]. This ensures instant credential revocation upon employee offboarding[cite: 9].
*   **Resident Identity & Discount Verification (`myAlaska` Integration):** Public passenger checkout integrates natively with `myAlaska` via OpenID Connect (OIDC)[cite: 8]. Passengers logging in through `myAlaska` have their state residency verified automatically against official state records, enabling instant application of resident tariffs and ticket discounts while eliminating manual counter verification[cite: 8].
*   **Remote Device Security & Revocation (The Kill Switch):** System administrators can manage active mobile hardware from the dashboard[cite: 9]. Revoking a handheld scanner's API token instantly updates AWS RDS PostgreSQL, blocking future synchronization calls and issuing an explicit payload that triggers an immediate application data wipe on the target device[cite: 9].
*   **Watchkeeper Visibility & USCG Departure Lock (`/v1/manifest/lock`):** The Master/Captain dashboard displays a real-time single-pane-of-glass overview of souls on board, vehicle deck utilization, and checked-in passengers[cite: 8, 9]. Initiating a "Departure Lock" sets the voyage state to `LOCKED` in AWS RDS, generates immutable manifest archives in AWS S3, and triggers the automated background worker to dispatch USCG NVMC/SANS notification payloads[cite: 8, 9].

### 2. Intelligent Route & Schedule Validation Engine
To optimize the booking experience and eliminate invalid booking submissions[cite: 9]:

*   **Dynamic Routing Logic:** The Next.js frontend queries schedule topologies stored in AWS RDS PostgreSQL[cite: 8, 9]. The validation engine dynamically evaluates complex leg combinations, vessel transfers, and operating calendars before displaying availability[cite: 8, 9].
*   **Customer Friction Reduction:** The interface prevents passengers from attempting to book non-viable, conflicting, or retired route segments, significantly reducing customer friction and offloading administrative call volumes from central reservations[cite: 8, 9].

### 3. Payment Gateway Routing & PCI Scope Minimization (Elavon Converge)
To minimize PCI-DSS scope across web and physical channels, payment card routing is strictly segregated by transaction environment[cite: 8, 9]:

#### A. Card-Not-Present (Web & Mobile Web Portal)
*   **Elavon Converge Hosted Fields / Hosted Payment Page:** Credit/debit card data entry fields are hosted within isolated tokenized frames provided directly by Elavon Converge[cite: 8, 9]. Cardholder PAN data is captured directly by the merchant processor's secure infrastructure, completely bypassing application web servers and AWS cloud infrastructure[cite: 8, 9].
*   **Tokenization Handshake:** Upon card validation, Elavon Converge returns a secure, single-use multi-pay token to the client browser[cite: 8, 9].
*   **Server-Side Execution:** The Next.js backend receives the payment token alongside booking metadata and executes a server-to-server transaction request to the Elavon Converge Gateway API (`/process`)[cite: 8, 9].
*   **Database Record:** Transaction approval receipts and token references are written to AWS RDS PostgreSQL; raw card numbers are never transmitted, processed, or stored within the application environment, qualifying the web application for the simplified PCI-DSS SAQ A assessment[cite: 8, 9].

#### B. Card-Present (Dockside & Vessel Terminals)
*   **Elavon-Compatible Smart Payment Terminals:** Physical card transactions at terminal counters or dockside lanes are processed using standalone, PCI-P2PE certified smart terminals operating over local network/Bluetooth connections[cite: 8, 9].
*   **Application Decoupling:** Hardware payment terminals interact strictly with payment gateway endpoints and are completely isolated from manifest generation and local ticket printing workflows[cite: 8, 9].

---

## 🛠️ Payment Boundary Architecture Diagram

```text
+-------------------------------------------------------------------+
|                        Passenger Web Browser                      |
|  +-------------------------------------------------------------+  |
|  | Next.js Web Portal (`inletpass-app`)                        |  |
|  |  +-------------------------------------------------------+  |  |
|  |  | myAlaska OIDC Authentication (Resident Verification)  |  |  |
|  |  +-------------------------------------------------------+  |  |
|  |  | Elavon Converge Hosted Fields (PCI Boundary)          |-------+
|  |  +-------------------------------------------------------+  |  |   | (Raw Card Data)
|  +-------------------------------------------------------------+  |   |
+-------------------------------+-----------------------------------+   v
                                | (Payment Token Only)       [Elavon Converge]
                                v                               (Processor)
+-------------------------------------------------------------------+   ^
|                      AWS Next.js Backend                          |   |
|  (Receives Token & Booking Payload)                               |   |
|                                                                   |   |
|  [ POST /process to Gateway API (Using Token) ] ----------------------+
+-------------------------------+-----------------------------------+
                                | (Write Transaction Receipt & Token)
                                v
                     [ AWS RDS PostgreSQL ]