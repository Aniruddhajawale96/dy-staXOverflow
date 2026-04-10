# TruthOps: Automated Hallucination & Bias Firewall for Enterprise RAG

## Overview
Middleware layer that audits LLM responses in real-time for fact-verification, PII sanitization, and metrics tracking.

## Quick Start (Fixed for Windows)
1. `cd truthops`
2. `pip install -r requirements.txt` (no spacy - regex PII now)
3. Copy `.env.example` to `.env`, add `OPENAI_API_KEY=sk-...`
4. `python scripts/ingest_docs.py`
5. `uvicorn app.main:app --reload --port 8000`
6. `streamlit run dashboard/app.py`
**Docker (Recommended)**: `docker compose up --build` (install Docker Desktop first)

Test: curl -X POST http://localhost:8000/api/v1/query -H "Content-Type: application/json" -d "{\"question\": \"What profit?\"}"

## Docker
```bash
docker-compose up
```

## Features
- Fact verification vs sources
- PII masking
- RAGAS metrics (faithfulness, relevancy)
- Live Streamlit dashboard

## API Endpoints
- POST /api/v1/query - RAG query with audit
- GET /api/v1/metrics - Latest eval scores
