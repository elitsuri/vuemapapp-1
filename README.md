# vuemapapp

> VueMapApp: Interactive map application with custom markers and route planning

## ✨ Features
- JWT authentication with access + refresh tokens
- Role-based access control (admin/user)
- Full CRUD with pagination, search, and filtering
- Premium responsive UI with dark/light mode
- Real-time validation and error handling
- Docker Compose for one-command startup
- Comprehensive README with API documentation
- Database migrations with Alembic/Flyway

## 🧰 Tech Stack
Vue.js, TypeScript, NestJS, PostgreSQL, Pinia

## 🏗️ Architecture
Three-tier architecture: Vue.js, TypeScript backend, React/TypeScript frontend, PostgreSQL database. Containerized with Docker.

## 🚀 Quick Start

### Prerequisites
- Docker & Docker Compose
- SQLite / PostgreSQL

### Setup

```bash
# Clone the repository
git clone https://github.com/elitsuri/vuemapapp
cd vuemapapp

# Copy environment variables
cp .env.example .env
```

### Run

```bash
docker compose up --build
```
