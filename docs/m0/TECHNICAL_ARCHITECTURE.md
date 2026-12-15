# TECHNICAL_ARCHITECTURE.md

M0 deliverable 4 of 14. Prepared 15 December 2026. Status: proposed. Items marked **[DECISION]** need Devan's choice; nothing irreversible has been set up.

## 1. Principles

1. **Modular monolith** (approved): one Next.js + TypeScript application, split into internal modules with clear interfaces. No microservices, Redis or Kubernetes.
2. **No GPUs**: all generation goes to provider APIs.
3. **Providers are replaceable**: the app talks to an internal `ProviderAdapter` interface, never to fal/Runway/ElevenLabs response formats directly.
4. **Money is a ledger**: credits change only through server-side database functions inside transactions.
5. **Asynchronous by default**: every generation is a job with a state machine; webhooks finish jobs, a reconciliation sweep catches anything missed.
6. **Dev, test and prod are separate**: separate Supabase projects, R2 buckets and provider keys.

## 2. System overview

```
Browser (Next.js app, React, Tailwind)
   │  HTTPS (Supabase session cookie)
   ▼
Next.js server (route handlers / server actions)  ── hosted on Vercel or Cloudflare [DECISION T1]
   ├── modules/auth        → Supabase Auth
   ├── modules/projects    → Postgres (RLS)
   ├── modules/assets      → Cloudflare R2 (signed URLs)
   ├── modules/credits     → Postgres functions (ledger, reserve/settle/release)
   ├── modules/pricing     → cost engine (model pricing config × FX × margin)
   ├── modules/routing     → model router (MODEL_ROUTING_DESIGN.md)
   ├── modules/generation  → job lifecycle, state machine
   ├── modules/providers   → adapters: fal, runway, elevenlabs (each isolated)
   ├── modules/assembly    → FFmpeg / composition jobs [DECISION T2]
   ├── modules/moderation  → prompt + upload checks
   └── api/webhooks/*      → signed provider callbacks (idempotent)
            ▲
            │  webhook POST (signed)
   fal.ai queue / Runway tasks / ElevenLabs (sync)
   
Scheduled sweep (every 1-5 min) [DECISION T3] → polls stuck jobs, expires reservations
```

## 3. Module responsibilities

| Module | Owns | Key rules |
|---|---|---|
| auth | Sign-up, login, session, profile row creation | Supabase Auth (email + Google OAuth). Server reads session; never trusts client user IDs. |
| projects | Projects, project membership (owner only in MVP) | RLS: `user_id = auth.uid()`. |
| assets | Upload, storage path, metadata, signed URLs | Private R2 bucket. Upload: server issues a pre-signed PUT URL limited by content type and size. Download: short-lived pre-signed GET (e.g. 15 min). |
| credits | `credit_accounts`, `credit_transactions` | Only Postgres `SECURITY DEFINER` functions change balances. Row lock (`SELECT … FOR UPDATE`) per account. Ledger rows are insert-only. |
| pricing | Turns (model, settings) into provider cost and credits | Pricing rules stored per model in DB (`pricing_configuration` JSON). FX rate stored with date. |
| routing | Choose model for a task | Pure function over registry + health stats; returns ranked candidates and a reason. |
| generation | Job records, state transitions, submission, settlement | State machine enforced in DB function (illegal transitions rejected). Idempotency key per user request. |
| providers | Adapters | Each implements the interface below. Provider secrets read only here. |
| assembly | Concatenate clips, add voiceover/music/captions, transitions | Runs off the request path [DECISION T2]. |
| moderation | Prompt and image checks | Block list + provider safety flags + optional moderation model. |

### Provider adapter interface (TypeScript sketch)

```ts
interface ProviderAdapter {
  id: 'fal' | 'runway' | 'elevenlabs';
  supports(task: TaskType, modelKey: string): boolean;
  validate(req: NormalisedRequest): ValidationResult;      // provider-specific limits
  estimateCostUsd(req: NormalisedRequest): Money;          // from registry pricing
  submit(req: NormalisedRequest, webhookUrl: string): Promise<{ providerJobId: string }>;
  getStatus(providerJobId: string): Promise<NormalisedStatus>;
  cancel?(providerJobId: string): Promise<void>;
  fetchOutputs(providerJobId: string): Promise<ProviderOutput[]>; // URLs to copy into R2
  parseWebhook(headers: Headers, rawBody: string): Promise<VerifiedWebhookEvent>; // verifies signature
  reportUsage(providerJobId: string): Promise<UsageReport | null>;
}
```

Provider-specific fields (e.g. fal `request_id`, Runway task IDs, ElevenLabs voice IDs) never leave the adapter except as opaque strings.

## 4. Generation flow (spec section 6, mapped to components)

1. Client calls `POST /api/generations` with `{ projectId, task, prompt, settings, inputAssetIds, idempotencyKey }`.
2. Server authenticates, validates, runs moderation.
3. Router picks a model (unless a later "advanced" mode passes one); pricing returns `estimatedCredits`.
4. The UI has already shown this estimate; the request includes the estimate the user saw, and the server rejects if the new estimate is higher by more than a small tolerance (prevents surprise charges).
5. DB function `reserve_and_create_job()` in one transaction: lock account, check available ≥ estimate, move credits to reserved, insert ledger row `reservation`, insert `generation_jobs` row (status `reserved`). Unique `(user_id, idempotency_key)` prevents duplicates.
6. Adapter `submit()` with our webhook URL containing the job ID. Store `provider_job_id`; status `queued`.
7. Webhook arrives → verify signature → look up job → if already terminal, return 200 and do nothing (idempotent).
8. On success: copy outputs from provider CDN into R2 (fal keeps media ≥ 7 days by default), create `assets` rows with unique `(job_id, output_index)`, compute actual cost, call `settle_job()` (reserved → spent, release remainder, ledger rows), status `completed`.
9. On failure: `release_job()` (reserved → available, ledger row `release`), status `failed`, map error code.
10. Notify the client (Supabase Realtime on the job row, or client polling every few seconds).

The sweep (step 10 backup) polls provider status for jobs stuck in `queued/processing` beyond a model-specific timeout, and releases reservations for jobs that never submitted.

## 5. Media storage

- Cloudflare R2, one private bucket per environment (`media-dev`, `media-prod`).
- Key layout: `u/{user_id}/p/{project_id}/{asset_id}.{ext}`. IDs are UUIDs, never user-provided names.
- Free tier: 10 GB-month, 1M Class A, 10M Class B operations, free egress. Paid: US$0.015/GB-month for existing subscriptions, rising to US$0.0185 for new subscriptions from 1 Jan 2027.
- Video output is heavy (roughly 5-20 MB per 5-10 s clip, **estimate**). Plan a retention policy (e.g. free-trial outputs deleted after 30 days) before launch.

## 6. Key trade-offs for Devan

### T1: Where the Next.js app runs **[DECISION]**

| Option | Cost | Pros | Cons |
|---|---|---|---|
| **A. Vercel Hobby for dev, Vercel Pro at launch (recommended)** | $0 dev; $20/month (~R352) per developer seat at launch | First-class Next.js support, previews per PR, simplest. Functions up to 300 s on Hobby. | Vercel's terms restrict Hobby to personal, non-commercial use (from Vercel's terms; **not re-verified in M0**), so a paid plan is needed before charging users. Pro + Supabase Pro ≈ R792/month, which uses most of the R1,000 budget. |
| B. Cloudflare Workers (via OpenNext adapter) | Free tier; paid plan about $5/month (**unverified**) | Cheapest; same vendor as R2. | Next.js on Workers has more edge cases; more setup time; FFmpeg still can't run there. |
| C. Small VPS (e.g. Hetzner) running Next.js in Docker | ~€4-8/month (**unverified**) | Cheap, can also run FFmpeg. | We run the server: patching, TLS, uptime, backups. Higher ops risk for a one-person team. |

Recommendation: **A for M1-M7**, revisit B/C before launch if budget is tight. Reasoning: development speed matters most now, and dev usage fits the free tier.

### T2: Where FFmpeg / video assembly runs **[DECISION]**

Serverless functions are a poor fit for FFmpeg (binary size, time limits, CPU). Options:

| Option | Cost | Notes |
|---|---|---|
| **A. fal.ai's hosted FFmpeg/compose endpoints (recommended to evaluate first)** | Pay per use (**price unverified**) | Same queue + webhook pattern as generation; no server. Need to confirm features (captions, transitions, audio mixing) in M6. |
| B. Small VPS worker polling a `assembly_jobs` table | ~€4-8/month (**unverified**) | Full FFmpeg control, Remotion possible. Adds a server to maintain. |
| C. Remotion Lambda on AWS | Pay per render (**unverified**) | Strong for templated compositions; Remotion licence needed for companies above a size threshold (**check terms**); adds AWS account. |

Recommendation: decide in M6 after a capped test of option A; design the `assembly` module behind an interface so any option fits.

### T3: Scheduled sweep **[DECISION, low impact]**

Supabase `pg_cron` calling a protected route every few minutes (works on free tier; **verify pg_cron availability on free plan**) vs Vercel Cron (Hobby cron frequency is limited; **unverified**). Recommendation: pg_cron + `pg_net`, because it keeps scheduling next to the data.

### T4: fal-only vs direct providers

fal gives one key, one queue, one webhook format and ~all major models. Direct APIs (Runway, Google Veo, ElevenLabs) sometimes cost less (e.g. ElevenLabs TTS $0.04-0.08/1K chars direct vs $0.05-0.10 via fal; Runway Seedance 2.5 720p $0.30/s vs ~$0.47/s on fal). Recommendation: **fal as primary for M4-M5; add ElevenLabs direct in M6 and Runway as a second video gateway only when the price gap is proven by a capped test.** Each extra provider adds a key, billing account and webhook format.

## 7. Environments

| Env | Supabase | R2 | Provider keys | Hosting |
|---|---|---|---|---|
| local | Supabase CLI local stack (Docker) | dev bucket | dev keys with low spend caps | `next dev` |
| dev/preview | Free project #1 | `media-dev` | same dev keys | Vercel previews |
| prod | Separate project (free #2 until launch, Pro at launch) | `media-prod` | prod keys, never on developer machines | Vercel production |

Claude never receives production database credentials (spec section 9).

## 8. Not included (and why)

- Redis/queues: Postgres row locks + provider queues are enough at MVP scale.
- Separate API service: Next.js route handlers suffice; the module boundaries allow extraction later.
- Self-hosted models: no GPUs (approved constraint).

## Sources
- [Vercel Hobby plan](https://vercel.com/docs/plans/hobby) · [Supabase pricing](https://supabase.com/pricing.md) · [Cloudflare R2 pricing](https://developers.cloudflare.com/r2/pricing/)
- [fal webhooks](https://fal.ai/docs/documentation/model-apis/inference/webhooks) · [fal FAQ: concurrency, retention](https://fal.ai/docs/model-apis/faq)
- [Runway API pricing](https://docs.dev.runwayml.com/guides/pricing/) · [ElevenLabs API pricing](https://elevenlabs.io/pricing/api)
