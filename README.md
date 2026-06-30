# YoYo Chat Backend

YoYo Chat Backend is a modern, event-driven microservices architecture designed for low-latency real-time messaging, scalable group communication, and secure account management. It leverages a CQRS (Command Query Responsibility Segregation) pattern with asynchronous event synchronization to maintain high performance at scale.

---

## Tech Stack & System Architecture

This project is built using a modern, distributed microservices stack designed for high throughput, real-time messaging, and comprehensive observability.

### Languages & Runtimes
- <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/go/go-original.svg" width="20" height="20" align="absbottom" /> **Go** - Used for core high-performance services like gateways and message handlers.
- <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/nodejs/nodejs-original.svg" width="20" height="20" align="absbottom" /> **Node.js** & <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/typescript/typescript-original.svg" width="20" height="20" align="absbottom" /> **TypeScript** - Used for business logic services.

### Storage & Search
- <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/postgresql/postgresql-original.svg" width="20" height="20" align="absbottom" /> **PostgreSQL** - Stores credentials, session data, and normalized core profile tables.
- <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/mongodb/mongodb-original.svg" width="20" height="20" align="absbottom" /> **MongoDB** - Stores chat histories, channels, and conversation collections.
- <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/elasticsearch/elasticsearch-original.svg" width="20" height="20" align="absbottom" /> **Elasticsearch** - Handles high-performance search across messages, chats, and directory users.

### Middleware & Real-Time
- <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/rabbitmq/rabbitmq-original.svg" width="20" height="20" align="absbottom" /> **RabbitMQ** - Acts as the event bus for async CQRS synchronization.
- <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/redis/redis-original.svg" width="20" height="20" align="absbottom" /> **Redis** - Used for fast caching, state management, and active user presence tracking.
- <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/socketio/socketio-original.svg" width="20" height="20" align="absbottom" /> **WebSockets** - Full-duplex connection channel for instant messaging features.

### Observability & Monitoring
- <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/grafana/grafana-original.svg" width="20" height="20" align="absbottom" /> **Grafana** - Visualization dashboard for metrics, logs, and alerts.
- <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/grafana/grafana-original.svg" width="20" height="20" align="absbottom" /> **Grafana Loki** - Scalable, multi-tenant log aggregation system.

### DevOps & Infrastructure
- <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/docker/docker-original.svg" width="20" height="20" align="absbottom" /> **Docker** & **Docker Compose** - Simplified multi-container local execution environment.
- <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/kubernetes/kubernetes-plain.svg" width="20" height="20" align="absbottom" /> **Kubernetes** - Container orchestration with base and overlays configurations.
- <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/terraform/terraform-original.svg" width="20" height="20" align="absbottom" /> **Terraform** - Infrastructure as Code for infrastructure provisioning.

---

## System Design

The visual blueprint representing user interactions, gateways, microservice boundaries, database splits, and message queue connections:

<p align="center">
  <img src="images/system-design.jpeg" alt="System Design Diagram" width="85%" />
</p>

---

## Architecture & CQRS Mechanics

We implement Command Query Responsibility Segregation (CQRS) to separate heavy write transactions from highly frequent reads.

All write events are pushed to PostgreSQL or MongoDB, which publish synchronization messages onto RabbitMQ. Background workers consume these events to populate highly denormalized read-views (such as conversation_view and user_search_view) instantly.

### Storage Topology

- **Auth Service (PostgreSQL)**
  - Stores login credentials, password hashes, and signup statuses.
- **User Service (PostgreSQL)**
  - users: Standardized user attributes (Source of truth).
  - user_search_view: Denormalized dataset utilizing GIN trigram (pg_trgm) indexes for instant, prefix-matching search.
- **Chat Service (MongoDB)**
  - conversations / conversation_members / messages: Normalized collections optimized for lightning-fast command insertion.
  - conversation_view: Denormalized representation containing the last message payload, sender profile, and unread badges.

---

## Core Features

- **Identity Management**: Secure registration with double-loop email verification, JWT session authentication, and self-service password recovery.
- **Real-Time Messaging**: Websocket-multiplexed text messages, status checks (Sent, Delivered, Read), and dynamic typing signals.
- **Group & Channels**: Multi-owner room operations including administration, member management, invitation flows, and roles.
- **Ultra-Fast Search**: Instant directory search by username or display name utilizing specialized databases indexes.

---

## Repository Blueprint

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

## Getting Started

### Local Setup
Ensure you have Docker & Docker Compose installed. Run the command below to start all databases, messaging brokers, and gateways:

```bash
docker-compose up --build
```
