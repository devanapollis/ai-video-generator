# UI_WIREFRAMES.md

M0 deliverable 11 of 14. Prepared 15 December 2026. Low-fidelity wireframes (ASCII) for the MVP. Visual direction (spec): premium, modern, **dark by default**, uncluttered, preview-first, no overwhelming model settings. Automatic model choice is the default (approved), so **there is no model picker** in the main flows; the chosen model is shown as an explanation after routing.

Design system proposal (M1): Tailwind + an accessible headless component library (Radix-based shadcn/ui), 8-pt spacing, one accent colour, WCAG AA contrast in dark and light.

---

## 1. App shell (desktop ≥ 1024 px)

```
┌───────────────┬───────────────────────────────────────────────────────────────┐
│  ◆ BrandName  │  Search projects…                     [ 1,240 cr ≈ R124 ] (👤) │
│               ├───────────────────────────────────────────────────────────────┤
│  ⌂ Home       │                                                               │
│  ▣ Image      │                    (page content)                             │
│  ▶ Video      │                                                               │
│  ♪ Audio      │                                                               │
│  🎬 Filmmaker  │  ← "Coming soon" badge until M7                               │
│  ✂ Assemble   │  ← automated assembly (replaces timeline editor for MVP)      │
│  ⚡ Content    │  ← Content Factory presets (M7)                               │
│  ─────────    │                                                               │
│  📁 Projects   │                                                               │
│  🎨 Brand Kit  │  ← M7                                                         │
│  💳 Billing    │                                                               │
│  ⚙ Settings   │                                                               │
└───────────────┴───────────────────────────────────────────────────────────────┘
```
Tablet: sidebar collapses to icons. Mobile: bottom tab bar (Home, Create, Projects, Wallet, Me); "Create" opens a sheet with Image / Video / Audio.

## 2. Dashboard (Home)

```
Welcome back, Thandi                                        [ + New project ]

┌ Credit balance ───────────┐ ┌ This month ─────────────────────────────────┐
│ 1,240 credits  ≈ R124.00  │ │ 38 images · 12 videos · 3 voiceovers         │
│ [ Top up ]                │ │ Spent 2,310 cr  ▁▃▅▂▇  (usage sparkline)     │
└───────────────────────────┘ └─────────────────────────────────────────────┘

Start something
┌──────────────┐ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
│ Product promo│ │ TikTok clip  │ │ Photo → video│ │ Voiceover    │
│ from a photo │ │ 9:16 + music │ │              │ │              │
└──────────────┘ └──────────────┘ └──────────────┘ └──────────────┘

Recent projects                                              View all →
[thumb] Summer sale ad · 2h ago   [thumb] Cafe reels · yesterday   [thumb] …

Recent generations
[img][img][vid ▶][img][vid ▶ processing 40%][img]
```

## 3. Video Studio (core flow)

```
┌ Prompt ─────────────────────────────────────────────┐ ┌ Preview ────────────────────┐
│ A barista pours latte art in slow motion, warm      │ │                             │
│ morning light, close-up                             │ │      (last result /         │
│                                       [✨ Enhance]  │ │       empty state art)      │
├─────────────────────────────────────────────────────┤ │                             │
│ Start image (optional)  [ + Upload ] [ From library]│ │                             │
├─────────────────────────────────────────────────────┤ │  ▶ 0:05   ⤓ Download  ⋯     │
│ Shape   (●9:16) (○16:9) (○1:1)                      │ └─────────────────────────────┘
│ Length  (●5 s) (○8 s) (○10 s)                       │
│ Sound   [ ] Generate audio                          │  Chosen for you:
│ Quality (○Quick draft) (●Standard) (○Best)          │  "Realistic motion at 720p,
├─────────────────────────────────────────────────────┤   good value. Audio off."
│ Estimated cost: 167 credits (R16.70)                │  (ⓘ why this model?)
│ Balance after: 1,073 credits                        │
│                 [  Generate  ]                      │
└─────────────────────────────────────────────────────┘

History (this project)
[▶ 0:05 ✓] [▶ 0:05 ✓] [▶ processing ███░░ 60% · ~40 s] [✕ failed · credits returned]
```
Behaviour:
- Cost updates live as options change; Generate disabled when balance is insufficient (shows "Top up").
- "Quick draft" shows a lower price and a "Make final version" button on the result.
- Failed jobs display "credits returned" explicitly.
- "ⓘ why this model?" opens a small panel with the router's reason; no model dropdown in MVP.

Mobile: prompt on top, options in a collapsible "Settings" row, sticky bottom bar with cost + Generate; preview appears above history after the first result.

## 4. Image Studio
Same layout as Video Studio with: number of images (1-4), aspect ratio, style chips (Photo, Illustration, 3D, Text/poster), reference images (up to N), "Edit" tab (upload + instruction), "Upscale" action on results. Results grid 2×2 with per-image actions: Download, Use as video start frame, Variation, Upscale.

## 5. Audio Studio (MVP: voiceover)
```
Script ┌──────────────────────────────────────────────┐   Voice  [ Lerato (warm, en-ZA) ▾ ] ▶ sample
       │ Welcome to our summer sale…                  │   Language [ English ▾ ]
       └──────────────────────────────────────────────┘   Speed  ──●──
       312 characters · Estimated 8 credits (R0.80)          [ Generate voiceover ]
Results: [▶ 0:21 ✓ ⤓]  [▶ 0:20 ✓ ⤓]
```

## 6. Assemble (automated, replaces timeline for MVP)
```
Pick clips (drag to reorder)        Add                       Output
[▶ clip1][▶ clip2][▶ clip3] [+]     Voiceover [ select ▾ ]     Format (●9:16) (○16:9)
                                    Music     [ select ▾ ]     Captions [✓] auto from voiceover
                                    Transition (●Cut)(○Fade)   Trim: per clip start/end sliders
Estimated cost: 20 credits (R2.00)                             [ Build video ]
```
No timeline. Per-clip trim sliders only (approved scope).

## 7. Projects library
Grid of project cards (cover, title, type, updated) with filter chips (All, Image, Video, Audio), search, and sort. Project page = asset grid + generation history + "New generation in this project".

## 8. Billing / Wallet
```
Balance 1,240 credits (≈ R124.00)
Top up:  ( R50 → 500 cr )  ( R150 → 1,550 cr )  ( R400 → 4,200 cr ★ )  ( R1,000 → 11,000 cr )
Pay with: card / instant EFT (Paystack or PayFast: decision D-4)
History: date · description · +/- credits · balance  (exportable CSV)
Pending: "Video · Wan 3.0 · reserved 167 cr"
```
Pack sizes and bonuses are illustrative.

## 9. Auth screens
Sign up (email + password, or Google), verify email (required before spending), log in, forgot password. Short value message on the left (desktop), form on the right; single column on mobile.

## 10. States to design in M1
Empty states (no projects, no credits), loading/progress (queued → processing with ETA), errors (provider down: "We've paused this model; your credits are safe"), insufficient credits, moderation rejection (clear, non-accusatory copy), offline.

## 11. Accessibility checklist
Keyboard navigable, visible focus, labels on all inputs, captions on demo videos, reduced-motion respect, colour not the only signal (status icons + text), 44 px touch targets.
