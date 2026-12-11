# AGENTS.md

Instructions for coding agents working in this repository. Read `README.md` for the full
project description; this file covers what you must do and must not do.

## Project in one paragraph

A two-stage trust and safety pipeline for AI-generated music on Spotify. Stage 1 scans a
user's Spotify library for AI-like release patterns (cheap, metadata only). Stage 2 scores
uploaded audio files with a swappable detector (expensive). Every decision is `likely_human`,
`likely_ai`, or `uncertain`; uncertain cases go to a human review queue. The detector is a
component. The reliability, review flow, and evals around it are the product.

## Hard rules (never break these)

1. **Listen, never analyze.** Audio from Spotify (Web Playback SDK, previews, any Spotify
   stream) must never reach the detector, feature extraction, embeddings, or storage. Only
   user-uploaded files and dataset tracks are analyzed.
   - Playback code and analysis code live in separate modules. Analysis modules must not
     import playback or Spotify audio code.
   - If a task seems to require analyzing Spotify audio, stop and ask.
2. **No public labels on real artists.** Library scan output is private to the user and
   phrased as signals ("unusual release cadence"), not verdicts ("this artist is AI").
   Fixtures, demos, screenshots, docs, and tests use dataset tracks or made-up artists, never
   real artist names with an AI label.
3. **No secrets or data in Git.** Credentials go in `.env` (gitignored); add new variables
   to `.env.example` with a placeholder value. Datasets and audio go in `data/` (gitignored).
   Never commit tokens, audio files, model weights, `.tfstate`, or Spotify API responses
   containing user data.

## Architecture invariants

- **The API never scores audio.** It validates the upload, stores it in S3, writes a job row,
  and enqueues a message. Scoring happens only in `worker/`.
- **Workers are idempotent.** A redelivered SQS message must not create duplicate results or
  side effects. Key writes on the job ID; use upserts or check-then-write inside a transaction.
- **Delete a message only after its result is committed.** After 3 failures it goes to the DLQ.
  Never swallow an exception just to delete a message.
- **One Spotify client.** All Spotify Web API calls go through the single internal client
  (retries, 429 / `Retry-After` handling, caching). Don't call the Spotify API directly from
  anywhere else.
- **The detector sits behind the `Detector` interface.** Pipeline code depends on the
  interface, not a specific model. A new model is a new implementation, not a pipeline change.
- **Config comes from environment variables only.** No hard-coded endpoints, regions, bucket
  names, or credentials. Locally, `*_ENDPOINT_URL` points boto3 at ElasticMQ / RustFS; on AWS
  they are unset. Code must work in both cases without branching on "local vs AWS".
- **Playlist cleanup is resumable and reversible.** Every change records enough to undo it,
  and rerunning after an interruption must not duplicate or skip changes.

## Repository layout

```
api/        FastAPI service: uploads, jobs, Spotify OAuth (PKCE)
worker/     Job processors: scoring, library scan, history sync
web/        Next.js + TypeScript frontend (incl. reviewer player)
infra/      Terraform (AWS) and local stand-in config
evals/      Eval harness and fixed eval sets
scripts/    Smoke tests and dev utilities
docs/adr/   Architecture decision records
docs/review-log.md  Mistakes agents made and how they were caught
```

Most directories are still empty placeholders. Build to this layout; don't invent new
top-level directories without an ADR.

## Stack and conventions

- **Python 3.12**, FastAPI, Pydantic for the API and workers. Type-hint everything. Use
  Pydantic models at every boundary (HTTP, queue messages, Spotify responses).
- **Tests:** pytest; Hypothesis for parsers, aggregation, and anything with numeric
  thresholds; Playwright for web flows; k6 for load. Mock Spotify with recorded fixtures and
  contract tests, not live calls.
- **Frontend:** Next.js + TypeScript, strict mode.
- **Infra:** Terraform. No NAT gateways (cost rule); tasks run in public subnets behind
  security groups. Anything that adds recurring AWS cost needs to be called out in the PR.
- **Detector runtime:** ONNX Runtime on CPU. Don't add GPU dependencies.
- **Audio:** Pedalboard for decoding and normalization; Voyager for similarity search. Process
  every source (AI and human) identically so models can't learn the source instead of the
  content.
- **Schema:** created at startup in v0.1; Alembic migrations from v0.2 on. Once Alembic
  exists, every schema change is a migration.

## Running locally

Requires Docker Desktop. These are the target commands; the files they rely on are added in v0.1.

```bash
cp .env.example .env
docker compose up --build
./scripts/smoke.sh        # uploads a test file and waits for a score
```

Local services: api :8000, db (Postgres) :5432, queue (ElasticMQ) :9324 / UI :9325,
storage (RustFS) :9000 / console :9001.

Before calling a change done, run the relevant tests and, for pipeline changes, the smoke
test. Report failures as they are; don't present untested work as tested.

## Workflow

- **Small PRs, one concern each**, against a protected `main`. CI must pass.
- **Stay in the current release's scope** (see the roadmap in `README.md`). Note anything
  out of scope as a follow-up rather than building it.
- **ADRs:** when you make a decision someone could reasonably question (a library, a
  threshold, a data model, a tradeoff), add a short ADR in `docs/adr/` in the same PR.
  Format: `NNNN-short-title.md` with Context, Decision, Consequences.
- **Known gaps:** if you knowingly leave a correctness gap, add it to "Known gaps" in
  `README.md` with the release that fixes it.
- **Review log:** when a reviewer catches a meaningful agent mistake, it goes in
  `docs/review-log.md` (what was wrong, how it was caught, what changed).
- **Evals:** don't change detection thresholds, the abstain band, or eval sets without
  rerunning the eval harness and putting before/after numbers in the PR. Once the CI eval gate
  exists, never weaken it to make a PR pass.

## When to stop and ask

- Anything that touches the hard rules above.
- Adding a paid AWS resource or a new external service.
- Changing the public API contract or a queue message schema in a way that isn't
  backward-compatible.
- Deleting data, dropping tables, or running `terraform apply` / `destroy`.
