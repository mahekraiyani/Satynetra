# Satya Netra — Government Scheme Fraud Detection

A FastAPI + vanilla JS dashboard for cross-scheme fraud detection across MNREGA, PM-Kisan, and PDS using rule-based anomaly detectors combined with Isolation Forest ML scoring.

---

## Tech Stack

- **Backend:** Python, FastAPI, Pandas, scikit-learn, NetworkX, RapidFuzz
- **Frontend:** Vanilla JS (ES modules), HTML5, CSS3
- **ML Model:** Isolation Forest (unsupervised anomaly detection)

---

## Project Structure

```
satya-netra/
├── app/
│   ├── __init__.py
│   ├── api.py              # FastAPI routes
│   ├── config.py           # Typed configuration (Pydantic)
│   ├── preprocessing.py    # Data cleaning and normalisation
│   ├── matching.py         # Fuzzy identity variation matching
│   ├── anomaly_rules.py    # Rule-based anomaly detectors
│   ├── graph_features.py   # Entity graph + feature engineering
│   ├── model.py            # Isolation Forest scoring
│   ├── scoring.py          # Rule + model weighted final score
│   └── pipeline.py         # End-to-end orchestration
├── frontend/
│   ├── index.html
│   ├── styles.css
│   └── src/
│       ├── main.js
│       └── api.js
├── sample_data/
│   ├── mnrega_sample.csv
│   ├── pm_kisan_sample.csv
│   ├── pds_sample.csv
│   ├── death_records_upload_sample.csv
│   └── death_records_sample.csv
├── config.sample.json
├── requirements.txt
├── start.bat               # One-click launcher (Windows)
└── start.sh                # One-click launcher (Linux/macOS)
```

---

## Quick Start

### Windows

```bat
start.bat
```

### Linux / macOS

```bash
chmod +x start.sh
./start.sh
```

Then open **http://127.0.0.1:5501** in your browser.

---

## Manual Setup

```bash
# 1. Create and activate virtual environment
python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate

# 2. Install dependencies
pip install -r requirements.txt

# 3. Start backend (Terminal 1)
uvicorn app.api:app --reload --port 8001

# 4. Start frontend (Terminal 2)
cd frontend
python -m http.server 5501
```

Open **http://127.0.0.1:5501** for the dashboard.  
Open **http://127.0.0.1:8001/docs** for the Swagger API docs.

---

## Using the Dashboard

1. **Upload & Config** — Upload the four scheme CSVs and (optionally) a `config.json`
2. **Run Detection** — Executes the full detection pipeline
3. **Dashboard** — KPIs, risk distribution chart, anomaly breakdown
4. **State Analysis** — State-wise fraud intensity ranked by average score
5. **Records Search** — Search and filter every scored beneficiary record
6. **ML Model** — Pipeline documentation, risk tiers, and rule weights

### Sample Test Files

Use these files from `sample_data/` to test the upload flow:

| Field | File |
|-------|------|
| `mnrega_file` | `sample_data/mnrega_sample.csv` |
| `pm_kisan_file` | `sample_data/pm_kisan_sample.csv` |
| `pds_file` | `sample_data/pds_sample.csv` |
| `death_records_file` | `sample_data/death_records_upload_sample.csv` |

---

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| `GET` | `/health` | Health check |
| `POST` | `/upload-data` | Upload scheme CSVs and optional config |
| `GET` | `/upload-status` | Check current upload state |
| `POST` | `/run-detection` | Execute the fraud detection pipeline |
| `GET` | `/fraud-results` | Retrieve all scored beneficiary records |
| `GET` | `/beneficiary/{id}` | Get a single beneficiary's full detail |
| `GET` | `/anomaly-summary` | Aggregated anomaly counts |
| `GET` | `/docs` | Swagger UI (interactive API docs) |

### `POST /upload-data` — Multipart Fields

| Field | Type | Required |
|-------|------|----------|
| `mnrega_file` | CSV | ✅ |
| `pm_kisan_file` | CSV | ✅ |
| `pds_file` | CSV | ✅ |
| `death_records_file` | CSV | ✅ |
| `config_json` | JSON | ❌ Optional |

---

## Detection Pipeline

```
CSV Upload
    │
    ▼
Preprocessing       ← normalise names, mobile, bank account, address
    │
    ▼
Cross-Scheme Matching  ← fuzzy-link beneficiaries across MNREGA / PM-Kisan / PDS
    │
    ▼
Graph Feature Engineering  ← entity graph, shared-resource cluster detection
    │
    ▼
Rule-Based Anomaly Signals ← 7 detectors (see below)
    │
    ▼
Isolation Forest    ← unsupervised ML scoring on 13 combined features
    │
    ▼
Final Fraud Score   ← rule_score × 0.6 + ml_score × 0.4 → Risk Tier
```

---

## Anomaly Detectors

| # | Detector | Description |
|---|----------|-------------|
| 1 | Same bank account | Multiple beneficiaries sharing one bank account |
| 2 | Same mobile number | Multiple beneficiaries sharing one mobile number |
| 3 | Identity variation | Fuzzy name + DOB + address similarity across schemes |
| 4 | Payment after death | Payment date falls after matched death record date |
| 5 | Age impossibility | Age outside scheme-specific min/max thresholds |
| 6 | Bank + mobile cluster | Beneficiaries sharing both bank account and mobile |
| 7 | Address duplication | Normalised address shared above threshold count |

---

## Graph Features (Isolation Forest Input)

| Feature | Description |
|---------|-------------|
| `num_schemes_enrolled` | Number of schemes a beneficiary appears in |
| `bank_shared_count` | Number of beneficiaries sharing the same bank account |
| `mobile_shared_count` | Number of beneficiaries sharing the same mobile number |
| `address_shared_count` | Number of beneficiaries sharing the same address |
| `bank_mobile_cluster_size` | Size of bank+mobile co-sharing cluster |
| `matched_death_record_flag` | 1 if matched to a death record |
| `payment_after_death_flag` | 1 if payment was received after death |
| `identity_variation_score` | Fuzzy similarity confidence score |
| `name_similarity_cluster_size` | Size of name-similarity cluster |
| `age_impossibility_flag` | 1 if age is outside scheme rules |
| `total_payments` | Total payment amount received |
| `recent_payment_frequency` | Frequency of recent payments |
| `cross_scheme_presence_flag` | 1 if enrolled in more than one scheme |

---

## Fraud Score Calculation

```
rule_score_100 = Σ(rule_weights for each triggered anomaly)
               + payment_after_death_bonus (if applicable)
               + high_severity_bonus (if 3+ anomalies triggered)

isolation_forest_score_norm_100 = ML anomaly score normalised to 0–100

final_fraud_score_out_of_100 = (rule_score_100 × 0.6)
                              + (isolation_forest_score_norm_100 × 0.4)
```

### Rule Weights

| Rule | Base Score |
|------|-----------|
| Payment after death | 45 pts + 25 bonus |
| Age impossibility | 18 pts |
| Bank + mobile cluster | 16 pts |
| Identity variation | 14 pts |
| Same bank account | 10 pts |
| Same mobile | 10 pts |
| Address duplication | 8 pts |
| 3+ anomalies triggered | +10 bonus |

### Risk Tiers

| Tier | Score Range | Typical Signals |
|------|-------------|-----------------|
| 🔴 Critical | 80 – 100 | Payment after death, confirmed identity fraud |
| 🟠 High | 60 – 79 | Identity variation, duplicate linkage cluster |
| 🟡 Medium | 35 – 59 | Shared bank/mobile, moderate anomaly signals |
| 🟢 Low | 0 – 34 | Normal status, no significant anomaly flags |

---

## Configuration

Copy `config.sample.json` and pass it as `config_json` at upload time to override defaults.

```json
{
  "thresholds": {
    "shared_bank_min_beneficiaries": 3,
    "shared_mobile_min_beneficiaries": 3,
    "shared_address_min_beneficiaries": 4,
    "fuzzy_name_similarity": 82,
    "address_similarity": 80
  },
  "age_rules": {
    "MNREGA":   { "min_age": 18, "max_age": 100 },
    "PM-Kisan": { "min_age": 18, "max_age": 95  },
    "PDS":      { "min_age": 0,  "max_age": 110 }
  },
  "iso_forest_contamination": 0.08,
  "iso_forest_random_state": 42,
  "scoring": {
    "rule_score_weight": 0.6,
    "model_score_weight": 0.4,
    "payment_after_death_bonus": 25,
    "high_severity_rule_bonus": 10
  }
}
```

---

## Example API Response

```json
{
  "beneficiary_id": "B001",
  "full_name": "Ramesh Kumar",
  "state": "Rajasthan",
  "district": "Jaipur",
  "schemes": ["MNREGA"],
  "triggered_anomalies": [
    "same_bank_account_multiple_beneficiaries",
    "possible_identity_variation",
    "payment_after_death"
  ],
  "anomaly_details": [
    {
      "type": "payment_after_death",
      "scheme": "MNREGA",
      "payment_date": "2026-02-11",
      "amount": 2100.0,
      "date_of_death": "2026-01-15"
    }
  ],
  "isolation_forest_score": 0.16,
  "final_fraud_score_out_of_100": 91.4,
  "risk_level": "Critical"
}
```

---

## License

This project is intended for government and research use in fraud detection across public welfare schemes.
