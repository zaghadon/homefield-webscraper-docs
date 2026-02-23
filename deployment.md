# Deployment Guide

## Prerequisites

- **Rust** 1.75+ (tested with 1.93.1)
- **Node.js** 18+ (for admin portal)
- **PostgreSQL** 14+ (running on port 5434)
- **Anthropic API key** (for AI scoring)

## Environment Setup

### Backend (`webscraper-relevance-backend/.env`)

```env
DATABASE_URL=postgres://localhost:5434/relevance_engine
BIND_ADDR=0.0.0.0:3001
ANTHROPIC_API_KEY=sk-ant-...          # Required for AI scoring
RUST_LOG=info,relevance_engine=debug  # Optional: logging level
```

### Frontend (`webscraper-relevance-admin/.env.local`)

```env
NEXT_PUBLIC_API_URL=http://localhost:3001/api
```

## Database Setup

### 1. Create the database

```bash
cd webscraper-relevance-backend
chmod +x scripts/create-db.sh
./scripts/create-db.sh
```

Or manually:

```bash
psql -h localhost -p 5434 -U postgres -c "CREATE DATABASE relevance_engine;"
```

### 2. Run migrations

```bash
psql postgres://localhost:5434/relevance_engine -f migrations/20260221_initial.sql
```

This creates all tables, indexes, and seeds default configuration.

## Running the Backend

### Development

```bash
cd webscraper-relevance-backend
cargo run
```

The server starts on `http://localhost:3001`. Verify with:

```bash
curl http://localhost:3001/api/health
# ok
```

### Production build

```bash
cargo build --release
./target/release/relevance-engine
```

### With logging

```bash
RUST_LOG=info cargo run
# or for debug-level on the engine only:
RUST_LOG=info,relevance_engine=debug cargo run
```

## Running the Admin Portal

### Development

```bash
cd webscraper-relevance-admin
npm install
npm run dev
```

Opens on `http://localhost:3000`.

### Production build

```bash
npm run build
npm start
```

## Architecture Deployment Diagram

```mermaid
flowchart TD
    subgraph host ["Host Machine"]
        subgraph backendSvc ["Backend Service"]
            axum["Axum Server (:3001)"]
            worker["Job Worker (background task)"]
        end

        subgraph frontendSvc ["Frontend"]
            nextjs["Next.js (:3000)"]
        end

        subgraph database ["PostgreSQL (:5434)"]
            pg["relevance_engine DB"]
        end
    end

    subgraph cloud ["External"]
        anthropic["Anthropic API"]
        websites["Target Websites"]
    end

    nextjs -->|"REST"| axum
    axum --> pg
    worker --> pg
    worker --> anthropic
    worker --> websites
```

## Verification Checklist

After deployment, verify all components:

```bash
# 1. Database
psql postgres://localhost:5434/relevance_engine -c "SELECT COUNT(*) FROM system_config;"
# Should return 8 (seed config rows)

# 2. Backend health
curl http://localhost:3001/api/health
# "ok"

# 3. Backend root
curl http://localhost:3001/
# JSON with service info

# 4. Config loaded
curl http://localhost:3001/api/config
# JSON array of config entries

# 5. Frontend
curl -s http://localhost:3000 | head -1
# HTML response
```

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| "connection refused" on :3001 | Backend not running or port in use | Check `lsof -i :3001`, kill conflicting process |
| "Upgrade Required" on :3001 | Another service (e.g., VS Code) on port | Kill the process, restart backend |
| Database connection error | PostgreSQL not running or wrong port | Verify `pg_isready -p 5434` |
| Empty stats/dashboard | No data seeded | Run `cargo run --bin seed-data` for test data |
| Scoring returns empty | `ANTHROPIC_API_KEY` not set | Add to `.env` file |
| Frontend API errors | Backend URL mismatch | Check `NEXT_PUBLIC_API_URL` in `.env.local` |

## Seed Test Data

For development and demonstration:

```bash
cd webscraper-relevance-backend
cargo run --bin seed-data
```

This inserts 15K URLs, 5 campaigns, and scored relevancy checks. See `experiments/README.md` for details.
