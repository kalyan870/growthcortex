# GrowthCortex

[![GitHub repository](https://img.shields.io/badge/GitHub-kalyan870%2Fgrowthcortex-181717?style=flat-square&logo=github)](https://github.com/kalyan870/growthcortex) [![Primary language](https://img.shields.io/badge/Primary%20language-TypeScript-2563eb?style=flat-square)](https://github.com/kalyan870/growthcortex) [![Hosted preview](https://img.shields.io/badge/Hosted%20preview-Open-2ea44f?style=flat-square)](https://startup-growth-copilot.vercel.app)

<p align="center"><strong>An AI startup growth copilot for turning a company idea into a structured set of growth questions, experiments, and analytics.</strong></p>

<p align="center"><a href="https://github.com/kalyan870/growthcortex">Source repository</a> · Next.js 16 · React 19 · FastAPI · OpenAI</p>

## Hosted landing page preview

The public deployment currently opens to the product landing page. The authenticated planning dashboard is behind sign-in; this capture does not represent a generated strategy result.

![GrowthCortex public landing page](docs/screenshots/growthcortex-live-landing.webp)

## Project overview

GrowthCortex combines a Next.js workspace with a Python FastAPI service. The UI organizes startup analysis into dashboard, growth, competitor, content, analytics, and settings areas. Next.js route handlers proxy selected requests to the Python API; the Python backend contains the agent modules and analysis endpoints.

**Frontend demo:** [startup-growth-copilot.vercel.app](https://startup-growth-copilot.vercel.app/). The UI route is live; generated results depend on the API being configured and reachable.

## Capabilities in this repository

- Startup analysis and growth planning routes
- Competitor, content, experiment, and analytics workspaces
- Python agent modules behind a FastAPI service
- Next.js API routes for server-side forwarding
- Environment-based API configuration

## Architecture

![growthcortex architecture map](docs/images/growthcortex-architecture.png)

[Architecture notes](docs/architecture.md) · [Editable SVG](docs/images/growthcortex-architecture.svg)


```mermaid
flowchart LR
  U[Founder] --> W[Next.js workspace]
  W --> R[Next.js route handlers]
  R --> A[FastAPI service]
  A --> G[Growth and analytics agents]
  G --> L[OpenAI API]
  L --> A --> R --> W
```

## Run locally

You need Node.js, Python, and an OpenAI API key.

1. Set `OPENAI_API_KEY` in the backend process environment. Set `BACKEND_URL` and `NEXT_PUBLIC_API_URL` in the Next.js environment (the example values point to `http://localhost:8000`). Keep the key server-side.
2. In one terminal, install `backend/requirements.txt` and start the service with `uvicorn main:app --reload --port 8000` from the `backend` directory.
3. In another terminal, run `npm install` and `npm run dev` from the repository root.
4. Open `http://localhost:3000`.

Keep the OpenAI key on the server. Do not use a real key in a `NEXT_PUBLIC_` variable or commit it.

## Deployment

The Next.js app and FastAPI service are separate deployables. Set `BACKEND_URL` for Next.js server routes and `NEXT_PUBLIC_API_URL` for browser-side requests to a reachable backend URL. Set `CORS_ORIGINS` on the API as a comma-separated list of trusted browser origins. The repository includes Vercel configuration, but deploying the UI alone does not deploy the Python service. CORS is a browser policy, not authentication; the API currently has no user authentication or per-account quota.

Request models limit text sizes, accepted content platforms, and the number and type of analytics metrics to reduce accidental oversized or malformed requests.

## Project structure

- `app/` — Next.js pages and route handlers
- `backend/` — FastAPI app and growth agent modules
- `lib/` — shared frontend API client
- `.env.example` — local configuration names

If the API is unreachable, the frontend API client falls back to sample responses for several views. Check the API connection before treating generated content as a backend result.

## Current scope

This repository is an AI-assisted planning prototype. Generated analysis should be reviewed before using it to make business or investment decisions. It does not include a durable production database.



