---
name: "daily-dharma-ringtone"
description: >-
  Use when building a Daily Dharma Divya Ringtone UI video ad in After Effects
  from a user-provided script and pre-supplied Voiceover (VO). Enforces pure
  1080x1920 UI animation with zero captions, screen-recording analysis, direct
  Set Ringtone flow without Android permission popups, script-matched call or
  WhatsApp/Facebook status reaction UI, conditional CTA, and official outro.
  Triggered by #DD-RINGTONE.
---

# Daily Dharma — Ringtone UI Production Skill

**Tag:** `#DD-RINGTONE`  
Master index: `daily-dharma-videos` (`#DD-RINGTONE`)

Follow this workflow whenever the user supplies a **Ringtone script** or tags **`#DD-RINGTONE`**.

---

## 1. Hard Rules (Never Violate)
1. **UI Animation Only — Zero Captions:** Never generate spoken subtitles, karaoke lyrics, or floating narrator text overlays over the phone UI.
2. **Pre-Supplied VO Alignment:** Drive every screen transition, tap ripple, ringtone play state, and outro cut from the user's VO word timestamps (`faster-whisper`).
3. **Skip Android OS Permission Popups:** Never recreate raw OS `"Modify system settings"` prompts; transition straight from App Home (`Set Ringtone`) into the `Set Ringtone` screen.
4. **Preserve Master Templates:** Build each script comp inside an isolated script folder/comp via an additive JSX builder.

---

## 2. Step-by-Step Execution Pipeline

### Step 1 — Inspect VO & Audio Assets
1. Measure VO duration (`ffprobe`), normalize loudness (`-14 LUFS`), and run `faster-whisper` word-level transcription.
2. Prepare a clean devotional ringtone excerpt matching the script (`Shri Ram`, `Khatu Shyam`, `Hanuman Chalisa`, etc.).

### Step 2 — Screen Recording + Script Beats (`1080×1920`, `30 fps`)
- **Hook (if scripted):** Harsh `"Tring-Tring"` phone alert or missed-call irritation UI.
- **App Entry:** Home Screen zoom + orange pulse border -> tap `Set Ringtone` -> slide left.
- **Ringtone Discovery & Selection:**
  - Category pills (`All`, `Name Rin...`, `Baba Khat...`, etc.).
  - `Your Name Ringtones` / `Popular Ringtones` row matching the script's deity/name, animated equalizer bars, pause/play state, and sticky mini-player.
  - Tap `Set Ringtone` button -> `Ringtone Set` confirmation state + dark toast **`"Ringtone Successfully Set"`**.
- **Calm / Reaction UI (Script Check):**
  - **Incoming Call / Listening:** Full-screen **Incoming Call Screen** showing caller name, deity artwork, active waveform, and warm glowing backdrop while music swells (`-11 dB`).
  - **Social Status Sharing (if scripted):** Clean **WhatsApp Status** or **Facebook Status** viewer synced to the VO reaction phrase.
- **CTA (only if scripted) & Outro:** Clean Logo + Download CTA (or Play Store `Install → Installing...`) -> Official Brand Outro (`1080×1920`).

### Step 3 — Build, Mix Audio & Visual QA Gate
- Mix VO (`0 dB`), Music (`-22 dB` -> `-11 dB`), UI Clicks (`-15 dB`), and transition whooshes (`-18 dB`).
- Render keyframe PNGs + `ffmpeg` tile contact sheet across Hook -> App Flow -> Set Toast -> Call/Status Reaction -> CTA -> Outro and verify zero overlaps or captions.
