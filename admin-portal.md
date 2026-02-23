# Admin Portal Guide

The admin portal is a Next.js application with shadcn/ui components using a monochromatic Zinc palette. It supports light and dark modes (default: dark).

## Pages

### Dashboard (`/`)

The landing page showing system-wide KPIs.

**Cards displayed:**
- URLs crawled today
- Active campaigns
- Today's API cost
- Approval rate (%)
- Weekly and monthly cost
- Cost per URL
- Error rate
- Recent campaigns list (last 5)

All data is fetched live from `GET /stats/dashboard`.

### Campaigns (`/campaigns`)

Campaign management with full CRUD operations.

**Features:**
- **Create campaign**: Dialog with name, reference URL, and initial URLs (textarea for bulk paste)
- **Start campaign**: Queues the full pipeline (crawl + score)
- **View results**: See scored URLs with scores and reasoning
- **Delete campaign**: Removes campaign and all associated scores

**Campaign statuses:**

```mermaid
stateDiagram-v2
    [*] --> pending: Created
    pending --> queued: Start clicked
    queued --> running: Worker picks up
    running --> completed: Pipeline finished
    running --> failed: Error occurred
```

### URLs (`/urls`)

URL management and import.

**Import methods:**
- **Single URL**: Text input + Add button
- **Bulk paste**: Textarea, one URL per line
- **CSV upload**: File picker, parses first column as URLs

**Features:**
- Paginated list with search
- Domain filtering
- Export to CSV
- Delete individual URLs
- Deduplication on import (shows imported vs duplicate count)

### Jobs (`/jobs`)

Background job monitoring.

**Features:**
- Auto-refreshing job list (polls every 5 seconds)
- Job status badges (pending, running, completed, failed, cancelled)
- Cancel pending jobs
- View job details (type, campaign, payload, error message, retry count)

### Config (`/config`)

Live system configuration editor.

**Features:**
- Loads all config keys from `GET /config`
- Edit values inline (JSON editor)
- Save individual keys
- Changes take effect immediately (no restart needed)

**Editable parameters:**
- Scoring weights
- Decision thresholds
- Schema auto-reject list
- AI model selection
- Batch size
- Crawl concurrency and timeout
- Stale threshold

## Theme

**Palette**: Zinc (monochromatic black/white/gray)

**Toggle**: Sun/Moon icon in the sidebar switches between light and dark mode. Preference is persisted via `next-themes`.

## API Client

The frontend communicates with the backend through `src/lib/api.ts`, which provides typed functions for every endpoint:

```typescript
// Examples
getCampaigns(page)
createCampaign({ name, reference_url, urls })
startCampaign(id)
bulkImportUrls(urls)
getDashboardStats()
upsertConfig(key, value)
cancelJob(id)
```

All functions use `fetch()` with JSON content type. The base URL is configured via `NEXT_PUBLIC_API_URL`.
