# Database Schema

**Database:** `relevance_engine`
**Connection:** `postgres://localhost:5434/relevance_engine`
**Migration:** `migrations/20260221_initial.sql`

## Entity Relationship Diagram

```mermaid
erDiagram
    url_metadata {
        SERIAL id PK
        VARCHAR url UK "2048 chars, unique"
        VARCHAR domain "255 chars, indexed"
        TEXT title
        TEXT meta_description
        TEXT h1
        TEXT_ARRAY h2s
        TEXT body_snippet
        TEXT_ARRAY schema_types "GIN indexed"
        INT status_code "indexed"
        VARCHAR canonical_url
        TIMESTAMPTZ first_crawled_at
        TIMESTAMPTZ last_crawled_at "indexed"
        INT crawl_count
    }

    campaigns {
        SERIAL id PK
        VARCHAR name "255 chars"
        VARCHAR reference_url "2048 chars"
        VARCHAR status "pending, queued, running, completed, failed"
        TIMESTAMPTZ created_at
        TIMESTAMPTZ started_at
        TIMESTAMPTZ completed_at
        INT duration_seconds
        INT urls_processed
        INT urls_approved
        INT urls_rejected
        INT claude_api_calls
        INT tokens_used
        DOUBLE_PRECISION estimated_cost_usd
    }

    relevancy_checks {
        SERIAL id PK
        INT campaign_id FK "indexed"
        VARCHAR target_url "2048 chars"
        INT total_score "indexed, 0-100"
        INT relevancy_score
        INT quality_score
        INT authority_score
        TEXT reasoning
        TIMESTAMPTZ checked_at
    }

    jobs {
        UUID id PK
        VARCHAR job_type "indexed"
        INT campaign_id FK "indexed, nullable"
        JSONB payload
        VARCHAR status "indexed: pending, running, completed, failed, cancelled"
        INT priority
        TIMESTAMPTZ created_at
        TIMESTAMPTZ started_at
        TIMESTAMPTZ completed_at
        TEXT error
        INT retry_count
    }

    system_config {
        SERIAL id PK
        VARCHAR config_key UK "255 chars"
        JSONB config_value
        TEXT description
        TIMESTAMPTZ updated_at
    }

    campaigns ||--o{ relevancy_checks : "has scores"
    campaigns ||--o{ jobs : "triggers"
```

## Tables

### `url_metadata`

Stores crawled URL data. The primary data store for all imported and crawled URLs.

| Column               | Type              | Constraints      | Description                    |
| -------------------- | ----------------- | ---------------- | ------------------------------ |
| `id`               | `SERIAL`        | PK               | Auto-increment ID              |
| `url`              | `VARCHAR(2048)` | UNIQUE, NOT NULL | Full URL                       |
| `domain`           | `VARCHAR(255)`  | Indexed          | Extracted domain               |
| `title`            | `TEXT`          |                  | HTML `<title>`               |
| `meta_description` | `TEXT`          |                  | `<meta name="description">`  |
| `h1`               | `TEXT`          |                  | First `<h1>` tag             |
| `h2s`              | `TEXT[]`        |                  | All `<h2>` tags              |
| `body_snippet`     | `TEXT`          |                  | First ~1500 chars of body text |
| `schema_types`     | `TEXT[]`        | GIN index        | JSON-LD `@type` values       |
| `status_code`      | `INT`           | Indexed          | HTTP response code             |
| `canonical_url`    | `VARCHAR(2048)` |                  | `<link rel="canonical">`     |
| `first_crawled_at` | `TIMESTAMPTZ`   | Default NOW()    | First crawl timestamp          |
| `last_crawled_at`  | `TIMESTAMPTZ`   | Indexed          | Most recent crawl              |
| `crawl_count`      | `INT`           | Default 1        | Number of times crawled        |

**Custom columns** can be added dynamically via `POST /schema/columns`.

### `campaigns`

Tracks scoring campaigns with cost and performance metrics.

| Column                 | Type                 | Description                                                         |
| ---------------------- | -------------------- | ------------------------------------------------------------------- |
| `id`                 | `SERIAL`           | PK                                                                  |
| `name`               | `VARCHAR(255)`     | Campaign name                                                       |
| `reference_url`      | `VARCHAR(2048)`    | The "gold standard" URL to compare against                          |
| `status`             | `VARCHAR(50)`      | `pending` / `queued` / `running` / `completed` / `failed` |
| `urls_processed`     | `INT`              | Total URLs evaluated                                                |
| `urls_approved`      | `INT`              | URLs scoring above approve threshold                                |
| `urls_rejected`      | `INT`              | URLs scoring below reject threshold                                 |
| `claude_api_calls`   | `INT`              | Number of Claude API calls made                                     |
| `tokens_used`        | `INT`              | Total tokens consumed                                               |
| `estimated_cost_usd` | `DOUBLE PRECISION` | Estimated API cost                                                  |
| `duration_seconds`   | `INT`              | Wall-clock processing time                                          |

### `relevancy_checks`

Individual URL scoring results. One row per URL per campaign.

| Column              | Type              | Description                     |
| ------------------- | ----------------- | ------------------------------- |
| `campaign_id`     | `INT`           | FK to campaigns, CASCADE delete |
| `target_url`      | `VARCHAR(2048)` | The scored URL                  |
| `total_score`     | `INT`           | Combined score (0-100)          |
| `relevancy_score` | `INT`           | Content relevancy dimension     |
| `quality_score`   | `INT`           | Content quality dimension       |
| `authority_score` | `INT`           | Domain authority dimension      |
| `reasoning`       | `TEXT`          | Claude's explanation            |

### `jobs`

Background job queue using PostgreSQL as broker.

| Column          | Type             | Description                                                            |
| --------------- | ---------------- | ---------------------------------------------------------------------- |
| `id`          | `UUID`         | Primary key (v4)                                                       |
| `job_type`    | `VARCHAR(100)` | `import_urls`, `crawl`, `process_campaign`                       |
| `campaign_id` | `INT`          | Optional FK to campaigns                                               |
| `payload`     | `JSONB`        | Job-specific data (e.g., URL list)                                     |
| `status`      | `VARCHAR(50)`  | `pending` / `running` / `completed` / `failed` / `cancelled` |
| `priority`    | `INT`          | Higher = runs first (default 5)                                        |
| `retry_count` | `INT`          | Current retry attempt (max 3)                                          |
| `error`       | `TEXT`         | Error message on failure                                               |

### `system_config`

Key-value configuration store with JSONB values.

| Column           | Type             | Description                         |
| ---------------- | ---------------- | ----------------------------------- |
| `config_key`   | `VARCHAR(255)` | Unique key name                     |
| `config_value` | `JSONB`        | Configuration value (any JSON type) |
| `description`  | `TEXT`         | Human-readable description          |

## Indexes

```sql
-- URL lookups
idx_url_metadata_domain        ON url_metadata(domain)
idx_url_metadata_status_code   ON url_metadata(status_code)
idx_url_metadata_last_crawled  ON url_metadata(last_crawled_at)

-- Schema filtering (GIN for array containment queries)
idx_url_metadata_schema_types  ON url_metadata USING GIN(schema_types)

-- Score lookups
idx_relevancy_campaign         ON relevancy_checks(campaign_id)
idx_relevancy_score            ON relevancy_checks(total_score)

-- Job queue polling
idx_jobs_status                ON jobs(status)
idx_jobs_type                  ON jobs(job_type)
idx_jobs_campaign              ON jobs(campaign_id)
```

## Seed Configuration

The migration seeds these default config values:

| Key                      | Default Value                                                  | Description                             |
| ------------------------ | -------------------------------------------------------------- | --------------------------------------- |
| `scoring_weights`      | `{"relevancy": 40, "quality": 30, "authority": 30}`          | Point distribution across dimensions    |
| `schema_auto_reject`   | `["Product", "LocalBusiness", "Organization", "JobPosting"]` | Schema types filtered before AI scoring |
| `decision_thresholds`  | `{"approve": 75, "reject": 65}`                              | Auto-approve/reject boundaries          |
| `ai_model`             | `"claude-sonnet-4-20250514"`                                 | Claude model identifier                 |
| `ai_batch_size`        | `20`                                                         | URLs per API call                       |
| `crawl_concurrency`    | `50`                                                         | Max parallel HTTP connections           |
| `crawl_timeout_secs`   | `10`                                                         | Per-request timeout                     |
| `stale_threshold_days` | `30`                                                         | Days before re-crawl is needed          |
