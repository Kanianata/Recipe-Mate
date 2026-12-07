# RecipeMate

RecipeMate is an Indonesian cooking assistant with a Gemini-powered chat and a bundled 1,000-recipe collection for browse/search. The frontend is React, TypeScript, Vite, and Tailwind; the backend is FastAPI.

## Architecture

- `frontend/`: chat, saved conversation list, recipe explorer, filters, and recipe detail views. Requests go to `/api`; the Vite development server proxies them to the backend.
- `backend/app/chat_service.py`: coordinates contextual intent resolution, entity extraction, session state, retrieval, and answer generation.
- `backend/app/intent.py` and `extractor.py`: TF-IDF/SVM intent prediction and rule-based entity fallback/validation.
- `backend/app/gemini_client.py`: Gemini structured NLU, generated recipe recommendations, contextual answers, and sanitized provider errors. API chat requires Gemini by default; local RAG/SVM remains available for retrieval/context, but a failed Gemini answer is reported rather than replaced with a template.
- Pantry recommendations use a typed Gemini response containing a short description, approximate cook time, servings, measured ingredients, and ordered steps. The backend computes ingredient availability from ingredients the user explicitly confirmed having; Gemini cannot set the green/red status.
- `backend/app/rag.py` and `recommender.py`: recipe retrieval using ingredient matching, TF-IDF similarity, cuisine/diet/allergen filters, and duplicate-aware alternatives.
- `backend/app/culinary_knowledge.py` and `backend/data/substitusi_umum.json`: curated cooking knowledge and substitution references, separate from recipe-dataset facts.
- `backend/app/memory.py`: SQLite conversation history and session memory. Explicit allergies and declared personal diets persist in a session; a one-off “without X” request does not become an allergy. Recipe-specific modifications remain attached to the active recipe.

Gemini answers are distinguished from local/template answers in response metadata. A successful Gemini NLU call alone does not mark a local fallback answer as Gemini-generated. Manual green/red ingredient status buttons let users correct availability in the current view.

## Requirements and installation (Windows PowerShell)

Use Python 3.12 (Python 3.10–3.13 are supported by the pinned scikit-learn artifact version) and Node.js 22.12 or newer. The existing scikit-learn model files were serialized with scikit-learn 1.6.1; `backend/requirements.txt` pins that version and the other direct dependencies.

In the first PowerShell terminal:

```powershell
cd .\recipemate_chatbot\backend
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
notepad .env
uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Set a valid `GEMINI_API_KEY` in `backend/.env` before starting the backend. `RECIPEMATE_ONLINE_MODE_REQUIRED` defaults to `true`: if the key is missing or Gemini fails, chat shows a clear service error and does not present a local template as an AI response. Set it to `false` only when intentionally testing the offline fallback. The setup command copies `.env.example` only when `.env` does not already exist. Keep the key server-side. Never put it in a `VITE_*` variable or frontend source.

In a second terminal:

```powershell
cd .\recipemate_chatbot\frontend
npm ci
npm run dev -- --host 127.0.0.1
```

Open the Vite URL printed in the terminal. The backend health endpoint is `http://127.0.0.1:8000/api/health`; `/api/gemini-test` sends a real short diagnostic request when Gemini is configured.

## Environment variables

| Variable | Purpose |
|---|---|
| `GEMINI_API_KEY` | Server-side Gemini credential; unset/invalid means an explicit error in online mode. |
| `GEMINI_MODEL` | Model name (default `gemini-2.5-flash`). |
| `RECIPEMATE_ONLINE_MODE_REQUIRED` | Requires a successful Gemini answer; defaults to `true`. |
| `GEMINI_TIMEOUT_S` | Request timeout in seconds. |
| `GEMINI_MAX_RETRIES` | Retries for transient network/provider errors; 429 rate-limit errors are not blindly retried. |
| `GEMINI_TEMPERATURE` | Gemini answer-generation temperature. |
| `GEMINI_THINKING_BUDGET` | Optional Gemini Flash thinking budget. |
| `MEMORY_TURNS` | Recent conversation turns sent as context. |
| `TOP_K` | Number of recipe recommendations. |
| `CORS_ORIGINS` | Allowed browser origins; CORS is not authentication. |
| `RECIPEMATE_DB` | Optional SQLite database path. |
| `RECIPEMATE_DATA_DIR` | Optional recipe/model data directory. |

## Gemini credential rotation

Never put a real Gemini key in source code, frontend variables, reports, screenshots, Docker arguments, or commit history.

1. Create or rotate the key in Google AI Studio.
2. In a provider secret manager or process environment, set `GEMINI_API_KEY` to the new server-side value.
3. Restart the backend/container.
4. Confirm `/api/health` reports `gemini_enabled: true` and `/api/gemini-test` reports `ok: true`.
5. Revoke the old key from Google AI Studio after confirming the replacement works.

For local development, copy `backend/.env.example` to `backend/.env`, set only `GEMINI_API_KEY`, and keep `.env` outside Git. This project does not claim credential rotation has occurred unless the key is actually replaced and verified by the user.

## Security boundary

Chat and session endpoints are restricted to loopback clients by default. Set `RECIPEMATE_ALLOW_REMOTE_SESSIONS=true` only for a public demo deployment. Each new conversation receives a random browser owner token. The frontend stores it in local storage and sends `X-RecipeMate-Owner`; chat, history, restore, regenerate, and delete operations require that token for existing sessions.

CORS is only a browser policy and is not an authentication mechanism. The owner token is a minimal anonymous-session ownership mechanism for this demo: it is not a security boundary against XSS, stolen browser storage, shared devices, or database access. Real production users require login and server-side user/session authorization. Existing databases created before owner tokens were introduced may contain sessions that are not accessible until they are recreated.

API diagnostics return sanitized error categories rather than provider exception text. Health responses do not include API keys. Session data is stored in the local SQLite database and is not encrypted at rest.

## Testing

From `backend/`:

```powershell
python -m pytest -q tests
```

The default test run uses offline test fixtures and includes mocked Gemini tests for structured NLU, generated recipes and pantry status, history/context, retry behavior, and online-mode error handling. The live tests are opt-in to avoid unintentional API charges or rate-limit use:

```powershell
$env:RECIPEMATE_RUN_LIVE_GEMINI = "1"
python -m pytest -q tests/test_gemini_integration.py -k live
Remove-Item Env:\RECIPEMATE_RUN_LIVE_GEMINI
```

Live tests require a valid server-side key in the process environment or `.env`. They cover the three multi-turn scenarios documented in `backend/tests/test_gemini_integration.py`. A skipped test is not a live verification result. `/api/health` reports whether a client is configured and whether online mode is required; use the `ok` value from `/api/gemini-test` to confirm actual connectivity and model availability. Google 429 responses are surfaced as quota/rate-limit errors and are not automatically retried, to avoid adding requests while a quota is exhausted.

Frontend checks from `frontend/`:

```powershell
.\node_modules\.bin\tsc.cmd --noEmit
npm run build
```

## Deployment status

Docker and Docker Compose deployment configurations are included. Public deployment remains a demo deployment unless you add real authentication and per-user session authorization. Set `RECIPEMATE_ALLOW_REMOTE_SESSIONS=true` for the API container, set `CORS_ORIGINS` to the exact public frontend origin, and set `VITE_API_URL` to the exact public backend URL.

For a live Gemini check, put the key in `backend/.env`, restart the backend, confirm `gemini_enabled: true` at `/api/health`, then run the opt-in tests above. Never send the key in frontend code or commit `.env`.

## Evaluation

See [`backend/evaluasi/laporan_audit.md`](backend/evaluasi/laporan_audit.md) for separate offline-test, mocked-Gemini, live-Gemini, and manual-response-quality results. Automated template checks measure tested behavior; they do not establish general AI accuracy. The manual rubric is a single-reviewer sample, not a statistically representative evaluation.

## Known limitations

- Recipe quality and availability are limited to the bundled dataset; missing recipes may receive clearly labeled general culinary guidance.
- “Easy”, “quick”, and “spicy” are estimates from ingredient/step counts or chili ingredients, not authoritative dataset fields.
- Dietary and allergy filtering depends on ingredient normalization and dataset labels. Generic “kacang” is conservatively treated as peanuts and tree nuts, but no system can guarantee the absence of allergens or cross-contamination; users must check labels and preparation conditions.
- Curated culinary facts and substitutions need continued expert review. Ingredient datasets can contain awkward translations or omissions, and output grounding checks are imperfect.
- Gemini model access, rate limits, output quality, and API availability depend on the configured Google account and model.

## Docker deployment

From the `recipemate_chatbot/` directory:

```powershell
$env:GEMINI_API_KEY = "your-server-side-key"
$env:GEMINI_MODEL = "gemini-2.5-flash"
$env:CORS_ORIGINS = "https://your-frontend.example"
$env:VITE_API_URL = "https://your-backend.example"
docker compose up --build -d
```

The Compose setup persists SQLite under the `recipemate-db` volume. Set `RECIPEMATE_ONLINE_MODE_REQUIRED=false` only if intentionally enabling the offline fallback; production Gemini use should set it to `true` and provide a valid key through the hosting provider's secret manager or environment. Use HTTPS and exact origin names in production.

Backend-only container:

```powershell
docker build -t recipemate-backend ./backend
docker run --rm -p 8000:8000 `
  -e GEMINI_API_KEY="your-server-side-key" `
  -e RECIPEMATE_ALLOW_REMOTE_SESSIONS=true `
  -e CORS_ORIGINS="https://your-frontend.example" `
  -e RECIPEMATE_DB=/data/db/recipemate.db `
  -v recipemate-db:/data/db `
  recipemate-backend
```

Frontend-only container:

```powershell
docker build --build-arg VITE_API_URL=https://your-backend.example -t recipemate-frontend ./frontend
docker run --rm -p 5173:80 recipemate-frontend
```

Most hosting platforms (Render, Railway, Cloud Run, and similar) can run the backend Dockerfile directly. Set `PORT` if provided by the platform; the Dockerfile uses `${PORT:-8000}`. Mount a persistent disk and set `RECIPEMATE_DB` to a path inside it. Set `CORS_ORIGINS` and `VITE_API_URL` to the deployed origins.
