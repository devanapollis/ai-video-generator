# MODEL_ROUTING_DESIGN.md

M0 deliverable 7 of 14. Prepared 15 December 2026. Implements approved decision: **automatic model selection is the default; quality and task fit first, cost second; never just the cheapest.**

## 1. Goals

1. Pick the most suitable enabled model for each request, with a plain-language reason.
2. Respect hard requirements (task type, resolution, duration, audio, references, aspect ratio, commercial licence).
3. Within models that meet the quality bar, prefer lower cost and better reliability.
4. Fail over automatically when a provider is down or a job fails for provider reasons.
5. Be data-driven and replaceable: new models are added as registry rows plus a capability profile, not code changes.

## 2. Inputs

**From the request (after normalisation)**

| Field | Example | Source |
|---|---|---|
| task | `text_to_video`, `image_to_video`, `text_to_image`, `image_edit`, `tts` | UI mode |
| quality_tier | `draft`, `standard`, `premium` | UI ("Quick draft / Standard / Best quality"), default `standard` |
| resolution | 720p | UI preset or default per tier |
| duration_s | 5 | UI |
| aspect_ratio | 9:16 | UI |
| needs_audio | true (dialogue/ambient) | UI toggle or detected from prompt ("says", "dialogue") |
| reference_images | 0-n asset IDs | upload |
| start/end frames | asset IDs | UI |
| content_signals | `text_in_image`, `people`, `product`, `stylised`, `photoreal`, `camera_motion` | Prompt analysis (rules first, cheap LLM classifier later) |
| user_context | business account, budget cap per job | profile |

**From the model registry** (`models` table + `model_capabilities` JSON)
- supported tasks, resolutions, durations, aspect ratios, max reference images, audio support, start/end frame support
- pricing configuration (versioned)
- licence flags: `commercial_ok`, `trains_on_inputs` (e.g. fal "Pending Enterprise Ready"), `watermark`
- quality scores per content signal (0-100), from our own evaluation set (see section 6)
- `enabled`, `tier_allowed` (`draft/standard/premium`)

**From live health stats** (`model_health` rolling 24 h / 7 d)
- success rate, median and p95 latency, provider error rate, last outage

## 3. Algorithm (three stages)

### Stage 1: Hard filter (eligibility)
Drop any model that:
- is disabled, or not end-to-end tested (spec: nothing advertised until real tests pass);
- doesn't support the task, resolution, duration, aspect ratio, audio, reference count or frame controls;
- isn't `commercial_ok` (always required for paid output);
- has `trains_on_inputs = true` when the user is a business account (configurable);
- is in a circuit-broken state (provider error rate > 30% over last 20 jobs, or explicit outage flag);
- has estimated cost above the user's per-job cap (if set) or above the tier ceiling.

If nothing remains: return a clear error with the nearest alternative ("1080p with audio isn't available right now; 720p with audio is").

### Stage 2: Quality gate
For each eligible model compute **quality score Q** (0-100):

```
Q = weighted average of model.quality[signal] for the request's content_signals
    (fallback to model.quality.general)
```

Keep models with `Q ≥ tier_threshold` where thresholds are e.g. draft 40, standard 65, premium 80, **and** `Q ≥ best_Q − tier_band` (standard band 15, premium band 7).
This is the rule that stops "cheapest wins": a model must be close to the best available for this kind of request.

### Stage 3: Rank by value
For the remaining models:

```
score = wQ·Qnorm + wC·(1 − Cnorm) + wR·Rnorm + wL·(1 − Lnorm)
```
- Qnorm: quality normalised within the shortlist
- Cnorm: estimated credits normalised (cheapest = 0)
- Rnorm: success rate (7 d)
- Lnorm: p95 latency
- Weights per tier (config):
  - draft: Q 0.25, C 0.50, R 0.15, L 0.10
  - standard: Q 0.45, C 0.30, R 0.15, L 0.10
  - premium: Q 0.70, C 0.10, R 0.15, L 0.05

Return the top model, plus the next two as fallbacks, plus a **reason string** built from the deciding factors, e.g. "Chosen for realistic people and native audio at 720p. Cheaper option was skipped because it doesn't support audio."

### Failover
- Provider-side failure before output (5xx, timeout, capacity): release credits, re-route to fallback #1 **only if its estimated cost ≤ original reservation** (otherwise ask the user). Max 1 automatic retry.
- Moderation rejection by provider: no failover (avoid hunting for a model that allows blocked content). Release credits per refund policy.

## 4. Draft-to-final flow
- "Quick draft" routes with `draft` weights (cheap, fast models: e.g. MiniMax H3 Turbo, Grok Imagine Lite, FLUX schnell).
- "Make final" re-runs the same prompt/settings at `standard` or `premium`, optionally using the draft's frame as an image-to-video start frame for continuity.

## 5. Interfaces

```ts
type RouteRequest = { task; tier; resolution; durationS; aspectRatio; needsAudio;
  referenceCount; frames; contentSignals: string[]; userContext };
type RouteDecision = { modelId; providerId; estimatedCredits; reason: string;
  fallbacks: { modelId; estimatedCredits }[]; debug: ScoreBreakdown[] };
function route(req: RouteRequest, registry: ModelRegistry, health: HealthStats): RouteDecision;
```
- Pure function: easy to unit-test with fixture registries (deterministic).
- Every decision is stored in `routing_decisions` (job_id, inputs hash, candidates, scores, chosen) for audit and tuning.
- Config (weights, thresholds) stored in a `routing_config` table with versions; changes don't need a deploy.

## 6. Where quality scores come from (the real work)

Provider marketing is not a quality score. Proposal:
1. **Evaluation set**: ~30 prompts covering the content signals (people, product, text, stylised, motion, dialogue), for images and video.
2. Run each enabled model once per prompt at 720p / 5 s within a **capped budget** (estimate: 30 prompts × 4 video models × ~$0.50 ≈ $60, so do it in stages: 10 prompts per model first ≈ $20; needs Devan's approval).
3. Devan (and/or ChatGPT reviewer) rate outputs 1-5 blind; convert to 0-100 per signal.
4. Ongoing signal: regeneration rate, downloads, thumbs up/down per job adjust scores slowly (bounded, so a few users can't swing it).

Until scores exist, the router uses provisional scores from published comparisons and **is labelled "provisional" in admin views.**

## 7. Testing requirements
- Unit: filter correctness for every capability; "never cheapest-only" test (a cheap low-quality model must lose in `standard` when a better one is within budget); deterministic tie-breaks.
- Property tests: routing never returns a disabled or non-commercial model.
- Integration: failover path with a mocked failing adapter (**clearly labelled as a mock**) plus one real capped test per provider.

## 8. Extensibility
- New model = registry row + capability JSON + pricing JSON + adapter mapping + evaluation run. No router code change.
- Later: per-user preferences, "advanced mode" manual override (approved as not required initially), and an LLM planner for multi-shot AI Filmmaker requests that calls `route()` per shot.

## 9. Trade-off for Devan
**Rule-based scoring (recommended) vs LLM-decides-the-model.** An LLM router is flexible but non-deterministic, harder to test, adds cost per request, and can be prompt-injected by user prompts. Rule-based scoring with an optional LLM *classifier* for content signals keeps decisions testable and explainable.
