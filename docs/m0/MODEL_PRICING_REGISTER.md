# MODEL_PRICING_REGISTER.md

M0 deliverable 6 of 14. Prepared 15 December 2026. FX: **US$1 = R17.60** (Wise, 15 Dec 2026).

This register is the seed for the `models.pricing_configuration` data in M3. Every row has a status:

- **V** = verified on the provider's own pricing page or docs, fetched 14-15 Dec 2026.
- **V-2** = from the provider's own article/blog (may be older than the pricing page).
- **U** = unverified (third-party source, conflicting sources, or not checked). Must be re-checked before enabling.
- **Nothing here has been tested with a real API call.** Real per-job cost is recorded from provider usage data in M4/M5.

Prices are wholesale cost to us, before margin, VAT and payment fees.

## 1. Video models (cost of one 5-second clip)

| Model | Gateway | Unit price (US$) | 5 s @ 720p (US$) | 5 s (ZAR) | Audio | Status | Notes |
|---|---|---|---|---|---|---|---|
| MiniMax H3 Max Turbo (T2V/I2V) | fal | $0.015/s | $0.075 | R1.32 | ? | V | Cheapest draft tier. Resolution not stated on pricing page. |
| Grok Imagine 1.5 Lite | Runway | 3 cr/s = $0.03/s (720p) | $0.15 | R2.64 | One-pass | V | 1080p is $0.14/s. |
| MiniMax H3 Max (T2V/I2V) | fal | $0.03/s (pricing page) **vs** $0.05 (480p) / $0.08 (768p) / $0.16 (1080p) (fal article) | $0.15-0.40 | R2.64-7.04 | Yes | **U (conflict)** | Two fal pages disagree. Check model page before use. |
| Gen-4 Turbo | Runway | 5 cr/s = $0.05/s | $0.25 | R4.40 | No | V | Runway's own model. |
| Kling 2.5 Turbo Pro (I2V) | fal | $0.07/s | $0.35 | R6.16 | ? | V | Good value image-to-video. |
| LTX-2.5 Fast | fal | $0.09 (720p) / $0.13 (1080p) / $0.30 (4K) per s | $0.45 | R7.92 | Yes | V-2 | Open weights; up to 20 s. |
| Wan 3.0 | fal | $0.05 (480p) / $0.10 (720p) / $0.20 (1080p) per s | $0.50 | R8.80 | Yes | V-2 (same on Runway: V) | 2-30 s. Strong value candidate. |
| Gemini Omni Flash 1.1 | fal | $0.03 (360p) / $0.10 (720p) / $0.15 (1080p) / $0.30 (4K) | $0.50 | R8.80 | Yes | V-2 | Natural-language camera direction. |
| Veo 3.1 Fast (no audio / audio) | fal & Runway | $0.10 / $0.15 per s | $0.50 / $0.75 | R8.80 / R13.20 | Optional | V | SynthID watermark. |
| LTX-2.5 Pro | fal | $0.12 (720p) / $0.17 (1080p) | $0.60 | R10.56 | Yes | V-2 | 6/8/10 s. |
| Gen-4.5 | Runway | 12 cr/s = $0.12/s | $0.60 | R10.56 | ? | V | |
| Kling 3.0 Standard (no audio / audio) | Runway | 9 / 13 cr/s | $0.45 / $0.65 | R7.92 / R11.44 | Optional | V | |
| Kling v3 Pro (T2V/I2V) | fal | $0.14/s | $0.70 | R12.32 | ? | V | Premium tier. |
| Happy Horse 1.1 | fal | $0.14 (720p) / $0.18 (1080p) | $0.70 | R12.32 | Native, lip sync | V-2 | |
| Seedance 2.5 | Runway | $0.20 (480p) / $0.30 (720p) / $0.68 (1080p) per s; 80-credit minimum | $1.50 | R26.40 | Yes | V | |
| Seedance 2.5 | fal | ~$0.22 (480p) / ~$0.47 (720p) | ~$2.37 | ~R41.62 | Yes | V-2 | **Runway ~37% cheaper at 720p.** fal pricing page lists Seedance 2 per token ($0.014/1K tokens). |
| Veo 3.1 (no audio / audio) | fal & Runway | $0.20 / $0.40 per s | $1.00 / $2.00 | R17.60 / R35.20 | Optional | V | Flagship quality; true 4K available. |
| Kling O3 4K | fal | $0.42/s flat | $2.10 | R36.96 | Yes | V-2 | 4K only. |
| Veo 3.1 Lite | Google direct | $0.05 (720p) / $0.08 (1080p) per s | $0.25 | R4.40 | Included | **U** (third-party summary of Google pricing, Aug 2026) | Not seen on fal/Runway pages. Worth checking. |

## 2. Image models (per image, ~1 megapixel unless stated)

| Model | Gateway | Price (US$) | ZAR | Status | Strengths (provider claims) |
|---|---|---|---|---|---|
| FLUX.1 [schnell] | fal | $0.003/MP | R0.05 | V | Very fast drafts. Licence: check (schnell is Apache-2.0 per BFL historically, **U**). |
| Z Image Turbo | fal | $0.005/MP | R0.09 | V | Cheap drafts. |
| FLUX.2 [pro] | fal | $0.03 first MP + $0.015/extra MP (1080p ≈ $0.045) | R0.53 | V-2 | Prompt adherence, multi-reference edit (9 images). |
| Ideogram V3 | fal | $0.03 / $0.06 / $0.09 (Turbo/Balanced/Quality) | R0.53-1.58 | V-2 | Typography/text in images. |
| Nano Banana | fal | $0.0398 | R0.70 | V | Editing. |
| Seedream V4.5 | fal | $0.04 | R0.70 | V-2 | Photorealism, up to 4K. |
| GPT Image 1.5 (medium) | fal | $0.034-0.051 | R0.60-0.90 | V-2 | Prompt following, 3 quality tiers. GPT Image 2 also listed on fal ($1/unit, unit undefined: **U**). |
| Qwen Image Max | fal | $0.075 | R1.32 | V-2 | Text rendering, editing. |
| Nano Banana 2 | fal | $0.06 (512px) / $0.08 (1K) / $0.12 (2K) / $0.16 (4K) | R1.41 (1K) | V | Text, character consistency, 14 reference images. |
| Nano Banana Pro | fal | $0.15 ($0.30 at 4K) | R2.64 | V | Highest-end editing/text. |
| FLUX.1 [dev] | fal | $0.025/MP | R0.44 | V-2 | **Do not enable: non-commercial weights licence.** |

## 3. Audio models

| Model | Gateway | Price (US$) | Example: 60 s voiceover (~900 chars) | Status |
|---|---|---|---|---|
| ElevenLabs Flash / Turbo TTS | ElevenLabs direct | $0.04 / 1K chars | $0.036 (R0.63) | V |
| ElevenLabs Multilingual v2 / v3 TTS | ElevenLabs direct | $0.08 / 1K chars | $0.072 (R1.27) | V |
| ElevenLabs Turbo v2.5 TTS | fal | $0.05 / 1K chars | $0.045 (R0.79) | V |
| ElevenLabs Multilingual v2 / v3 TTS | fal | $0.10 / 1K chars | $0.09 (R1.58) | V |
| MiniMax Speech 2.8 Turbo / HD | fal | $0.06 / $0.10 per 1K chars | $0.054-0.09 | V |
| Gemini 3.1 Flash TTS | fal | $0.05 / 1K chars | $0.045 | V |
| xAI Text to Speech | fal | $0.015 / 1K chars | $0.014 (R0.24) | V | 
| ElevenLabs Sound Effects | direct / fal | $0.12 per min / $0.002 per s | 10 s SFX = $0.02 | V |
| ElevenLabs Music | direct | $0.15 per min | 30 s track = $0.075 (R1.32) | V |
| ACE Step (prompt to audio) | fal | $0.0002 per s | 30 s = $0.006 | V | Licence **U** |
| ElevenLabs Scribe STT | direct | $0.20 per hour | 1 min = $0.003 | V |

## 4. Other costs per job (internal)

| Item | Estimate | Status |
|---|---|---|
| R2 storage of a 5 s 720p clip (~10 MB, **estimate**) for one year | 10 MB × $0.0185/GB-month × 12 ≈ $0.002 | Calculated |
| Prompt enhancement (LLM call) | ~$0.001-0.005 per prompt depending on model | **U** (choose model in M4) |
| Payment fee | Paystack local card 2.9% + R1; PayFast card 3.2% + R2 (excl. VAT) | Third-party summary, **U** |

## 5. Example retail prices (illustration of the cost engine, not final)

Formula: `credits = ceil( (provider_usd × fx × fx_buffer + internal_cost_zar) × margin_multiplier / credit_value_zar )`
With fx = 17.60, fx_buffer = 1.05, margin_multiplier = 1.8 (covers ~45% gross margin, payment fees, failed-job risk), credit_value = R0.10:

| Job | Provider cost | Credits | User pays |
|---|---|---|---|
| 1 image, Seedream 4.5 | R0.70 | 14 | R1.40 |
| 1 image, Nano Banana Pro | R2.64 | 50 | R5.00 |
| 5 s draft video, MiniMax H3 Turbo | R1.32 | 25 | R2.50 |
| 5 s 720p video, Wan 3.0 | R8.80 | 167 | R16.70 |
| 5 s 720p video, Kling v3 Pro | R12.32 | 233 | R23.30 |
| 8 s 1080p with audio, Veo 3.1 | R56.32 | 1,065 | R106.50 |
| 60 s voiceover, ElevenLabs v3 | R1.27 | 24 | R2.40 |

Compare: Higgsfield Plus charges ~US$0.37 (≈R6.50) for 5 s Kling 3.0 720p. Our Kling v3 Pro price (R23.30) is ~3.5× higher; our Wan 3.0 price (R16.70) is still higher. This is why PRODUCT_STRATEGY.md recommends value + transparency positioning rather than "cheapest", and why the margin multiplier is a key decision (D-2).

## 6. Maintenance rule
- Re-verify every enabled model's price monthly and whenever a provider announces changes; store `price_verified_at` per model.
- A model's price change creates a new pricing version row; jobs keep the price version they were estimated with.

## Sources
- [fal pricing](https://fal.ai/pricing) · [fal video guide](https://fal.ai/learn/tools/ai-video-generators) · [fal image guide](https://fal.ai/learn/tools/ai-image-generators)
- [Runway API pricing](https://docs.dev.runwayml.com/guides/pricing/) · [ElevenLabs API pricing](https://elevenlabs.io/pricing/api)
- [invideo video price table (Aug 2026)](https://invideo.io/blog/ai-video-model-pricing) · [invideo image price table (Aug 2026)](https://invideo.io/blog/ai-image-model-pricing/)
- [Cloudflare R2 pricing](https://developers.cloudflare.com/r2/pricing/) · [Paystack vs PayFast fees (Nov 2026)](https://mctaba.com/learn/payments/south-africa/gateways/payfast-vs-paystack)
- [Wise USD/ZAR](https://wise.com/gb/currency-converter/usd-to-zar-rate/history)
