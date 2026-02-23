# Web Relevancy Scoring System

Comprehensive documentation for the Web Relevancy Scoring System, a platform that crawls URLs at scale, extracts metadata, and uses Claude AI to score content relevancy against reference material.

## Documentation Index

| Document                              | Description                                            |
| ------------------------------------- | ------------------------------------------------------ |
| [Architecture Overview](architecture.md) | System architecture, component interactions, data flow |
| [API Reference](api-reference.md)        | Complete REST API documentation for all endpoints      |
| [Database Schema](database-schema.md)    | Tables, indexes, relationships, and migration guide    |
| [Scoring Pipeline](scoring-pipeline.md)  | How URLs are crawled, filtered, scored, and classified |
| [Configuration Guide](configuration.md)  | All configurable parameters and how to tune them       |
| [Deployment Guide](deployment.md)        | Setup, environment variables, running in production    |
| [Admin Portal Guide](admin-portal.md)    | Frontend features, pages, and user workflows           |
| [Testing &amp; Benchmarks](testing.md)   | Test suite, stress testing, and performance benchmarks |

## Quick Start

```bash
# 1. Start PostgreSQL (port 5434)
# 2. Create database
cd webscraper-relevance-backend
./scripts/create-db.sh

# 3. Run migrations
psql postgres://localhost:5434/relevance_engine -f migrations/20260221_initial.sql

# 4. Start backend
cp .env.example .env   # edit with your ANTHROPIC_API_KEY
cargo run

# 5. Start admin portal
cd ../webscraper-relevance-admin
cp .env.local.example .env.local
npm run dev
```

- **Backend**: http://localhost:3001
- **Admin Portal**: http://localhost:3000

## Project Structure

```
webscraper-relevance-project/
├── docs/                              # This documentation
├── webscraper-relevance-backend/      # Rust/Axum backend
│   ├── src/
│   │   ├── main.rs                    # Entry point, server bootstrap
│   │   ├── lib.rs                     # Library exports for tests
│   │   ├── api/                       # REST API handlers
│   │   │   ├── mod.rs                 # Router + stats/schema endpoints
│   │   │   ├── campaigns.rs           # Campaign CRUD + start
│   │   │   ├── urls.rs                # URL import/list/export/delete
│   │   │   ├── config.rs              # System config CRUD
│   │   │   ├── jobs.rs                # Job queue monitoring
│   │   │   └── crawl.rs               # Internal crawl types
│   │   ├── crawler/mod.rs             # HTML crawler + metadata extraction
│   │   ├── scorer/mod.rs              # Claude AI scoring engine
│   │   ├── queue/mod.rs               # Background job worker
│   │   ├── models/mod.rs              # Shared data models
│   │   ├── config/mod.rs              # App config (env vars)
│   │   └── db/mod.rs                  # Database connection pool
│   ├── migrations/                    # SQL migrations
│   ├── tests/                         # Integration + unit tests
│   ├── experiments/                   # Stress tests + benchmarks
│   └── Cargo.toml
└── webscraper-relevance-admin/        # Next.js admin portal
    ├── src/
    │   ├── app/                       # Pages (dashboard, campaigns, URLs, jobs, config)
    │   ├── components/                # UI components (sidebar, theme toggle)
    │   └── lib/api.ts                 # Backend API client
    └── package.json
```
