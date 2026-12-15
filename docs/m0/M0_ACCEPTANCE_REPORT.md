# M0_ACCEPTANCE_REPORT.md

M0 deliverable 14 of 14. Prepared 15 December 2026 by Claude (development agent) for Devan (product owner) and ChatGPT (architect/reviewer).
**Status: M0 complete, pending approval. M1 has NOT started.**

## 1. Governance compliance

| Rule | Compliance |
|---|---|
| No M1 work without approval | Complied. Only documents were produced. |
| No purchases | Complied. R0 spent. |
| No unapproved API costs | Complied. No paid API calls were made. |
| No credentials exposed / no production resources | Complied. No accounts, projects, buckets or keys were created. |
| No invented prices or capabilities | Every price has a source and a status (verified / unverified). Conflicts are flagged, not resolved by guessing. |
| No mocks presented as real | No integrations exist yet. Mock adapters are planned for unit tests only and must be named as mocks. |

## 2. Acceptance criteria (from the M0 directive)

| Criterion | Status | Evidence |
|---|---|---|
| Technical architecture documented | ✅ | TECHNICAL_ARCHITECTURE.md |
| Provider comparison is evidence-based | ✅ | PROVIDER_COMPARISON.md (provider pages fetched 14-15 Dec 2026, linked) |
| Pricing verified or marked unverified | ✅ | MODEL_PRICING_REGISTER.md: V / V-2 / U per row; one fal price conflict flagged (MiniMax H3 Max) |
| Automatic routing has a documented design | ✅ | MODEL_ROUTING_DESIGN.md (filter → quality gate → value ranking; never cheapest-only) |
| Database and security architecture documented | ✅ | DATABASE_DESIGN.md, SECURITY_PLAN.md |
| MCP integrations tested or limitations documented | ✅ partly tested | Playwright MCP and Context7 MCP started and listed tools (25 and 2). Supabase and fal MCP documented only: they need Devan's logins and fal can spend money. See MCP_SETUP.md. |
| Brand candidates investigated | ⚠️ partial | 32 names, 12 web-searched for conflicts, shortlist of 3. **Domain availability not checked**: this environment blocks registry lookups. Formal trademark search still needed. |
| Initial wireframes available | ✅ | UI_WIREFRAMES.md (low fidelity, ASCII) |
| Development budget realistic | ✅ | COST_ESTIMATE.md: dev R0-623/month; launch fixed ≈R850 (A) or ≈R580 (B) |
| M1 ready for separate approval | ✅ | DEVELOPMENT_ROADMAP.md: M1 needs no paid services |
| Competitor capabilities and pricing | ✅ (Magnific monthly prices not captured) | COMPETITOR_ANALYSIS.md |
| Commercial licensing requirements | ✅ with open items | PROVIDER_COMPARISON.md §5 |

## 3. Key findings Devan should know

1. **"Cheapest on the market" is not achievable on flagship models** with gateway list prices. Higgsfield's effective Kling 3.0 price (~US$0.37 per 5 s) is below our wholesale cost (~US$0.70). Value comes from routing to strong mid-priced models, draft-then-final, rand pricing, non-expiring credits and automatic refunds.
2. **fal.ai is a good primary gateway**: wide model coverage, pay per output, signed webhooks with retries (fits our idempotency design). Limits: only **2 concurrent jobs** for new accounts, prepaid credits expire after 365 days, fal gives **no IP warranty** on outputs, and some models ("Pending Enterprise Ready") may be used for training.
3. **Runway is cheaper than fal for some resold models** (Seedance 2.5 720p US$0.30/s vs ~US$0.47/s), so a second gateway can pay off later; the adapter design allows it.
4. **ElevenLabs direct is cheaper than via fal** (US$0.04-0.08 vs US$0.05-0.10 per 1K characters), and its commercial licence needs a paid plan.
5. **Avoid FLUX "[dev]" models** (non-commercial weights licence).
6. **Launch fixed costs use most of the R1,000 budget** if we use Vercel Pro + Supabase Pro (≈R850). Generation costs are covered by users' prepaid credits, but we need working capital at fal.

## 4. Decisions requested from Devan

| ID | Decision | Options | Recommendation | Needed by |
|---|---|---|---|---|
| D-1 | Positioning | "Cheapest" vs "best value + transparency" | **Best value + transparency** | M1 (copy) |
| D-2 | Default margin | Multiplier 1.5× / **1.8×** / 2.0× on provider cost | **1.8×** (≈45% gross margin) | M3 |
| D-3 | Provider strategy | fal only / **fal + ElevenLabs direct, Runway later** / multi-provider from day one | **fal + ElevenLabs direct, Runway after a capped test** | M4 |
| D-4 | Payment provider | **Paystack** / PayFast | **Paystack** (lower card fees) | M8 |
| D-5 | Brand shortlist | Choose up to 3 for domain + trademark checks | **Scenewright, Shotsmith, Mintframe** | M2-M3 |
| D-6 | Launch hosting | **A: Vercel Pro (≈R850 total fixed)** / B: Cloudflare Workers (≈R580) | **A** (speed, lower risk) | M8 |
| T2 | FFmpeg/assembly location | **fal FFmpeg endpoints** / small VPS / Remotion Lambda | Test fal option first in M6 | M6 |
| T3 | Job sweep scheduler | **Supabase pg_cron** / Vercel Cron | pg_cron | M4 |
| R-1 | Router approach | **Rule-based scoring + optional LLM classifier** / LLM chooses model | Rule-based | M3 |
| B-1 | Dev provider budget | Approve fal test cap, e.g. **US$10 for M4, US$20 for M5** | Approve when M4 starts | M4 |

## 5. Known gaps and limitations
- Domain availability for all brand names: **unverified** (network block). Fix: allow `rdap.org` in Claude's environment or check at a registrar.
- Live tests of Supabase and fal MCP servers: not done (need Devan's sign-in; fal spends money).
- Model quality: no first-hand outputs yet; routing quality scores are provisional until the M5 evaluation set runs.
- Some prices come from providers' own articles rather than pricing pages, or from third-party summaries (marked V-2 / U).
- Vercel Hobby's non-commercial restriction is stated from Vercel's terms and was **not re-verified** in this research pass.
- Legal items (POPIA compliance, Terms of Use, trademark clearance) need a qualified reviewer before launch.

## 6. Recommendation
Approve M0 and decisions D-1, D-3 and R-1 now (they shape M1-M3). The other decisions can wait for the milestone listed. On approval, M1 (design system and app shell) can start with no paid services.

## Package contents
PRODUCT_STRATEGY.md · BRAND_RESEARCH.md · COMPETITOR_ANALYSIS.md · TECHNICAL_ARCHITECTURE.md · PROVIDER_COMPARISON.md · MODEL_PRICING_REGISTER.md · MODEL_ROUTING_DESIGN.md · DATABASE_DESIGN.md · SECURITY_PLAN.md · MCP_SETUP.md · UI_WIREFRAMES.md · DEVELOPMENT_ROADMAP.md · COST_ESTIMATE.md · M0_ACCEPTANCE_REPORT.md
