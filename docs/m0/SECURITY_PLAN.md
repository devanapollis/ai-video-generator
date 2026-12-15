# SECURITY_PLAN.md

M0 deliverable 9 of 14. Prepared 15 December 2026. Covers spec section 9 plus risks found during M0 research.

## 1. Assets to protect
1. **Money**: user credit balances, our prepaid provider balances (fal, Runway, ElevenLabs), payment flows.
2. **Secrets**: provider API keys, Supabase service-role key, R2 keys, payment keys, webhook secrets.
3. **User content**: prompts, uploads (may include faces, products, unreleased brand material), outputs.
4. **Availability**: job pipeline, provider accounts (a ban by a provider for abuse would take the product down).
5. **Reputation/legal**: harmful or infringing content generated through our platform.

## 2. Threat model (top risks)

| # | Threat | Likelihood | Impact | Controls |
|---|---|---|---|---|
| T1 | Provider key leaked (client bundle, logs, repo, AI agent session) → attacker burns our fal balance | Medium | High | Keys only in server env vars; never `NEXT_PUBLIC_*`; secret scanning on repo (GitHub push protection); separate dev/prod keys; **low prepaid balances and provider spend caps**; rotate on any suspicion; Claude never sees prod keys. |
| T2 | Credit manipulation (client sends own price, race conditions, replayed requests) | High (it will be tried) | High | Server computes price; ledger functions only; row locks; idempotency keys; RLS denies writes; estimate tolerance check. |
| T3 | Forged or replayed provider webhooks → free outputs or double settlement | Medium | High | Verify fal ED25519 signature against JWKS, ±300 s timestamp window; dedupe table; job state machine rejects illegal transitions; webhook URL includes job ID + per-job random token. |
| T4 | Forged payment webhooks → free credits | Medium | High | Verify Paystack/PayFast signatures + server-side transaction verification call before granting; unique payment reference. |
| T5 | IDOR: reading other users' assets/jobs | Medium | High | RLS on all user tables; R2 bucket private; signed URLs only after ownership check; UUID keys; Playwright test that user B can't fetch user A's asset. |
| T6 | Abuse: NSFW, deepfakes of real people, CSAM, copyrighted characters, extremist content | High | Very high | Prompt moderation (block list + moderation model), image upload checks (type, size, face/minor detection policy), provider safety filters left on, Terms of Use + Acceptable Use Policy, report button, audit trail, account bans. Zero tolerance + reporting process for CSAM. |
| T7 | Free-trial / card fraud farming credits | High | Medium | Tiny trial grant, email verification, rate limits per user/IP/device, payment provider fraud tools, no trial for disposable emails. |
| T8 | Malicious uploads (polyglot files, huge files, SVG with script) | Medium | Medium | Allow-list MIME types (jpeg/png/webp, mp4/mov, mp3/wav), verify magic bytes server-side, size limits (e.g. 20 MB image, 200 MB video), no SVG, strip metadata (EXIF GPS) before storing/forwarding. |
| T9 | Prompt injection into our LLM features (prompt enhancement, routing classifier) | Medium | Low-Medium | LLM output treated as data; no tools for the enhancement LLM; router is rule-based (MODEL_ROUTING_DESIGN.md §9). |
| T10 | AI development tools acting on production (MCP servers with write access) | Medium | High | Supabase MCP only on dev project, `read_only=true` + `project_ref` scoping; fal MCP only with a capped dev account; manual approval of tool calls (MCP_SETUP.md). |
| T11 | Denial of wallet: bots submitting many expensive jobs | Medium | High | Rate limits per user (e.g. 10 jobs/min, N concurrent), per-job credit caps, global daily provider spend alarm, kill switch to disable a model/provider instantly. |
| T12 | Provider outage corrupts jobs | Medium | Medium | Jobs are state machines; sweep reconciles; credits released on timeout; outputs only marked complete after copy to R2. |
| T13 | Data protection non-compliance (POPIA in SA; GDPR for EU users) | Medium | High | Privacy policy, lawful basis, data minimisation, deletion process, processor list (Supabase, Cloudflare, fal, ElevenLabs, Vercel), cross-border transfer disclosure. **Legal review recommended before launch.** |

## 3. Controls by layer

**Identity**: Supabase Auth, email verification required before spending, optional Google sign-in, MFA for admin accounts, admin role checked server-side (never a client flag).

**Application**: All mutations through server routes/actions with Zod validation; CSRF protection via same-site cookies and origin checks; strict Content-Security-Policy; security headers (HSTS, X-Content-Type-Options, frame-ancestors none).

**Rate limiting** (no Redis, per approved constraints): Postgres-backed counters (`rate_limits` table with upsert per user per minute) or Vercel/Cloudflare WAF rules. Recommendation: start with Postgres counters + Vercel WAF rule for generation routes.

**Data**: RLS everywhere; service-role key only in server code; ledger immutable via triggers; daily backups once on Supabase Pro (free plan has **no automatic backups**: risk accepted for dev only).

**Media**: private R2 bucket; pre-signed PUT with content-type and length constraints; pre-signed GET valid ~15 min; downloads via our route that checks ownership then redirects.

**Secrets**: environment variables per environment in host settings; `.env.local` git-ignored; `.env.example` with names only; GitHub secret scanning; quarterly rotation; separate keys per environment and per provider.

**Logging**: structured logs without prompts' personal data where possible; never log keys, signed URLs or full webhook bodies with tokens; audit_log for billing/admin actions.

## 4. Content moderation design (MVP)
1. Pre-submit: block list (CSAM terms, named real people + sexual content, etc.) → hard reject.
2. Moderation model on prompt (choice in M4; cost per call **unverified**) → reject or require review.
3. Uploaded images: type/size check; policy on real-person faces for image-to-video (ask user to confirm rights; block minors).
4. Provider filters: keep `enable_safety_checker`-style options on wherever offered.
5. Post-generation: provider NSFW flags respected; user report button; admin can hide asset and ban.
6. Voice cloning disabled in MVP (spec requires consent safeguards).

## 5. Spend safety (development)
- fal dev account topped up with a **small fixed amount** (e.g. US$10-20, needs Devan's approval) so a leak or bug can't exceed it.
- Every real-provider test run declares its maximum cost in the test report before running.
- Mock adapters exist for unit tests but are **named `MockFalAdapter` etc. and can never be enabled in production builds** (build-time check).

## 6. Security testing per milestone
- Unit/integration tests for RLS (pgTAP or Supabase test helpers), ledger invariants, webhook signature verification (valid, invalid, expired, replayed).
- Playwright E2E: cross-user access attempts, insufficient credits, double-click submit.
- Dependency scanning (GitHub Dependabot), `npm audit` in CI.
- Pre-launch (M8): external review or at least an OWASP ASVS level-1 self-assessment.

## Sources
- [fal webhook verification](https://fal.ai/docs/documentation/model-apis/inference/webhooks) · [Supabase MCP security guidance](https://supabase.com/docs/guides/ai-tools/mcp) · [Supabase plans (backups)](https://supabase.com/pricing.md) · [Playwright MCP security notes](https://cdn.jsdelivr.net/npm/@playwright/mcp@latest/README.md) · [fal API Services terms](https://fal.ai/legal/api-services)
