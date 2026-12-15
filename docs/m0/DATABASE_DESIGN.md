# DATABASE_DESIGN.md

M0 deliverable 8 of 14. Prepared 15 December 2026. Target: Supabase Postgres with Row Level Security (RLS). This is a design; **no database has been created**. SQL below is a sketch for review, finalised in M2/M3 as migrations.

## 1. Conventions
- Primary keys: `uuid default gen_random_uuid()`.
- Timestamps: `timestamptz default now()`.
- Money: credits as `bigint` (integer credits, 1 credit = R0.10); provider cost as `numeric(12,6)` in USD plus FX snapshot.
- Every user-owned table has `user_id uuid not null references auth.users(id) on delete cascade` (except ledger, see 5) and RLS enabled.
- Enums as Postgres enums for states; JSONB for provider-specific settings.

## 2. Entity overview

```
auth.users ─1:1─ profiles
     │
     ├─1:n─ projects ─1:n─ assets
     │           └─1:n─ generation_jobs ─1:n─ assets (outputs)
     │                         └─1:1─ routing_decisions
     ├─1:1─ credit_accounts ─1:n─ credit_transactions (ledger, immutable)
     ├─1:n─ subscriptions
     ├─1:n─ payments
     └─1:n─ brand_profiles

providers ─1:n─ models ─1:n─ model_pricing_versions
                     └─1:1─ model_health
webhook_events (dedupe)   audit_log   routing_config   fx_rates
assembly_jobs (M6)
```

## 3. Tables (spec section 8, with additions marked ➕)

### profiles
`id (pk, = auth.users.id)`, `display_name`, `avatar_url`, `account_type enum(individual, business)` ➕, `country` ➕, `created_at`, `deleted_at` ➕ (soft delete before purge).

### projects
`id`, `user_id`, `title`, `description`, `project_type enum(image, video, audio, film, content)`, `created_at`, `updated_at`, `archived_at` ➕.

### assets
`id`, `user_id`, `project_id`, `asset_type enum(image, video, audio, caption, upload)`, `storage_path` (R2 key, unique), `mime_type`, `file_size`, `width`, `height`, `duration_ms` ➕, `source enum(upload, generation, assembly)` ➕, `job_id` ➕ (nullable), `output_index` ➕, `checksum_sha256` ➕, `metadata jsonb`, `created_at`, `deleted_at` ➕.
Constraint: `unique (job_id, output_index)` → a duplicate webhook can't create duplicate assets.

### providers
`id`, `key text unique` (fal, runway, elevenlabs), `name`, `status enum(active, degraded, disabled)`, `configuration_reference` (name of the secret env var, **never the secret**).

### models
`id`, `provider_id`, `model_identifier` (e.g. provider endpoint ID), `display_name`, `task_type enum[]`, `capabilities jsonb` (resolutions, durations, audio, references…), `quality_scores jsonb` ➕, `licence jsonb` ➕ (`commercial_ok`, `trains_on_inputs`, `watermark`, `licence_url`, `verified_at`), `enabled bool default false`, `e2e_verified_at` ➕ (must be non-null to enable), `tier_allowed text[]` ➕.
Check: `enabled = false or e2e_verified_at is not null`.

### model_pricing_versions ➕
`id`, `model_id`, `version int`, `pricing jsonb` (unit, rates per resolution/duration/audio, minimums), `source_url`, `verified_at`, `effective_from`, `effective_to`. Jobs reference the version used.

### model_health ➕
`model_id pk`, `success_rate_24h`, `success_rate_7d`, `p50_latency_s`, `p95_latency_s`, `consecutive_failures`, `circuit_open_until`, `updated_at`. Written by server only.

### generation_jobs
Spec fields: `id`, `user_id`, `project_id`, `model_id`, `provider_id`, `prompt`, `parameters jsonb`, `status`, `estimated_cost`, `actual_cost`, `reserved_credits`, `provider_job_id`, `error_code`, `created_at`, `completed_at`.
Additions ➕: `task_type`, `tier`, `idempotency_key`, `pricing_version_id`, `estimated_credits bigint`, `charged_credits bigint`, `provider_cost_usd numeric`, `fx_rate numeric`, `enhanced_prompt`, `input_asset_ids uuid[]`, `attempt int`, `parent_job_id` (failover/draft→final), `status_updated_at`, `error_message`.
Status enum (spec): `draft, validating, reserved, queued, processing, completed, failed, cancelled, refunded`.
Constraints: `unique (user_id, idempotency_key)`; `unique (provider_id, provider_job_id)`.

### routing_decisions ➕
`job_id pk`, `request jsonb`, `candidates jsonb`, `chosen_model_id`, `reason text`, `config_version`, `created_at`.

### credit_accounts
`id`, `user_id unique`, `available_credits bigint check (>= 0)`, `reserved_credits bigint check (>= 0)`, `updated_at`.
**Cached balance only**; truth is the ledger. A nightly check asserts `available + reserved = sum(ledger)`.

### credit_transactions (ledger)
Spec: `id`, `user_id`, `transaction_type`, `amount`, `reference_id`, `description`, `created_at`.
Additions ➕: `account_id`, `balance_bucket enum(available, reserved)`, `job_id`, `payment_id`, `actor enum(system, admin, webhook)`, `actor_id`, `idempotency_key unique`, `reverses_transaction_id`.
Types (spec): `subscription_allocation, credit_purchase, credit_reservation, generation_settlement, credit_release, refund, administrative_adjustment` (+ `trial_grant`, `expiry` ➕).
**Immutable:** no UPDATE/DELETE grants to any role; trigger raises on update/delete. Corrections are compensating rows.

### subscriptions (spec) and payments ➕
subscriptions: as spec (`plan_id, status, billing_provider, provider_subscription_id, current_period_start/end`).
payments ➕: `id, user_id, provider (paystack|payfast), provider_reference unique, amount_zar_cents, credits, status, raw_event jsonb, created_at`. Credit purchase ledger row references `payment_id`; unique reference prevents double-crediting from repeated payment webhooks.

### brand_profiles (spec)
`id, user_id, name, brand_assets uuid[], colours jsonb, fonts jsonb, preferences jsonb`. (Used from M7.)

### webhook_events ➕
`id`, `provider_id`, `event_key text` (e.g. fal `request_id` + status), `received_at`, `processed_at`, `payload_hash`, `result`. `unique (provider_id, event_key)` → insert-first dedupe.

### audit_log ➕
`id, actor_id, action, target_table, target_id, before jsonb, after jsonb, ip, created_at`. Insert-only. Required for billing operations and admin actions.

### Others ➕
`routing_config (version, weights jsonb, thresholds jsonb, active)`, `fx_rates (currency_pair, rate, source, fetched_at)`, `assembly_jobs` (M6: inputs, recipe jsonb, status, output asset).

## 4. Row Level Security

| Table | Users can | Server (service role / definer functions) |
|---|---|---|
| profiles, projects, brand_profiles | select/insert/update own rows (`user_id = auth.uid()`) | all |
| assets | select own; insert only `source='upload'` via server-issued upload flow | all |
| generation_jobs, routing_decisions | select own; **no insert/update from client** | all, via functions |
| credit_accounts, credit_transactions, payments | **select own only** | write only via `SECURITY DEFINER` functions |
| providers, models, pricing, health | select enabled/public columns | all |
| webhook_events, audit_log, routing_config, fx_rates | none | all |

Use `(select auth.uid())` in policies (planner caches it) and index every `user_id` column.

## 5. Credit functions (core of M3)

All `SECURITY DEFINER`, `set search_path = ''`, callable only by the server role.

```sql
-- sketch
create function credits.reserve_and_create_job(p_user uuid, p_idem text, p_estimate bigint, p_job jsonb)
returns uuid language plpgsql security definer set search_path = '' as $$
declare v_acc public.credit_accounts; v_job uuid;
begin
  -- idempotent replay
  select id into v_job from public.generation_jobs where user_id = p_user and idempotency_key = p_idem;
  if found then return v_job; end if;
  select * into v_acc from public.credit_accounts where user_id = p_user for update;  -- row lock
  if v_acc.available_credits < p_estimate then raise exception 'INSUFFICIENT_CREDITS'; end if;
  update public.credit_accounts set available_credits = available_credits - p_estimate,
         reserved_credits = reserved_credits + p_estimate, updated_at = now() where id = v_acc.id;
  insert into public.generation_jobs(...) values (...) returning id into v_job;
  insert into public.credit_transactions(... 'credit_reservation', -p_estimate ...);
  return v_job;
end $$;
```
- `settle_job(job_id, actual_credits)`: reserved → spent; if actual < reserved, release the difference; no-op if job already settled (status check under row lock).
- `release_job(job_id, reason)`: reserved → available; no-op if already released.
- `refund_job(job_id)`: compensating credit for an already-settled job (admin or policy).
- `grant_credits(payment_id)`: idempotent on `payment_id`.

Settled amount never exceeds the reservation (if provider actual cost is higher than estimate, we absorb the difference and log it for pricing review).

## 6. Indexes (initial)
`projects(user_id, updated_at desc)`, `assets(project_id, created_at desc)`, `generation_jobs(user_id, created_at desc)`, `generation_jobs(status, status_updated_at)` (sweep), `credit_transactions(account_id, created_at)`, `models(enabled) where enabled`.

## 7. Retention and deletion
- Account deletion: mark `profiles.deleted_at`, revoke sessions, delete R2 objects and asset rows within 30 days; **ledger and payments are kept** (financial records; anonymised by keeping only `user_id` UUID) for the legally required period (South African tax records: typically 5 years, **verify with accountant**).
- Provider media: copied to R2 immediately; we don't rely on provider CDN.

## 8. Critical tests mapped (spec section 12)
| Spec test | DB mechanism |
|---|---|
| User can't access another user's assets | RLS + signed URLs issued only after ownership check |
| Insufficient credits prevent generation | check inside `reserve_and_create_job` under lock |
| Duplicate requests don't double-charge | `unique (user_id, idempotency_key)` |
| Duplicate webhooks don't double-charge | `webhook_events` unique + status check in `settle_job` + `unique(job_id, output_index)` |
| Failed jobs release credits | `release_job` called from failure path and sweep |
| Actual cost reconciles with reserved | settle invariant + nightly ledger check |
