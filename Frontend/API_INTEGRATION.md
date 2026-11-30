# Frontend and API contract

The research form in `public/js/app.js` submits a JSON payload to the Python FastAPI service. The API base URL is configured by `API_BASE_URL` near the top of that file.

## Submit a research job

`POST /api/research-jobs`

```json
{
  "question": "What are the AI market opportunities in India?",
  "geography": "India",
  "timeframe": "2025-2030",
  "industry": "Artificial Intelligence",
  "per_task": 3
}
```

The API returns a job ID, status, research plan and report. The browser view renders the executive summary, findings and recommendations and links to the generated PDF.

## Read jobs and reports

- `GET /api/research-jobs` — list prior run summaries
- `GET /api/reports/{job_id}` — fetch the run summary, plan, evidence and report
- `GET /api/reports/{job_id}/pdf` — download a generated PDF

The lightweight Express route `POST /api/research` is a separate validated intake example. It returns a pending plan and does not run the multi-agent workflow; use FastAPI's `/api/research-jobs` endpoint for an actual research run.

For local development, set `API_BASE_URL` to `http://127.0.0.1:8000` and start the Python service from the project root. See the root README for setup and key configuration.
