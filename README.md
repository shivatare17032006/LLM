# LLM Council

LLM Council is a local web app that sends one prompt to multiple language models through OpenRouter, compares their answers, and then uses a chairman model to produce the final response. The UI keeps each model response visible so you can inspect how the council reached its answer.

## How it works

1. The user prompt is sent to multiple models in parallel.
2. Each model response is collected and shown side by side.
3. The models review one another's answers.
4. A chairman model combines the results into the final reply.

## Project Structure

- `backend/` contains the FastAPI app, council orchestration, OpenRouter integration, storage, and search helpers.
- `frontend/` contains the React + Vite UI.
- `data/conversations/` stores conversation history as JSON.
- `test_*.py` files cover backend behavior and provider flows.
- `start.sh` and `start.ps1` launch the app locally.

## Setup

### Backend

```bash
uv sync
```

### Frontend

```bash
cd frontend
npm install
cd ..
```

### Environment

Create a `.env` file in the project root with your OpenRouter key:

```bash
OPENROUTER_API_KEY=your_key_here
```

## Run

### Full app

```bash
./start.sh
```

### Manual

Backend:

```bash
uv run python -m backend.main
```

Frontend:

```bash
cd frontend
npm run dev
```

Open the local URL shown by the frontend dev server.

## Notes

- The repository is intended to stay lightweight and local-first.
- API keys should stay in `.env` and should not be committed.
