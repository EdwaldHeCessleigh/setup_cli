# GymSales Project - Claude Context

This file contains important project configuration and setup information for Claude to reference when working on this project.

## Project Structure

```
gymsales/
├── gymsales_frontend/    # Angular 19 + TailwindCSS frontend
├── gymsales_backend/     # .NET 10 Web API backend
├── PRD.md                # Product Requirements Document
├── rd.md                 # Project requirements summary
└── claude.md             # This file
```

## Local Development Ports

| Service | Port | Notes |
|---------|------|-------|
| **Frontend** | 4201 | Angular dev server |
| **Backend API** | 5000 | .NET Web API |
| **PostgreSQL** | 5436 | Docker container (internal 5432 mapped to 5436) |
| **pgAdmin** | 5051 | Database management UI |
| **Redis** | 6380 | Cache (optional for local dev) |

## Database Configuration

### PostgreSQL (Docker)

**Container Name:** `gymsales-postgres`

**Connection Details:**
- Host: `localhost`
- Port: `5436`
- Database: `gymsales`
- Username: `postgres`
- Password: `postgres_dev_password`

**Connection String (.NET):**
```
Host=localhost;Port=5436;Database=gymsales;Username=postgres;Password=postgres_dev_password
```

### Starting the Database

```bash
# Navigate to project root
cd /Users/edwaldhe/Documents/project/gymsales

# Start PostgreSQL container
docker-compose up -d postgres

# Or start all services
docker-compose up -d
```

## Frontend Commands

```bash
# Navigate to frontend
cd gymsales_frontend

# Install dependencies
npm install

# Start dev server on port 4201
npm start
# or
ng serve --port 4201

# Build for production
npm run build
```

## Backend Commands

```bash
# Navigate to backend
cd gymsales_backend

# Restore packages
dotnet restore

# Run the API
dotnet run

# Run with watch mode
dotnet watch run
```

## Technology Stack

- **Frontend:** Angular 19, TailwindCSS, ngx-quill
- **Backend:** .NET 10 Web API
- **Database:** PostgreSQL 16
- **Cache:** Redis 7
- **Real-time:** SignalR
- **Hosting:** AWS ECS Fargate (API), Vercel (Frontend)

## Reference Project

The `scoopi-cms` project at `/Users/edwaldhe/Documents/project/scoopi-cms/` can be used as a reference for:
- Docker Compose setup
- .NET backend structure
- Database configuration patterns

## Important Notes

1. **Port 5436** is used for PostgreSQL to avoid conflicts with other projects using the default 5432 port
2. **Port 4201** is used for the frontend to avoid conflicts with other Angular projects on 4200
3. Always ensure Docker is running before starting the backend
4. The backend expects the database to be available on startup
