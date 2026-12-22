# Candidock

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/candidock-banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/candidock-banner-light.svg">
    <img src="docs/assets/candidock-banner-light.svg" alt="Candidock helps recruiters review and rank resumes for open roles" width="100%">
  </picture>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-10b981?style=flat-square" alt="MIT license"></a>
  <a href="web/package.json"><img src="https://img.shields.io/badge/Frontend-Next.js-2563eb?style=flat-square" alt="Next.js frontend"></a>
  <a href="api/requirements.txt"><img src="https://img.shields.io/badge/API-FastAPI-0f766e?style=flat-square" alt="FastAPI backend"></a>
  <a href="docker-compose.yml"><img src="https://img.shields.io/badge/Local%20LLM-Ollama-7c3aed?style=flat-square" alt="Local LLM via Ollama"></a>
</p>

<p align="center">
  <a href="#quick-start">Quick Start</a> &nbsp;·&nbsp;
  <a href="CONTRIBUTING.md">Contributing</a> &nbsp;·&nbsp;
  <a href="#features">Features</a> &nbsp;·&nbsp;
  <a href="#architecture">Architecture</a> &nbsp;·&nbsp;
  <a href="#verification">Verification</a> &nbsp;·&nbsp;
  <a href="#documentation-and-help">Help</a>
</p>

---

**Candidock is an applicant tracking system for reviewing resumes against job requirements.** Recruiters can manage openings, import PDF resumes, run batch evaluations, and inspect ranked candidates alongside the reasoning behind their scores. The built-in Harry chatbot answers questions about roles, candidates, and results.

## Quick Start

With Git and Docker Compose installed, clone the repo and start the local development stack:

```bash
git clone https://github.com/radhofan/candidock.git
cd candidock
docker compose up --build
```

Open the [dashboard](http://localhost:3000) or the [interactive API docs](http://localhost:8000/docs). Compose starts PostgreSQL, Ollama, FastAPI, and Next.js, and pulls the `llama3.2` model. Allow the model download to finish before running an evaluation. Stop the stack with `docker compose down`.

If you previously ran the stack under the `hrfast` Compose project, use `docker compose -p hrfast up --build` to reuse its existing containers and volumes after the folder rename.

## Features

| Feature | What it does |
|---|---|
| Job openings | Manage roles and their requirements. |
| Resume import | Upload PDFs and extract candidate names, email addresses, and phone numbers. |
| Batch evaluations | Score candidates against a role's requirements and rank them on a leaderboard. |
| Candidate reports | Inspect the evaluation rationale and extracted skills behind each score. |
| Harry chatbot | Ask about candidates, scores, openings, and recruiting statistics. |

![Dashboard with role and candidate summaries](web/public/images/screenshots/dashboard.png)

The product screenshots were captured before the Candidock rename.

<details>
<summary><strong>Resume upload, leaderboard, and chatbot screenshots</strong></summary>

![Resume upload and auto-filled candidate details](web/public/images/screenshots/upload.png)

![Candidate leaderboard and detailed evaluation](web/public/images/screenshots/leaderboard.png)

![Harry chatbot workspace](web/public/images/screenshots/chatbot.png)

</details>

## Architecture

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/candidock-architecture-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="docs/assets/candidock-architecture-light.svg">
    <img src="docs/assets/candidock-architecture-light.svg" alt="The Next.js client calls FastAPI, which reads PostgreSQL and sends AI requests to local or cloud models through LiteLLM" width="100%">
  </picture>
</p>

The recruiting interface is built with Next.js, React, Tailwind CSS, and shadcn/ui. FastAPI handles roles, candidates, and evaluations, with SQLAlchemy connecting to PostgreSQL. LiteLLM routes model calls to Ollama or configured cloud providers. Harry uses a LangGraph agent with a LangChain SQL tool and input and output guardrails.

## Verification

Once the stack is running, check the API health endpoint. To check the frontend separately, run its lint script:

```bash
curl --fail http://localhost:8000/health
npm --prefix web ci
npm --prefix web run lint
```

To verify the main workflow, create a role, upload a sample PDF you can share, start an evaluation, and open its result on the role leaderboard.

## Documentation and Help

- [API docs](http://localhost:8000/docs) while the local stack is running.
- [GitHub Issues](https://github.com/radhofan/candidock/issues) for bugs, usage questions, and feature requests.

<details>
<summary><strong>Manual local setup</strong></summary>

Run PostgreSQL locally. Create `hr_ats_db` and apply [the database schema](api/db/schema.sql). Run the following from the repository root in PowerShell with PostgreSQL's CLI tools available:

```powershell
createdb -U postgres hr_ats_db
psql -U postgres -d hr_ats_db -f api/db/schema.sql
```

In a separate terminal, start Ollama and pull the default model with `ollama pull llama3.2`.

Set `DATABASE_URL` in `api/.env` to your local PostgreSQL connection string using the `postgresql+asyncpg://` scheme. For a cloud model, set `LLM_MODEL` and its provider API key in the same file.

Start the backend in PowerShell:

```powershell
cd api
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m uvicorn src.main:app --reload
```

From the repo root in another terminal, start the frontend:

```powershell
cd web
npm ci
npm run dev
```

</details>

<details>
<summary><strong>Application routes</strong></summary>

| Route | Purpose |
|---|---|
| `/` | Dashboard and summary stats. |
| `/roles` | Browse and create job openings. |
| `/upload` | Upload resumes and review auto-filled details. |
| `/role/{id}` | View the candidate leaderboard and evaluations. |
| `/chatbot` | Ask Harry about roles and candidates. |

</details>

## Contributing

Read the [contributing guide](CONTRIBUTING.md) to claim an issue, verify your changes, and open a pull request. See the [Code of Conduct](CODE_OF_CONDUCT.md) for community expectations.
