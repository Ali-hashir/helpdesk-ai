# Helpdesk AI

A support prototype that answers a troubleshooting question or opens a ticket for review. The [React and TypeScript widget](frontend/src/components/HelpdeskWidget.tsx) and the [signed-in dashboard](app/templates/dashboard.html) use the same FastAPI endpoint. The dashboard's remote-fix sequence is a simulation. Users carry out the suggested steps themselves.

## Walkthrough without signing in

These are independent, invented examples. The model decisions are illustrative.

| Example question | Example decision | What the service does |
| --- | --- | --- |
| How can I change my default printer? | Answer, at the configured threshold | Returns instructions for the user to follow. |
| Why did my print jobs disappear? | Answer, below the threshold | Opens a ticket with the original question and returns a ticket ID. |
| Can someone check the print server? | Escalate | Opens a ticket regardless of the confidence score. |

## How the decision works

1. The widget sends the current message to [`POST /webhook/assist-or-ticket`](app/main.py). FastAPI asks Groq for a proposed action, confidence score, title and reply. The request includes only the current question, even though the app saves a conversation history.
2. The [routing rule](app/ai.py) returns guidance only for an `answer` decision at or above `CONFIDENCE_THRESHOLD`. Other decisions create a ticket through [SQLAlchemy](app/crud.py). An upstream failure returns an error, so the caller should wait for a ticket ID before reporting success.
3. The [source defaults](app/config.py) are `llama-3.1-8b-instant` and a threshold of `0.75`. Both can vary by environment. The score is the model's own estimate.

The separate `POST /chat` route can recommend a ticket. Only the widget flow above creates one automatically. The public prototype has no live device-management integration.

## Run locally

Use Python 3.12 and a disposable local database. Keep the service on localhost and use fictional questions. Live inference sends the message to Groq and may incur charges.

```sh
python3.12 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
```

To check the decision rule offline without a model key or a running server, run this from the repository root.

```sh
python - <<'PY'
from app.ai import should_answer_directly
from app.config import settings

threshold = settings.confidence_threshold
assert should_answer_directly({"action": "answer", "confidence": threshold})
assert not should_answer_directly({"action": "answer", "confidence": threshold - 0.01})
assert not should_answer_directly({"action": "escalate", "confidence": 1.0})
print("Routing checks passed")
PY
```

For live responses, set `GROQ_API_KEY` and a fresh local `SECRET_KEY` in the environment or an untracked `.env`. Use the default SQLite database or configure `DATABASE_URL` for PostgreSQL with the `postgresql+psycopg` driver. The API creates missing tables on startup.

```sh
python -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

Open [API docs](http://127.0.0.1:8000/docs) to inspect the request and response types. The [root page](http://127.0.0.1:8000/) redirects to sign-in. To run the standalone widget, use a second terminal in the repository root with Node.js 22.12 or later and npm.

```sh
cd frontend
npm ci
npm run dev
```

Open [the widget](http://localhost:5173/). It uses `http://localhost:8000` by default. To change the API origin, set `VITE_API_BASE` before starting Vite and include the widget origin in `CORS_ORIGINS` on the server. Neither n8n nor Ollama is required for this flow.
