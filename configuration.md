# Configuration Guide

All system parameters are stored in the `system_config` database table as JSONB values and can be edited live via the admin portal's Config page or the REST API.

## Configuration Parameters

### Scoring Weights

**Key:** `scoring_weights`

Controls point distribution across the three scoring dimensions. Must sum to 100.

```json
{ "relevancy": 40, "quality": 30, "authority": 30 }
```

| Parameter | Range | Description |
|---|---|---|
| `relevancy` | 0-100 | Points for content relevancy to reference URL |
| `quality` | 0-100 | Points for writing quality and depth |
| `authority` | 0-100 | Points for domain authority signals |

**Tuning tips:**
- Content-focused campaigns: increase `relevancy` to 50-60
- Outreach campaigns: increase `authority` to 40-50
- Research campaigns: balance evenly at 33/33/34

### Decision Thresholds

**Key:** `decision_thresholds`

Defines auto-classification boundaries for scored URLs.

```json
{ "approve": 75, "reject": 65 }
```

| Parameter | Default | Description |
|---|---|---|
| `approve` | 75 | Score >= this is auto-approved |
| `reject` | 65 | Score < this is auto-rejected |

URLs scoring between `reject` and `approve` fall into a manual review zone.

### Schema Auto-Reject

**Key:** `schema_auto_reject`

JSON-LD `@type` values that trigger automatic rejection before AI scoring. This saves API costs by filtering irrelevant page types.

```json
["Product", "LocalBusiness", "Organization", "JobPosting"]
```

Common schema types to consider adding:
- `Event` (event listings)
- `Recipe` (cooking sites)
- `FAQPage` (Q&A aggregators)
- `BreadcrumbList` (navigation-heavy pages)

### AI Model

**Key:** `ai_model`

Claude model identifier for scoring requests.

```json
"claude-sonnet-4-20250514"
```

Options: any valid Anthropic model ID. Sonnet balances cost and quality. Use Haiku for high-volume, lower-precision campaigns.

### AI Batch Size

**Key:** `ai_batch_size`

Number of URLs included in each Claude API call.

```json
20
```

| Value | Trade-off |
|---|---|
| 5-10 | Higher accuracy, more API calls, higher cost |
| 15-25 | Good balance of accuracy and efficiency |
| 30-50 | Lower cost per URL, potential accuracy degradation |

### AI Prompt Template

**Key:** `ai_prompt`

Custom prompt template. Leave empty/unset to use the built-in default.

Supported placeholders:
- `{reference_url_content}`: Crawled reference page content
- `{target_urls}`: Formatted URL batch with metadata
- `{relevancy_weight}`, `{quality_weight}`, `{authority_weight}`: Score dimension weights
- `{batch_size}`: Number of URLs in current batch

### Crawl Concurrency

**Key:** `crawl_concurrency`

Maximum number of simultaneous HTTP connections during crawling.

```json
50
```

| Value | Scenario |
|---|---|
| 10-20 | Conservative, polite crawling |
| 50 | Default, good for diverse domains |
| 100+ | Aggressive, may trigger rate limits |

### Crawl Timeout

**Key:** `crawl_timeout_secs`

Per-request timeout in seconds.

```json
10
```

Lower values (5s) skip slow sites. Higher values (30s) capture more data but reduce throughput.

### Stale Threshold

**Key:** `stale_threshold_days`

Number of days before a URL's cached data is considered stale and eligible for re-crawl.

```json
30
```

## Managing Configuration

### Via Admin Portal

Navigate to the **Config** page in the sidebar. All config keys are displayed with their current values. Edit inline and save.

### Via API

```bash
# List all config
curl http://localhost:3001/api/config

# Get specific key
curl http://localhost:3001/api/config/scoring_weights

# Update
curl -X POST http://localhost:3001/api/config \
  -H "Content-Type: application/json" \
  -d '{"key": "scoring_weights", "value": {"relevancy": 50, "quality": 25, "authority": 25}}'
```

### Configuration Flow

```mermaid
flowchart LR
    admin["Admin Portal"] -->|"POST /config"| api["REST API"]
    api -->|"UPSERT"| db["system_config table"]
    db -->|"Read on each job"| worker["Job Worker"]
    db -->|"Read on each request"| crawler["Crawler"]
    db -->|"Read on each batch"| scorer["Scorer"]
```

Configuration changes take effect immediately: the worker, crawler, and scorer read config values from the database at the start of each operation, not at startup.
