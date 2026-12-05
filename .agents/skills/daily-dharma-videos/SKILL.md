---
name: "daily-dharma-videos"
description: >-
  Master router skill for all 6 Daily Dharma video ad types in After Effects
  and Premiere Pro (1080x1920, 30 fps). Use whenever the user provides a video
  ad script, VO, UI screenshots/recordings, or any of the 6 video type tags
  (#DD-ALARM, #DD-RINGTONE, #DD-STATUS, #DD-DIVYA-STATUS, #DD-CHAT-GROUP,
  #DD-REELS-BROLL).
---

# Daily Dharma — All 6 Video Ad Types & Tag System

Use this master skill whenever creating or updating any `9:16` (`1080×1920`, `30 fps`) vertical UI / performance video ad. Read the tag supplied by the user (or classify the script using the table below) and follow that video type's dedicated skill.

---

## 1. The 6 Video Types & Prompt Tags

| Tag | Video Type | Dedicated Skill | Core Visual Signature |
| :--- | :--- | :--- | :--- |
| **`#DD-ALARM`** | **Divya Alarm** | `daily-dharma-alarm` | Morning alarm / bhajan reel hook -> `Set Alarm` -> `Alarm Create` -> `Choose Music` -> `"Alarm created successfully"` -> Lock Screen Deity Alarm (`Stop/Snooze`). |
| **`#DD-RINGTONE`** | **Divya Ringtone** | `daily-dharma-ringtone` | Harsh `"Tring-Tring"` hook -> `Set Ringtone` *(OS permissions skipped)* -> Name/Popular list + equalizer -> `"Ringtone Successfully Set"` -> Incoming Call or Social Status reaction. |
| **`#DD-STATUS`** | **Mantra / Bhavya Status (`Status_Template`)** | `daily-dharma-status` | `Set Status` category chips -> Deity Mantra card -> `Edit Profile` (Photo + Name) -> Lotus-framed saffron/cream bottom ribbon -> WhatsApp Status / `Viewed by` or Facebook Story (`#1877F2`) + optional Focus/Clarity/Savings metric card. |
| **`#DD-DIVYA-STATUS`** | **Divya Status AI Photo Transform** | `daily-dharma-divya-status` | Reference `"me with Bhagwan"` template (`Select this template →`) -> `"Add a photo"` sheet (`Take / Choose Photo`) -> Selfie preview + `Create` -> Blurred glow + sparkles + `"Generating your Divya photo..."` -> Full unobstructed transformed output -> WhatsApp Status player. |
| **`#DD-CHAT-GROUP`** | **WhatsApp Chat, DP & Family Group** | `daily-dharma-chat-group` | Dark WhatsApp `#0B141A` / `#1F2C34` / `#005C4B` UI -> 1-on-1 DM + `Profile photo` DP zoom OR `Parivar Group` chat with voice-note indicator (`"recording audio..."`) -> isolated personalized share -> `"Forwarded many times"` family card burst. |
| **`#DD-REELS-BROLL`** | **Hook + Live/AI B-Roll & Play Store Promo** | `daily-dharma-reels-broll` | Full-screen IG Reels scroll or multi-clip snipped Para 1 live/AI B-Roll (Struggle→Ease or rhythmic empty-space cuts) -> App UI flow -> Outcome metrics -> Google Play Store dark UI **`Install` → tap → `Installing...`** spinner/progress CTA. |

*(Tags can be combined in one prompt—for example `#DD-DIVYA-STATUS + #DD-REELS-BROLL` adds snipped live hook footage at the start and/or the Play Store `Install → Installing...` CTA at the end.)*

---

## 2. Shared Non-Negotiable Production Standards (All 6 Types)

1. **Resolution & Comp Settings:** `1080×1920`, `30 fps`, square pixels (`SAR=1`), `comp.motionBlur = false` on full-screen UI precomps.
2. **Zero Spoken Captions:** Never burn spoken-word subtitles or narrator prompt boxes over UI or B-roll unless explicitly requested.
3. **No Unapproved Pricing / Trial Pills:** Never invent `"₹1 trial"` or discount banners unless explicitly scripted.
4. **Google Play Store CTA (`Install → Installing...`):** Mask the static button slot cleanly, animate the active blue `Install` pill press (`100% -> 95% -> 100%`), transition to dark `"Installing..."` pill with spinning arc (`0° -> 1440°`) + progress bar fill, then cut into the official brand Outro.
5. **Audio Mix Discipline:**
   - **VO:** `-14 LUFS`, `48 kHz` WAV (silence gaps `>= 0.16s` tightened if requested), placed at `0 dB`; all keyframe cues locked to `faster-whisper` word timestamps.
   - **BGM / Bhajan:** `-22 dB` to `-16 dB` under speech, swelling smoothly to `-11 dB` to `-13 dB` during status/reaction playback & outro tail.
   - **SFX:** Screen tap click (`-13` to `-15 dB`) on visible tap ripples; Swoosh (`-18 dB`) on screen slides; Notification chime (`-10` to `-12 dB`) on toast/reply arrivals.
6. **Modular `UI_START` When VO/Hook Is Pending:** Insert a disabled guide layer `[GUIDE] PARA_1_LIVE_SCENES_GO_HERE` from `0.00 -> UI_START` so downstream UI precomps shift intact once VO arrives.
7. **Additive AE Safety & Counter Performance:**
   - Never revert or overwrite unrelated comps/edits inside a live `.aep`—use a `reuseOrImport()` helper for shared footage and clean only the target script's folder/comp.
   - Animate dynamic numeric counters (`%`, `₹` amounts, view counts) using `Source Text` **expressions** rather than multi-keyframe loops so After Effects' text engine stays fast.
   - Save separately after verification (`dirty=false`).
8. **Visual QA Gate:** Always export keyframe PNGs across every major beat (`saveFrameToPng`), tile a contact sheet (`ffmpeg`), and inspect every tile visually to verify zero clipped/overlapping text and unobstructed faces before finishing.
