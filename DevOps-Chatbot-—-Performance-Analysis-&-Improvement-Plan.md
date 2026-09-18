# DevOps Chatbot — Performance Analysis & Improvement Plan

**Scope:** Backend request path `main.py` → `agent.run` → `providers.py` adapters → `mcp_client`.
**Symptom:** Chat responses take too long to appear.
**Goal:** Reduce both actual latency and perceived latency (time to first visible output).

---

## Request flow (today)

```
POST /api/chat
  └─ agent.run(history, model)
       ├─ gateway.get_route(model)          # may fetch /models if cache cold
       ├─ tools = mcp_manager.openai_tools() # ALL tools serialized
       └─ loop up to MAX_TOOL_ROUNDS (6):
            ├─ adapter.complete(...)         # one full (non-streaming) model call
            ├─ for each tool call:           # executed sequentially
            │     mcp_manager.call_tool(...) # MCP → Azure DevOps
            └─ append tool results, repeat
```

---

## Issues and improvement steps

### Issue 1 — No streaming (largest perceived-latency problem)
**What:** Every adapter waits for the complete model response before returning anything.
- OpenAI: `chat.completions.create(...)` with no `stream=True` — `providers.py` (`OpenAIAdapter.complete`).
- Anthropic / Gemini: single blocking `http.post` — `providers.py` (`AnthropicAdapter.complete`, `GeminiAdapter.complete`).

**Impact:** User sees nothing until the full answer is generated.

**Steps to improve:**
1. Add a streaming variant of `complete()` for each adapter (`stream=True` for OpenAI; SSE/stream endpoints for Anthropic and Gemini).
2. Expose a streaming endpoint from the backend (e.g. `POST /api/chat/stream`) using FastAPI `StreamingResponse` / server-sent events.
3. Update the frontend to render tokens incrementally.
4. Keep the non-streaming path for tool-round intermediate calls if simpler; stream only the final assistant turn.

**Impact / effort:** ★★★ perceived / Medium.

---

### Issue 2 — New HTTP client (new TLS handshake) per model round
**What:** Anthropic and Gemini open and close a fresh `httpx.AsyncClient` on every `complete()` call:
```python
async with httpx.AsyncClient(timeout=120) as http:  # new TCP + TLS each call
```
`providers.py` (`AnthropicAdapter.complete`, `GeminiAdapter.complete`).

**Impact:** Up to 6 TLS handshakes per question (one per tool round). No connection reuse. The OpenAI adapter already reuses its `AsyncOpenAI` client.

**Steps to improve:**
1. Create one shared `httpx.AsyncClient` (with sane pool limits + timeout) at app startup.
2. Inject it into the Anthropic and Gemini adapters instead of creating one per call.
3. Close it on shutdown in the `lifespan` handler in `main.py`.

**Impact / effort:** ★★ actual / Low.

---

### Issue 3 — Tool calls execute sequentially within a round
**What:** Requested tools are awaited one at a time:
```python
for call in step.tool_calls:
    output = await mcp_manager.call_tool(call.name, call.args)
```
`agent.py` (`Agent.run`).

**Impact:** Multiple tool calls in a round have their MCP → Azure DevOps latencies added serially.

**Steps to improve:**
1. Launch all tool calls in a round concurrently with `asyncio.gather`.
2. Preserve input order when appending results.
3. Keep per-call error handling so one failure does not cancel the batch (e.g. `return_exceptions=True` or per-task try/except).

**Impact / effort:** ★★ actual / Low.

---

### Issue 4 — Full tool catalog sent on every request and every round
**What:** `mcp_manager.openai_tools()` serializes **all** discovered tools and passes them on each of the up-to-6 rounds — `agent.py` (`Agent.run`).

**Impact:** Large tool schemas inflate the prompt → slower prefill and higher token cost on every round.

**Steps to improve:**
1. Build the OpenAI tool schema once (cache it) instead of rebuilding each call, since tools are static after startup.
2. Select a relevant subset per request (keyword or embedding match against the user message) rather than sending the entire catalog.
3. Optionally scope tools by user permissions as a separate concern from selection.

**Impact / effort:** ★★ actual + cost / Medium.

---

### Issue 5 — Large tool outputs re-sent every subsequent round
**What:** Tool outputs (e.g. `json.dumps` of build lists) are appended verbatim and re-sent in the growing context for each later round — `mcp_client.py` (`call_tool`), `agent.py` (loop).

**Impact:** Context grows quickly across rounds, increasing latency and cost.

**Steps to improve:**
1. Truncate or summarize large tool outputs before appending (cap length, keep head/tail, note truncation).
2. Consider lowering `MAX_TOOL_ROUNDS` if high round counts are rarely productive.

**Impact / effort:** ★ actual + cost / Low.

---

### Issue 6 — Model discovery can block a user request
**What:** `get_route` triggers a network `/models` fetch when the cache is cold or expired (300s TTL) — `providers.py` (`ModelGateway.get_route` / `list_models`).

**Impact:** The first request after cache expiry pays discovery latency.

**Steps to improve:**
1. Pre-warm `list_models()` at startup inside the `lifespan` hook in `main.py`.
2. Optionally refresh the cache in the background rather than on the request path.

**Impact / effort:** ★ first-request / Low.

---

## Priority summary

| # | Change | Effort | Impact |
|---|--------|--------|--------|
| 1 | Stream tokens to frontend (SSE) | Medium | ★★★ perceived |
| 2 | Shared `httpx.AsyncClient` (keep-alive) | Low | ★★ actual |
| 3 | Parallel tool calls (`asyncio.gather`) | Low | ★★ actual |
| 4 | Trim/select tools + cache schema | Medium | ★★ actual + cost |
| 5 | Truncate large tool outputs | Low | ★ actual + cost |
| 6 | Pre-warm model discovery at startup | Low | ★ first-request |

**Recommended order of work:**
1. Quick, safe backend wins first: **#2, #3, #6** (no API contract change).
2. Then **#4** and **#5** to shrink prompt size and cost.
3. Then **#1 (streaming)** for the biggest felt improvement (touches frontend too).

---

## Validation

- Measure end-to-end `POST /api/chat` latency before and after each change (log start/end timestamps around `agent.run`).
- Track: time to first token (after streaming), total response time, number of tool rounds, and prompt token count per round.
- Verify no regression in tool-call correctness and error handling after parallelization.
