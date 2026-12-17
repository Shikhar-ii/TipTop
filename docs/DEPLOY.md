# Deploy the API

The API requires MongoDB Atlas and, for ingestion and discovery, configured Modal and Bright Data services. Choose a hosting provider and supply environment variables through its secret manager. Do not commit credentials.

## Fly.io

Install the [Fly CLI](https://fly.io/docs/flyctl/install/) and create an app from the repository root:

```bash
fly auth login
fly launch --no-deploy
```

Choose an app name you control and decline PostgreSQL if prompted. Configure the secrets that apply to your deployment:

```bash
fly secrets set MONGODB_URI="<your-mongodb-uri>" MONGODB_DB="tiptop"
fly secrets set BRIGHTDATA_API_KEY="<your-brightdata-api-key>"
fly secrets set BRIGHTDATA_SERP_USERNAME="<your-serp-username>" BRIGHTDATA_SERP_PASSWORD="<your-serp-password>"
fly secrets set MODAL_TOKEN_ID="<your-modal-token-id>" MODAL_TOKEN_SECRET="<your-modal-token-secret>"
```

`BRIGHTDATA_DATASET_ID` is optional and has a code default. Only configure provider credentials if you use that integration. Deploy and get the assigned hostname:

```bash
fly deploy
fly status
```

The API root (`/`) returns a basic status response; `/docs` exposes the interactive API documentation.

## Railway or Render

Deploy from the repository using the included Dockerfile. Set the project root as the build context and configure the same environment variables in the provider dashboard. Both platforms provide the service hostname after deployment.

## Security

The current API does not enforce authentication or API keys and allows cross-origin requests. Do not expose it publicly with sensitive data until access control is implemented. Restrict network access and credentials in the meantime.
