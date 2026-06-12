# LLM Gateway V9

A local FastAPI service that unifies multiple LLM providers behind one HTTP API. V9 extends the V8 surface with **multimodal chat** (inline images), a dedicated **`/v1/vision`** endpoint, and **per-agent USD cost** on `/v1/cost/by_agent`.

Default port: **8109** (`GATEWAY_V9_PORT`).

## Quick start

```bash
cd llm_gatewayV9
./run.sh          # or: uv run python main.py
```

Health check:

```bash
curl -s http://localhost:8109/v1/routers
```

API keys live in the parent `.env` file (one directory up from this folder).

## Core endpoints

| Method | Path | Purpose |
|--------|------|---------|
| `POST` | `/v1/chat` | Chat, tools, structured output, streaming, `auto_route` |
| `POST` | `/v1/chat/batch` | Concurrent chat calls with bounded parallelism |
| `POST` | `/v1/vision` | Single-image vision (shim over `/v1/chat`) |
| `POST` | `/v1/embed` | Text embeddings (768-dim, Ollama → Gemini failover) |
| `GET` | `/v1/cost/by_agent` | Token and dollar rollup by `agent` tag |
| `GET` | `/v1/providers` | Worker pool configuration |
| `GET` | `/v1/routers` | Router pool and tier mapping |
| `GET` | `/` | Live dashboard |

## Python client

```python
from client import LLM

llm = LLM()  # http://localhost:8109

# Plain chat
result = llm.chat("Summarize transformers in two sentences.")

# Auto-routed by cognitive role
result = llm.chat("What is the capital of France?", auto_route="perception")

# Tagged for cost tracking and provider pinning
result = llm.chat("Plan the next step.", agent="planner", session="run-abc")

# Embedding
vec = llm.embed("hello world")  # → {"embedding": [...], "dim": 768, ...}
```

Copy `client.py` into any project, or call the HTTP API directly.

## Agent routing

Pass `agent=<name>` on chat requests. `agent_routing.yaml` maps agent names to preferred providers (e.g. `planner: gemini`). An explicit `provider=` on the request always overrides the pin.

## Vision

Send images inline in `/v1/chat` message content, or use the convenience endpoint:

```bash
curl -s http://localhost:8109/v1/vision \
  -H "Content-Type: application/json" \
  -d '{"prompt": "What is in this image?", "image": "data:image/png;base64,..."}'
```

HTTP image URLs in messages are fetched and inlined as data URLs before dispatch.

## Embeddings

Fixed **768-dimensional** vectors. Do not change the embedding model after building a FAISS index — existing vectors become incompatible.

```
POST /v1/embed
{"text": "...", "task_type": "retrieval_document"}
```

Max input: **8000 characters** (HTTP 413 above that).

## Key files

- `main.py` — routes, auto-routing, vision shim
- `router.py` — worker pool and router pool with rate limits
- `providers.py` — provider adapters (Gemini, Groq, Ollama, …)
- `embedders.py` — embedding failover ring
- `pricing.py` — USD estimates for `/v1/cost/by_agent`
- `db.py` — SQLite call log (`gateway_v9.db`)
- `agent_routing.yaml` — agent → provider pins

## Tests

```bash
uv run pytest tests/
```
