# Changelog

All notable changes will be documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- [semantic-lady](https://github.com/babysea-community/semantic-lady) v0.8.0: Upgraded from v0.7.0 to v0.8.0 — model catalog sync with 63 models across 6 providers.
- Model identifiers: OpenAI models migrated from `gpt/` prefix to `openai/` prefix (e.g. `gpt/image-2` → `openai/image-2`).
- Model identifiers: Removed stale dated model variants (`gpt/image-2-2026-04-21`, `gpt/image-2.5-sunburst-2026-09-08`, `gpt/image-2.5-flare-2026-09-08`).
- Model identifiers: Removed deprecated preview models (`bfl/flux-2-pro-preview`, `bfl/flux-2-klein-9b-preview`, `wan/2.5-i2i-preview`).
- Model identifiers: Removed `wan/2.2-animate-mix` and `wan/2.2-animate-move` (no longer in semantic-lady catalog).
- Display names: `formatPublicModelName` now reads `uiName` directly from semantic-lady catalog — eliminated hardcoded override map, family prefix map, and token override map.
- Alibaba Cloud provider: Removed dead code paths for `wan2.5-i2i-preview` async image route, `wan2.2-animate-*` video route, and animate parameter handling.
- README: Regenerated model catalog (63 models, updated chain combination counts).
- [semantic-lady](https://github.com/babysea-community/semantic-lady) v0.7.0: Upgraded from v0.6.1 to v0.7.0 — full model catalog migration.
- Homepage: Enriched description text for Chain templates, AWS infrastructure engines, and guardrails sections to match consistent character lengths (~213 chars).
- Homepage: Amazon Bedrock Guardrails icons now display without boxes and with uniform sizing across Create, Test, and Deploy steps.
- Homepage: Increased spacing between Guardrails icons and labels for better visual hierarchy.
- Homepage: "Database engines" section renamed to "AWS infrastructure" with updated description highlighting Aurora and ECR.
- Homepage: PolarDB icon replaced with Amazon ECR icon; Aurora icon text updated from "Amazon Web Services / Aurora" to "DATABASE ENGINE / Amazon Aurora".
- Footer: Updated brand description text styling to match CI/CD pipeline text (`text-sm` instead of `text-xs`).
- Governance dashboard: "Agent approvals" metric renamed to "Copilot approvals" and now counts historical `agent_checkpoint.approved` audit events instead of transient checkpoint status.
- Governance dashboard: "Steps by kind and status" replaced with "Steps by step key and status" (single centered card) showing image/refine/video/modify breakdown.
- Governance dashboard: Tab icons updated — Overview (magnifying-glass), Audit trail (fingerprint), Guardrails (file-shield), Usage analytics (chart-line).
- Governance dashboard: Info box icons updated — Total runs (play), Guardrail checks (check-double), Blocked prompts (ban), Agent checkpoints (flag), Copilot approvals (circle-check), Checks (square-check), Blocks (triangle-exclamation), Block rate (percent).
- Governance dashboard: Table title icons updated to bars-staggered for all event tables.
- Governance dashboard: All table cells now use consistent `text-xs` font size; Action column no longer uses `font-medium`.
- Governance dashboard: Removed `truncate` and `max-w-*` constraints from table cells — content is never truncated.
- Deployment: Updated AWS CloudFormation, AWS EC2, DigitalOcean, Google Cloud Run, Docker, Docker Compose, Fly.io, Netlify, Render, and deployment documentation with Bedrock Guardrails and AgentCore settings.
- Deployment: Added optional Backblaze B2 bucket ID/public base URL and Cloudflare R2 custom-domain support to environment examples and deployment guides.
- Deployment: Added complete storage credential mappings for Alibaba Cloud OSS, AWS S3, Backblaze B2, Cloudflare R2, Hugging Face Storage, MinIO, Scaleway, DigitalOcean Spaces, and Vercel Blob.
- Deployment: Set Bedrock Guardrails defaults to `DRAFT`/`false` and AgentCore memory default to `false` across deployment templates.
- Deployment: Added Sentry build configuration and secret handling for Docker, Docker Compose, GitHub Actions, Fly.io, Render, and GitLab CI.
- Deployment: Updated the Vercel one-click deploy URL to include BabySea webhook, Showrunner, Guardrails, AgentCore, storage, and Sentry variables.
- GitLab CI: Non-deploy jobs continue running after a job failure; production deployment remains gated on a successful pipeline.
- Agent guide (`AGENTS.md`): Comprehensive rewrite — added 22-row Architecture Map covering all `lib/`, `app/`, `components/`, and `agent/` directories; added Agentic Workflow Subsystem section documenting agent interface, AgentCore planner, instructions, Showrunner, guardrails, copilot/autopilot modes, and standalone agent service; expanded test verification table to 13 categories covering all 33 test files; added agent instructions, agent service, monitoring, badges, config, governance, dashboard pages, homepage, UI primitives, model routes, health/utility routes, owner auth, BabySea client, and chain catalog rows.
- Engineering skill (`SKILL.md`): Added section 6 (Preserve Agent Workflow Contracts) covering `ChainAgent` interface, agent factory, validation, guardrails, instructions, checkpoints, copilot/autopilot modes, and standalone agent service; expanded anchor list from 8 to 15 entries; expanded test verification to 13 categories matching `AGENTS.md`; renumbered sections 1–9.
- Engineering examples (`CLAUDE.md`): Updated cross-references to align with expanded `AGENTS.md` and `SKILL.md` conventions; examples verified against current file paths and test structure.
- GitLab CI: Added `needs: []` for parallelism, `on_job_failure: all` for non-deploy stages, scoped `GIT_DEPTH` per job, and descriptive job comments.

### Added

- Header: Added "Cloud" button with blue primary styling that displays "Coming soon" toast notification on click.
- Agent container: Added `types: ["node"]` to `tsconfig.json` and installed dependencies to fix TypeScript compilation errors.

#### GitLab CI/CD Pipeline

- Verify stage: runs deployment doctor checks, formatting, linting, Sentry validation, code-quality report generation, and TypeScript type checking.
- Test stage: runs Vitest through the JUnit reporter and publishes `test-results/junit.xml` as a GitLab test report.
- Security stage: runs dependency audit and Gitleaks secret scanning plus GitLab SAST, IaC SAST, dependency scanning, secret detection, and container scanning templates.
- Build stage: builds the Next.js application and verifies that the required package checks pass.
- DAST stage: runs browser-based dynamic application security testing for scheduled and manually triggered web pipelines.
- Deploy stage: deploys verified builds to Vercel production only for pushes to the default protected branch.
- Pipeline workflow: supports branches, merge requests, tags, web runs, schedules, external pull requests, pipeline names, interruptible auto-cancellation, and runner-failure retries.
- CI artifacts: code-quality and JUnit reports expire after one week.
- Sentry CI variables: added server and browser DSN/environment configuration plus organization, project, and auth-token inputs.

#### Canvas Guardrails Cards

- Per-step guardrails card on the canvas: one guardrails card positioned above each model card (image, refine, video, modify) showing Bedrock Guardrails check status.
- Guardrails card states: Pending (dim, before run), Checking (blue pulse animation during run), Passed (green shield with checkmark), Blocked (red shield with ban icon).
- Implicit pass detection: steps that reach running/succeeded/failed/skipped status without a guardrail block event automatically show as "Passed".
- Guardrail-to-model edges (ropes): vertical edge from each guardrails card bottom handle to the model card top handle, using the same visual style as all other canvas edges.
- Guardrail check data in run response: `GET /api/v1/chains/get/{runId}` now includes `guardrail_checks` array with per-step check results (step_key, blocked, action, timestamp).
- Aurora store method `getGuardrailEventsForRun(runId)`: fetches guardrail audit events for a specific run.

#### Governance Dashboard Enhancements

- Aurora store method `getStepKeyCounts()`: groups step counts by `step_key` + `status` (image/refine/video/modify breakdown).
- Aurora store method `getAgentCheckpointStats()` now returns `total_historical_approvals` from audit events.
- Governance API `?view=stats` response now includes `steps_by_key` alongside existing `steps` data.

### Fixed

- Duplicate `agent_checkpoint.created` audit events: `createAgentCheckpoint()` now returns `{ record, inserted }` and the runner only emits the audit event when `inserted === true` (not on `ON CONFLICT DO NOTHING` retries).
- Zombie run watchdog: verified the existing 6-minute video watchdog (`isRunningStepStale`) is correctly implemented and will auto-cancel stuck runs on the next cron pass or GET poll.
- Chain runner (`lib/chains/runner.ts`): Non-transient errors in `startStep()` now call `failRun()` instead of a raw `store.updateActiveRun()` call, ensuring callbacks, audit events, and cleanup are executed consistently for all failure paths.
- Canvas guardrails cards: Implicit-pass guardrail cards (steps that succeeded without an explicit `guardrail_checks` entry) now show full green styling instead of green text on a grey/dim box with "Pending". Changed pending-state conditions from `!hasCheck && !isChecking` to `!passed && !blocked && !isChecking` so the states are mutually exclusive across all chain lengths (2/3/4 steps) and all modes (Self Control, Copilot, Autopilot).
- Governance dashboard: "Copy this table" button now shows "Copied" with a check icon for 2 seconds after clicking, confirming the clipboard write succeeded.
- Security: `cross-spawn` override bumped from `7.1.0` to `7.1.1` in `pnpm-workspace.yaml` to resolve the high-severity command injection advisory (GHSA-w3gc-668g-rf8f); `pnpm audit --prod --audit-level=high` now passes with 0 high vulnerabilities.

#### Amazon Bedrock Guardrails

- Bedrock Guardrails client (`lib/agents/guardrails.ts`) using the ApplyGuardrail API to evaluate generation prompts against configurable content policies.
- Chain runner integration (`lib/chains/runner.ts`): every generation prompt is checked before the provider call. Blocked prompts fail the step immediately with `guardrails_content_blocked` and skip the provider.
- Multi-agent quality phase: the planner's quality agent checks all suggestions through Guardrails before surfacing them to the user (Copilot) or auto-applying them (Autopilot). Blocked or unsafe suggestions are filtered or sanitized.
- Guardrail audit logging: every check (pass or block) writes to `app_private.audit_event` with the prompt text, guardrail ID, and decision result.
- Server-side environment configuration: `BEDROCK_GUARDRAIL_ID`, `BEDROCK_GUARDRAIL_VERSION`, and `BEDROCK_GUARDRAILS_ENABLED` in the Zod-validated env schema (`lib/utils/env.ts`).

#### Amazon Bedrock AgentCore

- AgentCore Runtime client (`lib/agents/agentcore/runtime.ts`): HTTP client for invoking agents and managing session memory via AgentCore Runtime and Gateway endpoints.
- Multi-agent planner (`lib/agents/agentcore/planner.ts`): orchestrates three coordinated agents — Planner (creative direction, temperature 1.0, extended thinking), Validator (schema compliance, temperature 0.0), and Quality (content safety via Guardrails, temperature 0.0). Falls back transparently to direct Bedrock Converse API when AgentCore is not configured.
- MCP-compatible tool definitions (`lib/agents/agentcore/tools.ts`): `read_model_schema`, `validate_step_params`, `check_content_safety`, `check_chain_compatibility`, `read_chain_context`, and `resolve_aspect_ratio`.
- Agent routing (`lib/agents/index.ts`): routes to the multi-agent planner when provider is `agentcore` or when `AGENTCORE_RUNTIME_ENDPOINT` is set; falls back to `createAmazonNovaAgent` otherwise.
- Provider type extended: `ChainAgentProvider = 'bedrock' | 'agentcore'` in `lib/agents/types.ts`.
- Standalone AgentCore agent container (`agent/`): Fastify HTTP server (`src/server.ts`) with Bedrock Converse handler (`src/handler.ts`), multi-stage Dockerfile (node:22-alpine, port 8080, non-root user), Amazon ECR deploy script (`scripts/deploy-agentcore.sh`), and IAM role creation script (`scripts/create-iam-role.sh`).
- Server-side environment configuration: `AGENTCORE_RUNTIME_ENDPOINT`, `AGENTCORE_GATEWAY_ENDPOINT`, and `AGENTCORE_MEMORY_ENABLED`.

#### AI Governance Dashboard

- Governance dashboard UI (`app/dashboard/governance/governance-client.tsx`): four-tab client component (Overview, Audit, Guardrails, Usage) with Badge, Button, Card, and Table components.
- Governance API route (`app/api/dashboard/governance/route.ts`): session-protected endpoint supporting `?view=overview|audit|guardrails|stats` query parameter.
- Governance server page (`app/dashboard/governance/page.tsx`): requires owner session via `requireOwnerSession()`.
- Aurora governance query methods (`lib/chains/aurora-store.ts`): `countRuns`, `countAuditEvents`, `getAuditEvents`, `getRecentAuditEvents`, `getGuardrailAuditEvents`, `getGuardrailStats`, and `getAgentCheckpointStats`.
- Governance navigation link in the dashboard sidebar (`app/dashboard/dashboard-shell.tsx`).

#### Model Catalog (via semantic-lady v0.7.0)

- Alibaba Cloud: Qwen Image 2.1 Pro, Qwen Image 2.1 Turbo, Qwen Image 3, Qwen Image 3 Pro, Wan 3.0 Video, Wan 3.0 Video Prime, HappyHorse 1.1 I2V, HappyHorse 1.1 R2V, HappyHorse 1.1 T2V.
- Black Forest Labs: FLUX 2 Klein 9B Preview, FLUX 2 Pro Preview, FLUX 3 Image, FLUX 3 Image Klein, FLUX 3 Video.
- BytePlus: Seedream 5, Seedream 5 Flash, Seedream 5 Pro, Seedream 5.5, Seedance 2.0 Mini, Seedance 2.5, Seedance 2.5 Flash.
- Google: Nano Banana 2 Lite, Nano Banana 2.1, Gemini Omni Flash (video).
- OpenAI: GPT Image 1 Mini, GPT Image 1.5, GPT Image 2 (2026-04-21), GPT Image 2.5 Flare, GPT Image 2.5 Flare (2026-09-08), GPT Image 2.5 Sunburst, GPT Image 2.5 Sunburst (2026-09-08), GPT Image 2.6 Flare, GPT Image 2.6 Sunburst, ChatGPT Image (Latest).

### Removed

- Alibaba Cloud: Qwen Image 1.x/2.0 family (Image, Image Plus, Image Max, Image 2, Image 2 Pro, Image Edit, Image Edit Max, Image Edit Plus), Wan 2.1 Image Edit (deprecated generations removed from semantic-lady).
- Black Forest Labs: FLUX 1.1 Pro, FLUX 1.1 Pro Ultra, FLUX Schnell (removed from semantic-lady).
- BytePlus: Seedance 1.5 Pro (removed from semantic-lady).
- Google: Imagen 4, Imagen 4 Fast, Imagen 4 Ultra, Veo 3.1, Veo 3.1 Fast, Veo 3.1 Lite (replaced by Nano Banana and Omni Flash families).
- Runway: Act-Two, Gen-4 Aleph (removed from semantic-lady).
- Provider adapters: Removed legacy Google Imagen `predict` and Veo `generateVideo` endpoint routing, all Google models now route through the Gemini `generateContent` API. Removed FLUX 1.x dimension-snap logic from Black Forest Labs adapter.

## [0.1.0] - 2026-11-30 - INITIAL RELEASED

Initial project released with:

- Multi-flow canvas studio: run many independent image → video flows side by side on one permanent workspace.
- Durable chain API: `POST /api/v1/chains/runs`, `GET /api/v1/chains/get/{runId}`, `POST /api/v1/chains/continue/{runId}`, `POST /api/v1/chains/cancel/{runId}`.
- Chain template: image → video, image → image → video, image → video → video, image → image → video → video.
- Three chain modes: Self Control, Agentic Workflow Copilot, Agentic Workflow Autopilot.
- Amazon Bedrock Nova 2 Lite planner via Converse API with extended thinking (reasoning mode), one-pass self-repair, and Semantic Lady schema grounding.
- Server-side BYOK provider credentials: Alibaba Cloud (DashScope), Black Forest Labs, BytePlus (Volcengine), Google (Gemini), OpenAI, Runway.
- BabySea provider mode: submit through BabySea SDK with signed inbound webhook completion.
- Amazon Aurora-backed durable state: runs, ordered steps, canvases, agent checkpoints, API keys (hashed with scopes), audit events, callbacks, webhooks.
- Durable media storage: AWS S3 (CloudFront optional), Vercel Blob.
- One-click deploy: Vercel, DigitalOcean, Netlify, Railway, Render.
- Custom deploy: Alibaba Cloud ECS, AWS CloudFormation, AWS EC2, Coolify, Docker, Fly.io, Google Cloud Run.
- GitLab CI deployment to Vercel with protected branch and environment variables.
- Signed terminal callbacks (`X-Marsha-Signature`) and signed inbound BabySea webhooks.
- SSRF-safe outbound calls: DNS-resolved and rejected for loopback, private, link-local, and cloud-metadata addresses.
- API key scopes: `chains:run`, `chains:read`, `runs:cancel`.
- Sentry error and trace integration for server and browser.
- Deployment doctor (`pnpm run doctor`): validates env, provider keys, and database reachability.
- Deployment: Alibaba Cloud ECS, DigitalOcean, Netlify, Railway, and Render.
- Database: Alibaba Cloud PolarDB support alongside Amazon Aurora.
- Storage: Alibaba Cloud OSS, Backblaze B2, Cloudflare R2, Hugging Face Storage Buckets, MinIO, Scaleway Object Storage, and DO Spaces Object Storage.
- Configuration path for AI Showrunner features using `qwen3.7-plus` as Showrunner Builder (not connected to production workflow in this release).
