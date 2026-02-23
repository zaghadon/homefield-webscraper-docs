# Architecture Overview

## System Overview

The Web Relevancy Scoring System is a two-service architecture designed to crawl, analyze, and score web content at scale (~10K URLs/day). It combines high-throughput Rust-based crawling with Claude AI-powered content analysis.

```mermaid
flowchart TD
    subgraph frontend ["Admin Portal (Next.js :3000)"]
        dashboard["Dashboard"]
        campaignUI["Campaign Manager"]
        urlUI["URL Manager"]
        configUI["Config Editor"]
        jobsUI["Job Monitor"]
    end

    subgraph backend ["Relevance Engine (Rust/Axum :3001)"]
        api["REST API Layer"]
        crawler["Crawler Service"]
        scorer["AI Scorer"]
        queue["Job Queue Worker"]
    end

    subgraph external ["External Services"]
        claude["Claude API"]
        targets["Target Websites"]
    end

    subgraph storage ["PostgreSQL :5434"]
        urlTable["url_metadata"]
        campaignTable["campaigns"]
        checksTable["relevancy_checks"]
        jobsTable["jobs"]
        configTable["system_config"]
    end

    frontend -->|"REST API"| api
    api --> storage
    queue -->|"polls"| jobsTable
    queue --> crawler
    queue --> scorer
    crawler -->|"HTTP fetch"| targets
    scorer -->|"Messages API"| claude
    crawler --> urlTable
    scorer --> checksTable
```

## Component Architecture

### Backend (Rust/Axum)

The backend is a single Rust binary organized into five core modules:

```mermaid
flowchart LR
    subgraph apiLayer ["API Layer (src/api/)"]
        campaigns["campaigns.rs"]
        urls["urls.rs"]
        config["config.rs"]
        jobs["jobs.rs"]
        stats["stats + schema (mod.rs)"]
    end

    subgraph services ["Services"]
        crawlerSvc["Crawler (src/crawler/)"]
        scorerSvc["Scorer (src/scorer/)"]
        queueSvc["Queue Worker (src/queue/)"]
    end

    subgraph data ["Data Layer"]
        db["Connection Pool (src/db/)"]
        models["Models (src/models/)"]
    end

    apiLayer --> db
    services --> db
    queueSvc --> crawlerSvc
    queueSvc --> scorerSvc
```

| Module | Responsibility |
|---|---|
| `api/` | HTTP request routing, validation, JSON serialization |
| `crawler/` | Concurrent URL fetching, HTML parsing, metadata extraction |
| `scorer/` | Claude API integration, prompt building, score parsing, cost tracking |
| `queue/` | Background job polling, claim-and-execute with retries |
| `db/` | PostgreSQL connection pool via SQLx |
| `models/` | Shared structs for database rows and API payloads |
| `config/` | Environment variable loading (`DATABASE_URL`, `BIND_ADDR`) |

### Frontend (Next.js)

Single-page admin portal using shadcn/ui components with a Zinc monochromatic palette and dark/light mode.

| Page | Route | Purpose |
|---|---|---|
| Dashboard | `/` | KPI cards, cost summary, recent campaigns |
| Campaigns | `/campaigns` | Create, start, view campaigns |
| URLs | `/urls` | Import (single/bulk/CSV), search, export, delete |
| Jobs | `/jobs` | Monitor queue, auto-refresh, cancel jobs |
| Config | `/config` | Edit all system parameters live |

## Data Flow

### URL Processing Pipeline

```mermaid
sequenceDiagram
    participant Admin as Admin Portal
    participant API as REST API
    participant DB as PostgreSQL
    participant Queue as Job Worker
    participant Crawler as Crawler
    participant Claude as Claude API

    Admin->>API: POST /urls (bulk import)
    API->>DB: INSERT url_metadata
    API-->>Admin: imported count

    Admin->>API: POST /campaigns (create)
    API->>DB: INSERT campaign
    API-->>Admin: campaign_id

    Admin->>API: POST /campaigns/:id/start
    API->>DB: INSERT job (process_campaign)
    API-->>Admin: queued

    loop Job Worker Poll
        Queue->>DB: SELECT job FOR UPDATE SKIP LOCKED
        Queue->>DB: UPDATE job status = running
    end

    Queue->>DB: SELECT uncrawled URLs
    Queue->>Crawler: crawl_urls(batch)

    loop Concurrent Crawl
        Crawler->>Crawler: HTTP GET target URL
        Crawler->>DB: UPSERT url_metadata
    end

    Queue->>DB: SELECT URLs with metadata
    Queue->>Queue: Schema pre-filter

    loop Batch Scoring
        Queue->>Claude: POST /v1/messages (batch of 20)
        Claude-->>Queue: JSON scores array
        Queue->>DB: INSERT relevancy_checks
    end

    Queue->>DB: UPDATE campaign stats
    Queue->>DB: UPDATE job status = completed
```

### Job Queue Architecture

The system uses PostgreSQL as a job queue with `FOR UPDATE SKIP LOCKED` for exactly-once delivery, avoiding external dependencies like Redis.

```mermaid
stateDiagram-v2
    [*] --> pending: Job created
    pending --> running: Worker claims
    running --> completed: Success
    running --> failed: Error (retries exhausted)
    running --> pending: Retry (count < 3)
    pending --> cancelled: Manual cancel
    failed --> [*]
    completed --> [*]
    cancelled --> [*]
```

**Job types:**

| Type | Triggered By | Action |
|---|---|---|
| `import_urls` | URL bulk import | Parse and insert URLs into `url_metadata` |
| `crawl` | Campaign start or import | Fetch HTML, extract metadata, upsert |
| `process_campaign` | Campaign start | Full pipeline: crawl + schema filter + AI score |

## Key Design Decisions

### PostgreSQL as Job Queue
At 10K URLs/day scale, PostgreSQL's `FOR UPDATE SKIP LOCKED` provides exactly-once job delivery without Redis or RabbitMQ. The `jobs` table has indexes on `status` and `job_type` for efficient polling.

### Config in Database (JSONB)
All tunable parameters (scoring weights, thresholds, model selection, prompt templates) live in `system_config` as JSONB values. This lets non-technical users adjust the system via the admin portal without redeployment.

### Schema Pre-Filtering
Before sending URLs to Claude API (which costs per token), the system checks `schema_types` against a configurable reject list. This typically eliminates 35-45% of URLs (Product pages, LocalBusiness listings, etc.), saving significant API costs.

### DOUBLE PRECISION for Cost Tracking
Chose `DOUBLE PRECISION` over `DECIMAL(10,4)` to avoid `BigDecimal` serialization complexity in Rust while maintaining sufficient precision for cost tracking (sub-cent accuracy).

## Scalability Characteristics

| Metric | Current Design | Bottleneck | Scale Path |
|---|---|---|---|
| Crawl throughput | ~50 concurrent connections | Network I/O | Increase `crawl_concurrency` config |
| AI scoring | ~20 URLs/batch, sequential | Claude API rate limits | Parallel batch requests |
| DB writes | Single connection pool | PostgreSQL connections | Connection pooling (PgBouncer) |
| Job processing | Single worker loop | CPU-bound parsing | Multiple worker instances |
