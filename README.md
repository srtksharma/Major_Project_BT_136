# LinkLens — Lightweight Phishing URL Detection Using Machine Learning

**LinkLens** is a full-stack, real-time phishing URL detection platform powered by machine learning. Users submit a URL (or a batch CSV/list of URLs) and receive a **Safe**, **Suspicious**, or **Phishing** verdict, a calibrated confidence score, per-feature explainability signals, and a structural URL breakdown—**without ever visiting or fetching the target website**.

---

## Table of Contents

- [Overview](#overview)
- [System Architecture](#system-architecture)
- [Key Features](#key-features)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Machine Learning Pipeline & Evaluation](#machine-learning-pipeline--evaluation)
- [API Reference](#api-reference)
- [Running Locally](#running-locally)
- [Deployment Guide](#deployment-guide)
- [Running Tests](#running-tests)
- [Security & Limitations](#security--limitations)
- [Contributors](#contributors)

---

## Overview

Phishing attacks rely on deceptive domain names, misleading paths, raw IP hosts, punycode lookalikes, and credential-harvesting keywords to trick users. Many detection approaches depend on crawling web pages or querying external WHOIS/reputation APIs, which introduces latency and privacy/security risks.

LinkLens solves this with a **URL-only feature extraction pipeline** paired with a **Histogram Gradient Boosting** classifier:

1. Extracts **26 numerical structural and lexical features** directly from the URL string.
2. Classifies the URL in real time via a **FastAPI** backend (`POST /api/scan`).
3. Generates plain-language **feature attribution signals** (`-1.0` protective to `+1.0` risky) explaining why the URL was flagged.
4. Persists scan history in **SQLite** and visualizes trends on a **Next.js** dashboard.

---

## System Architecture

```text
┌─────────────────────────────────────┐
│   Next.js 16 Frontend (Vercel)      │
│   /, /scan, /batch, /dashboard      │
└──────────────────┬──────────────────┘
                   │ HTTPS (JSON over REST)
                   │ POST /api/scan, GET /api/history
                   ▼
┌─────────────────────────────────────┐
│   FastAPI Backend (Render / Docker) │
│   • URL validation & normalization  │
│   • Sliding-window rate limiter     │
│   • 26-feature URL extractor        │
│   • Explainability signal engine    │
└──────────┬───────────────┬──────────┘
           │               │
           ▼               ▼
┌──────────────────┐ ┌────────────────┐
│  Scikit-learn    │ │  SQLite DB     │
│  HGB Classifier  │ │  linklens.db   │
│  (.joblib model) │ │  Scan history  │
└──────────────────┘ └────────────────┘
```

### Verdict Mapping

The FastAPI predictor ([`backend/app/ml/predictor.py`](backend/app/ml/predictor.py)) uses `predict_proba` from the trained `HistGradientBoostingClassifier` (plus an established-domain guardrail) and maps phishing probability to three verdicts:

- **`phishing`**: `prob_phish >= 0.65`
- **`suspicious`**: `0.35 <= prob_phish < 0.65`
- **`safe`**: `prob_phish < 0.35`

---

## Key Features

### Web Application (`frontend/`)
- **Single URL Scan (`/scan`)**: Animated, cancellable scan flow, needle confidence gauge, Simple/Technical feature-impact charts, URL Anatomy breakdown (scheme, subdomain, domain, TLD, port, path), and printable/downloadable reports.
- **Batch Scan (`/batch`)**: Upload CSV or paste lists (up to 500 URLs, concurrency of 3) with pause/resume/cancel, filtering, sorting, and CSV export.
- **Analytics Dashboard (`/dashboard`)**: Total scans, verdict breakdown, average confidence, trend charts, top risk signals, search, and history table.
- **Safe URL Display**: Scanned URLs are always rendered **defanged** (e.g., `hxxp://evil[.]com`) and never as clickable hyperlinks.
- **Demo / Live Switch**: Supports offline mock mode (`NEXT_PUBLIC_USE_MOCK=true`) or live backend mode (`NEXT_PUBLIC_USE_MOCK=false`).

### Backend & ML Service (`backend/`)
- **FastAPI + Uvicorn**: Async API with interactive Swagger (`/docs`) and ReDoc (`/redoc`).
- **Contract-Validated Schemas**: Pydantic v2 models matching the frontend's TypeScript types and Zod runtime schemas.
- **Explainability Engine**: Produces human-readable `ScanFeature` signals (e.g., established domain, HTTPS presence, suspicious TLDs, `@` symbol obfuscation, raw IP host, punycode `xn--`, URL shorteners, keyword count, and ML model probability contribution).
- **Rate Limiting**: In-memory sliding window middleware returning `429 Too Many Requests` with `Retry-After` headers.
- **SQLite Persistence**: Automatic table and index creation (`backend/data/linklens.db`) for history and `/api/stats`.

---

## Tech Stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | Next.js 16.4 (App Router), React 19, TypeScript 5, Tailwind CSS 4, shadcn/ui (Radix), Framer Motion, Recharts, TanStack Query, React Hook Form, Zod, Vitest |
| **Backend** | Python 3.13, FastAPI, Uvicorn, Pydantic v2, Starlette, python-dotenv, SQLite |
| **Machine Learning** | Scikit-learn (`1.9.1`), Joblib (`1.6.0`), Pandas, NumPy, Matplotlib |
| **Deployment** | Vercel (Frontend), Render / Docker (Backend + ML) |

---

## Project Structure

```text
Major_Project_BT_136/
├── backend/
│   ├── app/
│   │   ├── api/routes.py                  # /api/scan, /api/history, /api/stats, /api/health
│   │   ├── core/
│   │   │   ├── database.py                # SQLite persistence & stats queries
│   │   │   ├── rate_limiter.py            # Sliding-window rate limiter (429 + Retry-After)
│   │   │   └── security.py                # URL validation & normalization
│   │   ├── ml/
│   │   │   ├── predictor.py               # 26-feature extractor & model inference
│   │   │   └── explainability.py          # Feature attribution & plain-language signals
│   │   ├── schemas/scan.py                # Pydantic request/response contracts
│   │   ├── config.py                      # Env configuration & model/DB path resolution
│   │   └── main.py                        # FastAPI app, lifespan model loading, CORS
│   ├── data/                              # SQLite database directory (gitignored *.db)
│   ├── models/
│   │   └── phishing_url_only_model.joblib # Bundled model copy for standalone backend deploys
│   ├── tests/
│   │   ├── test_api.py                    # API integration tests
│   │   └── test_ml.py                     # ML feature & inference unit tests
│   ├── .dockerignore
│   ├── .env.example
│   ├── .python-version
│   ├── Dockerfile                         # Standalone backend Docker image
│   ├── README.md                          # Backend-specific documentation
│   ├── requirements.txt                   # Pinned ML & FastAPI dependencies
│   └── run.py                             # Uvicorn launcher
│
├── frontend/
│   ├── public/                            # sample.csv, sample-urls.txt
│   ├── src/
│   │   ├── app/                           # App Router pages (/, /scan, /batch, /dashboard, /about)
│   │   ├── components/                    # UI, scan, batch, dashboard, layout components
│   │   ├── hooks/                         # React Query hooks (use-scan, use-history)
│   │   ├── lib/                           # API client, Zod schemas, defang, CSV, mock engine
│   │   └── types/api.ts                   # Shared TypeScript API contract
│   ├── .env.example
│   ├── DEPLOYMENT.md                      # Vercel deployment guide
│   ├── INTEGRATION.md                     # Frontend–backend integration contract
│   ├── next.config.ts                     # Security headers & dynamic CSP connect-src
│   ├── package.json
│   └── README.md                          # Frontend-specific documentation
│
├── dataset/
│   ├── dataset_phishing.csv               # Original dataset (11,430 records, 89 columns)
│   └── cleaned_dataset.csv                # Preprocessed dataset (11,429 records, 81 features)
│
├── models/
│   ├── phishing_model.joblib              # Full-feature model (81 features)
│   └── phishing_url_only_model.joblib     # Production URL-only model (26 features)
│
├── results/
│   ├── evaluation.json                    # Full-feature model metrics
│   ├── model_comparison.csv               # Full-feature validation comparison
│   ├── confusion_matrix.png               # Full-feature confusion matrix
│   ├── url_only_evaluation.json           # URL-only model metrics
│   ├── url_only_model_comparison.csv      # URL-only validation comparison
│   └── url_only_confusion_matrix.png      # URL-only confusion matrix
│
├── src/
│   ├── audit_dataset.py                   # Dataset auditing checks
│   ├── feature_extraction.py              # Offline 26-feature URL extractor
│   ├── inspect_dataset.py                 # Dataset summary inspection
│   ├── predict_url.py                     # CLI prediction tool
│   ├── prepare_dataset.py                 # Data cleaning & preprocessing
│   ├── train_model.py                     # Train/evaluate full-feature models
│   ├── train_url_only_model.py            # Train/evaluate URL-only models
│   └── verify_saved_model.py              # Saved model sanity check
│
├── .dockerignore
├── .gitignore
├── .python-version
├── Dockerfile                             # Repo-root Docker image
├── app.py                                 # Legacy Flask prototype (port 5000)
├── render.yaml                            # Render Blueprint deployment config
├── start_backend.bat                      # Windows quick launcher for FastAPI backend
└── README.md
```

---

## Machine Learning Pipeline & Evaluation

### Dataset & Split
- **Source**: Public Kaggle phishing URL dataset ([`dataset/dataset_phishing.csv`](dataset/dataset_phishing.csv)), originally **11,430** rows (`5,715` legitimate, `5,715` phishing).
- **Cleaned Dataset**: **11,429** unique URLs after deduplication (`0` = Legitimate, `1` = Phishing).
- **Split**: 70% training / 15% validation / 15% held-out test (`1,715` test samples, stratified, `random_state=42`).
- **Selection Criterion**: Validation phishing-class F1-score; the best model is refit on `train + validation` before final test evaluation.

### 1. URL-Only Model (Used in Production)

Extracts **26 features** directly from the URL string without making any network requests:
- **Length features**: `url_length`, `hostname_length`, `path_length`, `query_length`
- **Character counts & ratios**: `dot_count`, `hyphen_count`, `at_count`, `question_mark_count`, `ampersand_count`, `equals_count`, `underscore_count`, `percent_count`, `slash_count`, `colon_count`, `digit_count`, `digit_ratio`
- **Structural & lexical indicators**: `uses_https`, `host_is_ip`, `has_port`, `approximate_subdomain_count`, `has_punycode`, `suspicious_keyword_count`, `uses_shortener`, `http_token_in_path`, `has_query`, `has_fragment`

**Validation Comparison (`results/url_only_model_comparison.csv`):**

| Model | Val Accuracy | Phishing Precision | Phishing Recall | Phishing F1 |
| --- | ---: | ---: | ---: | ---: |
| **Histogram Gradient Boosting** *(Selected)* | 86.17% | 84.91% | 87.98% | **86.42%** |
| Extra Trees | 86.41% | 87.32% | 85.18% | 86.24% |
| Random Forest | 86.00% | 85.91% | 86.11% | 86.01% |
| Logistic Regression | 80.05% | 82.64% | 76.08% | 79.22% |

**Held-Out Test Results (`results/url_only_evaluation.json`):**
- **Test Accuracy:** `87.06%`
- **Phishing Precision:** `85.88%`
- **Phishing Recall:** `88.68%`
- **Phishing F1-Score:** `87.26%`

### 2. Full-Feature Model (Offline Benchmark)

Uses all **81 pre-extracted dataset features** (including HTML/domain metadata not available from a raw URL string alone).

**Held-Out Test Results (`results/evaluation.json`):**
- **Selected Model:** Histogram Gradient Boosting
- **Test Accuracy:** `97.43%`
- **Phishing Precision:** `97.66%`
- **Phishing Recall:** `97.20%`
- **Phishing F1-Score:** `97.43%`

---

## API Reference

Full schema details are documented in [`backend/README.md`](backend/README.md) and [`frontend/INTEGRATION.md`](frontend/INTEGRATION.md).

| Method | Endpoint | Description |
| --- | --- | --- |
| `POST` | `/api/scan` | Analyze a URL and persist the `ScanResult` (`verdict`, `confidence`, `features`) |
| `GET` | `/api/history` | List past scans, most recent first (up to `MAX_HISTORY_LIMIT`, default `1000`) |
| `GET` | `/api/history/{scan_id}` | Fetch a single scan record by ID |
| `DELETE` | `/api/history` | Clear stored scan history |
| `GET` | `/api/stats` | Aggregated verdict counts, percentages, and average confidence |
| `GET` | `/api/health` | Detailed health status (`model`, `feature_count`, `database`, `version`) |
| `GET` | `/health` | Root health probe (`model_ready`, `model_name`) |

**Example Request (`POST /api/scan`):**
```json
{
  "url": "https://example.com/login"
}
```

**Example Response (`200 OK`):**
```json
{
  "id": "scan_8f1a2b3c4d5e",
  "url": "https://example.com/login",
  "verdict": "safe",
  "confidence": 92.5,
  "scannedAt": "2026-11-24T08:30:00.000Z",
  "features": [
    {
      "name": "HTTPS",
      "value": "Present",
      "impact": -0.3,
      "description": "The connection is encrypted. That protects data in transit, but says nothing about who owns the site."
    }
  ]
}
```

---

## Running Locally

### Prerequisites
- **Python 3.13** (3.10+ compatible if retraining the model in that environment)
- **Node.js 20+** and **npm**

### 1. Start the Backend (FastAPI)

```bash
cd backend
pip install -r requirements.txt
cp .env.example .env   # Optional; defaults work locally
python run.py
```
On Windows, you can also run `start_backend.bat`.

- API Server: `http://localhost:8000`
- Swagger UI: `http://localhost:8000/docs`
- Health Check: `http://localhost:8000/health`

### 2. Start the Frontend (Next.js)

```bash
cd frontend
npm install
```

Create `frontend/.env.local` to connect to the local backend:
```env
NEXT_PUBLIC_USE_MOCK=false
NEXT_PUBLIC_API_URL=http://localhost:8000
```

Run the dev server:
```bash
npm run dev
```
Open `http://localhost:3000`.

### 3. CLI Prediction & Model Retraining (Optional)

Run CLI inference:
```bash
python src/predict_url.py
```

Retrain the URL-only model from `dataset/dataset_phishing.csv`:
```bash
python src/train_url_only_model.py
```
*(If you retrain the model, also copy `models/phishing_url_only_model.joblib` to `backend/models/phishing_url_only_model.joblib` if deploying `backend/` standalone.)*

---

## Deployment Guide

### Backend + ML (Render / Docker)

> **Important:** Run Uvicorn with `--workers 1` while using the in-memory `SlidingWindowRateLimiter` and local SQLite database.

#### Option A: Render
Use [`render.yaml`](render.yaml) (via **New + → Blueprint**) or create a **Web Service** pointing to the repository:
- **Root Directory:** *(leave blank)*
- **Build Command:** `pip install -r backend/requirements.txt`
- **Start Command:** `uvicorn app.main:app --app-dir backend --host 0.0.0.0 --port $PORT --workers 1`
- **Health Check Path:** `/health`
- **Environment Variables:**
  - `PYTHON_VERSION` = `3.13.7`
  - `CORS_ORIGINS` = `https://<your-frontend-domain>.vercel.app` *(exact origin, no trailing `/`)*
  - `RATE_LIMIT_REQUESTS` = `120`
  - `RATE_LIMIT_WINDOW_SECONDS` = `60`
  - `RATE_LIMIT_RETRY_AFTER` = `30`
  - `MAX_HISTORY_LIMIT` = `1000`
  - `DATABASE_PATH` = *(optional; point to a mounted persistent disk such as `/data/linklens.db` so scan history survives redeploys)*

#### Option B: Docker
Build from repo root using [`Dockerfile`](Dockerfile), or from `backend/` using [`backend/Dockerfile`](backend/Dockerfile):
```bash
docker build -t linklens-backend .
docker run -p 8000:8000 -e CORS_ORIGINS="https://<your-frontend-domain>.vercel.app" linklens-backend
```

### Frontend (Vercel)

See [`frontend/DEPLOYMENT.md`](frontend/DEPLOYMENT.md) for full details. In **Vercel → Settings → Environment Variables**:
```env
NEXT_PUBLIC_USE_MOCK=false
NEXT_PUBLIC_API_URL=https://<your-deployed-backend-origin>
```
Set **Root Directory** to `frontend`, then **Redeploy** (with build cache unchecked) because `NEXT_PUBLIC_*` values and the CSP `connect-src` directive in [`frontend/next.config.ts`](frontend/next.config.ts) are inlined at build time.

---

## Running Tests

### Backend ML & API Tests
```bash
cd backend
python tests/test_ml.py
python tests/test_api.py
```

### Frontend Tests & Checks
```bash
cd frontend
npm run lint
npx tsc --noEmit
npm test
```

---

## Security & Limitations

- **Academic / Decision-Support Use**: ML predictions are statistical estimates based on URL patterns learned from the training dataset and are not a guarantee that a URL is safe or malicious.
- **No Page Inspection**: URL-only inference avoids visiting malicious sites, which keeps scanning fast and safe, though purely content-based attacks on clean-looking domains may not be captured.
- **Ephemeral Storage on Free PaaS Tiers**: Without a persistent disk/volume (`DATABASE_PATH`), SQLite scan history resets when containers restart or redeploy.
- **Cold Starts**: Free container tiers that sleep after inactivity may take 30–50 seconds to wake on the first request.

---

## Contributors

- **Repository**: [srtksharma/Major_Project_BT_136](https://github.com/srtksharma/Major_Project_BT_136)
- **Additional Docs**:
  - [`backend/README.md`](backend/README.md)
  - [`frontend/README.md`](frontend/README.md)
  - [`frontend/INTEGRATION.md`](frontend/INTEGRATION.md)
  - [`frontend/DEPLOYMENT.md`](frontend/DEPLOYMENT.md)
