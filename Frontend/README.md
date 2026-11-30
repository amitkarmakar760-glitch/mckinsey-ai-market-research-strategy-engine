# McKinsey: AI Market Research & Strategy Engine — browser interface

This folder contains the browser-facing research intake page and its small Express server. The UI gathers the research question, market, geography, timeframe and competitors, then displays results returned by the Python research API.

## Start

```bash
npm install
npm start
```

Open [http://localhost:3000](http://localhost:3000). The browser client reads the API base URL from `public/js/app.js`. For a local backend, point `API_BASE_URL` to `http://127.0.0.1:8000`; see the root README for backend setup.

## What the Express server does

`server.js` serves the static UI and provides a lightweight validated `/api/research` intake endpoint. The multi-agent research jobs, evidence review and report endpoints are implemented by the Python FastAPI service in the repository root.

This is an independent educational project and is not affiliated with McKinsey & Company.
