# Local RAG AI Proxy

An OpenAI-compatible proxy for LM Studio with two-stage retrieval, agent orchestration, and ACE context enhancement.

**Status:** Early-stage local development project. The core proxy, retrieval, embeddings, dashboard, and Phase 6 tuning are implemented. Streaming `/v1/responses` and persistent agent tools have known gaps; some Phase 6 features are experimental. This is not production-hardened and is intended for local use.

## Architecture

```text
Web Console (Flask)          FastAPI proxy              LM Studio
--------------------        --------------              --------
Dashboard / ACE /           /v1/chat/completions    ->   Reasoning model
configuration        +      /v1/embeddings           ->   Embedding model
Phase 6 tuning              /api/v1/retrieve         ->   Reranking model
        ^                           |
        |                           v
        └──────── HTTP / JSON ──────┘
```

The proxy exposes OpenAI-compatible chat/embedding endpoints plus custom retrieval, agent, ACE, hardware, and Phase 6 endpoints. The Flask dashboard provides management, session, benchmark, and Phase 6 controls.

## Stack

- Python 3.11+
- FastAPI / Uvicorn for the proxy
- Flask for the web console
- SQLite for local state/analytics (generated at runtime; not tracked)
- LM Studio for local model loading and inference
- NumPy, Pydantic, httpx, and related utilities

## Features

- **OpenAI-compatible API** — chat completions and embeddings that can work with standard OpenAI client code when pointed at the proxy.
- **Two-stage retrieval** — embeddings for candidate retrieval, then a cross-encoder/reranker for precision.
- **Agent orchestration** — multi-turn agent sessions with tool support.
- **ACE context** — Active Context Engineering generation and tracing.
- **Hardware tuning** — hardware detection, preset generation, VRAM/context awareness.
- **Web dashboard** — retrieval, embeddings, agent orchestration, ACE, benchmarks, and Phase 6 panels.
- **TUI/GUI** — terminal and desktop-style tools for diagnostics and benchmarking.
- **MCP host** — MCP integration surface (see `shared/mcp_host.py`).
- **Observability / Phase 6** — probing, model residency, prewarming, truncation monitoring, reranker routing, VRAM grooming, preset evolution, streaming mode, and resilience controls.

### Known limitations
- `POST /v1/responses`: streaming is **not** implemented; use `/v1/chat/completions` for streaming.
- Persistent agent tools must be registered manually with `register_tool()` in the current version.
- Some Phase 6 features are experimental; verify behavior on your hardware before relying on them.
- Local-only project; no public hosting or SLA.

## Quick start

### Prerequisites
- Python 3.11+ (3.8+ may work for some parts, but 3.11+ is recommended).
- LM Studio running locally with a reasoning model, embedding model, and reranker loaded.
- A GPU with at least 8 GB VRAM is recommended; 16 GB RAM is comfortable.
- Optional: NVIDIA drivers/CUDA for GPU detection.

### 1. Start LM Studio
Start LM Studio and load your models. Example names used in the docs:

- Reasoning: `qwen3.5-4b`
- Embedding: `text-embedding-qwen3-embedding-4b`
- Reranking: `qwen.qwen3-reranker-4b`

Replace these with the model IDs your LM Studio instance exposes.

### 2. Configure the environment
Create a `.env` file in the project root:

```bash
LMSTUDIO_BASE_URL=http://127.0.0.1:1234
BRIDGE_HOST=127.0.0.1
BRIDGE_PORT=8080

MAIN_MODEL=qwen3.5-4b
EMBED_MODEL=text-embedding-qwen3-embedding-4b
RERANK_MODEL=qwen.qwen3-reranker-4b

WEB_PORT=8090
```

### 3. Install dependencies
```bash
python -m pip install -r requirements.txt
```

### 4. Start the proxy
```bash
python proxy.py
```

Wait for Uvicorn to report that it is listening on `http://127.0.0.1:8080`.

### 5. Start the dashboard
In a second terminal:

```bash
python webapp/app.py
```

Open the URL printed by the app. The basic guide uses `http://127.0.0.1:8090`; the Phase 6 docs reference `http://localhost:5000` for the dashboard/API surface. Use the port printed in the terminal.

### 6. Verify
```bash
curl http://127.0.0.1:8080/v1/models
```

You should see the models loaded in LM Studio.

## Common tasks

### Generate embeddings
```python
from openai import OpenAI

client = OpenAI(
    base_url="http://127.0.0.1:8080/v1",
    api_key="none",
)

response = client.embeddings.create(
    model="text-embedding-qwen3-embedding-4b",
    input="Hello from the proxy",
)
print(response.data[0].embedding)
```

### Chat with retrieval
Use the retrieval endpoint to select chunks, then send the augmented context to `/v1/chat/completions`. See `docs/API_REFERENCE.md` for the exact request shape.

### Create an agent session
```bash
curl -X POST http://127.0.0.1:8080/v1/agent/sessions \
  -H "Content-Type: application/json" \
  -d '{
    "task": "Your task here",
    "system_prompt": "You are helpful",
    "tool_budget": 3
  }'
```

Then use the returned session ID to send turns.

## Configuration

| Variable | Description | Example |
|---|---|---|
| `LMSTUDIO_BASE_URL` | LM Studio base URL | `http://127.0.0.1:1234` |
| `BRIDGE_HOST` | Proxy bind host | `127.0.0.1` |
| `BRIDGE_PORT` | Proxy port | `8080` |
| `MAIN_MODEL` | Default reasoning model | `qwen3.5-4b` |
| `EMBED_MODEL` | Default embedding model | `text-embedding-qwen3-embedding-4b` |
| `RERANK_MODEL` | Default reranker | `qwen.qwen3-reranker-4b` |
| `WEB_PORT` | Dashboard port | `8090` |

Additional Phase 6 settings are documented in `docs/GETTING_STARTED.md` and `docs/TECHNICAL_DETAILS.md`. Enable them incrementally; they are not all required for basic use.

## Performance

The README examples below are illustrative measurements from the author’s local setup, not guarantees. Actual latency depends on model size, quantisation, GPU/CPU, context length, and retrieval data.

| Operation | Example latency | Example throughput |
|---|---|---|
| Chat query | 200–300 ms | 3–4 req/sec |
| Embedding | 50–100 ms | 10–15 texts/sec |
| Retrieval | 150–200 ms | 5–7 req/sec |
| Agent turn | 400–500 ms | 2–3 turns/sec |

Use the dashboard/benchmark tooling to measure your own setup before making capacity decisions.

## Troubleshooting

- **LM Studio connection failed:** verify `LMSTUDIO_BASE_URL`, that LM Studio is running, and that the model IDs are loaded. Check `GET /v1/models`.
- **High latency:** check GPU utilization, reduce context/batch sizes, enable quantization, and review the optimization docs.
- **Out of memory:** reduce context window, use batch processing, limit active sessions, and review the memory-management docs.
- **Log permission errors on Windows:** close log viewers and restart `proxy.py`.

## Documentation

- [`docs/GETTING_STARTED.md`](docs/GETTING_STARTED.md) — setup and Phase 6 walkthrough.
- [`docs/API_REFERENCE.md`](docs/API_REFERENCE.md) — endpoint reference.
- [`docs/TECHNICAL_DETAILS.md`](docs/TECHNICAL_DETAILS.md) — architecture and internals.
- [`docs/TOOL_ECOSYSTEM.md`](docs/TOOL_ECOSYSTEM.md) — tool ecosystem.
- [`docs/DASHBOARD_INTEGRATION.md`](docs/DASHBOARD_INTEGRATION.md) — dashboard integration.

## Project structure

```text
local-rag-ai-proxy/
├── proxy.py                 # FastAPI proxy entrypoint
├── engine.py                # orchestration/engine
├── embedder.py / reranker.py
├── context_manager.py
├── shared/                  # agent, ACE, MCP, presets, runtime services
├── webapp/                  # Flask dashboard and Phase 6 services
├── docs/                    # setup, API, technical, tool, dashboard docs
├── tests/                   # integration/unit tests
└── README.md
```

## Contributing

1. Create a branch.
2. Make changes and add tests where practical.
3. Run the relevant tests (`pytest` if available).
4. Open a PR with a clear summary and test notes.

## License

No license file is currently included. Add a `LICENSE` before public distribution.