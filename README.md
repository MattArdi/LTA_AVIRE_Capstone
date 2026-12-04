# LTA AVIRE Capstone

```
algorithm/             scoring logic + the work behind it
  src/scoring/         installable Python package (pip install -e algorithm)
  tests/
  research/            algorithm research / report
  eda/                 exploratory data analysis notebooks
  data/                small data samples only
backend/
  app/api/             FastAPI routes, schemas
  app/services/        calls scoring, saves results (ingestion.py: data ingestion pipeline)
  app/db/              queries, models
  migrations/          schema for Silver, Gold
  tests/
  infra/               Terraform, Docker
  docs/architecture/   system architecture diagrams
frontend/              React + TS + MapLibre
  wireframes/
docker-compose.yml     runs the whole stack
```

## Status (as of 4 Dec 2026)

| Area | Item | Status |
|---|---|---|
| Repo | Folder structure | ✅ Done |
| Backend | Software architecture diagram (`backend/docs/architecture/`) | ✅ Done |
| Backend | Data ingestion pipeline (`backend/app/services/ingestion.py`) | 🟡 In progress |
| Algorithm | Research report (`algorithm/research/`) | 🟡 In progress |
| Algorithm | EDA (`algorithm/eda/`) | ✅ Done |
| Algorithm | Scoring package (`algorithm/src/scoring/`) | ⬜ Not started |
| Backend | API routes, DB models, Silver/Gold migrations | ⬜ Not started |
| Backend | Infra (Terraform, Docker) | ⬜ Not started |
| Frontend | V1 wireframes (`frontend/wireframes/`) | ✅ Done |
| Frontend | React + MapLibre app | ⬜ Not started |
