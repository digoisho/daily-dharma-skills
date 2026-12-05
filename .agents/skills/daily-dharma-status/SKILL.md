---
name: "daily-dharma-status"
description: >-
  Use when building a Daily Dharma Personalized or Mantra Status UI video ad in
  After Effects (Status_Template photo-and-name ribbon, WhatsApp/Facebook Status
  player, optional Rashifal outcome metrics, conditional Play Store/Download CTA).
  Triggered by #DD-STATUS. For AI "me with Bhagwan" Divya Status transforms, use
  #DD-DIVYA-STATUS instead.
---

# Daily Dharma — Personalized / Mantra Status UI Production Skill

**Tag:** `#DD-STATUS` *(for AI photo transform "me with Bhagwan", use `#DD-DIVYA-STATUS`)*  
Master index: `daily-dharma-videos` (`#DD-STATUS`)

Follow this workflow whenever a script features a personalized **Mantra / Deity Status card with user photo & name ribbon** (`Status_Template`).

---

## 1. Hard Rules (Never Violate)
1. **UI Animation Only — Zero Captions:** Focus strictly on crisp app and social UI animation. Do not overlay spoken subtitles or narrative text boxes over the UI.
2. **VO Timing (`UI_START` Modularity):** Probe VO (`ffprobe`), normalize (`-14 LUFS`), and align keyframes to `faster-whisper` word timestamps. When VO is not yet supplied, keep a disabled `[GUIDE] PARA_1_LIVE_SCENES_GO_HERE` slot from `0.00 -> UI_START` so precomps shift cleanly later.
3. **No Unapproved Pricing / Trial Cards:** Never add `"₹1 trial"` or discount banners unless explicitly instructed.
4. **Expression-Driven Counters:** Always animate outcome/metric counters (`24% -> 100%`, `₹` amounts, view counts) using After Effects `Source Text` expressions so builds remain fast and overlap-free.

---

## 2. Step-by-Step Execution Pipeline

### Step 1 — Inspect VO, Deity Poster & Audio
1. Prepare a clean `1080×1920` `SAR=1` deity mantra poster (e.g., `ॐ नमः शिवाय`, `ॐ हं हनुमते नमः`, `ॐ दुं दुर्गायै नमः`) leaving clear breathing room at the bottom for the personalization ribbon.
2. Prepare the matching devotional music bed (ducking cleanly under VO and swelling during status playback).

### Step 2 — Analyze Screen Recording + Script Beats (`1080×1920`, `30 fps`)
- **Opening Context (only if scripted):** Generic status comparison, Rashifal problem hook, or Para 1 live/B-roll clips (or `[GUIDE]` slot when VO pending).
- **In-App Personalization (`Status_Template` Flow):**
  - `Set Status` category chips (`All`, `Today's Special`, `Mantra & Jaap`, etc.) + carousel slide onto hero deity poster (`"By Daily Dharma"` + audio waveform).
  - Tap **`Edit`** -> `Edit Profile` sheet -> upload user photo (`02_sample_uploaded_photo` / persona) + fill User Name & Rashi/Store -> tap **`Save Details`**.
  - Reveal **Lotus-Framed Selfie + Saffron/Cream Bottom Ribbon** on card -> tap **`Share on WhatsApp`** -> dark WhatsApp Share sheet (`My status` + green Send FAB -> `"Posted to WhatsApp Status!"`).
- **Social Playback & Outcome Dashboard (Script-Driven):**
  - **WhatsApp Status (default) or Facebook Story (`#1877F2`):** Full-screen player with top progress bar, lotus personalized banner intact, audio wave bars swelling, and rising `Viewed by` count.
  - **Rashifal / Life-Outcome UI (when scripted):** Dark navy dashboard showing the script's promised shift (e.g., `Financial Flow`, `Focus Consistency`, `Decision Clarity`, `Monthly Income & Savings`) keeping large `%` metrics cleanly clear of status badges.
- **CTA & Outro:** Google Play Store `Install -> Installing...` animation or clean Logo `"Download Now"` card -> Official Brand Outro (`Daily_Dharma_Outro.mp4`).

### Step 3 — Visual QA Gate
Render keyframe PNGs across Home -> Category Chip -> Personalized Card -> Share Sheet -> WA Status -> Outcome UI -> CTA -> Outro, tile via `ffmpeg`, and inspect via `read_file` to confirm zero overlapping pills, clean mantra legibility, and tight alignment.
