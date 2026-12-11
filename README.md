# Ai-Music-Trust

A two-stage trust and safety pipeline for AI-generated music, built on Spotify's platform.

It scans a listener's Spotify library for artists with AI-like release patterns, scores uploaded
audio with a swappable AI-music detector, routes uncertain cases to a human reviewer who listens
through the Spotify player, and safely cleans up playlists. Results are validated against
Spotify's own "AI Persona" badges.

> The detector is a component. The engineering around it is the product.

## Why

In 2026 Spotify began labeling AI Persona artists, excluding them from recommendations, and
offering appeals for wrong labels. This project is a small, honest version of that kind of
system: cheap broad screening, expensive deep checks, humans in the loop for uncertain cases,
and measured error rates.

## Architecture

```
Web app (Next.js) ──upload──▶ API (FastAPI) ──audio──▶ S3
                                  │
                              enqueue job
                                  ▼
Dead-letter queue ◀─3 failures── SQS ──job──▶ Scoring worker ──results──▶ Postgres
                                                   │
                                   Spotify Web API (library, metadata, playback)
```

- The API never scores audio. It stores the file, records a job, and enqueues it.
- Workers scale separately and are idempotent: a redelivered message is harmless.
- A message is deleted only after its result is saved. After 3 failures it goes to the DLQ.

### Two stages

| Stage | Input | Cost | Ground truth |
| --- | --- | --- | --- |
| Metadata scan | User's Spotify library (release cadence, catalog bursts, near-duplicate titles) | Cheap, broad | Spotify AI Persona badges vs. verified human artists |
| Audio check | Files the user uploads | Expensive, deep | SONICS (AI), FMA (human), fresh Suno tracks |

Every decision is one of: likely human, likely AI, or uncertain. Uncertain cases go to a human
review queue.

## Hard rules

1. **Listen, never analyze.** Spotify playback is only for human reviewers. Audio from the
   Spotify player never reaches the detector. Playback and analysis live in separate modules.
2. **No public labels on real artists.** Library scan results are private and shown as
   signals, not verdicts. Public demos use dataset tracks only.
3. **No secrets or data in Git.** Credentials live in `.env` (gitignored). Datasets live in
   `data/` (gitignored).

## Tech stack

| Layer | Choice |
| --- | --- |
| API | Python 3.12, FastAPI, Pydantic |
| Workers | Python containers on ECS Fargate |
| Queue | SQS + dead-letter queue (local: ElasticMQ) |
| Storage | S3 for audio (local: RustFS); Postgres for jobs, scores, reviews |
| Spotify | Web API via one internal client; Web Playback SDK for reviewers |
| Audio and search | Pedalboard and Voyager (Spotify open source) |
| Detector | Pretrained open model via ONNX Runtime on CPU, behind a `Detector` interface |
| Frontend | Next.js + TypeScript |
| Infra | Terraform, GitHub Actions |
| Observability | OpenTelemetry, Prometheus, Grafana |
| Testing | pytest, Hypothesis, Playwright, k6 |

## Repository layout

```
api/            FastAPI service (uploads, jobs, Spotify OAuth)
worker/         Job processors (scoring, library scan, history sync)
web/            Next.js frontend
infra/          Terraform (AWS) and local stand-in config
evals/          Eval harness and fixed eval sets
scripts/        Smoke tests and dev utilities
docs/adr/       Architecture decision records
docs/review-log.md  What AI agents got wrong and how it was caught
```

## Running locally

Requirements: Docker Desktop.

```bash
cp .env.example .env
docker compose up --build
./scripts/smoke.sh        # uploads a test file and waits for a score
```

| Service | Local stand-in for | Port |
| --- | --- | --- |
| api | ECS service | 8000 |
| worker | ECS service | none |
| db | RDS Postgres | 5432 |
| queue | SQS (ElasticMQ) | 9324, UI on 9325 |
| storage | S3 (RustFS) | 9000, console on 9001 |

Application code reads all config from environment variables. On AWS, the `*_ENDPOINT_URL`
variables are unset and boto3 talks to the real services.

## Roadmap

Shipped as tagged releases, each deployed and passing CI. Unfinished work moves to the next
release instead of delaying the tag.

| Release | Dates | Scope | Exit criteria |
| --- | --- | --- | --- |
| v0.1 Setup and skeleton | Dec 11–13 | Repo, CI, Docker Compose, Terraform; Spotify endpoint smoke test; upload → S3 → SQS → dummy-score worker → Postgres | One file goes end to end on AWS; ADR lists which Spotify features work |
| v0.2 Spotify scan | Dec 14–17 | OAuth with PKCE, Spotify client layer (retries, caching, contract tests), library scan, metadata signals, history sync | 2,000-track library scans in under 5 min with zero unhandled 429s |
| v0.3 Audio detector | Dec 18–21 | Pedalboard normalization, segmenting, pretrained detector, aggregation, Voyager index | 3-minute track scores in under 60 s on CPU |
| v0.4 Reliability | Dec 22–25 | Outbox or re-enqueue sweeper, DLQ handler, chaos mode, tracing, dashboards, k6 baseline | Chaos suite passes; p95 latency recorded |
| v0.5 Review and cleanup | Dec 26–29 | Abstain band, review queue with Web Playback SDK, appeals, resumable playlist cleanup with undo | Interrupted cleanup resumes with no duplicates |
| v0.6 Evals and CI gate | Dec 30–Jan 1 | Two-part evaluation, coverage charts, CI eval gate | A bad threshold change is blocked in CI |
| v1.0 Demo | Jan 2–5 | README results, demo video, postmortem, ADRs | A stranger runs it with `docker compose up` in under 10 minutes |

Cut order if a release slips: Voyager, listening history, appeals UI, FakeMusicCaps split.
Never cut the Spotify client, reliability work, or the eval gate.

## Data sources

| Source | Used for | License |
| --- | --- | --- |
| [SONICS](https://huggingface.co/datasets/awsaf49/sonics) | AI-generated songs (Suno, Udio) | CC BY-NC 4.0 |
| [FakeMusicCaps](https://zenodo.org/records/15063698) | Held-out generators | See record |
| Free Music Archive (FMA) | Human-made music predating AI generators | Per-track Creative Commons |
| Self-generated Suno tracks | Fresh samples from current models | Suno terms |
| Spotify AI Persona badges | Ground truth for the metadata stage | Collected by hand |

Start with about 500 SONICS + 500 FMA tracks. Re-encode everything identically so the model
can't learn the source instead of the content.

## Engineering practices

- Every change goes through a PR to a protected `main`. CI must pass.
- Coding agents write most code. Every diff is reviewed; notable catches go in
  `docs/review-log.md`.
- Decisions get a short ADR in `docs/adr/` when they are made, not afterward.
- Small PRs, one concern each.

## Cost guardrails

- AWS budget alert at $25.
- No NAT gateway: tasks run in public subnets behind security groups.
- Develop locally; deploy per release; `terraform destroy` after the demo is recorded.

## Known gaps (tracked)

- v0.1: if sending to SQS fails after the job row is created, the job stays `queued`.
  Fixed in v0.4.
- v0.1: a dead-lettered job stays `processing`. Fixed in v0.4 by a DLQ handler.
- v0.1: schema is created at startup. Replaced by Alembic migrations in v0.2.