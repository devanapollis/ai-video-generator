# PRODUCT_STRATEGY.md

AI Creative Studio (working name), M0 deliverable 1 of 14
Prepared: 15 December 2026. Status: proposed, awaiting product-owner approval.
Exchange rate used throughout the package: **1 USD = R17.60** (Wise, 15 Dec 2026). All rand figures move with this rate.

---

## 1. What we are building

A browser-based creative studio where a user describes what they want (an image, a short video, a voiceover, eventually a whole short film) and the platform picks the right AI model, shows the price up front, runs the job reliably, and stores the result privately.

The approved decisions that shape the strategy:

| Decision (approved 15 Dec 2026) | Consequence for strategy |
|---|---|
| General-purpose audience (creators, YouTubers, businesses, agencies, professionals) | One simple default experience, with depth added later (brand kits, teams). |
| Web first, responsive | No native apps until after MVP. |
| Premium quality at affordable prices | We cannot win by routing everything to the cheapest model. Quality gates come first. |
| **Automatic model selection is the default** | Our core product asset is the router plus our quality data, not the model list. |
| Advanced timeline editor deferred | Video assembly is automated (FFmpeg / programmatic), not hand-edited. |
| Budget under R1,000/month, no GPUs | Pure API orchestration; all generation cost is passed through to paying users. |

## 2. The honest pricing reality (challenge to the original goal)

The project's initial goal was to be "a lot cheaper than all the other competitors". The M0 research does **not** support that as a blanket promise, and I recommend we do not make it.

Evidence (details in COMPETITOR_ANALYSIS.md and MODEL_PRICING_REGISTER.md):

- Higgsfield charges about 7.5 credits for a 5-second 720p Kling 3.0 clip. On its Plus plan (US$59 for 1,200 credits) that is about **US$0.37 per clip**. Our wholesale cost for the closest fal.ai endpoint (Kling v3 Pro, US$0.14/s) is **US$0.70 for the same 5 seconds**, before any margin. Large competitors buy at volume discounts or subsidise with subscriptions that many users under-use.
- Runway's own consumer plans and API price the same premium models (Veo 3.1, Kling 3) at roughly the same wholesale rates we would pay.

So on flagship models we will be **at parity or more expensive** for heavy users. Where we can genuinely be cheaper or better value:

1. **Smart routing.** Many requests do not need a flagship model. Mid-tier models (Wan 3.0 at US$0.10/s 720p, MiniMax H3, LTX-2.5 Fast, Veo 3.1 Lite) produce strong results for social content at a fraction of the cost. The router uses them when the task allows, and spends on premium models only when the task needs it. Users get "premium where it matters" without paying flagship prices for every draft.
2. **Draft-then-final workflow.** Cheap low-resolution previews (480p, fast models, cheap images as storyboards) before an expensive final render. This removes most wasted spend, which is where users of competitor platforms burn credits.
3. **Pay-as-you-go credits that do not expire quickly**, sold in rand. Competitors are subscription-first in US dollars; a South African user pays card FX fees and loses unused monthly credits.
4. **Transparent price before every generation** (required by the spec) and automatic refunds on failed jobs.
5. **No "unlimited" promises** (required by spec), so no hidden throttling.

**Recommended positioning statement:** "Studio-quality AI images and video, priced per result. You see the price before you create, you never pay for failed jobs, and your credits don't vanish at month end."

> Decision for Devan (D-1): approve "best value + transparency" positioning instead of "cheapest". See M0_ACCEPTANCE_REPORT.md.

## 3. Target users and first wedge

All segments are in scope, but launch marketing should focus on one wedge so the MVP can be judged.

| Segment | Need | Fit for MVP | Recommendation |
|---|---|---|---|
| Short-form creators (TikTok, Reels, Shorts) | Many short clips, fast, cheap drafts | High: 5-10 s clips, 9:16, captions + music assembly | **Primary wedge** |
| Small businesses / e-commerce (incl. SA market) | Product shots, promo clips, ads | High: image-to-video from product photo | **Secondary wedge** |
| Marketing agencies | Volume, brand consistency, client licensing | Medium: needs brand kit and teams (post-MVP) | Later |
| YouTubers (long-form) | B-roll, thumbnails, voiceover | Medium | Partial (images, voiceover) |
| Professional production teams | Fine control, 4K, timelines | Low for MVP: manual model choice and timeline deferred | Later |

Reasoning: short-form and product promos fit the models' current strengths (5-15 s clips), fit automated assembly (no timeline needed), and are the most price-sensitive, which is where routing gives the clearest advantage.

## 4. MVP definition (from spec section 3, adjusted for approved decisions)

In MVP: registration/login, dashboard, project library, Image Studio, Video Studio, **automatic routing across at least two image and two video models** (models only listed once real end-to-end tests pass), prompt enhancement, history, credit wallet, cost estimate before generation, progress, private storage, downloads, basic text-to-speech, responsive UI, plus **automated short-form assembly** (clips + voiceover + music + captions into one MP4).

Out of MVP: manual model picker (approved deferral; an "advanced" toggle can come later), multi-track timeline editor, AI Filmmaker full workflow (M7), Content Factory templates beyond 2-3 presets (M7), voice cloning, dubbing, teams.

## 5. Business model

- **Credits** are the unit of value. Proposed: **1 credit = R0.10 retail** (so prices read naturally in rand: a 150-credit clip costs R15).
- **Packs** (one-off top-ups) at launch; subscriptions with bonus credits once usage patterns are known. Reasoning: packs are simpler to build and fairer to users; subscriptions add billing-provider complexity (see COST_ESTIMATE.md section 5).
- **Price per job** = provider cost × FX buffer × margin multiplier + internal processing cost (storage, FFmpeg). Default target: **gross margin of 40-50% after payment fees**. The multiplier lives in config so it can change without a release.
- **Free trial**: a small one-time grant (e.g. 50 credits = R5, enough for a few images and one cheap video draft) behind email verification and abuse limits. Free tiers on competitor platforms are heavily abused; keep this tiny until fraud controls exist.

## 6. Success metrics for the MVP (beyond the spec's definition of success)

- ≥ 95% of submitted jobs complete or are refunded automatically within the provider's normal time.
- Reconciliation: our recorded provider cost matches the provider invoice within 2% each month.
- Gross margin per job ≥ 35% on every enabled model (alarm if not).
- Router satisfaction: < 15% of generations are immediately regenerated with the same prompt (proxy for "wrong model / bad result").

## 7. Key risks to the strategy

| Risk | Mitigation |
|---|---|
| Wholesale prices make us uncompetitive on flagship models | Routing + drafts; review direct-provider contracts once volume exists. |
| Model churn (models retire every few months, e.g. Imagen 4 retired Aug 2026, Sora 2 API shut Sept 2026) | Model registry with enable/disable flags; router never hard-codes models. |
| Licensing ambiguity on outputs | Only enable models whose commercial terms are verified (PROVIDER_COMPARISON.md section 5). |
| Abuse (deepfakes, NSFW, copyrighted characters) | Moderation on prompts and uploads, provider safety filters, terms of use, audit log. |
| Working capital: we prepay providers before users pay us | Only sell prepaid credits; keep provider balance top-ups small and capped. |

## Sources
- Higgsfield pricing: [PC Tech Magazine, Dec 2026](https://pctechmag.com/2026/12/higgsfield-ai-pricing-in-2026-what-a-video-clip-really-costs/)
- fal.ai pricing: [fal.ai/pricing](https://fal.ai/pricing)
- Exchange rate: [Wise USD/ZAR](https://wise.com/gb/currency-converter/usd-to-zar-rate/history)
- Model retirements: [invideo image pricing (Aug 2026)](https://invideo.io/blog/ai-image-model-pricing/), [invideo video pricing (Aug 2026)](https://invideo.io/blog/ai-video-model-pricing)
