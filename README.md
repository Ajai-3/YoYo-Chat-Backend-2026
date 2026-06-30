<div align="center">
  
  # 🚀 YoYo Chat Backend
  
  [![Tech Stack](https://img.shields.io/badge/Architecture-Microservices-blueviolet?style=for-the-badge)]()
  [![Messaging](https://img.shields.io/badge/Messaging-Real--time-ff69b4?style=for-the-badge)]()
  [![Pattern](https://img.shields.io/badge/Pattern-CQRS-informational?style=for-the-badge)]()

  **A scalable, ultra-low latency, event-driven microservices backend designed for high-performance messaging, dynamic groups, and active presence monitoring.**

  [Explore Docs](./docs) • [API Endpoint Reference](./docs/features-and-api.md) • [Database Blueprint](./docs/db-design.md)

</div>

---

## 🛠️ The Tech Stack

Our platform leverages a modern distributed systems stack engineered for speed, high availability, and horizontal scaling:

<div align="center">

| Component | Technology | Description |
| :--- | :--- | :--- |
| **Runtimes & Languages** | ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=flat-square&logo=typescript&logoColor=white) | Safe type systems and efficient asynchronous request execution. |
| **Relational Store** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white) | Secures primary write targets, authentication, and core profiles. |
| **NoSQL Store** | ![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=flat-square&logo=mongodb&logoColor=white) | Scalable message histories, conversations, and read-views. |
| **Event Bus** | ![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white) | High-speed message queue handling asynchronous CQRS replication. |
| **Caching & Pub/Sub** | ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) | Handles user session states and active user presence lists. |
| **DevOps & Infrastructure** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white) ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white) | Continuous deployment, automated scaling, and infrastructure as code. |

</div>

---

## 🗺️ System Design & Architecture

### 1. High-Level Blueprint
The complete flow of commands, events, and gateway routes across the system:

<p align="center">
  <img src="images/system-design.jpeg" alt="System Design Specs" width="85%" />
</p>

### 2. Service Micro-Architecture
How the databases and individual services interface with one another:

<p align="center">
  <img src="docs/images/tech_stack_diagram.png" alt="Microservice Architecture" width="85%" />
</p>

---

## 💡 Architecture & CQRS Mechanics

We implement **Command Query Responsibility Segregation (CQRS)** to decouple heavy write transactions from highly frequent reads.

> [!NOTE]
> All write events are pushed to PostgreSQL or MongoDB, which publish synchronization messages onto **RabbitMQ**. Background workers consume these events to populate highly denormalized read-views (e.g. `conversation_view` and `user_search_view`) instantly.

<details>
<summary><b>🔍 View Data Store & Synchronization Blueprints</b></summary>

### Storage Topology

- **Auth Service (PostgreSQL)**
  - Stores login credentials, password hashes, and signup statuses.
- **User Service (PostgreSQL)**
  - `users`: Standardized user attributes (Source of truth).
  - `user_search_view`: Denormalized dataset utilizing GIN trigram (`pg_trgm`) indexes for instant, prefix-matching search.
- **Chat Service (MongoDB)**
  - `conversations` / `conversation_members` / `messages`: Normalized collections optimized for lightning-fast command insertion.
  - `conversation_view`: Denormalized representation containing the last message payload, sender profile, and unread badges.

</details>

---

## ✨ Core Features

*   **🔒 Identity Management**: Secure registration with double-loop email verification, JWT session authentication, and self-service password recovery.
*   **💬 Real-Time Messaging**: Websocket-multiplexed text messages, status checks (Sent, Delivered, Read), and dynamic typing signals.
*   **👥 Group & Channels**: Multi-owner room operations including administration, member management, invitation flows, and roles.
*   **⚡ Ultra-Fast Search**: Instant directory search by username or display name utilizing specialized databases indexes.

---

## 🧭 Repository Blueprint

```bash
├── .github/                 # CI/CD workflows
├── api-gateway/             # Ingress router & authentication filter
├── websocket-gateway/       # Real-time WebSocket connection engine
├── services/                # Individual core microservices
│   ├── auth-service/        # Logins, registrations, credentials, and token issuer
│   ├── user-service/        # Profile updates, contact lists, and user search database
│   ├── chat-service/        # Message logging, direct channels, and group logs
│   ├── search-service/      # Elasticsearch search capabilities
│   └── email-service/       # Notification delivery and token sender
├── docs/                    # Architectural documents and design proposals
├── infra/                   # Infrastructure configurations (Terraform)
└── k8s/                     # Deployments (Kubernetes Base & Overlays)
```

---

## 🚀 Getting Started

### Local Setup
Ensure you have [Docker & Docker Compose](https://www.docker.com/products/docker-desktop) installed. Run the command below to start all databases, messaging brokers, and gateways:

```bash
docker-compose up --build
```
