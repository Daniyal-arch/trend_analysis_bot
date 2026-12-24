# TrendScan: Architecture

TrendScan is a scheduled market-research pipeline. Every day it collects evidence from app
stores (Apple App Store, Google Play) and freelance marketplaces (Freelancer, PeoplePerHour,
Upwork, Guru, Contra, remote-job feeds and others). It stores each scan as a compressed
snapshot, compares the snapshots over time, scores app niches and freelance niches, and emails
two PDF reports per due period: one for B2C app opportunities and one for freelance demand.

```
Python 3.12 · requests · Scrapling (HTTP + headless Chromium fallback) · google-play-scraper
ReportLab (PDF) · SMTP over TLS · GitHub Actions (scheduler, runner, storage via git)
No database, no server, no LLM: deterministic Python
```

The [README](README.md) explains what is collected and how to run it. This document explains
how the pipeline is built and why.

---

## 1. Pipeline overview

```mermaid
flowchart LR
    CRON["GitHub Actions cron<br/>02:17 UTC daily"] --> TEST["unit tests<br/>(gate)"]
    TEST --> SCAN

    subgraph SCAN["1. scan: collect evidence"]
        direction TB
        POOL["ThreadPoolExecutor<br/>one worker per source"]
        POOL --> APL["Apple charts, search,<br/>lookup, reviews"]
        POOL --> GP["Google Play<br/>discovery + details"]
        POOL --> FL["Freelancer API"]
        POOL --> PPH["PeoplePerHour<br/>page state"]
        POOL --> MP["Marketplace pages<br/>Scrapling"]
        POOL --> FEEDS["Remotive, WWR,<br/>extra RSS"]
        POOL --> WEB["web search leads<br/>Brave or Bing RSS"]
        POOL --> NEWS["revenue news<br/>Google News, HN"]
    end

    SCAN --> MERGE["merge_records<br/>dedupe by source:key"]
    MERGE --> SNAP[("data/snapshots/<br/>YYYY-MM-DD.json.gz<br/>+ source health")]
    SNAP --> REPORT["2. report: windows,<br/>scores, opportunities"]
    REPORT --> OUT["apps.pdf + freelance.pdf<br/>JSON + CSV per category"]
    OUT --> ART[("Actions artifacts<br/>90 days")]
    SNAP -->|commit + push| GIT[("git history")]
    OUT --> MAIL["3. email: SMTP TLS<br/>idempotent ledger"]
    MAIL --> LEDGER[("data/delivery.json")]
```

The pipeline has three commands that can run alone or together (`python -m research`):

| Command | Input | Output |
|---|---|---|
| `scan` | the web | one snapshot: records + per-source health |
| `report --period daily/weekly/monthly/all` | saved snapshots | two PDFs + JSON + CSV per due period |
| `email --period auto` | generated reports | one email per due period, recorded in a ledger |
| `run` | all of the above | |

Each step reads only the files the previous step wrote. A report can be rebuilt for any past
date (`--as-of`) from saved history, without collecting again.

---

## 2. Collection

### 2.1 Collector contract

Each source is a function `collector(client, config, history) -> list[record]` registered in
`COLLECTORS` (`research/sources.py`). `collect()` runs them **in parallel**, one thread per
source, and catches each failure separately:

```python
with ThreadPoolExecutor(max_workers=len(config["sources"])) as pool:
    jobs = {pool.submit(run, name): name for name in config["sources"]}
    for job in as_completed(jobs):
        try:
            rows.extend(job.result())
        except Exception as exc:
            client.status(name, "failed", f"Collector stopped: {type(exc).__name__}")
```

One source failing never erases the others. Only the exception *type* is logged, never its
message, because optional providers can carry credentials in query strings.

`history` (the previous snapshots) is passed in so collectors can do **bounded follow-up** of
apps seen before. Their ratings can then be compared over time even when they drop out of
today's charts.

### 2.2 The shared HTTP client

`research/core.py` `Client` is the only way collectors make HTTP requests. It enforces
politeness and records evidence quality:

- **Per-host pacing.** A lock-protected map `next_request[host]` reserves the next free time
  slot for each host. Threads that hit the same host queue behind each other. Different hosts
  run in parallel.
- **Bounded retries.** HTTP 429 and 5xx are retried with `Retry-After` (capped at 60 s) or
  exponential backoff (2, 4, 8 s). Other 4xx responses fail at once, because retrying them
  cannot help.
- **A global time budget.** The deadline is set when the client starts (`run_minutes`). After
  it, every request raises `SourceError("run time budget exhausted")`. The job finishes inside
  the Actions timeout with partial data rather than being killed with none.
- **Thread-local `requests.Session`** per worker: connection reuse without sharing a session
  across threads.
- **Health ledger.** Every request updates `requests`, `successes` and `failures` per source.
  The state is `ok`, `partial`, `failed` or `empty`. The health goes into the snapshot and the
  report, so **a missing source never looks like a quiet market**.
- **SSRF guard for optional feeds.** `public_https(url)` accepts only HTTPS without embedded
  credentials, resolves the host, and rejects any address that is not globally routable.

### 2.3 Page fetching with a browser fallback

`research/scraping.py` `PageFetcher` uses **Scrapling**:

1. A fast HTTP fetch with a Chrome TLS fingerprint (`Fetcher.get(impersonate="chrome")`).
2. If the page is unavailable or the expected data is missing, a **headless Chromium** render
   (`DynamicFetcher`, resources disabled), within a **shared browser-page budget** for the
   whole run.
3. HTTP 429 stops that source immediately. A rate limit calls for backing off, not for more
   browser traffic.

The fetcher does not bypass login, CAPTCHA or paywalls. A blocked page is reported as
blocked.

### 2.4 Record model

Every observation is a flat record built by `record()`:

```python
{"id": f"{source}:{key}", "track": "apps" | "freelance", "source": ..., "title": ...,
 "url": canonical_url(url), "observed_at": utcnow(), ...source-specific fields}
```

- `canonical_url` forces HTTPS, lower-cases the host, drops the fragment, `utm_*`, `ref` and
  `source` parameters and sorts the rest, so the same listing found twice has one URL.
- `merge_records` deduplicates inside a scan and **unions the discovery contexts** (the
  categories, keyword searches, charts and reviews that found it). An app found in three
  charts keeps all three.
- Text fields are cleaned and length-capped at the boundary.

---

## 3. Storage: git as the database

Each scan is written to `data/snapshots/YYYY-MM-DD.json.gz` and committed by the workflow.

- **Atomic writes**: write to `*.tmp`, then `Path.replace()`. A crash never leaves a broken
  snapshot.
- **Gzip JSON**: one file per day, about 9 MB compressed, readable with any tool.
- **Why git**: the history is versioned, free, and available to every later run with no
  database to host. Each run checks out the repo and has the whole history.
- **Concurrency**: the workflow uses `concurrency: opportunity-research` with
  `cancel-in-progress: false`, so two runs never write at the same time. Each push does
  `git pull --rebase` first.

The cost is repository growth (about 9 MB a day). Section 8 describes the planned move.

---

## 4. Analysis

`research/analysis.py` turns snapshots into reports.

### 4.1 Time windows

`windows(period, as_of)` computes **completed** windows in the Asia/Karachi time zone:
yesterday for daily, the previous seven days for weekly, the previous calendar month for
monthly. `due_periods(as_of)` returns daily every day, weekly on Mondays and monthly on the
1st.

- Weekly and monthly reports aggregate the **unique observations inside their window**. They
  are not copies of today's rankings.
- `scan_days / expected_days` is printed in every report. Missing history is reported, and a
  first discovery is never counted as growth.
- Freelance growth is shown only when **both** windows have complete, healthy project-source
  coverage.

### 4.2 App scoring

`app_score()` adds explicit, bounded components. Each report shows every component, so a score
can always be explained:

| Component | Points | Signal |
|---|---|---|
| `monetization` | 30 / 12 / 8 | in a grossing chart / paid listing / in-app purchases |
| `adoption` | ≤ 20 | `4 x log10(ratings + 1)` |
| `young_product` | 15 | released within the last 2 years |
| `measured_growth` | ≤ 15 | `5 x log10(Δratings + 1)` against the previous snapshot |
| `review_gaps` | ≤ 10 | complaint themes found in recent reviews |
| `approachable_scale` | 10 | 50 to 50,000 ratings: proven demand, not dominated |

Log scales stop a few huge apps from drowning out every niche. Rank gains are compared only
for the same (country, category, chart).

**Rules for evidence**: a grossing-chart position shows that an app makes money, not how much.
Revenue is never estimated as downloads x price. Store observations stay separate per
storefront, and summaries pick one representative per app. iOS and Android editions are not
merged by name, because a name does not prove identity.

### 4.3 Freelance scoring

Categories are ranked by freshness, project count, number of independent sources and bid
competition. Budgets stay **separate by currency and by hourly or fixed price**; they are
never summed across units. Search snippets and Fiverr seller gigs never count as buyer demand.

### 4.4 Taxonomy

`research/taxonomy.py` defines 27 app categories (plus uncategorised) and 22 freelance
categories, each with discovery terms and starter hypotheses. Every category gets a section in
the report, including those with no observations.

---

## 5. Reports

`research/reports.py` builds the PDFs with **ReportLab Platypus** (paragraphs, tables, page
breaks, embedded DejaVu or Arial TTF fonts so Unicode titles render). Untrusted text is
escaped before it enters ReportLab markup. Every report includes:

- the coverage line (`scan_days / expected_days`) and the health table of every source,
- the opportunities with their confidence and evidence links,
- per-category sections, including empty ones,
- JSON and per-category CSV exports next to the PDF.

---

## 6. Delivery

`research/delivery.py` sends one email per due period with exactly two PDF attachments.

```mermaid
flowchart TB
    KEY["key = recipient + period + start date + end date"] --> SEEN{"key in<br/>delivery.json?"}
    SEEN -->|yes, no --force| SKIP["skip: already delivered"]
    SEEN -->|no| CHECK["both PDFs exist?<br/>SMTP settings present?"]
    CHECK -->|no| FAIL["raise: the job fails visibly"]
    CHECK -->|yes| SEND["SMTP: STARTTLS on 587 or<br/>implicit TLS on 465;<br/>deterministic Message-ID"]
    SEND --> REC["write ledger entry<br/>(atomic) + commit"]
```

- **Idempotency**: the ledger key is the recipient plus the period and its dates. A rerun of
  the same day does not send the same report again.
- **Deterministic `Message-ID`** derived from the same key, so a mail client can recognise a
  duplicate as the same message.
- **TLS always**: `ssl.create_default_context()` with STARTTLS or implicit TLS. The password
  comes only from the environment.
- **Honest limit**: if the process crashes after the SMTP server accepts the message and
  before the ledger is written, a rerun can send a duplicate. That is the at-least-once
  window, and the README states it.

---

## 7. Scheduling and CI

`.github/workflows/research.yml`:

| Step | Detail |
|---|---|
| Trigger | cron `17 2 * * *` (07:17 Asia/Karachi), or manual with `period`, `dry_run`, `quick` |
| Guard | `quick` requires `dry_run`, so a reduced scan can never become a production baseline |
| Tests first | `python -m unittest discover -s tests`; a failing test stops the run before collection |
| Browser | `playwright install --with-deps chromium`, `continue-on-error` (HTTP-only still works) |
| Collect → report | the report step runs even if some sources failed |
| Artifacts | PDFs, JSON, CSV, snapshots; kept 90 days |
| Persist | commit snapshots, `pull --rebase`, push |
| Email | only after success, and never in `dry_run` |
| Persist receipts | commit `data/delivery.json` |

A separate `tests.yml` runs the 22 unit tests on pull requests and on pushes that change code
or config. They pin the rules that keep the reports honest: calendar and leap-year
boundaries, time zones, first observation is not growth, currencies and hourly budgets are
never combined, seller gigs are not buyer demand, retries cannot mark a source healthy,
revenue imports need provenance, the browser budget is shared, PDFs render untrusted text,
and email needs credentials and exactly two PDFs.

---

## 8. Design decisions and trade-offs

| Decision | Alternative | Why | Cost |
|---|---|---|---|
| GitHub Actions as scheduler and runner | VM + cron | free, logs and artifacts per run, secrets built in | 110-minute job limit; schedules can start late |
| Snapshots in git | PostgreSQL / object storage | versioned, zero hosting, every run has history | repository growth (~9 MB/day) |
| Thread per source + per-host pacing | async | simple, blocking libraries work as they are | threads idle while waiting |
| Deterministic scoring, no LLM | LLM summaries | explainable, reproducible, free | hypotheses are templates, not insight |
| Evidence labels and health in every report | clean-looking reports | gaps cannot pass as quiet markets | longer reports |
| HTTP first, browser only as fallback within a budget | always use a browser | fast and light; polite to sites | some pages need the fallback |
| Ledger for email delivery | send on every run | reruns are safe | small at-least-once window |

---

## 9. Next steps

- **Move snapshots out of git.** Write them to object storage (R2 or S3) as Parquet,
  partitioned by date. Keep only a small index in git. Query history with DuckDB.
- **Close the duplicate-send window.** Write a "sending" entry before SMTP and reconcile on the
  next run, or use a provider API that accepts an idempotency key.
- **Entity resolution across stores.** Match iOS and Android editions by developer, bundle id
  patterns and website, not by name.
- **Source contract tests.** Run a live check per source on a schedule and alert when a parser
  returns nothing for a source that used to have data.
- **Optional LLM layer** that only summarises collected evidence and cites record ids, so its
  claims stay checkable.

---

## 10. Repository map

```
research/
  __main__.py    CLI: scan, report, email, run
  core.py        HTTP client (pacing, retries, budget, health), records, atomic JSON I/O, SSRF guard
  sources.py     collectors per source and the parallel collect()
  scraping.py    Scrapling page fetcher with a budgeted browser fallback
  taxonomy.py    app and freelance categories, discovery terms, hypotheses
  analysis.py    windows, due periods, scoring, report building
  reports.py     ReportLab PDFs, JSON and CSV export
  delivery.py    SMTP delivery with an idempotent ledger
data/
  snapshots/     daily compressed evidence (schema v3)
  delivery.json  delivery receipts
tests/           unit tests
legacy/          the earlier geospatial-trend scanner (archived; old snapshots in snapshots/)
config.json      markets, budgets, timeouts, sources, recipients
```
