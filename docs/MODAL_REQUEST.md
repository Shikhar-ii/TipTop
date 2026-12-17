# Modal Integration Notes

The current API does not expose a `/frames/modal` endpoint. A producer that sends frame embeddings to the API must use `POST /frames/bulk` with a `frames` array:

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

Replace the example vector with numeric values whose dimension matches the configured Atlas index. The endpoint returns the inserted count and document IDs.

Modal credentials must be configured as `MODAL_TOKEN_ID` and `MODAL_TOKEN_SECRET` in the API deployment environment. The API does not enforce client authentication, so keep it private or place it behind an authenticated gateway. See [the API reference](HOW_THE_API_WORKS.md) for all implemented routes.
