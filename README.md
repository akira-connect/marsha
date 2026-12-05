<div align="center">

<img src="public/icon.png" width="80" alt="Marsha icon" />

# Marsha

Safe AI media chain orchestration with content safety guardrails, multi-agent runtime, governance dashboard, canvas studio, and durable API for MSPs.

### Design on the canvas. Govern the pipeline. Ship the API.

<br />

[![Website](https://custom-icon-badges.demolab.com/badge/visit-website-33AAFF?style=for-the-badge&logo=marsha)](https://marsha.babysea.tech)
[![License](https://custom-icon-badges.demolab.com/badge/license-apache_2.0-059669?style=for-the-badge&logo=apache&logoColor=white)](LICENSE)

<br/>

<strong>Checks</strong>

[![Vercel](https://img.shields.io/website?url=https%3A%2F%2Fmarsha-azure.vercel.app&style=for-the-badge&label=vercel&logo=vercel&logoColor=white&color=000000)](https://marsha-azure.vercel.app)
[![Docker](https://img.shields.io/docker/v/ariesrandy/marsha?style=for-the-badge&label=docker&logo=docker&logoColor=white&color=2560FF)](https://hub.docker.com/r/ariesrandy/marsha)
[![GitLab](https://img.shields.io/endpoint?url=https://marsha-azure.vercel.app/api/badges/gitlab&style=for-the-badge&label=gitlab&logo=gitlab&logoColor=white&color=FC6D26)](https://gitlab.com/ariesrandy-labs/marsha/-/pipelines?ref=main)
[![Sentry](https://img.shields.io/endpoint?url=https://marsha-azure.vercel.app/api/badges/sentry&style=for-the-badge&label=sentry&logo=sentry&logoColor=white&color=181225)](https://gitlab.com/ariesrandy-labs/marsha/-/jobs?scope=all&search=sentry:check)

<br/>

<strong>One-click deploy</strong>

[![DigitalOcean](public/deploy-button/digitalocean.svg)](https://cloud.digitalocean.com/apps/new?repo=https://github.com/akira-connect/marsha/tree/main)
[![Netlify](public/deploy-button/netlify.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/akira-connect/marsha)
[![Railway](public/deploy-button/railway.svg)](https://railway.com/deploy/marsha?referralCode=_FJpRb)
[![Render](public/deploy-button/render.svg)](https://render.com/deploy?repo=https://github.com/akira-connect/marsha)
[![Vercel](public/deploy-button/vercel.svg)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fakira-connect%2Fmarsha&project-name=marsha&repository-name=marsha&env=NEXT_PUBLIC_SITE_URL,OWNER_EMAIL,OWNER_PASSWORD,OWNER_SESSION_SECRET,APP_DATABASE,DATABASE_URL,APP_API_KEY,APP_CRON_SECRET,APP_CALLBACK_SECRET,APP_PROVIDER_MODE,DASHSCOPE_API_KEY,BFL_API_KEY,BFL_REGION,BFL_API_BASE_URL,ARK_API_KEY,GEMINI_API_KEY,OPENAI_API_KEY,RUNWAYML_API_SECRET,BABYSEA_API_KEY,BABYSEA_REGION,BABYSEA_API_BASE_URL,BABYSEA_WEBHOOK_SECRET,AGENT_CHAIN_AWS_BEDROCK_TOKEN,AGENT_CHAIN_AWS_BEDROCK_REGION,AGENT_CHAIN_AWS_BEDROCK_AGENT,AGENT_SHOWRUNNER_QWEN,BEDROCK_GUARDRAIL_ID,BEDROCK_GUARDRAIL_VERSION,BEDROCK_GUARDRAILS_ENABLED,AGENTCORE_RUNTIME_ENDPOINT,AGENTCORE_GATEWAY_ENDPOINT,AGENTCORE_MEMORY_ENABLED,APP_STORAGE_PROVIDER,ALIBABA_CLOUD_OSS_REGION,ALIBABA_CLOUD_OSS_ACCESS_KEY_ID,ALIBABA_CLOUD_OSS_ACCESS_KEY_SECRET,ALIBABA_CLOUD_OSS_BUCKET_NAME,ALIBABA_CLOUD_OSS_ENDPOINT,ALIBABA_CLOUD_OSS_PUBLIC_BASE_URL,AWS_S3_REGION,AWS_S3_ACCESS_KEY_ID,AWS_S3_SECRET_ACCESS_KEY,AWS_S3_BUCKET_NAME,AWS_S3_ENDPOINT_URL,BACKBLAZE_B2_KEY_ID,BACKBLAZE_B2_APPLICATION_KEY,BACKBLAZE_B2_BUCKET_NAME,BACKBLAZE_B2_BUCKET_ID,BACKBLAZE_B2_PUBLIC_BASE_URL,CLOUDFLARE_R2_ACCOUNT_ID,CLOUDFLARE_R2_ACCESS_KEY_ID,CLOUDFLARE_R2_SECRET_ACCESS_KEY,CLOUDFLARE_R2_BUCKET_NAME,CLOUDFLARE_R2_ENDPOINT_URL,CLOUDFLARE_R2_CUSTOM_DOMAIN_URL,HUGGINGFACE_STORAGE_NAMESPACE,HUGGINGFACE_STORAGE_ACCESS_KEY_ID,HUGGINGFACE_STORAGE_SECRET_ACCESS_KEY,HUGGINGFACE_STORAGE_BUCKET_NAME,HUGGINGFACE_STORAGE_PUBLIC_BASE_URL,MINIO_REGION,MINIO_ACCESS_KEY_ID,MINIO_SECRET_ACCESS_KEY,MINIO_BUCKET_NAME,MINIO_ENDPOINT_URL,MINIO_PUBLIC_BASE_URL,SCALEWAY_OBJECT_STORAGE_REGION,SCALEWAY_OBJECT_STORAGE_ACCESS_KEY_ID,SCALEWAY_OBJECT_STORAGE_SECRET_ACCESS_KEY,SCALEWAY_OBJECT_STORAGE_BUCKET_NAME,SCALEWAY_OBJECT_STORAGE_ENDPOINT_URL,SCALEWAY_OBJECT_STORAGE_PUBLIC_BASE_URL,SPACES_REGION,SPACES_ACCESS_KEY_ID,SPACES_SECRET_ACCESS_KEY,SPACES_BUCKET_NAME,SPACES_ENDPOINT_URL,SPACES_PUBLIC_BASE_URL,BLOB_READ_WRITE_TOKEN,NEXT_PUBLIC_SENTRY_DSN,NEXT_PUBLIC_SENTRY_ENVIRONMENT,SENTRY_ORG,SENTRY_PROJECT,SENTRY_AUTH_TOKEN)

<br />

<strong>Custom deploy</strong>

[![Alibaba Cloud ECS](public/deploy-button/alibaba-cloud-ecs.svg)](docs/deployment/alibaba-cloud-ecs.md)
[![AWS CloudFormation](public/deploy-button/aws-cloudformation.svg)](docs/deployment/aws-cloudformation.md)
[![AWS EC2](public/deploy-button/aws-ec2.svg)](docs/deployment/aws-ec2.md)
[![Coolify](public/deploy-button/coolify.svg)](docs/deployment/coolify.md)
[![Docker](public/deploy-button/docker.svg)](docs/deployment/docker.md)
[![Fly.io](public/deploy-button/flyio.svg)](docs/deployment/fly-io.md)
[![Google Cloud Run](public/deploy-button/google-cloud-run.svg)](docs/deployment/google-cloud-run.md)

<br/>

<img src="public/runner-self-control.png" alt="Self-control mode" />

**Self Control**: you write every prompt and parameter.

<br/>

<img src="public/runner-agent-copilot.png" alt="Copilot mode" />

**Agentic Copilot**: proposes the prompt and fields for the next step; you lock the values and approve before it runs.

<br />

<img src="public/runner-agent-autopilot.png" alt="Autopilot mode" />

**Agentic Autopilot**: applies each planned step automatically and hands every output to the next model.

<br />

<img src="public/guardrails-card.png" alt="Guardrails Card mode" />

**Guardrails Card**: per-step content safety status above each model card; green checkmark on pass, red shield on block, blue pulse while checking.

<br />

<img src="public/governance-audit-trail.png" alt="Audit Trail dashboard" />

**Governance - Audit Trail**: every guardrail check, agent checkpoint, and run lifecycle event logged to Amazon Aurora and queryable in one paginated view.

<br />

<img src="public/governance-guardrails.png" alt="Guardrails dashboard" />

**Governance - Guardrails**: check and block counts, block rate, and per-run guardrail decisions from Amazon Bedrock Guardrails.

<br />

<img src="public/governance-usage-analytics.png" alt="Usage Analytics dashboard" />

**Governance - Usage Analytics**: runs by status, steps by key (image/refine/video/modify), and agent checkpoint stats across copilot and autopilot.

<br />

<img src="public/library-results.png" alt="Library dashboard" />

**Library**: saved chain results with generated images and videos, persisted to Amazon Aurora and served from your storage provider.

</div>

<br />

---

## Contents

- [A. Overview](#a-overview)
- [B. Quickstart](#b-quickstart)
- [C. Architecture](#c-architecture)
- [D. Database](#d-database)
- [E. Storage](#e-storage)
- [F. Inference Provider, Model, and Mode](#f-inference-provider-model-and-mode)
- [G. Agentic Workflow](#g-agentic-workflow)
- [H. AI Governance Dashboard](#h-ai-governance-dashboard)
- [I. Canvas and UI](#i-canvas-and-ui)
- [J. Deployment](#j-deployment)
- [K. Security and Compliance](#k-security-and-compliance)
- [L. Community](#l-community)
- [M. Changelog](#m-changelog)
- [N. License](#n-license)

---

<br/>

## A. Overview

Marsha is an AI media orchestration platform with built-in content safety guardrails, a governance dashboard, and a durable API for MSPs. Owners compose multi-flow image → video chains on a visual canvas with per-step guardrails indicators; product backends call the same API. Every prompt is checked by Amazon Bedrock Guardrails before it reaches any provider, every step persists to Amazon Aurora, provider credentials stay server-side, and one signed callback delivers the final result. Deploy Marsha, configure server-side credentials, design flows on the canvas, run them in place, and call the same durable API from any product. No local model runtime is required and no provider keys belong in the caller.

### Why Marsha?

Marsha turns model-to-model media workflows into durable, safe, and observable backend runs. Compose flows on the canvas or send one API request. Either way, Marsha starts the chain, persists every step, checks content safety, hands generated media from one model to the next, and sends one signed callback when the final result is ready.

- Multi-flow canvas studio: run many independent image → video flows side by side on one permanent workspace. Every edit autosaves to Aurora and survives reloads, logout, and device switches; only an explicit reset clears it.
- Run in place, save what matters: each flow ends in a runner card. "Run only" streams step outputs onto the canvas; "RUN + SAVE" also snapshots the flow into the Library with its results.
- Same contract for products: the canvas drives `POST /api/v1/chains/runs`, the exact API your product code calls. There is no separate studio-only contract.
- Self-hosted control plane: deploy on Vercel with your own environment and secrets.
- Server-side credentials: keep inference provider keys or BabySea keys inside your backend. Caller apps only use Marsha API keys.
- Durable execution: store run state, ordered steps, provider request ids, generation ids, outputs, callbacks, and failure details in Aurora.
- Product-ready callbacks: return a public run resource from create/get routes and send the same resource through one final signed webhook.
- Schema-true node cards: canvas fields are generated from each model's Semantic Lady schema, including exact fields, enum options, ranges, and defaults, so the UI can never offer a parameter the run API would reject.
- Content safety: every generation prompt is checked against configurable content policies via Amazon Bedrock Guardrails before it reaches the inference provider. Blocked prompts fail the step immediately and are recorded in the audit trail.
- Agentic Workflow with multi-agent orchestration: an Amazon Bedrock Nova 2 Lite planner proposes the next creative step in Copilot and Autopilot modes. The planner runs through three coordinated agents; Planner (creative direction), Validator (schema compliance), and Quality (content safety), hosted in Amazon Bedrock AgentCore Runtime or falling back transparently to direct Bedrock Converse calls.
- AI Governance Dashboard: audit trails, guardrail decision logs, usage analytics, and compliance reporting, all served from an owner-authenticated dashboard. Every AI decision is logged to an append-only audit event table.

[Semantic Lady](https://github.com/akira-connect/semantic-lady) powers the schema-true design. Marsha uses the published Semantic Lady `generation_*` schema as the single source of truth for BYOK model cards, field validation, defaults, provider routing metadata, and chain compatibility, all evaluated before any provider request is sent.

### Marsha and canvas workflow tools

Marsha provides a canvas too. The distinction is not that node-graph tools lack APIs: ComfyUI-style workflows can run locally, and Comfy Cloud exposes an API for submitting workflow JSON, tracking async jobs, and retrieving outputs. Marsha is narrower and more product-opinionated: the canvas edits a normalized image/video chain contract backed by the same authenticated API, Amazon Aurora state, server-side credentials, content safety enforcement, callbacks, and run timeline that product code uses directly.

| Area              | ComfyUI-style workflow tools                                      | Marsha                                                                            |
| :---------------- | :---------------------------------------------------------------- | :-------------------------------------------------------------------------------- |
| Primary interface | General node-graph workflow authoring                             | Opinionated multi-flow image/video studio plus stable HTTP API for the same chain |
| Runtime           | Local runtime or cloud workflow execution                         | Self-hosted Vercel control plane with Amazon Aurora-backed state                  |
| Persistence       | Workflow JSON, local or cloud job state, and output files         | Durable runs, ordered steps, request params, outputs, audit, callbacks            |
| Model access      | Local models, provider nodes, or a workflow cloud API             | Server-side BYOK provider keys or BabySea key behind normalized `generation_*`    |
| Caller experience | Submit/export a graph, monitor a job, and download outputs        | Submit one normalized chain, poll the run API, or receive one signed callback     |
| Production fit    | Flexible graph execution, creative iteration, and workflow export | Product backends, queues, retries, idempotency, auth, webhooks                    |

Use Marsha when a visual generative workflow is ready to become an application contract: design and test visually, then expose one normalized API that product code can call repeatedly without exposing inference credentials or asking every user to understand the underlying provider graph.

### Use cases

Marsha targets product backends and MSPs that need generated media without embedding inference provider logic into every application. Common patterns:

- Prompt-to-video pipelines from a text prompt through image generation to video synthesis
- Image-to-video campaigns that transform stored or uploaded images into motion assets
- Avatar and product motion pipelines for consistent character or product animation
- Internal media automation for batch generation without direct provider integration
- API products that expose one stable endpoint and signed callback after several provider calls
- AI media orchestration for MSPs with built-in content safety, audit trails, and governance dashboards

### Chain template

The built-in `chain` template orchestrates up to four model steps. Select models under `input.chain_models` and provide model inputs as nested objects. Marsha does not flatten model fields at the top level.

| Model flow                    | Model input objects                                                                  |
| :---------------------------- | :----------------------------------------------------------------------------------- |
| image → video                 | `image_model_input`, `video_model_input`                                             |
| image → image → video         | `image_model_input`, `refine_model_input`, `video_model_input`                       |
| image → video → video         | `image_model_input`, `video_model_input`, `modify_model_input`                       |
| image → image → video → video | `image_model_input`, `refine_model_input`, `video_model_input`, `modify_model_input` |

In both `byok` and `babysea` modes, model input objects use normalized `generation_*` fields. In BYOK mode, field metadata (exact fields, enum options, ranges, defaults, and provider model IDs) is served by Semantic Lady via `GET /api/v1/models` or `GET /api/v1/models/{modelId}`.

## B. Quickstart

This path is for a new user starting from an empty clone. It gets the dashboard, API, database schema, and one real provider-backed run working locally before deployment.

### Prerequisites

- Node.js supported by pnpm `11.7.0` for local development. Vercel's Node.js Version setting controls the deployment runtime; `package.json` does not constrain it.
- pnpm `11.7.0` (the version declared in [`package.json`](package.json)).
- PostgreSQL reachable from your machine. Amazon Aurora or Alibaba Cloud PolarDB is the production target; local PostgreSQL also works for development.
- Inference credentials for the models you select. For the default BYOK mode, configure provider keys for the image/video models you plan to run. A first image-to-video run needs an image-capable model key and a video-capable model key, or one provider key that supports both roles.

Agentic Workflow is optional for the first setup. It requires `AGENT_CHAIN_AWS_BEDROCK_TOKEN`; `AGENT_CHAIN_AWS_BEDROCK_REGION` and `AGENT_CHAIN_AWS_BEDROCK_AGENT` default to `us-east-1` and `us.amazon.nova-2-lite-v1:0` if left unset.

### 1. Clone and install

```bash
git clone https://github.com/akira-connect/marsha.git
cd marsha
pnpm install --frozen-lockfile
cp .env.example .env.local
```

### 2. Configure `.env.local`

Fill `.env.local` from [`.env.example`](.env.example). For a local BYOK run, these are the required groups:

| Group               | Required values                                                                                                                                                                                             |
| :------------------ | :---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| App URL             | `NEXT_PUBLIC_SITE_URL=http://localhost:3011`                                                                                                                                                                |
| Owner login         | `OWNER_EMAIL`, `OWNER_PASSWORD`, `OWNER_SESSION_SECRET`                                                                                                                                                     |
| Database            | `APP_DATABASE=aurora`, `DATABASE_URL`                                                                                                                                                                       |
| Marsha API          | `APP_API_KEY`, `APP_CRON_SECRET`, `APP_CALLBACK_SECRET`                                                                                                                                                     |
| Provider mode       | `APP_PROVIDER_MODE=byok`                                                                                                                                                                                    |
| BYOK provider keys  | At least the provider keys required by the models you will run: `DASHSCOPE_API_KEY`, `BFL_API_KEY`, `ARK_API_KEY`, `GEMINI_API_KEY`, `OPENAI_API_KEY`, `RUNWAYML_API_SECRET`                                |
| Agentic Workflow    | Optional for first setup. Set `AGENT_CHAIN_AWS_BEDROCK_TOKEN` to enable Copilot/Autopilot; region/model have defaults.                                                                                      |
| Durable media store | Optional: `APP_STORAGE_PROVIDER` plus Alibaba Cloud OSS, AWS S3, Backblaze B2, Cloudflare R2, Hugging Face Storage Buckets, MinIO, Scaleway Object Storage, DO Spaces Object Storage, or Vercel Blob values |

Generate strong secret values with OpenSSL:

```bash
openssl rand -hex 32
```

Use a different generated value for `OWNER_SESSION_SECRET`, `APP_CRON_SECRET`, and `APP_CALLBACK_SECRET`. `APP_API_KEY` can be any long secret string; prefixing it (for example `bchn_...`) makes it easier to recognize in logs.

#### For Amazon Aurora:

```bash
DATABASE_URL=postgresql://USER:PASSWORD@CLUSTER.cluster-xxxxxxxxxxxx.REGION.rds.amazonaws.com:5432/postgres?sslmode=require
```

#### For Alibaba Cloud PolarDB:

```bash
DATABASE_URL=postgresql://USER:PASSWORD@CLUSTER.cluster-xxxxxxxxxxxx.REGION.rds.aliyuncs.com:5432/postgres?sslmode=require
```

Keep `?sslmode=require` in `DATABASE_URL`.

For local PostgreSQL, point at localhost; Marsha disables TLS automatically for `localhost` and `127.0.0.1`.

### 3. Check wiring and apply the schema

Run the deployment doctor before the migration. It validates required files, required environment variables, provider mode, provider keys, and basic TCP reachability to `DATABASE_URL`.

```bash
pnpm run doctor
```

If the database is intentionally unavailable while you are only checking env names, skip just the reachability probe:

```bash
APP_DOCTOR_SKIP_DB_REACHABILITY=1 pnpm run doctor
```

Apply the database schema:

```bash
pnpm run db:migrate   # creates the app_private schema + tables
```

`pnpm run db:migrate` reads `DATABASE_URL` from `.env.local` and applies [`scripts/db-migrate.mjs`](scripts/db-migrate.mjs). It is idempotent, so it is safe to run again after schema changes.

### 4. Start the app and run a chain

```bash
pnpm dev
```

Open <http://localhost:3011/login> and log in with `OWNER_EMAIL`/`OWNER_PASSWORD`.

For the first run, choose models that match the provider keys in `.env.local`. For example, if you configured only a BFL key, image generation can work but an image-to-video chain still needs a video provider key. If you configured Alibaba Cloud, BytePlus, Google, or Runway keys, pick image and video models from the same configured provider to reduce first-run variables.

Click Run only to stream outputs onto the canvas, or RUN + SAVE to also store the finished flow in the Library. A successful setup shows card badges moving from `queued` to `running` to `succeeded`; the same run can be fetched through `GET /api/v1/chains/get/{runId}`.

### API

| Action                                | Method and path                        |
| :------------------------------------ | :------------------------------------- |
| List chains                           | `GET /api/v1/chains`                   |
| Create chain                          | `POST /api/v1/chains/runs`             |
| Get run                               | `GET /api/v1/chains/get/{runId}`       |
| Continue Agentic Workflow Copilot run | `POST /api/v1/chains/continue/{runId}` |
| Cancel run                            | `POST /api/v1/chains/cancel/{runId}`   |

All requests require `Authorization: Bearer <API key>`. Keys are bootstrapped from [`.env.example`](.env.example) or provisioned in the `app_private.api_key` table.

BYOK callers should read request field definitions from Semantic Lady model schema routes (`GET /api/v1/models` or `GET /api/v1/models/{modelId}`) before constructing `generation_*` input objects.

#### cURL shape:

> [1] List chains

```bash
curl --request GET \
  --url "https://your-domain.example.com/api/v1/chains" \
  --header "Authorization: Bearer $APP_API_KEY"
```

> [2] Create chain

`refine_model`/`modify_model` and their `*_model_input` objects are optional; include them only for the longer variants in the [Chain template](#chain-template) table. `execution` defaults to `{ "type": "self_control" }`; set `type` to `chain_agent` with `mode` of `copilot` or `autopilot` to use the Agentic Workflow. `webhook_url` is optional and receives the one final signed callback. The `Idempotency-Key` header is optional but recommended so retries do not create duplicate runs.

```bash
curl --request POST \
  --url "https://your-domain.example.com/api/v1/chains/runs" \
  --header "Authorization: Bearer $APP_API_KEY" \
  --header "Content-Type: application/json" \
  --header "Idempotency-Key: your-unique-idempotency-key" \
  --data '{
  "input": {
    "chain_models": {
      "image_model": "...",
      "refine_model": "...",
      "video_model": "...",
      "modify_model": "..."
    },
    "image_model_input": {},
    "refine_model_input": {},
    "video_model_input": {},
    "modify_model_input": {}
  },
  "execution": { "type": "self_control" },
  "webhook_url": "https://your-app.example.com/webhooks/marsha"
}'
```

> [3] Get run

```bash
curl --request GET \
  --url "https://your-domain.example.com/api/v1/chains/get/{runId}" \
  --header "Authorization: Bearer $APP_API_KEY"
```

> [4] Continue Agentic Workflow Copilot run

Only Agentic Workflow Copilot runs use this route (Autopilot advances automatically). Start the run with `"execution": { "type": "chain_agent", "mode": "copilot" }`, then poll `GET /api/v1/chains/get/{runId}` until the run `status` is `awaiting_agent`. Take the `agent_checkpoints[]` entry whose `status` is `suggested`, send its `id` as `checkpoint_id` to approve it, and edit `selected_prompt`/`selected_params` first if you want to override the planner's suggestion.

```bash
curl --request POST \
  --url "https://your-domain.example.com/api/v1/chains/continue/{runId}" \
  --header "Authorization: Bearer $APP_API_KEY" \
  --header "Content-Type: application/json" \
  --data '{
  "checkpoint_id": "00000000-0000-0000-0000-000000000000",
  "selected_prompt": "A gentle dolly-in as warm window light flickers across her face.",
  "selected_params": {
    "generation_prompt": "A gentle dolly-in as warm window light flickers across her face.",
    "generation_duration": 5
  }
}'
```

> [5] Cancel run

```bash
curl --request POST \
  --url "https://your-domain.example.com/api/v1/chains/cancel/{runId}" \
  --header "Authorization: Bearer $APP_API_KEY"
```

#### Response details:

- `timeline`: ordered array of step status, timing, provider, output count, and error details. Renders the full run history without reshaping the raw `steps` payload.
- `agent_checkpoints`: Agentic Workflow suggestions, selected prompt data, and checkpoint status for Copilot/Autopilot runs.
- `guidance.what_to_try_next`: actionable list on error responses covering provider failures, invalid model fields, missing credentials, and chain incompatibilities.

### Runtime

- Each invocation starts or polls one provider step.
- Step output URLs are supplied to dependent steps by Marsha, while generated media is exposed in run and step responses.
- A configured `webhook_url` receives one final signed callback with the same public run resource returned by `GET /api/v1/chains/get/{runId}`.
- Provider credentials stay server-side.
- Step submit idempotency keys are deterministic per run, step, and chain version, helping retries avoid duplicate provider submits when the downstream provider honors idempotency.

### Tests

Provider adapter contract lives with the provider adapter suite:

```bash
pnpm test:run -- test/provider-adapters.test.ts
```

The shared contract checks that each adapter returns zero-cost direct estimates and accepts best-effort cancel contexts. Provider-specific cases below it guard Semantic Lady field translation, output extraction, and failure normalization.

### Troubleshooting

| Symptom                     | Fix                                                                                                                                                                                      |
| :-------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `doctor` fails              | Read the provider-mode summary, missing env var, or deploy file printed by `doctor`; env names live in [`.env.example`](.env.example).                                                   |
| Studio shows `fetch failed` | On Vercel, confirm `NEXT_PUBLIC_SITE_URL` is the deployed `https://...` URL and all required env vars pass `pnpm run doctor`. Locally, run with `pnpm dev` on port `3011` or set `PORT`. |
| Route returns 401           | Confirm the caller key exists in the bootstrap value from [`.env.example`](.env.example) or `app_private.api_key`.                                                                       |
| Route returns 404           | Compare the requested path with the API table above.                                                                                                                                     |
| Run stays queued            | Check provider credentials, webhook reachability, and scheduler execution.                                                                                                               |
| Callback is missing         | Check `webhook_url`, callback host DNS, receiver status codes, and callback delivery records.                                                                                            |

## C. Architecture

Solid edges are request/control flow; dotted edges are media, credential, or telemetry flow. The diagram shows the Vercel deployment, but the same Next.js server runtime can be self-hosted. Server-side credentials stay in that runtime and are never sent to API callers. Semantic Lady is an in-process SDK: it supplies the model catalog and `generation_*` schema, validation, defaults, and provider routing metadata, but never executes provider calls.

### System containers

```mermaid
%%{init: {"theme": "base", "flowchart": {"htmlLabels": true, "curve": "basis", "nodeSpacing": 48, "rankSpacing": 64, "padding": 18}, "themeVariables": {"fontFamily": "ui-sans-serif, system-ui, -apple-system, Segoe UI, sans-serif", "fontSize": "14px", "lineColor": "#64748b", "primaryTextColor": "#0f172a"}} }%%
flowchart TB
  subgraph Legend["Legend"]
    direction LR
    LEG_A["control path"] --> LEG_B["service"]
    LEG_C["media/data path"] -.-> LEG_D["store"]
  end

  subgraph Clients["External callers · no provider credentials"]
    direction LR
    OWNER["Owner browser<br/>dashboard · canvas · governance"]
    APP["Product backend<br/>Bearer Marsha API key"]
    SCHED["Scheduler<br/>Vercel Cron or external"]
  end

  subgraph Vercel["Vercel trust boundary · Next.js App Router"]
    direction TB

    subgraph Surfaces["HTTP surfaces"]
      direction LR
      UI["Dashboard<br/>/dashboard/*"]
      GOV_UI["Governance Dashboard<br/>/dashboard/governance"]
      CHAIN_API["Chain API<br/>create · get · continue · cancel"]
      MODEL_API["Model API<br/>catalog · schema"]
      GOV_API["Governance API<br/>audit · guardrails · stats"]
      RECOVERY["Recovery cron<br/>queued-run sweep"]
      BABYSEA_HOOK["BabySea webhook receiver<br/>optional signed updates"]
    end

    subgraph Core["Runtime core"]
      direction LR
      RUNNER["Chain runner<br/>one action per invocation"]
      SL["Semantic Lady<br/>generation_* schema brain"]
      AGENT["Agentic Workflow<br/>Copilot · Autopilot"]
      GUARDRAILS["Bedrock Guardrails<br/>ApplyGuardrail API"]
    end

    SECRETS[["Server secrets<br/>provider keys · BabySea key<br/>Amazon Nova token · DB/storage creds"]]
  end

  subgraph Aurora["Amazon Aurora · app_private"]
    DB[("durable state<br/>runs · steps · canvases<br/>checkpoints · keys · audit<br/>callbacks · webhooks")]
  end

  subgraph Bedrock["Amazon Bedrock"]
    NOVA_API["Nova 2 Lite<br/>Converse API · planner reasoning"]
    GRD_API["Guardrails API<br/>content policy enforcement"]
  end

  subgraph AgentCore["Amazon Bedrock AgentCore"]
    ACRT["AgentCore Runtime<br/>managed container hosting"]
    PLAN["Planner Agent"]
    VALID["Validator Agent"]
    QA["Quality Agent"]
  end

  subgraph Media["Durable media storage"]
    S3["AWS S3<br/>CloudFront optional"]
    BLOB["Vercel Blob"]
  end

  subgraph Providers["Generation backends"]
    BYOK["BYOK providers<br/>Alibaba · BFL · BytePlus<br/>Google · OpenAI · Runway"]
    BABYSEA["BabySea API<br/>babysea mode"]
  end

  SENTRY["Sentry<br/>errors · traces"]

  OWNER --> UI
  OWNER --> GOV_UI
  APP --> CHAIN_API
  APP --> MODEL_API
  SCHED --> RECOVERY
  UI --> CHAIN_API
  GOV_UI --> GOV_API
  GOV_API --> DB
  CHAIN_API --> RUNNER
  MODEL_API --> SL
  RECOVERY --> RUNNER
  BABYSEA -.-> BABYSEA_HOOK
  BABYSEA_HOOK --> RUNNER

  RUNNER --> SL
  RUNNER --> BYOK
  RUNNER --> BABYSEA
  RUNNER --> AGENT
  RUNNER --> GUARDRAILS
  GUARDRAILS --> GRD_API
  AGENT --> SL
  AGENT --> NOVA_API
  AGENT --> ACRT
  ACRT --> PLAN
  ACRT --> VALID
  ACRT --> QA
  PLAN --> NOVA_API
  VALID --> NOVA_API
  QA --> NOVA_API
  QA --> GRD_API
  RUNNER --> APP

  RUNNER <--> DB
  UI <--> DB
  RUNNER -.-> S3
  RUNNER -.-> BLOB
  S3 -.-> AGENT
  BLOB -.-> AGENT
  SECRETS -.-> RUNNER
  SECRETS -.-> AGENT
  RUNNER -.-> SENTRY
  UI -.-> SENTRY

  classDef client fill:#f8fafc,stroke:#94a3b8,stroke-width:1.4px,color:#0f172a
  classDef surface fill:#dbeafe,stroke:#2563eb,stroke-width:1.6px,color:#0f172a
  classDef core fill:#e0f2fe,stroke:#0284c7,stroke-width:1.8px,color:#082f49
  classDef schema fill:#fce7f3,stroke:#db2777,stroke-width:2px,color:#500724
  classDef data fill:#eef2ff,stroke:#4f46e5,stroke-width:2px,color:#111827
  classDef ai fill:#f5f3ff,stroke:#7c3aed,stroke-width:2px,color:#2e1065
  classDef storage fill:#fff7ed,stroke:#ea580c,stroke-width:1.8px,color:#431407
  classDef provider fill:#ecfeff,stroke:#0891b2,stroke-width:1.6px,color:#164e63
  classDef secret fill:#fee2e2,stroke:#dc2626,stroke-width:1.8px,color:#450a0a
  classDef obs fill:#f1f5f9,stroke:#64748b,stroke-width:1.4px,color:#0f172a
  classDef safety fill:#fef2f2,stroke:#dc2626,stroke-width:1.8px,color:#450a0a
  classDef agentcore fill:#f5f3ff,stroke:#8b5cf6,stroke-width:1.8px,color:#2e1065

  class OWNER,APP,SCHED,LEG_A,LEG_B,LEG_C,LEG_D client
  class UI,GOV_UI,CHAIN_API,MODEL_API,GOV_API,RECOVERY,BABYSEA_HOOK surface
  class RUNNER,AGENT core
  class GUARDRAILS safety
  class SL schema
  class DB data
  class NOVA_API,GRD_API ai
  class ACRT,PLAN,VALID,QA agentcore
  class S3,BLOB storage
  class BYOK,BABYSEA provider
  class SECRETS secret
  class SENTRY obs

  style Vercel fill:#eff6ff,stroke:#2563eb,stroke-width:2px,color:#0f172a
  style Surfaces fill:#f8fafc,stroke:#93c5fd,stroke-width:1px,color:#0f172a
  style Core fill:#f0f9ff,stroke:#7dd3fc,stroke-width:1px,color:#0f172a
  style Aurora fill:#eef2ff,stroke:#4f46e5,stroke-width:2px,color:#0f172a
  style Bedrock fill:#faf5ff,stroke:#7c3aed,stroke-width:2px,color:#0f172a
  style AgentCore fill:#faf5ff,stroke:#8b5cf6,stroke-width:2px,color:#2e1065
  style Media fill:#fff7ed,stroke:#ea580c,stroke-width:2px,color:#0f172a
  style Providers fill:#ecfeff,stroke:#0891b2,stroke-width:2px,color:#0f172a
  style Clients fill:#f8fafc,stroke:#94a3b8,stroke-width:2px,color:#0f172a
  style Legend fill:#ffffff,stroke:#cbd5e1,stroke-width:1px,color:#0f172a
```

Aurora is the single system of record: every run, ordered step, output URL, API key hash, audit event, callback delivery, inbound BabySea webhook delivery, agent checkpoint, and saved canvas lives in the `app_private` schema. The Vercel runtime is stateless: the `processRun` engine advances one action per invocation (start a step, poll a running step, or finalize) and is driven from four entry points: creating a run, polling `GET /api/v1/chains/get/{runId}`, the recovery cron, and the inbound `/api/webhooks/babysea` signed webhook. Because all state round-trips through Aurora, any function instance can resume a run mid-chain, so long chains survive serverless time limits.

Two provider modes share the same routes and run contract. BYOK mode resolves model fields, validation, and provider routing through Semantic Lady, then the runner calls the inference provider directly with server-side keys. `babysea` mode submits through the BabySea SDK and receives completion on the signed inbound webhook. For `chain_agent` runs the runner grounds Amazon Nova with the same Semantic Lady downstream schema and records every suggestion in `chain_agent_checkpoint`. When Bedrock Guardrails is enabled, every generation prompt is checked via the ApplyGuardrail API before it reaches a provider; blocked prompts fail the step immediately and are recorded in `audit_event`. When AgentCore is configured, the agentic planner routes through three managed agents (planner, validator, quality) hosted in an AgentCore Runtime container; when AgentCore is not configured, the same three-phase orchestration runs via direct Bedrock Converse calls. The Governance Dashboard reads audit events, guardrail decisions, and checkpoint summaries from Aurora and surfaces them through a session-protected API. When media storage is enabled, each succeeded step's outputs are copied into your own AWS S3 (or CloudFront) or Vercel Blob store and the stored URL is preferred for API responses, downstream handoff, and Agentic Workflow checkpoints. Errors and traces from server and browser flow to Sentry. Provider, BabySea, Amazon Nova, database, and storage credentials never leave the trust boundary; callers only ever hold a Marsha API key.

### Runtime: Agentic Workflow Copilot run

```mermaid
%%{init: {"theme": "base", "sequence": {"mirrorActors": false, "actorMargin": 72, "messageMargin": 46, "boxMargin": 12, "noteMargin": 14}} }%%
sequenceDiagram
    autonumber
    actor Caller as Product backend

  box rgb(239, 246, 255) Vercel trust boundary
    participant API as Chain API
    participant Runner as Durable runner
    participant SL as Semantic Lady
    participant Agent as Agentic planner
  end

  box rgb(236, 254, 255) External execution
    participant BYOK as BYOK providers
    participant BabySea as BabySea API
    participant Store as Media storage
    participant Nova as Amazon Nova<br/>(Amazon Bedrock)
  end

  participant DB as Amazon Aurora<br/>app_private
  participant Hook as webhook_url

  Caller->>API: POST /api/v1/chains/runs<br/>chain_agent + copilot
  API->>SL: validate models + generation fields
  SL-->>API: fields, roles, defaults, routes
  API->>DB: create run + steps<br/>idempotency key scoped to caller
  API->>Runner: processRun(runId)
  alt BYOK mode
    Runner->>BYOK: submit first step<br/>deterministic submit key
    BYOK-->>Runner: provider job id
  else babysea mode
    Runner->>BabySea: submit first step<br/>BabySea SDK
    BabySea-->>Runner: BabySea generation id
  end
  Runner->>DB: step running<br/>provider ids + timeline
  API-->>Caller: run = running

  loop Advance one action per request
    Caller->>API: GET /api/v1/chains/get/{runId}
    API->>Runner: processRun(runId)
    alt BYOK polling
      Runner->>BYOK: poll provider job
      BYOK-->>Runner: status + output URL
    else BabySea polling
      Runner->>BabySea: poll BabySea generation
      BabySea-->>Runner: status + output URL
    else BabySea webhook, if configured
      BabySea-->>API: signed webhook update
      API->>Runner: resume from webhook
    end
    opt Storage enabled
      Runner->>Store: copy succeeded output
      Store-->>Runner: stable media URL
    end
    Runner->>DB: persist step result<br/>or terminal failure
  end

  Note over Runner,Agent: Downstream step is planned only after prior media exists.
  Runner->>SL: read next model schema + defaults
  SL-->>Runner: required fields + enum limits
  Runner->>Agent: build planning context<br/>prior media + schema
  Agent->>Nova: Converse request<br/>reasoning pass (low effort)
  Nova-->>Agent: prompt candidates + params
  Agent->>SL: complete + validate proposal
  SL-->>Agent: schema-valid selected fields
  opt First pass fails validation
    Agent->>Nova: greedy self-repair<br/>reasoning off
    Nova-->>Agent: repaired structured JSON
  end
  Agent-->>Runner: validated suggestion
  Runner->>DB: insert chain_agent_checkpoint<br/>status = suggested
  Runner->>DB: run = awaiting_agent
  API-->>Caller: run + agent_checkpoints[]

  Caller->>API: POST /api/v1/chains/continue/{runId}<br/>checkpoint_id + optional edits
  API->>SL: validate selected prompt + params
  SL-->>API: accepted
  API->>DB: checkpoint approved<br/>run = queued
  API->>Runner: processRun(runId)
  alt BYOK mode
    Runner->>BYOK: submit approved step
  else babysea mode
    Runner->>BabySea: submit approved step
  end

  Note over Agent,DB: Autopilot skips the approval pause and writes an approved chain_agent_checkpoint.
  Note over Runner,BabySea: Repeat submit, poll, store, checkpoint until the chain is terminal.

  Runner->>DB: run succeeded/failed/canceled<br/>callback claimed
  opt webhook_url supplied
    Runner-->>Hook: one signed terminal callback
    Runner->>DB: callback_delivery recorded
  end
```

In Copilot, the run pauses at each downstream step with `status = awaiting_agent` and a `suggested` checkpoint; the caller approves, optionally editing `selected_prompt`/`selected_params` via `POST /api/v1/chains/continue/{runId}`, and Marsha re-validates the edit against Semantic Lady before submitting. In Autopilot, the planner's schema-valid suggestion is auto-approved and the run continues without pausing. If a caller stops polling, the recovery cron advances or finalizes in-flight runs and the one final signed callback is still delivered.

## D. Database

### 1. Amazon Aurora

Marsha stores all durable runtime state in a private `app_private` schema on Amazon Aurora: API keys, chain runs, ordered steps, agent checkpoints, saved canvases, webhook deliveries, callbacks, and audit events. `DATABASE_URL` is the only required database value.

```bash
# Aurora cluster writer endpoint (sslmode=require enables TLS)
DATABASE_URL=postgresql://USER:PASSWORD@CLUSTER.cluster-xxxxxxxxxxxx.REGION.rds.amazonaws.com:5432/postgres?sslmode=require
```

Aurora presents an Amazon RDS CA that is not in the Node.js trust store. For Aurora/RDS endpoints, include `?sslmode=require` in `DATABASE_URL` so the connection clearly requests TLS. Marsha's pool strips `sslmode`/`ssl` query params and connects with TLS using `rejectUnauthorized: false`, so no manual CA bundle is required. To connect to a local PostgreSQL instead, point `DATABASE_URL` at `localhost` (TLS is auto-disabled for `localhost`/`127.0.0.1`).

#### Create using AWS Console

The fastest path is RDS → Create database in the AWS Console. These are the selections used by the Marsha demo deployment. They create an Aurora Serverless cluster that works with the checked-in `pg` connection code after you allow network access to port `5432` and run `pnpm run db:migrate`.

| Setting                             | Selection                                                  |
| :---------------------------------- | :--------------------------------------------------------- |
| Engine type                         | Aurora (PostgreSQL Compatible)                             |
| Choose a database creation method   | Full configuration                                         |
| Templates                           | Production                                                 |
| Cluster scalability type            | Aurora serverless                                          |
| Capacity range (ACUs)               | Minimum `1`, Maximum `2`                                   |
| Engine version                      | Aurora PostgreSQL (Compatible with PostgreSQL 17.9)        |
| DB cluster identifier               | `your cluster name`                                        |
| Master username                     | `your master username`                                     |
| Credentials management              | Self managed                                               |
| Master password                     | `your database password`                                   |
| Configuration options               | Aurora Standard                                            |
| Multi-AZ deployment                 | Don't create an Aurora Replica                             |
| Compute resource                    | Don’t connect to an EC2 compute resource                   |
| Network access type                 | VPC                                                        |
| Network type                        | Dual-stack mode                                            |
| Virtual private cloud (VPC)         | `Create new VPC` or use `default` if available             |
| DB subnet group                     | Create a new DB subnet group or use `default` if available |
| Public access                       | Yes                                                        |
| VPC security group (firewall)       | Choose existing and use `default` or your configured group |
| Availability Zone                   | No preference                                              |
| RDS Proxy                           | Create an RDS Proxy                                        |
| Certificate authority (optional)    | Default                                                    |
| RDS Data API                        | Enable the RDS Data API                                    |
| Database port                       | `5432`                                                     |
| Monitoring                          | Database Insights - Standard                               |
| Enable collecting detailed activity | Unchecked / disabled                                       |
| Enhanced Monitoring                 | Unchecked / disabled                                       |
| Log exports                         | iam-db-auth-error log, PostgreSQL log                      |

Notes:

- Capacity minimum `1` ACU keeps the demo database warm. If you choose a lower minimum that can pause, the first request after idle may take 10-30s to wake the cluster; Marsha's 30s connection timeout is designed to absorb that cold start.
- Public access: Yes only makes the cluster addressable from outside the VPC. You must still add a security-group inbound rule for TCP 5432 from the runtime that needs access. For local setup, use your current IP as `/32`. For a short demo on Vercel without static egress, you may temporarily allow a broader source, but do not leave `5432` open to `0.0.0.0/0` for production.
- RDS Proxy is useful for runtimes inside the same VPC, such as Lambda, ECS, EC2, or a Vercel private-networking setup. A normal public Vercel function cannot reach a private RDS Proxy endpoint by itself. If you deploy Marsha on standard Vercel networking, use the Aurora writer endpoint in `DATABASE_URL` unless you have Vercel private networking configured.
- RDS Data API is enabled for optional admin tooling, but Marsha does not use it. The app uses the standard PostgreSQL wire protocol through `pg` and `DATABASE_URL`.
- The DB cluster identifier is not automatically the PostgreSQL database name. If you did not explicitly create a database named `marsha`, use `/postgres` in `DATABASE_URL`, for example `postgresql://USER:PASSWORD@WRITER-ENDPOINT:5432/postgres?sslmode=require`.
- A minimum of 1 ACU (set above) keeps the cluster warm so it does not pause. If you lower `MinCapacity` to a value that allows auto-pause, the first connection after idle may take 10-30s to wake the cluster; Marsha's pool uses a 30s connection timeout to absorb that cold start so the first run does not fail.

Once the cluster is Available, copy the writer endpoint from the Connectivity & security tab, build `DATABASE_URL` as shown above, add the required inbound security-group rule for port `5432`, then run `pnpm run db:migrate`.

#### Create using AWS CLI

The steps below create an Aurora cluster reachable from your app (Vercel functions, a Codespace, or your laptop). Replace `REGION`, IDs, and the CIDR/IP placeholders.

> [1] VPC and subnets

Aurora must live in a VPC across at least two Availability Zones. The default VPC works; for production create a dedicated VPC (e.g. `10.0.0.0/16`) with two private subnets for the DB and (optionally) two public subnets for a bastion/NAT.

```bash
# Use the default VPC + its subnets, or note your own IDs:
aws ec2 describe-vpcs --filters Name=isDefault,Values=true \
  --query 'Vpcs[0].VpcId' --output text
aws ec2 describe-subnets --filters Name=vpc-id,Values=<VPC_ID> \
  --query 'Subnets[].SubnetId' --output text
```

> [2] DB subnet group

Tells Aurora which subnets to span; needs ≥2 AZs):

```bash
aws rds create-db-subnet-group \
  --db-subnet-group-name marsha-subnets \
  --db-subnet-group-description "Marsha Aurora subnets" \
  --subnet-ids <SUBNET_A> <SUBNET_B>
```

> [3] Security group

The VPC firewall. Open TCP 5432 only to the sources that must reach the database:

```bash
aws ec2 create-security-group \
  --group-name marsha-aurora \
  --description "Marsha Aurora access" \
  --vpc-id <VPC_ID>
# => returns <SG_ID>

# Allow Postgres from your app. For a fixed egress IP use a /32; for
# serverless platforms with dynamic IPs, scope to the VPC CIDR or use an
# RDS Proxy/PrivateLink instead of opening it publicly.
aws ec2 authorize-security-group-ingress \
  --group-id <SG_ID> --protocol tcp --port 5432 --cidr <YOUR_IP>/32
```

Never leave `5432` open to `0.0.0.0/0` for a real deployment. Prefer a private subnet + RDS Proxy, AWS PrivateLink, or a bastion/VPN. `0.0.0.0/0` is acceptable only for a short-lived throwaway demo, and rotate the password afterward.

> [4] Cluster and instance

Create the Amazon Aurora cluster + a writer instance. The engine version and capacity below match the console selections (Aurora PostgreSQL 17.9, Serverless v2 with 1-2 ACUs):

```bash
# Confirm the exact Aurora PostgreSQL 17.9 version string for your region first:
#   aws rds describe-db-engine-versions --engine aurora-postgresql \
#     --query 'DBEngineVersions[].EngineVersion' --output text
aws rds create-db-cluster \
  --db-cluster-identifier marsha \
  --engine aurora-postgresql \
  --engine-version 17.9 \
  --master-username postgres \
  --master-user-password '<STRONG_PASSWORD>' \
  --db-subnet-group-name marsha-subnets \
  --vpc-security-group-ids <SG_ID> \
  --database-name postgres \
  --port 5432 \
  --serverless-v2-scaling-configuration MinCapacity=1,MaxCapacity=2

aws rds create-db-instance \
  --db-instance-identifier marsha-1 \
  --db-cluster-identifier marsha \
  --engine aurora-postgresql \
  --db-instance-class db.serverless \
  --publicly-accessible
```

Marsha connects to the Aurora writer endpoint with `pg`; the CLI path omits RDS Proxy and RDS Data API, which are optional for the app. Add them separately for an in-VPC runtime or admin tooling that needs them.

> [5] Public reachability

The writer instance above is created with `--publicly-accessible` to match the console's Public access: Yes. To actually reach it from your laptop or a Codespace, the subnets also need a route to an internet gateway and your IP must be allowed in the security group (step 3). For Vercel/production you can instead keep the cluster private and connect from within the VPC (VPC peering/PrivateLink) or via RDS Proxy.

> [6] Endpoint and build database

Get the writer endpoint and build `DATABASE_URL`:

```bash
aws rds describe-db-clusters --db-cluster-identifier marsha \
  --query 'DBClusters[0].Endpoint' --output text
# DATABASE_URL=postgresql://postgres:<PASSWORD>@<ENDPOINT>:5432/postgres?sslmode=require
```

> [7] Apply the schema

```bash
pnpm run db:migrate
```

#### Connectivity troubleshooting

| Symptom                                                | Fix                                                                                                                                                                                                                                |
| :----------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `database "marsha" does not exist`                     | The cluster name is not always the PostgreSQL database name. If you used the AWS default database, connect to `/postgres`, not `/marsha`: `postgresql://USER:PASSWORD@WRITER-ENDPOINT:5432/postgres?sslmode=require`.              |
| `pnpm run db:migrate` times out or prints no error     | The database is not reachable from your current runtime. Check public reachability and security-group inbound rules for TCP `5432`. From a local machine or Codespace, add your current public IP as `x.x.x.x/32`.                 |
| Vercel can’t load Library/Canvas after migration       | Standard Vercel egress IPs are dynamic. Without Vercel static egress/private networking, the quick demo option is a temporary inbound PostgreSQL rule from `0.0.0.0/0`. Do not use `All TCP`; expose only PostgreSQL port `5432`.  |
| You selected RDS Proxy but Vercel still cannot connect | RDS Proxy endpoints are normally private inside your VPC. They work for Lambda/ECS/EC2 or Vercel private networking, not for ordinary public Vercel functions. Use the Aurora writer endpoint unless private networking is set up. |
| `no pg_hba.conf entry`/TLS error                       | Keep `?sslmode=require` in `DATABASE_URL`; Marsha handles the RDS CA automatically.                                                                                                                                                |
| Reachable via `psql` but app hangs                     | Confirm the app's actual egress IP is allowed on the database security group.                                                                                                                                                      |

To confirm the schema after migration, run this in the `postgres` database:

```sql
select table_name
from information_schema.tables
where table_schema = 'app_private'
order by table_name;
```

Expected tables:

```text
api_key
audit_event
babysea_webhook_delivery
callback_delivery
canvas
chain_agent_checkpoint
chain_run
chain_step
```

For a temporary public demo, the least-broad inbound rule is:

| Type       | Protocol | Port | Source      |
| :--------- | :------- | :--- | :---------- |
| PostgreSQL | TCP      | 5432 | `0.0.0.0/0` |

Remove that broad rule after the demo/judging window and replace it with static egress IPs, private networking, or an AWS runtime inside the VPC.

### 2. Alibaba Cloud PolarDB

Marsha also runs on Alibaba Cloud PolarDB for PostgreSQL. Set `APP_DATABASE=polardb` and point `DATABASE_URL` at your PolarDB cluster endpoint; the schema and `pnpm run db:migrate` are identical to Aurora. Create a PolarDB for PostgreSQL cluster in the Alibaba Cloud console with these selections:

| Setting                       | Selection                             |
| :---------------------------- | :------------------------------------ |
| Billing Method                | Serverless                            |
| Region                        | US (Virginia)                         |
| Creation Method               | Create Primary Cluster                |
| Engine Version                | PostgreSQL Compatible (PostgreSQL 16) |
| Edition                       | Enterprise Edition                    |
| Network Type                  | VPC                                   |
| VPC                           | Default VPC                           |
| Zone and vSwitch              | Virginia Zone A｜Default vSwitch      |
| Enable Hot Standby Cluster    | Enable                                |
| Minimum Read-only Nodes       | 1                                     |
| Maximum Read-only Nodes       | 2                                     |
| Minimum PCUs per Node         | 1 PCU                                 |
| Maximum PCUs per Node         | 2 PCU                                 |
| PolarProxy                    | Standard Enterprise                   |
| Enable No-activity Suspension | Off                                   |
| Storage Type                  | PSL5                                  |

Keeping No-activity Suspension off keeps the cluster warm so the first request after idle does not wait for a cold start. Once the cluster is Running, create a database account, add your runtime's egress IP to the cluster access whitelist, and copy the primary (PolarProxy) endpoint. Set `APP_DATABASE=polardb`, build `DATABASE_URL` with `?sslmode=require`, then apply the schema:

```bash
DATABASE_URL=postgresql://USER:PASSWORD@CLUSTER.cluster-xxxxxxxxxxxx.REGION.rds.aliyuncs.com:5432/postgres?sslmode=require
pnpm run db:migrate
```

## E. Storage

Marsha runs without media storage by default. In that mode it keeps the provider URL or inline data URL returned by the inference provider. For production chains, enable storage so completed step outputs are copied into your own bucket/blob store before the step is marked succeeded. API responses, canvas previews, downstream handoff, and Agentic Workflow checkpoints then prefer the stored public URL.

### 1. Alibaba Cloud OSS

Use Alibaba Cloud Object Storage Service (OSS) when your deployment or database (PolarDB) already lives in Alibaba Cloud:

```bash
APP_STORAGE_PROVIDER=alibaba-cloud-oss
ALIBABA_CLOUD_OSS_REGION=oss-us-east-1
ALIBABA_CLOUD_OSS_ACCESS_KEY_ID=
ALIBABA_CLOUD_OSS_ACCESS_KEY_SECRET=
ALIBABA_CLOUD_OSS_BUCKET_NAME=
ALIBABA_CLOUD_OSS_ENDPOINT=
ALIBABA_CLOUD_OSS_PUBLIC_BASE_URL=
```

`ALIBABA_CLOUD_OSS_REGION` is the bucket region (for example `oss-us-east-1`) and `ALIBABA_CLOUD_OSS_BUCKET_NAME` is the bucket Marsha writes objects into. `ALIBABA_CLOUD_OSS_ENDPOINT` is optional; set it to force a specific OSS endpoint host (for example `oss-us-east-1.aliyuncs.com`). Marsha writes objects with a `public-read` ACL under `runs/<runId>/<stepKey>/output-<index>.<ext>` and prefers the stored OSS URL in API responses, canvas previews, downstream handoff, and Agentic Workflow checkpoints. `ALIBABA_CLOUD_OSS_PUBLIC_BASE_URL` is optional: when unset Marsha serves media from `https://<bucket>.<region>.aliyuncs.com`; if the bucket blocks public access, point it at a CDN or custom domain instead.

### 2. AWS S3

Use AWS S3 when you want your own S3 bucket, CloudFront distribution, or custom media domain:

```bash
APP_STORAGE_PROVIDER=aws-s3
AWS_S3_REGION=
AWS_S3_ACCESS_KEY_ID=
AWS_S3_SECRET_ACCESS_KEY=
AWS_S3_BUCKET_NAME=
AWS_S3_ENDPOINT_URL=
```

`AWS_S3_ENDPOINT_URL` is the browser-readable base URL Marsha returns for stored media. It can be a CloudFront distribution domain, your custom CloudFront domain, a bucket-hosted S3 URL, or an AWS S3 path-style bucket URL. Marsha still writes objects to AWS S3 using `AWS_S3_REGION` and `AWS_S3_BUCKET_NAME`; true S3-compatible services with custom write endpoints are not part of this provider. Do not set a second public base URL.

Create an IAM user or role for Marsha with object write/read access limited to the media bucket. Replace `your-bucket-name` with the value used in `AWS_S3_BUCKET_NAME`:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "MarshaListBucket",
      "Effect": "Allow",
      "Action": ["s3:ListBucket"],
      "Resource": "arn:aws:s3:::your-bucket-name"
    },
    {
      "Sid": "MarshaWriteMediaObjects",
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:PutObject",
        "s3:PutObjectAcl",
        "s3:DeleteObject"
      ],
      "Resource": "arn:aws:s3:::your-bucket-name/*"
    },
    {
      "Sid": "MarshaFindMediaDistribution",
      "Effect": "Allow",
      "Action": ["cloudfront:ListDistributions"],
      "Resource": "*"
    },
    {
      "Sid": "MarshaInvalidateMediaCache",
      "Effect": "Allow",
      "Action": ["cloudfront:CreateInvalidation"],
      "Resource": "arn:aws:cloudfront::your-account-id:distribution/your-distribution-id"
    }
  ]
}
```

For CloudFront, point the distribution origin at the same S3 bucket and set `AWS_S3_ENDPOINT_URL` to the CloudFront or custom domain. If the bucket itself is private, configure CloudFront origin access so browsers can read the CloudFront URL while Marsha writes with the IAM credentials above. When an owner deletes a canvas card, Marsha removes the run's `runs/<runId>/` objects from the bucket and then invalidates the matching `/runs/<runId>/*` CloudFront paths, so deleted images and videos stop being served from edge caches immediately instead of lingering until their TTL expires. Marsha finds the distribution by matching the `AWS_S3_ENDPOINT_URL` host against each distribution's domain or alternate domain name (CNAME), which is why the `cloudfront:ListDistributions` and `cloudfront:CreateInvalidation` permissions above are included; the invalidation is best-effort, so a public URL that points straight at S3 or missing CloudFront permissions simply skips it without blocking the delete.

### 3. Backblaze B2

Use Backblaze B2 when you want native B2 object storage:

```bash
APP_STORAGE_PROVIDER=backblaze-b2
BACKBLAZE_B2_KEY_ID=
BACKBLAZE_B2_APPLICATION_KEY=
BACKBLAZE_B2_BUCKET_NAME=
BACKBLAZE_B2_BUCKET_ID=
BACKBLAZE_B2_PUBLIC_BASE_URL=
```

`BACKBLAZE_B2_BUCKET_ID` is optional; set it to skip bucket lookup. `BACKBLAZE_B2_PUBLIC_BASE_URL` is optional; when unset, Marsha returns the bucket download URL from Backblaze B2.

### 4. Cloudflare R2

Use Cloudflare R2 when you want S3-compatible storage with an R2 public/custom domain:

```bash
APP_STORAGE_PROVIDER=cloudflare-r2
CLOUDFLARE_R2_ACCOUNT_ID=
CLOUDFLARE_R2_ACCESS_KEY_ID=
CLOUDFLARE_R2_SECRET_ACCESS_KEY=
CLOUDFLARE_R2_BUCKET_NAME=
CLOUDFLARE_R2_ENDPOINT_URL=https://<account-id>.r2.cloudflarestorage.com
CLOUDFLARE_R2_CUSTOM_DOMAIN_URL=
```

`CLOUDFLARE_R2_ENDPOINT_URL` must be the R2 S3 API endpoint. `CLOUDFLARE_R2_CUSTOM_DOMAIN_URL` must be a public R2.dev or custom domain base URL; it is the URL Marsha returns for stored media.

### 5. Hugging Face Storage Buckets

Use Hugging Face Storage Buckets when your media should live in a Hugging Face namespace and you generate S3 credentials from a Hugging Face access token:

```bash
APP_STORAGE_PROVIDER=huggingface-storage-buckets
HUGGINGFACE_STORAGE_NAMESPACE=
HUGGINGFACE_STORAGE_ACCESS_KEY_ID=
HUGGINGFACE_STORAGE_SECRET_ACCESS_KEY=
HUGGINGFACE_STORAGE_BUCKET_NAME=
HUGGINGFACE_STORAGE_PUBLIC_BASE_URL=
```

Marsha writes through the S3-compatible gateway at `https://s3.hf.co/<namespace>` using path-style addressing and `us-east-1`. `HUGGINGFACE_STORAGE_PUBLIC_BASE_URL` is optional; when blank, Marsha returns `https://s3.hf.co/<namespace>/<bucket>/<key>`.

### 6. MinIO

Use MinIO when you run your own S3-compatible object storage:

```bash
APP_STORAGE_PROVIDER=minio
MINIO_REGION=us-east-1
MINIO_ACCESS_KEY_ID=
MINIO_SECRET_ACCESS_KEY=
MINIO_BUCKET_NAME=
MINIO_ENDPOINT_URL=
MINIO_PUBLIC_BASE_URL=
```

`MINIO_ENDPOINT_URL` is the S3 API endpoint. `MINIO_PUBLIC_BASE_URL` is optional; when blank, Marsha returns `MINIO_ENDPOINT_URL/<bucket>/<key>`.

### 7. Scaleway Object Storage

Use Scaleway Object Storage when your deployment uses Scaleway buckets:

```bash
APP_STORAGE_PROVIDER=scaleway-object-storage
SCALEWAY_OBJECT_STORAGE_REGION=
SCALEWAY_OBJECT_STORAGE_ACCESS_KEY_ID=
SCALEWAY_OBJECT_STORAGE_SECRET_ACCESS_KEY=
SCALEWAY_OBJECT_STORAGE_BUCKET_NAME=
SCALEWAY_OBJECT_STORAGE_ENDPOINT_URL=
SCALEWAY_OBJECT_STORAGE_PUBLIC_BASE_URL=
```

`SCALEWAY_OBJECT_STORAGE_ENDPOINT_URL` defaults to `https://s3.<region>.scw.cloud`. `SCALEWAY_OBJECT_STORAGE_PUBLIC_BASE_URL` defaults to `https://<bucket>.s3.<region>.scw.cloud`.

### 8. DO Spaces Object Storage

Use DO Spaces Object Storage when your deployment uses DigitalOcean Spaces:

```bash
APP_STORAGE_PROVIDER=do-spaces-object-storage
SPACES_REGION=
SPACES_ACCESS_KEY_ID=
SPACES_SECRET_ACCESS_KEY=
SPACES_BUCKET_NAME=
SPACES_ENDPOINT_URL=
SPACES_PUBLIC_BASE_URL=
```

`SPACES_ENDPOINT_URL` defaults to `https://<region>.digitaloceanspaces.com`. `SPACES_PUBLIC_BASE_URL` defaults to `https://<bucket>.<region>.digitaloceanspaces.com`.

### 9. Vercel Blob

Use Vercel Blob when the app is deployed on Vercel and you want the simplest hosted object store:

```bash
APP_STORAGE_PROVIDER=vercel-blob
BLOB_READ_WRITE_TOKEN=
```

Create the token in Vercel Storage, add it to the same Vercel project as Marsha, then redeploy. Marsha writes objects under `runs/<runId>/<stepKey>/output-<index>.<ext>` and stores the returned Blob URL in run metadata.

## F. Inference Provider, Model, and Mode

Marsha runs workflow-driven media chains for applications that need an HTTP API instead of an interactive workflow UI. The built-in `chain` template starts with an image model, can pass through a second image model, runs an image-to-video model, and can optionally pass the video into a video-to-video modify model.

The catalog can include provider models that are exposed for direct routing even when they are not the recommended final step for the built-in `chain` template. Chain compatibility is enforced by the template layer at run creation time.

### Model workflows

The `chain` template defines ordered steps: required `image`, optional `refine`, required `video`, and optional `modify`. These optional steps produce the supported flow shapes below; they are not separate template slugs.

Step roles are derived from Semantic Lady metadata. Any image-kind model can be the first step; image-to-image models can also refine. The video step requires the `image-to-video` workflow and `generation_prompt`; modify requires `video-to-video` and `generation_prompt`. Models that only support text-to-video remain listed in the public catalog but cannot fill the chain's video step.

Run `pnpm readme:catalog` to refresh the generated catalog below from the installed Semantic Lady catalog and Marsha's chain compatibility rules.

<!-- BEGIN GENERATED MODEL CATALOG -->

Current catalog: **63 public models** and **104,044 valid model chains**.

| Model flow                    | Model input objects                                                                  | Model types                                                               | Catalog combinations |
| :---------------------------- | :----------------------------------------------------------------------------------- | :------------------------------------------------------------------------ | -------------------: |
| image → video                 | `image_model_input`, `video_model_input`                                             | `text-to-image` → `image-to-video`                                        |                  722 |
|                               |                                                                                      | `image-to-image` → `image-to-video`                                       |                      |
| image → image → video         | `image_model_input`, `refine_model_input`, `video_model_input`                       | `text-to-image` → `image-to-image` → `image-to-video`                     |               25,992 |
|                               |                                                                                      | `image-to-image` → `image-to-image` → `image-to-video`                    |                      |
| image → video → video         | `image_model_input`, `video_model_input`, `modify_model_input`                       | `text-to-image` → `image-to-video` → `video-to-video`                     |                2,090 |
|                               |                                                                                      | `image-to-image` → `image-to-video` → `video-to-video`                    |                      |
| image → image → video → video | `image_model_input`, `refine_model_input`, `video_model_input`, `modify_model_input` | `text-to-image` → `image-to-image` → `image-to-video` → `video-to-video`  |               75,240 |
|                               |                                                                                      | `image-to-image` → `image-to-image` → `image-to-video` → `video-to-video` |                      |

### Supported models

|  No | Inference provider | Model name                      | Type  | Mode options |
| --: | :----------------- | :------------------------------ | :---: | :----------- |
|   1 | Alibaba Cloud      | `qwen/image-2.1-pro`            | Image | BYOK/BabySea |
|   2 | Alibaba Cloud      | `qwen/image-2.1-turbo`          | Image | BYOK/BabySea |
|   3 | Alibaba Cloud      | `qwen/image-3`                  | Image | BYOK         |
|   4 | Alibaba Cloud      | `qwen/image-3-pro`              | Image | BYOK         |
|   5 | Alibaba Cloud      | `wan/2.6-image`                 | Image | BYOK         |
|   6 | Alibaba Cloud      | `wan/2.6-t2i`                   | Image | BYOK         |
|   7 | Alibaba Cloud      | `wan/2.7-image`                 | Image | BYOK         |
|   8 | Alibaba Cloud      | `wan/2.7-image-pro`             | Image | BYOK         |
|   9 | Alibaba Cloud      | `z/image-turbo`                 | Image | BYOK         |
|  10 | Alibaba Cloud      | `happyhorse/1.0-i2v`            | Video | BYOK         |
|  11 | Alibaba Cloud      | `happyhorse/1.0-r2v`            | Video | BYOK         |
|  12 | Alibaba Cloud      | `happyhorse/1.0-t2v`            | Video | BYOK         |
|  13 | Alibaba Cloud      | `happyhorse/1.0-video-edit`     | Video | BYOK         |
|  14 | Alibaba Cloud      | `happyhorse/1.1-i2v`            | Video | BYOK         |
|  15 | Alibaba Cloud      | `happyhorse/1.1-r2v`            | Video | BYOK         |
|  16 | Alibaba Cloud      | `happyhorse/1.1-t2v`            | Video | BYOK         |
|  17 | Alibaba Cloud      | `wan/2.7-i2v-2026-04-25`        | Video | BYOK         |
|  18 | Alibaba Cloud      | `wan/2.7-r2v`                   | Video | BYOK         |
|  19 | Alibaba Cloud      | `wan/2.7-t2v`                   | Video | BYOK         |
|  20 | Alibaba Cloud      | `wan/2.7-videoedit`             | Video | BYOK         |
|  21 | Alibaba Cloud      | `wan/3.0-video`                 | Video | BYOK         |
|  22 | Alibaba Cloud      | `wan/3.0-video-prime`           | Video | BYOK         |
|  23 | Black Forest Labs  | `bfl/flux-2-flex`               | Image | BYOK/BabySea |
|  24 | Black Forest Labs  | `bfl/flux-2-klein-4b`           | Image | BYOK/BabySea |
|  25 | Black Forest Labs  | `bfl/flux-2-klein-9b`           | Image | BYOK/BabySea |
|  26 | Black Forest Labs  | `bfl/flux-2-max`                | Image | BYOK/BabySea |
|  27 | Black Forest Labs  | `bfl/flux-2-pro`                | Image | BYOK/BabySea |
|  28 | Black Forest Labs  | `bfl/flux-3-image`              | Image | BYOK/BabySea |
|  29 | Black Forest Labs  | `bfl/flux-3-image-klein`        | Image | BYOK/BabySea |
|  30 | Black Forest Labs  | `bfl/flux-3-video`              | Video | BYOK/BabySea |
|  31 | BytePlus           | `bytedance/seedream-4`          | Image | BYOK/BabySea |
|  32 | BytePlus           | `bytedance/seedream-4.5`        | Image | BYOK/BabySea |
|  33 | BytePlus           | `bytedance/seedream-5`          | Image | BYOK/BabySea |
|  34 | BytePlus           | `bytedance/seedream-5-flash`    | Image | BYOK/BabySea |
|  35 | BytePlus           | `bytedance/seedream-5-lite`     | Image | BYOK/BabySea |
|  36 | BytePlus           | `bytedance/seedream-5-pro`      | Image | BYOK/BabySea |
|  37 | BytePlus           | `bytedance/seedream-5.5`        | Image | BYOK/BabySea |
|  38 | BytePlus           | `bytedance/seedance-1-pro`      | Video | BYOK/BabySea |
|  39 | BytePlus           | `bytedance/seedance-1-pro-fast` | Video | BYOK/BabySea |
|  40 | BytePlus           | `bytedance/seedance-2.0`        | Video | BYOK         |
|  41 | BytePlus           | `bytedance/seedance-2.0-fast`   | Video | BYOK         |
|  42 | BytePlus           | `bytedance/seedance-2.0-mini`   | Video | BYOK         |
|  43 | BytePlus           | `bytedance/seedance-2.5`        | Video | BYOK         |
|  44 | BytePlus           | `bytedance/seedance-2.5-flash`  | Video | BYOK         |
|  45 | Google             | `google/nano-banana`            | Image | BYOK         |
|  46 | Google             | `google/nano-banana-2`          | Image | BYOK         |
|  47 | Google             | `google/nano-banana-2-lite`     | Image | BYOK         |
|  48 | Google             | `google/nano-banana-2.1`        | Image | BYOK         |
|  49 | Google             | `google/nano-banana-pro`        | Image | BYOK         |
|  50 | Google             | `google/omni-flash`             | Video | BYOK         |
|  51 | OpenAI             | `openai/chatgpt-image-latest`   | Image | BYOK         |
|  52 | OpenAI             | `openai/image-1-mini`           | Image | BYOK         |
|  53 | OpenAI             | `openai/image-1.5`              | Image | BYOK         |
|  54 | OpenAI             | `openai/image-2`                | Image | BYOK         |
|  55 | OpenAI             | `openai/image-2.5-flare`        | Image | BYOK         |
|  56 | OpenAI             | `openai/image-2.5-sunburst`     | Image | BYOK         |
|  57 | OpenAI             | `openai/image-2.6-flare`        | Image | BYOK         |
|  58 | OpenAI             | `openai/image-2.6-sunburst`     | Image | BYOK         |
|  59 | Runway             | `runway/gen-4-image`            | Image | BYOK         |
|  60 | Runway             | `runway/gen-4-image-turbo`      | Image | BYOK         |
|  61 | Runway             | `runway/aleph-2`                | Video | BYOK         |
|  62 | Runway             | `runway/gen-4-turbo`            | Video | BYOK         |
|  63 | Runway             | `runway/gen-4.5`                | Video | BYOK         |

<!-- END GENERATED MODEL CATALOG -->

### Mode options

Set `APP_PROVIDER_MODE=byok` for direct inference provider execution or `APP_PROVIDER_MODE=babysea` for BabySea SDK execution.

Marsha supports two self-hosted provider modes:

| Mode      | Meaning                                                                                                                                    |
| :-------- | :----------------------------------------------------------------------------------------------------------------------------------------- |
| `byok`    | Marsha calls the inference provider directly with server-side provider credentials from your deployment environment.                       |
| `babysea` | Marsha calls BabySea with a server-side BabySea API key while keeping the same Marsha run routes, callback contract, and public model IDs. |

BabySea mode relies on the BabySea SDK's normalized `generation_*` contract. BYOK mode relies on Semantic Lady's normalized `generation_*` contract: it provides provider-aware model metadata, field definitions, enum options, defaults, and validation/UI alignment for direct adapters without storing credentials or executing provider calls.

All modes keep caller applications on Marsha API keys. Provider credentials never belong in frontend code or caller requests.

Caller applications authenticate to Marsha with Marsha API keys in both modes. Provider credentials should never be sent in chain requests, browser code, screenshots, public issues, or test fixtures.

### Model schema

Marsha exposes Semantic Lady model metadata through the API:

| Endpoint                       | Purpose                                              |
| :----------------------------- | :--------------------------------------------------- |
| `GET /api/v1/models`           | List supported models and schema URLs                |
| `GET /api/v1/models/{modelId}` | Return one Semantic Lady `generation_*` model schema |

Example model schema URL: `GET /api/v1/models/bfl/flux-2-max`.

BabySea mode keeps using BabySea's normalized `generation_*` schema. BYOK mode uses the Semantic Lady `generation_*` schema returned by these routes. Marsha does not publish a separate provider request schema catalog.

### References

| Inference/Execution | Type  | Documentation                                                                                                                            |
| :------------------ | :---- | :--------------------------------------------------------------------------------------------------------------------------------------- |
| BabySea             | Image | [https://babysea.ai/model-schema](https://babysea.ai/model-schema)                                                                       |
|                     | Video | [https://babysea.ai/model-schema](https://babysea.ai/model-schema)                                                                       |
| Alibaba Cloud       | Image | [https://www.alibabacloud.com/help/en/model-studio/image-generation](https://www.alibabacloud.com/help/en/model-studio/image-generation) |
|                     | Video | [https://www.alibabacloud.com/help/en/model-studio/video-generation](https://www.alibabacloud.com/help/en/model-studio/video-generation) |
| Black Forest Labs   | Image | [https://docs.bfl.ml/api-reference](https://docs.bfl.ml/api-reference)                                                                   |
| BytePlus            | Image | [https://docs.byteplus.com/en/docs/ModelArk/1541523](https://docs.byteplus.com/en/docs/ModelArk/1541523)                                 |
|                     | Video | [https://docs.byteplus.com/en/docs/ModelArk/1520757](https://docs.byteplus.com/en/docs/ModelArk/1520757)                                 |
| Google              | Image | [https://ai.google.dev/gemini-api/docs/image-generation](https://ai.google.dev/gemini-api/docs/image-generation)                         |
|                     | Video | [https://ai.google.dev/gemini-api/docs/video](https://ai.google.dev/gemini-api/docs/video)                                               |
| OpenAI              | Image | [https://developers.openai.com/api/docs/guides/image-generation](https://developers.openai.com/api/docs/guides/image-generation)         |
| Runway              | Image | [https://docs.dev.runwayml.com/api](https://docs.dev.runwayml.com/api)                                                                   |
|                     | Video | [https://docs.dev.runwayml.com/api](https://docs.dev.runwayml.com/api)                                                                   |

### Natural video openings

Image-to-video models pin the conditioning image as the literal first frame, so a chained clip opens on a frozen copy of the previous step before motion begins. Marsha softens that with editable code constants in [`lib/config/natural-video.ts`](lib/config/natural-video.ts) (not environment variables, so the decision ships with the image):

```ts
export const VIDEO_HANDOFF_AS_REFERENCE = false; // opt-in: open in motion at the source (BytePlus/Alibaba)
export const VIDEO_TRIM_LEAD_IN_MS = 800; // default fix: trim the static hold in ms (0 = off)
export const VIDEO_FFMPEG_PATH = 'ffmpeg'; // binary for the trim
```

By default Marsha treats every video model the same: it trims the first 800ms - the brief static hold - off every stored clip with ffmpeg, so no provider opens on the previous image. This is provider-agnostic, so it also covers Runway and Google, which have no reference mode. The reference option below is an opt-in, no-re-encode alternative for the two providers that support it (and the recommended fix on serverless runtimes where ffmpeg cannot run).

| Constant                     | Default  | Controls                                                                                                                                                                                                                                                                                                                                                                                                                                                              | When to change                                                                                                                                     |
| :--------------------------- | :------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------- |
| `VIDEO_HANDOFF_AS_REFERENCE` | `false`  | Opt-in. Sends the auto chain handoff image to the providers that support it (BytePlus Seedance, Alibaba Wan i2v) as a subject `reference_image` instead of a pinned `first_frame`, so the clip opens already in motion in the handoff's style. Only the auto handoff is affected - a caller-provided first image (`generation_input_image_file`) stays `first_frame`, Alibaba `r2v` models are unchanged, and Runway/Google have no reference mode so they ignore it. | Set `true` to also fix BytePlus/Alibaba at the source - the recommended opening fix on serverless runtimes like Vercel, where the trim cannot run. |
| `VIDEO_TRIM_LEAD_IN_MS`      | `800`    | Trims that many milliseconds off the start of every stored video output with ffmpeg, dropping the static hold uniformly across every provider (Runway and Google included, which ignore the reference role). Needs an output storage provider (bytes are downloaded to re-encode) and ffmpeg (bundled in the Docker image); fails open to the original bytes on any error, a safe no-op without ffmpeg (e.g. Vercel).                                                 | Lower toward `500` if it clips real motion, raise toward `1000` if a hold remains; set `0` to disable the trim.                                    |
| `VIDEO_FFMPEG_PATH`          | `ffmpeg` | Path to the ffmpeg binary used by the trim.                                                                                                                                                                                                                                                                                                                                                                                                                           | Set an absolute path if ffmpeg is not on `PATH`.                                                                                                   |

Why trim by default: it is the only fix that works for every provider, since Runway and Google always treat the input as their literal first frame. The reference option is a no-re-encode alternative for the two providers that support it, and the recommended choice on serverless runtimes where ffmpeg cannot run.

## G. Agentic Workflow

Marsha supports three `chain_runner` modes:

| chain_runner                 | What it does                                                                                                                                        |
| ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| Self Control                 | Runs the current canvas prompts end-to-end using `execution.type = "self_control"`.                                                                 |
| Agentic Workflow · Copilot   | Runs the first step from the user's seed prompt, then pauses at each downstream checkpoint so you can approve or edit the planner's next prompt.    |
| Agentic Workflow · Autopilot | Runs the first step from the user's seed prompt, then lets the planner write each downstream prompt and schema-valid required fields automatically. |

The Agentic Workflow uses Amazon Nova through Amazon Bedrock as a prompt-planning layer. It does not add a fifth model role to `chain_models`; the media workflow remains `image_model`, optional `refine_model`, `video_model`, and optional `modify_model`. It stores checkpoint suggestions, selected prompts, validation outcomes, repair attempts, instruction version, schema version, model id, latency, and token usage in Aurora alongside the run timeline.

Agentic Workflow prompts live under `lib/agents/instructions` and follow Amazon's published Amazon Nova prompting guidance. The planner sends Amazon Nova a stable system prompt (persona; an extended-thinking reasoning method, Amazon Nova 2 reasoning mode at low effort, with no `<thinking>` tags, that observes the media first, diverges into three deliberately distinct directions, then decides; the schema-true JSON output contract returned in an `<output>` block; and a trust boundary that treats run input and media as untrusted data) plus a per-run user message carrying the media and context. The first pass runs in Amazon Nova 2 reasoning mode (low effort, temperature 1/top-p 0.9, with a 10k-token budget that holds the private reasoning and the final JSON) so the three suggestions genuinely differ, while the one-pass self-repair turns reasoning off and stays greedy (temperature 0, top-k 1) for reliable structured output. Grounding follows the Amazon Nova "provide supporting text" RAG pattern: Marsha frames the downstream schema, current models, prior params, and a typed internal tool boundary (`read_downstream_schema`, `select_schema_defaults`) as the planner's trusted reference and instructs it to use only the schema fields, enums, and limits that appear there. Marsha also pins provider-native prompt enhancement off by default on the planner's proposed parameters, so a model default cannot silently rewrite the planned prompt (in Copilot a reviewer can opt back in). Bedrock tool calling and Knowledge Bases are not required for the current flow; add a Knowledge Base later only for durable brand/style memory across runs (`read_previous_step_summary` and `retrieve_brand_context` are reserved for that).

Configure the Chain planner with:

```bash
AGENT_CHAIN_AWS_BEDROCK_TOKEN=
AGENT_CHAIN_AWS_BEDROCK_REGION=us-east-1
AGENT_CHAIN_AWS_BEDROCK_AGENT=us.amazon.nova-2-lite-v1:0
```

Until Marsha Media Storage is enabled, the Agentic Workflow reads previous outputs from the existing provider URL or inline data URL. Provider URLs can expire, redirect, or exceed the temporary 24MB checkpoint media limit, so storage should be added before relying on long-running or large-video Agentic Workflow runs in production.

> Next feature: Showrunner (Qwen). The repository includes an early Showrunner Qwen agent client, instructions, app-owned tools, and unit tests. It is not connected to a production workflow, API route, or UI, so Showrunner generation is not available in this release. `AGENT_SHOWRUNNER_QWEN` is reserved for the planned integration and defaults to `qwen3.7-plus`. Setting it alone does not activate Showrunner.

### Tuning the planner

The Chain planner model id, region, and Bedrock key above are environment variables. The planner's reasoning depth, creativity, and token budget are code constants in [`lib/agents/amazon-nova.ts`](lib/agents/amazon-nova.ts), so a self-hoster can tune them to their own latency, cost, and quality needs:

```ts
const AGENT_MAX_OUTPUT_TOKENS = 10000; // must hold the reasoning AND the final JSON
const AGENT_REASONING_EFFORT = 'low'; // 'low' | 'medium' | 'high'
const AGENT_REASONING_TEMPERATURE = 1; // creative (first) pass only
const AGENT_REASONING_TOP_P = 0.9; // creative (first) pass only
```

| Constant                      | Default | Controls                                                                                                                                                                                                 | When to change                                                                                        |
| :---------------------------- | :------ | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------- |
| `AGENT_REASONING_EFFORT`      | `low`   | Amazon Nova 2 extended-thinking depth on the creative pass. `low` fits this single-pass image + schema analysis; `medium` suits multi-step/multi-tool coordination; `high` targets STEM-grade reasoning. | Raise to `medium` for complex briefs if you accept higher latency and cost.                           |
| `AGENT_REASONING_TEMPERATURE` | `1`     | Creativity of the three suggestions. Higher diverges more (and slightly raises malformed-JSON odds, which the repair pass absorbs).                                                                      | Lower toward `0.7` for safer, more conservative variations.                                           |
| `AGENT_REASONING_TOP_P`       | `0.9`   | Nucleus-sampling breadth on the creative pass.                                                                                                                                                           | Pair with temperature; lower for tighter output.                                                      |
| `AGENT_MAX_OUTPUT_TOKENS`     | `10000` | Output budget. Reasoning tokens are billed as output and count against this, so it must hold the private reasoning _and_ the final JSON (Amazon Nova 2 allows up to ~65k).                               | Raise it whenever you raise effort, or the answer can be truncated to an empty, unparseable response. |

Two hard rules from the Amazon Nova 2 docs: reasoning effort `high` forbids `temperature`, `topP`, and `topK` (keep effort at `low`/`medium` if you tune those), and the one-pass self-repair always runs greedy (temperature 0, top-k 1) with reasoning off so a malformed creative response still gets a reliable structured fix, it is intentionally not tunable.

### Amazon Bedrock: Amazon Nova 2 Lite

The Agentic Workflow runs on Amazon Nova 2 Lite through Amazon Bedrock (`AGENT_CHAIN_AWS_BEDROCK_AGENT=us.amazon.nova-2-lite-v1:0` by default) and Marsha calls it through the `Converse` API (see [`lib/agents/amazon-nova.ts`](lib/agents/amazon-nova.ts)).

Amazon Nova 2 Lite is Amazon's cost-efficient multimodal model for simple automation, document processing, and customer support across text, images, and video. For more information about model development and performance.

| Property          | Value        |
| :---------------- | :----------- |
| Model launch date | Dec 02, 2025 |
| Model lifecycle   | Active       |
| Context window    | 1M tokens    |
| Max output tokens | 64K          |
| Knowledge cutoff  | Oct 2025     |

#### Modalities

| Modality  | Input | Output |
| :-------- | :---: | :----: |
| Text      |  ✅   |   ✅   |
| Image     |  ✅   |   ❌   |
| Video     |  ✅   |   ❌   |
| Audio     |  ❌   |   ❌   |
| Speech    |  ❌   |   ❌   |
| Embedding |   -   |   ❌   |

#### APIs and endpoints

`bedrock-runtime` is the only supported endpoint (`bedrock-mantle` is not supported). Supported APIs: Converse ✅ and Invoke ✅ (Chat Completions ❌, Responses ❌). Marsha uses Converse.

#### Prompt caching

| Supported | Min tokens/checkpoint | Max checkpoints | TTL       | Cacheable fields        |
| :-------: | :-------------------- | :-------------: | :-------- | :---------------------- |
|    ✅     | 1K\*                  |        4        | 5 minutes | `system` and `messages` |

\* Amazon Nova models support up to 20K tokens for prompt caching, primarily for text prompts. See [Prompt caching](https://docs.aws.amazon.com/bedrock/latest/userguide/prompt-caching.html).

### Amazon Bedrock: Guardrails

#### How Marsha uses Guardrails

- Code: When enabled, Marsha checks text generation prompts before provider calls and filters agent suggestions. Blocked chain prompts fail the step and are recorded in the audit log. See [`lib/agents/guardrails.ts`](lib/agents/guardrails.ts), [`lib/chains/runner.ts`](lib/chains/runner.ts), and [`lib/agents/agentcore/planner.ts`](lib/agents/agentcore/planner.ts).
- UI: The Governance dashboard's Guardrails view shows check/block statistics and logged decisions. Blocked prompts appear as failed chain steps; see [`app/dashboard/governance/governance-client.tsx`](app/dashboard/governance/governance-client.tsx).
- Scope: Marsha currently checks text only, not images or generated media. If a Guardrails API call fails during chain execution, Marsha records the error and continues the provider step.

#### Configuration

| Section                                      | Setting                                                   | Selection                                     |
| :------------------------------------------- | :-------------------------------------------------------- | :-------------------------------------------- |
| Provide guardrail details                    | Name                                                      | `your guardrail name`                         |
|                                              | Messaging for blocked prompts                             | `your messaging`                              |
|                                              | Messaging for blocked responses                           | `your messaging`                              |
|                                              | Enable cross-Region inference for your guardrail          | Check / enabled                               |
|                                              | Choose guardrail profile                                  | US Guardrail v1:0 - default                   |
| Configure content filters (optional)         | Harmful categories - Configure harmful categories filters | Toggle on / enabled                           |
|                                              | Row `Enable`                                              | Text, Image                                   |
|                                              | Row `Category`                                            | Hate, Insults, Sexual, Violence, Misconduct   |
|                                              | Row `Guardrail action`                                    | Block, Detect (no action)                     |
|                                              | Row `Set threshold`                                       | None, Low, Medium, High                       |
|                                              | Prompt attacks - Configure prompt attacks filter          | Toggle on / enabled                           |
|                                              | Row `Enable`                                              | Text, Image                                   |
|                                              | Row `Category`                                            | Prompt Attack                                 |
|                                              | Row `Guardrail action`                                    | Block, Detect (no action)                     |
|                                              | Row `Set threshold`                                       | None, Low, Medium, High                       |
|                                              | Content filters tier                                      | Standard - recommended                        |
|                                              | Cross-Region inference is enabled for this guardrail      | Check / enabled                               |
| Add denied topics (optional)                 | Configuration                                             | Adjust based on your needs                    |
| Add word filters (optional)                  | Configuration                                             | Adjust based on your needs                    |
| Add sensitive information filters (optional) | Configuration                                             | Adjust based on your needs                    |
| Add contextual grounding check (optional)    | Configuration                                             | Adjust based on your needs                    |
| Add Automated Reasoning check (optional)     | Configuration                                             | Adjust based on your needs                    |
| Review and create                            | Final step                                                | Review your setup and then `Create guardrail` |

\* For more information, see the [Amazon Bedrock Guardrails documentation](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails.html).

### Amazon Bedrock: AgentCore

Standalone agent container for [Amazon Bedrock AgentCore Runtime](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide). Hosts the Marsha multi-agent planner (planner, validator, quality agents) as a lightweight Node.js HTTP server that calls Amazon Bedrock Converse API internally.

> Part of the Marsha AI media orchestration platform. This container is deployed to AgentCore Runtime so the control plane can invoke agents via `POST /agents/{agentId}/invoke`. When AgentCore is not configured, Marsha falls back to direct Bedrock Converse calls; this container adds managed hosting, memory, and observability.

#### Architecture

```
Marsha Control Plane (Next.js)
  └── lib/agents/agentcore/runtime.ts
        │
        │  POST /agents/{agentId}/invoke
        ▼
┌──────────────────────────────────────────┐
│  AgentCore Runtime (AWS-managed)         │
│  ┌─────────────────────────────────────┐ │
│  │  This Container (agent/)            │ │
│  │  ├── server.ts  (Fastify, port 8080)│ │
│  │  └── handler.ts (Bedrock Converse)  │ │
│  │      │                              │ │
│  │      ├── marsha-planner             │ │
│  │      │   Nova 2 Lite, reasoning=low │ │
│  │      │   temp=1.0, 10K tokens       │ │
│  │      │                              │ │
│  │      ├── marsha-validator           │ │
│  │      │   Nova 2 Lite, temp=0.0      │ │
│  │      │   Schema compliance fix      │ │
│  │      │                              │ │
│  │      └── marsha-quality             │ │
│  │          Nova 2 Lite, temp=0.0      │ │
│  │          Content safety review      │ │
│  └─────────────────────────────────────┘ │
│                                          │
│  AWS IAM Role provides:                  │
│    • Amazon ECR image pull               │
│    • Amazon Bedrock InvokeModel          │
│    • Amazon Bedrock ApplyGuardrail       │
│    • Amazon CloudWatch Logs              │
└──────────────────────────────────────────┘
```

#### Quick Start

##### Prerequisites

- AWS CLI v2 configured with credentials (`aws sts get-caller-identity` should return your account)
- Docker installed and running
- IAM user with the deploy policy below attached

##### 0. IAM policy for the deploy user

The IAM user running the deploy scripts needs permissions for ECR, AgentCore, IAM role creation, and STS. Create an inline policy named `MarshaAgentCoreDeploy` on your IAM user:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ECRManage",
      "Effect": "Allow",
      "Action": [
        "ecr:CreateRepository",
        "ecr:DescribeRepositories",
        "ecr:DescribeImages",
        "ecr:GetAuthorizationToken",
        "ecr:BatchCheckLayerAvailability",
        "ecr:InitiateLayerUpload",
        "ecr:UploadLayerPart",
        "ecr:CompleteLayerUpload",
        "ecr:PutImage",
        "ecr:BatchGetImage",
        "ecr:GetDownloadUrlForLayer"
      ],
      "Resource": "*"
    },
    {
      "Sid": "AgentCoreManage",
      "Effect": "Allow",
      "Action": "bedrock-agentcore:*",
      "Resource": "*"
    },
    {
      "Sid": "IAMRoleForAgentCore",
      "Effect": "Allow",
      "Action": [
        "iam:CreateRole",
        "iam:UpdateAssumeRolePolicy",
        "iam:PutRolePolicy",
        "iam:GetRole",
        "iam:PassRole"
      ],
      "Resource": "arn:aws:iam::*:role/MarshaAgentCoreExecutionRole"
    },
    {
      "Sid": "ServiceLinkedRoles",
      "Effect": "Allow",
      "Action": ["iam:CreateServiceLinkedRole", "iam:ListRoles", "iam:GetRole"],
      "Resource": "*"
    },
    {
      "Sid": "STSIdentity",
      "Effect": "Allow",
      "Action": "sts:GetCallerIdentity",
      "Resource": "*"
    }
  ]
}
```

| Statement           | Purpose                                                                                    |
| ------------------- | ------------------------------------------------------------------------------------------ |
| ECRManage           | Create Amazon ECR repository, authenticate Docker, push container images                   |
| AgentCoreManage     | Create, update, and query AgentCore Runtimes                                               |
| IAMRoleForAgentCore | Create the execution role that AgentCore uses at runtime to pull images and invoke Bedrock |
| STSIdentity         | Deploy script resolves your AWS account ID via `aws sts get-caller-identity`               |

To attach the policy:

1. Go to IAM Console → Users → select your deploy user
2. Add permissions → Create inline policy → JSON tab
3. Paste the policy above, name it `MarshaAgentCoreDeploy`, and create

Then configure the AWS CLI:

```bash
aws configure
# AWS Access Key ID: <your key>
# AWS Secret Access Key: <your secret>
# Default region name: us-east-1
# Default output format: json

# Verify:
aws sts get-caller-identity
```

##### 1. Create IAM execution role (one-time)

This creates `MarshaAgentCoreExecutionRole`, the role that AgentCore Runtime assumes when running your container. This is separate from your deploy user's permissions above.

```bash
bash scripts/create-iam-role.sh
```

The execution role grants AgentCore Runtime permissions to:

| Permission                                                                     | Why AgentCore needs it                                 |
| ------------------------------------------------------------------------------ | ------------------------------------------------------ |
| `ecr:GetDownloadUrlForLayer`, `ecr:BatchGetImage`, `ecr:GetAuthorizationToken` | Pull your container image from Amazon ECR              |
| `bedrock:InvokeModel`, `bedrock:InvokeModelWithResponseStream`                 | Call Nova 2 Lite via Converse API inside the container |
| `bedrock:ApplyGuardrail`                                                       | Quality agent checks prompts against your Guardrails   |
| `logs:CreateLogGroup`, `logs:CreateLogStream`, `logs:PutLogEvents`             | Write container logs to CloudWatch                     |

##### 2. Deploy to AgentCore

```bash
bash scripts/deploy-agentcore.sh
```

This will:

1. Create Amazon ECR repository `marsha-agent` (idempotent)
2. Build a `linux/arm64` Docker image (AgentCore requires ARM64)
3. Push to ECR
4. Create or update an AgentCore Runtime and endpoint

##### 3. Configure Marsha

After the runtime and endpoint are created, construct the endpoint URL and add it to your Marsha `.env`.

##### Finding your endpoint URL

The endpoint URL follows this pattern:

```
https://bedrock-agentcore.{REGION}.amazonaws.com/runtimes/{RUNTIME_ID}/endpoints/{ENDPOINT_NAME}
```

You can find the values from:

| Value           | Where to find it                                                                       |
| --------------- | -------------------------------------------------------------------------------------- |
| `REGION`        | The AWS region you deployed to (e.g. `us-east-1`)                                      |
| `RUNTIME_ID`    | AgentCore console → your runtime → Runtime ID (e.g. `marsha_agent_runtime-x24prC4w85`) |
| `ENDPOINT_NAME` | AgentCore console → your runtime → Endpoints tab → Name (e.g. `marsha_endpoint`)       |

Or via CLI:

```bash
# Get runtime ID
aws bedrock-agentcore-control list-agent-runtimes --region us-east-1 \
  --query 'agentRuntimes[0].agentRuntimeId' --output text

# Get endpoint name
aws bedrock-agentcore-control list-agent-runtime-endpoints \
  --agent-runtime-id <RUNTIME_ID> --region us-east-1 \
  --query 'agentRuntimeEndpoints[0].name' --output text
```

##### Set the env vars

```bash
# Required. The full AgentCore endpoint URL
AGENTCORE_RUNTIME_ENDPOINT=https://bedrock-agentcore.us-east-1.amazonaws.com/runtimes/<RUNTIME_ID>/endpoints/<ENDPOINT_NAME>

# Optional. Leave empty unless you put an API Gateway in front of AgentCore
AGENTCORE_GATEWAY_ENDPOINT=

# Enable session memory for chain context across agent invocations
AGENTCORE_MEMORY_ENABLED=true
```

Example with real values:

```bash
AGENTCORE_RUNTIME_ENDPOINT=https://bedrock-agentcore.us-east-1.amazonaws.com/runtimes/marsha_agent_runtime-x24prC4w85/endpoints/marsha_endpoint
AGENTCORE_GATEWAY_ENDPOINT=
AGENTCORE_MEMORY_ENABLED=true
```

| Variable                     | Required                 | Description                                                                                                                                                                                  |
| ---------------------------- | ------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `AGENTCORE_RUNTIME_ENDPOINT` | Yes (for AgentCore mode) | Full URL to your AgentCore Runtime endpoint. Marsha appends `/agents/{agentId}/invoke` to this.                                                                                              |
| `AGENTCORE_GATEWAY_ENDPOINT` | No                       | Only set if you place an API Gateway (e.g. for custom auth or rate limiting) in front of AgentCore. When set, Marsha uses this URL instead of `AGENTCORE_RUNTIME_ENDPOINT` for invoke calls. |
| `AGENTCORE_MEMORY_ENABLED`   | No (default: `false`)    | When `true`, the AgentCore client stores chain context in session memory so agents can access previous step outputs.                                                                         |

##### Environment overrides for deploy scripts

| Variable             | Default                          | Description                         |
| -------------------- | -------------------------------- | ----------------------------------- |
| `AWS_ACCOUNT_ID`     | Auto-detected via `sts`          | Your AWS account ID                 |
| `AWS_REGION`         | `us-east-1`                      | Region for Amazon ECR and AgentCore |
| `ECR_REPO_NAME`      | `marsha-agent`                   | Amazon ECR repository name          |
| `AGENT_RUNTIME_NAME` | `marsha-agent-runtime`           | AgentCore Runtime name              |
| `IMAGE_TAG`          | `latest`                         | Docker image tag                    |
| `EXECUTION_ROLE_ARN` | Auto-constructed from account ID | IAM role for AgentCore execution    |

#### Local Development

```bash
# Install deps
npm install

# Run with hot-reload
npm run dev

# Test health
curl http://localhost:8080/health

# Test invoke
curl -X POST http://localhost:8080/agents/marsha-planner/invoke \
  -H 'Content-Type: application/json' \
  -d '{
    "messages": [{"role": "user", "content": "Plan a cinematic portrait shot"}],
    "modelOverride": "us.amazon.nova-2-lite-v1:0",
    "temperature": 1,
    "maxTokens": 10000
  }'
```

#### Docker Local Test

```bash
docker build -t marsha-agent .
docker run -p 8080:8080 \
  -e AWS_REGION=us-east-1 \
  -e AWS_ACCESS_KEY_ID=... \
  -e AWS_SECRET_ACCESS_KEY=... \
  marsha-agent
```

#### Environment Variables

| Variable        | Default                      | Description            |
| --------------- | ---------------------------- | ---------------------- |
| `PORT`          | `8080`                       | Server port            |
| `HOST`          | `0.0.0.0`                    | Server bind address    |
| `AWS_REGION`    | `us-east-1`                  | AWS region for Bedrock |
| `BEDROCK_MODEL` | `us.amazon.nova-2-lite-v1:0` | Default Bedrock model  |

> Note: When running in AgentCore Runtime, AWS credentials are automatically provided via the execution role. No need to set `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY`.

#### Agents

| Agent ID           | Purpose                             | Temperature | Reasoning               |
| ------------------ | ----------------------------------- | ----------- | ----------------------- |
| `marsha-planner`   | Creative direction, prompt planning | 1.0         | Extended thinking (low) |
| `marsha-validator` | Schema compliance validation        | 0.0         | Disabled                |
| `marsha-quality`   | Content safety review               | 0.0         | Disabled                |

#### HTTP Endpoints

| Method | Path                      | Description                                      |
| ------ | ------------------------- | ------------------------------------------------ |
| GET    | `/health`                 | Health check (AgentCore uses this for readiness) |
| POST   | `/agents/:agentId/invoke` | Invoke an agent with messages and tools          |
| PUT    | `/memory/:sessionId`      | Store a value in session memory                  |
| GET    | `/memory/:sessionId`      | Read session memory entries                      |

##### Invoke request shape

```json
{
  "messages": [
    { "role": "system", "content": "..." },
    { "role": "user", "content": "..." }
  ],
  "tools": [
    { "name": "read_model_schema", "description": "...", "inputSchema": {} }
  ],
  "modelOverride": "us.amazon.nova-2-lite-v1:0",
  "systemPrompt": "You are Chain Agent...",
  "temperature": 1,
  "maxTokens": 10000,
  "sessionId": "optional-session-id"
}
```

##### Invoke response shape

```json
{
  "sessionId": "uuid",
  "messages": [{ "role": "assistant", "content": "<output>{...}</output>" }],
  "toolCalls": [],
  "usage": { "inputTokens": 1234, "outputTokens": 5678 },
  "metadata": {
    "agentId": "marsha-planner",
    "modelId": "...",
    "stopReason": "end_turn"
  }
}
```

This matches the protocol expected by [`lib/agents/agentcore/runtime.ts`](lib/agents/agentcore/runtime.ts) in the Marsha control plane.

## H. AI Governance Dashboard

Marsha includes an AI Governance Dashboard that provides MSPs and platform operators visibility into AI usage, content safety decisions, and compliance audit trails.

### Governance data flow

```mermaid
flowchart LR
  RUN[Chain Run] --> STEP[Chain Step]
  STEP --> GUARDCHECK[guardrails.prompt_check]
  STEP --> CHECKPOINT[agent_checkpoint.created]
  STEP --> APPROVE[agent_checkpoint.approved]
  RUN --> RUNCREATED[run.created]

  GUARDCHECK --> AUDIT[(app_private.audit_event)]
  CHECKPOINT --> AUDIT
  APPROVE --> AUDIT
  RUNCREATED --> AUDIT
  RUN --> RUNCOUNT[Run Count Queries]
  STEP --> STEPCOUNT[Step Key and Kind Queries]

  AUDIT --> API[Protected Governance API]
  RUNCOUNT --> API
  STEPCOUNT --> API

  API --> OVERVIEW[Overview Tab<br/>runs, checks, blocks,<br/>checkpoints, copilot approvals]
  API --> AUDITVIEW[Audit Tab<br/>paginated event log]
  API --> GUARDVIEW[Guardrails Tab<br/>checks, blocks, block rate]
  API --> USAGE[Usage Tab<br/>runs by status,<br/>steps by key and status,<br/>agent checkpoint stats]

  API --> RUNAPI[GET /chains/get/:runId<br/>guardrail_checks array]
  RUNAPI --> CANVAS[Canvas Guardrails Cards<br/>per-step pass/block/checking]

  OWNER[MSP Owner] --> OVERVIEW
  OWNER --> AUDITVIEW
  OWNER --> GUARDVIEW
  OWNER --> USAGE
  OWNER --> CANVAS

  classDef source fill:#ecfeff,stroke:#0891b2,stroke-width:1.5px,color:#164e63
  classDef data fill:#eef2ff,stroke:#4f46e5,stroke-width:1.8px,color:#111827
  classDef api fill:#e0f2fe,stroke:#0284c7,stroke-width:1.8px,color:#082f49
  classDef view fill:#f8fafc,stroke:#94a3b8,stroke-width:1.5px,color:#0f172a
  classDef canvas fill:#f0fdf4,stroke:#16a34a,stroke-width:1.5px,color:#14532d

  class RUN,STEP,GUARDCHECK,CHECKPOINT,APPROVE,RUNCREATED source
  class AUDIT,RUNCOUNT,STEPCOUNT data
  class API,RUNAPI api
  class OVERVIEW,AUDITVIEW,GUARDVIEW,USAGE,OWNER view
  class CANVAS canvas
```

### Dashboard views

Access the dashboard at `/dashboard/governance`. It provides four tab views:

| View       | Path                                     | What it shows                                                                                                 |
| :--------- | :--------------------------------------- | :------------------------------------------------------------------------------------------------------------ |
| Overview   | `/dashboard/governance` (default)        | Total chain runs, guardrail checks/blocks, agent checkpoints, copilot approvals (historical), and key metrics |
| Audit      | `/dashboard/governance` → Audit tab      | Paginated audit event log with action, run ID, full details JSON, and timestamp                               |
| Guardrails | `/dashboard/governance` → Guardrails tab | Check/block counts, block rate percentage, individual guardrail decisions per run                             |
| Usage      | `/dashboard/governance` → Usage tab      | Runs by status, steps by step key and status (image/refine/video/modify), agent checkpoint stats              |

### API

The governance data is served from a session-protected API route:

| Endpoint                                        | Description                                                                  |
| :---------------------------------------------- | :--------------------------------------------------------------------------- |
| `GET /api/dashboard/governance?view=overview`   | Run counts, guardrail stats, copilot approvals, and agent checkpoint summary |
| `GET /api/dashboard/governance?view=audit`      | Paginated audit events from `app_private.audit_event`                        |
| `GET /api/dashboard/governance?view=guardrails` | Guardrail check/block events and statistics                                  |
| `GET /api/dashboard/governance?view=stats`      | Runs by status, steps by step key and status, agent checkpoint stats         |

### Implementation

- Server page: [`app/dashboard/governance/page.tsx`](app/dashboard/governance/page.tsx) — requires owner session
- Client component: [`app/dashboard/governance/governance-client.tsx`](app/dashboard/governance/governance-client.tsx) — 4-tab UI with Badge, Button, Card, Table components
- API route: [`app/api/dashboard/governance/route.ts`](app/api/dashboard/governance/route.ts) — session-protected, queries Aurora
- Data layer: [`lib/chains/aurora-store.ts`](lib/chains/aurora-store.ts) — governance query methods (`countRuns`, `getAuditEvents`, `getGuardrailStats`, `getAgentCheckpointStats`, `getStepKeyCounts`, `getGuardrailEventsForRun`)
- Navigation: Governance link in the dashboard sidebar ([`app/dashboard/dashboard-shell.tsx`](app/dashboard/dashboard-shell.tsx))

### What gets audited

Every AI decision in Marsha is logged to `app_private.audit_event`:

| Event type                  | When it fires                                         | What it records                                                       |
| :-------------------------- | :---------------------------------------------------- | :-------------------------------------------------------------------- |
| `guardrails.prompt_check`   | Before every provider call when Guardrails is enabled | step_key, blocked (true/false), action (NONE or GUARDRAIL_INTERVENED) |
| `guardrails.check_error`    | When a Guardrail API call fails (non-blocking)        | step_key, error message                                               |
| `agent_checkpoint.created`  | When the planner suggests next-step parameters        | checkpoint_id, mode (copilot/autopilot), step_key                     |
| `agent_checkpoint.approved` | When a user approves a copilot checkpoint             | step_key, checkpoint_id                                               |
| `run.created`               | When a new chain run is created                       | execution config, chain_slug, provider_mode, byok_providers           |
| `run.canceled`              | When a run is canceled by the client                  | run_id                                                                |

### Lab: live testing and investigation

The `docs/_lab/` directory contains raw testing evidence and investigation notes from production guardrails validation:

| Document                                                                     | Purpose                                                                                                                                                     |
| :--------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [`marsha-live-testing-results.md`](docs/_lab/marsha-live-testing-results.md) | 28 live runs across 4 guardrail configurations (Block High/Medium/Low, Detect High) × 7 prompts with raw Aurora psql and Governance Dashboard JSON for each |
| [`marsha-case-investigate.md`](docs/_lab/marsha-case-investigate.md)         | Production investigation of duplicate audit events, misleading dashboard metrics, and zombie run — with root cause analysis and fixes                       |
| [`marsha-case-governance.txt`](docs/_lab/marsha-case-governance.txt)         | Raw Aurora psql query output from the governance investigation                                                                                              |

### AgentCore container deployment

```mermaid
flowchart LR
  CODE[Marsha Agent Source<br/>agent/src]
  DOCKER[Docker Build<br/>node:22-alpine]
  ROLE[IAM Execution Role<br/>ECR / Bedrock / CloudWatch]
  ECR[Amazon ECR Repository]
  RUNTIME[AgentCore Runtime]

  CODE --> DOCKER
  DOCKER --> ECR
  ROLE --> RUNTIME
  ECR --> RUNTIME

  RUNTIME --> PLAN[marsha-planner]
  RUNTIME --> VALID[marsha-validator]
  RUNTIME --> QA[marsha-quality]

  PLAN --> NOVA[Amazon Nova 2 Lite]
  VALID --> NOVA
  QA --> NOVA

  classDef build fill:#ecfeff,stroke:#0891b2,stroke-width:1.5px,color:#164e63
  classDef aws fill:#faf5ff,stroke:#7c3aed,stroke-width:1.8px,color:#2e1065
  classDef agent fill:#e0f2fe,stroke:#0284c7,stroke-width:1.8px,color:#082f49

  class CODE,DOCKER build
  class ROLE,ECR,RUNTIME,NOVA aws
  class PLAN,VALID,QA agent
```

## I. Canvas and UI

### Workflow canvas

The visual workflow canvas is built with [React Flow](https://reactflow.dev) (`@xyflow/react`), which provides the node, edge, and canvas interaction primitives used by Marsha's model-chain editor.

### Icons

[Font Awesome](https://fontawesome.com) provides Marsha's interface and brand icons through the shared [Font Awesome icon components](components/icons/font-awesome-icon.tsx).

For your own deployment, create a Font Awesome Kit for your application and replace the Kit URL in the root [layout](app/layout.tsx) with your own:

```tsx
src = 'https://kit.fontawesome.com/YOUR_KIT_ID.js';
```

Do not reuse Marsha's Kit URL or ID. Keep the script's `lazyOnload` strategy and `data-auto-replace-svg="nest"` attribute. Marsha's Content Security Policy already allows `kit.fontawesome.com` and `ka-f.fontawesome.com`; update [`lib/security/csp.ts`](lib/security/csp.ts) if your Kit uses different hosts.

## J. Deployment

Marsha exposes one-click deploy buttons for DigitalOcean, Netlify, Railway, Render, and Vercel. Add the required environment values after project creation, run `pnpm run db:migrate` once against production, and configure an external scheduler for `/api/cron/process-runs` on hosts that do not read `vercel.json`.

Vercel's Node.js Version setting controls the runtime; `package.json` intentionally omits `engines.node` so it does not override the project setting.

| Type             | Host                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| :--------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| One-click deploy | [DigitalOcean](https://cloud.digitalocean.com/apps/new?repo=https://github.com/akira-connect/marsha/tree/main)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
|                  | [Netlify](https://app.netlify.com/start/deploy?repository=https://github.com/akira-connect/marsha)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
|                  | [Railway](https://railway.com/deploy/marsha?referralCode=_FJpRb)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
|                  | [Render](https://render.com/deploy?repo=https://github.com/akira-connect/marsha)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
|                  | [Vercel](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fakira-connect%2Fmarsha&project-name=marsha&repository-name=marsha&env=NEXT_PUBLIC_SITE_URL,OWNER_EMAIL,OWNER_PASSWORD,OWNER_SESSION_SECRET,APP_DATABASE,DATABASE_URL,APP_API_KEY,APP_CRON_SECRET,APP_CALLBACK_SECRET,APP_PROVIDER_MODE,DASHSCOPE_API_KEY,BFL_API_KEY,BFL_REGION,BFL_API_BASE_URL,ARK_API_KEY,GEMINI_API_KEY,OPENAI_API_KEY,RUNWAYML_API_SECRET,BABYSEA_API_KEY,BABYSEA_REGION,BABYSEA_API_BASE_URL,AGENT_CHAIN_AWS_BEDROCK_TOKEN,AGENT_CHAIN_AWS_BEDROCK_REGION,AGENT_CHAIN_AWS_BEDROCK_AGENT,BEDROCK_GUARDRAIL_ID,BEDROCK_GUARDRAIL_VERSION,BEDROCK_GUARDRAILS_ENABLED,AGENTCORE_RUNTIME_ENDPOINT,AGENTCORE_GATEWAY_ENDPOINT,AGENTCORE_MEMORY_ENABLED,APP_STORAGE_PROVIDER,ALIBABA_CLOUD_OSS_REGION,ALIBABA_CLOUD_OSS_ACCESS_KEY_ID,ALIBABA_CLOUD_OSS_ACCESS_KEY_SECRET,ALIBABA_CLOUD_OSS_BUCKET_NAME,ALIBABA_CLOUD_OSS_ENDPOINT,ALIBABA_CLOUD_OSS_PUBLIC_BASE_URL,AWS_S3_REGION,AWS_S3_ACCESS_KEY_ID,AWS_S3_SECRET_ACCESS_KEY,AWS_S3_BUCKET_NAME,AWS_S3_ENDPOINT_URL,BACKBLAZE_B2_KEY_ID,BACKBLAZE_B2_APPLICATION_KEY,BACKBLAZE_B2_BUCKET_NAME,BACKBLAZE_B2_BUCKET_ID,BACKBLAZE_B2_PUBLIC_BASE_URL,CLOUDFLARE_R2_ACCOUNT_ID,CLOUDFLARE_R2_ACCESS_KEY_ID,CLOUDFLARE_R2_SECRET_ACCESS_KEY,CLOUDFLARE_R2_BUCKET_NAME,CLOUDFLARE_R2_ENDPOINT_URL,CLOUDFLARE_R2_CUSTOM_DOMAIN_URL,HUGGINGFACE_STORAGE_NAMESPACE,HUGGINGFACE_STORAGE_ACCESS_KEY_ID,HUGGINGFACE_STORAGE_SECRET_ACCESS_KEY,HUGGINGFACE_STORAGE_BUCKET_NAME,HUGGINGFACE_STORAGE_PUBLIC_BASE_URL,MINIO_ENDPOINT_URL,MINIO_ACCESS_KEY_ID,MINIO_SECRET_ACCESS_KEY,MINIO_BUCKET_NAME,MINIO_REGION,MINIO_PUBLIC_BASE_URL,SCALEWAY_OBJECT_STORAGE_REGION,SCALEWAY_OBJECT_STORAGE_ACCESS_KEY_ID,SCALEWAY_OBJECT_STORAGE_SECRET_ACCESS_KEY,SCALEWAY_OBJECT_STORAGE_BUCKET_NAME,SCALEWAY_OBJECT_STORAGE_ENDPOINT_URL,SCALEWAY_OBJECT_STORAGE_PUBLIC_BASE_URL,SPACES_REGION,SPACES_ACCESS_KEY_ID,SPACES_SECRET_ACCESS_KEY,SPACES_BUCKET_NAME,SPACES_ENDPOINT_URL,SPACES_PUBLIC_BASE_URL,BLOB_READ_WRITE_TOKEN,NEXT_PUBLIC_SENTRY_DSN,NEXT_PUBLIC_SENTRY_ENVIRONMENT,SENTRY_ORG,SENTRY_PROJECT) |
| Custom deploy    | [Alibaba Cloud ECS](docs/deployment/alibaba-cloud-ecs.md)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
|                  | [AWS CloudFormation](docs/deployment/aws-cloudformation.md)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
|                  | [AWS EC2](docs/deployment/aws-ec2.md)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
|                  | [Coolify](docs/deployment/coolify.md)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
|                  | [Docker](docs/deployment/docker.md)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
|                  | [Fly.io](docs/deployment/fly-io.md)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
|                  | [Google Cloud Run](docs/deployment/google-cloud-run.md)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |

## K. Security and Compliance

Marsha keeps its runtime safeguards in code rather than in claims:

- Server-side credentials only. Provider keys, the BabySea key, the Amazon Nova token, and database/storage credentials stay inside the deployment. Callers only ever hold a Marsha API key, which is stored hashed with explicit scopes (`chains:run`, `chains:read`, `runs:cancel`).
- SSRF-safe outbound calls. Caller webhook URLs and any caller-supplied media URLs must be HTTPS without embedded credentials, and are DNS-resolved and rejected when they resolve to loopback, private, link-local, or cloud-metadata addresses, so a run cannot be turned into a request against internal services.
- Signed messages both ways. Terminal callbacks are HMAC-signed (`X-Marsha-Signature`) so receivers can verify origin; inbound BabySea webhooks are signature-verified and recorded idempotently before they advance a run.
- Auditable, bounded state. Every state change writes an append-only `audit_event`, and callback and webhook histories are pruned on retention windows.
- Error visibility. Server and browser errors and traces flow to Sentry when it is configured.

The project also publishes its CI trust signals through public GitHub, GitLab, or other CI provider checks so contributors can inspect the actual configuration, jobs, and reports.

## L. Community

Issues, pull requests, design discussion, and security reports should follow [`CONTRIBUTING.md`](CONTRIBUTING.md), [`CODE_OF_CONDUCT.md`](CODE_OF_CONDUCT.md), and [`SECURITY.md`](SECURITY.md).

## M. Changelog

See [`CHANGELOG.md`](CHANGELOG.md) to track releases and public contract changes.

## N. License

[Apache License 2.0](LICENSE).
