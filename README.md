# WashHub

A multi-tenant SaaS platform for managing car wash and wash bay operations. Built with PHP, MySQL, and Apache — with an optional Electron desktop client.

## What It Does

WashHub helps car wash business owners and managers:

- **Log washes** — quickly record vehicles, services, and assigned workers
- **Manage workers** — track daily performance, assign tasks, view leaderboards
- **Generate reports** — automated end-of-day revenue summaries, daily/weekly/monthly archives
- **Analytics** — revenue breakdowns, popular services, peak hours
- **Role-based access** — Super Admin, Admin, and Staff views with scoped permissions
- **Multi-tenancy** — provision and manage multiple wash bay clients from a central CEO console
- **Notifications** — SMS (Hubtel) and email alerts for provisioning and subscription renewals

## Project Structure

```
├── carwash/          # Core PHP application (main app logic, views, config)
├── frontend/         # Static landing page assets (HTML, CSS, JS, images)
├── electron/         # Electron desktop app wrapper
├── workers/          # Worker profile images
├── backend/          # (Placeholder) Node.js backend API
├── docker-compose.yml
├── Dockerfile
└── index.php         # Root redirect → carwash/
```

## Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (includes Docker Compose)

## Setup

### 1. Clone the repository

```bash
git clone <repo-url>
cd washhubsaas
```

### 2. Configure environment variables

```bash
cp carwash/.env.example carwash/.env
```

Edit `carwash/.env` with your credentials (database, Hubtel SMS, SMTP, JWT secret). When running via Docker, the database connection is pre-configured through `docker-compose.yml` environment variables and will override `.env` defaults.

### 3. Build and start

```bash
docker compose up -d --build
```

### 4. Access the application

| Service        | URL                    |
|----------------|------------------------|
| WashHub App    | http://localhost:8080   |
| phpMyAdmin     | http://localhost:8081   |
| MySQL (direct) | localhost:3307          |

phpMyAdmin credentials: `root` / `rootpassword`

## Docker Services

- **web** (`washhub-web`) — PHP 8.2 + Apache, serves the application on port 8080. Source is live-mounted for development.
- **db** (`washhub-db`) — MySQL 8.0 on port 3307 (mapped from 3306). Data persists in a `mysql-data` Docker volume.
- **phpmyadmin** (`washhub-phpmyadmin`) — Database management UI on port 8081.

## Database Seeding

MySQL auto-creates the `carwash_db` database on first startup. To seed with existing data:

1. Place your `.sql` file in a `database-seed/` directory at the project root.
2. If the database volume already exists, reset it:
   ```bash
   docker compose down -v
   docker compose up -d
   ```

Or import manually via phpMyAdmin at http://localhost:8081.

## Common Commands

```bash
# Start services
docker compose up -d

# Stop services
docker compose down

# Rebuild after Dockerfile changes
docker compose up -d --build

# View logs
docker compose logs web
docker compose logs db

# Shell into the web container
docker compose exec web bash

# Destroy everything (including data)
docker compose down -v
```

## Additional Docs

- [`DOCKER_SETUP.md`](docs/DOCKER_SETUP.md) — detailed Docker configuration and troubleshooting
- [`DEPLOYMENT_GUIDE.md`](docs/DEPLOYMENT_GUIDE.md) — production deployment checklist and security overview
- [`NOTIFICATION_SETUP.md`](docs/NOTIFICATION_SETUP.md) — SMS and email notification configuration

## Tech Stack

- **Backend:** PHP 8.2, Apache, MySQL 8.0
- **Frontend:** Vanilla HTML/CSS/JS
- **Desktop:** Electron
- **PDF Generation:** TCPDF
- **SMS:** Hubtel API
- **Containerization:** Docker / Docker Compose

## License

Proprietary — GothTech Consult
