---
name: lightrag-query
description: Use when querying the LightRAG REST API directly — sending questions, choosing query modes, handling streaming responses, or retrieving raw graph context via HTTP endpoints.
---

# LightRAG API Query

## Overview

The LightRAG API runs on `http://localhost:9621` by default. Three query endpoints cover all use cases: standard response, streaming, and raw context data.

## Authentication

```bash
# Option A: Bearer token (JWT login)
Authorization: Bearer <token>

# Option B: API key (simpler, from .env LIGHTRAG_API_KEY)
Authorization: Bearer <api-key>
# or as header:
X-API-Key: <api-key>
```

Health check (`GET /health`) requires no auth.

## Query Endpoints

| Endpoint | Use case |
|---|---|
| `POST /query` | Standard request/response (JSON) |
| `POST /query/stream` | Streaming NDJSON (real-time tokens) |
| `POST /query/data` | Raw context — entities, relations, chunks |

## POST /query

```bash
curl -s http://localhost:9621/query \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $LIGHTRAG_API_KEY" \
  -d '{
    "query": "What are the main entities in the knowledge graph?",
    "mode": "mix",
    "include_references": true
  }'
```

Response shape:
```json
{
  "response": "...",
  "references": [
    {"reference_id": "1", "file_path": "/documents/foo.pdf"}
  ]
}
```

## POST /query/stream

Returns NDJSON — first line contains references (if enabled), remaining lines are response chunks:

```bash
curl -sN http://localhost:9621/query/stream \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $LIGHTRAG_API_KEY" \
  -d '{"query": "Explain the graph structure", "mode": "hybrid", "stream": true}'
```

NDJSON format:
```
{"references": [{"reference_id": "1", "file_path": "/docs/a.pdf"}]}
{"response": "The graph structure"}
{"response": " consists of..."}
```

Set `"stream": false` on this endpoint to get a single NDJSON line with the complete response.

## POST /query/data

Returns raw retrieved context without LLM generation — useful for inspection and debugging:

```bash
curl -s http://localhost:9621/query/data \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $LIGHTRAG_API_KEY" \
  -d '{"query": "database schema", "mode": "local"}'
```

Response includes `data` (entities, relations, chunks) and `metadata` (mode, keywords).

## Key Request Parameters

| Parameter | Default | Description |
|---|---|---|
| `mode` | `"mix"` | Query mode (see below) |
| `top_k` | server default | KG entities/relations to retrieve |
| `chunk_top_k` | server default | Text chunks to retrieve |
| `max_total_tokens` | server default | Token budget for context |
| `include_references` | `true` | Add source file references |
| `include_chunk_content` | `false` | Add raw chunk text to references |
| `enable_rerank` | `true` | Rerank retrieved chunks |
| `conversation_history` | `null` | `[{"role": "user", "content": "..."}]` |
| `user_prompt` | `null` | Override default system prompt |
| `hl_keywords` | `[]` | High-level keywords (skip LLM keyword gen) |
| `ll_keywords` | `[]` | Low-level keywords (skip LLM keyword gen) |
| `only_need_context` | `false` | Return context only, no LLM response |
| `only_need_prompt` | `false` | Return built prompt only |

## Query Modes

| Mode | When to use |
|---|---|
| `mix` | **Default recommendation** — combines KG + vector, best with reranker |
| `hybrid` | Combines local (entities) + global (communities) |
| `local` | Focused on specific entities and their direct relations |
| `global` | Broad community-level patterns and summaries |
| `naive` | Pure vector similarity, no graph traversal |
| `bypass` | Passes query directly to LLM, no retrieval |

## Common Mistakes

- **Forgetting auth**: All endpoints except `/health` require authentication
- **Wrong streaming parser**: `/query/stream` returns NDJSON (one JSON object per line), not a single JSON array — parse line by line
- **Using reasoning models**: Set `only_need_context: true` if you need to post-process context with a reasoning model separately
- **Keyword override**: Setting `hl_keywords`/`ll_keywords` skips LLM keyword extraction — only do this if you know exactly what to search for
