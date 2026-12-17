# Send Frame Embeddings to TipTop

The implemented ingestion endpoint is `POST /frames/bulk`. The previous `/frames` and `/frames/modal` routes are not present in the current API.

Each item in `frames` accepts a `vector` or `embedding` list and may include `source`, `timestamp`, `title`, and additional metadata. The vector length must match the Atlas Vector Search index.

```python
import requests

api_url = "http://localhost:8000"
frames = [
    {
        "vector": embedding,
        "source": video_url,
        "timestamp": timestamp_seconds,
        "title": video_title,
    }
]

response = requests.post(f"{api_url}/frames/bulk", json={"frames": frames})
response.raise_for_status()
print(response.json())
```

The API currently has no authentication. Keep the service private or behind an authenticated gateway; do not send sensitive data to a publicly reachable instance.

For text search, call `POST /search` with `{"query": "...", "top_k": 24}`. See [the API reference](HOW_THE_API_WORKS.md) and [Atlas Vector Search setup](ATLAS_VECTOR_INDEX.md).
