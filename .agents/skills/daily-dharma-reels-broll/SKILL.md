---
name: "daily-dharma-reels-broll"
description: >-
  Use when building Daily Dharma performance promo ads combining Instagram
  Reels / live or AI B-Roll hooks (e.g. Struggle-to-Ease, Empty Spaces snipped
  clips, or Premiere Pro batch timelines) with Google Play Store Install-to-Installing
  CTAs. Triggered by #DD-REELS-BROLL.
---

# Daily Dharma — Hook, Live/AI B-Roll & Play Store Promo Skill

**Tag:** `#DD-REELS-BROLL`  
Master index: `daily-dharma-videos` (`#DD-REELS-BROLL`)

Follow this workflow whenever a campaign pairs **viral Reels hooks or live/AI lifestyle B-roll (`Para 1`)** with **Daily Dharma UI transformation & Google Play Store install conversion**.

---

## 1. Hard Rules (Never Violate)
1. **Multiple Visual Cuts on Long Hooks / B-Roll:** Never hold a single static shot across a multi-clause opening paragraph. Snip raw footage cleanly into 4–6 punchy `1.4s–2.2s` rhythmic cuts (`ffmpeg` H.264 `1080×1920`, `30 fps`, muted `-an` when covered by VO) synced directly to `faster-whisper` word timestamps.
2. **Modular `UI_START` Slot When Footage/VO Arrives Later:** If Paragraph 1 VO or B-roll isn't supplied yet, insert a disabled guide layer `[GUIDE] PARA_1_LIVE_SCENES_GO_HERE` from `0.00 -> UI_START` so downstream UI precomps, audio beds, and outro slide intact.
3. **Full-Screen Fidelity & Zero Speech Captions:** Both B-roll hooks and Reels swipes fill `1080×1920` cleanly (`setparams=colorspace=unknown:...` before FFmpeg concat). Keep B-roll shots free of floating subtitles or graphic cards.
4. **Google Play Store `Install → Installing...` CTA:**
   - Place the clean dark Google Play Store screenshot (`1080×1920`, `SAR=1`) with an exact-color (`#121212`) cover mask over the static button slot (`x=540, y=642.5`).
   - Animate the **`#A8C7FA` pill (`1005×118`, `r=59`)**: crisp `Install` → tap press scale (`100% -> 95% -> 100%`) + touch tap ripple (`-13 dB` click) → morph cleanly into dark pill (`#282A2F`) with spinning arc (`0° -> 1440°`), horizontal progress fill (`6% -> 86%`), and **`"Installing..."`**.
   - End seamlessly into the brand Outro (`3.30s`).

---

## 2. Two Execution Modes

### Mode A — Hybrid After Effects Comp (Problem Hook + UI + Outcomes + Play Store CTA)
1. **Para 1 (`0.00 -> UI_START`):** Either snipped multi-shot B-roll (`ffmpeg` word-synced clips with `0.15s` dissolves) **or** `[GUIDE]` slot if VO pending.
2. **In-App & Social Beat:** Execute paired vertical flow (`#DD-STATUS` or `#DD-DIVYA-STATUS`) synced tightly to Para 2 VO.
3. **Transformation Metrics Dashboard (optional when outcome scripted):** Dark navy metric card (`Focus`, `Decision Clarity`, `Monthly Earnings & Savings`) animated via AE `Source Text` expressions.
4. **CTA & Outro:** Animated Google Play `Install → Installing...` (`~5–7s`) + Brand Outro (`3.30s`).

### Mode B — Premiere Pro XML Batch Pipeline
- `V1` clips (`1080×1920`, `30 fps`, `-crf 14`): IG Reels swipe + Struggle→Ease B-roll + App upload/output + `0.65s` montage.
- `V2` transparent `qtrle` `argb` overlays + `A1` VO (`-14 LUFS`) + `A2` music (`-21 dB`) + `A3–A4` SFX → export FCP XML v4 + `.mp4` preview + `storyboard.jpg`.
