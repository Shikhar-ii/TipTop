# TipTop API Reference

The FastAPI application is in `app/backend/api.py`. Start it locally with `uvicorn api:app --reload --port 8000` from `app/backend`; interactive docs are available at `/docs`.

## Routes

| Method | Route | Purpose |
| --- | --- | --- |
| `GET` | `/` or `/api` | Basic API status |
| `GET` | `/stats` | In-memory processing counters and MongoDB frame count |
| `POST` | `/scrape` | Trigger Bright Data scraping for provided URLs |
| `POST` | `/dataset/create` | Discover sources when URLs are empty, then start configured ingestion jobs |
| `GET` | `/dataset/export?query=...` | Download up to 100 matching JSON records in a ZIP |
| `POST` | `/frames/bulk` | Insert a batch of frame embeddings and metadata |
| `POST` | `/search` | Embed a text query and search Atlas Vector Search |
| `POST` | `/timestamps/group` | Group nearby timestamps into segments |
| `POST` | `/ingest/start` | Start the configured Modal ingestion function |
| `POST` | `/ingestion/init` | Initialize in-memory ingestion progress for a source |
| `GET` | `/ingestion/status?url=...` | Read in-memory ingestion progress |

## Search

`POST /search` accepts a text query; the API embeds it and searches MongoDB Atlas. Optional fields restrict results to a source or list of sources.

```json
{
  "query": "a person shooting a basketball",
  "top_k": 24,
  "source_url": "https://www.twitch.tv/videos/123456789"
}
```

`source_url` and `allowed_sources` are optional. Responses contain matching records with scores, source links, and timestamps. The vector index must match the embedding model; see [Atlas Vector Search setup](ATLAS_VECTOR_INDEX.md).

## Inserting frames

`POST /frames/bulk` accepts a `frames` array. Each frame can include `vector` or `embedding`, plus optional `source`, `timestamp`, `title`, and other metadata.

```json
{
  "frames": [
    {
      "vector": [0.01, 0.02],
      "source": "https://example.com/video",
      "timestamp": 12.5,
      "title": "Example video"
    }
  ]
}
```

The vector above is illustrative only; its length must match the configured Atlas index. A successful response includes `ok`, the inserted `count`, and document `ids`.

## Dataset creation and export

`POST /dataset/create` accepts `prompt`, `urls`, and optional `scale`. If `urls` is empty, the backend asks Bright Data to discover candidate video URLs. The current handler only starts Modal ingestion for Twitch URLs; other URLs are returned as discovered but skipped. The export endpoint returns JSON metadata only, not video or image files.

## Access control

The current API does not implement API-key authentication and configures permissive CORS. Treat every endpoint as unauthenticated and do not expose it to untrusted clients until access control and deployment restrictions are added.
