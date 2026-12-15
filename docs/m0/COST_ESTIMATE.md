# COST_ESTIMATE.md

M0 deliverable 13 of 14. Prepared 15 December 2026. FX US$1 = R17.60. **Nothing has been purchased.** Prices exclude VAT unless stated; South African VAT (15%) may be added to foreign digital services billed to a South African account (**verify on each invoice**).

## 1. Development phase (M1-M7), monthly

| Item | Plan | US$ | ZAR / month | Status | Reasoning |
|---|---|---|---|---|---|
| GitHub (repo, Actions) | Free | 0 | R0 | Assumed free tier sufficient (**U**: Actions minute limits for private repos not re-checked) | |
| Supabase | Free (2 active projects: dev + staging) | 0 | R0 | V | 500 MB DB, 50k MAU, 1 GB storage, 5 GB egress. **Pauses after 1 week inactivity; no backups**, acceptable for dev. |
| Hosting | Vercel Hobby | 0 | R0 | V (plan); commercial-use restriction **U** | Fine for development previews. |
| Media storage | Cloudflare R2 free tier | 0 | R0 | V | 10 GB-month + ops free; egress free. |
| Context7 | Free | 0 | R0 | V | 1,000 calls/month. |
| Playwright | Open source | 0 | R0 | V (tested) | |
| fal.ai test credits | Prepaid, **capped** | 10-20 | R176-352 | Proposed cap | Covers M4/M5 real integration tests + evaluation set in stages. |
| ElevenLabs (from M6) | Starter | 6 | R106 | V | Needed for commercial licence on direct API; alternatively use ElevenLabs via fal pay-per-use (R0 fixed). |
| LLM for prompt enhancement (from M4) | Pay per use | ~1-2 | R18-35 | **U** | Small model, low volume. |
| Domain (from M8, amortised) | .com/.co.za | ~1-7/mo | R15-130 | **U** | Depends on TLD; .ai is much pricier. |
| **Total (M1-M3)** | | **~0** | **R0** | | No paid services needed until real provider tests. |
| **Total (M4-M7)** | | | **R194-623** | | Within R1,000 cap. |

## 2. Launch phase (M8+) fixed monthly costs

| Item | Option A (recommended for simplicity) | Option B (budget) |
|---|---|---|
| Supabase Pro (backups, no pausing, 8 GB DB, 100k MAU) | $25 → **R440** | $25 → R440 |
| Hosting | Vercel Pro $20/seat → **R352** | Cloudflare Workers paid ~$5 → ~R88 (**U**) |
| R2 beyond free tier (e.g. 50 GB) | ~$0.75 → R13 | R13 |
| ElevenLabs | via fal (no fixed fee) → R0 | R0 |
| Domain + email sending | ~R30-50 (**U**) | ~R30-50 |
| **Total fixed** | **≈ R835-855** | **≈ R571-591** |

Both fit under R1,000, but Option A leaves ~R150 headroom. Adding any other paid tool (monitoring, email service beyond free tier, ElevenLabs plan) breaks the budget.

> Decision for Devan (D-6): accept Option A at launch (≈R850/month fixed) or plan for Option B (≈R580, more setup work in M8).

## 3. Variable costs (paid by users, but we must pre-fund)

- Every generation is paid by the user's prepaid credits **before** we call the provider, so generation spend does not come from the R1,000 budget.
- **Working capital**: we must keep a prepaid balance at fal (and ElevenLabs/Runway if used) that's larger than one day's expected usage. fal rejects requests when the balance falls below a lock threshold.
- **fal concurrency**: new accounts get 2 concurrent requests; it increases with purchases (up to 40). The purchase amounts needed for each step are **not published** (**U**). At launch, 2 concurrent jobs means users queue. Ask fal sales before launch.
- **Payment fees** (third-party summary, **U**): Paystack local cards 2.9% + R1; PayFast cards 3.2% + R2, instant EFT 2% + R2 (excl. VAT). On a R150 top-up: ~R5.35-6.80 in fees.

> Decision for Devan (D-4): payment provider. Recommendation: **Paystack** (lower card fees, developer-friendly API, owned by Stripe; Stripe itself doesn't directly onboard SA merchants, **U**). Decide by M8; not needed earlier.

## 4. Unit economics at the proposed margin (see MODEL_PRICING_REGISTER.md §5)

| Job | Provider cost | User price | Gross profit before fees | After ~3.6% payment fee |
|---|---|---|---|---|
| Seedream image | R0.70 | R1.40 | R0.70 (50%) | ~R0.65 |
| Wan 3.0 5 s 720p | R8.80 | R16.70 | R7.90 (47%) | ~R7.30 |
| Kling v3 Pro 5 s | R12.32 | R23.30 | R10.98 (47%) | ~R10.14 |

Break-even on Option A fixed costs (~R850/month) at ~R7 profit per standard video ≈ **120 standard videos/month** (or equivalent image volume). This is a realistic early target.

## 5. One-off costs (none committed)
| Item | Estimate | Status |
|---|---|---|
| Domain registration | R200-1,600/year (TLD dependent) | **U** |
| Trademark filing (CIPC, one class) | Several hundred rand per class; attorney fees extra | **U** (check CIPC fee schedule) |
| Routing evaluation set (real outputs) | $20 first pass, up to ~$60 full | Proposed, needs approval |
| Legal review of Terms/Privacy (POPIA) | Varies widely | **U**; recommended before launch |

## 6. Spend controls
- Each milestone's test report lists actual provider spend vs approved cap.
- fal prepaid balance never exceeds the approved monthly cap during development.
- Billing alerts at 50% / 80% of cap on each provider dashboard (where offered).

## Sources
- [Supabase pricing](https://supabase.com/pricing.md) · [Vercel Hobby plan](https://vercel.com/docs/plans/hobby) · [Cloudflare R2 pricing](https://developers.cloudflare.com/r2/pricing/) · [Context7 plans](https://context7.com/docs/plans-pricing) · [ElevenLabs API pricing](https://elevenlabs.io/pricing/api) · [fal FAQ](https://fal.ai/docs/model-apis/faq) · [Paystack vs PayFast fees](https://mctaba.com/learn/payments/south-africa/gateways/payfast-vs-paystack) · [Wise USD/ZAR](https://wise.com/gb/currency-converter/usd-to-zar-rate/history)
