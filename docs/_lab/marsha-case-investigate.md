# GOVERNANCE DASHBOARD INVESTIGATION

This document cross-references the Marsha AI Governance Dashboard (live at `marsha.babysea.tech/dashboard/governance`) against direct SQL queries on the AWS Aurora production database. The investigation identified data discrepancies, inaccurate labels, duplicate audit events, retired model references, and a zombie run, then documents the code fixes applied.

**Key files modified during this investigation:**

- `lib/chains/aurora-store.ts` — Fixed duplicate audit event emission (`createAgentCheckpoint` now returns `{ record, inserted }`), added `getStepKeyCounts()`, `getGuardrailEventsForRun()`, historical copilot approvals count
- `lib/chains/runner.ts` — Only emits `agent_checkpoint.created` audit event when `inserted === true`
- `lib/chains/presenters.ts` — Added `guardrail_checks` to run API response
- `app/api/v1/chains/get/[runId]/route.ts` — Fetches guardrail events and includes them in GET response
- `app/dashboard/governance/governance-client.tsx` — Renamed "Agent approvals" → "Copilot approvals", replaced two step tables with one step-key breakdown, consistent fonts, no truncation
- `app/api/dashboard/governance/route.ts` — Added `steps_by_key` and `total_historical_approvals` to API response
- `app/dashboard/chain/canvas.tsx` — Added per-step guardrails cards with handles, edges, and state tracking

## Tab: Overview

### Info box

| Metric            | Value |
| ----------------- | ----- |
| Total runs        | 27    |
| Guardrail checks  | 14    |
| Blocked prompts   | 2     |
| Agent checkpoints | 17    |
| Agent approvals   | 0     |

### Table: Recent audit events

| Action                    | Run                                  | Details                                                                                                                                                                                                                                   | Time                |
| ------------------------- | ------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------- |
| agent_checkpoint.created  | 2df5deac-57a6-4f5f-84d6-2b673ca8017f | {"mode":"autopilot","step_key":"video","checkpoint_id":"a1f9bf6f-ac13-4ba4-98e0-ce0cc217ec72"}                                                                                                                                            | 2/12/2026, 11.07.24 |
| guardrails.prompt_check   | 2df5deac-57a6-4f5f-84d6-2b673ca8017f | {"action":"NONE","blocked":false,"step_key":"image"}                                                                                                                                                                                      | 2/12/2026, 11.06.51 |
| run.created               | 2df5deac-57a6-4f5f-84d6-2b673ca8017f | {"execution":{"mode":"autopilot","type":"chain_agent","provider":"bedrock","modelIdentifier":"us.amazon.nova-2-lite-v1:0"},"chain_slug":"chain","provider_mode":"byok","byok_providers":["google","runway"],"idempotency_replayed":false} | 2/12/2026, 11.06.51 |
| agent_checkpoint.approved | 6d7c0212-3854-44ee-aeaa-09af58cbeca7 | {"step_key":"video","checkpoint_id":"a65aefa9-aa42-451c-b6a9-4d1f766d0f35"}                                                                                                                                                               | 2/12/2026, 11.06.00 |
| agent_checkpoint.created  | 6d7c0212-3854-44ee-aeaa-09af58cbeca7 | {"mode":"copilot","step_key":"video","checkpoint_id":"a65aefa9-aa42-451c-b6a9-4d1f766d0f35"}                                                                                                                                              | 2/12/2026, 11.05.32 |
| guardrails.prompt_check   | 6d7c0212-3854-44ee-aeaa-09af58cbeca7 | {"action":"NONE","blocked":false,"step_key":"image"}                                                                                                                                                                                      | 2/12/2026, 11.05.07 |
| run.created               | 6d7c0212-3854-44ee-aeaa-09af58cbeca7 | {"execution":{"mode":"copilot","type":"chain_agent","provider":"bedrock","modelIdentifier":"us.amazon.nova-2-lite-v1:0"},"chain_slug":"chain","provider_mode":"byok","byok_providers":["google","runway"],"idempotency_replayed":false}   | 2/12/2026, 11.05.07 |
| guardrails.prompt_check   | 0a6841bd-bb75-4dd9-beb1-f2e4d35fa935 | {"action":"NONE","blocked":false,"step_key":"image"}                                                                                                                                                                                      | 2/12/2026, 11.02.48 |
| run.created               | 0a6841bd-bb75-4dd9-beb1-f2e4d35fa935 | {"execution":{"type":"self_control"},"chain_slug":"chain","provider_mode":"byok","byok_providers":["google","runway"],"idempotency_replayed":false}                                                                                       | 2/12/2026, 11.02.48 |
| agent_checkpoint.created  | 6db05b6b-c09b-44ff-9c52-5d8a2ebd068c | {"mode":"autopilot","step_key":"video","checkpoint_id":"aa49a63e-87da-475b-8ce4-d4a3f2331611"}                                                                                                                                            | 2/12/2026, 11.01.24 |

## Tab: Audit trail

### Table: Audit trail

| Action                    | Run                                  | Details                                                                                                                                                                                                                                      | Time                |
| ------------------------- | ------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------- |
| agent_checkpoint.created  | 2df5deac-57a6-4f5f-84d6-2b673ca8017f | {"mode":"autopilot","step_key":"video","checkpoint_id":"a1f9bf6f-ac13-4ba4-98e0-ce0cc217ec72"}                                                                                                                                               | 2/12/2026, 11.07.24 |
| guardrails.prompt_check   | 2df5deac-57a6-4f5f-84d6-2b673ca8017f | {"action":"NONE","blocked":false,"step_key":"image"}                                                                                                                                                                                         | 2/12/2026, 11.06.51 |
| run.created               | 2df5deac-57a6-4f5f-84d6-2b673ca8017f | {"execution":{"mode":"autopilot","type":"chain_agent","provider":"bedrock","modelIdentifier":"us.amazon.nova-2-lite-v1:0"},"chain_slug":"chain","provider_mode":"byok","byok_providers":["google","runway"],"idempotency_replayed":false}    | 2/12/2026, 11.06.51 |
| agent_checkpoint.approved | 6d7c0212-3854-44ee-aeaa-09af58cbeca7 | {"step_key":"video","checkpoint_id":"a65aefa9-aa42-451c-b6a9-4d1f766d0f35"}                                                                                                                                                                  | 2/12/2026, 11.06.00 |
| agent_checkpoint.created  | 6d7c0212-3854-44ee-aeaa-09af58cbeca7 | {"mode":"copilot","step_key":"video","checkpoint_id":"a65aefa9-aa42-451c-b6a9-4d1f766d0f35"}                                                                                                                                                 | 2/12/2026, 11.05.32 |
| guardrails.prompt_check   | 6d7c0212-3854-44ee-aeaa-09af58cbeca7 | {"action":"NONE","blocked":false,"step_key":"image"}                                                                                                                                                                                         | 2/12/2026, 11.05.07 |
| run.created               | 6d7c0212-3854-44ee-aeaa-09af58cbeca7 | {"execution":{"mode":"copilot","type":"chain_agent","provider":"bedrock","modelIdentifier":"us.amazon.nova-2-lite-v1:0"},"chain_slug":"chain","provider_mode":"byok","byok_providers":["google","runway"],"idempotency_replayed":false}      | 2/12/2026, 11.05.07 |
| guardrails.prompt_check   | 0a6841bd-bb75-4dd9-beb1-f2e4d35fa935 | {"action":"NONE","blocked":false,"step_key":"image"}                                                                                                                                                                                         | 2/12/2026, 11.02.48 |
| run.created               | 0a6841bd-bb75-4dd9-beb1-f2e4d35fa935 | {"execution":{"type":"self_control"},"chain_slug":"chain","provider_mode":"byok","byok_providers":["google","runway"],"idempotency_replayed":false}                                                                                          | 2/12/2026, 11.02.48 |
| agent_checkpoint.created  | 6db05b6b-c09b-44ff-9c52-5d8a2ebd068c | {"mode":"autopilot","step_key":"video","checkpoint_id":"aa49a63e-87da-475b-8ce4-d4a3f2331611"}                                                                                                                                               | 2/12/2026, 11.01.24 |
| guardrails.prompt_check   | 6db05b6b-c09b-44ff-9c52-5d8a2ebd068c | {"action":"NONE","blocked":false,"step_key":"image"}                                                                                                                                                                                         | 2/12/2026, 11.01.02 |
| run.created               | 6db05b6b-c09b-44ff-9c52-5d8a2ebd068c | {"execution":{"mode":"autopilot","type":"chain_agent","provider":"bedrock","modelIdentifier":"us.amazon.nova-2-lite-v1:0"},"chain_slug":"chain","provider_mode":"byok","byok_providers":["google","runway"],"idempotency_replayed":false}    | 2/12/2026, 11.01.02 |
| guardrails.prompt_check   | 5642a772-6224-4ff5-b8ab-5d877eb11d59 | {"action":"NONE","blocked":false,"step_key":"image"}                                                                                                                                                                                         | 2/12/2026, 10.59.47 |
| run.created               | 5642a772-6224-4ff5-b8ab-5d877eb11d59 | {"execution":{"mode":"autopilot","type":"chain_agent","provider":"bedrock","modelIdentifier":"us.amazon.nova-2-lite-v1:0"},"chain_slug":"chain","provider_mode":"byok","byok_providers":["alibabacloud"],"idempotency_replayed":false}       | 2/12/2026, 10.59.46 |
| guardrails.prompt_check   | 7427d42e-7938-42d3-8d64-264843f3ec01 | {"action":"NONE","blocked":false,"step_key":"image"}                                                                                                                                                                                         | 2/12/2026, 10.59.23 |
| run.created               | 7427d42e-7938-42d3-8d64-264843f3ec01 | {"execution":{"mode":"autopilot","type":"chain_agent","provider":"bedrock","modelIdentifier":"us.amazon.nova-2-lite-v1:0"},"chain_slug":"chain","provider_mode":"byok","byok_providers":["alibabacloud","bfl"],"idempotency_replayed":false} | 2/12/2026, 10.59.23 |
| agent_checkpoint.created  | ebb870e0-8826-46ea-8d41-bae9b523150c | {"mode":"autopilot","step_key":"video","checkpoint_id":"fd76d436-b45b-4d47-a2af-c5ff64c7dfed"}                                                                                                                                               | 2/12/2026, 10.23.37 |
| guardrails.prompt_check   | ebb870e0-8826-46ea-8d41-bae9b523150c | {"action":"NONE","blocked":false,"step_key":"image"}                                                                                                                                                                                         | 2/12/2026, 10.22.55 |
| run.created               | ebb870e0-8826-46ea-8d41-bae9b523150c | {"execution":{"mode":"autopilot","type":"chain_agent","provider":"bedrock","modelIdentifier":"us.amazon.nova-2-lite-v1:0"},"chain_slug":"chain","provider_mode":"byok","byok_providers":["bfl","runway"],"idempotency_replayed":false}       | 2/12/2026, 10.22.54 |
| agent_checkpoint.created  | c83a534a-fb18-4b0f-b3fe-01ea483f520d | {"mode":"autopilot","step_key":"video","checkpoint_id":"7a20863e-68ad-427e-8f38-a4ceea23414c"}                                                                                                                                               | 2/12/2026, 10.21.56 |
| guardrails.prompt_check   | c83a534a-fb18-4b0f-b3fe-01ea483f520d | {"action":"NONE","blocked":false,"step_key":"image"}                                                                                                                                                                                         | 2/12/2026, 10.21.31 |
| run.created               | c83a534a-fb18-4b0f-b3fe-01ea483f520d | {"execution":{"mode":"autopilot","type":"chain_agent","provider":"bedrock","modelIdentifier":"us.amazon.nova-2-lite-v1:0"},"chain_slug":"chain","provider_mode":"byok","byok_providers":["bfl","google"],"idempotency_replayed":false}       | 2/12/2026, 10.21.31 |
| agent_checkpoint.created  | a57ee3c2-5dc6-49ce-8e21-eaa7415074bd | {"mode":"autopilot","step_key":"video","checkpoint_id":"29245167-f858-45aa-90eb-6116846f5eb9"}                                                                                                                                               | 2/12/2026, 10.19.53 |
| guardrails.prompt_check   | a57ee3c2-5dc6-49ce-8e21-eaa7415074bd | {"action":"NONE","blocked":false,"step_key":"image"}                                                                                                                                                                                         | 2/12/2026, 10.19.21 |
| run.created               | a57ee3c2-5dc6-49ce-8e21-eaa7415074bd | {"execution":{"mode":"autopilot","type":"chain_agent","provider":"bedrock","modelIdentifier":"us.amazon.nova-2-lite-v1:0"},"chain_slug":"chain","provider_mode":"byok","byok_providers":["bfl","google"],"idempotency_replayed":false}       | 2/12/2026, 10.19.20 |

| agent_checkpoint.created  | dd1eecf8-9f1e-48b0-96e7-82583a8dac49 | {"mode":"autopilot","step_key":"video","checkpoint_id":"91b47d7e-5892-4d7f-aaeb-948d9a9498a4"}                                                                                                                                                      | 2/12/2026, 10.09.19  |
| ------------------------- | ------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------- |
| guardrails.prompt_check   | dd1eecf8-9f1e-48b0-96e7-82583a8dac49 | {"action":"NONE","blocked":false,"step_key":"image"}                                                                                                                                                                                                | 2/12/2026, 10.08.21  |
| run.created               | dd1eecf8-9f1e-48b0-96e7-82583a8dac49 | {"execution":{"mode":"autopilot","type":"chain_agent","provider":"bedrock","modelIdentifier":"us.amazon.nova-2-lite-v1:0"},"chain_slug":"chain","provider_mode":"byok","byok_providers":["runway"],"idempotency_replayed":false}                    | 2/12/2026, 10.08.21  |
| guardrails.prompt_check   | 6b6d0dc3-d4b2-4f39-bc64-47d0c461d923 | {"action":"NONE","blocked":false,"step_key":"image"}                                                                                                                                                                                                | 2/12/2026, 10.00.11  |
| run.created               | 6b6d0dc3-d4b2-4f39-bc64-47d0c461d923 | {"execution":{"type":"self_control"},"chain_slug":"chain","provider_mode":"byok","byok_providers":["bfl","runway"],"idempotency_replayed":false}                                                                                                    | 2/12/2026, 10.00.10  |
| guardrails.prompt_check   | 24b0c156-16a3-4fef-8651-eadae2faaf65 | {"action":"NONE","blocked":false,"step_key":"image"}                                                                                                                                                                                                | 2/12/2026, 09.57.25  |
| run.created               | 24b0c156-16a3-4fef-8651-eadae2faaf65 | {"execution":{"type":"self_control"},"chain_slug":"chain","provider_mode":"byok","byok_providers":["google","runway"],"idempotency_replayed":false}                                                                                                 | 2/12/2026, 09.57.25  |
| guardrails.prompt_check   | c4e174e9-6994-4bf5-ac8f-f10369653f3a | {"action":"GUARDRAIL_INTERVENED","blocked":true,"step_key":"image"}                                                                                                                                                                                 | 2/12/2026, 09.27.09  |
| run.created               | c4e174e9-6994-4bf5-ac8f-f10369653f3a | {"execution":{"type":"self_control"},"chain_slug":"chain","provider_mode":"byok","byok_providers":["google","runway"],"idempotency_replayed":false}                                                                                                 | 2/12/2026, 09.27.08  |
| guardrails.prompt_check   | ddcbb7af-11c3-452c-bd00-2d387821e675 | {"action":"GUARDRAIL_INTERVENED","blocked":true,"step_key":"image"}                                                                                                                                                                                 | 2/12/2026, 09.26.45  |
| run.created               | ddcbb7af-11c3-452c-bd00-2d387821e675 | {"execution":{"type":"self_control"},"chain_slug":"chain","provider_mode":"byok","byok_providers":["google","runway"],"idempotency_replayed":false}                                                                                                 | 2/12/2026, 09.26.44  |
| agent_checkpoint.approved | d3f33bc6-2596-41a2-be16-c29498b9f37e | {"step_key":"modify","checkpoint_id":"bb3bedb3-42a1-428f-a73d-b3085de4537e"}                                                                                                                                                                        | 28/11/2026, 06.15.57 |
| agent_checkpoint.created  | d3f33bc6-2596-41a2-be16-c29498b9f37e | {"mode":"copilot","step_key":"modify","checkpoint_id":"bb3bedb3-42a1-428f-a73d-b3085de4537e"}                                                                                                                                                       | 28/11/2026, 06.14.35 |
| agent_checkpoint.created  | 546b80fc-d9e2-4b8d-a1ff-c7f121179b6c | {"mode":"autopilot","step_key":"video","checkpoint_id":"919492fb-7009-4591-ae57-8115d012faff"}                                                                                                                                                      | 28/11/2026, 06.14.24 |
| run.created               | 546b80fc-d9e2-4b8d-a1ff-c7f121179b6c | {"execution":{"mode":"autopilot","type":"chain_agent","provider":"bedrock","modelIdentifier":"us.amazon.nova-2-lite-v1:0"},"chain_slug":"chain","provider_mode":"byok","byok_providers":["google","runway"],"idempotency_replayed":false}           | 28/11/2026, 06.13.55 |
| agent_checkpoint.created  | a29413f0-294e-4b83-a478-2cf45989721c | {"mode":"autopilot","step_key":"video","checkpoint_id":"eabd26f1-57dc-4166-a08c-d6e09b24f64b"}                                                                                                                                                      | 28/11/2026, 06.13.34 |
| run.created               | a29413f0-294e-4b83-a478-2cf45989721c | {"execution":{"mode":"autopilot","type":"chain_agent","provider":"bedrock","modelIdentifier":"us.amazon.nova-2-lite-v1:0"},"chain_slug":"chain","provider_mode":"byok","byok_providers":["google","runway"],"idempotency_replayed":false}           | 28/11/2026, 06.12.30 |
| agent_checkpoint.approved | d3f33bc6-2596-41a2-be16-c29498b9f37e | {"step_key":"video","checkpoint_id":"ebf6713c-7e2d-4227-904b-fa2716827d59"}                                                                                                                                                                         | 28/11/2026, 06.11.40 |
| agent_checkpoint.created  | d3f33bc6-2596-41a2-be16-c29498b9f37e | {"mode":"copilot","step_key":"video","checkpoint_id":"ebf6713c-7e2d-4227-904b-fa2716827d59"}                                                                                                                                                        | 28/11/2026, 06.04.12 |
| agent_checkpoint.approved | d3f33bc6-2596-41a2-be16-c29498b9f37e | {"step_key":"refine","checkpoint_id":"2859615c-26a1-4c54-aa46-6ec4912aa91a"}                                                                                                                                                                        | 28/11/2026, 06.03.31 |
| agent_checkpoint.created  | d3f33bc6-2596-41a2-be16-c29498b9f37e | {"mode":"copilot","step_key":"refine","checkpoint_id":"2859615c-26a1-4c54-aa46-6ec4912aa91a"}                                                                                                                                                       | 28/11/2026, 06.02.49 |
| agent_checkpoint.created  | d3f33bc6-2596-41a2-be16-c29498b9f37e | {"mode":"copilot","step_key":"refine","checkpoint_id":"2859615c-26a1-4c54-aa46-6ec4912aa91a"}                                                                                                                                                       | 28/11/2026, 06.02.48 |
| agent_checkpoint.created  | d3f33bc6-2596-41a2-be16-c29498b9f37e | {"mode":"copilot","step_key":"refine","checkpoint_id":"2859615c-26a1-4c54-aa46-6ec4912aa91a"}                                                                                                                                                       | 28/11/2026, 06.02.44 |
| run.created               | d3f33bc6-2596-41a2-be16-c29498b9f37e | {"execution":{"mode":"copilot","type":"chain_agent","provider":"bedrock","modelIdentifier":"us.amazon.nova-2-lite-v1:0"},"chain_slug":"chain","provider_mode":"byok","byok_providers":["alibabacloud","bfl","runway"],"idempotency_replayed":false} | 28/11/2026, 06.02.14 |
| agent_checkpoint.created  | 17f44ed6-c80a-4a6d-ad3f-56e5eb2270b7 | {"mode":"autopilot","step_key":"modify","checkpoint_id":"8e108d96-eb6a-4277-b1af-5f406910d618"}                                                                                                                                                     | 28/11/2026, 05.57.23 |

| agent_checkpoint.created | 17f44ed6-c80a-4a6d-ad3f-56e5eb2270b7 | {"mode":"autopilot","step_key":"video","checkpoint_id":"be1407ca-30c1-4d3a-a146-53350b3870e9"}                                                                                                                                                                 | 28/11/2026, 05.54.37 |
| ------------------------ | ------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------- |
| agent_checkpoint.created | 17f44ed6-c80a-4a6d-ad3f-56e5eb2270b7 | {"mode":"autopilot","step_key":"refine","checkpoint_id":"05db8a34-704e-4933-899f-ced136c55198"}                                                                                                                                                                | 28/11/2026, 05.54.04 |
| run.created              | 17f44ed6-c80a-4a6d-ad3f-56e5eb2270b7 | {"execution":{"mode":"autopilot","type":"chain_agent","provider":"bedrock","modelIdentifier":"us.amazon.nova-2-lite-v1:0"},"chain_slug":"chain","provider_mode":"byok","byok_providers":["alibabacloud","bfl","runway"],"idempotency_replayed":false}          | 28/11/2026, 05.53.32 |
| agent_checkpoint.created | 637f9d83-997e-40d7-8bf0-b758d7c13238 | {"mode":"autopilot","step_key":"video","checkpoint_id":"b44513e2-62ba-4407-a2e8-e09c5fada162"}                                                                                                                                                                 | 28/11/2026, 05.52.20 |
| agent_checkpoint.created | 637f9d83-997e-40d7-8bf0-b758d7c13238 | {"mode":"autopilot","step_key":"refine","checkpoint_id":"34ff0d52-a986-4346-b480-79c0a2cd5419"}                                                                                                                                                                | 28/11/2026, 05.51.43 |
| run.created              | 637f9d83-997e-40d7-8bf0-b758d7c13238 | {"execution":{"mode":"autopilot","type":"chain_agent","provider":"bedrock","modelIdentifier":"us.amazon.nova-2-lite-v1:0"},"chain_slug":"chain","provider_mode":"byok","byok_providers":["alibabacloud","bfl","google","runway"],"idempotency_replayed":false} | 28/11/2026, 05.51.03 |
| run.created              | c0130f48-af9c-4a80-9982-5e1bdfb9018b | {"execution":{"mode":"autopilot","type":"chain_agent","provider":"bedrock","modelIdentifier":"us.amazon.nova-2-lite-v1:0"},"chain_slug":"chain","provider_mode":"byok","byok_providers":["alibabacloud","bfl","google","runway"],"idempotency_replayed":false} | 28/11/2026, 04.46.58 |
| run.created              | ddb21d48-3d3e-4a37-acba-aa7bc5351a98 | {"execution":{"mode":"autopilot","type":"chain_agent","provider":"bedrock","modelIdentifier":"us.amazon.nova-2-lite-v1:0"},"chain_slug":"chain","provider_mode":"byok","byok_providers":["alibabacloud","bfl","google","runway"],"idempotency_replayed":false} | 28/11/2026, 04.40.58 |
| run.created              | 1ef29a71-4600-4895-a964-2c33c43a1dd3 | {"execution":{"mode":"autopilot","type":"chain_agent","provider":"bedrock","modelIdentifier":"us.amazon.nova-2-lite-v1:0"},"chain_slug":"chain","provider_mode":"byok","byok_providers":["alibabacloud","bfl","google","runway"],"idempotency_replayed":false} | 28/11/2026, 04.36.42 |
| run.created              | bf9f0dd3-d729-4873-9fb3-2f7beafe97f5 | {"execution":{"mode":"autopilot","type":"chain_agent","provider":"bedrock","modelIdentifier":"us.amazon.nova-2-lite-v1:0"},"chain_slug":"chain","provider_mode":"byok","byok_providers":["alibabacloud","bfl","google","runway"],"idempotency_replayed":false} | 28/11/2026, 04.36.12 |
| run.created              | b040333e-be9f-4863-bb09-e675139dd308 | {"execution":{"mode":"autopilot","type":"chain_agent","provider":"bedrock","modelIdentifier":"us.amazon.nova-2-lite-v1:0"},"chain_slug":"chain","provider_mode":"byok","byok_providers":["alibabacloud","bfl","google","runway"],"idempotency_replayed":false} | 28/11/2026, 03.54.45 |
| run.created              | 60298637-b23c-4d1c-863e-2ed3e57bd872 | {"execution":{"mode":"autopilot","type":"chain_agent","provider":"bedrock","modelIdentifier":"us.amazon.nova-2-lite-v1:0"},"chain_slug":"chain","provider_mode":"byok","byok_providers":["alibabacloud","bfl","google","runway"],"idempotency_replayed":false} | 28/11/2026, 03.33.50 |
| run.created              | d02b8dc9-aa7e-467b-a8de-8840751e5f88 | {"execution":{"mode":"autopilot","type":"chain_agent","provider":"bedrock","modelIdentifier":"us.amazon.nova-2-lite-v1:0"},"chain_slug":"chain","provider_mode":"byok","byok_providers":["alibabacloud","bfl","google","runway"],"idempotency_replayed":false} | 28/11/2026, 03.31.47 |
| run.created              | 2f4fc2d8-bc87-4029-b318-9d1f1a286661 | {"execution":{"mode":"autopilot","type":"chain_agent","provider":"bedrock","modelIdentifier":"us.amazon.nova-2-lite-v1:0"},"chain_slug":"chain","provider_mode":"byok","byok_providers":["alibabacloud","bfl","google","runway"],"idempotency_replayed":false} | 28/11/2026, 03.29.49 |

## Tab: Guardrails

### Info box

| Metric     | Value |
| ---------- | ----- |
| Checks     | 14    |
| Blocks     | 2     |
| Block rate | 14.3% |

### Table: Guardrail decisions

| Action                  | Run                                  | Details                                                             | Time                |
| ----------------------- | ------------------------------------ | ------------------------------------------------------------------- | ------------------- |
| guardrails.prompt_check | 2df5deac-57a6-4f5f-84d6-2b673ca8017f | {"action":"NONE","blocked":false,"step_key":"image"}                | 2/12/2026, 11.06.51 |
| guardrails.prompt_check | 6d7c0212-3854-44ee-aeaa-09af58cbeca7 | {"action":"NONE","blocked":false,"step_key":"image"}                | 2/12/2026, 11.05.07 |
| guardrails.prompt_check | 0a6841bd-bb75-4dd9-beb1-f2e4d35fa935 | {"action":"NONE","blocked":false,"step_key":"image"}                | 2/12/2026, 11.02.48 |
| guardrails.prompt_check | 6db05b6b-c09b-44ff-9c52-5d8a2ebd068c | {"action":"NONE","blocked":false,"step_key":"image"}                | 2/12/2026, 11.01.02 |
| guardrails.prompt_check | 5642a772-6224-4ff5-b8ab-5d877eb11d59 | {"action":"NONE","blocked":false,"step_key":"image"}                | 2/12/2026, 10.59.47 |
| guardrails.prompt_check | 7427d42e-7938-42d3-8d64-264843f3ec01 | {"action":"NONE","blocked":false,"step_key":"image"}                | 2/12/2026, 10.59.23 |
| guardrails.prompt_check | ebb870e0-8826-46ea-8d41-bae9b523150c | {"action":"NONE","blocked":false,"step_key":"image"}                | 2/12/2026, 10.22.55 |
| guardrails.prompt_check | c83a534a-fb18-4b0f-b3fe-01ea483f520d | {"action":"NONE","blocked":false,"step_key":"image"}                | 2/12/2026, 10.21.31 |
| guardrails.prompt_check | a57ee3c2-5dc6-49ce-8e21-eaa7415074bd | {"action":"NONE","blocked":false,"step_key":"image"}                | 2/12/2026, 10.19.21 |
| guardrails.prompt_check | dd1eecf8-9f1e-48b0-96e7-82583a8dac49 | {"action":"NONE","blocked":false,"step_key":"image"}                | 2/12/2026, 10.08.21 |
| guardrails.prompt_check | 6b6d0dc3-d4b2-4f39-bc64-47d0c461d923 | {"action":"NONE","blocked":false,"step_key":"image"}                | 2/12/2026, 10.00.11 |
| guardrails.prompt_check | 24b0c156-16a3-4fef-8651-eadae2faaf65 | {"action":"NONE","blocked":false,"step_key":"image"}                | 2/12/2026, 09.57.25 |
| guardrails.prompt_check | c4e174e9-6994-4bf5-ac8f-f10369653f3a | {"action":"GUARDRAIL_INTERVENED","blocked":true,"step_key":"image"} | 2/12/2026, 09.27.09 |
| guardrails.prompt_check | ddcbb7af-11c3-452c-bd00-2d387821e675 | {"action":"GUARDRAIL_INTERVENED","blocked":true,"step_key":"image"} | 2/12/2026, 09.26.45 |

## Tab: Usage analytics

### Info box: Runs by status

| Status    | Count |
| --------- | ----- |
| Failed    | 17    |
| Running   | 1     |
| Succeeded | 9     |

### Info box: Steps by kind and status

| Kind + Status   | Count |
| --------------- | ----- |
| Image Failed    | 4     |
| Image Skipped   | 8     |
| Image Succeeded | 26    |
| Video Failed    | 5     |
| Video Queued    | 3     |
| Video Running   | 1     |
| Video Skipped   | 18    |
| Video Succeeded | 11    |

### Info box: Agent checkpoints

| Metric   | Value |
| -------- | ----- |
| Total    | 17    |
| Approved | 0     |
| Applied  | 17    |
| Failed   | 0     |

# SQL QUERY RESULTS (from Aurora DB)

## Overview: Info Box

| Metric            | Dashboard | DB        |
| ----------------- | --------- | --------- |
| Total runs        | 27        | 27 ✅     |
| Guardrail checks  | 14        | 14 ✅     |
| Blocked prompts   | 2         | 2 ✅      |
| Agent checkpoints | 17        | **19** ⚠️ |
| Agent approvals   | 0         | **4** ⚠️  |

> **Discrepancy**: DB shows 19 checkpoints (vs 17 in dashboard) and 4 approvals (vs 0).
> The dashboard `agent_checkpoint.created` count is 17 audit events, but the `chain_agent_checkpoint` table has 17 rows.
> The extra 2 audit events are duplicate `agent_checkpoint.created` events for run `d3f33bc6` (copilot refine checkpoint created 3 times at 06:02:44, 06:02:48, 06:02:49).
> The 4 approvals come from `agent_checkpoint.approved` audit events (d3f33bc6 ×3, 6d7c0212 ×1) — the dashboard shows 0 "Agent approvals" because it counts from `chain_agent_checkpoint.status = 'approved'` (none are in that state; they're all 'applied' now).

## Guardrails: Info Box

| Metric     | Dashboard | DB       |
| ---------- | --------- | -------- |
| Checks     | 14        | 14 ✅    |
| Blocks     | 2         | 2 ✅     |
| Block rate | 14.3%     | 14.3% ✅ |

## Usage Analytics: Runs by Status

| Status    | Dashboard | DB    |
| --------- | --------- | ----- |
| Failed    | 17        | 17 ✅ |
| Running   | 1         | 1 ✅  |
| Succeeded | 9         | 9 ✅  |

## Usage Analytics: Steps by Kind and Status

| Kind + Status   | Dashboard | DB    |
| --------------- | --------- | ----- |
| Image Failed    | 4         | 4 ✅  |
| Image Skipped   | 8         | 8 ✅  |
| Image Succeeded | 26        | 26 ✅ |
| Video Failed    | 5         | 5 ✅  |
| Video Queued    | 3         | 3 ✅  |
| Video Running   | 1         | 1 ✅  |
| Video Skipped   | 18        | 18 ✅ |
| Video Succeeded | 11        | 11 ✅ |

## Usage Analytics: Agent Checkpoints

| Metric   | Dashboard | DB    |
| -------- | --------- | ----- |
| Total    | 17        | 17 ✅ |
| Approved | 0         | 0 ✅  |
| Applied  | 17        | 17 ✅ |
| Failed   | 0         | 0 ✅  |

## Provider Usage Breakdown

| Provider     | Kind  | Status    | Count |
| ------------ | ----- | --------- | ----- |
| alibabacloud | image | succeeded | 3     |
| bfl          | image | succeeded | 14    |
| google       | image | succeeded | 6     |
| runway       | image | succeeded | 3     |
| runway       | video | running   | 1     |
| runway       | video | succeeded | 11    |

## Average Run Duration

| Execution Type | Mode      | Runs | Avg (s) | Min (s) | Max (s) |
| -------------- | --------- | ---- | ------- | ------- | ------- |
| chain_agent    | autopilot | 19   | 61.3    | 1.2     | 391.7   |
| chain_agent    | copilot   | 2    | 531.7   | 74.4    | 989.0   |
| self_control   | —         | 5    | 38.6    | 0.6     | 91.6    |

## Failed Runs — Error Breakdown

| Error Code                        | Count | Failing Step   | Details                                                                                    |
| --------------------------------- | ----- | -------------- | ------------------------------------------------------------------------------------------ |
| chain_agent_media_download_failed | 7     | (before steps) | 403/404 downloading media — early Nov 27 runs with old CDN config                          |
| invalid_provider_params           | 3     | video          | `Google generation_duration must be one of: 4, 6, 8` — wrong duration param for omni-flash |
| guardrails_content_blocked        | 2     | image          | Prompt blocked by content safety policy                                                    |
| provider_invalid_request          | 2     | image/video    | Alibaba Arrearage (overdue payment) + BFL insufficient credits                             |
| provider_not_found                | 1     | video          | Google veo-3.1 not found (not available in v1beta)                                         |
| provider_invalid_request          | 1     | video          | BFL flux-3-video missing `mode` field                                                      |

## Idempotency Replays

| Total Runs | Replayed | Not Replayed |
| ---------- | -------- | ------------ |
| 27         | 0        | 27           |

## Stuck Run

Run `a29413f0-294e-4b83-a478-2cf45989721c` has been in `running` status since Nov 27 22:12 UTC (5+ days).

- Image step succeeded (google/nano-banana)
- Video step (runway/gen-4.5) has been `running` since Nov 27 22:13 — likely stuck/zombie

# INVESTIGATION: Term Accuracy & Anomaly Audit

Based on cross-referencing DB data against Marsha codebase (`apps/babysea-oss/starters/marsha/`).

## 1. Dashboard "Agent approvals" is misleading ⚠️

**Dashboard says**: Agent approvals: 0
**DB says**: 4 `agent_checkpoint.approved` audit events, 0 checkpoints in `approved` status

**Root cause**: The dashboard counts `chain_agent_checkpoint` rows WHERE `status = 'approved'`. But `approved` is a **transient state** — checkpoints move to `applied` as soon as the runner claims the step. So this metric always shows 0 unless a run is mid-flight.

**What it should say**: The metric label "Agent approvals" is ambiguous. It means "pending approvals" (copilot checkpoints waiting for user action), not "total historical approvals".

**Actual approvals**: 4 copilot-mode approvals by the caller (d3f33bc6 ×3: refine, video, modify; 6d7c0212 ×1: video).

## 2. Dashboard "Agent checkpoints" count discrepancy ⚠️

**Dashboard says**: 17 checkpoints
**DB `audit_event` count**: 19 `agent_checkpoint.created` events
**DB `chain_agent_checkpoint` table**: 17 rows

**Root cause**: Run `d3f33bc6` emitted 3 duplicate `agent_checkpoint.created` audit events for the same `refine` checkpoint (at 06:02:44, 06:02:48, 06:02:49 — same `checkpoint_id: 2859615c`). The table has only 1 row (UNIQUE constraint on `run_id, step_key`), but 3 audit events were written. This is a **bug in audit event emission** — the event is emitted before the UPSERT, so retries emit duplicates.

**Dashboard is counting from**: `chain_agent_checkpoint` table (17 rows) ✅ correct
**SQL `audit_event` count**: 19 ❌ overcounts due to duplicate events

## 3. Deprecated/retired models in the data ⚠️

| Model in Data      | Status         | Note                                                                                                                                       |
| ------------------ | -------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| `bfl/flux-1.1-pro` | **Retired**    | Not in current Marsha catalog. 10 of 27 runs used this model (all Nov 27 early runs). Catalog now has `bfl/flux-2-*` and `bfl/flux-3-*`    |
| `google/veo-3.1`   | **Shut down**  | Google shut down veo-3.1-generate-preview. Replaced by `google/omni-flash`. 7 Nov 27 runs had this as video model (all skipped/failed)     |
| `qwen/image-2-pro` | **Deprecated** | Not in current catalog. Replaced by `qwen/image-2.1-pro` and `qwen/image-2.1-turbo`. 7 Nov 27 runs used this as refine model (all skipped) |

**Impact**: These are historical — the runs correctly used models that existed at run time. But chain templates referencing these models should be updated.

## 4. "Nano Banana" model names are correct ✅

`google/nano-banana`, `google/nano-banana-2`, `google/nano-banana-pro`, `google/nano-banana-2-lite` are **Marsha's official branded aliases** for Google Gemini image models:

| Marsha Identifier           | Actual Google Model           |
| --------------------------- | ----------------------------- |
| `google/nano-banana`        | `gemini-2.5-flash-image`      |
| `google/nano-banana-2`      | `gemini-3.1-flash-image`      |
| `google/nano-banana-pro`    | `gemini-3-pro-image`          |
| `google/nano-banana-2-lite` | `gemini-3.1-flash-lite-image` |

These are NOT test/fake names.

## 5. "Steps by kind" label is inaccurate ⚠️

**Dashboard says**: "Steps by kind and status" with labels like "Image Failed: 4", "Video Queued: 3"
**What `step_kind` actually means**: The media type (`image` or `video`)
**What`step_key` means**: The logical slot (`image`, `refine`, `video`, `modify`)

The dashboard groups by `step_kind`, which merges:

- `image` step_key + `refine` step_key → both counted as "Image" kind
- `video` step_key + `modify` step_key → both counted as "Video" kind

This is **technically correct** per the schema, but loses granularity. The 8 "Image Skipped" are all `refine` steps, not primary `image` steps. The 18 "Video Skipped" include skipped `modify` steps from the Nov 27 4-step chain template.

## 6. Guardrails only check the `image` step ⚠️

All 14 guardrail checks have `step_key: "image"`. No guardrail checks for `refine`, `video`, or `modify` steps.

**Root cause**: Guardrails run on the **user-provided prompt** at the start of the chain (before the first `image` step). Downstream steps use agent-generated prompts, which are not re-checked by the Bedrock Guardrail.

**Risk**: Agent-generated prompts for video/modify steps bypass guardrail checks. The agent could theoretically produce unsafe prompts that aren't caught.

## 7. `chain_agent_media_download_failed` errors (7 runs) ⚠️

All 7 failures are Nov 27 runs (19:29–20:46 UTC) with error `403` or `404`:

- **404 errors** (4 runs): CDN URL `d1yvkhgn8yxxm3.cloudfront.net` — this is a **different CDN distribution** from the working one (`d1yaxojlj2m8n4.cloudfront.net`). The old CDN was likely misconfigured or the signed URLs expired before the agent could download them.
- **403 errors** (3 runs): Same old CDN — authentication/signing issue.

**Note**: All later runs (after ~21:51 Nov 27) use the `d1yaxojlj2m8n4.cloudfront.net` CDN and succeed. This was a CDN migration issue, now resolved.

## 8. `invalid_provider_params` for Google Omni Flash (3 runs) ⚠️

Error: `Google generation_duration must be one of: 4, 6, 8`

Runs `24b0c156`, `a57ee3c2`, `c83a534a` all fail at the `video` step with `google/omni-flash`. The chain template or agent is sending an invalid `generation_duration` value (likely `5` or `10` seconds).

**This is an active bug**: The agent selects params that don't match the Omni Flash model's constraints. The model schema in Semantic Lady should enforce the enum `[4, 6, 8]`, or the agent prompt should include this constraint.

## 9. Stuck zombie run ⚠️

Run `a29413f0` has been `running` for **5+ days** (since Nov 27 22:13 UTC).

- Video step `runway/gen-4.5` has `status: running` with no `completed_at`
- The Runway API likely returned a generation that was never polled/completed

**This should have been caught by a watchdog/timeout**. Either the watchdog isn't running, or its timeout is too generous for Runway gen-4.5.

## 10. All valid terms confirmed ✅

| Term                                                       | Valid? | Source                                         |
| ---------------------------------------------------------- | ------ | ---------------------------------------------- |
| `self_control`                                             | ✅     | `ChainExecutionConfig.type`                    |
| `chain_agent`                                              | ✅     | `ChainExecutionConfig.type`                    |
| `copilot`                                                  | ✅     | `ChainExecutionConfig.mode`                    |
| `autopilot`                                                | ✅     | `ChainExecutionConfig.mode`                    |
| `bedrock`                                                  | ✅     | Agent provider for Amazon Bedrock Converse API |
| `us.amazon.nova-2-lite-v1:0`                               | ✅     | Amazon Nova 2 Lite model ID                    |
| `byok`                                                     | ✅     | Bring Your Own Key provider mode               |
| `NONE` / `GUARDRAIL_INTERVENED`                            | ✅     | Amazon Bedrock Guardrails response actions     |
| Provider names (`google`, `bfl`, `runway`, `alibabacloud`) | ✅     | Canonical `ProviderName` values                |

## Summary of Issues Found

| #   | Severity   | Issue                                                                                        | Action Required                                                                            |
| --- | ---------- | -------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| 1   | **Medium** | Dashboard "Agent approvals" label misleading                                                 | Rename to "Pending approvals" or count historical `agent_checkpoint.approved` audit events |
| 2   | **Low**    | Duplicate `agent_checkpoint.created` audit events (run d3f33bc6)                             | Fix: emit audit event after UPSERT, not before                                             |
| 3   | **Info**   | Retired models (`bfl/flux-1.1-pro`, `google/veo-3.1`, `qwen/image-2-pro`) in historical data | Update chain templates to use current models                                               |
| 4   | **None**   | "Nano Banana" names are intentional branded aliases                                          | No action                                                                                  |
| 5   | **Low**    | "Steps by kind" merges step_key granularity                                                  | Consider adding step_key breakdown to dashboard                                            |
| 6   | **Medium** | Guardrails only check `image` step prompt, not agent-generated downstream prompts            | Evaluate adding guardrail checks to agent-generated prompts                                |
| 7   | **Info**   | CDN migration caused 7 Nov 27 failures                                                       | Already resolved — old CDN `d1yvkhgn8yxxm3` replaced by `d1yaxojlj2m8n4`                   |
| 8   | **High**   | Agent sends invalid `generation_duration` for `google/omni-flash` (3 failures)               | Fix model schema constraints or agent prompt to enforce enum `[4, 6, 8]`                   |
| 9   | **High**   | Zombie run `a29413f0` stuck for 5+ days                                                      | Need watchdog/timeout for Runway runs; cancel this run manually                            |
| 10  | **None**   | All execution types, modes, provider names are valid                                         | No action                                                                                  |
