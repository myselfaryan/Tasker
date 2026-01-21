# Tasker (Chronix) - Local Development Setup

A production-grade task management application built with Go, React, PostgreSQL, Redis, and S3.

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         Monorepo (Turborepo)                     │
├─────────────────────────────────────────────────────────────────┤
│  apps/                                                           │
│  ├── backend/        → Go REST API (Echo framework)             │
│  └── frontend/       → React + TypeScript SPA (Vite)            │
├─────────────────────────────────────────────────────────────────┤
│  packages/                                                       │
│  ├── openapi/        → Shared API contracts                     │
│  ├── zod/            → Shared validation schemas                │
│  └── emails/         → Email templates (Resend)                 │
└─────────────────────────────────────────────────────────────────┘
```

## 📋 Prerequisites

- **Docker & Docker Compose** - For running PostgreSQL, Redis, and MinIO
- **Go 1.22+** - For the backend
- **Bun** - For the frontend (alternatively Node.js 20+)
- **Clerk Account** - For authentication (free tier available)

## 🚀 Quick Start

### 1. Start Infrastructure

```bash
# From the project root
docker-compose up -d
```

This starts:
- **PostgreSQL** on port `5434`
- **Redis** on port `6380`
- **MinIO** (S3-compatible) on ports `9000` (API) and `9001` (Console)

### 2. Setup Backend

```bash
cd apps/backend

# Copy environment file
cp .env.sample .env

# Edit .env and add your Clerk secret key (from https://dashboard.clerk.com)
# TASKER_AUTH.SECRET_KEY="sk_test_..."

# Install Go dependencies
go mod download

# Run database migrations
go run github.com/jackc/tern/v2@latest migrate \
  -m ./internal/database/migrations \
  --conn-string "postgres://postgres:postgres@localhost:5434/tasker?sslmode=disable"

# Start the backend server
go run ./cmd/tasker
```

Backend will be available at: `http://localhost:8080`

### 3. Setup Frontend

```bash
cd apps/frontend

# Create environment file
cp .env.local.example .env.local

# Edit .env.local and add your Clerk publishable key (from https://dashboard.clerk.com)
# VITE_CLERK_PUBLISHABLE_KEY=pk_test_...

# Install dependencies (from root directory)
cd ../..
bun install

# Build shared packages
bun run build --filter=@tasker/zod
bun run build --filter=@tasker/openapi

# Start frontend dev server
cd apps/frontend
bun run dev
```

Frontend will be available at: `http://localhost:3000`

## 🔑 Clerk Setup (Required)

1. Go to [Clerk Dashboard](https://dashboard.clerk.com)
2. Create a new application
3. Get your API keys:
   - **Publishable Key** (starts with `pk_test_`) → Frontend `.env.local`
   - **Secret Key** (starts with `sk_test_`) → Backend `.env`
4. Configure allowed redirect URLs in Clerk:
   - `http://localhost:3000/*`

## 🛠️ Services & Ports

| Service    | Port | Description                      |
|------------|------|----------------------------------|
| Frontend   | 3000 | React SPA                        |
| Backend    | 8080 | Go REST API                      |
| PostgreSQL | 5434 | Database                         |
| Redis      | 6380 | Cache & Job Queue                |
| MinIO API  | 9000 | S3-compatible file storage       |
| MinIO Console | 9001 | MinIO web dashboard (minioadmin/minioadmin) |

## 📁 Environment Variables

### Backend (`apps/backend/.env`)

```env
# Core
TASKER_PRIMARY.ENV="local"
TASKER_SERVER.PORT="8080"
TASKER_SERVER.CORS_ALLOWED_ORIGINS="http://localhost:3000"

# Database
TASKER_DATABASE.HOST="localhost"
TASKER_DATABASE.PORT="5434"
TASKER_DATABASE.USER="postgres"
TASKER_DATABASE.PASSWORD="postgres"
TASKER_DATABASE.NAME="tasker"

# Auth (Get from Clerk Dashboard)
TASKER_AUTH.SECRET_KEY="sk_test_..."

# Redis
TASKER_REDIS.ADDRESS="localhost:6380"

# S3/MinIO
TASKER_AWS.ACCESS_KEY_ID="minioadmin"
TASKER_AWS.SECRET_ACCESS_KEY="minioadmin"
TASKER_AWS.UPLOAD_BUCKET="tasker-bucket"
TASKER_AWS.ENDPOINT_URL="http://localhost:9000"
```

### Frontend (`apps/frontend/.env.local`)

```env
VITE_CLERK_PUBLISHABLE_KEY=pk_test_...
VITE_API_URL=http://localhost:8080
VITE_ENV=local
```

## 🧪 Verify Setup

```bash
# Check backend health
curl http://localhost:8080/status

# Expected response:
# {"status":"healthy","checks":{"database":{"status":"healthy"},"redis":{"status":"healthy"}}}
```

## 📝 Common Commands

```bash
# Start all services
docker-compose up -d

# Stop all services
docker-compose down

# View logs
docker-compose logs -f

# Run backend
cd apps/backend && go run ./cmd/tasker

# Run frontend
cd apps/frontend && bun run dev

# Run entire monorepo in dev mode (after setup)
bun run dev
```

## 🐛 Troubleshooting

### Port conflicts
If ports 5432 or 6379 are in use, the docker-compose uses 5434 and 6380 instead.

### Clerk errors
Make sure both frontend and backend have matching Clerk credentials from the same application.

### Database connection issues
```bash
# Check if PostgreSQL is running
docker ps | grep tasker-postgres

# Test connection
psql "postgres://postgres:postgres@localhost:5434/tasker?sslmode=disable"
```

### Reset everything
```bash
docker-compose down -v  # Removes volumes too
docker-compose up -d
# Then run migrations again
```

## 📚 Tech Stack

- **Backend**: Go, Echo, PostgreSQL, Redis, AWS S3
- **Frontend**: React 19, TypeScript, Vite, TailwindCSS, React Query
- **Auth**: Clerk
- **Infra**: Docker, Turborepo, Bun