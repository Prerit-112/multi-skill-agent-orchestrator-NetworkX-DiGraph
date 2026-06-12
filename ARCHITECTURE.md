# Architecture

This repository implements a **multi-skill agent orchestrator** backed by a **local LLM gateway**. The orchestrator decomposes user queries into a directed acyclic graph of skills, runs them concurrently where possible, persists every step for replay, and returns a formatted answer. The gateway centralizes provider failover, routing, embeddings, vision, and cost accounting.

## System overview

```
┌─────────────────────────────────────────────────────────────────┐
│                         User query                              │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│  flow.py — Graph orchestrator (NetworkX DiGraph)                │
│  Planner → skills → Critic gates → Formatter                    │
└─────┬───────────────────┬───────────────────┬───────────────────┘
      │                   │                   │
      ▼                   ▼                   ▼
┌───────────┐     ┌───────────────┐   ┌────────────────┐
│ skills.py │     │ memory.py     │   │ mcp_server.py  │
│ prompts   │     │ vector_index  │   │ tools (stdio)  │
└─────┬─────┘     └───────┬───────┘   └────────┬───────┘
      │                   │                    │
      └───────────────────┼────────────────────┘
                          ▼
              ┌───────────────────────┐
              │  gateway.py bridge    │
              │  → llm_gatewayV9      │
              │    (localhost:8109)   │
              └───────────────────────┘
```

| Component | Location | Role |
|-----------|----------|------|
| Orchestrator | `code/flow.py` | Grows and executes the skill graph |
| Skill catalogue | `code/agent_config.yaml`, `code/prompts/` | Declarative skill definitions |
| Contracts | `code/schemas.py` | Pydantic models shared across layers |
| Persistence | `code/persistence.py` | Per-session graph and node snapshots |
| Memory | `code/memory.py`, `code/vector_index.py` | FAISS-backed semantic recall |
| Tools | `code/mcp_server.py` | MCP stdio server (search, files, indexing) |
| Sandbox | `code/sandbox.py` | Isolated code execution |
| Browser | `code/browser/` | Multi-layer web interaction (extract → a11y → vision) |
| LLM gateway | `llm_gatewayV9/` | FastAPI service for chat, embed, vision, batch |

## Orchestration model

The orchestrator treats each unit of work as a **node** in a growing directed graph. Nodes are identified as `n:1`, `n:2`, … and carry:

- `skill` — name from `agent_config.yaml` (e.g. `planner`, `researcher`, `formatter`)
- `inputs` — upstream node ids, `USER_QUERY`, or artifact handles (`art:…`)
- `status` — `pending` → `running` → `complete` | `failed` | `skipped`
- `result` — typed `AgentResult` after execution

The graph grows through five mechanisms:

1. **Initial plan** — a `planner` node seeded with `USER_QUERY`
2. **Dynamic successors** — skills return `AgentResult.successors` (new nodes to add)
3. **Static successors** — `internal_successors` in the yaml (e.g. `coder` → `sandbox_executor`)
4. **Critic insertion** — skills marked `critic: true` get a `critic` node on every outgoing edge
5. **Recovery replan** — on failure, a new `planner` node may be queued with a failure report

Execution is **async and parallel**: all nodes whose predecessors are `complete` or `skipped` run concurrently via `asyncio.gather`. A hard cap (`MAX_NODES = 60`) prevents runaway planner loops.

### Input resolution

Skills never see raw graph internals. `skills.py` resolves inputs into a structured list the prompt template can render:

| Input form | Resolved to |
|------------|-------------|
| `USER_QUERY` | Original user text |
| `n:<id>` | Upstream node's `AgentResult.output` |
| `art:<sha>` | Artifact bytes (UTF-8 best effort) |
| Bare label | Mapped via `metadata.label` from the same planning batch |

Fan-out workers may declare empty `inputs` intentionally; the orchestrator still adds a structural parent edge for ordering without leaking the parent's full output into the child prompt.

### Recovery and critic gating

`recovery.py` classifies failures (`transient`, `validation_error`, `upstream_failure`) and returns a `RecoveryDecision`:

- **skip** — mark the branch and continue
- **replan** — insert a recovery `planner` that reuses completed upstream nodes
- **critic_fail** — handled by `handle_critic_verdict` when a critic rejects output

Critics evaluate against `USER_QUERY` (not memory hits alone) to avoid false passes from stale retrieval.

## Skill layer

Skills are **declarative**: each entry in `agent_config.yaml` points to a markdown prompt and optional flags (`tools_allowed`, `critic`, `internal_successors`, `temperature`, `max_tokens`). There is no per-skill Python class unless custom dispatch is required (e.g. `browser`).

`run_skill()` in `skills.py`:

1. Renders the prompt with resolved inputs and optional failure report
2. Calls the gateway (`LLM().chat(...)`) with structured JSON output
3. Parses the model reply into `AgentResult`
4. For tool-using skills, runs an MCP tool loop via `mcp_runner.py`

The **Planner** is tool-blind by design — it names skills and wiring, never MCP tools. Tool access is confined to skills that declare `tools_allowed`.

### Skill catalogue (summary)

| Skill | Purpose |
|-------|---------|
| `planner` | Decomposes queries into the initial DAG; synthesizes recovery subgraphs |
| `retriever` | Searches memory / FAISS via `search_knowledge` |
| `researcher` | Multi-step web research (`web_search`, `fetch_url`) |
| `distiller` | Structured extraction from raw text (critic-gated) |
| `summariser` | Condenses long content |
| `critic` | Pass/fail verdict on upstream output |
| `formatter` | Produces `final_answer` for the user |
| `coder` | Emits Python; chains to `sandbox_executor` |
| `sandbox_executor` | Runs code in the sandbox |
| `browser` | Four-layer web cascade (see below) |

## Memory and artifacts

**Memory** (`memory.py`) stores typed records: `fact`, `preference`, `tool_outcome`, `scratchpad`. Embeddable kinds get a vector at write time via `POST /v1/embed`. Reads use FAISS cosine similarity first, then keyword overlap as fallback.

**Artifacts** (`artifacts.py`) hold binary payloads (fetched pages, generated files) outside memory records. Skills reference them by `art:<id>` without inlining bytes into prompts.

**Vector index** (`vector_index.py`) persists `index.faiss` and `index_ids.json` under `code/state/`.

## MCP tool server

`mcp_server.py` exposes eleven tools over stdio:

- **Web** — `web_search` (Tavily → DuckDuckGo fallback), `fetch_url` (crawl4ai)
- **Filesystem** — `read_file`, `list_dir`, `create_file`, `update_file`, `edit_file` (sandbox-scoped)
- **Knowledge** — `index_document`, `search_knowledge`
- **Utility** — `get_time`, `currency_convert`

The orchestrator spawns the MCP server as a subprocess; skills invoke tools through `mcp_runner.py` with schemas defined in `skills.py`.

## Browser skill

The `browser` skill bypasses standard LLM dispatch. `code/browser/` implements a **layered cascade**:

1. **Extract** — static HTML / text extraction
2. **Deterministic** — rule-based interaction where possible
3. **A11y** — accessibility-tree driven actions
4. **Vision** — set-of-marks screenshots via `POST /v1/vision`

Each layer escalates only when the previous one cannot satisfy the `goal` in node metadata (`url`, `goal` are required).

## Persistence and replay

`SessionStore` writes under `code/state/sessions/<session_id>/`:

- `graph.pkl` — NetworkX graph snapshot (atomic write via temp + rename)
- `nodes/n_XXX.json` — per-node `NodeState` (skill, inputs, result, prompt sent, timestamps)
- `query.txt` — original user query (for `--resume`)

`replay.py` rebuilds a human-readable walkthrough from persisted node files. `list_sessions()` enumerates available session ids.

Resume mode (`flow.py --resume <sid>`) reloads the graph, resets `running` → `pending`, and continues from the last consistent snapshot.

## LLM gateway integration

`code/gateway.py` bridges to `llm_gatewayV9`:

- Auto-starts the gateway on port **8109** if not already running
- Re-exports `LLM` client and `embed()` without polluting `sys.path`
- Loads `client.py` via `importlib` to avoid `schemas.py` name collision

Gateway requests can tag `agent=<skill_name>`; `agent_routing.yaml` maps skill names to preferred providers. Explicit `provider=` on a call always wins.

Key gateway capabilities used by the orchestrator:

| Endpoint | Use |
|----------|-----|
| `POST /v1/chat` | All skill LLM calls; supports `auto_route`, tools, structured output |
| `POST /v1/embed` | Memory indexing and retrieval vectors |
| `POST /v1/vision` | Browser layer-4 screenshot understanding |
| `POST /v1/chat/batch` | Concurrent chat with central rate limiting |
| `GET /v1/cost/by_agent` | Per-skill token and USD rollup for replay |

See `llm_gatewayV9/README.md` for gateway-specific setup.

## Configuration

| File | Purpose |
|------|---------|
| `.env` (repo root) | API keys shared by gateway and tools |
| `code/agent_config.yaml` | Skill catalogue |
| `llm_gatewayV9/agent_routing.yaml` | Skill → provider pins |
| `code/pyproject.toml` | Orchestrator dependencies (`uv`) |

## Data flow (typical query)

1. User invokes `python flow.py "…"` (or `--resume <sid>`).
2. `ensure_gateway()` starts or confirms the gateway.
3. Memory hits are read once and passed to every skill in the run.
4. `planner` emits a JSON plan → orchestrator adds successor nodes.
5. Ready nodes execute in parallel; tool skills call MCP; results persist.
6. `critic` nodes may block or trigger recovery on distiller output.
7. `formatter` produces `final_answer`; executor prints and returns it.

## Design principles

- **Typed boundaries** — `schemas.py` is the contract between modules; no ad-hoc dicts at layer edges.
- **Declarative skills** — behaviour changes via yaml + markdown, not orchestrator edits.
- **Separation of planning and tools** — the Planner names skills; only execution skills hold tool access.
- **Fail loud on persistence** — corrupt node files raise `SessionLoadError` instead of silent degradation.
- **Observable runs** — every node logs skill, status, latency, and the prompt sent; gateway logs calls to SQLite.
- **Provider abstraction** — the orchestrator never talks to upstream LLM APIs directly; all traffic goes through the gateway.

## Directory layout

```
.
├── ARCHITECTURE.md          # This document
├── code/
│   ├── flow.py              # Graph orchestrator entry point
│   ├── skills.py            # Skill registry and dispatcher
│   ├── gateway.py           # Gateway bridge
│   ├── memory.py            # Semantic memory service
│   ├── persistence.py       # Session store
│   ├── recovery.py          # Failure policy
│   ├── mcp_server.py        # MCP tools
│   ├── browser/             # Browser skill implementation
│   ├── prompts/             # Skill system prompts
│   ├── state/               # Runtime state (gitignored)
│   └── tests/
└── llm_gatewayV9/
    ├── main.py              # FastAPI app
    ├── client.py            # Python SDK
    ├── router.py            # Worker and router pools
    ├── providers.py         # Provider adapters
    ├── embedders.py         # Embedding failover ring
    ├── pricing.py           # USD estimates
    └── tests/
```
