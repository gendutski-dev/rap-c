# RAP-C

RAP-C is a web application built with Go and React Router, designed with a modular monolith architecture.

The project focuses on maintainability, scalability, and clean separation of responsibilities between application modules.

## Tech Stack

### Backend

- **Language:** Go
- **HTTP Router:** [Chi](https://github.com/go-chi/chi)
- **Database:** PostgreSQL
- **Database Driver:** [pgx](https://github.com/jackc/pgx)
- **SQL Code Generation:** [sqlc](https://sqlc.dev/)
- **Database Migration:** [Goose](https://github.com/pressly/goose)
- **Authentication:** JWT

### Frontend

- **Framework:** React Router

### Development Tools

- Docker
- Docker Compose
- Git

## Project Structure

```text
rap-c/
├── backend/
│   ├── cmd/
│   │   └── api/
│   ├── internal/
│   │   ├── config/
│   │   └── platform/
│   │       ├── database/
│   │       └── httpserver/
│   ├── migrations/
│   ├── sql/
│   │   └── queries/
│   ├── docs/
│   ├── go.mod
│   └── go.sum
│
├── frontend/
│
├── docker-compose.yml
├── .env.example
├── .gitignore
└── README.md
```

### Backend Directory Overview

| Directory                      | Description                            |
| ------------------------------ | -------------------------------------- |
| `cmd/api`                      | Application entry point                |
| `internal/config`              | Application configuration              |
| `internal/platform/database`   | Database connection and infrastructure |
| `internal/platform/httpserver` | HTTP server and router setup           |
| `migrations`                   | Database migration files               |
| `sql/queries`                  | SQL queries used by sqlc               |
| `docs`                         | Project documentation                  |

The backend follows a modular monolith approach, keeping application responsibilities separated while maintaining a single deployable application.

## Requirements

Make sure the following tools are installed:

- Go 1.27.4 or later
- Docker Engine
- Docker Compose

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/gendutski-dev/rap-c.git

cd rap-c
```

### 2. Configure Environment Variables

Copy the example environment file:

```bash
cp .env.example .env
```

Configure the environment variables according to your local environment.

Example:

```env
APP_ENV=development
APP_PORT=8080

DATABASE_URL=postgres://rapc:rapc_dev_password@localhost:5433/rapc_dev?sslmode=disable
```

Load environment variables into your current shell session:

```bash
set -a
source .env
set +a
```

This exports all variables defined in `.env` to the environment, making them accessible to the Go application.

**Note:**

- Run these commands from the backend directory where `.env` is located.
- You only need to load the environment variables once per terminal session.
- Never commit `.env` or expose production credentials in the repository.
- In production, configure environment variables through your deployment environment or secrets manager.

### 3. Start PostgreSQL

The development database runs using Docker Compose.

Start the PostgreSQL container:

```bash
docker compose up -d postgres
```

Check the container status:

```bash
docker compose ps
```

The PostgreSQL container uses:

| Configuration  | Value              |
| -------------- | ------------------ |
| Image          | postgres:17-alpine |
| Container      | rap-c-postgres     |
| Database       | rapc_dev           |
| Username       | rapc               |
| Password       | rapc_dev_password  |
| Container Port | 5432               |
| Host Port      | 5433               |

Port `5433` is used on the host to avoid conflicts with the existing local PostgreSQL installation.

The database data is persisted using a Docker volume.

### 4. Run Database Migrations

Make sure Goose is installed and available in your PATH.

Run migrations:

```bash
cd backend

goose -dir migrations postgres "$DATABASE_URL" up
```

Check migration status:

```bash
goose -dir migrations postgres "$DATABASE_URL" status
```

To roll back the latest migration:

```bash
goose -dir migrations postgres "$DATABASE_URL" down
```

### 5. Run the Backend

Navigate to the backend directory:

```bash
cd backend
```

Download dependencies:

```bash
go mod download
```

Run the application:

**Option 1: Load environment variables separately**

```bash
set -a
source .env
set +a

go run ./cmd/api
```

**Option 2: Load environment variables and run the application in one command**

```bash
set -a && source .env && set +a && go run ./cmd/api
```

The API server will be available at:

```text
http://localhost:8080
```

## API Health Checks

The backend provides health-check endpoints:

| Endpoint            | Description                                                |
| ------------------- | ---------------------------------------------------------- |
| `GET /health/live`  | Checks whether the application is running                  |
| `GET /health/ready` | Checks whether the application is ready to handle requests |

These endpoints can be used by monitoring systems and container orchestration platforms.

## Development

### Format Code

```bash
cd backend

go fmt ./...
```

### Run Tests

```bash
go test ./...
```

### Static Analysis

```bash
go vet ./...
```

### Tidy Dependencies

```bash
go mod tidy
```

## Database Development

Database schema changes should be managed through Goose migrations.

Create a new migration:

```bash
goose -dir migrations create create_users sql
```

Keep SQL queries inside:

```text
backend/sql/queries/
```

Use sqlc to generate type-safe Go database code based on SQL queries and schema definitions.

## Production Deployment

Development and production environments should use separate configurations.

For production:

- Use a managed PostgreSQL instance or a properly configured PostgreSQL server.
- Store database credentials and secrets in environment variables or a dedicated secrets manager.
- Never use development credentials in production.
- Enable appropriate PostgreSQL SSL/TLS settings.
- Configure application logging and monitoring.
- Build and deploy the Go backend as a production binary.

The production database should not rely on development credentials or the local Docker Compose configuration.

## License

This project is currently under development.
