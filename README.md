# Daily Dharma Video Ad Skills (`9:16` Vertical After Effects & Premiere Pro)

A complete suite of **6 reusable production skills + router skill** for building `1080×1920`, `30 fps` promotional UI & B-Roll video ads in **Adobe After Effects** and **Adobe Premiere Pro**.

Each video archetype has its own **prompt tag** (`#DD-*`) so AI coding/editing agents (Antigravity, Claude Code, Codex, Cursor) immediately follow the exact screen flow, audio mix, and visual QA standards.

---

## All 6 Video Types & Prompt Tags

| Tag | Video Type | Skill Path | Core Workflow Summary |
| :--- | :--- | :--- | :--- |
| **`#DD-ALARM`** | **Divya Alarm** | [daily-dharma-alarm](.agents/skills/daily-dharma-alarm/SKILL.md) | Morning alarm / bhajan reel hook -> App Home -> `Set Alarm` -> `Alarm Create` -> `Choose Music` -> Lock Screen Deity Alarm -> CTA & Outro |
| **`#DD-RINGTONE`** | **Divya Ringtone** | [daily-dharma-ringtone](.agents/skills/daily-dharma-ringtone/SKILL.md) | Ring hook -> App Home -> `Set Ringtone` *(skipping Android OS permission popups)* -> Name/Popular list + waveform -> Incoming Call / Status reaction -> CTA & Outro |
| **`#DD-STATUS`** | **Mantra / Bhavya Status** | [daily-dharma-status](.agents/skills/daily-dharma-status/SKILL.md) | `Set Status` category chips -> Deity Mantra poster -> `Edit Profile` (Photo + Name) -> Lotus-framed bottom ribbon -> WhatsApp Status / `Viewed by` or Facebook Story + optional outcome metrics |
| **`#DD-DIVYA-STATUS`** | **Divya Status AI Photo Transform** | [daily-dharma-divya-status](.agents/skills/daily-dharma-divya-status/SKILL.md) | `"Me with Bhagwan"` reference template -> `Add a photo` bottom sheet -> Selfie upload -> Live blurred shimmer + sparkles `"Generating your Divya photo..."` -> Unobstructed AI blessing reveal -> WhatsApp Status |
| **`#DD-CHAT-GROUP`** | **WhatsApp Chat, DP & Family Group** | [daily-dharma-chat-group](.agents/skills/daily-dharma-chat-group/SKILL.md) | Dark WhatsApp `#0B141A` UI -> 1-on-1 DM + `Profile photo` DP zoom OR `Parivar Group` chat with voice notes -> isolated app customization -> `"Forwarded many times"` family card replies |
| **`#DD-REELS-BROLL`** | **Hook + Live/AI B-Roll & Play Store Ad** | [daily-dharma-reels-broll](.agents/skills/daily-dharma-reels-broll/SKILL.md) | Full-screen IG Reels scroll or multi-clip snipped Para 1 live/AI B-Roll (`1.4s–2.2s` cuts or modular `[GUIDE]` slot) + Google Play Store **`Install -> Installing...`** CTA |

> **Master Router Skill:** [daily-dharma-videos](.agents/skills/daily-dharma-videos/SKILL.md) automatically routes any `#DD-*` tag (or hybrid combination like `#DD-DIVYA-STATUS + #DD-REELS-BROLL`) to the matching vertical rules.

---

## Quick Download & Install

### Option 1 — Download ZIP (No Git Required)
1. Click **Code -> Download ZIP** on this repository (`https://github.com/digoisho/daily-dharma-skills`).
2. Extract the archive and copy the `.agents/skills/` folders into either:
   - **Workspace-scoped (Antigravity / Cursor / Codex):** `<your-project>/.agents/skills/`
   - **Global Antigravity:** `~/.gemini/antigravity/skills/`
   - **Global Claude Code:** `~/.claude/skills/`

### Option 2 — Git Clone
```bash
git clone https://github.com/digoisho/daily-dharma-skills.git
cp -R daily-dharma-skills/.agents/skills/* ~/.gemini/antigravity/skills/
```

### Option 3 — Skills CLI
```bash
npx skills add digoisho/daily-dharma-skills
```

---

## Example Prompts Using Tags
- `#DD-ALARM Build an Achyutam Keshavam morning alarm ad synced to my VO file.`
- `#DD-RINGTONE Create a Hanuman Chalisa name-ringtone ad ending on an incoming call screen.`
- `#DD-STATUS Make a Kark Rashi Bhagwan Shiv Mantra Status video using this script (no VO yet, keep Para 1 modular).`
- `#DD-DIVYA-STATUS Update this ad using the uploaded temple template, selfie, and blessing photo.`
- `#DD-CHAT-GROUP Build a Parivar Group WhatsApp family sharing ad with voice notes only in the opening beat.`
- `#DD-REELS-BROLL + #DD-STATUS Snip these two live videos across Para 1 and close with the Google Play Install -> Installing CTA.`
