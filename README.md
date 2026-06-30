# YoYo Chat Backend

YoYo Chat Backend is a modern, event-driven microservices architecture designed for real-time messaging, scalable group communication, and low-latency interaction. Built with a separation of concerns (CQRS pattern) to ensure independent scalability of reads and writes.

---

## 🏗️ Architecture & Tech Stack

![YoYo Chat Architecture](docs/images/tech_stack_diagram.png)

### Technologies Used

- **Runtime & Languages**: Node.js / TypeScript (or Go/Python depending on microservice implementations)
- **Primary Databases**:
  - **PostgreSQL**: Relational database securing Auth credentials and primary User models.
  - **MongoDB**: High-throughput document database storing Conversations, Message histories, and denormalized read-views.
- **Message Broker**:
  - **RabbitMQ**: Asynchronous message bus facilitating event-driven CQRS syncing across services.
- **Real-Time Layer**:
  - **WebSockets**: Handled by a dedicated Socket Gateway for instant typing indicators, delivery statuses, and active presence.
- **Infrastructure & Deployment**:
  - **Docker & Docker Compose**: Unified local development environments.
  - **Kubernetes (k8s)**: Container orchestration with base and overlay configurations for production.
  - **Terraform (IAC)**: Declarative infrastructure management.

---

## 📑 System Design & CQRS

This project employs a **CQRS (Command Query Responsibility Segregation)** pattern to keep write operations normalized and clean, while serving fast, pre-joined (denormalized) read-views to the client.

```
[ Client ] ──(REST/WS)──> [ API / WebSocket Gateways ]
                                 │
                   ┌─────────────┴─────────────┐
                   ▼                           ▼
            [ Write Service ]            [ Read Service ]
            (Normalize Writes)           (Denormalized Views)
                   │                           ▲
             (Postgres/Mongo)                  │
                   │                           │
                   ▼                           │
             [ Pub Event ] ──> [ RabbitMQ ] ───┘
```

### Database Mapping

| Service | Store | Tables / Collections | Role / Details |
| :--- | :--- | :--- | :--- |
| **Auth Service** | PostgreSQL | `auth` | Stores encrypted passwords, linked to User IDs |
| **User Service (Write)** | PostgreSQL | `users` | Single source of truth for profiles (normalized) |
| **User Service (Read)** | PostgreSQL | `user_search_view` | Denormalized view with trigram indexes for fast user lookup |
| **Chat Service (Write)** | MongoDB | `conversations`, `conversation_members`, `messages` | Write-optimized normalized collections |
| **Chat Service (Read)** | MongoDB | `conversation_view` | Rebuilt on events to serve direct/group previews |

---

## ⚡ Core Features

### 🔐 Authentication
- **Secure Signup & Login**: Username/Email login backed by bcrypt/argon2 hashing.
- **JWT Authentication**: Stateless token-based security via Gateway routing.
- **Verification Flows**: Email confirmation tokens, OTPs, and password recovery.

### 💬 Messaging & Real-Time
- **Rich Conversations**: Support for text, images, and attachments.
- **Real-Time Indicators**: Dynamic typing indicators, presence, and instant push updates.
- **Receipt Tracking**: `Sent` ➜ `Delivered` ➜ `Read` statuses per participant.
- **Interactive Chat**: Threaded message replies (`replyTo`) and soft-deletes (`deletedAt`).
- **Scalable Pagination**: Cursor-based history loading to handle large message feeds.

### 👥 Channels & Groups
- **Direct Messaging**: Simple one-to-one chats.
- **Advanced Groups**: Group creation, member lists, invites, promotions to admins, and demotions.

---

## 🧭 Project Structure

```bash
├── .github/                 # CI/CD deployment pipelines
├── api-gateway/             # Ingress API routing & rate-limiting gateway
├── websocket-gateway/       # Real-time WebSocket connection manager
├── services/                # Individual core microservices
│   ├── auth-service/        # Handles registration, login, JWT validation
│   ├── user-service/        # Profile updates, contact lists, user search
│   ├── chat-service/        # Direct & group messaging engine
│   ├── search-service/      # Elasticsearch-driven deep message searches
│   └── email-service/       # System email and notification broadcaster
├── docs/                    # API Specs, Database designs, Architecture guides
├── infra/                   # Terraform IaC files
└── k8s/                     # Kubernetes manifest files (base, overlays)
```

---

## 🚀 Getting Started

### Prerequisites
- [Docker & Docker Compose](https://www.docker.com/products/docker-desktop)
- Node.js / Go (depending on local runner requirements)

### Running Locally
To launch the entire platform infrastructure (databases, brokers, cache) and services:

```bash
docker-compose up --build
```
