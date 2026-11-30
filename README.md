# ◈ TRUVEX — Intelligent Misinformation Analysis
<p align="center">
  <img src="assets/banner.png" alt="TRUVEX Banner" width="100%">
</p>

<p align="center">
  <strong>AI-Powered Multimodal Misinformation Detection</strong><br>
  Analyze claims, cross-examine evidence, and evaluate information credibility.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11%2B-blue.svg" alt="Python">
  <img src="https://img.shields.io/badge/FastAPI-0.109%2B-009688.svg" alt="FastAPI">
  <img src="https://img.shields.io/badge/Frontend-React%2018-61DAFB.svg" alt="React">
  <img src="https://img.shields.io/badge/Database-SQLite-003B57.svg" alt="SQLite">
  <img src="https://img.shields.io/badge/Testing-pytest-blue.svg" alt="pytest">
</p>

<p align="center">
  <a href="https://github.com/ISBANDURAHUMAN-R/TRUVEX/actions">
    <img src="https://github.com/ISBANDURAHUMAN-R/TRUVEX/actions/workflows/ci.yml/badge.svg" alt="TruVex AI CI">
  </a>
</p>

---

## ✴︎ About

TRUVEX is an AI-powered misinformation detection and claims verification system. It decomposes complex textual and multimodal assertions into testable atomic claims, cross-examines independent authoritative evidence in real time, computes veracity ratings, and renders dynamic claim-topology graphs using NetworkX.

## ❖ Key Features

- **Atomic Claim Extraction:** Deconstructs paragraphs into independent, testable assertions using entity parsing and dependency bounds.
- **Cross-Source Evidence Retrieval:** Queries trusted domain knowledge bases and authoritative indices to extract contradictory or corroborating evidence.
- **Topological Claim Graphs:** Builds directed claim-evidence trees using NetworkX to map propagation paths and logical contradictions.
- **Veracity & Risk Quantification:** Generates confidence scores from 0.0 to 1.0 and automated risk classifications: Verified, Disputed, Unsubstantiated, and Fabricated.
- **Interactive Intelligence Dashboard:** React 18, Tailwind CSS, and HTML5 Canvas interface with real-time telemetry meters and history persistence.
- **Enterprise OpenAPI Backend:** FastAPI REST API with interactive Swagger documentation and parameterized SQLite storage.
- **Automated Testing:** Test suite covering live analysis, status reporting, and edge-case handling.

## ➴ System Architecture

```mermaid
flowchart TD
    A["Input: Text / Article / Claim Assertion"]
    B["Claim Extractor & Entity Parser"]
    C["Multi-Source Evidence Retrieval Engine"]
    D["Veracity Scorer & Contradiction Analyzer"]
    E["Credibility Scoring Engine"]
    F["Graph Service - NetworkX Topology"]
    G["FastAPI Endpoints - OpenAPI / Swagger"]
    H["React & Tailwind Intelligence Dashboard"]

    A --> B
    B --> C
    C -->|"Authoritative Cross-Examination"| D
    C -->|"Domain Trust & Reputation Data"| E
    D --> F
    E --> F
    F --> G
    G --> H
```

## ➵ Quick Start

### 1. Verification via Python

```python
import requests

payload = {
    "text": "Recent reports assert that atmospheric carbon levels decreased by 30% globally this quarter."
}

response = requests.post("http://localhost:8000/api/analyze", json=payload)
data = response.json()

print(f"Veracity Score: {data['veracity_score']}")
print(f"Classification: {data['verdict']}")
print(f"Evidence Sources: {len(data['evidence'])}")
```

### 2. Verification via cURL

```bash
curl -X POST "http://localhost:8000/api/analyze" \
  -H "Content-Type: application/json" \
  -d '{"text": "Sample assertion for veracity verification"}'
```

## ⌘ REST API

TRUVEX provides a FastAPI REST API for claim analysis.

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/analyze` | Analyze a claim and retrieve verification results |

**Interactive API Documentation:** `http://localhost:8000/docs`

Interactive API documentation and schema exploration are accessible after starting the server.

## ⬢ Technologies Used

- Python 3.11+
- FastAPI & Pydantic
- NetworkX & NumPy
- SQLite & SQLAlchemy
- Docker & Docker Compose
- React 18 & TypeScript
- Tailwind CSS
- pytest

## ⟡ Requirements

- Python 3.11 or higher
- Node.js 18 or higher (for frontend build)
- Docker & Docker Compose (optional for containerized deployment)

## ▲ Installation

```bash
# 1. Create a virtual environment
python -m venv .venv

# Activate environment
# Windows:
.venv\Scripts\activate

# Linux / macOS:
source .venv/bin/activate

# 2. Install dependencies
pip install -r requirements.txt

# 3. Launch the unified server
python run.py

# 4. Run automated tests
pytest tests
```

After starting the server, access the intelligence dashboard at:

`http://localhost:8000`

## ※ Developer

**Created, Developed & Owned by Isbandu Rahuman R**

GitHub: [ISBANDURAHUMAN-R](https://github.com/ISBANDURAHUMAN-R)

TRUVEX is an independently developed AI-powered fact verification platform.

