# Personal AI Creator

One-person AI video production engine with FastAPI + Celery + React.

This project is configured for a fully local, zero-paid-services setup.

## Quick start

1. Copy environment file:
   - `cp .env.example .env`
2. Create and activate a local Python virtual environment for backend work:
   - `python3 -m venv .venv`
   - `source .venv/bin/activate`
   - `python -m ensurepip --upgrade`
   - `python -m pip install -r backend/requirements.txt`
3. Start stack:
   - `docker compose up --build`
4. Open frontend:
   - `http://localhost:3000`
5. API docs:
   - `http://localhost:8000/docs`

## Production hardening checklist

- Set `API_KEY` in `.env` and send it as `x-api-key` header to `POST /create-video`
- Set strict `ALLOWED_ORIGINS` (do not keep wildcard in production)
- Set `MAX_UPLOAD_MB` based on your infra limits
- Keep `USE_GPU=false` on CPU-only hosts
- Put this stack behind a reverse proxy (TLS + auth)

## Core pipeline

1. Upload face image + optional voice sample
2. Generate script from topic (or use provided script)
3. Generate TTS audio per scene
4. Lip-sync avatar clips
5. Remove silence + burn captions
6. Insert B-roll and effects
7. Render platform format (reels/shorts/landscape/square)

## Structure

- `backend/` FastAPI, Celery tasks, services
- `frontend/` React + Vite UI
- `storage/` Inputs, outputs, cache
- `ai_models/` Local model checkpoints
- `scripts/` setup and smoke tests

## API endpoints

- `POST /create-video` queue a new job
- `GET /job/{job_id}` poll status/progress
- `GET /job/{job_id}/result` fetch output metadata
- `GET /download/{job_id}` download final mp4

## Notes

- Current media services include safe local fallbacks so pipeline runs end-to-end even when heavy AI weights are not installed.
- To upgrade quality, replace fallback implementations in `backend/services/` with full Coqui XTTS, Wav2Lip/SadTalker, and Whisper integrations.
# ai-avatar
