# API Reference

**Base URL:** `http://localhost:3001/api`

All endpoints return JSON. Error responses include an `"error"` field.

---

## Health

### `GET /health`

Returns `"ok"` as plain text. Use for load balancer health checks.

### `GET /` (root, outside `/api`)

Returns service metadata:

```json
{
  "service": "relevance-engine",
  "version": "0.1.0",
  "endpoints": { ... }
}
```

---

## Campaigns

### `GET /campaigns`

List all campaigns with pagination.

**Query params:**
| Param | Type | Default | Description |
|---|---|---|---|
| `page` | int | 1 | Page number |
| `per_page` | int | 20 | Items per page |

**Response:**
```json
{
  "data": [
    {
      "id": 1,
      "name": "Q1 Outreach",
      "reference_url": "https://example.com",
      "status": "completed",
      "urls_processed": 500,
      "urls_approved": 312,
      "urls_rejected": 120,
      "claude_api_calls": 25,
      "tokens_used": 75000,
      "estimated_cost_usd": 2.50,
      "created_at": "2026-02-21T10:00:00Z",
      "completed_at": "2026-02-21T10:35:00Z",
      "duration_seconds": 2100
    }
  ],
  "total": 5,
  "page": 1,
  "per_page": 20
}
```

### `POST /campaigns`

Create a new campaign with optional initial URLs.

**Body:**
```json
{
  "name": "Q1 Outreach",
  "reference_url": "https://mysite.com/products",
  "urls": [
    "https://target1.com/page",
    "https://target2.com/article"
  ]
}
```

**Response:**
```json
{
  "data": { "id": 6, "name": "Q1 Outreach", "status": "pending", ... }
}
```

### `GET /campaigns/:id`

Get a single campaign by ID.

### `PUT /campaigns/:id`

Update campaign fields (name, reference_url).

**Body:**
```json
{ "name": "Updated Name" }
```

### `DELETE /campaigns/:id`

Delete a campaign and its associated relevancy checks (cascading).

### `POST /campaigns/:id/start`

Queue the campaign for processing. Creates a `process_campaign` job.

**Response:**
```json
{ "status": "queued", "job_id": "550e8400-e29b-41d4-a716-446655440000" }
```

### `GET /campaigns/:id/results`

Get scored URLs for a campaign.

**Query params:**
| Param | Type | Default |
|---|---|---|
| `page` | int | 1 |
| `per_page` | int | 50 |

**Response:**
```json
{
  "data": [
    {
      "target_url": "https://example.com/article",
      "total_score": 82,
      "relevancy_score": 35,
      "quality_score": 24,
      "authority_score": 23,
      "reasoning": "Strong content relevancy with good depth...",
      "checked_at": "2026-02-21T10:32:00Z"
    }
  ],
  "total": 312
}
```

---

## URLs

### `GET /urls`

List crawled URLs with search and pagination.

**Query params:**
| Param | Type | Default | Description |
|---|---|---|---|
| `page` | int | 1 | Page number |
| `per_page` | int | 50 | Items per page |
| `search` | string | | Filter by URL or domain substring |
| `domain` | string | | Filter by exact domain |

### `POST /urls`

Bulk import URLs. Deduplicates against existing entries.

**Body:**
```json
{
  "urls": [
    "https://example.com/page1",
    "https://example.com/page2",
    "https://example.com/page1"
  ]
}
```

**Response:**
```json
{
  "total": 3,
  "imported": 2,
  "duplicates": 1
}
```

### `GET /urls/:id`

Get a single URL's metadata.

### `DELETE /urls/:id`

Delete a URL record.

### `GET /urls/export`

Export all URLs as CSV. Returns `text/csv` with headers:

```
id,url,domain,title,meta_description,status_code,schema_types,last_crawled_at,crawl_count
```

### `POST /urls/refresh-stale`

Re-crawl URLs not visited in the configured stale threshold (default: 30 days). HEAD-checks first, only re-crawls live URLs.

**Response:**
```json
{ "refreshed": 42 }
```

---

## Configuration

### `GET /config`

List all system configuration entries.

**Response:**
```json
{
  "data": [
    {
      "config_key": "scoring_weights",
      "config_value": { "relevancy": 40, "quality": 30, "authority": 30 },
      "description": "Point weights for each scoring dimension",
      "updated_at": "2026-02-21T00:00:00Z"
    }
  ]
}
```

### `GET /config/:key`

Get a single config value.

### `POST /config`

Create or update a config entry.

**Body:**
```json
{
  "key": "scoring_weights",
  "value": { "relevancy": 50, "quality": 25, "authority": 25 },
  "description": "Adjusted weights for content-heavy campaign"
}
```

---

## Jobs

### `GET /jobs`

List all jobs with pagination.

**Query params:** `page`, `per_page`

**Response:**
```json
{
  "data": [
    {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "job_type": "process_campaign",
      "campaign_id": 1,
      "status": "completed",
      "priority": 5,
      "retry_count": 0,
      "created_at": "2026-02-21T10:00:00Z",
      "started_at": "2026-02-21T10:00:01Z",
      "completed_at": "2026-02-21T10:35:00Z",
      "error": null
    }
  ],
  "total": 12
}
```

### `GET /jobs/:id`

Get a single job.

### `POST /jobs/:id/cancel`

Cancel a pending job.

**Response:**
```json
{ "status": "cancelled" }
```

---

## Stats

### `GET /stats/dashboard`

Aggregated dashboard metrics.

**Response:**
```json
{
  "urls_today": 150,
  "active_campaigns": 2,
  "today_cost": 1.25,
  "approval_rate": 62.4,
  "week_cost": 8.50,
  "month_cost": 32.10,
  "cost_per_url": 0.0053,
  "error_rate": 1.2,
  "recent_campaigns": [
    { "id": 5, "name": "Q1 Outreach", "status": "completed", "urls_processed": 500, "created_at": "..." }
  ]
}
```

### `GET /stats/costs`

Cost breakdown and token usage.

**Response:**
```json
{
  "today_spend": 1.25,
  "week_spend": 8.50,
  "month_spend": 32.10,
  "cost_per_url": 0.0053,
  "cost_per_approved_url": 0.0085,
  "total_api_calls": 150,
  "total_tokens": 450000
}
```

---

## Schema Management

### `GET /schema/columns`

List all columns in the `url_metadata` table (via `information_schema`).

**Response:**
```json
[
  { "column_name": "id", "data_type": "integer", "is_nullable": "NO" },
  { "column_name": "url", "data_type": "character varying", "is_nullable": "NO" },
  { "column_name": "custom_tag", "data_type": "text", "is_nullable": "YES" }
]
```

### `POST /schema/columns`

Add a custom column to `url_metadata`.

**Body:**
```json
{
  "name": "is_sponsored",
  "data_type": "boolean",
  "default_value": "false"
}
```

**Allowed data types:** `boolean`, `text`, `integer`, `float`

**Validation rules:**
- Name: 1-63 chars, lowercase + digits + underscores only, cannot start with digit
- Cannot use reserved column names (id, url, domain, title, etc.)

**Response (success):**
```json
{ "status": "ok", "column": "is_sponsored", "type": "BOOLEAN" }
```

**Response (error):**
```json
{ "error": "Column name must contain only lowercase letters, digits, and underscores" }
```
