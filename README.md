# YoYo Chat Backend

YoYo Chat Backend is a modern, event-driven microservices architecture designed for low-latency real-time messaging, scalable group communication, and secure account management. It leverages a CQRS (Command Query Responsibility Segregation) pattern with asynchronous event synchronization to maintain high performance at scale.

## Tech Stack & System Architecture

This project is built using a modern, distributed microservices stack designed for high throughput, real-time messaging, and comprehensive observability.

### Languages & Runtimes
* **Go** ![Go](https://img.shields.io/badge/-Go-00ADD8?style=flat-square&logo=go&logoColor=white) - Used for core high-performance services like gateways and message handlers.
* **Node.js** & **TypeScript** ![Node.js](https://img.shields.io/badge/-Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![TypeScript](https://img.shields.io/badge/-TypeScript-007ACC?style=flat-square&logo=typescript&logoColor=white) - Used for business logic services.

### Storage & Search
* **PostgreSQL** ![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white) - Stores credentials, session data, and normalized core profile tables.
* **MongoDB** ![MongoDB](https://img.shields.io/badge/-MongoDB-4EA94B?style=flat-square&logo=mongodb&logoColor=white) - Stores chat histories, channels, and conversation collections.
* **Elasticsearch** ![Elasticsearch](https://img.shields.io/badge/-Elasticsearch-005571?style=flat-square&logo=elasticsearch&logoColor=white) - Handles high-performance search across messages, chats, and directory users.

### Middleware & Real-Time
* **RabbitMQ** ![RabbitMQ](https://img.shields.io/badge/-RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white) - Acts as the event bus for async CQRS synchronization.
* **Redis** ![Redis](https://img.shields.io/badge/-Redis-DC382D?style=flat-square&logo=redis&logoColor=white) - Used for fast caching, state management, and active user presence tracking.
* **WebSockets** ![WebSockets](https://img.shields.io/badge/-WebSockets-010101?style=flat-square&logo=socketdotio&logoColor=white) - Full-duplex connection channel for instant messaging features.

### Observability & Monitoring
* **Grafana** ![Grafana](https://img.shields.io/badge/-Grafana-F46800?style=flat-square&logo=grafana&logoColor=white) - Visualization dashboard for metrics, logs, and alerts.
* **Grafana Loki** ![Loki](https://img.shields.io/badge/-Loki-F46800?style=flat-square&logo=grafana&logoColor=white) - Scalable, multi-tenant log aggregation system.

### DevOps & Infrastructure
* **Docker** & **Docker Compose** ![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white) - Simplified multi-container local execution environment.
* **Kubernetes** ![Kubernetes](https://img.shields.io/badge/-Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white) - Container orchestration with base and overlays configurations.
* **Terraform** ![Terraform](https://img.shields.io/badge/-Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white) - Infrastructure as Code for infrastructure provisioning.

---

## System Design

The visual blueprint representing user interactions, gateways, microservice boundaries, database splits, and message queue connections:

![System Design Diagram](images/system-design.jpeg)

---

## Architecture & CQRS Mechanics

We implement Command Query Responsibility Segregation (CQRS) to separate heavy write transactions from highly frequent reads.

All write events are pushed to PostgreSQL or MongoDB, which publish synchronization messages onto RabbitMQ. Background workers consume these events to populate highly denormalized read-views (such as conversation_view and user_search_view) instantly.

### Storage Topology

#### Auth Service (PostgreSQL)
Stores login credentials, password hashes, and signup statuses.

#### User Service (PostgreSQL)
* **users**: Standardized user attributes (Source of truth).
* **user_search_view**: Denormalized dataset utilizing GIN trigram (`pg_trgm`) indexes for instant, prefix-matching search.

#### Chat Service (MongoDB)
* **conversations**, **conversation_members**, and **messages**: Normalized collections optimized for lightning-fast command insertion.
* **conversation_view**: Denormalized representation containing the last message payload, sender profile, and unread badges.

---

## Core Features

* **Identity Management**: Secure registration with double-loop email verification, JWT session authentication, and self-service password recovery.
* **Real-Time Messaging**: Websocket-multiplexed text messages, status checks (Sent, Delivered, Read), and dynamic typing signals.
* **Group & Channels**: Multi-owner room operations including administration, member management, invitation flows, and roles.
* **Ultra-Fast Search**: Instant directory search by username or display name utilizing specialized databases indexes.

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
