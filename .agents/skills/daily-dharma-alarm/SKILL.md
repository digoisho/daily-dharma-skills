---
name: "daily-dharma-alarm"
description: >-
  Use when building a Daily Dharma Divya Alarm UI video ad in After Effects
  from a user-provided script and pre-supplied Voiceover (VO). Enforces pure
  1080x1920 UI animation with zero captions, screen-recording analysis, app
  alarm creation flow, Lock Screen or WhatsApp/Facebook status reaction UI,
  conditional CTA, and official outro. Triggered by #DD-ALARM.
---

# Daily Dharma — Divya Alarm UI Production Skill

**Tag:** `#DD-ALARM`  
Master index: `daily-dharma-videos` (`#DD-ALARM`)

Follow this workflow whenever the user supplies an **Alarm script** (with VO, or modular `[GUIDE]` slot when VO arrives later) or tags **`#DD-ALARM`**.

---

## 1. Hard Rules (Never Violate)
1. **UI Animation Only — Zero Captions:** Never overlay spoken subtitles, karaoke captions, or script quote strings on screen. Show only authentic UI elements.
2. **VO-Driven Timing:** Analyze pre-supplied VO audio first (`ffprobe` + `faster-whisper` word timestamps + `-14 LUFS` normalization) and lock all UI beats strictly to VO cues.
3. **Protect Existing Templates & Comps:** Never overwrite customized master alarm templates; build each variation inside an isolated script folder/comp (`build_<script>.jsx`) via `reuseOrImport()`.
4. **Song Consistency:** Update Reel/YouTube artwork, trending music list row, alarm card title, Lock Screen visual, and background audio bed consistently to the exact deity mantra/bhajan named in the script.

---

## 2. Step-by-Step Execution Pipeline

### Step 1 — Inspect VO & Audio Assets
1. Probe VO duration (`ffprobe`), normalize (`-14 LUFS`), and capture word-level timings via `faster-whisper`.
2. Prepare a clean devotional audio cut matching the script's bhajan/mantra (`Gayatri Mantra`, `Achyutam Keshavam`, `Om Namo Bhagavate Vasudevaya`, etc.).

### Step 2 — Screen Recording + Script Beats (`1080×1920`, `30 fps`)
- **Hook (only if scripted):** Harsh `"Tring-Tring"` alarm screen, Instagram Reel / YouTube bhajan player with elastic heart/like pop, or WhatsApp share card from family.
- **App Setup Flow:**
  1. Home Screen push-in + `Set Alarm` tile pulse & tap.
  2. `Alarm Create` form: Time scroll wheel (`05:30 AM` / `06:00 AM` / script time), Repeat pills (`Daily` / `Everyday`), `Choose Music` tap.
  3. `Choose Music` list: Highlight script's deity track + equalizer bars -> `Save Alarm`.
  4. `All Alarms` list: Enabled toggle card + `"Alarm created successfully"` confirmation toast.
- **Calm Morning / Reaction UI (Script-Driven):**
  - **Default Alarm Calmness:** Full-screen **Lock Screen Devotional Alarm** (`05:30` / blurred deity artwork background, glowing alarm card with mantra title, `Stop` / `Snooze` sliders) as audio swells (`-11 dB`).
  - **If Script Mentions Status Sharing / Listening:** Transition directly to **WhatsApp Status** or **Facebook Status / Story** UI showing the deity visual + calm playback reaction.
- **CTA (only if scripted) & Outro:** Clean app Logo + `"Download Now"` OR Play Store `Install → Installing...` (`#DD-REELS-BROLL`) -> Official Brand Outro (`1080×1920`).

### Step 3 — Build, Mix Audio & Visual QA Gate
- Mix VO (`0 dB`, `-14 LUFS`), Music (`-22 dB` under VO -> `-11 dB` on Lock Screen/Status/Outro), UI clicks (`-15 dB`), and transitions (`-18 dB`).
- Export keyframe PNGs and inspect a tiled contact sheet (`ffmpeg`) covering Hook, Alarm Setup, Music Picker, Lock Screen / Status UI, CTA, and Outro.
