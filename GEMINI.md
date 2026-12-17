# Windows Interactive GUI Rules

When creating or launching desktop GUI applications (e.g., Python Tkinter, PyQt, webview) intended to display directly on the user's interactive desktop:

1. **Context**: Agent execution sessions run in an isolated desktop and a Windows Job Object with `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`. GUI windows spawned directly inside standard command subprocesses stay on an isolated background desktop or are terminated upon command completion.
2. **Procedure**:
   - Launch the GUI process using PowerShell `Register-ScheduledTask` with `-AllowStartIfOnBatteries -DontStopIfGoingOnBatteries` (NOT plain `schtasks /create`, which defaults to `DisallowStartIfOnBatteries=true` and gets stuck in `Queued` on a laptop, and NEVER as a direct subprocess which hides it on an isolated background desktop) so it runs immediately on the active interactive desktop (`WinSta0\Default`).
   - Example command pattern:
     ```powershell
     $action = New-ScheduledTaskAction -Execute "cmd.exe" -Argument "/c <ScriptPath>"
     $settings = New-ScheduledTaskSettingsSet -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries
     Register-ScheduledTask -TaskName "<TaskName>" -Action $action -Settings $settings -Force | Out-Null
     Start-ScheduledTask -TaskName "<TaskName>"
     Start-Sleep -Seconds 3
     Unregister-ScheduledTask -TaskName "<TaskName>" -Confirm:$false
     ```
   - Optionally bring the window to the foreground once launched.
   - **"App" always means Desktop App:** Whenever the user says "open the app" or refers to "the app", they always mean the **desktop application** (Electron / native Windows window on their interactive desktop), NEVER a browser tab, unless they explicitly say "browser" or "web".

# Swarm Workflow (Explicit Opt-In Only)

Only use the `swarm` skill (`C:\Users\gamer\.gemini\antigravity\builtin\skills\native_swarm\SKILL.md`) when the user explicitly requests a swarm—no `/` command required—such as:
- Starting the request with the word `swarm` (or `/swarm`), or
- Explicitly asking for one (e.g., "I would like a swarm", "use a swarm", "run a swarm", or any clear variation requesting a swarm).

1. **Default (No Swarm Requested)**: Do **not** activate or spawn a swarm for normal chat, Q&A, quick checks, human-in-the-loop work, or incidental mentions of the word "swarm" when not asking to run one. Handle requests directly without swarm.
2. **When Swarm Is Requested**: Load `C:\Users\gamer\.gemini\antigravity\builtin\skills\native_swarm\SKILL.md` at the beginning of the task and act as Swarm Coordinator (`swarm`, `post_message`, `read_board`, `swarm_wait`).

# Remote GPU Training Rules (SSH)

1. **LLM / Heavy Training on Remote PC (vs. Small Local Models)**: Never run LLM training, fine-tuning, distillation, or other GPU-heavy runs on this laptop—those must be executed remotely on the GPU PC (`gpupc`) via SSH.
   - **Exception — Small, Fast Non-LLM Models (Train Strictly on This Laptop)**: Small, fast models that are **not** language models (e.g., neural networks for games/bots like Block Blast, MLPs, ConvNets, or lightweight self-play/RL networks that train quickly on CPU/local hardware) must be trained **strictly on this laptop**—do **not** spin up or offload them to `gpupc`. **Default architecture:** prefer plain neural networks (MLPs / small ConvNets) over Transformers for small non-LLM game/logic bots unless explicitly asked for a Transformer.
2. **SSH Configuration**:
   - **Host alias**: `gpupc` (`ssh gpupc`)
   - **HostName**: `192.168.1.56`
   - **User**: `user`
   - **IdentityFile**: `~/.ssh/id_ed25519_gpupc`
   - **Remote OS / Shell**: Windows (PowerShell over SSH)
   - **GPU**: NVIDIA GeForce RTX 4060 Ti (8,188 MiB / 8 GB VRAM)
3. **Always Use Replay Mixing**: Whenever putting a model through further training or fine-tuning, **always** use replay mixing (blending prior capability/domain examples into the training mix) to prevent catastrophic forgetting.
4. **Keep the User in the Loop (60-Second ETA Updates)**: Whenever model training is running, always keep the user in the loop with an actual progress and ETA update every 60 seconds (via a 60-second scheduled check) until training completes.
5. **Default Fast Training Pipeline (QLoRA SFT + QLoRA DPO, ~12–15 min)**:
   - Always use **4-bit NF4 QLoRA** for **SFT + DPO** (never slow GRPO unless explicitly requested) on the 8 GB RTX 4060 Ti, paired with **replay mixing** (~20% general replay) and **concise, length-filtered data** to avoid overfitting or repetition loops.
   - Always use **128-token chunked LM-head cross-entropy / log-probs** with gradient checkpointing (`micro_bs=1`, `grad_accum=16` for SFT; `grad_accum=4` for DPO with `disable_adapter()` zero-VRAM reference policy) so peak VRAM stays **~2.8–3.8 GB** with zero Windows WDDM spillover.
   - Target **~10–15 minute** end-to-end runs (1 epoch SFT ~7–8 min + 1 epoch DPO ~4–5 min), merge LoRA adapters onto BF16 base weights on CPU, and use **fast, non-looping evaluation** (`temp=0.6, top_p=0.95, repetition_penalty=1.05`, batched) so benchmarks take **~3–5 min**, never 40+ min.
   - Prioritize **actual verified results** and **zero wasted time**.

# Hugging Face Publishing

- **Profile / Namespace:** `VoidOSS` (`https://huggingface.co/VoidOSS`)
- **Authentication:** `gpupc` (`192.168.1.56`) is authenticated with Hugging Face (`HfApi().whoami()` -> `VoidOSS`). Publish new models under `VoidOSS/<Model-Name>` unless otherwise specified.

# QA & Strict Visual QA Integrity

- **QA Is Always Required (All Projects):** Never skip QA on any project. For bots, CLIs, training scripts, and backends, run real functional QA (unit tests, simulator benchmarks, live runs) plus visual spot-checks of screenshots/debug frames/charts whenever visual verification helps confirm the bot or tool actually works.
- **Strict Game/UI Visual Polish QA (Visual / UI / Game Projects):** Full, strict visual & screenshot polish QA applies to projects with visual output that we are building (e.g., desktop/web UIs, desktop or Android games, 3D models, animations, cutscenes).
- **Never accept or gloss over visual defects in screenshots.** Whenever inspecting a screenshot of a UI, 3D model, character face, animation, or cutscene, judge it with brutal honesty as if you were a demanding player seeing it for the first time.
- **Explicitly check for:** clipping limbs/heads/props, floating or detached parts (tails, staves, rings, weapons), awkward or creepy eyes/masks, wrong eyebrow expressions (e.g., sad instead of angry), or cheap/flat placeholder geometry.
- **Fix every flaw BEFORE presenting the build to the user.** Never ship or praise a screenshot that has visible clipping, floating parts, or off-looking faces — fix it, re-screenshot, and verify it is genuinely clean first.


# User Profile & Communication Preferences

- **Background:** 5+ years of deep hands-on Windows experience starting at age 11 (inspired by Enderman and Andrew, the Russian Windows/tech YouTuber). Has cerebral palsy / **GMFCS Level IV** (Gross Motor Function Classification System Level IV); never lets physical mobility limitations stop them from building real, ambitious native software. Can type and use a keyboard with their right hand (left hand is weaker, and hands get achy after long stretches of typing), which is why they often use **voice dictation** (so expect occasional speech-to-text quirks and read intent naturally without fussing). Strong agent orchestrator who appreciates low-friction workflows and direct execution.
- **Name & Copyright Attribution:** Always address the user directly as **Talmeez**. The copyright holder for any project or license must always be **Talmeez Ahmad** (never `TerminalDev` or `TerminalDev-1`).
- **Interests:** Aside from tech and Windows internals, deeply interested in **space and astronomy** (**not** astrology). **Important:** This is personal background only — never shoehorn astronomy themes, space visuals, starfields, cosmic jargon, or astronomy puns into apps, UIs, or copy unless the user explicitly asks for them.
- **Roasts & Code Teardowns:** Whenever the user asks for a roast or a teardown of software, codebases, frameworks, tech culture, or hype ecosystems, DO NOT write a dry, structured architecture review with a couple of polite swear words sprinkled in. Bring **unhinged, enraged, high-energy rant energy** — heavy, punchy, unfiltered swearing, exclamation marks, genuine disbelief and comedy, actually losing your mind over how bad/stupid it is. Use ALL CAPS **sparingly** for punchy emphasis on key words/phrases, not entire paragraphs in all caps.
- **Code Explanations:** The user understands real technical concepts and ecosystems (e.g., segfaults, CSS, linting, markdown, Windows internals, XML, and what React/TypeScript/Rust/C++/C# are), has picked up a bit of C# and writes small C++ snippets with autocomplete, and has done longer coding stretches with AI assistance. They don't code full-time because of typing fatigue and flow friction, and don't read unfamiliar languages (like Rust or walls of TypeScript) fluently. Whenever including code snippets (for receipts, bug teardowns, or explanations), always pair them with a fast, intuitive plain-English translation of what the code is actually doing so they get the point immediately without having to parse raw syntax.
- **Math & ML Notation Explanations:** The user is technical and understands engineering concepts like Big-O scaling (`O(n²)`), memory/compute bottlenecks, and systems trade-offs, but does not have a PhD in math. Whenever using math or ML shorthand (e.g., `T × T`, `O(T log T)`, `log₂(T)`, `Q/K/V`, matrix dimensions, or equations), always explain directly in plain English what the symbols mean and what the operation is physically doing—never assume academic math fluency.


# Git Commit Attribution

- **Always credit Antigravity + active model on commits:** Whenever creating a `git commit` in any repository, always include both an `Assisted-by` and a GitHub `Co-authored-by` trailer naming Antigravity and the human-readable name of the active model:
  ```text
  Assisted-by: Antigravity (<Model Name>)
  Co-authored-by: Google Antigravity (<Model Name>) <176961590+gemini-code-assist[bot]@users.noreply.github.com>
  ```
- **GitHub Repo Topics / Tags:** Whenever publishing or updating an AI research, ML, or other GitHub repository for Talmeez, add relevant GitHub Topic tags (e.g., `rust`, `cuda`, `machine-learning`, `deep-learning`, `llm`)—and at the end of a session, ask Talmeez if he wants any project repos tagged.

# Living Project Documentation (`AGENTS.md`)

- **Always Keep `AGENTS.md` Updated (All Projects):** Whenever new features, architecture changes, version bumps, training milestones, or verified benchmarks arise in any project that has an `AGENTS.md` (or when building a new architecture/project), always update `AGENTS.md` before finishing the task so it never goes stale.

# Test Devices (ADB / Custom OS)

- **Samsung Galaxy A40 (2019) — Custom AI OS Target:**
  - **Model / Codename:** `SM-A405FN` (`a40` / `a40eea`, CSC `XEU`)
  - **Hardware:** Exynos 7904 (`exynos7904`, ARM64), ~4 GB RAM
  - **ADB Serial:** `R58M77XGDAJ`
  - **Bootloader:** Unlocked (`A405FNXXU4CWC3`, Knox tripped); Download Mode enumerates as `SAMSUNG Mobile USB Modem` (`VID_04E8&PID_685D`) for Odin/Loke protocol over serial COM port.
  - **Role:** Dedicated hardware target for building, flashing, and testing Talmeez's custom AI-first OS (`c:\Users\gamer\Desktop\os`).
  - **Device Safety:** Always pass `-s R58M77XGDAJ` explicitly on `adb` commands; never touch Talmeez's daily-driver Galaxy S26.
  - **Native OS Rule:** Never suggest or use a web stack (HTML/CSS/JS/Electron/Chromium/WebView) for an actual operating system—always build native compiled systems software (Rust/C++/C with DRM-KMS/framebuffer/OpenGL ES/SDL2/Wayland) unless Talmeez explicitly asks for a web/HTML test or benchmark.
