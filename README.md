<div align="center">

<img src="assets/mckinsey-market-research-banner.svg" alt="McKinsey: AI Market Research & Strategy Engine" width="100%">

# McKinsey: AI Market Research & Strategy Engine

An independent educational project by **Amit Karmakar** · [Portfolio](https://amit-karmakar-data-portfolio.amitkarmakar760.chatgpt.site/) · [GitHub](https://github.com/amitkarmakar760-glitch)

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/API-FastAPI-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![Google Gemini](https://img.shields.io/badge/LLM-Google%20Gemini-4285F4?logo=googlegemini&logoColor=white)](https://ai.google.dev/)
[![Search](https://img.shields.io/badge/Search-Tavily-111827)](https://tavily.com/)
[![Frontend](https://img.shields.io/badge/UI-HTML%20%7C%20CSS%20%7C%20JavaScript-E34F26)](Frontend/)

</div>

---

## The idea

This is an independent, multi-agent research workflow for exploring a market question. It plans focused searches, gathers and checks evidence, separates accepted claims from items needing review, then assembles findings, charts and a PDF report. Despite the project title, this educational prototype is **not affiliated with McKinsey & Company or any consulting firm**.

## Research flow

```mermaid
flowchart LR
    Q[Research question] --> P[Planner]
    P --> S[Search]
    S --> E[Extract evidence]
    E --> V[Validate claims]
    V --> A[Aggregate findings]
    A --> R[Report and charts]
    R --> PDF[Reviewable PDF]
```

| Agent | Responsibility |
|---|---|
| Planner | Breaks the question into research objectives and tasks |
| Search | Finds public web sources for each task |
| Extract | Turns source material into claims with citations |
| Validate | Classifies evidence as accepted, review-needed or rejected |
| Aggregate | Summarizes accepted evidence into findings and charts |
| Report | Builds the structured report and PDF export |

## What it demonstrates

- Multi-agent orchestration for an end-to-end research workflow
- Source-backed claim extraction and an explicit evidence review stage
- Market sizing, competitor, trend and industry analysis outputs
- FastAPI endpoints for starting jobs, listing runs and retrieving reports
- A lightweight browser interface plus a Python research backend
- Offline rule-based tests alongside optional API-backed checks

## Stack

**Backend:** Python, FastAPI, Pydantic, Google Gemini, Tavily, Matplotlib, Plotly, ReportLab  
**Frontend:** Node.js, Express, HTML, CSS, vanilla JavaScript

## Run locally

### 1. Configure the research API

```bash
python -m venv .venv
```

Activate the environment, then install dependencies and add your own API keys:

```bash
# macOS / Linux
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env

# Windows PowerShell activation
# .venv\Scripts\Activate.ps1
```

Put your Gemini and Tavily keys in `.env`. Keep this file local; it is ignored by Git.

Start the backend:

```bash
uvicorn main:app --reload --port 8000
```

The API health endpoint is `http://127.0.0.1:8000/`; interactive API docs are at `http://127.0.0.1:8000/docs`.

### 2. Open the frontend

In a second terminal:

```bash
cd Frontend
npm install
npm start
```

Then open `http://localhost:3000`. The research UI currently targets the configured hosted backend in `Frontend/public/js/app.js`; change `API_BASE_URL` there to `http://127.0.0.1:8000` when running the backend locally.

## Example question

```bash
python orchestrator.py \
  "What are the AI market opportunities and adoption barriers in India?" \
  --geography India \
  --timeframe "2025-2030" \
  --industry "Artificial Intelligence"
```

Runs write generated jobs, charts and reports beneath `storage/`. These runtime outputs are intentionally excluded from the public repository; the small JSON files in `data/` are sample fixtures.

## Repository map

```text
agents/       planner, search, extraction, validation, analysis and reporting
services/     model, fetch, credibility, chart and PDF helpers
workflow/     orchestration graph and shared workflow state
Frontend/     browser UI and lightweight Node/Express server
data/         small sample research fixtures
test_*.py     offline rules plus optional API-backed checks
```

## Responsible use

Generated findings and forecasts depend on the sources collected and the model output. Review citations and calculations before relying on a report or publishing its conclusions. This prototype is for learning and exploration, not professional, financial or investment advice.

---

<div align="center">Built with curiosity and a focus on evidence · <a href="https://amit-karmakar-data-portfolio.amitkarmakar760.chatgpt.site/">View the portfolio</a></div>
