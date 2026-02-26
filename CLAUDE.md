# Instagram Analytics Platform

## Project Overview
Instagram analytics SaaS-lite tool. Users connect their own Instagram Business/Creator account via OAuth; the platform pulls post and account data, runs engagement analytics and NLP content analysis, and surfaces evidence-backed recommendations in a web dashboard.

**Core question this answers:** "What content is working, and exactly why?"

---

## Stack (locked in — do not suggest alternatives)

| Layer | Technology |
|---|---|
| Frontend | Next.js (App Router) + shadcn/ui + Recharts |
| Backend | FastAPI (Python 3.11+) |
| Auth | Auth.js (NextAuth) — email magic link + Google OAuth |
| Database | Supabase (PostgreSQL) |
| Token storage | Supabase Vault (encrypted) — Instagram tokens never touch the frontend |
| Scheduler | APScheduler `BackgroundScheduler` — no Celery, no Redis |
| NLP | spaCy + HuggingFace (`cardiffnlp/twitter-roberta-base-sentiment`) |
| Infrastructure | Docker Compose on VPS (Nginx + Next.js + FastAPI + Scheduler containers) |
| ML (deferred) | XGBoost + SHAP — only when 150+ posts exist |
| Vision API | Skipped — not in current scope |

---

## Architecture

```
User (browser)
  → Next.js frontend (port 3000)
  → FastAPI backend (port 8000, proxied via Nginx at /api/*)
  → Supabase (PostgreSQL + Vault)

APScheduler (separate container)
  → Instagram Graph API (200 calls/hour limit)
  → raw_responses table (write first, parse second)
  → posts, post_metrics, account_daily tables
```

**JWT flow:** Auth.js issues JWTs → Next.js passes Authorization header to FastAPI → FastAPI validates JWT, extracts `user_id`, scopes all DB queries.

**Token flow:** Meta OAuth → FastAPI → Supabase Vault (encrypted). `instagram_accounts` stores vault secret ID only. Raw token never stored in plain text, never sent to frontend.

---

## Multi-Tenancy Rules

- Every analytics table has an `ig_account_id` FK → `instagram_accounts.id` → `user_id`
- All FastAPI endpoints scope queries by the authenticated user's `ig_account_id`
- Supabase RLS policies enforce row-level isolation as a second layer
- Never query analytics tables without a `WHERE ig_account_id = ?` clause

---

## Database Schema (key tables)

```sql
users                  -- managed by Auth.js
instagram_accounts     -- user_id, ig_account_id, access_token_vault_ref, token_expiry
posts                  -- ig_account_id, post_id, timestamp, media_type, caption, hashtags
post_metrics           -- post_id, collected_at, likes, comments, saves, shares, reach, impressions
account_daily          -- ig_account_id, date, followers, profile_views, reach, impressions
content_tags           -- post_id, tag_source ('nlp'), tag_key, tag_value, confidence
hashtag_performance    -- hashtag, post_id, ig_account_id, reach_contribution, engagement_rate
raw_responses          -- ig_account_id, endpoint, fetched_at, response_json (JSONB)
scheduler_jobs         -- ig_account_id, last_run, next_run, status, error_message
```

**Note:** `ml_predictions` table does not exist yet — deferred to Phase 4.

---

## Engagement Formulas (use these exactly)

```python
engagement_rate = (likes + comments + saves + shares) / reach * 100

weighted_score = (likes*1 + comments*2 + saves*3 + shares*4) / reach
# saves and shares are higher-signal than likes
```

---

## FastAPI Endpoint Conventions

All analytics endpoints follow: `GET /analytics/{account_id}/{metric}`

- `/analytics/{id}/engagement` — summary + top posts by weighted score
- `/analytics/{id}/timing` — 7×24 matrix (day_of_week × hour → median engagement rate)
- `/analytics/{id}/content` — format breakdown, caption analysis, emoji analysis
- `/analytics/{id}/hashtags` — per-hashtag effectiveness table
- `/accounts/{id}/sync` — trigger manual ingestion run

All endpoints require a valid Auth.js JWT. Validate in `backend/routes/auth.py` middleware.

---

## Instagram Graph API Constraints

- **Rate limit:** 200 calls/hour per token. Batch and cache aggressively.
- **Historical data:** only ~30 days of insights available. Data not collected today is gone forever.
- **Pagination:** always follow `cursors.after` — never assume one page is complete.
- **Shares metric:** not always returned. Handle with `None` checks, default to 0.
- **Token expiry:** 60 days. Refresh job must run daily and alert 7 days before expiry.
- **Raw responses:** write the full JSON to `raw_responses` table BEFORE parsing. Always.

---

## Ingestion Pipeline Rules

1. Always write raw API response to `raw_responses` first
2. Then parse and upsert into `posts` / `post_metrics` / `account_daily`
3. First run: fetch all historical posts (paginate until exhausted)
4. Subsequent runs: incremental — fetch only posts/metrics since last `collected_at`
5. Scheduler runs at 2am UTC daily per connected account

---

## Recommendations Engine

Rules-based only (no ML). Computed fresh from current data each time. Format:
```python
{"rule": "post_more_reels", "headline": "Post more Reels", "evidence": "2.3× avg reach vs Images", "supporting_posts": [...]}
```

Example rules:
- Reels avg_reach > IMAGE avg_reach × 1.5 → recommend more Reels
- Best posting window used < 30% of posts → recommend timing change
- Caption with question has ER > avg × 1.3 → recommend question CTAs
- Top-performing content cluster is underused → recommend more of that cluster

---

## NLP Pipeline

- Run spaCy + HuggingFace on each caption once; store results in `content_tags`
- Sentiment model: `cardiffnlp/twitter-roberta-base-sentiment` (pos/neg/neutral)
- Topic modelling: TF-IDF vectorizer → KMeans (k=4–6, choose k via elbow method)
- Never re-run NLP on a post that already has `content_tags` rows — cache is permanent

---

## Frontend Conventions

- All API calls go through `frontend/lib/api.ts` typed fetch wrappers
- Auth session from `frontend/lib/auth.ts` (NextAuth config)
- Charts: Recharts only (AreaChart, BarChart, custom grid for heatmap)
- Components: shadcn/ui primitives (Card, Table, Badge, Button) for layout/UI
- Dashboard routes: `/dashboard`, `/dashboard/timing`, `/dashboard/content`, `/dashboard/recommendations`, `/dashboard/settings`

---

## Phase Status

| Phase | Weeks | Status | Milestone |
|---|---|---|---|
| 1 — Data Foundation | 1–2 | **Start here** | Posts in DB, scheduler running |
| 2 — Analytics Engine | 3–4 | Pending | FastAPI returning real analytics |
| 2.5 — Dashboard v1 | 5–6 | Pending | Live Next.js dashboard |
| 3 — NLP + Recommendations | 7–8 | Pending | Content insights + recommendations page |
| 4 — ML Predictions | Post-8-weeks | Deferred (need 150+ posts) | XGBoost engagement predictor |

---

## Critical Constraints

- **Do not use Streamlit** — the dashboard is Next.js
- **Do not use Celery or Redis** — scheduling is APScheduler only
- **Do not store Instagram tokens in plain text** — Supabase Vault only
- **Do not build the ML prediction model until 150+ posts exist** — use rules-based recommendations
- **Do not skip the `raw_responses` write step** — always archive raw API JSON before parsing
- **Do not query analytics tables without tenant scoping** — always filter by `ig_account_id`
- **Google Vision API is out of scope** — do not add it
