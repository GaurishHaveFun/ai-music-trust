# ai-music-trust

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