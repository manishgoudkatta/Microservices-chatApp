# 🚀 Real-Time Chat App (Next.js + Express + Microservices)

A full-featured **real-time chat application** built using **Next.js, Express.js, MongoDB, RabbitMQ, Redis, Socket.IO**, and deployed on **AWS**. The project follows a **microservices architecture** and uses **npm** as the package manager.

---

## 📚 Table of Contents

- [About](#about)
- [Architecture Overview](#architecture-overview)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Repo structure](#repo-structure)
  - [Installation](#installation)
- [Environment Variables](#environment-variables)
- [RabbitMQ Setup](#rabbitmq-setup)
- [Running Services (development)](#running-services-development)
- [API Endpoints (example)](#api-endpoints-example)
- [Socket.IO Events (example)](#socketio-events-example)
- [Redis Usage](#redis-usage)
- [Testing](#testing)
- [Deployment](#deployment)
- [Logging & Monitoring](#logging--monitoring)
- [Contributing](#contributing)
- [License](#license)

---

## 🧩 About <a name="about"></a>

This project is a **real-time messaging platform** that enables one-on-one chats with support for text and image messages. It demonstrates a microservice design with event-driven communication via **RabbitMQ** and real-time delivery via **Socket.IO**. MongoDB stores persistent data, Redis is used for caching and ephemeral data (presence, sockets), and services are intended to be deployed on AWS for production.

---

## 🏗 Architecture Overview <a name="architecture-overview"></a>

```
Next.js (Frontend)
       │
       ▼
 ┌──────────────┬──────────────┬──────────────┐
 │ Auth Service │ Chat Service │ User Service │
 └──────────────┴──────────────┴──────────────┘
       │
    RabbitMQ (Event Bus)
       │
    Redis (Caching / PubSub)
       │
    MongoDB (Database)
```

- **Frontend (Next.js)**: UI, authentication, client-side socket connection.
- **Auth Service**: user registration/login, JWT issuance/refresh.
- **User Service**: user profile, contact lists, search.
- **Chat Service**: message persistence, message retrieval, integrations with Socket.IO and RabbitMQ.
- **RabbitMQ**: event bus for notifications, message-delivery events, analytics events, and inter-service commands.
- **Redis**: session store, presence (which user is online), socketId mapping, and fast cache for recent messages.
- **MongoDB**: primary datastore for users, chats, messages, and metadata.

---

## 🧰 Tech Stack <a name="tech-stack"></a>

- **Frontend:** Next.js (React)
- **Backend / Gateway:** Express.js (Node.js)
- **Services:** Node.js + Express microservices
- **Database:** MongoDB (can use MongoDB Atlas)
- **Message Broker:** RabbitMQ
- **Cache / PubSub:** Redis (ElastiCache in AWS)
- **Realtime:** Socket.IO
- **Storage (images):** AWS S3 (or similar)
- **CI / CD:** GitHub Actions (suggested)
- **Deployment:** AWS (EC2, ECS, or EKS), S3, Load Balancer, Route53
- **Package Manager:** npm

---

## ⚙️ Getting Started <a name="getting-started"></a>

Follow these steps to get a local development environment running.



Make sure you have installed:


### 📁 Repo structure <a name="repo-structure"></a>

A recommended monorepo layout (adjust to your project):

```
/repo-root
  /services
    /auth-service
    /chat-service
    /user-service
  /gateway                 # express gateway / api
  /frontend                # next.js app
    
  README.md
```

### 🛠 Installation <a name="installation"></a>

Clone the repo and install root dependencies where needed.

```bash
git clone https://github.com/yourusername/realtime-chat-app.git

```

Install dependencies for each service and frontend. Example for each package.json folder:

```bash
# in frontend
cd frontend
npm install

# in gateway
cd ../gateway
npm install

# in services/auth-service
cd ../services/auth-service
npm install

# repeat for other services...
```

> Tip: use terminal tabs or a process manager (tmux) to run multiple services concurrently.

---


cd ../services/chat-service
npm run dev

# In auth service
cd ../services/auth-service
npm run dev


## 🔌 API Endpoints (example) <a name="api-endpoints-example"></a>

> These are example routes — adapt to your implementation.

### Auth Service
- `POST /api/v1/auth/register` — Register user
- `POST /api/v1/auth/login` — Login (returns JWT)
- `POST /api/v1/auth/refresh` — Refresh token

### User Service
- `GET /api/v1/users/:id` — Get user profile
- `GET /api/v1/users/search?q=...` — Search users

### Chat Service
- `GET /api/v1/chat/all` — Get chat list
- `POST /api/v1/chat/new` — Start new chat
- `GET /api/v1/chat/message/:chatId` — Fetch messages
- `POST /api/v1/chat/message` — Send a message (multipart/form-data)
- `POST /api/v1/chat/seen` — Mark messages as seen

---

## 🔊 Socket.IO Events (example) <a name="socketio-events-example"></a>

Client emits / server listens:
- `connect` — Socket connect
- `join` — join chat room (payload: `{ chatId, userId }`)
- `typing` — typing indicator
- `sendMessage` — send message (payload: `{ chatId, text, imageUrl? }`)


---

## 🧾 License <a name="license"></a>

This project is licensed under the MIT License. See the [LICENSE](./LICENSE) file for details.
