# CachePulse 3

> A high-performance service cache manager with metrics, auto-scaling, and failover

## ✨ Features
- User authentication with JWT
- CRUD operations for main resources
- RESTful API with proper status codes
- Database migrations and seed data
- Docker containerization

## 🧰 Tech Stack
Go, Redis, MySQL, REST API

## 🏗️ Architecture
Backend service with Go, frontend user interface, and database persistence

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/cachepulse-3
cd cachepulse-3

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
