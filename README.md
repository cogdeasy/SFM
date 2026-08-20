<p>
    <img alt="Rolls-Royce Logo" width="100" src="docs/assets/rolls-royce-logo.png"><br><br>
    Rolls-Royce Software Factory Metrics — DORA dashboard
</p>

<!-- Place any useful shield.io shields here.  Use the style=flat styling option. -->
<p>
    <a href="https://github.com/rropen/SFM"><img src="https://img.shields.io/badge/Rolls--Royce-Software%20Factory-10069f"></a>
    <a href="https://github.com/rropen/SFM/actions/workflows/development_build.yml"><img src="https://github.com/rropen/SFM/actions/workflows/development_build.yml/badge.svg"></a>
</p>

---

<p>
    <a href="https://pdm.fming.dev"><img src="https://img.shields.io/badge/pdm-managed-blueviolet" /></a>
    <a href="http://commitizen.github.io/cz-cli/"><img src="https://img.shields.io/badge/commitizen-friendly-brightgreen?style=flat"></a>
    <a href="https://www.cypress.io/"><img src="https://img.shields.io/badge/tested%20with-Cypress-04C38E?style=flat">
    <a href="https://v3.vuejs.org/"><img src="https://img.shields.io/badge/vuejs-%2335495e.svg?style=flat&logo=vuedotjs&logoColor=%234FC08D"></a>
    <a href="https://tailwindcss.com/"><img src="https://img.shields.io/badge/tailwindcss-%2338B2AC.svg?style=flat&logo=tailwind-css&logoColor=white"></a>
    <a href="https://www.typescriptlang.org/"><img src="https://img.shields.io/badge/typescript-%23007ACC.svg?style=flat&logo=typescript&logoColor=white"></a>
</p>

## Overview

This project is intended to provide a way for the Rolls-Royce Software Factory to track and display it's [DORA](https://www.devops-research.com/research.html) metrics in accordance with modern DevSecOps [best practices](https://itrevolution.com/measure-software-delivery-performance-four-key-metrics/). As we continue in our Digital Transformation and align ourselves with the DoD's [efforts](https://software.af.mil/wp-content/uploads/2021/05/Digital-Building-Code-and-Scorecard-Memo-v15.pdf) around DevSecOps we need to track these metrics. Initially we'll start with the [four key](https://cloud.google.com/blog/products/devops-sre/using-the-four-keys-to-measure-your-devops-performance) metrics and likely scale out from there as appropriate.

We're also investigating the use of the [Flow Framework](https://projecttoproduct.org/) and how we might use it to better align our value stream to usable metrics.

Initial plans for this project are to use our standard "Modern" architecture:

Frontend:

- [Vue.js](https://vuejs.org/) (V3, composition API)
- TypeScript & [TailwindCSS](https://tailwindcss.com/)

Backend:

- [FastAPI](https://fastapi.tiangolo.com/) (Python, Rest Endpoints)
- [SqlModel](https://sqlmodel.tiangolo.com/) as ORM/SQL Helper Layer

## Usage

Run the demo locally (Postgres in Docker, FastAPI backend, Vue frontend):

```bash
# 1. Database
docker run -d --name sfm-db -e POSTGRES_PASSWORD=postgres -e POSTGRES_DB=sfm -p 5433:5432 postgres:13

# 2. Backend (Python 3.9)
cd src/backend
cp .env.example .env   # set DATABASE_URL=postgresql+psycopg2://postgres:postgres@localhost:5433/sfm
python -m venv .venv && .venv/bin/pip install -e .
.venv/bin/alembic upgrade head
.venv/bin/uvicorn sfm.main:app --host 0.0.0.0 --port 8181

# 3. Seed demo DORA data (token from src/backend/.env: API_AUTH_TOKEN)
curl -X POST -H "Authorization: Bearer XXXXXXXXXXX" localhost:8181/utilities/populate_mock_data

# 4. Frontend (Node 16)
cd src/frontend
cp .env.local.example .env.local
yarn install
yarn serve   # http://localhost:3000
```

The mock data is shifted so the newest seeded event lands the day before today,
so the dashboard always shows recent deployment frequency, lead time, time to
restore service and change failure rate.

## Design system dependency

Upstream this app imported the header, footer and button components from the
private `@rrglobal/vue-cobalt` package on GitHub Packages, which requires an
internal Rolls-Royce npm token. This fork replaces those three components with
local, public-dependency-only equivalents in
`src/frontend/src/components/cobalt/` (`rrHeader.vue`, `rrFooter.vue`,
`rrButton.vue`), so `yarn install` and `yarn build` work without any token. No
npm registry or authentication settings were changed.

## Visibility

This project is meant to be in the open source - public facing region of the Rolls-Royce GitHub Enterprise instance. Any secrets or secure configuration information will be handled through the use of secure secrets and other cloud native ways. If any features or updates need to be added to this project that would push it out of the public facing organization, then it will be moved. Contact [Josh Haines](mailto:Josh.Haines@Rolls-Royce.com) if you have any questions..

## DORA Metric Calculations

**Deployment Frequency:** How often we as an organization successfully releases to production

- Elite: Multiple deploys per day
- High: Between once per day and once per week
- Medium: Between once per week and once per month
- Low: Between once per month and once every six months

**Lead Time for Changes:** The amount of time it takes a commit to get into production

- Elite: Less than one day
- High: Between one day and one week
- Medium: Between one week and one month
- Low: Between one month and six months

**Time to Restore Service:** How long it takes an organization to recover from a failure in production

- Elite: Less than one hour
- High: Less than one day
- Medium: Less than one day
- Low: Between one week and one month

**Change failure rate:** The percentage of deployments causing a failure in production

- Elite: 0-15%
- High: 0-15%
- Medium: 0-15%
- Low: 46-60%
