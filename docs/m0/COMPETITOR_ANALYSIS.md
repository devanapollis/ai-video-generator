# COMPETITOR_ANALYSIS.md

M0 deliverable 3 of 14. Prepared 15 December 2026. Prices in US$ as published (most exclude VAT). Rand at R17.60/US$.

## 1. Landscape summary

The market has split into two groups:

1. **Model makers with their own studio** (Runway, Kling, Luma, Google Flow): best access to their own model, often resell others' models too.
2. **Aggregator studios** (Higgsfield, Krea, OpenArt, Freepik/Magnific, invideo): many third-party models behind one credit wallet. **This is our category.**

Aggregators compete on model breadth, workflow (presets, character consistency, "Director"/agent modes) and price per credit. Almost all are US-dollar subscriptions with monthly credits that expire or roll over for at most a month.

## 2. Pricing and positioning

| Competitor | Plans (monthly) | Credits | Effective cost signal | Positioning | Source quality |
|---|---|---|---|---|---|
| **Higgsfield** | Free $0; Starter $19; Plus $59; Ultra $129 (larger Ultra tiers) | 270 / 1,200 / 3,000 | ~$0.043-0.07 per credit. Kling 3.0 720p 5 s = 7.5 credits (~$0.37 on Plus). Seedance 2.5 720p with sound 5 s = 35 credits (~$1.72). | Cinematic presets, camera moves, influencer content. "Unlimited" offers apply only in web app per one review. | Third-party review, Dec 2026 (verify on site) |
| **Runway** | Free (125 one-off); Standard $15; Pro $35; Max $95 | 625 / 2,250 / 9,500 | Credits ≈ $0.024 (Standard) to $0.01 (Max). Gen-4.5, Kling 4.0, HappyWan, Nano Banana Pro, Seedance 2.5 (Pro+). | Pro filmmakers, own models plus third-party. Unlimited 4K upscaling on Pro/Max. | runway.com/pricing, fetched 15 Dec 2026 |
| **Krea** | Free 100 units/day; Basic $9; Pro $35; Max $70 (Max 2-4 up to $165) | 5,000 / 20,000 / 40,000 compute units | Unit cost per model not published on pricing page. Commercial licence on paid plans only. | Real-time image, design-led, broad model menu. | krea.ai/pricing, fetched 15 Dec 2026 |
| **OpenArt** | Starter $13; Plus $27; Pro $44; Wonder $175 (annual-billing prices) | 4,000 / 12,000 / 24,000 / 106,000 | "~50 / 150 / 300 / 1,300 videos" claimed. **Commercial rights only Plus and above.** | Story/"Director" workflow, characters. | openart.ai/pricing, fetched 15 Dec 2026 |
| **Freepik → Magnific** (rebranded) | Premium, Plus, Pro, Business; monthly prices **not captured** (page shows only annual) | 20,000 / 45,000 / 112,500-300,000 | "Relax mode" (formerly Unlimited) gives free generations on most *image* models; video uses credits. | Stock library + AI suite, designers. | magnific.com docs, fetched 15 Dec 2026. **Prices unverified.** |
| **invideo** | Not researched in detail | | Publishes normalised per-second model price tables (useful reference). | Script-to-video for marketers. | Unverified |

## 3. Capability comparison (MVP-relevant features)

| Capability | Higgsfield | Runway | Krea | OpenArt | Magnific | **Us (MVP)** |
|---|---|---|---|---|---|---|
| Many third-party video models | Yes | Yes | Yes | Yes | Yes | Yes (2+ at launch, routed) |
| Automatic model choice | Partial (presets) | No (user picks) | No | Partial (Director) | No | **Yes, default** |
| Price shown before generation | Yes (credits) | Yes | Yes | Yes | Yes | Yes, in credits **and rand** |
| Local currency (ZAR) | No | No | No | No | No | **Yes** |
| Credits that don't expire monthly | No | Partial (Max rollover 1 month) | No | Unclear | No | **Yes (packs)** |
| Auto-refund on failed jobs | Unclear | Unclear | Unclear | Unclear | Unclear | **Yes, by design** |
| Timeline editor | Limited | Yes | Limited | Limited | Limited | No (automated assembly only) |
| Character consistency | Yes | Yes | Yes | Yes | Yes | Later (reference images in MVP) |
| Voice / audio | Some | Yes | Some | Some | Yes | Basic TTS in MVP |

## 4. Where we can differentiate (reasoned)

1. **Automatic routing with explanation.** Competitors make the user learn model names. We say "we used X because you asked for 1080p with dialogue; it costs R24". This matches the approved decision and serves beginners and businesses.
2. **Rand pricing, packs, no expiry, auto-refunds.** Concrete trust advantages competitors don't offer, and cheap to build.
3. **Draft → final workflow** by default, cutting waste.
4. **Business-ready licensing clarity**: only enable models with verified commercial terms and say so in the UI. OpenArt and Krea restrict commercial use on lower plans; we can make commercial use standard on paid credits (subject to provider terms; see PROVIDER_COMPARISON.md section 5).

## 5. Where we cannot compete (yet)

- **Price on flagship models for heavy users.** Higgsfield's effective Kling 3.0 price (~$0.37 / 5 s) is below our fal list cost (~$0.70). Volume deals are post-MVP.
- **Model exclusivity.** Runway/Kling have first access to their own models.
- **Breadth.** Competitors list 20-50 models; we launch with a handful that pass real tests.

## 6. Threats

- Competitors lowering prices through promotions (Runway ran a 20% Kling 4 promotion through Nov 2026).
- Provider (fal, Runway) launching consumer studios themselves.
- Platform risk: social networks adding built-in AI video (TikTok/YouTube) for free.

## Sources
- [Higgsfield pricing review, PC Tech Magazine (Dec 2026)](https://pctechmag.com/2026/12/higgsfield-ai-pricing-in-2026-what-a-video-clip-really-costs/)
- [Runway pricing](https://runway.com/pricing)
- [Krea pricing](https://www.krea.ai/pricing.md)
- [OpenArt pricing](https://openart.ai/pricing)
- [Magnific (Freepik) plans and pricing docs](https://www.magnific.com/ai/docs/plans-and-pricing)
- [Runway API pricing (promo note)](https://docs.dev.runwayml.com/guides/pricing/)
