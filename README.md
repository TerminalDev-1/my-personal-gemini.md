# My Personal GEMINI.md

A personalized global configuration and memory guideline for Antigravity and AI coding agents.

This repository holds my global rules, remote GPU training setup, QA standards, communication preferences, git attribution rules, and device targets so they can be restored immediately after a PC wipe.

## Quick Restore (After a PC Wipe)

**Windows (PowerShell):**

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.gemini\config" | Out-Null
Invoke-WebRequest -Uri "https://raw.githubusercontent.com/TerminalDev-1/my-personal-gemini.md/main/GEMINI.md" -OutFile "$env:USERPROFILE\.gemini\config\GEMINI.md"
```

**macOS / Linux:**

```bash
mkdir -p ~/.gemini/config
curl -fsSL https://raw.githubusercontent.com/TerminalDev-1/my-personal-gemini.md/main/GEMINI.md -o ~/.gemini/config/GEMINI.md
```

## Architecture & Layout

```text
~/.gemini/config/
└── GEMINI.md  <-- Global Agent Rules & User Preferences
```

### Included Rule Sections

1. **Windows Interactive GUI Rules**: Launch desktop GUIs via `Register-ScheduledTask` (`-AllowStartIfOnBatteries -DontStopIfGoingOnBatteries`) on `WinSta0\Default`, and treat "the app" as the desktop app by default.
2. **Swarm Workflow**: Explicit opt-in only for `/swarm` or direct swarm requests.
3. **Remote GPU Training Rules (SSH)**: Route LLM/heavy training to `gpupc` (`192.168.1.56`, RTX 4060 Ti 8 GB) with replay mixing, 60-second ETA updates, and fast 4-bit NF4 QLoRA SFT + DPO pipelines; keep small non-LLM game/logic bots local.
4. **Hugging Face Publishing**: Default `VoidOSS` namespace.
5. **QA & Strict Visual QA Integrity**: Mandatory functional QA and strict screenshot/visual polish checks before shipping.
6. **User Profile & Communication Preferences**: Addressing Talmeez, copyright attribution to Talmeez Ahmad, plain-English pairings for code and ML math, and roast/teardown style.
7. **Git Commit Attribution & Living `AGENTS.md`**: `Assisted-by` / `Co-authored-by` trailers, GitHub topic tags, and keeping `AGENTS.md` updated in every project.
8. **Test Devices (ADB / Custom OS)**: Dedicated Galaxy A40 (`SM-A405FN`, serial `R58M77XGDAJ`) safety and native OS rules.
