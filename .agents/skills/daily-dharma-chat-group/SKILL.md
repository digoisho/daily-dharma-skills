---
name: "daily-dharma-chat-group"
description: >-
  Use when building a Daily Dharma WhatsApp 1-on-1 DM, Profile Photo DP viewer,
  or Parivar Family Group UI video ad in After Effects. Triggered by
  #DD-CHAT-GROUP.
---

# Daily Dharma — WhatsApp Chat, DP & Family Group Skill

**Tag:** `#DD-CHAT-GROUP`  
Master index: `daily-dharma-videos` (`#DD-CHAT-GROUP`)

Follow this workflow whenever a script plays out inside **WhatsApp 1-on-1 chats, Profile DP inspection, or Family Groups (`Parivar Group`)**.

---

## 1. Hard Rules (Never Violate)
1. **Authentic WhatsApp Dark Chrome:** Use WhatsApp Android Dark palette (`#0B141A` wallpaper, `#1F2C34` top/composer bars, `#202C33` incoming bubble, `#005C4B` outgoing bubble with `#53BDEB` blue `✓✓` read ticks, `#00A884` teal send/play accents).
2. **Voice-Note Placement Rule (`Parivar Group`):** When the script opens with family audio voice notes, place animated voice-note waveforms (`0:04`, `0:03`, `"recording audio..."`) strictly in the opening conversation beat (**no stale voice-note bubbles after returning from the app/sharing beat** unless explicitly scripted).
3. **Isolate Template Precomps:** When nesting an in-app personalization or Divya Photo beat inside a chat script, duplicate variable precomps inside the script's own folder rather than altering shared global variable comps.
4. **Zero Unrequested Captions:** Render only authentic chat messages, sender names, timestamps, `"Forwarded many times"` indicators, and photo cards inside chat bubbles.

---

## 2. Step-by-Step Execution Pipeline

### Step 1 — Inspect VO & Audio
1. Normalize VO (`-14 LUFS`) and map `faster-whisper` word cues so every incoming bubble, voice-note waveform, DP zoom, and `"Forwarded many times"` photo card lands directly on its spoken cue.
2. Mix WhatsApp notification chimes (`-10` to `-12 dB`) and subtle UI clicks (`-15 dB`) strictly on visible arrivals and taps.

### Step 2 — Choose Chat Archetype (`1080×1920`, `30 fps`)
- **Pattern A — 1-on-1 Chat + Profile DP Zoom:** Dark DM conversation → tap contact header/avatar → smooth zoom into full-screen `Profile photo` DP viewer → transition to Daily Dharma app DP creation → reply with shared app link card + reactions → Conditional CTA & Brand Outro.
- **Pattern B — Family Group (`Parivar Group`):** Opening family group chat (`Bua Ji`, `Papa`, `Chacha`) with typing/`"recording audio..."` and voice-note wave bubbles → isolated Daily Dharma customization flow → return to `Parivar Group` showing `"Forwarded many times"` + family members sharing personalized devotional photo/status cards → Conditional CTA & Outro.
- **Pattern C — Family Recommendation Chat:** Short WhatsApp share from a family member (`"Mera Beta"` etc.) → tap app link card → transition straight into `#DD-ALARM` or `#DD-STATUS` setup UI → Outro.

### Step 3 — Build, Verify & Save
Write an isolated `build_<script>.jsx`, render a multi-frame PNG contact sheet, and inspect visually for clean bubble padding, crisp circular avatars, and readable contrast.
