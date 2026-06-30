# YoYo Chat Backend

YoYo Chat Backend is a modern, event-driven microservices architecture designed for low-latency real-time messaging, scalable group communication, and secure account management. It leverages a CQRS (Command Query Responsibility Segregation) pattern with asynchronous event synchronization to maintain high performance at scale.

---

## 🛠️ Tech Stack & Technologies Used

We utilize a modern, production-ready stack designed for microservice interoperability and high-throughput real-time communication:

### Languages & Runtimes
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)

### Databases & Cache
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)

### Message Broker & Real-Time
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white)
![WebSockets](https://img.shields.io/badge/WebSockets-010101?style=for-the-badge&logo=socketdotio&logoColor=white)

### Devops & Infrastructure
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)

---

## 🎨 System Design & Architecture

Here is the high-level system design diagram representing the overall service connections, message flows, and CQRS synchronization:

### System Design Spec
![System Design](images/system-design.jpeg)

### Microservices Tech Stack Architecture
![YoYo Chat Architecture Details](docs/images/tech_stack_diagram.png)

---

## 📑 Architecture Overview & CQRS

This project separates read queries from write operations using **CQRS**. Write databases are normalized to guarantee consistency, while read databases serve pre-constructed, flat JSON schemas for near-zero query times.

### Service Database Blueprint

| Service | Store | Tables / Collections | Purpose |
| :--- | :--- | :--- | :--- |
| **Auth Service** | PostgreSQL | `auth` | Stores encrypted passwords, credentials, and verification status. |
| **User Service (Write)** | PostgreSQL | `users` | Normalized profiles containing usernames, display names, and avatars. |
| **User Service (Read)** | PostgreSQL | `user_search_view` | Denormalized view with trigram indexes for instantaneous user lookups. |
| **Chat Service (Write)** | MongoDB | `conversations`, `conversation_members`, `messages` | Write-optimized, relational-document-based messaging records. |
| **Chat Service (Read)** | MongoDB | `conversation_view` | Pre-computed lists of channels, last-message previews, and unread counts. |

---

## ⚡ Application Features

### 🔐 Auth Service
- **Authentication & Registration**: Custom credential-based signup with validation.
- **Stateless Session Control**: Decoupled JWT generation and validation at the Gateway.
- **Recovery & Verification**: Automated account verification links, forgot password OTPs, and password rotation.

### 👤 User & Contacts Service
- **Dynamic Search**: Instant profile queries using trigram indices.
- **Relationships**: Simple buddy lists and contact additions/removals.
- **Safety**: Fully integrated user blocking/unblocking.

### 💬 Conversations & Groups Service
- **Direct Messaging**: One-on-one private threads.
- **Channels**: Multi-member group creation, updates, and role/membership modifications.
- **Admin System**: Promote/demote mechanics to easily manage room hierarchies.

### ✉️ Messaging Service
- **Rich Message Schema**: Text messages, image uploads, and generic attachments.
- **State Notifications**: Active presence indicators and live typing indicators via WebSockets.
- **Delivery Receipts**: Message status lifecycle (`Sent` -> `Delivered` -> `Read`).
- **Replies & History**: Direct threaded replies (`replyTo`) and paginated message loads.

---

## 🧭 Project Layout

```bash
├── .github/                 # CI/CD pipelines (GitHub Actions)
├── api-gateway/             # Main HTTP entrance, rate-limiter, and Router
├── websocket-gateway/       # Real-time WebSocket multiplexer
├── services/                # Backend microservices
│   ├── auth-service/        # Handlers for credentials, auth logs, JWTs
│   ├── user-service/        # profile settings, contact links, search views
│   ├── chat-service/        # Main message logs, room allocations
│   ├── search-service/      # Elasticsearch search capabilities
│   └── email-service/       # Notification routing and email dispatchers
├── docs/                    # Architecture documents, API checklists, DB schemas
├── infra/                   # Terraform environments (dev, prod)
└── k8s/                     # Kubernetes resource manifests (base, overlays)
```

---

## 🚀 Run the Project Locally

### Prerequisites
- [Docker & Docker Compose](https://www.docker.com/products/docker-desktop)
- Node.js & npm (for microservices development)

### Launch Infrastructure
Launch all data stores, queues, gateways, and services with a single command:

```bash
docker-compose up --build
```
