# DEVELOPMENT_ROADMAP.md

M0 deliverable 12 of 14. Prepared 15 December 2026. Milestones follow spec section 13, adjusted for approved decisions (automatic routing default, automated assembly instead of timeline editor). Each milestone ends with: approved spec → implementation → test report → code review (ChatGPT) → demo → **Devan's explicit approval** before the next starts.

Durations are rough estimates for one AI development agent with part-time owner review; they will slip if reviews wait.

| # | Milestone | Scope | Independently testable exit criteria | Est. duration | Est. paid spend |
|---|---|---|---|---|---|
| M0 | Research & foundation | This package | M0_ACCEPTANCE_REPORT.md approved | done | R0 |
| M1 | Design system & app shell | Next.js + TS + Tailwind repo scaffold, lint/format/test tooling, CI (GitHub Actions), component library, dark theme, responsive shell + nav, static dashboard and studio pages with placeholder states, Playwright smoke tests, Context7/Playwright MCP | CI green; Lighthouse accessibility ≥ 90; Playwright screenshots desktop/tablet/mobile; no backend | 1-2 weeks | R0 |
| M2 | Auth, database, projects | Supabase dev project, migrations for profiles/projects/assets, RLS, auth flows (email + Google), project CRUD, R2 dev bucket + signed upload/download | Tests: sign-up/login/logout; projects persist across sessions; **user B can't read user A's project or asset** (RLS + signed URL tests); upload type/size validation | 2 weeks | R0 |
| M3 | Credit ledger & model registry | Ledger tables + definer functions, reserve/settle/release/refund, idempotency, admin adjustment with audit log, models/pricing/health tables, cost engine, router v0 (filter + scoring, provisional scores), seed registry from MODEL_PRICING_REGISTER | Concurrency test (parallel reservations never overdraw); duplicate request → single charge; ledger invariant check; router unit + property tests; **no real provider calls** (mocks clearly named) | 2 weeks | R0 |
| M4 | Image Studio + real provider | fal adapter (queue submit, webhook verification, sweep), image generation/edit/upscale, prompt enhancement, history, downloads, moderation v1; enable ≥ 2 image models after real E2E tests | Real webhook E2E with signed payload; duplicate webhook → one asset, one charge; failed job → credits released; real cost recorded vs estimate; **capped spend report** | 2-3 weeks | fal cap ~US$10 (R176) |
| M5 | Video Studio + real provider | Text/image-to-video, durations, aspect ratios, audio toggle, draft→final, progress UI, router v1 with evaluation-set scores; ≥ 2 video models after real E2E tests; failover | Real jobs for each enabled model; provider-outage simulation leaves projects intact; reconciliation report; evaluation results doc | 2-3 weeks | fal cap ~US$20 (R352) incl. evaluation set |
| M6 | Audio Studio + automated assembly | ElevenLabs (direct) TTS, voices, SFX/music (optional), assembly module (decision T2): concatenate clips, voiceover, music, captions, simple transitions, trim | Assembled MP4 plays and downloads; captions in sync (± 200 ms); audio levels normalised; capped spend report | 2 weeks | ElevenLabs Starter R106 + small fal |
| M7 | AI Filmmaker & Content Factory | Idea → script → shot list → per-shot routing → assembly; 3-5 Content Factory presets (TikTok promo, product ad, Reel, Short); brand kit basics | End-to-end film from one idea under a cost cap; presets produce correct formats; character reference carried across shots where model supports it | 3-4 weeks | fal cap ~US$20 |
| M8 | Commercial readiness & launch | Payments (decision D-4), credit packs, Terms/Privacy/AUP, POPIA items, prod environment, monitoring, backups, rate limits, security review, brand finalised, landing page | Real payment in test mode → credits granted once; prod/dev separation verified; security checklist; load test of job pipeline; launch go/no-go review | 2-3 weeks | Launch fixed costs (COST_ESTIMATE §2) |

## Dependencies and critical path
- M3 (ledger) must be solid before any real provider spend in M4.
- Brand name (BRAND_RESEARCH) is needed by M8, ideally decided during M2-M3 so the domain exists for auth emails and OAuth consent screens.
- Decision T2 (FFmpeg location) needed at start of M6.
- Payment provider (D-4) needed at start of M8; merchant onboarding can take days to weeks (**U**), so apply during M7.

## Ready to start M1 (pending approval)
M1 needs no paid services and no secrets. Inputs required: approval of this package, and the repository (exists: `devanapollis/ai-video-generator`).
