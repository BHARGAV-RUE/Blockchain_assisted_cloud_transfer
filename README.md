# ⚡ CloudTransfer (Bumblebee Protocol)
**Decentralized Multi-Cloud File Transfer & Integrity Engine**

CloudTransfer is a zero-knowledge, decentralized file transfer system engineered to eliminate single-point-of-failure risks and centralized cloud surveillance. Powered by the **Bumblebee Protocol**, it slices files into deterministic chunks, secures them using high-speed **ChaCha20** stream encryption, distributes encrypted shards across volunteer cloud nodes (Google Drive & Dropbox) via an asynchronous microservice pipeline, and logs immutable cryptographic proofs onto the **Polygon Amoy** blockchain.

---

## 🏗️ System Architecture: The Brain & Muscle Model

CloudTransfer utilizes an event-driven microservice architecture built on **Java** and **Spring Boot**, decoupled via **RabbitMQ** for non-blocking, high-throughput asynchronous processing.

```text
+-------------------+       HTTPS / REST       +------------------------+
|   Web Client UI   | -----------------------> |     BRAIN SERVICE      |
| (Chunking & Hash) | <----------------------- | (Orchestration & Auth) |
+-------------------+                          +------------------------+
                                                           |
                                              RabbitMQ (Async Message Bus)
                                                           |
                                                           v
+-------------------+       Cloud APIs         +------------------------+
| Multi-Cloud Nodes | <----------------------- |     MUSCLE SERVICE     |
| (GDrive/Dropbox)  |                          | (ChaCha20 & Streaming) |
+-------------------+                          +------------------------+
                                                           |
                                                           v
                                               +------------------------+
                                               |  Polygon Amoy Ledger   |
                                               |  (Merkle Root Audit)   |
                                               +------------------------+
```

### 1. The Brain Service (Control Plane & Orchestration)
* **Node Discovery & Selection:** Queries **PostgreSQL** to identify active, healthy volunteer storage nodes with sufficient quota.
* **Metadata & State Management:** Tracks file transfer sessions, sender/recipient metadata, expiration policies, and chunk-to-cloud mapping.
* **Transfer Coordination:** Generates unique transfer tokens/links, handles email dispatch notifications, and exposes dynamic transfer endpoints to the frontend.

### 2. The Muscle Service (Data Plane & Cryptography)
* **Stream Processing:** Consumes chunk tasks from RabbitMQ queues to process data without exhausting system memory.
* **ChaCha20 Encryption:** Encrypts each chunk individually using a unique nonce and session key before network transit to cloud storage.
* **Multi-Cloud Dispatch:** Interfaces with **Google Drive API** and **Dropbox API** to stream primary and replica chunks across distinct volunteer accounts.

### 3. Message Broker (RabbitMQ)
* Decouples ingestion from heavy cryptographic and network I/O operations.
* Enables horizontal scaling of Muscle worker instances during high-concurrency file transfers.
* Provides retry queues and dead-letter exchanges (DLX) to guarantee fault-tolerant chunk delivery.

---

## 🔄 End-to-End Transfer Pipeline

### Phase 1: Client-Side Preparation & Ingestion
1. **User Metadata Capture:** Sender provides their name, email, recipient email(s), optional encrypted note, and transfer preferences (expiration/PIN).
2. **Deterministic Slicing:** Files are partitioned into **50 MB chunks** (`52,428,800 bytes`).
3. **Integrity Hashing:** A **SHA-256** digest is computed for every raw chunk prior to transmission.

### Phase 2: Node Allocation & Encryption
1. **Volunteer Query:** The Brain Service selects optimal storage targets across registered volunteer accounts (e.g., Primary on Google Drive, Replica on Dropbox).
2. **Cipher Execution:** The Muscle Service applies **ChaCha20** stream encryption to each chunk, producing ciphertext with a 28-byte authentication/nonce overhead.

### Phase 3: Decentralized Multi-Cloud Streaming
1. Chunks are streamed concurrently to disparate cloud storage providers.
2. Because files are split and encrypted across independent volunteer nodes, **no single cloud provider or volunteer ever possesses a complete or readable file**.

### Phase 4: Blockchain Integrity Auditing
1. All chunk SHA-256 hashes are aggregated into a **Merkle Tree**.
2. The resulting **Merkle Root** is committed to a smart contract on the **Polygon Amoy Testnet**, creating a permanent, tamper-proof audit trail.
3. Upon download/reassembly, every retrieved chunk is verified against the on-chain Merkle Root to guarantee zero corruption or tampering.

---

## 🛠️ Technology Stack

| Layer | Technologies |
| :--- | :--- |
| **Backend Core** | Java 17+, Spring Boot, Spring Web, Spring Data JPA |
| **Messaging & Async** | RabbitMQ (AMQP) |
| **Database** | PostgreSQL (Volunteer registry, chunk routing maps, session metadata) |
| **Cryptography** | ChaCha20 Stream Cipher, SHA-256, Merkle Trees |
| **Cloud Integrations** | Google Drive REST API, Dropbox SDK / API |
| **Blockchain / Web3** | Solidity, Polygon Amoy Testnet, Web3j |
| **Frontend** | HTML5, Modern CSS3, Vanilla JavaScript (Web Crypto API, Drag-and-Drop Streaming) |

---

## 🔐 Security & Privacy Guarantees

* **Zero-Knowledge Architecture:** Plaintext data is never persisted on central servers or cloud storage nodes.
* **Vendor Lock-In & Surveillance Resistance:** Distributing encrypted shards across multiple cloud ecosystems prevents any single provider from scanning, indexing, or censoring user files.
* **Cryptographic Verifiability:** Recipients can independently verify file authenticity against the Polygon ledger without trusting the relay server.
* **Ephemeral Access Control:** Transfers support automated TTL (Time-To-Live) expiration and optional recipient PIN verification.

---

## 🖥️ Ecosystem Portals

1. **Public Transfer Portal (User Facing):**
   * TransferNow-inspired interface for sending files via email or shareable link.
   * Real-time pipeline progress bar, SHA-256 chunk stream monitor, and platform architecture overview.
2. **Contributor Portal (Volunteer Nodes):**
   * Allows storage contributors to link OAuth tokens (Google Drive / Dropbox), allocate storage quotas, and monitor node health/uptime.
3. **Admin Audit Dashboard:**
   * Real-time telemetry of active RabbitMQ queues, Brain/Muscle node health, multi-cloud distribution ratios, and Polygon transaction hashes.

---

## 🚀 Project Status & Roadmap

### ✅ Completed
- [x] Microservice separation (`Brain` and `Muscle` Spring Boot services) integrated via RabbitMQ.
- [x] ChaCha20 encryption pipeline and SHA-256 chunk hashing verification.
- [x] Dynamic multi-cloud upload integration for Google Drive and Dropbox APIs.
- [x] Initial blockchain smart contract verification using test keys on Polygon Amoy.
- [x] Core HTML/JS transfer prototype with live SHA-256 calculation.

### 🚧 In Progress & Upcoming
- [ ] **Full Product Landing Page & Transfer UI:** Expand frontend to capture sender/recipient emails, custom messages, expiration settings, and full scrollable documentation.
- [ ] **2D Workflow Visualizer:** Interactive visual diagram illustrating live chunking, encryption, and multi-cloud routing.
- [ ] **Contributor & Admin Dashboards:** Dedicated UI views for volunteer OAuth onboarding and blockchain audit inspection.
- [ ] **End-to-End Load & Benchmark Testing:** Continuous multi-cloud stress testing with live API keys and concurrent transfers.
