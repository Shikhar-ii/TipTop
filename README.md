# TipTop

TipTop is a video search and dataset-preparation app. Describe what you want to find, submit video sources, and search indexed video frames by text to review timestamped matches.

## Current features

- Analyze a video source with the configured Modal ingestion pipeline and search indexed frames using a text query.
- Create a dataset from supplied URLs, or ask the configured Bright Data integration to discover candidate sources.
- Import video URLs from a CSV file with a `url` column.
- Review matching results with timestamps and embedded video playback when the source supports it.
- Export up to 100 matching records as a ZIP containing JSON metadata. The export does not include video or image files.
- Store frame embeddings in MongoDB Atlas and retrieve similar records with Atlas Vector Search.

## Current limitations

- Video ingestion depends on deployed Modal functions, credentials, and the configured services. The current dataset-creation backend only starts ingestion for Twitch URLs; other discovered or uploaded links are reported as discovered but are not processed there.
- Search requires a working text-embedding path and a configured Atlas vector index. See [Atlas Vector Search setup](docs/ATLAS_VECTOR_INDEX.md).
- The export contains metadata only. User authentication and API-key enforcement are not implemented in the current API; do not expose a deployment publicly with sensitive data until access control is added.
- Bright Data discovery requires its own account credentials and service configuration.

## Project layout

- `app/frontend`: Next.js user interface.
- `app/backend`: FastAPI endpoints for ingestion, search, dataset status, and export.
- `modal_infra`: Modal processing and embedding functions.
- `db.py`: MongoDB connection, inserts, and vector search.
- `docs`: API, database, and deployment notes.

## Local setup

1. Copy `.env.example` to `.env`, then set your MongoDB connection and any provider credentials used by your deployment. Keep `.env` private.
2. Install backend requirements from the repository root:

   ```bash
   python -m pip install -r requirements.txt uvicorn
   ```

3. Start the API:

   ```bash
   cd app/backend
   uvicorn api:app --reload --port 8000
   ```

4. In a second terminal, start the frontend:

   ```bash
   cd app/frontend
   npm install
   NEXT_PUBLIC_API_URL=http://localhost:8000 npm run dev
   ```

5. Open <http://localhost:3000>.

For deployment, database setup, and API routes, see [the deployment guide](docs/DEPLOY.md), [the API guide](docs/HOW_THE_API_WORKS.md), and [the Atlas index guide](docs/ATLAS_VECTOR_INDEX.md).

## Licensing

No project-level license file is present in this repository. Existing third-party dependency license metadata is retained in `app/frontend/package-lock.json`; verify and add the appropriate project license before redistributing TipTop.
