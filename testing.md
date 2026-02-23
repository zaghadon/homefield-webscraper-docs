# Testing & Benchmarks

## Test Suite

### Integration Tests (`tests/api_tests.rs`)

End-to-end tests against a running backend instance. Requires the server running on port 3001 with a seeded database.

```bash
# Start the backend first
cargo run &

# Run integration tests
cargo test --test api_tests
```

**Coverage:**

| Area | Tests | What's Verified |
|---|---|---|
| Health | 2 | `/health` returns "ok", root returns service JSON |
| Campaigns | 4 | Full CRUD, start creates job, results endpoint |
| URLs | 3 | Bulk import with dedup, list/pagination, CSV export |
| Config | 2 | Upsert + get, immediate update verification |
| Jobs | 1 | List returns array |
| Stats | 2 | Dashboard and costs return all expected fields |
| Schema | 3 | Column listing, valid add, invalid name/type rejection |

**Total: 17 integration tests**

### Unit Tests (`tests/unit_tests.rs`)

Pure logic tests that don't require a running server or database.

```bash
cargo test --test unit_tests
```

**Coverage:**

| Function | Tests | What's Verified |
|---|---|---|
| `parse_scores` | 3 | Valid JSON, JSON in surrounding text, invalid input |
| `batch_urls` | 4 | Exact fit, remainder, empty, smaller than batch |

**Total: 7 unit tests**

### Running All Tests

```bash
# Unit tests only (no server needed)
cargo test --test unit_tests

# All tests (server must be running)
cargo test
```

## Stress Testing

### Prerequisites

1. Database seeded with test data
2. Backend running (`cargo run`)
3. Python 3.10+ with matplotlib (for visualization)

### Step 1: Seed Data

```bash
cargo run --bin seed-data
```

Generates:
- 15,000 URLs across 500 domains
- Realistic metadata (titles, descriptions, schema types)
- 5 campaigns (100, 500, 1K, 5K, 8.4K URLs)
- Scored relevancy checks with random distributions
- Schema type distribution matching real-world patterns

### Step 2: Run Benchmarks

```bash
cargo run --bin stress-test --release
```

**5 benchmark phases:**

```mermaid
flowchart LR
    phase1["Phase 1: Bulk Insert"] --> phase2["Phase 2: Query Latency"]
    phase2 --> phase3["Phase 3: Concurrent API"]
    phase3 --> phase4["Phase 4: Crawl Throughput"]
    phase4 --> phase5["Phase 5: Schema Filter"]
```

| Phase | Benchmark | Measures |
|---|---|---|
| 1 | Bulk insert 1K, 5K, 10K, 15K URLs | Insert throughput (ops/s) |
| 2 | 8 query types x 10 iterations | Average latency (ms) |
| 3 | 50 concurrent clients, 500 requests | Requests/second, error rate |
| 4 | Crawl at concurrency 10, 25, 50, 100 | URLs/second |
| 5 | Schema filter 15K URLs | Filter rate (%), query speed |

Results are written to `experiments/results.json`.

### Step 3: Visualize

```bash
pip install matplotlib
python experiments/visualize.py
```

Generates charts in `experiments/charts/`:

| Chart | Shows |
|---|---|
| `bulk_insert.png` | Insert time vs batch size with ops/s labels |
| `query_latency.png` | Query response times with threshold lines (1ms, 5ms, 50ms) |
| `crawl_throughput.png` | URLs/second vs concurrency level |
| `schema_filtering.png` | Filter effectiveness (pie + before/after comparison) |
| `summary_table.png` | Full results summary table |

## Performance Targets

Based on the spec requirement of processing 10K URLs in under 1 hour:

| Metric | Target | How to Verify |
|---|---|---|
| Crawl throughput | >= 2.8 URLs/sec sustained | Phase 4 results |
| DB queries | < 100ms per query | Phase 2 results |
| Concurrent API | > 100 req/s, < 1% errors | Phase 3 results |
| Schema filtering | 35-45% elimination | Phase 5 results |
| Bulk insert | 15K in < 60s | Phase 1 results |

## Test Data Distribution

The seed data generator produces realistic distributions:

**Schema types** (approximate):
- Article: 15%
- BlogPosting: 15%
- Product: 15%
- LocalBusiness: 10%
- Organization: 5%
- JobPosting: 5%
- NewsArticle: 5%
- No schema: 25%

This ensures schema filtering benchmarks reflect real-world performance.
