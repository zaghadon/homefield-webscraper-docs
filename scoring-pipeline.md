# Scoring Pipeline

The scoring pipeline transforms raw URLs into scored, classified results through a multi-stage process: import, crawl, filter, score, and classify.

## Pipeline Overview

```mermaid
flowchart TD
    import["1. Import URLs"] --> crawl["2. Crawl & Extract Metadata"]
    crawl --> filter["3. Schema Pre-Filter"]
    filter --> score["4. AI Scoring (Claude)"]
    score --> classify["5. Decision Classification"]
    classify --> results["6. Results & Cost Tracking"]

    filter -->|"Rejected schemas"| autoReject["Auto-Reject (score 0)"]
    autoReject --> results
```

## Stage 1: Import

URLs enter the system via the admin portal or API:

- **Single URL**: `POST /urls` with one URL
- **Bulk paste**: `POST /urls` with array of URLs
- **CSV upload**: Parsed client-side, sent as array
- **Campaign creation**: URLs attached to a campaign at creation

All URLs are deduplicated on insert via `ON CONFLICT (url) DO NOTHING`.

## Stage 2: Crawl & Extract

The crawler fetches each URL with concurrent HTTP connections and extracts structured metadata.

```mermaid
flowchart LR
    subgraph crawlProcess ["Crawl Process"]
        fetch["HTTP GET"] --> parse["HTML Parse"]
        parse --> extract["Extract Fields"]
    end

    extract --> titleField["title"]
    extract --> metaField["meta_description"]
    extract --> h1Field["h1"]
    extract --> h2Field["h2s (array)"]
    extract --> bodyField["body_snippet (1500 chars)"]
    extract --> schemaField["schema_types (JSON-LD)"]
    extract --> statusField["status_code"]
    extract --> canonicalField["canonical_url"]
```

**Extraction targets:**

| Field | Source | Notes |
|---|---|---|
| `title` | `<title>` tag | First occurrence |
| `meta_description` | `<meta name="description">` | Content attribute |
| `h1` | First `<h1>` | Text content |
| `h2s` | All `<h2>` tags | Array of text content |
| `body_snippet` | `<body>` text | First ~1500 chars, whitespace normalized |
| `schema_types` | JSON-LD `<script>` | `@type` values from structured data |
| `status_code` | HTTP response | 200, 404, etc. |
| `canonical_url` | `<link rel="canonical">` | Canonical URL if present |

**Concurrency**: Controlled by `crawl_concurrency` config (default 50). Uses `tokio::sync::Semaphore` for backpressure.

**Timeout**: Per-request timeout via `crawl_timeout_secs` config (default 10s).

**Upsert behavior**: On duplicate URL, updates all metadata fields (using `COALESCE` to preserve existing non-null values), increments `crawl_count`, and refreshes `last_crawled_at`.

## Stage 3: Schema Pre-Filter

Before sending URLs to Claude (which costs per token), the system filters out URLs whose structured data indicates irrelevant content types.

```mermaid
flowchart TD
    allUrls["All Crawled URLs"] --> checkSchema{"schema_types contains reject list?"}
    checkSchema -->|"Yes"| rejected["Auto-Rejected (score 0)"]
    checkSchema -->|"No schema or allowed types"| passed["Passed to AI Scoring"]

    rejected -->|"Saved to relevancy_checks"| db["Database"]
    passed --> scoring["Claude API"]
```

**Default reject list** (configurable via `schema_auto_reject`):
- `Product` (e-commerce pages)
- `LocalBusiness` (directory listings)
- `Organization` (about pages)
- `JobPosting` (job boards)

**Expected elimination rate**: 35-45% of URLs at typical web scale. This directly reduces Claude API costs.

## Stage 4: AI Scoring

URLs that pass schema filtering are sent to Claude in batches for scoring.

### Prompt Construction

Each batch prompt includes:

1. **Reference content**: The campaign's reference URL is crawled and its content (title + first 3000 chars of body text) is included for comparison
2. **Target URLs**: Batch of up to `ai_batch_size` URLs (default 20) with their extracted metadata
3. **Scoring weights**: Configurable point distribution across three dimensions
4. **Output format**: Structured JSON array

### Scoring Dimensions

```mermaid
flowchart LR
    subgraph totalScore ["Total Score (0-100)"]
        relevancy["Relevancy Score (0-40)"]
        quality["Quality Score (0-30)"]
        authority["Authority Score (0-30)"]
    end
```

| Dimension | Default Weight | Evaluates |
|---|---|---|
| **Relevancy** | 40 points | How related is the content to the reference URL? Topic overlap, keyword alignment, semantic similarity |
| **Quality** | 30 points | Writing quality, depth, structure, freshness, use of evidence |
| **Authority** | 30 points | Domain reputation signals, expertise indicators, trustworthiness |

Weights are configurable via `scoring_weights` in system config.

### Custom Prompts

The `ai_prompt` config key accepts a template string with placeholders:

| Placeholder | Replaced With |
|---|---|
| `{reference_url_content}` | Crawled content from the reference URL |
| `{target_urls}` | Formatted batch of URLs with metadata |
| `{relevancy_weight}` | Relevancy dimension weight |
| `{quality_weight}` | Quality dimension weight |
| `{authority_weight}` | Authority dimension weight |
| `{batch_size}` | Number of URLs in current batch |

If no custom prompt is set, a default prompt is used that instructs Claude to return a JSON array.

### Response Parsing

Claude's response is parsed as a JSON array. The parser handles:
- Clean JSON arrays
- JSON embedded in surrounding text (extracts content between `[` and `]`)
- Parse failures (logged, batch skipped)

## Stage 5: Decision Classification

Each scored URL is classified based on configurable thresholds:

```mermaid
flowchart TD
    scored["URL with Total Score"] --> checkApprove{"score >= approve_threshold?"}
    checkApprove -->|"Yes (>= 75)"| approved["Approved"]
    checkApprove -->|"No"| checkReject{"score < reject_threshold?"}
    checkReject -->|"Yes (< 65)"| rejected["Rejected"]
    checkReject -->|"No (65-74)"| review["Manual Review Zone"]
```

**Default thresholds** (configurable via `decision_thresholds`):

| Decision | Threshold | Score Range |
|---|---|---|
| **Approved** | >= 75 | 75-100 |
| **Manual Review** | 65-74 | Between thresholds |
| **Rejected** | < 65 | 0-64 |

## Stage 6: Cost Tracking

Every API call tracks:

| Metric | Source | Stored In |
|---|---|---|
| API calls count | Increment per request | `campaigns.claude_api_calls` |
| Token usage | `usage.input_tokens + output_tokens` from Claude response | `campaigns.tokens_used` |
| Estimated cost | `tokens * $0.005 / 1000` (rough average) | `campaigns.estimated_cost_usd` |

Cost aggregations are available via:
- `GET /stats/dashboard` (today, week, month, per-URL)
- `GET /stats/costs` (detailed breakdown with per-approved-URL cost)

## Stale URL Refresh

URLs become stale after `stale_threshold_days` (default 30). The refresh process:

1. `POST /urls/refresh-stale` triggers the process
2. Selects up to 1000 URLs where `last_crawled_at < threshold`
3. HEAD-checks each URL (5s timeout)
4. If 200: re-crawls the full page
5. If non-200: updates `status_code` and `last_crawled_at`
6. If unreachable: sets `status_code = 0`
