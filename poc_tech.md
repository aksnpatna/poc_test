# Trust & Safety Platform — Technical Requirements Document (Phase 1: Home Lab PoC)

**Audience:** implementing engineer/agent. This document is self-contained — you should not need the companion business doc to start building, though it's referenced for context: [Trust_Safety_Platform_Requirements.md](Trust_Safety_Platform_Requirements.md).

**Scope of this document:** Module A (Listing Scam Detector) and Module B (Local Business Trust Aggregator), Phase 1 home-lab PoC only. Cloud deployment notes are included but not the primary target.

**Delivery constraint:** complete Module A for manually pasted listing data first. Module B is an architecture and data-contract spike in Phase 1, not a second production feature. Do not build browser scraping, a browser extension, automated URL extraction or Google Places ingestion until their source-specific permissions and display/storage constraints are documented.

---

## 1. System Overview

Two modules share one backend and one database, built around a shared scoring core:

```mermaid
flowchart LR
    subgraph Client
        CLI[CLI or local web UI]
    end
    CLI --> API[FastAPI backend]
    API --> CLS[Text classifier service]
    API --> IMGSVC[Image hash service]
    API --> PRICE[Price anomaly service]
    API --> REVSVC[Review authenticity service]
    API --> VERSVC[Business verification service]
    API --> LLM[Local LLM via Ollama - explanation generation]
    API --> DB[(Postgres)]
    VERSVC --> ABN[ABN Lookup API]
    REVSVC --> SRC[Source adapters with retention and attribution policies]
    SRC --> GPLACES[Google Places API]
```

## 2. Repository Structure

```
trust-safety-platform/
├── docker-compose.yml
├── .env.example
├── requirements.txt
├── pyproject.toml              # black/ruff config
├── app/
│   ├── main.py                 # FastAPI app entrypoint
│   ├── config.py               # env var loading (pydantic-settings)
│   ├── db/
│   │   ├── models.py           # SQLAlchemy models
│   │   ├── session.py
│   │   └── migrations/         # alembic
│   ├── modules/
│   │   ├── listing_scanner/
│   │   │   ├── router.py       # Module A endpoints
│   │   │   ├── classifier.py   # text scam classifier
│   │   │   ├── image_hash.py   # image similarity
│   │   │   └── price_anomaly.py
│   │   └── business_trust/
│   │       ├── router.py       # Module B endpoints
│   │       ├── verification.py # ABN lookup
│   │       ├── review_fetch.py # Google Places integration
│   │       └── review_authenticity.py
│   ├── shared/
│   │   ├── explain.py          # LLM explanation generation (Ollama client)
│   │   └── scoring.py          # weighted-aggregation helper used by both modules
│   │   ├── evidence.py         # source-aware evidence records and redaction
│   │   └── source_policy.py    # retention, attribution and display constraints
│   └── schemas.py               # pydantic request/response models
├── data/
│   ├── training/
│   │   ├── listings_labelled.csv
│   │   └── README.md            # labelling instructions
│   └── image_hash_index/        # local dev fallback storage
├── docs/
│   └── source-register.md       # one approved data-use record per external source
└── tests/
    ├── test_classifier.py
    ├── test_image_hash.py
    ├── test_price_anomaly.py
    └── test_review_authenticity.py
```

## 3. Tech Stack (pin these versions in `requirements.txt`)

| Component | Choice | Notes |
|---|---|---|
| Language | Python 3.11+ | |
| API framework | FastAPI + Uvicorn | |
| DB | PostgreSQL 16 (Docker) | add `pgvector` extension for future embedding search |
| ORM | SQLAlchemy 2.x + Alembic | migrations required from day one |
| Text classifier | scikit-learn (`TfidfVectorizer` + `LogisticRegression`) for v1 baseline; upgrade path to a fine-tuned small transformer (e.g., `distilbert-base-uncased`) once labelled data > ~1000 rows | Start simple — do not reach for a transformer before the baseline is built and evaluated |
| Image similarity | `imagehash` (perceptual hash, `phash`) + Pillow | store hash as a string column; Hamming distance for similarity |
| LLM (explanations) | Local via Ollama, model `llama3.1:8b` or similar quantized model | zero per-call cost; swap to hosted API only if local quality is insufficient |
| Config | `pydantic-settings`, `.env` file (never commit `.env`) | |
| Testing | `pytest` | |
| Lint/format | `ruff` + `black` | |
| Containerization | Docker Compose (Postgres + app) | |

## 4. Environment Setup

`.env.example`:
```
DATABASE_URL=postgresql://trust:trust@localhost:5432/trust_safety
ABN_LOOKUP_GUID=<register free at https://abr.business.gov.au/Tools/WebServices>
GOOGLE_PLACES_API_KEY=<from Google Cloud Console, restrict key to Places API>
OLLAMA_HOST=http://localhost:11434
OLLAMA_MODEL=llama3.1:8b
ENABLE_LLM_EXPLANATIONS=false
MAX_REMOTE_IMAGE_BYTES=10485760
LOG_LEVEL=INFO
```

`docker-compose.yml` (Postgres only — run the API and Ollama directly on host for PoC, or add them as services later):
```yaml
services:
  db:
    image: postgres:16
    environment:
      POSTGRES_USER: trust
      POSTGRES_PASSWORD: trust
      POSTGRES_DB: trust_safety
    ports:
      - "5432:5432"
    volumes:
      - pgdata:/var/lib/postgresql/data
volumes:
  pgdata:
```

Setup steps:
1. `docker compose up -d`
2. `pip install -r requirements.txt`
3. `ollama pull llama3.1:8b` (or a smaller model if hardware constrained, e.g. `phi3:mini`)
4. `alembic upgrade head`
5. `uvicorn app.main:app --reload`

## 5. Database Schema (DDL — implement via Alembic migrations, not raw SQL in app code)

```sql
-- Shared
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email TEXT UNIQUE NOT NULL,
    created_at TIMESTAMPTZ DEFAULT now()
);

-- Module A: Listing Scanner
CREATE TABLE listings (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    source_url TEXT,
    title TEXT,
    description TEXT,
    price NUMERIC,
    category TEXT,
  region TEXT,
    scraped_at TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE listing_images (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    listing_id UUID REFERENCES listings(id) ON DELETE CASCADE,
    image_url TEXT,
    phash TEXT NOT NULL          -- 64-bit perceptual hash as hex string
);
CREATE INDEX idx_listing_images_phash ON listing_images(phash);

CREATE TABLE listing_scores (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    listing_id UUID REFERENCES listings(id) ON DELETE CASCADE,
    text_score NUMERIC,           -- 0-100, higher = more scam-like
    image_dup_score NUMERIC,      -- 0-100
    price_anomaly_score NUMERIC,  -- 0-100
    aggregate_score NUMERIC,      -- weighted combination
    verdict TEXT CHECK (verdict IN ('green','amber','red')),
    confidence TEXT CHECK (confidence IN ('limited','moderate','high')),
    score_version TEXT NOT NULL,
    explanation TEXT,             -- LLM-generated plain-language reason
    scored_at TIMESTAMPTZ DEFAULT now()
);

  CREATE TABLE evidence_items (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    subject_type TEXT NOT NULL CHECK (subject_type IN ('listing','business')),
    subject_id UUID NOT NULL,
    signal_type TEXT NOT NULL,
    value_json JSONB NOT NULL,
    source_name TEXT NOT NULL,
    source_url TEXT,
    collected_at TIMESTAMPTZ NOT NULL DEFAULT now(),
    expires_at TIMESTAMPTZ,
    display_attribution TEXT,
    model_or_rule_version TEXT NOT NULL
  );
  CREATE INDEX idx_evidence_items_subject ON evidence_items(subject_type, subject_id);

CREATE TABLE listing_reports (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    listing_id UUID REFERENCES listings(id) ON DELETE CASCADE,
    reported_by UUID REFERENCES users(id),
    was_scam BOOLEAN,             -- user feedback, feeds retraining
    comment TEXT,
    created_at TIMESTAMPTZ DEFAULT now()
);

-- Module B: Business Trust Aggregator
CREATE TABLE businesses (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name TEXT NOT NULL,
    abn TEXT,
    category TEXT,
    suburb TEXT,
    google_place_id TEXT,
    is_verified BOOLEAN DEFAULT FALSE,
    claimed_by UUID REFERENCES users(id),
    created_at TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE business_reviews (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    business_id UUID REFERENCES businesses(id) ON DELETE CASCADE,
    source TEXT,                  -- 'google', 'facebook'
    rating NUMERIC,
    review_text TEXT,
    review_time TIMESTAMPTZ,
    fetched_at TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE business_trust_scores (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    business_id UUID REFERENCES businesses(id) ON DELETE CASCADE,
    identity_score NUMERIC,       -- 0-100, from ABN verification match
    review_authenticity_score NUMERIC, -- 0-100
    review_volume_score NUMERIC,
    aggregate_score NUMERIC,
    confidence TEXT CHECK (confidence IN ('limited','moderate','high')),
    score_version TEXT NOT NULL,
    explanation TEXT,
    scored_at TIMESTAMPTZ DEFAULT now()
);

CREATE TABLE moderation_cases (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  subject_type TEXT NOT NULL CHECK (subject_type IN ('listing','business')),
  subject_id UUID NOT NULL,
  case_type TEXT NOT NULL CHECK (case_type IN ('report','appeal','data_correction')),
  status TEXT NOT NULL CHECK (status IN ('new','in_review','resolved','rejected')),
  submitted_by UUID REFERENCES users(id),
  submission_json JSONB NOT NULL,
  decision TEXT,
  decided_by UUID REFERENCES users(id),
  decided_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ DEFAULT now()
);
```

Enable `pgcrypto` in the first migration before using `gen_random_uuid()`. Do not persist a third-party review's text or author data in `business_reviews` until the relevant source register explicitly permits the required storage period and display method. For the initial Google Places adapter, persist a place ID plus permitted derived, non-review signals and render any review content only with its required attribution and source link.

## 6. API Specification

### Module A

**POST `/api/v1/listings/scan`**
Request:
```json
{ "source_url": "https://...", "title": "string", "description": "string", "price": 1200.0, "category": "used_electronics", "region": "Sydney", "image_urls": ["https://..."] }
```
Response:
```json
{
  "listing_id": "uuid",
  "text_score": 72.0,
  "image_dup_score": 90.0,
  "price_anomaly_score": 40.0,
  "aggregate_score": 78.0,
  "verdict": "red",
  "confidence": "moderate",
  "coverage": ["text pattern", "image similarity", "price comparison"],
  "not_checked": ["ownership", "payment destination"],
  "explanation": "This listing shares wording with 3 other reported scam listings and its images were found duplicated across 2 unrelated listings.",
  "top_flags": ["urgent wire transfer request", "duplicate image found in listing abc123"]
}
```

**POST `/api/v1/listings/{id}/report`**
```json
{ "was_scam": true, "comment": "optional string" }
```

### Module B

**GET `/api/v1/businesses/search?category=plumber&suburb=Parramatta`**
Response: array of business summaries with `aggregate_score`.

**GET `/api/v1/businesses/{id}/trust-score`**
```json
{
  "business_id": "uuid",
  "identity_score": 100,
  "review_authenticity_score": 65,
  "review_volume_score": 80,
  "aggregate_score": 82,
  "explanation": "Business registration verified (ABN active since 2018). Reviews show a normal distribution over time with no burst pattern detected.",
  "is_verified": true
}
```

**POST `/api/v1/businesses/{id}/claim`** — starts OTP verification flow (email/phone match against ABN registration contact where available).

The ABN Lookup service should establish that an ABN/name/status match exists; it does not supply a contact channel that can be trusted for claim OTP. For the PoC, make claiming a manual admin workflow. For a later automated flow, verify control of a business-owned domain/email or obtain documentary evidence and record the evidence type and reviewer decision.

All endpoints: return `422` with field-level errors on invalid input (pydantic validation), `429` on rate-limit breach, never return raw stack traces to the client (log server-side only).

## 7. AI/ML Component Specifications

### 7.1 Text scam classifier (`listing_scanner/classifier.py`)
- **v1 (PoC baseline)**: TF-IDF vectorizer + Logistic Regression, trained on `data/training/listings_labelled.csv` (columns: `text`, `label` where label ∈ {`scam`,`legit`}).
- Seed the initial ~150–300 rows from: (a) publicly published Scamwatch example scam listing text, (b) manually collected legitimate listings from real portals, (c) your own synthetic-but-realistic scam examples for pattern diversity.
- Maintain a source, collection date, licence/permission note and label rationale for every row. Keep synthetic examples in a separately tagged split; never allow synthetic samples to enter the held-out test set used for external performance claims.
- Output: probability of `scam` class × 100 → `text_score`. Also return top TF-IDF-weighted tokens contributing to the score for the `top_flags` explanation.
- Evaluation: hold out 20% stratified test split; track precision/recall — prioritize **recall on scam class** (missing a scam is worse than a false alarm), but report both.
- Upgrade path: once >1000 labelled rows exist, fine-tune a small transformer; do not attempt this before the baseline is working end-to-end.

### 7.2 Image duplicate detection (`listing_scanner/image_hash.py`)
- Compute perceptual hash (`imagehash.phash`) for every image in a listing.
- On new listing scan: compute Hamming distance against hashes belonging to a different listing; distance ≤ 8 (tune empirically) = likely duplicate.
- Use the 64-bit hash distance: `image_dup_score = max(0, 100 * (1 - min_hamming_distance / 64))`; no candidate hash means `null`, not a score of zero.
- Download remote images only after URL allow-listing and DNS/IP validation; reject private, loopback and link-local addresses, redirects to those addresses, unsupported media types and payloads above `MAX_REMOTE_IMAGE_BYTES`.
- Store hashes as hex strings; a b-tree index on `phash` is sufficient at PoC scale (no need for pgvector until image volume is large).

### 7.3 Price anomaly (`listing_scanner/price_anomaly.py`)
- Maintain a rolling median + IQR per (`category`,`region`) from stored listings. Add an optional `condition` grouping when the selected category has reliable condition data.
- Flag if price is outside `median ± 1.5*IQR` (standard Tukey outlier rule); score scales with distance from the bound.
- Cold-start handling: if fewer than ~10 comparable listings exist for that category/region, fall back to category-only median and lower confidence weight in the aggregate.
- Return `null` with `not_checked` when neither comparison set is adequate. Do not manufacture a low-risk score from absent price evidence.

### 7.4 Review authenticity (`business_trust/review_authenticity.py`)
- **Burst detection**: bucket reviews by day; flag if any single day's review count is a statistical outlier (z-score > 3) relative to the business's own historical daily average.
- **Near-duplicate detection**: TF-IDF cosine similarity between review texts; flag clusters with similarity > 0.85 as likely coordinated/fake.
- Combine both into `review_authenticity_score` (start with equal weighting, tune later).
- Label this output "review-pattern signals", not "fake reviews." The ACCC treats bursts and similar language as indicators that require an adequate basis, not proof. Show the observations and preserve a correction/appeal path.

### 7.5 LLM explanation generation (`shared/explain.py`)
- Call local Ollama model with a strict template — **the LLM only narrates scores that were already computed deterministically; it must never invent a score itself.**
- Example prompt template:
```
You are explaining a fraud-risk score to a non-technical user in one or two short sentences.
Facts (do not add anything not listed here):
- Text pattern score: {text_score}/100
- Top flagged phrases: {top_flags}
- Image duplicate score: {image_dup_score}/100
- Price anomaly score: {price_anomaly_score}/100
Write a plain-language, neutral explanation. Do not use the words "scam" or "fraud" definitively — say it "shares characteristics with" known patterns.
```
- Set `temperature` low (e.g., 0.2) for consistency; add a regex/keyword post-check that rejects/rewrites output containing definitive accusations (e.g., "this is a scam") to enforce the disclaimer language from the business doc's risk section.
- Make the deterministic template explanation the default and keep the LLM behind `ENABLE_LLM_EXPLANATIONS`. If the model is unavailable, slow or fails validation, return the template explanation; a result must never fail because a local LLM is unavailable.

### 7.6 Weighted aggregation (`shared/scoring.py`)
- Start with simple fixed weights (e.g., Module A: 50% text, 30% image, 20% price), documented in code as constants — do not hardcode magic numbers inline in route handlers.
- Log every score component per request so weights can be tuned from real data later.
- Calculate confidence independently of risk: based on available signal count, input completeness, data freshness and comparison-set size. Return `not_checked` rather than treating unavailable data as benign.
- Version each model, rule set, weight set and explanation template. Store the version in the score and evidence records so a past result can be reproduced or explained during an appeal.

## 8. External Integrations

| API | Purpose | Auth | Notes |
|---|---|---|---|
| ABN Lookup (abr.business.gov.au) | Business registration verification | Free GUID registration | Public AU government API, check current usage terms |
| Google Places API | Business reviews/ratings | API key, restrict to Places API + your IP/domain | Free tier credit — monitor quota, cache responses, respect Google's display/attribution requirements in ToS |
| Facebook Graph API (optional, later) | Additional review source | App review required for public page data access | Defer until Module B validated — adds approval-process overhead |

For every source, create a `docs/source-register.md` entry before its adapter is enabled. Required fields: source owner, endpoint, permitted use, collection method, required user-facing attribution/link, permitted retention, refresh/expiry, rate limits/cost, removal route, owner, and review date. Google Places has caching restrictions; place IDs are an explicit exception, while reviews have author-attribution and source-link requirements when displayed. The adapter must enforce its register policy, rather than relying on developer memory.

## 9. Security Requirements

- Sanitize/escape all scraped listing text and review text before storage and before rendering in any UI (stored XSS risk) — never render raw HTML from external sources.
- Store all secrets (API keys, DB credentials) in `.env`, excluded via `.gitignore`; never commit real keys, even in a PoC repo.
- Rate-limit public-facing endpoints (e.g., `slowapi` middleware) to prevent abuse of the scan endpoint.
- Validate all incoming request bodies strictly via pydantic schemas; reject unexpected fields.
- Treat user-supplied listing URLs and image URLs as untrusted network inputs: prevent server-side request forgery, cap redirect depth/response size/timeouts, and process downloads outside the API request thread.
- Separate public account access from admin/moderator access. Require authenticated, audited moderator decisions for reports, appeals and manual business claims.
- Store reports and review text as potentially personal information; define retention/deletion rules and a privacy request workflow before collecting user reports publicly.
- Do not log full review/email content in application logs — log IDs and scores only.
- Pin dependency versions in `requirements.txt` and run `pip-audit` (or similar) periodically.

## 10. Testing Requirements

- Unit tests for each scoring component (`test_classifier.py`, `test_image_hash.py`, `test_price_anomaly.py`, `test_review_authenticity.py`) using small fixed fixture datasets with known expected outputs.
- Integration test for `/api/v1/listings/scan` using a mocked classifier/image service (no external network calls in CI).
- Contract tests for each source adapter that assert it applies required attribution, blocks expired cached data and does not persist fields prohibited by the source register.
- Security tests for URL validation: loopback/private IP, DNS rebinding, excessive redirects, oversized image, HTML response masquerading as an image and malformed image data.
- Golden-result tests: a fixed scan input must preserve its recorded score/version/evidence payload when the active model changes.
- Target: every scoring function must have at least one test asserting monotonic behaviour (e.g., a listing with more scam phrases scores higher than one with fewer), not just exact-value assertions, since ML outputs will drift as the model is retrained.

## 11. Phase 1 PoC Deliverables Checklist

- [ ] Docker Compose Postgres running locally with Alembic migrations applied
- [ ] `/api/v1/listings/scan` working end-to-end with baseline classifier + image hash + price anomaly
- [ ] Results show evidence, confidence, coverage and `not_checked` signals; no output is presented as a safety guarantee
- [ ] Source register completed for every enabled external API or dataset
- [ ] `/api/v1/businesses/{id}/trust-score` technical spike working with ABN Lookup; add review-source data only after the corresponding source-register approval
- [ ] Local LLM (Ollama) generating explanations for both modules
- [ ] Labelled dataset of 150+ listings and reviews committed under `data/training/`
- [ ] Test suite passing (`pytest`)
- [ ] URL/security and source-policy contract tests passing
- [ ] Manual moderation and appeal case is recorded end-to-end with an audit decision
- [ ] Short screen-recorded demo of both modules against real (public) example listings/businesses

## 12. Phase 2 Cloud Notes (brief — not the current build target)

- Swap Docker Postgres for a managed Postgres instance with `pgvector` enabled.
- Move Ollama to a small GPU VM, or replace with a hosted LLM API behind the same `shared/explain.py` interface (keep the interface stable so swapping providers doesn't touch calling code).
- Add authentication (e.g., JWT via FastAPI security utils) before opening any endpoint publicly.
- Add a reverse proxy (Caddy/Traefik) + Cloudflare in front for TLS and basic DDoS/rate-limit protection.
