# Marsha

Marsha is an AI media orchestration platform with built-in content safety guardrails, a governance dashboard, and a durable API for MSPs. Owners compose multi-flow image → video chains on a visual canvas with per-step guardrails indicators; product backends call the same API. Every prompt is checked by Amazon Bedrock Guardrails before it reaches any provider, every step persists to Amazon Aurora, provider credentials stay server-side, and one signed callback delivers the final result. Deploy Marsha, configure server-side credentials, design flows on the canvas, run them in place, and call the same durable API from any product. No local model runtime is required and no provider keys belong in the caller.

## Image

```bash
docker pull ariesrandy/marsha:latest
```

Available tags:

- `latest`
- `0.1.0`

## Quick start

Create an environment file from the `.env.example` and fill at least:

- `NEXT_PUBLIC_SITE_URL`
- `OWNER_EMAIL`
- `OWNER_PASSWORD`
- `OWNER_SESSION_SECRET`
- `APP_DATABASE`
- `DATABASE_URL`
- `APP_API_KEY`
- `APP_CRON_SECRET`
- `APP_CALLBACK_SECRET`
- Inference provider keys if you use BYOK-mode (Alibaba Cloud, Black Forest Labs, BytePlus, Google, OpenAI, Runway)
- BabySea keys if you use BabySea-mode
- Amazon Bedrock keys if you use Agentic Workflow (Amazon Nova)
- Bedrock Guardrails keys if you use content safety (`BEDROCK_GUARDRAIL_ID`, `BEDROCK_GUARDRAIL_VERSION`, `BEDROCK_GUARDRAILS_ENABLED`)
- AgentCore keys if you use managed multi-agent orchestration (`AGENTCORE_RUNTIME_ENDPOINT`, `AGENTCORE_GATEWAY_ENDPOINT`, `AGENTCORE_MEMORY_ENABLED`)
- Storage provider keys if you use storage (Alibaba Cloud OSS, AWS S3, Backblaze B2, Cloudflare R2, Hugging Face Storage Buckets, MinIO, Scaleway Object Storage, DO Spaces Object Storage, Vercel Blob)

<br/>

Then run:

```bash
docker run --rm \
  --name marsha \
  --env-file .env.local \
  -p 3000:3000 \
  ariesrandy/marsha:latest
```

Open:

```text
http://localhost:3000
```

The published `latest` image is built for local use at `http://localhost:3000`. For a production domain, build your own image with the final public URL:

```bash
docker build \
  --build-arg NEXT_PUBLIC_SITE_URL="https://your-domain.example.com" \
  -t marsha:production .
```

## Health check

The image exposes port `3000` and includes a container health check against:

```text
/api/health
```

You can verify manually:

```bash
curl -fsS http://localhost:3000/api/health
```

## Runtime requirements

Requires a reachable PostgreSQL database. Amazon Aurora PostgreSQL is the recommended production database. Apply the schema before the first real run:

```bash
pnpm run db:migrate
```

For long-running deployments, schedule queued-run recovery by calling:

```text
GET /api/cron/process-runs
```

with:

```text
Authorization: Bearer APP_CRON_SECRET
```

## Security notes

- Runs as the non-root `node` user.
- Based on `node:24-alpine`.
- Does not ship npm/npx in the final runtime image.
- Provider credentials stay server-side.
- Caller applications authenticate with Marsha API keys.
- Content safety: generation prompts are checked via Amazon Bedrock Guardrails before provider calls; blocked prompts fail the step and are audit-logged.
- Every AI decision (guardrail checks, agent suggestions, step lifecycle) is recorded in an append-only `audit_event` table.
- `SENTRY_AUTH_TOKEN` is only needed in CI/build environments for optional source map uploads, not at runtime.

## Links

- Website: https://marsha.babysea.tech
- Docker Hub: https://hub.docker.com/r/ariesrandy/marsha
- Source: https://github.com/akira-connect/marsha
- Supported models: https://github.com/akira-connect/marsha/blob/main/README.md#supported-models
- Docker deployment guide: https://github.com/akira-connect/marsha/blob/main/docs/deployment/docker.md
