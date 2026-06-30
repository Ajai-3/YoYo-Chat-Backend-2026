# YoYo Chat Backend

YoYo Chat Backend is an event-driven microservices ecosystem engineered for ultra-low latency real-time messaging, secure user profile management, and scalable group channel operations. The system leverages independent services communicating via REST APIs and WebSockets, coordinated through a robust message broker.

Built on a Command Query Responsibility Segregation (CQRS) architecture, the backend cleanly separates high-throughput database writes from low-latency reads. This ensures that heavy messaging operations and real-time typing indicators do not bottleneck user search or profile lookups.

Designed for enterprise-grade observability and seamless deployments, the infrastructure is containerized with Docker and orchestrated using Kubernetes. Centralized logging and metrics dashboards are integrated natively using Grafana and Grafana Loki for real-time monitoring.

![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-4EA94B?style=for-the-badge&logo=mongodb&logoColor=white) ![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?style=for-the-badge&logo=elasticsearch&logoColor=white) ![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=for-the-badge&logo=rabbitmq&logoColor=white) ![Socket.io](https://img.shields.io/badge/Socket.io-010101?style=for-the-badge&logo=socketdotio&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white) ![Winston](https://img.shields.io/badge/Winston-555555?style=for-the-badge) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white) ![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)

---

## Tech Stack

* **Backend Core**: Go, Node.js, TypeScript
* **Data Storage & Search**: PostgreSQL, MongoDB, Elasticsearch, Redis
* **Message Broker & Real-Time**: RabbitMQ, WebSockets
* **Observability & Monitoring**: Grafana, Grafana Loki, Winston (Node.js logging)
* **DevOps & Infrastructure**: Docker, Docker Compose, Kubernetes, Terraform

---

## System Design

The visual blueprint representing user interactions, gateways, microservice boundaries, database splits, and message queue connections:

![System Design Diagram](docs/images/system-design.jpeg)

---

## Microservices Breakdown

The architecture is divided into specialized, decoupled services communicating via REST APIs and RabbitMQ events:

### Gateway Layer
* **API Gateway** - The entry point for all client REST requests. Manages API routing, rate limiting, and centralized JWT token verification.
* **WebSocket Gateway** - Manages full-duplex socket connections for real-time delivery events, user typing indicators, and live presence status.

### Core Services
* **Auth Service** - Manages user signup, credentials validation, password hashing, and session/token generation.
* **User Service** - Handles profile configuration, contact book management, and user relationships (blocking/unblocking).
* **Chat Service** - Oversees direct conversations and group chats, messaging logic, and channel membership controls.
* **Search Service** - Performs fast full-text searching across messages, rooms, and users via Elasticsearch indexes.
* **Email Service** - Handles asynchronous dispatches of verification emails, password recovery links, and notifications.

---

## Core Features

### Authentication
* **Register**: Create new account using email, username, display name, and password.
* **Verification**: Account verification via secure tokens sent to email.
* **Credentials Validation**: Secure password hashing with support for email/username identifiers at login.
* **Password Management**: Full password change, token-based reset triggers, and OTP retrieval flows.
* **Session Management**: JWT token issuance at the API gateway and secure session invalidation.

### User & Contacts
* **Profiles**: Retrieve own profile and update display name or avatar metadata.
* **Directory Search**: Instant lookup of users via username or display name.
* **Contact Book**: Manage relations by adding or removing contacts.
* **Access Control**: Block or unblock users to restrict communication.
* **Account Control**: Account deactivation and suspension/deletion statuses.

### Conversations (Direct Messaging)
* **Direct Channels**: Initialize secure direct messaging channels between two users.
* **Activity Previews**: Fetch conversation lists displaying last message preview, sender, and timestamp.
* **Archiving & Deleting**: Leave or delete active direct conversations.

### Groups & Channels
* **Group Management**: Create new group channels and rename active channels.
* **Membership**: Add members to group, remove members, or leave the group.
* **Access Controls**: View complete membership lists, promote members to admin, or demote admins back to member.
* **Group Termination**: Restrict group deletion capabilities to authorized group creators/admins.

### Messaging & Real-Time Flow
* **Message Delivery**: Send plain-text messages or upload image/file attachments.
* **Threaded Replies**: Reply to specific messages via references.
* **Message Statuses**: Track messaging state from sent, to delivered, to read.
* **Lifecycle Controls**: Edit message content or soft-delete messages.
* **Real-Time Notifications**: Multi-device typing indicators, presence tracking, and new message alerts over WebSockets.
* **Pagination**: Cursor-based database paging to load message histories efficiently.

### Observability & Search
* **Indexed Queries**: Full-text search of messages and chats utilizing Elasticsearch.
* **Observability Dashboard**: Metric and log visualizations through Grafana and Grafana Loki.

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

### Prerequisites
Before running the services, ensure you have the following installed on your machine:
* [Docker & Docker Compose](https://www.docker.com/products/docker-desktop)
* [Node.js](https://nodejs.org/) (version 18+ recommended)
* [Go](https://go.dev/) (version 1.20+ recommended)

### Running Infrastructure & Services
1. Clone the repository and navigate to the project root.
2. Build and start all data stores, gateways, and backend services:
   ```bash
   docker-compose up --build
   ```
3. Use `docker-compose down` to stop the running services.
