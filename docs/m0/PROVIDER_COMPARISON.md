# PROVIDER_COMPARISON.md

M0 deliverable 5 of 14. Prepared 15 December 2026. Evidence = provider pages fetched on 14-15 Dec 2026 unless stated. **No API calls were made and no money was spent**; quality statements come from published material and are marked as such. Real quality comparisons happen in M4/M5 under a capped test budget.

## 1. Providers investigated

| Provider | What it is | Role we propose | Why |
|---|---|---|---|
| **fal.ai** | Multi-model gateway (image, video, audio, 3D) with async queue, webhooks, CDN | **Primary gateway (M4-M5)** | One integration covers most leading models (Kling, Veo 3.1, Wan 3, Seedance, MiniMax, LTX, FLUX.2, Nano Banana, Seedream, ElevenLabs TTS). Signed webhooks. Pay per output. |
| **Runway API** | Runway's own models (Gen-4.5, Gen-4 Turbo, Aleph 2) **plus resold third-party models** (Kling, Veo, Wan, Seedance, Grok Imagine, Hailuo, Gemini Omni) | Secondary video gateway, **only if a capped test confirms price/quality gains** | Some models cheaper than fal (e.g. Seedance 2.5 720p). Exclusive Gen-4.5. |
| **ElevenLabs** | TTS, STT, sound effects, music, dubbing | **Direct audio provider (M6)** | Cheaper direct than via fal; clearest commercial licence on paid plans. |
| Google (Gemini API / Vertex: Veo 3.1, Veo 3.1 Lite, Nano Banana) | First-party Google models | Watch list | Veo 3.1 Lite ($0.05/s 720p per Aug 2026 report) is very cheap; check availability via fal/Runway first before adding a fourth integration. |
| Black Forest Labs (FLUX API) | First-party FLUX | Not needed in MVP | FLUX.2 available on fal; BFL terms grant BFL a licence to use inputs/outputs for training (see 5). |
| OpenAI (GPT Image) | Image | Via fal if needed | Sora 2 API was shut down 24 Sept 2026 (reported), so not a video option. |

## 2. fal.ai: verified facts

| Item | Finding | Status |
|---|---|---|
| Billing | Pay per output (per second of video, per image/megapixel, per 1K characters). Prepaid credits expire 365 days after purchase. Requests rejected when balance drops below lock threshold. | Verified (fal FAQ, pricing page) |
| Concurrency | New accounts: **2 concurrent requests**, rising automatically with purchases up to 40; more via sales. Extra requests queue. | Verified (FAQ). Important: 2 concurrent is fine for dev, **too low for launch** → budget a credit purchase to raise it. |
| Webhooks | ED25519 signatures, JWKS at `rest.fal.ai/.well-known/jwks.json`, ±300 s timestamp window, up to 31 retries, same `request_id` may arrive more than once. | Verified (webhook docs) → matches our idempotency requirement. |
| Media retention | Outputs on fal CDN ≥ 7 days by default; configurable per request. | Verified. We copy to R2 immediately. |
| Output IP | fal **does not grant IP rights** in outputs and gives no non-infringement warranty. Clients may build a product for end users but must not expose fal's API directly, must have end-user terms at least as protective, and are liable for end users. | Verified (API Services terms). Requires our own Terms of Use. |
| Training on our data | fal says it won't train on client content **except models labelled "Pending Enterprise Ready"**. | Verified. Router should prefer non-"pending" models for business users. |
| MCP | Official hosted MCP (`mcp.fal.ai/mcp-relay`) with search, schema, pricing, run/submit/cancel tools. Runs bill normal rates. | Verified (docs). Not live-tested (needs Devan's fal login). |

## 3. Runway API: verified facts

- **$0.01 per credit**, bought per project in the developer portal; tax may apply. Rate-limit tiers on a separate page (not reviewed).
- Own models: Gen-4.5 12 cr/s ($0.12/s), Gen-4 Turbo 5 cr/s ($0.05/s), Aleph 2 28 cr/s, Act-Two 5 cr/s.
- Resold: Veo 3.1 $0.40/s with audio ($0.20 without), Veo 3.1 Fast $0.15/$0.10, Kling 3.0 Standard $0.09 / $0.13 with audio, Wan 3 $0.05/$0.10/$0.20 (480/720/1080p), Seedance 2.5 $0.20/$0.30/$0.68 (480/720/1080p, 80-credit minimum), Grok Imagine 1.5 Lite $0.02/$0.03/$0.14.
- **Observation:** for Veo and Wan, Runway and fal prices are the same; for Seedance 2.5 720p Runway ($0.30/s) is well below fal (~$0.47/s per fal's own article). For Kling 3.0, Runway's Standard tier ($0.09/s) is below fal's Kling v3 Pro ($0.14/s) but these may be different quality tiers. **Needs a like-for-like test.**

## 4. ElevenLabs: verified facts

- API: TTS Flash/Turbo **$0.04/1K chars**, Multilingual v2 and v3 **$0.08/1K**; STT (Scribe) $0.20/hour; Sound effects $0.12/min; Music $0.15/min; Dubbing $0.33-2.20/min.
- Plans: Starter $6, Creator $22, Pro $99, Scale $299, Business $990/month.
- Via fal: Multilingual v2 / v3 $0.10/1K, Turbo v2.5 $0.05/1K, SFX $0.002/s.
- **Commercial use:** paid plans include a commercial licence; Free plan does not and requires attribution; Beta features can't be used commercially. The help page doesn't state API specifics. **Commercial status of ElevenLabs output bought via fal: unverified.**
- Voice cloning: price not listed on API page; spec requires consent safeguards → out of MVP.

## 5. Commercial licensing summary

| Source | Commercial use of outputs by our users | Status / action |
|---|---|---|
| fal (all models) | Allowed to build an end-user product; fal grants no IP and no warranty. Underlying model licences not addressed. | Verified fal terms. **Action:** before enabling each model, read the model's licence on its fal page. |
| FLUX "[dev]" weights (e.g. FLUX.1 [dev]) | Released under a **non-commercial licence** for the weights. | **Do not route to "[dev]" models** unless fal confirms commercial terms. Use FLUX.2 [pro] / schnell / other commercial endpoints. |
| BFL FLUX API (direct) | Licence limited to operating our app; BFL gets perpetual licence to inputs and outputs including for training. | Avoid direct BFL for privacy-sensitive business users. |
| Veo (Google) | Outputs carry invisible SynthID watermark (per fal article). | Disclose in terms; fine for most uses. |
| ElevenLabs | Commercial on paid plans. | Use a paid plan (Starter $6+) when going direct. |
| Runway API | Not reviewed in M0. | **Unverified** → read Runway API terms before integrating. |

## 6. Recommendation

1. **fal.ai as the single gateway for M4 (images) and M5 (video)**, because it minimises integration work and gives the router many models behind one adapter, with verified signed webhooks.
2. **ElevenLabs direct for audio in M6**, because it is ~20-50% cheaper than via fal and its commercial licence is clear on paid plans.
3. **Runway as an optional second video adapter after M5**, justified only if a capped A/B test (≤ US$5) shows Seedance/Kling quality-per-rand is better there. The adapter interface makes this a contained change.
4. Raise fal concurrency before launch (it grows with credit purchases); include this in launch budget.

> Decision for Devan (D-3): approve fal as primary gateway and ElevenLabs direct for audio, with Runway deferred.

## Sources
- [fal pricing](https://fal.ai/pricing) · [fal FAQ](https://fal.ai/docs/model-apis/faq) · [fal webhooks](https://fal.ai/docs/documentation/model-apis/inference/webhooks) · [fal API Services terms](https://fal.ai/legal/api-services) · [fal MCP docs](https://fal.ai/docs/documentation/model-apis/mcp)
- [fal video model guide (updated Sep 2026)](https://fal.ai/learn/tools/ai-video-generators) · [fal image model guide (Mar 2026)](https://fal.ai/learn/tools/ai-image-generators)
- [Runway API pricing](https://docs.dev.runwayml.com/guides/pricing/)
- [ElevenLabs API pricing](https://elevenlabs.io/pricing/api) · [ElevenLabs commercial use](https://elevenlabs.io/docs/help-center/legal/can-i-publish-the-content-i-generate-on-the-platform)
- [BFL FLUX API terms](https://bfl.ai/legal/flux-api-service-terms) · [FLUX [dev] non-commercial licence](https://bfl.ai/legal/non-commercial-license-terms)
- [invideo video pricing table (Aug 2026)](https://invideo.io/blog/ai-video-model-pricing)
