---
name: "daily-dharma-divya-status"
description: >-
  Use when building a Daily Dharma Divya Status (AI photo transformation "me with
  Bhagwan") UI video ad in After Effects from a script, reference/selfie/output
  images, and optional VO. Triggered by #DD-DIVYA-STATUS.
---

# Daily Dharma — Divya Status AI Photo Transform Skill

**Tag:** `#DD-DIVYA-STATUS`  
Master index: `daily-dharma-videos` (`#DD-DIVYA-STATUS`)

Follow this workflow whenever a script showcases turning the user's selfie into a personalized **Divya Status** scene *with* a deity (e.g., kneeling before Maa Parvati, standing beside Shiv Ji/Hanuman Ji), rather than framing a bottom name/photo ribbon around a poster (`#DD-STATUS`).

---

## 1. Hard Rules (Never Violate)
1. **Unobstructed Final Output (`#DD-DIVYA-STATUS` Signature):** Never place the large orange/cream bottom photo+name ribbon over a generated Divya Status output photo, because the user's face and body are already inside the deity artwork. Keep status toast badges compact near the bottom edge (`y ≈ 1595`) or hidden during WhatsApp Status playback.
2. **Clean Face & Crown Visibility:** Never place bright stroke halos/rings across the deity's crown or the devotee's face in the WhatsApp Status player.
3. **Zero Spoken Captions & Unapproved Trial Cards:** Render only native app & OS chrome (`"Select this template →"`, `"Add a photo"`, `"Generating your Divya photo..."`, `"Share on WhatsApp"`, `"My status"`).
4. **3-Asset Structure (`1080×1920`, `SAR=1`):**
   - **Reference template** (e.g. devotee being blessed by deity)
   - **User selfie upload** (matching persona portrait)
   - **Personalized AI blessing output** (same user transformed inside the deity scene)

---

## 2. Step-by-Step Execution Pipeline

### Step 1 — Prep Audio & 3 Divya Assets
1. If VO is provided, probe (`ffprobe`), normalize (`-14 LUFS`), and align word timestamps (`faster-whisper`). If VO is pending, parameterize `UI_START` cleanly with a `[GUIDE] PARA_1_LIVE_SCENES_GO_HERE` layer.
2. Normalize all 3 source images via `ffmpeg` (`scale=1080:1920:force_original_aspect_ratio=increase,crop=1080:1920,setsar=1`) to `SAR=1` PNGs.
3. Prepare a matching devotional audio track.

### Step 2 — Divya Status Animation Flow (`1080×1920`, `30 fps`, `C_WARM_BG`)
1. **Home Entry (`0.00 -> 0.96s`):** App Home screen → highlight & tap `Set Status` → slide left.
2. **Template Preview (`0.62 -> 1.98s`):** `"Divya Status"` header (`C_WARM_BG`), `940×1340` reference card at `[540, 1005]` with Saffron side glow + AI pill + **`"Select this template →"`** tap (`[540, 1790]`).
3. **`Add a photo` + Upload Selfie (`1.88 -> 3.70s`):**
   - Reference card shrinks smoothly to top slot (`[540, 600]`, `520×670`).
   - Dashed `"Add your photo"` empty slot (`[540, 1325]`) fades in → bottom sheet `"Add a photo"` (`Take / Choose Photo`) slides up & taps → Selfie (`520×670`) pops cleanly into `[540, 1325]` with white pencil edit badge → **`"Create"`** button taps.
4. **AI Generating Shimmer (`3.62 -> 5.48s`):** Live Gaussian-blurred blend of reference + selfie, warm frost tint, twinkling 4-point white sparkles, white track + orange progress bar (`[130, 1545]`), and **`"Generating your Divya photo..."`**.
5. **Transformed Blessing Reveal & WhatsApp Share (`5.38 -> 8.00s`):** Smooth reveal of transformed output + bottom-edge green badge (`y=1595`, `"Divya Status Ready"`) + `Share on WhatsApp` → dark WhatsApp Share sheet (`My status` + green Send FAB → `"Posted to WhatsApp Status!"`).
6. **WhatsApp Status Player (`02_WA_Status_Player`):** Full-screen unobstructed transformed output with gentle scale drift (`94% -> 97.5%`), top progress bar, header equalizer bars, and rising `Viewed by` count.
7. **Downstream Outcome UI + CTA + Outro:** Optional script-matched metrics UI (using `Source Text` expressions) → CTA (`Download Now` or Play Store `Install -> Installing...`) → Brand Outro.

### Step 3 — Additive AE Build & Visual QA Gate
- Use `reuseOrImport()` and an isolated comp folder; save separately after verifying.
- Render keyframe PNGs across Template → Photo Sheet → Generating → Blessing Reveal → WA Status → Outcome UI and inspect the tiled contact sheet via `read_file`.
